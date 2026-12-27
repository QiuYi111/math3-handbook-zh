---
title: 补充阅读
---

## 历史

Hensel 建立了包含$\mathbb{Q}_p$的域的算术，其基础是关于统一化元的级数 [@hensel1908]。1916 年，他把这种域中的数写成固定生成元的幂的乘积，这就是$K^\times$在@thm:lcdv-units-zero中的结构 [@hensel1916]。

给定剩余域的完备域的结构是下一个问题。Hasse 与 Schmidt 在 1934 年给出了第一个一般性处理 [@hasseschmidt1934]。Teichmüller 在 1936 年为完备剩余域找到了一种简洁的方法，所用的乘法代表正是以他的名字命名的 [@teichmuller1936]。Witt 随后用泛多项式描述了进位，第九章遵循他的思路。Cohen 在 1946 年将该理论推广到任意维数的完备诺特局部环 [@cohen1946]。

## 它用在何处

第五章把@prop:lcdv-larger-ring应用于扩张的整数环。第六章用代表元$[a]$处理非分歧扩张，用平方类处理二次扩张。第七章中，分歧群具有类似单位群的滤过，其商群在$k^\times$和$k$中。第九章构造所有具有$e_K = 1$且剩余域为完美域的完备环。第十一章用@thm:lcdv-power-index处理希尔伯特符号。

扩张$L/K$的范数把单位映为单位，它对层次的作用是通向局部类域论的第一步。T6 将进一步讨论。

## 其他书籍

[@serre1979, 第二章和第十四章] 包含了完备域和单位群的结构定理。[@neukirch1999, 第二章，第五节] 与我们的 @sec:lcdv-logarithm 和 @sec:lcdv-units 接近。[@gouvea1997, 第四章] 讨论了在 $\mathbb{Q}_p$ 上的对数和指数，并包含许多计算。[@robert2000] 继续探讨在更大域上的分析。

Mathlib 有 Witt 向量的 Teichmüller 代表，以及具有若干等价定义的类`IsDiscreteValuationRing` [@mathlib2026]。更高单位群及其商群，以及@thm:lcdv-log-exp第 2 部分中对数作为同构，是本手册 Lean 文本中尚未完成的任务。
