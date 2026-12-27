---
title: 奇异球面
---

你有两个光滑流形，有人给你一个它们之间的同胚。是否必然存在一个微分同胚？对于曲线和曲面，答案是肯定的。但对于维度为$7$的球面，答案是否定的。如何证明，当拓扑工具表明这两个流形完全相同时，如此灵活的微分同胚却不存在？@fig:exot-opening展示了第一个困难。

::: figure fig:exot-opening {fig=g9-exot-opening width=1.0}
一个带两个坐标网格的拓扑球面。（a）通常的坐标。（b）穿过赤道时坐标会旋转，且在赤道处有拐角。在2维球面上，一个同胚可以修复这种现象。在$S^7$上，存在无法通过任何同胚修复的坐标系 atlas。
:::

这个证明使用了本书中的几乎所有内容：向量丛、具有两个临界点的莫尔斯函数、沿边界粘合的流形、签名以及h-同胚定理。其中一个事实来自外部，即维度为$8$的签名定理。它指出，某组整数的组合能被$7$整除。而对于米尔诺流形来说，这并不成立。

证明之后，我们要问：有多少个奇异球？同一维数的同伦球构成一个群，当维数为$7$时，该群有$28$个元素。

如果你自学且没有上课，先看@sec:exot-opening到@sec:exot-invariant：它们包含奇异球面存在的完整证明，只用到庞特里亚金类的那个事实框。你可以先跳过@prop:exot-p1-bundle的证明。@sec:exot-plumbing是另一个流形上的第二版证明。@sec:exot-group需要第九章的内容，可以稍后再读，它的@lem:exot-sum-cobordism的证明也可以暂时搁置。@sec:exot-table是一份没有证明的报告，你可以随时阅读。

## 目标

学完本章后，你可以：

- 用四元数把米尔诺丛沿$S^4$粘起来，并计算它们的同调；
- 用一个显式函数说明这样的流形与$S^7$同胚；
- 解释签名定理如何排除与$S^7$的微分同胚，并计算模$7$的数；
- 沿树状结构把圆盘丛做管接，并从矩阵读出边界的同调；
- 加入同伦球面，并证明它们构成一个群；
- 用一个低一维球面上的微分同胚来描述一个同伦球面。
- 读这些群的阶数表，并计算由伯努利数给出的部分；
- 说明关于球面的光滑结构，哪些已知，哪些还未解决。

## 预备知识

第九章：你需要同伦球面和 h-配边（@def:hcob-homotopy-sphere、@prop:hcob-homology-form、@thm:hcob-poincare、@cor:hcob-diffeomorphic）。第八章：你需要书中所述的签名定理（@eq:cobd-l-genus）。第七章：你需要柄（@lem:hndl-side）、对偶分解（@prop:hndl-dual）、带边流形的相交形式（@def:hndl-form-boundary、@prop:hndl-radical）以及矩阵$E_8$（@ex:hndl-e8）。第六章：你需要 Reeb 定理（@thm:mrse-reeb）。第五章：你需要粘合与圆盘定理（@prop:tubn-gluing、@thm:tubn-disc）以及连通和（@thm:tubn-connected-sum）。第四章：你需要欧拉数（@def:oint-euler-number）。G5：你需要带乘积的上同调和对偶（@thm:cup-kunneth、@thm:pdual-duality），以及 Mayer–Vietoris 序列（@thm:exc-mayer-vietoris）。G4：你需要由粘合映射得到的向量丛（@thm:vbd-cocycle）。
