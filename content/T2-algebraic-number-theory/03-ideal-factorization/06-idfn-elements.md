---
title: 元素还剩下什么
---

现在我们从不回到数。同一个$K$中的整数$\alpha$的两种因式分解能相差多大？理想$(\alpha)$的素理想分解是唯一的，而类群决定了这些素理想如何组合成数。

## 因式分解是分组。

每一个非零且不是单位的$\alpha \in \mathcal{O}_K$都是不可约元素的乘积。如果$\alpha$不可约，则存在$\alpha = \beta\gamma$与$\lvert\operatorname{N}(\beta)\rvert$，使得$\lvert\operatorname{N}(\gamma)\rvert$小于$\lvert\operatorname{N}(\alpha)\rvert$且大于$1$，对范数进行归纳可完成证明。设
$$ (\alpha) = \mathfrak{p}_1\mathfrak{p}_2 \cdots \mathfrak{p}_r . $$ {#eq:idfn-element}
$\alpha$的因子生成某些$\mathfrak{p}_i$的乘积。因此，$\alpha$的因式分解就是把$\mathfrak{p}_1, \dots, \mathfrak{p}_r$分组，使每组的乘积是主理想，且组内没有任何更小的部分的乘积是主理想。这带来三个结论。

- $\alpha$不可约，当且仅当$r \geq 1$且$\mathfrak{p}_i$中任何非空但不取全部的乘积都不是主理想。
- $\alpha$仅有有限个不可约元素的因式分解，忽略单位和顺序。
- $\alpha$是素元，当且仅当$(\alpha)$是素理想，即$r = 1$。

由A7，@prop:dede-class-trivial，$\mathcal{O}_K$是唯一分解整环，当且仅当每个理想都是主理想，即$\operatorname{Cl}(K)$是平凡的。

::: example ex:idfn-no-gcd (没有最大公约数)
在$\mathbb{Z}[\sqrt{-5}]$中，数$6$和$2\alpha = 2 + 2\sqrt{-5}$有公因数$2$和$\alpha = 1 + \sqrt{-5}$。最大公因数必须同时被二者整除，所以它的范数既是$\operatorname{N}(2) = 4$的倍数，也是$\operatorname{N}(\alpha) = 6$的倍数。它还必须整除$\operatorname{N}(6) = 36$和$\operatorname{N}(2\alpha) = 24$。因此范数应为$12$，但方程$a^2 + 5b^2 = 12$无解。这些理想的最大公因数是$(6, 2\alpha) = \mathfrak{p}_2(\alpha) = \mathfrak{p}_2^2\mathfrak{p}_3$，其范数为$12$。
:::

## 两个类：长度保持不变

::: definition def:idfn-half-factorial (半因子环)
**半因子整环**是具有两个性质的整环。每个非零非单位元都是不可约元的乘积。同一元素的任意两种这样的因式分解，因子个数相同。
:::

::: lean def:idfn-half-factorial
:::

单位不计为因子。每个唯一分解整环都是半因子整环。因子的个数称为该因式分解的长度。

::: theorem thm:idfn-carlitz (至多两个类) {lean="none: the theorem of Carlitz needs a full count of the irreducible factors through the class group, which Mathlib does not have"}
如果$\operatorname{Cl}(K)$至多有两个元素，则$\mathcal{O}_K$是半因子整环。若类群的阶为$2$，且@eq:idfn-element的因式分解中，按指数计，包含$a$个主素因子和$b$个非主素因子，则$\alpha$的每种因式分解的长度都是$a + b/2$。
:::

::: proof
若$\operatorname{Cl}(K)$是平凡的，则$\mathcal{O}_K$是唯一分解整环。设$\operatorname{Cl}(K)$的阶为$2$。那么任意两个非主素理想的乘积都是主理想。

设$\pi$不可约，并设$(\pi)$是素理想$\mathfrak{p}_1, \dots, \mathfrak{p}_r$的乘积。这里$r \geq 1$。若其中一个是主理想，比如$\mathfrak{p}_i = (\gamma)$，则$\gamma$整除$\pi$且不是单位。于是$(\pi) = (\gamma)$和$r = 1$。若没有一个是主理想，则$r \geq 2$，因为$(\pi)$是主理想。乘积$\mathfrak{p}_1\mathfrak{p}_2$是主理想，所以$r = 2$。因此$(\pi)$是一个主素理想，或两个非主素理想的乘积。

现设$\alpha = \pi_1 \cdots \pi_k$，其中$\pi_i$不可约。@eq:idfn-element中每个主素理想用去一个因子$\pi_i$，非主素理想则成对使用。所以$k = a + b/2$，这个数只依赖于$\alpha$。
:::

@fig:idfn-lengths画出$6$和$21$在$\mathbb{Z}[\sqrt{-5}]$中的因式分解。

::: figure fig:idfn-lengths {fig=t2-idfn-lengths width=0.9}
左图：$(6)$在$\mathbb{Z}[\sqrt{-5}]$中的四个素因子。右图：$(21)$的四个素因子，其中$\mathfrak{p}_7 = (7, 3 + \sqrt{-5})$。这里没有主理想素因子，每条边对应一个不可约数，它是该边两端乘积的生成元。一个因式分解是一对边，两条边合起来覆盖全部四个因子，并用同一种线型画出。所有因式分解的长度都是$2$。
:::

右图显示了这三种因式分解。
$$ 21 = 3 \cdot 7 = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) = (4 + \sqrt{-5})(4 - \sqrt{-5}) . $$ {#eq:idfn-21}
在$\mathbb{Z}[\sqrt{-26}]$中，数$27$的因式分解长度分别为$3$和$2$。因此该定理再次表明，$\mathbb{Q}(\sqrt{-26})$多于两个类。

该定理的逆命题也成立。卡尔利茨于1960年证明，$\mathcal{O}_K$是半因子整环，当且仅当$\operatorname{Cl}(K)$至多有两个元素[@carlitz1960]。习题@exr:idfn-carlitz-converse利用两个事实证明这一点：群$\operatorname{Cl}(K)$是有限的，如第6章所示；并且每个类都含有$K$中的素理想。第二个事实对每个数域都成立，但这里不证明。

## 模在差一个理想的意义下保持不变

有限生成的无挠阿贝尔群是自由群。在$\mathcal{O}_K$上，这一结论要舍去一个理想才成立。设$M \neq 0$是有限生成无挠$\mathcal{O}_K$-模。由A7，@prop:dede-torsion-free，它是投射模。Steinitz定理由A6，@thm:proj-steinitz叙述，由A7，@thm:dede-steinitz证明：
$$ M \cong \mathcal{O}_K^{r-1} \oplus \mathfrak{a} $$ {#eq:idfn-steinitz}
对某个$r \geq 1$和某个非零理想$\mathfrak{a}$成立。$r$和类$[\mathfrak{a}]$由$M$决定，它们把$M$决定到同构。因此$M$是自由模，当且仅当$[\mathfrak{a}] = 1$；所有这样的模都是自由模，当且仅当$\operatorname{Cl}(K)$是平凡的。

::: example ex:idfn-modules (较大域的整数)
设$K \subseteq L$为数域，$r = [L : K]$。环$\mathcal{O}_L$是有限生成的无挠$\mathcal{O}_K$-模，所以$\mathcal{O}_L \cong \mathcal{O}_K^{r-1} \oplus \mathfrak{a}$。若$\mathcal{O}_K$的每个理想都是主理想，则$\mathcal{O}_L$有$\mathcal{O}_K$-基，正如我有$\mathbb{Z}$-基一样。一般情形下由类$[\mathfrak{a}]$决定。

一个和可以是自由的，即使它的组成部分不是。根据施泰尼茨定理的第一部分，$\mathfrak{p}_2 \oplus \mathfrak{p}_2 \cong \mathcal{O}_K \oplus \mathfrak{p}_2^2 = \mathcal{O}_K \oplus (2) \cong \mathcal{O}_K^2$在$\mathbb{Z}[\sqrt{-5}]$中，尽管$\mathfrak{p}_2$不是主项。
:::

::: check chk:idfn-elements
1. 每一个将$30$在$\mathbb{Z}[\sqrt{-5}]$中分解为不可约元素的因式分解的长度是多少？
2. $2$是$\mathbb{Z}[\sqrt{-26}]$中的素元吗？它不可约吗？
3. 下列$\mathbb{Z}[\sqrt{-5}]$-模$\mathfrak{p}_2 \oplus \mathfrak{p}_3$和$\mathbb{Z}[\sqrt{-5}] \oplus \mathfrak{p}_2$中哪些是自由模？
:::
