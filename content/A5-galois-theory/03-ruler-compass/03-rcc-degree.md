---
title: 次数判别法
---

@thm:rcc-tower描述了可构造数，但要证明一个数不可构造，我们需要一种不必遍历所有塔的判别法。在$\mathbb{Q}$上的次数就是这样的判别法。

## 旺策尔定理

::: theorem thm:rcc-wantzel (旺策尔定理) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
每一个可构造数$z$都是$\mathbb{Q}$上的代数数，其次数$[\mathbb{Q}(z) : \mathbb{Q}]$是 2 的幂。
:::

::: proof
由@thm:rcc-tower，存在一个二次扩张塔$\mathbb{Q} = K_0 \subset \dots \subset K_n$，且$z \in K_n$。由塔律$[K_n : \mathbb{Q}] = 2^n$，该扩张是有限的。因此$z$是代数数，且$\mathbb{Q} \subset \mathbb{Q}(z) \subset K_n$。由@cor:fext-degree-divides，$[\mathbb{Q}(z) : \mathbb{Q}]$整除$2^n$。$2^n$的所有因数都是形如$2^k$的幂，其中$k \leq n$。
:::

该定理给出一种判别法，只需一个数——次数。要证明$z$不可构造，找出它在$\mathbb{Q}$上的最小多项式，并检查其次数不是 2 的幂。这种判别法需要不可约性，而 A4 提供了相关工具：二次和三次情形的有理根（@thm:irrt-degree-three）、艾森斯坦判别法（@thm:irrt-eisenstein），以及模素数约化。

## 倍立方

::: theorem thm:rcc-cube (三次方与立方) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
（a）设$f \in \mathbb{Q}[x]$的次数为 3，且在$\mathbb{Q}$中没有根。那么$f$在$\mathbb{C}$中的任何根都不可构造。

（b）数$\sqrt[3]{2}$不可构造，所以只用直尺和圆规无法把立方体加倍。
:::

::: proof
（a）在自身数域中没有根的三次多项式是不可约的（@thm:irrt-degree-three）。因此，$f$除以它的首项系数后，就是它每个根的最小多项式，每个根的次数都是 3。由于 3 不是 2 的幂，根据@thm:rcc-wantzel，其中没有根可构造。

（b）多项式$x^3 - 2$没有有理根：根据有理根定理，它的根只能是$\pm 1, \pm 2$之一，但这些数的立方都不等于 2。由（a），$\sqrt[3]{2}$不可构造。体积为 2 的立方体，其棱长为$\sqrt[3]{2}$（以给定立方体的棱长为单位）。
:::

@fig:rcc-cube展示了两个立方体。已知单位边长，问题要求第二个立方体的边长。

::: figure fig:rcc-cube {fig=a5-rcc-cube width=0.7}
边长为 1 的立方体，和边长为$\sqrt[3]{2} \approx 1.26$的立方体，后者的体积是前者的两倍。边长$\sqrt[3]{2}$在$\mathbb{Q}$上是三次的，因此它不在任何二次扩张塔的顶端。
:::

这就是 S16 为@thm:cns-impossible(a) 预告的证明。@thm:rcc-cube(a) 稍强一些，因为它允许有理系数。

::: example ex:rcc-degree-examples (按次数来检验的四个数)
1. $\sqrt 2 + \sqrt 3$的次数是 4（@ex:fext-minpoly-sqrt23），是 2 的幂，并且由@prop:rcc-field可知它可构造。
2. $1 + \sqrt[3]{4}$不可构造。如果它可构造，那么$\sqrt[3]{4}$和$\sqrt[3]{2} = \sqrt[3]{4}^2/2$也可构造。
3. $\sqrt[6]{2}$的最小多项式是$x^6 - 2$，由艾森斯坦判别法在 2 处不可约。它的次数 6 不是 2 的幂，因此它不可构造。注意，6 是偶数：这种判别法要求次数是 2 的幂，而不是偶数。
4. $x^3 + x + 1$的实根不可构造，因为该三次方程没有有理根（$\pm 1$给出 3 和$-1$）。
:::

::: pitfall pit:rcc-power-not-enough (2 的幂是必要条件，不是充分条件)
@thm:rcc-wantzel说明可构造数的次数是 2 的幂，但并没有说逆命题成立。存在次数为 4 却不可构造的数；@sec:rcc-converse给出了一个例子。要证明一个数可构造，就要给出一个塔，如@thm:rcc-tower那样。
:::

::: check chk:rcc-degree
1. $\sqrt[4]{3}$是否可构造？$\sqrt[5]{3}$是否可构造？
2. $x^3 - 3x + 4$的实根是否可构造？
3. 数$z$在$\mathbb{Q}$上的次数是 12。数$z$可以构造吗？
:::
