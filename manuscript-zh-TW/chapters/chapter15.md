# 第十五章：Sorting Algorithms

**Part IV: 資料結構篇**

---

> "Premature optimization is the root of all evil, but late optimization is the root of all frustration."
> — Anonymous

## 混合排序革命

為什麼 `std::sort` 不直接用 Quicksort——那個平均情況效能最好的演算法？為什麼它有時會退回到 Heapsort？為什麼對小陣列會切換到 Insertion Sort？

一位開發者正在為資料處理 pipeline 做排序演算法 benchmark。她實作了一個「純」Quicksort，自信它能匹配或擊敗標準函式庫。在隨機資料上，它很有競爭力。在接近已排序的資料上，它實際上更快。然後她測試了對抗性輸入——專門設計來觸發 O(n²) 行為的資料——看著她的演算法爬行。

標準函式庫的 `std::sort` 在相同時間內完成。她發現現代函式庫排序是**混合演算法**：它們結合多種排序策略，根據資料特性在它們之間切換。沒有單一「最佳」排序演算法——只有最佳組合。

## 從理論到硬體現實

在現代處理器架構中，排序演算法效能不僅取決於比較次數，還取決於**分支預測成功率**、**cache 命中率**和**記憶體存取模式**。

## 演算法複雜度概覽

| 演算法 | 最佳 | 平均 | 最差 | 空間 | 穩定 | 硬體友善度 |
|--------|------|------|------|------|------|-----------|
| Quicksort | O(n log n) | O(n log n) | O(n²) | O(log n) | 否 | 優秀的 locality |
| Mergesort | O(n log n) | O(n log n) | O(n log n) | O(n) | 是 | 額外記憶體複製 |
| Heapsort | O(n log n) | O(n log n) | O(n log n) | O(1) | 否 | Cache 不友善 |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | 是 | 小 N 時優秀 |
| Timsort | O(n) | O(n log n) | O(n log n) | O(n) | 是 | 為真實資料優化 |

### 經典演算法：理論 vs 實踐

**Quicksort**：

- **實際優勢**：優秀的 locality。Partition 操作掃描連續記憶體，對 cache 非常友善。
- **優化**：現代實作使用 median-of-three pivot 選擇來避免 O(n²) 最壞情況。

**Mergesort**：

- **特性**：穩定，保證 O(n log n)。
- **缺點**：需要 O(n) 額外空間；merge 階段涉及大量資料複製，對記憶體頻寬造成壓力。

**Heapsort**：

- **理論**：O(n log n) in-place。
- **實際瓶頸**：Cache 不友善。Heap 存取不斷在索引 i 和 2i+1 之間跳躍；當 N 很大時，幾乎每次比較都觸發 cache miss。

## 小陣列優化

當 N 縮小時，演算法開銷（常數因子）主導效能。

### 為什麼 Insertion Sort 在小陣列時勝出

Insertion Sort 程式碼極其簡單，指令開銷最小。當 n < 20 左右時，它的 O(n²) 計算產生的延遲比 Quicksort 的遞迴呼叫開銷更少。

**Cutoff 閾值**：通常是 **16 到 32**。現代 C++ 函式庫在這個範圍停止 Quicksort 遞迴，然後對接近已排序的陣列做一次 Insertion Sort。

效能交叉發生的原因是 Insertion Sort 的簡單性在小規模時勝出，即使它是 O(n²)。對於非常小的陣列（< 16 元素），Insertion Sort 因為開銷極低而更快——沒有遞迴呼叫、沒有 partition 邏輯，只有簡單的元素移動。隨著規模增加，Quicksort 的 O(n log n) 複雜度開始發揮優勢，逐漸變得更快。Quicksort 開始勝出的交叉點通常在 16-32 元素左右，這就是為什麼混合演算法在這個閾值切換策略。

### 分支預測友善的演算法

排序本質上是關於比較。對於隨機資料，分支預測器有約 50% 的失敗率。

**優化**：一些實作使用 **Conditional Move (CMOV)** 指令來取代 `if` 分支，避免預測錯誤的懲罰。

## Cache-Aware 排序

**Cache-oblivious 演算法**：設計成在不知道確切 cache 大小的情況下高效工作。這些通常使用遞迴分治，確保在某個遞迴層級，工作集適合 cache。

**Block-based 策略**：以 cache 大小的區塊處理資料，最大化時間局部性。

## 輸入模式很重要

排序效能隨輸入特性劇烈變化：

| 輸入模式 | Quicksort | Mergesort | Timsort |
|----------|-----------|-----------|---------|
| 隨機 | 優秀 | 良好 | 良好 |
| 接近已排序 | 良好 | 良好 | 優秀 (O(n)) |
| 反向排序 | 退化* | 良好 | 良好 |
| 大量重複 | 退化* | 良好 | 良好 |

*沒有適當的 pivot 選擇或 3-way partitioning。

## 平行排序

**Parallel MergeSort**：經典分治。早期將子任務分派到不同執行緒，最後合併。

**Sorting Networks**（如 Bitonic Sort）：無分支比較，非常適合 GPU SIMD 執行。

**GPU 排序**：利用 GPU 的大量記憶體頻寬。通常使用 Radix Sort，可以轉換為平行 Prefix Sum (Scan) 操作。

對於小到中等規模的陣列，或在同步成本很高的系統上，平行排序在執行緒管理與合併上的額外開銷
往往會吃掉甚至超過它帶來的加速。平行 sort 是為了真正大型問題而設計的工具，只有在工作量足夠大、
可以攤平這些開銷時才划算，而不是可以隨手打開的「免費」效能開關。

## 穩定性考量

**何時需要？** 當按多個 key 排序時（例如先按「日期」，再按「金額」）。

**成本**：為了維持相等元素的相對順序，演算法通常不能自由交換非相鄰元素。這排除了 Quicksort 和 Heapsort 等高效演算法。

**折衷**：穩定排序通常需要 O(n) 或 O(log n) 輔助空間，或使用複雜的混合演算法如 TimSort。

## 實際實作

### std::sort (C++)：Introsort

**Introsort** = Quicksort + Heapsort + Insertion Sort：

1. 從 Quicksort 開始
2. 如果遞迴深度超過 2·log(n)，切換到 Heapsort（保證 O(n log n)）
3. 對小 partition，使用 Insertion Sort

### Java 的 Arrays.sort()

- **基本型別**：Dual-Pivot Quicksort
- **物件**：Timsort（為了穩定性）

### Python 的 sorted()：Timsort

**核心思想**：真實世界的資料通常是部分排序的。Timsort 找到現有的升序 run 並合併它們。對於接近已排序的資料，它接近 O(n)。

## Radix Sort 和線性時間

當適用時，非比較排序打破 O(n log n) 障礙：

**Radix Sort / Counting Sort**：當 N >> 值域時，複雜度是 O(n·k)，其中 k 是位數。在特定領域主導（影像處理、UID 排序）。

**要求**：

- Key 必須可分解為數字/字元
- 值域應該有界
- 通常需要 O(n) 額外空間

## 排序演算法 Benchmarking

### 方法論

1. **測試多種輸入模式**：隨機、已排序、反向、重複
2. **暖機**：第一次迭代有冷 cache 效應
3. **多次執行**：報告中位數，不是平均值（避免離群值偏差）
4. **真實大小**：測試 N = 100, 1K, 10K, 100K, 1M
5. **貼近你的實際工作負載**：在代表真實系統的資料與程式碼路徑上量測，而不只看合成 micro-benchmark。

### 測量分支預測錯誤

```bash
perf stat -e branches,branch-misses ./sort_benchmark
```

這揭示了為什麼某些演算法在隨機資料上表現不佳，儘管複雜度很好。

## 總結比較表

| 演算法 | 平均 | 最佳情況 | 空間 | 穩定 | 特性 |
|--------|------|----------|------|------|------|
| std::sort | O(n log n) | O(n log n) | O(log n) | 否 | Cache 友善，Introsort 保證 O(n log n) |
| Timsort | O(n log n) | O(n) | O(n) | 是 | 對真實資料優秀，實作複雜 |
| Quicksort | O(n log n) | O(n log n) | O(log n) | 否 | 小 partition 常數，分支密集 |
| Radix Sort | O(n·k) | O(n) | O(n+k) | 是 | 非比較，GPU 友善 |

這張表總結的是理論複雜度與典型實作的特性：實際常數因子與效能會隨硬體、編譯器與實作細節改變，
但作為演算法選擇與思考取捨的**趨勢性指引**通常仍然可靠。

## Summary

- **沒有單一「最佳」排序演算法**。贏家取決於資料特性和硬體。
- **混合方法在實踐中主導**。現代函式庫排序結合多種策略。
- **輸入特性與演算法選擇同等重要**。接近已排序的資料與隨機資料非常不同。
- **把演算法選擇當成一個假說，並在你的真實工作負載上做 benchmark**。分支預測錯誤與 cache 行為
  往往比紙上複雜度更有決定性。
