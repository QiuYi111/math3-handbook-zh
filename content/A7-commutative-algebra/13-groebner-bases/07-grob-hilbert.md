---
title: 由初始理想求希尔伯特函数
---

Gröbner 基把关于$I$的问题转化为关于单项式理想$\operatorname{in}(I)$的问题。下面我们来计数。

::: definition def:grob-standard-monomial (标准单项式)
固定一个单项式序，设$I$是$P$的理想。$I$的**标准单项式**是$P$中不在$\operatorname{in}(I)$里的单项式。
:::

::: lean def:grob-standard-monomial
:::

取 Gröbner 基$G$时，这些就是不被任何$\mathrm{LM}(g)$（$g \in G$）整除的单项式。由@prop:grob-unique-remainder，模$I$的每个余式都是标准单项式的线性组合。

若理想可由齐次多项式生成，就称它是齐次的；等价地，它包含其元素的齐次部分（@def:hsam-homogeneous）。此时$P/I$是分次的，其希尔伯特函数$H_{P/I}(d)$是次数为$d$的部分在$k$上的维数。本节用$d$表示次数，因为$n$计的是变量个数。第九章用$n$表示次数。

::: proposition prop:grob-macaulay (标准单项式构成一组基)
固定任意一个单项式序，设$I$是$P$的理想。

1. $I$的标准单项式的类构成$k$-向量空间$P/I$的一组基。
2. 若$I$是齐次的，则对每个$d \ge 0$，$H_{P/I}(d) = H_{P/\operatorname{in}(I)}(d)$。两者都数次数为$d$的标准单项式。
:::

::: proof
*第 1 部分。* 设$f \in P$模$I$的余式为$r$。则$f$与$r$同类，且$r$是标准单项式的组合。所以它们的类张成$P/I$。设$h \ne 0$是系数在$k$中的标准单项式的组合。若$h \in I$，则$\mathrm{LM}(h) \in \operatorname{in}(I)$，但$\mathrm{LM}(h)$是标准的。所以$h \notin I$，这些类线性无关。

*第 2 部分。* 设$f$是次数为$d$的齐次式，余式为$r$；设$r_d$是$r$中次数为$d$的部分。在$f - r \in I$中，次数为$d$的部分是$f - r_d$，它属于$I$，因为$I$是齐次的。$r_d$的每一项都是$r$的项。由@prop:grob-unique-remainder得$r = r_d$。因此，次数为$d$的标准单项式张成$P/I$中次数为$d$的部分；由第 1 部分，它们线性无关。其个数为$H_{P/I}(d)$。单项式理想$\operatorname{in}(I)$之外的单项式构成$P/\operatorname{in}(I)$的一组基（A4，@prop:noeth-standard-basis）。所以次数为$d$时，它们的个数也是$H_{P/\operatorname{in}(I)}(d)$。
:::

::: lean prop:grob-macaulay
:::

顺序不必是有序的：第2部分允许使用字典序。对于阶梯@fig:grob-staircase，第1部分给出$\dim_k P/I = 8$。在第9章中，对同一次数的项进行比较得到了第2部分（@sec:hsam-hilbert）。我们需要知道$I$中所有首项单项式。现在，格罗布纳基可以找出它们。

如果$I$不是齐次的，但顺序是分次的，则有一个较弱的结论。次数不超过$d$的标准单项式构成$P/I$中次数不超过$d$的多项式的像的一个基。于是$f$的余项次数至多为$\deg f$。在字典序下，这可能不成立。对于$k[x, y]$中的$I = (x - y^2)$，次数不超过$1$的标准单项式为$1, y$，但$1, x, y$的类是线性无关的。

## 扭转三次曲线

设$k[x, y, z, w]$中的$I = (f_1, f_2, f_3)$满足
$$ f_1 = y^2 - xz , \qquad f_2 = yz - xw , \qquad f_3 = z^2 - yw , $$
如第9章所述，取$x > y > z > w$的降序词法序（grevlex）。$xz$与$y^2$中幂次最后不同的变量是$z$，其中幂次较小的是$y^2$。因此$\mathrm{LM}(f_1) = y^2$，同理有$\mathrm{LM}(f_2) = yz$与$\mathrm{LM}(f_3) = z^2$。S-多项式为
$$ S(f_1, f_2) = -xz^2 + xyw = -x f_3 , \qquad S(f_2, f_3) = y^2w - xzw = w f_1 , $$
$$ S(f_1, f_3) = y^3w - xz^3 = yw f_1 - xz f_3 . $$
三者都是标准表示。在最后一个表示中，$y^3w$和$xz^3$都不超过$\mathrm{LM}(S(f_1, f_3)) = xz^3$。因此三个生成元构成格罗布纳基，且$\operatorname{in}(I) = (y^2, yz, z^2)$。

标准单项式为$x^a w^b$$x^a y w^b$和$x^a z w^b$。在次数$d$中，第一类有$d + 1$个，其余各类各有$d$个。因此
$$ H_{P/I}(d) = (d + 1) + d + d = 3d + 1 \qquad \text{for all } d \ge 0 , $$ {#eq:grob-cubic-count}
@fig:grob-twisted-cubic给出了计数。

::: figure fig:grob-twisted-cubic {fig=a7-grob-twisted-cubic width=0.85}
左图是$y$和$z$的幂。阴影区域属于$(y^2, yz, z^2)$，位于其外的只有$1$、$y$和$z$。右图是次数$3$的标准单项式。每行包含$1, y, z$乘以$x$或$w$中的一个单项式，因此共有$4 + 3 + 3 = 10$个。
:::

在字典序下，同样的生成元的首项单项式为$xz$、$xw$、$yw$，它们也构成格罗布纳基。因为$S(f_2, f_3) = xz^2 - y^2z = -z f_1$和$S(f_1, f_3) = xz^3 - y^3w = -z^2 f_1 + y^2 f_3$是标准表示，而@chk:grob-hilbert处理了配对$f_1, f_2$。现在，每个标准单项式只含$x, y$，或只含$y, z$，或只含$z, w$。对$d \ge 1$，每一对给出$d + 1$个单项式，而$y^d$和$z^d$被重复计算。因此总数仍是$3(d + 1) - 2 = 3d + 1$。初始理想依赖于顺序，但它的希尔伯特函数不依赖于顺序。

::: algorithm alg:grob-hilbert (用格罗布纳基求希尔伯特函数)
输入：变量个数$n \ge 1$，具有有理系数的齐次多项式`fs`生成理想$I$，各项可任意排序，以及次数$d \ge 0$。输出：$H_{P/I}(d)$，由@prop:grob-macaulay的第2部分和@alg:hsam-monomial的计数得到。

```go file=examples/A7/groebner/groebner.go region=hilbert
// Hilbert returns the dimension in degree d >= 0 of the quotient of the
// polynomial ring in n >= 1 variables by the ideal of the forms fs.
func (o Order) Hilbert(n int, fs []Poly, d int) int {
    var lead []hilbert.Monomial
    for _, g := range o.Reduced(fs) {
        lead = append(lead, g[0].E)
    }
    return hilbert.Function(n, lead, d)
}
```
:::

::: check chk:grob-hilbert
1. 在字典序下，求格罗布纳基$\{x - y, y^2 - 1\}$对应的$\dim_k k[x, y]/(xy - 1, y^2 - 1)$。
2. 设$k[x, y]$中的$f \ne 0$是次数为$e$的齐次多项式。用$\operatorname{in}((f))$求出所有$d$对应的$H_{P/(f)}(d)$。
3. 在字典序下验证$S(f, g)$对$f = xz - y^2$和$g = xw - yz$是否都有标准表示。
:::
