---
title: 理想数
---

Kummer在理想出现之前就遇到了唯一分解的失效，当时他研究的是环$\mathbb{Z}[\zeta]$，其中有素数阶单位根$\zeta$。T1说他用理想数修补了证明。他加入了不在环中的除子，并用它所整除的数来描述每个这样的除子[@kummer1847]。本节为每个具有主幂的理想找到这样一个除子。它是一个真正的数，但位于更大的域中。

## 大域中的理想

设$K \subseteq L$为数域。理想$\mathfrak{a}$是$\mathcal{O}_K$的一个理想，它生成$\mathcal{O}_L$的扩张理想$\mathfrak{a}\mathcal{O}_L$，即所有有限和$\sum x_iy_i$（其中$x_i \in \mathfrak{a}$且$y_i \in \mathcal{O}_L$）构成的集合。分式理想也使用同样的术语。由生成元可以看出$(\mathfrak{a}\mathfrak{b})\mathcal{O}_L = \mathfrak{a}\mathcal{O}_L \cdot \mathfrak{b}\mathcal{O}_L$和$(\alpha\mathcal{O}_K)\mathcal{O}_L = \alpha\mathcal{O}_L$。下面的引理说明这里没有丢失任何信息。

::: lemma lem:idfn-extension (扩张不丢失任何信息) {lean="none: this library has it only for integral ideals, not for fractional ideals"}
设$K \subseteq L$为数域，$\mathfrak{a}$是$\mathcal{O}_K$的一个非零分式理想。则$\mathfrak{a}\mathcal{O}_L \cap K = \mathfrak{a}$。因此，$\mathcal{O}_K$中的不同理想生成$\mathcal{O}_L$中的不同理想。
:::

证明见@exr:idfn-extension。对任意环扩张，该引理不成立：$\mathbb{Z}$的每个非零理想都生成整个环$\mathbb{Q}$。

## 每个理想对应一个数

::: definition def:idfn-ideal-number (理想数)
设$\mathfrak{a}$是$\mathcal{O}_K$的一个非零理想。$\mathfrak{a}$的**理想数**是某个包含$K$的数域$L$中的一个整数$\beta$，满足$\mathfrak{a}\mathcal{O}_L = \beta\mathcal{O}_L$。
:::

::: lean def:idfn-ideal-number
:::

::: theorem thm:idfn-ideal-numbers (理想化作数) {lean="none: the proof adjoins an m-th root of an element, bounds the degree of the extension and factors the ideal in the larger ring of integers, a long argument that Mathlib does not have"}
设$\mathfrak{a}$是$\mathcal{O}_K$的一个非零理想，且$\mathfrak{a}^m = \alpha\mathcal{O}_K$，其中$m \geq 1$。设$\beta$是$x^m - \alpha$在$K$的一个扩张中的根，并设$L = K(\beta)$。则$[L : K] \leq m$，且$\beta$是$\mathfrak{a}$的理想数。此外
$$ \mathfrak{a} = \{x \in \mathcal{O}_K : \beta \text{ divides } x \text{ in } \mathcal{O}_L\} . $$ {#eq:idfn-divisible}
:::

::: proof
$\beta$在$K$上的最小多项式整除$x^m - \alpha$，所以$[L : K] \leq m$。数$\beta$在$\mathcal{O}_K$上是整的，所以由 A7，@prop:intx-tower，它属于$\mathcal{O}_L$。在$\mathcal{O}_L$中我们有
$$ (\mathfrak{a}\mathcal{O}_L)^m = \mathfrak{a}^m\mathcal{O}_L = \alpha\mathcal{O}_L = (\beta\mathcal{O}_L)^m . $$
对$L$的每个素理想$\mathfrak{P}$，这给出$m\,v_{\mathfrak{P}}(\mathfrak{a}\mathcal{O}_L) = m\,v_{\mathfrak{P}}(\beta)$。因此两个理想有相同的指数，从而$\mathfrak{a}\mathcal{O}_L = \beta\mathcal{O}_L$。由@lem:idfn-extension，$x \in \mathcal{O}_K$属于$\mathfrak{a}$当且仅当它属于$\mathfrak{a}\mathcal{O}_L = \beta\mathcal{O}_L$，而这正是@eq:idfn-divisible。
:::

由@eq:idfn-divisible，该理想就是$\mathcal{O}_K$中所有能被$\beta$整除的数构成的集合。因此，库默尔的除子与迪德金的理想是同一个对象的两种描述。较大的域取决于选择，而理想并不取决于选择。

::: example ex:idfn-sqrt-2 ($\mathfrak{p}_2$背后的数)
在$\mathbb{Z}[\sqrt{-5}]$中有$\mathfrak{p}_2^2 = (2)$。因此$\sqrt 2$是域$L = \mathbb{Q}(\sqrt{-5}, \sqrt 2)$中$\mathfrak{p}_2$的理想数。数$x \in \mathbb{Z}[\sqrt{-5}]$属于$\mathfrak{p}_2$当且仅当$x/\sqrt 2$是代数整数。对于$x = 1 + \sqrt{-5}$，商$\gamma = (1 + \sqrt{-5})/\sqrt 2$的平方是$-2 + \sqrt{-5}$，所以它是$x^4 + 4x^2 + 9$的根。由$\gamma' = (1 - \sqrt{-5})/\sqrt 2$得到$\gamma\gamma' = 3$和$\sqrt 2\,\gamma = 1 + \sqrt{-5}$。因此$6$的两个因式分解在$\mathcal{O}_L$中有共同加细，
$$ 6 = \sqrt 2 \cdot \sqrt 2 \cdot \gamma \cdot \gamma' . $$
$\gamma$和$\gamma'$是$\mathfrak{p}_3$与$\mathfrak{p}_3'$的理想数，因为$\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$。@fig:idfn-ideal-number显示了$\mathfrak{p}_2$及其除以$\sqrt 2$的商。
:::

::: figure fig:idfn-ideal-number {fig=t2-idfn-ideal-number width=0.95}
左：在$\mathbb{Z}[\sqrt{-5}]$的点中，理想$\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$。右：$x \in \mathfrak{p}_2$的数值$x/\sqrt 2$，在同一尺度下。它们都是代数整数，右边的格点具有与$\mathbb{Z}[\sqrt{-5}]$相同面积的单元。
:::

::: example ex:idfn-cube-root ($\mathfrak{q}$中的数)
在$\mathbb{Z}[\sqrt{-26}]$中，我们有$\mathfrak{q}^3 = (1 + \sqrt{-26})$。因此，$\mathfrak{q}$有一个理想数$\rho$，满足$\rho^3 = 1 + \sqrt{-26}$。我们在$\mathbb{C}$中取$K$和$\rho$。设$\rho'$为$\rho$的复共轭，满足$\rho'^3 = 1 - \sqrt{-26}$。于是$(\rho\rho')^3 = 27$，且$\rho\rho' = \lvert \rho \rvert^2 > 0$，因此$\rho\rho' = 3$。$27$的两种因式分解都是把$\rho\rho\rho\rho'\rho'\rho'$中的数分组，即把现在的数分组。和$\theta = \rho + \rho'$满足
$$ \theta^3 = \rho^3 + \rho'^3 + 3\rho\rho'\theta = 2 + 9\theta . $$ {#eq:idfn-theta}
它在@sec:idfn-equations中再次出现。
:::

::: remark rem:idfn-all-ideals (一个域容纳所有理想)
设$\operatorname{Cl}(K)$有限，设$\mathfrak{a}_1, \dots, \mathfrak{a}_h$是$\mathcal{O}_K$的理想，代表各个理想类。对每一个这样的理想，向$K$添加一个理想数。在所得到的域$L$中，$\mathcal{O}_K$的每个理想都变为主理想，因为$\mathfrak{a} = \lambda\mathfrak{a}_i$给出$\mathfrak{a}\mathcal{O}_L = \lambda\mathfrak{a}_i\mathcal{O}_L$。但$\mathcal{O}_L$可能有不再有生成元的新理想。此外，$K$中任意两个不同时为$0$的整数，在$\mathcal{O}_L$中都有最大公因数，并且这个最大公因数是它们的一个组合（@exr:idfn-gcd）。
:::

::: check chk:idfn-ideal-numbers
1. 找出$\mathbb{Z}[\sqrt{-6}]$中理想$(2, \sqrt{-6})$的理想数。
2. 用@eq:idfn-divisible判断$7 + 3\sqrt{-5}$是否在$\mathfrak{p}_2$中。求$\sqrt 2$所给出的商，并求这个商的平方。
3. $\mathfrak{a}$的理想数是否由$\mathfrak{a}$和$L$确定？
:::
