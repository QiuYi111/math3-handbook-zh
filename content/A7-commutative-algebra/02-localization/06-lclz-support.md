---
title: 零化子和支撑
---

$k[x]$上的模$k[x]/(x)$只“活”在点$(x)$处：在其他每个素理想$\mathfrak{p}$处，元素$x$是$k[x]_{\mathfrak{p}}$的单位，并消去该局部化。模不消失的点的集合，称为它的支撑。

::: definition def:lclz-annihilator (模的零化子)
$A$上模$M$的**零化子**是理想$\operatorname{Ann}(M) = \{a \in A : am = 0 \text{ for all } m \in M\}$。
:::

::: lean def:lclz-annihilator
:::

::: definition def:lclz-support (模的支撑)
$A$上模$M$的**支撑**是集合$\operatorname{Supp} M = \{\mathfrak{p} \in \operatorname{Spec} A : M_{\mathfrak{p}} \neq 0\}$。
:::

::: lean def:lclz-support
:::

由@prop:lclz-exact-local可知，$M = 0$成立当且仅当$\operatorname{Supp} M$为空。对于循环模$A/I$，其 annihilator 为$I$。由@eq:lclz-quotient、$(A/I)_{\mathfrak{p}} = A_{\mathfrak{p}}/IA_{\mathfrak{p}}$及@lem:lclz-ideals可知，这等价于$0$成立当且仅当$I$与$A \setminus \mathfrak{p}$相交，即当且仅当$I \not\subseteq \mathfrak{p}$。所以
$$ \operatorname{Supp}(A/I) = V(I) . $$ {#eq:lclz-supp-cyclic}

::: theorem thm:lclz-support (有限生成模的支撑)
设$M$是有限生成的$A$-模。则$\operatorname{Supp} M = V(\operatorname{Ann}(M))$。特别地，$\operatorname{Supp} M$是闭集。
:::

::: proof
设$\mathfrak{p}$为素理想，且$\operatorname{Ann}(M) \not\subseteq \mathfrak{p}$，选取$a \in \operatorname{Ann}(M)$满足$a \notin \mathfrak{p}$。则对每个$m/s \in M_{\mathfrak{p}}$都有$m/s = am/(as) = 0$，所以$\mathfrak{p} \notin \operatorname{Supp} M$。这一半不需要有限性。

反之，设$m_1, \dots, m_n$生成$M$，并假设$M_{\mathfrak{p}} = 0$。则每个$m_i/1 = 0$，所以对某个$u_i \notin \mathfrak{p}$，$u_i m_i = 0$。乘积$u = u_1 \cdots u_n$不在$\mathfrak{p}$中，并且消去每个$m_i$，所以$u \in \operatorname{Ann}(M)$，且$\operatorname{Ann}(M) \not\subseteq \mathfrak{p}$。
:::

::: lean thm:lclz-support
:::

平面上的两个模展示了支撑能看到什么（@fig:lclz-support）。对于$k[x, y]/(xy)$，支撑是$V(xy)$，即两条坐标轴。对于$k[x, y]/(x^2, xy)$，支撑是$V(x^2, xy) = V(x)$，即$y$轴，因为包含$x^2$的素理想也包含$x$。该模与$k[x, y]/(x)$的区别只在原点。在满足$y \notin \mathfrak{p}$的素理想$\mathfrak{p} \ni x$处，元素$y$是单位，所以$x = xy/y$属于$(x^2, xy)A_{\mathfrak{p}}$，两个局部化相同。支撑“忘记”了这个嵌入点，它出现在@ex:prsp-embedded中。

::: figure fig:lclz-support {fig=a7-lclz-support width=0.9}
用实点画出支撑。图(a)：$k[x, y]/(xy)$的支撑，即两条坐标轴。图(b)：$k[x, y]/(x^2, xy)$的支撑，即$y$轴。圆环标出原点，这是该模比$k[x, y]/(x)$大的唯一一点。
:::

同样地，$k[x]/(x^2)$和$k[x]/(x)$在$k[x]$上具有相同的支撑$\{(x)\}$，尽管前者在$k$上的维数是$2$。如果没有有限生成的条件，支撑就不一定是$V(\operatorname{Ann}(M))$，也不一定是闭集。对于$\mathbb{Z}$上的$\mathbb{Q}$，一切正常：$\operatorname{Ann}(\mathbb{Q}) = 0$，并且在每个素理想处都有$\mathbb{Q}_{\mathfrak{p}} = \mathbb{Q} \neq 0$，因此$\operatorname{Supp}\mathbb{Q} = \operatorname{Spec}\mathbb{Z} = V(0)$。但是$\operatorname{Supp}(\mathbb{Q}/\mathbb{Z})$是非零素理想构成的集合，它不是闭集（@exr:lclz-support-qz）。

::: proposition prop:lclz-support-exact (正合列中的支撑)
对于正合列$0 \to M' \to M \to M'' \to 0$，有$\operatorname{Supp} M = \operatorname{Supp} M' \cup \operatorname{Supp} M''$。
:::

::: proof
序列$0 \to M'_{\mathfrak{p}} \to M_{\mathfrak{p}} \to M''_{\mathfrak{p}} \to 0$是正合的。因此，$M_{\mathfrak{p}} = 0$当且仅当$M'_{\mathfrak{p}} = 0$且$M''_{\mathfrak{p}} = 0$。
:::

::: lean prop:lclz-support-exact
:::

所以$M \oplus N$的支持是$\operatorname{Supp} M \cup \operatorname{Supp} N$。对于$\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$来说，它是$\{(2), (3)\}$，正如$V(12)$所预测的。同样地，$k[x]/(x^2(x - 1))$在$k[x]$上的支持是$V(x^2(x - 1)) = \{(x), (x - 1)\}$。在$(x)$处，因子$x - 1$是一个单位，局部环是$k[x]_{(x)}/(x^2)$，其中有一个幂零元。在$(x - 1)$处，它是$k[x]_{(x - 1)}/(x - 1) \cong k$。

::: check chk:lclz-support
1. 求$\mathbb{Z}/60$在$\mathbb{Z}$上的支撑，以及$\mathbb{Z} \oplus \mathbb{Z}/2$的支撑。
2. 求$\operatorname{Ann}(\mathbb{Z}/4 \oplus \mathbb{Z}/6)$以及该模的支撑。
3. 在$k[x, y]$上，求$k[x, y]/(x) \oplus k[x, y]/(y - 1)$的支撑。
:::
