---
title: 数域的位
---

设$K$为一个次数为$n$的数域。$K$具有哪些绝对值？

## 素数处的完备化

设$\mathfrak{p}$是$K$中位于$p$之上的素理想，分歧指数为$e$，剩余类次数为$f$。对$x \in K^\times$，设$v_{\mathfrak{p}}(x)$为$\mathfrak{p}$在理想$(x)$中的指数。这是一个离散赋值，其赋值环是$\mathcal{O}_K$在$\mathfrak{p}$处的局部化（A7，@prop:dede-local和@eq:dede-ideal-valuation）。所以
$$ \lvert x \rvert_{\mathfrak{p}} = (\operatorname{N}\mathfrak{p})^{-v_{\mathfrak{p}}(x)} $$ {#eq:padl-prime-value}
$K$上的一个非阿基米德绝对值。设$K_{\mathfrak{p}}$为其完备化，由@lem:padl-completion知它是域，并设$\mathcal{O}_{\mathfrak{p}}$为其闭单位球。取$\pi \in \mathcal{O}_K$，使$v_{\mathfrak{p}}(\pi) = 1$。$\mathbb{Z}_p$的情形类似，环$\mathcal{O}_{\mathfrak{p}}$是离散赋值环，其一致化子为$\pi$。

对$x \in \mathbb{Q}$，有$v_{\mathfrak{p}}(x) = e\,v_p(x)$和$\operatorname{N}\mathfrak{p} = p^f$，所以$\lvert x \rvert_{\mathfrak{p}} = \lvert x \rvert_p^{ef}$。因此$\mathbb{Q}$在$K_{\mathfrak{p}}$中的闭包是$\mathbb{Q}_p$。

::: theorem thm:padl-local-degree (局部次数) {lean="none: the local degree as e times f needs the completion at a prime as a field extension of the p-adic numbers, and Mathlib has the adic completion but not this degree"}
域$K_{\mathfrak{p}}$是$\mathbb{Q}_p$的扩张，次数为$ef$。环$\mathcal{O}_{\mathfrak{p}}$是秩为$ef$的自由$\mathbb{Z}_p$-模，并且是$\mathbb{Z}_p$在$K_{\mathfrak{p}}$中的整闭包。
:::

::: proof
*剩余域。* 设$x \in \mathcal{O}_{\mathfrak{p}}$。存在$y \in K$，使$x - y \in \pi\mathcal{O}_{\mathfrak{p}}$。则$v_{\mathfrak{p}}(y) \geq 0$，所以$y = a/s$，其中$a, s \in \mathcal{O}_K$，且$s \notin \mathfrak{p}$。由于$\mathfrak{p}$是极大理想，存在$t \in \mathcal{O}_K$，使$st - 1 \in \mathfrak{p}$，且$x - at \in \pi\mathcal{O}_{\mathfrak{p}}$。所以$\mathcal{O}_{\mathfrak{p}}/\pi\mathcal{O}_{\mathfrak{p}} = \mathcal{O}_K/\mathfrak{p}$是含$p^f$个元素的域。设$w_1, \dots, w_f \in \mathcal{O}_K$是它关于$\mathbb{F}_p$的一组基。下面证明$ef$个乘积$w_i\pi^j$（$0 \leq j < e$）是$\mathcal{O}_{\mathfrak{p}}$关于$\mathbb{Z}_p$的一组基。

*它们张成。* 每个$x \in \mathcal{O}_{\mathfrak{p}}$都可写成$\sum_i a_iw_i + \pi x'$，其中$a_i \in \{0, \dots, p - 1\}$，且$x' \in \mathcal{O}_{\mathfrak{p}}$。对$x'$重复此做法，共进行$e$步。由于$\pi^e$等于$p$乘以一个单位，有$x = y_0 + px_1$，其中$y_0$是这些乘积的线性组合，系数在$\{0, \dots, p - 1\}$中。对$x_1$重复此过程，得到$x = y_0 + py_1 + p^2y_2 + \cdots$。每个乘积的系数都是$p$-进展开，所以属于$\mathbb{Z}_p$。

*它们线性无关。* 设$s_j = \sum_i a_{ij}w_i$，其中$a_{ij} \in \mathbb{Q}_p$，且对这个$j$，$0$不全为零，并设$m = \min_i v_p(a_{ij})$。$p^{-m}s_j$的系数在$\mathbb{Z}_p$中，且不全被$p$整除。所以$p^{-m}s_j$是单位，且$v_{\mathfrak{p}}(s_j\pi^j) = em + j$。对不同的$j$，这些值模$e$互不相同。因此，这类和式中恰有一个项最大，由@eq:padl-isosceles知它不为$0$。

*域与整闭包。* 每个$x \in K_{\mathfrak{p}}$都等于$p^{-k}$乘以$\mathcal{O}_{\mathfrak{p}}$中某个元素，其中$k$是某个整数。因此这些乘积构成$K_{\mathfrak{p}}$关于$\mathbb{Q}_p$的基。$\mathcal{O}_{\mathfrak{p}}$中的元素对$\mathbb{Z}_p$是整的，因为这个模是有限生成的。反过来，设$x^k = c_{k - 1}x^{k - 1} + \dots + c_0$满足$c_i \in \mathbb{Z}_p$。若$\lvert x \rvert_{\mathfrak{p}} > 1$，左边大于右边的每一项。所以$\lvert x \rvert_{\mathfrak{p}} \leq 1$。
:::

## $\mathbb{Q}_p$上的因式

兰兰与迪德金定理将多项式模$p$分解，但会漏掉那些整除该指数的素数。在$\mathbb{Q}_p$上则没有例外。

::: theorem thm:padl-factors (作为因子的素数) {lean="none: the proof uses the formula for the local degree, which Mathlib does not have"}
设$K = \mathbb{Q}(a)$，设$h(x)$为$a$关于$\mathbb{Q}$的最小多项式，并设$p$为一个素数。对$K$中位于$p$之上的每个素理想$\mathfrak{p}$，设$h_{\mathfrak{p}}(x)$为$a \in K_{\mathfrak{p}}$关于$\mathbb{Q}_p$的最小多项式。则
$$ h(x) = \prod_{\mathfrak{p} \mid p} h_{\mathfrak{p}}(x) . $$ {#eq:padl-factors}
这些因式互不相同且不可约，并且$h_{\mathfrak{p}}(x)$的次数为$e(\mathfrak{p}/p)f(\mathfrak{p}/p)$。
:::

::: proof
基$w_i\pi^j$在$K = \mathbb{Q}(a)$中。因此$K_{\mathfrak{p}} = \mathbb{Q}_p(a)$，且$h_{\mathfrak{p}}(x)$的次数为$ef$。由于$h(a) = 0$，$h_{\mathfrak{p}}(x)$整除$h(x)$。

假设$h_{\mathfrak{p}}(x) = h_{\mathfrak{q}}(x)$对两个素理想成立。则$\mathbb{Q}_p$上的一个同构$K_{\mathfrak{p}} \to K_{\mathfrak{q}}$把$a$映到$a$。它在$K$上是恒等映射，并把$\mathcal{O}_{\mathfrak{p}}$映到$\mathcal{O}_{\mathfrak{q}}$，因为两者都是$\mathbb{Z}_p$的整闭包。由@prop:dede-crt知，存在$x \in \mathcal{O}_K$满足$x \equiv 1 \pmod{\mathfrak{p}}$和$x \in \mathfrak{q}$。于是$1/x$属于$\mathcal{O}_{\mathfrak{p}}$但不属于$\mathcal{O}_{\mathfrak{q}}$，矛盾。

因此$h_{\mathfrak{p}}(x)$是$h(x)$的互不相同的不可约因式。由@thm:ramk-fundamental，它们的次数之和为$\sum ef = n$，而这正是$h(x)$的次数。
:::

::: example ex:padl-factors (两个立方域)
- 设$h(x) = x^3 - 2$，且$p = 5$。模$5$时，数$3$是一个根，而$h'(3) = 27$是一个单位。因此存在一个根$\xi \in \mathbb{Z}_5$，其各位数字为$3, 0, 2, 2, \dots$，并且满足$h(x) = (x - \xi)(x^2 + \xi x + \xi^2)$。第二个因式的判别式为$-3\xi^2$，而$-3 \equiv 2$不是模$5$的平方。因此次数为$1$和$2$，与$5$在@ex:ramk-cbrt2中的素因子的次数相同。
- 使$2$完全分裂的戴德金域具有$h(x) = x^3 - x^2 - 2x - 8$，且每个生成元的指数都是偶数（@prop:ramk-no-power-basis）。模$2$有$h(x) \equiv x^2(x + 1)$，但这并不能找出素理想。对$a = 4, 6, 7$有$\lvert h(a) \rvert_2 < \lvert h'(a) \rvert_2^2$。因此@thm:padl-hensel在$\mathbb{Z}_2$中给出三个根，它们模$32$同余于$20, 22, 23$。
:::

## 所有位点

一个嵌入$\sigma \colon K \to \mathbb{C}$给出绝对值$\lvert \sigma(x) \rvert$，共轭嵌入给出同一个绝对值。为了乘积公式，对实的$\sigma$我们设$\lvert x \rvert_\sigma = \lvert \sigma(x) \rvert$，对复的设$\lvert x \rvert_\sigma = \lvert \sigma(x) \rvert^2$。平方不是绝对值（@pit:padl-square），但它把两个共轭嵌入都计算在内。

::: theorem thm:padl-places ($K$的位点与乘积公式) {lean="none: this library has the product formula, but not the list of all places"}
1. $K$上的每个非平凡绝对值都等价于某个素理想$\mathfrak{p}$给出的$\lvert x \rvert_{\mathfrak{p}}$，或等价于某个嵌入$\sigma$给出的$\lvert \sigma(x) \rvert$；该嵌入除共轭外是唯一的。
2. 设$x \in K^\times$。则除有限多个位点$v$外，对所有位点都有$\lvert x \rvert_v = 1$，并且$\prod_v \lvert x \rvert_v = 1$。这里$v$取遍所有素理想以及除共轭外的所有嵌入。
:::

::: proof
1. *非阿基米德情形。* 设 $\lVert x \rVert$ 为绝对值。我们有 $\lVert x \rVert \leq 1$ 对于 $x \in \mathcal{O}_K$，如同在 @thm:padl-local-degree 中的整闭包。因此 $\mathfrak{p} = \{x \in \mathcal{O}_K : \lVert x \rVert < 1\}$ 是一个素理想。它不是 $0$，因为绝对值非平凡。若 $v_{\mathfrak{p}}(x) = 0$，则有 $x = a/s$ 且满足 $a, s \in \mathcal{O}_K \setminus \mathfrak{p}$，从而有 $\lVert x \rVert = 1$。因此对所有 $x \in K^\times$（$\lvert x \rvert_{\mathfrak{p}}$ 的幂），都有 $\lVert x \rVert = \lVert \pi \rVert^{v_{\mathfrak{p}}(x)}$。绝对值决定了 $\mathfrak{p}$。

    *阿基米德情形。* 由@prop:padl-nonarchimedean，存在一个整数满足$\lVert m \rVert > 1$。因此由@thm:padl-ostrowski，在$\mathbb{Q}$上有$\lVert x \rVert = \lvert x \rvert_\infty^s$。$K$的完备化包含$\mathbb{Q}$的闭包$\mathbb{R}$。设$K = \mathbb{Q}(a)$。域$\mathbb{R}(a)$在$\mathbb{R}$上是代数的，所以可以把它等同于$\mathbb{R}$或$\mathbb{C}$，从而得到$K$的一个嵌入$\sigma$。设$z \in \mathbb{R}(a)$满足$\lvert z \rvert = 1$。它的每个幂都是$z^k = u + iv$，其中$\lvert u \rvert, \lvert v \rvert \leq 1$，并且$\lVert i \rVert = 1$。因此对所有$k \in \mathbb{Z}$都有$\lVert z \rVert^k \leq 2$，且$\lVert z \rVert = 1$。一般的$z \neq 0$都等于$\lvert z \rvert$乘以这样的一个数。故在$K$上有$\lVert x \rVert = \lvert \sigma(x) \rvert^s$。

    *唯一性。* 设对所有$x \in K$都有$\lvert \sigma(x) \rvert = \lvert \tau(x) \rvert^s$。取$x = 2$得$s = 1$。比较$\lvert \sigma(a + 1) \rvert^2$和$\lvert \tau(a + 1) \rvert^2$，可见$\sigma(a)$和$\tau(a)$的实部相同。所以它们相等或共轭。
2. 只需取$x \in \mathcal{O}_K$，因为$K^\times$中每个元素都是这种元素的商。只有整除$(x)$的素理想才有$\lvert x \rvert_{\mathfrak{p}} \neq 1$。理想范数是乘性的（@thm:idfn-norm-multiplicative）。所以对所有素理想取乘积得$1/\operatorname{N}(x\mathcal{O}_K)$，由@prop:idfn-norm-principal它等于$1/\lvert \operatorname{N}(x) \rvert$。由@prop:nrmd-embeddings，对嵌入取乘积得$\lvert \operatorname{N}(x) \rvert$。
:::

所以$K$的位点位于$\mathbb{Q}$的位点之上，并且在每个位点之上，局部次数之和为$n$（@fig:padl-places）。对$\infty$，这就是$r_1 + 2r_2 = n$，其中有$r_1$个实嵌入和$r_2$对复嵌入。

::: figure fig:padl-places {fig=t2-padl-places width=0.95}
$\mathbb{Q}(\sqrt[3]2)$在$\mathbb{Q}$的位点$2, 3, 5, 7, 31, \infty$之上的位点。每个方框以其局部次数为宽度，因此所有列的宽度都是$3$。
:::

::: check chk:padl-places
1. 设$K = \mathbb{Q}(i)$，$x = 2 + i$。求出所有满足$\lvert x \rvert_v \neq 1$的位点，并验证乘积公式。
2. $x^2 + 1$在$\mathbb{Q}_2$、$\mathbb{Q}_3$、$\mathbb{Q}_5$上各有几个因式？
3. $x^4 + 1$在$\mathbb{Q}_3$上和$\mathbb{Q}_{17}$上的不可约因式各是几次的？
:::
