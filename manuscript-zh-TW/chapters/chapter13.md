# 第十三章：Array vs Linked List

**Part IV: 資料結構篇**

---

> "In theory, there is no difference between theory and practice. But in practice, there is."
> — Jan L. A. van de Snepscheut

## 「最佳」資料結構的故事

一位資深工程師加入了一個開發高頻交易系統的團隊。程式碼中有一個關鍵的熱路徑，維護著一個 order book——一個排序過的待處理訂單集合。前一位開發者使用 doubly-linked list 實作，理由是 O(1) 的插入和刪除對於頻繁更新來說是最佳的。

資深工程師執行了 profiler，發現了令人驚訝的結果：linked list 實作花了 70% 的時間在 cache miss 上。「O(1)」的插入在指標操作上確實很快，但每次節點存取都觸發了一次 cache miss，代價是 100+ 個時脈週期。

她用 sorted array 配合 binary search 和 memmove 重寫了熱路徑。儘管插入複雜度是 O(n)，新的實作快了 8 倍。這個教訓是：**Big-O 隱藏了常數項，而這些常數項被記憶體存取模式主導。**

## 為什麼這個比較重要

在演算法教科書中，我們學到：

- **Arrays**：O(1) 隨機存取，O(n) 插入/刪除
- **Linked Lists**：O(n) 隨機存取，O(1) 插入/刪除

這個理論分析假設記憶體存取成本是均勻的——這個假設從 1980 年代以來就不再正確。現代 CPU 有多層 cache 階層，L1 cache 存取約需 4 個週期，而主記憶體存取需要 100-300 個週期。

## Cache Locality：決定性的勝利

雖然 linked list 在理論上有 O(1) 插入/刪除優勢，但在實務中 array（或 `std::vector`）是壓倒性的贏家。

### Cache Line 利用率

Array 佔用連續記憶體。當 CPU 讀取一個元素時，它會載入整個 cache line（通常是 64 bytes），「免費」把多個相鄰元素帶入 cache：

```text
Array (連續記憶體):
┌────┬────┬────┬────┬────┬────┬────┬────┐
│ A0 │ A1 │ A2 │ A3 │ A4 │ A5 │ A6 │ A7 │
└────┴────┴────┴────┴────┴────┴────┴────┘
  ↑ 一次 cache line fetch (64B) 取得 16 個整數
```

Linked list 節點散布在 heap 中。每次節點存取都可能觸發 cache miss：

```text
Linked List (分散記憶體):
┌────┬────┐     ┌────┬────┐     ┌────┬────┐
│ D0 │ *──┼────→│ D1 │ *──┼────→│ D2 │ *──┼→...
└────┴────┘     └────┴────┘     └────┴────┘
 0x1000          0x5F20          0x3A80
  ↑ 每次存取 = 可能的 cache miss (100+ 週期)
```

### Hardware Prefetching

現代 CPU 有 hardware prefetcher，能偵測順序存取模式並主動載入即將需要的資料。這對 array 效果極佳，但對 linked list 完全無用。

Linked list 的「pointer chasing」模式有資料依賴性：你必須載入節點 N 才能知道節點 N+1 的位址。這序列化了記憶體存取，阻止 CPU pipeline 隱藏延遲。

### 臨界點 (Crossover Point)

在現代桌面 CPU 上的實測顯示，即使是**中間插入**，當 N < 數千個元素時，array 都勝過 linked list。`memmove` 操作高度優化（通常是向量化的）且受益於連續記憶體。

### 記憶體開銷

在 64-bit 系統上，每個 linked list 節點需要兩個 8-byte 指標（next, prev）加上對齊填充。對於整數（每個 4 bytes）的 list，指標開銷可能超過實際資料的 400%。

## Benchmarking 方法論

Benchmark 資料結構時，你必須避免測量的是 allocator 而不是資料結構本身。
就跟本書前面談的 benchmarking 一樣，目標是控制混淆因子，確保你量到的是資料結構本身的行為，
而不是 allocator 或環境帶來的旁枝效應。

### 公平比較的要求

**相同的配置策略**：Linked list 效能極度依賴節點在記憶體中的分佈。使用將節點連續放置的 pool allocator 會大幅改善 linked list 效能。要註明是否使用了自訂 allocator。

**Warm-up 考量**：第一次存取會觸發 page fault 和 cold cache miss。執行多次迭代並區分 cold start 和 warm state。

**背景記憶體壓力**：在生產環境中，記憶體不是乾淨的。加入背景記憶體活動來模擬真實的 cache 污染。

### 範例 Benchmark 結構

```c
// 防止編譯器優化掉計算
volatile int sink;

void benchmark_sequential_access(int* array, int n) {
    struct timespec start, end;
    clock_gettime(CLOCK_MONOTONIC, &start);

    long sum = 0;
    for (int i = 0; i < n; i++) {
        sum += array[i];
    }
    sink = sum;  // 防止 dead code elimination

    clock_gettime(CLOCK_MONOTONIC, &end);
    // 報告計時...
}
```

## Small Size Optimization (SSO)

一個重要的洞見：當 N 很小時，簡單的線性搜尋往往勝過複雜的資料結構。

**O(n) vs O(1)**：當 N < 10-20 時，簡單陣列的線性搜尋通常比 hash table 查找更快。陣列操作完全在 L1 cache 中，沒有 hash 運算開銷。

**Branch prediction**：在 sorted array 上的 binary search 對隨機查詢有約 50% 的分支預測失敗率。線性搜尋的預測模式非常簡單。

許多高效能函式庫和標準容器都實作了 SSO 風格的最佳化：當元素數量低於某個閾值時，會回退成
內部的簡單 array 或小型 in-object buffer。

## 何時使用哪一種

### 使用 Arrays (std::vector) 當

- 順序或隨機存取模式為主
- 大小已知或不常變動
- Cache 效能很關鍵
- 元素很小（指標、整數、小 struct）

### 使用 Linked Lists 當

- 在已知位置頻繁插入/刪除（持有 iterator）
- 需要插入後指標/reference 保持穩定
- 元素非常大（搬移成本高）
- 可接受記憶體碎片化

### 現代的現實

在 C++ 中，Bjarne Stroustrup 等人已經實證顯示 `std::vector` 在幾乎所有使用情境下都勝過 `std::list`。例外情況很少且特定。

## 實際測量

現代硬體上的典型結果（Intel Core i7, DDR4）：

| 操作 | Array (N=1000) | Linked List (N=1000) | 比率 |
|------|---------------|---------------------|------|
| 順序走訪 | 0.5 μs | 15 μs | 30x |
| 隨機存取 | 0.02 μs | 8 μs | 400x |
| 中間插入 | 0.3 μs | 0.05 μs* | 0.17x |
| 每元素記憶體 | 4 bytes | 24 bytes | 6x |

*Linked list 插入假設你已經有 iterator——找到位置是 O(n)。

這些結果來自特定的 CPU、編譯器與標準函式庫實作。在不同機器或實作上，絕對時間會改變，但
質性的趨勢相當穩固：在現代硬體上，連續的 array 幾乎總是壓倒 linked list 的走訪與隨機存取效能。

## Summary

- **Cache locality 往往比演算法複雜度更重要**。L1 cache 和主記憶體之間的差距是 100 倍。
- **測量，不要假設**。你從演算法課學到的直覺在現代硬體上可能是錯的。
- **考慮你實際的存取模式**。如果你走訪的次數多於插入，優先選擇 array。
- **有疑問時，用 std::vector**。它是預設選擇是有原因的。
