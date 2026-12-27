---
title: 少数交集大小
---

## 两个定理，一个证明

在@thm:ldim-fisher中，两个集合的交集只有一个大小。现在我们允许$s$种大小，且所有成员具有相同的大小$k$。第六章的@thm:sset-ekr属于这一类型：其中禁止大小0，且允许所有大小$1, \dots, k - 1$。如果我们只知道$s$这个数值，它对这个族有什么说明？

::: theorem thm:ldim-ray-chaudhuri-wilson (雷-查乌迪-威尔逊)
设$0 \le k \le n$，设$L \subseteq \{0, 1, \dots, k - 1\}$是由$s$个整数组成的集合，并设$\mathcal{F}$是由$[n]$的$k$元子集构成的族，使得对$\mathcal{F}$中所有$A \ne B$都有$\lvert A \cap B \rvert \in L$。那么$\lvert \mathcal{F} \rvert \le \binom{n}{s}$。
:::

这是**雷-乔德里-威尔逊定理**[@raychaudhuri1975]。对于$L = \{0, \dots, k - 1\}$，我们有$s = k$，所有$k$集的家族达到了这个界限。下一个定理将整数替换为模素数的剩余类。它是**弗兰克尔-威尔逊定理**[@franklwilson1981]。

::: theorem thm:ldim-frankl-wilson (弗兰克尔-威尔逊)
设$p$为素数，设$0 \le k \le n$，且设$L$为模$p$的$s$个剩余类的集合，使得$s \le k$成立，且$k$的剩余类不在$L$中。设$\mathcal{F}$为$[n]$的$k$元子集族，使得对所有$\mathcal{F}$中的$A \ne B$，$\lvert A \cap B \rvert$的剩余类在$L$中。则$\lvert \mathcal{F} \rvert \le \binom{n}{s}$。
:::

第二个定理中允许的尺寸数量可能很大，尽管$s \le p - 1$很小。对于$p = 3$和$k = 8$，允许的尺寸是$0, 1, 3, 4, 6, 7$，其上界为$\binom{n}{2}$。

两者都使用一个计数包含关系的矩阵。设 $\mathcal{F}$ 是 $k$ 的一个 $[n]$-子集族。对于 $0 \le i \le k$，其*包含矩阵* $N_i$ 每行对应一个 $I \in \binom{[n]}{i}$，每列对应一个 $A \in \mathcal{F}$。若 $I \subseteq A$，则对应位置为 1，否则为 0。因此 $N_0$ 是一行全为 1 的行，而 $N_1$ 的每一列是各成员的包含向量。所有元素均为整数，我们对所有行在域 $\mathbb{Q}$ 上取秩。

::: lemma lem:ldim-inclusion (关于包含矩阵的两个事实)
设$\mathcal{F}$是$[n]$的$k$-子集族。

1. 对$0 \le i \le k$，$N_i^{\mathsf T} N_i$在$(A, B)$处的元素为$\binom{\lvert A \cap B \rvert}{i}$。
2. 对$0 \le i \le s \le k$，$N_i$的每一行都是$N_s$的若干行的线性组合（系数在$\mathbb{Q}$中）。
:::

::: proof
第1部分中，$(A, B)$处的元素是满足$I \subseteq A$和$I \subseteq B$的$i$元集合$I$的个数。这些是$A \cap B$的$i$元子集。

第2部分中，固定一个$i$集合$I$，并添加属于$s$集合$S \supseteq I$的$N_s$行。在$A$处的和的条目是具有$I \subseteq S \subseteq A$的$s$集合$S$的数量。如果$I \not\subseteq A$，则该值为0；如果$I \subseteq A$，则是选择$S$中其余$s - i$个元素在$A \setminus I$中的方法数，即$\binom{k-i}{s-i}$。因此，该和为$\binom{k-i}{s-i}$乘以$N_i$的第$I$行。由于$i \le s \le k$，该数值至少为1，因此可以在$\mathbb{Q}$中除以它。
:::

::: proof {of=thm:ldim-ray-chaudhuri-wilson}
设$f(x) = \prod_{l \in L} (x - l)$。它是次数为$s$、系数为整数的多项式。我们把它写成二项式系数的组合：

$$ f(x) = \sum_{i=0}^{s} a_i \binom{x}{i} \quad \text{with integers } a_0, \dots, a_s . $$ {#eq:ldim-binomial-basis}

这可以对因子的个数用归纳法证明。空积是$\binom{x}{0}$，且$(x - l) \binom{x}{i} = (i + 1) \binom{x}{i+1} + (i - l) \binom{x}{i}$。

定义$M = \sum_{i=0}^{s} a_i N_i^{\mathsf T} N_i$。这是一个整数方阵，$\mathcal{F}$的每个成员对应一行和一列。由@lem:ldim-inclusion和@eq:ldim-binomial-basis，它在$(A, B)$处的元素为$f(\lvert A \cap B \rvert)$。对$A \ne B$，它为0，因为$\lvert A \cap B \rvert \in L$。对$A = B$，它为$f(k)$，且不为0，因为$k \notin L$。所以$M$是单位矩阵的非零倍数，其秩为$\lvert \mathcal{F} \rvert$。

$M$的每一行都是$N_0, \dots, N_s$中若干行的组合。这里$s \le k$，因为$L$在$\{0, \dots, k - 1\}$中有$s$个元素。由@lem:ldim-inclusion，所有这些行都在$N_s$于$\mathbb{Q}$上的行空间中。所以$\lvert \mathcal{F} \rvert = \operatorname{rank} M \le \operatorname{rank} N_s \le \binom{n}{s}$。
:::

::: proof {of=thm:ldim-frankl-wilson}
对$L$中的每个类，选取代表元$l \in \{0, \dots, p - 1\}$，并像上一个证明那样定义$f$、整数$a_i$和整数矩阵$M$。矩阵$M$在$(A, B)$处的元素仍是$f(\lvert A \cap B \rvert)$。对$A \ne B$，其中一个因子能被$p$整除，所以该元素能被$p$整除。对$A = B$，该元素为$f(k) = \prod_l (k - l)$。没有因子能被$p$整除，而$p$是素数，所以$f(k)$不能被$p$整除。

所以模$p$时，矩阵$M$是单位矩阵的非零倍数，且$\det M$不能被$p$整除。于是作为整数有$\det M \ne 0$，并且$M$在$\mathbb{Q}$上的秩为$\lvert \mathcal{F} \rvert$。最后一步和之前相同：由于$s \le k$已知，$M$在$\mathbb{Q}$上的行空间包含于$N_s$的行空间中，所以$\lvert \mathcal{F} \rvert \le \binom{n}{s}$。
:::

第二个证明用了两个域。素数$p$表明行列式不为0。秩是在$\mathbb{Q}$上取的，在那里可以除以$\binom{k-i}{s-i}$。这个数可能被$p$整除，所以在$\mathbb{F}_p$上第二步可能失败。

::: pitfall pit:ldim-rank-mod-p (不要把秩取得模$p$)
设$\mathcal{F}$为$[5]$中全部10个三元组。矩阵$N_2$有10行10列。它在$\mathbb{Q}$上的秩是10，但在$\mathbb{F}_2$上的秩只有6。条件$s \le k$也是必需的。取$k = 1$、$p = 5$、$L = \{0, 2\}$时，$[2]$中的两个集合$\{1\}$和$\{2\}$是被允许的。此时$s = 2$且$\binom{2}{2} = 1$，所以上界会不成立。
:::

@fig:ldim-intersections展示了同一族三元组在这个证明中的矩阵。

::: figure fig:ldim-intersections {fig=d7-ldim-intersections width=1}
$[5]$中满足$L = \{1, 2\}$的全部10个三元组组成的族。左图：包含矩阵$N_2$。它的行是10个二元子集，列是10个三元组，填满的格子表示1。中图：$N_2^{\mathsf T} N_2$，对角线上元素为3，两个三元组有2个公共元素时元素为1，有1个公共元素时元素为0。右图：组合$M = 2 N_2^{\mathsf T} N_2 - 2 N_1^{\mathsf T} N_1 + 2 N_0^{\mathsf T} N_0$是单位矩阵的2倍，因此其行列式为$2^{10} \ne 0$。
:::

::: example ex:ldim-triples ($[5]$中的所有三元组)
$[5]$中任意两个不同三元组有1个或2个公共元素，因此$L = \{1, 2\}$且$s = 2$。这个上界是$\binom{5}{2} = 10$，并且可以达到。这里$f(x) = (x - 1)(x - 2) = 2 \binom{x}{2} - 2 \binom{x}{1} + 2 \binom{x}{0}$。当$x = 3$时，值为$6 - 6 + 2 = 2$；当$x = 2$时，值为$2 - 4 + 2 = 0$；当$x = 1$时，值为$0 - 2 + 2 = 0$。这些就是@fig:ldim-intersections右边的那些数。
:::

## 界限说明了什么

当$n$很大时，@thm:ldim-ray-chaudhuri-wilson的界的阶是$n^s$，并且不依赖于$k$。一个简单的族说明这个阶可以是正确的。当$L = \{0, 1\}$且$k = 3$时，任意两个三元组至多有1个公共点，每个三元组使用3对元素，且没有一对被使用两次。因此这样的三元组至多有$\frac13 \binom{n}{2}$个，并且对无穷多个$n$，这种规模的三元组系都存在。界$\binom{n}{2}$的阶是正确的，但常数大了3倍。对于其他集合$L$，正确的阶可能小于$n^s$。

等号成立的一个特例是$n = 23$和$k = 7$。在$[23]$中，有253个7元集合，使得其中任意两个都有1个或3个公共元素，且$253 = \binom{23}{2}$。这是参数为$(4, 7, 23)$的斯坦纳系。我们不加证明地陈述这一点[@witt1938; @raychaudhuri1975]。

这些界与第6章的结果相比如何？当$n \ge 2k$时，对具有$L = \{1, \dots, k - 1\}$的族，@thm:sset-ekr给出$\binom{n-1}{k-1}$。本节的定理给出$\binom{n}{k-1}$，这大了$\frac{n}{n-k+1}$倍。因此，在规模取尽整个区间时，较早的定理更好。新界的优势在于，它们接受每一个集合$L$，并且一个素数可以把许多规模归入少数几个同余类。

成员也可能有不同的大小。此时界限为$\sum_{i \le s} \binom{n}{i}$，而@exr:ldim-nonuniform用多项式而非矩阵证明了这一点。对于非素数模数，乘积$\prod_l (k - l)$可能被模数整除，尽管其各个因子均不能。证明在此处失效，界限也变得错误：参见@exr:ldim-mod-six。

::: check chk:ldim-intersections
1. 对于$[n]$中任意两个恰好有2个公共元素的4元集，@thm:ldim-ray-chaudhuri-wilson和@thm:ldim-fisher说明了什么？
2. 设$p = 2$，且设$k$为奇数。$L = \{0\}$给出关于交集的什么规则？界是多少？
3. 对于$L = \{0, 2\}$，将$f(x) = x(x - 2)$写成@eq:ldim-binomial-basis的形式。
:::
