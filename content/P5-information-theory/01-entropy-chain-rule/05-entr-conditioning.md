---
title: 条件化不能增加熵
---

信息越多，反而不会越不确定。作为关于平均值的定理，这是对的。本节证明这一点，并说明一次观测能带来什么。

::: theorem thm:entr-conditioning (条件化不能增加熵) {lean="none: planned"}
设$X$、$Y$和$Z$的取值都在有限字母表中。

1. $H(X \mid Y) \le H(X)$，当且仅当$X$和$Y$相互独立时取等号。
2. $H(X \mid Y, Z) \le H(X \mid Z)$。当且仅当对每个满足$p(z) > 0$的$z$，在给定$Z = z$的条件分布下$X$和$Y$相互独立时取等号，即对所有$x$和$y$都有$p(x, y \mid z) = p(x \mid z) \, p(y \mid z)$。
:::

::: proof
*第一部分.* 设$p(y) > 0$。在吉布斯不等式（@lem:entr-gibbs）中，取$X$在给定$Y = y$下的分布$p(\cdot \mid y)$，以及分布$q = p_X$：
$$ H(X \mid Y = y) \le \sum_x p(x \mid y) \log \frac1{p(x)} . $$ {#eq:entr-column}
右边是有限的：若$p(x \mid y) > 0$，则$p(x) \ge p(x, y) > 0$。乘$p(y)$，对$y$求和。左边得到$H(X \mid Y)$。右边字母$x$的权重是$\sum_y p(y) p(x \mid y) = p(x)$，总和为$H(X)$。

所有数都是有限的，所以$H(X \mid Y) = H(X)$当且仅当对每个满足$p(y) > 0$的$y$，@eq:entr-column都取等号。由引理，这意味着对所有$x$和所有这样的$y$都有$p(x \mid y) = p(x)$，即$p(x, y) = p(x) p(y)$。当$p(y) = 0$时，这个等式的两边都是0。所以取等号意味着独立。

*第二部分.* 固定满足$p(z) > 0$的$z$，对$(X, Y)$在给定$Z = z$的条件分布下应用第一部分的结论。这给出
$$ \sum_y p(y \mid z) \, H(X \mid Y = y, Z = z) \le H(X \mid Z = z) , $$
其中求和遍历满足$p(y \mid z) > 0$的$y$。乘$p(z)$，对$z$求和。由于$p(z) p(y \mid z) = p(y, z)$，左边变成$H(X \mid Y, Z)$。当且仅当对每个这样的$z$都取等号时，取等号。
:::

在@ex:entr-table的表格中，三列的熵都小于$H(X) = 1$。但并非总是如此。

::: pitfall pit:entr-one-value (一次观测可以增加熵)
一台机器每十天有一天出故障。只要出故障，警告灯就会亮；另外在无故障的日子里，十天中还有一天会无故亮起。设$X = 1$表示出故障，设$Y = 1$表示灯亮：

| | 灯灭 | 灯亮 | 总计 |
| --- | --- | --- | --- |
| 无故障 | 0.8 | 0.1 | 0.9 |
| 故障 | 0 | 0.1 | 0.1 |

看灯之前，$H(X) = h(0.1) = 0.469$。如果灯亮，出故障的概率是$\frac12$，且$H(X \mid Y = 1) = 1$。如果灯灭，就没有故障，且$H(X \mid Y = 0) = 0$。平均是$H(X \mid Y) = 0.2 \cdot 1 + 0.8 \cdot 0 = 0.2$，低于0.469。定理说的是平均，而不是$Y$的某个具体取值。
:::

## 熵的和

::: corollary cor:entr-subadditivity (次可加性) {lean="none: planned"}
设$X_1, \ldots, X_n$的取值都在有限字母表中。则
$$ H(X_1, \ldots, X_n) \le H(X_1) + \cdots + H(X_n) , $$
当且仅当$X_1, \ldots, X_n$相互独立时，等号成立。
:::

::: proof
由链式法则（@thm:entr-chain-rule）及@thm:entr-conditioning的第一部分，
$$ H(X^n) = \sum_{i=1}^n H(X_i \mid X^{i-1}) \le \sum_{i=1}^n H(X_i) . $$
所有数都是有限的，所以当且仅当对每个$i \ge 2$，$X_i$都与词$X^{i-1}$相互独立时取等号。此时，对每个词和每个$i$都有$p(x^i) = p(x^{i-1}) p(x_i)$，因此$p(x^n) = p(x_1) \cdots p(x_n)$。反过来，如果这个乘积公式成立，就对$x_{i+1}, \ldots, x_n$求和。这就得到对每个$i$都有$p(x^i) = p(x_1) \cdots p(x_i)$，所以$X_i$与$X^{i-1}$相互独立。
:::

成对的信息不足以构成相等。设$X$和$Y$为相互独立的公平抛掷，取值为0和1，设$Z = 1$在$X \ne Y$成立时，否则设$Z = 0$。每两个变量相互独立，因此每对的熵为2。但$Z$是$(X, Y)$的函数，所以$H(X, Y, Z) = 2$也是，三者的熵之和为3。

条件形式也成立。由链式法则的第3部分和@thm:entr-conditioning的第2部分，得$H(X, Y \mid Z) \le H(X \mid Z) + H(Y \mid Z)$。当且仅当对每个满足$p(z) > 0$的$z$，在给定$Z = z$的条件分布下$X$和$Y$相互独立时，取等号。

## 变量的函数

一个函数可以遗忘，但不能凭空创造。

::: proposition prop:entr-functions (函数的熵) {lean="none: planned"}
设$X$的取值在有限字母表中，设$f$是这个字母表上的函数。则$H(f(X)) \le H(X)$，当且仅当$f$在$X$的支撑集上是单射时取等号。更准确地说，
$$ H(X) = H(f(X)) + H(X \mid f(X)) . $$
:::

::: proof
给定$X = x$，$f(X)$的值是确定的，因此$H(f(X) \mid X) = 0$。链式法则在两个顺序下给出
$$ H(X) = H(X) + H(f(X) \mid X) = H(X, f(X)) = H(f(X)) + H(X \mid f(X)) . $$
最后一项至少为0。由@thm:entr-bounds，它等于0当且仅当对每个满足$\mathbb{P}(f(X) = z) > 0$的$z$，$X$在给定$f(X) = z$下的条件分布是确定分布。这意味着支撑集里只有一个字母取值为$z$。所以$f$在支撑集上是单射。
:::

如果你只知道$Y$的某个函数，你对$X$的了解就更少。配对$(Y, f(Y))$与$Y$携带相同的信息，所以@thm:entr-conditioning的第2部分给出
$$ H(X \mid Y) = H(X \mid Y, f(Y)) \le H(X \mid f(Y)) . $$ {#eq:entr-less-known}

::: check chk:entr-conditioning
1. 设$X$为一次公平抛硬币，设$Y = X$。计算@thm:entr-conditioning第1部分的两边。
2. 对每个满足$p(y) > 0$的$y$，$H(X \mid Y = y)$有可能大于$H(X)$吗？
3. $X$在$\{-1, 0, 1\}$上取哪些分布时，$H(X^2) = H(X)$成立？
4. 两个公平抛硬币的配对的熵是1.5比特。这两个抛硬币独立吗？
:::
