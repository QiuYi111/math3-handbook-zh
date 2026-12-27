---
title: 洛瓦斯局部引理
---

在圆上标出24个点，并将圆切割成8块，每块包含4个连续的点。每一块与前一块共享一个点，也与后一块共享一个点。随机地将每个点染成两种颜色之一。一块区域呈现单一颜色的概率为$2 \cdot 2^{-4} = 1/8$，因此上界估计给出$8 \cdot 1/8 = 1$，但无法得出结论。然而，每一块仅与其他两块相交，且相距较远的块之间没有相互影响。本章将此类局部信息转化为一个证明：存在一种良好的染色方案，并构造出找到该方案的算法。

::: figure fig:lll-opening {fig=d4-lll-opening width=1}
一个4-一致超图有24个顶点$0, \dots, 23$，它们在一个圆上，还有8条边$E_1, \dots, E_8$，其中$E_i = \{3i - 3, \dots, 3i\}$，下标按模24计算。每条边与前一条边和后一条边各交于一个顶点。该2-染色由重采样算法（种子1）经过1次重采样得到，且没有边是单色的。
:::

第一章的第一矩法要求坏事件的期望数量小于1。局部引理则要求每个坏事件相对于其附近坏事件的数量而言是稀少的。于是，以可能极小的正概率，不会发生任何坏事件。P. Erdős 和 L. Lovász 于1975年证明了该引理，用于超图着色 [@erdoslovasz1975]。2010年，R. A. Moser 和 G. Tardos 证明了一个简单的随机搜索能够快速找到良点 [@mosertardos2010]。

## 目标

学完本章后，你可以：

- 由事件所依赖的变量找出事件的依赖图；
- 证明一般形式与对称形式的局部引理；
- 为超图着色，并满足$k$-SAT公式，其中每条边或子句只与少数其他边或子句相交；
- 提高$R(k, k)$、$R(3, k)$以及范德瓦尔登数的下界；
- 求图的列表染色，以及有向图中偶环列表染色；
- 运行重采样算法，并估计其平均步数的界。

## 先决条件

从P1：条件概率（@def:conditional-probability），相互独立性（@def:mutually-independent），@prop:cp-independent-complements，@prop:cp-multiplication-rule以及并集界（@thm:union-bound）。从D1：拉姆齐数（@def:ramsey-number）和@thm:van-der-waerden。从D3：列表染色（@def:lcol-list-assignment，@def:lcol-choosable）和有向图（@def:kcon-directed-graph）。从第一章：一致性超图（@def:fmm-hypergraph），性质B（@def:fmm-property-b），@thm:fmm-property-b-lower和@eq:fmm-ramsey-mean。从第二章：@thm:altr-ramsey-deletion和@prop:altr-r3k。
