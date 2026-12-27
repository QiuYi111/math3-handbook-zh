---
title: 本章小结
---

- $C[0, 1]$上的分布族是紧的，当且仅当起点处的分布族是紧的，且这些分布具有一致小的模（@thm:dnsk-tightness）。紧性与有限维分布收敛合起来给出弱收敛（@prop:dnsk-fdd-tight）。没有第一个条件，仅有第二个条件是不够的（@ex:dnsk-tent）。
- 对于独立同分布的步长，其期望为$0$，方差为$(0, \infty)$，则标准化后的随机游走依分布收敛于$C[0, 1]$上的布朗运动（@thm:dnsk-donsker）。证明需要对块的最大值进行一个界估计，该界为$o(L^{-2})$（@lem:dnsk-maximal）。
- 若$h$是博雷尔测度且在$B$处几乎处处连续，则$h(\widetilde{W}_n) \Rightarrow h(B)$（@cor:dnsk-functionals）。
- 随机游走的缩放最大值依分布收敛于$\lvert B_1 \rvert$（@prop:dnsk-maximum）。超过$0$的时间部分以及最后零点的时间依分布收敛于弧线定律（@prop:dnsk-arcsine）。
- 均值为$0$、方差为$\sigma^2 \in (0, \infty)$的任意分布，都是随机区间的退出时间$\tau$处的位置$B_\tau$的分布，其中$\mathbb{E}[\tau] = \sigma^2$（@thm:dnsk-skorokhod-embedding）。
- 嵌入的随机游走接近其布朗路径。这再次证明了邓斯克定理（@prop:dnsk-donsker-embedding）。
- 对于同样的步长，几乎必然有$\limsup S_n / (\sigma \sqrt{2n \log \log n}) = 1$和$\liminf = -1$（@thm:dnsk-hartman-wintner）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\xi_k$，$S_k$ | 步长，以及随机游走 | @sec:dnsk-opening |
| $\widetilde{W}_n$ | 标准化后的随机游走，是$C[0, 1]$中的一个随机元素 | @sec:dnsk-opening |
| $E$ | 均值为$1$的指数随机变量 | @sec:dnsk-opening |
| $h$ | $C[0, 1]$ 上的实值泛函 | @sec:dnsk-space |
| $A(x)$, $g(x)$ | 上述时间 $0$ 和路径的最后一个零点 $x$ | @sec:dnsk-space |
| $\omega_x(\delta)$ | 路径的连续模 $x$ | @sec:dnsk-tightness |
| $u_{2k}$ | 简单随机游走在时间$2k$位于$0$的概率 | @sec:dnsk-uses |
| $N_n$，$L_n$ | $S_1, \ldots, S_n$中正值的个数，以及最后一步触及或穿过$0$的步 | @sec:dnsk-uses |
| $(U, V)$，$\tau$ | 随机水平，以及从$(U, V)$退出的时间 | @sec:dnsk-skorokhod |
| $B^{(n)}$ | 布朗运动 $B_{nt} / \sqrt n$ | @sec:dnsk-skorokhod |
| $\psi(t)$ | $\sqrt{2 t \log \log t}$ | @sec:dnsk-lil |

单步步长的方差为$\sigma^2$。使$h$不连续的路径集合$D_h$定义在@sec:dnsk-space中。
