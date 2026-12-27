---
title: 紧性
---

面积有界的一列曲面可能出现许多小孔和折叠。变分场的空间足够大，使得每个这样的序列都有极限。第一个定理只需要 Radon 测度的紧性。

::: theorem thm:vrfd-compactness (变分场的紧性) {lean="none: Mathlib has no varifolds"}
设$V_1, V_2, \dots$是$U$中的$m$维变分场，对每个紧集$K \subset U$都满足$\sup_j \lVert V_j \rVert(K) < \infty$。

1. 存在子列收敛于$U$中的变分场$V$。
2. 若$V_j \to V$，则对每个$X \in C_c^1(U; \mathbb{R}^n)$有$\delta V_j(X) \to \delta V(X)$，对每个开集$W \subset U$有$|\delta V|(W) \le \liminf_j |\delta V_j|(W)$。
3. 若$V_j \to V$，且每个$V_j$的平均曲率都以$\Lambda_j$为界，其中$\Lambda_j \to \Lambda$，则$V$的平均曲率以$\Lambda$为界。
:::

::: proof
*第一部分.* 把$V_j$看作开集$U \times \mathbb{R}^{n \times n}$上的 Radon 测度，它支在闭集$U \times \mathbf{G}(n, m)$上。紧集的度量有界，因此由@thm:hcov-weak-compactness可得一个有弱*极限$V$的子列。$U \times \mathbf{G}(n, m)$的补集是开的，因此由@prop:hcov-weak-limits知$V$赋予它测度$0$。

*第二部分.* 函数$(x, S) \mapsto \operatorname{div}_S X(x)$是连续的且具有紧支集。这保证了收敛性。对于支集在$W$内的$|X| \le 1$，我们得到$\delta V(X) = \lim_j \delta V_j(X) \le \liminf_j |\delta V_j|(W)$。对$X$取上确界。

*第三部分.* 令$j \to \infty$取$|\delta V_j(X)| \le \Lambda_j \int |X| \, d\lVert V_j \rVert$。函数$|X|$连续且具有紧支集，因此右端也收敛。这正是$V$的@eq:vrfd-bounded-curvature。
:::

特别地，驻定变分场的极限仍是驻定的。对于有限周长集合和流，同样的步骤只能得到一个曲面，其面积可能小于面积序列的极限。这里面积是收敛的。

极限是什么样子？@ex:vrfd-zigzag给出一个不可求长的极限，但它的一阶变分不是有界的。Allard 的两个定理表明，一阶变分的有界性可以排除这种情况。我们陈述这两个定理。本卷的证明中不用到它们。

::: theorem thm:vrfd-rectifiability (可求长性，Allard) {lean="none: Mathlib has no varifolds"}
设$V$是$U$中的变分场，其一阶变分局部有界，并且对$\lVert V \rVert$-几乎每个$x$都有$\Theta^{*m}(\lVert V \rVert, x) > 0$。则$V$是可求长的。
:::

::: theorem thm:vrfd-integral-compactness (整变分场的紧性，Allard) {lean="none: Mathlib has no varifolds"}
设$V_1, V_2, \dots$是$U$中的整变分场，对每个开集$W \Subset U$都有$\sup_j ( \lVert V_j \rVert(W) + |\delta V_j|(W) ) < \infty$。则存在子列收敛于$U$中的整变分场。
:::

两者都在@allard1972中，Simon 的讲义里也有证明@simon1983a。对于第一个定理，可以证明在几乎每个点处$V$的放大图都收敛到一个密度为常数的平面，然后应用@thm:rcfb-measure。De Philippis、De Rosa 和 Ghiraldin 将该定理推广到依赖于切平面方向的能量@dephilippisderosaghiraldin2018。

::: example ex:vrfd-two-planes (重数出现在极限中)
设$V_j$由$\{ x_3 = \pm \frac1j \}$中的两个平行平面在$\mathbb{R}^3$中以重数$1$构成。所有$V_j$均为静止的。极限是重数为$2$的平面$\{ x_3 = 0 \}$。猫皮面$\{ x : jx \in M \}$对于猫皮面$M$的@ex:vrfd-catenoid具有相同的极限。在$0$附近，它们不是关于任何$j$的图形。因此，若平面的重数为$2$，则接近该平面的曲面作为变流体未必是图形。这就是阿勒德定理对质量施加条件的原因。
:::

## 只有一个方向的变分测度

下一个引理是 Allard 定理的极限情形。所有切平面都互相平行，且质量不超过圆盘的质量。我们只用单调性公式和测试场。

::: lemma lem:vrfd-one-direction (单一方向与小质量) {lean="none: Mathlib has no varifolds"}
设$V = \mu \otimes \delta_T$是$B(0, 1)$中的静止变分测度，且$T \in \mathbf{G}(n, m)$。假设对一切$r \in (0, 1)$，都有$\mu(B(0, 1)) \le \omega_m$和$\mu(B(0, r)) \ge \omega_m r^m$。则$\mu = \mathcal{H}^m \llcorner (T \cap B(0, 1))$。
:::

::: proof
当$r < 1$时，商$r^{-m} \mu(B(0, r))$至少为$\omega_m$。由@thm:vrfd-monotonicity，它不超过其当$r \to 1$时的极限，而该极限为$\mu(B(0, 1)) \le \omega_m$。因此它是常数，积分@eq:vrfd-increase对所有$0 < \rho < \sigma < 1$都等于$0$。唯一的平面是$T$，所以对几乎每个（关于$\mu$）$y$，都有$P_{T^\perp} y = 0$。因此$\mu$集中在$T \cap B(0, 1)$上，我们把它看作$\mathbb{R}^m$的单位球。

设$e \in T$和$\zeta \in C_c^1(B(0, 1))$，并取向量场$X = \zeta e$。则$\operatorname{div}_T X = \partial_e \zeta$，所以
$$ \int \partial_e \zeta \, d\mu = 0 . $$ {#eq:vrfd-invariant}
设$\rho_\varepsilon$是$T$上的偶磨光函数。当$|z| < 1 - \varepsilon$时，函数$u_\varepsilon(z) = \int \rho_\varepsilon(z - y) \, d\mu(y)$由@eq:vrfd-invariant可知，其$0$阶导数为零。所以$u_\varepsilon$是常数$c_\varepsilon$。当$\zeta \in C_c(T \cap B(0, 1))$时，对$\varepsilon \to 0$，我们得到$c_\varepsilon \int \zeta \, d\mathcal{H}^m = \int \rho_\varepsilon * \zeta \, d\mu \to \int \zeta \, d\mu$。因此$\mu = c \, \mathcal{H}^m \llcorner (T \cap B(0, 1))$，而$\mu(B(0, r)) = \omega_m r^m$给出$c = 1$。
:::

::: check chk:vrfd-compactness
1. 为什么变分测度的面积在$V_j \to V$下收敛，而第 6 章的周长只是下半连续的？
2. 在@lem:vrfd-one-direction中去掉界$\mu(B(0, 1)) \le \omega_m$。给出一个满足$\mu \ne \mathcal{H}^m \llcorner T$的例子。
3. @thm:vrfd-integral-compactness的哪个假设对锯齿形不成立？
:::
