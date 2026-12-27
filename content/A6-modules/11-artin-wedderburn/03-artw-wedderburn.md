---
title: 韦德伯恩定理
---

## 简单阿廷环是矩阵环

矩阵环 $M_n(D)$ 是单环，且是左阿廷环。韦德伯恩在 1908 年证明，对于有限维代数没有别的例子 [@wedderburn1908]；阿廷在 1927 年将其推广到左理想满足两个链条件的环 [@artin1927]。霍普金斯后来证明，只需下降链条件就足够 [@hopkins1939]，第 12 章会说明。下面的证明只用到这个条件。

::: theorem thm:artw-wedderburn (韦德伯恩定理)
设 $R$ 是左阿廷单环。则对某个除环 $D$ 和某个整数 $n \geq 1$，有 $R \cong M_n(D)$。整数 $n$ 是唯一的，且 $D$ 在同构意义下是唯一的。
:::

::: lean thm:artw-wedderburn
:::

证明分四步（@fig:artw-wedderburn-plan）。环 $R$ 有最小左理想 $L$。于是 ${}_R R$ 是 $L$ 的若干个副本的直和。${}_R R$ 的自同态构成环 $R^{\mathrm{op}}$，而 $L^n$ 的自同态是矩阵。

::: figure fig:artw-wedderburn-plan {fig=a6-artw-wedderburn-plan width=1.0}
@thm:artw-wedderburn的证明分为四步，结合$E = \operatorname{End}_R(L)$。阿廷条件给出$L$，由@lem:artw-minimal-semisimple得$R \cong L^n$，由@thm:lmod-end-of-r得$\operatorname{End}_R({}_R R) \cong R^{\mathrm{op}}$，由@thm:ssm-end-isotypic得矩阵。
:::

::: proof
步骤1. 因为$R \neq 0$是左阿廷环，非零左理想集合有一个最小元$L$（@def:flen-artinian-module）。它是一个极小左理想。

步骤2. 由@lem:artw-minimal-semisimple，得${}_R R \cong L^n$，其中存在$n \geq 1$。

步骤3. 由@thm:lmod-end-of-r，得$R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R)$。

第4步。令$E = \operatorname{End}_R(L)$，由舒尔引理知其为除环（@thm:ssm-schur）。由@thm:ssm-end-isotypic中的单类型情形得$\operatorname{End}_R(L^n) \cong M_n(E)$。综上，
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong \operatorname{End}_R(L^n) \cong M_n(E) . $$
两边同时取反环。转置$A \mapsto A^{\mathsf{T}}$是同构$M_n(E)^{\mathrm{op}} \cong M_n(E^{\mathrm{op}})$，因为在$E$中计算的$(AB)^{\mathsf{T}}$等于在$E^{\mathrm{op}}$中计算的$B^{\mathsf{T}} A^{\mathsf{T}}$。所以$R \cong M_n(D)$，其中$D = E^{\mathrm{op}}$是除环。

唯一性。设$R \cong M_n(D) \cong M_m(D')$。由@thm:artw-matrix-simple，$R$在同构意义下只有一个单模$S$，且$S \cong D^n$。它的自同态环是$D^{\mathrm{op}}$，也是$D'^{\mathrm{op}}$，所以$D \cong D'$。各列给出${}_R R \cong S^n$和${}_R R \cong S^m$。由Jordan-Hölder定理（@thm:flen-jordan-holder），${}_R R$的长度唯一，所以$n = m$。
:::

对$R = M_2(\mathbb{Q})$，这个证明正好给出我们已知的结论。第一列$L = C_1$是极小左理想，${}_R R = C_1 \oplus C_2 \cong L^2$，且$E = \operatorname{End}_R(L) \cong \mathbb{Q}$。所以$R \cong M_2(\mathbb{Q})$，其中$n = 2$。

第九章在@def:flen-left-artinian之后指出，左链条件与右链条件可能不同（@prop:flen-left-not-right）。对单环而言二者一致：单左阿廷环也是右阿廷环，因为$M_n(D)$是右阿廷环。非阿廷的单环，例如外尔代数，不是除环上的矩阵环（@prop:artw-weyl-simple）。

::: pitfall pit:artw-artinian-needed
阿廷条件不能去掉，单性也不能去掉。外尔代数是单环，但不是阿廷环。环$\mathbb{Z}/4$是阿廷环，但不是单环，它不是$M_n(D)$的形式。它是交换环；交换的$M_n(D)$是域；而$\mathbb{Z}/4$含有非零幂零元$2$。此外，$2\mathbb{Z}/4$是非零幂零理想（@sec:artw-nilpotent）。注意，该定理用的是左阿廷条件，而不是双边理想的条件：单环只有两个双边理想，所以这个条件对每个单环都成立。
:::

## 其他环上的四元数

韦德伯恩定理也通过计数来区分矩阵环与除环。设$R$为一个含于其中心的域$k$的单环，且满足$\dim_k R = 4$。其左理想是子空间，因此$R$是左阿廷环，且$R \cong M_n(D)$由@thm:artw-wedderburn得出。该同构是$k$-线性的，因为$k$位于中心，映射到$Z(D)$的标量矩阵。所以$4 = n^2 \dim_k D$，且$R$是一个除环（$n = 1$），或$R \cong M_2(k)$。非零零因子排除了第一种情况。

设$\mathbb{H}_{\mathbb{Z}} = \{ a + bi + cj + dk : a, b, c, d \in \mathbb{Z} \}$，是$\mathbb{H}$的一个子环，且设$\mathbb{H}_m = \mathbb{H}_{\mathbb{Z}} / m \mathbb{H}_{\mathbb{Z}}$。对于奇素数$p$，环$\mathbb{H}_p$是单环。设$J \neq 0$为一个理想，且$x = a + bi + cj + dk \in J$$x \neq 0$。由$i$进行共轭作用，保持$1$和$i$不变，而改变$j$和$k$的符号。因此$x + ixi^{-1} = 2(a + bi)$属于$J$，由$j$进行共轭作用则得到$4a, 4bi \in J$。同样地，$4cj, 4dk \in J$也成立。其中一个系数非零，且$4$$i$$j$$k$均为单位，所以$J$包含一个单位。

对于$p = 3$，环$\mathbb{H}_3$是$\mathbb{F}_3$上的单环，维数为$4$，且$\mathbb{F}_3$位于它的中心。它有零因子：
$$ (1 + i + j)(1 - i - j) = 1 - (i + j)^2 = 1 - (i^2 + ij + ji + j^2) = 1 + 2 = 3 = 0 . $$
所以 $\mathbb{H}_3 \cong M_2(\mathbb{F}_3)$。对每个奇素数 $p$也成立，因为有限除环是交换的（@exr:rng-wedderburn）且 $ij \neq ji$在 $\mathbb{H}_p$中。在 $\mathbb{Q}$上，有理四元数构成一个除环，因为 $(a + bi + cj + dk)(a - bi - cj - dk) = a^2 + b^2 + c^2 + d^2$。

## 里夫尔的证明

里夫尔在1965年给出了一页纸的证明，不用半单模 [@rieffel1965]。设$L$是环$R$的非零左理想，并设$E = \operatorname{End}_R(L)$。由$f \cdot x = f(x)$，$L$是左$E$-模。每个$r \in R$给出映射$\lambda(r) : L \to L$，$x \mapsto rx$。它与每个$f \in E$可交换，所以$\lambda(r) \in \operatorname{End}_E(L)$，并且$\lambda : R \to \operatorname{End}_E(L)$是环同态。

::: proposition prop:artw-rieffel (里夫尔定理) {lean="none: Rieffel's proof needs a chain of steps with a two-sided ideal, a long argument that is not in Lean yet"}
设$R$为一个单环，$L$为一个非零左理想，且$E = \operatorname{End}_R(L)$。则$\lambda : R \to \operatorname{End}_E(L)$是环的同构。
:::

::: proof
$\lambda$的核是一个双边理想。它不包含$1$，因为$\lambda(1)$是$L \neq 0$的单位元。所以核是$0$，且$\lambda$是单射的。

对$x \in L$，右乘$\rho_x : L \to L$（$y \mapsto yx$）是左$R$-模映射，所以$\rho_x \in E$。设$\varphi \in \operatorname{End}_E(L)$和$l \in L$。由于$\varphi$与$\rho_x$可交换，对所有$x \in L$有$\varphi(lx) = \varphi(l)x$，即
$$ \varphi \circ \lambda(l) = \lambda(\varphi(l)) . $$ {#eq:artw-rieffel}
所以$\lambda(L)$是$\operatorname{End}_E(L)$的左理想。现在，$LR$是$R$的非零双边理想，所以$LR = R$，且$1 = \sum_i l_i r_i$，其中$l_i \in L$，$r_i \in R$。由@eq:artw-rieffel，
$$ \varphi = \varphi \circ \lambda(1) = \sum_i \varphi \circ \lambda(l_i) \circ \lambda(r_i) = \lambda\Bigl( \sum_i \varphi(l_i) r_i \Bigr) . $$
所以$\lambda$是满射的。
:::

里夫尔定理给出@thm:artw-wedderburn的第二个证明。取$L$为极小左理想。则由舒尔引理，$E$是除环，$L$是$E$上的向量空间。假设$x_1, x_2, \dots$在$E$上线性无关。令$I_m$为满足$r x_1 = \dots = r x_m = 0$的$r \in R$的集合。这些左理想是降链。把$x_1, \dots, x_{m+1}$扩充为$L$的一组基。使$x_1, \dots, x_m$为零且保持其他基向量不变的$E$-线性映射不使$x_{m+1}$为零。由里夫尔定理，它等于某个$r$的$\lambda(r)$，所以$r \in I_m$且$r \notin I_{m+1}$。这与阿廷条件矛盾。所以$L \cong E^n$对某个$n$成立，由@thm:lmod-end-free
$$ R \cong \operatorname{End}_E(E^n) \cong M_n(E^{\mathrm{op}}) . $$

::: check chk:artw-wedderburn
1. 对于$R = M_3(\mathbb{H})$，$n$和$D$在@thm:artw-wedderburn中是什么？
2. 设$R$是单且左阿廷环，其中心包含一个维数为$6$的简单模，该模定义在域$k$上。若$\dim_k R = 36$，求$n$和$\dim_k D$，其中$R \cong M_n(D)$。
3. 在里夫尔定理中取$R = M_2(\mathbb{Q})$和$L = R$，$E$是什么？
:::
