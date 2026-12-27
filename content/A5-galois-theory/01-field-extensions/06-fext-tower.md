---
title: 塔与合成域
---

A2 证明了塔律（A2，@thm:fld-tower）：若$K \subseteq E \subseteq L$是域，则
$$ [L : K] = [L : E] \cdot [E : K] , $$
以$L$在$E$上的一组基与$E$在$K$上的一组基的乘积，作为$L$在$K$上的一组基。在本章中，这条定律成为计算次数的工具，其主要用途是判断整除性。

::: corollary cor:fext-degree-divides (次数整除)
设$L/K$为有限扩张。

1. 如果$E$是中间域，那么$[E : K]$整除$[L : K]$。
2. 如果 $\alpha \in L$，那么 $\deg m_{\alpha, K}$整除 $[L : K]$。
:::

::: proof
1 是塔律。对于 2，取 $E = K(\alpha)$，其在 $K$上的次数为 $\deg m_{\alpha, K}$，由 @thm:fext-degree-minpoly得之。
:::

::: lean cor:fext-degree-divides
:::

所以，4 次域中的元素在$\mathbb{Q}$上的次数是 1、2 或 4，绝不会是 3。$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$的中间域$E$的次数是 1、2 或 4。次数为 1 意味着$E = \mathbb{Q}$，次数为 4 意味着$E = \mathbb{Q}(\sqrt 2, \sqrt 3)$（由塔律），所以其他每个中间域的次数都是 2，正如@sec:fext-extensions所承诺的。次数为素数的域除了两端之外没有中间域（@exr:fext-prime-degree）。

## 域 Q(∛2, ω)

多项式$x^3 - 2$有三个复数根$\theta$、$\omega\theta$和$\omega^2\theta$，其中$\theta = \sqrt[3]{2}$为实数，且$\omega = e^{2\pi i/3}$（@fig:fext-cube-roots）。包含这三个根的最小域是$L = \mathbb{Q}(\theta, \omega)$：它包含了这三个根，而一个包含$\theta$和$\omega\theta$的域也包含了它们的商$\omega$。

::: example ex:fext-cbrt2-omega (Q(∛2, ω) 的次数是 6)
$\theta$在$\mathbb{Q}$上的最小多项式是$x^3 - 2$（@ex:fext-cbrt2-degree），所以$[\mathbb{Q}(\theta) : \mathbb{Q}] = 3$。数$\omega$是$x^2 + x + 1$在$\mathbb{Q}(\theta)$上的一个根。它不在$\mathbb{Q}(\theta)$中，因为$\mathbb{Q}(\theta) \subset \mathbb{R}$，而$\omega$不是实数。所以$x^2 + x + 1$在$\mathbb{Q}(\theta)$中没有根；它的次数为 2，因此它在$\mathbb{Q}(\theta)$上不可约。于是$[L : \mathbb{Q}(\theta)] = 2$，并且
$$ [\mathbb{Q}(\sqrt[3]{2}, \omega) : \mathbb{Q}] = 2 \cdot 3 = 6 , $$
以$1, \theta, \theta^2, \omega, \omega\theta, \omega\theta^2$为基。这是@fig:fext-cbrt2-tower的左边那座塔。
:::

::: figure fig:fext-cbrt2-tower {fig=a5-fext-cbrt2-tower width=0.8}
从$\mathbb{Q}$到$\mathbb{Q}(\sqrt[3]{2}, \omega)$的两座塔。左：经过$\mathbb{Q}(\sqrt[3]{2})$，次数依次为 3 和 2。右：经过$\mathbb{Q}(\omega)$，次数依次为 2 和 3。两个乘积都是 6。
:::

@fig:fext-cbrt2-tower中的另一座塔经过$\mathbb{Q}(\omega)$，次数为 2。由 6 应用塔律得$[L : \mathbb{Q}(\omega)] = 3$，所以$x^3 - 2$在$\mathbb{Q}(\omega)$上仍不可约，而这一点直接验证会更困难。$\mathbb{Q}(\omega\theta)$和$\mathbb{Q}(\omega^2\theta)$是另外两个次数为 3 的中间域。第 6 章表明，这四个域连同两端，就是全部的中间域。

## 一个六次元素

设$\gamma = \sqrt 2 + \sqrt[3]{3}$。它在$\mathbb{Q}$上的次数是一个域的次数，塔律无需计算$\gamma$的任何次幂就能求出它。

::: example ex:fext-sqrt2-cbrt3 (√2 + ∛3 的次数)
首先，$\mathbb{Q}(\gamma) = \mathbb{Q}(\sqrt 2, \sqrt[3]{3})$。包含关系$\subseteq$是显然的。对于$\supseteq$，将$\gamma - \sqrt 2 = \sqrt[3]{3}$两边立方：
$$ \gamma^3 - 3\sqrt 2\,\gamma^2 + 6\gamma - 2\sqrt 2 = 3 , \qquad\text{so}\qquad \sqrt 2 = \frac{\gamma^3 + 6\gamma - 3}{3\gamma^2 + 2} . $$
所以$\sqrt 2 \in \mathbb{Q}(\gamma)$，然后$\sqrt[3]{3} = \gamma - \sqrt 2$也成立。现在令$L = \mathbb{Q}(\sqrt 2, \sqrt[3]{3})$。它包含$\mathbb{Q}(\sqrt 2)$次项（次数为2）和$\mathbb{Q}(\sqrt[3]{3})$次项（次数为3），因此2和3整除$[L : \mathbb{Q}]$除以@cor:fext-degree-divides，6也整除它。另一方面，$\sqrt[3]{3}$是$x^3 - 3$在$\mathbb{Q}(\sqrt 2)$上的根，所以$[L : \mathbb{Q}(\sqrt 2)] \le 3$且$[L : \mathbb{Q}] \le 6$。因此
$$ [\mathbb{Q}(\sqrt 2 + \sqrt[3]{3}) : \mathbb{Q}] = 6 . $$
:::

@fig:fext-tower展示了该论证所用的两座塔。

所以$\gamma$的最小多项式次数为6。@exr:fext-sqrt2-cbrt3-minpoly将其计算出来为
$$ x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1 , $$
并用下一节的方法进行检验，测试`numfield`可得到相同的多项式。

::: figure fig:fext-tower {fig=a5-fext-tower width=0.8}
$\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$的两座塔。经过$\mathbb{Q}(\sqrt 2)$时，各步的次数为 2 和 3；经过$\mathbb{Q}(\sqrt[3]{3})$时，各步的次数为 3 和 2。顶部的次数 6 是 2 和 3 的倍数。
:::

## 合成域

在两个例子中，顶部的域都是包含两个给定域的最小域。

::: definition def:fext-compositum (合成域)
设$E$和$F$是域$L$的子域。**合成域**$EF$是$L$中包含$E$和$F$的最小子域，即所有这样的子域的交集。
:::

::: lean def:fext-compositum
:::

如果$E = K(\alpha_1, \dots, \alpha_r)$且$F = K(\beta_1, \dots, \beta_s)$，那么$EF = K(\alpha_1, \dots, \alpha_r, \beta_1, \dots, \beta_s)$。所以$\mathbb{Q}(\sqrt 2)\mathbb{Q}(\sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$。合成域依赖于$L$：在合并$E$和$F$之前，它们必须位于同一个域中。为了给出其次数的上界，我们需要一个关于整环的引理。

::: lemma lem:fext-domain-field (有限维的整环是域)
设 $K$ 是一个域，$R$ 是一个含子环 $K$ 的整环。若 $R$ 作为 $K$ 上的向量空间具有有限维数，则 $R$ 是一个域。
:::

::: proof
设$r \in R$非零。映射$\mu_r \colon R \to R$，$x \mapsto rx$，是$K$-线性的。它也是单射，因为在整环中，$rx = 0$迫使$x = 0$。有限维空间到自身的单射线性映射是满射，所以对某个$x$有$rx = 1$。
:::

::: lean lem:fext-domain-field
:::

::: proposition prop:fext-compositum-degree (复合域的次数)
设$E$和$F$是$L/K$的中间域，且$E/K$是有限扩张。则：

1. $[EF : F] \le [E : K]$，因此$[EF : K] \le [E : K] \cdot [F : K]$。
2. 若$[E : K]$和$[F : K]$都有限且互素，则$[EF : K] = [E : K] \cdot [F : K]$。
:::

::: proof
1. 设$e_1, \dots, e_n$是$E$在$K$上的一组基，令$R$为所有形如$\sum_i f_ie_i$的和组成的集合，其中$f_i \in F$。它在乘法下封闭，因为每个$e_ie_j$都属于$E$，并且是$e_k$中元素的$K$线性组合。因此$R$是$L$的子环，包含$E$和$F$。由于它是域的子环，因此是整环，并且它作为$F$上的向量空间的维数至多为$n$。由@lem:fext-domain-field可知它是域，因此$EF \subseteq R$。另一包含关系成立，因为$EF$是包含$f_i$和$e_i$的域。所以$EF = R$且$[EF : F] \le n$。$F$上的塔律给出第二个上界。
2. 由1，$[EF : K]$是有限的。由@cor:fext-degree-divides，$[E : K]$和$[F : K]$都整除$[EF : K]$。它们互素，所以它们的乘积整除它，而由该乘积，1得以界定。
:::

::: lean prop:fext-compositum-degree
:::

第二部分再次给出@ex:fext-sqrt2-cbrt3的次数为6，其中$E = \mathbb{Q}(\sqrt 2)$，$F = \mathbb{Q}(\sqrt[3]{3})$。当这些次数不互素时，这个上界可能是严格的。

::: example ex:fext-compositum-strict (次数为6而不是9的复合域)
设$E = \mathbb{Q}(\theta)$和$F = \mathbb{Q}(\omega\theta)$是以$\theta = \sqrt[3]{2}$为公共子域的两个三次域。它们的复合域包含$\omega = \omega\theta/\theta$，所以它是$\mathbb{Q}(\theta, \omega)$，次数为$6 < 3 \cdot 3$。这里$[EF : F] = 2$小于$[E : K] = 3$。
:::

::: pitfall pit:fext-compositum-intersection (平凡交集不会使次数相乘。)
对于向量子空间，当$U \cap W = 0$时，$\dim(U + W) = \dim U + \dim W$成立。对域来说，这个类比不成立。在@ex:fext-compositum-strict中，$E \cap F$在$\mathbb{Q}$上的次数整除3，且不等于3，因为$E \neq F$（$E$是实数，而$F$不是）。所以$E \cap F = \mathbb{Q}$，并且仍有$[EF : \mathbb{Q}] = 6$，而不是9。互素的次数，如@prop:fext-compositum-degree所示，是可靠的检验条件；平凡交集则不是。
:::

::: check chk:fext-tower
1. $\mathbb{Q}(\sqrt[3]{2}, \omega)$中能有一个元素在$\mathbb{Q}$上的次数为4吗？
2. 求$[\mathbb{Q}(\sqrt[4]{2}, i) : \mathbb{Q}]$，已知$x^4 - 2$在$\mathbb{Q}$上不可约。
3. $\mathbb{Q}(\sqrt 2)$与$\mathbb{Q}(\sqrt 8)$在$\mathbb{R}$中的复合域是什么？它的次数是多少？
:::
