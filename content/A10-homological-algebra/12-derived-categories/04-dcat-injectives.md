---
title: 单射与投射复形
---

## 不需屋顶的范畴

若有足够多的单射对象，导出范畴的一部分完全不需要分式。

::: theorem thm:dcat-injectives (单射对象的复形)
设$\mathcal{A}$有足够多的单射对象，令$\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$为$\mathsf{K}(\mathcal{A})$的满子范畴，由有下界的单射对象复形构成。

1. 对每个复形$X$和$\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$中的每个$I$，映射$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(X, I) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(X, I)$是双射。
2. 函子$\mathsf{K}^+(\operatorname{Inj}\mathcal{A}) \to \mathsf{D}^+(\mathcal{A})$是三角范畴的等价。
:::

::: proof
第一部分是@prop:dcat-hom与@lem:resl-acyclic-maps。因此第二部分的函子是全忠实的。由@eq:dcat-truncation，$\mathsf{D}^+(\mathcal{A})$中的对象同构于一个有下界的复形$X$。由@thm:resl-complex-injective，从$X$到有下界的单射对象复形存在准同构。因此每个对象都同构于像中的一个对象。$\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$中态射的锥具有单射项且有下界，所以$\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$是三角子范畴，该函子是$Q$的限制。
:::

::: lean thm:dcat-injectives
:::

@fig:dcat-injectives展示了该定理的内容。

::: figure fig:dcat-injectives {fig=a10-dcat-injectives width=0.95}
上同调范畴位于导出范畴之上。每一列是通过准同构连接的一类复流形，且$Q$在其中选取一个对象。注入对象的复流形带与每一列恰好在一个点相交，直至同伦等价。
:::

特别地，对$\mathsf{D}^+(\mathcal{A})$中的每个$Y$，$\operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(X, Y)$都是集合。逆函子把$X$送到单射分解$I_X$，把态射送到它的提升；提升在同伦意义下唯一。因此，第三章的比较定理说明，“取分解”是一个函子。若再接左正合函子$F$并取上同调，就得到第四章的$R^iF$。第十三章研究取上同调之前的复形$F(I_X)$。

::: example ex:dcat-rationals (来自有理数的态射)
设$I$是$\mathbb{Z}$的单射分解$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$，位于次数$0$和$1$。由定理，$\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(\mathbb{Q}, \mathbb{Z}[1])$是态射$\mathbb{Q} \to I[1]$的同伦类群。它们都是同态$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$，模去可提升到$\mathbb{Q} \to \mathbb{Q}$的那些。该群不是$0$（@prop:exto-ext-q-z）。每个非零元素都是到$I[1]$的复形态射，但不存在非零的复形态射$\mathbb{Q} \to \mathbb{Z}[1]$。
:::

把所有箭头反向，即得对偶命题。若$\mathcal{A}$有足够多的投射对象，则有上界的投射对象复形构成三角范畴，且等价于$\mathsf{D}^-(\mathcal{A})$（@exr:dcat-projectives）。

## 有限生成模

许多大模的复形只有很小的上同调。$\mathbb{Z}$的单射分解就是一个例子。是使用所有模，还是只用有限生成模？在诺特环上，两种选择给出相同答案。

::: proposition prop:dcat-finitely-generated (小分解) {lean="none: the proof is long and is left to a later pass"}
设$R$是左诺特环。

1. 设$X$是$R$-模的复形，满足$H^i(X) = 0$对$i > m$成立，且所有$H^i(X)$都有限生成。存在有限生成自由模的复形$P$，满足$P^i = 0$对$i > m$成立，并存在准同构$P \to X$。
2. 设$\mathsf{mod}_R$是有限生成$R$-模的范畴。函子$\mathsf{D}^b(\mathsf{mod}_R) \to \mathsf{D}^b(R)$是全忠实的。其像（至多相差同构）由具有有限生成上同调的复形构成。
:::

::: proof
*第一部分.* 把$X$换成$\tau^{\le m}X$。我们向下构造$P$。假设$P_n$是次数$n, \dots, m$上有限生成自由模的复形，且$f\colon P_n \to X$在$H^i$上对$i > n$是同构，在$H^n$上是满射。从$P_{m+1} = 0$开始。对$f$，它的锥$C$满足$H^i(C) = 0$（对$i \geq n$）。其模$H^{n-1}(C)$是$H^n(P_n)$的子模被$H^{n-1}(X)$的商模扩张而成的，因此有限生成。选取有限生成自由模$F$和映射$F \to Z^{n-1}(C) \subseteq P_n^n \oplus X^{n-1}$，使它的像生成$H^{n-1}(C)$。把它写成$v \mapsto (p(v), x(v))$。它们分别是上闭链这一点意味着$dp = 0$和$fp + dx = 0$。把$F$放在新复形$P_{n-1}$的次数$n - 1$中，并令$d = -p$和$f = x$作用在$F$上。则$f$是态射。在其锥中，$F$的元素的上边界是$(p(v), x(v))$。所以锥在次数$i \geq n - 1$上没有上同调，条件对$n - 1$成立。所有$P_n$的并是$P$。

*第二部分.* 设$X$和$Y$是有限生成模的有界复形，$P \to X$如第一部分。在两种范畴中，态射群$X \to Y$是$\operatorname{Hom}_{\mathsf{K}}(P, Y)$，由@prop:dcat-hom和@cor:resl-complex-projective得到。现在设$X$是$\mathsf{D}^b(R)$中的复形，其上同调有限生成，$P \to X$如第一部分。若$H^i(X) = 0$对$i < n$成立，则$X \leftarrow P \to \tau^{\ge n}P$都是准同构，且$\tau^{\ge n}P$是有限生成模的有界复形。
:::

::: check chk:dcat-injectives
1. 设$I$和$J$是同一对象的单射分解。@thm:dcat-injectives中的哪条陈述给出它们之间的同伦等价？
2. @thm:dcat-injectives的证明用到有界的复形$I$。在哪里？
3. $\mathbb{Q}/\mathbb{Z}$是否在$\mathsf{D}^b(\mathsf{mod}_{\mathbb{Z}}) \to \mathsf{D}^b(\mathbb{Z})$的像中？
:::
