---
title: 逆定理
---

高度定理用素理想在其上极小的理想的生成元个数，来界定该素理想的高度。某些理想能达到这个上界。

::: theorem thm:kpit-converse (高度定理的逆定理)
设 $A$ 为诺特环，$\mathfrak{p}$ 是高度为 $n$ 的素理想。

1. 存在 $x_1, \dots, x_n \in \mathfrak{p}$，使得 $\mathfrak{p}$ 是 $(x_1, \dots, x_n)$ 上的极小素理想。可以选取它们，使得对每个 $i \le n$，关于 $(x_1, \dots, x_i)$ 的每个极小素理想的高度都是 $i$。
2. 若 $(A, \mathfrak{m})$ 是维数为 $d$ 的局部环，则存在 $x_1, \dots, x_d \in \mathfrak{m}$ 使得 $\operatorname{rad}(x_1, \dots, x_d) = \mathfrak{m}$。
:::

::: proof
1. 令 $I_i = (x_1, \dots, x_i)$，其中 $I_0 = (0)$。我们依次选取 $x_1, \dots, x_n$，使得关于 $I_i$ 的每个极小素理想的高度为 $i$。当 $i = 0$ 时，它们是 $A$ 的极小素理想，高度为 $0$。设 $1 \le i \le n$，并令 $\mathfrak{q}_1, \dots, \mathfrak{q}_s$ 为关于 $I_{i - 1}$ 的极小素理想。由 @thm:prsp-components，这样的素理想只有有限个。每个的高度都是 $i - 1 < n$，所以 $\mathfrak{p} \not\subseteq \mathfrak{q}_j$。由 @prop:kpit-avoidance，存在 $x_i \in \mathfrak{p}$ 不在任何 $\mathfrak{q}_j$ 中。

设$\mathfrak{q}$在$I_i$上是最小的。它包含$I_{i - 1}$，所以由@prop:prsp-minimal-exist可知，它包含某个$\mathfrak{q}_j$。它也包含$x_i$，因此有$\mathfrak{q} \neq \mathfrak{q}_j$和$\operatorname{ht}(\mathfrak{q}) \ge \operatorname{ht}(\mathfrak{q}_j) + 1 = i$。由@thm:kpit-height得$\operatorname{ht}(\mathfrak{q}) \le i$。

最后有$I_n \subseteq \mathfrak{p}$，所以$\mathfrak{p}$包含一个素理想$\mathfrak{q}$，它是$I_n$上的极小素理想，高度为$n$。若$\mathfrak{q} \neq \mathfrak{p}$，则$\operatorname{ht}(\mathfrak{p}) \ge n + 1$。因此$\mathfrak{p} = \mathfrak{q}$是$I_n$上的极小素理想。
2. 由@cor:kpit-local-finite可知，$d = \operatorname{ht}(\mathfrak{m})$有限。将第1部分应用于$\mathfrak{m}$。每个素理想都包含在$\mathfrak{m}$中，因此$\mathfrak{m}$是唯一包含$(x_1, \dots, x_d)$的素理想，且该理想的根为$\mathfrak{m}$。
:::

::: lean thm:kpit-converse
:::

证明选取每个$x_i$时采用素理想避免原理，如@fig:kpit-converse所示。第一部分并未说明$\mathfrak{p}$是$(x_1, \dots, x_n)$的根。其他素理想也可能覆盖它，例如@sec:kpit-examples中的扭三次曲线。第二部分的元素构成一个参数系，这一概念将在第九章中研究。

::: figure fig:kpit-converse {fig=a7-kpit-converse width=0.9}
逐个选取生成元，在$k[x, y, z]$中为$\mathfrak{p} = (x, y, z)$构造，高度为$3$。第一个元素$x_1 = x$割出一个平面。第二个元素$x_2 = y$避开极小素理想$(x)$，割出一条直线。第三个元素$x_3 = z$避开$(x, y)$，留下原点。
:::

结合@thm:kpit-height，该定理不用链就描述了高度。在诺特环中，素理想$\mathfrak{p}$的高度是满足下述条件的最小$n$：$\mathfrak{p}$是某个有$n$个生成元的理想上的极小素理想。

::: check chk:kpit-converse
1. 在$k[x, y]$中，素理想$(x, y)$的高度为$2$。在证明中，取$x_1 = x$，$x_2 = x + y^2$是有效选择吗？
2. 在$\mathfrak{p} = (x, y)$的证明中，$x_2 = x^2$能紧跟在$x_1 = x$之后吗？为什么不能？
:::
