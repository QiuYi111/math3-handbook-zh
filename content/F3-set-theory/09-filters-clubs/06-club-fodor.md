---
title: Fodor 引理
---

一个定义在序数集上的函数，如果把每个点映到它自身以下，就是在把点往下压。这样的函数不能把平稳集上的点压到许多不同的值。这就是 Fodor 引理，也是平稳集重要的原因。

::: definition def:club-regressive (递减函数)
设$S \subseteq \kappa$。若对每个满足$\alpha > 0$的$\alpha \in S$都有$f(\alpha) < \alpha$，则函数$f : S \to \kappa$称为**递减**的。
:::

::: lean def:club-regressive
:::

例如，在$\omega_1$以下的极限序数上，把$\omega \cdot \beta + \omega$映到$\beta$，把其他极限序数都映到$0$的映射是递减的。在$\omega$上，映射$n \mapsto n - 1$在正数是递减且单射的。下一个定理说明，在正则不可数基数的平稳子集上，没有递减函数是单射的，而且还有更强的结论。

::: theorem thm:club-fodor (Fodor 引理)
设$\kappa$是正则不可数基数，$S \subseteq \kappa$是平稳集，$f : S \to \kappa$是递减函数。则存在$\gamma < \kappa$，使得集合$\{\alpha \in S : f(\alpha) = \gamma\}$是平稳的。
:::

我们称这个定理为**Fodor 引理**，或称*压下去引理*。

::: proof
假设不成立。那么对每个$\gamma < \kappa$，集合$A_\gamma = \{\alpha \in S : f(\alpha) = \gamma\}$不是平稳的，于是存在闭无界集$C_\gamma$满足$C_\gamma \cap A_\gamma = \emptyset$。由选择公理，对每个$\gamma$固定这样一个闭无界集。令$C = \Delta_{\gamma < \kappa} C_\gamma$。由@prop:club-diagonal，它是闭无界集；$C \setminus \{0\}$也是闭无界集。因为$S$是平稳的，存在$\alpha \in S \cap C$使得$\alpha > 0$。令$\gamma = f(\alpha)$。因为$f$递减，所以$\gamma < \alpha$，于是由$C$的定义得$\alpha \in C_\gamma$。但$\alpha \in A_\gamma$，且$C_\gamma \cap A_\gamma = \emptyset$。矛盾。
:::

::: lean thm:club-fodor
:::

证明很简短，因为对角交集完成了主要工作。本章开头的@fig:club-opening说明了这个命题。当$\kappa = \omega$时定理不成立，映射$n \mapsto n - 1$就是反例。这时证明在@prop:club-diagonal处中断，那里需要$\operatorname{cf} \kappa > \omega$。

*在* $\omega_1$ *上的推论。* 平稳集是无界的（@exr:club-stationary-unbounded），而$\omega_1$的无界子集是不可数的。因此由 Fodor 引理得到以下命题。

1. 若$f$是定义在非零可数极限序数上的递减函数，则$f$在某个不可数集上取某个值$\gamma$。
2. 在$\omega_1$的任一平稳子集上，递减函数都不是单射的。
3. 设$S \subseteq \omega_1$是平稳的，且在每个$S_\gamma \subseteq \{\alpha : \alpha > \gamma\}$上没有$S = \bigcup_{\gamma < \omega_1} S_\gamma$的点。则某个$S_\gamma$是平稳的。对$\alpha \in S$，令$f(\alpha)$为使$\alpha \in S_\gamma$成立的最小$\gamma$，再对$f$应用该定理。

例如，对每个可数极限$\alpha > 0$，选择一个序数$f(\alpha) < \alpha$。无论怎样选择，都有不可数多个$\alpha$得到同一个$f(\alpha)$。可与可数情形对比：每个$n > 0$都能得到自己的$n - 1$。

反过来也成立。若$S$不是平稳的，则存在$S$上的递减函数，它在任何平稳集上都不恒定（@exr:club-fodor）。所以 Fodor 引理刻画了平稳集。关于平稳集的更多内容，参见 Jech 的著作[@jech2003]和 Kunen 的著作[@kunen2011]。

::: check chk:club-fodor
1. 映射$\alpha \mapsto 0$在非零可数序数上是递减的吗？哪个值对应的自变量集合是平稳集？
2. 设$f$为上例中的递减函数。求$f(\omega \cdot 5)$、$f(\omega^2 + \omega)$和$f(\omega^2)$。
3. 证明@thm:club-fodor的过程中，哪一步用到了$S$是平稳的，哪一步用到了$f$是递减的？
:::
