---
title: 指数分布
---

回到@sec:dl-rare-events的帮助台：来电在随机时刻到达，平均每分钟3个。在小时间槽模型中，第一个来电的等待时间尾项为$\mathbb{P}(T_n > t) = (1 - 3/n)^{\lfloor nt \rfloor}$，它趋于$e^{-3t}$（@prop:dl-slots-limit）。这个极限是一个有密度的分布的尾部，这个分布就是指数分布。它描述等待毫无预警事件的时间。

## 定义

::: definition def:exponential-law (指数分布)
设 $\lambda > 0$。随机变量 $X$ 服从 **指数分布**，其 **速率** 为 $\lambda$，若其概率密度函数为
$$ f(x) = \begin{cases} \lambda e^{-\lambda x} , & x \ge 0 , \\ 0 , & x < 0 . \end{cases} $$
我们写$X \sim \operatorname{Exp}(\lambda)$。
:::

::: lean def:exponential-law
:::

密度在$[0, b]$上的积分为$1 - e^{-\lambda b}$，它趋于1。所以分布函数和尾部为
$$ F(x) = 1 - e^{-\lambda x} , \qquad \mathbb{P}(X > x) = e^{-\lambda x} \qquad \text{for } x \ge 0 , $$ {#eq:cl-exponential-tail}
而当$x < 0$时$F(x) = 0$。第三章已把这个分布看作均匀变量的函数$-\frac1\lambda \ln U$而见过（@ex:rv-exponential-from-uniform）。@fig:cl-exponential给出三条密度曲线。速率大意味着等待短：密度在$\lambda$处最高，然后迅速下降。

::: figure fig:cl-exponential {fig=p1-exponential-density width=1}
(a) 指数分布的密度$\lambda e^{-\lambda t}$，$\lambda = \frac12$、1和2。每条曲线都从高度$\lambda$开始。(b) 用$G_n \sim \operatorname{Geom}(1/n)$的缩放几何变量的尾部$\mathbb{P}(G_n / n > t)$，在$n = 3$和$n = 12$时呈阶梯状，与极限$e^{-t}$对比。
:::

指数随机变量的例子（理想情况）：

- 下一个帮助台来电的等待时间，来电以恒定速率在随机时刻到达；
- 一个放射性原子的生命；
- 盖革计数器两次计数之间的时间；
- 电子元件因偶然故障而失效的寿命。

## 用伽马函数表示矩

指数分布的矩由伽马函数$\Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt$计算（@def:gamma-function）。回忆：对整数$n \ge 0$，有$\Gamma(n + 1) = n!$（@prop:gamma-factorial）。

::: proposition prop:cl-exponential-moments (指数分布的矩)
设$X \sim \operatorname{Exp}(\lambda)$，设$s > -1$为实数。则
$$ \mathbb{E}[X^s] = \frac{\Gamma(s + 1)}{\lambda^s} . $$
特别地，对整数$k \ge 0$，有$\mathbb{E}[X^k] = k! / \lambda^k$；并且$\mathbb{E}[X] = \dfrac1\lambda$，$\operatorname{Var}(X) = \dfrac{1}{\lambda^2}$。
:::

::: proof
变量$X^s$非负，所以由@thm:lotus，它的期望为$\int_0^\infty x^s \lambda e^{-\lambda x} \, dx$。在$[c, b]$上令$t = \lambda x$并代入$0 < c < b$（@cor:ftc-linear-substitution），再令$c \to 0^+$，$b \to \infty$：
$$ \int_0^\infty x^s \lambda e^{-\lambda x} \, dx = \int_0^\infty \Big( \frac{t}{\lambda} \Big)^s e^{-t} \, dt = \frac{1}{\lambda^s} \int_0^\infty t^{(s+1) - 1} e^{-t} \, dt = \frac{\Gamma(s + 1)}{\lambda^s} . $$
最后的积分收敛，因为$s + 1 > 0$。取$s = 1$和$s = 2$，得$\mathbb{E}[X] = 1/\lambda$和$\mathbb{E}[X^2] = 2/\lambda^2$，于是由@prop:variance-formula得$\operatorname{Var}(X) = 2/\lambda^2 - 1/\lambda^2 = 1/\lambda^2$。
:::

::: lean prop:cl-exponential-moments
:::

所以速率是平均等待时间的倒数，标准差等于均值。中位数$m$满足$e^{-\lambda m} = \frac12$，所以$m = \ln 2 / \lambda$，约为均值的69%。对放射性原子，中位数就是半衰期。

## 几何分布的极限

第五章的时间槽模型把两种等待时间之间的联系说清楚了。几何等待数以长度为$1/n$的槽计数，在极限下它变成指数等待。

::: proposition prop:exponential-geometric-limit (指数分布作为几何分布的极限)
设 $\lambda > 0$，并对每个整数 $n > \lambda$，令 $G_n \sim \operatorname{Geom}(\lambda / n)$。则对每个实数 $t$，以下不等式成立：
$$ \mathbb{P}\Big( \frac{G_n}{n} \le t \Big) \to F(t) \qquad (n \to \infty) , $$
其中$F$是$\operatorname{Exp}(\lambda)$的分布函数。此外，对每个$n$都有$\mathbb{E}[G_n / n] = 1/\lambda$。
:::

::: proof
对于$t < 0$，两边均为0，因为$G_n \ge 1$。设$t \ge 0$。变量$G_n$取整数值，所以$G_n > nt$恰好等价于$G_n > \lfloor nt \rfloor$。由@eq:dl-geometric-tail，
$$ \mathbb{P}\Big( \frac{G_n}{n} > t \Big) = \Big( 1 - \frac{\lambda}{n} \Big)^{\lfloor nt \rfloor} = \exp\Big( \frac{\lfloor nt \rfloor}{n} \cdot n \ln\Big( 1 - \frac\lambda n \Big) \Big) . $$
当$n \to \infty$时，由$(1 - \lambda/n)^n \to e^{-\lambda}$得@prop:elem-exp-limit，故由对数的连续性可得$n \ln(1 - \lambda/n) \to -\lambda$。又$nt - 1 < \lfloor nt \rfloor \le nt$，故$\lfloor nt \rfloor / n \to t$。指数趋于$-\lambda t$，由指数函数的连续性，尾项趋于$e^{-\lambda t}$。所以$\mathbb{P}(G_n / n \le t) \to 1 - e^{-\lambda t} = F(t)$。均值为$\frac1n \cdot \frac{n}{\lambda} = \frac1\lambda$乘以@prop:dl-geometric-mean-variance。
:::

::: lean prop:exponential-geometric-limit
:::

@fig:cl-exponential的（b）图显示了$\lambda = 1$时的收敛性。方差也趋于一致：$\operatorname{Var}(G_n / n) = (1 - \lambda/n) / \lambda^2 \to 1/\lambda^2$。第11章将这种极限称为依分布收敛。

## 无记忆性

几何分布具有无记忆性（@thm:geometric-memoryless）。这一性质在极限中保持。

::: theorem thm:exponential-memoryless (指数分布的无记忆性)
设$X \sim \operatorname{Exp}(\lambda)$。则对所有$s, t \ge 0$，以下等式成立：
$$ \mathbb{P}(X > s + t \mid X > s) = \mathbb{P}(X > t) . $$
此外，对于$s \ge 0$，在给定$X > s$的条件下，$X - s$的条件分布仍然是$\operatorname{Exp}(\lambda)$。
:::

::: proof
事件$\{X > s + t\}$包含于$\{X > s\}$，且$\mathbb{P}(X > s) = e^{-\lambda s} > 0$。由@eq:cl-exponential-tail可知，
$$ \mathbb{P}(X > s + t \mid X > s) = \frac{\mathbb{P}(X > s + t)}{\mathbb{P}(X > s)} = \frac{e^{-\lambda (s + t)}}{e^{-\lambda s}} = e^{-\lambda t} = \mathbb{P}(X > t) . $$
所以给定$X > s$，变量$X - s$对$t \ge 0$有尾部$e^{-\lambda t}$，且非负。它的条件分布函数在$t \ge 0$时为$1 - e^{-\lambda t}$，在$t < 0$时为0，即$\operatorname{Exp}(\lambda)$的分布函数。
:::

::: lean thm:exponential-memoryless
:::

@fig:cl-memoryless用图示展示了这个证明。在$s$处截断密度，保留右侧部分，将其移到0处，再除以$e^{-\lambda s}$。结果就是原来的密度。指数分布不会“老化”。

::: figure fig:cl-memoryless {fig=p1-memoryless-exponential width=1}
$\operatorname{Exp}(1)$的无记忆性。（a）密度$e^{-t}$，其中$T > s = 1$的部分涂阴影。（b）涂阴影的部分向左平移$s$，再除以$\mathbb{P}(T > s) = e^{-s}$。它恰好覆盖原来的密度，原来的密度以虚线画出。
:::

无记忆性赋予了速率第二个含义。对于很小的$h > 0$，
$$ \mathbb{P}(X \le s + h \mid X > s) = 1 - e^{-\lambda h} = \lambda h + O(h^2) . $$
在每个长度为$h$的短时间区间内，无论其使用年限如何，仍能正常工作的部分以约$\lambda h$的概率失效。在定义于$[0, \infty)$上的密度函数中，仅有指数分布具有无记忆性（@exr:cl-memoryless-characterization）。

反例：一辆每10分钟准时到达的公交车，其等待时间服从$\operatorname{Unif}(0, 10)$分布，见@sec:cl-uniform。等9分钟后，公交车必定在1分钟内到达。过去的等待时间对未来的等待时间有很强的预示作用。

## 几个事件中的第一个

这台机器有两个部件。第一个部件故障时间为$\operatorname{Exp}(\lambda)$，第二个部件故障时间为独立的$\operatorname{Exp}(\mu)$。当发生第一次故障时，机器停止运行。它会在何时停止？

::: proposition prop:cl-exponential-minimum (独立指数分布的最小值)
设$X_1, \ldots, X_n$相互独立，且$X_i \sim \operatorname{Exp}(\lambda_i)$。则
$$ \min(X_1, \ldots, X_n) \sim \operatorname{Exp}(\lambda_1 + \cdots + \lambda_n) . $$
:::

::: proof
设$M = \min(X_1, \ldots, X_n)$和$t \ge 0$。最小值超过$t$当且仅当每个$X_i$超过$t$。事件$\{X_i \le t\}$相互独立，因此它们的补事件$\{X_i > t\}$也相互独立（@prop:cp-independent-complements）。故
$$ \mathbb{P}(M > t) = \prod_{i=1}^n \mathbb{P}(X_i > t) = \prod_{i=1}^n e^{-\lambda_i t} = e^{-(\lambda_1 + \cdots + \lambda_n) t} . $$
对于$t < 0$，$\mathbb{P}(M \le t) = 0$。这是$\operatorname{Exp}(\lambda_1 + \cdots + \lambda_n)$的分布函数，因此由@thm:cdf-determines-distribution可知，$M$服从这种分布。
:::

::: lean prop:cl-exponential-minimum
:::

速率相加。设成年人的来电速率为每分钟2次，儿童的来电速率为每分钟1次，且二者相互独立。则任何一类来电的首次来电都以速率3到来。

::: example ex:cl-exponential-lamps (例题：两盏灯)
一个房间有两盏灯。两盏灯的寿命相互独立，均值分别为1000小时和500小时，且都不会“老化”。求第一盏灯故障前的平均时间，以及400小时后两盏灯都仍能正常工作的概率。

寿命分别为$X \sim \operatorname{Exp}(\frac{1}{1000})$和$Y \sim \operatorname{Exp}(\frac{1}{500})$，速率的单位为每小时的故障次数。由@prop:cl-exponential-minimum可知，首次故障服从参数为$\frac{1}{1000} + \frac{2}{1000} = \frac{3}{1000}$的指数分布，其均值为$\frac{1000}{3} \approx 333$小时。当首次故障在400小时之后发生时，两盏灯在400小时后都仍能正常工作，这一事件的概率为$e^{-400 \cdot 3/1000} = e^{-1.2} \approx 0.30$。
:::

::: pitfall pit:cl-rate-or-mean (速率还是均值)
书籍有两种方式写出指数分布。本书及 Mathlib（`ProbabilityTheory.expMeasure r`）采用速率$\lambda$，密度为$\lambda e^{-\lambda x}$，均值为$1/\lambda$。其他书籍和部分软件采用均值$\theta = 1/\lambda$，密度为$\frac1\theta e^{-x/\theta}$。因此，“参数2”可能指均值为$\frac12$，也可能指均值为2。计算前要确认指的是哪一种。
:::

::: check chk:cl-exponential
1. 设 $X \sim \operatorname{Exp}(2)$。求 $\mathbb{P}(X > 1)$、$\mathbb{P}(1 < X \le 2)$以及 $X$的中位数。
2. 某部件的寿命服从指数分布，均值为4年。它已经工作了3年。求它再正常工作2年的概率。
3. 三台相互独立的服务器分别在均值为10天、20天和20天的指数时间后故障。求首次故障发生时间的分布及其均值。
:::
