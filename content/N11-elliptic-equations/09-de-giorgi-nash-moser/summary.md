---
title: 本章小结
---

- 对于一个仅满足有界、可测且椭圆性的矩阵$A$，其解可能粗糙至$r^\alpha \cos \theta$，具有$\alpha = \sqrt{a_0 / a_1}$（@prop:edg-sharp-exponent）。没有一个指数能同时对所有$A$成立。
- Caccioppoli不等式在每一高度上对$(u - k)_+$成立（$k$）（@lem:edg-caccioppoli）。结合Sobolev不等式，可得到一个递推关系$y_{j+1} \le K b^j y_j^{1+\beta}$，且当$y_0$较小时（@lem:edg-fast-convergence）有$y_j \to 0$。因此，一个亚解可以被其$2$阶平均值的倍数所限制（@thm:edg-bounded）。
- 具有有限能量的函数需为每一级之间的跃迁支付代价（@lem:edg-isoperimetric）。因此，若一个次解$w$满足$w \le 1$，且在某个确定大小的部分上满足$w \le 0$，则在较小的球内有$w \le 1 - \eta$（@lem:edg-oscillation）。
- 每个弱解都是 Hölder 连续的，其指数只依赖于$n$、$q$、$a_0$和$a_1$（@thm:edg-holder）。每换一个球，振幅就减少一个固定比例。
- 上解$u \ge 0$满足$m_p(u, B_{R/2}) \le C \inf_{B_{R/2}} u$，其中$0 < p < \frac{n}{n-2}$（@thm:edg-weak-harnack）；解$u \ge 0$满足$\max_K u \le C \min_K u$（@thm:edg-harnack）。在$\mathbb{R}^n$上从下方有界的解必为常数（@cor:edg-liouville）。
- 如果$U$的补集在每个边界点周围的小球中都占据固定比例，那么边界值为 Hölder 连续的解在$\bar U$上也是 Hölder 连续的（@thm:edg-boundary）。特征函数在每个有界区域内都有界（@prop:edg-eigenfunctions）。
- $\operatorname{div} \nabla G(\nabla u) = 0$的弱解在$G$光滑且满足$a_0 I \le D^2 G \le a_1 I$（@thm:edg-smooth）时是光滑的。
- 每个$A$的格林函数介于$|x - y|^{2-n}$的两个倍数之间，正则边界点是$\Delta$的边界点（见@sec:edg-green）。
- 小规模的周期性混合物可视为一个常数矩阵 $\bar A$（@prop:edg-homogenization）。它介于调和平均与算术平均之间，而$a$与$b$的棋盘式排列给出 $\sqrt{ab}$（@prop:edg-checkerboard）。
- 一个在面上利用调和平均平衡热量的求解器适用于所有模式（@alg:edg-oscillation，@alg:edg-cell）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $m_p(v, E)$ | 函数$v$在集合$E$上的$p$阶平均值 | @eq:edg-mean |
| $\delta$ | $1 - n/q$这个数，其中$q$是数据的指数 | @sec:edg-bounded |
| $N_R$ | 右端项$f - \operatorname{div} F$在半径为$R$的球上的大小，与尺度无关 | @sec:edg-bounded |
| $\omega(r)$ | 函数在半径为$r$的球内的振幅，即上确界减下确界 | @sec:edg-oscillation |
| $\chi$ | Moser 迭代中两个幂之间的因子$n/(n - 2)$，对$n = 2$是任意大于 1 的数 | @sec:edg-harnack |
| $\Phi_A$ | 常对称矩阵$A$对应的算子$-\operatorname{div}(A \nabla u)$的基本解 | @sec:edg-green |
| $G_A(x, y)$ | 算子$-\operatorname{div}(A \nabla u)$的格林函数（Green's function） | @sec:edg-green |
| $\operatorname{cap}_A(E)$ | 紧集 $E$ 对矩阵 $A$ 的容量，即在 $E$ 上至少为 1 的函数的最小能量 | @sec:edg-green |
| $p_t(x, y)$ | 算子$\operatorname{div}(A \nabla u)$的热核 | @sec:edg-green |
| $H_{\mathrm{per}}^1$ | 在每个变量上周期为1且属于每个球的$H^1$的函数 | @sec:edg-homogenization |
| $\chi_e$ | 混合物胞元中线性函数$e \cdot y$的周期修正 | @sec:edg-homogenization |
| $\bar A$ | 周期矩阵$A$的均匀化系数 | @sec:edg-homogenization |
