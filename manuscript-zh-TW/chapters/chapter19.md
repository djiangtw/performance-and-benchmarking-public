# 第十九章：Footprint 分析基礎

**Part VI: 嵌入式限制篇**

---

> "In embedded systems, every byte counts—literally."
> — Jack Ganssle

## 消失的 2 KB

距離量產（MP）僅剩不到兩週，我們的專案會議室瀰漫著濃縮咖啡的苦味與令人窒息的焦慮。

開發團隊剛剛合併了最後一個 security patch，但自動化編譯伺服器跳出了刺眼的紅色警示：

```text
region 'FLASH' overflowed by 2048 bytes
```

這是一個 128 KB 的 flash 系統，而目前的 binary 體積是 130 KB。這多出來的 2 KB 就像一堵無法逾越的高牆，擋在了產品出貨的必經之路上。

資深工程師老張第一時間大喊：「快！把所有 `printf` 裡的 debug 字串都拿掉，還有那些不必要的 `assert` 也通通關了！」

大家手忙腳亂地在原始碼中搜尋並刪除字串。一個小時後，第二次編譯結果出爐：僅縮減了 400 bytes。

團隊陷入了沈默。盲目的「直覺優化」在硬性的空間約束面前顯得如此無力。

「我們需要數據，而不是猜測。」年輕的效能工程師阿明打斷了混亂。

他沒有急著刪代碼，而是冷靜地執行了 `size` 與 `nm --size-sort`。在詳細的 linker map file 中，他發現真正的「空間殺手」並非 `printf`——而是一個新引入的第三方感測器驅動程式。

該驅動程式意外地觸發了編譯器的浮點運算模擬庫（floating-point emulation library），僅僅是因為一段不到十行的資料校準邏輯誤用了 `double` 型別。

透過系統性的分析工具，團隊僅修正了兩行代碼，將浮點運算改為定點運算（fixed-point），binary 瞬間縮減了 15 KB。

**優化 footprint 不是一場「刪減代碼」的猜謎遊戲，而是一門精確的測量科學。**

---

## 什麼是 Footprint？

在 embedded 系統中，footprint 指的是程式佔用的記憶體空間。與桌面系統不同，embedded 系統的記憶體是**硬性限制**——你的 firmware 必須塞進固定大小的 flash 和 RAM。

### 靜態 Footprint vs 動態 Footprint

Footprint 可以分為兩類：

```text
┌─────────────────────────────────────────────────────────┐
│  靜態 Footprint (編譯時期決定)                          │
├─────────────────────────────────────────────────────────┤
│  .text    │ 機器碼、指令        │ 存放在 Flash         │
│  .rodata  │ 常數、字串字面量    │ 存放在 Flash         │
│  .data    │ 已初始化全域變數    │ Flash → RAM (啟動時) │
│  .bss     │ 未初始化全域變數    │ RAM (啟動時清零)     │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  動態 Footprint (執行時期變化)                          │
├─────────────────────────────────────────────────────────┤
│  Stack    │ 區域變數、函式呼叫   │ RAM                 │
│  Heap     │ 動態配置的記憶體     │ RAM                 │
└─────────────────────────────────────────────────────────┘
```

### Flash vs RAM 佔用

理解 section 與記憶體的對應關係至關重要：

```text
Flash 佔用 = .text + .rodata + .data (初始值)
RAM 佔用   = .data + .bss + stack + heap
```

注意 `.data` 會同時佔用 Flash（儲存初始值）和 RAM（執行時存放）。這是許多工程師容易忽略的細節。

### 為什麼「塞不進 Flash」這麼常見？

```text
典型的 embedded 系統記憶體限制：

裝置類型        Flash      RAM
────────────────────────────────
低階 MCU        32 KB      4 KB
中階 MCU        256 KB     64 KB
高階 MCU        1 MB       256 KB
應用處理器      無限制*    512 MB+

* 有 file system 和 virtual memory
```

以上容量範圍只是代表性的 ballpark 數字，實際值會因 MCU 等級、vendor 與 linker 設定而改變；
重點是**等級差距**（幾十 KB vs 幾百 MB），而不是單一型號的精確數字。

當功能不斷增加，code size 很容易在不知不覺中成長。一個「無害」的 library 引用可能帶來數十 KB 的隱藏依賴。

---

## 分析工具箱

就像效能分析需要 profiler，footprint 分析需要專門的工具。以下是系統軟體工程師必備的四個工具。

### 1. `size` 命令：快速概覽

`size` 是最基礎的工具，用於快速掌握 binary 的整體結構：

```bash
$ riscv64-unknown-elf-size -A firmware.elf

section           size         addr
.text            0x4500   0x80000000
.rodata          0x0800   0x80004500
.data            0x0100   0x80004d00
.bss             0x0200   0x20000000
.stack           0x1000   0x20000200
Total            0x6000
```

**關鍵指標**：
- **Flash 佔用**：`.text` + `.rodata` + `.data` = 21,248 bytes
- **RAM 佔用**：`.data` + `.bss` + `.stack` = 4,864 bytes

**實用技巧**：使用 `-A`（System V 格式）而非預設的 Berkeley 格式，可以看到更詳細的 section 分布。

### 2. `nm` 命令：Symbol 層級分析

當發現某個 section 過大時，需要深入到 symbol 層級找出元兇：

```bash
$ riscv64-unknown-elf-nm -S --size-sort -r firmware.elf | head -10

80001a20 000005d4 T core_process_loop
20000040 00000400 B network_buffer
800021f4 00000210 t parse_json_string
80002404 000001c8 T uart_send_buffer
...
```

**輸出解讀**：
- 第一欄：symbol 地址
- 第二欄：symbol 大小（bytes）
- 第三欄：symbol 類型（T=text, B=bss, D=data）
- 第四欄：symbol 名稱

**實用技巧**：過濾特定類型，例如只找 RAM 中的大變數：

```bash
$ nm -S --size-sort -r firmware.elf | grep -E ' [BD] '
```

### 3. `bloaty`：現代化的 Footprint 分析器

[Bloaty McBloatface](https://github.com/google/bloaty) 是 Google 開發的進階 footprint 分析工具。它能以階層式的方式顯示空間分布，並支援版本間的 diff 比較。

```bash
# 按 compile unit (原始檔案) 分析
$ bloaty firmware.elf -d compileunits

    VM SIZE                FILE SIZE
 --------------          --------------
  62.5%  5.15Ki tasks.c  62.5%  5.15Ki
  21.2%  1.75Ki queue.c  21.2%  1.75Ki
   8.5%    712B list.c    8.5%    712B
   7.8%    650B port.c    7.8%    650B
```

**版本比較（Diff）**——這是 bloaty 最強大的功能：

```bash
$ bloaty new_firmware.elf -- old_firmware.elf

     VM SIZE                     FILE SIZE
 --------------               --------------
  +15.2%   +2.1Ki .text       +15.2%   +2.1Ki
   [ = ]       0 .rodata       [ = ]       0
  +8.3%    +128B .bss         +8.3%    +128B
 --------------               --------------
  +12.1%  +2.2Ki TOTAL        +12.1%  +2.2Ki
```

這個 diff 功能在 CI/CD 中特別有用——每次 commit 後自動比較 footprint 變化。

### 4. Linker Map File：終極真相

Linker map file 記錄了編譯器如何將所有 object files 組合成最終的 binary。它是解決「空間去哪裡了」問題的終極武器。

**生成 map file**：

```bash
$ riscv64-unknown-elf-gcc main.o lib.o -Wl,-Map=output.map -o firmware.elf
```

**Map file 內容範例**：

```text
.text.core_init
                0x0000000080000100       0x48 main.o
.text.uart_send
                0x0000000080000148       0x20 uart.o
 *fill*         0x0000000080000168       0x08
.text.process_data
                0x0000000080000170      0x120 process.o
```

**關鍵觀察**：
- `*fill*` 表示 padding（對齊填充），這是隱藏的空間浪費
- 可以追蹤每個 symbol 來自哪個 object file
- 可以發現意外被 link 進來的 library

---

## 分析工作流程

建立系統性的分析流程，而不是憑直覺猜測：

```text
Step 1: 基準測量
        ↓
    $ size firmware.elf
    記錄 .text, .data, .bss 大小
        ↓
Step 2: 識別大戶
        ↓
    $ nm -S --size-sort -r firmware.elf | head -20
    找出佔用最多空間的 symbols
        ↓
Step 3: 追蹤來源
        ↓
    檢查 linker map file
    確認這些 symbols 來自哪些 object files
        ↓
Step 4: 分析原因
        ↓
    - 是否有意外引入的 library？
    - 是否有不必要的功能被編譯進來？
    - 是否有過大的 static buffer？
        ↓
Step 5: 驗證修改
        ↓
    $ bloaty new.elf -- old.elf
    確認修改確實減少了 footprint
```

### 常見的「空間殺手」

```text
1. 浮點運算庫
   - 在沒有 FPU 的 MCU 上使用 float/double
   - 即使只用一次 printf("%f")，也會拉進整個浮點格式化庫

2. 標準庫函式
   - printf 家族：10-20 KB
   - malloc/free：1-5 KB
   - 考慮使用 newlib-nano 或自訂簡化版本

3. 過大的 static buffer
   - char log_buffer[4096]; // 真的需要這麼大嗎？

4. 未使用的功能
   - 引用一個 library 但只用其中一小部分
   - 沒有啟用 --gc-sections 來移除 dead code
```

---

## 實際案例：追蹤意外的 Library 引用

回到開場的故事。讓我們用工具還原阿明的分析過程。

**Step 1**：發現問題

```bash
$ size firmware_before.elf
   text    data     bss     dec     hex filename
 133120     256    4096  137472   21900 firmware_before.elf
```

Flash 佔用 133,376 bytes（.text + .data），超出 128 KB 限制。

**Step 2**：找出大戶

```bash
$ nm -S --size-sort -r firmware_before.elf | head -5
80010000 00003a00 T __aeabi_ddiv
8000c600 00002800 T __aeabi_dmul
80009e00 00001c00 T __aeabi_dadd
80008200 00001c00 T __aeabi_dsub
80006600 00001400 T __aeabi_d2iz
```

這些 `__aeabi_d*` 函式是 **double 浮點運算的軟體模擬庫**！總共佔用約 50 KB。

**Step 3**：追蹤來源

在 linker map file 中搜尋這些 symbol 的來源：

```bash
$ grep -A1 "__aeabi_ddiv" output.map
__aeabi_ddiv
                0x80010000    0x3a00 libgcc.a(dp-bit.o)
```

是 libgcc 的 double-precision floating point 模擬。

**Step 4**：找到呼叫者

```bash
$ grep -r "double\|float" src/
src/drivers/sensor.c:42:    double calibrated = raw_value * 0.0125;
```

就是這一行！一個簡單的校準運算引入了 50 KB 的浮點庫。

**Step 5**：修復

將 double 運算改為 fixed-point：

```c
// Before: 引入 50 KB 的浮點庫
double calibrated = raw_value * 0.0125;

// After: 使用 fixed-point，0 KB 額外開銷
int32_t calibrated = (raw_value * 125) / 10000;
```

**Step 6**：驗證

```bash
$ bloaty firmware_after.elf -- firmware_before.elf

     VM SIZE                     FILE SIZE
 --------------               --------------
 -37.5%  -50.0Ki .text       -37.5%  -50.0Ki
   [ = ]       0 .data         [ = ]       0
   [ = ]       0 .bss          [ = ]       0
 --------------               --------------
 -37.5%  -50.0Ki TOTAL       -37.5%  -50.0Ki
```

成功節省 50 KB！

---

## Summary

- **Footprint = 程式佔用的記憶體空間**，包括 code size（Flash）和 data size（RAM）
- **測量工具**：
  - `size`：快速概覽 section 大小
  - `nm --size-sort`：找出最大的 symbols
  - `bloaty`：階層分析和版本比較
  - Linker map file：追蹤 symbol 來源
- **分析流程**：基準測量 → 識別大戶 → 追蹤來源 → 分析原因 → 驗證修改
- **常見陷阱**：浮點庫、標準庫函式、過大的 static buffer、未移除的 dead code
- **數字是範例，不是常數**：不同 MCU/toolchain 會改變絕對值，但「浮點庫與完整版標準庫常常吞掉數十 KB」
  這類級距趨勢通常仍然成立——最終還是要在你的韌體上量一次
- **核心原則**：**測量，而不是猜測**
