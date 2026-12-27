---
title: 结构层
---

## 基本开集上的函数

在$D(f)$上，元素$f$没有零点，所以$D(f)$上的一个良好的函数环包含$1/f$。最小的候选是$A_f$，即分数$a/f^n$组成的环（@def:lclz-away）。但同一个开集$D(f)$可以对应多个$f$。

::: example ex:aff-half-quarter (一个环的两个名称)
在$\operatorname{Spec}\mathbb{Z}$中，$D(2) = D(4)$是除去$(2)$之外的所有点组成的集合。对于$f = 2$，函数是分数$a/2^n$；对于$f = 4$，函数是分数$a/4^n$。第一类函数$1/2$属于第二类，即$2/4$，而一般情形下$a/2^n = 2^n a/4^n$。所以两个环都是$\mathbb{Q}$的同一个子环$\mathbb{Z}[1/2]$。函数$1/2 = 2/4$在$D(2)$上的值，在$(3)$处为$1/2 = 2 \in \mathbb{F}_3$。
:::

对于一般的环，并不存在一个包含所有分数的域，因此我们必须通过同态来比较$A_f$和$A_g$。

::: lemma lem:aff-basic-inclusion (基本开集的包含关系)
设 $f, g \in A$。下列条件等价。

1. $D(f) \subseteq D(g)$.
2. 存在$n \ge 1$和$b \in A$，使得$f^n = bg$。
3. $g$在$A_f$中的像是一个单位。
:::

::: proof
1 与 2 的等价性见@exr:prsp-basic-open。若$f^n = bg$，则在$A_f$中$g \cdot b/f^n = 1$。反之，设在$A_f$中$g \cdot b/f^m = 1$。则对某个$r \ge 0$，在$A$中$f^r(gb - f^m) = 0$，因此$f^{r + m} = f^r b \cdot g$。若$r + m = 0$，则乘以$f$。这就是条件 2。
:::

::: lean lem:aff-basic-inclusion
:::

一个函数在$D(f)$处有倒数，当且仅当它在该点没有零点。这提示我们可提出一个不使用字母$f$的定义。对于基本开集$U$，令
$$ S(U) = \{ g \in A : U \subseteq D(g) \} $$
设$U$为其中没有零点的元素组成的集合。它包含$1$，并且对乘积封闭，因为$D(gh) = D(g) \cap D(h)$。对于$U' \subseteq U$，我们有$S(U) \subseteq S(U')$。对于一个$A$-模$M$，我们定义
$$ \mathcal{O}(U) = S(U)^{-1}A , \qquad M(U) = S(U)^{-1}M . $$ {#eq:aff-values}
对于$U' \subseteq U$，若分数$m/g$满足$g \in S(U)$，则它也是满足$g \in S(U')$的分数。这给出了限制映射，且限制映射可复合。此定义中不需要做选择。

::: lemma lem:aff-canonical (这些值是分数环。) {lean="none: the proof is long and is left to a later pass"}
设$U = D(f)$。则$a/f^n \mapsto a/f^n$是环同构$A_f \to \mathcal{O}(U)$，且对每个$A$-模$M$，$m/f^n \mapsto m/f^n$是群的同构$M_f \to M(U)$。所以若$D(f) = D(g)$，则存在同构$A_f \to A_g$。它是唯一保持来自$A$的同态的同构。
:::

::: proof
$f$的幂在$S(U)$中，因此定义映射$M_f \to M(U)$，且对$M = A$而言，它是环同态。设$g \in S(U)$。由@lem:aff-basic-inclusion可知存在$n$和$b$，满足$f^n = bg$。若$m/f^r = 0$属于$M(U)$，则$gm = 0$对某个$g \in S(U)$成立。所以$f^n m = bgm = 0$，且$m/f^r = 0$属于$M_f$。因此该映射是单射的。分数$m/g$在$M(U)$中等于$bm/bg = bm/f^n$，所以该映射是满射的。

若$D(f) = D(g) = U$，则$A_f$与$A_g$均同构于$\mathcal{O}(U)$。在$A_g$中，$f$的像是单位元，因此由@thm:lclz-universal可知，只有一个同态$A_f \to A_g$保持来自$A$的同态。
:::

从现在起，我们用$A_f$表示$\mathcal{O}(D(f))$。若$f$是幂零的，则$D(f) = \varnothing$和$A_f = 0$，这正是层所需要的。对于$D(1) = \operatorname{Spec} A$，我们得到的就是$A$本身。

::: example ex:aff-circle (一个具有两个公式的函数)
设$k$是一个域，设$A = k[x, y]/(x^2 + y^2 - 1)$是圆的坐标环。在$A$中我们有
$$ x^2 = (1 - y)(1 + y) . $$ {#eq:aff-circle}
$1 - y$在哪里为零？一个包含$1 - y$的素理想包含$x^2$，因此包含$x$。由于$A/(x, 1 - y) = k$，这样的素理想只有一个，即点$q = (0, 1)$。所以$D(1 - y)$是去掉$q$后的圆。在这个集合上我们有函数$s = x/(1 - y)$。在较小的集合$D(x)$上我们还有$(1 + y)/x$，由@eq:aff-circle可知两者在那里相等：
$$ \frac{x}{1 - y} = \frac{1 + y}{x} \in A_{x(1 - y)} . $$
第二个公式似乎在点$(0, -1)$处有极点。但在那里，$1 - y$的值是$2$。如果$1 + 1 \ne 0$在$k$中，第一个公式表明$s$在$(0, -1)$处有定义，且值为$0$。
:::

## 在重叠处相等的分数可粘合

我们现在来看本节的主要定理。先看一个具体的数字例子。整数$6$、$10$和$15$没有公共的素因子，因此集合$D(6)$、$D(10)$和$D(15)$覆盖了$\operatorname{Spec}\mathbb{Z}$。关系式
$$ 1 = 6 + 10 - 15 $$ {#eq:aff-partition}
在这个覆盖上起到流形上单位分解的作用：它把函数$1$写成三个函数之和，每个函数在其中一个集合之外（@fig:aff-basis）都为零。现在设分数$a_1/6$、$a_2/10$和$a_3/15$作为有理数相等。若$b$是它们的共同值，则$a_1 = 6b$、$a_2 = 10b$和$a_3 = 15b$，因此
$$ a_1 + a_2 - a_3 = (6 + 10 - 15) b = b . $$
所以$b$是一个整数，该关系式从分子计算出它。对于$42/6$、$70/10$和$105/15$，它给出$b = 42 + 70 - 105 = 7$。

::: figure fig:aff-basis {fig=g13-aff-basis width=0.95}
$\operatorname{Spec}\mathbb{Z}$上的单位分解。每一行显示$1 = 6 + 10 - 15$中某一项在前几个素数处的值。一项在其基本开集之外的素数处为零。在每个素数处，至少有一项不为零，且每列中的值之和为$1$。
:::

::: theorem thm:aff-exact (在重叠处相等的分数可粘合) {lean="none: the proof is long and is left to a later pass"}
设$A$为一个环，设$f_1, \dots, f_n \in A$生成单位理想，且设$M$为一个$A$-模。则序列
$$ 0 \to M \xrightarrow{\ \alpha\ } \prod_{i = 1}^n M_{f_i} \xrightarrow{\ \beta\ } \prod_{i, j = 1}^n M_{f_i f_j} $$ {#eq:aff-exact}
是正合的。这里$\alpha(m) = (m/1)_i$，而$\beta$把$(m_i)_i$映到差$m_i - m_j$组成的族，这些差在$M_{f_i f_j}$中。
:::

::: proof
*幂。* 对每个$N \ge 1$，幂$f_1^N, \dots, f_n^N$也生成单位理想。否则，极大理想包含所有$f_i^N$。它是一个素理想，因此包含所有$f_i$，这不可能。所以存在一个关系
$$ 1 = c_1 f_1^N + \dots + c_n f_n^N , \qquad c_i \in A . $$ {#eq:aff-relation}

*单射性。* 设$m \in M$，且对所有$i$，都有在$M_{f_i}$中$m/1 = 0$。对每个$i$，存在指数$N_i$，使得$f_i^{N_i} m = 0$。设$N \ge 1$不小于所有$N_i$。则由@eq:aff-relation可得$m = \sum_i c_i f_i^N m = 0$。

*复合为零。* $m/1$在$M_{f_i f_j}$中的像，无论从$M_{f_i}$还是从$M_{f_j}$来，都是$m/1$。

*满射性。* 设$(m_i)_i$在$\beta$的核中。我们把$m_i = a_i/f_i^r$写成$a_i \in M$，并对所有$i$取同一个指数$r \ge 1$。这是可行的，因为对$r \ge s$，有$a/f^s = f^{r - s}a/f^r$。在$M_{f_i f_j}$中的等式$a_i/f_i^r = a_j/f_j^r$说明：$f_i f_j$的某次幂乘以$f_j^r a_i - f_i^r a_j$为零。这样的数对只有有限多个，所以存在一个指数$N$对所有数对都成立：
$$ (f_i f_j)^N (f_j^r a_i - f_i^r a_j) = 0 \quad \text{for all } i, j . $$ {#eq:aff-agree}
令$g_i = f_i^{N + r}$，$b_i = f_i^N a_i$。则$m_i = b_i/g_i$，而@eq:aff-agree说明
$$ g_j b_i = g_i b_j \quad \text{for all } i, j . $$
取@eq:aff-relation中的关系式$1 = \sum_j c_j g_j$，并令
$$ m = \sum_j c_j b_j . $$ {#eq:aff-glued}
对每个$i$，我们得到$g_i m = \sum_j c_j g_i b_j = \sum_j c_j g_j b_i = b_i$。因此在$M_{f_i}$中$m/1 = b_i/g_i = m_i$，且$\alpha(m) = (m_i)_i$。
:::

证明中有三处用到了$f_i$只有有限多个。第一部分中的指数$N$和最后一部分中的公共指数需要这一点，而@eq:aff-glued中的和必须是有限和。在@exr:aff-infinite-cover中，你对无限族证明了该定理。

## 层

::: theorem thm:aff-structure-sheaf (谱的结构层) {lean="none: this library has not stated the sections over the basic open sets yet"}
设$A$为一个环，$X = \operatorname{Spec} A$。

1. 在$X$上存在一个环层$\mathcal{O}_X$，使得对所有$f \in A$都有$\mathcal{O}_X(D(f)) = A_f$，并且这些环之间的限制映射保持来自$A$的同态。它在唯一同构意义下是唯一的。特别地，$\Gamma(X, \mathcal{O}_X) = A$。
2. 设$x \in X$是素理想$\mathfrak{p}$对应的点。茎$\mathcal{O}_{X,x}$是$A_{\mathfrak{p}}$。因此，$(X, \mathcal{O}_X)$是局部环空间，它的剩余域和值与@def:aff-residue-field中的相同。
:::

::: proof
1. 基本开集构成一个对有限交封闭的基$\mathcal{B}$。在$\mathcal{B}$上，我们有@eq:aff-values的环$\mathcal{O}(U)$，以及它们的限制映射。由@thm:lrs-basis可知，只需证明这是$\mathcal{B}$上按@def:lrs-basis-sheaf意义定义的环层。

*化为有限覆盖。* 每个$D(f)$都是准紧的。因此，每个$\mathcal{B}$中元素由$\mathcal{B}$中的元素构成的覆盖都有有限子覆盖，且由@prop:lrs-finite-covers可知，我们只需检验有限覆盖即可。

*有限覆盖。* 设$D(f) = D(f_1) \cup \dots \cup D(f_n)$。包含所有$f_i$的素理想也包含$f$。因此$f$属于$(f_1, \dots, f_n)$的根式（@cor:prsp-radical-primes），于是有$f^r = \sum_i d_i f_i$，其中$r \ge 1$且$d_i \in A$。在$A_f$中这给出$1 = \sum_i (d_i/f^r) f_i$，所以各个$f_i$的像生成$A_f$的单位理想。我们对环$A_f$、它的模$A_f$以及这些像应用@thm:aff-exact。$A_f$在$f_i$处的局部化是$A_{f f_i}$，而它等于$\mathcal{O}(D(f f_i)) = \mathcal{O}(D(f_i))$，因为$D(f_i) \subseteq D(f)$。同理，在$f_i f_j$处的局部化是$\mathcal{O}(D(f_i) \cap D(f_j))$。这些等同与来自$A$的同态相容，因此序列中的映射来自限制映射。于是正合序列@eq:aff-exact说明：一族函数$s_i \in \mathcal{O}(D(f_i))$若在重叠部分上的限制相同，就恰好来自$\mathcal{O}(D(f))$中的一个函数。这正是$\mathcal{B}$上层条件。情形$n = 0$对应$D(f) = \varnothing$的空覆盖，此时$f$是幂零元，且$A_f = 0$只有一个元素。

2. 由@thm:lrs-basis可知，点$x$处的茎是环$A_f$连同映射$f \notin \mathfrak{p}$的余极限。每个这样的$f$都是$A_{\mathfrak{p}}$中的单位，因此有与限制相容的同态$A_f \to A_{\mathfrak{p}}$，它们给出同态$\mathcal{O}_{X,x} \to A_{\mathfrak{p}}$。它是满射，因为$a/s$且$s \notin \mathfrak{p}$来自$A_s$。它是单射：若$a/f^n$映到$0$，则$sa = 0$对某个$s \notin \mathfrak{p}$成立。所以$a/f^n$在$A_{sf}$中等于$0$，且$D(sf)$包含$x$。因此，点$x$处的芽是$0$。

环$A_{\mathfrak{p}}$是局部环，其极大理想为$\mathfrak{p}A_{\mathfrak{p}}$（@prop:lclz-local）。其剩余域为$\kappa(x)$，$f \in A$的芽在其中的类为$f(x)$。
:::

同样的证明对模也适用。把$\mathcal{O}(U)$换成$M(U)$，就得到$X$上的阿贝尔群层，它在集合$D(f)$上的取值为$M_f$，茎为$M_{\mathfrak{p}}$。对于仿射簇的环，方程$\Gamma(X, \mathcal{O}_X) = A$是 G7 中的@thm:mrat-affine-regular：在每一点都正则的函数是多项式。

::: definition def:aff-affine-scheme (结构层与仿射概形)
@thm:aff-structure-sheaf的层$\mathcal{O}_X$是**谱的结构层**$X = \operatorname{Spec} A$。从现在起，$\operatorname{Spec} A$表示局部环空间$(\operatorname{Spec} A, \mathcal{O}_{\operatorname{Spec} A})$。**仿射方案**是与某个环$A$的$\operatorname{Spec} A$同构的局部环空间。*仿射方案的态射*是局部环空间的态射。
:::

::: lean def:aff-affine-scheme
:::

零环给出空集，其唯一的函数环是零环。因此，带有这个环的空集是一个仿射方案，$\operatorname{Spec} 0 = \varnothing$。域$k$给出一个点，其环为$k$。同构的域给出同构的方案，但$\operatorname{Spec}\mathbb{Q}$和$\operatorname{Spec}\mathbb{R}$不同，尽管它们都只有一个点。

::: proposition prop:aff-basic-affine (基本开集是仿射的)
设$X = \operatorname{Spec} A$和$f \in A$。开子空间$(D(f), \mathcal{O}_X|_{D(f)})$同构于$\operatorname{Spec} A_f$。
:::

::: proof
沿$A \to A_f$的收缩是从$\operatorname{Spec} A_f$到不包含$f$的素理想集合（@thm:lclz-prime-correspondence）的双射，该集合就是$D(f)$。它是连续的（@prop:prsp-functorial）。$a/f^n$在$\operatorname{Spec} A_f$中的基本开集等于$a/1$的基本开集，因为$f$是单位，其像是$D(a) \cap D(f) = D(af)$，是开集。因此，这个双射是同胚。

满足$D(g) \subseteq D(f)$的集合$D(g)$构成$D(f)$的一个基，且在交运算下封闭。两个层在这个基上的取值分别是$\mathcal{O}_X(D(g)) = A_g$和$(A_f)_g = A_{fg}$。由于$D(fg) = D(g)$，由@lem:aff-canonical可知它们标准同构，且这些同构与限制相容。由@thm:lrs-basis可知，这两个层同构。
:::

::: lean prop:aff-basic-affine
:::

::: pitfall pit:aff-section-formula (定义在开集上的函数不必是分式。)
在$D(f)$上，每个函数都是单个分数$a/f^n$。在另一个开集$U$上，函数是$U$由基本开集构成的覆盖上的一族分数，且在重叠部分相等。因此，在用分数描述$\mathcal{O}_X(U)$之前，先找一个覆盖。@prop:aff-punctured就是一个例子。
:::

::: check chk:aff-structure-sheaf
1. 对于哪些$n$，$D(n) = D(12)$属于$\operatorname{Spec}\mathbb{Z}$？把$5/18$写成分母为$12$的幂的分数。
2. 求$X = \operatorname{Spec}\mathbb{Z}/12$对应的环$\mathcal{O}_X(D(2))$和$\mathcal{O}_X(D(3))$。验证$\mathbb{Z}/12$是它们的乘积。
3. 分数$a_1/4$和$a_2/9$作为有理数相等。求它们所共同表示的整数的公式。
4. 在@thm:aff-exact的证明中，取$f_1 = 2$属于$\mathbb{Z}$且$n = 1$时，哪一部分失效？
:::
