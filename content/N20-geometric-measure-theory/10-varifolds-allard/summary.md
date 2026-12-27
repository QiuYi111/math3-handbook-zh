---
title: 本章小结
---

- 变分场是定义在点与平面配对上的拉东测度（@def:vrfd-varifold）。具有重数的曲面给出一个可求长变分场，且极限在某一点处可能有多个方向（@ex:vrfd-zigzag）。
- 第一变分$\int \operatorname{div}_S X \, dV$是质量（@thm:vrfd-first-variation）的导数。对于光滑曲面，它等于$- \int \vec H \cdot X$加上边界处的一项（@prop:vrfd-smooth）。
- 对于$|\vec H| \le \Lambda$，函数$e^{\Lambda r} r^{-m} \lVert V \rVert(B(x, r))$不减（@thm:vrfd-monotonicity）。因此密度存在且是上半连续（@cor:vrfd-density）。
- 质量有界时，存在收敛的子列，且平均曲率的界在取极限后仍成立（@thm:vrfd-compactness）。
- 高度控制倾斜（@lem:vrfd-caccioppoli）。几乎平坦的整变分场除去一个测度为$C E$的集合后是利普希茨图形（@lem:vrfd-lipschitz-approximation）。
- 图形近似调和，因此超额按因子$\theta^{2\alpha}$减小（@thm:vrfd-decay）。在每个点重复此过程，就得到$C^{1,\alpha}$类的图形（@thm:vrfd-allard）。
- 正则点是开集且稠密的（@cor:vrfd-dense），但奇点集可以具有正测度（@ex:vrfd-big-singular）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbf{G}(n, m)$, $P_S$ | $\mathbb{R}^n$的$m$维线性子空间构成的空间，以及到$S$的正交投影 | @sec:vrfd-varifolds |
| $\lVert V \rVert$ | 变分场$V$的权 | @sec:vrfd-varifolds |
| $\mathbf{v}(M, \theta)$ | 集合$M$乘以重数$\theta$所构成的变分场 | @sec:vrfd-varifolds |
| $\operatorname{div}_S X$ | 场 $X$ 沿平面 $S$ 的散度 | @sec:vrfd-first-variation |
| $\delta V$ | $V$的第一变分 | @sec:vrfd-first-variation |
| $\vec{H}$ | 广义平均曲率 | @sec:vrfd-first-variation |
| $E(x, r, T)$ | $B(x, r)$中关于平面$T$的倾斜超额 | @sec:vrfd-excess |
