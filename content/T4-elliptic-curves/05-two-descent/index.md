---
title: 用 2-下降计算秩
---

6 是边长为 3、4 和 5 的直角三角形的面积。在曲线 $y^2 = x^3 - 36x$ 上，这个三角形对应于点 $(-3, 9)$。该曲线还有三个阶为 2 的点，它们是它与 $x$ 轴的交点（@fig:tdsc-opening）。在忽略挠元的意义下，$(-3, 9)$ 是有理点的唯一来源吗？换句话说，这条曲线的秩是否等于 1？

::: figure fig:tdsc-opening {fig=t4-tdsc-opening width=0.95}
曲线 $y^2 = x^3 - 36x$ 是同余数 6 对应的曲线。它的三个二阶点是 $(-6, 0)$、$(0, 0)$ 和 $(6, 0)$。点 $P = (-3, 9)$ 来自边长为 3、4 和 5 的三角形，$2P = (25/4, -35/8)$ 位于右支上。
:::

第四章证明 $E(\mathbb{Q})$ 是有限生成的（@thm:mord-mordell），所以 $E(\mathbb{Q}) \cong E(\mathbb{Q})_{\mathrm{tors}} \times \mathbb{Z}^r$。第三章计算了挠群。本章计算亏格 $r$ 的曲线的秩，这些曲线的三个二阶点都是有理点。

这个工具是一个同态 $\delta$，从 $E(\mathbb{Q})$ 到平方类对，其核为 $2E(\mathbb{Q})$。它的像有 $2^{r+2}$ 个元素，并且落在我们可以写出的一份有限的对列表 $(d_1, d_2)$ 中。一对当且仅当对应的某条曲线（即它的一个 2-覆盖）有有理点时，才在像中。

所以，秩来自两次搜索。在 $\mathbb{R}$ 上的测试和在 $p$ 进数上的测试会排除点对；找到点则能确认点对。当两者一致时，秩就确定了。当两者不一致时，差距由 Selmer 群和 Tate–Shafarevich 群衡量。它们引向第 12 章的 Birch 与 Swinnerton-Dyer 猜想。

## 目标

学完本章后，你可以：

- 定义下降映射 $\delta$，并证明它是同态，其核为 $2E(K)$；
- 列出候选对 $(d_1, d_2)$，并写出每一对的 2-覆盖；
- 用实点，或模 8、模奇素数的同余，排除某个覆盖；
- 计算小$n$时$y^2 = x^3 - n^2x$的秩，并判断$n$是否为同余数；
- 把通过 @sec:mord-weak 的 2-同构进行的下降作为一次计算来做；
- 定义 Selmer 群和 Tate–Shafarevich 群，并解释为什么下降法可能求不出秩。

## 预备知识

本章需要第四章的莫德尔定理（@thm:mord-mordell）、秩（@def:mord-rank），以及 2-同构的映射 $\alpha$ 和 $\bar{\alpha}$ 与指标公式（@prop:mord-alpha-hom、@prop:mord-index-formula）。需要第三章的阶为 2 的点（@prop:tors-order-two）。需要第二章的群运算规则（@def:glaw-group、@thm:glaw-group-law）和实点（@prop:glaw-real-components）。需要 A3 中有限生成阿贝尔群的结构（@thm:fab-structure）。需要 T1 中的亨泽尔提升（@thm:zn-hensel）、勒让德符号（@def:qres-legendre）、模 $2^k$ 的奇平方（@prop:qres-mod-2k）、勒让德圆锥曲线定理（@thm:dio-legendre）和同余数。需要 N3 中的 $p$ 进数（@def:cmpl-p-adic-numbers）。
