---
title: 庞加莱-伯克霍夫-维特定理
---

## 该陈述

设$(x_i)_{i \in I}$为$L$的一个基，且在索引集$I$上选择一个全序。每个向量空间都有一个基，每个集合都可以赋予一个全序，因此对每个李代数而言这都是可能的，即使在无限维情况下也是如此。有序单项式是某个乘积
$$ x_{i_1}x_{i_2} \cdots x_{i_p} \qquad \text{with } i_1 \le i_2 \le \dots \le i_p , \quad p \ge 0 , $$ {#eq:pbw-ordered}
在$U(L)$中由基元素组成，即由$\iota(x_i)$组成的乘积，其中写作$x_i$。对于$p = 0$，它就是$1$。

::: theorem thm:pbw-theorem (庞加莱-伯克霍夫-维特) {lean="none: Mathlib has no Poincaré Birkhoff Witt theorem in v4.36.0"}
设$L$是域$k$上的李代数，维数任意。

1. @prop:pbw-surjection中的同态$\varphi \colon S(L) \to \operatorname{gr} U(L)$是同构。
2. 对$L$的每个基$(x_i)_{i \in I}$，以及$I$上的每个全序，有序单项式都构成$U(L)$的一个基。其中满足$p \le m$的那些构成$U_m(L)$的一个基。
:::

这就是**庞加莱-伯克霍夫-维特定理**，简称PBW定理。由@prop:pbw-surjection可知，有序单项式张成整个空间。为了证明它们线性无关，我们让它们作用在多项式代数上。

## 多项式上的模

设$z_i$是$x_i$在$S = S(L)$中的像。则$S$是变量$z_i$（$i \in I$）的多项式代数。（对于有限基，这是@thm:talg-polynomials的第二部分；同样的证明对任意$I$都成立。）对满足$i_1 \le \dots \le i_p$的序列$M = (i_1, \dots, i_p)$，令$z_M = z_{i_1} \cdots z_{i_p}$，并令$|M| = p$。所有$z_M$构成$S$的一个基。当$i \le i_1$时，我们写$i \le M$；当$M$为空时也如此。设$S_p$是满足$|M| \le p$的$z_M$的张成空间。

::: lemma lem:pbw-module-on-s (在多项式上的作用) {lean="none: a step in the proof of the PBW theorem, which Mathlib does not have"}
在$S$上存在一个$L$-模结构，满足
$$ x_i \cdot z_M = z_iz_M \quad \text{if } i \le M , \qquad x_i \cdot z_M - z_iz_M \in S_p \quad \text{for all } i \text{ and } |M| = p . $$ {#eq:pbw-action}
:::

::: proof
我们用对$p$的归纳，证明存在唯一的双线性映射$L \times S_p \to S_{p+1}$，$(x, s) \mapsto x \cdot s$，使得

1. $(A_p)$：对所有满足$i \le M$和$|M| \le p$的指标，$x_i \cdot z_M = z_iz_M$；
2. $(B_p)$：对所有$i$，以及所有满足$|M| = q \le p$的$M$，都有$x_i \cdot z_M - z_iz_M \in S_q$；
3. $(C_p)$：对所有$i, j$和满足$|N| \le p - 1$的指标，$x_i \cdot (x_j \cdot z_N) = x_j \cdot (x_i \cdot z_N) + [x_i, x_j] \cdot z_N$。

由$(B_p)$可知，$(C_p)$中的各项有定义。映射$p$限制在$S_{p-1}$上满足$p - 1$的条件，因此由唯一性，它就是$p - 1$所对应的映射。于是这些映射可以拼成一个映射$L \times S \to S$。由$(C_p)$可知，对所有$p$它都给出一个模结构，再由$(A_p)$和$(B_p)$得到@eq:pbw-action。

*起点。* 当$p = 0$时，条件$(A_0)$说的是$x_i \cdot 1 = z_i$。这确定了这个映射，其余条件都成立。

*定义。* 设$p \ge 1$，并假设对$p - 1$的映射已经存在且唯一。我们须对$|M| = p$定义$x_i \cdot z_M$。若$i \le M$，则$(A_p)$只留下$z_iz_M$。否则，写成$M = (j, N)$，其中$j$是第一个下标。于是$j \le N$、$j < i$，且$|N| = p - 1$。由$(A_{p-1})$得$z_M = x_j \cdot z_N$。由$(B_{p-1})$得$x_i \cdot z_N = z_iz_N + w$，其中$w \in S_{p-1}$。条件$(C_p)$要求
$$ x_i \cdot z_M = x_i \cdot (x_j \cdot z_N) = x_j \cdot (z_iz_N) + x_j \cdot w + [x_i, x_j] \cdot z_N . $$
这里$z_iz_N$是指数为$i$和$N$的单项式，且$j$不超过它们中的每一个。因此$(A_p)$得出$x_j \cdot (z_iz_N) = z_jz_iz_N = z_iz_M$。所以唯一的选择是
$$ x_i \cdot z_M = z_iz_M + x_j \cdot w + [x_i, x_j] \cdot z_N . $$ {#eq:pbw-define}
最后两项由对$p - 1$的映射已知，并且它们属于$S_p$。我们再按线性延拓。于是$(A_p)$和$(B_p)$成立，唯一性也得证。还需对$|N| = p - 1$验证$(C_p)$；对更短的$N$，它就是$(C_{p-1})$。

*条件$(C_p)$，简单情形。* 若$i = j$，两边相等，因为$[x_i, x_i] = 0$。若$(C_p)$对$(i, j)$成立，则它也对$(j, i)$成立，因为$[x_j, x_i] = -[x_i, x_j]$。所以设$i > j$。若$j \le N$，令$M = (j, N)$。则$x_i \cdot (x_j \cdot z_N) = x_i \cdot z_M$由@eq:pbw-define给出。并且
$$ x_j \cdot (x_i \cdot z_N) = x_j \cdot (z_iz_N) + x_j \cdot w = z_iz_M + x_j \cdot w . $$
两边的差为$[x_i, x_j] \cdot z_N$，这正是$(C_p)$所说的。因此，只要两个指标中至少有一个$\le N$，$(C_p)$就成立。

*用到雅可比恒等式的情形。* 现在假设$i \le N$和$j \le N$都不成立。于是$N$非空。写成$N = (l, Q)$，其中$l \le Q$，所以$l < i$、$l < j$，且$|Q| = p - 2$。我们省略点号，并把$xys$读作$x \cdot (y \cdot s)$。由$(A_{p-1})$和$(C_{p-1})$，
$$ x_jz_N = x_jx_lz_Q = x_lx_jz_Q + [x_j, x_l]z_Q . $$ {#eq:pbw-first-swap}
我们应用 $x_i$。在第一项中，使用 $x_jz_Q = z_jz_Q + w'$ 与 $w' \in S_{p-2}$。单项式 $z_jz_Q$ 的次数为 $p - 1$，且 $l$ 不超过其每个指标。因此，对于配对 $(i, l)$，$(C_p)$ 在 $z_jz_Q$ 上成立（由简单情形可得）。在 $w'$ 上，它由 $(C_{p-1})$ 成立。在 @eq:pbw-first-swap 的第二项中，我们在 $z_Q$ 上使用 $(C_{p-1})$。结果是
$$ x_ix_jz_N = x_lx_ix_jz_Q + [x_i, x_l]x_jz_Q + [x_j, x_l]x_iz_Q + [x_i, [x_j, x_l]]z_Q . $$
把$i$和$j$互换，结论同样成立。将两式相减。两个中间项互换后相互抵消，得到
$$ (x_ix_j - x_jx_i)z_N = x_l(x_ix_j - x_jx_i)z_Q + [x_i, [x_j, x_l]]z_Q - [x_j, [x_i, x_l]]z_Q . $$
由$(C_{p-1})$可知，右边的第一项等于$x_l[x_i, x_j]z_Q$。再由$(C_{p-1})$可知，它等于$[x_i, x_j]x_lz_Q + [x_l, [x_i, x_j]]z_Q$，其中$x_lz_Q = z_N$。所以
$$ (x_ix_j - x_jx_i)z_N = [x_i, x_j]z_N + \bigl([x_l, [x_i, x_j]] + [x_i, [x_j, x_l]] + [x_j, [x_l, x_i]]\bigr)z_Q . $$
由雅可比恒等式，大括号内的和为$0$。这等于$(C_p)$。
:::

雅可比恒等式只在一处用到，即三个字母的顺序不对的那一处。@ex:pbw-no-jacobi表明它不能省略。

## 定理的证明

::: proof (@thm:pbw-theorem的证明)
我们先证明第2部分。由@prop:pbw-surjection可知，长度为$p$的有序单项式所在的类张成$\operatorname{gr}_p U(L)$，因为满足$|M| = p$的$z_M$张成$S^p(L)$。对$m$归纳可知，长度不超过$m$的有序单项式张成$U_m(L)$。

由@prop:pbw-modules可知，引理中的$S$是左$U(L)$-模。设$M = (i_1, \dots, i_p)$，其中$i_1 \le \dots \le i_p$，并设$x_M = x_{i_1} \cdots x_{i_p}$。从右边反复使用@eq:pbw-action的第一条规则$p$次，得到
$$ x_M \cdot 1 = x_{i_1} \cdots x_{i_{p-1}} \cdot z_{i_p} = \dots = z_{i_1} \cdots z_{i_p} = z_M . $$ {#eq:pbw-on-one}
$z_M$在$S$中线性无关。所以$x_M$在$U(L)$中线性无关。

对第1部分，我们须证明$\varphi$在每个$S^p(L)$上都是单射。设$\varphi(\sum_M c_Mz_M) = 0$，其中对所有$M$都有$|M| = p$。这说明$\sum_M c_Mx_M$属于$U_{p-1}(L)$。所以它是若干较短的有序单项式的线性组合。由第2部分，所有$c_M$都等于$0$。
:::

::: definition def:pbw-basis (PBW基)
$U(L)$的一个**PBW基**，是在$L$的一个基配上全序后，由有序单项式@eq:pbw-ordered构成的基。
:::

::: lean def:pbw-basis
:::

## 初步推论

::: corollary cor:pbw-injective ($L$包含在$U(L)$中) {lean="none: Mathlib does not prove that a Lie algebra embeds in its enveloping algebra over a field"}
1. 映射$\iota \colon L \to U(L)$是单射。所以域上的每个李代数都同构于某个结合代数的子代数，其括号运算为$ab - ba$。
2. 如果$M$是$L$的子代数，则$U(M) \to U(L)$是单射的，且$U(L)$是自由左$U(M)$-模。
:::

::: proof
1. $x_i = \iota(x_i)$是长度为$1$的有序单项式，因此它们线性无关。
2. 选择 $M$ 的一个基，将其扩展为 $L$ 的一个基，且让 $M$ 的基元素排在前面。那么，$L$ 中的每一个有序单项式都以恰好一种方式表示为 $x_Ax_B$，该表示由 $M$ 中的一个有序单项式 $x_A$ 和其余基元素中的一个有序单项式 $x_B$ 构成。因此，$U(M) \to U(L)$ 将基映射为线性无关的元素，且 $x_B$ 构成 $U(L)$ 关于 $U(M)$ 的一个基。
:::

从现在起，我们把$\iota(x)$写作$x$，并把$L$看作$U(L)$的子空间。当$\dim L = n$时，@ex:pbw-upper-bound中的上界取等号：
$$ \dim U_p(L) = \binom{n+p}{p} . $$ {#eq:pbw-dimension}

::: corollary cor:pbw-domain (没有零因子) {lean="none: needs the PBW theorem, which Mathlib does not have"}
代数$U(L)$没有零因子，且乘积的次数等于各因子次数之和。
:::

::: proof
由定理可知，$\operatorname{gr} U(L) \cong S(L)$是域上的多项式代数。两个多项式仅涉及有限多个变量，而域上有限多个变量的多项式环没有零因子。现在使用@lem:pbw-leading。
:::

@thm:pbw-theorem的证明仅使用了域$k$来选取$L$的一个基。因此，若$L$是$R$-模的自由模，则该定理对定义在交换环$R$上的李代数也成立。

@fig:pbw-staircase把$\mathfrak{sl}_2$的基画成格点。

::: figure fig:pbw-staircase {fig=a9-pbw-staircase width=0.95}
$U(\mathfrak{sl}_2)$到$3$次为止的PBW基。单项式$f^ah^be^c$是点$(a, b, c)$，画在层$b = 0, 1, 2, 3$中。各层分别有$10$、$6$、$3$、$1$个点，因此共有$20 = \binom{6}{3}$个。
:::

在$d$个字母中，长度不超过$p$的有序单项式个数$N(d, p)$满足$N(d, p) = N(d - 1, p) + N(d, p - 1)$：要么最后一个字母没有出现，要么它出现了，并且我们把它去掉一次。

::: algorithm alg:pbw-count (计数有序单项式)
输入：$d = \dim L$和一个界$m$。输出：对$p = 0, \dots, m$的$\dim U_p(L)$。

1. 对所有$p$，令$n_p = 1$，即没有字母时的数。
2. 对$d$个字母中的每一个，按此顺序将$n_p$替换为$n_p + n_{p-1}$，其中$p = 1, 2, \dots, m$。
3. 返回 $n_0, \dots, n_m$。
:::

```go file=examples/A9/pbw/pbw.go region=count
n := make([]*big.Int, top+1) // with no letter there is only the monomial 1
for k := range n {
    n[k] = big.NewInt(1)
}
for range d { // one more letter: use it no time, or once more
    for k := 1; k <= top; k++ {
        n[k].Add(n[k], n[k-1])
    }
}
return n
```

当$d = 3$和$m = 5$时，程序返回$1, 4, 10, 20, 35, 56$。

::: check chk:pbw-theorem
1. 设$L$如@ex:pbw-affine所述。在$1, x, y, xy, yx, x^2, y^2$中，去掉哪一个就能得到$U_2(L)$的一组基？
2. 设$x, y \in L$线性无关。证明$xy \neq 0$在$U(L)$中成立。$xy$与$yx$何时线性无关？
3. @lem:pbw-module-on-s的证明在哪里用到了$[x, x] = 0$？
:::
