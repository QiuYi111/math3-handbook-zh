---
title: 仿射代数的维数
---

对于仿射整环，由素理想链定义的维数（第1章）等于其分式域的超越次数（A5）。在本节中，$A = k[a_1, \dots, a_n]$是域$k$上的仿射整环，$K = k(a_1, \dots, a_n)$是它的分式域。由A5，@thm:aclo-degree-invariant，其中某些$a_i$构成$K$在$k$上的超越基。所以$d = \operatorname{trdeg}_k K$至多为$n$。

## 两个引理

::: lemma lem:nlst-dimension-drop (超越次数下降)
设$A$是$k$上的仿射整环，$\mathfrak{p} \neq (0)$是$A$的一个素理想。与$A$的分式域相比，$A/\mathfrak{p}$的分式域在$k$上的超越次数更小。
:::

::: proof
设$d$和$e$分别是$A$和$A/\mathfrak{p}$的超越次数。选取$g_1, \dots, g_e \in A$，使其模$\mathfrak{p}$的类构成$A/\mathfrak{p}$的超越基。$g_1, \dots, g_e$在$A$中的多项式关系给出它们的类之间的同一关系。因此$g_1, \dots, g_e$在$k$上代数无关，且$e \leq d$。

假设$e = d$。则$g_1, \dots, g_d$构成$K$在$k$上的超越基。取$h \in \mathfrak{p}$，满足$h \neq 0$。它在$k(g_1, \dots, g_d)$上代数。去分母后得到关系
$$ c_0 + c_1 h + \dots + c_s h^s = 0 , \qquad c_i \in k[g_1, \dots, g_d] , $$
其中$c_s \neq 0$。选取$s$尽可能小的一项。则$s \geq 1$。又$c_0 \neq 0$，否则可在整环$A$中除以$h$。模$\mathfrak{p}$后，该关系表明$c_0$的类是$0$。但$c_0$是$g_1, \dots, g_d$中的非零多项式，而它们的类代数无关，矛盾。所以$e < d$。
:::

::: lean lem:nlst-dimension-drop
:::

::: lemma lem:nlst-height-one (高度为1的素理想)
设$A$是定义在$k$上的仿射整环，其分式域相对于$k$的超越次数为$d$。设$\mathfrak{p}$是高度为$1$的素理想。则$A/\mathfrak{p}$的分式域相对于$k$的超越次数为$d - 1$。
:::

::: proof
由@prop:nlst-finite-field-normalization知，$A$是多项式环$P = k[y_1, \dots, y_r]$上的有限代数。由于$K$在$k(y_1, \dots, y_r)$上代数，故$r = d$。令$\mathfrak{q} = \mathfrak{p} \cap P$。

我们先证明$\mathfrak{q}$的高度为$1$。若$\mathfrak{q} = (0)$，则$(0)$和$\mathfrak{p}$都位于$(0)$之上，这被@prop:intx-incomparability排除。假设存在$\mathfrak{q}'$是$P$的素理想，满足$(0) \subsetneq \mathfrak{q}' \subsetneq \mathfrak{q}$。环$P$是唯一分解整环（A4，@cor:pring-z-ufd），因此由@prop:intx-ufd-normal知它是整闭的。由@thm:intx-going-down知，存在$A$的素理想$\mathfrak{p}' \subsetneq \mathfrak{p}$，满足$\mathfrak{p}' \cap P = \mathfrak{q}'$。于是$\mathfrak{p}' \neq (0)$，这与$\mathfrak{p}$的高度为$1$矛盾。

素理想$\mathfrak{q}$包含一个非零多项式，从而包含它的一个不可约因子$f$。理想$(f)$是$\mathfrak{q}$中的非零素理想，所以$\mathfrak{q} = (f)$。多项式$f$不是常数。不妨设它含有$y_d$。$f$的非零倍式在$y_d$中次数为正，因此$y_1, \dots, y_{d-1}$中没有非零多项式属于$(f)$。于是$y_1, \dots, y_{d-1}$在$P/\mathfrak{q}$中的类代数无关。$P/\mathfrak{q}$的超越次数至少为$d - 1$，而由@lem:nlst-dimension-drop知它小于$d$。最后，$A/\mathfrak{p}$在$P/\mathfrak{q}$上整，所以它的分式域是$P/\mathfrak{q}$分式域的代数扩张，超越次数相同。
:::

::: lean lem:nlst-height-one
:::

## 定理

一个素理想链如果无法在其内部或端点添加更多的素理想，则称为极大链。在整环中，一个极大链从$(0)$开始，以一个极大理想结束。

::: theorem thm:nlst-dimension (仿射整环的维数)
设$A$是域$k$上的仿射整环，$K$为其分式域。则
$$ \dim A = \operatorname{trdeg}_k K , $$
且$A$的每条极大素理想链都具有这个长度。
:::

::: proof
设$d = \operatorname{trdeg}_k K$，并设$\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_m$是$A$的一条素理想链。把@lem:nlst-dimension-drop应用于仿射整环$A/\mathfrak{p}_i$，得到$A/\mathfrak{p}_0, \dots, A/\mathfrak{p}_m$的超越次数严格下降。这些超越次数是介于$0$与$d$之间的整数。所以$m \leq d$。特别地，每条素理想链都可以延拓成一条极大链。

设链是最大的。我们对$d$进行归纳证明$m = d$。若$d = 0$，则$A$是域$k$上的代数元，故为积分元。因此$A$是域，由@prop:intx-field知，且$m = 0$。令$d \geq 1$。我们有$\mathfrak{p}_0 = (0)$。若$m = 0$，则$(0)$是极大理想，且$A$是域。由@thm:nlst-zariski知其是$k$的有限扩张，故$d = 0$，矛盾。所以$m \geq 1$，且$\mathfrak{p}_1$的高为$1$，因为没有素理想严格位于$(0)$与$\mathfrak{p}_1$之间。由@lem:nlst-height-one知，仿射整环$A/\mathfrak{p}_1$的超越度为$d - 1$。素理想$\mathfrak{p}_1/\mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_m/\mathfrak{p}_1$构成其一个最长链。由归纳法得$m - 1 = d - 1$。
:::

::: lean thm:nlst-dimension
:::

对于代数闭域上的不可约簇$X$，$\dim k[X]$是$X$上代数无关函数的最大个数。

::: corollary cor:nlst-polynomial-dimension (多项式环的维数)
设$k$为一个域，$P = k[x_1, \dots, x_n]$。

1. $\dim P = n$，且$P$的每个极大理想的高度都是$n$。
2. 在$P$中高度为$1$的素理想，就是$(f)$（其中$f$不可约）以及$f$的情形；后一种情形有$\dim P/(f) = n - 1$。
3. 若域$k$上的仿射代数$A \neq 0$对多项式环$k[y_1, \dots, y_d]$是有限模，则$\dim A = d$。特别地，$d$只依赖于$A$；若$A$由$n$个元素生成，则$\dim A \leq n$。
:::

::: proof
1. 域$k(x_1, \dots, x_n)$以$x_1, \dots, x_n$为超越基。从$(0)$到极大理想$\mathfrak{m}$、长度最大的素理想链是$P$的一条极大链，所以它的长度是$n$。
2. 设$\mathfrak{p}$的高度为$1$。它包含一个不可约多项式$f$，且$(0) \subsetneq (f) \subseteq \mathfrak{p}$中$(f)$是素理想。所以$\mathfrak{p} = (f)$。反之，设$f$不可约，设$\mathfrak{q}$是满足$(0) \neq \mathfrak{q} \subseteq (f)$的素理想。那么$\mathfrak{q}$包含一个不可约多项式$g$，且$f$整除$g$。所以$(g) = (f)$，从而$\mathfrak{q} = (f)$。由@lem:nlst-height-one和该定理可得$P/(f)$的维数。
3. 由 @cor:intx-dimension、$\dim A = \dim k[y_1, \dots, y_d]$，即由第1部分可知为 $d$。由 @prop:nlst-finite-field-normalization 可知，存在某个 $d$ 至多为 $n$。
:::

::: lean cor:nlst-polynomial-dimension
:::

@fig:nlst-chain画出了链@eq:prsp-poly-chain（对应$n = 3$），变量顺序为$z$、$y$、$x$。

::: figure fig:nlst-chain {fig=a7-nlst-chain width=0.8}
$k[x, y, z]$中的一条极大素理想链及其对应的簇。素理想$(0) \subsetneq (z) \subsetneq (y, z) \subsetneq (x, y, z)$逐步增大，簇则从三维空间依次缩小为平面、直线，最后缩成一个点。这条链的长度为$3$。
:::

::: example ex:nlst-plane-primes ($k[x, y]$的所有素理想)
由推论知，$k[x, y]$的素理想高度为$0$、$1$或$2$。高度为$0$和$1$的，是$(0)$以及$(f)$（其中$f$不可约）。高度为$2$的素理想都是极大理想，因为$\dim k[x, y] = 2$。若$k$是代数闭域，它就是点$(a, b)$所对应的$(x - a, y - b)$。所以@fig:prsp-spec-plane给出了$\operatorname{Spec} k[x, y]$的所有点，正如第1章所说。它们是平面、不可约曲线以及闭点。
:::

## 两个素理想之间的链

::: proposition prop:nlst-catenary (仿射域中的链)
设$A$是域上的仿射域。

1. 对$\mathfrak{p}$是$A$的每个素理想，
$$ \operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A . $$ {#eq:nlst-height-dim}
2. 设$\mathfrak{p} \subseteq \mathfrak{q}$是一对素理想。从$\mathfrak{p}$到$\mathfrak{q}$、不能再添加素理想的每条素理想链，长度都是$\dim A/\mathfrak{p} - \dim A/\mathfrak{q}$。
:::

::: proof
我们先证明第2部分。设$s$为从$\mathfrak{p}$到$\mathfrak{q}$这样的链的长度。继续延长这条链，从$\mathfrak{q}$延伸到一个极大理想，且不能再添加其他素理想。模$\mathfrak{q}$来看，新增部分是$A/\mathfrak{q}$的一个极大链，因此由@thm:nlst-dimension可知其长度为$\dim A/\mathfrak{q}$。模$\mathfrak{p}$来看，整个链是$A/\mathfrak{p}$的一个极大链，长度为$\dim A/\mathfrak{p}$。所以$s = \dim A/\mathfrak{p} - \dim A/\mathfrak{q}$。

对于第1部分，取一条从$(0)$到$\mathfrak{p}$的链，其长度为$\operatorname{ht}\mathfrak{p}$。它不能再添加素理想，所以由第2部分得$\operatorname{ht}\mathfrak{p} = \dim A - \dim A/\mathfrak{p}$。
:::

::: lean prop:nlst-catenary
:::

如果环中任意两个给定素理想之间的所有素理想链都有相同的有限长度，就称这个环是*链环*。该命题把仿射整环的不等式@eq:prsp-height-dim变成了等式。

整环这一条件很重要。平面与一条直线组成的环$k[x, y, z]/(xy, xz)$有长度为$2$和$1$的极大链，而@eq:nlst-height-dim在直线上位于平面之外的点处不成立（见@exr:nlst-plane-line）。

对仿射代数$A$的理想$I$，有$\dim A/I \leq \dim A$，因为$A/I$的素理想就是$A$的素理想。由推论的3部分，仿射代数$A \neq 0$的维数为$0$，当且仅当它是$k$上的有限代数。

::: check chk:nlst-dimension
1. $k[x, y, z]/(xz - y^2)$的维数是多少？写出它的一条极大素理想链，使其以$(0)$开始并包含$(x, y)$的类。
2. 设不可约簇$X \subseteq \mathbb{C}^3$满足$\dim \mathbb{C}[X] = 0$。那么$X$是什么？
3. 设$A$是维数为$5$的仿射整环，$\mathfrak{p}$是高度为$2$的素理想。$A/\mathfrak{p}$中的极大素理想链有多长？
:::
