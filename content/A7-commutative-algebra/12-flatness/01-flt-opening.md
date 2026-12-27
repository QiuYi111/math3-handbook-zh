---
title: 不发生跳变的族
---

本章中，环都是交换环，且$1$，$k$是域。允许零环。一个$A$-模$M$是平坦的，当且仅当每个$A$-模的单射映射$N' \to N$都诱导单射$N' \otimes_A M \to N \otimes_A M$（A6，@def:injf-flat）。由于张量积是右正合的，此时$- \otimes_A M$把每个正合序列都变为正合序列。

::: definition def:flt-flat-hom (平坦环同态)
一个环同态 $\varphi : A \to B$被称为**平展环同态**当 $B$，在 $ab = \varphi(a)b$下，是平展的 $A$-模。我们亦说 $B$是平展于 $A$的。
:::

::: lean def:flt-flat-hom
:::

局部化$A \to S^{-1}A$是平坦的（A6，@prop:injf-localization-exact）。$A \to A[x_1, \dots, x_n]$也是如此，因为单项式构成一组基，而自由模是平坦的（A6，@prop:injf-projective-flat）。

## 一个平坦的族

设$A = k[t]$和$B = k[x, y, t]/(xy - t)$。点$(t - c)$处的纤维，带有$c \in k$，是曲线$xy = c$的环$B \otimes_A A/(t - c) = k[x, y]/(xy - c)$。在$B$中，可将$t$写为$xy$，因此$B = k[x, y]$，且$k[t]$通过$t \mapsto xy$映射到它。每一个单项式$x^a y^b$恰好以一种方式表示为$t^b x^{a - b}$或$t^a y^{b - a}$，当$a \ge b$时为第一种，当$a < b$时为第二种。所以
$$ B = \bigoplus_{i \ge 0} k[t]\, x^i \oplus \bigoplus_{j \ge 1} k[t]\, y^j , $$ {#eq:flt-xy-basis}
一个自由$k[t]$-模。因此$k[t] \to B$是平坦的，对任意特征的域$k$都成立。元素$x^i$和$y^j$同时构成每个纤维的一组基。当$c = 0$时，这就是$k[x, y]/(xy)$的通常基。

## 发生跳变的族

平面的吹胀有一个坐标图，其环映射为
$$ \varphi : A = k[x, y] \to B = k[x, u], \qquad x \mapsto x, \quad y \mapsto xu . $$ {#eq:flt-blow-up}
在点$(a, b)$（其中$a \ne 0$）处，纤维环是$B/(x - a, xu - b) \cong k$，只有一个点。在原点处，纤维环是$B/(x) = k[u]$，是一条线（@fig:kpit-fibre）。

这个映射不是平坦的。在$A$中，序列
$$ 0 \longrightarrow A \xrightarrow{\ h \mapsto (yh, -xh)\ } A^2 \xrightarrow{\ (f, g) \mapsto xf + yg\ } A $$ {#eq:flt-koszul}
是正合的：若$xf = -yg$，则由唯一分解，$y$整除$f$。若$B$平坦，那么在$B$上的同一序列中把$y$换成$xu$，也应是正合的。但$(u, -1)$满足$x \cdot u + xu \cdot (-1) = 0$，而它不是$(xu, -x)$的倍数。$x$和$y$的像$x$和$xu$在$B$中满足一个关系，它不来自$A$。@sec:flt-equational把这个检验变成定理，@sec:flt-going-down通过维数给出第二个证明。

@fig:flt-map展示了本章各个概念之间的关系。

::: figure fig:flt-map {fig=a7-flt-map width=0.95}
本章证明的蕴含关系。上行：对于有限表示模，投射、局部自由和平坦三者相同。下行：忠实平坦的环映射是平坦的；平坦映射具有下降性质。对于诺特局部环，下降性质给出维数公式。平坦的局部同态是忠实平坦的。
:::

::: check chk:flt-opening
1. $\mathbb{Z} \to \mathbb{Z}/n$对$n \ge 2$是平的吗？$n = 1$呢？
2. 将$x^2y^5 + 3x^4y$以@eq:flt-xy-basis为基表示。
3. 求@eq:flt-blow-up在点$(0, 1)$处的纤维环。
:::
