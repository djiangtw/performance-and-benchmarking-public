# 前言

## 這本書是寫給誰的

這本書是為需要做效能測量和分析的軟體工程師而寫的。你可能是：

- 需要評估不同演算法或系統的開發者
- 負責效能測試的 QA 工程師
- 評估硬體平台的嵌入式系統工程師
- 需要向客戶展示效能數據的技術主管
- 對效能工程有興趣的學生

無論你的背景如何，這本書會幫助你避免常見的 benchmarking 陷阱，產出可靠、可重現、有意義的效能數據。

## 本書的結構

本書分為九個部分：

**Part I: Foundations - Benchmarking Methodology（Chapter 1-4）**
建立正確的 benchmarking 思維和方法論。涵蓋測量環境、統計方法、結果呈現。

**Part II: Tools - Classic Benchmarks & Profiling（Chapter 5-9）**
介紹各種 benchmark 工具，包括 CPU、memory、system-level、profiling 和 embedded benchmarks。

**Part III: Theory - Performance Modeling（Chapter 10-12）**
深入效能建模，包括 Roofline Model、Amdahl's Law、cache 和 branch prediction。

**Part IV: Practice - Data Structures & Algorithms（Chapter 13-15）**
實際資料結構效能分析，包括 array vs linked list、hash table vs tree、sorting algorithms。

**Part V: Advanced - Parallelism & Vectorization（Chapter 16-18）**
進階主題：SIMD、多核效能、memory allocators。

**Part VI: Embedded Constraints（Chapter 19-22）**
嵌入式系統的 footprint 分析：靜態/動態分析、compiler 優化、stack 分析、RTOS case study。

**Part VII: AI/HPC Performance（Chapter 23-29）**
現代效能領域：AI/ML benchmarks、HPC、GPU、LLM、ML compiler、Edge AI。

**Part VIII: Case Studies（Chapter 30-32）**
實戰案例分析：Web Server 優化、Database Query 優化、ML Inference 優化。

**Part IX: Synthesis（Chapter 33-35）**
綜合應用：如何做 Benchmark、如何做優化、CI/CD for Performance。

## 關於程式碼和命令

**本書的程式碼範例以 C 語言為主**，這是效能測量最常用的語言。概念可以應用到任何語言。

**本書的命令和工具以 Linux 為主**。選擇 Linux 的原因是：

1. Linux 是伺服器和嵌入式系統的主流平台
2. Linux 提供最完整的效能測量工具
3. Linux 的行為最可預測和可控制

大部分概念和方法論適用於所有作業系統。對於 Windows 和 macOS 使用者，附錄中提供了對應的工具和命令。

## 如何使用這本書

你可以按順序閱讀，也可以跳到你感興趣的章節。但我建議：

1. **先讀 Part I**：即使你有經驗，這裡的方法論會幫助你避免常見錯誤
2. **Part II-III 可選讀**：根據你需要測量的對象選擇相關章節
3. **Part IV 資料結構篇**：當你需要理解資料結構在實務中的效能表現
4. **Part V 低階優化篇**：SIMD、多核心、記憶體配置器
5. **Part VI 嵌入式篇**：當你需要分析資源受限系統的 footprint
6. **Part VII AI/HPC 篇**：當你需要處理現代 AI 和 HPC 工作負載
7. **Part VIII 實戰案例篇**：真實世界的優化範例
8. **Part IX 綜合篇**：如何做 benchmark、優化、整合到 CI/CD

每章結尾有 Summary，附錄中有練習題供讀者練習。

## 致謝

這本書的存在要感謝許多人的啟發和支持。

首先，我要感謝 **Gavin Guo** 和 **Jim Huang (jserv)**，兩位前同事，我從他們身上學到了很多——無論是直接合作，還是透過他們的出版物、演講和對效能分析工具和方法論的開源貢獻。他們在公共領域的工作持續造福各地的工程師。

我感謝 **open-source community** 創造了讓這本書成為可能的工具——perf、Valgrind、GCC、LLVM 和無數其他工具。Open-source software 的透明度讓我們能在最深層次理解 performance。

感謝透過 blogs、papers 和 conference talks 分享知識的工程師們。**Brendan Gregg** 在 performance analysis、**Fedor Pikus** 在 C++ optimization、**Ulrich Drepper** 在 memory systems 以及 **Agner Fog** 在 x86 optimization 方面的工作，塑造了我的理解並影響了這本書。

我感謝在 **SiFive**、**MIPS**、**Andes Technology**、**Broadcom**、**Western Digital** 和 **SiS** 的同事們。效能分析和 benchmarking 是我在 SiFive 的主要工作，也是我在其他公司職責的重要部分。從這些團隊獲得的實踐經驗——調試實際效能問題、建構測量基礎設施、優化生產系統——構成了本書案例和案例研究的基礎。

感謝 **early reviewers** 對草稿章節提供 feedback。你們的建議改善了材料的技術準確性和清晰度。

最後，感謝我的 **家人** 在許多晚上和週末寫作期間的耐心和支持。

## 回饋

如果你發現錯誤或有建議，歡迎聯繫：djiang.tw@gmail.com

---

*讓我們開始吧。*

