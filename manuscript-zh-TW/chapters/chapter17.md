# 第十七章：Multi-core Performance

**Part V: 平行化與低階優化篇**

---

> "More threads doesn't always mean more performance."
> — Every performance engineer

## 讓它變慢的那個執行緒

一個團隊正在優化資料處理 pipeline。單執行緒版本每秒處理 100,000 筆記錄。「輕鬆獲勝，」他們想——只要在 8 個核心上平行化就好。

8 執行緒版本每秒處理... 60,000 筆記錄。

經過一週的調查，他們找到了罪魁禍首：**false sharing**。每個執行緒有自己的計數器變數，但所有計數器恰好被配置在同一個 cache line 上。任何執行緒的每次遞增都會使所有其他執行緒的 cache 失效。「平行」程式碼實際上被 cache coherence 流量序列化了。

在計數器之間加入 56 bytes 的 padding 後，效能達到每秒 750,000 筆記錄——是原來的 7.5 倍，終於符合預期。

## 平行化基礎

### Amdahl's Law：你無法突破的天花板

```text
加速比 = 1 / ((1-P) + P/N)

其中：
- P = 可平行化部分的比例
- N = 處理器數量
```

**殘酷的數學**：如果你的程式碼有 10% 是順序的（P = 0.9），無限處理器的最大加速比是 10 倍。用 8 核心，你得到 4.7 倍。用 64 核心，你得到 8.8 倍。

```text
加速比 vs 核心數 (P = 0.9):
     │
  10 │                    ─────────── 理論最大值
     │              ╱
   8 │         ╱
     │     ╱
   4 │  ╱
     │╱
   1 └────────────────────────────
     1    4    8   16   32   64  核心
```

### Gustafson's Law：擴展問題規模

Amdahl 假設固定問題規模。Gustafson 觀察到在實踐中，我們通常**隨硬體擴展問題規模**：

```text
Scaled Speedup = N + (1-N) × s

其中 s = 順序部分比例
```

如果你有 8 核心和 5% 順序工作，scaled speedup = 8 + (1-8) × 0.05 = 7.65 倍。

**關鍵洞察**：更大的問題通常有比例上更少的順序工作。

## 執行緒開銷

### 執行緒創建成本

| 操作 | 典型成本 |
|------|----------|
| 執行緒創建（OS） | 10-100 μs |
| Thread pool 任務分派 | 0.1-1 μs |
| Context switch | 1-10 μs |
| Mutex lock（無競爭） | 10-50 ns |
| Mutex lock（有競爭） | 1-100 μs |
| Atomic increment | 5-50 ns |

**經驗法則**：不要為短於 10-100 μs 的任務創建執行緒。使用 thread pool。

### Context Switch 開銷

當執行緒超過可用核心時，OS 必須 context switch。每次切換：

- 儲存/恢復暫存器
- 可能刷新 TLB 條目
- 用新執行緒的資料污染 cache

**症狀**：當執行緒數 >> 核心數時效能下降。

## 同步成本

### Lock Contention

```text
無競爭 lock：
Thread 1: [acquire]────[work]────[release]
                                          Thread 2: [acquire]────[work]────[release]

有競爭 lock：
Thread 1: [acquire]────[work]────[release]
Thread 2:          [spin/wait............][acquire]────[work]────[release]
                   ↑ 浪費的時間
```

**競爭擴展性差**：N 個執行緒競爭一個 lock，平均等待時間增長為 O(N)。

### Atomic Operations

Atomic 避免 lock 但不是免費的：

```cpp
std::atomic<int> counter;
counter++;  // 產生 LOCK XADD 指令
```

**成本**：每個 atomic 操作 5-50 ns，取決於競爭程度。在高競爭下，atomic 可能和 lock 一樣慢。

### False Sharing：沉默的殺手

```text
Cache Line (64 bytes):
┌────────────────────────────────────────────────────────────────┐
│ counter_1 │ counter_2 │ counter_3 │ counter_4 │ ... padding ... │
│  (4 bytes) │  (4 bytes) │  (4 bytes) │  (4 bytes) │               │
└────────────────────────────────────────────────────────────────┘
     ↑            ↑            ↑            ↑
  Thread 1    Thread 2    Thread 3    Thread 4

每次寫入都會使所有其他執行緒的整個 line 失效！
```

**解決方案**：Pad 到 cache line 邊界：

```cpp
struct alignas(64) PaddedCounter {
    std::atomic<int> value;
    char padding[60];  // 填滿到 64 bytes
};
```

## Cache Coherence：MESI Protocol

當多個核心共享記憶體時，硬體透過 MESI 維護一致性：

| 狀態 | 意義 |
|------|------|
| **M**odified | 這個 cache 有唯一有效的副本（dirty） |
| **E**xclusive | 這個 cache 有唯一的副本（clean） |
| **S**hared | 多個 cache 有這個 line |
| **I**nvalid | 這個 cache line 是過時的 |

**Cache line bouncing**：當兩個核心重複寫入同一個 line 時，它在 Modified 狀態之間彈跳，產生 bus 流量。

## 測量平行效能

### 可擴展性指標

**Strong scaling**：固定問題規模，增加核心。

- 理想：2 倍核心 → 2 倍加速
- 現實：由於 Amdahl's Law 收益遞減

**Weak scaling**：按比例增加問題規模（2 倍核心 → 2 倍資料）。

- 理想：無論核心數多少時間恆定
- 現實：通訊開銷增長

### Profiling 工具

```bash
# Linux perf 用於 cache 和同步事件
perf stat -e cache-misses,cache-references,\
          context-switches,cpu-migrations ./program

# Intel VTune 用於詳細的 threading 分析
vtune -collect threading ./program

# 偵測 false sharing
perf c2c record ./program
perf c2c report
```

## 良好平行化的模式

### Embarrassingly Parallel

任務之間無通訊。最大可擴展性。

```cpp
// 完美平行：每次迭代獨立
#pragma omp parallel for
for (int i = 0; i < n; i++) {
    result[i] = expensive_computation(input[i]);
}
```

### 帶 Reduction 的資料平行

```cpp
// Reduction：每個執行緒本地累積，然後合併
double sum = 0;
#pragma omp parallel for reduction(+:sum)
for (int i = 0; i < n; i++) {
    sum += data[i];
}
```

### Pipeline Parallelism

```text
Stage 1 (Parse) → Stage 2 (Process) → Stage 3 (Write)
     ↓                  ↓                   ↓
  Thread 1           Thread 2           Thread 3
```

當各階段持續時間相似時效果好。瓶頸是最慢的階段。

### 帶 Work Stealing 的 Task Parallelism

```cpp
// Task-based parallelism (TBB, OpenMP tasks)
tbb::parallel_for(0, n, [&](int i) {
    process(items[i]);
});
```

Work stealing 動態平衡負載：閒置執行緒從忙碌執行緒的佇列偷取任務。

## 常見反模式

### 1. 過度同步

```cpp
// 差：I/O 期間持有 lock
mutex.lock();
result = expensive_network_call();  // 其他執行緒被阻塞！
mutex.unlock();

// 好：最小化 critical section
auto data = expensive_network_call();
mutex.lock();
result = data;
mutex.unlock();
```

### 2. Thread-per-Request

為每個請求創建執行緒無法擴展。使用有界並發的 thread pool。

### 3. 忽略 NUMA

在多 socket 系統上，記憶體存取時間因位置而異：

```text
Socket 0          Socket 1
┌─────────┐      ┌─────────┐
│ Core 0-7│      │Core 8-15│
│ Memory A│ ←──→ │Memory B │
└─────────┘      └─────────┘
     ↑ Local: 80ns    ↑ Remote: 150ns
```

**解決方案**：將執行緒綁定到核心，本地配置記憶體。

## Summary

- **Amdahl's Law 設定硬性限制**。了解你的順序部分比例。
- **同步是昂貴的**。最小化 critical section，盡可能使用 lock-free。
- **False sharing 是沉默的殺手**。將資料結構 pad 到 cache line 邊界。
- **測量可擴展性**，用 strong 和 weak scaling 測試。
- **使用適當的模式**：Embarrassingly parallel > reduction > pipeline > fine-grained locking。
