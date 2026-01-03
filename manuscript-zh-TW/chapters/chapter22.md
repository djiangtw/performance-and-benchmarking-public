# 第二十二章：RTOS Footprint 案例分析

**Part VI: 嵌入式限制篇**

---

> "The best RTOS is the one that fits your constraints—memory, CPU, and development time."
> — Colin Walls

## 選擇 RTOS 的真正挑戰

「我們的 MCU 只有 64 KB flash 和 8 KB RAM，應該選哪個 RTOS？」

這是 embedded 開發者最常問的問題之一。網路上有無數的比較文章，但很少有人用**數據驅動**的方式回答這個問題。

這一章，我們不談行銷話術，不談功能清單。我們用工具測量，用數據說話。

我們將分析三個主流 RTOS 的 footprint：
- **FreeRTOS**：最普及的開源 RTOS
- **Zephyr**：現代化的 IoT RTOS
- **RT-Thread**：來自中國的高人氣 RTOS

---

## 測量方法論

在比較之前，我們需要建立公平的測量條件。

### 測試平台

```text
硬體：QEMU 模擬器（避免硬體差異）
目標：ARM Cortex-M4 (無 FPU)
編譯器：GCC 13.2 (arm-none-eabi)
優化選項：-Os -flto -ffunction-sections -fdata-sections -Wl,--gc-sections
```

後面所有 footprint 數據都在這個特定環境下量測，目的是比較幾個 RTOS 在**相同條件**下的相對差異；
換成實際開發板或不同 MCU/編譯器時，絕對值會改變，但像是「加上 shell/console 會多出十幾 KB」
這種等級上的趨勢通常仍然成立。

### 測試場景

我們定義三個測試場景：

```text
場景 1：Minimal（最小配置）
- 僅 kernel scheduler
- 1 個 task
- 無其他功能

場景 2：Basic（基礎配置）
- Kernel + semaphore + queue
- 3 個 tasks
- Timer service

場景 3：Typical（典型配置）
- 場景 2 + shell/console
- 5 個 tasks
- 動態記憶體配置
```

### 測量方法

```bash
# 對每個 RTOS 和場景：
$ arm-none-eabi-size firmware.elf
$ arm-none-eabi-nm -S --size-sort firmware.elf > symbols.txt
$ bloaty firmware.elf -d compileunits > modules.txt
```

---

## FreeRTOS 分析

### Minimal 配置

```c
// FreeRTOS minimal configuration
#define configUSE_PREEMPTION              1
#define configUSE_IDLE_HOOK               0
#define configUSE_TICK_HOOK               0
#define configMINIMAL_STACK_SIZE          64
#define configTOTAL_HEAP_SIZE             1024
#define configMAX_PRIORITIES              4
#define configUSE_MUTEXES                 0
#define configUSE_SEMAPHORES              0
#define configUSE_TIMERS                  0
#define configUSE_QUEUE_SETS              0
```

**測量結果**：

```text
$ arm-none-eabi-size freertos_minimal.elf
   text    data     bss     dec     hex filename
   3584     120    1152    4856    12f8 freertos_minimal.elf

Section 分布：
  .text   = 3,584 bytes (kernel code)
  .data   = 120 bytes (初始化資料)
  .bss    = 1,152 bytes (heap + TCB)
```

**主要組成**：

```bash
$ arm-none-eabi-nm -S --size-sort freertos_minimal.elf | head -10
20000100 00000400 B ucHeap           # 1024 bytes heap
08000a40 00000280 T xTaskCreate
08000cc0 00000200 T vTaskSwitchContext
08000ec0 00000180 T xTaskIncrementTick
08001040 00000140 T prvIdleTask
...
```

### 功能 vs Footprint 表

```text
FreeRTOS 功能對 footprint 的影響：

功能                        .text 增加    .bss 增加
────────────────────────────────────────────────────
基礎 kernel (1 task)        3,584         1,152
+ Semaphores                +320          +0
+ Mutexes                   +480          +0
+ Queues                    +640          +0
+ Timers                    +1,024        +256
+ Task notifications        +256          +0
+ Event groups              +512          +64
────────────────────────────────────────────────────
典型配置                    ~6,500        ~1,500
```

---

## Zephyr 分析

Zephyr 使用 Kconfig 進行精細配置。

### Minimal 配置

```text
# prj.conf for Zephyr minimal
CONFIG_KERNEL=y
CONFIG_MAIN_THREAD_PRIORITY=0
CONFIG_MAIN_STACK_SIZE=512
CONFIG_IDLE_STACK_SIZE=256
CONFIG_HEAP_MEM_POOL_SIZE=0
CONFIG_MINIMAL_LIBC=y

# 關閉不需要的功能
CONFIG_PRINTK=n
CONFIG_LOG=n
CONFIG_SHELL=n
```

**測量結果**：

```text
$ arm-none-eabi-size zephyr_minimal.elf
   text    data     bss     dec     hex filename
   5120     256    1280    6656    1a00 zephyr_minimal.elf
```

**分析**：Zephyr minimal 比 FreeRTOS 大約 1.5 KB（.text）。這是因為 Zephyr 有更完整的抽象層和裝置模型。

### 功能 vs Footprint 表

```text
Zephyr 功能對 footprint 的影響：

功能                        .text 增加    .bss 增加
────────────────────────────────────────────────────
基礎 kernel                 5,120         1,280
+ Semaphores                +128          +0
+ Mutexes                   +256          +0
+ Queues (k_msgq)           +384          +0
+ Timers                    +512          +128
+ Shell                     +12,000+      +2,000+
+ Logging                   +4,000+       +1,000+
+ Networking                +50,000+      +10,000+
────────────────────────────────────────────────────
典型配置（無 shell）        ~7,000        ~1,500
典型配置（含 shell）        ~20,000       ~4,000
```

---

## RT-Thread 分析

RT-Thread 有 nano 版本，專門針對極小 footprint。

### Minimal 配置（RT-Thread Nano）

```c
// rtconfig.h for RT-Thread Nano
#define RT_THREAD_PRIORITY_MAX  8
#define RT_TICK_PER_SECOND      1000
#define RT_USING_OVERFLOW_CHECK
#define RT_USING_HOOK
#define RT_USING_IDLE_HOOK

// 關閉大部分功能
// #define RT_USING_SEMAPHORE
// #define RT_USING_MUTEX
// #define RT_USING_MAILBOX
// #define RT_USING_MESSAGEQUEUE
```

**測量結果**：

```text
$ arm-none-eabi-size rtthread_minimal.elf
   text    data     bss     dec     hex filename
   2816     96      896    3808    ee0 rtthread_minimal.elf
```

**分析**：RT-Thread Nano 是三者中最小的，僅 2.8 KB .text。

### 功能 vs Footprint 表

```text
RT-Thread 功能對 footprint 的影響：

功能                        .text 增加    .bss 增加
────────────────────────────────────────────────────
RT-Thread Nano              2,816         896
+ Semaphores                +192          +0
+ Mutexes                   +256          +0
+ Mailbox                   +320          +0
+ Message Queue             +448          +0
────────────────────────────────────────────────────
完整 RT-Thread              20,000+       4,000+
（含 FinSH shell, device framework）
```

---

## 比較總結

### Minimal 配置比較

```text
RTOS              .text      .data      .bss       Total
──────────────────────────────────────────────────────────
RT-Thread Nano    2,816      96         896        3,808
FreeRTOS          3,584      120        1,152      4,856
Zephyr            5,120      256        1,280      6,656
```

**視覺化比較**：

```text
.text size (bytes):

RT-Thread Nano  ████████████ 2.8K
FreeRTOS        ████████████████ 3.6K
Zephyr          ████████████████████ 5.1K

                └────────┴────────┴────────┘
                0        2K       4K       6K
```

### 典型配置比較

```text
RTOS              .text      .data      .bss       Total
──────────────────────────────────────────────────────────
FreeRTOS          6,500      200        1,500      8,200
RT-Thread Nano    5,500      150        1,200      6,850
Zephyr            7,000      300        1,500      8,800
```

### 含 Shell/Console 比較

當需要除錯 console 時，footprint 差異更大：

```text
RTOS + Shell      .text      .data      .bss       Total
──────────────────────────────────────────────────────────
FreeRTOS+CLI      10,000     400        2,000      12,400
RT-Thread+FinSH   18,000     800        3,500      22,300
Zephyr+Shell      20,000     1,000      4,000      25,000
```

---

## 深入分析：什麼佔用了空間？

讓我們用 `bloaty` 深入分析 FreeRTOS：

```bash
$ bloaty freertos_typical.elf -d compileunits

    VM SIZE                  FILE SIZE
 --------------            --------------
  38.2%  2.48Ki tasks.c     38.2%  2.48Ki
  18.5%  1.20Ki queue.c     18.5%  1.20Ki
  12.3%    816B list.c      12.3%    816B
  10.8%    712B timers.c    10.8%    712B
   8.5%    560B heap_4.c     8.5%    560B
   5.4%    352B port.c       5.4%    352B
   ...
```

**tasks.c 為什麼這麼大**？

```bash
$ arm-none-eabi-nm -S --size-sort freertos_typical.elf | grep "T " | head -5
08000c40 000002a0 T xTaskCreate
08000ee0 00000200 T vTaskSwitchContext
08001100 00000180 T xTaskIncrementTick
08001280 00000140 T vTaskDelay
08001400 00000100 T prvIdleTask
```

`xTaskCreate` 和 `vTaskSwitchContext` 是最大的函式，這是無法避免的——它們是 scheduler 的核心。

---

## 選擇建議

根據測量數據，我們可以給出以下建議：

### 選擇 FreeRTOS 當...

```text
✅ 需要廣泛的社群支援和文件
✅ 需要 Amazon 雲端整合 (AWS IoT)
✅ 記憶體限制不是最嚴格的（≥ 32 KB flash）
✅ 團隊已經熟悉 FreeRTOS API
```

### 選擇 Zephyr 當...

```text
✅ 需要現代化的 build system (CMake + Kconfig)
✅ 需要完整的 networking stack
✅ 需要藍牙支援
✅ 記憶體較充裕（≥ 128 KB flash）
✅ 需要 Linux Foundation 支持的長期維護
```

### 選擇 RT-Thread Nano 當...

```text
✅ 記憶體極度受限（16-32 KB flash）
✅ 只需要基本的 RTOS 功能
✅ 不需要複雜的驅動框架
✅ 需要最小的學習曲線
```

### 決策流程圖

```text
                    ┌─────────────────────────────┐
                    │ Flash 大小是否 < 32 KB？    │
                    └─────────────────────────────┘
                               │
              ┌────────────────┴────────────────┐
              ▼                                 ▼
             是                                否
              │                                 │
              ▼                                 ▼
   ┌──────────────────┐           ┌─────────────────────────────┐
   │ RT-Thread Nano   │           │ 是否需要 Networking/BLE？    │
   └──────────────────┘           └─────────────────────────────┘
                                              │
                             ┌────────────────┴────────────────┐
                             ▼                                 ▼
                            是                                否
                             │                                 │
                             ▼                                 ▼
                   ┌──────────────────┐          ┌──────────────────┐
                   │ Zephyr           │          │ FreeRTOS         │
                   └──────────────────┘          └──────────────────┘
```

---

## 優化技巧

無論選擇哪個 RTOS，以下技巧可以進一步減少 footprint：

### 1. 減少 Task 數量

```text
每個 Task 的開銷：
- TCB (Task Control Block): 80-120 bytes
- Stack: 通常 256-1024 bytes
- 總計: 300-1100 bytes per task

5 個 tasks vs 3 個 tasks 可能相差 1-2 KB RAM
```

### 2. 減少 Priority 數量

```text
FreeRTOS:
configMAX_PRIORITIES = 4 vs 32

較少的 priority 層級意味著較小的 ready list
```

### 3. 使用 Static Allocation

```c
// FreeRTOS static allocation
StaticTask_t task_buffer;
StackType_t task_stack[256];

xTaskCreateStatic(
    task_function,
    "Task",
    256,
    NULL,
    1,
    task_stack,      // 用戶提供的 stack
    &task_buffer     // 用戶提供的 TCB
);

// 這樣可以避免 heap 管理的 overhead
```

### 4. 關閉除錯功能

```c
// FreeRTOS
#define configUSE_TRACE_FACILITY        0
#define configGENERATE_RUN_TIME_STATS   0
#define configRECORD_STACK_HIGH_ADDRESS 0
```

```text
# Zephyr
CONFIG_DEBUG=n
CONFIG_ASSERT=n
CONFIG_TRACING=n
```

---

## Summary

- **測量方法論**：公平比較需要相同的編譯器、優化選項、和功能配置
- **Minimal footprint 排名**（在本章的 QEMU Cortex-M4 測試環境中）：
  1. RT-Thread Nano (~2.8 KB .text)
  2. FreeRTOS (~3.6 KB .text)
  3. Zephyr (~5.1 KB .text)
- **功能對 footprint 的影響**：Shell/Console 可能增加 10-15 KB
- **選擇建議**：
  - 極小記憶體 → RT-Thread Nano
  - 需要 networking → Zephyr
  - 一般用途 → FreeRTOS
- **優化技巧**：減少 task 數量、使用 static allocation、關閉除錯功能
- **核心原則**：**用數據選擇 RTOS，而不是行銷話術**；本章給出的數字是具體範例，
  真正的決策仍應在你的目標硬體與實際組態上重跑同樣的分析。
