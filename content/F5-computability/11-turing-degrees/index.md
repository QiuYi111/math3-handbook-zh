---
title: 度以及弗里德伯格和穆钦的优先方法
---

第十章通过带 oracle 的归约来比较集合。本章将能相互归约的集合归为度，并研究它们的顺序。Post 在 1944 年问：每个不可判定的可枚举集是否都与$K$一样难？Friedberg 和 Muchnik 用新的证明方法回答：不是。

::: figure fig:tdeg-opening {fig=f5-tdeg-opening width=0.9}
可枚举集的图灵度。$\mathbf{0}$，即可判定集的度，位于最底层；$\mathbf{0}'$，即$K$的度，位于最顶层。弗里德伯格和穆钦构造的集合$A$和$B$的度$\mathbf{a}$与$\mathbf{b}$严格位于两者之间，且谁也不低于谁。
:::

前四节使用多一归约。创造性集是与$K$一样难的可枚举集，而 Post 的简单集不是创造性集。后三节使用图灵归约，并按阶段构造集合。Go 包是`examples/F5/priority`。

## 目标

学完本章后，你可以：

- 定义 m-度和图灵度，以及它们的顺序、并和跳跃；
- 证明$K$以及包含$\mathsf{Q}$的一致理论的定理集都是创造性集；
- 证明 Myhill 的定理：创造性集是$1$-完全的，且$1$-等价的集合可计算同构；
- 构造一个简单集，并证明它不是创造性的。
- 通过有限扩张构造两个在$\mathbf{0}'$之下的不可比较的度；
- 跟随有限损伤的优先构造，并证明弗里德伯格和穆钦的定理。

## 先决条件

来自 F1：康托尔定理（@thm:cantor-power-set）。来自 F2：来回对应（@thm:dfn-cantor）。来自第6至第8章：s-m-n 定理（@thm:halt-smn）、归约（@def:rice-many-one）、可枚举集（@def:cenum-ce）和带参数的递归定理（@prop:cenum-parameters）。来自第9和第10章：Rosser 的比较（@prop:ginc-rosser）、oracle（@def:ahier-oracle）、使用原理（@prop:ahier-use）和跳跃（@thm:ahier-jump）。
