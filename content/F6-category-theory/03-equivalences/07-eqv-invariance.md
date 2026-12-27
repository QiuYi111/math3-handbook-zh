---
title: 等价保持什么
---

等价是“同一范畴”的正确概念。一个范畴有、而等价范畴没有的性质，说的是对象如何呈现，不是结构本身。本节说明哪些性质能穿过等价，哪些不能。

## 能穿过的性质

第一章通过范畴中的态射定义了单态射和满态射（@def:cat-mono-epi）。一个对象 $I$ 被称为 *初始*，当它到每个对象恰好有一个态射；称为 *终端*，当每个对象恰好有一个态射到它。在 $\mathsf{Set}$ 中，空集是初始对象，每个只有一个元素的集合是终端对象。第五章研究这些对象作为极限的情况。

::: proposition prop:eqv-preserves (等价关系保持范畴的性质)
设$F \colon \mathcal{C} \to \mathcal{D}$是等价的一部分，设$f \colon X \to Y$是$\mathcal{C}$的态射。

1. $f$是同构当且仅当$F(f)$是同构。
2. $f$是单态射当且仅当$F(f)$是单态射；对满态射也成立。
3. $X$是$\mathcal{C}$的初始对象，当且仅当$F(X)$是$\mathcal{D}$的初始对象；对终端对象也成立。
:::

::: proof
由@thm:eqv-criterion可知，$F$是满且忠实的，且$\mathcal{D}$的每个对象都同构于某个$F(W)$。

1. 每个函子都保持同构（@prop:fnt-preserves-iso），而$F$由@lem:eqv-reflect反映同构。
2. 设$F(f)$是单态射，并设$f \circ g = f \circ h$。则$F(f) \circ F(g) = F(f) \circ F(h)$，所以$F(g) = F(h)$，且因为$F$是忠实的，有$g = h$。接下来，设$f$是单态射，设$u, v \colon Z \to F(X)$满足$F(f) \circ u = F(f) \circ v$。取一个同构$\varphi \colon F(W) \to Z$。因为$F$是满的，存在$g, h \colon W \to X$使得$u \circ \varphi = F(g)$且$v \circ \varphi = F(h)$。则$F(f \circ g) = F(f \circ h)$，所以$f \circ g = f \circ h$且$g = h$。因此$u \circ \varphi = v \circ \varphi$，且由于$\varphi$是同构，有$u = v$。由对偶原理（@thm:cat-duality）可得满态射的情形，因为$F$也是等价$\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$（@exr:eqv-opposite-equivalence）。
3. 对于每个$W$，映射$\mathcal{C}(X, W) \to \mathcal{D}(F(X), F(W))$是双射。对于$\mathcal{D}$中的每个对象$Z$和同构$\varphi \colon F(W) \to Z$，与$\varphi$复合给出双射$\mathcal{D}(F(X), F(W)) \to \mathcal{D}(F(X), Z)$。因此，当所有集合$\mathcal{C}(X, W)$都只有一个元素时，所有这些同态集也都只有一个元素；反过来也成立。终对象由对偶性得到。
:::

::: lean prop:eqv-preserves
:::

第2部分的证明用到了判据的两半：一个方向用忠实性，另一个方向用满性、同构$\varphi$与忠实性的结合。

同样的证明适用于所有由态射与复合定义、且不涉及对象相等性的性质。下面的不变性原理把这一点说清楚。后面各章的积、极限和伴随都属于这一类，等价关系会保持它们。

## 不能保持的性质

对象的个数不一定保持。$\mathrm{Mat}_K$的对象集是可数集，$\mathsf{FinVect}_K$的对象构成真类。整数构成的偏序集$-2, \dots, 2$，其中当$|x| \le |y|$时$x \le y$，有$5$个对象，它等价于链$0 < 1 < 2$，后者有$3$个对象。因此，骨架性不被保持，小性也不被保持。

对象的相等性不一定保持。在$\mathrm{Mat}_K$中，两个同构的对象相等。在$\mathsf{FinVect}_K$中，平面$K^2$与次数小于$2$的多项式空间同构，但二者不同。因此，“同构的对象相等”这一命题在第一个范畴中成立，在第二个范畴中不成立。在等价下保持不变的是关于对象在同构意义下的陈述。

这给出了一个实用规则，通常称为不变性原理。如果关于一个范畴的陈述在把一个对象换成同构对象时不变，那么它在某个范畴中成立，当且仅当它在每个与它等价的范畴中成立。范畴论中好的定义都是这类陈述。

::: check chk:eqv-invariance
1. 空集是$\mathsf{FinSet}$的初始对象吗？它在$\mathsf{FinSet}$的骨架中对应什么？在$\mathsf{FinBool}$中，在@thm:eqv-boolean下，它对应什么？
2. 范畴$\mathsf{FinSet}$的对象构成真类。它等价于一个小范畴吗？
3. 给出一个范畴的性质：它在范畴的同构下保持不变，但在范畴的等价下不保持不变。
:::

## 伽罗瓦对应 {#sec:eqv-link-a5 link=A5}

本节把本章与A5联系起来，本书其余部分不依赖本节。偏序集是一个范畴；偏序集之间的同构$P^{\mathrm{op}} \cong Q$是一个双射$f$，使得$x \le y$成立当且仅当$f(y) \le f(x)$成立。因此，这样的双射是偏序集之间的对偶等价。

伽罗瓦理论给出了这样的双射。设$L/K$为有限扩张，$G = \operatorname{Aut}(L/K)$为其自同构群（A5，@def:splf-automorphism）。中间域$E$对应由固定$E$中每个元素的自同构组成的子群$\operatorname{Aut}(L/E)$，子群$H$对应其固定域$L^H$。这两个映射都反转包含关系。伽罗瓦基本定理说，对于伽罗瓦扩张，这两个映射互为逆映射。因此，对于伽罗瓦扩张，中间域构成的格与$G$的子群构成的偏序集对偶等价。@fig:eqv-galois展示了$L = \mathbb{Q}(\sqrt{2}, \sqrt{3})$在$\mathbb{Q}$上的情形。

::: figure fig:eqv-galois {fig=f6-eqv-galois width=0.85}
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$与$G = V_4 = \{1, \sigma, \tau, \sigma\tau\}$之间的伽罗瓦对应，其中$\sigma$把$\sqrt 2$变为其相反数，$\tau$把$\sqrt 3$变为其相反数。左：五个中间域，包含关系向上。右：五个子群，倒过来画，包含关系向下，使每个子群占据它所固定的域的位置。这里$\langle \sigma \rangle = \{1, \sigma\}$。程序在基$1, \sqrt 2, \sqrt 3, \sqrt 6$下计算每个子群的固定域，并检查这个映射反转顺序，且次数$[L : L^H]$等于$H$的阶。
:::

对于$\mathbb{Q}(\sqrt 2, \sqrt 3)$，自同构是A5中的四种变号（@ex:splf-v4）。在基$1, \sqrt 2, \sqrt 3, \sqrt 6$下，子群$\{1, \sigma\}$固定$1$和$\sqrt 3$的坐标，因此其固定域是$\mathbb{Q}(\sqrt 3)$。同样地，$\{1, \tau\}$固定$\mathbb{Q}(\sqrt 2)$，$\{1, \sigma\tau\}$固定$\mathbb{Q}(\sqrt 6)$。整个群固定$\mathbb{Q}$，平凡群固定$L$。群越大，域越小。

## 有限布尔代数 {#sec:eqv-link-f2 link=F2}

本节把本章与F2联系起来，本书其余部分不依赖本节。F2从公理出发研究布尔代数。在F2中，每个有限布尔代数$B$都同构于其原子的幂集（F2，@thm:bool-finite-representation）。@thm:eqv-boolean在此基础上加入态射：幂集之间的同态恰好是逆像映射，因此有限布尔代数构成一个与$\mathsf{FinSet}$对偶等价的范畴。

对于无限布尔代数，原子不够；斯通表示不用原子，而用超滤子（F2，@thm:bool-stone）。有限集合变为紧豪斯多夫空间，这些空间有由既闭又开的集合构成的基；连续映射的逆像仍然是同态。这就是@sec:eqv-duality中的斯通对偶。对于有限代数，超滤子对应原子。
