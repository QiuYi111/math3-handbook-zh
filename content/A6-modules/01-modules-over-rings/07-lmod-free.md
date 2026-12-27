---
title: 自由模与不变基数的存在性
---

A4定义了自由模，并证明了在交换环上，自由模的所有基都含有同样多的元素（@thm:modh-rank）。基的定义对任何环都适用。但该定理不然：本节会找到一个环$R$，使得$R \cong R^2$。

## 基与矩阵

左$R$-模$M$的一组基是一族$(b_j)$，使得每个$m \in M$都能写成$\sum r_jb_j$，其中$(r_j)$是$R$中元素组成的唯一一族，且只有有限多个非零项。自由模是带有一组基的模；$R^n$带有标准基$e_1, \dots, e_n$，因此是自由模。正如 A4 中那样，从自由模出发的同态可以把基中的元素送到任意位置（@thm:modh-free-universal）；该证明没有用到交换性。

我们把$R^n$的元素写成行，并让矩阵在右边作用，如@thm:lmod-end-free的证明那样。于是同态$R^m \to R^n$形如$u \mapsto uA$，其中$m \times n$矩阵$A$的系数在$R$中，它的第$i$行是$e_i$的像；先作用$u \mapsto uA$再作用$w \mapsto wB$的复合形如$u \mapsto uAB$。

::: proposition prop:lmod-iso-matrices (自由模的同构)
$R^m \cong R^n$作为左$R$-模同构，当且仅当存在$R$上的$m \times n$矩阵$A$和$n \times m$矩阵$B$，满足$AB = I_m$和$BA = I_n$。
:::

::: proof
同构 $u \mapsto uA$ 有逆同态 $w \mapsto wB$，且两个复合运算都是恒等映射，因此 $AB = I_m$ 和 $BA = I_n$。反之，这样的矩阵给出两个互为逆的同态。
:::

::: lean prop:lmod-iso-matrices
:::

::: definition def:lmod-ibn (不变基数)
如果左$R$-模同构$R^m \cong R^n$仅在$m = n$时成立，就称环$R$具有**不变基数**。
:::

::: lean def:lmod-ibn
:::

该命题表明，这是矩阵在$R$上的一个性质。取转置后，它也说明右模的相同条件是对$R^{\mathrm{op}}$的条件，而@exr:lmod-ibn-op要求你验证这两个条件一致。

## 具有不变基数的环

::: theorem thm:lmod-ibn-division (到除环的映射保证不变基数)
设$R$为一个环，设$\varphi : R \to D$为一个到除环$D$的环同态。则$R$具有不变基数。
:::

::: proof
假设 $R^m \cong R^n$。由 @prop:lmod-iso-matrices 知存在具有 $AB = I_m$ 和 $BA = I_n$ 的矩阵。对每个元素应用 $\varphi$。由于 $\varphi$ 保持和、积以及 $1$，矩阵 $\varphi(A)$ 和 $\varphi(B)$ 在 $D$ 上满足相同的方程，因此 $D^m \cong D^n$ 作为左 $D$-模。$D^m$ 是一个 $D$ 上的向量空间，其基由 $m$ 个元素构成。A1 的交换引理仅使用标量的和、积以及非零标量的逆，且按其书写顺序。因此它在 $D$ 上完全成立，且所有左 $D$-向量空间的基具有相同数量的元素。故 $m = n$。
:::

::: lean thm:lmod-ibn-division
:::

::: corollary cor:lmod-ibn-commutative (交换环)
每个非零交换环都具有不变基数。
:::

::: proof
设$\mathfrak{m}$是$R$的一个极大理想，由@prop:rquo-maximal-exists可知这样的理想存在。则$R \to R/\mathfrak{m}$是到一个域的同态。应用@thm:lmod-ibn-division。
:::

::: lean cor:lmod-ibn-commutative
:::

这是A4中@thm:modh-rank的证明，只是把商空间$R^n/\mathfrak{m}R^n$换成了@prop:lmod-iso-matrices中的矩阵，这种形式不再需要交换性。该定理也涵盖除环和群代数$k[G]$（把每个$g$映到$k$中的$1$）。它也涵盖三角环$T_2(k)$（把矩阵映到它的元素$a_{11}$）以及每个路径代数（把每条箭头映到$0$，把$e_1$映到$1$，把其他每个$e_i$映到$0$）。矩阵环$M_d(D)$在$d \geq 2$时没有到除环的同态，因为它们有零因子，且除$0$和整个环之外没有其他双边理想。但它们仍有不变基数，这由本节末尾的维数计数可知。

## 没有不变基数的环

设$V$是域$k$上的向量空间，有一组可数基$v_0, v_1, v_2, \dots$，例如$V = k[x]$，其中$v_i = x^i$。设$R = \operatorname{End}_k(V)$，乘法由复合给出。在基上定义$R$的四个元素：
$$
\begin{aligned} &s_1(v_i) = v_{2i}, && t_1(v_{2i}) = v_i, && t_1(v_{2i+1}) = 0, \\ &s_2(v_i) = v_{2i+1}, && t_2(v_{2i}) = 0, && t_2(v_{2i+1}) = v_i. \end{aligned}
$$
映射 $s_1$ 和 $s_2$ 将 $V$ 复制到偶数和奇数基向量上，而 $t_1$ 和 $t_2$ 则将其读回（@fig:lmod-no-ibn）。

::: figure fig:lmod-no-ibn {fig=a6-lmod-no-ibn width=0.9}
基$v_0, v_1, \dots, v_7$上的四个移位映射。上图：$s_1$把$v_i$送到$v_{2i}$，$s_2$把$v_i$送到$v_{2i+1}$，这样它们合起来把$V$的两份放进一份里。下图：$t_1$和$t_2$分别在偶数基向量和奇数基向量上把它们还原。
:::

在基上验证
$$
t_1s_1 = 1, \quad t_2s_2 = 1, \quad t_1s_2 = 0, \quad t_2s_1 = 0, \quad s_1t_1 + s_2t_2 = 1.
$$ {#eq:lmod-cuntz}
例如 $t_1s_2(v_i) = t_1(v_{2i+1}) = 0$，且 $s_1t_1 + s_2t_2$将 $v_{2i}$映射到 $s_1(v_i) = v_{2i}$，并将 $v_{2i+1}$映射到 $s_2(v_i) = v_{2i+1}$。

::: proposition prop:lmod-no-ibn (没有不变基数的环)
设$R = \operatorname{End}_k(V)$，其中$V$是可数维向量空间。则作为左$R$-模有$R \cong R^2$，并且对所有$m, n \geq 1$都有$R^m \cong R^n$。
:::

::: proof
在@prop:lmod-iso-matrices的语言中，取$1 \times 2$矩阵$A = (s_1 \ \ s_2)$和$2 \times 1$矩阵$B$，其元素为$t_1$和$t_2$。则$AB = s_1t_1 + s_2t_2 = 1$和
$$
BA = \begin{pmatrix} t_1s_1 & t_1s_2 \\ t_2s_1 & t_2s_2 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}
$$
由@eq:lmod-cuntz。所以由$r \mapsto (rs_1, rs_2)$及其逆映射$(r_1, r_2) \mapsto r_1t_1 + r_2t_2$可得$R \cong R^2$。于是对每个$n \geq 1$有$R^n = R^{n-1} \oplus R \cong R^{n-1} \oplus R^2 = R^{n+1}$，因而对所有$m, n \geq 1$有$R^m \cong R^n$。
:::

::: lean prop:lmod-no-ibn
:::

由@thm:lmod-ibn-division可知，这个环$R$不存在到任何除环的同态。该结论说明，$V$的基可以分成两个无限部分，每一部分与整体一一对应；该环将其视为$R \cong R^2$。对于有限维的向量空间$d$，$\operatorname{End}_k(V) = M_d(k)$和$M_d(k)^m \cong M_d(k)^n$通过在$k$上的维度计数迫使$m = n$成立：$M_d(k)$-模的同构是$k$-线性的，两边的维度分别为$d^2m$和$d^2n$。在$D$上进行相同的维度计数也适用于$M_d(D)$。

::: pitfall pit:lmod-rank (没有不变基数的秩)
在没有不变基数的环上，自由模没有明确定义的秩，且具有单边逆的方阵不一定可逆：$t_1s_1 = 1$而$s_1t_1 \neq 1$。
:::

::: check chk:lmod-free
1. 证明：由@cor:lmod-ibn-commutative和映射$\mathbb{Z} \to \mathbb{F}_2$可得$\mathbb{Z}^2 \not\cong \mathbb{Z}^3$。
2. 在$R = \operatorname{End}_k(V)$中，计算$s_1t_1(v_5)$和$s_2t_2(v_5)$。
3. 将@prop:lmod-no-ibn的$R^2 \cong R^3$同构表示为一个矩阵对。
:::
