---
title: 分次环与分次模
---

一个多项式是它的各次数为$0, 1, 2, \dots$的部分之和，且次数在乘法下相加。这两点就是分级的定义。

::: definition def:hsam-graded-ring (分次环)
一个**分次环**是一个环$S$，带有加法子群$S_0, S_1, S_2, \dots$，使得对所有$m, n \ge 0$，都有$S = \bigoplus_{n \ge 0} S_n$和$S_m S_n \subseteq S_{m + n}$。$S_n$中的元素是次数为$n$的齐次元。当$S$中的每个元素都是$S_1$中元素的多项式，且系数在$S_0$中时，称环$S$在次数$1$上生成。
:::

::: lean def:hsam-graded-ring
:::

单位元$1$属于$S_0$。将$1 = \sum_i e_i$写成$e_i \in S_i$。对$s \in S_n$，比较$s = \sum_i s e_i$中次数为$n$的部分，得到$s = se_0$。所以$e_0$是$S$的单位元，且$e_0 = 1$。因此$S_0$是一个环，$S$是$S_0$-代数，每个$S_n$都是$S_0$-模。集合$S_+ = \bigoplus_{n \ge 1} S_n$是一个理想，且满足$S/S_+ \cong S_0$。

任意环$A$上的多项式环$A[x_1, \dots, x_r]$按次数分次，其中$S_0 = A$，并且在次数$1$上生成。@fig:hsam-graded展示了两个变量的情形。

::: figure fig:hsam-graded {fig=a7-hsam-graded width=0.5}
把$k[x, y]$的单项式$x^a y^b$看作网格上的点$(a, b)$。次数为$n$的部分是对角线$a + b = n$，共有$n + 1$个点。
:::

::: definition def:hsam-graded-module (分次模)
设$S$是一个分次环。$S$上的一个**分次模**是一个$S$-模$M$，带有加法子群$M_0, M_1, \dots$，使得对所有$m, n \ge 0$，都有$M = \bigoplus_{n \ge 0} M_n$和$S_m M_n \subseteq M_{m + n}$。当$N = \bigoplus_n (N \cap M_n)$时，子模$N$称为分次的。
:::

::: lean def:hsam-graded-module
:::

每个$M_n$都是一个$S_0$-模。对于分次子模$N$，商$M/N$是分次的，其分次部分为$M_n/(N \cap M_n)$。一个非零的$x \in S_1$给出一个映射$M \to M$，它把$M_n$映到$M_{n + 1}$；它的核与像都是分次子模。

::: definition def:hsam-homogeneous (齐次理想)
分次环$S$的一个**齐次理想**是一个理想$I$，它包含每个元素的齐次部分，即$I = \bigoplus_n (I \cap S_n)$。
:::

::: lean def:hsam-homogeneous
:::

一个理想是齐次的，当且仅当它由齐次元素生成。如果$I$是齐次的，那么任意生成元的齐次部分都能生成它。反之，设齐次元素$f_i$生成$I$，且$g = \sum_i h_i f_i$。$g$中次数为$n$的部分是$\sum_i h_i' f_i$，其中$h_i'$是$h_i$中次数为$n - \deg f_i$的部分。因此它属于$I$。

因此$(xz - y^2)$和$(x^2, xy)$是齐次的，而$(y^2 - x^3)$不是。由齐次理想得到的商$S/I$是分次环，@sec:hsam-opening的锥环也是分次环。

::: proposition prop:hsam-graded-noetherian (诺特分次环)
设$S$是一个分次环。

1. $S$是诺特环，当且仅当$S_0$是诺特环，且$S$作为$S_0$-代数由有限多个元素生成。
2. 如果$S$是诺特环，且$M$是有限生成的$S$分次模，那么每个$M_n$都是有限生成的$S_0$-模。
:::

::: proof
1. 若该条件成立，则 $S$ 是多项式环 $S_0[T_1, \dots, T_r]$ 的一个商环，而由 A4 可知 @cor:noeth-polynomials 是诺特的。反之，设 $S$ 是诺特的。则 $S_0 \cong S/S_+$ 是诺特的。理想 $S_+$ 是有限生成的，且由次数为 $c_1, \dots, c_r \ge 1$ 的齐次元素 $s_1, \dots, s_r$ 生成。我们对 $n$ 进行归纳来证明 $S_n \subseteq S_0[s_1, \dots, s_r]$。对于 $n = 0$，这成立。对于 $n \ge 1$，将 $s \in S_n$ 写成 $\sum_i h_i s_i$。取次数为 $n$ 的分量，我们可以假设 $h_i \in S_{n - c_i}$，并且当 $c_i > n$ 时，$h_i = 0$。由归纳法，每个 $h_i$ 都落在 $S_0[s_1, \dots, s_r]$ 中，$s$ 也是如此。
2. 取第1部分中的$s_1, \dots, s_r$，以及$M$的齐次生成元$u_1, \dots, u_l$。那么$M_n$在$S_0$上由总次数为$n$的乘积$s_1^{a_1} \cdots s_r^{a_r} u_j$生成。这样的乘积只有有限多个，因为每个$c_i \ge 1$。
:::

::: lean prop:hsam-graded-noetherian
:::

## 相伴分次环

像$k[x, y]_{(x, y)}/(y^2 - x^3)$这样的局部环没有有用的分次，因为它的方程不是齐次的。但一个理想的幂对环构成滤过，而滤过的各层构成一个分次环。

::: definition def:hsam-associated-graded (相伴分次环)
设$I$是环$A$的一个理想。$I$的**相伴分次环**是
$$ \operatorname{gr}_I(A) = \bigoplus_{n \ge 0} I^n/I^{n + 1}, \qquad (a + I^{m + 1})(b + I^{n + 1}) = ab + I^{m + n + 1} $$
对于$a \in I^m$和$b \in I^n$，带有$I^0 = A$。对$A$-模$M$，令$\operatorname{gr}_I(M) = \bigoplus_{n \ge 0} I^nM/I^{n + 1}M$，按同样的规则它是$\operatorname{gr}_I(A)$上的分次模。
:::

::: lean def:hsam-associated-graded
:::

乘法是良定义的。如果$a$改变一个$I^{m + 1}$中的元素，那么$ab$就改变一个$I^{m + n + 1}$中的元素；对$b$也同样成立。

::: lemma lem:hsam-associated-graded (相伴分次环的有限性)
设$A$是诺特环，$I = (a_1, \dots, a_r)$是它的理想，$M$是有限生成的$A$-模。那么$a_1, \dots, a_r$在$I/I^2$中的类作为$A/I$上的代数生成$\operatorname{gr}_I(A)$。因此$\operatorname{gr}_I(A)$是诺特环，并在次数$1$上生成。模$\operatorname{gr}_I(M)$在它上面是有限生成的。
:::

::: proof
理想$I^n$由$a_1, \dots, a_r$中次数为$n$的单项式生成，所以它们的类在$A/I$上生成$I^n/I^{n + 1}$。这些类是$I/I^2$中$a_i$的类的乘积。现在@prop:hsam-graded-noetherian的第1部分适用，因为$A/I$是诺特环。$I^nM/I^{n + 1}M$是$I^n/I^{n + 1}$和$M/IM$的乘积。所以$M$的生成元在$M/IM$中的类生成$\operatorname{gr}_I(M)$。
:::

::: lean lem:hsam-associated-graded
:::

## 切锥

设$R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$，极大理想为$\mathfrak{M}$。非零多项式的阶是它各项次数的最小值，最低形式是次数等于该阶的各项之和。最低形式在相乘时相乘，因为$k[x_1, \dots, x_r]$是整环。对于分式$g = p/u$，设$u(0) \ne 0$，令$\operatorname{ord}(g) = \operatorname{ord}(p)$，其最低形式是$p$的最低形式除以$u(0)$。这并不依赖于分式的表示。因为如果$p/u = p'/u'$，那么$pu' = p'u$，且$p$的最低形式$p_0$与$p'$的最低形式$p_0'$满足$u'(0)p_0 = u(0)p_0'$。理想$\mathfrak{M}^n$由$0$以及阶至少为$n$的元素组成。把$\mathfrak{M}^n$中的元素映到它的最低形式，如果它的阶是$n$；否则映到$0$。这个映射是加性的，它的核是$\mathfrak{M}^{n + 1}$，它的像是次数为$n$的形式组成的空间。最低形式相乘，所以这些映射合起来保持乘积，且
$$ \operatorname{gr}_{\mathfrak{M}}(R) \cong k[x_1, \dots, x_r] . $$ {#eq:hsam-gr-regular}

::: lemma lem:hsam-lowest-form (超曲面的最低形式)
设$f \in k[x_1, \dots, x_r]$非零且满足$f(0) = 0$，设$f_s$是它的最低形式，次数为$s \ge 1$，并设$A = R/(f)$，极大理想为$\mathfrak{m}$。则$\operatorname{gr}_{\mathfrak{m}}(A) \cong k[x_1, \dots, x_r]/(f_s)$。
:::

::: proof
映射$\mathfrak{M}^n/\mathfrak{M}^{n + 1} \to \mathfrak{m}^n/\mathfrak{m}^{n + 1}$是满射。它的核由$\mathfrak{M}^n \cap (fR + \mathfrak{M}^{n + 1})$中元素的类组成，也就是阶至少为$n$的乘积$fh$的类。由@eq:hsam-gr-regular，这样的$fh$的类是零，或者它是$f_s$与$h$的最低形式的乘积。反之，每个$f_s p$，其中$p$是次数为$n - s$的形式，就是$fp$的类。因此核是$(f_s)$的次数$n$部分。
:::

::: lean lem:hsam-lowest-form
:::

节点$y^2 = x^2 + x^3$的最低形式是$y^2 - x^2$，尖点$y^2 = x^3$的最低形式是$y^2$。曲线$f_s = 0$是原点处的切锥，画在@fig:hsam-tangent-cone中。对于特征满足$2 \ne 0$的域上的节点，它由两条切线$y = \pm x$组成。对于尖点，它是一条直线$y = 0$，算两次；而且尽管$A$是整环，$\operatorname{gr}_{\mathfrak{m}}(A) \cong k[x, y]/(y^2)$含有幂零元。对于锥面$xz = y^2$，方程就是它自己的最低形式。

每个锥都是这样。下一个引理说明，顶点处的局部环能还原分次环。

::: lemma lem:hsam-vertex (锥的顶点)
设$S$为一个带格的环，$S_0 = k$为一个域，由$S_1$中的有限多个元素生成。则$S_+$是极大理想。对于$A = S_{S_+}$，其极大理想为$\mathfrak{m}$，有$A/\mathfrak{m}^n \cong S/S_+^n$对所有$n \ge 0$成立，且$\operatorname{gr}_{\mathfrak{m}}(A) \cong S$。
:::

::: proof
理想$S_+$是极大的，因为$S/S_+ \cong k$。位于$S_+$外的元素$s \in S$可写成$b + s'$，其中$b \in k$非零且$s' \in S_+$。$s'$在$S/S_+^n$中的类是幂零的，所以$s$的类是单位。因此在$S_+$处局部化不改变$S/S_+^n$。局部化与取商可交换（@prop:lclz-operations），所以$A/\mathfrak{m}^n \cong S/S_+^n$，并且也有$\mathfrak{m}^n/\mathfrak{m}^{n + 1} \cong S_+^n/S_+^{n + 1}$。由于$S_1$在$k$上生成$S$，所以$S_+^n = \bigoplus_{i \ge n} S_i$。因此第$n$层是$S_n$，其乘积来自$S$。
:::

::: lean lem:hsam-vertex
:::

::: figure fig:hsam-tangent-cone {fig=a7-hsam-tangent-cone width=0.85}
左边是节点 $y^2 = x^2 + x^3$ 及其切锥 $y^2 = x^2$，两条直线。右边是尖点 $y^2 = x^3$ 及其切锥 $y^2 = 0$，一条二重直线。
:::

对于有多个生成元的理想，只看它们的最低形式是不够的。$k[x, y]_{(x, y)}$中的理想$(x, x + y^2)$等于$(x, y^2)$，它的商的相伴分次环是$k[x, y]/(x, y^2)$。但给出的两个生成元的最低形式都是$x$。

::: check chk:hsam-graded
1. $(x + y^2, y^2)$是$k[x, y]$的齐次理想吗？$(x + y^2)$呢？
2. 对素数$p$，描述$\operatorname{gr}_{(p)}(\mathbb{Z})$。
3. 求$y = x^2$在原点处的切锥，以及$x^2 y = x^4 + y^4$的切锥。
:::
