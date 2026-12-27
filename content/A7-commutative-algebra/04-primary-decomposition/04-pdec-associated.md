---
title: 关联素理想
---

第一唯一性定理通过理想$\operatorname{rad}(I : x)$求出各根。在诺特环上，可以不再取根：这些素理想就是$A/I$中单个元素的零化子。这一观点适用于任意模。

## 元素的零化子

设$x$是$A$-模$M$中的元素。它的零化子$\operatorname{Ann}(x) = \{a \in A : ax = 0\}$是一个理想。它也是子模$Ax$的零化子，并且$Ax \cong A/\operatorname{Ann}(x)$。

::: definition def:pdec-associated-prime (关联素理想)
设$M$是$A$-模。如果存在$x \in M$使得$\mathfrak{p} = \operatorname{Ann}(x)$，就称$A$的素理想$\mathfrak{p}$为$M$的**相伴素理想**。相伴素理想的集合记作$\operatorname{Ass} M$；需要指明环时记作$\operatorname{Ass}_A M$。
:::

::: lean def:pdec-associated-prime
:::

因此，$\mathfrak{p} \in \operatorname{Ass} M$当且仅当$M$有一个子模同构于$A/\mathfrak{p}$。对$M = A/I$和$x \in A$，剩余类$\bar x$的零化子是$(I : x)$。所以$A/I$的相伴素理想就是$(I : x)$中的素理想。有些作者称它们为$I$的相伴素理想。

::: example ex:pdec-ass-z12 ($\mathbb{Z}/12$的相伴素理想)
在$M = \mathbb{Z}/12$中，$x$的剩余类的零化子是$(12 : x) = (12 / \gcd(12, x))$。$x = 6$时它是$(2)$，$x = 4$时它是$(3)$；而$x = 2$和$x = 3$给出理想$(6)$和$(4)$，它们不是素理想。因此$\operatorname{Ass} \mathbb{Z}/12 = \{(2), (3)\}$，它们就是$(12) = (4) \cap (3)$的根。
:::

::: example ex:pdec-ass-xy ($k[x, y]/(x^2, xy)$的相伴素理想)
设$M = k[x, y]/I$，其中$I = (x^2, xy)$。由@ex:pdec-colon-xy知，$y$的剩余类的零化子是$(I : y) = (x)$，$x$的剩余类的零化子是$(I : x) = (x, y)$。两者都是素理想，所以都在$\operatorname{Ass} M$中。下文@prop:pdec-ass-decomposition表明没有别的相伴素理想。
:::

## 存在性与零因子

::: proposition prop:pdec-ass-nonempty (存在关联素理想)
设$A$是诺特环，$M$是$A$-模。由满足$x \neq 0$的理想$\operatorname{Ann}(x)$构成的集合中，每个极大元都是素理想。所以若$M \neq 0$，则$\operatorname{Ass} M$非空，且每个满足$x \neq 0$的$\operatorname{Ann}(x)$都包含于某个相伴素理想。
:::

::: proof
设$\operatorname{Ann}(x)$是该集合中的极大元。它不是$A$，因为$x \neq 0$。设$ab \in \operatorname{Ann}(x)$满足$b \notin \operatorname{Ann}(x)$。则$bx \neq 0$，且$\operatorname{Ann}(bx)$包含理想$\operatorname{Ann}(x)$和元素$a$。由极大性得$\operatorname{Ann}(bx) = \operatorname{Ann}(x)$，所以$a \in \operatorname{Ann}(x)$。至于其余部分，当$M \neq 0$时，该集合非空。由于$A$是诺特环，集合中的每个元素都包含于某个极大元。
:::

::: lean prop:pdec-ass-nonempty
:::

一个元素$a \in A$在$M$中是零因子，如果$ax = 0$对某个$x \neq 0$在$M$成立。对于$M = A \neq 0$而言，这些是$0$，以及A4的零因子，@def:rng-zero-divisor。

::: theorem thm:pdec-zero-divisors (零因子与相伴素理想)
设$A$是诺特环，$M$是$A$-模。$M$上的零因子集合是$M$的相伴素理想之并。
:::

::: proof
$\mathfrak{p} = \operatorname{Ann}(x) \in \operatorname{Ass} M$的每一个元素都杀死$x \neq 0$，因此它是零因子。反之，若$ax = 0$与$x \neq 0$，则$a \in \operatorname{Ann}(x)$属于一个关联素理想，依据@prop:pdec-ass-nonempty。
:::

::: lean thm:pdec-zero-divisors
:::

@exr:pdec-zero-divisors给出了链条件失效的例子。对于$\mathbb{Z}/12$，零因子是$(2) \cup (3)$（@fig:pdec-zero-divisors）中的类。在@prop:pdec-ass-decomposition之下，$a$模$I$是零因子当且仅当$a$位于某个极小分解的根的理想并集中。

::: figure fig:pdec-zero-divisors {fig=a7-pdec-zero-divisors width=0.6}
十二个$\mathbb{Z}/12$在圆上。$(2)$中的类是$0, 2, 4, 6, 8, 10$，$(3)$中的类是$0, 3, 6, 9$。它们共同构成$\mathbb{Z}/12$上的八个零因子，其中包含$0$。其余四个类$1, 5, 7, 11$是单位。
:::

## 精确序列与局部化

::: proposition prop:pdec-ass-exact (精确序列和局部化中的关联素理想)
设$M$是$A$-模。

1. 对于一个精确序列$0 \to M' \to M \to M'' \to 0$，我们有$\operatorname{Ass} M' \subseteq \operatorname{Ass} M \subseteq \operatorname{Ass} M' \cup \operatorname{Ass} M''$。
2. 对于素理想$\mathfrak{p}$，有$\operatorname{Ass}(A/\mathfrak{p}) = \{\mathfrak{p}\}$。
3. 设 $A$ 是诺特环，$S$ 是一个乘法集。则 $\operatorname{Ass}_{S^{-1}A} S^{-1}M$ 由那些不与 $S$ 相交的 $\mathfrak{p} \in \operatorname{Ass} M$ 对应的 $S^{-1}\mathfrak{p}$ 构成。
:::

::: proof
第二部分中，对于定义域$A/\mathfrak{p}$中的元素$\bar x \neq 0$，有$a \bar x = 0$当且仅当$a \in \mathfrak{p}$。因此，每个非零元素的零化子都是$\mathfrak{p}$，而$0$的零化子为$A$。

第一部分中，将$M'$看作$M$的子模。$M'$中的元素在$M$中的零化子不变，由此得到第一个包含关系。设$\mathfrak{p} = \operatorname{Ann}(x)$且$x \in M$，则$Ax \cong A/\mathfrak{p}$。若$Ax \cap M' \neq 0$，则它含有一个$y \neq 0$，由第2部分得$\operatorname{Ann}(y) = \mathfrak{p}$，因此$\mathfrak{p} \in \operatorname{Ass} M'$。若$Ax \cap M' = 0$，则$Ax$同构地映到它在$M''$中的像，于是$x$的像的零化子为$\mathfrak{p}$，故$\mathfrak{p} \in \operatorname{Ass} M''$。

第3部分：设$\mathfrak{p} = \operatorname{Ann}(x)$且$\mathfrak{p} \cap S = \emptyset$。若$(a/s)(x/1) = 0$，则对某个$t \in S$有$tax = 0$，于是$ta \in \mathfrak{p}$且$a \in \mathfrak{p}$。因此$\operatorname{Ann}(x/1) = S^{-1}\mathfrak{p}$，由@thm:lclz-prime-correspondence知它是素理想。反之，设$\operatorname{Ann}(x/s)$是$S^{-1}A$的素理想。由同一定理，它是某个不与$S$相交的素理想$\mathfrak{p}$的$S^{-1}\mathfrak{p}$，即它的收缩。由于$A$是诺特环，故$\mathfrak{p} = (a_1, \dots, a_n)$。由$(a_i/1)(x/s) = 0$，存在$t_i \in S$满足$t_i a_i x = 0$。令$t = t_1 \cdots t_n$。则$\mathfrak{p} \subseteq \operatorname{Ann}(tx)$。若$b tx = 0$，则$(b/1)(x/s) = 0$，故$b \in \mathfrak{p}$。于是$\operatorname{Ann}(tx) = \mathfrak{p}$，且$\mathfrak{p} \in \operatorname{Ass} M$。
:::

::: lean prop:pdec-ass-exact
:::

::: proposition prop:pdec-ass-finite (有限个关联素理想)
设$A$是诺特环，$M$是有限生成的$A$-模。则$M$有一系列子模$0 = M_0 \subsetneq M_1 \subsetneq \dots \subsetneq M_n = M$，满足$M_i / M_{i - 1} \cong A/\mathfrak{p}_i$，其中$\mathfrak{p}_i$为素理想。对每一个这样的链，都有$\operatorname{Ass} M \subseteq \{\mathfrak{p}_1, \dots, \mathfrak{p}_n\}$。特别地，$\operatorname{Ass} M$是有限的。
:::

::: proof
模$M$是诺特模，由A4、@prop:noeth-fg-module可得。若$M \neq 0$，由@prop:pdec-ass-nonempty得$x_1$，其中$\operatorname{Ann}(x_1) = \mathfrak{p}_1$为素理想，令$M_1 = A x_1 \cong A/\mathfrak{p}_1$。若$M_1 \neq M$，在$M/M_1$中重复同样的步骤得$M_2 \supsetneq M_1$，满足$M_2/M_1 \cong A/\mathfrak{p}_2$，依此类推。该链严格递升，因此终止于$M$。为证包含关系，把@prop:pdec-ass-exact的第1部分用于$0 \to M_{i - 1} \to M_i \to A/\mathfrak{p}_i \to 0$，由第2部分得$\operatorname{Ass} M_i \subseteq \operatorname{Ass} M_{i - 1} \cup \{\mathfrak{p}_i\}$。再对$i$作归纳，完成证明。
:::

::: lean prop:pdec-ass-finite
:::

包含可以是严格的。对$M = \mathbb{Z}$，链$0 \subsetneq 2\mathbb{Z} \subsetneq \mathbb{Z}$的因子为$\mathbb{Z}$和$\mathbb{Z}/2$，因而对应的素理想是$(0)$和$(2)$。但$\operatorname{Ass} \mathbb{Z} = \{(0)\}$，因为每个非零整数的零化子都是$(0)$。

## 关联素数和支撑集

::: theorem thm:pdec-ass-supp (关联素数与支撑集)
设$A$是诺特环，$M$是有限生成的$A$-模。则$\operatorname{Ass} M \subseteq \operatorname{Supp} M$，且$\operatorname{Ass} M$与$\operatorname{Supp} M$的极小元相同。它们是$\operatorname{Ann}(M)$的极小素理想。
:::

::: proof
设$\mathfrak{p} = \operatorname{Ann}(x)$。没有$s \notin \mathfrak{p}$能零化$x$，所以$x/1 \neq 0$在$M_{\mathfrak{p}}$中，且$\mathfrak{p} \in \operatorname{Supp} M$。

设$\mathfrak{p}$是$\operatorname{Supp} M$的极小元。那么$M_{\mathfrak{p}} \neq 0$，并且由@prop:nart-stability，$A_{\mathfrak{p}}$是诺特环。所以由@prop:pdec-ass-nonempty，$M_{\mathfrak{p}}$有相伴素理想。由@prop:pdec-ass-exact的第 3 部分，它是$\mathfrak{p}' A_{\mathfrak{p}}$，其中某个$\mathfrak{p}' \in \operatorname{Ass} M$满足$\mathfrak{p}' \subseteq \mathfrak{p}$。现在由第 1 部分，$\mathfrak{p}' \in \operatorname{Supp} M$，所以由极小性$\mathfrak{p}' = \mathfrak{p}$。因此$\operatorname{Supp} M$的极小元都在$\operatorname{Ass} M$中。它们在那里也是极小的，因为$\operatorname{Ass} M \subseteq \operatorname{Supp} M$。

由@thm:lclz-support，由$\operatorname{Supp} M = V(\operatorname{Ann}(M))$，故其极小元是$\operatorname{Ann}(M)$的极小素理想。由@prop:prsp-minimal-exist，$\operatorname{Supp} M$中的每一个元素都包含其中之一。设$\mathfrak{p}$为$\operatorname{Ass} M$中的极小元。它包含$\operatorname{Supp} M$的一个极小元$\mathfrak{p}_0$，而该极小元位于$\operatorname{Ass} M$中。所以$\mathfrak{p} = \mathfrak{p}_0$。
:::

::: lean thm:pdec-ass-supp
:::

对$M = A/I$，该定理说明$I$的极小素理想是$A/I$的相伴素理想，且每个相伴素理想都包含其中一个。结合@eq:lclz-supp-cyclic，有$\operatorname{Supp}(A/I) = V(I)$。@fig:pdec-ass-supp画出了$I = (x^2, xy)$的这两个集合。

::: figure fig:pdec-ass-supp {fig=a7-pdec-ass-supp width=0.85}
左图是$k[x, y]/(x^2, xy)$在$\operatorname{Spec} k[x, y]$中的支撑：所有包含$(x)$的素理想，即直线$x = 0$的一般点及其闭点。右图是它的两个相伴素理想：直线的一般点$(x)$，以及作为嵌入点的原点$(x, y)$。
:::

## 分解中的素理想

::: proposition prop:pdec-ass-decomposition (根理想就是相伴素理想)
设$A$是诺特环，$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$是极小素分解，且$\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$。则$\operatorname{Ass}(A/I) = \{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$。
:::

::: proof
若$(I : x)$是素理想，则它等于自己的根，所以由@thm:pdec-first-uniqueness可知它是某个$\mathfrak{p}_i$。反之，固定$i$，选取$x_i \in \bigcap_{j \neq i} \mathfrak{q}_j$满足$x_i \notin \mathfrak{q}_i$。由@lem:pdec-colon-primary知$(I : x_i) = (\mathfrak{q}_i : x_i)$是$\mathfrak{p}_i$-准素的。由@prop:nart-radical-power，它包含某个$n \ge 1$的$\mathfrak{p}_i^n$，故$\mathfrak{p}_i^n x_i \subseteq I$。取最小的这样的$n$，取$y \in \mathfrak{p}_i^{n - 1} x_i$满足$y \notin I$，其中$\mathfrak{p}_i^0 = A$。则$\mathfrak{p}_i y \subseteq I$，且$y \notin \mathfrak{q}_i$，因为$y$属于其他每个$\mathfrak{q}_j$。所以$(I : y) = (\mathfrak{q}_i : y)$是$\mathfrak{p}_i$-准素的，且包含$\mathfrak{p}_i$。因此$(I : y) = \mathfrak{p}_i$。
:::

::: lean prop:pdec-ass-decomposition
:::

所以对$I = (x^2, xy)$，有$\operatorname{Ass}(A/I) = \{(x), (x, y)\}$，正如@ex:pdec-ass-xy所预料的。在$\mathbb{Z}/12$中，该命题重新得到@ex:pdec-ass-z12。

::: check chk:pdec-associated
1. 求 $\operatorname{Ass} \mathbb{Z}/8$ 和 $\operatorname{Ass} (\mathbb{Z} \oplus \mathbb{Z}/6)$。
2. $k[x, y]/(x^2, xy)$中哪些类的消去子是$(x, y)$？
3. $1 + x$在$k[x, y]/(x^2, xy)$中是否是零因子？
:::
