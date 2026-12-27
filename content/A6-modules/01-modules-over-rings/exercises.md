---
title: 练习
---

::: exercise exr:lmod-z6-z4 {level=1}
设$M = \mathbb{Z}/6 \oplus \mathbb{Z}/4$为一个$\mathbb{Z}$-模。

1. 求使$nM = 0$成立的最小$n > 0$，并由此推出$M$是$\mathbb{Z}/n$上的模。
2. 求子模 $2M$ 及其元素个数。
3. 找出具有 $m$ 的元素 $2m = 0$。一共有多少个？
:::

::: exercise exr:lmod-nilpotent {level=1}
设$A = \begin{pmatrix} 1 & -1 \\ 1 & -1 \end{pmatrix}$在$\mathbb{Q}$上作用，并设$V_A$是@sec:lmod-concrete中的$\mathbb{Q}[x]$-模。

1. 证明$A^2 = 0$，因此$x^2$零化$V_A$。
2. 求$V_A$的所有子模。
3. 求可逆的$P$，使$PAP^{-1} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$成立，从而得到$V_A$与$V_N$之间的同构。
:::

::: exercise exr:lmod-left-ideals {level=1}
设$W$是行空间$k^2$的一个子空间，设$L_W$是$M_2(k)$中两行均属于$W$的矩阵集合。

1. 证明$L_W$是$M_2(k)$的一个左理想，维度为$2\dim W$。
2. 证明$M_2(k)$的每个$2$维左理想都有形式$L_W$，其中$W$是一条直线。（提示：该理想中的非零矩阵$A$有一行$w \neq 0$，不妨设为第$i$行，而$E_{1i}A$和$E_{2i}A$可以把它变到任意一行。）
3. $M_2(\mathbb{F}_2)$有多少个$2$维左理想？
:::

::: exercise exr:lmod-matrices-bimodule {level=1}
证明系数在$k$中的$m \times n$矩阵构成$(M_m(k), M_n(k))$-双模。最后一列为$0$的$m \times n$矩阵的集合是子双模吗？
:::

::: exercise exr:lmod-transpose-op {level=2}
设$R$为一个环，$n \geq 1$。

1. 证明转置是环的同构 $M_n(R)^{\mathrm{op}} \to M_n(R^{\mathrm{op}})$。
2. 推导出 $M_n(k) \cong M_n(k)^{\mathrm{op}}$ 对于一个域 $k$ 成立。
3. 使用转置将行$k^n$、一个右$M_n(k)$-模，转化为一个左$M_n(k)$-模，并证明它与列同构。
:::

::: exercise exr:lmod-end-zn {level=2}
设 $n \geq 2$。

1. 证明作为环有$\operatorname{End}_\mathbb{Z}(\mathbb{Z}/n) \cong \mathbb{Z}/n$。
2. 证明$\mathbb{Z}/n$中的幂等元对应于因式分解$n = ab$，其中$\gcd(a, b) = 1$，并且当$n$有$r$个不同的素因子时，得到$2^r$个幂等元。
3. 列出$\mathbb{Z}/60$的幂等元，并说明每个幂等元所对应的$\mathbb{Z}/60$的分解。
:::

::: exercise exr:lmod-c2-modules {level=2}
设 $C_2 = \{1, g\}$。一个$\mathbb{Q}[C_2]$-模的维数为$2$，它是$\mathbb{Q}^2$，并有一个对应于$g$的矩阵$T$，满足$T^2 = I$。

1. 证明$T$可对角化，其特征值在$\{1, -1\}$中。（提示：$v = \frac12(v + Tv) + \frac12(v - Tv)$。）
2. 由此推出：恰好有三个这样的模，只差同构，并给出它们。
3. 在$\mathbb{F}_2$上，证明$T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$定义了一个$\mathbb{F}_2[C_2]$-模，且它不是两条直线的直和。第1部分中的哪一步失效了？
:::

::: exercise exr:lmod-quaternion-op {level=2}
证明$q \mapsto \bar q$是环同构$\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$。由此推出：每个右$\mathbb{H}$-模都是左$\mathbb{H}$-模，且$q \cdot m = m\bar q$；写出$i$在右模$\mathbb{H}$上的左作用。
:::

::: exercise exr:lmod-ibn-op {level=2}
证明$R$具有不变基数当且仅当$R^{\mathrm{op}}$具有不变基数。（提示：对@prop:lmod-iso-matrices的矩阵取转置。）因此，该条件可以用右模来表述。
:::

::: exercise exr:lmod-rotation-c3 {level=2}
设$C_3 = \langle g \rangle$通过旋转$T$按$2\pi/3$作用于$\mathbb{R}^2$，如@fig:lmod-group-action所示。

1. 证明$\mathbb{R}[C_3]$-模$\mathbb{R}^2$的子模仅有$0$和$\mathbb{R}^2$。
2. 在$\mathbb{C}$上，求出$\mathbb{C}^2$的子模，其中矩阵仍为$T$。
3. 求 $\operatorname{End}_{\mathbb{R}[C_3]}(\mathbb{R}^2)$，并证明它是一个与 $\mathbb{C}$同构的域。
:::

::: exercise exr:lmod-compute-pairs {level=2 compute=true}
$k[x, y]$-模结构在$k^2$上，是指一对$2 \times 2$矩阵$(A_1, A_2)$，满足$A_1A_2 = A_2A_1$；两个这样的对$(A_1, A_2)$和$(B_1, B_2)$给出同构的模，当且仅当$(B_1, B_2) = (PA_1P^{-1}, PA_2P^{-1})$对某个可逆的$P$成立。在$\mathbb{F}_2$上，编写程序列出两两交换的矩阵对，并将它们分类。共有多少对？共有多少类？利用交换子代数的维数手工检验矩阵对的数量。
:::

::: exercise exr:lmod-lean-units {level=2 lean=true}
在 Mathlib 中，矩阵单位 $E_{ij}$在位置 $a$ 处为 1 时记作 `Matrix.single i j a`。证明 $E_{12}$与$E_{21}$在 $M_2(\mathbb{Z})$中不交换。下标遍历 `Fin 2`，因此$E_{12}$是`Matrix.single 0 1 1`。

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  sorry
```

两个乘积等于多少？
:::

::: exercise exr:lmod-end-right {level=3}
证明右模中@thm:lmod-end-of-r的孪生定理：右模$R_R$的自同态环与$R$同构，同构由 $a \mapsto \lambda_a$在一一对应下给出，其中 $\lambda_a(r) = ar$。为什么这里没有反环？由此推出：若$R$是交换环，则两个定理都说明$\operatorname{End}_R(R) \cong R$。
:::

::: exercise exr:lmod-t2-summands {level=3}
设$R = T_2(k)$为$2 \times 2$上三角矩阵的集合。

1. 求$R$的所有幂等元。（提示：幂等元的对角线是$(0, 0)$、$(1, 0)$、$(0, 1)$或$(1, 1)$。）
2. 证明${}_R R = Re_{11} \oplus Re_{22}$，并将$Re_{11}$和$Re_{22}$描述为列上的模。
3. 使用@thm:lmod-end-of-r和@thm:lmod-summands-idempotents求出所有满足$N$和$K$非零的分解${}_R R = N \oplus K$。$N$和$K$是否总是同构于$Re_{11}$和$Re_{22}$？
:::

::: exercise exr:lmod-double-commutant {level=3}
设$J = J_3(0)$为$k$上大小为$3$的幂零若尔当块。

1. 证明$\{J\}'$是多项式$a + bJ + cJ^2$的集合，维数为$3$。
2. 证明双交换子$\{J\}''$等于$\{J\}'$。
3. 手工运算法@alg:lmod-commutant，处理第1部分中的$9$个未知数，或使用软件包，并检验维数为$3$。
:::

::: exercise exr:lmod-weyl-charp {level=3}
设$k$是特征为$p > 0$的域，设$A_1$是自由代数$k\langle X, \partial \rangle$（由@ex:lmod-path-algebras生成）对由$\partial X - X\partial - 1$生成的双边理想取商，使得@eq:lmod-weyl在$A_1$中成立。（在特征为$p$的域上，这个环比方阵@def:lmod-weyl-algebra的算子环更大，因为在$k[x]$上$\partial^p$的作用为$0$。）

1. 证明$x$的乘法和$d/dx$作用于商模$k[x]/(x^p)$，且满足@eq:lmod-weyl。因此$A_1$有一个维数为$p$的模，这与特征为$0$的情形不同。
2. 证明$A_1$的每个在$k$上有限维$n$的模都满足$p \mid n$。（提示：用@prop:lmod-weyl-no-finite的迹论证。）
3. 证明$X^p$和$\partial^p$在$A_1$中与$X$和$\partial$可交换，因此它们属于$A_1$的中心。
:::

::: exercise exr:lmod-kronecker {level=4 source=gabriel1972}
维度向量为$(1, 1)$的克罗内克箭图的一个表示是一对标量$(a, b)$，即两个映射$k \to k$。

1. 证明$(a, b)$与$(a', b')$是同构，当且仅当$(a', b') = c(a, b)$对某个$c \neq 0$成立。
2. 证明$(0, 0)$可分解，而其他每一对都不可分解。由此推出：维度为$(1, 1)$的不可分解表示对应于$k$上射影直线上的点。
3. 由此得出：在无限域上，克罗内克箭图有无穷多个不可分解表示，这与$A_2$不同。这符合 Gabriel 定理，因为克罗内克箭图的图不是 Dynkin 图。
:::

::: exercise exr:lmod-hamilton {level=4 source=hamilton1844}
哈密顿以$i^2 = j^2 = k^2 = ijk = -1$定义四元数。将$\mathbb{H}$视为其自身的左模。

1. 证明其仅有的子模是 $0$ 和 $\mathbb{H}$。
2. 使用@thm:lmod-end-of-r和@exr:lmod-quaternion-op证明$\operatorname{End}_\mathbb{H}(\mathbb{H}) \cong \mathbb{H}$。
3. $\mathbb{C} = \mathbb{R} + \mathbb{R}i$ 作用于右侧，$\mathbb{H}$ 以 $\mathbb{C}$ 为基，具有基 $1$、$j$。写出 $2 \times 2$ 复矩阵，表示左乘以 $i$、$j$ 和 $k$，用它们验证 $ijk = -1$。
4. 证明：$\mathbb{R}^4 = \mathbb{H}$在左乘作用下是$\mathbb{H}$上的模，但$\mathbb{R}^3$对任何作用都不是$\mathbb{H}$上的模。（提示：除环上的模是其上的向量空间。）
:::
