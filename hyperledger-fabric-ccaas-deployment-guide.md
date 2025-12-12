# Hyperledger Fabric Chaincode Deployment Guide (CCaaS)

## Полное руководство по развёртыванию chaincode с использованием Chaincode as a Service

---

## Содержание

1. [Обзор проблемы и решения](#обзор-проблемы-и-решения)
2. [Установка с нуля (новый ПК)](#установка-с-нуля-новый-пк)
3. [Шаг 1: Запуск сети Fabric](#шаг-1-запуск-сети-fabric)
4. [Шаг 2: Создание CCaaS пакета](#шаг-2-создание-ccaas-пакета)
5. [Шаг 3: Установка chaincode](#шаг-3-установка-chaincode)
6. [Шаг 4: Approve и Commit](#шаг-4-approve-и-commit)
7. [Шаг 5: Сборка и запуск chaincode сервиса](#шаг-5-сборка-и-запуск-chaincode-сервиса)
8. [Шаг 6: Тестирование](#шаг-6-тестирование)
9. [Перезапуск после перезагрузки](#перезапуск-после-перезагрузки)
10. [Полезные команды](#полезные-команды)
11. [Troubleshooting](#troubleshooting)

---

## Обзор проблемы и решения

### Почему стандартный способ не работает в WSL2

При стандартном развёртывании chaincode через `./network.sh deployCC` возникает ошибка:

```
write unix @->/var/run/docker.sock: write: broken pipe
```

**Причина:** Hyperledger Fabric по умолчанию использует **Docker-in-Docker** — peer-узлы пытаются собирать Docker-образы chaincode изнутри своих контейнеров. В среде **WSL2 + Docker Desktop** это приводит к проблемам:

1. **Нестабильное соединение с Docker socket** — Docker Desktop в Windows управляет Docker daemon через виртуальную машину WSL2, и передача docker.sock внутрь контейнера работает нестабильно
2. **Таймауты при сборке** — сетевые запросы из контейнера к Docker Hub часто прерываются
3. **Конфликты mount-ов** — пути между Windows, WSL2 и Docker контейнерами не всегда корректно транслируются

### Решение: CCaaS (Chaincode as a Service)

Начиная с Fabric 2.4, поддерживается режим **CCaaS** — chaincode запускается как внешний gRPC-сервер:

```
┌─────────────────────────────────────────────────────────────────┐
│                      Docker Network (fabric_test)               │
│                                                                 │
│  ┌─────────────────┐                   ┌─────────────────────┐  │
│  │  peer0.org1     │    gRPC:9999      │  basic-ccaas        │  │
│  │  peer0.org2     │ ◄───────────────► │  (chaincode server) │  │
│  │  orderer        │                   │                     │  │
│  └─────────────────┘                   └─────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Преимущества CCaaS:**
- ✅ Не требует Docker-in-Docker
- ✅ Chaincode собирается отдельно, один раз
- ✅ Легко масштабировать и обновлять
- ✅ Работает в любой среде (WSL2, Kubernetes, bare metal)

---

## Установка с нуля (новый ПК)

### 1. Установка WSL2 и Ubuntu

**В PowerShell (от администратора):**
```powershell
wsl --install -d Ubuntu
```

Перезагрузите компьютер, затем откройте Ubuntu и создайте пользователя.

### 2. Установка Docker Desktop

1. Скачайте [Docker Desktop для Windows](https://www.docker.com/products/docker-desktop/)
2. Установите и перезагрузите
3. В настройках Docker Desktop:
   - **Settings → General** → ✅ Use the WSL 2 based engine
   - **Settings → Resources → WSL Integration** → ✅ Ubuntu

### 3. Установка зависимостей в Ubuntu (WSL)

```bash
# Обновление системы
sudo apt update && sudo apt upgrade -y

# Установка необходимых пакетов
sudo apt install -y git curl jq

# Установка Go
wget https://go.dev/dl/go1.21.5.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.21.5.linux-amd64.tar.gz
rm go1.21.5.linux-amd64.tar.gz

# Добавляем Go в PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc

# Проверка
go version
docker version
```

### 4. Установка Hyperledger Fabric

```bash
# Создаём рабочую директорию
mkdir -p ~/hyperledger
cd ~/hyperledger

# Скачиваем install-fabric.sh
curl -sSLO https://raw.githubusercontent.com/hyperledger/fabric/main/scripts/install-fabric.sh
chmod +x install-fabric.sh

# Устанавливаем Fabric (docker images, samples, binaries)
./install-fabric.sh docker samples binary

# Проверка
ls fabric-samples/
```

### 5. Проверка установки

```bash
cd ~/hyperledger/fabric-samples/test-network
./network.sh up
docker ps  # Должны быть контейнеры peer, orderer
./network.sh down
```

---

## Шаг 1: Запуск сети Fabric

```bash
cd ~/hyperledger/fabric-samples/test-network

# Очистка предыдущих запусков
./network.sh down
docker volume prune -f

# Запуск сети с каналом и CA
./network.sh up createChannel -c mychannel -ca
```

**Что происходит:**
- Создаются контейнеры: `peer0.org1.example.com`, `peer0.org2.example.com`, `orderer.example.com`
- Запускаются Certificate Authorities (CA) для каждой организации
- Создаётся канал `mychannel`
- Peers присоединяются к каналу

---

## Шаг 2: Создание CCaaS пакета

В отличие от стандартного chaincode-пакета, CCaaS-пакет содержит только **connection.json** с адресом внешнего сервиса:

```bash
cd ~/hyperledger/fabric-samples/test-network

# Создаём директорию для пакета
mkdir -p ccaas_pkg

# connection.json — адрес chaincode сервера
cat > ccaas_pkg/connection.json << 'EOF'
{
  "address": "basic-ccaas:9999",
  "dial_timeout": "10s",
  "tls_required": false
}
EOF

# metadata.json — тип chaincode (важно: type должен быть "ccaas")
cat > ccaas_pkg/metadata.json << 'EOF'
{
  "type": "ccaas",
  "label": "basic_1.0"
}
EOF

# Создаём архив
cd ccaas_pkg
tar cfz code.tar.gz connection.json
tar cfz basic-ccaas.tgz metadata.json code.tar.gz
mv basic-ccaas.tgz ../
cd ..
```

> [!IMPORTANT]
> **`type: "ccaas"`** в metadata.json говорит peer использовать встроенный `ccaas_builder`, который не пытается собирать Docker-образ, а просто подключается к указанному адресу.

---

## Шаг 3: Установка chaincode

```bash
# Настройка переменных окружения
export PATH=${PWD}/../bin:$PATH
export FABRIC_CFG_PATH=$PWD/../config/

# Загрузка функций для работы с организациями
. ./scripts/envVar.sh

# Установка на peer Org1
setGlobals 1
peer lifecycle chaincode install basic-ccaas.tgz

# Установка на peer Org2
setGlobals 2
peer lifecycle chaincode install basic-ccaas.tgz
```

**Результат:**
```
Chaincode code package identifier: basic_1.0:7f20ed4d52d57cf3a3bb7bdaea6fb0f0e883e4c4bca061c467755af61d1b1261
```

> [!NOTE]
> Сохраните **Package ID** — он понадобится для approve и для запуска chaincode контейнера.

---

## Шаг 4: Approve и Commit

```bash
# Сохраняем Package ID (замените на ваш!)
export CC_PACKAGE_ID=basic_1.0:7f20ed4d52d57cf3a3bb7bdaea6fb0f0e883e4c4bca061c467755af61d1b1261

# Approve для Org1
setGlobals 1
peer lifecycle chaincode approveformyorg \
  -o localhost:7050 \
  --ordererTLSHostnameOverride orderer.example.com \
  --tls \
  --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" \
  --channelID mychannel \
  --name basic \
  --version 1.0 \
  --package-id $CC_PACKAGE_ID \
  --sequence 1

# Approve для Org2
setGlobals 2
peer lifecycle chaincode approveformyorg \
  -o localhost:7050 \
  --ordererTLSHostnameOverride orderer.example.com \
  --tls \
  --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" \
  --channelID mychannel \
  --name basic \
  --version 1.0 \
  --package-id $CC_PACKAGE_ID \
  --sequence 1

# Commit chaincode definition
peer lifecycle chaincode commit \
  -o localhost:7050 \
  --ordererTLSHostnameOverride orderer.example.com \
  --tls \
  --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" \
  --channelID mychannel \
  --name basic \
  --peerAddresses localhost:7051 \
  --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" \
  --peerAddresses localhost:9051 \
  --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" \
  --version 1.0 \
  --sequence 1
```

**Проверка:**
```bash
peer lifecycle chaincode querycommitted --channelID mychannel --name basic
```

Ожидаемый результат:
```
Version: 1.0, Sequence: 1, Approvals: [Org1MSP: true, Org2MSP: true]
```

---

## Шаг 5: Сборка и запуск chaincode сервиса

### 5.1 Сборка Docker-образа

```bash
cd ~/hyperledger/fabric-samples/asset-transfer-basic/chaincode-external

# Сборка образа (использует готовый Dockerfile)
docker build -t basic-ccaas:1.0 .
```

### 5.2 Запуск контейнера

```bash
docker run -d \
  --name basic-ccaas \
  --network fabric_test \
  -e CHAINCODE_SERVER_ADDRESS=0.0.0.0:9999 \
  -e CHAINCODE_ID=basic_1.0:7f20ed4d52d57cf3a3bb7bdaea6fb0f0e883e4c4bca061c467755af61d1b1261 \
  basic-ccaas:1.0
```

> [!IMPORTANT]
> - `--network fabric_test` — контейнер должен быть в той же сети, что и peers
> - `CHAINCODE_ID` должен точно совпадать с Package ID, использованным при approve

**Проверка:**
```bash
docker logs basic-ccaas
```

---

## Шаг 6: Тестирование

### Инициализация ledger

```bash
cd ~/hyperledger/fabric-samples/test-network

export PATH=${PWD}/../bin:$PATH
export FABRIC_CFG_PATH=$PWD/../config/
. ./scripts/envVar.sh
setGlobals 1

peer chaincode invoke \
  -o localhost:7050 \
  --ordererTLSHostnameOverride orderer.example.com \
  --tls \
  --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" \
  -C mychannel \
  -n basic \
  --peerAddresses localhost:7051 \
  --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" \
  --peerAddresses localhost:9051 \
  --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" \
  -c '{"function":"InitLedger","Args":[]}'
```

### Запрос данных

```bash
peer chaincode query -C mychannel -n basic -c '{"Args":["GetAllAssets"]}'
```

**Ожидаемый результат:**
```json
[
  {"Key":"asset1","Record":{"ID":"asset1","color":"blue","size":5,"owner":"Tomoko","appraisedValue":300}},
  {"Key":"asset2","Record":{"ID":"asset2","color":"red","size":5,"owner":"Brad","appraisedValue":400}},
  ...
]
```

---

## Перезапуск после перезагрузки

После перезапуска WSL или компьютера все Docker-контейнеры остановятся. Вот как их восстановить:

### Быстрый перезапуск (данные сохранены)

Если контейнеры остались (только остановлены):

```bash
# 1. Убедитесь что Docker Desktop запущен (в Windows)

# 2. Запускаем все контейнеры Fabric
cd ~/hyperledger/fabric-samples/test-network
docker start orderer.example.com peer0.org1.example.com peer0.org2.example.com

# 3. Запускаем chaincode сервер
docker start basic-ccaas

# 4. Настраиваем переменные
export PATH=${PWD}/../bin:$PATH
export FABRIC_CFG_PATH=$PWD/../config/
. ./scripts/envVar.sh
setGlobals 1

# 5. Проверяем
peer chaincode query -C mychannel -n basic -c '{"Args":["GetAllAssets"]}'
```

### Полный перезапуск (с нуля)

Если контейнеры удалены, выполните все шаги с 1 по 6:

```bash
cd ~/hyperledger/fabric-samples/test-network

# 1. Запуск сети
./network.sh down
docker volume prune -f
./network.sh up createChannel -c mychannel -ca

# 2. Переменные
export PATH=${PWD}/../bin:$PATH
export FABRIC_CFG_PATH=$PWD/../config/
. ./scripts/envVar.sh

# 3. Установка chaincode (пакет уже есть в ~/hyperledger/fabric-samples/test-network/basic-ccaas.tgz)
setGlobals 1
peer lifecycle chaincode install basic-ccaas.tgz
setGlobals 2
peer lifecycle chaincode install basic-ccaas.tgz

# 4. Получаем Package ID и approve/commit
peer lifecycle chaincode queryinstalled
# Скопируйте Package ID и выполните:
export CC_PACKAGE_ID=basic_1.0:ВАШИ_СИМВОЛЫ

setGlobals 1
peer lifecycle chaincode approveformyorg -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" --channelID mychannel --name basic --version 1.0 --package-id $CC_PACKAGE_ID --sequence 1

setGlobals 2
peer lifecycle chaincode approveformyorg -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" --channelID mychannel --name basic --version 1.0 --package-id $CC_PACKAGE_ID --sequence 1

peer lifecycle chaincode commit -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" --channelID mychannel --name basic --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" --version 1.0 --sequence 1

# 5. Запуск chaincode контейнера
docker run -d --name basic-ccaas --network fabric_test \
  -e CHAINCODE_SERVER_ADDRESS=0.0.0.0:9999 \
  -e CHAINCODE_ID=$CC_PACKAGE_ID \
  basic-ccaas:1.0

# 6. Инициализация данных
setGlobals 1
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C mychannel -n basic --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'

# 7. Проверка
peer chaincode query -C mychannel -n basic -c '{"Args":["GetAllAssets"]}'
```

---

## Полезные команды

### Управление сетью

```bash
# Остановка сети
./network.sh down

# Перезапуск chaincode контейнера
docker restart basic-ccaas

# Просмотр логов chaincode
docker logs -f basic-ccaas

# Просмотр логов peer
docker logs peer0.org1.example.com
```

### Работа с chaincode

```bash
# Получить все assets
peer chaincode query -C mychannel -n basic -c '{"Args":["GetAllAssets"]}'

# Получить один asset
peer chaincode query -C mychannel -n basic -c '{"Args":["ReadAsset","asset1"]}'

# Создать новый asset
peer chaincode invoke ... -c '{"function":"CreateAsset","Args":["asset7","purple","20","Alice","900"]}'

# Передать asset другому владельцу
peer chaincode invoke ... -c '{"function":"TransferAsset","Args":["asset1","NewOwner"]}'
```

### Проверка статуса

```bash
# Проверить установленные chaincode
peer lifecycle chaincode queryinstalled

# Проверить committed chaincode definition
peer lifecycle chaincode querycommitted --channelID mychannel --name basic

# Проверить запущенные контейнеры
docker ps
```

---

## Troubleshooting

### Ошибка: `chaincode is not installed`

**Причина:** Package ID не совпадает с тем, что used при approve/commit.

**Решение:**
```bash
# Проверить установленные package ID
peer lifecycle chaincode queryinstalled

# Использовать тот же ID при запуске контейнера
docker rm -f basic-ccaas
docker run -d --name basic-ccaas --network fabric_test \
  -e CHAINCODE_ID=<правильный_package_id> \
  ...
```

### Ошибка: `connection refused`

**Причина:** Chaincode контейнер не в той же сети или не запущен.

**Решение:**
```bash
# Проверить что контейнер запущен
docker ps | grep basic-ccaas

# Проверить сеть
docker network inspect fabric_test | grep basic-ccaas
```

### Ошибка: `Unknown chaincodeType: EXTERNAL`

**Причина:** Используется неправильный тип в metadata.json.

**Решение:** Используйте `"type": "ccaas"` (не `"external"`).

---

## Сравнение подходов

| Характеристика | Стандартный (Docker-in-Docker) | CCaaS |
|----------------|--------------------------------|-------|
| Работает в WSL2 | ❌ Проблемы с docker.sock | ✅ Работает |
| Сборка chaincode | При каждой установке | Один раз |
| Масштабирование | Сложно | Легко |
| Отладка | Сложно (внутри peer) | Легко (отдельный контейнер) |
| Kubernetes | Требует DinD | Нативная поддержка |

---

## Заключение

CCaaS — это рекомендуемый способ развёртывания chaincode в production-средах и единственный надёжный способ для WSL2 + Docker Desktop. Он обеспечивает лучшую изоляцию, упрощает отладку и масштабирование.

**Дата создания:** 2025-12-13
