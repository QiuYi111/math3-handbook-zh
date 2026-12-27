---
title: 本章小结
---

- 极小化者，就是在与它只在紧集上不同的所有集合中周长最小的集合（@def:mnsr-minimizer）。通过切割可知，角、十字形和宽条都不是极小化者。
- 在以边界点$E$为中心的小球内，它的补集和周长从两侧都有界（@prop:mnsr-density）。极小化者的极限仍是极小化者，且周长和边界都收敛（@thm:mnsr-compactness）。
- 兰兰的边界是光滑的，并满足最小曲面方程（@thm:mnsr-lipschitz-smooth）。每个解所对应的区域是一个极小化器（@thm:mnsr-graph-minimizes）。
- 一个球内的有向过剩量很小，就能得到一个光滑图形（@thm:mnsr-epsilon）。因此奇异集是闭集，且对$\mathcal{H}^{n-1}$而言是零测集（@cor:mnsr-reduced-regular）。
- 商$r^{1-n} P(E; B(x, r))$不会减小，且吹胀是极小锥（@thm:mnsr-cones）。一个点是正则点，当且仅当某个吹胀锥是半空间，或者密度为$1$（@cor:mnsr-regular-cone）。
- 若$\mathbb{R}^k$对$k < N$没有奇异极小锥，则对$n \ge N$，奇异集的维数至多为$n - N$（@thm:mnsr-dimension-reduction）。
- 若两个极小化者$E \subset F$在某点相切，且该点对两者都是正则点，则它们在这一点附近重合（@prop:mnsr-maximum-principle）。$\mathbb{R}^2$和$\mathbb{R}^3$中的极小锥都是半空间（@prop:mnsr-cones-low）。
- 对体积的约束或障碍物会给出近似极小化者（@prop:mnsr-volume，@prop:mnsr-obstacle）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P(E; U)$ | $E$在$U$中的周长 | @sec:mnsr-minimizers |
| $\partial^* E$, $\nu_E$ | $E$的简化边界及其外法向 | @sec:mnsr-minimizers |
| $\operatorname{reg}(E)$ | 使$E$的边界在其附近光滑，且$E$位于边界一侧的点 | @sec:mnsr-epsilon |
| $\operatorname{sing}(E)$ | $U$中的其他边界点 | @sec:mnsr-epsilon |
| $\mathbf{e}(E; x, r, \nu)$ | 在$B(x, r)$中沿$\nu$方向的有向过剩 | @sec:mnsr-epsilon |
| $E_{x,r}$ | $E$集合，在$x$处以$1/r$倍放大 | @sec:mnsr-cones |
| $\Theta(E, x)$, $\Theta_\infty(E)$ | 边界在$x$处的密度，以及无穷远处的密度 | @sec:mnsr-cones |
