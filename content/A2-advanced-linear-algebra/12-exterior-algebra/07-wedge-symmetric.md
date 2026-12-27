---
title: 对称幂
---

$k$-线性映射$f : V^k \to W$若对每个排列$\sigma$都满足$f(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = f(v_1, \dots, v_k)$，就称为对称的。$\mathbb{R}^n$上的点积就是一个例子。外幂的构造也适用于这类映射，所得的空间是一个多项式空间。

::: definition def:wedge-symmetric-power (对称幂)
设$V$是域$F$上的向量空间，且$k \ge 1$。**对称幂**$S^k V$是一个向量空间，带有一个对称的$k$-线性映射$V^k \to S^k V$，记作$(v_1, \dots, v_k) \mapsto v_1 v_2 \cdots v_k$。它具有如下泛性质：对于每个向量空间$W$和每个对称的$k$-线性映射$f : V^k \to W$，存在唯一的线性映射$L : S^k V \to W$，使得对所有$v_1, \dots, v_k$都有$L(v_1 \cdots v_k) = f(v_1, \dots, v_k)$。我们定义$S^0 V = F$。
:::

::: lean def:wedge-symmetric-power
:::

它的构造与@prop:wedge-construction相同，只是换了另一个子空间：$S^k V$是$V^{\otimes k}$对由差$\cdots \otimes v_i \otimes \cdots \otimes v_j \otimes \cdots - \cdots \otimes v_j \otimes \cdots \otimes v_i \otimes \cdots$张成的子空间的商空间，其中省略号表示两边是相同的向量。证明相同，@exr:wedge-symmetric-construction要求你把它写出来。在$S^k V$中，因子可交换，所以基向量的乘积只取决于每个$e_i$出现的次数。对于$a = (a_1, \dots, a_n)$且$a_i \ge 0$，我们用$e^a = e_1^{a_1} \cdots e_n^{a_n}$表示由$a_i$个因子$e_i$构成的乘积。

::: theorem thm:wedge-symmetric-basis (对称幂的基) {lean="none: Mathlib has the symmetric power, but not its basis of monomials or its dimension"}
设$e_1, \dots, e_n$是$V$的一组基，且$k \ge 0$。满足$a_1 + \dots + a_n = k$的元素$e^a$构成$S^k V$的一组基，且
$$ \dim S^k V = \binom{n + k - 1}{k} . $$
满足$e^a \mapsto x_1^{a_1} \cdots x_n^{a_n}$的线性映射$S^k V \to F[x_1, \dots, x_n]$是到$k$次齐次多项式空间的同构。
:::

::: proof
按线性性展开$v_1 \cdots v_k$：每一项都是某个$e^a$的倍数，所以$e^a$张成$S^k V$。为证线性无关，把$v \in V$映到线性多项式$\ell_v = \sum_i v_i x_i$，其中$v_i$是$v$的坐标。乘积$\ell_{v_1} \cdots \ell_{v_k}$是$k$-线性的且对称，所以它给出$S^k V$上的线性映射$L$，把$e^a$映到单项式$x_1^{a_1} \cdots x_n^{a_n}$；而不同的单项式在多项式环中线性无关。所以$e^a$线性无关，且$L$是到$k$次齐次多项式空间的同构。满足$a_1 + \dots + a_n = k$的$a$对应一行$k$个球和$n - 1$堵墙，所以共有$\binom{n + k - 1}{k}$个。
:::

与$\Lambda^k V$不同，空间$S^k V$对任何$k$都不为 0，因为$e_1^k \ne 0$。@fig:wedge-symmetric比较了$n = 3$时这两个幂。

::: figure fig:wedge-symmetric {fig=a2-wedge-symmetric width=1}
(a) $S^3 F^3$ 的基：十个单项式 $x^a y^b z^c$，其中 $a + b + c = 3$，排成一个三角形，三个角分别是 $x^3$、$y^3$ 和 $z^3$。(b) 当 $k = 0, \dots, 5$ 时，$S^k F^3$ 和 $\Lambda^k F^3$ 的维数。前者的维数是 $\binom{k + 2}{2} = 1, 3, 6, 10, 15, 21$；后者的维数是 $\binom{3}{k} = 1, 3, 3, 1, 0, 0$。
:::

## 二次型

$V$上的对称双线性型$b$等同于$S^2 V$上的线性型，它的二次型$q(v) = b(v, v)$就是该线性型在$v^2 \in S^2 V$处的值。在坐标中，$q(x) = x^{\mathsf T} B x$，其中矩阵$B = [b(e_i, e_j)]$对称；当$F = \mathbb{R}$时，这就是 A1（@def:quadratic-form）中的二次型。

若$1 + 1 \ne 0$在$F$中，则由$q$可还原出$b$：
$$ b(u, v) = \tfrac{1}{2} \big( q(u + v) - q(u) - q(v) \big) . $$ {#eq:wedge-polarization}
这就是$S^2 V$中的展开式$(u + v)^2 = u^2 + 2uv + v^2$。在$\mathbb{F}_2$上它不成立：在$\mathbb{F}_2^2$上，形式$b(x, y) = x_1 y_2 + x_2 y_1$和$b = 0$有相同的二次型$q(x) = 2 x_1 x_2 = 0$。

## 张量平方的两半

对于$k = 2$，两个幂都是$V \otimes V$的商，若$1 + 1 \ne 0$则将其分解。设$\tau$为$u \otimes v \mapsto v \otimes u$的交换@exr:tp-sym-alt，设$\mathrm{Sym}$和$\mathrm{Alt}$为具有$\tau t = t$和$\tau t = -t$的张量。

::: proposition prop:wedge-tensor-square (张量平方的分解) {lean="none: Mathlib has no splitting of the tensor square into its symmetric and alternating parts"}
若$1 + 1 \ne 0$在$F$中，则$V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$。商映射$V \otimes V \to \Lambda^2 V$把$\mathrm{Alt}$同构地映到$\Lambda^2 V$上，其核为$\mathrm{Sym}$；商映射$V \otimes V \to S^2 V$把$\mathrm{Sym}$同构地映到$S^2 V$上，其核为$\mathrm{Alt}$。维数方面，$n^2 = \binom{n + 1}{2} + \binom{n}{2}$。
:::

::: proof
每个张量都是 $t = \frac{1}{2}(t + \tau t) + \frac{1}{2}(t - \tau t)$，而同时属于两部分的张量具有 $t = -t$，因此 $t = 0$。由 @prop:wedge-construction，$V \otimes V \to \Lambda^2 V$ 的核由张量 $v \otimes v$ 张成。它们位于 $\mathrm{Sym}$ 中，并且它们张成它，因为 $u \otimes v + v \otimes u = (u + v) \otimes (u + v) - u \otimes u - v \otimes v$。所以核是 $\mathrm{Sym}$，并且该映射在 $\mathrm{Alt}$ 上是同构。$V \otimes V \to S^2 V$ 的核由 $u \otimes v - v \otimes u$ 张成，它们张成 $\mathrm{Alt}$，并且同样的论证适用。
:::

用矩阵表示时，按第11章的做法把$u \otimes v$看作$u v^{\mathsf T}$，交换操作就是转置，该命题就是方阵分解为对称部分与反对称部分，$M = \frac{1}{2}(M + M^{\mathsf T}) + \frac{1}{2}(M - M^{\mathsf T})$。当$k \ge 3$时，对称张量与交错张量不再张满$V^{\otimes k}$。

::: check chk:wedge-symmetric
1. 求 $\dim S^2 F^3$ 和 $\dim S^3 F^2$，并列出 $S^2 F^3$ 的基元素 $e^a$。
2. 哪个对称矩阵对应于二次型$q(x) = x_1^2 + 4 x_1 x_2 + 3 x_2^2$？
3. 将 $M = \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$ 分解为对称部分和反对称部分。
:::
