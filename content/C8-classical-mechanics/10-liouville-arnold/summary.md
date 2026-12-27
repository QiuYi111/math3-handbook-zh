---
title: 本章小结
---

- 具有 $n$ 个自由度的系统称为刘维尔可积系统，如果它有 $n$ 个对合的积分，且这些积分在一个测度为零的集合之外彼此独立（@def:larn-involution，@def:larn-integrable）。
- 在水平集的一个正则分量上，积分的哈密顿场$n$可交换，并且张成切空间（@prop:larn-commuting）。
- 如果该连通分支是紧的，则这些流给出 $\mathbb{R}^n$ 的一个传递作用，其稳定子 $\Gamma$ 是离散的（@prop:larn-action，@lem:larn-open-orbit，@lem:larn-stabilizer-discrete）。
- $\mathbb{R}^n$的每一个离散子群都有一个基（@prop:larn-discrete-subgroups）。因此该分量是一个环面，运动是$\varphi(t) = \varphi(0) + t\nu$（@thm:larn-tori，@thm:larn-liouville-arnold）。
- 若$\nu$是非共振的，则每条轨道都是稠密的，且时间平均等于在环面上的平均值（@prop:larn-weyl）。若$\nu$是共振的，则没有轨道是稠密的。
- 形式$\omega$在环面（@prop:larn-lagrangian）上恒为零。因此作用量$I_j = \frac1{2\pi}\oint_{\gamma_j}p\,dq$是良定义的（@prop:larn-action-well-defined）。它们是跨越环面的坐标（@lem:larn-actions-independent）。
- 在紧的正则连通分支附近，存在典范坐标 $(\varphi, I)$ 满足 $H = E(I)$（@thm:larn-action-angle）。它们在平衡点和分界线处失效。
- 对于 $n = 1$，周期是 $T = 2\pi\,dI/dE$（@cor:larn-period）。单摆在其分界线上的作用量是 $8/\pi$（@prop:larn-pendulum）。
- 一个中心场具有作用量 $I_\theta = M$ 和 $I_r$（@prop:larn-central-frequencies）。对于 $-k/r$，频率一致，所有具有 $M \ne 0$ 的有界轨道都是闭合的（@prop:larn-kepler-degenerate）。
- 在非退化系统中，共振环面是稠密的，但它们的测度为零（@prop:larn-resonant-dense）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $F$, $f$ | 积分 $(F_1, \dots, F_n)$ 及其取值 | @sec:larn-level-sets |
| $M_f$, $\mathcal{T}$ | 一个公共水平集，及其正则连通分支 | @sec:larn-level-sets |
| $g^\tau$, $\Theta$ | $\tau \in \mathbb{R}^n$ 的作用，以及轨道映射 | @sec:larn-action |
| $\Gamma$, $v_j$ | 一个点的稳定子，及其一组基 | @sec:larn-lattices |
| $T^n$, $\varphi$ | 环面 $(\mathbb{R}/2\pi\mathbb{Z})^n$，以及角变量 | @sec:larn-lattices |
| $\mathrm{GL}_n(\mathbb{Z})$ | 有整数逆的整数矩阵 | @sec:larn-lattices |
| $\nu$, $\nu(I)$ | 频率向量，以及频率映射 | @sec:larn-theorem |
| $\gamma_j$, $I_j$ | 一个位于环面上的基本闭合曲线及其作用 | @sec:larn-actions |
| $E(I)$ | 能量作为作用量的函数 | @sec:larn-angles |
| $\kappa$, $K(\kappa)$ | 模数，以及完全椭圆积分 | @sec:larn-examples |
| $T_r$, $\Delta\theta$ | 径向周期，以及其中角度的增长 | @sec:larn-examples |
