---
title: 皮亚诺核
---

N1证明：对于单区间梯形误差为$\int w f''$，其中权重$w$保持同一符号（@lem:num-trapezoid-panel），并由此推出了常数$\frac{1}{12}$。辛普森误差的证明则需要一个单独的技巧。G. 皮亚诺发现，一种论证可以覆盖所有法则：一个在次数为$m$的多项式上为零的误差泛函，可以写成$f^{(m + 1)}$与一个固定函数的积分。本节的讨论对象就是这个函数。

## 核

设$E(f) = I(f) - Q_n(f)$为某求积法则在$[a, b]$上的误差，其节点均在$[a, b]$中。对整数$m \ge 0$和点$t$，记$(x - t)_+^{m}$为关于$x$的函数：当$x > t$时取值为$(x - t)^{m}$，否则取值为$0$。它具有$m - 1$阶连续导数；当$m = 0$时，它就是一个阶跃函数。

::: definition def:qdr-peano-kernel (皮亚诺核)
设$E$为精确度至少为$m$的求积法则的误差。$E$的$m$阶**皮亚诺核**定义为
$$ K(t) = \frac{1}{m!} \, E\bigl( x \mapsto (x - t)_+^{m} \bigr) , \qquad a \le t \le b , $$
其中$E$把$(x - t)_+^{m}$看作$x$的函数来作用。
:::

::: lean def:qdr-peano-kernel
:::

::: theorem thm:qdr-peano (皮亚诺核定理) {lean="none: the proof needs the Peano kernel of a rule and Taylor's theorem with the integral remainder, and it is long"}
设$E$为$[a, b]$上某求积法则的误差，其节点在$[a, b]$中，精确度至少为$m$；又设$f \in C^{m + 1}[a, b]$。则
$$ E(f) = \int_a^b K(t) \, f^{(m + 1)}(t) \, dt . $$ {#eq:qdr-peano}
若$K$在$[a, b]$上不变号，则存在$\xi \in [a, b]$使得
$$ E(f) = \frac{E(x^{m + 1})}{(m + 1)!} \, f^{(m + 1)}(\xi) . $$ {#eq:qdr-peano-mean}
:::

::: proof
带有积分余项的泰勒公式，由基本积分定理经$m$次分部积分得到，对$x \in [a, b]$成立。
$$ f(x) = q(x) + \frac{1}{m!} \int_a^x (x - t)^{m} f^{(m + 1)}(t) \, dt = q(x) + \frac{1}{m!} \int_a^b (x - t)_+^{m} f^{(m + 1)}(t) \, dt , $$
其中$q$是在$a$处展开的$m$次泰勒多项式。对两边作用$E$。由于$E(q) = 0$，只剩下积分项。$E$中的求积部分在节点处计算这个积分项，得到$\sum_j w_j \frac{1}{m!} \int_a^b (x_j - t)_+^{m} f^{(m + 1)}(t) \, dt$。积分部分给出一个有界函数在$x$和$t$上的二重积分；该函数除在线$x = t$上以外处处连续，因此可以交换积分次序。在两部分中，$E$都移到关于$t$的积分号内，于是
$$ E(f) = \int_a^b \frac{1}{m!} E\bigl( (x - t)_+^{m} \bigr) f^{(m + 1)}(t) \, dt = \int_a^b K(t) f^{(m + 1)}(t) \, dt . $$
若$K$保持同一符号，则由积分中值定理，存在$\xi$使得$E(f) = f^{(m + 1)}(\xi) \int_a^b K$。为求$\int_a^b K$，将@eq:qdr-peano作用于$f = x^{m + 1}/(m + 1)!$，其$m + 1$阶导数为1：$\int_a^b K = E(x^{m + 1})/(m + 1)!$。
:::

@eq:qdr-peano-mean中的常数无需积分：它就是单区间上该法则对该单项式的误差。当$K$变号时，@eq:qdr-peano仍给出精确界$\lvert E(f) \rvert \le \max \lvert f^{(m + 1)} \rvert \int_a^b \lvert K \rvert$。

## 梯形法则与辛普森法则

对于梯形法则在$[0, 1]$和$m = 1$上的应用，
$$ K(t) = \int_0^1 (x - t)_+ \, dx - \frac{1}{2} \bigl( (0 - t)_+ + (1 - t)_+ \bigr) = \frac{(1 - t)^{2}}{2} - \frac{1 - t}{2} = -\frac{t (1 - t)}{2} , $$
这是$\le 0$，其中$\int_0^1 K = -\frac{1}{12}$。所以$E(f) = -\frac{1}{12} f''(\xi)$。在宽度为$h$的区间上，代换$x = c + sh$将核乘以$h^{2}$，将积分乘以一个$h$，因此$E = -\frac{h^{3}}{12} f''(\xi)$；对复合法则，有
$$ I(f) - T_n(f) = -\frac{(b - a) h^{2}}{12} f''(\xi) , $$ {#eq:qdr-trapezoid-exact}
其中各区间上的值$f''(\xi_k)$由介值定理平均为一个值。这把@thm:trapezoidal-error中给出的是一个界，变成了等号成立。

$[-1, 1]$上辛普森法则的次数为3，所以取$m = 3$。计算@exr:qdr-simpson-kernel可得
$$ K(t) = -\frac{(1 - \lvert t \rvert)^{3} (1 + 3 \lvert t \rvert)}{72} , \qquad \int_{-1}^{1} K = -\frac{1}{90} . $$
这个常数也可不经核、直接由@eq:qdr-peano-mean得出：$E(x^{4}) = \frac{2}{5} - \frac{1}{3}(1 + 0 + 1) = -\frac{4}{15}$，且$-\frac{4}{15}/4! = -\frac{1}{90}$。在半宽为$h$的区间对（两段等宽区间）上，误差为$-\frac{h^{5}}{90} f^{(4)}(\xi)$；复合法则有$I - S_n = -\frac{(b - a) h^{4}}{180} f^{(4)}(\xi)$，同样是等式。@fig:qdr-peano-kernels画出了两个核。

::: figure fig:qdr-peano-kernels {fig=c1-qdr-peano-kernels width=0.95}
两个法则的皮亚诺核。(a)$[0, 1]$上$m = 1$的梯形法则：$K(t) = -t(1 - t)/2$，最小值为$-\frac{1}{8}$。(b)$[-1, 1]$上$m = 3$的辛普森法则：$K(t) = -(1 - \lvert t \rvert)^{3}(1 + 3\lvert t \rvert)/72$，最小值为$-\frac{1}{72}$，画出的高度是(a)的9倍。两者的核都保持同一符号，因此中值形式@eq:qdr-peano-mean适用。
:::

一个反例：辛普森法则对线性函数也精确，所以它也有一个$m = 1$阶的核。当$0 \le t \le 1$时，这个核是$\frac{(1 - t)^{2}}{2} - \frac{1 - t}{3} = \frac{(1 - t)(1 - 3t)}{6}$，它在$t = \frac{1}{3}$处变号，且关于$t$是偶函数。中值形式对它不成立。它的积分为$E(x^{2})/2 = 0$，所以中值形式会对每个$f$给出$E(f) = 0$，这是错误的，因为$E(x^{4}) = -\frac{4}{15}$。有用的那个核是阶数最高的核。

## 使用误差公式

等式@eq:qdr-trapezoid-exact比一个界包含更多信息。若在$[a, b]$上$f'' > 0$，则梯形法则偏大；而中点法则的核为正（@exr:qdr-midpoint-kernel），所以偏小。因此两个法则夹住了积分值。对$\int_0^1 e^{x}$取一个区间时，中点法则给出$1.6487$，梯形法则给出$1.8591$，而$e - 1 = 1.7183$介于两者之间。

::: pitfall pit:qdr-peano-sign
中值形式@eq:qdr-peano-mean只在核保持同一符号时成立。许多高阶法则不具有这一性质。此时应改用$\int \lvert K \rvert$的界；它大于$\lvert \int K \rvert$。或者，在引用误差常数之前，先数值检验核的符号。
:::

::: check chk:qdr-peano
1. 求法则$Q(f) = f(0)$在$[0, 1]$上的$m = 0$阶核，并推出$E(f) = \frac{1}{2} f'(\xi)$。
2. 为什么是$\int_a^b K = E(x^{m + 1})/(m + 1)!$？
3. 已知$\frac{3}{8}$法则在$[0, 3]$上的3阶核保持同一符号，利用@eq:qdr-peano-mean求它的误差常数。
:::
