---
title: 阿贝尔-鲁菲尼定理
---

一般多项式的群是$S_n$，A3证明了$S_n$可解当且仅当$n \leq 4$。伽罗瓦判定法把这两个事实结合起来。

::: theorem thm:quin-abel-ruffini (阿贝尔-鲁菲尼定理) {lean="none: Mathlib does not compute the Galois group of the general polynomial over the field of symmetric functions, and the computation is left to a later pass"}
设$K$是特征为0的域，并设$n \geq 5$。那么系数在$K$中、次数为$n$的一般多项式，在$K(s_1, \dots, s_n)$上不能用根式求解。
:::

::: proof
域$K(s_1, \dots, s_n)$的特征为0，因为它是$K$的扩域。由@thm:quin-general-group以及@def:quin-general-polynomial之后的讨论可知，一般多项式在该域上的伽罗瓦群是$S_n$。当$n \geq 5$时，群$S_n$不可解（@thm:solv-sn）。由伽罗瓦判定法（@thm:kumm-criterion），该多项式不能用根式求解。
:::

这个命题就是**阿贝尔-鲁菲尼定理**。当$n \leq 4$时，同样的论证方向相反：$S_n$可解，所以一般多项式可以用根式求解，第8章已经给出了这些公式。

@fig:quin-tower-fails展示了根式塔在哪里受阻。一个根式塔给出一串子群，每一步的商群都是阿贝尔群。塔的第一步可以到达$A_n$，也就是$\sqrt{\Delta}$的不变群，其中$\Delta = \delta^2$，这里$\delta = \prod_{i<j} (t_i - t_j)$（@exr:quin-general-discriminant）。在$A_n$以下，任何一步都不可能。当$n \geq 5$时，群$A_n$是单群，所以它唯一的正规子群是$1$和$A_n$，而$A_n$不是阿贝尔群。

::: figure fig:quin-tower-fails {fig=a5-quin-tower-fails width=0.9}
一般五次方程。左图：导出列中的$S_5$终止于$A_5$，因为$A_5' = A_5$；边上标出下标。右图：对应的域。步骤$E \subset E(\sqrt\Delta)$是一个平方根。从$E(\sqrt\Delta)$到$F$的步骤涉及阶为60的单群$A_5$，没有任何根式步骤能到达它。
:::

## 定理说明了什么

用根式表示的五次方程公式，是基于系数$s_1, \dots, s_5$、通过域运算和开方构造的表达式。它会给出一般五次方程的一个根，该根属于$K(s_1, \dots, s_5)$的根式扩张。阿贝尔-鲁菲尼定理指出，这样的表达式不存在。

该定理并没有直接说明系数为有理数的某一次多项式的情况。多项式$x^5 - 2$可以用根式求解，$x^5 - 5x + 12$也可以，它的群在@sec:quin-solvable中讨论过。一般多项式的群是最大的可能群，把字母换成数只能让群变小（@pit:quin-specialize）。要证明某个五次多项式不能用根式求解，我们必须算出它的群，就像@sec:quin-example那样做。

该定理并未否定其他方法。任何具有有理系数的多项式的根都可以计算到任意精度，例如通过二分法或牛顿法。它们甚至可以用除根号以外的函数表示成闭式表达，如@sec:quin-beyond所述。该定理是关于某一种公式形式的。

::: pitfall pit:quin-one-polynomial (“一般”不等于“每一个”)
「五次方程没有通解公式」并不表示每一个五次方程都无法求解。它指的是不存在一个对所有五次方程都适用、仅由系数通过根式表达的统一公式。许多五次方程，例如$x^5 - 2$，是可以用根式求解的。
:::

## 鲁菲尼与阿贝尔

鲁菲尼于1799年作出了第一个证明[@ruffini1799]，该证明出自一本书，全书超过500页。他指出，五个字母的函数在置换下只取很少几个值，这是一种参照拉格朗日思路的计数论证。他的证明有一个漏洞：他假设公式中的每个根式都是根的有理函数（@exr:quin-ruffini1799）。阿贝尔在1824年的一本小册子中给出了一个证明，并在1826年的完整证明中补上了这个漏洞[@abel1826b]。伽罗瓦判定法解释了这两个证明，并且还涵盖了他们没有涉及的个别方程。

::: check chk:quin-abel-ruffini
1. $\mathbb{Q}$上的一般四次多项式是否可以用根式求解？第8章的哪个结果说明了这一点？
2. 举一个$\mathbb{Q}$上可用根式求解的五次多项式，并写出它的群。
3. 在@fig:quin-tower-fails中，$A_5$的不变域是哪一个？为什么它是$E$的根式扩张？
:::
