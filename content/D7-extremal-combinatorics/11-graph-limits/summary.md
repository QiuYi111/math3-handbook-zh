---
title: 本章小结
---

- 图元是一个对称的博雷尔函数$W \colon [0, 1]^2 \to [0, 1]$（@def:glim-graphon）。每个图$G$都是图元$W_G$，同态密度相同（@def:glim-hom-density，@prop:glim-step-density）。
- 割范数是两个集合的乘积上积分的最大值，取绝对值（@def:glim-cut-norm）。对于阶梯函数，它是有限的最大值（@lem:glim-cut-functions）。割距离取点的最佳重排（@def:glim-cut-distance）。
- 计数引理：$\lvert t(H, U) - t(H, W) \rvert \le e(H) \, \delta_\square(U, W)$（@thm:glim-counting）。
- 每个图元序列都有子序列在割距离下收敛（@thm:glim-compactness）。证明使用弱正则性引理（@lem:glim-weak）和阶梯函数的鞅。
- W-随机图$\mathbb{G}(n, W)$几乎必然收敛到$W$（@thm:glim-sampling）。所以每个图元都是图的极限。
- 所有密度都收敛，当且仅当序列在割距离下收敛。两个同态密度相同的图元，割距离为0（@thm:glim-equivalence）。
- 关于具有$\varepsilon$和$\delta$的图的定理，可以借助反例的极限来证明。例子有移除引理（@thm:glim-removal）和无三角形图的稳定性（@prop:glim-stability）。拟随机图是指极限为常数的图（@prop:glim-quasirandom）。
- 若对所有图元$W$都有$t(H, W) \ge t(K_2, W)^{e(H)}$（@def:glim-sidorenko），则称图$H$具有Sidorenko性质。森林、偶环和完全二部图都具有该性质（@prop:glim-sidorenko-basic），每个有一侧一个顶点与另一侧所有顶点都相邻的二部图也具有该性质（@thm:glim-cfs）。
- Sidorenko猜想说，每个二部图都具有该性质。强迫猜想说，对于含环的二部图，只有常数图元能使等式成立（@def:glim-forcing，@prop:glim-forcing）。一篇2026年9月的预印本（未经同行评审）声称这两个猜想都不成立（@sec:glim-status）。对于4-环，只有常数图元能使等式成立（@exr:glim-c4-equality）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W_G$ | 图$G$的图元 | @sec:glim-graphons |
| $t(H, W)$, $t(H, G)$ | $H$在$W$或在$G$中的同态密度 | @sec:glim-graphons |
| $d_W(x)$ | 点$x$在$W$中的度数 | @sec:glim-graphons |
| $\lVert U \rVert_\square$ | $U$的割范数 | @sec:glim-cut-distance |
| $W^\varphi$ | 图元$W$经重排$\varphi$后得到的图元 | @sec:glim-cut-distance |
| $\delta_\square(U, W)$ | $U$与$W$的割距离 | @sec:glim-cut-distance |
| $W_{\mathcal{P}}$ | $W$在分区$\mathcal{P}$的各个块上的平均值 | @sec:glim-compactness |
| $\mathbb{G}(n, W)$ | 有$n$个顶点的W-随机图 | @sec:glim-sampling |
| $m(x)$, $\kappa(y \mid x)$ | 一条随机边两端点的密度，以及在给定$x$时另一端点的密度 | @sec:glim-sidorenko |
