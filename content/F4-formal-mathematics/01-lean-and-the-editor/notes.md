---
title: 补充阅读
---

## 历史背景

第一个用来逐行检查数学内容的程序是 Automath。N. G. de Bruijn 于 1967 年在埃因霍温开始开发它，最早的书面描述发表于 1970 年[@debruijn1970]。它的用户用形式语言写定义、命题和证明，程序按照该语言的规则逐行检查。早期篇幅最大的文本是 L. S. van Benthem Jutting 的学位论文，完成于 1977 年[@vanbenthemjutting1977]。它把兰道（Landau）的《分析基础》（*Grundlagen der Analysis*）全部录入 Automath，并由计算机验证。这部著作构造了从自然数到复数的数系。第 2 章会再次讲到 Automath 的思想，这些思想至今仍活在 Lean 中。

Leonardo de Moura 于 2013 年在微软研究院开始开发 Lean。Lean 4 是一个新版本，其中 Lean 的大部分代码都用 Lean 本身来写，2021 年发表了对它的描述[@demoura2021]。Mathlib 始于 2017 年，最初是 Lean 3 的数学库，由数学家与计算机科学家组成的社区编写[@mathlib2020]。Mathlib 迁移到 Lean 4 的工作于 2023 年 7 月 16 日宣告完成。此后 Mathlib 每周都在扩充，其版本以它所需的 Lean 版本命名，例如@sec:ide-project。

@sec:ide-help中的做法——提问的聊天渠道、最小工作示例和免费文档——都来自 Mathlib 社区[@leancommunity2026]。

## 后续内容

第 2 章会打开本章当作工具使用的那个盒子。它说明什么是项、什么是类型，为什么`2 + 2 = 4`的类型是`Prop`，以及为什么证明就是一个项。第 3 章说明策略构造了什么，以及 Lean 的内核在认可一个证明时会检查什么；在那里你会再次见到`propext`和`#print axioms`的其他公理。第 6 章把@sec:ide-help提供的帮助变成一种方法，用来查找 Mathlib 中的任意引理。第 11 章展示一个大型的 Lake 项目，即本系列的 Lean 库，并说明它的版本如何与各本书保持同步。在本书之外，F7《类型论》给出了 Lean 所检查的规则。

## 其他书籍

《Lean 4 中的定理证明》（*Theorem Proving in Lean 4*）[@avigad2024tpil]是这门语言的标准指南，也是本书第 2 至第 4 章的配套读物。《Lean 中的数学》（*Mathematics in Lean*）[@avigad2020mil]教人用 Mathlib 写证明，内容从不等式到拓扑学，并配有练习项目。两本书都免费，并且都从本章讲的安装步骤开始。社区网站[@leancommunity2026]列出了更多课程，`lean-lang.org`上的语言参考手册完整介绍了这门语言。Heather Macbeth 的《证明的机理》（*The Mechanics of Proof*）[@macbeth2023]是一本 Lean 证明的入门教材，难度相当于 F1。《自然数游戏》（*The Natural Number Game*）[@buzzard2023]在网页浏览器中运行，无需安装，很适合用来练习阅读信息视图。你所用版本的 Mathlib 的文档[@mathlib2026]是名称与陈述的标准参考。
