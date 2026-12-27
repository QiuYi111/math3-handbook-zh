---
title: 根在哪里？
---

域$K$上的多项式可能在$K$中没有根。第一章逐个添加根。本节一次性要求找到所有根，先从三个小的多项式开始。

1. 多项式$x^2 + 1$在$\mathbb{R}$中没有根，因为实数的平方不为负。在$\mathbb{C} = \mathbb{R}(i)$中，它分解为$(x - i)(x + i)$。
2. 多项式$x^2 - 2$在$\mathbb{Q}$中没有根。在$\mathbb{Q}(\sqrt 2)$中，它分解为$(x - \sqrt 2)(x + \sqrt 2)$。
3. 多项式$x^2 + x + 1$在$\mathbb{F}_2$中没有根，因为它在0和1处的值都是1。在$\mathbb{F}_4 = \mathbb{F}_2(\alpha)$中，当$\alpha^2 = \alpha + 1$时，它分解为$(x - \alpha)(x - \alpha - 1)$。事实上，$\alpha + (\alpha + 1) = 1$，$\alpha(\alpha + 1) = \alpha^2 + \alpha = 1$，而由于在$\mathbb{F}_2$中$-1 = 1$成立，这正是它的系数。

在这几种情形中，一个根就足够了。一旦域中含有一个首一二次多项式的一个根，另一个根就是$x$的系数的相反数减去第一个根。因此，该域包含两个根。

::: definition def:splf-splits (多项式的分裂)
设$L/K$为一个扩张，$f \in K[x]$为次数为$n \geq 1$的多项式。则$f$在$L$上**分裂**当且仅当
$$ f = c\,(x - \alpha_1)(x - \alpha_2) \cdots (x - \alpha_n) $$
其中$c \in K$，$\alpha_1, \dots, \alpha_n \in L$。在$L$上分裂的多项式，是指在$L$上分裂的多项式。
:::

::: lean def:splf-splits
:::

$\alpha_i$不必互异，$c$是$f$的首项系数。如果$f$在$L$上分裂，那么$\alpha_1, \dots, \alpha_n$都是它在$L$中的根，也是它在任何更大域中的根。更大域中的一个根$\beta$给出$c\prod(\beta - \alpha_i) = 0$，因此$\beta$是某个$\alpha_i$。根据因式定理（A4，@prop:pring-factor-theorem），$f$在$L$上分裂，当且仅当它在$L$中有$n$个根（计重数）。

::: proposition prop:splf-split-factors (分裂与因式)
设$L/K$为扩张，$f = gh$，其中$g, h \in K[x]$的次数至少为1。那么$f$在$L$上分裂，当且仅当$g$和$h$都在$L$上分裂。
:::

::: proof
如果$g$和$h$都分裂，那么把它们的分解式乘起来，就得到$f$的一个分解式。反过来，设$f$按@def:splf-splits的方式分裂。环$L[x]$是主理想整环，因此有唯一分解（A4，@thm:ufd-pid-ufd），而$f$在$L[x]$中的不可约因子就是这些$x - \alpha_i$。所以$f$在$L[x]$中的每个因子，特别是$g$和$h$，都是其中若干个的乘积乘以一个常数。
:::

::: lean prop:splf-split-factors
:::

## 2 的立方根

现在取$\mathbb{Q}$上的$f = x^3 - 2$，其中$\theta = \sqrt[3]{2}$。在$\mathbb{Q}(\theta)$中，该多项式有根$\theta$，除以$x - \theta$得到
$$ x^3 - 2 = (x - \theta)(x^2 + \theta x + \theta^2) . $$
二次因子的判别式为$\theta^2 - 4\theta^2 = -3\theta^2 < 0$，因此它没有实根。域$\mathbb{Q}(\theta)$包含于$\mathbb{R}$，所以$x^3 - 2$不在$\mathbb{Q}(\theta)$上分裂。另外两个根是$\omega\theta$和$\omega^2\theta$，位于@fig:splf-opening的三角形顶点处。这里一个根不够用。

同样的论证也适用于另外两个根。把$x$的类映到$\omega\theta$的映射$\mathbb{Q}[x]/(x^3 - 2) \to \mathbb{Q}(\omega\theta)$是同构（@thm:fext-simple-structure）。把它与$\theta$的同类映射的逆复合，得到一个同构$\mathbb{Q}(\theta) \to \mathbb{Q}(\omega\theta)$，它把$\theta$映到$\omega\theta$。如果$x^3 - 2$在$\mathbb{Q}(\omega\theta)$上分裂，那么逆同构会使它在$\mathbb{Q}(\theta)$上分裂。因此，没有$\mathbb{Q}$上次数为3的域包含全部三个根。

包含全部三个根的域包含$\theta$和$\omega = \omega\theta/\theta$，所以包含$\mathbb{Q}(\theta, \omega)$。该域在$\mathbb{Q}$上的次数为6（@ex:fext-cbrt2-omega）。因此，开头问题的答案是6，即一个根的次数的两倍。

::: pitfall pit:splf-one-root (一个根不能给出所有根)
对于二次多项式，一个根可以推出另一个根。对于三次多项式，这未必成立：$\mathbb{Q}(\sqrt[3]{2})$包含$x^3 - 2$的一个根，却缺少另外两个根。有些三次多项式，一个根就够了。@ex:splf-cubic-one-root说明，$x^3 - 3x + 1$的每个根都是其他任一根本身的多项式。
:::

::: check chk:splf-roots
1. $x^2 + 1$在$\mathbb{F}_2$上分裂吗？在$\mathbb{F}_3$上呢？在$\mathbb{F}_5$上呢？
2. 把$x^4 - 4$分别在$\mathbb{Q}$、$\mathbb{Q}(\sqrt 2)$和$\mathbb{Q}(\sqrt 2, i)$上分解。它在这些域中的哪个域上分裂？
3. 设$f \in K[x]$是二次多项式，有一个根$\alpha \in L$。用$\alpha$和$f$的系数表示另一个根。
:::
