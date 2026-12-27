---
title: 局部性质
---

A6证明了：若一个模在每个极大理想处都是$0$，则它是$0$；而且单射和满射也可用同样方法检验（A6，@thm:injf-local-global）。@fig:lclz-local-global展示了对乘以$6$在$\mathbb{Z}$上的映射的检验。在每个素理想$p \nmid 6$处，该映射是乘以$\mathbb{Z}_{(p)}$中的一个单位。在$2$和$3$处，它是单射而非满射。所以该映射是单射而非满射。

::: figure fig:lclz-local-global {fig=a7-lclz-local-global width=0.9}
在$\mathbb{Z}$上乘以$6$的映射，逐个素理想考察。实心点表示该素理想处的局部化映射具有所在行的性质，空心点表示不具有。每个素理想都通过了单射检验，而$2$和$3$未通过满射检验。
:::

::: definition def:lclz-local-property (局部性质)
若环$A$具有某性质当且仅当对$A$的每个素理想$\mathfrak{p}$，$A_{\mathfrak{p}}$都具有该性质，则该性质是环的**局部性质**。同样的说法适用于模的性质和模映射的性质，只需相应改用$M_{\mathfrak{p}}$和$f_{\mathfrak{p}}$。
:::

::: lean def:lclz-local-property
:::

::: proposition prop:lclz-exact-local (恰当性是局部的)
设$M$是$A$-模，$L \xrightarrow{f} M \xrightarrow{g} N$是$A$-模映射。以下性质都是局部的，且只要在每个极大理想处成立，就整体成立：

1. $M = 0$;
2. $f$是单射，或$f$是满射；
3. 该序列在$M$处正合。
:::

::: proof
若$M = 0$，则每个$M_{\mathfrak{p}} = 0$，且极大理想都在素理想之中。@thm:injf-local-global的第1部分给出逆命题。第2部分由该定理的第2部分同样推出。对于第3部分，设$H = \ker g / \operatorname{im} f$。由局部化的正合性，$H_{\mathfrak{p}} \cong \ker g_{\mathfrak{p}} / \operatorname{im} f_{\mathfrak{p}}$。所以该序列在$M_{\mathfrak{p}}$处正合当且仅当$H_{\mathfrak{p}} = 0$，于是第1部分适用于$H$。
:::

::: lean prop:lclz-exact-local
:::

所以$A$嵌入$\prod_{\mathfrak{m}} A_{\mathfrak{m}}$，即对所有极大理想取乘积，因为它在每个$\mathfrak{m}$处的核是$0$。对于$\mathbb{Z}/360$，这是到$\mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$的映射，中国剩余定理说明它是同构。对于$\mathbb{Z}$，映射$\mathbb{Z} \to \prod_p \mathbb{Z}_{(p)}$是单射而非满射：元素$(1/3, 1, 1, \dots)$在$p = 2$处为$1/3$，在其他每个素数处为$1$，它不是任何整数的像。

::: proposition prop:lclz-reduced-local (约化性是局部的)
环$A$是约化的当且仅当对每个素理想$\mathfrak{p}$，$A_{\mathfrak{p}}$都是约化的。只需对每个极大理想$\mathfrak{m}$，$A_{\mathfrak{m}}$是约化的即可。
:::

::: proof
由@prop:lclz-operations，$\operatorname{nil}(A_{\mathfrak{p}}) = \operatorname{nil}(A)_{\mathfrak{p}}$，这是$A$-模$\operatorname{nil}(A)$的局部化。现@prop:lclz-exact-local的第1部分适用于模$\operatorname{nil}(A)$。
:::

::: lean prop:lclz-reduced-local
:::

证明还说明了更多。环$A_{\mathfrak{p}}$不是约化的，恰好发生在$\operatorname{nil}(A)_{\mathfrak{p}} \neq 0$的那些素理想处。取$A = k[x, y]/(x^2, xy)$，即@ex:prsp-embedded中带嵌入点的直线。这里$\operatorname{nil}(A) = (x)$，因为$x^2 = 0$且$A/(x) \cong k[y]$是约化的。在满足$y \notin \mathfrak{p}$的素理想$\mathfrak{p}$处，$x = xy/y = 0$在$A_{\mathfrak{p}}$中。在同时包含$x$和$y$的素理想处，没有$\mathfrak{p}$之外的元素使$x$为零，因为使$x$为零的元素正是$(x, y)$中的元素。所以该环在每个点处都是约化的，原点除外。@sec:lclz-support把这样的点集称为模$\operatorname{nil}(A)$的支撑。

并非每个性质都是局部的。环$k \times k$有两个素理想$k \times 0$和$0 \times k$，它在这些处的局部环都是$k$的副本，所以都是整环。但$k \times k$不是整环（@exr:lclz-domain-not-local）。诺特性也不是局部的（@exr:lclz-product-fields）。第5章说明整闭性是整环的局部性质，第12章说明平坦性是局部的。关于$\mathbb{Z}$上平坦性的内容见A6的@exr:injf-flat-local。

::: pitfall
一个模可以在每个素理想处都是自由的，但本身不一定自由。在$\mathbb{Z}[\sqrt{-5}]$上，理想$(2, 1 + \sqrt{-5})$不是主理想，所以不是自由模；而第10章表明，它在每个素理想处的局部化都是秩为$1$的自由模。自由性不是局部性质。
:::

::: check chk:lclz-local
1. 对$f : \mathbb{Z} \to \mathbb{Z}$，$x \mapsto 10x$，找出使$f_{(p)}$不满射的素数$p$。
2. $\mathbb{Z}/4$是约化的吗？在其唯一的素理想处检验。
3. 通过求$\mathbb{Z}/6$的局部环，证明它是约化的。
:::
