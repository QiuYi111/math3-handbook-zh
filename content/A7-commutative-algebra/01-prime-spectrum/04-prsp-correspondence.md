---
title: 理想与闭集
---

映射$I \mapsto V(I)$把理想映到闭集，并且反转包含关系。不同的理想可以给出相同的闭集，如$V(I) = V(\operatorname{rad}(I))$所示。要反向恢复，取在点集上为零的元素。对$\operatorname{Spec} A$的子集$Y$，置
$$ I(Y) = \bigcap_{\mathfrak{p} \in Y} \mathfrak{p} = \{ f \in A : f \in \mathfrak{p} \text{ for every } \mathfrak{p} \in Y \} , $$ {#eq:prsp-ideal-of-set}
具有$I(\emptyset) = A$。作为素理想的交集，$I(Y)$是一个根理想。若$Y \subseteq Y'$，则$I(Y') \subseteq I(Y)$。

::: theorem thm:prsp-correspondence (根理想与闭集)
设$A$是一个环。

1. 对于每一个理想 $I$ 的 $A$，都有 $I(V(I)) = \operatorname{rad}(I)$。
2. 对$\operatorname{Spec} A$的每个子集$Y$，$V(I(Y))$是$Y$的闭包。
3. 映射$I \mapsto V(I)$和$Y \mapsto I(Y)$是$A$的根理想与$\operatorname{Spec} A$的闭集之间的逆双射。两者都反转包含关系。
:::

::: lean thm:prsp-correspondence
:::

第一部分就是@cor:prsp-radical-primes的重新表述，因为$I(V(I))$是包含$I$的素理想的交。第二、三部分的证明是@exr:prsp-correspondence。第三部分说，根理想由它为零的点决定，闭集由在其上为零的元素决定。@fig:prsp-correspondence展示了$k[x, y]$的五个根理想及其闭集。

::: figure fig:prsp-correspondence {fig=a7-prsp-correspondence width=0.95}
左：理想 $(0) \subsetneq (xy) \subsetneq (x) \subsetneq (x, y) \subsetneq (1)$ 的 $k[x, y]$。右：它们的闭集，通过两个坐标轴、直线 $x = 0$ 和原点，从整个平面到空集，由实点绘制而成。理想越大，对应的集合越小。
:::

::: example ex:prsp-closure-point (一点的闭包)
对一个点，$I(\{\mathfrak{p}\}) = \mathfrak{p}$，所以第二部分给出
$$ \overline{\{\mathfrak{p}\}} = V(\mathfrak{p}) = \{ \mathfrak{q} \in \operatorname{Spec} A : \mathfrak{p} \subseteq \mathfrak{q} \} . $$ {#eq:prsp-closure-point}
所以$\mathfrak{q}$在$\mathfrak{p}$的闭包中当且仅当$\mathfrak{q} \supseteq \mathfrak{p}$。较大的素理想是更特殊的点。在$\operatorname{Spec}\mathbb{Z}$中，$(0)$的闭包是整个空间，每个$(p)$都是闭集。在$\operatorname{Spec}\mathbb{Z}[x]$中，$(p)$的闭包是纤维$V(p)$，$(x^2 + 1)$的闭包是曲线@fig:prsp-opening及其所有闭点。
:::

点$\{\mathfrak{p}\}$是闭点当且仅当$V(\mathfrak{p}) = \{\mathfrak{p}\}$，即没有素理想比$\mathfrak{p}$更大。如果$\mathfrak{p}$是极大理想，这成立。如果$\mathfrak{p}$不是极大理想，它包含于极大理想$\mathfrak{m} \ne \mathfrak{p}$（A4，@prop:rquo-maximal-exists）中，且$\mathfrak{m} \in V(\mathfrak{p})$。所以$\operatorname{Spec} A$的闭点就是极大理想。每个非空闭集$V(I)$都含有一个闭点，因为$I$包含于某个极大理想中。

## 积与幂等元

设$A$和$B$为环，$C = A \times B$为其乘积（A4，@def:rcrt-product-ring）。令$e = (1, 0)$，使得$1 - e = (0, 1)$和$e(1 - e) = 0$。$C$的一个素理想包含$e(1 - e) = 0$，因此它恰好包含$e$或$1 - e$之一，因为$e + (1 - e) = 1$。现在$1 - e$生成$0 \times B$，且$C/(0 \times B) \cong A$。由@prop:prsp-functorial可知，包含$1 - e$的素理想构成$\operatorname{Spec} A$的一个副本，即素理想$\mathfrak{p} \times B$。同样地，$V(e)$是$\operatorname{Spec} B$的一个副本。所以
$$ \operatorname{Spec}(A \times B) = V(1 - e) \cup V(e) , \qquad V(1 - e) \cap V(e) = \emptyset . $$ {#eq:prsp-spec-product}
两部分都是闭集，且互为补集，因此两者都是开集。所以乘积的谱是两个谱的不相交并。

逆命题涉及幂等元（A4，@def:rng-idempotent）。含有幂等元$e \neq 0, 1$的环是两个非零环的乘积$A/(1 - e) \times A/(e)$（A4，@prop:rcrt-idempotent-split），因此其谱分为两部分。下一条命题说明，谱的每一种分裂都来自一个幂等元。

::: proposition prop:prsp-idempotents (幂等元与谱的空间片段)
设$A$为一个环。映射$e \mapsto V(1 - e)$是$A$的幂等元到$\operatorname{Spec} A$中既是开集又是闭集的子集的一一对应。因此，对于$A \neq 0$，$\operatorname{Spec} A$连通（即不能写成两个不相交的非空闭集的并），当且仅当$0$和$1$是$A$仅有的幂等元。
:::

::: lean prop:prsp-idempotents
:::

集合$V(1 - e)$就是集合$D(e)$，因为素理想恰好包含$e$和$1 - e$之一。所以它既是开集又是闭集。每个开闭集都恰好出现一次的证明见@exr:prsp-idempotents。其关键是使用中国剩余定理（A4，@thm:rcrt-crt）。

::: example ex:prsp-z12-idempotents ($\operatorname{Spec}\mathbb{Z}/12$的两块)
$\mathbb{Z}/12$的幂等元是$0, 1, 4, 9$（A4，@prop:rcrt-idempotents-zn）。元素$4$模$2$为$0$，模$3$为$1$。因此$4 \in (2)$、$4 \notin (3)$，以及$D(4) = \{(3)\}$。同样地，$D(9) = \{(2)\}$，以及$D(0) = \emptyset$、$D(1) = \operatorname{Spec}\mathbb{Z}/12$。这些正是离散拓扑下两点空间的四个开闭集。它们与$\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$相对应。
:::

谱看不出幂零元：$A$与$A/\operatorname{nil}(A)$有相同的谱（@exr:prsp-dual-numbers），$\mathbb{Z}/12$与$\mathbb{Z}/6$也是如此。第二章给每个点配上局部环，它就能看出这些差异。

::: check chk:prsp-correspondence
1. 求点$(x - y)$在$\operatorname{Spec}\mathbb{C}[x, y]$中的闭包。它包含$(x - 1, y - 1)$吗？
2. 求$\mathbb{Z}$中与闭集$\{(2), (5)\}$对应的根理想。
3. 求$\mathbb{Z}/30$的幂等元，以及$\operatorname{Spec}\mathbb{Z}/30$的开闭集。
:::
