---
title: 递推
---

在@fig:apm-area中，(a)图的盘绕$(\pi, 0)$旋转，最终回到起始位置附近；而(b)图的盘则沿一条过$(0, 0)$的曲线被拉长。在环面上，(b)图的针也会返回，因为它的面积保持不变，而环面的面积有限。庞加莱把这一现象变成了一个定理。

::: theorem thm:apm-recurrence (庞加莱回归定理)
设$f \colon W \to \mathbb{R}^2$保面积，设$D \subseteq W$是紧致且若尔当可测的，且$f(D) \subseteq D$，并设$U \subseteq D$是紧致且若尔当可测的，且$v(U) > 0$。

1. 存在$n$，满足$1 \le n \le v(D)/v(U)$；也存在$\mathbf{x} \in U$，满足$f^n(\mathbf{x}) \in U$。
2. 如果$U$有内点，那么对无穷多个$n$，存在某个$\mathbf{y} \in U$满足$f^n(\mathbf{y}) \in U$。
:::

::: proof
1. 设$N$为$v(D)/v(U)$的整数部分。由@thm:change-of-variables，集合$U, f(U), \dots, f^N(U)$都是紧致且若尔当可测的，每个的面积都是$v(U)$。它们都位于$D$内。如果它们两两不相交，@prop:volume-additive就会推出$v(D) \ge (N + 1) v(U) > v(D)$。因此，对某个$0 \le i < j \le N$，$f^i(U) \cap f^j(U)$非空。由于$f^i$是单射，$U \cap f^{j - i}(U)$非空，于是$n = j - i$成立。
2. 设$B_0 \subseteq U$是一个正半径的闭圆盘。假设对某个$k \ge 0$，已经找到了一个正半径的闭圆盘$B_k$。设$B'_k$是与它同圆心、半径减半的闭圆盘。映射$g = f^{k+1}$保持面积，并把$D$映入$D$，因此对$g$和$B'_k$用前面的第1部分，得到$\mathbf{x} \in B'_k$和$n_k = (k + 1) j$，其中$j \ge 1$，使得$f^{n_k}(\mathbf{x}) \in B'_k$。这两点都在$B_k$内，所以由连续性，存在一个以$\mathbf{x}$为中心的正半径闭圆盘$B_{k+1}$，满足$B_{k+1} \subseteq B_k$和$f^{n_k}(B_{k+1}) \subseteq B_k$。嵌套的紧致圆盘$B_k$有一个公共点$\mathbf{y}$。对每个$k$，都有$f^{n_k}(\mathbf{y}) \in B_k \subseteq U$，且$n_k \ge k + 1$，所以时间$n_k$是无界的。
:::

同样的证明也适用于环面$\mathbb{S} \times \mathbb{S}$，取$D$为整个环面，面积为$4\pi^2$。因此在$T_K$下，环面上的每个圆盘都与它的某个像相交，无论$K$取何值，且其中一些点会一次又一次地回到它。该定理没有说明单个点返回要多久，也没有说明其他点的情况。

::: proposition prop:apm-no-attractor (没有吸引子)
一个保面积的映射$f \colon W \to \mathbb{R}^2$没有吸引不动点（@def:orb-attracting-point）。
:::

::: proof
假设$\mathbf{p}$是吸引的，存在一个邻域$U$，使得对每个$\mathbf{x} \in U$都有$f(U) \subseteq U$和$f^n(\mathbf{x}) \to \mathbf{p}$。设$B \subseteq U$是以$\mathbf{p}$为中心、半径为$\rho > 0$的闭圆盘。每个$\mathbf{x} \in B$都存在某个$n_{\mathbf{x}} \ge 1$，使得$f^{n_{\mathbf{x}}}(\mathbf{x})$落在以$\mathbf{p}$为中心、半径为$\rho/2$的开圆盘内；由连续性，靠近$\mathbf{x}$的每一点也如此。这些邻域中有有限个覆盖$B$，所以存在一个$N$，使得从$B$出发的每条轨道在$N$步内回到$B$。

设$D = B \cup f(B) \cup \dots \cup f^N(B)$，它是$U$的一个紧致若尔当可测子集。从$B$出发的轨道在时刻$0 = t_0 < t_1 < \cdots$访问$B$，各次访问的间隔至多为$N$，所以它的所有点都位于$D$内，且$f(D) \subseteq D$。设$E \subseteq B$是以某点为圆心、半径为$\rho/4$的闭圆盘，该点到$\mathbf{p}$的距离为$3\rho/4$。由@thm:apm-recurrence的第2部分，存在某个$\mathbf{y} \in E$，使得对无穷多个$n$都有$f^n(\mathbf{y}) \in E$。但$E$是闭集，且不包含$\mathbf{p}$，所以$f^n(\mathbf{y}) \not\to \mathbf{p}$。
:::

同样的论证也排除了吸引周期轨道，只要把它应用于$f^n$。因此，保面积映射的相图中没有汇点。它的轨道要么停留在不变曲线上，如@fig:apm-opening中的环，要么来回游走并返回，如那片海洋。

::: remark rem:apm-elliptic-stability (椭圆点的稳定性)
不动点$\mathbf{p}$是稳定的，如果$\mathbf{p}$的每个邻域都包含一个更小的邻域，其中的点在以后始终留在第一个邻域里。在椭圆点附近，导数把点旋转角度$\beta$（见@prop:apm-trace），而线性项不能给出更多信息。如果任意小的不变闭曲线围着$\mathbf{p}$，就稳定。每条这样的闭曲线围成一个圆盘，$f$把它映到自身，所以从里面出发的轨道一直留在里面。Moser证明了：如果$f$足够光滑，且$e^{i\beta}$不是$3$阶或$4$阶单位根，这样的曲线就存在[@moser1973]。他还要求$f$的泰勒展开中一个系数（它的扭转系数）非零。其证明类似于@thm:apm-kam。在@fig:apm-opening中绕$(\pi, 0)$的环就是这样的曲线。
:::

::: check chk:apm-recurrence
1. 对于闭单位圆盘上的映射$(x, y) \mapsto (x/2, y/2)$和环形区域$U$，即$\frac34 \le |\mathbf{x}| \le 1$，说明@thm:apm-recurrence的结论不成立。哪个假设不成立？
2. 哪一个假设对平面的翻译$(x, y) \mapsto (x + 1, y)$不成立？
3. 直接证明：平面上一个行列式为$1$的线性变换没有吸引不动点。
:::
