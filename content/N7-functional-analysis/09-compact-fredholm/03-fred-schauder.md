---
title: 绍德定理
---

第9.1节发现，求解$f - 3 A f = g$的条件涉及转置核的齐次方程。在巴拿赫空间中，$T$的转置为其巴拿赫空间伴随算子$T' \colon Y^* \to X^*$，满足$(T' g)(x) = g(T x)$（@def:sptr-banach-adjoint）。本节证明当$T$为紧算子时，$T'$也是紧算子。第9.5节则将紧算子理论应用于$T'$以及$T$。

::: example ex:fred-adjoint-a ($A$在$C[0, 1]$上的伴随算子)
取实数标量。由 @thm:rmk-dual 可知，$C[0, 1]$ 的对偶由$[0, 1]$上的带符号拉东测度$\nu$组成，满足 $\nu(f) = \int f \, d\nu$。对于第 9.1 节中的算子$A$，
$$ (A' \nu)(f) = \nu(A f) = \int_0^1 x \, d\nu(x) \cdot \int_0^1 y \, f(y) \, dy . $$
所以$A' \nu$是密度为$c \, y$的测度，其中$c = \int_0^1 x \, d\nu(x)$。伴随算子$A'$的秩为$1$，它将测度（例如狄拉克测度$\delta_{1/2}$）映射到具有连续密度的测度。
:::

::: theorem thm:fred-schauder (Schauder 的关于伴随算子的定理)
设$X$和$Y$为巴拿赫空间，且设$T \in B(X, Y)$。则$T$是紧的当且仅当$T'$是紧的。
:::

::: lean thm:fred-schauder
:::

这是**绍德伴随定理**。正向的证明把$Y^*$单位球中的泛函转化为紧度量空间上的连续函数，并使用阿尔泽拉-阿斯科利定理。

::: proof
设$T$是紧集，$L$是$T(B_X)$的闭包，其中$B_X$是$X$的闭单位球。则$L$是紧度量空间，且对$y \in L$中的$\lVert y \rVert \le \lVert T \rVert$成立。设$(g_n)$是$Y^*$的闭单位球中的一个序列，$u_n$是$g_n$在$L$上的限制。则对$y, y' \in L$中的$|u_n(y)| \le \lVert T \rVert$和$|u_n(y) - u_n(y')| \le \lVert y - y' \rVert$成立。因此$\{ u_n \}$在$C(L)$中是有界且等连续的。由@thm:asc-arzela-ascoli（对复标量，分别应用于实部和虚部），存在子列$(u_{n_k})$在$L$上一致收敛，因此它是$L$上上确界范数下的柯西列。现在
$$ \lVert T' g_{n_k} - T' g_{n_j} \rVert = \sup_{\lVert x \rVert \le 1} | g_{n_k}(T x) - g_{n_j}(T x) | \le \sup_{y \in L} | u_{n_k}(y) - u_{n_j}(y) | . $$
所以$(T' g_{n_k})$是 Banach 空间$X^*$中的柯西序列，因而收敛。因此$T'$是紧集。

反之，设$T'$是紧集。由第一部分可知，$T'' \colon X^{**} \to Y^{**}$是紧集。设$J_X$和$J_Y$是标准嵌入（@def:hahn-bidual）。对$x \in X$和$g \in Y^*$，
$$ (T'' J_X x)(g) = (J_X x)(T' g) = (T' g)(x) = g(T x) = (J_Y T x)(g) . $$
所以$J_Y(T(B_X)) = T''(J_X(B_X))$位于$X^{**}$的单位球在$T''$下的像中，且全有界。由于$J_Y$是等距映射（@prop:hahn-bidual-isometry），$T(B_X)$在$Y$中全有界。由于$Y$是完备的，其闭包是紧集（@cor:cpt-closed-totally-bounded）。
:::

在希尔伯特空间$H$上，第8章（@def:sptr-hilbert-adjoint）定义的希尔伯特空间伴随$T^*$就是$T'$，可借助 Riesz–Fréchet 定理来理解：$T^* = R^{-1} T' R$，其中$R y = \langle y, \cdot \rangle$是$H$到$H^*$上的等距映射（@thm:hilb-riesz-frechet）。$R$是共轭线性的，但它把有界序列映为有界序列，把收敛序列映为收敛序列。所以$T$是紧算子当且仅当$T^*$是紧算子。例如$V^*$（其中$(V^* f)(x) = \int_x^1 f(y) \, dy$）在$L^2[0, 1]$上是紧算子。

::: check chk:fred-schauder
1. 设$D$是$c_0$上的对角算子，对角元为$1/n$。求$D'$在$\ell^1 = c_0^*$上的表示。它是紧算子吗？
2. 求算子$A$（见@ex:fred-adjoint-a）的$A' \delta_{1/2}$。
3. $\ell^2$上的右移算子$S$不是紧算子。@thm:fred-schauder对$S^*$说明了什么？
:::
