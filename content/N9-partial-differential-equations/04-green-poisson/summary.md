---
title: 本章小结
---

- 函数$\Phi$是点电荷$1$的势，通过围绕它的每个球面的$-1$的通量为$\nabla\Phi$（@def:pgn-phi，@ex:pgn-flux）。
- 对在球外为零的$f$类函数$C^1$，其牛顿势为$C^2$类，且满足$-\Delta u = f$（@thm:pgn-newtonian）。
- 光滑函数由它在$U$上的拉普拉斯以及在$\partial U$上的函数值和法向导数确定（@thm:pgn-representation）。用格林函数时不需要法向导数（@def:pgn-green，@eq:pgn-green-solution）。
- 格林函数唯一，且不为负。若$U$连通，则它为正；若之到光滑边界为止光滑，则它对称（@prop:pgn-symmetry）。
- 镜像电荷给出半空间、四分之一平面和球的格林函数（@prop:pgn-half-space，@ex:pgn-quarter-plane，@eq:pgn-ball-green）。
- 对每个连续的边界函数，泊松积分都解出球内的狄利克雷问题（@thm:pgn-poisson-ball）。解唯一，并连续依赖于数据（@thm:pgn-dirichlet-ball）。
- 这个公式给出带最佳常数的哈纳克不等式（@prop:pgn-harnack）和反射原理（@prop:pgn-reflection）。凯尔文变换交换球内和球外（@prop:pgn-kelvin）。
- 所有不超过数据的次调和函数的上确界是调和的（@thm:pgn-perron）。屏障使边界点正则（@lem:pgn-barrier）。
- 狄利克雷问题对所有连续数据都有解，当且仅当所有边界点都是正则点。每个边界点处存在一个外接球就足够了（@thm:pgn-regular）。
- 孤立的边界点和细脊的尖端不正则（@ex:pgn-punctured-ball，@ex:pgn-spine）。对$n \ge 3$，维纳准则可判定所有情形（@rem:pgn-wiener）。
- 区域外的电荷给出一个恰好调和的函数，且边界上的误差控制内部的误差（@alg:pgn-charges，@eq:pgn-error-bound）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Phi$ | 位于原点的点电荷 1 的电势 | @sec:pgn-opening |
| $G(x, y)$ | 区域的格林函数，其极点在 $x$ | @sec:pgn-representation |
| $h_x$ | 边界上取该势值的调和函数 | @sec:pgn-representation |
| $\mathbb{R}^n_+$ | 最后一个坐标为正的点 | @sec:pgn-half-space |
| $x^*$ | $x$ 关于最后一个坐标为 0 的平面的镜像 | @sec:pgn-half-space |
| $P(x, y)$ | 半空间的泊松核 | @sec:pgn-half-space |
| $\tilde x$ | $x$ 关于球面的像点 | @sec:pgn-ball |
| $K(x, y)$ | 球体的泊松核 | @sec:pgn-ball |
| $\mathcal{K}u$ | $u$ 的凯尔文变换 | @sec:pgn-consequences |
| $S_g$ | 边界上不超过 $g$ 的亚调和函数 | @sec:pgn-perron |
| $u_g$ | 数据 $g$ 的佩龙解 | @sec:pgn-perron |
| $\operatorname{cap}(E)$ | 一个紧集的容量 $E$ | @sec:pgn-irregular |
