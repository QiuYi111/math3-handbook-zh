---
title: 本章小结
---

- 凸距离（@def:tcd-convex-distance）是点 $0$ 到差值模式集合的凸包 $d_T(x, A) = \min \{ \lvert v \rvert : v \in V(x, A) \}$ 的距离（@prop:tcd-hull）。
- 当坐标相互独立时，对每个非空紧集 $A$，有 $\mathbb{P}(A) \, \mathbb{E} \, e^{d_T(X, A)^2/4} \le 1$（@thm:tcd-talagrand）；对两个博雷尔集也有相应的形式（@cor:tcd-borel）。
- 一个在$[0, 1]^n$上的$1$-利普希茨凸函数对每个乘积律（@thm:tcd-convex）满足$\mathbb{P}(\lvert f(X) - Mf \rvert \ge t) \le 4e^{-t^2/4}$，且对于随机矩阵的范数，该性质以$t^2/16$的概率成立（@cor:tcd-matrix-norm）。
- 若 $f(x) \le f(y) + \sum \alpha_i(x) \mathbf{1}_{x_i \ne y_i}$，则在 $\lvert \alpha(x) \rvert \le \sigma$ 时窗的阶为 $\sigma$（@thm:tcd-weights），在 $\lvert \alpha(x) \rvert^2 \le f(x)$ 时阶为 $\sqrt{Mf}$（@prop:tcd-self）。
- $n$随机点的最长递增链的波动最多为$n^{1/4}$（@cor:tcd-increasing）量级，真实量级为$n^{1/6}$（@thm:tcd-bdj）。
- 最短巡游的长度满足 $\mathbb{P}(\lvert T(X) - M \rvert \ge t) \le 4e^{-t^2/64}$（@thm:tcd-tour）；对均匀点，其均值的阶为 $\sqrt N$（@prop:tcd-tour-mean）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $d_T(x, A)$ | 从$x$到$A$的凸距离 | @sec:tcd-distance |
| $h(x, y)$ | 差值模式，其坐标为 $\mathbf{1}_{x_i \ne y_i}$ | @sec:tcd-distance |
| $U(x, A)$ | 满足 $y \in A$ 的模式 $h(x, y)$ 的集合 | @sec:tcd-distance |
| $V(x, A)$ | $U(x, A)$的凸包 | @sec:tcd-distance |
| $\alpha(x)$ | 证明数值 $f(x)$ 的权重 | @sec:tcd-certificate |
| $L_n$ | $n$ 个均匀点的递增链的最大长度 | @sec:tcd-certificate |
| $T(x)$ | 穿过 $x$ 中各点的最短巡游长度 | @sec:tcd-tour |
