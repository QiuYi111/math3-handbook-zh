---
title: 公理并未提供的内容
---

## 锥不是函子

::: example ex:tria-two-fillings (多种填充)
在$\mathsf{K}(\mathsf{Ab})$中有特殊三角形
$$ \mathbb{Z} \to 0 \to \mathbb{Z}[1] \xrightarrow{1} \mathbb{Z}[1], \qquad 0 \to \mathbb{Z}[1] \xrightarrow{1} \mathbb{Z}[1] \to 0 . $$
前两个对象之间只有零态射。每个整数$c\colon \mathbb{Z}[1] \to \mathbb{Z}[1]$都给出三角形的态射，因为两个关于$c$的方块都包含一个$0$。所以TR3无法给出$c$的自然选择。
:::

我们能否以巧妙的方式选择第三个对象和填充，使它们相互吻合？

::: proposition prop:tria-cone-not-functor (没有函子性的锥) {lean="none: the proof is long and is left to a later pass"}
假设在$\mathcal{T}$中，对每个$u$都能选择一个特殊三角形$X \xrightarrow{u} Y \to C(u) \to X[1]$，并且对从$u$到$u'$的每个交换方块，都能按TR3选出一个态射$C(u) \to C(u')$，与恒等态射和复合相容。那么，对$\mathcal{T}$中的每个态射$g$，都存在$h$满足$ghg = g$。因此$\mathsf{K}(\mathsf{Ab})$中不存在这样的选择。
:::

证明是@exr:tria-cone-not-functor。对最后一句话，在$\mathbb{Z}$上取$g = 2$：不存在整数$h$满足$4h = 2$。复形的锥是$\mathsf{Ch}(\mathcal{A})$的交换方块上的函子。在$\mathsf{K}(\mathcal{A})$中，方块在同伦意义下交换，而该范畴已经忘记了是哪个同伦。有些书保留同伦，使用 dg 范畴或稳定无穷范畴。

## 可表性

::: theorem thm:tria-brown (Brown 可表性) {lean="none: the proof needs Brown representability, which Mathlib does not have"}
设$\mathcal{T}$是带有所有余积的三角范畴，且由一组紧对象生成。设$H\colon \mathcal{T}^{\mathrm{op}} \to \mathsf{Ab}$是把余积映为积的同调函子。则对某个对象$X$有$H \cong \operatorname{Hom}(-, X)$。
:::

我们不证明它。Neeman 用下面的望远镜给出了证明@neeman1996。该定理给出伴随。设$F\colon \mathcal{T} \to \mathcal{T}'$是保持余积的三角函子。对每个$Y$，函子$\operatorname{Hom}(F(-), Y)$满足条件，所以它是$\operatorname{Hom}(-, G(Y))$。因此$F$有右伴随，并且由@thm:tria-adjoint知它是三角函子。

## 望远镜

一个对象序列未必在$\mathcal{T}$中具有余极限。锥形可以作为替代。

::: definition def:tria-hocolim (同伦余极限) {lean="none: Mathlib has no homotopy colimits in a triangulated category"}
设$\mathcal{T}$具有可数余积，且$X_0 \xrightarrow{j_0} X_1 \xrightarrow{j_1} X_2 \to \cdots$是一列态射。序列的**同伦余极限**是特殊三角形的第三个对象
$$ \bigoplus_n X_n \xrightarrow{\ 1 - j\ } \bigoplus_n X_n \to \operatorname{hocolim} X_n \to \Bigl(\bigoplus_n X_n\Bigr)[1] , $$ {#eq:tria-hocolim}
其中$j$在分量$X_n$上是$j_n\colon X_n \to X_{n+1}$。
:::

它也称为该序列的*望远镜*。由@prop:tria-five知，它在同构意义下唯一，但同构并不唯一。@fig:tria-telescope展示了复形的情形。

::: figure fig:tria-telescope {fig=a10-tria-telescope width=0.95}
复形序列的望远镜。每个$X_n$是一个柱体，其右端通过$j_n$与下一个的左端粘合。$X_0$中的元素可以穿过所有柱体向右移动。
:::

::: proposition prop:tria-hocolim (态射与望远镜) {lean="none: the statement uses homotopy colimits in a triangulated category, which Mathlib does not have"}
1. 如果$C$是紧致的，则$\operatorname{Hom}(C, \operatorname{hocolim} X_n) \cong \operatorname{colim} \operatorname{Hom}(C, X_n)$。
2. 对每个对象$W$，都有正合序列
$$ 0 \to R^1\lim \operatorname{Hom}(X_n[1], W) \to \operatorname{Hom}(\operatorname{hocolim} X_n, W) \to \lim \operatorname{Hom}(X_n, W) \to 0 . $$ {#eq:tria-milnor}
:::

::: proof
1. 设$M_n = \operatorname{Hom}(C, X_n)$。映射$1 - j$在$\bigoplus M_n$上是单射：元素的第一个非零分量保持不变。它的余核是$\operatorname{colim} M_n$。对$\operatorname{Hom}(C, X_n[1])$也如此。所以@eq:tria-hocolim的长正合序列@eq:tria-hom-out给出结论。
2. 我们有$\operatorname{Hom}(\bigoplus X_n, W) = \prod \operatorname{Hom}(X_n, W)$。与$1 - j$的复合是塔$\operatorname{Hom}(X_n, W)$的映射@eq:drvf-delta-lim。它的核是极限，余核由@thm:drvf-lim知是$R^1\lim$。现在用@eq:tria-hom-into。
:::

第二部分是@thm:drvf-milnor序列在另一处的体现。对$\mathsf{K}(\mathsf{Ab})$中的$\mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{2} \cdots$，望远镜$T$是由自由群构成的复形，其$H^0(T) = \mathbb{Z}[1/2]$且没有其他上同调。所以$T$与$\mathbb{Z}[1/2]$准同构，但在$\mathsf{K}(\mathsf{Ab})$中不同构。事实上，从$\mathbb{Z}[1/2]$到自由群的每个同态都是$0$。

::: check chk:tria-limits
1. $X \xrightarrow{1} X \xrightarrow{1} \cdots$的望远镜是什么？$X \xrightarrow{0} X \xrightarrow{0} \cdots$的望远镜是什么？
2. 若$C$不紧，@prop:tria-hocolim的证明中哪一步会失败？
3. 设所有$X_n$都为$\mathbb{Z}$，映射为$2$，且$W = \mathbb{Z}[1]$在$\mathsf{K}(\mathsf{Ab})$中。用@eq:tria-milnor和@ex:drvf-lim-p计算$\operatorname{Hom}(T, W)$。
:::
