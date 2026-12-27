---
title: 连续统假设
---

F1 用文字陈述了连续统假设（@rem:card-continuum-hypothesis）。用阿列夫数，我们可以把连续统假设及其一般形式写成等式。

::: definition def:cof-ch (连续统假设)
**连续统假设**，记为$\mathsf{CH}$，是陈述$2^{\aleph_0} = \aleph_1$。
:::

::: lean def:cof-ch
:::

::: definition def:cof-gch (广义连续统假设)
**广义连续统假设**，$\mathsf{GCH}$，是断言对每个无限基数$\kappa$，都有$2^\kappa = \kappa^+$。等价地，对每个序数$\alpha$，都有$2^{\aleph_\alpha} = \aleph_{\alpha + 1}$。
:::

::: lean def:cof-gch
:::

由@prop:crd-continuum可知，$2^{\aleph_0}$是$\mathbb{R}$的基数。实数集的基数至多为$2^{\aleph_0}$。因此在$\mathsf{CH}$下，每个实数集要么可数，要么基数为$\aleph_1 = |\mathbb{R}|$。

## ZFC 能证明什么

对于无限基数$\kappa$和$\lambda$，ZFC 证明了关于函数$\kappa \mapsto 2^\kappa$的三个事实：

1. $\kappa < 2^\kappa$，由康托尔定理（@prop:cof-cantor-special）；
2. 如果 $\kappa \le \lambda$，那么 $2^\kappa \le 2^\lambda$；
3. $\operatorname{cf} 2^\kappa > \kappa$，由@cor:cof-cof-power得出。

对于奇异基数$\kappa$，ZFC 对$2^\kappa$有更多结论，我们不讨论这种情况。哥德尔证明，如果 ZFC 一致，则 ZFC 不能否定$\mathsf{CH}$[@godel1938]。科恩用力迫法证明，ZFC 不能证明$\mathsf{CH}$[@cohen1963]。F9 用力迫法构造这样的模型。对于正则基数，Easton 证明，ZFC 能证明的事实就只有事实 2 和事实 3。

::: remark rem:cof-easton (Easton 定理)
设$F$是由公式给出的从正则基数到基数的函数，具有两个性质：若$\kappa \le \lambda$，则$F(\kappa) \le F(\lambda)$；且$\operatorname{cf} F(\kappa) > \kappa$。若 ZFC 一致，则 ZFC 有一个模型，其中对每个正则$\kappa$都有$2^\kappa = F(\kappa)$。Easton 用力迫法证明了这一点[@easton1970]。我们只陈述该定理，不予证明。
:::

对于$\kappa = \aleph_0$，Easton 定理指出，$2^{\aleph_0}$可以是任意共尾度不可数的基数。因此它可以是$\aleph_1$、$\aleph_2$、$\aleph_{\omega + 1}$或$\aleph_{\omega_1}$，但不可以是$\aleph_\omega$。@fig:cof-continuum-options展示了 ZFC 允许的阿列夫基数，@fig:cof-easton展示了一个满足 Easton 条件的函数。

::: figure fig:cof-continuum-options {fig=f3-cof-continuum-options width=0.9}
ZFC 允许的$2^{\aleph_0}$的取值。共尾度为$\omega$的阿列夫，例如$\aleph_\omega$和$\aleph_{\omega \cdot 2}$，被@cor:cof-cof-power排除。从$\aleph_1$开始的其余每个阿列夫，都是某个 ZFC 模型中$2^{\aleph_0}$的取值。
:::

::: figure fig:cof-easton {fig=f3-cof-easton width=0.55}
定义在正则基数$\aleph_0, \dots, \aleph_4$上、满足 Easton 条件的函数：$2^{\aleph_0} = 2^{\aleph_1} = \aleph_2$，$2^{\aleph_2} = 2^{\aleph_3} = \aleph_5$和$2^{\aleph_4} = \aleph_7$。这些值从不减小，且每个都是$\kappa$之上的后继阿列夫，所以其共尾度大于$\kappa$。虚线表示$\kappa^+$，即最小值。
:::

::: check chk:cof-continuum
1. $\mathsf{GCH}$是否蕴含$\mathsf{CH}$？
2. 下列哪些满足 Easton 的条件：对每个$n$有$F(\aleph_n) = \aleph_{n + 2}$；$F(\aleph_0) = \aleph_5$和$F(\aleph_1) = \aleph_3$？
3. 在$\mathsf{GCH}$下，$2^{\aleph_\omega}$等于什么？
:::
