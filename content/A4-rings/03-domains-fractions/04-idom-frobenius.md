---
title: 弗罗贝尼乌斯映射
---

在$\mathbb{Z}$中，$(a + b)^2 = a^2 + 2ab + b^2$，中间项很麻烦。在特征为$2$的环中，它是$0$，所以$(a + b)^2 = a^2 + b^2$。每个素数$p$也是如此：在特征$p$的环中，取$p$次方保持加法。本节研究映射$x \mapsto x^p$，并把费马小定理作为推论得到。

## 二项式系数模 p

配套卷中的二项式定理（@thm:binomial-theorem）在每个交换环$R$中成立，证明同样用归纳法：
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k} , $$
其中整数二项式系数$\binom{n}{k}$通过$\binom{n}{k} \cdot 1$乘以$1$起作用。证明用$ab = ba$合并各项。在$M_2(\mathbb{R})$中，当$n = 2$时该公式不成立。

::: lemma lem:idom-binomial-mod-p (中间的系数)
设$p$为素数，且$0 < k < p$。则$p$整除$\binom{p}{k}$。
:::

::: proof
我们有 $p! = \binom{p}{k} \, k! \, (p - k)!$。素数 $p$整除左边。它不整除 $k!$ 或 $(p - k)!$，这两个都是小于 $p$ 的数的乘积，根据欧几里得引理（@thm:euclid-lemma）。因此，再次根据欧几里得引理，$p$ 整除 $\binom{p}{k}$。
:::

::: lean lem:idom-binomial-mod-p
:::

对于$p = 5$，系数是$1, 5, 10, 10, 5, 1$，中间四项是$5$的倍数。对于$n = 4$，它不是质数，其系数是$1, 4, 6, 4, 1$，且$6$不是$4$的倍数。

## 弗罗贝尼乌斯映射

设$R$为一个素特征$p$的可交换环。则$\binom{p}{k} \cdot a = 0$对$0 < k < p$成立，因此二项式定理中的中间项全部消失：
$$ (a + b)^p = a^p + b^p . $$ {#eq:idom-freshman}
并且$(ab)^p = a^p b^p$，因为$R$是可交换的，以及$1^p = 1$。

::: definition def:idom-frobenius (弗罗贝尼乌斯映射)
设$R$是一个素特征为$p$的可交换环。$R$的**弗罗贝尼乌斯映射**是映射$\operatorname{Fr} : R \to R$，满足$\operatorname{Fr}(x) = x^p$。
:::

::: lean def:idom-frobenius
:::

::: proposition prop:idom-frobenius-hom (弗罗贝尼乌斯映射是一个同态)
设$R$是一个素特征为$p$的可交换环。

1. $\operatorname{Fr}$是从$R$到$R$的一个环同态。
2. 如果$R$是整环，则$\operatorname{Fr}$是单射。
3. 如果$R$是有限域，那么$\operatorname{Fr}$是从$R$到$R$的同构，是$R$的一个自同构。
:::

::: proof
1. 这是@eq:idom-freshman，再加上$(ab)^p = a^p b^p$和$1^p = 1$。
2. $\operatorname{Fr}$的核是所有满足$x^p = 0$的$x$的集合。在整环中，对指数作归纳可得：由$x^p = 0$推出$x = 0$。核为$0$的同态是单射。
3. 域是整环，因此由第2部分可知$\operatorname{Fr}$是单射。从有限集到自身的一一映射是满射。
:::

::: lean prop:idom-frobenius-hom
:::

由归纳法，$(a + b)^{p^k} = a^{p^k} + b^{p^k}$对所有$k \geq 1$成立：映射$x \mapsto x^{p^k}$是$\operatorname{Fr}$的$\operatorname{Fr}^k$次幂。还成立$(a - b)^p = a^p - b^p$，因为$\operatorname{Fr}$保持差。在特征$0$下没有这样的规则：在$\mathbb{Z}$中，$(1 + 1)^2 = 4 \neq 2$。

## 费马小定理

在$\mathbb{F}_p$上，弗罗贝尼乌斯映射是恒等映射。这就是费马小定理。

::: corollary cor:idom-fermat (费马小定理)
设$p$为质数。则$a^p = a$对$\mathbb{F}_p$中的每一个$a$成立。因此$a^p \equiv a \pmod p$对每一个整数$a$成立。
:::

::: proof
$\mathbb{F}_p$的弗罗贝尼乌斯映射是一个同态，因此它固定$1$，并保持加法。所以对$m \geq 0$，$\operatorname{Fr}(m \cdot 1) = \operatorname{Fr}(1 + \dots + 1) = \operatorname{Fr}(1) + \dots + \operatorname{Fr}(1) = m \cdot 1$。$\mathbb{F}_p$的每个元素都是这样的倍数$m \cdot 1$。
:::

::: lean cor:idom-fermat
:::

按$a$作归纳，证明说的是$(a + 1)^p = a^p + 1 = a + 1$。配套书籍用形式$a^{p-1} \equiv 1$对$p \nmid a$（@thm:fermat-little）证明了同一个定理，用的是非零类的置换。两种形式是等价的：乘以$a$，或在整环$\mathbb{F}_p$中消去$a$。所以费马小定理是关于弗罗贝尼乌斯映射的事实，而@exr:idom-gauss-fermat给出了上面高斯形式的证明。

在特征$p$的域$F$中，被$\operatorname{Fr}$固定的元素是$x^p - x$的根。由@cor:idom-fermat可知，素域$\mathbb{F}_p$的$p$个元素都是根。由@prop:idom-roots可知没有其他根。所以，$F$中被弗罗贝尼乌斯映射固定的元素恰好构成素域。

::: example ex:idom-frobenius-f9 ($\mathbb{F}_9$的弗罗贝尼乌斯映射)
设$\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$如@ex:rquo-f9所示，且具有$\alpha^2 = -1$。则$\alpha^3 = \alpha^2 \alpha = -\alpha$，对于$a$，将$b$代入$\mathbb{F}_3$中。
$$ \operatorname{Fr}(a + b\alpha) = a^3 + b^3 \alpha^3 = a - b\alpha , $$
由@eq:idom-freshman和@cor:idom-fermat。所以$\operatorname{Fr}$固定$0$、$1$和$2$，并交换$\alpha$与$2\alpha$，$1 + \alpha$与$1 + 2\alpha$，$2 + \alpha$与$2 + 2\alpha$（@fig:idom-frobenius）。正如@prop:idom-frobenius-hom所述，它是一个置换，且$\operatorname{Fr}^2$是恒等映射。对$\beta = 1 + \alpha$，$\beta^3 = 1 - \alpha = 1 + 2\alpha$。确实，$\beta^3 = \beta \cdot \beta^2 = (1 + \alpha) \cdot 2\alpha = 2\alpha + 2\alpha^2 = 1 + 2\alpha$。
:::

::: figure fig:idom-frobenius {fig=a4-idom-frobenius width=0.6}
$\mathbb{F}_9$的九个元素$a + b\alpha$，其中列对应$a$，行对应$b$。弗罗贝尼乌斯映射$x \mapsto x^3$固定阴影的最下面一行，这一行就是素域$\mathbb{F}_3$。如图所示，它交换上面的两行，双箭头表示这一点。
:::

弗罗贝尼乌斯映射类似于复数共轭。在这里，两者都是阶为$2$的自同构：$\mathbb{F}_9$由$\mathbb{F}_3$通过添加$-1$的平方根得到，$\mathbb{C}$由$\mathbb{R}$同样得到。两者都固定较小的域，并改变该根的正负号。

::: pitfall pit:idom-frobenius-not-onto (弗罗贝尼乌斯映射未必是满射。)
对于特征$p$的无限整环，弗罗贝尼乌斯映射可能遗漏元素。在$\mathbb{F}_p[x]$中，@cor:idom-fermat给出
$$ \operatorname{Fr}(a_0 + a_1 x + \dots + a_n x^n) = a_0 + a_1 x^p + \dots + a_n x^{np} . $$
所以$\operatorname{Fr}$的像是$x^p$中的多项式构成的集合，而$x$不在其中。@exr:idom-frobenius-onto表明，在@sec:idom-fractions的域$\mathbb{F}_p(x)$中也会发生同样的事。
:::

::: check chk:idom-frobenius
1. 在特征$3$的可交换环中展开$(a + b)^3$，在特征$2$的可交换环中展开$(a + b)^4$。
2. 不用计算器，计算$3^{13}$模$13$和$2^{100}$模$7$。
3. 在@ex:idom-frobenius-f9的$\mathbb{F}_9$中，求$\operatorname{Fr}(2 + \alpha)$和$(1 + \alpha)^9$。
4. 在$\mathbb{Z}/6$中，映射$x \mapsto x^2$是环同态吗？$x \mapsto x^3$呢？
:::
