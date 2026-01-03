# 第二十一章：Stack 分析與估算

**Part VI: 嵌入式限制篇**

---

> "Stack overflow is the most insidious bug in embedded systems—it corrupts silently and strikes randomly."
> — Miro Samek

## 不可預測的崩潰

這是一個典型的 embedded 噩夢故事。

產品已經出貨，運作穩定，客戶滿意。突然，某個客戶回報：「系統會隨機重啟，沒有任何規律。」

團隊檢查了所有日誌——沒有錯誤訊息。檢查了電源——穩定。檢查了溫度——正常範圍。問題像幽靈一樣，無法重現。

三週後，問題被縮小到一個特定的使用場景：當用戶快速連續按下三個按鈕時，系統有 30% 的機率重啟。

工程師終於抓到了一個 crash dump，發現程式計數器（PC）指向一個完全無意義的位址。

答案揭曉：**Stack overflow**。

按鈕中斷處理函式巢狀呼叫了三層深的解碼邏輯，加上一個 512 bytes 的區域變數緩衝區。這個組合只在特定的操作序列下才會發生，而開發時從未測試過這種「極端」情況。

**Stack overflow 不會丟出 exception，不會留下錯誤訊息。它只是靜靜地覆寫了其他記憶體區域，讓系統在不可預測的時間點崩潰。**

這一章，我們要學習如何分析、估算、和監控 stack usage——在問題變成 field failure 之前。

---

## Stack 基礎

### 什麼是 Stack？

Stack 是一塊用於儲存以下資料的連續記憶體區域：

```text
Stack 儲存的內容：
────────────────────────────────────────
1. 函式返回位址
2. 區域變數
3. 函式參數（某些 calling convention）
4. 暫存的 register 值（caller/callee saved）
5. 中斷處理的 context
```

### Stack 成長方向

大多數架構的 stack 是向下成長的：

```text
高位址  ┌───────────────────────┐
        │  Stack 起始點         │ ← SP 初始值
        ├───────────────────────┤
        │  main() 的 frame      │
        ├───────────────────────┤
        │  func_a() 的 frame    │
        ├───────────────────────┤
        │  func_b() 的 frame    │ ← SP 目前位置
        ├───────────────────────┤
        │                       │
        │  未使用的 stack 空間   │
        │                       │
        ├───────────────────────┤
        │  Stack 保護區/底部    │
低位址  └───────────────────────┘
```

### 為什麼 Stack Size 難以估算？

```text
Static Footprint 的問題：
─────────────────────────────────────────────────────────
.text, .data, .bss    → 編譯時期完全確定
Stack                  → 執行時期才知道真正使用量

困難點：
1. 呼叫深度動態變化
2. 遞迴函式的深度
3. 函式指標呼叫
4. 中斷巢狀
5. 條件式的區域變數（不同路徑使用不同大小）
```

---

## 靜態分析工具

### GCC 的 -fstack-usage

GCC 可以為每個函式產生 stack usage 報告：

```bash
$ riscv64-unknown-elf-gcc -fstack-usage -Os -c main.c
$ cat main.su
main.c:10:5:main	64	static
main.c:25:6:process_data	256	static
main.c:50:6:handle_interrupt	128	static
```

**輸出格式**：

```text
檔案:行號:欄號:函式名稱    stack使用量(bytes)    類型

類型說明：
- static: 可以在編譯時期確定
- dynamic: 使用 VLA 或 alloca，大小不確定
- bounded: 有上限但無法精確確定
```

**實用技巧：找出最大的 stack 使用者**

```bash
$ cat *.su | sort -t$'\t' -k2 -nr | head -10
drivers/usb.c:120:6:usb_parse_descriptor	1024	static
app/json.c:45:6:parse_json_object	512	static
app/protocol.c:80:6:decode_frame	384	static
...
```

### Checkstack 腳本

Linux kernel 提供的 checkstack 腳本可以從 assembly 直接分析 stack 使用：

```bash
# 生成 assembly 並分析
$ riscv64-unknown-elf-objdump -d firmware.elf | ./checkstack.pl riscv

0x80001234 usb_parse_descriptor [firmware.elf]:	1024
0x80002468 parse_json_object [firmware.elf]:	512
0x80003690 decode_frame [firmware.elf]:	384
```

### 限制

靜態分析有其局限：

```text
靜態分析可以處理：
✅ 固定大小的區域變數
✅ 直接的函式呼叫鏈
✅ 編譯時期已知的呼叫深度

靜態分析無法處理：
❌ 遞迴深度（除非有明確上限）
❌ 函式指標呼叫
❌ 中斷巢狀的層數
❌ VLA (Variable Length Array)
❌ alloca()
```

---

## 動態測量方法

當靜態分析不足時，我們需要動態測量。

### Stack Painting（Stack 塗色法）

這是最經典的 stack usage 測量方法：

```c
#define STACK_PATTERN  0xDEADBEEF

// 啟動時將 stack 區域填滿特定 pattern
void stack_paint(void) {
    extern uint32_t _stack_start;  // linker script 定義
    extern uint32_t _stack_end;
    
    uint32_t *p = &_stack_start;
    while (p < &_stack_end) {
        *p++ = STACK_PATTERN;
    }
}

// 任意時刻測量 stack 高水位
size_t stack_get_high_water_mark(void) {
    extern uint32_t _stack_start;
    extern uint32_t _stack_end;
    
    uint32_t *p = &_stack_start;
    while (p < &_stack_end && *p == STACK_PATTERN) {
        p++;
    }
    
    return ((size_t)&_stack_end - (size_t)p);
}
```

**使用方式**：

```c
int main(void) {
    stack_paint();  // 啟動時塗色
    
    // ... 執行應用程式 ...
    
    // 定期檢查
    size_t used = stack_get_high_water_mark();
    printf("Stack high water mark: %zu bytes\n", used);
}
```

**重要**：這個方法只能測量到「曾經使用過的最大值」，無法保證未來不會超過這個值。

### Runtime Stack Monitoring

在 debug build 中加入 stack overflow 偵測：

```c
// 在每個函式入口檢查 stack
void __attribute__((no_instrument_function))
stack_check(void) {
    extern uint32_t _stack_start;
    register uint32_t sp asm("sp");

    if (sp < (uint32_t)&_stack_start + STACK_GUARD_SIZE) {
        // Stack overflow detected!
        panic("Stack overflow!");
    }
}

// GCC 的 -finstrument-functions 可以自動插入
void __attribute__((no_instrument_function))
__cyg_profile_func_enter(void *this_fn, void *call_site) {
    stack_check();
}
```

**GCC 編譯選項**：

```bash
# 自動在每個函式入口/出口插入 hook
$ gcc -finstrument-functions -Os main.c -o firmware.elf
```

**注意**：這會增加 runtime overhead 和 code size，僅用於 debug build。

---

## RTOS Task Stack Sizing

在 RTOS 環境中，每個 task 都有獨立的 stack，這讓問題更加複雜。

### FreeRTOS Stack 配置

```c
// FreeRTOS task 建立
#define TASK_STACK_SIZE  512  // words (2048 bytes on 32-bit)

xTaskCreate(
    task_function,
    "TaskName",
    TASK_STACK_SIZE,  // ← 這個值怎麼決定？
    NULL,
    tskIDLE_PRIORITY + 1,
    &task_handle
);
```

### 估算 Task Stack Size 的方法

```text
Task Stack 需求 =
    Context save size (RTOS 框架)
  + Task 函式本身的 stack usage
  + 所有可能呼叫的函式的 stack usage
  + 中斷處理（如果共用 stack）
  + 安全餘量 (通常 25-50%)
```

**FreeRTOS Context Save Size**（以 ARM Cortex-M 為例）：

```text
架構              Context Size (bytes)
──────────────────────────────────────
ARM Cortex-M0     64
ARM Cortex-M3/M4  64 (無 FPU) / 200 (有 FPU)
ARM Cortex-M7     64 (無 FPU) / 232 (有 FPU)
RISC-V RV32       64-128 (依 ABI)
```

實際的 context size 會受編譯器版本、ABI 與 RTOS port 實作影響，上表只是常見組合的代表性數字；
在你的專案裡，建議以 map file 或實測來確認精確值。

### FreeRTOS Stack 監控

FreeRTOS 提供內建的 stack high water mark 功能：

```c
// 啟用 stack overflow 檢測
#define configCHECK_FOR_STACK_OVERFLOW  2

// 取得 task 的 stack 使用量
UBaseType_t stack_remaining = uxTaskGetStackHighWaterMark(task_handle);
printf("Task stack remaining: %u words\n", stack_remaining);

// Stack overflow hook (configCHECK_FOR_STACK_OVERFLOW >= 1)
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName) {
    // 處理 stack overflow
    panic("Stack overflow in task: %s\n", pcTaskName);
}
```

### 實務建議

```text
Task Stack Sizing 最佳實踐：
──────────────────────────────────────────────────────────

1. 初始配置：先給充足的空間（如 2 KB）

2. 測量實際使用：
   - 讓系統運行，觸發所有可能的執行路徑
   - 使用 uxTaskGetStackHighWaterMark() 檢查

3. 調整配置：
   - 實際使用量 + 25-50% 安全餘量
   - 例：測得 800 bytes → 配置 1024-1200 bytes

4. 持續監控：
   - Production build 中可以保留 stack checking
   - 定期 log stack 使用統計
```

---

## Worst-Case Stack Depth (WCSD) 分析

在安全關鍵系統（汽車、醫療、航空）中，需要計算 **Worst-Case Stack Depth (WCSD)**。

### 呼叫圖分析

```text
建立呼叫圖，計算最深路徑：

main()           [64 bytes]
  ├── init()     [32 bytes]
  │     └── hal_init()  [128 bytes]
  └── loop()     [48 bytes]
        ├── read_sensor()  [96 bytes]
        │     └── spi_transfer()  [64 bytes]
        └── process()  [256 bytes]
              └── filter()  [128 bytes]

最深路徑 1: main → init → hal_init
            = 64 + 32 + 128 = 224 bytes

最深路徑 2: main → loop → process → filter
            = 64 + 48 + 256 + 128 = 496 bytes

WCSD = max(224, 496) = 496 bytes
```

### 中斷的影響

```text
在計算 WCSD 時必須考慮中斷：

Application stack usage:        496 bytes
+ Interrupt handler:            128 bytes
+ Nested interrupt (if any):    128 bytes
────────────────────────────────────────────
Total WCSD:                     752 bytes
```

### 工具支援

```text
WCSD 分析工具：
──────────────────────────────────────────────────────────
工具              平台          特點
Polyspace         商業          形式化驗證
PC-lint Plus      商業          靜態分析
StackAnalyzer     商業 (AbsInt) 專業 WCSD 分析
GCC -fstack-usage 開源          基礎，需手動計算呼叫鏈
```

---

## 常見陷阱

### 1. 大型區域變數

```c
void process_packet(void) {
    char buffer[4096];  // 4 KB 區域變數！
    // ...
}
```

**解法**：使用 static buffer 或動態配置

```c
// 改用 static（移到 .bss，不佔用 stack）
static char buffer[4096];

// 或使用 heap（如果系統允許）
char *buffer = malloc(4096);
```

### 2. 遞迴函式

```c
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);  // 深度 = n
}

// factorial(1000) 需要 ~64 KB stack！
```

**解法**：改用迴圈

```c
int factorial(int n) {
    int result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}
```

### 3. 中斷中的複雜邏輯

```c
void __attribute__((interrupt)) timer_isr(void) {
    char log_buffer[512];  // 在 ISR 中配置大 buffer
    sprintf(log_buffer, "...");
    process_complex_data();  // 呼叫複雜函式
}
```

**解法**：ISR 應該盡量簡短，複雜邏輯延後到 main loop 或 task

```c
volatile bool timer_flag = false;

void __attribute__((interrupt)) timer_isr(void) {
    timer_flag = true;  // 只設定 flag
}

void main_loop(void) {
    if (timer_flag) {
        timer_flag = false;
        process_complex_data();  // 在正常 context 處理
    }
}
```

### 4. VLA 和 alloca

```c
void process(size_t n) {
    int data[n];  // VLA - stack 使用量取決於 runtime 值
    // ...
}

void another(size_t size) {
    void *buf = alloca(size);  // 同樣的問題
    // ...
}
```

**解法**：避免使用 VLA 和 alloca，改用 static buffer 或 heap

---

## Summary

- **Stack overflow** 是 embedded 系統中最難偵測的 bug——靜默破壞，隨機崩潰
- **靜態分析**：
  - GCC `-fstack-usage`：產生每個函式的 stack usage 報告
  - 限制：無法處理遞迴、函式指標、中斷巢狀
- **動態測量**：
  - Stack painting：填充 pattern，事後檢查高水位
  - Runtime monitoring：在函式入口檢查 stack pointer
- **RTOS 環境**：
  - 每個 task 有獨立 stack，需要分別估算
  - FreeRTOS 提供 `uxTaskGetStackHighWaterMark()`
- **WCSD 分析**：安全關鍵系統需要計算最壞情況 stack 深度
- **最佳實踐**：
  - 避免大型區域變數
  - 避免遞迴
  - ISR 保持簡短
  - 配置安全餘量 (25-50%)
