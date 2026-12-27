---
title: 纤维
---

设$\varphi : (A, \mathfrak{m}, k) \to (B, \mathfrak{n}, l)$是局部环之间的局部同态，即$\varphi(\mathfrak{m}) \subseteq \mathfrak{n}$。由@thm:lclz-fibre可知，$B$中位于$\mathfrak{m}$上的素理想与$B \otimes_A k = B/\mathfrak{m}B$中的素理想一一对应。$B$的维数不超过$A$的维数加上闭点处纤维的维数。

::: proposition prop:kpit-fibre-dimension (维数与纤维)
设$\varphi : (A, \mathfrak{m}, k) \to (B, \mathfrak{n}, l)$是诺特局部环之间的局部同态。则
$$ \dim B \le \dim A + \dim B/\mathfrak{m}B . $$ {#eq:kpit-fibre}
:::

::: proof
设$d = \dim A$，$e = \dim B/\mathfrak{m}B$，由@cor:kpit-local-finite知这两者都有限。由@thm:kpit-converse的第2部分，存在$x_1, \dots, x_d \in \mathfrak{m}$满足$\operatorname{rad}(x_1, \dots, x_d) = \mathfrak{m}$。由@prop:nart-radical-power，对某个$r$有$\mathfrak{m}^r \subseteq (x_1, \dots, x_d)$。同样地，对局部环$B/\mathfrak{m}B$应用该结果，存在$y_1, \dots, y_e \in \mathfrak{n}$和$t \ge 1$满足$\mathfrak{n}^t \subseteq \mathfrak{m}B + (y_1, \dots, y_e)$。设$K$为$B$中由$\varphi(x_i)$和$y_j$生成的理想。则
$$ \mathfrak{n}^{tr} \subseteq (\mathfrak{m}B + (y_1, \dots, y_e))^r \subseteq \mathfrak{m}^r B + (y_1, \dots, y_e) \subseteq K . $$
所以$\mathfrak{n}$是唯一包含$K$的素理想，而$K$有$d + e$个生成元。由@thm:kpit-height得$\dim B = \operatorname{ht}(\mathfrak{n}) \le d + e$。
:::

::: lean prop:kpit-fibre-dimension
:::

::: example ex:kpit-blow-up (一个过大的纤维)
设$A$为$k[x, y]$在$(x, y)$处的局部化，且$B$为$k[x, u]$在$(x, u)$处的局部化。设$\varphi$将$x$映射到$x$，并将$y$映射到$xu$。则$\mathfrak{m}B = (x, xu) = (x)$成立，且$B/\mathfrak{m}B$是$k[u]$在$(u)$处的局部化，维数为$1$。因此@eq:kpit-fibre可写为$2 \le 2 + 1$，这是一个严格不等式。映射$(x, u) \mapsto (x, xu)$将整个直线$x = 0$压缩至原点（@fig:kpit-fibre）。
:::

::: figure fig:kpit-fibre {fig=a7-kpit-fibre width=0.85}
$(x, u) \mapsto (x, xu)$的映射，见@ex:kpit-blow-up。图 (a) 中的水平线$u = c$映到图 (b) 中过原点的直线$y = cx$。画成粗线的$x = 0$映到原点。它是原点处的纤维，维数为$1$。
:::

当$\varphi$具有向下性质时，对$B$中的素理想及其在$A$中的收缩，@eq:kpit-fibre取等号。第12章证明了，对具有向下性质的平坦同态，取等号。对@ex:kpit-blow-up的映射，等号不成立，所以该映射不具有向下性质，因而不是平坦的。

@fig:kpit-map汇集了本章的结论。

::: figure fig:kpit-map {fig=a7-kpit-map width=0.95}
一图看全章。主理想定理给出了唯一分解的判别法，也给出了高度定理，由此得到局部环的有限维性。素理想避免引理和高度定理给出逆命题。由该逆命题得到$A[x]$的维数，再结合局部的结果，得到纤维的维数上界。
:::

::: check chk:kpit-fibres
1. 设 $A = B = k[t]_{(t)}$，让 $\varphi$将 $t$映射到 $t^2$。求 $B/\mathfrak{m}B$，并验证 @eq:kpit-fibre。
2. 列出@ex:kpit-blow-up中位于$\mathfrak{m}$之上的$B$的素理想。
:::
