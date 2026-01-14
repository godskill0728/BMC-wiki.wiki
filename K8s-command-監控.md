# CLI Monitor - 完整部署流程文件

## 📋 目錄

1. [專案概述](#專案概述)
2. [系統架構](#系統架構)
3. [技術棧](#技術棧)
4. [工作原理](#工作原理)
5. [部署流程](#部署流程)
6. [驗證測試](#驗證測試)
7. [日常使用](#日常使用)
8. [故障排查](#故障排查)
9. [配置說明](#配置說明)
10. [進階功能](#進階功能)

---

## 專案概述

### 目標
即時監控 Kubernetes 叢集中所有節點上的命令列活動，並將資料傳送到 Kafka 進行集中分析和儲存。

### 特點
- ✅ **零配置監控** - 使用者無需手動配置，啟動新 shell 自動啟用
- ✅ **全節點覆蓋** - DaemonSet 自動部署到所有節點
- ✅ **即時採集** - Bash hooks 即時捕獲命令執行
- ✅ **完整元資料** - 包含使用者、時間、退出碼、執行時長等資訊
- ✅ **Kafka 整合** - 可靠的訊息佇列，支援大規模資料處理
- ✅ **Helm 管理** - 標準化部署，易於版本控制

### 適用場景
- 安全稽核 - 追蹤所有使用者操作
- 合規要求 - 記錄關鍵操作
- 故障排查 - 回溯問題發生前的操作
- 行為分析 - 分析使用者操作模式

---

## 系統架構

### 整體架構圖

```
┌─────────────────────────────────────────────────────────────────┐
│ Kubernetes Cluster                                              │
│                                                                 │
│  ┌───────────────────┐  ┌───────────────────┐                  │
│  │ Node: rack02      │  │ Node: rack03      │  ...             │
│  │                   │  │                   │                  │
│  │ ┌───────────────┐ │  │ ┌───────────────┐ │                  │
│  │ │ DaemonSet Pod │ │  │ │ DaemonSet Pod │ │                  │
│  │ │               │ │  │ │               │ │                  │
│  │ │ InitContainer │ │  │ │ InitContainer │ │                  │
│  │ │ - Setup env   │ │  │ │ - Setup env   │ │                  │
│  │ │ - Install jq  │ │  │ │ - Install jq  │ │                  │
│  │ │ - Copy hooks  │ │  │ │ - Copy hooks  │ │                  │
│  │ └───────────────┘ │  │ └───────────────┘ │                  │
│  │                   │  │                   │                  │
│  │ ┌───────────────┐ │  │ ┌───────────────┐ │                  │
│  │ │ Monitor       │ │  │ │ Monitor       │ │                  │
│  │ │ - Watch logs  │ │  │ │ - Watch logs  │ │                  │
│  │ │ - Send Kafka  │ │  │ │ - Send Kafka  │ │                  │
│  │ └───────────────┘ │  │ └───────────────┘ │                  │
│  └───────────────────┘  └───────────────────┘                  │
│           │                      │                              │
│           │   Host Filesystem    │                              │
│  /etc/profile.d/cli_monitor.sh (Bash Hooks)                    │
│  /var/log/cli_commands/*.json    (Command Logs)                │
│           │                      │                              │
└───────────┼──────────────────────┼──────────────────────────────┘
            │                      │
            └──────────┬───────────┘
                       │ Kafka Producer
                       ▼
            ┌─────────────────────┐
            │   Kafka Cluster     │
            │                     │
            │   Topic: cli_cmd    │
            │   Brokers: 3        │
            │   Retention: 7d     │
            └─────────────────────┘
                       │
                       ▼
            ┌─────────────────────┐
            │   Data Consumers    │
            │   - Analytics       │
            │   - Alerting        │
            │   - Storage         │
            └─────────────────────┘
```

### 元件說明

#### 1. DaemonSet Pod
- **InitContainer (setup)**
  - 在主機上安裝相依套件（jq）
  - 建立日誌目錄 `/var/log/cli_commands/`（權限 1777）
  - 部署 bash hooks 到 `/etc/profile.d/cli_monitor.sh`
  - 配置 HTTP 代理下載 kafka-python

- **Container (monitor)**
  - 使用主機 Python 環境（python3 + kafka-python）
  - 監控 `/var/log/cli_commands/` 目錄
  - 讀取 JSON 命令記錄
  - 傳送到 Kafka topic
  - 自動清理 24 小時以上的舊檔案

#### 2. Bash Hooks
- **DEBUG trap** - 命令執行前觸發（preexec）
  - 捕獲命令文字
  - 記錄開始時間
  - 生成唯一 ID
  
- **PROMPT_COMMAND** - 命令執行後觸發（postexec）
  - 計算執行時長
  - 取得退出碼
  - 生成 JSON 檔案

#### 3. Kafka Integration
- **Producer** - kafka-python KafkaProducer
- **Topic** - cli_cmd
- **Compression** - gzip
- **Serialization** - JSON

---

## 技術棧

### 核心技術
| 元件 | 技術 | 版本 |
|------|------|------|
| 容器編排 | Kubernetes | v1.28.6 |
| 套件管理 | Helm | v3.x |
| 工作負載 | DaemonSet | apps/v1 |
| 容器映像 | Python | 3.11-slim |
| 訊息佇列 | Apache Kafka | - |
| Python 函式庫 | kafka-python | 2.3.0 |
| Shell | Bash | - |
| JSON 處理 | jq | 1.6 |

### Kubernetes 資源
- **ServiceAccount** - cli-monitor
- **ConfigMap** - cli-monitor-scripts（包含指令碼）
- **DaemonSet** - cli-monitor（4 個節點 = 4 個 Pod）

### 主機相依性
- Python 3.10+
- kafka-python 2.3.0
- jq（自動安裝）

---

## 工作原理

### 資料流程

```
使用者執行命令
    ↓
Bash DEBUG trap (preexec)
    ├─ 記錄命令文字
    ├─ 記錄開始時間
    ├─ 記錄工作目錄
    └─ 生成命令 ID
    ↓
命令執行
    ↓
Bash PROMPT_COMMAND (postexec)
    ├─ 取得退出碼
    ├─ 計算執行時長
    ├─ 使用 jq 生成 JSON
    └─ 寫入 /var/log/cli_commands/command-<ID>.json
    ↓
Monitor 容器偵測到新檔案
    ├─ 讀取 JSON 內容
    ├─ 新增 k8s_node 等元資料
    ├─ 傳送到 Kafka
    └─ 記錄 partition 和 offset
    ↓
Kafka 儲存訊息
    ├─ Topic: cli_cmd
    ├─ Partition: 0-N
    └─ Offset: 遞增序號
    ↓
下游消費者處理
    ├─ 即時分析
    ├─ 告警觸發
    └─ 持久化儲存
```

### 命令捕獲機制

#### Bash Hooks 原理
```bash
# 1. 命令執行前（DEBUG trap）
trap '_cli_preexec' DEBUG

_cli_preexec() {
    # 過濾內部命令
    if [[ "$BASH_COMMAND" =~ ^(_cli_|CLI_|__vsc_) ]]; then
        return 0
    fi
    
    # 記錄命令資訊
    export _CLI_CMD="$BASH_COMMAND"
    export _CLI_START=$(date +%s%N)
    export _CLI_CWD="$PWD"
    export _CLI_ID="$(date +%s%N)-$$-$RANDOM"
}

# 2. 命令執行後（PROMPT_COMMAND）
PROMPT_COMMAND="_cli_postexec; $PROMPT_COMMAND"

_cli_postexec() {
    local exit_code=$?
    local cmd_end=$(date +%s%N)
    local duration_ms=$(($cmd_end - $_CLI_START) / 1000000)
    
    # 生成 JSON
    jq -n \
        --arg timestamp "$(date -u +"%Y-%m-%dT%H:%M:%S.%6NZ")" \
        --arg hostname "$(hostname)" \
        --arg user "$USER" \
        --arg command "$_CLI_CMD" \
        --argjson exit_code "$exit_code" \
        --argjson duration_ms "$duration_ms" \
        --arg working_dir "$_CLI_CWD" \
        '{...}' > "$CLI_LOG_DIR/command-${_CLI_ID}.json"
}
```

#### 為什麼使用者無需配置？
1. **自動載入** - `/etc/profile.d/cli_monitor.sh` 在登入 shell 啟動時自動執行
2. **透明攔截** - DEBUG trap 和 PROMPT_COMMAND 在背景執行
3. **無效能影響** - 非同步寫入，不阻塞命令執行

---

## 部署流程

### 前置條件

```bash
# 1. 檢查 Kubernetes 叢集
kubectl cluster-info
kubectl get nodes

# 2. 檢查 Helm
helm version

# 3. 檢查 Kafka 服務
kubectl get svc -n kafka | grep kafka
# 應該看到: kafka.kafka:9092 (ClusterIP: 10.250.63.94)

# 4. 檢查主機 Python 環境（可選，會自動安裝）
python3 --version
python3 -m pip list | grep kafka-python
```

### 步驟 1：準備 Helm Chart

```bash
# 進入專案目錄
cd /home/intel/cli_cmd/k8s/charts/cli-monitor

# 驗證 Chart 結構
ls -la
# Chart.yaml
# values.yaml
# values-dev.yaml
# values-prod.yaml
# templates/
# deploy.sh
# undeploy.sh
# README.md
# DEPLOY_GUIDE.md
```

### 步驟 2：修改配置

編輯 `values.yaml`：

```yaml
# Kafka 配置
kafka:
  brokers:
    - "kafka.kafka:9092"    # Kubernetes Service DNS
  topic: "cli_cmd"

# 節點選擇器（可選）
nodeSelector: {}              # 所有節點
# nodeSelector:
#   kubernetes.io/hostname: inteladminrack02  # 僅特定節點

# 資源限制
resources:
  limits:
    cpu: 200m
    memory: 128Mi
  requests:
    cpu: 50m
    memory: 64Mi
```

### 步驟 3：驗證 Chart

```bash
# Lint 檢查
helm lint .

# 範本渲染測試
helm template test . --values values.yaml | less

# 驗證指令碼
./verify.sh
```

### 步驟 4：部署

#### 方法 1：使用部署指令碼（推薦）
```bash
# 部署到預設命名空間
./deploy.sh

# 或指定環境
NAMESPACE=monitoring VALUES_FILE=values-prod.yaml ./deploy.sh
```

#### 方法 2：使用 Helm 命令
```bash
helm upgrade --install cli-monitor . \
    --namespace default \
    --create-namespace \
    --values values.yaml \
    --wait \
    --timeout 5m
```

#### Helm Install 實際執行流程

當執行 `helm install` 時，以下是實際發生的事情：

```
Helm Install 命令
    ↓
步驟 1: Helm 創建 Kubernetes 資源
    ├─ ConfigMap: cli-monitor-scripts（包含 bash hooks script）
    ├─ ServiceAccount: cli-monitor
    └─ DaemonSet: cli-monitor（每個節點一個 Pod）
    ↓
步驟 2: DaemonSet 在每個節點啟動 Pod
    Node: inteladminrack02
      ↓
    Pod: cli-monitor-xxxxx 啟動
      ↓
    InitContainer "setup" 開始執行
    ↓
步驟 3: InitContainer 安裝元件到主機
    ├─ 複製 bash hooks: /host/etc/profile.d/cli_monitor.sh ✅
    ├─ 安裝 jq: apt-get install jq（寫入主機）✅
    ├─ 建立目錄: mkdir -p /host/var/log/cli_commands（權限 1777）✅
    └─ 下載 kafka-python: pip install 到 emptyDir volume
    ↓
步驟 4: Monitor 容器開始運作
    ├─ 使用主機 Python: /host/usr/bin/python3
    ├─ 載入 kafka-python: 從 emptyDir volume（PYTHONPATH）
    ├─ 監控目錄: /var/log/cli_commands/
    └─ 傳送到 Kafka: kafka.kafka:9092
    ↓
步驟 5: 使用者下次登入時自動啟用
    ssh intel@inteladminrack02
      ↓
    bash 讀取 /etc/profile.d/*.sh
      ↓
    cli_monitor.sh 被自動載入
      ↓
    DEBUG trap 和 PROMPT_COMMAND 啟用 ✅
    監控開始運作
```

**關鍵點**：
- ✅ **Bash hooks** - 安裝在**主機**上（持久化，即使 Pod 刪除仍存在）
- ✅ **jq** - 安裝在**主機**上（bash hooks 需要使用）
- ✅ **日誌目錄** - 建立在**主機**上（用戶命令寫入位置）
- ⚠️ **kafka-python** - 安裝在**容器 volume**（隔離環境，Pod 重啟會重裝）
- ⚠️ **Monitor 容器** - 使用**主機 Python** + **容器 kafka-python**（混合模式）

**重要提醒**：
```bash
# 即使執行 helm uninstall，主機上的檔案仍會保留
helm uninstall cli-monitor -n default

# 需要手動清理主機上的檔案
ssh intel@inteladminrack02
sudo rm /etc/profile.d/cli_monitor.sh
sudo rm -rf /var/log/cli_commands/
```

### 步驟 5：驗證部署

```bash
# 1. 檢查 Helm Release
helm list -n default

# 輸出:
# NAME         NAMESPACE  REVISION  STATUS    CHART            
# cli-monitor  default    1         deployed  cli-monitor-0.1.0

# 2. 檢查 DaemonSet
kubectl get daemonset cli-monitor -n default

# 輸出:
# NAME          DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
# cli-monitor   4         4         4       4            4

# 3. 檢查 Pod 分佈
kubectl get pods -n default -l app.kubernetes.io/name=cli-monitor -o wide

# 輸出:
# NAME                READY   STATUS    RESTARTS   AGE   NODE
# cli-monitor-xxxxx   1/1     Running   0          2m    inteladminrack02
# cli-monitor-yyyyy   1/1     Running   0          2m    inteladminrack03
# cli-monitor-zzzzz   1/1     Running   0          2m    inteladminrack04
# cli-monitor-wwwww   1/1     Running   0          2m    inteladminrack05

# 4. 檢查 ConfigMap
kubectl get configmap cli-monitor-scripts -n default
kubectl get configmap cli-monitor-scripts -n default -o yaml | grep -A5 "cli_interceptor.sh"

# 5. 檢視 Init 容器日誌
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c setup | head -20

# 輸出:
# ==> Setting up host for CLI monitoring
#   - Installing kafka-python...
#   - Installing jq on host...
#   - Creating log directory: /var/log/cli_commands
#   - Installing bash hook to /etc/profile.d/
# ==> Setup complete

# 6. 檢視 Monitor 容器日誌
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor --tail=20

# 輸出:
# ✓ Connected to Kafka: ['kafka.kafka:9092']
# ✓ Topic: cli_cmd
# ============================================================
# CLI Monitor (DaemonSet)
# Node: inteladminrack02
# ============================================================
# 2026-01-14 06:20:37,420 - INFO - ✓ [inteladminrack02] root@intelINFRA02: kubectl get pods... -> offset 2517
```

---

## 驗證測試

### 測試 1：檢查主機配置

```bash
# SSH 到任意節點
ssh intel@inteladminrack02

# 1. 檢查 bash hook 檔案
ls -l /etc/profile.d/cli_monitor.sh
# -rw-r--r-- 1 root root 3165 Jan 14 14:28 /etc/profile.d/cli_monitor.sh

# 2. 檢查日誌目錄
ls -ld /var/log/cli_commands/
# drwxrwxrwt 2 root root 4096 Jan 14 14:28 /var/log/cli_commands/

# 3. 檢查 jq
which jq
jq --version
```

### 測試 2：啟動新 Shell 並驗證

```bash
# 啟動新的登入 shell
bash --login

# 檢查監控是否啟用
echo $CLI_MONITOR_ACTIVE
# 輸出: 1

# 執行測試命令
date
whoami
hostname
pwd
ls -la

# 等待幾秒後檢查日誌檔案
ls -lt /var/log/cli_commands/*.json | head -5

# 檢視最新命令記錄
cat /var/log/cli_commands/command-*.json | tail -1 | jq .
```

### 測試 3：驗證 Kafka 資料

```bash
# 回到 rack02（kubectl 可用的節點）
exit
exit

# 檢視 monitor 日誌中的 Kafka offset
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor | grep offset | tail -10

# 輸出範例:
# 2026-01-14 06:32:15,123 - INFO - ✓ [inteladminrack02] intel@intelINFRA02: date... -> offset 2561
# 2026-01-14 06:32:15,456 - INFO - ✓ [inteladminrack02] intel@intelINFRA02: whoami... -> offset 2562
# 2026-01-14 06:32:15,789 - INFO - ✓ [inteladminrack02] intel@intelINFRA02: hostname... -> offset 2563

# 驗證不同節點的資料
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor | grep intelINFRA03 | tail -5
```

### 測試 4：多節點測試

```bash
# 在不同節點上執行命令
for node in inteladminrack02 inteladminrack03 inteladminrack04 inteladminrack05; do
    echo "=== Testing $node ==="
    ssh intel@$node "bash --login -c 'echo Testing from $node; date; whoami'"
done

# 檢視所有節點的資料
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor | grep "Testing from" | tail -10
```

### 測試 5：Kafka Consumer 驗證

```bash
# 使用 Python 指令碼消費 Kafka 訊息
cat > /tmp/test_kafka_consumer.py << 'EOF'
from kafka import KafkaConsumer
import json

consumer = KafkaConsumer(
    'cli_cmd',
    bootstrap_servers=['kafka.kafka:9092'],
    value_deserializer=lambda m: json.loads(m.decode('utf-8')),
    auto_offset_reset='latest',
    enable_auto_commit=False
)

print("Waiting for messages... (Ctrl+C to exit)")
for message in consumer:
    data = message.value
    print(f"\n[{data['timestamp']}] {data['user']}@{data['hostname']}:")
    print(f"  Command: {data['command']}")
    print(f"  Exit Code: {data['exit_code']}")
    print(f"  Duration: {data['duration_ms']}ms")
    print(f"  Offset: {message.offset}")
EOF

python3 /tmp/test_kafka_consumer.py
```

---

## 日常使用

### 檢視即時日誌

```bash
# 即時監控所有節點的命令
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor -f

# 只看特定節點
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor -f | grep inteladminrack03

# 只看特定使用者
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor -f | grep "intel@"
```

### 查詢歷史命令

```bash
# 檢視最近的 100 條命令
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor --tail=100

# 搜尋特定命令
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor | grep "docker"

# 檢視特定時間段（需要時間戳記）
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor \
    --since-time="2026-01-14T06:00:00Z"
```

### 統計資訊

```bash
# 統計每個節點的命令數
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor | \
    grep "✓ \[" | \
    awk -F'[][]' '{print $2}' | \
    sort | uniq -c | sort -rn

# 統計每個使用者的命令數
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor | \
    grep "✓ \[" | \
    awk -F'@' '{print $2}' | \
    awk '{print $1}' | \
    cut -d':' -f1 | \
    sort | uniq -c | sort -rn
```

### 匯出資料

```bash
# 匯出最近的命令到檔案
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor > /tmp/cli_commands_$(date +%Y%m%d).log

# 匯出並壓縮
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor | gzip > /tmp/cli_commands_$(date +%Y%m%d).log.gz
```

---

## 故障排查

### 問題 1：Pod 無法啟動

#### 症狀
```bash
kubectl get pods -n default -l app.kubernetes.io/name=cli-monitor
# NAME                READY   STATUS             RESTARTS   AGE
# cli-monitor-xxxxx   0/1     CrashLoopBackOff   5          3m
```

#### 排查步驟
```bash
# 1. 檢視 Pod 事件
kubectl describe pod -n default -l app.kubernetes.io/name=cli-monitor

# 2. 檢視 Init 容器日誌
kubectl logs -n default <pod-name> -c setup

# 3. 檢視 Monitor 容器日誌
kubectl logs -n default <pod-name> -c monitor
```

#### 常見原因
- **網路問題** - 無法下載 kafka-python
  - 解決：檢查代理配置 `http_proxy`, `https_proxy`
- **權限問題** - 無法寫入主機檔案系統
  - 解決：確認 `securityContext.privileged: true`
- **映像問題** - 無法拉取 Python 映像
  - 解決：檢查映像倉庫存取權限

### 問題 2：命令未被捕獲

#### 症狀
```bash
# 執行命令但監控日誌中沒有資料
date
whoami
```

#### 排查步驟
```bash
# 1. 檢查 bash hook 是否安裝
ls -l /etc/profile.d/cli_monitor.sh

# 2. 檢查是否在互動式 shell
echo $-
# 應該包含 'i' (interactive)

# 3. 檢查監控變數
echo $CLI_MONITOR_ACTIVE
# 應該輸出 1

# 4. 啟動新 shell
bash --login

# 5. 檢查日誌檔案
ls -lt /var/log/cli_commands/*.json | head -5

# 6. 檢查日誌檔案權限
ls -ld /var/log/cli_commands/
# drwxrwxrwt (1777)
```

#### 常見原因
- **非互動式 shell** - cron、指令碼不會載入 profile.d
  - 解決：只監控互動式 shell（設計如此）
- **未啟動新 shell** - 已有 shell 不會自動載入
  - 解決：`bash --login` 或重新登入
- **其他 shell** - zsh、fish 等不支援
  - 解決：切換到 bash

### 問題 3：Kafka 連線失敗

#### 症狀
```bash
kubectl logs -n default cli-monitor-xxxxx -c monitor
# ERROR - Failed to connect to Kafka
# kafka.errors.NoBrokersAvailable
```

#### 排查步驟
```bash
# 1. 檢查 Kafka Service
kubectl get svc -n kafka | grep kafka
kubectl get endpoints -n kafka kafka

# 2. 檢查 Kafka broker 配置
kubectl get configmap cli-monitor-scripts -n default -o yaml | grep KAFKA

# 3. 測試 Kafka 連線
kubectl run kafka-test --rm -it --restart=Never --image=python:3.11-slim -- bash
# 在容器內:
pip install kafka-python
python3 << 'EOF'
from kafka import KafkaProducer
producer = KafkaProducer(bootstrap_servers=['kafka.kafka:9092'])
print("✓ Connected to Kafka")
EOF

# 4. 檢查 DNS 解析
kubectl run dnsutils --rm -it --restart=Never --image=busybox -- nslookup kafka.kafka
```

#### 常見原因
- **Service 不存在** - Kafka 未部署
  - 解決：部署 Kafka 或修改 broker 位址
- **DNS 解析失敗** - 跨命名空間存取
  - 解決：使用完整 DNS `kafka.kafka.svc.cluster.local`
- **Topic 不存在** - 需要預先建立
  - 解決：Kafka 自動建立 或手動建立 topic

### 問題 4：日誌檔案堆積

#### 症狀
```bash
df -h /var/log/cli_commands/
# /dev/sda1  50G  45G  5G  90% /var/log/cli_commands
```

#### 排查步驟
```bash
# 1. 檢查檔案數量
find /var/log/cli_commands/ -name "*.json" | wc -l

# 2. 檢查自動清理功能
kubectl logs -n default cli-monitor-xxxxx -c monitor | grep "clean"

# 3. 手動清理舊檔案
find /var/log/cli_commands/ -name "*.json" -mtime +1 -delete
```

#### 解決方案
- Monitor 自動清理 24 小時以上的檔案
- 如果清理失敗，手動執行清理命令
- 調整採集間隔 `collectionInterval` 減少檔案數量

### 問題 5：資源使用過高

#### 症狀
```bash
kubectl top pod -n default -l app.kubernetes.io/name=cli-monitor
# NAME                CPU     MEMORY
# cli-monitor-xxxxx   250m    200Mi  # 超過限制
```

#### 排查步驟
```bash
# 1. 檢查命令捕獲頻率
kubectl logs -n default cli-monitor-xxxxx -c monitor | grep offset | tail -20

# 2. 檢查日誌檔案大小
du -sh /var/log/cli_commands/

# 3. 調整資源限制
# 編輯 values.yaml
resources:
  limits:
    cpu: 500m
    memory: 256Mi
```

---

## 配置說明

### values.yaml 完整配置

```yaml
# Kafka 配置
kafka:
  brokers:
    - "kafka.kafka:9092"      # Kafka Service DNS（推薦）
    # - "10.250.63.94:9092"   # 或使用 ClusterIP
  topic: "cli_cmd"            # Kafka 主題名稱

# 映像配置
image:
  repository: python
  tag: "3.11-slim"
  pullPolicy: IfNotPresent

# ServiceAccount
serviceAccount:
  create: true
  annotations: {}
  name: ""

# 主機存取權限
hostNetwork: true
hostPID: true
hostIPC: true

# 安全性內容
securityContext:
  privileged: true

# 資源限制
resources:
  limits:
    cpu: 200m
    memory: 128Mi
  requests:
    cpu: 50m
    memory: 64Mi

# 節點選擇器
nodeSelector: {}
# nodeSelector:
#   kubernetes.io/hostname: inteladminrack02

# 容忍度
tolerations:
  - operator: Exists

# CLI 日誌目錄
cliLogDir: "/var/log/cli_commands"

# 採集間隔（秒）
collectionInterval: 2

# 除錯模式
debug: false
```

### 環境特定配置

#### 開發環境 (values-dev.yaml)
```yaml
kafka:
  brokers:
    - "kafka.kafka:9092"
  topic: "cli_cmd_dev"

collectionInterval: 5  # 慢一點
debug: true            # 啟用除錯日誌

resources:
  limits:
    memory: 128Mi
  requests:
    memory: 64Mi
```

#### 生產環境 (values-prod.yaml)
```yaml
kafka:
  brokers:
    - "kafka-1.kafka:9092"
    - "kafka-2.kafka:9092"
    - "kafka-3.kafka:9092"
  topic: "cli_cmd_prod"

collectionInterval: 1  # 更快
debug: false

nodeSelector:
  monitoring: "enabled"  # 只監控特定節點

resources:
  limits:
    cpu: 500m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi
```

---

## 進階功能

### 1. 過濾敏感命令

編輯 `templates/configmap.yaml` 中的 `cli_interceptor.sh`：

```bash
_cli_preexec() {
    # 過濾密碼相關命令
    if [[ "$BASH_COMMAND" =~ (password|passwd|secret|token|key) ]]; then
        return 0
    fi
    
    # 過濾特定命令
    if [[ "$BASH_COMMAND" =~ ^(mysql|psql|vault) ]]; then
        return 0
    fi
    
    # 原有邏輯...
}
```

### 2. 自訂 Kafka Topic

```yaml
# values-custom.yaml
kafka:
  topic: "cli_cmd_{{ .Release.Namespace }}_{{ .Values.environment }}"

environment: "production"
```

### 3. 新增自訂標籤

修改 `templates/configmap.yaml` 中的 `monitor.py`：

```python
def send_to_kafka(self, message):
    # 新增自訂欄位
    message['environment'] = os.getenv('ENVIRONMENT', 'production')
    message['cluster'] = os.getenv('CLUSTER_NAME', 'cluster-01')
    message['datacenter'] = 'dc-001'
    
    self.producer.send(self.kafka_topic, value=message)
```

### 4. 多 Kafka 叢集

```yaml
# values-multi.yaml
kafka:
  primary:
    brokers: ["kafka-1:9092"]
    topic: "cli_cmd_primary"
  backup:
    brokers: ["kafka-2:9092"]
    topic: "cli_cmd_backup"
```

### 5. 告警整合

建立 Consumer 監控異常命令：

```python
# alert_consumer.py
from kafka import KafkaConsumer
import json
import requests

consumer = KafkaConsumer('cli_cmd', bootstrap_servers=['kafka.kafka:9092'])

ALERT_COMMANDS = ['rm -rf', 'dd if=', 'mkfs', 'fdisk']
WEBHOOK_URL = "https://alerts.example.com/webhook"

for message in consumer:
    data = json.loads(message.value)
    
    # 檢查危險命令
    for cmd in ALERT_COMMANDS:
        if cmd in data['command']:
            alert = {
                'severity': 'HIGH',
                'user': data['user'],
                'hostname': data['hostname'],
                'command': data['command'],
                'timestamp': data['timestamp']
            }
            requests.post(WEBHOOK_URL, json=alert)
            break
```

### 6. 效能最佳化

```yaml
# 批次傳送
kafka:
  batch_size: 16384
  linger_ms: 10
  compression_type: "gzip"

# 減少日誌保留
cliLogRetentionHours: 12  # 12 小時

# 非同步清理
cleanupInterval: 1800  # 30 分鐘
```

---

## 附錄

### A. 訊息格式

```json
{
  "timestamp": "2026-01-14T06:32:15.123456Z",
  "hostname": "intelINFRA02",
  "k8s_node": "inteladminrack02",
  "user": "intel",
  "command": "ls -la /tmp",
  "exit_code": 0,
  "duration_ms": 23,
  "working_dir": "/home/intel",
  "output": "",
  "pid": 12345,
  "ppid": 12344,
  "capture_method": "bash-hook",
  "monitor_type": "daemonset",
  "monitor_version": "daemonset-v1"
}
```

### B. 檔案結構

```
/home/intel/cli_cmd/
├── k8s/
│   └── charts/
│       └── cli-monitor/
│           ├── Chart.yaml                # Chart 元資料
│           ├── values.yaml               # 預設配置
│           ├── values-dev.yaml           # 開發配置
│           ├── values-prod.yaml          # 生產配置
│           ├── templates/
│           │   ├── _helpers.tpl          # 範本函數
│           │   ├── serviceaccount.yaml   # ServiceAccount
│           │   ├── configmap.yaml        # 指令碼 ConfigMap
│           │   └── daemonset.yaml        # DaemonSet 定義
│           ├── deploy.sh                 # 部署指令碼
│           ├── undeploy.sh               # 卸載指令碼
│           ├── verify.sh                 # 驗證指令碼
│           ├── README.md                 # Chart 說明
│           ├── DEPLOY_GUIDE.md           # 部署指南
│           ├── PROJECT_SUMMARY.md        # 專案總結
│           └── QUICK_REFERENCE.txt       # 快速參考
├── cli_interceptor.sh                    # Bash hooks 指令碼
├── host_monitor_v2.py                    # 監控指令碼（獨立版本）
└── CLI_MONITOR_完整流程.md               # 本文件
```

### C. 常用命令清單

```bash
# === 部署相關 ===
helm list -n default
helm upgrade --install cli-monitor . -n default --values values.yaml
helm uninstall cli-monitor -n default

# === 狀態檢查 ===
kubectl get daemonset cli-monitor -n default
kubectl get pods -n default -l app.kubernetes.io/name=cli-monitor
kubectl top pod -n default -l app.kubernetes.io/name=cli-monitor

# === 日誌檢視 ===
kubectl logs -n default -l app.kubernetes.io/name=cli-monitor -c monitor -f
kubectl logs -n default <pod-name> -c setup
kubectl logs -n default <pod-name> -c monitor --tail=100

# === 故障排查 ===
kubectl describe pod -n default <pod-name>
kubectl exec -n default <pod-name> -c monitor -- env
kubectl exec -n default <pod-name> -c monitor -- ls -la /host/etc/profile.d/

# === 清理 ===
helm uninstall cli-monitor -n default
kubectl delete pods -n default -l app.kubernetes.io/name=cli-monitor
```

### D. 參考資源

- **Helm 文件**: https://helm.sh/docs/
- **Kubernetes DaemonSet**: https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/
- **kafka-python**: https://kafka-python.readthedocs.io/
- **Bash 參考**: https://www.gnu.org/software/bash/manual/
- **專案參考**: /home/intel/crashdump/CSE_Cluster_Infra/oob/bmc-crashdump-collector-master/

---

## 總結

### 成功指標
- ✅ 4 個節點全部部署成功
- ✅ 所有節點命令正常捕獲
- ✅ Kafka 資料流正常（offset 持續增長）
- ✅ 使用者無需手動配置
- ✅ 資源使用在限制內

### 維護建議
1. **定期檢查** - 每週檢視日誌和資源使用
2. **定期更新** - 跟隨 Kafka、Kubernetes 版本升級
3. **備份配置** - 儲存 values.yaml 到版本控制
4. **監控告警** - 設定 Kafka 消費延遲告警
5. **文件更新** - 記錄所有配置變更

### 下一步
- [ ] 設定 Grafana 儀表板視覺化命令統計
- [ ] 建立 Kibana 索引分析命令模式
- [ ] 實現即時告警（危險命令偵測）
- [ ] 擴充到更多叢集
- [ ] 增加命令輸出捕獲（如果需要）

---

**文件版本**: 1.0  
**最後更新**: 2026-01-14  
**維護者**: Infrastructure Team  
**聯絡方式**: infra@example.com
