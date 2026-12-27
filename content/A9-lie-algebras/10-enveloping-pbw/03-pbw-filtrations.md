---
title: 滤过与带权代数
---

## 次数至多为 p

张量代数带有次数分解：$T(L)$是各部分$T^p(L)$的直和。关系$xy - yx = [x, y]$混合了次数$2$和$1$，所以只要某个括号不为$0$，这种分解就不会传到$U(L)$。保留下来的是：元素的次数至多为$p$。

::: definition def:pbw-filtered (滤过代数)
一个**滤过代数**是代数$A$，带有子空间$A_0 \subseteq A_1 \subseteq A_2 \subseteq \cdots$，使得对所有$p, q \ge 0$都有$1 \in A_0$、$\bigcup_p A_p = A$和$A_pA_q \subseteq A_{p+q}$。我们记$A_{-1} = 0$。
:::

::: lean def:pbw-filtered
:::

$n$元多项式按次数滤过。Weyl代数$A_1(k)$（@def:lmod-weyl-algebra）按微分算子的阶数滤过，即其中$\partial$的最高次幂。对于$U(L)$，我们取
$$ U_p(L) = \text{the span of the products } \iota(x_1) \cdots \iota(x_q) \text{ with } q \le p \text{ and } x_i \in L . $$ {#eq:pbw-filtration}
这是$T^0(L) \oplus \dots \oplus T^p(L)$的像，空积是$1$。$T(L)$中元素的乘积使次数相加，所以定义的条件成立。我们有$U_0(L) = k$和$U_1(L) = k + \iota(L)$。

## 伴随分次代数

次数为$p$的多项式的首项，是忽略次数小于$p$的项后剩下的部分。下面的定义把这一做法用于滤过代数。

::: definition def:pbw-graded (伴随分次代数) {lean="none: Mathlib has no associated graded algebra of a filtered algebra in the book form"}
设$A$为滤过代数。$A$的**伴随分次代数**是
$$ \operatorname{gr} A = \bigoplus_{p \ge 0} A_p/A_{p-1} \quad \text{with} \quad (a + A_{p-1})(b + A_{q-1}) = ab + A_{p+q-1} $$
对于$a \in A_p$和$b \in A_q$。我们写$\operatorname{gr}_p A$表示$A_p/A_{p-1}$。
:::

乘积是良定义的：如果$a$改变一个属于$A_{p-1}$的元素，那么$ab$改变一个属于$A_{p-1}A_q \subseteq A_{p+q-1}$的元素，对$b$也一样。它具有结合性，因为$A$的乘积具有结合性；它的单位元是$1$在$A_0$中的类。如果维数有限，则
$$ \dim A_p = \sum_{q=0}^{p} \dim \operatorname{gr}_q A . $$ {#eq:pbw-gr-dim}
所以$\operatorname{gr} A$的尺寸为$A$，但其乘积仅保留首项。

::: example ex:pbw-weyl-graded (Weyl代数的分次代数)
设$k$的特征为$0$。在$A = A_1(k)$中，算子$x^i\partial^j$构成一组基。确实，设$D = \sum_j g_j(x)\partial^j$为非零算子，$j$是使$g_j \neq 0$成立的最小下标，则$D(x^j) = j!\, g_j \neq 0$。所以$A_p$有基$x^i\partial^j$，其中$j \le p$。由于$\partial x - x\partial = 1 \in A_0$，$\partial$在$\operatorname{gr}_1 A$中的类$\xi$与$x$可交换。所以$\operatorname{gr} A = k[x, \xi]$。代数$A$不交换，但$\operatorname{gr} A$是多项式环。
:::

$U(L)$也有同样的情况，因为两个元素的括号次数低于它们的乘积。

::: proposition prop:pbw-surjection (从多项式到分次代数) {lean="none: needs the associated graded algebra of the enveloping algebra, which Mathlib does not have"}
设$L$为一个李代数，且$\operatorname{gr} U(L)$来自滤层@eq:pbw-filtration。

1. 代数$\operatorname{gr} U(L)$可交换，并由元素$\iota(x)$在$\operatorname{gr}_1 U(L)$中的类生成。
2. 存在唯一的代数同态$\varphi \colon S(L) \to \operatorname{gr} U(L)$，它把$x \in L$送到$\iota(x)$在$\operatorname{gr}_1 U(L)$中的类。对每个$p$，它把$S^p(L)$满射到$\operatorname{gr}_p U(L)$。
:::

::: proof
1. 设$\bar x$为$\iota(x)$在$\operatorname{gr}_1 U(L)$中的类。由@eq:pbw-filtration知，$U_p(L)$由$U_{p-1}(L)$以及乘积$\iota(x_1) \cdots \iota(x_p)$张成。此类乘积在$\operatorname{gr}_p U(L)$中的类为$\bar x_1 \cdots \bar x_p$。因此，类$\bar x$生成了代数。现在$\iota(x)\iota(y) - \iota(y)\iota(x) = \iota([x, y])$属于$U_1(L)$，所以其在$\operatorname{gr}_2 U(L) = U_2(L)/U_1(L)$中的类为$0$。这说明$\bar x\bar y = \bar y\bar x$。生成元可交换，因此该代数是可交换的。
2. 映射$x \mapsto \bar x$是线性的，且映入一个交换代数。由@thm:talg-polynomials的第一部分，它唯一地延拓为$S(L)$上的同态$\varphi$。它把$x_1 \cdots x_p$送到$\bar x_1 \cdots \bar x_p$，而由第一部分，这些元素张成$\operatorname{gr}_p U(L)$。
:::

::: example ex:pbw-upper-bound (维数的上界)
设$\dim L = n$。则由@thm:talg-polynomials得$\dim S^p(L) = \binom{n+p-1}{p}$。所以该命题和@eq:pbw-gr-dim给出
$$ \dim U_p(L) \le \sum_{q=0}^{p} \binom{n+q-1}{q} = \binom{n+p}{p} . $$
对于$\mathfrak{sl}_2$、$n = 3$以及$p = 0, 1, 2, 3$的界分别为$1$、$4$、$10$、$20$。@fig:pbw-filtration展示了构成这些空间的单项式。下一节将证明这些界即为维数。
:::

::: figure fig:pbw-filtration {fig=a9-pbw-filtration width=0.95}
$U(\mathfrak{sl}_2)$的滤过的前四层，后一层包含前一层。每个环显示其中新增的单项式：分别有$1$、$3$、$6$和$10$个。所以各层分别由$1$、$4$、$10$和$20$个单项式张成。
:::

## 首项与零因子

分次代数有助于传递性质。设$A$为滤过代数。对$A$中的$a \neq 0$，令$p$为满足$a \in A_p$的最小下标。$a$在$\operatorname{gr}_p A$中的类不为$0$。我们称$p$为$a$的次数，称这个类为$\operatorname{lt}(a)$。

::: lemma lem:pbw-leading (首项相乘) {lean="none: needs the associated graded algebra of the enveloping algebra, which Mathlib does not have"}
设$A$为一个滤过代数，且$\operatorname{gr} A$无零因子。则$A$也无零因子。对$a, b \neq 0$∈$A$，有$\deg(ab) = \deg a + \deg b$和$\operatorname{lt}(ab) = \operatorname{lt}(a)\operatorname{lt}(b)$。
:::

::: proof
设$a$的次数为$p$，$b$的次数为$q$。则$ab \in A_{p+q}$，且它在$\operatorname{gr}_{p+q} A$中的类是$\operatorname{lt}(a)\operatorname{lt}(b) \neq 0$。所以$ab \notin A_{p+q-1}$。这表明$ab \neq 0$，它的次数为$p + q$，并指出了它的首项是什么。
:::

由@ex:pbw-weyl-graded可知，特征为$0$的Weyl代数没有零因子。要处理$U(L)$，我们需要先知道$\operatorname{gr} U(L)$。

::: check chk:pbw-filtrations
1. 设$L$如@ex:pbw-affine中所述。若$\operatorname{gr} U(L)$为$k[\bar x, \bar y]$，求$xy - yx - y + 2yx^2$在$\operatorname{gr} U(L)$中的首项，把它看作关于$\bar x$和$\bar y$的多项式。
2. @ex:pbw-upper-bound对$\mathfrak{sl}_3$和$p = 1, 2$给出了哪些上界？
3. 设$A = k[t]/(t^2)$，其中$A_0 = k$，且对所有$p \ge 1$都有$A_p = A$。求$\operatorname{gr} A$。
:::
