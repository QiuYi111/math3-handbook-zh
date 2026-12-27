---
title: 练习
---

::: exercise exr:dual-basis-r2 {level=1}
求基 $b_1 = (1, 2)$、$b_2 = (3, 4)$ 在 $\mathbb{R}^2$ 中的对偶基。验证四个值 $\varphi_i(b_j)$，并利用对偶基求出 $(5, 6)$ 的坐标。
:::

::: exercise exr:dual-basis-r3 {level=1}
求基 $(1, 0, 0)$、$(1, 1, 0)$、$(1, 1, 1)$在$\mathbb{R}^3$中的对偶基。然后将函数$\varphi(x, y, z) = x + y + z$用该对偶基表示。
:::

::: exercise exr:dual-annihilator-compute {level=1}
1. 求直线 spanned 由 $(1, 2, 3)$ 在 $\mathbb{R}^3$ 中的 annihilator 的一组基。
2. 求平面 $x + y + z = 0$ 在 $\mathbb{R}^3$ 中的 annihilator 的一组基。
3. 检查两种情况下@eq:dual-annihilator-dimension。
:::

::: exercise exr:dual-functionals-polys {level=1}
下列哪些映射从$\mathcal{P}_2$到$\mathbb{R}$是线性泛函？对于每一个是线性泛函的，以基$1, x, x^2$写出其行。

1. $p \mapsto p(2)$.
2. $p \mapsto p(0)^2$.
3. $p \mapsto p'(1)$.
4. $p \mapsto \int_0^1 x \, p(x) \, dx$.
5. $p \mapsto \deg p$（其中$p \neq 0$）、$0 \mapsto 0$
:::

::: exercise exr:dual-derivative {level=2}
设$D$为$\mathcal{P}_3$的导数，设$\varphi_0, \dots, \varphi_3$为$1, x, x^2, x^3$的对偶基，因此$\varphi_k$可读出$x^k$的系数。

1. 将$D'(\operatorname{ev}_1)$以$\varphi_0, \dots, \varphi_3$为基表示。
2. 求矩阵$D'$在基$\varphi_0, \dots, \varphi_3$下的表示，并验证它等于矩阵$D$的转置。
3. 求 $\ker D'$ 和 $D'$ 的秩，并验证 @eq:dual-kernel。
:::

::: exercise exr:dual-lagrange-nodes {level=2}
取节点$-1, 0, 1$在$\mathbb{R}$中的部分。

1. 写出这些节点的拉格朗日基函数 $l_{-1}, l_0, l_1$ $\mathcal{P}_2$。
2. 求在节点处取值为 2、1、4 的次数不超过 2 的多项式。
3. 将函数$p \mapsto p'(0)$在$\mathcal{P}_2$上的表达式表示为$\operatorname{ev}_{-1}$、$\operatorname{ev}_0$和$\operatorname{ev}_1$的组合。
:::

::: exercise exr:dual-onto-injective {level=2}
设$T \colon V \to W$为线性映射，且$V$与$W$为有限维空间。证明$T'$是满射当且仅当$T$是一对一的。使用@thm:dual-map-rank。
:::

::: exercise exr:dual-rules {level=2}
设$V$和$W$为向量空间。

1. 证明线性映射$S, T \colon V \to W$和标量$c$满足$(S + T)' = S' + T'$和$(cT)' = c T'$。
2. 可得$T \mapsto T'$是从$\operatorname{Hom}(V, W)$到$\operatorname{Hom}(W^{*}, V^{*})$的线性映射。
3. 证明此映射是一一对应的，并且当$V$和$W$具有有限维时，它是同构的。
:::

::: exercise exr:dual-quadrature-compute {level=2 compute=true}
使用`examples/A2/dual`或你的程序，在精确有理数运算下，对区间$[0, 3]$上的节点$0, 1, 2, 3$进行计算。

1. 求使规则$\int_0^3 p = \sum_i w_i p(i)$在$\mathcal{P}_3$上精确的权重。
2. 验证该规则在$x^3$上是精确的，并计算其在$x^4$上的误差。
:::

::: exercise exr:dual-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，`Module.Dual K V`是对偶空间，`b.dualBasis`是基`b`的对偶基。线性映射`f`的对偶映射是`f.dualMap`，子空间`U`的 annihilator 是`U.dualAnnihilator`。对于域`K`及在其上的空间`V`、`W`，陈述并证明如下：

1. 设基`b`以一个有限类型为指标集，则当`j = i`时`b.dualBasis i (b j)`为`1`，否则为`0`。
2. `f.dualMap ψ v = ψ (f v)`.
3. 如果`V`是有限维的，则`finrank K U + finrank K U.dualAnnihilator = finrank K V`。
:::

::: lean exr:dual-lean
:::

::: exercise exr:dual-annihilator-basis-proof {level=3}
设$V$的维数为$n$。将子空间$W$的一个基$b_1, \dots, b_k$扩充为$V$的一个基$b_1, \dots, b_n$，其对偶基为$\varphi_1, \dots, \varphi_n$。证明$\varphi_{k+1}, \dots, \varphi_n$是$W^0$的一个基。这给出了@eq:dual-annihilator-dimension的另一种证明。
:::

::: exercise exr:dual-trace-form {level=3}
证明矩阵空间$F^{n \times n}$上的每个线性泛函$n \times n$都可以写成$X \mapsto \operatorname{tr}(AX)$的形式，且对应的矩阵$A$唯一。利用这一点，给出@prop:dual-trace-unique的第二个证明。
:::

::: exercise exr:dual-gauss-two-point {level=3}
寻找一个规则 $\int_{-1}^{1} p = w_0 \, p(-s) + w_1 \, p(s)$ 和 $0 < s \le 1$。

1. 对每一个$s$，该规则在$\mathcal{P}_1$上精确成立当且仅当$w_0 = w_1 = 1$。
2. 则它在$\mathcal{P}_3$上恰当当且仅当$s = 1/\sqrt{3}$。
3. 证明包含两个节点的任意规则在$\mathcal{P}_4$上不精确。使用多项式$(x - t_0)^2 (x - t_1)^2$。
:::

::: exercise exr:dual-intersection-annihilator {level=3}
设$W_1$和$W_2$是有限维空间$V$的子空间。证明@prop:dual-annihilator-match中关于$(W_1 \cap W_2)^0 = W_1^0 + W_2^0$的第二个公式。先证明包含关系$\supseteq$，然后比较维数。
:::

::: exercise exr:dual-span-criterion {level=3}
设$\varphi, \varphi_1, \dots, \varphi_m$是向量空间$V$上的任意维数的函数泛函。证明$\varphi$是$\varphi_1, \dots, \varphi_m$的线性组合当且仅当$\varphi$在$\ker \varphi_1 \cap \dots \cap \ker \varphi_m$上为零。使用映射$\Phi \colon V \to F^m$，$\Phi(v) = (\varphi_1(v), \dots, \varphi_m(v))$。
:::

::: exercise exr:dual-erdos-kaplansky {level=4 source=roman2008}
设$V$是无限维的向量空间，其基为$B$。

1. 证明：限制到$B$是从$V^{*}$到$F$上全体$B$函数的空间$F^B$的同构。
2. 证明：对每一个无限维向量空间$V$，有$|V| = \max(|F|, \dim V)$。
3. 设$B$是可数的。对$F$中的每个$a$，令$u_a$为$F^B$中的序列$(1, a, a^2, \dots)$。证明$u_a$线性无关，并得出$\dim V^{*} = |F|^{\aleph_0}$。特别地，$\dim V^{*} > \dim V$。
:::

::: exercise exr:dual-trace-form-field {level=4 source=lang2002}
设$K = \mathbb{Q}(\sqrt 2)$，是定义在$\mathbb{Q}$上的二维向量空间，其基为$1, \sqrt 2$。对$K$中的任意元素$c$，令$\operatorname{Tr}(c)$为$\mathbb{Q}$-线性映射$x \mapsto cx$在$K$上的迹。

1. 证明$\operatorname{Tr}(a + b\sqrt 2) = 2a$。
2. 证明每一个作用在$K$上的$\mathbb{Q}$-线性泛函都恰好可以表示为$x \mapsto \operatorname{Tr}(cx)$的形式，其中$c$是$K$中的唯一元素。求出对应于泛函$a + b\sqrt 2 \mapsto b$的$c$。
3. 设$F = \mathbb{F}_2(t)$和$K = F(s)$满足$s^2 = t$。证明在此情况下$\operatorname{Tr}$在整个$K$上恒为零，因此第2部分的结论不成立。
:::
