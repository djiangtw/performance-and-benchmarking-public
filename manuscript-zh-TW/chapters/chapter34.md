# 第三十四章：How to Optimize

**Part IX: 綜合篇**

---

> "Premature optimization is the root of all evil."
> — Donald Knuth

> "But so is no optimization at all."
> — Anonymous engineer

## 凌晨三點的 Flame Graph

那是一個 deadline 前的夜晚。

我們的 API server 突然變慢了——P99 latency 從 50ms 飆到 500ms。服務快要 SLA violation 了。

Team lead 看著我說：「你是效能專家，快想辦法。」

我打開 Flame Graph，盯著那座「火山」看了五分鐘。

一個函數佔了 47% 的 CPU 時間：`json_parse()`。

「找到了，」我說，「JSON parsing 是瓶頸。」

「太好了！」Lead 鬆了口氣，「那就優化它吧。」

我搖搖頭：「不對。我們不應該優化它。」

## 優化的第一法則：先問「為什麼」

在動手優化之前，永遠要問自己三個問題：

```text
┌─────────────────────────────────────────────────────────────────┐
│                   Before Optimizing, Ask:                       │
├─────────────────────────────────────────────────────────────────┤
│ 1. 這個操作真的需要存在嗎？                                    │
│    (The fastest code is the code that never runs)               │
│                                                                 │
│ 2. 這個操作可以減少次數嗎？                                    │
│    (Caching, batching, lazy evaluation)                         │
│                                                                 │
│ 3. 這個操作可以用更簡單的方式完成嗎？                          │
│    (Simpler algorithm, different data structure)                │
└─────────────────────────────────────────────────────────────────┘
```

回到那個 JSON parsing 的案例：

為什麼 `json_parse()` 這麼慢？因為我們每個 request 都在 parsing 同一個 config file。

解法不是優化 parsing——解法是 **cache 這個 config**，只 parse 一次。

```python
# ❌ Before: 每個 request 都 parse
def handle_request():
    config = json_parse(open("config.json").read())
    # ...

# ✅ After: 啟動時 parse 一次
CONFIG = json_parse(open("config.json").read())

def handle_request():
    config = CONFIG
    # ...
```

這個改動讓 P99 latency 從 500ms 降到 45ms。我們沒有優化任何程式碼——我們只是停止做不必要的事。

## The Optimization Workflow

經過多年經驗，我總結了一套系統化的優化流程：

```text
┌───────────────────────────────────────────────────────────────┐
│                   Optimization Workflow                        │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│   1. Measure                                                  │
│      └── 建立 baseline，量化「現在有多慢」                    │
│                                                               │
│   2. Profile                                                  │
│      └── 找出瓶頸，了解「為什麼慢」                          │
│                                                               │
│   3. Analyze                                                  │
│      └── 理解根因，問「可以避免嗎？」                        │
│                                                               │
│   4. Hypothesize                                              │
│      └── 提出假設，預測「改了會快多少」                      │
│                                                               │
│   5. Implement                                                │
│      └── 實作優化                                            │
│                                                               │
│   6. Measure Again                                            │
│      └── 驗證效果，確認「真的變快了嗎」                      │
│                                                               │
│   7. Document                                                 │
│      └── 記錄改動，解釋「為什麼這樣做」                      │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

這不是線性的——通常要循環好幾次。

## Step 1: Measure — 建立 Baseline

在優化之前，你必須知道「現在有多慢」。沒有 baseline，就無法判斷優化是否有效。

### 記錄 Baseline 的要點

```text
Baseline Report (Example)
=========================
Date: 2025-12-18
Commit: abc123

Metric              | Value      | Notes
--------------------|------------|------------------
P50 latency         | 45 ms      | 
P99 latency         | 520 ms     | ← 這是問題
Throughput          | 1,200 req/s|
CPU usage           | 78%        |
Memory usage        | 2.1 GB     |
```

**重要**：記錄 git commit hash。之後你需要比較「優化前 vs 優化後」，必須確保對比的是特定版本。

## Step 2: Profile — 找出瓶頸

Profiling 是找瓶頸的「顯微鏡」。不同層級的瓶頸需要不同的工具。

### 瓶頸分類與工具選擇

| 瓶頸類型 | 症狀 | 推薦工具 |
| -------- | ---- | -------- |
| CPU-bound | CPU usage 高、latency 高 | perf, Flame Graph |
| Memory-bound | Cache miss 高、IPC 低 | perf stat, Cachegrind |
| I/O-bound | CPU idle 高、I/O wait 高 | iostat, strace |
| Lock contention | CPU usage 低但 latency 高 | perf lock, Off-CPU Flame Graph |

### Flame Graph 解讀技巧

```text
                    ┌──────────────────┐
                    │   main()         │
                    ├─────────┬────────┤
                    │ foo()   │ bar()  │
                    ├────┬────┼────────┤
                    │a() │b() │  c()   │
                    └────┴────┴────────┘
                    
寬度 = CPU 時間占比
├───────────────────┤
         100%
```

- **看最寬的「火山」**：這是佔用最多 CPU 的函數
- **看「平頂山」**：沒有 child function 的寬區塊，這是 leaf function
- **從下往上看**：找出是哪個 caller 導致 hotspot 被呼叫太多次

## Step 3: Analyze — 理解根因

找到 hotspot 之後，下一步是理解「為什麼它慢」。

### 常見瓶頸模式

| 模式 | 跡象 | 根因 |
| ---- | ---- | ---- |
| 重複計算 | 同一函數被呼叫太多次 | 缺少 caching |
| 低效演算法 | O(n²) 在大資料上很慢 | 需要更好的演算法 |
| Cache miss | 高 L3 miss rate | 資料結構不 cache-friendly |
| 分支誤預測 | 高 branch-miss rate | 資料相依的分支 |
| Lock contention | 多 thread 等待同一把鎖 | 鎖粒度太粗 |

### 診斷問題的 perf 命令

```bash
# 看整體效能計數器
perf stat -e cycles,instructions,cache-misses,branch-misses ./program

# 範例輸出解讀
#   3,000,000,000 cycles
#   1,500,000,000 instructions  # IPC = 0.5 (低，可能 memory-bound)
#      50,000,000 cache-misses  # 3.3% miss rate (可能有問題)
#       5,000,000 branch-misses # 0.3% miss rate (正常)
```

**IPC (Instructions Per Cycle) 的意義**：

| IPC | 可能原因 |
| --- | -------- |
| < 0.5 | 嚴重 memory-bound，CPU 在等資料 |
| 0.5-1.0 | 可能有 cache miss 或 branch miss |
| 1.0-2.0 | 還算正常 |
| > 2.0 | 很好，充分利用硬體 |

## Step 4: Hypothesize — 預測效果

在實作優化之前，先預測「這個改動能讓效能提升多少」。

這很重要，因為：

1. **避免浪費時間**：如果預測只能提升 1%，可能不值得
2. **驗證理解**：如果實際效果與預測差太多，說明分析有誤
3. **Amdahl's Law**：整體加速受限於被優化部分的佔比

### Amdahl's Law

```text
                    1
Speedup = ────────────────────────
          (1 - p) + p/s

p = 被優化部分的時間占比
s = 該部分的加速倍數
```

**範例**：

如果 `json_parse()` 佔 40% 的時間 (p = 0.4)，我們讓它快 10 倍 (s = 10)：

```text
Speedup = 1 / (0.6 + 0.4/10)
        = 1 / (0.6 + 0.04)
        = 1 / 0.64
        = 1.56x
```

即使我們讓 JSON parsing 快 10 倍，整體也只快 56%。這就是 Amdahl's Law 的殘酷現實。

## Step 5: Implement — 優化策略

### 層級化優化策略

優化應該從「高層」往「低層」進行。高層優化的效果通常最顯著：

```text
╔═══════════════════════════════════════════════════════════════╗
║                 Optimization Hierarchy                         ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Level 1: Architecture / Design                        10-100x║
║  ├─ 更好的演算法 (O(n²) → O(n log n))                         ║
║  ├─ 消除不必要的操作 (caching, lazy evaluation)               ║
║  └─ 更適合的資料結構                                          ║
║                                                               ║
║  Level 2: Algorithm / Data Structure                    2-10x ║
║  ├─ Cache-friendly 資料布局                                   ║
║  ├─ 減少 memory allocation                                    ║
║  └─ 批次處理 (batching)                                       ║
║                                                               ║
║  Level 3: Implementation                                1-3x  ║
║  ├─ 避免不必要的複製                                          ║
║  ├─ 使用更快的 library                                        ║
║  └─ 減少分支                                                  ║
║                                                               ║
║  Level 4: Low-level                                     1-2x  ║
║  ├─ SIMD 向量化                                               ║
║  ├─ 減少 cache miss                                           ║
║  └─ 編譯器優化選項                                            ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### 常見優化技巧

#### Caching / Memoization

```c
// ❌ Before: 每次都計算
int fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2);  // O(2^n)
}

// ✅ After: 記住計算過的結果
int cache[100] = {0};
int fib(int n) {
    if (n <= 1) return n;
    if (cache[n] != 0) return cache[n];
    cache[n] = fib(n-1) + fib(n-2);
    return cache[n];  // O(n)
}
```

#### Batching

```c
// ❌ Before: 每次寫一筆
for (int i = 0; i < 1000; i++) {
    write_to_disk(data[i]);  // 1000 次 syscall
}

// ✅ After: 批次寫入
buffer_add(data, 1000);
write_to_disk(buffer);  // 1 次 syscall
```

#### Data Layout — AoS vs SoA

```c
// ❌ Array of Structures: 不 cache-friendly
struct Point { float x, y, z; } points[1000];

// 只需要 x 座標時，會載入很多無用的 y, z
for (int i = 0; i < 1000; i++) {
    sum += points[i].x;  // cache miss
}

// ✅ Structure of Arrays: cache-friendly
struct Points {
    float x[1000];
    float y[1000];
    float z[1000];
} points;

for (int i = 0; i < 1000; i++) {
    sum += points.x[i];  // sequential access, prefetch works
}
```

## Step 6: Measure Again — 驗證效果

這是最關鍵的一步。不要假設「應該會變快」——用數據證明。

### 比較報告範例

```text
Optimization: Cache config.json parsing
Commit: def456 (after) vs abc123 (before)

Metric              | Before     | After      | Change
--------------------|------------|------------|--------
P50 latency         | 45 ms      | 42 ms      | -6.7%
P99 latency         | 520 ms     | 48 ms      | -90.8% ✓
Throughput          | 1,200 req/s| 1,850 req/s| +54.2% ✓
CPU usage           | 78%        | 45%        | -42.3% ✓
```

**如果效果不如預期**，回到 Step 3 重新分析。可能你的假設有誤。

## Step 7: Document — 留下紀錄

優化的知識必須傳承。下個人（包括六個月後的你自己）需要理解這個改動。

### 文件範例

```text
## Performance Optimization: Config Caching

### Problem
P99 latency spiked to 520ms due to repeated JSON parsing.

### Root Cause
`json_parse()` called for every request, parsing the same
config.json file that never changes at runtime.

### Solution
Cache the parsed config at startup. Parse once, reuse forever.

### Results
- P99 latency: 520ms → 48ms (-90.8%)
- Throughput: 1,200 → 1,850 req/s (+54.2%)

### Trade-offs
- Config changes require restart (acceptable for our use case)

### Related commits
- def456: Implement config caching
- ghi789: Add config reload signal handler
```

## The Anti-Patterns — 不要這樣做

### 1. 未經測量就優化

```text
❌ 「我覺得這個 function 很慢，先優化再說」
✅ 「Profiler 顯示這個 function 佔 30% CPU，值得優化」
```

### 2. 優化錯誤的地方

```text
❌ 花三天優化一個只佔 2% 時間的函數
✅ 專注於佔 80% 時間的 hotspot
```

### 3. 過度優化

```text
❌ 為了省 1% 時間，寫了難以維護的程式碼
✅ 在「效能」和「可維護性」之間取得平衡
```

### 4. 忘記驗證

```text
❌ 「我加了 cache，應該變快了」（沒有測量）
✅ 「加了 cache 後，P99 從 520ms 降到 48ms」（有數據）
```

## Summary

**The Optimization Workflow**:

1. **Measure**: Establish baseline with concrete numbers
2. **Profile**: Find the bottleneck with proper tools
3. **Analyze**: Understand the root cause (ask "why?")
4. **Hypothesize**: Predict the improvement using Amdahl's Law
5. **Implement**: Start from architecture, then algorithm, then low-level
6. **Measure Again**: Verify with data, not assumptions
7. **Document**: Leave knowledge for future engineers

**The Golden Rules**:

> "Don't guess. Measure."
>
> "The fastest code is the code that never runs."
>
> "Optimize the bottleneck, not the convenient thing."

下一章，我們將討論如何將這些效能測試自動化，整合到 CI/CD pipeline 中。

