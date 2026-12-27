---
title: 在可积系统附近
---

自然界中很少有可积系统。但许多系统都接近某个可积系统。行星之间会相互扰动一点，钟摆的支点也会轻微颤动。本章探讨微小变化对第10章所讨论的环面会产生什么影响。

## 问题

设 $T^n \times D$ 为如 @thm:larn-action-angle 所述的作用-角变量集合，其中角变量为 $\varphi$，作用量为 $I \in D \subseteq \mathbb{R}^n$。我们研究哈密顿函数
$$ H(\varphi, I) = H_0(I) + \varepsilon H_1(\varphi, I) , \qquad 0 < \varepsilon \ll 1 , $$ {#eq:kam-perturbed}
其中$H_0$和$H_1$是光滑的。函数$H_0$是可积部分，$\varepsilon H_1$是扰动。利用@def:larn-frequency-map的频率映射$\nu(I) = \partial H_0/\partial I$，哈密顿方程为
$$ \varphi' = \nu(I) + \varepsilon\frac{\partial H_1}{\partial I} , \qquad I' = -\varepsilon\frac{\partial H_1}{\partial\varphi} . $$ {#eq:kam-equations}
对于 $\varepsilon = 0$，作用量是常数，且每个环面 $I = \text{const}$ 都是不变的。对于 $\varepsilon > 0$，作用量会变化，但变化得很慢。如果 $\lvert\partial H_1/\partial\varphi\rvert \le C$，则
$$ \lvert I(t) - I(0)\rvert \le C\varepsilon t . $$ {#eq:kam-trivial}
这个界说明，在比 $1/\varepsilon$ 短的时间内不会发生什么。到时间 $1/\varepsilon$ 时，它允许 $1$ 的变化。所以有两个问题。

1. 到时间 $1/\varepsilon$ 为止，作用量会怎样变化？平均值回答了这个问题，见 @sec:kam-averaging 和 @sec:kam-adiabatic。
2. 它们在所有时间会怎样变化？KAM 定理对大多数环面回答了这个问题，见 @sec:kam-theorem。

## 两个模型

::: example ex:kam-planets (行星)
设两个质量分别为 $\varepsilon m_1$ 和 $\varepsilon m_2$ 的行星绕一颗质量为 $1$ 的太阳运动。如果行星之间没有相互作用，每个行星都沿开普勒椭圆运动。在 @prop:hjac-delaunay 的德拉诺伊变量中，这给出 $H_0$。行星之间的引力比太阳的引力小一个因子 $\varepsilon$。对木星来说，这个因子约为 $1/1000$。这个模型有一个困难：由 @prop:hjac-delaunay 可知，开普勒椭圆的能量依赖于 $\Lambda$，而不依赖另外两个作用量。所以 $H_0$ 是退化的。
:::

::: example ex:kam-extended (一个周期性的力)
设$H(q, p, t)$在$t$中具有周期$2\pi$。我们加入一个角度$s$和一个动量$P$，并置
$$ \hat H(q, s, p, P) = H(q, p, s) + P . $$ {#eq:kam-extended}
哈密顿方程给出$s' = 1$，对于$s(0) = 0$，$q$和$p$的方程仍是原来的方程。因此，一个受到周期力的一自由度系统，就是一个不显含时间的两自由度系统。在第11.2节中，力使单摆振动；在第11.6节中，力对转子施加冲击。
:::

## 为什么幂级数失效

第一个想法是把解写成关于$\varepsilon$的幂级数。下面的例子说明，这个想法可能既正确又无用。

::: example ex:kam-secular (长期项)
振子 $x'' + (1 + \varepsilon)^2x = 0$ 与 $x(0) = 1$ 和 $x'(0) = 0$ 的解为
$$ x(t) = \cos\bigl( (1 + \varepsilon)t \bigr) = \cos t - \varepsilon t\sin t - \tfrac12\varepsilon^2t^2\cos t + \cdots $$ {#eq:kam-secular}
该级数对所有$t$和$\varepsilon$收敛。但解是有界的，而第一项之后的每个有限和都不是有界的。在$t = \pi/\varepsilon$处，前两项的大小可达$\pi$。因子$t$来自频率上的微小误差。
:::

以这种方式随$t$增长的项称为长期项。补救办法是把频率和解一起修正，我们在@sec:kam-small-divisors中这样做。当有两个或更多频率时，会出现第二个困难。此时级数的分母为$\langle z, \nu\rangle$，其中$z \in \mathbb{Z}^n$。它们在共振环面处为$0$，而对于非退化的$H_0$，由@prop:larn-resonant-dense可知共振环面是稠密的。因此，在作用量的每个开集上，某些项是无穷的，除非它们的分子为零。

::: check chk:kam-opening
1. 解@eq:kam-equations得$H_0 = \nu I$、$H_1 = \cos\varphi$和$n = 1$。@eq:kam-trivial是否是大$t$时的良好上界？
2. 解出$H_0 = I_1$、$H_1 = \cos\varphi_2$和$n = 2$。现在@eq:kam-trivial表示什么？
3. @eq:kam-secular的多少项就足以使在$t = 1/\varepsilon$处的误差低于$10^{-3}$？
:::
