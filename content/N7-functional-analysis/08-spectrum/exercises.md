---
title: 练习
---

::: exercise exr:sptr-integral-adjoint {level=1}
设$k$在$[0, 1]^2$上连续，且$(T_k f)(x) = \int_0^1 k(x, y) f(y) \, dy$在$L^2[0, 1]$上成立。

1. 证明$T_k^*$是核为$\overline{k(y, x)}$的积分算子。
2. 证明 Volterra 算子$V$满足$(V + V^*) f = \langle 1, f \rangle \, 1$，其中$1$是常数函数。
3. 由此推出$2 \operatorname{Re} \langle f, V f \rangle = |\langle 1, f \rangle|^2$，因此$W(V)$位于半平面$\operatorname{Re} z \ge 0$内。
:::

::: exercise exr:sptr-diagonal {level=1}
设$(d_k)$为有界复数序列，且设$D x = (d_1 x_1, d_2 x_2, \ldots)$在$\ell^2$上成立。

1. 证明$\sigma_p(D) = \{ d_k : k \ge 1 \}$。
2. 证明$\sigma(D)$是该集合的闭包。对位于该集合之外的$z$，写出$(z - D)^{-1}$。
3. 对于$d_k = 1/k$，求$\sigma(D)$的三个部分。
:::

::: exercise exr:sptr-isometry {level=1}
设$T \in B(H)$是等距算子，且对所有$x$都有$\lVert T x \rVert = \lVert x \rVert$。

1. 利用极化恒等式证明$T^* T = I$。
2. 证明$T T^*$是到闭子空间$T(H)$上的正交投影。
3. 证明$T$是幺正算子当且仅当$T(H) = H$。
4. 求右移算子$S$的$\sigma(S^* S)$和$\sigma(S S^*)$。
:::

::: exercise exr:sptr-shift-other-spaces {level=2}
设$L x = (x_2, x_3, \ldots)$为$\ell^1$上和$\ell^\infty$上的左移算子。

1. 在$\ell^1$上证明$\sigma_p(L) = \mathbb{D}$和$\sigma(L) = \overline{\mathbb{D}}$。
2. 在$\ell^\infty$上证明$\sigma_p(L) = \overline{\mathbb{D}}$。
3. 由@ex:sptr-shift-ell1可知，$\ell^\infty$上的左移是$\ell^1$上右移$S$的对偶映射。证明$S$没有特征值，且对$|z| \le 1$，$z - S$的值域在$\ell^1$中不稠密。使用一个在值域上为零的泛函。
:::

::: exercise exr:sptr-dual-spectrum {level=2}
设$X$为复Banach空间，$T \in B(X)$。证明$\sigma(T') = \sigma(T)$。用@thm:sptr-adjoint作为$(z - T)'$的逆的模型，用@thm:bop-closed-range证明另一方向的包含关系。
:::

::: exercise exr:sptr-multiplication-continuous {level=2}
设$g$在$[0, 1]$上连续，且设$M_g f = g f$在$L^2[0, 1]$上成立。

1. 证明$M_g^* = M_{\overline{g}}$，并证明$\sigma(M_g) = g([0, 1])$。
2. 证明$z$是$M_g$的特征值当且仅当集合$\{ g = z \}$的长度为正。
3. 对于$g(x) = \min(2x, 1)$，求$\sigma(M_g)$的三个部分。
:::

::: exercise exr:sptr-weighted-shift {level=2}
设$(a_k)$为有界正数序列，且设$Z x = (0, a_1 x_1, a_2 x_2, \ldots)$在$\ell^2$上成立。

1. 对于$a_k = 1/k$，证明$\lVert Z^n \rVert = 1/n!$和$\sigma(Z) = \{ 0 \}$，并证明$Z$没有特征值。谱的哪一部分包含$0$？
2. 对于权重$2, 1, 2, 1, \ldots$，求$\lVert Z^n \rVert$和$r(Z)$。
:::

::: exercise exr:sptr-bilateral-shift {level=2}
设$\ell^2(\mathbb{Z})$为满足$\sum_k |x_k|^2 < \infty$的双边序列$(x_k)_{k \in \mathbb{Z}}$构成的希尔伯特空间，并设$(U x)_k = x_{k-1}$。

1. 证明$U$是幺正的，且$U^*$是移位算子$(U^* x)_k = x_{k+1}$。
2. 证明$\sigma(U)$位于单位圆上。对$|z| < 1$，写出$z - U = - U (I - z U^*)$。
3. 证明$U$没有特征值。
4. 设$|z| = 1$，并设$x$的元素在$1 \le k \le n$处为$z^{-k}/\sqrt{n}$，其余位置为$0$。计算$\lVert (z - U) x \rVert$，并推出$\sigma(U) = \sigma_c(U)$是单位圆。与@prop:sptr-shift比较。
:::

::: exercise exr:sptr-jordan-three {level=2}
设$J$为$3 \times 3$矩阵，对角线上方的元素为$1$，其余位置为$0$。

1. 证明$e^{it} J$与$J$酉等价，并推出$W(J)$是以$0$为圆心的闭圆盘。
2. 证明这个圆盘的半径是$\frac12 (J + J^*)$的最大特征值，并求出它。
:::

::: exercise exr:sptr-products {level=3}
设$A, C \in B(X)$，其中$X \ne \{0\}$为复Banach空间。

1. 设$I - A C$的逆为$E$。证明$I + C E A$是$I - C A$的逆。
2. 推出$\sigma(A C) \cup \{ 0 \} = \sigma(C A) \cup \{ 0 \}$。
3. 证明$A C - C A \ne I$。用反证法，并比较非空紧集$\sigma(C A)$中点的实部的最大值与最小值。
:::

::: exercise exr:sptr-radius-rules {level=3}
设$A, C \in B(X)$，其中$X$为复Banach空间。

1. 用Gelfand公式证明$r(A C) = r(C A)$。
2. 设$A C = C A$。证明$r(A C) \le r(A) r(C)$和$r(A + C) \le r(A) + r(C)$。对于和，用二项式定理估计$\lVert (A + C)^n \rVert$。
3. 求$2 \times 2$矩阵$A$和$C$，使$r(A) = r(C) = 0$且$r(A + C) = r(A C) = 1$。
:::

::: exercise exr:sptr-self-adjoint {level=3}
证明@thm:sptr-self-adjoint。设$T$为自伴算子，其中$a$和$b$与那里相同。

1. 设$z = s + i t$，其中$t \ne 0$。由$\langle x, (z - T) x \rangle$的虚部证明$\lVert (z - T) x \rVert \ge |t| \lVert x \rVert$。
2. 证明对所有$z \in \mathbb{C}$都有$\lVert (z - T) x \rVert \ge \operatorname{dist}(z, [a, b]) \lVert x \rVert$。
3. 由第2部分和@prop:sptr-kernel-range推出：对$z \notin [a, b]$，$z - T$可逆。
4. 设$P = b - T$，使得$\langle x, P x \rangle \ge 0$。证明$|\langle y, P x \rangle|^2 \le \langle x, P x \rangle \langle y, P y \rangle$。取单位向量$x_n$，使$\langle x_n, P x_n \rangle \to 0$且$y = P x_n$，并证明$b$是近似特征值。对$a$同样处理。
:::

::: exercise exr:sptr-boundary {level=3}
证明@prop:sptr-boundary。设$z$是$\sigma(T)$的边界点，且设$z_n \notin \sigma(T)$趋于$z$。

1. 证明$\lVert R(z_n) \rVert \to \infty$。
2. 选取单位向量$y_n$，使$\lVert R(z_n) y_n \rVert \ge \frac12 \lVert R(z_n) \rVert$，并设$x_n = R(z_n) y_n / \lVert R(z_n) y_n \rVert$。证明$(z - T) x_n \to 0$。
3. 对于$\ell^2$上的右移算子$S$，证明$\lVert (z - S) x \rVert \ge |1 - |z|| \, \lVert x \rVert$。推出$\sigma(S)$的边界位于单位圆上，且因为$0 \in \sigma(S)$，有$\sigma(S) = \overline{\mathbb{D}}$。
:::

::: exercise exr:sptr-numerical-range-operators {level=3}
算子的$W(T)$不一定闭。

1. 证明：对$L^2[0, 1]$上的乘法算子$M$，有$W(M) = (0, 1)$。对$0 < t < 1$，在长度为$1/n$、中点为$t$的区间$I$上使用函数$\sqrt{n} \, \mathbb{1}_I$。
2. 设$T = S + S^*$在$\ell^2$上。证明$\langle x, T x \rangle = 2 \operatorname{Re} \sum_{k \ge 1} \overline{x_{k+1}} \, x_k$，且对每个单位向量$x$都有$|\langle x, T x \rangle| < 2$。
3. 设$u$的元素在$k \le n$处为$1/\sqrt{n}$，其余位置为$0$，并设$v_k = (-1)^k u_k$。求$\langle u, T u \rangle$和$\langle v, T v \rangle$。推出$W(T) = (-2, 2)$。使用沿从$u$到$v$的路径上的单位向量。
4. 推出$-2$和$2$属于$\sigma(T)$，但不是$T$的特征值。
:::

::: exercise exr:sptr-toeplitz-hausdorff {level=4 source=toeplitz1918}
设$H$为复希尔伯特空间，$T \in B(H)$。

1. 证明$W(T)$是凸的[@hausdorff1919]。取单位向量$u$和$v$，设$E$为它们张成的空间，$P$为到$E$上的正交投影，并对$E$上的算子$P T$应用@exr:cip-numerical-range。
2. 设$z$到闭集$\overline{W(T)}$的距离为$d > 0$。证明$\lVert (z - T) x \rVert \ge d \lVert x \rVert$和$\lVert (\overline{z} - T^*) x \rVert \ge d \lVert x \rVert$。
3. 推出$\sigma(T) \subseteq \overline{W(T)}$。
4. 证明右移算子的$\overline{W(S)} = \overline{\mathbb{D}}$，以及$W(S) = \mathbb{D}$。
:::

::: exercise exr:sptr-gelfand-ring {level=4 source=gelfand1941}
设$A$为有单位元$1$的复Banach代数。也就是说，$A$是带有结合的双线性乘法的Banach空间，使得$\lVert a b \rVert \le \lVert a \rVert \lVert b \rVert$且$\lVert 1 \rVert = 1$。设$\sigma(a)$是所有满足$z 1 - a$在$A$中无逆的$z$组成的集合。

1. 证明$\sigma(a)$是紧集，且位于半径为$\lVert a \rVert$的圆盘内。
2. 证明$\sigma(a)$非空，且$\max \{ |z| : z \in \sigma(a) \} = \lim_n \lVert a^n \rVert^{1/n}$。用泛函$f \in A^*$代替$f(\cdot \, x)$。
3. 设$A$为单位圆上连续函数构成的代数，赋予最大范数；设$B$为$z$中多项式在$A$中的闭包。证明函数$z$在$A$中的谱是单位圆；在$B$中的谱是闭圆盘$\overline{\mathbb{D}}$。利用最大模原理。
:::

::: exercise exr:sptr-volterra-compute {level=2 compute=true}
将$V$在$L^2[0, 1]$上离散化，取$N = 800$个等分单元的中点：设$V_N$的元素在对角线下方为$h = 1/N$，在对角线上为$h/2$，在对角线上方为$0$。

1. 用幂法在$(V_N^n)^* V_N^n$上计算$n \le 20$的$\lVert V_N^n \rVert$，并将其与@prop:bop-volterra-powers中的界$1/n!$比较。
2. 把$r(V)$的估计$\lVert V_N^n \rVert^{1/n}$与$(1/n!)^{1/n}$并列列出，并说明它们趋于$0$的速度。
3. 列出$n! \lVert V_N^n \rVert$的表格。你观察到了什么？
:::

::: exercise exr:sptr-lean {level=2 lean=true}
在 Mathlib 中，`spectrum ℂ a`是复代数中元素$a$的谱，而`spectrum.nonempty a`说明：对于非平凡复Banach代数，它非空。

1. 在 Lean 中陈述：对每个$a$，存在$z \in \mathbb{C}$使得`¬ IsUnit (algebraMap ℂ A z - a)`，并用`spectrum.nonempty a`证明。
2. `spectrum.nonempty`的哪个假设对应@thm:sptr-nonempty中的条件$X \ne \{0\}$，哪个对应$X$的完备性？将此结果应用于$A = B(X)$。
:::
