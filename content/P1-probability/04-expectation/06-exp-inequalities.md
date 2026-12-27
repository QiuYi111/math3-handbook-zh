---
title: 马尔可夫不等式与切比雪夫不等式
---

在一个城镇中，月均收入为2000欧元。收入达到20000欧元或更多的人占多大比例？如果超过十分之一的人达到这个收入水平，由于没有人收入低于0，这些人的收入会使平均值超过$\frac{1}{10} \cdot 20000 = 2000$欧元。因此，最多有十分之一的人收入这么高。我们只知道均值，却得到了一个概率的界。本节将把这个论证转化为两个不等式。

## 马尔可夫不等式

::: theorem thm:markov-inequality (马尔可夫不等式)
设$X \ge 0$为一个随机变量，设$a > 0$。则
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$
:::

::: proof
设 $A = \{X \ge a\}$。在每一个结果中，$a \mathbf{1}_A \le X$：在 $A$左侧为 $a \le X$，在 $A$之外为 $0 \le X$。由单调性和线性性质（@thm:linearity-expectation），得 $a \, \mathbb{P}(A) = \mathbb{E}[a \mathbf{1}_A] \le \mathbb{E}[X]$。除以 $a$。若 $\mathbb{E}[X] = \infty$，结论自然成立。
:::

::: lean thm:markov-inequality
:::

对于密度 $f$，证明如下。在 $\mathbb{E}[X] = \int_0^\infty x f(x) \, dx$中，关于 $[0, a)$的部分至少为 0。关于 $[a, \infty)$的部分至少为 $a \int_a^\infty f(x) \, dx = a \, \mathbb{P}(X \ge a)$。@fig:exp-markov-bound将上界与真实尾部进行比较。

::: figure fig:exp-markov-bound {fig=p1-markov-bound width=1}
均值为1的指数分布的马尔可夫不等式。(a) 密度，阴影部分为尾部$\mathbb{P}(X \ge a)$，对应$a = 2$。(b) 精确的尾部$\mathbb{P}(X \ge a) = e^{-a}$（彩色）和界$\frac{1}{a}$（灰色）。对每个$a > 0$，界都在尾部上方；对$a \le 1$，该界无用。
:::

这个界是只用均值所能得到的最佳界。设$X$以概率$p$取$a$，否则取0。则$\mathbb{E}[X] = ap$，且$\mathbb{P}(X \ge a) = p = \mathbb{E}[X]/a$：等号成立。该不等式需要$X \ge 0$。一个可正可负、均值为0的变量，例如以相等概率取$\pm 1$的变量，有$\mathbb{P}(X \ge 1) = \frac12$，且$\mathbb{E}[X]/1 = 0$。

## 切比雪夫不等式

对$(X - \mu)^2$应用马尔可夫不等式，可以用方差界定偏离均值的可能性。

::: theorem thm:chebyshev-inequality (切比雪夫不等式)
设随机变量$X$满足$\mathbb{E}[X^2] < \infty$，其均值为$\mu$，标准差为$\sigma$。对每个$t > 0$，
$$ \mathbb{P}(|X - \mu| \ge t) \le \frac{\operatorname{Var}(X)}{t^2} . $$
取$t = k\sigma$，其中$k > 0$且$\sigma > 0$，上式变为$\mathbb{P}(|X - \mu| \ge k\sigma) \le \frac{1}{k^2}$。
:::

::: proof
事件$\{|X - \mu| \ge t\}$和$\{(X - \mu)^2 \ge t^2\}$相等。将@thm:markov-inequality应用于变量$(X - \mu)^2 \ge 0$和数字$t^2$：
$$ \mathbb{P}\big((X - \mu)^2 \ge t^2\big) \le \frac{\mathbb{E}[(X - \mu)^2]}{t^2} = \frac{\operatorname{Var}(X)}{t^2} . $$
:::

::: lean thm:chebyshev-inequality
:::

一个变量落在其均值2个标准差范围内的概率至少为$\frac34$，落在3个标准差范围内的概率至少为$\frac89$。这些界对每个有方差的分布都成立。对于给定的分布，实际概率往往大得多，如@fig:exp-chebyshev-bound所示。

::: figure fig:exp-chebyshev-bound {fig=p1-chebyshev-bound width=1}
标准正态分布的切比雪夫不等式。(a) 超出$\pm k\sigma$的两侧尾部，阴影部分对应$k = 1.5$。(b) 概率$\mathbb{P}(|X - \mu| \ge k\sigma)$：正态分布（彩色）、均匀分布（虚线）以及界$\frac{1}{k^2}$（灰色）。这个界都在两者之上，而且远高于它们。
:::

界$\frac{1}{k^2}$无法对所有分布同时改进。对于$k \ge 1$，设$X$以概率$\frac{1}{2k^2}$取$-k$和$k$，其余情况取0。则$\mu = 0$、$\operatorname{Var}(X) = k^2 \cdot \frac{1}{k^2} = 1$和$\mathbb{P}(|X| \ge k) = \frac{1}{k^2}$。

## 用途

::: example ex:exp-chebyshev-worked (一个实例：等待时间)
等待时间$X$服从均值为10分钟的指数分布。用各不等式对$\mathbb{P}(X \ge 30)$进行估计，并与真实值比较。

马尔可夫不等式：$\mathbb{P}(X \ge 30) \le \frac{10}{30} = \frac13$。切比雪夫不等式：方差为$10^2 = 100$（@ex:exp-variance-examples），且$X \ge 30$蕴含$|X - 10| \ge 20$，所以$\mathbb{P}(X \ge 30) \le \frac{100}{400} = \frac14$。真实值是$e^{-3} \approx 0.050$。两个界都成立，但都较弱。它们只用了分布的少数几个数值，并且对所有具有这些数值的分布都成立。
:::

下一个结果用切比雪夫不等式证明一个我们曾非正式使用过的事实：没有离散性的变量是常数。

::: proposition prop:exp-variance-zero (方差为零)
设$\mathbb{E}[X^2] < \infty$。则$\operatorname{Var}(X) = 0$当且仅当$\mathbb{P}(X = \mu) = 1$，其中$\mu = \mathbb{E}[X]$。
:::

::: proof
若$\mathbb{P}(X = \mu) = 1$，则$(X - \mu)^2$以概率1等于0，其期望为0。反之，设$\operatorname{Var}(X) = 0$。由@thm:chebyshev-inequality，对每个$n \ge 1$有$\mathbb{P}(|X - \mu| \ge \frac1n) \le 0$。事件$\{|X - \mu| \ge \frac1n\}$随$n$增大而增大，且它们的并集为$\{X \ne \mu\}$。由概率的连续性（@thm:continuity-of-probability），得$\mathbb{P}(X \ne \mu) = \lim_n 0 = 0$。
:::

::: lean prop:exp-variance-zero
:::

在第10章中，把切比雪夫不等式用于$n$个独立试验的平均值，证明了大数定律的弱形式。这些试验的平均值以接近1的概率接近其期望值。

::: pitfall pit:exp-bounds-above-one (大于1的界毫无意义。)
对于$k \le 1$，界$\frac{1}{k^2}$至少为1，因此毫无意义。同样，马尔可夫不等式的界对$a \le \mathbb{E}[X]$也毫无意义。使用马尔可夫不等式前，检查条件$X \ge 0$；使用切比雪夫不等式前，检查条件$\mathbb{E}[X^2] < \infty$。
:::

::: check chk:exp-inequalities
1. 学生完成考试所需的时间$T$的均值为60分钟。估计学生需要2小时或更长时间的概率的界。
2. 一个变量的均值为50，标准差为5。给出$\mathbb{P}(40 < X < 60)$的一个下界。
3. 为什么马尔可夫不等式对可以取负值的变量不成立？举一个例子。
:::
