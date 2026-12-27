---
title: 具有紧支集的连续函数
---

函数$f : X \to \mathbb{R}$的支集$\operatorname{supp} f$是集合$\{f \ne 0\}$的闭包。例如，$\mathbb{R}$上的帐篷函数$\max(0, 1 - |x|)$的支集是$[-1, 1]$。

::: definition def:rmk-cc (具有紧支集的连续函数)
$C_c(X)$是所有支集为紧集的连续函数$f : X \to \mathbb{R}$组成的集合。其中的元素称为**紧支集连续函数**。
:::

由于$\operatorname{supp}(f + g) \subseteq \operatorname{supp} f \cup \operatorname{supp} g$，且紧集的闭子集是紧集，所以$C_c(X)$是向量空间。此外，对$f, g \in C_c(X)$有$\max(f, g)$和$\min(f, g)$，对任意连续函数$g$有$f g$。因此帐篷函数属于$C_c(\mathbb{R})$，而$e^{-x^2}$不属于。若$X$是紧集，则$C_c(X)$是$X$上全体连续函数组成的空间。

对于紧集$K$，开集$U$和函数$f$，当$f \in C_c(X)$、$0 \le f \le 1$和$f = 1$在$K$上成立时，记作$K \prec f$。当$f \in C_c(X)$、$0 \le f \le 1$和$\operatorname{supp} f \subseteq U$成立时，记作$f \prec U$。在度量空间中，对于$K \subseteq V$，若$V \ne X$为开集，则函数
$$ f(x) = \frac{d(x, X \setminus V)}{d(x, X \setminus V) + d(x, K)} $$
在$K$上取值为$1$，在$V$外取值为$0$。若$V$的闭包是紧集且包含于$U$，则$K \prec f \prec U$，如@fig:rmk-urysohn所示。

::: figure fig:rmk-urysohn {fig=n6-rmk-urysohn width=0.95}
紧集$K = [0, 1] \cup [2, 2.5]$（粗线）、开集$U = (-0.5, 1.4) \cup (1.7, 3.2)$（阴影），以及上述公式中对$V = (-0.3, 1.25) \cup (1.85, 2.9)$定义的函数$f$。它的支集$[-0.3, 1.25] \cup [1.85, 2.9]$是紧集且包含于$U$，故$K \prec f \prec U$。
:::

在局部紧豪斯多夫空间中，并不一定存在度量，我们改用一点紧化$X^*$。

::: theorem thm:rmk-urysohn-lch (局部紧空间上的 Urysohn 引理)
设$K \subseteq U \subseteq X$，其中$K$紧致，$U$开。

1. 存在一个开集 $V$，其闭包 $\overline{V}$是紧致的，且 $K \subseteq V \subseteq \overline{V} \subseteq U$。
2. 存在函数$f$，满足$K \prec f \prec U$。
:::

::: proof
1. 每个$x \in K$都位于某个开集$W_x$中，而它又位于紧集$C_x$中。有限个$W_x$覆盖$K$。令$W$为它们的并，$C$为相应的$C_x$之并，这是满足$K \subseteq W \subseteq C$的紧集。由@thm:tcpt-one-point，$X^*$是紧 Hausdorff 空间，从而由@thm:sax-compact-normal是正规的。在$X^*$中，集合$K$由@thm:tcpt-compact-closed知为闭集，而$X^* \setminus (W \cap U)$是闭集，因为$W \cap U$在$X$中开，从而在$X^*$中也开。这些闭集互不相交，所以存在互不相交的开集$V \supseteq K$和$H \supseteq X^* \setminus (W \cap U)$。$V$在$X^*$中的闭包包含于闭集$X^* \setminus H$中，而它包含于$W \cap U \subseteq C$中。所以这个闭包在紧集$C$中是闭集，因而是紧的，并且它包含于$U$中。
2. 集合$K$和$X^* \setminus V$在$X^*$中互不相交且为闭集。由@thm:ury-urysohn，存在连续函数$F : X^* \to [0, 1]$，在$K$上$F = 1$，在$V$外$F = 0$。令$f$为$F$在$X$上的限制。则$\{f \ne 0\} \subseteq V$，故$\operatorname{supp} f \subseteq \overline{V} \subseteq U$，且$\operatorname{supp} f$是紧集。
:::

同样的工具把函数分解成支集很小的若干部分。

::: proposition prop:rmk-partition-unity (紧集上的单位分解)
设$K$为紧集，设$U_1, \dots, U_n$为覆盖$K$的开集。则存在函数$h_i \prec U_i$，在$K$上满足$h_1 + \dots + h_n = 1$。
:::

::: proof
每个$x \in K$都位于某个$U_i$中。@thm:rmk-urysohn-lch的第 1 部分对$\{x\} \subseteq U_i$给出一个开集$W_x \ni x$，它的闭包是紧的且包含于$U_i$中。有限个$W_x$覆盖$K$。令$F_i$为其中那些为$U_i$选出的集合的闭包之并。它是$U_i$的紧子集，并且$K \subseteq F_1 \cup \dots \cup F_n$。由@thm:rmk-urysohn-lch，存在$g_i$满足$F_i \prec g_i \prec U_i$。令
$$ h_1 = g_1, \quad h_2 = (1 - g_1) g_2, \quad \dots, \quad h_n = (1 - g_1) \cdots (1 - g_{n-1}) g_n . $$
于是$0 \le h_i \le g_i$，故$h_i \prec U_i$。对$n$归纳可得$h_1 + \dots + h_n = 1 - (1 - g_1) \cdots (1 - g_n)$。$K$中每一点都属于某个$F_i$，在此$g_i = 1$，所以和在$K$上为$1$。
:::

@fig:rmk-partition给出了覆盖$[0, 3]$时所用的函数$h_i$。G1（@thm:ury-partition）中的定理给出了正规空间上的单位分解。这里只覆盖$K$，且这些函数有紧支集。

::: figure fig:rmk-partition {fig=n6-rmk-partition width=0.95}
对$K = [0, 3]$、$U_1 = (-0.5, 1.3)$、$U_2 = (0.7, 2.3)$、$U_3 = (1.7, 3.5)$（条带），@prop:rmk-partition-unity的证明。这里$g_i$在$F_i = [i - 1, i]$上取$1$，在$(i - 1.25, i + 0.25)$外取$0$，其间为线性。函数$h_1, h_2, h_3$的支集在$U_1, U_2, U_3$内，它们的和（虚线）在$K$上为$1$。
:::

::: check chk:rmk-cc
1. $f(x) = 1/(1 + x^2)$是否在$C_c(\mathbb{R})$中？
2. 给出定义在$\mathbb{R}$上的函数$f$，满足$[0, 1] \prec f \prec (-1, 2)$。
3. 设 $K \prec f$ 和 $f \prec U$。证明 $\operatorname{supp} f$ 位于 $K$ 与 $U$ 之间。
:::
