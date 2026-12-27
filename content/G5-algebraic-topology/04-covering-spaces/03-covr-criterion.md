---
title: 提升准则
---

路径总是可以提升，但$S^1$上的恒等映射不能提升到$\mathbb{R}$，因为$\omega_1$的提升不是回路。本节给出一个用基本群表述的判别法。

## 准则

回顾G1的内容，一个空间是局部路径连通的，当且仅当每个点的每个邻域都包含该点的一个路径连通的开邻域（@def:tcon-locally-path-connected）。一个局部路径连通空间的覆叠空间也是局部路径连通的，因为每一层都与底空间的一个开子集同胚。

::: theorem thm:covr-lifting-criterion (提升判据)
设$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$为覆叠映射，设$f \colon (Y, y_0) \to (X, x_0)$为映射，其中$Y$路径连通且局部路径连通。映射$f$的提升$\tilde{f} \colon (Y, y_0) \to (\tilde{X}, \tilde{x}_0)$存在，当且仅当
$$ f_* \pi_1(Y, y_0) \subseteq p_* \pi_1(\tilde{X}, \tilde{x}_0) . $$ {#eq:covr-criterion}
如果存在，那么它是唯一的。
:::

::: proof
若$\tilde{f}$存在，则由函子性质@eq:fgrp-functor可知$f_* = p_* \tilde{f}_*$成立，因此$f_*$的像包含于$p_*$的像中。唯一性由@prop:covr-unique-lift得出，因为$Y$是路径连通的。

现在假设@eq:covr-criterion成立，并记$H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$。*$\tilde{f}$的定义。* 设$y \in Y$。在$Y$中取一条从$y_0$到$y$的路径$\gamma$，并设$\tilde{f}(y)$是$f \circ \gamma$从$\tilde{x}_0$出发的提升的终点。我们证明$\tilde{f}(y)$不依赖于$\gamma$。设$\gamma'$是另一条从$y_0$到$y$的路径。以$y_0$为基点的闭路$\gamma \cdot \bar{\gamma}'$在$\pi_1(Y, y_0)$中有同伦类，因此$(f \circ \gamma) \cdot (f \circ \bar{\gamma}')$的类属于$H$。由@prop:covr-injective知，这个闭路从$\tilde{x}_0$出发的提升仍是闭路。这个提升是先沿$f \circ \gamma$从$\tilde{x}_0$出发的提升走到点$e$，再沿$f \circ \bar{\gamma}'$从$e$出发的提升$\lambda$，最终到达$\tilde{x}_0$。反向路径$\bar{\lambda}$提升$f \circ \gamma'$并从$\tilde{x}_0$出发，所以它是$f \circ \gamma'$从$\tilde{x}_0$出发的提升，终点是$e$。因此两条路径给出同一个点$e$。若$y = y_0$，常值路径给出$\tilde{f}(y_0) = \tilde{x}_0$，因此在所有情形下都有$p(\tilde{f}(y)) = f(y)$。

*连续性。* 设$y \in Y$，设$U$是$f(y)$的一个均匀覆叠邻域，设$V$是$U$上方含有$\tilde{f}(y)$的那一层。由于$f$连续且$Y$局部路径连通，存在$y$的一个路径连通的开邻域$N$，满足$f(N) \subseteq U$。设$y' \in N$，取一条从$y_0$到$y$的路径$\gamma$，以及在$N$中从$y$到$y'$的路径$\eta$，并用路径$\gamma \cdot \eta$来计算$\tilde{f}(y')$。$f \circ (\gamma \cdot \eta)$的提升是先沿$f \circ \gamma$的提升走到$\tilde{f}(y)$，再沿$f \circ \eta$从$\tilde{f}(y)$出发的提升。路径$f \circ \eta$位于$U$中，因此它从$\tilde{f}(y)$出发的提升是$(p|_V)^{-1} \circ f \circ \eta$。所以$\tilde{f}(y') = (p|_V)^{-1}(f(y'))$。于是$\tilde{f} = (p|_V)^{-1} \circ f$在$N$上成立，且$\tilde{f}$在$y$处连续。
:::

这个定理就是**提升判据**。局部路径连通性只在证明连续性时用到；而@exr:covr-warsaw给出了一个路径连通空间$Y$，其$\pi_1(Y)$是平凡群，以及一个没有提升到$\mathbb{R}$的映射$Y \to S^1$。

::: corollary cor:covr-simply-connected-lift (从单连通空间出发的映射)
设$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$为覆盖映射，设$Y$是单连通且局部路径连通的。每个映射$f \colon (Y, y_0) \to (X, x_0)$都有唯一的提升$\tilde{f}$，满足$\tilde{f}(y_0) = \tilde{x}_0$。
:::

::: proof
这个群$\pi_1(Y, y_0)$是平凡群，所以@eq:covr-criterion成立。
:::

例如，设 $n \ge 2$。则 $S^n$是单连通的（@prop:fgrp-sphere），因此每个映射 $f \colon S^n \to S^1$都可以提升为一个映射 $\tilde{f} \colon S^n \to \mathbb{R}$。直线是可收缩的，所以 $\tilde{f}$和 $f = p \circ \tilde{f}$是平凡同伦的。

## 三个应用

::: example ex:covr-roots (圆的映射的根)
设$f \colon S^1 \to S^1$是一个映射，满足$f(1) = 1$，次数为$d$，并设$n \ge 1$。我们要问$f$何时有$n$次根：即存在映射$g \colon S^1 \to S^1$，满足$g(1) = 1$，并且对所有$z$都有$g(z)^n = f(z)$。这样的$g$正是$f$通过覆叠$p_n(z) = z^n$的提升。由@ex:covr-sheets-examples知，$(p_n)_* \pi_1(S^1)$是$n \mathbb{Z}$，而$f_* \pi_1(S^1)$是$d \mathbb{Z}$。由@thm:covr-lifting-criterion知，$g$存在当且仅当$d \mathbb{Z} \subseteq n \mathbb{Z}$，也就是$n$整除$d$。这时$g$唯一，且次数为$d / n$。
:::

::: example ex:covr-logarithm (连续对数)
映射$\exp \colon \mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$是覆叠映射。通过$\mathbb{C} \setminus \{ 0 \} \cong (0, \infty) \times S^1$，它等于同胚$x \mapsto e^x$与覆叠$y \mapsto e^{i y}$的乘积。设$\Omega \subseteq \mathbb{C} \setminus \{ 0 \}$是单连通的开集，设$z_0 \in \Omega$。由@cor:covr-simply-connected-lift知，$\Omega$的包含映射有提升$L \colon \Omega \to \mathbb{C}$，其中$L(z_0)$是$z_0$的任意一个对数。于是$e^{L(z)} = z$在$\Omega$上成立，所以$L$是$\Omega$上的连续对数。
:::

第三个应用利用了$\pi_1(\mathbb{R}P^2)$的阶为$2$，由@prop:svk-surfaces得出。

::: proposition prop:covr-rp2-circle (从射影平面到圆周的映射) {lean="none: the proof needs the fundamental group of the projective plane, which this library has not stated yet"}
每个映射$f \colon \mathbb{R}P^2 \to S^1$都是零伦的。
:::

::: proof
空间$\mathbb{R}P^2$是路径连通的，因为它是$S^2$的像；它也是局部路径连通的，因为$S^2 \to \mathbb{R}P^2$是局部同胚（@ex:covr-sphere-projective）。选取基点$y_0$，并旋转圆周使得$f(y_0) = (1, 0)$。像$f_* \pi_1(\mathbb{R}P^2, y_0)$是$\mathbb{Z}$的子群，至多有$2$个元素。这样的子群只有$0$，因为$\mathbb{Z}$中没有阶为$2$的元素。因此对覆叠$p \colon \mathbb{R} \to S^1$而言@eq:covr-criterion成立，于是$f$有提升$\tilde{f} \colon \mathbb{R}P^2 \to \mathbb{R}$。同伦$(y, t) \mapsto p((1 - t) \tilde{f}(y))$从$f$变到常值映射。
:::

@fig:covr-sphere-rp2中的闭路不是零伦的。它从北极出发的提升终止于南极，所以由@prop:covr-injective知，它的类不在$p_*$的平凡像中。

## 同构的覆叠空间

两个覆叠空间$p_1 \colon \tilde{X}_1 \to X$与$p_2 \colon \tilde{X}_2 \to X$同构，是指存在同胚$\varphi \colon \tilde{X}_1 \to \tilde{X}_2$满足$p_2 \circ \varphi = p_1$。映射$z \mapsto z^2$与@ex:covr-sphere-projective的映射$S^1 \to \mathbb{R}P^1$是同构的，由同胚$\mathbb{R}P^1 \cong S^1$给出。

::: proposition prop:covr-isomorphic (当两个覆叠空间是同构时) {lean="none: this library has not stated it yet"}
设$X$是路径连通且局部路径连通的，设$p_1 \colon (\tilde{X}_1, \tilde{x}_1) \to (X, x_0)$和$p_2 \colon (\tilde{X}_2, \tilde{x}_2) \to (X, x_0)$是覆叠映射，其中$\tilde{X}_1$和$\tilde{X}_2$是路径连通的。存在同构$\varphi$满足$\varphi(\tilde{x}_1) = \tilde{x}_2$当且仅当
$$ p_{1*} \pi_1(\tilde{X}_1, \tilde{x}_1) = p_{2*} \pi_1(\tilde{X}_2, \tilde{x}_2) . $$ {#eq:covr-same-subgroup}
不指定基点时，$\tilde{X}_1$与$\tilde{X}_2$同构，当且仅当这两个子群在$\pi_1(X, x_0)$中共轭。
:::

::: proof
$\tilde{X}_1$和$\tilde{X}_2$是$X$的覆盖空间，因此局部路径连通。若$\varphi$存在，则$p_{1*} = p_{2*} \varphi_*$与$p_{2*} = p_{1*} (\varphi^{-1})_*$相等，所以两个像相同。反之，假设@eq:covr-same-subgroup。由@thm:covr-lifting-criterion知，$p_1$通过$p_2$存在提升$\varphi \colon \tilde{X}_1 \to \tilde{X}_2$，且满足$\varphi(\tilde{x}_1) = \tilde{x}_2$；$p_2$通过$p_1$存在提升$\psi \colon \tilde{X}_2 \to \tilde{X}_1$，且满足$\psi(\tilde{x}_2) = \tilde{x}_1$。映射$\psi \circ \varphi$是$p_1$通过$p_1$的提升，并固定$\tilde{x}_1$，而$\tilde{X}_1$的恒等映射是另一个这样的提升。由@prop:covr-unique-lift知，$\psi \circ \varphi$是恒等映射。同样地，$\varphi \circ \psi$也是恒等映射，因此$\varphi$是同胚。

对于第二个结论，同构$\varphi$把$\tilde{x}_1$送到纤维$p_2^{-1}(x_0)$中的某一点。由@lem:covr-conjugate知，该纤维上各点对应的子群构成$p_{2*} \pi_1(\tilde{X}_2, \tilde{x}_2)$的共轭类。因此$\tilde{X}_1 \cong \tilde{X}_2$当且仅当$\tilde{X}_1$的子群是这些子群之一。
:::

所以，一个路径连通的覆叠空间在差一个同构的意义下，由$\pi_1(X, x_0)$的一个子群（到共轭为止）唯一确定。第4.5节将证明，只要对$X$再加一个较弱的条件，每个子群都会出现。

::: check chk:covr-criterion
1. 哪些满足$f(1) = 1$的映射$f \colon S^1 \to S^1$，能通过$z \mapsto z^4$提升为把$1$送到$i$的映射？
2. 设$f \colon S^1 \to S^1 \times S^1$为$f(z) = (z^2, z^3)$。$f$能否提升到$\mathbb{R}^2$？常值映射$S^2 \to S^1 \times S^1$能否提升？
3. 解释为什么圆的映射$z \mapsto z^2$与平凡的$2$重覆叠$S^1 \times \{ 0, 1 \} \to S^1$不同构。
:::
