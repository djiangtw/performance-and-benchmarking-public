# 第十四章：Hash Table vs Tree

**Part IV: 資料結構篇**

---

> "O(1) is just O(n) that got lucky."
> — Anonymous

## 不是 O(1) 的 O(1)

一家新創公司正在建構即時競價系統，需要透過 ID 查找廣告主資料。初始實作使用 hash table——對於 O(1) 查找來說是顯而易見的選擇。在測試中一切運作完美。

在生產環境中，災難發生了。在高負載下，系統偶爾會凍結數百毫秒。除錯發現當 hash table 需要擴容時，會觸發大規模的 rehashing 操作，阻塞主執行緒。更糟的是，在針對性攻擊期間，惡意請求使用精心設計的 ID 導致 hash collision，使「O(1)」查找退化為 O(n)。

團隊切換到 Red-Black tree。查找現在是 O(log n)——理論上「更慢」——但效能變得可預測。最壞情況延遲從 500ms 降到 2ms。教訓：**平均情況複雜度不是全部。**

## 理論複雜度回顧

這是經典的 O(1) vs O(log n) 對決，但 O(1) 中的「常數」可能出奇地昂貴。

| 操作 | Hash Table (平均) | Hash Table (最壞) | Balanced Tree |
|------|------------------|-------------------|---------------|
| 搜尋 | O(1)             | O(n)              | O(log n)      |
| 插入 | O(1)             | O(n)              | O(log n)      |
| 刪除 | O(1)             | O(n)              | O(log n)      |
| 範圍查詢 | O(n)          | O(n)              | O(log n + k)  |
| 有序迭代 | O(n log n)    | O(n log n)        | O(n)          |

## Hash Table 深入

### O(1) 的隱藏成本

Hash table 的 O(1) 包含：

1. 計算 hash code
2. 處理 collision
3. （偶爾）對整個 table 進行 resize

**Hash function 複雜度**：對於簡單的整數 key，hashing 是微不足道的。對於長字串，計算好的 hash 可能需要檢查每個字元——在「O(1)」查找開始之前就有數百次操作。

### Collision 處理

**Chaining**（separate chaining）：每個 bucket 包含一個 colliding 元素的 linked list。Collision 頻繁時，hash table 退化成多個 linked list——既失去 O(1) 複雜度也失去 cache locality。

**Open addressing**（linear probing, quadratic probing）：Collision 透過探測後續 slot 來解決。比 chaining 有更好的 cache locality，但 load factor 接近 1.0 時效能急劇下降。

### Load Factor 和 Rehashing

Hash table 維護一個 load factor（元素數 / bucket 數）。一旦超過閾值（通常 0.75），table 必須：

1. 配置一個新的、更大的 backing array
2. 重新計算所有現有元素的 hash
3. 把所有東西插入新 array

這個操作是 O(n) 並造成延遲尖峰。在延遲敏感的應用中，這些尖峰可能是災難性的。

### Hash Collision 攻擊

Balanced tree（如 Red-Black tree）無論資料分布如何都提供穩定的 O(log n) 效能。Hash table 容易受到**演算法複雜度攻擊**：知道 hash function 的攻擊者可以構造全部 collide 的輸入，把 O(1) 變成 O(n)。

這個漏洞導致了使用可預測 hash function 處理請求參數的 web framework（PHP、Python、Ruby）的安全事件。
許多現代語言與函式庫透過隨機化 hash function 或更強的預設 hasher 來緩解這類攻擊，讓實務上的攻擊難度
變高；但在理論上，hash table 的最壞情況行為並沒有改變。

## Tree 結構

### Balanced Trees（Red-Black, AVL）

Self-balancing binary search tree 透過維護高度不變式來保證 O(log n) 操作。

**優點**：

- 可預測的最壞情況效能
- 自然排序（in-order traversal 給出排序序列）
- 高效的範圍查詢

**Cache 行為**：傳統 BST 有很差的 cache locality——每次節點比較都可能觸發 cache miss。對於 N = 100 萬元素，log₂(N) ≈ 20 次比較，可能是 20 次 cache miss。

### B-Trees：Cache-Friendly Trees

B-Tree 每個節點儲存多個 key，設計用於節點存取昂貴的系統（原本是磁碟，但現在與 cache 相關）：

```text
B-Tree node (order 4):
┌─────┬─────┬─────┐
│ K1  │ K2  │ K3  │  ← 一個 cache line 中有多個 key
└──┬──┴──┬──┴──┬──┘
   ↓     ↓     ↓
 children...
```

64-byte 節點的 B-Tree 每個節點可儲存約 15 個整數 key。對於 100 萬元素，高度約 5，意味著最壞情況只有 5 次 cache miss（相對於 binary tree 的 20 次）。

## Benchmarking 比較

### Key 類型很重要

**整數 key**：Hash table 表現出色。計算 hash 是微不足道的（通常只是 modulo 或乘法），比較是單一指令。

**字串 key**：差距縮小。Hash 計算需要檢查整個字串。Tree 只比較直到發現差異（通常很早）。

### 資料分布影響

Hash table 效能高度依賴 key 分布：

| 分布 | Hash Table | Tree |
|------|------------|------|
| 隨機 | 優秀 | 良好 |
| 順序 | 良好 | 良好 |
| 對抗性 | 災難性 | 良好 |
| 聚集 | 退化 | 良好 |

### 典型結果（N = 100,000，隨機 key）

| 操作 | std::unordered_map | std::map | 比率 |
|------|-------------------|----------|------|
| 查找（int key） | 25 ns | 180 ns | 0.14x |
| 查找（string key） | 80 ns | 150 ns | 0.53x |
| 插入 | 45 ns | 200 ns | 0.23x |
| 範圍查詢（1%） | 2500 μs | 50 μs | 50x |
| 迭代（sorted） | 3000 μs | 1500 μs | 2x |

這些數字來自特定硬體與標準函式庫實作，可視為**趨勢性指引**而不是普世常數：精確數值會因平台而異，
但它們所呈現的取捨與差異在不同系統上通常仍然成立。

## 何時使用哪一種

### Hash Tables 適用場景

- 平均情況效能比最壞情況更重要
- Key 有良好的 hash 分布（或你控制 hash function）
- 順序不重要
- 不需要範圍查詢
- 可接受 rehashing 造成的延遲尖峰

### Trees 適用場景

- 需要**有序走訪**（logs、時間序列資料）
- **延遲穩定性**很關鍵（避免 rehashing 尖峰）
- **範圍查詢**很常見（找出 X 和 Y 之間的所有項目）
- 資料來自不可信來源（安全性）
- 記憶體配置必須可預測

### std::map vs std::unordered_map 決策

在 C++ 中，這是常見的選擇：

- **預設用 `std::unordered_map`** 做簡單的 key-value 查找
- **需要排序或可預測效能時用 `std::map`**
- **考慮 sorted `std::vector`** 做讀取密集的工作負載（binary search 有極佳的 cache locality）。對於
  小到中等規模、以讀取為主的表格，sorted vector 經常同時勝過 `std::map` 與 `std::unordered_map`
  ——靠的是很小的常數因子與連續儲存。

## 真實世界的實作注意事項

### 為什麼 std::unordered_map 可能很慢

C++ 標準的 `std::unordered_map` 經常因效能被批評。原因包括：

- 必須使用 chaining（bucket 的 linked list）
- Iterator 穩定性要求限制了優化
- Node-based 配置（每個元素分別配置）

替代方案如 `absl::flat_hash_map`（Google）或 `robin_hood::unordered_map` 使用 open addressing，有更好的 cache 行為。

## Summary

- **Hash table 用可預測性換取平均情況速度**。O(1) 伴隨著隱藏成本和最壞情況風險。
- **Tree 提供保證**。O(log n) 可能「更慢」但永遠是 O(log n)。
- **考慮你的需求**：需要排序？用 tree。需要範圍查詢？用 tree。需要原始速度且輸入可控？用 hash table。
- **用真實資料測量**。對抗性或聚集資料可以摧毀 hash table 效能。
