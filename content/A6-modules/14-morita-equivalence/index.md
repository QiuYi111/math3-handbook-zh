---
title: Morita 等价
---

一个关于$M_2(k)$的模是两个在$k$上的向量经矩阵移动而成的，而一个关于$k$的模是一个向量空间。这两个模的类别看起来相同：子模、单模和投射模对应一致，而自由模则不同（@fig:mrt-opening）。具有相同模类别的环是莫瑞等价的，莫瑞定理从一个模——即一个投射生成元——中找出所有这样的环。

::: figure fig:mrt-opening {fig=a6-mrt-opening width=0.85}
$k$与$M_2(k)$上的模之间的等价性。向量空间$M$对应于列模$M^2$，模$N$则映射回$E_{11}N$。行展示了$k$、$k^2$和$k^3$，及其像的空间维度分别为$2$、$4$和$6$。
:::

## 目标

学完本章后，你可以：

- 将每个模$M_n(R)$表示为$M^n$，对于一个$R$-模$M$，并匹配它们的子模；
- 决定模的哪些性质在等价关系下保持不变，并证明自由性不是其中之一。
- 求生成元、满幂等元以及角环 $eRe$；
- 证明关于投射生成子的Morita定理，并列出与半单环Morita等价的环；
- 证明中心与理想在莫瑞ta不变性下保持不变，并求出左阿artin环的基本环。

## 先决条件

你需要第一章的幂等元、双模和自同态环（@thm:lmod-end-of-r、@thm:lmod-end-free、@def:lmod-bimodule），以及第二章的五项引理（@thm:exsq-five）。你需要第三章的投射模（@prop:proj-columns），第五章和第六章的张量积与张量同态伴随关系（@thm:tnsm-right-exact、@thm:hadj-adjunction），以及第九章到第十三章的内容（@thm:flen-krull-schmidt、@thm:ssm-end-isotypic、@thm:artw-matrix-simple、@def:jrad-principal-indecomposable、@def:csa-brauer-equivalence）。从F6中你需要函子和自然同构（@def:eqv-equivalence）。
