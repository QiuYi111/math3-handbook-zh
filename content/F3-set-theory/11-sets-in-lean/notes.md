---
title: 补充阅读
---

## 历史

Lean 是一种定理证明器和编程语言，由 Leonardo de Moura 和 Sebastian Ullrich 于 2021 年描述了其第 4 版 [@demoura2021]。其数学库 Mathlib 于 2020 年由社区介绍 [@mathlib2020]。第11.5节中的预集和模型`ZFSet`来自 Mario Carneiro 编写的 Mathlib 中的两个文件。其版权信息注明的年份是 2018 年，这些文件来自该库的 Lean 3 版本。

Lean 的核心库用选择证明排中律，其论证在其源码中称为 Diaconescu 定理。正如第11.4节所说，该证明还用到命题外延性和函数外延性公理。

Jesse Michael Han 和 Floris van Doorn 的 Flypitch 项目在 Lean 中给出了连续统假设独立性的形式化证明 [@han2020]。Han 于 2018 年 8 月在匹兹堡大学启动该项目。ZFC 不能证明连续统假设的证明于 2019 年 4 月完成，两个方向的证明于 2019 年 9 月完成。它使用布尔值模型：用 Cohen 力迫证明连续统假设不成立，用在可数序列下封闭的力迫证明连续统假设本身成立。

## 后续内容

F4 研究 Lean 底层的类型论：项、类型、宇宙和内核规则。本章只用到了该理论的宇宙和商，没有用它的规则。F9 在纸面上用力迫证明了连续统假设的独立性，而 Flypitch 是在 Lean 中完成的。

## 其他书籍

关于 Mathlib 的论文 [@mathlib2020] 解释了该库的设计，包括它的类型类和命名约定。关于 Lean 4 的论文 [@demoura2021] 描述了该系统。Mathlib 文件`Mathlib/SetTheory/ZFC/PSet.lean`和`Mathlib/SetTheory/ZFC/Basic.lean`是第11.5节的来源，其注释解释了构造过程。
