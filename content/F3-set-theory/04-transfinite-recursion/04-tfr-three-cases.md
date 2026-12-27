---
title: 递归的三种情况
---

大多数通过超限递归给出的定义，在每一步并不使用整个$F \restriction \alpha$。它们给出$F(0)$，从$F(\alpha)$得到$F(\alpha + 1)$，并在极限序数$\lambda$处，由所有先前值得到$F(\lambda)$，通常取这些值的上确界。本节说明这样的定义是@thm:tfr-recursion的一种情形。

## 三种情况

::: proposition prop:tfr-three-cases (三情形递归)
设$a$为一个集合，设$G_1$和$G_2$为所有集合上的类函数。存在且仅存在一个在序数上的类函数$F$，使得
1. $F(0) = a$;
2. $F(\alpha + 1) = G_1(F(\alpha))$ 对每个序数 $\alpha$；
3. $F(\lambda) = G_2(F \restriction \lambda)$ 对每个极限序数 $\lambda$。
:::

::: proof
在集合$g$上按情形定义类函数$G$：
$$ G(g) = \begin{cases} a & \text{if } g = \emptyset , \\ G_1(g(\beta)) & \text{if } g \text{ is a function with domain } \beta + 1 , \\ G_2(g) & \text{if } g \text{ is a function with domain a limit ordinal} , \\ \emptyset & \text{otherwise} . \end{cases} $$
由@prop:wo-three-kinds可知，这些情形互不重叠，因此集合论中的一个公式定义了$G$。设$F$为@thm:tfr-recursion在$G$上所取的值。于是$F \restriction 0 = \emptyset$，因此$F(0) = a$。函数$F \restriction (\alpha + 1)$的定义域是$\alpha + 1$，所以$F(\alpha + 1) = G_1(F(\alpha))$。对极限序数$\lambda$，有$F(\lambda) = G_2(F \restriction \lambda)$。由@prop:tfr-induction-three可知唯一性，证明与@prop:tfr-recursion-unique中的相同。
:::

::: lean prop:tfr-three-cases
:::

对于取值都是序数的函数，@fig:tfr-three-cases展示了最常见的极限法则$G_2(g) = \sup \operatorname{ran} g$。于是$F(\lambda) = \sup_{\beta < \lambda} F(\beta)$，它是不小于所有先前值的最小序数。

::: figure fig:tfr-three-cases {fig=f3-tfr-three-cases width=0.7}
一个用三种情形定义在不超过$\omega + 2$的序数上的函数$F$。值$F(0), F(1), F(2), \dots$不断增大。在极限序数$\omega$处，它同时使用所有先前的值，取其值的上确界，并以颜色标出。极限之后，每个值又由前一个值得到。
:::

## 例子

::: example ex:tfr-iterates (函数的迭代)
设$f$是从序数到序数的类函数，设$\alpha_0$为一个序数。由@prop:tfr-three-cases可知，存在且仅存在一个$F$，使得
$$ F(0) = \alpha_0 , \qquad F(\beta + 1) = f(F(\beta)) , \qquad F(\lambda) = \sup_{\beta < \lambda} F(\beta) . $$
对自然数$n$，$F(n) = f^n(\alpha_0)$表示把$f$作用于$\alpha_0$共$n$次的结果。值$F(\omega)$是所有这些结果的上确界。迭代越过$\omega$继续进行：$F(\omega + 1) = f(F(\omega))$，等等。4.5节使用前$\omega$步。
:::

::: example ex:tfr-ordinal-sum (序数的和)
固定一个序数$\alpha$。取$a = \alpha$，$G_1(\gamma) = \gamma + 1$，并令$G_2$为上确界函数，即@prop:tfr-three-cases给出函数$\beta \mapsto \alpha + \beta$：
$$ \alpha + 0 = \alpha , \qquad \alpha + (\beta + 1) = (\alpha + \beta) + 1 , \qquad \alpha + \lambda = \sup_{\beta < \lambda} (\alpha + \beta) . $$
由$\alpha + 1 = (\alpha + 0) + 1$可知，第二条规则在$\beta = 0$时与@def:wo-successor相符。下面看两个求和例子。首先，对每个自然数$n$，由归纳法可得$1 + n = n + 1$，因此$1 + \omega = \sup_{n < \omega} (n + 1) = \omega$。其次，$\omega + 1$是$\omega$的后继，因此$\omega + 1 > \omega$。于是$1 + \omega \ne \omega + 1$，所以序数的加法不满足交换律。第5章研究这种加法，并证明它正是把一个良序接在另一个良序之后所得的序型。
:::

::: example ex:tfr-stages (宇宙的阶段)
取$a = \emptyset$，$G_1(x) = \mathcal{P}(x)$，$G_2(g) = \bigcup \operatorname{ran} g$，由该命题得到集合
$$ V_0 = \emptyset , \qquad V_{\alpha + 1} = \mathcal{P}(V_\alpha) , \qquad V_\lambda = \bigcup_{\beta < \lambda} V_\beta . $$
对自然数$n$，$V_n$是@sec:zfc-hereditarily-finite中的集合$H_n$，而$V_\omega$是遗传有限集构成的集合$\mathrm{HF}$。第10章证明每个集合都属于某个$V_\alpha$。
:::

::: pitfall
必须给出极限法则。规则$F(0) = 0$和$F(\alpha + 1) = F(\alpha) + 1$只在$\omega$上定义了$F$，因为没有规则能到达$\omega$。两种极限法则的选择给出两个不同的函数：取上确界时，$F(\omega) = \omega$；在每个极限序数处取$F(\lambda) = 0$时，$F(\omega) = 0$，$F(\omega + 1) = 1$。
:::

::: check chk:tfr-three-cases
1. 设 $F(0) = 0$、$F(\alpha + 1) = F(\alpha) + 1$ 和 $F(\lambda) = \sup_{\beta < \lambda} F(\beta)$。证明对每个 $\alpha$，有 $F(\alpha) = \alpha$。
2. 计算 $2 + \omega$ 和 $\omega + 2$，遵循 @ex:tfr-ordinal-sum 的规则。它们相等吗？
3. 在@prop:tfr-three-cases的证明中，$G(g)$是$g = \{(0, 5)\}$的函数，该函数的定义域为$1$，对应值为$5$？
:::
