# Slurm 多節點測試指南

## 概述

Slurm 原本就是設計用來管理多台機器（節點）的叢集系統。您可以輕鬆地在不同機器上分配和執行測試作業。

## 📡 Slurm 叢集架構

```
              ┌─────────────────────────────┐
              │  Slurm 控制節點 (Master)     │
              │  - slurmctld (排程器)       │
              │  - slurmdbd (資料庫)        │
              └──────────┬──────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
   ┌────▼────┐      ┌───▼────┐      ┌───▼────┐
   │ 節點 1   │      │ 節點 2  │      │ 節點 3  │
   │ slurmd  │      │ slurmd │      │ slurmd │
   │計算節點  │      │計算節點 │      │計算節點 │
   └─────────┘      └────────┘      └────────┘
```

## 🎯 多節點測試方式

### 1. 指定節點數量

在 `.sbatch` 檔案中使用 `--nodes` 參數：

```bash
#!/bin/bash
#SBATCH --nodes=3              # 使用 3 個節點
#SBATCH --ntasks-per-node=4    # 每個節點 4 個任務
#SBATCH --cpus-per-task=2      # 每個任務 2 個 CPU

# 這將在 3 台機器上總共執行 12 個任務
srun hostname
```

### 2. 指定特定節點

```bash
#!/bin/bash
#SBATCH --nodelist=node01,node02,node03   # 指定特定節點
# 或
#SBATCH --exclude=node04                   # 排除特定節點
```

### 3. 按節點特性選擇

```bash
#!/bin/bash
#SBATCH --constraint=gpu       # 選擇有 GPU 的節點
#SBATCH --constraint=highmem   # 選擇高記憶體節點
```

## 📝 多節點測試範例

### 範例 1: 跨節點 CPU 測試

創建 `jobs/test_multi_node_cpu.sbatch`：

```bash
#!/bin/bash
#SBATCH --job-name=multi_cpu
#SBATCH --nodes=4                  # 4 個節點
#SBATCH --ntasks=16                # 總共 16 個任務
#SBATCH --time=00:10:00
#SBATCH --output=results/logs/multi_cpu_%j.out

echo "========================================="
echo "多節點 CPU 測試"
echo "========================================="
echo "節點數: $SLURM_JOB_NUM_NODES"
echo "節點列表: $SLURM_JOB_NODELIST"
echo "總任務數: $SLURM_NTASKS"
echo ""

# 在所有節點上執行 hostname
echo "正在檢查所有節點..."
srun hostname | sort | uniq -c

echo ""
echo "在每個節點上執行壓力測試..."
srun bash -c '
    echo "節點 $(hostname) - CPU 測試開始"
    stress-ng --cpu 4 --timeout 30s --metrics-brief
    echo "節點 $(hostname) - CPU 測試完成"
'
```

### 範例 2: 節點間網路測試

```bash
#!/bin/bash
#SBATCH --job-name=network_test
#SBATCH --nodes=2
#SBATCH --ntasks=2
#SBATCH --time=00:05:00

echo "節點間網路效能測試"

# 獲取節點列表
nodes=($(scontrol show hostname $SLURM_JOB_NODELIST))

echo "測試節點: ${nodes[0]} 到 ${nodes[1]}"

# 在第一個節點啟動 iperf3 伺服器
srun --nodes=1 --nodelist=${nodes[0]} iperf3 -s -D

sleep 2

# 在第二個節點執行客戶端測試
srun --nodes=1 --nodelist=${nodes[1]} iperf3 -c ${nodes[0]} -t 10
```

### 範例 3: 分散式記憶體測試

```bash
#!/bin/bash
#SBATCH --job-name=dist_memory
#SBATCH --nodes=3
#SBATCH --ntasks-per-node=1
#SBATCH --mem=8G
#SBATCH --time=00:08:00

echo "分散式記憶體測試"

# 在每個節點上獨立執行記憶體測試
srun bash -c '
    NODE=$(hostname)
    echo "[$NODE] 開始記憶體測試"
    
    # 記憶體分配測試
    python3 << EOF
import numpy as np
import socket
print(f"[{socket.gethostname()}] 分配 1GB 記憶體...")
arr = np.zeros((1024, 1024, 128), dtype=np.float64)
print(f"[{socket.gethostname()}] 記憶體測試完成")
EOF
    
    echo "[$NODE] 測試完成"
'
```

## 🔍 檢查節點狀態

### 查看可用節點

```bash
# 顯示所有節點
sinfo

# 顯示節點詳細資訊
sinfo -N -l

# 查看特定節點
scontrol show node node01
```

### 節點狀態說明

| 狀態 | 說明 |
|------|------|
| idle | 閒置，可接受作業 |
| alloc | 已分配，正在執行作業 |
| mix | 部分 CPU 被使用 |
| down | 節點離線 |
| drain | 節點正在排空，不接受新作業 |

## 🚀 實際使用情境

### 情境 1: 測試 5 台不同的伺服器

```bash
# 提交作業到 5 個節點
sbatch --nodes=5 jobs/test_cpu.sbatch

# 查看作業在哪些節點執行
squeue -j <job_id> -o "%.18i %.9P %.8j %.8u %.2t %.10M %.6D %R"
```

### 情境 2: 針對特定品牌或型號的機器測試

```bash
# 假設您有 Dell 和 HP 兩種伺服器
# 先用 constraint 標記節點（需要管理員權限）

# 只在 Dell 伺服器上測試
sbatch --constraint=dell jobs/test_cpu.sbatch

# 只在 HP 伺服器上測試
sbatch --constraint=hp jobs/test_cpu.sbatch
```

### 情境 3: 同時測試所有節點的 GPU

```bash
#!/bin/bash
#SBATCH --nodes=4
#SBATCH --gres=gpu:1           # 每個節點 1 個 GPU
#SBATCH --time=00:15:00

# 在所有節點上執行 GPU 測試
srun nvidia-smi
srun python3 gpu_benchmark.py
```

## 📊 收集多節點測試結果

修改收集腳本以識別不同節點的結果：

```bash
#!/bin/bash
# 分析哪些節點執行了測試

for log in results/logs/*.out; do
    echo "分析: $log"
    echo "使用的節點:"
    grep -o "Node:.*" "$log" || grep "SLURM_JOB_NODELIST" "$log"
    echo "---"
done
```

## 🔧 設定建議

### 1. 確保節點間可以互相通訊

```bash
# 從控制節點測試 SSH 連線
for node in node01 node02 node03; do
    echo "測試 $node..."
    ssh $node "hostname && date"
done
```

### 2. 確保時間同步

```bash
# 所有節點應使用 NTP 同步時間
sudo systemctl status chronyd  # 或 ntp
```

### 3. 共享檔案系統

建議使用 NFS 或其他共享檔案系統：
- 測試腳本位置應該在所有節點都能存取
- 結果目錄應該共享，方便收集

```bash
# 在控制節點設定 NFS 共享（範例）
# /etc/exports
/home/shared *(rw,sync,no_subtree_check)

# 在計算節點掛載
sudo mount control-node:/home/shared /home/shared
```

## 💡 最佳實踐

1. **小規模測試先行**
   ```bash
   # 先用 2 個節點測試
   sbatch --nodes=2 jobs/test_cpu.sbatch
   ```

2. **使用節點陣列批次測試**
   ```bash
   # 測試節點 01-10
   sbatch --array=1-10 jobs/per_node_test.sbatch
   ```

3. **監控所有節點**
   ```bash
   # 持續監控所有節點狀態
   watch -n 5 'sinfo -N'
   ```

4. **記錄節點資訊**
   在測試腳本中記錄：
   ```bash
   echo "執行節點: $(hostname)"
   echo "節點 IP: $(hostname -I)"
   echo "CPU 資訊: $(lscpu | grep 'Model name')"
   echo "記憶體: $(free -h | grep Mem)"
   ```

## 🎯 總結

Slurm 完全支援多節點測試：
- ✅ 可以指定任意數量的節點
- ✅ 可以選擇特定節點或節點群組
- ✅ 支援分散式並行運算
- ✅ 自動管理資源分配
- ✅ 適合大規模叢集測試

多節點測試是 Slurm 的核心功能，非常適合用於：
- 伺服器驗收測試
- 叢集效能評估
- 網路效能測試
- 分散式應用程式測試
- 壓力測試和穩定性測試
