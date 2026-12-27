---
title: 格尔丰德辅助函数
---

现在设$\alpha$和$\beta$是复数。实零点的个数已不能再用来讨论，所以需要另一个理由说明某个量不为零。格尔丰德从指数函数的导数中找到了这样一个理由。

在本节和下一节中，我们固定以下数据。设$\lambda \neq 0$是复数，且$\alpha = e^\lambda$是代数数，并设$\beta$是代数数且无理。假设$\gamma = e^{\beta\lambda}$也是代数数。由@prop:dgsc-logarithms，这个定理表明这是不可能的。设$K = \mathbb{Q}(\alpha, \beta, \gamma)$和$d = [K : \mathbb{Q}]$。证明分四步。

1. 西格尔引理给出一个函数$R$，它是指数函数的和，在$1, \dots, m$处有高阶零点。
2. 这个函数不恒为零。所以某个导数$R^{(r)}(l_0)$不为零。取使导数不为零的最小的$r$。
3. 柯西积分公式表明，这个导数很小。
4. 它除以$\lambda$的幂后是$K$中的一个元素。所以由利乌维尔不等式可知，它不会那么小。

## 函数及其导数

对整数$q \geq 1$和指标$\eta_{ab} \in \mathcal{O}_K$、$1 \leq a, b \leq q$，考虑整函数
$$ R(z) = \sum_{a=1}^q\sum_{b=1}^q\eta_{ab}e^{(a + b\beta)\lambda z} . $$ {#eq:dgsc-auxiliary}
这是一个关于两个函数$\alpha^z = e^{\lambda z}$和$\alpha^{\beta z} = e^{\beta\lambda z}$的多项式。每次求导都会引入一个因子$(a + b\beta)\lambda$。在整数$l$处我们得到
$$ R^{(r)}(l) = \lambda^r\rho_r(l), \qquad \rho_r(l) = \sum_{a,b}\eta_{ab}(a + b\beta)^r\alpha^{al}\gamma^{bl} . $$ {#eq:dgsc-derivatives}
由@cor:dlwt-functions，数$\lambda$是超越数，所以导数$R^{(r)}(l)$一般不在$K$中。但$\lambda \neq 0$，因此可以除以$\lambda^r$。数$\rho_r(l)$在$K$中，它为零当且仅当$R^{(r)}(l)$为零。

设$c \geq 1$是整数，使得$c\alpha$、$c\beta$和$c\gamma$都是代数整数。设$H \geq 1$至少为$\operatorname{house}(\alpha)$、$\operatorname{house}(\gamma)$和$1 + \operatorname{house}(\beta)$三者中的最大值。在证明余下的部分中，我们始终使用$c$和$H$。

## 参数的选择

设
$$ m = 2d + 2, \qquad q = 2mk, \qquad n = 2mk^2 \qquad (k = 1, 2, 3, \dots) . $$ {#eq:dgsc-parameters}
则$q^2 = 4m^2k^2 = 2mn$和$q \leq n$。数$m$固定，而$k$趋于无穷。我们希望在$m$个点$1, \dots, m$处有阶至少为$n$的零点。这些是关于$0 \leq r < n$和$1 \leq l \leq m$的$mn$个方程，记为$\rho_r(l) = 0$。未知数$\eta_{ab}$有$q^2 = 2mn$个，是方程数的两倍。所以西格尔引理中的指数是$1$。@fig:dgsc-parameters显示了两者的平衡。

::: figure fig:dgsc-parameters {fig=t8-dgsc-parameters width=0.8}
情形$d = 1$、$k = 1$，所以$m = 4$和$q = n = 8$。左边：每个未知数$\eta_{ab}$占一格。右边：每个方程占一格，标出阶$r$和点$l$。未知数有$64$个，方程有$32$个。
:::

::: proposition prop:dgsc-auxiliary (格尔丰德辅助函数) {lean="none: a step of the proof on paper"}
存在常数$C_2 \geq 1$，它依赖于$\alpha$、$\beta$、$\gamma$以及$K$的一组整基，而不依赖于$k$，具有如下性质：对每个$k$，存在不全为零的$\eta_{ab} \in \mathcal{O}_K$，满足$\operatorname{house}(\eta_{ab}) \leq C_2^nn^{n/2}$，使得由@eq:dgsc-auxiliary得到的函数$R$在$1, \dots, m$中每个点处有至少$n$阶零点。
:::

::: proof
把方程$\rho_r(l) = 0$乘以$c^{n + 2mq}$。此时$\eta_{ab}$的系数是$c^{n + 2mq}(a + b\beta)^r\alpha^{al}\gamma^{bl}$。它是代数整数，因为在$\alpha$、$\beta$、$\gamma$中的总次数不超过$r + al + bl \leq n + 2mq$。我们有$\operatorname{house}(a + b\beta) \leq qH$。所以该系数的 house 至多为
$$ c^{n+2mq}(qH)^nH^{2mq} \leq (cH)^{(1+2m)n}q^n = (cH)^{(1+2m)n}(2m)^{n/2}n^{n/2} . $$
这里用了$q \leq n$和$q^2 = 2mn$。记右端为$C_1^nn^{n/2}$，其中$C_1 = (cH)^{1+2m}(2m)^{1/2}$。

现在对@cor:dgsc-siegel-number-field的第2部分应用$mn$个方程和$2mn$个未知数。指数是$1$。存在一个非零解，满足
$$ \operatorname{house}(\eta_{ab}) \leq c_K \cdot c_K \cdot 2mn \cdot C_1^nn^{n/2} \leq C_2^nn^{n/2}, \qquad C_2 = 4mc_K^2C_1 , $$
这是因为$n \leq 2^n$。
:::

因子$n^{n/2}$来自幂次$(a + b\beta)^r$。这正是规模$q \approx \sqrt n$的来源。指数个数更少时，未知数就不够用了。

## 该函数不为零

::: lemma lem:dgsc-first-order (某些导数不为零) {lean="none: a step of the proof on paper"}
设$\eta_{ab}$是不全为零的数，设$l$是整数。则存在一个阶$r$，使得$0 \leq r < q^2$且$\rho_r(l) \neq 0$。
:::

::: proof
$q^2$个数$a + b\beta$互不相同，因为$\beta$是无理数：若有$a + b\beta = a' + b'\beta$和$b \neq b'$，就会得到$\beta = (a' - a)/(b - b')$。依此记为$w_1, \dots, w_{q^2}$，并令$c_1, \dots, c_{q^2}$是依次排列的数$\eta_{ab}\alpha^{al}\gamma^{bl}$。由于$\alpha$和$\gamma$都不为零，所以有某个$c_i$不为零。

假设对所有$r < q^2$都有$\sum_ic_iw_i^r = 0$。那么对每个次数小于$q^2$的多项式$P$，都有$\sum_ic_iP(w_i) = 0$。固定$j$，取$P(x) = \prod_{i \neq j}(x - w_i)$。得到$c_jP(w_j) = 0$和$P(w_j) \neq 0$。所以对每个$j$都有$c_j = 0$，矛盾。
:::

对@prop:dgsc-auxiliary中的函数，设$r$是满足：存在某个$l \in \{1, \dots, m\}$使得$\rho_r(l) \neq 0$的最小的整数。由引理，这样的整数存在，并且
$$ n \leq r < q^2 = 2mn . $$ {#eq:dgsc-order}
下面我们需要第一个不等式，以及$r$是有限的。我们在$1, \dots, m$中取一点$l_0$，使得$\rho_r(l_0) \neq 0$，并记$\rho = \rho_r(l_0)$。

::: example ex:dgsc-parameters (二的平方根的参数)
设$\alpha = 2$和$\beta = \sqrt2$，并假设$\gamma = 2^{\sqrt2}$在$\mathbb{Q}(\sqrt2)$上是二次的。则$d = 4$和$m = 10$，由@eq:dgsc-parameters得$q = 20k$和$n = 20k^2$。即使对$k = 1$，在$\mathcal{O}_K$中也有$400$个未知数和$200$个方程。在$\mathbb{Z}$上则是$1600$个未知数和$800$个方程。函数$R$有$400$个项$\eta_{ab}2^{(a + b\sqrt2)z}$，在$1, \dots, 10$中有至少$20$阶的零点。由@eq:dgsc-order，具有非零值的第一个阶$r$满足$20 \leq r < 400$。
:::

::: check chk:dgsc-gelfond
1. 设$d = 2$和$k = 3$。计算$m$、$q$、$n$、方程个数和未知数个数。
2. 为何在使用西格尔引理之前要除以$\lambda^r$？
3. 假设$\beta = \frac12$。在@eq:dgsc-auxiliary中，$1 \leq a, b \leq 3$范围内的哪几对项的指数相同？
:::
