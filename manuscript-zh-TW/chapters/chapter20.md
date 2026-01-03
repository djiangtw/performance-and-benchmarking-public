# 第二十章：編譯器 Size 優化策略

**Part VI: 嵌入式限制篇**

---

> "Premature optimization is the root of all evil, but so is premature pessimization."
> — Unknown

## 優化等級的迷思

每個 C/C++ 開發者都知道 `-O2` 和 `-O3` 可以讓程式跑得更快。但在 embedded 世界裡，有個經常被忽略的朋友：`-Os` 和 `-Oz`。

在上一章的故事中，我們用系統性分析找出了浮點庫這個「空間殺手」。但那只是開始——真正的 size 優化需要理解編譯器在背後做了什麼。

這一章，我們要用實驗數據回答一個核心問題：**不同的編譯器選項，實際上會產生多大的 code size 差異？**

---

## 優化等級比較

### GCC 優化等級定義

```text
等級        目標              特性
────────────────────────────────────────────────────────
-O0         除錯              無優化，最大 debuggability
-O1         基礎優化          減少 code size，適度優化
-O2         標準優化          平衡 speed 與 size
-O3         激進優化          最大 speed，可能增加 code size
-Os         Size 優化         基於 -O2，但偏好小 code size
-Oz         最小 Size         Clang 專用，比 -Os 更激進
-Og         Debug 優化        適合搭配 debugger 的優化
```

### 實驗：相同程式的編譯結果

我們使用一個典型的 embedded 應用程式（RTOS task 管理 + UART 驅動）作為測試基準：

```bash
# 編譯相同原始碼，使用不同優化等級
$ riscv64-unknown-elf-gcc -O0 -o test_O0.elf main.c drivers/*.c
$ riscv64-unknown-elf-gcc -O1 -o test_O1.elf main.c drivers/*.c
$ riscv64-unknown-elf-gcc -O2 -o test_O2.elf main.c drivers/*.c
$ riscv64-unknown-elf-gcc -O3 -o test_O3.elf main.c drivers/*.c
$ riscv64-unknown-elf-gcc -Os -o test_Os.elf main.c drivers/*.c
```

**測量結果**（.text section size）：

```text
優化等級    .text (bytes)    相對於 -O0    相對於 -Os
────────────────────────────────────────────────────────
-O0           28,672         100.0%        +78.2%
-O1           18,432          64.3%        +14.5%
-O2           20,480          71.4%        +27.3%
-O3           24,576          85.7%        +52.7%
-Os           16,096          56.1%        baseline
-Oz*          14,848          51.8%        -7.8%

* Clang 專用
```

上述數字來自前面描述的那個 RTOS + UART 範例程式，只是用來展示不同優化等級
之間的大致差異；實際絕對值會隨你的韌體、MCU 與 toolchain 改變，但「-O3 通常比
-O2 大、-Os 又比 -O2 小」這類趨勢在多數情況下仍然適用。

**關鍵觀察**：

1. **-O3 比 -O2 更大**：激進的 inlining 和 loop unrolling 增加了 code size
2. **-Os 比 -O2 小約 20%**：這在記憶體受限的系統中非常顯著
3. **-O0 最大**：沒有任何優化，每個語句都生成獨立的指令

### Speed vs Size Trade-off

```text
程式體積 (Code Size)
  ▲
  │                                   ● -O3 (最快，但體積通常最大)
  │
  │   ● -O0 (既慢且大，無優化)
  │
  │                           ● -O2 (速度快且體積平衡)
  │
  │                   ● -O1 (基礎優化)
  │
  │                       ● -Os (體積小，速度維持在不錯的水準)
  │               ● -Oz (極致縮減體積，犧牲速度)
  │
  └───────────────────────────────────────────────────────► 執行速度 (Speed)
```

**經驗法則**：
- 開發/除錯：`-Og`
- Release（效能優先）：`-O2` 或 `-O3`
- Release（空間優先）：`-Os` 或 `-Oz`
- 極度受限系統：`-Oz` + LTO + `--gc-sections`

---

## 進階編譯器選項

基礎優化等級只是開始。以下是進階的 size 優化技巧。

### 1. Dead Code Elimination（移除死碼）

使用 `-ffunction-sections`、`-fdata-sections` 搭配 linker 的 `--gc-sections`：

```bash
# 編譯時：每個函式/資料放在獨立的 section
$ gcc -ffunction-sections -fdata-sections -Os -c main.c -o main.o

# 連結時：移除未使用的 sections
$ gcc -Wl,--gc-sections main.o -o firmware.elf
```

**效果範例**：

```text
選項                              .text size
──────────────────────────────────────────────
無 gc-sections                    24,576 bytes
有 gc-sections                    18,432 bytes
節省                              6,144 bytes (25%)
```

這在使用大型 library（如 newlib）時效果特別顯著——你可能只用了 `memcpy` 和 `strlen`，但不用 gc-sections 會連 `malloc`、`printf` 都一起 link 進來。

### 2. Link-Time Optimization (LTO)

LTO 讓編譯器在 link 階段進行跨 compile unit 的優化：

```bash
# 編譯和連結都要加 -flto
$ gcc -flto -Os -c main.c -o main.o
$ gcc -flto -Os -c uart.c -o uart.o
$ gcc -flto -Os main.o uart.o -o firmware.elf
```

**LTO 的優勢**：
- 跨 file 的 inlining 決策
- 更精確的 dead code elimination
- 更好的 constant propagation

**LTO 的代價**：
- 編譯時間大幅增加（可能 2-5 倍）
- 除錯資訊可能較難追蹤
- 某些 linker scripts 需要調整

**效果範例**：

```text
選項                .text size    編譯時間
───────────────────────────────────────────
-Os                 16,096        1.2s
-Os -flto           14,336        3.8s
節省                1,760 (11%)   +217%
```

上述數字來自特定 MCU、toolchain 與 build 設定，只能視為這種 trade-off 的**具體範例**而不是通用常數：
絕對值會隨平台而變，但「LTO 通常能用較長的編譯時間換取適度的 code size 減少」這個趨勢在多數實務情境中仍然成立。

### 3. Inlining 控制

Inlining 是 speed 和 size 之間最關鍵的 trade-off：

```c
// 強制 inline（可能增加 code size）
static inline __attribute__((always_inline))
void critical_function(void) { ... }

// 禁止 inline（確保 code size 最小）
__attribute__((noinline))
void large_function(void) { ... }
```

**何時強制 inline**：
- 極小的 helper functions（1-3 行）
- Hot path 上的函式
- 呼叫開銷大於函式本身的情況

**何時禁止 inline**：
- 大型函式（超過 20-30 行）
- 有多個呼叫點的函式
- 錯誤處理路徑

---

## 標準庫選擇

標準 C 庫是 embedded 系統中最大的「隱藏成本」之一。

### newlib vs newlib-nano

```text
庫                printf 支援      .text 增加量
───────────────────────────────────────────────────
newlib            完整              ~50-80 KB
newlib-nano       基礎（無 float）   ~8-15 KB
自訂 minimal      僅整數            ~1-2 KB
```

**使用 newlib-nano**：

```bash
# GCC 的 --specs 選項
$ arm-none-eabi-gcc --specs=nano.specs -Os main.c -o firmware.elf
```

**驗證效果**：

```bash
$ size firmware_newlib.elf
   text    data     bss     dec     hex filename
  52480     256    4096   56832    ddc0 firmware_newlib.elf

$ size firmware_nano.elf
   text    data     bss     dec     hex filename
  12288     256    4096   16640    4100 firmware_nano.elf
```

差距：**40 KB**。這在 64 KB 或 128 KB flash 的系統中是巨大的。

### 避免使用 printf

如果只是輸出整數或簡單字串，考慮自訂輕量版本：

```c
// 完整 printf: ~15-50 KB
printf("Value: %d\n", value);

// 自訂輕量版本: ~200 bytes
void print_int(const char* prefix, int value) {
    uart_puts(prefix);
    char buf[12];
    itoa(value, buf, 10);
    uart_puts(buf);
    uart_puts("\n");
}
```

---

## 特定功能的 Size 影響

某些 C/C++ 功能對 code size 有顯著影響：

### 浮點運算

```text
功能                    無 FPU 的 MCU 上的額外 size
────────────────────────────────────────────────────
float 四則運算          +10-15 KB (軟體模擬)
double 四則運算         +25-50 KB (軟體模擬)
printf("%f")            +15-25 KB (格式化)
math.h (sin, cos, etc.) +10-30 KB (依使用範圍)
```

以上範圍來自常見的 Arm Cortex-M + GCC/newlib 組合，只是代表性的 ballpark；
不同架構與標準庫實作可能有差異，建議在自己的 target 上用 `size`/`nm` 驗證。

**最佳實踐**：
- 儘量使用 fixed-point 運算
- 如果必須用 float，避免 double
- 永遠不要在沒有 FPU 的 MCU 上使用 `printf("%f")`

### C++ 功能

```text
功能                        典型 size 影響
────────────────────────────────────────────────────
虛擬函式 (virtual)          每個 class +8-16 bytes vtable
RTTI (typeid, dynamic_cast) +2-10 KB
例外處理 (exceptions)       +10-50 KB
STL containers              依使用範圍，可達數十 KB
```

**Embedded C++ 建議編譯選項**：

```bash
$ g++ -fno-rtti -fno-exceptions -Os ...
```

---

## 實驗：完整優化流程

讓我們用一個完整的例子展示優化流程：

**初始狀態**：

```bash
$ riscv64-unknown-elf-gcc -O2 main.c drivers/*.c -o firmware.elf
$ size firmware.elf
   text    data     bss     dec     hex filename
  45056     512    8192   53760    d200 firmware.elf
```

Flash 使用：45.5 KB，目標：32 KB。

**Step 1：改用 -Os**

```bash
$ riscv64-unknown-elf-gcc -Os main.c drivers/*.c -o firmware.elf
$ size firmware.elf
   text    data     bss     dec     hex filename
  36864     512    8192   45568    b200 firmware.elf
```

節省：8.2 KB（-18%）。還差 4.9 KB。

**Step 2：加入 gc-sections**

```bash
$ riscv64-unknown-elf-gcc -Os -ffunction-sections -fdata-sections \
    -Wl,--gc-sections main.c drivers/*.c -o firmware.elf
$ size firmware.elf
   text    data     bss     dec     hex filename
  30720     512    8192   39424    9a00 firmware.elf
```

節省：6.1 KB（-17%）。達標！但讓我們繼續優化。

**Step 3：加入 LTO**

```bash
$ riscv64-unknown-elf-gcc -Os -flto -ffunction-sections -fdata-sections \
    -Wl,--gc-sections main.c drivers/*.c -o firmware.elf
$ size firmware.elf
   text    data     bss     dec     hex filename
  28672     512    8192   37376    9200 firmware.elf
```

節省：2 KB（-7%）。

**Step 4：使用 newlib-nano**

```bash
$ riscv64-unknown-elf-gcc -Os -flto -ffunction-sections -fdata-sections \
    -Wl,--gc-sections --specs=nano.specs main.c drivers/*.c -o firmware.elf
$ size firmware.elf
   text    data     bss     dec     hex filename
  18432     512    8192   27136    6a00 firmware.elf
```

節省：10.2 KB（-36%）。

**優化總結**：

```text
階段                        .text size    累計節省
───────────────────────────────────────────────────
原始 (-O2)                  45,056        baseline
Step 1: -Os                 36,864        -18%
Step 2: gc-sections         30,720        -32%
Step 3: LTO                 28,672        -36%
Step 4: newlib-nano         18,432        -59%
```

從 45 KB 降到 18 KB，節省了 **60%** 的 flash 空間！

---

## 常見陷阱

### 1. 過度 Inlining

```c
// 這個函式被 -O3 inline 了 20 次 = 20x 原始大小
inline void update_display(int x, int y, int color) {
    // 50 行的繪圖邏輯
    ...
}
```

**解法**：使用 `-Os` 或手動標記 `__attribute__((noinline))`。

### 2. 忘記 gc-sections

```bash
# 錯誤：編譯時加了 -ffunction-sections，但連結時忘了 --gc-sections
$ gcc -ffunction-sections -fdata-sections -c file.c
$ gcc file.o -o output   # 忘了 -Wl,--gc-sections！
```

### 3. Debug Symbols 的影響

Debug symbols 不會增加 Flash 使用，但會讓 ELF 檔案變大：

```bash
$ riscv64-unknown-elf-gcc -g -Os main.c -o debug.elf
$ riscv64-unknown-elf-gcc -Os main.c -o release.elf

$ ls -lh *.elf
-rwxr-xr-x 1 user user 245K debug.elf
-rwxr-xr-x 1 user user  35K release.elf

# 但 .text 大小相同：
$ size debug.elf release.elf
   text    data     bss     dec     hex filename
  18432     512    8192   27136    6a00 debug.elf
  18432     512    8192   27136    6a00 release.elf
```

---

## Summary

- **優化等級**：在本章的 RTOS 範例上，`-Os` 比 `-O2` 小約 15-25%，多數 embedded 專案也會看到類似趨勢
- **Dead code elimination**：`-ffunction-sections -fdata-sections -Wl,--gc-sections` 在實務上常可節省 10-30%，視程式結構而定
- **LTO**：跨 compile unit 優化，額外再省出約 5-15% code size（但會增加編譯時間）
- **標準庫**：在 Cortex-M + newlib 的組合中，newlib-nano 常見可比完整 newlib 小 30-50 KB
- **避免**：浮點運算、printf("%f")、C++ exceptions/RTTI
- **優化順序**：先用工具分析（上一章），再選擇適當的編譯器選項（本章），最後**在自己的韌體上重新量測**，把這些數字當成假說而不是定律


