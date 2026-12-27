---
title: 补充阅读
---

## 历史

费马的下降法，是他用来证明不存在面积为平方数的有理边直角三角形的方法，是本章的前身。韦伊在 [@weil1984] 中追溯了它从费马书信经欧拉和拉格朗日的发展。用现代语言说，费马在 $E_1$ 上做了一次下降，如 @prop:tdsc-x3-minus-x 所示。

恩斯特·塞尔默用下降法研究了三次曲线 $ax^3 + by^3 + cz^3 = 0$，并计算了大量表格[@selmer1951]。他发现 $3x^3 + 4y^3 + 5z^3 = 0$ 处处局部有解，但在 $\mathbb{Q}$ 上没有解。林德和赖夏特早在十年前就发现了具有相同性质的四次曲线 $2w^2 = u^4 - 17v^4$。卡斯尔斯研究了这类覆盖构成的群，并为它引入了字母 Ш。他的小书以本章的水平发展了这一理论[@cassels1991]。

伯奇和斯温纳顿-戴尔在剑桥的 EDSAC 2 计算机上编程实现了 2-下降[@birch1963]。他们编制的秩表与模 $p$ 的点数对照，引出了第 12 章的猜想。克雷莫纳把下降法、高度和模符号转化为算法，并制表列出了每一个导子较小的曲线[@cremona1997]。

## 接下来的内容

第六章计算有限域上的点数，正如 @sec:tdsc-examples 在 $p = 7$ 和 $p = 11$ 处所做的那样，并证明哈塞界。第十一章回到曲线 $E_n$，用 Tunnell 定理解决 $n = 17$。第十二章陈述 Birch 与 Swinnerton-Dyer 猜想，它预测了秩和 Ш 的阶。T16 用任意数域上的伽罗瓦上同调定义 Selmer 群和 Ш。

## 其他书籍

[@silvermantate2015, 第3章] 用 2-同构计算秩，并求出曲线 $y^2 = x^3 + px$。[@silverman2009, 第 X 章] 一般性地讨论下降，涉及 Selmer 群和 Ш，并给出 @sec:tdsc-local 中使用的局部像。[@cassels1991] 给出完整的 2-下降和覆盖理论。[@cremona1997] 以现代程序使用的形式描述了这些算法。

在 Mathlib [@mathlib2026] 中，以$e_i$为根的三次多项式是`WeierstrassCurve.twoTorsionPolynomial`。@prop:tdsc-local-test的剩余使用`ZMod`和`legendreSym`，并且$\mathbb{Q}_p$是`Padic`。下降映射、覆盖和 Selmer 群尚未在 Mathlib 中。

## 链接

T1 第 1 章给出亨泽尔提升（@thm:zn-hensel），这是$p$进检验的核心。T1 第 3 章给出勒让德符号（@def:qres-legendre）和模$2^k$的平方数（@prop:qres-mod-2k）。T1 第 9 章证明勒让德关于二次曲线的定理（@thm:dio-legendre），这是对@sec:tdsc-selmer的覆盖不成立的哈塞原理。N3 第 3 章构造$p$进数（@def:cmpl-p-adic-numbers）。本卷第 4 章证明莫德尔定理（@thm:mord-mordell），@thm:tdsc-rank-formula会用到它；还证明@sec:tdsc-isogeny背后的指标公式（@prop:mord-index-formula）。
