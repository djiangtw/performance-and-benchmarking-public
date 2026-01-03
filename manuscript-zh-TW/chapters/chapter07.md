# 第七章：System-Level Benchmarks

**Part II: 工具篇**

---

> "The best benchmark is the actual workload."
> — Anonymous sysadmin

## 那個「新伺服器比較慢」的工單

「這台新伺服器有問題，比舊的慢。」

這是我收到的 trouble ticket。一台剛上架的伺服器，CPU 更快、記憶體更大、SSD 更新，但用戶抱怨「感覺比較慢」。

「感覺」是個很難 debug 的問題。

我跑了 CPU benchmark——新伺服器快 40%。Memory benchmark——快 30%。Disk I/O——快 3 倍。每個單項測試都顯示新伺服器更快。

但用戶堅持：「就是比較慢。」

最後我發現問題：網路延遲。新伺服器在不同的機架，到資料庫的 latency 多了 2ms。對於這個 database-heavy 的應用，每個 request 要存取資料庫幾十次，累積起來就是明顯的延遲。

這就是為什麼我們需要 system-level benchmarks——單獨測量 CPU、memory、disk 不夠，要測量整個系統如何協同工作。

## Micro-benchmarks vs System-level Benchmarks

讓我們先釐清這兩種 benchmark 的差異：

| 類型 | 測量目標 | 例子 |
|------|----------|------|
| Micro-benchmark | 單一元件 | CoreMark (CPU), STREAM (memory) |
| System-level | 整體系統 | UnixBench, Sysbench, Phoronix |

**Micro-benchmark 的問題**：

```text
CPU score:     100 points
Memory score:  100 points
Disk score:    100 points
─────────────────────────
System score:  ???

（不是 300，可能是 50）
```

系統效能不是各元件效能的簡單加總。瓶頸可能在任何地方——CPU、memory、disk、network、甚至 OS kernel。

## UnixBench：經典的系統 Benchmark

UnixBench 是最古老的系統 benchmark 之一，1984 年首次發布。雖然老舊，但它測量的基本概念仍然重要。

### UnixBench 測試項目

```text
Dhrystone            CPU 整數運算
Whetstone            CPU 浮點運算
Execl Throughput     Process creation (execl)
File Copy            Disk I/O
Pipe Throughput      IPC 效能
Pipe-based Switching Context switch
Process Creation     fork() 效能
Shell Scripts        Shell script 執行
System Call          syscall overhead
```

### 執行 UnixBench

```bash
# 下載和編譯
git clone https://github.com/kdlucas/byte-unixbench.git
cd byte-unixbench/UnixBench
make

# 執行（單執行緒和多執行緒）
./Run
```

### 典型輸出

```text
========================================================================
   BYTE UNIX Benchmarks (Version 5.1.3)

   System: myserver
   OS: GNU/Linux -- 5.15.0-generic -- #1 SMP
   Machine: x86_64 (x86_64)
   CPU: Intel(R) Xeon(R) Gold 6248 CPU @ 2.50GHz

------------------------------------------------------------------------
Benchmark Run: Wed Dec 18 2024 10:00:00

1 parallel copy of tests:

Dhrystone 2 using register variables    45000000.0 lps   (10.0 s, 7 samples)
Double-Precision Whetstone               8500.0 MWIPS (10.0 s, 7 samples)
Execl Throughput                         5000.0 lps   (30.0 s, 2 samples)
File Copy 1024 bufsize 2000 maxblocks  900000.0 KBps  (30.0 s, 2 samples)
...

System Benchmarks Index Values:

                                          BASELINE       RESULT    INDEX
Dhrystone 2 using register variables      116700.0   45000000.0   3855.8
Double-Precision Whetstone                    55.0       8500.0   1545.5
...
                                                       ========
System Benchmarks Index Score:                           2150.3
```

### UnixBench 的限制

1. **太老舊** — 很多測試設計於 1980-90 年代
2. **不代表現代 workload** — 沒有 web server、database 等測試
3. **Index 計算有爭議** — 幾何平均可能隱藏個別弱點
4. **單機限制** — 不測試網路效能

## Sysbench：更現代的選擇

Sysbench 是一個更現代的 benchmark 工具，特別適合測試資料庫伺服器。

### Sysbench 測試類型

```bash
# CPU 測試
sysbench cpu --cpu-max-prime=20000 run

# Memory 測試
sysbench memory --memory-block-size=1K --memory-total-size=10G run

# Disk I/O 測試
sysbench fileio --file-total-size=10G prepare
sysbench fileio --file-total-size=10G --file-test-mode=rndrw run
sysbench fileio --file-total-size=10G cleanup

# MySQL 測試
sysbench oltp_read_write --mysql-host=localhost --mysql-user=root \
    --mysql-db=test --tables=10 --table-size=100000 prepare
sysbench oltp_read_write --mysql-host=localhost --mysql-user=root \
    --mysql-db=test --tables=10 --table-size=100000 --threads=16 run
```

### Sysbench CPU 測試解析

```bash
sysbench cpu --cpu-max-prime=20000 --threads=4 run
```

```text
CPU speed:
    events per second:  4523.45

General statistics:
    total time:                          10.0021s
    total number of events:              45238

Latency (ms):
         min:                                    0.85
         avg:                                    0.88
         max:                                    3.21
         95th percentile:                        0.92
         sum:                                39876.54

Threads fairness:
    events (avg/stddev):           11309.5000/23.45
    execution time (avg/stddev):   9.9691/0.00
```

這告訴你什麼？

- **events per second**: 每秒可以完成多少次質數計算
- **Latency**: 每次操作的延遲分布（min/avg/max/95th percentile）
- **Threads fairness**: 多執行緒的負載平衡

### Sysbench 的優點

1. **Database-ready** — 內建 MySQL/PostgreSQL 支援
2. **Scriptable** — 可以寫自定義的 Lua 腳本
3. **Modern metrics** — 提供 latency percentiles
4. **Active maintenance** — 持續更新

## Phoronix Test Suite：最全面的選擇

Phoronix Test Suite (PTS) 是目前最全面的開源 benchmark 套件，包含數百個測試。

### 安裝 Phoronix Test Suite

```bash
# Ubuntu/Debian
sudo apt install phoronix-test-suite

# 或從官網下載
wget https://phoronix-test-suite.com/releases/phoronix-test-suite-10.8.4.tar.gz
tar xvf phoronix-test-suite-10.8.4.tar.gz
cd phoronix-test-suite
sudo ./install-sh
```

### 常用命令

```bash
# 列出所有可用測試
phoronix-test-suite list-available-tests

# 安裝測試
phoronix-test-suite install pts/compress-7zip

# 執行單一測試
phoronix-test-suite run pts/compress-7zip

# 執行測試套件
phoronix-test-suite run pts/disk

# 比較兩次結果
phoronix-test-suite merge-results result1 result2
```

### 常用測試套件

| Suite | 內容 |
|-------|------|
| pts/disk | Disk I/O (fio, iozone, bonnie++) |
| pts/cpu | CPU (compress, encode, compile) |
| pts/memory | Memory bandwidth and latency |
| pts/network | Network throughput |
| pts/compilation | Kernel compile, GCC compile |

### 執行範例

```bash
$ phoronix-test-suite run pts/compress-7zip

    Phoronix Test Suite v10.8.4

    7-Zip Compression 16.02

    Test: Compression Rating

    Processor: Intel Core i7-10700 @ 4.80GHz (8 Cores / 16 Threads)
    Memory: 32GB DDR4-3200
    OS: Ubuntu 22.04

    Compression Rating:
        58234 MIPS

    Decompression Rating:
        71823 MIPS
```

### OpenBenchmarking.org 整合

Phoronix 的獨特功能是與 OpenBenchmarking.org 整合，你可以：

1. **上傳結果** — 分享到雲端
2. **比較結果** — 和其他用戶的結果比較
3. **追蹤歷史** — 觀察效能變化趨勢

```bash
# 上傳結果
phoronix-test-suite upload-result my-result

# 比較和公開結果
phoronix-test-suite compare-results-to-baseline my-result baseline-id
```

## 選擇正確的 System Benchmark

不同場景適合不同工具：

| 場景 | 推薦工具 | 原因 |
|------|----------|------|
| 快速系統健康檢查 | UnixBench | 簡單、快速、涵蓋基本項目 |
| Database server | Sysbench | 專門的 OLTP 測試 |
| 全面效能分析 | Phoronix | 數百個測試，可自訂 |
| CI/CD 自動化 | Sysbench + 自訂腳本 | Scriptable，易於整合 |
| 硬體選購決策 | Phoronix + 公開比較 | 大量公開數據 |

## 實務建議

### 1. 先定義「效能」

在跑 benchmark 之前，先問自己：

- 對這個系統來說，什麼是「效能」？
- 用戶關心的是 throughput 還是 latency？
- 哪個元件最可能是瓶頸？

### 2. 測試要模擬真實使用

```bash
# Bad: 單獨測試 CPU
sysbench cpu run

# Better: 模擬真實 database workload
sysbench oltp_read_write --tables=10 --table-size=1000000 \
    --threads=32 --time=300 run
```

### 3. 多次執行，報告統計

```bash
# 執行 5 次，取中位數
for i in {1..5}; do
    sysbench cpu run >> results.txt
done
```

### 4. 記錄完整環境

```bash
# 在 benchmark 前記錄環境
echo "=== System Info ===" > env.txt
uname -a >> env.txt
cat /proc/cpuinfo | grep "model name" | head -1 >> env.txt
free -h >> env.txt
df -h >> env.txt
```

## 回到那張工單

現在你知道為什麼單獨的 CPU/memory/disk benchmark 沒有發現問題了。真正的瓶頸是網路延遲，而這不在我跑的測試範圍內。

如果當時我用 Sysbench 的 OLTP 測試，直接測量「從應用到資料庫的完整路徑」，應該就能發現問題。

教訓：**選擇能代表真實 workload 的 benchmark**。

## Summary

System-level benchmarks 測量整體系統效能，而不是單一元件：

**工具選擇**

- UnixBench: 經典但老舊，適合快速檢查
- Sysbench: 現代、scriptable，適合 database workload
- Phoronix: 最全面，適合深度分析

**最佳實務**

- 先定義什麼是「效能」
- 選擇能代表真實 workload 的測試
- 多次執行，報告統計
- 記錄完整環境資訊

**常見陷阱**

- 單獨測試各元件，忽略系統整合
- 使用不代表真實 workload 的測試
- 只看單一指標，忽略 latency 分布

