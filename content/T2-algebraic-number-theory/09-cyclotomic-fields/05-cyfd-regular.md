---
title: 正规素数
---

在1847年的证明中，我们有一个理想$\mathfrak{a}$，它的$p$次幂是主理想，而我们希望$\mathfrak{a}$本身就是主理想。本节给那些总能做到这一点的素数起一个名字。然后我们看最初的几个例子，以及著名的域$\mathbb{Q}(\zeta_{23})$。

## 定义

如果两个理想之一等于另一个乘以域中的某个非零元素，就说它们属于同一个类。$\mathfrak{a}$的类是$[\mathfrak{a}]$，而主理想构成理想类群中的类$1$。

::: definition def:cyfd-regular (正则素数)
一个奇素数$p$是**正规素数**，如果$\mathbb{Q}(\zeta_p)$的理想类群中没有阶为$p$的元素。否则，它是不正规素数。
:::

::: lean def:cyfd-regular
:::

::: lemma lem:cyfd-regular
设$p$是正规素数，设$\mathfrak{a}$是$\mathbb{Z}[\zeta]$的一个非零理想，并且$\mathfrak{a}^p$是主理想。那么$\mathfrak{a}$是主理想。
:::

::: proof
我们有$[\mathfrak{a}]^p = 1$，所以$[\mathfrak{a}]$的阶整除素数$p$。阶$p$不会出现，所以$[\mathfrak{a}] = 1$。
:::

::: lean lem:cyfd-regular
:::

::: remark rem:cyfd-class-number
大多数书这样定义正规素数：$p$不整除$\mathbb{Q}(\zeta_p)$的类数，即理想类群的阶。这两种定义相同，因为该群是有限的，而有限群有阶为$p$的元素，当且仅当$p$整除它的阶（凯莱定理，见 A3）。第六章证明了该群是有限的。我们的定义不需要这个事实，本章中也没有地方用到它。
:::

证明$p$是正规素数的最简单方法，是证明$\mathbb{Z}[\zeta]$的所有理想都是主理想。当$p$较小时，用带余除法就能做到。

::: proposition prop:cyfd-euclidean (两个欧几里得环) {lean="none: this library has not stated the norm inequality and the Euclidean property yet"}
设$p$是$3$或$5$。对任意满足$\beta \neq 0$的$\alpha, \beta \in \mathbb{Z}[\zeta_p]$，都存在$\kappa \in \mathbb{Z}[\zeta_p]$，使得
$$ \lvert \operatorname{N}(\alpha - \kappa\beta) \rvert < \lvert \operatorname{N}(\beta) \rvert . $$
所以$\mathbb{Z}[\zeta_p]$是欧几里得整环，它的每个理想都是主理想，因此$3$和$5$都是正规素数。
:::

::: proof
范数是乘性的。所以，对每个$x \in \mathbb{Q}(\zeta_p)$，只要在$\mathbb{Z}[\zeta_p]$中找出一个元素$\kappa$，使它满足$\lvert\operatorname{N}(x - \kappa)\rvert < 1$，再把它用于$x = \alpha/\beta$就行了。当$p = 3$时，$x$的范数是$\lvert x \rvert^2$。$\mathbb{Z}[\zeta_3]$是边长为$1$的等边三角形的顶点，这些三角形铺满平面（@fig:cyfd-hexagonal）。三角形中离三个顶点最远的点是中心，距离为$\frac{1}{\sqrt3}$。所以存在$\kappa$满足$\operatorname{N}(x - \kappa) \leq \frac13$。当$p = 5$时，这个环不是平面上的格，可以考虑所有共轭的模平方之和$\lvert\sigma(x)\rvert^2$。@exr:cyfd-euclidean-five要求给出这个证明。欧几里得整环是主理想整环（A4，@thm:ufd-euclidean-pid），所以只有一个理想类。
:::

::: figure fig:cyfd-hexagonal {fig=t2-cyfd-hexagonal width=0.8}
平面上的环$\mathbb{Z}[\zeta_3]$，其中画出范数为$3$、$4$、$7$、$13$、$19$、$25$的素元。每个素元连同它的六个相伴元，构成一个六边形的顶点。平面上任一点到该环中某点的距离都不超过$\frac{1}{\sqrt3}$。
:::

所以，对指数$3$和$5$，拉梅的第二步是正确的，只是要多乘一个单位因子。除法在另外几个域中也成立，但并非对所有$p$都成立，因为当$p$很大时，并非每个理想都是主理想。

## p = 23 的域

由@ex:ramk-zeta23可知，数$2$在$\mathbb{Z}[\zeta_{23}]$中有两个素因子。下面我们证明，这两个素因子都不是主理想，所以环中没有任何数的范数是$2^{11}$。

::: proposition prop:cyfd-twenty-three (唯一分解不成立) {lean="none: the proof computes the ideals over 2 in the field of the 23rd roots of unity explicitly, which Mathlib does not do"}
在$\mathbb{Z}[\zeta_{23}]$中，位于$2$上方的两个素理想不是主理想，它们的类的阶都是$3$。所以$\mathbb{Z}[\zeta_{23}]$没有唯一分解。
:::

::: proof
设$L = \mathbb{Q}(\zeta_{23})$，并设$K = \mathbb{Q}(\sqrt{-23})$。由于$-23 \equiv 1 \pmod 4$，$K$是$L$的二次子域。

*在$K$中。* 我们有$-23 \equiv 1 \pmod 8$，所以$(2) = \mathfrak{p}\mathfrak{p}'$，其中有两个范数为$2$的素理想（@prop:ramk-quadratic）。$K$中的任意整数都可写成$\frac{a + b\sqrt{-23}}{2}$，其中$a \equiv b \pmod 2$是整数。如果$\mathfrak{p}$由它生成，那么$a^2 + 23b^2 = 8$。此方程无解：由$b = 0$得$a^2 = 8$；由$b \neq 0$可知左边至少为$23$。所以$\mathfrak{p}$不是主理想。现在设$\delta = \frac{3 + \sqrt{-23}}{2}$。它的范数是$\frac{9 + 23}{4} = 8$，并且$2 \nmid \delta$，因为$\frac{\delta}{2} = \frac{3 + \sqrt{-23}}{4}$不是整数。所以$(\delta)$是三个范数为$2$的素理想的乘积，而$\mathfrak{p}$和$\mathfrak{p}'$不会同时出现。因此$(\delta)$等于$\mathfrak{p}^3$或$\mathfrak{p}'^3$。另一个理想的立方由$\bar\delta$生成。所以$\mathfrak{p}$的类的阶是$3$。

*在$L$中。* 素数$2$在$L$和$K$中都满足$g = 2$，并且它不分歧。所以在$\mathfrak{p}$上方只有一个素理想$\mathfrak{P}$属于$L$的整数环，且$\mathfrak{p}\mathcal{O}_L = \mathfrak{P}$。它的立方由$\delta$或$\bar\delta$生成。因此$[\mathfrak{P}]$的阶是$1$或$3$。

假设$\mathfrak{P} = (\alpha)$。设$H = \operatorname{Gal}(L/K)$，它是阶为$11$的群，令$\beta = \prod_{\sigma \in H}\sigma(\alpha)$。这是$K$中的一个整数。每个$\sigma \in H$都固定$\mathfrak{p}$，所以$\sigma(\mathfrak{P}) = \mathfrak{P}$，并且$\beta\mathcal{O}_L = \mathfrak{P}^{11} = \mathfrak{p}^{11}\mathcal{O}_L$。$K$的不同理想在$L$中仍对应不同的理想（@lem:idfn-extension）。所以在$K$中$\mathfrak{p}^{11} = (\beta)$，且$11$是$[\mathfrak{p}]$的阶$3$的倍数。这是矛盾的。所以$\mathfrak{P}$不是主理想，其类的阶是$3$。对另一个素理想同样成立，它就是$\bar{\mathfrak{P}}$。具有非主理想的戴德金整环没有唯一分解（A7，@prop:dede-class-trivial）。
:::

证明比较了两个域。小域$K$中阶为$3$的类，在$L$中不会变成零类，因为扩张次数$11$与$3$互素。取到$K$的范数会把它带回来。

::: example ex:cyfd-twenty-three (一个元素有两种不同的分解)
设$\eta$是@ex:cyfd-periods在$p = 23$时的周期，所以$\eta\bar\eta = 6$。那么在$\mathbb{Z}[\zeta_{23}]$中$2 \cdot 3 = \eta\bar\eta$。数$2$是不可约元。的确，$(2) = \mathfrak{P}\bar{\mathfrak{P}}$，而任何真因子都会生成$\mathfrak{P}$或$\bar{\mathfrak{P}}$。但$2$不整除$\eta$或$\bar\eta$，因为在$2$上方的两个素理想中，只有一个包含$\eta$。所以$2$是不可约元，但不是素元。
:::

对于$p < 23$，环$\mathbb{Z}[\zeta_p]$具有唯一分解性，而对于所有素数$p \geq 23$，它都不具备。我们不加证明地陈述这两部分。它们属于马斯利与蒙哥马利[@masleymontgomery1976]（@exr:cyfd-class-number-one）的一个定理。对于$p = 19$，第五章中的界限涉及$105{,}900$，因此第一部分也并非简单的计算。因此，基于数值的论证涵盖了七个奇素数。我们类的阶$3$不是$23$的倍数，因此对指数$23$无害。$\mathbb{Q}(\zeta_{23})$的类数为$3$，我们不加证明地陈述这一点，所以$23$是正则的。

::: check chk:cyfd-regular
1. 用除法求$5 + \zeta_3$与$3$在$\mathbb{Z}[\zeta_3]$中的最大公因数。
2. 假设一个域的类群为$\mathbb{Z}/3\mathbb{Z}$，且$\mathfrak{a}^{23}$是主理想的。证明$\mathfrak{a}$是主理想的。
3. $L$ 的证明中为何使用了 $11$ 不是 $3$ 的倍数这一条件？
:::
