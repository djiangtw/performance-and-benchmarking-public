# 第十二章：Cache & Branch Prediction

**Part III: 理論篇**

---

> "There are only two hard things in Computer Science: cache invalidation and naming things."
> — Phil Karlton

## 那個「只改了一行」卻快了 10 倍的故事

我接手了一段影像處理程式碼。處理一張 4K 圖片需要 800ms，太慢了。

我花了兩天 profiling，發現熱點在一個雙重迴圈。程式碼看起來很正常：

```c
// 原始版本
for (int x = 0; x < width; x++) {
    for (int y = 0; y < height; y++) {
        output[y][x] = process(input[y][x]);
    }
}
```

我改了一行：

```c
// 修改版本
for (int y = 0; y < height; y++) {
    for (int x = 0; x < width; x++) {
        output[y][x] = process(input[y][x]);
    }
}
```

只是把 x 和 y 的迴圈順序對調。

結果：800ms → 80ms。**快了 10 倍。**

為什麼？因為 C 語言的二維陣列是 row-major，`[y][x]` 的正確存取順序應該讓 x 在內層迴圈（連續存取）。原本的版本每次存取都跳一整個 row，造成大量 cache miss。

這就是 cache 的威力（或詛咒）。

## Cache 基礎

### 為什麼需要 Cache

```text
CPU 速度 vs Memory 速度（大約）：
- CPU: 1 cycle = 0.3 ns (3 GHz)
- L1:  ~4 cycles = 1.2 ns
- L2:  ~12 cycles = 4 ns
- L3:  ~40 cycles = 12 ns
- DRAM: ~200 cycles = 60 ns

如果每次存取都去 DRAM，CPU 大部分時間在等待。
```

### Cache 層級

```text
┌─────────────┐
│    CPU      │
│  Registers  │ ← 幾 bytes，< 1 cycle
└──────┬──────┘
       │
┌──────▼──────┐
│   L1 Cache  │ ← 32-64 KB，~4 cycles
│  (per core) │
└──────┬──────┘
       │
┌──────▼──────┐
│   L2 Cache  │ ← 256 KB - 1 MB，~12 cycles
│  (per core) │
└──────┬──────┘
       │
┌──────▼──────┐
│   L3 Cache  │ ← 8-64 MB，~40 cycles（共享）
│  (shared)   │
└──────┬──────┘
       │
┌──────▼──────┐
│    DRAM     │ ← GB 級，~200 cycles
└─────────────┘
```

### Cache Line

Cache 不是以 byte 為單位運作，而是以 **cache line**（通常 64 bytes）：

```text
當你存取 address 0x1000：
- CPU 不會只讀 1 byte
- 而是讀取整個 cache line: 0x1000 - 0x103F (64 bytes)
- 接下來存取 0x1001, 0x1002... 都會 hit
```

這就是 **spatial locality**（空間局部性）的基礎。

### Cache 關聯性

```text
Direct-mapped（1-way）:
- 每個 memory address 只能放在一個特定位置
- 簡單但容易衝突

Set-associative（N-way）:
- 每個 address 可以放在 N 個位置中的任一個
- 減少衝突，增加複雜度

Fully-associative:
- 任何 address 可以放在任何位置
- 最靈活，但成本最高

現代 CPU 常用 8-way 或 12-way set-associative。
```

## Cache Miss 的種類

### 3C Model

| Type | 名稱 | 原因 | 解法 |
|------|------|------|------|
| Compulsory | 冷啟動 | 第一次存取 | Prefetching |
| Capacity | 容量 | Cache 太小 | 更大的 cache、better locality |
| Conflict | 衝突 | 多個 address 映射到同位置 | 更高的關聯性 |

（有時加入第四個 C：Coherence，在多核系統中）

### 測量 Cache Miss

```bash
# 使用 perf
perf stat -e L1-dcache-loads,L1-dcache-load-misses,\
LLC-loads,LLC-load-misses ./my_program
```

```text
 1,234,567,890      L1-dcache-loads
    12,345,678      L1-dcache-load-misses  # 1% miss rate
   123,456,789      LLC-loads
    12,345,678      LLC-load-misses        # 10% miss rate
```

## 常見的 Cache 問題

### 問題 1：錯誤的存取順序

Row-major vs Column-major：

```c
// C/C++ 是 row-major: arr[row][col]
// Fortran 是 column-major: arr(row, col)

// Row-major 正確順序（C）
for (int row = 0; row < N; row++)
    for (int col = 0; col < N; col++)
        sum += arr[row][col];  // 連續存取 ✓

// Column-major 正確順序（Fortran-style）
for (int col = 0; col < N; col++)
    for (int row = 0; row < N; row++)
        sum += arr[row][col];  // C 中這是跳躍存取 ✗
```

### 問題 2：Stride 存取

```c
// Stride-1（連續）：最好
for (int i = 0; i < N; i++)
    sum += arr[i];

// Stride-16：每 16 個元素存取一個
for (int i = 0; i < N; i += 16)
    sum += arr[i];  // 如果 sizeof(int)*16 = 64 = cache line
                    // 每個 cache line 只用 1 個元素

// Stride-large：跨 cache line
for (int i = 0; i < N; i++)
    sum += arr[i * 1024];  // 每次都 miss
```

### 問題 3：False Sharing

多個 thread 存取不同變數，但這些變數在同一個 cache line：

```c
// Bad: false sharing
struct Counter {
    int count;  // Thread 0 用這個
} counters[NUM_THREADS];  // Thread 1 的 count 可能在同一 cache line

// 每次一個 thread 更新，其他 thread 的 cache line 就失效
```

解法：Padding

```c
// Good: 每個 counter 獨佔一個 cache line
struct Counter {
    int count;
    char padding[60];  // 確保 64 bytes
} counters[NUM_THREADS];

// 或使用 alignas
struct alignas(64) Counter {
    int count;
} counters[NUM_THREADS];
```

### 問題 4：Cache Thrashing

Working set 大於 cache 時：

```c
#define SIZE (1024 * 1024)  // 4 MB，可能大於 L2

int arr1[SIZE], arr2[SIZE], arr3[SIZE];

// 每次迴圈都 evict 之前的資料
for (int iter = 0; iter < 100; iter++) {
    for (int i = 0; i < SIZE; i++) arr1[i] = i;
    for (int i = 0; i < SIZE; i++) arr2[i] = arr1[i] * 2;
    for (int i = 0; i < SIZE; i++) arr3[i] = arr2[i] + 1;
}
```

解法：Loop fusion

```c
// 合併迴圈，提高 cache reuse
for (int iter = 0; iter < 100; iter++) {
    for (int i = 0; i < SIZE; i++) {
        arr1[i] = i;
        arr2[i] = arr1[i] * 2;
        arr3[i] = arr2[i] + 1;
    }
}
```

## Cache 優化技巧

### 技巧 1：Loop Tiling (Blocking)

把大迴圈切成小塊，讓每塊 fit in cache：

```c
// 原始：矩陣乘法
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
        for (int k = 0; k < N; k++)
            C[i][j] += A[i][k] * B[k][j];

// Tiled 版本
#define BLOCK 64

for (int ii = 0; ii < N; ii += BLOCK)
for (int jj = 0; jj < N; jj += BLOCK)
for (int kk = 0; kk < N; kk += BLOCK)
    for (int i = ii; i < min(ii+BLOCK, N); i++)
    for (int j = jj; j < min(jj+BLOCK, N); j++)
    for (int k = kk; k < min(kk+BLOCK, N); k++)
        C[i][j] += A[i][k] * B[k][j];
```

這樣每個 BLOCK × BLOCK 的子矩陣可以 fit in L1/L2。

### 技巧 2：Data Layout 優化

Array of Structures (AoS) vs Structure of Arrays (SoA)：

```c
// AoS：如果只需要 x，會載入很多無用的 y, z
struct Particle {
    float x, y, z;
    float vx, vy, vz;
    float mass;
};
struct Particle particles[N];

// SoA：只存取需要的 field
struct Particles {
    float x[N], y[N], z[N];
    float vx[N], vy[N], vz[N];
    float mass[N];
};
struct Particles particles;

// 只存取 x 時，SoA 更 cache-friendly
for (int i = 0; i < N; i++)
    sum += particles.x[i];  // 連續存取
```

### 技巧 3：Prefetching

告訴 CPU 提前載入資料：

```c
#include <xmmintrin.h>  // for _mm_prefetch

for (int i = 0; i < N; i++) {
    // 預取未來需要的資料
    _mm_prefetch(&arr[i + 64], _MM_HINT_T0);

    sum += arr[i];
}
```

現代 CPU 有 hardware prefetcher，對順序存取很有效。但對隨機存取可能需要 software prefetch。

### 技巧 4：Hot/Cold Splitting

把常用和不常用的資料分開：

```c
// 原始
struct Node {
    int key;           // 經常存取
    int value;         // 經常存取
    char metadata[256]; // 很少存取
    struct Node *next;
};

// 優化：分離 hot 和 cold 資料
struct NodeHot {
    int key;
    int value;
    struct NodeHot *next;
    struct NodeCold *cold;
};

struct NodeCold {
    char metadata[256];
};
```

這樣 hot path 存取更少的 cache lines。

## Branch Prediction 基礎

### 為什麼需要 Branch Prediction

現代 CPU 是 pipelined：

```text
Instruction 1: Fetch → Decode → Execute → Memory → Writeback
Instruction 2:        Fetch → Decode → Execute → Memory → Writeback
Instruction 3:               Fetch → Decode → Execute → Memory → Writeback
...
```

當遇到 branch (if/else)：

```c
if (condition) {
    // path A
} else {
    // path B
}
```

CPU 不知道該 fetch A 還是 B 的 instruction。它必須**猜測**（predict），然後繼續。

如果猜錯（misprediction）→ 清空 pipeline，重新開始 → 浪費 15-20 cycles。

### Branch Predictor 如何運作

**1. Static Prediction**（古老的方法）
- 總是猜 taken（向後跳）
- 總是猜 not-taken（向前跳）

**2. Bimodal Predictor**
- 每個 branch 維護一個 2-bit counter
- 連續兩次 taken 才會改變預測

**3. Two-level Adaptive Predictor**
- 記錄 branch history
- 根據最近的 pattern 預測

**4. Neural Branch Predictor**（現代 CPU）
- 使用 perceptron 或類似方法
- 考慮更長的 history 和相關性

### 典型的 Branch Prediction 準確率

| 模式 | 準確率 |
|------|--------|
| 總是 taken 的迴圈 | ~99% |
| 總是 not-taken | ~99% |
| 可預測的 pattern (TTNTTN...) | ~95%+ |
| 隨機 (50/50) | ~50% |

### 測量 Branch Misprediction

```bash
perf stat -e branches,branch-misses ./my_program
```

```text
   500,000,000      branches
     2,500,000      branch-misses  # 0.5% miss rate (good)
```

超過 1-2% 的 branch miss rate 值得關注。

## Branch 優化技巧

### 技巧 1：避免不可預測的 Branch

```c
// Bad: 50% 機率
if (random() % 2 == 0)
    do_a();
else
    do_b();

// 如果可以，用 branchless
// （但要確認真的比較快）
```

### 技巧 2：Branchless 程式設計

```c
// 有 branch
int max1(int a, int b) {
    if (a > b) return a;
    else return b;
}

// Branchless（利用條件移動）
int max2(int a, int b) {
    return a > b ? a : b;  // 編譯器可能用 cmov
}

// 手動 branchless（絕對保證）
int max3(int a, int b) {
    int diff = a - b;
    int mask = diff >> 31;  // 全 0 或全 1
    return a - (diff & mask);
}
```

### 技巧 3：排序以改善 Branch Prediction

```c
// 處理陣列中的正數
// 如果陣列是隨機的，branch 難以預測

// 原始（假設 50% 正數）
for (int i = 0; i < N; i++)
    if (arr[i] > 0)
        process(arr[i]);

// 如果先排序
std::sort(arr, arr + N);
// 現在所有負數在前，正數在後
// Branch 變成：連續 N/2 次 not-taken，連續 N/2 次 taken
// 更好預測！
```

當然，排序本身有成本。只有在多次使用時才值得。

### 技巧 4：減少 Branch 的數量

```c
// 原始：5 個 branch
int clamp(int x, int lo, int hi) {
    if (x < lo) return lo;
    if (x > hi) return hi;
    return x;
}

// 使用 min/max（2 個 branch 或 branchless）
int clamp2(int x, int lo, int hi) {
    return std::min(std::max(x, lo), hi);
}
```

### 技巧 5：Profile-Guided Optimization (PGO)

讓編譯器根據實際執行 profile 優化 branch layout：

```bash
# 1. 編譯帶 instrumentation
gcc -fprofile-generate -o program program.c

# 2. 執行典型 workload
./program typical_input

# 3. 用 profile 重新編譯
gcc -fprofile-use -o program_optimized program.c
```

PGO 可以：
- 把常見的 path 放在一起（better icache）
- 調整 branch 的預設預測
- 內聯常用的函數

## 實戰案例

### 案例 1：Binary Search 優化

傳統 binary search 有兩個問題：
1. Cache miss（隨機跳躍）
2. Branch misprediction（50% 錯誤率）

```c
// 傳統版本
int binary_search(int *arr, int n, int key) {
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] == key) return mid;    // branch 1
        if (arr[mid] < key) lo = mid + 1;   // branch 2
        else hi = mid - 1;
    }
    return -1;
}
```

優化 1：Branchless 版本

```c
int binary_search_branchless(int *arr, int n, int key) {
    int *base = arr;
    while (n > 1) {
        int half = n / 2;
        // 用條件移動代替 branch
        base = (base[half] < key) ? base + half : base;
        n -= half;
    }
    return (*base == key) ? (base - arr) : -1;
}
```

優化 2：Prefetch

```c
int binary_search_prefetch(int *arr, int n, int key) {
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;

        // 預取兩個可能的下一個位置
        int next_lo = mid + 1 + (hi - mid - 1) / 2;
        int next_hi = lo + (mid - 1 - lo) / 2;
        __builtin_prefetch(&arr[next_lo]);
        __builtin_prefetch(&arr[next_hi]);

        if (arr[mid] == key) return mid;
        if (arr[mid] < key) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

### 案例 2：圖片處理的 Cache 優化

處理 4K 圖片（3840 × 2160 × 4 bytes = 33 MB）：

```c
// 版本 1：逐 pixel 處理（跨 row 存取）
void process_bad(uint8_t *img, int w, int h) {
    for (int x = 0; x < w; x++)        // 外層是 x
        for (int y = 0; y < h; y++)    // 內層是 y
            img[y * w + x] = transform(img[y * w + x]);
}
// 每次增加 y，跳 w 個 bytes，超過 cache line

// 版本 2：正確的順序
void process_good(uint8_t *img, int w, int h) {
    for (int y = 0; y < h; y++)        // 外層是 y
        for (int x = 0; x < w; x++)    // 內層是 x
            img[y * w + x] = transform(img[y * w + x]);
}
// 連續存取，cache line 被完整利用
```

進一步優化：處理多個 pixel 一起（loop unrolling + SIMD）：

```c
// 版本 3：SIMD（AVX2，一次處理 32 bytes）
void process_simd(uint8_t *img, int w, int h) {
    for (int y = 0; y < h; y++) {
        for (int x = 0; x < w; x += 32) {
            __m256i pixels = _mm256_loadu_si256(
                (__m256i*)&img[y * w + x]);
            pixels = transform_simd(pixels);
            _mm256_storeu_si256(
                (__m256i*)&img[y * w + x], pixels);
        }
    }
}
```

### 案例 3：Hash Table 的 Cache 設計

```c
// 傳統 chaining：pointer chasing，cache unfriendly
struct Entry {
    int key, value;
    struct Entry *next;
};
struct Entry *buckets[SIZE];

// Robin Hood hashing：所有資料在連續記憶體
struct Entry {
    int key, value;
    int psl;  // Probe Sequence Length
};
struct Entry table[SIZE];

// Open addressing + linear probing：
// 連續掃描，cache friendly
```

## 測量和診斷

### 使用 perf 找 cache/branch 問題

```bash
# 綜合分析
perf stat -e cycles,instructions,\
L1-dcache-loads,L1-dcache-load-misses,\
LLC-loads,LLC-load-misses,\
branches,branch-misses \
./my_program
```

### 分析 cache line utilization

```bash
# 使用 perf mem
perf mem record ./my_program
perf mem report

# 顯示哪些 data address 造成 miss
```

### 使用 Intel VTune

VTune 提供更詳細的分析：
- Memory Access 分析
- μarch 分析
- 每個 instruction 的 cache miss/branch miss

## Summary

**Cache 核心概念**

- Cache line (64 bytes) 是最小單位
- 3C Model: Compulsory, Capacity, Conflict
- 空間局部性 + 時間局部性

**常見 Cache 問題**

- 錯誤的存取順序（row vs column major）
- Stride 存取
- False sharing
- Cache thrashing

**Cache 優化技巧**

- Loop tiling/blocking
- AoS → SoA 轉換
- Prefetching
- Hot/cold splitting

**Branch Prediction**

- Misprediction cost: 15-20 cycles
- 可預測 pattern: ~99% 準確
- 隨機 pattern: ~50% 準確

**Branch 優化技巧**

- Branchless 程式設計
- 排序以改善 pattern
- Profile-Guided Optimization (PGO)

**診斷工具**

```bash
perf stat -e L1-dcache-load-misses,branch-misses ./prog
```

**經驗法則**

- Cache miss rate > 5%：值得調查
- Branch miss rate > 2%：值得調查
- 優化順序：演算法 → 資料結構 → cache → branch

