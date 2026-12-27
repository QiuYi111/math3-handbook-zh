---
title: 孤立与嵌入组件
---

极小分解的根理想是确定的，但各分块不必如此。在@sec:pdec-opening中，分块$(x)$始终不变，而原点处的分块发生了变化。区别在于根理想之间的包含关系：$(x)$是其中的极小者，而$(x, y)$不是。

## 孤立素数与嵌入素数

::: definition def:pdec-embedded-prime (孤立素数与嵌入素数)
设$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$为一个极小素分解，且$\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$。素理想$\mathfrak{p}_i$是*孤立的*，如果其中不包含其他$\mathfrak{p}_j$。否则它就是$I$的一个**嵌入素理想**，而$\mathfrak{q}_i$是一个*嵌入成分*。
:::

::: lean def:pdec-embedded-prime
:::

::: definition def:pdec-isolated-component (孤立准素分量)
在@def:pdec-embedded-prime的设定下，若$\mathfrak{p}_i$是孤立的，则分块$\mathfrak{q}_i$是$I$的**孤立准素分量**。
:::

::: lean def:pdec-isolated-component
:::

由@thm:pdec-first-uniqueness，哪些素理想是孤立的、哪些是嵌入的，只取决于$I$。@thm:pdec-second-uniqueness将说明孤立分量也是如此。孤立素理想有一种完全不涉及分解的描述。

::: proposition prop:pdec-isolated-minimal (孤立素数是极小素数)
若$I$有极小准素分解，则它的孤立素理想恰好是$I$的极小素理想。此时$\operatorname{rad}(I)$是这些孤立素理想的交，而$V(I)$的分量为集合$V(\mathfrak{p}_i)$，其中$\mathfrak{p}_i$取遍孤立素理想。
:::

::: proof
每个$\mathfrak{p}_i$包含$I$。一个素$\mathfrak{p} \supseteq I$包含乘积$\mathfrak{q}_1 \cdots \mathfrak{q}_r \subseteq I$，所以它包含某些$\mathfrak{q}_i$，因而有$\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$。因此，每个大于$I$的素数都包含某些$\mathfrak{p}_i$。如果$\mathfrak{p}$对$I$是最小的，那么它等于那个$\mathfrak{p}_i$，从而是孤立的。如果$\mathfrak{p}_i$是孤立的，且$\mathfrak{p} \subseteq \mathfrak{p}_i$是$I$上的素数，那么$\mathfrak{p} \supseteq \mathfrak{p}_j$对于某个$j$成立。所以$\mathfrak{p}_j \subseteq \mathfrak{p}_i$，且$j = i$，因此$\mathfrak{p} = \mathfrak{p}_i$。其余部分由@cor:prsp-radical-primes和@cor:prsp-minimal-components得出。
:::

::: lean prop:pdec-isolated-minimal
:::

在诺特环上，这只是@thm:pdec-ass-supp中$M = A/I$的情形，因为孤立素理想是$\operatorname{Ass}(A/I)$的极小元。诺特环的根理想$I \neq A$没有嵌入素理想。由@eq:prsp-radical-minimal，它是其极小素理想的交，而这就是一个极小准素分解，所以它的相伴素理想就是极小素理想。

## 第二个唯一性定理

在孤立素处的局部化会舍弃所有其他部分。

::: theorem thm:pdec-second-uniqueness (第二唯一性定理)
设$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$为极小准素分解，且$\mathfrak{p}_i$是孤立的。设$\iota : A \to A_{\mathfrak{p}_i}$为局部化映射。则
$$ \mathfrak{q}_i = \iota^{-1}(I A_{\mathfrak{p}_i}) = \{ a \in A : sa \in I \text{ for some } s \notin \mathfrak{p}_i \} . $$ {#eq:pdec-isolated}
所以孤立分量只依赖于$I$。
:::

::: proof
令$S = A \setminus \mathfrak{p}_i$。对$j \neq i$，素理想$\mathfrak{p}_j$不在$\mathfrak{p}_i$中，因为$\mathfrak{p}_i$是孤立的，且根式互不相同。取$s \in \mathfrak{p}_j \setminus \mathfrak{p}_i$。某个幂$s^n$在$\mathfrak{q}_j \cap S$中，所以由@lem:lclz-ideals得$S^{-1}\mathfrak{q}_j = A_{\mathfrak{p}_i}$。局部化保持有限交（@prop:lclz-operations），所以
$$ I A_{\mathfrak{p}_i} = S^{-1}\mathfrak{q}_1 \cap \dots \cap S^{-1}\mathfrak{q}_r = S^{-1}\mathfrak{q}_i . $$
若$a/1 \in S^{-1}\mathfrak{q}_i$，则对某个$t \in S$有$ta \in \mathfrak{q}_i$，如@def:pdec-symbolic-power所示。$t$的任何次幂都不在$\mathfrak{q}_i$中，所以$a \in \mathfrak{q}_i$。因此$\iota^{-1}(S^{-1}\mathfrak{q}_i) = \mathfrak{q}_i$。用$I$代替$\mathfrak{q}_i$作同样的计算，就得到@eq:pdec-isolated的第二种形式。
:::

::: lean thm:pdec-second-uniqueness
:::

证明不使用链条件。@exr:pdec-second-uniqueness把定理从一个孤立素理想推广到一组根，这组根中每个都包含所有比它小的根。对$I = (x^2, xy)$和$\mathfrak{p} = (x)$，元素$s = y$不在$(x)$中，且$y \cdot x = xy \in I$。所以$x \in \iota^{-1}(I A_{(x)})$，而由@eq:pdec-isolated得到每个分解中的分量$(x)$。

在诺特环中，理想$\mathfrak{p}^n$只有一个极小素理想$\mathfrak{p}$，所以它的$\mathfrak{p}$-准素分量是孤立的，且等于$\iota^{-1}(\mathfrak{p}^n A_{\mathfrak{p}}) = \mathfrak{p}^{(n)}$。在@prop:pdec-power-not-primary的锥上，有$\mathfrak{p}^2 = \mathfrak{p}^{(2)} \cap \mathfrak{m}^2$与$\mathfrak{p}^{(2)} = (x)$。

## 嵌入分量会移动

在嵌入素理想$\mathfrak{p}_i$处，局部化也保留$\mathfrak{p}_i$内部那些素理想处的分量。对$I = (x^2, xy)$和$\mathfrak{m} = (x, y)$，什么都没有被丢掉，因为$(x) \subseteq \mathfrak{m}$：$I A_{\mathfrak{m}} = (x) A_{\mathfrak{m}} \cap (x^2, y) A_{\mathfrak{m}}$。原点处的分量则不确定，当$k$是无限域时，@eq:pdec-opening-a给出无穷多种选择。

这些选择并非任意。对任何$\mathfrak{p}_i$，证明中的论证表明$\iota^{-1}(I A_{\mathfrak{p}_i})$是满足$\mathfrak{p}_j \subseteq \mathfrak{p}_i$的各个$\mathfrak{q}_j$的交，所以它只依赖于$I$。对$(x, y)$处的$(x^2, xy)$，它就是$I$本身，并且$\mathfrak{q}_2$的每一种选择都必须满足$(x) \cap \mathfrak{q}_2 = I$。

## 几何解读

在诺特环上，@prop:pdec-isolated-minimal将分解转化为一幅图像。

1. 孤立素理想是$V(I)$的各不可约分支的一般点。它们对应的分量是固定的。
2. 嵌入素理想给出一个位于某个分支内的闭不可约集$V(\mathfrak{p}_i)$。它不给$V(I)$增加任何点。它记录了$I$沿$V(\mathfrak{p}_i)$施加的额外条件，比如原点处的导数。
3. 孤立的和嵌入的素理想都是$A/I$的相伴素理想，所以它们只依赖于$I$。嵌入分量并不固定。它们的根式是固定的，并且它们与其他分量的交也是一个固定的理想。

@fig:pdec-dictionary总结了这份对照表。在@sec:pdec-opening中，直线$x = 0$是一个分支，一般点为$(x)$，原点是嵌入点。在锥面上，重直线是一个分支，顶点是嵌入点。

::: figure fig:pdec-dictionary {fig=a7-pdec-dictionary width=0.95}
$I = (x^2, xy)$的代数与几何对照表。准素分量$\mathfrak{q}_i$变成$V(I)$中带有额外结构的一块。相伴素理想是这一块的一般点。孤立素理想给出不可约分支，这里是直线$x = 0$。嵌入素理想给出嵌入点，这里是原点。
:::

::: check chk:pdec-embedded
1. 求$(x^2, xy)$及$(xy)$在$k[x, y]$中的孤立素理想和嵌入素理想。
2. 用@eq:pdec-isolated求$(x^3, x^2 y)$的$(x)$-准素分量。
3. 为什么$(12)$在$\mathbb{Z}$中没有嵌入素理想？
:::
