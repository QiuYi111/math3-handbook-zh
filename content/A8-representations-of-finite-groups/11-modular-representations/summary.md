---
title: 本章小结
---

- 在特征 $p$整除 $|G|$时，$k[C_p] \cong k[x]/((x - 1)^p)$有 $p$个不可分解模 $J_1, \dots, J_p$，其中仅有 $J_1$是单模（@prop:modr-cyclic-p）。
- $k[G]$的根不是$0$。对$p$-群，平凡模是唯一的单模，且正规$p$-子群在每个单模上作用为恒等变换（@prop:modr-p-group）。
- 在代数闭的$k$上，单$k[G]$-模的个数等于$p$-正则类的个数（@def:modr-p-regular，@thm:modr-number-simples）。
- 一个模的布劳尔特征将它作用在$p$-正则元素上的特征值提升到$\mathbb{C}$中。模$p$约化所得的特征，其布劳尔特征就是普通特征（@def:modr-brauer-character，@def:modr-reduction，@prop:modr-reduction-character）。
- 不可约布劳尔特征是$p$-正则类上类函数空间的一组基。分解矩阵$D$把每个$\chi$写成这组基下的坐标；当$p \nmid |G|$时，它是单位矩阵（@thm:modr-brauer-nesbitt，@thm:modr-brauer-basis，@def:modr-decomposition，@prop:modr-small，@cor:modr-coprime）。
- 卡坦矩阵统计主不可分解模中简单因子的个数，且$C = D^{\mathsf T}D$（@def:modr-cartan，@thm:modr-cdc）。
- 块把单模和$\operatorname{Irr}(G)$分开。次数中含$p$的最高次幂的特征，是其所在块中唯一的特征；它的约化是单模，且是投射模（@def:modr-block，@thm:modr-defect-zero）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $J_j$ | $C_p$的模 $k[x]/((x - 1)^j)$，即大小为 $j$ 的若尔当块 | @sec:modr-opening |
| $[A, A]$ | 在代数 $A$ 中，交换子 $ab - ba$ 的张成空间 | @sec:modr-count |
| $\varphi_V$ | $k[G]$-模 $V$ 的布劳尔特征 | @sec:modr-brauer |
| $D$ | $G$在$p$处的分解矩阵 | @sec:modr-decomposition |
| $C$ | $k[G]$的卡坦矩阵 | @sec:modr-cartan |
