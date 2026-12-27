---
title: 拉普拉斯原理与狄利克雷原理
---

## 三个边界条件

::: definition def:pne-dirichlet-integral (狄利克雷积分)
**狄利克雷积分**是定义在开集$U$上、属于类$C^1$的函数$v$的积分。
$$ D(v) = \int_U |\nabla v|^2 \, dx \in [0, \infty] . $$ {#eq:pne-dirichlet-integral}
:::

::: lean def:pne-dirichlet-integral
:::

设 $u$ 是平衡状态下物体 $U$ 中的温度，物体内有热源 $f$。我们可以固定表面温度（狄利克雷），或规定通过表面流入的热量（诺伊曼）。也可以规定表面向空气散热，温度越高处散热越多。用系数 $a \ge 0$ 表示这种散热，就得到罗宾条件。

::: proposition prop:pne-elliptic (狄利克雷、诺伊曼和罗宾问题的唯一性) {lean="none: needs the Green identity with the normal derivative on a bounded domain, which Mathlib does not have"}
设$U$有光滑边界，且$u_1$与$u_2$在$\bar U$上属于类$C^2$，且$-\Delta u_1 = -\Delta u_2$在$U$中。

1. （狄利克雷）若$u_1 = u_2$在$\partial U$上成立，则$u_1 = u_2$。
2. （诺伊曼）若$\partial_\nu u_1 = \partial_\nu u_2$在$\partial U$上成立，则$u_1 - u_2$在$U$的每个连通分支上为常数。
3. （罗宾）设 $U$ 连通，$a \ge 0$ 是 $\partial U$ 上的连续函数，且不恒为 $0$。若 $\partial_\nu u_1 + a u_1 = \partial_\nu u_2 + a u_2$ 在 $\partial U$ 上成立，则 $u_1 = u_2$。
:::

::: proof
设 $w = u_1 - u_2$。则 $\Delta w = 0$。在第 1 部分和第 2 部分中，@eq:pne-laplace-energy 中的边界积分是 $0$。所以 $\nabla w = 0$，且 $w$ 在每个连通分支上为常数。在第 1 部分中，每个连通分支都有一个边界点，在该点 $w = 0$。所以这些常数为 $0$。@exr:pne-robin 要求处理第 3 部分。
:::

对于狄利克雷问题，最大值原理能给出更多结果：仅需有界开集和在 $\bar U$ 上连续的函数（@cor:plp-uniqueness）。能量法的证明用到散度定理和 $\partial_\nu w$，因此需要光滑边界和在 $\bar U$ 上属于 $C^2$ 类的函数。作为回报，它用同一种方法处理了全部三种条件。但它并不证明解的存在性。诺伊曼问题只有当其数据满足平衡条件时才有解（@ex:pcl-neumann，@exr:pne-neumann-condition）。

条件 $a \ge 0$ 是必需的。在 $(-1, 1)$ 上，函数 $w = x$ 满足 $w'' = 0$，并且在两端都满足 $\partial_\nu w - w = 0$。所以对于 $a = -1$，唯一性不成立。

## 最小狄利克雷积分

**拉普拉斯方程的狄利克雷原理**指出：在所有具有给定边界值的函数中，调和函数的狄利克雷积分最小。

::: theorem thm:pne-dirichlet (狄利克雷原理) {lean="none: needs the Green identity on a bounded domain and the solution of the Dirichlet problem, which Mathlib does not have"}
设 $U$ 有界且有光滑边界，$u$ 在 $\bar U$ 上属于 $C^2$ 类。设 $\mathcal{A}$ 是在 $\bar U$ 上属于 $C^1$ 类、且在 $\partial U$ 上满足 $v = u$ 的所有 $v$ 的集合。

1. 若$\Delta u = 0$在$U$中，则对所有$v \in \mathcal{A}$
$$ D(v) = D(u) + D(v - u) . $$ {#eq:pne-pythagoras}
所以 $D(v) \ge D(u)$，等号成立当且仅当 $v = u$。
2. 反之，如果对所有 $v \in \mathcal{A}$ 都有 $D(u) \le D(v)$，则有 $\Delta u = 0$ 在 $U$ 中。
:::

::: proof
思路：展开 $D(u + \varphi)$，然后对混合项分部积分。

*第一部分.* 设 $\varphi = v - u$。则 $\varphi = 0$在 $\partial U$上成立，且
$$ D(u + \varphi) = D(u) + 2 \int_U \nabla u \cdot \nabla\varphi \, dx + D(\varphi) . $$ {#eq:pne-expand}
场$\varphi \nabla u$在$\bar U$上属于类$C^1$，因为$u$属于类$C^2$。由散度定理
$$ \int_U \nabla u \cdot \nabla\varphi \, dx = \int_{\partial U} \varphi \, \partial_\nu u \, dS - \int_U \varphi \, \Delta u \, dx = 0 . $$
这是@eq:pne-pythagoras。如果$D(v) = D(u)$，则$D(\varphi) = 0$。所以$\varphi$在$U$的每个连通分支上是常数，且该常数为$0$，因为$\varphi = 0$在$\partial U$上成立。

*第 2 部分。* 设 $\varphi \in C_c^\infty(U)$，$s \in \mathbb{R}$。则 $u + s\varphi \in \mathcal{A}$，并且由 @eq:pne-expand
$$ 0 \le D(u + s\varphi) - D(u) = 2s \int_U \nabla u \cdot \nabla\varphi \, dx + s^2 D(\varphi) . $$
除以 $s > 0$ 和 $s < 0$，再令 $s \to 0$。于是该积分为 $0$，由散度定理，对所有 $\varphi \in C_c^\infty(U)$ 都有 $\int_U \varphi \, \Delta u \, dx = 0$。如果 $\Delta u$ 在某点不为 $0$，那么它在该点附近的一个球上有同一正负号，取这个球上满足 $\varphi \ge 0$ 且 $\varphi \ne 0$ 的函数，就会得到矛盾。
:::

公式 @eq:pne-pythagoras 是二次型 $\int \nabla u \cdot \nabla v \, dx$ 的勾股定理。该证明要求在 $\partial U$ 上有 $\partial_\nu u$。一个具有连续边值的调和函数不一定满足这一条件，@sec:pne-counterexample 展示了这时会出现什么问题。

::: example ex:pne-disc (圆盘上的试探函数)
设 $U$ 是平面上的单位圆盘，极坐标为 $r, \theta$，设 $m \ge 1$ 为整数。在极坐标下 $|\nabla v|^2 = v_r^2 + r^{-2} v_\theta^2$。当 $p > 1$ 或 $p = m = 1$ 时，函数 $v = r^p \cos m\theta$ 在 $\bar U$ 上属于 $C^1$ 类，并且
$$ D(v) = \pi \int_0^1 (p^2 + m^2) \, r^{2p - 1} \, dr = \frac\pi2 \Big( p + \frac{m^2}{p} \Big) . $$
这些函数的边界值都是 $\cos m\theta$。关于 $p$ 的最小值在 $p = m$ 处取得，此时 $v = r^m \cos m\theta$ 是调和的，并且 $D(v) = \pi m$。@fig:pne-dirichlet 展示了 $m = 2$ 的情形：幂次 $p = 1.2$、$2$ 和 $5$ 分别给出 $2.267 \pi$、$2\pi$ 和 $2.9 \pi$。
:::

::: figure fig:pne-dirichlet {fig=n9-pne-dirichlet width=0.95}
单位圆盘上的试探函数 $v = r^p \cos 2\theta$。（a）函数 $p = 1.2$、$2$ 和 $5$ 的轮廓图 $r^p$。（b）数值 $D(v)/\pi = \frac12 \big( p + \frac4p \big)$ 随 $p$ 变化的曲线，三个函数以点标出。调和函数 $p = 2$ 的值最小，$2$。
:::

带源项也无妨。@exr:pne-source 表明，$-\Delta u = f$ 的解使 $\frac12 D(v) - \int_U f v \, dx$ 尽可能小。

::: check chk:pne-laplace
1. 两个不相交圆盘上的诺伊曼问题有解。一般解中有多少个自由常数？
2. 对于$U = (0, 1)$，哪一个具有$v(0) = 0$和$v(1) = 1$的函数拥有最小的$\int_0^1 v'^2 \, dx$？证明$v = x^2$满足@eq:pne-pythagoras。
3. 设$u$在$\bar U$上是调和且属于类$C^2$的，且$v \in \mathcal{A}$满足$D(v) \le D(u) + \varepsilon$。关于$\nabla v - \nabla u$你能说些什么？
:::
