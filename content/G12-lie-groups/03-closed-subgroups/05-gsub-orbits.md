---
title: 轨道
---

G4 给出了一个证明的概要：具有传递作用的流形是群的商（@thm:lgp-homogeneous）。借助@thm:gsub-quotient，我们可以处理每个光滑作用的每条轨道，从而补全该证明。

::: proposition prop:gsub-orbit (轨道是商) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
让李群$G$光滑地作用在流形$M$上。设$x \in M$的轨道为$Gx$，稳定子为$G_x$，并设
$$ j \colon G/G_x \to M , \qquad j(gG_x) = gx . $$ {#eq:gsub-orbit-map}

1. $j$是单射浸入，其像为$Gx$。它满足$j(g \cdot p) = g \cdot j(p)$。$G/G_x$的维数等于向量空间$\{ V_X(x) : X \in \mathfrak{g} \}$的维数。
2. 设$G$的拓扑具有可数基。若$Gx$是局部闭集，这意味着它是某个$M$的开集中的闭子集，则$j$是嵌入映射。因此$Gx$是嵌入子流形。
3. 设$G$的拓扑具有可数基。若$G$作用是传递的，则$j$是微分同胚$G/G_x \to M$。
:::

::: proof
1．$G_x$是闭的，因此$G/G_x$是流形。映射$j$是良定义且单射的，而$j \circ \pi$是光滑映射$\theta(g) = gx$。所以$j$是光滑的。设$dj_p(v) = 0$在点$p = eG_x$处，并设$v = d\pi_e(X)$。则$0 = d\theta_e(X) = V_X(x)$，因此由@cor:gsub-centralizer，$X$属于$G_x$的李代数。由@thm:gsub-quotient，$v = 0$。所以$dj$在$eG_x$处是单射，其像是所有$V_X(x)$的集合。方程$j(g \cdot p) = g \cdot j(p)$由$j$的定义显然成立。由于$g$在两侧以微分同胚作用，故$dj$处处单射。

2\. 我们证明$\theta \colon G \to Gx$是$Gx$在子空间拓扑下的开映射。于是$j$到其像上是开映射，因此它是嵌入。流形的局部闭子集是局部紧豪斯多夫空间，所以$Gx$是贝尔空间（@thm:cplt-baire-lch）。设$U$是$e$的邻域。选取$e$的紧邻域$A$，满足$A^{-1}A \subseteq U$。由于$G$具有可数基，可数个集合$g_iA$覆盖$G$。因此$Gx$是紧集$g_iAx$的并集，这些紧集在$Gx$中是闭集。由贝尔性质，其中一个在$Gx$中有内点，因而$Ax$也有内点，比如$ax$，其中$a \in A$。于是$x$是$a^{-1}Ax \subseteq Ux$的内点。我们已证明，对每个$U$，$Ux$是$x$在$Gx$中的邻域。若$U' \subseteq G$是开集且$g \in U'$，则$g^{-1}U'x$是$x$的邻域，因此$U'x$是$gx$的邻域。故$U'x$在$Gx$中是开集。

3\. 现在$Gx = M$在$M$中是闭的。由第2部分，$M$是$M$的嵌入子流形，其维数与$G/G_x$相同。在切片坐标卡中可见，这个维数是$\dim M$。所以$j$是相同维数流形之间的双射浸入，因而也是微分同胚。
:::

一条不是局部闭的轨道仍是浸入子流形。群$\mathbb{R}$通过$t \cdot (u, v) = (u + t, v + \sqrt 2 \, t)$作用在$T^2$上，且其所有轨道都是稠密的。若$G$是紧的，则每条轨道都是紧的，因此每条轨道都是嵌入的。若$G$的拓扑没有可数基，则第3部分可能失效。离散群$\mathbb{R}$通过平移在$\mathbb{R}$上传递作用。

::: example ex:gsub-sl2-orbits ($SL(2, \mathbb{R})$的伴随轨道)
写出$\mathfrak{sl}(2, \mathbb{R})$的一个元素为$X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix}$。则$-\det X = x^2 + y^2 - z^2$，且$gXg^{-1}$具有相同的行列式。所以每个轨道位于一个水平集$x^2 + y^2 - z^2 = c$中。对$X \ne 0$，与$X$可交换的$\mathfrak{sl}(2, \mathbb{R})$中的矩阵是$X$的倍数，所以除$\{0\}$外，每个轨道的维数为$3 - 1 = 2$。不含$0$的水平集由@thm:sie-regular-level-set是一个曲面。$X$的轨道映射是从维数为$2$的流形到它的单射浸入，所以轨道是这个曲面的开子集。群是连通的，所以每个轨道是连通的。不同轨道互不相交，所以轨道正是不含$0$的水平集的连通分支，以及$\{0\}$。对$c > 0$，轨道是单叶双曲面。对$c < 0$，两个叶各是一条轨道。对$c = 0$，锥面分为$\{0\}$和两个半锥（@fig:gsub-orbits）。半锥是局部闭的但不是闭的。
:::

::: figure fig:gsub-orbits {fig=g12-gsub-orbits width=1.0}
$SL(2, \mathbb{R})$的伴随轨道，使用@ex:gsub-sl2-orbits的坐标$(x, y, z)$。(a) 锥面$c = 0$由点$0$和两个半锥组成。(b) 当$c > 0$时，单叶双曲面是一条轨道。(c) 当$c < 0$时，两个叶是两条轨道。
:::

## 标架、子空间与旗

设$F$为$\mathbb{R}$或$\mathbb{C}$，且设$K(n)$为$O(n)$或$U(n)$。

**标架。** **Stiefel 流形**$V_k(F^n)$是$F^n$中的$k$元正交向量组全体，其中$0 \le k \le n$。我们把它看作满足$A^*A = I$的$n \times k$矩阵$A$的集合。群$K(n)$通过$gA$作用在其上，并且作用是传递的，因为我们可以把一个$k$元组补成正交基。$(e_1, \dots, e_k)$的稳定子由满足$B \in K(n - k)$的矩阵$\operatorname{diag}(I, B)$组成。由@prop:gsub-orbit，Stiefel 流形嵌入矩阵空间，并且
$$ V_k(\mathbb{R}^n) \cong O(n)/O(n - k) , \qquad V_k(\mathbb{C}^n) \cong U(n)/U(n - k) . $$ {#eq:gsub-stiefel}
维度是 $k(2n - k - 1)/2$ 和 $k(2n - k)$。对于 $k = 1$ 这是一个球面。对于 $k < n$，群 $SO(n)$ 和 $SU(n)$ 也是传递的，因为我们可以改变基中最后一个向量的符号或相位。所以 $S^{n-1} \cong SO(n)/SO(n - 1)$ 对于 $n \ge 2$，以及 $S^{2n-1} \cong SU(n)/SU(n - 1)$ 对于 $n \ge 2$。同样地，$S^{4n-1} \cong Sp(n)/Sp(n - 1)$ 对于 $n \ge 1$。

**子空间。** 格拉斯曼流形$\mathrm{Gr}(k, n)$是$F^n$中所有$k$维平面的集合。$e_1, \dots, e_k$张成的平面在$K(n)$中的稳定子是$K(k) \times K(n - k)$。在$\mathbb{R}$上维数为$k(n - k)$，如 G4 所示；在$\mathbb{C}$上为$2k(n - k)$。所以实格拉斯曼流形$\mathrm{Gr}(2, 4)$的维数为$4$。

**旗。** $F^n$中的一个完全旗是子空间链$E_1 \subset E_2 \subset \dots \subset E_{n-1}$，且$\dim E_i = i$。**旗流形**是所有完全旗的集合。每个旗有正交基$v_1, \dots, v_n$，其中$E_i$由$v_1, \dots, v_i$张成，且$v_i$只差一个绝对值因子$1$是唯一的。所以$K(n)$作用是传递的，旗流形具有$K(n)$对其稳定子的商的光滑结构。复格拉斯曼流形也以同样的方式具有其结构。在$U(n)$中，标准旗的稳定子是$T^n$，即对角矩阵群。在$O(n)$中，它是有限群$\{\pm 1\}^n$。维数分别是$n^2 - n = n(n - 1)$和$n(n - 1)/2$。

::: example ex:gsub-flags (维数是 6，两例)
$\mathbb{C}^3$中的旗构成一个维数为$9 - 3 = 6$的流形。$\mathbb{R}^4$中的旗构成一个维数为$6 - 0 = 6$的流形。在$\mathbb{R}^3$中，维数为$3$。在射影平面中，这样的旗是直线$\ell$上的点$p$（@fig:gsub-flag）。两个数确定$p$，再一个数确定$\ell$的方向。
:::

::: figure fig:gsub-flag {fig=g12-gsub-flag width=0.95}
$\mathbb{R}^3$中的一个完整旗。（a）平面$E_2$中的一条直线$E_1$。（b）与平面$z = 1$相交，得到射影平面中一条直线$\ell$上的一个点$p$。
:::

::: proposition prop:gsub-flag (两组，一个旗流形) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
设$B$是$GL(n, \mathbb{C})$中可逆上三角矩阵组成的群。映射$U(n)/T^n \to GL(n, \mathbb{C})/B$、$gT^n \mapsto gB$是微分同胚。
:::

::: proof
$GL(n, \mathbb{C})$的标准旗的稳定子是$B$。它是一个闭集，所以$GL(n, \mathbb{C})/B$是一个流形，且$U(n)$在其上光滑作用。这个作用是传递的，因为$U(n)$在旗上是传递的。点$eB$的稳定子是$U(n) \cap B$。酉上三角矩阵的上三角逆是它的共轭转置，因此是下三角矩阵。所以它是对角矩阵，且$U(n) \cap B = T^n$。@prop:gsub-orbit的第3部分给出了该结论。
:::

第九章和第十一章再次涉及旗流形的这两个方面。对于一组维数为$n_1$、$n_1 + n_2, \dots$的子空间，且满足$n_1 + \dots + n_r = n$的情形，同样的论证可得$U(n)/(U(n_1) \times \dots \times U(n_r))$。这是$r = 2$的格拉斯曼流形。

::: check chk:gsub-orbits
1. 求$e_1$和直线$\mathbb{R}e_1$在$GL(2, \mathbb{R})$中的稳定子，以及两个轨道的维数。
2. $V_n(\mathbb{R}^n)$是什么？它有多少个组成部分？
3. 求$U(4)/(U(2) \times U(1) \times U(1))$的维数。
:::
