---
title: 例子
---

## 零理想与幂零理想

::: definition def:jrad-nil-ideal (零理想与幂零理想)
一个左理想$I$是$R$的**零理想**，当$I$中的每一个元素都是幂零元。它是一个**幂零理想**，当$I^m = 0$对某个$m \geq 1$成立，其中$I^m$是所有乘积$x_1 \cdots x_m$的和的集合，且所有$x_i \in I$均属于该集合。
:::

::: lean def:jrad-nil-ideal
:::

幂零左理想是零理想，因为$x^m \in I^m$。反过来不成立。在$R = k[x_1, x_2, \dots]/(x_1^2, x_2^3, x_3^4, \dots)$中，令$I$是由$x_i$生成的理想。$I$中的每个元素都是有限多个可交换的幂零元的多项式，常数项为$0$，因此是幂零元。但$x_n^n \neq 0$属于$I^n$，所以对每个$n$，都有$I^n \neq 0$。

::: proposition prop:jrad-nil-in-radical (零理想包含在根中)
每个左零理想$I$位于$R$中$J(R)$。
:::

::: proof
设 $x \in I$ 和 $r \in R$。则 $rx \in I$ 是幂零元，所以 $1 - rx$ 是单位，由 @prop:jrad-unit-criterion。由 @thm:jrad-characterizations，得 $x \in J(R)$。
:::

::: lean prop:jrad-nil-in-radical
:::

在交换环中，幂零元构成一个理想，因此它们位于$J(R)$。

## 整数与局部环

**整数。** $\mathbb{Z}$的极大理想是$p\mathbb{Z}$，且$\bigcap_p p\mathbb{Z} = 0$。因此$J(\mathbb{Z}) = 0$。但$\mathbb{Z}$不是半单环：每个理想$n\mathbb{Z} \neq 0$都包含更小的理想$2n\mathbb{Z}$，所以$\mathbb{Z}$没有单左理想。幂零根为$0$的环未必是半单环。

**环 $\mathbb{Z}/n$。** 设 $n \geq 2$，并设 $r$为整除 $n$的互异素数 $p$的乘积。$\mathbb{Z}/n$的极大理想是满足 $p \mid n$的 $p\mathbb{Z}/n$，所以
$$ J(\mathbb{Z}/n) = \bigcap_{p \mid n} p\mathbb{Z}/n = r\mathbb{Z}/n . $$
它们也正好是幂零元：$x$模$n$幂零，当且仅当$n$的每个素因子都整除$x$。所以$J(\mathbb{Z}/n) = 0$当且仅当$n$没有平方因子。当$n = 72$时，我们有$r = 6$、$J^2 = (36)$、$J^3 = 0$和$(\mathbb{Z}/72)/J \cong \mathbb{Z}/6$。

**局部环。** 设 $R$ 是局部环，$\mathfrak{m}$ 是非单位元的集合（@def:flen-local-ring）。由 @prop:flen-local-ideal 知，$\mathfrak{m}$ 是唯一的极大左理想，因此 $J(R) = \mathfrak{m}$，且 $R/J(R)$ 是除环。反之，设 $R/J(R)$ 是除环。则 $R \neq 0$。每个 $u \notin J(R)$ 的像都是单位，所以由 @prop:jrad-unit-criterion 知，$u$ 是单位。又 $J(R)$ 是真左理想，所以不含单位。因此非单位元恰好是 $J(R)$，且两个非单位元之和仍不是单位。所以 $R$ 是局部环。

所以$J(k[[x]]) = (x)$，因为幂级数是单位，当且仅当它的常数项不是$0$。同理，$J(\mathbb{Z}_{(p)}) = p\mathbb{Z}_{(p)}$和$J(\mathbb{Z}/p^k) = (p)$。在$k[[x]]$中，根不是幂零的：$x^m \neq 0$对每个$m$都成立。

## 三角矩阵

设$T_n(k)$是域$k$上$n \times n$的上三角矩阵环，$N_n$是严格上三角矩阵的集合。

::: proposition prop:jrad-triangular (三角环的根) {lean="none: the proof needs the ring of upper triangular matrices and a count of the entries of the powers of its strictly upper part, a long computation that is not in Lean yet"}
$J(T_n(k)) = N_n$。幂$N_n^i$由满足以下条件的矩阵$a$组成：当$l - j \geq i$时，$a_{jl} = 0$，即$N_n^n = 0$。所以$\dim_k N_n^i = (n - i)(n - i + 1)/2$。
:::

::: proof
保持对角线的映射$f : T_n(k) \to k^n$是满射环同态，核为$N_n$，所以$N_n$是双边理想。$a \in N_n^i$中元素与$b \in N_n$中元素的乘积$ab$的$(ab)_{jl} = \sum_m a_{jm} b_{ml}$项中，只有当$m - j \geq i$且$l - m \geq 1$时，该项才非零。所以除非$l - j \geq i + 1$，$ab$为零。反之，$E_{jl} = E_{j,j+1} E_{j+1,l}$，所以对$i$归纳可知，满足$l - j \geq i$的每个$E_{jl}$都在$N_n^i$中。满足$l - j \geq i$的元素有$(n - i) + (n - i - 1) + \dots + 1$个。特别地，$N_n^n = 0$，所以由@prop:jrad-nil-in-radical得$N_n \subseteq J(T_n(k))$。

$k^n$的极大理想是$n$个坐标映射的核，它们的交为$0$，所以$J(k^n) = 0$。由@prop:jrad-quotient得$f(J(T_n(k))) \subseteq J(k^n) = 0$，所以$J(T_n(k)) \subseteq \ker f = N_n$。
:::

对$T_4(k)$，根$J$的维数为$6$，$J^2$的维数为$3$，$J^3 = k E_{14}$，$J^4 = 0$（@fig:jrad-triangular）。商$T_4(k)/J$、$J/J^2$、$J^2/J^3$和$J^3$的维数分别为$4$、$3$、$2$和$1$。

::: figure fig:jrad-triangular {fig=a6-jrad-triangular width=0.95}
$T_4(k)$的根$J$的各次幂。强调色的点是可能非零的元素：$6$个在$J$中，$3$个在$J^2$中，$1$个在$J^3$中。每乘一次根，就失去一条最靠近主对角线的对角线，且$J^4 = 0$。
:::

## 循环群的群代数

设$k$是特征为$p$的域，设$C_n = \langle g \rangle$。由@def:lmod-group-algebra得$k[C_n] \cong k[t]/(t^n - 1)$，其中$t = g$。记$n = p^a m$，其中$p \nmid m$，并设$q = p^a$。由于在特征$p$下$(u - 1)^p = u^p - 1$，所以$t^n - 1 = (t^m - 1)^q$。

::: proposition prop:jrad-group-algebra (循环群代数的根) {lean="none: the proof needs the group algebra of a cyclic group as a quotient of a polynomial ring and a factorization in characteristic p, a long argument that is not in Lean yet"}
设$\operatorname{char} k = p$和$n = qm$如上，并设$h = t^m - 1$。则$J(k[C_n]) = (h)$，幂$J^i$为$(h^i)$，且对$0 \leq i < q$，$J^i/J^{i+1}$的维数为$m$。所以$J^q = 0$，且$J^{q-1} \neq 0$。特别地，$J(\mathbb{F}_p[C_p]) = (g - 1)$。
:::

::: proof
设 $A = k[t]/(h^q)$，$I = (h)$。则 $I^i = (h^i)$，且 $I^q = 0$，所以由 @prop:jrad-nil-in-radical 得 $I \subseteq J(A)$。商是 $A/I \cong k[t]/(h)$。导数 $h' = mt^{m-1}$ 不恒为 $0$，因为在 $k$ 中 $m \neq 0$，且 $\gcd(h, h') = 1$。所以 $h$ 没有重因子，由 @thm:rcrt-crt 知 $k[t]/(h)$ 是域的乘积。其根为 $0$，与上面的 $k^n$ 相同。由 @prop:jrad-quotient，$J(A)$ 在 $A/I$ 中的像是 $0$，所以 $J(A) = I$。最后，$(h^i)/(h^q)$ 的维数为 $qm - im$，所以每层 $J^i/J^{i+1}$ 的维数都是 $m$。
:::

对$\mathbb{F}_3[C_3]$，根$J$以$g - 1$和$(g - 1)^2$为基，$J^2$由群元素之和$(g - 1)^2 = 1 + g + g^2$张成。每层维数都是$1$（@fig:jrad-group-algebra）。对$\mathbb{F}_2[C_6]$，有$q = 2$和$m = 3$：根是$(g^3 - 1)$，分两层，每层维数为$3$。

::: figure fig:jrad-group-algebra {fig=a6-jrad-group-algebra width=0.8}
$\mathbb{F}_3[C_3]$的根列，其中$J = (g - 1)$。该代数的维数为$3$，根$J$的维数为$2$，即$J^2$，由$1 + g + g^2$张成，维数为$1$。每下降一步就减少一维，直到$J^3 = 0$。
:::

::: check chk:jrad-examples
1. 求$J(\mathbb{Z}/45)$，并求使$J^m = 0$成立的最小$m$。
2. 求$T_3(k)$的$J$和$J^2$的维数。
3. 求$J(\mathbb{F}_5[C_{10}])$及其各层的维数。
:::
