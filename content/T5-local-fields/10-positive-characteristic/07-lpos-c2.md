---
title: 足够的变量个数
---

关于两个未知数的齐次线性方程，在任意域上都有非平凡解。对于更高次数的方程，未知数的个数也起作用，但需要多少个未知数取决于具体的域。在$\mathbb{R}$中，无论取多少个未知数，都无法保证$x_1^2 + \dots + x_n^2 = 0$有解。本节将证明：在有限域中只需要少量未知数，而在$\mathbb{F}_q((t))$中则只需再多一点。

次数为$d \geq 1$的*型*是这一齐次多项式。每个型都有零点$(0, \dots, 0)$，其他零点我们都称为非平凡零点。

::: definition def:lpos-cr (性质$C_r$)
设$r \geq 0$为一个整数。若对每个$d \geq 1$，关于$k$的次数为$d$的型在超过$d^r$个变量时，在$k$中存在非平凡零点，则称域$k$为一个**$C_r$域**。
:::

::: lean def:lpos-cr
:::

当$r = 0$时，这表示两个变量的每个型都有非平凡零点，而这恰好对代数闭域成立。具有性质$C_r$的域也具有性质$C_{r + 1}$。

## 有限域

::: theorem thm:lpos-chevalley-warning (Chevalley-Warning 定理)
设$f_1, \dots, f_m \in \mathbb{F}_q[x_1, \dots, x_n]$是次数至多为$d_1, \dots, d_m$且满足$d_1 + \dots + d_m < n$的多项式。则它们在$\mathbb{F}_q^n$中的公共零点个数能被$p$整除。
:::

::: proof
我们首先计算$s_a = \sum_{x \in \mathbb{F}_q} x^a$在$0 \leq a < q - 1$时的值，其中$0^0 = 1$。当$a = 0$时，它等于$q = 0$。当$a > 0$时，设$g$为循环群$\mathbb{F}_q^\times$的一个生成元。则$g^a \neq 1$。乘以$g$是$\mathbb{F}_q$的一个置换，所以$s_a = g^as_a$，且$s_a = 0$。

现在我们考虑这个多项式
$$ N(x) = \prod_{i = 1}^m \bigl( 1 - f_i(x)^{q - 1} \bigr) . $$ {#eq:lpos-indicator}
对$y \in \mathbb{F}_q$，若$y \neq 0$，则幂$y^{q - 1}$等于$1$；若$y = 0$，则等于$0$。所以$N(x)$在每个公共零点处取$1$，在其他点处取$0$。$N(x)$对所有$x \in \mathbb{F}_q^n$求和，模$p$就是公共零点的个数。

$N(x)$ 的次数最多为 $(q - 1)(d_1 + \dots + d_m) < (q - 1)n$。因此，在 $N(x)$ 的每一个单项式 $x_1^{a_1} \cdots x_n^{a_n}$ 中，某个指数 $a_j$ 小于 $q - 1$。该单项式对 $\mathbb{F}_q^n$ 的和是乘积 $s_{a_1} \cdots s_{a_n}$，且因子 $s_{a_j}$ 等于 $0$。因此，整个和为 $0$。
:::

::: lean thm:lpos-chevalley-warning
:::

这就是 **Chevalley-Warning 定理**。我们主要用它来处理型。

::: corollary cor:lpos-common-zero (有限域上的型) {lean="none: this library has the statement only for one form, not for a system of forms"}
若$f_1, \dots, f_m$是$\mathbb{F}_q$上的型，且它们的次数之和小于变量个数，则它们有公共的非平凡零点。特别地，$\mathbb{F}_q$是$C_1$域。
:::

::: proof
点$0$是一个公共零点，公共零点的个数能被$p \geq 2$整除。
:::

所以$\mathbb{F}_q$上三个变量的每个二次型都有非平凡零点。变量个数不能更少：$\mathbb{F}_{q^d}$在$\mathbb{F}_q$上的范数是$d$个变量的次数为$d$的型，它只有平凡零点（@exr:lpos-warning）。

## 有限域上的洛朗级数

::: theorem thm:lpos-lang (Laurent 级数的 Lang 定理) {lean="none: Mathlib has the Chevalley-Warning theorem, but not Lang's theorem for Laurent series fields"}
域$K = \mathbb{F}_q((t))$是一个$C_2$域：每个在$n > d^2$个变量上、次数为$d$的$K$上的形式，在$K$中都有非平凡零点。
:::

::: proof
设$f(x_1, \dots, x_n)$为该形式。我们将它乘以$t$的一个幂，使其系数在$\mathcal{O} = \mathbb{F}_q[[t]]$中。我们证明对每个$m \geq 1$，$f$模$t^m$有一个本原零点。于是由@prop:lhen-compactness的第2部分，$f$在$K$中有非平凡零点。

设$N \geq 0$是一个整数，我们稍后选定它。我们在$t$中寻找次数不超过$N$的零点，
$$ x_i = x_{i0} + x_{i1}t + \dots + x_{iN}t^N \qquad (1 \leq i \leq n) , $$ {#eq:lpos-unknown-digits}
有$n(N + 1)$个未知数字$x_{ij} \in \mathbb{F}_q$。我们将它代入$f$，并按$t$的幂次整理。这得到
$$ f(x) = F_0 + F_1t + F_2t^2 + \cdots , $$
其中每个$F_\ell$是$0$或在数字上为$d$次的形，系数属于$\mathbb{F}_q$。设$M = dN + m$。$M$型形式$F_0, \dots, F_{M - 1}$由@cor:lpos-common-zero可知有非平凡公共零点，若
$$ d(dN + m) < n(N + 1) . $$ {#eq:lpos-count-unknowns}
因为$n > d^2$，只要$N$足够大，这就成立。我们固定这样的$N$和这样的零点。它给出一个向量$x \neq 0$，满足$f(x) \equiv 0 \pmod{t^M}$。

设$t^s$是整除所有$x_i$的$t$的最高次幂。则$s \leq N$，因为某个$x_i$是次数至多为$N$的非零多项式。向量$y = t^{-s}x$是本原的，且$f(y) = t^{-ds}f(x)$能被$t^{M - ds}$整除。这里$M - ds \geq M - dN = m$。所以$y$是模$t^m$的本原零点。
:::

证明是对未知数和方程的计数。在@fig:lpos-lang中，这一计数以图表示。

::: example ex:lpos-lang-count (五个变量和四个变量)
设$d = 2$且$m = 5$。对于$n = 5$，不等式@eq:lpos-count-unknowns为$4N + 10 < 5N + 5$。它对$N \geq 6$成立。所以$35$个数字满足$17$个二次方程，且$2 \cdot 17 = 34 < 35$。对于$n = 4$，不等式为$4N + 10 < 4N + 4$，且对每个$N$都不成立。
:::

::: figure fig:lpos-lang {fig=t5-lpos-lang width=0.85}
二次型的未知数与方程及$m = 5$。整条线是各方程次数的和$2(2N + 5)$。较陡直线上的点是五变量的$5(N + 1)$未知数，它们在$N = 6$处穿过整条线。四变量的空心点具有整条线的斜率且始终位于其下方。
:::

对于$n = d^2$，这已不仅是方法失效。界$d^2$是最好的。

::: example ex:lpos-sharp (四个变量还不够。)
设$q$为奇数，且$u \in \mathbb{F}_q^\times$不是平方数。形式
$$ f(x, y, z, w) = (x^2 - uy^2) + t(z^2 - uw^2) $$
在$\mathbb{F}_q((t))$中只有平凡零点。因为$x^2 - uy^2$是$x + y\sqrt u$在无分歧二次扩张下的范数，所以其赋值是偶数或$\infty$（@prop:lunr-norm-units）。第二部分的赋值是奇数或$\infty$。当且仅当两者都为$0$时，两个这样的数之和为$0$。

同样的构造适用于每个局部域和每个次数$d$：取次数为$d$的无分歧扩张的范式，并以$1, \pi, \dots, \pi^{d - 1}$为因子。对于$\mathbb{Q}_p$和$d = 3$，这就是@exr:lpos-nine。
:::

::: corollary cor:lpos-five (五个变量的二次型) {lean="none: the proof needs Lang's theorem, which Mathlib does not have"}
在$\mathbb{F}_q((t))$上，任何至少五个变量的二次型都有非平凡零点。这包括$q$为偶数的情况。
:::

第11章用另一种方法证明了对$\mathbb{Q}_p$的同一结论。

## 计数为何对$\mathbb{Q}_p$失效

$\mathbb{Z}_p$中的元素也有数字。为什么不能照搬这个证明？失效的一步是按$t$的幂次整理。$\mathbb{F}_q[[t]]$中两个级数逐位相加，所以系数$F_\ell$是关于各数字的$d$次形式。在$\mathbb{Z}_p$中有进位。由@thm:lwit-integral，和式的第$\ell$位是各加数数字的多项式，但其次数可以是$p^\ell$。因此次数之和按$p$的幂增长，而未知数的个数只随$N$线性增长。于是对充分大的$m$，不等式不再成立。

这说明该证明行不通。它并未说明该定理对$\mathbb{Q}_p$不成立。下一节将回答这个问题。

::: check chk:lpos-c2
1. 对$x^2 + y^2 + z^2 = 0$在$\mathbb{F}_3$上用零点计数来验证切瓦利-沃宁定理。
2. 在@thm:lpos-lang的证明中，对于$10$个变量的三次型且$m = 5$，$N$取多大才够？
3. 设$k$是一个$C_1$域，$\ell/k$是$d$次的有限扩张。证明$a \in k$中的每个元素都是$\ell$中的范数。提示：形式$N_{\ell/k}(x) - ay^d$有$d + 1$个变量。
:::
