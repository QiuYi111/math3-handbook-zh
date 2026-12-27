---
title: 本章小结
---

- 无限维空间中的有界序列不一定有在范数意义下收敛的子列。正交归一序列在与每个固定向量配对时趋于$0$（@prop:wtop-orthonormal），而$c_0$中单位向量之和与各点的配对收敛于双对偶空间中的一个点（@sec:wtop-examples）。
- 一个赋范空间的弱拓扑是其对偶空间的初始拓扑（@def:wtop-weak）。弱收敛序列是有界的（@prop:wtop-bounded）。在有限维情况下，弱拓扑与范数拓扑一致（@prop:wtop-finite-dim）；在无限维情况下，单位球面在单位球内是弱稠密的（@prop:wtop-sphere-dense）。
- 一个凸集是弱闭集，当且仅当它是范数闭集；并且弱极限是凸组合在范数意义下的极限（@thm:wtop-mazur）。连续凸函数是弱下半连续的，而弱极限可能失去范数（@cor:wtop-lower-semicontinuous）。
- $X^*$的弱*拓扑是$X$上的逐点收敛拓扑（@def:wtop-weak-star）。在$C(K)^*$上，它是连续函数积分的收敛，且映射$t \mapsto \delta_t$是到其像上的同胚（@prop:wtop-dirac）。极集是弱*闭的且凸的（@def:wtop-polar）。
- 一个对偶空间的闭单位球在弱*拓扑下是紧致的，因为它是一个紧区间乘积的闭子集（@thm:wtop-alaoglu）。对于可分空间，该单位球是可度量的，且有界序列存在弱*收敛的子列（@prop:wtop-sequential）。每个紧度量空间上的连续映射都存在不变概率测度（@prop:wtop-invariant-measure），而@alg:wtop-empirical计算了旋转的经验测度。
- $X$的球在$X^{**}$的球中是弱*稠密的（@thm:wtop-goldstine）。巴拿赫空间自反，当且仅当它的闭单位球是弱紧的；此时每个有界序列都有弱收敛的子列（@thm:wtop-reflexive-ball）。自反空间中一个在无穷远处增长的连续凸函数，在任意闭凸集上都有最小值（@prop:wtop-direct-method）。
- 在弱拓扑或弱*拓扑下的紧凸集是其极点的闭凸包（@thm:wtop-krein-milman）。$C(K)$的对偶球的极点是$\pm \delta_t$（@prop:wtop-extreme-ck）。$c_0$和$L^1[0, 1]$的球没有极点，因此这些空间不与任何对偶空间等距（@prop:wtop-c0-not-dual）。在一个代数上为零的测度的极点给出 Stone-Weierstrass 定理（@thm:wtop-de-branges）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{B}_X$ | 赋范空间$X$的闭单位球 | @sec:weak-topologies |
| $x_n \rightharpoonup x$ | $x_n$弱趋于$x$ | @sec:wtop-weak |
| $\overline{\operatorname{conv}} A$ | $A$的闭凸包 | @sec:wtop-mazur |
| $\delta_t$ | $t$处的狄拉克测度，即$C(K)$上的泛函$u \mapsto u(t)$ | @sec:wtop-weak-star |
| $^\circ$ | 集合$A$在$X^*$中的极集$A^\circ$ | @sec:wtop-weak-star |
| $\operatorname{ext} A$ | 凸集的极点集合 $A$ | @sec:wtop-krein-milman |
