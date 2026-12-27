---
title: 图片之间的等式
---

一个单对象$M$有一个乘积$m \colon M \otimes M \to M$和一个单位$i \colon I \to M$（@def:mcc-monoid-object）。在图示中，$m$是两条绳段汇合的点，$i$是一条绳段开始的点。结合律说，带三个叶子的两棵树相等。变形不能改变哪两条绳段先汇合，所以我们把结合律也作为一条规则加入。怎样结合变形和这些规则来计算？

## 有规则的图示

设$R$是$\Sigma$上平行图对$(d_i, e_i)$的一个集合。如果从$d$到$d'$可以经过@cor:strd-sound中的有限步得到，就记作$d \sim_R d'$。

::: proposition prop:strd-presentation (盒子与方程)
设$\Sigma$是一个单子签名，$R$是一组平行图对。

1. $S$上的词和$\sim_R$下图的等价类构成一个严格单子范畴$\mathcal{D}(\Sigma \mid R)$，其运算来自$\mathcal{D}(\Sigma)$。
2. 设$\mathcal{C}$是一个严格单态范畴，$X$是一个赋值：给$\Sigma$中的每个字母赋一个对象，使$R$中每一对都满足$d_i(X) = e_i(X)$。那么恰有一个严格单态函子$\mathcal{D}(\Sigma \mid R) \to \mathcal{C}$，把每个字母$a$映到$X_a$，把每个方框$f$映到$X_f$。每个严格单态函子$\mathcal{D}(\Sigma \mid R) \to \mathcal{C}$都这样得到。
:::

::: proof
设 $d \sim_R d'$。那么对能拼接的图 $e$ 和 $h$，有 $e \circ d \sim_R e \circ d'$ 和 $d \circ h \sim_R d' \circ h$，因为步骤允许在上下加任意层。也有 $x \cdot d \cdot y \sim_R x \cdot d' \cdot y$：把一次$x' \cdot d_i \cdot y'$的替换变成一次$x \, x' \cdot d_i \cdot y' \, y$的替换，而变换的情形的证明见@thm:strd-free。所以$\circ$和$\otimes$在$\sim_R$的等价类上有定义。公理在$\mathcal{D}(\Sigma)$中成立，而$\sim_R$包含$\sim$，所以这些公理对更大的等价类也成立。这就证明了第一部分。

第二部分。设$D \colon \mathcal{D}(\Sigma) \to \mathcal{C}$是$X$在@thm:strd-free中给出的函子。由@cor:strd-sound，如果$d \sim_R d'$，则它在$d$和$d'$上取值相同。所以它在$\mathcal{D}(\Sigma \mid R)$上定义一个函子；由于$D$是严格单态的，这个函子也是严格单态的。设$Q \colon \mathcal{D}(\Sigma) \to \mathcal{D}(\Sigma \mid R)$是把图映到其等价类的严格单态函子。由@thm:strd-free，与$Q$复合后，命题中的两个函子一致。由于$Q$在态射上是满射的，它们相等。反过来，设$E \colon \mathcal{D}(\Sigma \mid R) \to \mathcal{C}$是严格单态的。那么$E \circ Q$由赋值$X_a = E(a)$、$X_f = E(f)$得到，且满足$d_i(X) = E(Q(d_i)) = E(Q(e_i)) = e_i(X)$。
:::

::: example ex:strd-monoid (一个幺半群的规则)
设$\Sigma$为一个幺半群的签名，包含$m \colon a \, a \to a$和$i \colon () \to a$。设$R$满足三个方程。
$$ m \circ (m \otimes 1) = m \circ (1 \otimes m) , \qquad m \circ (i \otimes 1) = 1_a , \qquad m \circ (1 \otimes i) = 1_a . $$
由@prop:strd-presentation，从$\mathcal{D}(\Sigma \mid R)$到严格单子范畴$\mathcal{C}$的严格单子函子，与$\mathcal{C}$中的单体对象是一回事。所以用这些图证明一次的等式，对所有单体对象都成立。
:::

## 标量

第一章利用Eckmann-Hilton论证证明了$s \circ t = t \circ s$在$\operatorname{End}(I)$（@cor:mnct-scalars）中。在@fig:strd-scalars中，两个盒子相互绕行。

::: figure fig:strd-scalars {fig=f14-strd-scalars width=0.95}
两个标量可交换。方框$s$沿$t$的左侧向下。第一幅图是$t \circ s$，最后一幅是$s \circ t$。中间，$s$和$t$并排，先是$s$较高，然后同高，再是$t$较高。
:::

所有词都是空词，所以只有两张层表。它们相差一步变换，涉及$u = v = w = ()$。

::: pitfall pit:strd-scalar (标量不会穿过一条弦)
标量$s$在绳段$a$左边时是层$((), s, a)$，在右边时是$(a, s, ())$。没有变换能把一种变成另一种，因为只有一层的图没有任何变换可用。由@prop:mnct-two-actions，存在一个单子范畴，其中这两个值不同：在$\overline{\mathbb{C}}$左边放数$i$，相当于乘以$i$；放在右边，相当于乘以$-i$。在$\mathsf{Vect}_K$中这两个值相等，但在$R$中这需要额外加一条规则。
:::

## 乘积与反射

规则$(g \otimes k) \circ (f \otimes h) = (g \circ f) \otimes (k \circ h)$是什么样子？左边按行读图，得到$f, h, g, k$；右边按列读图，得到$f, g, h, k$。这两张表相差一步变换，即交换$h$和$g$，而图是同一幅。

一幅图也可以关于一条竖直线和一条水平线进行反射。对于镜像，我们反转所有文字，并在每一层中交换左右。对于倒置的图，我们交换每个方框的源与目标，并反转各层的顺序。两种反射都将两对@eq:strd-move映射为两对相同类型的元素。因此，若$d \sim_R d'$，则反射后的图之间遵循反射规则，一个证明可推出四种情形：原图、其镜像、倒置的图以及旋转半圈后的图。

一个单子的规则的镜像，还是同一组规则。倒过来后，它们成为方框$a \to a \, a$和方框$a \to ()$的规则。这就是第四章的余单子对象。

::: check chk:strd-calculus
1. 把@ex:strd-monoid的三条规则画成图。哪幅图是单位规则的右边？
2. 一个盒子 $z \colon a \to a$ 满足 $z \circ z = z$。在这一规则下化简 $(z \otimes z) \circ (z \otimes 1)$。
3. 下列四幅“标量位于$a$左侧”的图中，哪些图的标量位于$a$右侧？
:::
