---
title: 乘法形式
---

从现在起，$\mathcal{H}$是可分的。目标是把投影值测度转化为@eq:spbd-laplacian-symbol的酉等价。第一步是找一个对$A$"看得见"的向量。

::: definition def:spbd-cyclic (循环向量)
设$A \in B(\mathcal{H})$自伴，且$x \in \mathcal{H}$。$x, A x, A^2 x, \dots$的闭线性张成$\mathcal{H}_x$称为$x$的循环子空间。若$\mathcal{H}_x = \mathcal{H}$，则向量$x$是$A$的**循环向量**。
:::

$\mathcal{H}_x$约化$A$。它是不变的；若$y \perp \mathcal{H}_x$，则$\langle A^k x, A y \rangle = \langle A^{k+1} x, y \rangle = 0$，故$\mathcal{H}_x^\perp$也不变。所以到$\mathcal{H}_x$上的投影$P$与$A$交换；由@thm:spbd-borel-calculus的第 4 部分，对每个$f \in B_b(K)$，有$f(A) x = f(A) P x = P f(A) x \in \mathcal{H}_x$。

::: lemma lem:spbd-cyclic-decomposition (循环分解)
设$A \in B(\mathcal{H})$为自伴算子。存在非零向量$x_1, x_2, \dots$，其个数有限或可数，使得
$$ \mathcal{H} = \bigoplus_n \mathcal{H}_{x_n} , $$
一个正交和。
:::

::: proof
设 $z_1, z_2, \dots$ 在 $\mathcal{H}$ 中稠密。假设选取 $x_1, \dots, x_n$，使 $\mathcal{H}_{x_1}, \dots, \mathcal{H}_{x_n}$ 是正交的，且令 $P_n$ 为到它们的和上的投影，该和是闭的。每个 $\mathcal{H}_{x_j}$ 约化 $A$，因此 $P_n$ 与 $A$ 可交换。若每个 $z_k$ 都位于 $\operatorname{ran} P_n$ 中，则停止。否则，令 $k$ 为满足 $z_k \notin \operatorname{ran} P_n$ 的最小下标，并令 $x_{n+1} = (I - P_n) z_k$。$I - P_n$ 的值域是闭的，且在 $A$ 下不变，因此 $\mathcal{H}_{x_{n+1}}$ 位于其中，且与前面的那些正交。现在 $z_k = P_n z_k + x_{n+1}$ 位于 $\operatorname{ran} P_{n+1}$ 中，$z_1, \dots, z_{k-1}$ 也位于其中。因此每个 $z_k$ 都位于所有 $\mathcal{H}_{x_n}$ 的闭和中，所以该闭和就是 $\mathcal{H}$。
:::

在循环子空间上，$A$ 是一个乘法运算。设 $x$ 为循环向量，且 $\mu = \mu_x$。对 $f \in B_b(K)$，令 $V f = f(A) x$。由 @thm:spbd-borel-calculus 的第2部分，$\lVert V f \rVert^2 = \int |f|^2 \, d\mu$，因此 $V$ 保持 $L^2(\mu)$ 的范数，并延拓为 $L^2(\mu)$ 到 $\mathcal{H}$ 的等距映射，因为有界函数在 $L^2(\mu)$ 中稠密。它的值域是闭的，并包含每个 $p(A) x$，所以它就是 $\mathcal{H}_x = \mathcal{H}$，且 $V$ 是酉算子。由于 $A f(A) x = (\lambda f)(A) x$，$V^{-1} A V$ 是 $\lambda$ 在 $L^2(\mu)$ 上的乘法算子。

::: theorem thm:spbd-multiplication-form (谱定理的乘积形式)
设 $\mathcal{H}$ 可分离，且 $A \in B(\mathcal{H})$ 是自伴的。

1. 存在 $\sigma(A)$ 上的有限 Borel 测度 $\mu_1, \mu_2, \dots$，以及酉算子 $V \colon \bigoplus_n L^2(\mu_n) \to \mathcal{H}$，使得在每个直和分量上，$V^{-1} A V$ 是乘以 $\lambda$ 的乘法。
2. 存在有限测度空间 $(X, \mu)$、有界实值可测函数 $g$（定义在 $X$ 上）以及酉算子 $W \colon L^2(X, \mu) \to \mathcal{H}$，满足 $W^{-1} A W = M_g$。
:::

::: proof
从 @lem:spbd-cyclic-decomposition 中取 $x_n$，并将每个替换为 $2^{-n} x_n / \lVert x_n \rVert$；后者具有相同的循环子空间。把上述构造用于 $\mathcal{H}_{x_n}$ 上的 $A$，取 $\mu_n = \mu_{x_n}$，并在 $n$ 上相加酉算子 $V_n$。这是第1部分。对第2部分，令 $X$ 为各份 $\sigma(A) \times \{n\}$ 的不相交并，并令 $\mu(\Omega \times \{n\}) = \mu_n(\Omega)$ 和 $g(\lambda, n) = \lambda$。于是 $\mu(X) = \sum_n 4^{-n} \le \frac13$，$L^2(X, \mu)$ 成为 $\bigoplus_n L^2(\mu_n)$，而 $M_g$ 是每个直和分量上乘以 $\lambda$ 的乘法算子。
:::

由 @thm:ubd-multiplication-spectrum，$\sigma(A)$ 是 $g$ 的本质值域。第1部分中的测度不唯一：循环向量可以替换为 $f(A) x$，其中 $f$ 有界且 $1/f$ 有界，这把 $\mu_x$ 变为 $|f|^2 \mu_x$。

::: example ex:spbd-laplacian-form
对 $\ell^2(\mathbb{Z})$ 上的 $A = -\Delta$，@eq:spbd-laplacian-symbol 是第2部分，取 $X = \mathbb{T}$ 和 $g = 2 - 2 \cos \theta$。对第1部分，注意 $A$ 与反射 $u(n) \mapsto u(-n)$ 可交换，所以偶序列和奇序列各自约化 $A$。向量 $A^k \delta_0$ 是偶的，支集在 $[-k, k]$ 中，在 $\pm k$ 处的分量取 $(-1)^k$。所以 $\delta_0, \dots, A^m \delta_0$ 的张成空间是支集在 $[-m, m]$ 中的偶序列，且 $\mathcal{H}_{\delta_0}$ 是 $\ell^2(\mathbb{Z})$ 的偶部分。同样，$y = \delta_1 - \delta_{-1}$ 是奇部分上的循环向量。由于 $U y = 2i \sin \theta$，代入 @eq:spbd-arcsine 得到 $[0, 4]$ 上的 $d\mu_y = \pi^{-1} \sqrt{\lambda (4 - \lambda)} \, d\lambda$。所以 $A$ 是 $L^2(\mu_{\delta_0}) \oplus L^2(\mu_y)$ 上乘以 $\lambda$ 的乘法算子（@fig:spbd-multiplication）。每个 $\lambda \in (0, 4)$ 是 $g$ 在两个点 $\pm \theta$ 处的值，并出现在两个直和分量中。
:::

::: figure fig:spbd-multiplication {fig=n12-spbd-multiplication width=0.95}
$-\Delta$ 在 $\ell^2(\mathbb{Z})$ 上的乘法形式。（a）函数 $g(\theta) = 2 - 2 \cos \theta$（定义在 $\mathbb{T}$ 上）；每个水平 $\lambda \in (0, 4)$ 在 $\pm \theta$ 处取到。（b）$\mu_{\delta_0}$ 的密度（反正弦律），以及 $y = \delta_1 - \delta_{-1}$ 的 $\mu_y$ 的密度，分别对应偶序列和奇序列。
:::

::: example ex:spbd-no-cyclic
$A = \operatorname{diag}(1, 1, 2)$ 在 $\mathbb{C}^3$ 上没有循环向量。由于 $(A - 1)(A - 2) = 0$，$A^2 x$ 是 $x$ 和 $A x$ 的组合，所以对每个 $x$，都有 $\dim \mathcal{H}_x \le 2$。两个循环子空间就够了：$x_1 = e_1 + e_3$ 给出 $\mathcal{H}_{x_1} = \operatorname{span} \{e_1, e_3\}$，而 $\mathcal{H}_{e_2} = \mathbb{C} e_2$ 给出另一个（@fig:spbd-cyclic）。
:::

::: figure fig:spbd-cyclic {fig=n12-spbd-cyclic width=0.8}
$\operatorname{diag}(1, 1, 2)$在$\mathbb{C}^3$上。特征值$1$的特征子空间是$e_1, e_2$所在的平面。$e_1 + e_3$的循环子空间是$e_1, e_3$所在的平面，$e_2$所在的直线是第二个循环子空间。
:::

::: pitfall
循环分解取决于选择，直和项数不是不变量。对 $-\Delta$，它可以有两项，也可以有无穷多项：每个 $E(\Delta_j) \delta_0$ 和每个 $E(\Delta_j) y$ 对应一项，它们的区间 $\Delta_j$ 互不相交且覆盖 $[0, 4]$。不变的是谱被覆盖的次数，即重数：对 $(0, 4)$ 上的 $-\Delta$ 和 @exr:spbd-multiplicity，它是 $2$。
:::

::: check chk:spbd-multiplication
1. 证明 $x = (1, 1, 1)$ 是 $\operatorname{diag}(1, 2, 3)$ 的循环向量，并求 $\mu_x$。
2. 求特征向量的循环子空间，以及 $\operatorname{diag}(1, 1, 2)$ 的 $e_1 + e_2$ 的循环子空间。
:::
