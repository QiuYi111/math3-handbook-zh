---
title: 超限归纳法
---

对$\mathbb{N}$（@thm:strong-induction）进行强归纳法：如果一个性质在每次对所有小于$n$的数都成立时都对$n$成立，那么它对所有$n$都成立。该证明只用到一点：每个非空自然数集都有最小元素。每个良序都具有这一性质，所以同样的证明适用于每个良序，也适用于所有序数构成的类。

## 关于良序的归纳法

对于良序$(W, <)$和$a \in W$，段$W_a = \{x \in W : x < a\}$是$a$下方的所有点的集合，如@def:wo-initial-segment所示。

::: theorem thm:tfr-induction (超限归纳法)
1. 设$(W, <)$为一个良序，且设$A \subseteq W$。假设对每个$a \in W$，若$W_a \subseteq A$则$a \in A$。则$A = W$。
2. 设$\varphi(x)$为一个公式。假设对每个序数$\alpha$，若$\varphi(\beta)$对所有$\beta < \alpha$成立，则$\varphi(\alpha)$成立。那么$\varphi(\alpha)$对每个序数$\alpha$成立。
:::

::: proof
1. 假设$A \ne W$。则$W \setminus A$是$W$的一个非空子集，它有最小元$a$。每个$x < a$都在$A$中，因为$a$是最小的，所以$W_a \subseteq A$。由假设可得$a \in A$，矛盾。
2. 假设$\varphi(\gamma)$对某个序数$\gamma$不成立。由分离公理，$S = \{\beta \in \gamma + 1 : \neg \varphi(\beta)\}$是一个集合。因为$\gamma \in S$，它是一个非空的序数集合，所以由@prop:wo-sup可知它有最小元素$\alpha$。每个$\beta < \alpha$都在$\gamma + 1$中而不在$S$中，因此$\varphi(\beta)$成立。由假设可得$\varphi(\alpha)$，矛盾。
:::

::: lean thm:tfr-induction
:::

该定理的原理是**超限归纳法**。假设就是归纳步骤，没有单独的基例。对于$W$的最小点$a$，段$W_a$是空集，所以$a$这一步要求你在没有任何帮助的情况下证明$a \in A$。

第二部分是关于所有序数类的陈述，而这个类不是集合（@thm:wo-burali-forti）。因此它是一个模式：对每一个公式$\varphi$都有一条定理。证明转向集合$\gamma + 1$以寻找最小反例，因为所有反例的类未必是集合。

## 三种情况

实际操作中，步骤$\alpha$分为三种情况，因为每个序数要么是$0$，要么是后继序数，要么是极限序数（@prop:wo-three-kinds）。

::: proposition prop:tfr-induction-three (归纳法，分三种情况)
设$\varphi(x)$为一个公式。假设
1. $\varphi(0)$成立；
2. 对每个序数$\alpha$，$\varphi(\alpha)$蕴含$\varphi(\alpha + 1)$；
3. 对每个极限序数$\lambda$，若$\varphi(\beta)$对所有$\beta < \lambda$成立，则$\varphi(\lambda)$成立。

则对每个序数$\alpha$，$\varphi(\alpha)$成立。
:::

::: proof
我们检验@thm:tfr-induction的假设。设$\alpha$为一个序数，对所有$\beta < \alpha$都有$\varphi(\beta)$。若$\alpha = 0$，则由1可知$\varphi(\alpha)$成立。若$\alpha = \beta + 1$，则有$\beta < \alpha$，因此$\varphi(\beta)$成立，由2得$\varphi(\alpha)$。若$\alpha$是极限序数，则由3得$\varphi(\alpha)$。
:::

::: lean prop:tfr-induction-three
:::

::: example ex:tfr-increasing (递增映射使序数变大。)
设$f$是从序数到序数的类函数，且严格递增：$\alpha < \beta$蕴含$f(\alpha) < f(\beta)$。则对每个序数$\alpha$，都有$\alpha \le f(\alpha)$。我们通过@thm:tfr-induction来证明它。假设对每个$\beta < \alpha$都有$\beta \le f(\beta)$。对于$\beta < \alpha$，可得$\beta \le f(\beta) < f(\alpha)$。因此，$\alpha$中的每个元素都低于$f(\alpha)$，即$\alpha \subseteq f(\alpha)$，且$\alpha \le f(\alpha)$。这正是所有序数类的@lem:wo-increasing，第4.5节用到了它。
:::

::: pitfall
不要忘记极限情况。设$\varphi(\alpha)$表示$\alpha$是有限的。那么$\varphi(0)$成立，且$\varphi(\alpha)$蕴含$\varphi(\alpha + 1)$。但$\varphi(\omega)$不成立。情形1和情形2都能走到每个自然数，只有情形3能把结论推到$\omega$。
:::

## 归纳需要良序

第1部分的证明只用了一个事实：$W$的每个非空子集都有最小元。没有这个事实，该原理就不成立。在带有通常顺序的$\mathbb{Z}$上，令$A = \emptyset$。对每个$a \in \mathbb{Z}$，小于$a$的整数集合都不是$A$的子集，所以对每个$a$假设都成立。但$A \ne \mathbb{Z}$。下一节将说明，不需要线性序：只要每个非空子集都有极小元就够了。

::: check chk:tfr-induction
1. 设$W = \omega + 1$。元素$a$属于$W$时，哪些满足$W_a = \emptyset$？哪些满足$W_a = \omega$？
2. 设$F$是序数上的类函数，且满足$F(\alpha) = \bigcup \{F(\beta) + 1 : \beta < \alpha\}$。用归纳法证明$F(\alpha) = \alpha$。
3. @thm:tfr-induction第2部分的证明在哪里用到了分离公理？为什么它不取所有反例组成的类？
:::
