---
title: 酉表示
---

$L^2(G)$是有限维表示之和。紧群通过酉映射作用在其上的任意可分希尔伯特空间也是如此。

::: definition def:pewe-unitary (酉表示)
$G$在希尔伯特空间$H$上的[酉表示]{.idx}是$G$到$H$的酉算子群的同态，且对每个$v \in H$，$g \mapsto gv$是连续的。
:::

::: lean def:pewe-unitary
:::

要求算子范数连续的要求过高。在圆的左正则表示中，令$a = e^{i\pi/m}$。则$R_a$把$e^{imt}$变成相反数，所以$\lVert R_a - I \rVert = 2$，尽管当$m \to \infty$时$a \to 1$。

若闭子空间$H_1, H_2, \dots$两两正交，且由它们的元素组成的有限和都在$H$中稠密，则$H$是这些闭子空间的正交和。此时每个$v \in H$都可写成收敛和$\sum_j v_j$，其中$v_j$是$v$在$H_j$上的正交投影。

::: lemma lem:pewe-subspace (有限维子空间) {lean="none: the proof needs the spectral theorem for compact self-adjoint operators, which Mathlib does not have"}
设$H \ne \{0\}$是紧群$G$的酉表示。则$H$有异于$\{0\}$的有限维不变子空间。
:::

::: proof
对$k \in C(G)$和$v \in H$，令$\pi(k)v \in H$为满足下式的向量：
$$ \langle u, \pi(k)v \rangle = \int_G k(g)\,\langle u, gv \rangle \, dg \qquad \text{for all } u \in H . $$ {#eq:pewe-integrated}
由@thm:hilb-riesz-frechet，它存在，因为取共轭后积分关于$u$是线性的，且绝对值至多为$\lVert k \rVert_\infty\lVert u \rVert\,\lVert v \rVert$。所以$\lVert \pi(k)v \rVert \le \lVert k \rVert_\infty\lVert v \rVert$。作替换$g \to a^{-1}g$得$a\,\pi(k)v = \pi(L_ak)v$。

固定$v$，使$\lVert v \rVert = 1$。在$e$的一个邻域上有$\operatorname{Re}\langle v, gv \rangle > \frac12$。取连续函数$k \ge 0$，其积分为$1$且在该邻域外为零。则$\operatorname{Re}\langle v, \pi(k)v \rangle \ge \frac12$，所以$\pi(k)v \ne 0$。由@thm:pewe-peter-weyl，存在$\varphi \in \mathcal{R}(G)$使$\lVert k - \varphi \rVert_\infty < \frac12$。于是$\lVert \pi(k)v - \pi(\varphi)v \rVert < \frac12$，且$\pi(\varphi)v \ne 0$。

写$\varphi(g) = \langle p, gq \rangle$，其中$p, q$在表示$U$中。则$L_a\varphi$是$g \mapsto \langle ap, gq \rangle$。所以向量$\pi(\psi)v$——其中$\psi(g) = \langle p', gq \rangle$，$p' \in U$——构成$H$的不变子空间。其维数至多为$\dim U$，且包含$\pi(\varphi)v \ne 0$。
:::

::: theorem thm:pewe-unitary (紧群的酉表示) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
设$H$是紧群$G$在可分希尔伯特空间上的酉表示。

1. $H$是有限个或可数个有限维不可约不变子空间的正交和。
2. 对$V \in \widehat G$，与$V$同构的这些子空间的个数等于空间$\operatorname{Hom}_G(V, H)$中$G$-映射$V \to H$的维数。因此它与该和的选取无关。
:::

::: proof
1\. 设$S$是$H$的所有有限维不变子空间之和。$S$的闭包是不变的，其正交补也是不变的。若该正交补不是$\{0\}$，则由@lem:pewe-subspace它含有一个有限维不变子空间$\ne \{0\}$。这是矛盾，所以$S$稠密。

$H$可分，所以存在$s_1, s_2, \dots$⊂$S$，在$H$中稠密。每个$s_n$都位于某个有限维不变子空间$F_n$中。令$E_0 = \{0\}$，$E_n = F_1 + \dots + F_n$。$E_{n-1}$在$E_n$中的正交补是有限维不变子空间，所以它是不可约子空间的正交和（@sec:pewe-orthogonality）。对$n = 1, 2, \dots$所得的所有这些子空间两两正交，且它们的有限和包含每个$s_n$。

2\. 设$H_1, H_2, \dots$是这些子空间，$T \colon V \to H$是$G$-映射。它与到$H_j$的正交投影的复合仍是$G$-映射。由舒尔引理，当$H_j \not\cong V$时它为$0$；当$H_j \cong V$时，它为固定等距$S_j \colon V \to H_j$的倍数$c_jS_j$。因此$\lVert Tv \rVert^2 = \sum_j |c_j|^2\lVert v \rVert^2$。若这样的$j$只有有限多个，则数$c_j$可任意，维数就是它们的个数。若有无穷多个，则$S_j$线性无关，维数无穷。
:::

我们称这个数为$V$在$H$中的重数。

::: example ex:pewe-regular (正则表示)
固定 $V \in \widehat G$ 和 $v \in V$。函数 $\varphi_{v,w}$ 满足 $R_a\varphi_{v,w} = \varphi_{v,aw}$。因此，映射 $w \mapsto \varphi_{v,w}$ 是从 $V$ 到 $L^2(G)$ 的 $G$-映射。对于 $V$ 的一组标准正交基 $e_1, \dots, e_d$，$v = e_1, \dots, e_d$ 对应的像是 @fig:pewe-blocks 中 $V$ 块的行。这些像是正交的，且每一个都与 $V$ 同构。因此，$V$ 在正则表示中具有重数 $d_V$。
:::

对于非紧致群，该定理不成立。群$\mathbb{R}$通过$(R_ah)(x) = h(x + a)$作用于$L^2(\mathbb{R})$。有限维不变子空间$\ne \{0\}$会包含一个$R_a$的公共特征向量$h$，因为这些算子可交换。酉算子的特征值的绝对值等于$1$，因此$|h|$几乎处处为常数。但除$0$以外的常数不在$L^2(\mathbb{R})$中。

::: check chk:pewe-unitary
1. 在$L^2(G)$中，平凡表示出现的频率是多少？它出现在哪里？
2. 设$U(1)$通过旋转作用在$L^2(\mathbb{R}^2)$上。刻画所有满足$f(R_t^{-1}x) = e^{imt}f(x)$的$f$所构成的空间，其中$R_t$是转角为$t$的旋转。
3. 在证明@lem:pewe-subspace时，何处用到了$G$是紧群这一条件？
:::
