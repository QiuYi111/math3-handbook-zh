---
title: Frobenius 方法
---

本节证明级数收敛，因此可得解，并在递推关系失效的情况下求出第二个解的形式。

## 收敛

形式为@eq:frob-ansatz、系数由@eq:frob-frobenius-recurrence给出、指数$r$是指示方程的根的解，称为**弗罗贝尼乌斯级数**。弗罗贝尼乌斯方法就是求这类解。这些解定义在奇点的右侧。在左侧，用$|t|^r$代替 $t^r$，同样的方法也适用，因为 $s = -t$ 把 @eq:frob-regular 化成同样形式的方程。

::: theorem thm:frob-frobenius (弗罗贝尼乌斯定理)
设$0$为@eq:frob-regular的正则奇点，其中$p$和$q$的级数在$|t| < R$内收敛。设$r_1 \ge r_2$为指示方程的实根。

1. 取$a_0 = 1$，并在@eq:frob-frobenius-recurrence中用$r = r_1$的系数，则级数$h_1(t) = \sum_k a_k t^k$在$|t| < R$内收敛，且$y_1 = t^{r_1} h_1(t)$在$(0, R)$上满足@eq:frob-regular。
2. 若$r_1 - r_2$不是整数，则$r_2$也不是整数，两个解$y_1 = t^{r_1} h_1(t)$和$y_2 = t^{r_2} h_2(t)$在$(0, R)$上构成基本解组。
:::

::: proof
由于$F(r) = (r - r_1)(r - r_2)$，有$F(r_1 + k) = k (k + d)$和$F(r_2 + k) = k (k - d)$，其中$d = r_1 - r_2 \ge 0$。对$k \ge 1$，第一个不小于$k^2$。若$d$不是整数，则第二个对$k \ge 1$没有零点；又因$(k - d)/k \to 1$，存在$\delta \in (0, 1]$，使得对一切$k \ge 1$都有$|k - d| \ge \delta k$。因此，当$r = r_1$，以及在第二种情形下当$r = r_2$时，@eq:frob-frobenius-recurrence唯一确定所有$a_k$，且$|F(r + k)| \ge \delta k^2$满足$\delta = 1$（对$r_1$）。

固定$\rho$，使$0 < \rho < R$。与@thm:frob-analytic的证明一样，存在$M$，使得对一切$m$都有$|p_m| \le M \rho^{-m}$和$|q_m| \le M \rho^{-m}$。对$j < k$，
$$ \big| (r + j) p_{k-j} + q_{k-j} \big| \le M (|r| + j + 1) \rho^{-(k-j)} \le M (|r| + 1) \, k \, \rho^{-(k-j)} . $$
利用$K = M(|r| + 1)/\delta$，递推关系得到
$$ |a_k| \le \frac{K}{k} \sum_{j=0}^{k-1} \rho^{-(k-j)} |a_j| , \qquad k \ge 1 . $$
令$c_0 = 1$，并令$c_k$由上述关系中取等号定义。由归纳法得$|a_k| \le c_k$。函数$C(t) = (1 - t/\rho)^{-K}$满足
$$ t \, C'(t) = K \frac{t/\rho}{1 - t/\rho} \, C(t) = K \Big( \sum_{m \ge 1} \rho^{-m} t^m \Big) C(t) , $$
比较$t^k$的系数可知，其泰勒级数的系数满足与$c_k$相同的关系，且具有相同的$c_0$。因此，$\sum_k c_k t^k$是$(1 - t/\rho)^{-K}$的二项式级数，其在$|t| < \rho$内收敛，而$\sum_k a_k t^k$也在$|t| < \rho$内收敛。由于$\rho < R$是任意的，故其在$|t| < R$内收敛。

在收敛半径内，导出@eq:frob-frobenius-recurrence的计算是成立的：$t^r h(t)$可以逐项求导，与$p$和$q$的乘积都是柯西乘积。因此，$t^2 y'' + t p y' + q y$中每一项$t^{r+k}$的系数都等于@eq:frob-frobenius-recurrence的左边，而它为$0$。在第二种情形$y_1 / y_2 = t^{d} h_1(t) / h_2(t)$中，$h_1(0) = h_2(0) = 1$。在$0$附近，这个商的行为像$t^d$乘以$d > 0$，所以它不是常数，两个解线性无关。
:::

若$p$和$q$都是多项式，则弗罗贝尼乌斯级数对一切$t$收敛。对复根$\alpha \pm i \beta$，同样的证明对复系数也适用，而$t^{\alpha + i\beta} h(t)$的实部和虚部构成基本解组。

## 对数情形

若$r_1 - r_2 = N$是整数，定理的第一部分仍给出$y_1$。用降阶法可得到第二个解及其形式。

::: proposition prop:frob-log-case (两个根相差整数时的第二个解)
在@thm:frob-frobenius中，设$r_1 - r_2 = N$，其中$N \ge 0$是整数。则存在与$y_1$线性无关的第二个解$y_2$，形式如下。

1. 若$N = 0$，则$y_2(t) = y_1(t) \ln t + t^{r_1} \sum_{k \ge 1} b_k t^k$。
2. 若$N \ge 1$，则$y_2(t) = c \, y_1(t) \ln t + t^{r_2} \sum_{k \ge 0} b_k t^k$，其中$b_0 = 1$，$c$为常数，它可以为$0$。

这些级数在$|t| < R$内收敛。
:::

::: proof
我们只在$t > 0$较小时证明这一形式。写$y_1 = t^{r_1} h_1(t)$，其中$h_1(0) = 1$，并选$\rho > 0$使$h_1$在$[0, \rho)$上无零点。将@eq:frob-regular除以$t^2$，得$y'' + \frac{p(t)}{t} y' + \frac{q(t)}{t^2} y = 0$。量$w$作为@prop:lvar-reduction的函数，除去一个常数因子后为
$$ w(t) = \exp\Big( -\int \frac{p(s)}{s} \, ds \Big) = t^{-p_0} \, g(t) , \qquad g(t) = \exp\Big( -\int_0^t \frac{p(s) - p_0}{s} \, ds \Big) , $$
其中$(p(s) - p_0)/s$是幂级数，因此$g$解析，且$g(0) = 1$。指示方程的根之和为$r_1 + r_2 = 1 - p_0$，所以$-p_0 - 2 r_1 = r_2 - r_1 - 1 = -N - 1$，而
$$ \frac{w}{y_1^2} = t^{-N-1} \, \frac{g(t)}{h_1(t)^2} = t^{-N-1} \sum_{k \ge 0} h_k t^k , \qquad h_0 = 1 , $$
其中幂级数在$|t| < \rho$内收敛。逐项积分：项$k = N$给出$h_N \ln t$，其余各项给出$h_k t^{k-N}/(k - N)$。由@prop:lvar-reduction，
$$ y_2 = y_1 \int \frac{w}{y_1^2} = h_N \, y_1 \ln t + t^{r_1} h_1(t) \sum_{k \ne N} \frac{h_k}{k - N} \, t^{k - N} $$
是第二个解，与$y_1$线性无关。由于$t^{r_1 - N} = t^{r_2}$，最后一项是$t^{r_2}$乘以一个幂级数。若$N = 0$，则$\ln t$的系数为$h_0 = 1$，级数从$k = 1$开始，这就是第一种形式。若$N \ge 1$，级数从$h_0/(0 - N) = -1/N$开始，而$-N y_2$具有第二种形式，其中$c = -N h_N$。

这就在$(0, \rho)$上证明了该形式。要推广到$R$，把该形式代入方程：得到关于$b_k$的递推式，其因子 $F(r_2 + k)$ 与前面相同，并且@thm:frob-frobenius的证明中的优级数仍适用。细节从略。
:::

实际计算时不用积分。而是把@prop:frob-log-case的形式代入方程，解出$c$和$b_k$。当$N \ge 1$时，由$r_2$得到的递推式按@eq:frob-frobenius-recurrence进行，直到$k = N - 1$。在$k = N$处，因子$F(r_2 + N)$为$0$。若此步方程其余部分也为$0$，则$b_N$可任意取，$c = 0$，且没有对数项。否则$c \ne 0$由这一步确定。

::: example ex:frob-log-needed ($N = 1$的对数)
方程$t^2 y'' - t y = 0$中$p = 0$，$q = -t$，因此$F(r) = r(r - 1)$，根为$r_1 = 1$和$r_2 = 0$。对$r_1$，递推式@eq:frob-frobenius-recurrence为$(k + 1) k \, a_k = a_{k-1}$，所以
$$ y_1(t) = \sum_{k \ge 0} \frac{t^{k+1}}{k! \, (k + 1)!} = t + \frac{t^2}{2} + \frac{t^3}{12} + \cdots . $$
对$r_2 = 0$，递推式为$k(k - 1) b_k = b_{k-1}$，在$k = 1$处即$0 = b_0 = 1$。所以没有不含对数的解。代入$y_2 = c \, y_1 \ln t + \sum_k b_k t^k$，由乘积法则
$$ t^2 (y_1 \ln t)'' - t (y_1 \ln t) = \ln t \, (t^2 y_1'' - t y_1) + 2t y_1' - y_1 = 2t y_1' - y_1 = t + \cdots , $$
在$y_2$的方程中，$t$的系数为$c - b_0 = 0$。所以$c = 1$。
:::

## 对指数求导的弗罗贝尼乌斯方法

对于二重根，还有第二种得到对数的方法，即文献 [@frobenius1873] 中的方法。把$r$看作变量。取$a_0 = 1$，从@eq:frob-frobenius-recurrence解出$k \ge 1$；所得$a_k(r)$是$r$的有理函数，在$r_1$附近有定义。对于$Y(t, r) = t^r \sum_k a_k(r) t^k$，除首项外所有系数都抵消，所以
$$ t^2 Y_{tt} + t p Y_t + q Y = F(r) \, t^r . $$
在二重根处，$F(r) = (r - r_1)^2$。关于$r$求导：右边变为$2(r - r_1) t^r + (r - r_1)^2 t^r \ln t$，它在$r = r_1$处为零。$t$的求导与$r$的求导可交换，所以
$$ \frac{\partial Y}{\partial r}(t, r_1) = y_1(t) \ln t + t^{r_1} \sum_{k \ge 1} a_k'(r_1) \, t^k $$
是一个解。这直接给出@prop:frob-log-case中的$b_k = a_k'(r_1)$。@exr:frob-frobenius-paper在论文中有进一步的说明。

::: check chk:frob-method
1. 求$2 t^2 y'' + t y' - (1 + t) y = 0$在$0$处的两个弗罗贝尼乌斯级数的前三个非零项。
2. $t^2 y'' + t y' - (1 + t^2) y = 0$属于@prop:frob-log-case的哪种情形？$N$是多少？
3. 当$r_1 - r_2$是正整数时，为什么@thm:frob-frobenius的证明对$r_2$不成立？
:::
