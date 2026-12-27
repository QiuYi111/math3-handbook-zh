---
title: 作为随机变量的条件期望
---

回到开头的骰子和硬币。给定$N = n$，正面次数的均值为$g(n) = \frac{n}{2}$，随机变量$g(N) = \frac{N}{2}$在事件$\{N = n\}$上取值$\frac{n}{2}$。

开头的计算是$\mathbb{E}[H] = \sum_n \frac{n}{2} \cdot \frac16 = \mathbb{E}\big[\frac{N}{2}\big]$。本节为$g(N)$命名，并证明这个等式始终成立。

## 定义

::: definition def:conditional-expectation (给定随机变量的条件期望)
设$Y$有期望，且$X$是离散型，或$(X, Y)$有联合密度。设$g(x) = \mathbb{E}[Y \mid X = x]$，其中@def:conditional-expectation-value或@def:ce-value-density给出一个数，在其他点取$g(x) = 0$。$Y$给定$X$的**条件期望**是随机变量
$$ \mathbb{E}[Y \mid X] = g(X) . $$
:::

::: lean def:conditional-expectation
:::

我们设定$g(x) = 0$的点无关紧要。对于离散的$X$，这些点是满足$p_X(x) = 0$的值，$X$从不会取到这些值。有密度时，这些点组成一个$X$以概率0命中的集合；我们在@thm:tower-rule的证明中说明这一点。在两种情况下，函数$g$在我们所有例子中都是博雷尔函数，因此由@prop:rv-function-of-rv可知$g(X)$是随机变量。

::: example ex:ce-rv-examples (条件期望是随机变量)
1. 骰子与硬币：$\mathbb{E}[H \mid N] = \frac{N}{2}$。它以概率$\frac16$取$\frac12, 1, \dots, 3$中的每个值。
2. 四次抛掷（第一部分）：$\mathbb{E}[Y \mid X] = X + 1$和$\mathbb{E}[X \mid Y] = \frac{Y}{2}$。
3. 两辆公交车（第2节）：$\mathbb{E}[Y \mid X] = X + 1$和$\mathbb{E}[X \mid Y] = \frac{Y}{2}$。
4. 两个骰子：如果$X$是第一个骰子，$M$是较大的一个，则$\mathbb{E}[M \mid X] = \frac{X^2 - X + 42}{12}$除以@ex:ce-dice-max。
:::

## 塔式法则

::: theorem thm:tower-rule (塔式法则)
设$Y$有期望，且$X$是离散型，或$(X, Y)$有联合密度。那么$\mathbb{E}[Y \mid X]$有期望，且
$$ \mathbb{E}\big[\mathbb{E}[Y \mid X]\big] = \mathbb{E}[Y] . $$
更一般地，对于每个有界函数 $h$，使得 $h(X)$ 是一个随机变量，
$$ \mathbb{E}\big[h(X) \, \mathbb{E}[Y \mid X]\big] = \mathbb{E}\big[h(X) \, Y\big] . $$
:::

::: proof
第一个公式是第二个公式在$h = 1$时的特例，所以我们证明第二个公式。设$|h| \le c$。

离散情形。设$x$是一个满足$p_X(x) > 0$的值。由三角不等式和$p_{Y \mid X}$的定义，
$$ |g(x)| \le \sum_y |y| \, p_{Y \mid X}(y \mid x) = \frac{1}{p_X(x)} \sum_y |y| \, p_{X,Y}(x, y) . $$
乘以$|h(x)| \, p_X(x)$，再对$x$求和。双重级数$\sum_x \sum_y |h(x)| \, |y| \, p_{X,Y}(x, y)$至多为$c \sum_y |y| \, p_Y(y) = c \, \mathbb{E}[|Y|] < \infty$。所以级数$\sum_x h(x) g(x) p_X(x)$绝对收敛，且由@thm:lotus可知$h(X) g(X)$有期望。绝对收敛还让我们能以任意顺序对双重级数求和（@prop:ser-rearrange-absolute）。所以
$$ \mathbb{E}[h(X) g(X)] = \sum_x h(x) \, p_X(x) \sum_y y \, \frac{p_{X,Y}(x, y)}{p_X(x)} = \sum_x \sum_y h(x) \, y \, p_{X,Y}(x, y) = \mathbb{E}[h(X) \, Y] , $$
其中最后一步是关于配对$(X, Y)$（第七章）的无意识统计学家法则。

具有密度的情况。同样的计算过程用积分代替求和：
$$ \int |h(x)| \, f_X(x) \int |y| \, f_{Y \mid X}(y \mid x) \, dy \, dx \le c \int \!\! \int |y| \, f_{X,Y}(x, y) \, dy \, dx = c \, \mathbb{E}[|Y|] < \infty . $$
取$h = 1$这里。外层积分是有限的，因此对于所有$x$满足$f_X(x) > 0$的情况，内层积分都是有限的，除了在某个$x$集合上，其中$f_X$的积分为0。这个集合就是$g$被设为0的地方，而$X$落在该集合上的概率为0。现在，当绝对值的积分是有限时，第7章中的迭代积分可以按任意顺序进行，且
$$ \mathbb{E}[h(X) g(X)] = \int h(x) \, f_X(x) \int y \, \frac{f_{X,Y}(x, y)}{f_X(x)} \, dy \, dx = \int \!\! \int h(x) \, y \, f_{X,Y}(x, y) \, dy \, dx = \mathbb{E}[h(X) \, Y] . $$
:::

::: lean thm:tower-rule
:::

对于离散随机变量$X$，塔式法则写成全期望定律：
$$ \mathbb{E}[Y] = \sum_x \mathbb{E}[Y \mid X = x] \, \mathbb{P}(X = x) , $$
对于密度来说，它是$\mathbb{E}[Y] = \int \mathbb{E}[Y \mid X = x] \, f_X(x) \, dx$。这是第二章关于均值（函数）的全概率定律：对于$Y = \mathbf{1}_A$，它表示为$\mathbb{P}(A) = \sum_x \mathbb{P}(A \mid X = x) \, \mathbb{P}(X = x)$。@fig:ce-tower用骰子和硬币的例子做了展示。

## 另外两条规则

::: proposition prop:ce-take-out (提出已知量)
设$X$和$Y$如@thm:tower-rule所述，且设$h$为有界函数，使得$h(X)$是随机变量。则$\mathbb{E}[h(X) \, Y \mid X] = h(X) \, \mathbb{E}[Y \mid X]$。特别地，$\mathbb{E}[h(X) \mid X] = h(X)$。
:::

::: proof
给定$X = x$，因子$h(X)$是常数$h(x)$。在离散情况下，$\mathbb{E}[h(X) Y \mid X = x] = \sum_y h(x) \, y \, p_{Y \mid X}(y \mid x) = h(x) \, g(x)$。具有密度的情况与积分相同；对于$\mathbb{E}[h(X) \mid X]$，使用变量$Y = 1$。现在将$X$代入$x$。
:::

::: lean prop:ce-take-out
:::

::: proposition prop:independent-conditioning (以独立变量为条件)
设$X$和$Y$相互独立，$X$为离散型或$(X, Y)$具有联合密度，且$Y$具有期望。则$\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$为常数。
:::

::: proof
由@ex:ce-pmf-examples或@ex:ce-density-examples的第3部分可知，给定$X = x$时$Y$的条件分布就是$Y$的分布，只要每个$x$满足$p_X(x) > 0$或$f_X(x) > 0$。因此，对于这些$x$，$g(x) = \mathbb{E}[Y]$成立，并且$\mathbb{E}[Y \mid X] = g(X) = \mathbb{E}[Y]$以概率1成立。
:::

::: lean prop:independent-conditioning
:::

反过来则不成立：$\mathbb{E}[Y \mid X]$可以是常数，而$X$和$Y$却相关。设$X$在$\{-1, 0, 1\}$上均匀分布，且当$X = 0$时取$Y = 0$，当$X = \pm 1$时以概率$\frac12$取$Y = \pm 1$。则$\mathbb{E}[Y \mid X] = 0 = \mathbb{E}[Y]$，但$|Y| = |X|$，所以$Y$取决于$X$。@exr:ce-mean-independence把这一性质置于独立性与零协方差之间。

## 例题：迷宫中的机器人

一个机器人处于一个房间中，有三扇门，每次它随机选择一扇门。门1经过2分钟后可出去；门2经过3分钟后返回房间；门3经过5分钟后返回房间。机器人没有记忆，因此可能会再次尝试错误的门。求机器人出去所需的平均时间 $T$。

设$D$为机器人选择的第一扇门。若$D = 1$，则$T = 2$。若$D = 2$，机器人在3分钟后回到房间并重新开始，因此$T$服从$3 + T'$，其中$T'$服从$T$。同样地，给定$D = 3$，$T$服从$5 + T'$。在$m = \mathbb{E}[T]$的条件下，全期望定律给出
$$ m = \frac13 \cdot 2 + \frac13 (3 + m) + \frac13 (5 + m) = \frac{10}{3} + \frac23 m , $$
所以$m = 10$分钟。如同第1节，这个方程需要$m < \infty$。机器人在做出$k$次或更多次选择后才离开的概率为$(\frac23)^{k-1}$，而每次选择最多耗时5分钟，所以由@prop:tail-formula得$\mathbb{E}[T] \le 5 \sum_k (\frac23)^{k-1} = 15$。

::: pitfall pit:ce-random-not-number (一个随机变量，不是一个数)
$\mathbb{E}[Y \mid X]$是随机变量，$\mathbb{E}[Y \mid X = x]$是一个数。要从后者得到前者，先算出函数$g(x)$，再把$X$代入$x$的位置。不要在$Y$中过早地用$x$代替$X$：在四次抛掷中，$\mathbb{E}[XY \mid X] = X \, \mathbb{E}[Y \mid X] = X(X + 1)$，而不是$\mathbb{E}[X] \, \mathbb{E}[Y \mid X]$。
:::

::: check chk:ce-tower
1. 在四次抛掷中，用@prop:ce-take-out和塔法则计算$\mathbb{E}[XY]$。
2. 一家商店每天有$N$名顾客，其中$\mathbb{E}[N] = 50$。每位顾客平均花费20欧元，无论$N$如何。总销售额的平均值是多少？
3. 证明 $\mathbb{E}[Y - \mathbb{E}[Y \mid X]] = 0$。
:::
