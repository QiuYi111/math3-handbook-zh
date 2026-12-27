---
title: 哈纳克不等式
---

一个正的调和函数在一个圆盘上不能有太大变化。它的值被中心处的值所约束，其界限仅依赖于到中心的距离。

## 不等式

::: theorem thm:harm-harnack (哈纳克不等式)
设$u$在$D(a, R)$上调和，且$u \ge 0$。则对$|z - a| = r < R$，
$$ \frac{R - r}{R + r} \, u(a) \le u(z) \le \frac{R + r}{R - r} \, u(a) . $$ {#eq:harm-harnack}
:::

::: proof
设 $r < \rho < R$。函数 $w \mapsto u(a + \rho w)$在点 $\bar{\mathbb{D}}$的某个邻域内是调和的。写出 $z = a + re^{i\theta}$，并在点 $(r/\rho) e^{i\theta}$处应用 @thm:harm-poisson-formula：
$$ u(z) = \frac{1}{2\pi} \int_0^{2\pi} P_{r/\rho}(\theta - t) \, u(a + \rho e^{it}) \, dt . $$
由@prop:harm-kernel-properties的第一部分可知，$\frac{\rho - r}{\rho + r} \le P_{r/\rho} \le \frac{\rho + r}{\rho - r}$。$u$的值非负，因此可以将这些界值代入积分中。$u$在圆上的平均值为$u(a)$，依据@thm:harm-mean-value。所以$\frac{\rho - r}{\rho + r} u(a) \le u(z) \le \frac{\rho + r}{\rho - r} u(a)$。令$\rho \to R$。
:::

::: lean thm:harm-harnack
:::

这是**哈纳克不等式**。这些界限是紧的。函数 $u(z) = P_r(\theta)$ 对于 $z = re^{i\theta}$，即 $\operatorname{Re} \frac{1 + z}{1 - z}$，在 $\mathbb{D}$ 上为正且调和，满足 $u(0) = 1$。它在正实轴上达到上界，在负实轴上达到下界。@fig:harm-harnack 展示了这些界限。

::: figure fig:harm-harnack {fig=n5-harm-harnack width=0.6}
实轴上的$-0.8 \le x \le 0.8$对应的 Harnack 上界$\frac{1 - |x|}{1 + |x|}$和下界$\frac{1 + |x|}{1 - |x|}$，针对的是$\mathbb{D}$上满足$u(0) = 1$的正调和函数（实线）。两者之间是$u = 1 + \frac{x}{2}$（点线）和$u = \operatorname{Re} \frac{1 + z}{1 - z}$（虚线）；后者在$x > 0$时取到上界，在$x < 0$时取下界。
:::

## 一个李奥维尔定理

::: corollary cor:harm-liouville (调和函数的利奥维尔定理)
在$\mathbb{C}$上的调和函数若从下方有界，则为常数。在$\mathbb{C}$上的调和函数若从上方有界，则也为常数。
:::

::: proof
设 $u \ge -c$。则 $u + c \ge 0$在每个圆盘 $D(0, R)$上是调和的。对固定的 $z$，满足 $|z| = r$，@eq:harm-harnack给出 $\frac{R - r}{R + r}(u(0) + c) \le u(z) + c \le \frac{R + r}{R - r}(u(0) + c)$对所有 $R > r$成立。当 $R \to \infty$时，两个界都趋于 $u(0) + c$，因此 $u(z) = u(0)$。对于有上界的函数，将其应用于 $-u$。
:::

::: lean cor:harm-liouville
:::

还有另一种证明。在$\mathbb{C}$上，对全纯函数$f$有$u = \operatorname{Re} f$（@thm:harm-conjugate-exists）。若$u \ge -c$，则$|e^{-f}| = e^{-u} \le e^{c}$，所以$e^{-f}$是有界全纯函数。由利奥维尔定理，它是常数，因此$u$也是常数。

## 哈纳克原理

哈纳克不等式控制调和函数的递增序列。

::: theorem thm:harm-harnack-principle (哈纳克原理) {lean="none: Mathlib has no theorem on locally uniform limits of harmonic functions; the proof is long"}
设$U$为一个区域，$u_1 \le u_2 \le \cdots$在$U$上为调和函数。则要么$u_n \to \infty$在$U$上局部一致收敛，要么$u_n$在$U$上局部一致收敛到一个调和函数。
:::

::: proof
对于$m \ge n$，函数$u_m - u_n$是调和且非负的。令$\bar D(a, 2\rho) \subseteq U$。对于$|z - a| \le \rho$，取@eq:harm-harnack，其中$R = 2\rho$和$r \le \rho$，得到
$$ \tfrac{1}{3} \big( u_m(a) - u_n(a) \big) \le u_m(z) - u_n(z) \le 3 \big( u_m(a) - u_n(a) \big) . $$
设$A$为所有使$\lim u_n(a)$有限的点$a \in U$的集合。若$a \in A$，则右不等式表明$(u_n)$在$\bar D(a, \rho)$上一致柯西，因此$A$是开集。若$a \notin A$，则左不等式取$n = 1$后表明$u_m \to \infty$在$\bar D(a, \rho)$上一致成立，因此$U \setminus A$也是开集。由于$U$连通，$A = U$或$A$必为空集。

每个紧集都能被有限多个这样的圆盘$D(a, \rho)$覆盖，因此收敛（无论趋于有限极限还是趋于$\infty$）是局部一致的。在第一种情形下，令$u$为极限，并令$\bar D(a, \rho) \subseteq U$。在此圆盘上由@thm:harm-poisson-formula，每个$u_n$都是其在圆周上取值的泊松积分。这些函数一致收敛，所以$u$是其在圆周上取值的泊松积分。由@eq:harm-herglotz，$u$在$D(a, \rho)$上调和。
:::

这是**哈纳克原理**。它与N1中数列有界且单调递增则收敛的事实相对应。只要在一个点上有界，就足以保证整体有界。该证明还表明，调和函数的局部一致极限仍是调和函数。

一般区域上狄利克雷问题的佩龙方法（@exr:harm-perron）以哈纳克原理为基础。它取一族位于边界值之下的函数的上包络，而哈纳克原理表明这个上包络是调和的。

::: check chk:harm-harnack
1. 设$u$在$\mathbb{D}$上为正且调和，且满足$u(0) = 2$。给出$u(1/2)$的界。
2. 证明 $\log |z|$ 在 $\mathbb{C} \setminus \{0\}$ 上既无上界也无下界。为何 @cor:harm-liouville 不适用？
3. 设 $u_n(z) = \operatorname{Re} \sum_{k = 0}^{n} z^k / 2^k$ 在 $\mathbb{D}$ 上。数列是递增的吗？求极限。
:::
