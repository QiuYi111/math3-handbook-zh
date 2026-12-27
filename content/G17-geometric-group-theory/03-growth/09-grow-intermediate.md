---
title: 多项式与指数之间
---

1968年，米尔诺提出：是否存在介于多项式增长与指数增长之间的增长类型？1983年，格里戈丘克找到了第一批例子[@grigorchuk1985]。本节只需用到3.1节和3.2节。

::: definition def:grow-intermediate (中间增长)
一个有限生成群若是亚指数增长但不是多项式增长，就称它具有**中间增长**。
:::

## 二叉树上的四个映射

二叉树的顶点是$0$和$1$中所有有限词。词$w$的下面是$w0$和$w1$。我们定义词集到自身的四个映射$a, b, c, d$。它们都固定空词，并且对每个词$w$

$$ \begin{aligned} a(0w) &= 1w , & b(0w) &= 0\,a(w) , & c(0w) &= 0\,a(w) , & d(0w) &= 0w , \\ a(1w) &= 0w , & b(1w) &= 1\,c(w) , & c(1w) &= 1\,d(w) , & d(1w) &= 1\,b(w) . \end{aligned} $$ {#eq:grow-four-maps}

所以$a$交换树的两半，而$b$、$c$、$d$由彼此在下一层的定义确定（@fig:grow-tree）。对词的长度作归纳得$a^2 = b^2 = c^2 = d^2 = 1$。因此这些映射是双射。它们保持词的长度和词的开始部分，所以是树的自同构。**格里戈丘克群**$\mathfrak{G}$就是由它们生成的群。

::: figure fig:grow-tree {fig=g17-grow-tree width=1.0}
群$\mathfrak{G}$在二叉树上的生成元。（a）$a$交换两半。（b）$b$、$c$和$d$保持右枝$1, 11, 111, \dots$。顶点上的字母表示该映射交换这个顶点下方的两半。在左枝上，$b$的图案为$a, a, 1$，$c$的图案为$a, 1, a$，$d$的图案为$1, a, a$，并且每个图案都重复出现。
:::

设$\mathrm{St}$是保持$0$和$1$的元素构成的子群。$\mathrm{St}$中的元素通过映射$g_0$作用在词$0w$上，通过映射$g_1$作用在词$1w$上。我们记$g = (g_0, g_1)$。那么两部分的乘积分别计算，并且
$$ b = (a, c) , \quad c = (a, d) , \quad d = (1, b) , \quad aba = (c, a) , \quad aca = (d, a) , \quad ada = (b, 1) , $$ {#eq:grow-parts}
因为用$a$共轭会交换这两部分。生成元乘积属于$\mathrm{St}$，当且仅当其中有偶数个字母$a$。所以$\mathrm{St}$的指数是$2$，并且它由@eq:grow-parts中的六个元素生成。因此$g_0, g_1 \in \mathfrak{G}$。

乘积$bc = (1, cd)$、$cd = (a, db)$和$db = (a, bc)$通过对层数作归纳表明$bc = d$、$cd = b$和$db = c$。所以$1, b, c, d$构成四元群。在一个词中，来自$\{ b, c, d \}$的两个相邻字母可以换成一个字母，也可以什么都不留。因此每个元素都有一个最短的词，其中$a$和来自$\{ b, c, d \}$的字母交替出现。我们称这样的词为*简化词*，而$|g|$是（关于生成集$\{ a, b, c, d \}$）的长度。

::: example ex:grow-orders (三个阶)
我们有$(ad)^2 = ada \cdot d = (b, 1)(1, b) = (b, b)$，所以$ad$的阶是$4$。然后$(ac)^2 = aca \cdot c = (da, ad)$，且$ac$的阶是$8$。最后$(ab)^2 = aba \cdot b = (ca, ac)$，且$ab$的阶是$16$。
:::

::: theorem thm:grow-grigorchuk (格里戈里奇克群)
1. $\mathfrak{G}$是无限的。
2. $\mathfrak{G}$的每一个元素的阶都是$2$的幂。
3. $\mathfrak{G}$和$\mathfrak{G} \times \mathfrak{G}$是可公度的。
:::

::: proof
*1.* @eq:grow-parts中各式的第一部分是$a$、$a$、$1$、$c$、$d$和$b$。所以$g \mapsto g_0$把指数为$2$的子群$\mathrm{St}$满射到$\mathfrak{G}$上。对有限群来说，这是不可能的。

*2.* 我们对$|g|$作归纳。当$|g| \leq 1$时，阶为$1$或$2$。设$|g| \geq 2$，并取$g$的一个最短简化词。若它的长度是奇数，则首字母和末字母要么都是$a$，要么都属于$\{ b, c, d \}$。用首字母共轭，就得到一个同阶但更短的元素。因此设其长度为$2m$。必要时用$a$共轭后，或者有$g = au_1au_2 \cdots au_m$且$u_i \in \{ b, c, d \}$，或者$g$变短。

设$m$为偶数。那么$g = (au_1a)u_2(au_3a)u_4 \cdots$在$\mathrm{St}$中。$m$个因子各给每一部分至多一个字母，所以$|g_0|, |g_1| \leq m < 2m$。$g$的阶是$g_0$和$g_1$的阶中较大的一个，而这两个阶都是$2$的幂。

设$m$为奇数。则$g^2$属于$\mathrm{St}$，是$2m$个因子$au_ia$和$u_i$的乘积。每个$u_i$在两种形式中各出现一次。所以$g^2$的各部分是长度至多为$2m$的词。如果某个$u_i = d$，那么每个部分各有一个因子按$d = (1, b)$和$ada = (b, 1)$变成$1$。各部分的长度都小于$2m$，命题得证。如果没有$u_i$是$d$，而有某个$u_i$是$c$，那么每个部分都是长度为$2m$的词，其中$a$与其他字母交替出现，且含$d$。所以它要么短于$2m$，要么在$a$的共轭下属于前一种情形中的元素。无论哪种情形，它的阶都是$2$的幂。如果所有$u_i$都是$b$，那么$g = (ab)^m$，并且$g^{16} = 1$。

*3.* 设$B$是$\mathfrak{G}$中由$b$的共轭生成的正规子群。在$\mathfrak{G}/B$中，有$c = d$，因此该群由$a$和$d$的像生成，满足$a^2 = d^2 = (ad)^4 = 1$。它至多有$8$个元素。设$\psi(g) = (g_0, g_1)$是从$\mathrm{St}$到$\mathfrak{G} \times \mathfrak{G}$的单射同态。设$h \in \mathfrak{G}$。由于$g \mapsto g_1$也是满射，存在$g \in \mathrm{St}$使$g_1 = h$，且$gdg^{-1} = (1, hbh^{-1})$。所以$\psi(\mathrm{St})$包含$1 \times B$，同理可得$B \times 1$。群$B \times B$在$\mathfrak{G} \times \mathfrak{G}$中的指数至多为$64$。因此$\psi(\mathrm{St})$的指数有限，且它同构于$\mathfrak{G}$中指数为$2$的子群$\mathrm{St}$。
:::

所以$\mathfrak{G}$是一个有限生成的无限群，其中每个元素的阶都是有限的。

## 增长

一个$\mathrm{St}$的元素包含两部分，这两部分加起来不超过该元素本身，最多到$1$。如果我们连续分割三次，就获得一个因子。

::: lemma lem:grow-contraction (压缩)
设$g \in \mathfrak{G}$保留$8$中的长度$3$的$v$词，并设$g_v$为它们下方$g$中的$8$个部分。那么
$$ \sum_{|v| = 3} |g_v| \leq \frac34 |g| + 7 . $$ {#eq:grow-contraction}
:::

::: proof
对于一个词$w$在$a, b, c, d$中，设$|w|$为其长度，$|w|_b$、$|w|_c$、$|w|_d$分别为其中字母$b$、$c$、$d$的个数。设
$$ F_1(w) = |w| - \tfrac12 |w|_d , \qquad F_2(w) = |w| - \tfrac12 |w|_c - \tfrac12 |w|_d . $$
如果我们简化一个词，这两个数值都不会变大。如果删除$uu$，长度减少$2$，其他项的变化最多为$1$。如果从$\{ b, c, d \}$中选取两个不同的字母变成第三个字母，长度减少$1$，包含$\frac12$的项最多变化$1$：最坏情况下$cd$变为$b$。

设$w$是$\mathrm{St}$中一个元素的约化词，包含$m$个来自$\{ b, c, d \}$的字母。则$m \leq \frac12(|w| + 1)$。将$w$写成因子$u$与$aua$的乘积，并令$w_0$和$w_1$分别为两部分在@eq:grow-parts下的未约化词。字母$b$出现在$w$中时，产生字母$a, c$；字母$c$产生$a, d$；而字母$d$仅产生$b$。所以
$$ \begin{aligned} |w_0| + |w_1| &= 2m - |w|_d &&\leq F_1(w) + 1 , \\ F_1(w_0) + F_1(w_1) &= 2m - |w|_d - \tfrac12 |w|_c &&\leq F_2(w) + 1 , \\ F_2(w_0) + F_2(w_1) &= 2m - |w|_d - \tfrac12 |w|_c - \tfrac12 |w|_b = \tfrac32 m - \tfrac12 |w|_d &&\leq \tfrac34 (|w| + 1) . \end{aligned} $$
从$g$的一个最短约化词开始。对它做分割，再约化各部分，如此重复三次。第一层各词的$F_2$之和至多为$\frac34(|g| + 1)$。第二层四个词的$F_1$之和至多为这个数加$2$。第三层八个词的长度之和至多为这个数加$4$。合起来为$\frac34|g| + 6\frac34$。
:::

::: theorem thm:grow-intermediate (兰兰群的增长)
$\mathfrak{G}$具有中间增长。更确切地说，$\lim b(n)^{1/n} = 1$，且存在$\alpha, c > 0$满足$b(n) \geq 2^{cn^\alpha}$，对所有充分大的$n$成立。
:::

::: proof
上界。设$\omega$为速率，$\epsilon > 0$。存在$C$，满足$b(n) \leq C(\omega + \epsilon)^n$，对所有$n \geq 0$成立。所有长度为$3$的词的元素构成一个子群$\mathrm{St}_3$，其指数为有限值$M$。选取其右陪集的代表元，并令$\rho$为其最长长度。每个$g \in B(n)$可表示为$g = hk$与$h \in \mathrm{St}_3$，其中$k$是代表元，且$|h| \leq n + \rho$。元素$h$由其$8$部分决定。根据@lem:grow-contraction，这些部分的长度之和$l_1, \dots, l_8$至多为$L = \frac34(n + \rho) + 7$。长度的选择最多有$(L + 1)^8$种，对于每种长度选择，部分的选择最多有$b(l_1) \cdots b(l_8) \leq C^8 (\omega + \epsilon)^L$种。所以
$$ b(n) \leq M \, (L + 1)^8 \, C^8 \, (\omega + \epsilon)^L . $$
取$n$次方根，并令$n \to \infty$。我们得到对每个$\epsilon > 0$成立的$\omega \leq (\omega + \epsilon)^{3/4}$，因此$\omega \leq \omega^{3/4}$。由$\omega \geq 1$可得$\omega = 1$。

*下界。* 由@thm:grow-grigorchuk和@prop:grow-invariant可知，群$\mathfrak{G}$与$\mathfrak{G} \times \mathfrak{G}$的增长类型相同。在$\mathfrak{G} \times \mathfrak{G}$中，以$(s, 1)$和$(1, s)$为生成元、半径为$2n$的球包含$B(n) \times B(n)$。因此存在整数$K \geq 2$，使得
$$ b(n)^2 \leq K \, b(Kn) \qquad \text{for all } n \geq 1 . $$ {#eq:grow-square}
设$\beta(n) = b(n)/K$。则$\beta(Kn) \geq \beta(n)^2$。由于$\mathfrak{G}$是无限的，存在$n_0$满足$\beta(n_0) \geq 2$。用归纳法得$\beta(K^in_0) \geq 2^{2^i}$。对$n \geq n_0$，令$i$为满足$K^in_0 \leq n < K^{i+1}n_0$的整数，令$\alpha = \log 2/\log K$。则$b(n) \geq 2^{2^i}$且$2^i = (K^i)^\alpha > (n/(Kn_0))^\alpha$。这就是$c = (Kn_0)^{-\alpha}$时的界。当$n$充分大时，它大于每个$Cn^d$。
:::

由@thm:grow-milnor-wolf可知，增长速度为中间级的群不是虚可解的。@fig:grow-grigorchuk将$\mathfrak{G}$与另外两个群进行比较。

::: figure fig:grow-grigorchuk {fig=g17-grow-grigorchuk width=1.0}
$\log_2 b(n)$的数值对应$1 \leq n \leq 16$。（a）在$\log_2 n$上，幂函数是一条直线，$\mathfrak{G}$与$L_2$的点向上弯曲。（b）在$n$上，指数函数是一条直线，$L_2$的点趋近于斜率为$\log_2 \varphi = 0.694$的直线，而$\mathfrak{G}$的步长整体上变小。
:::

## 字问题

@eq:grow-parts给出了检验$w = 1$的快速方法，无需列出关系。

::: algorithm alg:grow-grigorchuk (格里戈里奇克群中的字问题)
*输入：*$a, b, c, d$中的一个词$w$。*输出：*$w = 1$是否在$\mathfrak{G}$中。

1. 约化$w$。若$w$为空，返回yes。若$w$只有一个字母，或$a$的个数为奇数，返回no。
2. 计算两个部分的词$w_0$和$w_1$。若算法对两者都返回yes，就返回yes。
:::

算法一定终止，因为当$|w| \geq 2$时，每部分至多有$\frac12(|w| + 1) < |w|$个字母。大约有$\log_2 |w|$层。

```go file=examples/G17/growth/grigorchuk.go region=word
// IsOne says whether the word w in a, b, c, d is 1 in Grigorchuk's group.
func IsOne(w string) bool {
    w = Reduce(w)
    if len(w) < 2 {
        return w == ""
    }
    odd, w0, w1 := Split(w)
    return odd == 0 && IsOne(w0) && IsOne(w1)
}
```

在@alg:grow-spheres中，球面上的每个元素都需要一个名称，用来代替标准形。这个名称是一个三元组的编号：字母$a$的奇偶性，以及两个部分的名称。最初的几个球面分别有$1, 4, 6, 12, 17, 28, 40, 68, 95, 156$个元素。

## 已知的结果

有四个结果超出了本章内容，我们不加证明地陈述它们。

- *$\mathfrak{G}$的指数。* 设$\lambda_0$是$X^3 - X^2 - 2X - 4$的正根。则当$n \to \infty$时，$\frac{\log \log b(n)}{\log n}$收敛于$\frac{\log 2}{\log \lambda_0} = 0.7674$[@erschlerzheng2020]。我们的证明得到较小的指数，@exr:grow-square-root把它改进为$\frac12$。
- *间隙猜想。* 格里戈里奇克问：增长类型严格低于$e^{\sqrt n}$的群是否总有多项式增长[@grigorchuk2014]？截至2026年12月，我们既没有证明，也没有反例。
- *格罗莫夫定理的有限形式。* 存在数$C$，具有以下性质：若某个球对某个$R > \exp(\exp(Cd^C))$满足$b(R) \leq R^d$，则$G$是虚幂零的[@shalomtao2010]。
- *近似群。* 布雷亚尔、格林和陶刻画了群中满足$E = E^{-1}$的有限集$1 \in E$，对它们，$E \cdot E$可被有界个数的$E$的平移覆盖。他们的结果给出了格罗莫夫定理的一个新证明[@breuillardgreentao2012]。

::: check chk:grow-intermediate
1. 计算 $b(110)$、$a(b(010))$ 和 $abab$的部分。
2. 证明$(ad)^4 = 1$@alg:grow-grigorchuk。
3. 当$g = b$、$g = d$、$g = abab$时，$|g_0| + |g_1|$分别取什么值？为什么只分割一次不能得到小于$1$的因子？
:::
