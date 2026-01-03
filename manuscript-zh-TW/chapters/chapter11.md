# 第十一章：Galactic Algorithms

**Part III: 理論篇**

---

> "In theory, there is no difference between theory and practice. In practice, there is."
> — Yogi Berra

## 那個 O(n) 演算法輸給 O(n²) 的故事

我曾經在面試中遇到一道經典題：在一個陣列中找出兩個數字，使它們的和等於目標值。

面試者給了我一個 O(n²) 的暴力解法。我很得意地說：「這可以用 hash table 優化到 O(n)。」

面試官問：「如果陣列只有 10 個元素呢？」

「呃...還是 O(n) 比較快吧？」

他搖頭：「實測看看。」

我們實測了。結果 O(n²) 的版本快了 3 倍。

為什麼？因為 10 個元素的 nested loop 只有 45 次比較，而 hash table 需要：
- 計算 hash（可能比比較貴）
- 處理 hash collision
- Memory allocation
- Cache miss（hash table 不連續）

這就是 Big-O 的盲點：它只告訴你 n 趨近無限大時的行為，但現實中 n 往往是有限的。

## Big-O 的真正意義

### 什麼是 Big-O

Big-O 描述的是**漸近行為**：當 n 趨近無限大時，函數的成長率。

```text
T(n) = 5n² + 3n + 100

當 n → ∞：
- 100 可以忽略
- 3n 可以忽略
- 係數 5 可以忽略

結論：T(n) = O(n²)
```

### Big-O 忽略的東西

**1. 常數因子**

```text
Algorithm A: T(n) = 1000n      → O(n)
Algorithm B: T(n) = n²         → O(n²)

Crossover point: 1000n = n²  →  n = 1000

當 n < 1000 時，B 比 A 快！
```

**2. 低次項**

```text
T(n) = n² + 1000000n

Big-O 說這是 O(n²)，但當 n < 1000000 時，
線性項主導了執行時間。
```

**3. 實際硬體特性**

- Cache behavior
- Branch prediction
- SIMD 友好度
- Memory allocation

### 經典例子：插入排序 vs 歸併排序

```text
Insertion Sort: O(n²)
Merge Sort:     O(n log n)

但是：
- Insertion sort 的常數因子很小
- Merge sort 需要額外空間和 copy
- Insertion sort 對 cache 友好

實測：n < 32 時，insertion sort 通常更快
```

這就是為什麼 `std::sort` 和 `Arrays.sort` 都是 **hybrid sort**——大陣列用快排/歸併，小陣列切換成插入排序。

## Galactic Algorithms：理論上最優的怪獸

有些演算法在 Big-O 意義上是「最優」的，但實際上沒人會用。這類演算法被稱為 **Galactic Algorithms**——只有在銀河系尺度的輸入大小才會比較快。

### 例子 1：矩陣乘法

**基本演算法**: O(n³)

```c
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        for (int k = 0; k < n; k++)
            C[i][j] += A[i][k] * B[k][j];
```

**Strassen 演算法**: O(n^2.807)

1969 年，Strassen 發現可以用 7 次乘法代替 8 次，遞迴分治。

**更快的演算法**:

| 年份 | 演算法 | 複雜度 |
|------|--------|--------|
| 1969 | Strassen | O(n^2.807) |
| 1978 | Pan | O(n^2.796) |
| 1981 | Schönhage | O(n^2.522) |
| 1990 | Coppersmith-Winograd | O(n^2.376) |
| 2012 | Williams | O(n^2.373) |
| 2014 | Le Gall | O(n^2.3728639) |
| 2020 | Alman-Williams | O(n^2.3728596) |

**實際使用的是**：Strassen（某些情況下）+ 高度優化的 O(n³)

為什麼不用 O(n^2.37) 的演算法？

```text
Coppersmith-Winograd 的常數因子估計超過 10^20

需要 n > 10^20 才會比 Strassen 快
10^20 × 10^20 的矩陣需要的記憶體 > 宇宙中所有原子數量
```

### 例子 2：整數乘法

**小學演算法**: O(n²)

```text
    1234
  ×  567
  ──────
    8638    (1234 × 7)
   7404     (1234 × 6)
  6170      (1234 × 5)
  ──────
  699678
```

**Karatsuba**: O(n^1.585) - 1960 年

**Toom-Cook**: O(n^1.465) - 更多分割

**Schönhage-Strassen**: O(n log n log log n) - FFT-based

**Fürer**: O(n log n · 2^O(log* n)) - 2007 年

**Harvey-van der Hoeven**: O(n log n) - 2019 年，理論最優！

**實際使用的是**：
- 小數字：小學演算法
- 中等數字：Karatsuba
- 大數字：Schönhage-Strassen 或改良版

GMP (GNU Multiple Precision) 的策略：

```text
n < 10:       Schoolbook O(n²)
10-100:       Karatsuba O(n^1.585)
100-1000:     Toom-3 O(n^1.465)
1000-10000:   Toom-4
> 10000:      FFT-based
```

### 例子 3：Union-Find

理論上最優的複雜度是 O(α(n))，其中 α 是 inverse Ackermann function。

```text
α(n) 成長極慢：
α(1) = 0
α(2) = 1
α(16) = 2
α(65536) = 3
α(2^65536) = 4
α(宇宙中原子數量) = 4
```

對於任何實際輸入，α(n) ≤ 4。所以 O(α(n)) 實際上就是 O(1)。

這是 galactic algorithm 的反面——理論複雜度看起來可怕，但實際上極快。

## 常數因子：被忽略的大象

### 一個 cycle 的故事

假設我們比較兩個演算法：

```text
Algorithm A: 10n operations, each takes 1 cycle
Algorithm B: n operations, each takes 100 cycles

A total: 10n cycles
B total: 100n cycles

A 快 10 倍，雖然「操作數」是 B 的 10 倍
```

什麼操作會花 100 cycles？

| 操作 | 大約 cycles |
|------|-------------|
| 整數加法 | 1 |
| 整數乘法 | 3-4 |
| 整數除法 | 20-80 |
| L1 cache hit | 4 |
| L2 cache hit | 12 |
| L3 cache hit | 40 |
| DRAM access | 100-300 |
| Branch misprediction | 15-20 |
| 系統呼叫 | 1000+ |

### 實例：Hash Table vs Array

```c
// 版本 1: Hash table lookup O(1)
int find_hash(hash_table *ht, int key) {
    int hash = compute_hash(key);        // ~10 cycles
    int idx = hash % ht->size;           // ~20 cycles (除法!)
    // 可能的 collision 處理...
    return ht->buckets[idx];             // 可能 cache miss
}

// 版本 2: Linear search O(n)
int find_linear(int *arr, int n, int key) {
    for (int i = 0; i < n; i++)          // 連續存取，cache 友好
        if (arr[i] == key) return i;
    return -1;
}
```

Crossover point 大約在 n = 10-50，取決於實作細節。

### Cache 的影響

```c
// 版本 1: 隨機存取
int sum_random(int *arr, int *indices, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++)
        sum += arr[indices[i]];  // 可能每次都 cache miss
    return sum;
}

// 版本 2: 順序存取
int sum_sequential(int *arr, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++)
        sum += arr[i];  // Prefetcher 可以預測
    return sum;
}
```

實測差異可達 **10-50 倍**，即使 Big-O 都是 O(n)。

## Crossover Point：實用的思考方式

### 如何找 crossover point

```python
import time
import random

def algorithm_a(arr):
    """O(n log n) 演算法"""
    return sorted(arr)

def algorithm_b(arr):
    """O(n²) 演算法 - 選擇排序"""
    arr = arr.copy()
    for i in range(len(arr)):
        min_idx = i
        for j in range(i + 1, len(arr)):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr

# 找 crossover point
for n in [5, 10, 20, 50, 100, 200, 500]:
    arr = [random.randint(0, 1000) for _ in range(n)]

    start = time.perf_counter()
    for _ in range(1000):
        algorithm_a(arr.copy())
    time_a = time.perf_counter() - start

    start = time.perf_counter()
    for _ in range(1000):
        algorithm_b(arr.copy())
    time_b = time.perf_counter() - start

    winner = "A" if time_a < time_b else "B"
    print(f"n={n:3}: A={time_a:.4f}s, B={time_b:.4f}s, winner={winner}")
```

### 實際例子：std::sort 的策略

libstdc++ 的 `std::sort` 實作：

```cpp
template<typename RandomIt, typename Compare>
void __introsort_loop(RandomIt first, RandomIt last,
                       int depth_limit, Compare comp) {
    while (last - first > __threshold) {  // __threshold = 16
        if (depth_limit == 0) {
            // 遞迴太深，用 heapsort 保證 O(n log n)
            __partial_sort(first, last, last, comp);
            return;
        }
        --depth_limit;
        // Quicksort partition
        RandomIt cut = __unguarded_partition_pivot(first, last, comp);
        __introsort_loop(cut, last, depth_limit, comp);
        last = cut;
    }
    // 最後用 insertion sort 處理小區塊
}
```

這叫 **Introsort**：
1. 開始用 Quicksort
2. 如果遞迴太深（可能退化成 O(n²)），切換成 Heapsort
3. 小陣列（< 16 元素）用 Insertion Sort

## 為什麼理論和實踐會脫節

### 原因 1：Memory Hierarchy

Big-O 假設所有記憶體存取成本相同。

```text
理論模型：
┌──────────────────────────────────┐
│              Memory              │
│         (uniform cost)           │
└──────────────────────────────────┘

實際：
┌────────┐
│ L1 (4) │  ← 4 cycles
├────────┤
│ L2 (12)│  ← 12 cycles
├────────┤
│ L3 (40)│  ← 40 cycles
├────────┤
│RAM(200)│  ← 200 cycles
└────────┘
```

對 memory hierarchy 友好的演算法可能贏過理論上更快的演算法。

### 原因 2：Branch Prediction

```c
// 版本 1: 有分支
int sum_positive(int *arr, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++)
        if (arr[i] > 0)
            sum += arr[i];
    return sum;
}

// 版本 2: 無分支
int sum_positive_branchless(int *arr, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        int mask = arr[i] >> 31;  // 0 if positive, -1 if negative
        sum += arr[i] & ~mask;
    }
    return sum;
}
```

如果 positive/negative 的分布是隨機的，版本 2 可能快 2-3 倍（避免 branch misprediction）。

### 原因 3：Instruction-Level Parallelism

```c
// 版本 1: 有依賴鏈
int sum1(int *arr, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++)
        sum += arr[i];  // 每次迭代依賴前一次的 sum
    return sum;
}

// 版本 2: 打破依賴鏈
int sum2(int *arr, int n) {
    int sum0 = 0, sum1 = 0, sum2 = 0, sum3 = 0;
    for (int i = 0; i < n; i += 4) {
        sum0 += arr[i];
        sum1 += arr[i+1];
        sum2 += arr[i+2];
        sum3 += arr[i+3];
    }
    return sum0 + sum1 + sum2 + sum3;
}
```

版本 2 允許 CPU 同時執行多個加法，可能快 2-4 倍。

### 原因 4：SIMD

```c
// Scalar
for (int i = 0; i < n; i++)
    c[i] = a[i] + b[i];

// SIMD (AVX2)
for (int i = 0; i < n; i += 8) {
    __m256 va = _mm256_load_ps(&a[i]);
    __m256 vb = _mm256_load_ps(&b[i]);
    __m256 vc = _mm256_add_ps(va, vb);
    _mm256_store_ps(&c[i], vc);
}
```

SIMD 版本可以快 4-8 倍，但 Big-O 都是 O(n)。

## 實務建議

### 1. 不要過早優化複雜度

```text
Bad:  「這是 O(n²)，一定要換成 O(n log n)！」
Good: 「這是 O(n²)，n 最大是多少？100？那沒差。」
```

### 2. 先 profile，再優化

```text
Bad:  花一週換成理論上更快的演算法
Good: 用 perf 發現瓶頸在 cache miss，調整 data layout
```

### 3. 知道你的 n

| n 的範圍 | 優化策略 |
|----------|----------|
| n < 10 | 隨便寫，可讀性優先 |
| n < 100 | 簡單演算法，注意常數因子 |
| n < 10000 | 演算法開始重要 |
| n > 100000 | 演算法非常重要 |
| n > 10^9 | 演算法 + 平行化 + 分散式 |

### 4. 考慮 hybrid 方法

```python
def smart_sort(arr):
    if len(arr) < 20:
        return insertion_sort(arr)
    else:
        return quicksort(arr)
```

### 5. Benchmark 真實 workload

不要只測最壞情況或最好情況。測試：
- 典型輸入大小
- 典型輸入分布
- 在真實硬體上

## 案例研究：Binary Search vs Linear Search

### 理論

```text
Binary Search: O(log n)
Linear Search: O(n)

Binary search 永遠贏？
```

### 實際

```c
// Binary search
int binary_search(int *arr, int n, int key) {
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] == key) return mid;
        if (arr[mid] < key) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

// Linear search (SIMD-friendly)
int linear_search(int *arr, int n, int key) {
    for (int i = 0; i < n; i++)
        if (arr[i] == key) return i;
    return -1;
}
```

Binary search 的問題：
1. 每次迭代都可能 cache miss（跳來跳去）
2. 分支預測失敗率高（每次 50%）
3. 不能 SIMD 化

Linear search：
1. 順序存取，cache 友好
2. 可以 SIMD 化（一次比較 8/16 個）
3. 分支預測容易（大部分是 false）

### 實測結果

```text
Array Size | Binary Search | Linear Search | Winner
-----------+---------------+---------------+--------
      8    |    15 ns      |     8 ns      | Linear
     16    |    20 ns      |    12 ns      | Linear
     32    |    25 ns      |    20 ns      | Linear
     64    |    35 ns      |    35 ns      | Tie
    128    |    45 ns      |    60 ns      | Binary
    256    |    55 ns      |   110 ns      | Binary
   1024    |    75 ns      |   400 ns      | Binary
```

Crossover 大約在 n = 64。

### 更好的方法：Eytzinger Layout

重新排列 array，讓 binary search cache-friendly：

```text
傳統 sorted array:
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]

Eytzinger layout (BFS order of implicit binary tree):
[8, 4, 12, 2, 6, 10, 14, 1, 3, 5, 7, 9, 11, 13, 15]
```

這樣 binary search 的存取模式對 prefetcher 更友好。

## Summary

**Big-O 的限制**

- 忽略常數因子
- 忽略低次項
- 假設 n → ∞
- 不考慮硬體特性

**Galactic Algorithms**

- 理論上最優
- 實際上不實用
- 常數因子大到宇宙裝不下

**常數因子來源**

- Cache miss vs hit（10-100x）
- Branch misprediction（15-20 cycles）
- 除法 vs 乘法（10-20x）
- 系統呼叫（1000+ cycles）

**實務建議**

1. 知道你的 n
2. 先 profile，再優化
3. 考慮 hybrid 方法
4. 測試真實 workload
5. 不要盲目相信 Big-O

**記住**

```text
O(n) with cache misses < O(n²) with cache hits
...當 n 夠小的時候

O(n log n) 的 Quicksort < O(n) 的 Radix Sort
...當 n 夠小的時候

理論是地圖，實測是領土。
地圖和領土不一樣時，相信領土。
```

