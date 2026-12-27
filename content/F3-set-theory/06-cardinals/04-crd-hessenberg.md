---
title: 一个基数与自身的乘积
---

上一节的配对表明$\aleph_0 \cdot \aleph_0 = \aleph_0$。本节的主要定理对每个无限基数都给出同样的事实：$\kappa \cdot \kappa = \kappa$。证明在序数对上定义一个良序，并用归纳法说明来自$\omega_\alpha$的数对具有类型$\omega_\alpha$。

## 标准顺序

康托尔的列举按对角线$x + y$给数对排序。对于较大的序数，第五章的和不对称，我们改用最大值。数对按方块逐个列出，如@fig:crd-opening所示。

::: definition def:crd-canonical-order (标准顺序)
对于序数对，$(\alpha, \beta) \lhd (\gamma, \delta)$当

1. $\max(\alpha, \beta) < \max(\gamma, \delta)$，或
2. $\max(\alpha, \beta) = \max(\gamma, \delta)$和$\alpha < \gamma$，或
3. $\max(\alpha, \beta) = \max(\gamma, \delta)$，$\alpha = \gamma$和$\beta < \delta$。

这个关系称为序数对的典范序。
:::

::: lean def:crd-canonical-order
:::

这个序先比较“壳层”，在同一壳层内按字典序比较。因此它按三元组$(\max(\alpha, \beta), \alpha, \beta)$从左到右比较来给数对排序。

::: proposition prop:crd-canonical-order (典范序是一个良序)
1. 对每个序数$\theta$，典范序是$\theta \times \theta$上的良序。
2. 若$\delta = \max(\beta, \gamma)$，则$(\beta, \gamma)$的每一个前驱都在$(\delta + 1) \times (\delta + 1)$中。
3. 集合$\theta \times \theta$是所有序数对上的典范序的一个初始段。
:::

::: proof
1. 映射$(\alpha, \beta) \mapsto (\max(\alpha, \beta), \alpha, \beta)$是单射，并把典范序对应到$\theta \times \theta \times \theta$上的字典序。由@prop:wo-lex-product使用两次可知，这个序是良序。良序的子集也是良序。
2. 前驱$(\alpha, \alpha')$满足$\max(\alpha, \alpha') \le \delta$，所以$\alpha \le \delta$且$\alpha' \le \delta$。
3. 若$(\alpha, \alpha') \lhd (\beta, \gamma)$和$\beta, \gamma < \theta$，则$\max(\alpha, \alpha') \le \max(\beta, \gamma) < \theta$，因此$(\alpha, \alpha') \in \theta \times \theta$。
:::

::: lean prop:crd-canonical-order
:::

在$\omega \times \omega$上，方块$n \times n$包含前$n^2$个数对。壳层$m$包含$m$个数对$(0, m), \dots, (m - 1, m)$，然后是$m + 1$个数对$(m, 0), \dots, (m, m)$。这样就能确定每个数对的位置。

::: algorithm alg:crd-canonical-order ($\omega \times \omega$中每个数对在典范序中的位置)
1. 输入：一对自然数$(x, y)$
2. 设$m = \max(x, y)$为这对数的壳层。
3. 如果 $x < m$：返回 $m^2 + x$
4. 否则：返回 $m^2 + m + y$
:::

用 Go 语言写出的位置函数及其逆函数如下：

```go file=examples/F3/pairing/pairing.go region=canonical
m := max(x, y) // the shell of the pair
if x < m {
    return m*m + x // (0, m), (1, m), ..., (m-1, m)
}
return m*m + m + y // then (m, 0), (m, 1), ..., (m, m)
```

```go file=examples/F3/pairing/pairing.go region=canonical-inverse
m := isqrt(z) // the shell: m*m <= z < (m+1)*(m+1)
r := z - m*m
if r < m {
    return r, m
}
return m, r - m
```

这些测试检查位置是否与序一致，即$(a, b) \lhd (c, d)$当且仅当$(a, b)$的位置更小。它们还检查对每个$n \le 300$中的$n \times n$，其中的数对正好占据$n^2$以下的位置。所以$\omega \times \omega$上的典范序具有类型$\omega$。

## Hessenberg 定理

::: theorem thm:crd-hessenberg (Hessenberg 定理)
对于每个序数$\alpha$，$\omega_\alpha \times \omega_\alpha$上的标准序型为$\omega_\alpha$。因此$\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$，且对每个无限基数$\kappa$，有$\kappa \cdot \kappa = \kappa$。
:::

::: proof
我们对$\alpha$用归纳法，依据@thm:tfr-induction。假设结论对每个$\xi < \alpha$成立，并设$\theta$为$\omega_\alpha \times \omega_\alpha$上的典范序的序型。

首先，$\omega_\alpha \le \theta$。映射$\beta \mapsto (\beta, \beta)$将$\omega_\alpha$映射到$\omega_\alpha \times \omega_\alpha$，并且保持顺序。从一个良序到另一个良序的顺序保持映射不可能降低类型。其像的类型为$\omega_\alpha$，而良序的子集的类型不超过整个良序的类型。

现在假设$\omega_\alpha < \theta$。那么从$\theta$到$\omega_\alpha \times \omega_\alpha$的同构把序数$\omega_\alpha$对应到某个数对$(\beta, \gamma)$。它的前驱构成一个类型为$\omega_\alpha$的集合，因此共有$\aleph_\alpha$个。设$\delta = \max(\beta, \gamma)$。由@prop:crd-canonical-order，所有这些前驱都在$(\delta + 1) \times (\delta + 1)$中。

因为$\delta < \omega_\alpha$且$\omega_\alpha$是无限极限序数，所以也有$\delta + 1 < \omega_\alpha$。设$\mu = |\delta + 1|$，于是$\mu < \aleph_\alpha$，因为$\omega_\alpha$是初始序数。若$\mu$有限，则$\mu \cdot \mu$也有限。若$\mu$无限，则由@prop:crd-alephs知对某个$\xi < \alpha$有$\mu = \aleph_\xi$，并由归纳假设得$\mu \cdot \mu = \mu$。无论哪种情况，都有$|(\delta + 1) \times (\delta + 1)| < \aleph_\alpha$。然而这个集合有$\aleph_\alpha$个前驱，这是矛盾的。所以$\theta = \omega_\alpha$。

一个序型$\omega_\alpha$给出了从$\omega_\alpha \times \omega_\alpha$到$\omega_\alpha$的双射，因此$\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$。每个无限基数都是某个$\aleph_\alpha$。
:::

::: lean thm:crd-hessenberg
:::

@fig:crd-canonical-square展示了证明的步骤。位于$\omega_\alpha$处的数对会有$\aleph_\alpha$个前驱，但它们无法放入过小的方格中。

::: figure fig:crd-canonical-square {fig=f3-crd-canonical-square width=0.45}
在$\omega_\alpha \times \omega_\alpha$的典范序中，一个数对的所有前驱。当$\max(\beta, \gamma) = \delta$时，每个在$(\beta, \gamma)$之前的数对都落在阴影方块$(\delta + 1) \times (\delta + 1)$中。
:::

如果两个基数中有一个是无限的，这个定理就确定了它们的和与积。

::: proposition prop:crd-max (和与积是最大值)
设$\kappa$和$\lambda$为基数，其中至少有一个是无限的。则

$$
\kappa + \lambda = \max(\kappa, \lambda),
$$

且若两者均非零，则 $\kappa \cdot \lambda = \max(\kappa, \lambda)$。
:::

::: proof
设$\mu = \max(\kappa, \lambda)$，它是一个无限基数。由@prop:crd-laws的第5部分，并用$2 \le \mu$，得

$$
\mu \le \kappa + \lambda \le \mu + \mu = 2 \cdot \mu \le \mu \cdot \mu = \mu,
$$

在末尾使用@thm:crd-hessenberg。如果$\kappa$和$\lambda$非零，则$\mu = \mu \cdot 1 \le \kappa \cdot \lambda \le \mu \cdot \mu = \mu$。
:::

::: lean prop:crd-max
:::

所以$\aleph_3 + \aleph_5 = \aleph_3 \cdot \aleph_5 = \aleph_5$且$\aleph_0 \cdot \aleph_1 = \aleph_1$。一个大小为$\aleph_\alpha$的集合，是两个大小为$\aleph_\alpha$的集合的不相交并，也是$\aleph_\alpha$个大小为$\aleph_\alpha$的集合的不相交并。由归纳法，对每个无限基数$\kappa$和每个自然数$n \ge 1$，$\kappa^n = \kappa$成立，其中$\kappa^n$是$n$个因子$\kappa$的乘积。

::: pitfall
本节的每一步都使用了良序。对于一个没有良序的集合$A$，ZF 无法证明$A \times A \approx A$。塔斯基证明了“每个无限集$A$都满足$A \times A \approx A$”这一命题蕴含了选择公理。
:::

::: check chk:crd-hessenberg
1. 按标准顺序列出$\omega \times \omega$的前十个数对。
2. 在标准顺序中，第$30$个是哪一对？依据@alg:crd-canonical-order。
3. 计算 $\aleph_2 + \aleph_0 \cdot \aleph_1$ 和 $\aleph_\omega \cdot 5$。
:::
