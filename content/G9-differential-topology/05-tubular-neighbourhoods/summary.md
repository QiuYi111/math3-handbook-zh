---
title: 本章小结
---

- 每个子流形$S$为$M$的闭子集时，都存在一个管状邻域：法丛与$S$的一个开邻域微分同胚，其中$S$是零截面（@thm:tubn-tubular）。当$M$和$S$均为紧致时，法丛平凡当且仅当$S$是映射$M \to S^k$的正则值的原像（@prop:tubn-framed）。
- 紧致子流形的同痕可以延拓为具有紧支集的环境同痕（@thm:tubn-isotopy-extension）。因此，同痕的紧致子流形具有微分同胚的补集（@cor:tubn-complements）。对于非紧致子流形，以及仅连续的同痕族，这一结论不成立（@ex:tubn-long-knot，@ex:tubn-pulled-knot）。
- 紧致子流形的任意两个管状邻域相差一个环境同痕和法丛的同构（@thm:tubn-uniqueness）。
- 流形的边界有领状邻域（@thm:tubn-collar）。沿边界粘合而成的流形有光滑结构，且在微分同胚意义下唯一（@prop:tubn-gluing）；同痕的粘合映射得到微分同胚的结果（@prop:tubn-isotopic-gluing）。
- 在连通流形中，两个满维数的嵌入闭盘是环境同痕的；在有向情形下，要求二者都保持定向或都反转定向（@thm:tubn-disc）。
- 维数为$n \geq 2$的连通定向流形的连通和有定义，满足交换律和结合律，单位元为$S^n$（@def:tubn-connected-sum，@thm:tubn-connected-sum）。对闭流形，在度数$0$与$n$之间的上同调是直和（@prop:tubn-sum-homology）。
- 乘积的角可以磨圆，且结果在微分同胚意义下唯一（@prop:tubn-corners）。
- 到连通流形上的恰当淹没是光滑纤维丛。若有边界，其边界上的限制也必须是淹没（@thm:tubn-ehresmann）。
- $\mathbb{R}^n$的一个紧致子流形的可达距离$\tau$，是能用正规圆盘构造的管状邻域的最大恒定半径。它就是满足@thm:tubn-reach的$\varrho(x, y)$的下确界，也是$1/\kappa$和$\beta/2$中的最小值；其中$\kappa$是最大曲率，$\beta$是最短瓶颈（@prop:tubn-bottleneck）。
- 带切空间的点样本给出可达半径的上界（@alg:tubn-reach）。对截断后的场作积分，可以按数值方式给出环境同痕（@alg:tubn-flow）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\overline{D}_c\nu_S$ | 兰兰所求的$S$法向量长度不超过$c$ | @sec:tubn-tubes |
| $X_1 \cup_\varphi X_2$ | 由两个流形沿部分边界通过微分同胚粘合而成的流形 | @sec:tubn-gluing |
| $D(X)$ | 有边流形的二倍 $X$ | @sec:tubn-gluing |
| $M \# N$ | 两个同维数的连通定向流形的连通和 | @sec:tubn-discs |
| $\tau$ | 一个子流形在欧几里得空间中的可达性 | @sec:tubn-computing |
| $\varrho(x, y)$ | 过$y$且与在$x$处的切空间相切的圆的半径 | @sec:tubn-computing |
