---
title: 离散随机变量的期望值
---

掷一枚公平硬币，直到第一次出现正面，设$N$为抛掷次数。则$\mathbb{P}(N = n) = 2^{-n}$对$n = 1, 2, 3, \ldots$成立。你平均需要掷多少次？开头的骰子有六个值，我们取了加权平均$\sum x \, p(x)$。这里同样的方法给出一个级数，
$$ 1 \cdot \tfrac12 + 2 \cdot \tfrac14 + 3 \cdot \tfrac18 + 4 \cdot \tfrac{1}{16} + \cdots , $$
我们必须问它是否收敛，以及它的和是否与项的顺序无关。

## 定义

设$X$为离散随机变量，其概率质量函数为$p_X$（@def:pmf）。于是$X$的取值都在一个可数集$S$中，并且对每个$x \in S$都有$p_X(x) = \mathbb{P}(X = x)$。一般来说，$S$中的取值没有自然顺序：$S$可以是整数，也可以是有理数。所以我们需要一个与顺序无关的和；由@prop:ser-rearrange-absolute可知，绝对收敛能给出这样的和。

::: definition def:expectation-discrete (离散随机变量的期望)
设$X$为取值为可数集$S$中元素的离散随机变量，其概率质量函数为$p_X$。若
$$ \sum_{x \in S} |x| \, p_X(x) < \infty , $$
则$X$有**期望**，也叫均值，它是一个数
$$ \mathbb{E}[X] = \sum_{x \in S} x \, p_X(x) . $$
如果$|x| \, p_X(x)$的和为无穷大，则$X$没有期望。
:::

::: lean def:expectation-discrete
:::

当$S$为有限值时，该条件成立，且$\mathbb{E}[X]$是一个有限的加权平均，如同骰子的情况。当$S$为无穷时，将其表示为$x_1, x_2, \ldots$。该条件说明级数$\sum_k x_k \, p_X(x_k)$绝对收敛。则每个列表给出相同的和，由@prop:ser-rearrange-absolute可知，且$\mathbb{E}[X]$是良定义的。

对于随机变量$X \ge 0$，各项非负，和$\sum_x x \, p_X(x)$总在$[0, \infty]$中取值。当和发散时，我们写作$\mathbb{E}[X] = \infty$。这样表达很方便，但这种$X$在@def:expectation-discrete意义下没有期望。

## 例子

::: example ex:exp-discrete-examples (离散随机变量的期望值)
1. 一个公平的骰子：$\mathbb{E}[X] = \frac16 (1 + 2 + \cdots + 6) = \frac{21}{6} = 3.5$。
2. 一个常数：如果对每个结果都有$X = c$，那么$\mathbb{E}[X] = c \cdot 1 = c$。
3. 指示变量：对于事件$A$，令$\mathbf{1}_A$在$A$时为1，在$A$时为0。则$\mathbb{E}[\mathbf{1}_A] = 0 \cdot \mathbb{P}(A^c) + 1 \cdot \mathbb{P}(A) = \mathbb{P}(A)$。一枚出现正面的概率为$p$的硬币，正面记1，其均值为$p$。
4. 第一次正面： $\mathbb{E}[N] = \sum_{n \ge 1} n \, 2^{-n}$。各项非负，由比值判别法（@thm:ratio-test）可知该级数收敛。下面求它的和。
:::

为了求第一次正面的和，取一枚正面概率为$q \in (0, 1]$的硬币，于是$\mathbb{P}(N = n) = (1 - q)^{n - 1} q$。令$r = 1 - q$。对$0 \le r < 1$，几何级数$\sum_{n \ge 0} r^n = \frac{1}{1 - r}$绝对收敛，所以它与自身的柯西乘积收敛到$\frac{1}{(1 - r)^2}$（@thm:cauchy-product）。乘积的第$n$项是$\sum_{k=0}^{n} r^k r^{n-k} = (n + 1) r^n$。因此
$$ \sum_{n=1}^{\infty} n r^{n-1} = \sum_{n=0}^{\infty} (n + 1) r^n = \frac{1}{(1 - r)^2} , \qquad \mathbb{E}[N] = q \sum_{n=1}^{\infty} n (1 - q)^{n-1} = \frac{q}{q^2} = \frac{1}{q} . $$
一枚公平硬币平均需要掷2次，骰子平均需要掷6次才第一次出现六点。@sec:exp-tail给出了另一种不用柯西乘积的证明。

## 反例

一个随机变量的概率之和可以是1，却仍然没有期望。概率必须趋于0，但它们可能趋于0太慢，使加权和发散。

::: example ex:exp-no-mean-discrete (无期望)
1. 设$\mathbb{P}(X = n) = \frac{1}{n(n + 1)}$对$n = 1, 2, 3, \ldots$成立。这些数之和为1，因为级数是望远镜级数。但是
$$ \sum_{n=1}^{\infty} n \cdot \frac{1}{n(n + 1)} = \sum_{n=1}^{\infty} \frac{1}{n + 1} = \infty $$
由@prop:harmonic-diverges可知。所以$\mathbb{E}[X] = \infty$。
2. 当$Y = (-1)^n n$成立时令$X = n$，其中$X$如第1部分。级数$\sum_n (-1)^n n \cdot \frac{1}{n(n+1)} = \sum_n \frac{(-1)^n}{n + 1}$由交错级数判别法收敛，但不绝对收敛。由@thm:riemann-rearrangement可知，换一种取值顺序可以得到任意和。所以没有哪个和是正确的，$Y$没有期望。
:::

## 期望作为对结果的求和

在离散概率空间（@def:discrete-probability-space）上，我们也可以对结果进行求和。当$X$是结果的复杂函数时，这种形式很有用。

::: proposition prop:exp-outcome-sum (对结果求和)
设$(\Omega, \mathcal{P}(\Omega), \mathbb{P})$为离散概率空间，权重为$p$，并设$X : \Omega \to \mathbb{R}$。则$X$有期望，当且仅当$\sum_{\omega \in \Omega} |X(\omega)| \, p(\omega) < \infty$，此时
$$ \mathbb{E}[X] = \sum_{\omega \in \Omega} X(\omega) \, p(\omega) . $$
:::

::: proof
$X$的取值构成可数集$S$，事件$\{X = x\}$对每个$x \in S$把$\Omega$分成互不相交的部分。非负项在可数集上的和不会因分组而改变，因为两边都是同一个有限和的上确界，如@sec:ps-discrete所示。所以
$$ \sum_{\omega \in \Omega} |X(\omega)| \, p(\omega) = \sum_{x \in S} \sum_{\omega : X(\omega) = x} |x| \, p(\omega) = \sum_{x \in S} |x| \, p_X(x) . $$
这证明了第一个结论。当和有限时，可以分别对$X$的正值和负值做同样的分组，因为这两个和都是有限的。把两个结果相减。
:::

::: lean prop:exp-outcome-sum
:::

::: example ex:exp-two-dice (例题：两个骰子中的较大值)
掷两个公平的骰子，设$M$为两个数中的较大值。求$\mathbb{E}[M]$。

先看数值。$M \le m$表示两个骰子的点数都至多为$m$，所以$\mathbb{P}(M \le m) = \frac{m^2}{36}$。因此$\mathbb{P}(M = m) = \frac{m^2 - (m-1)^2}{36} = \frac{2m - 1}{36}$，并
$$ \mathbb{E}[M] = \frac{1}{36} \sum_{m=1}^{6} m (2m - 1) = \frac{1 + 6 + 15 + 28 + 45 + 66}{36} = \frac{161}{36} \approx 4.47 . $$
由@prop:exp-outcome-sum可知，我们也可以将$\max(a, b)$加总到36组$(a, b)$上，并除以36。第$a = 6$行得到$6 \cdot 6 = 36$，第$a = 5$行得到$5 \cdot 5 + 6 = 31$，依此类推。总和为$36 + 31 + 27 + 24 + 22 + 21 = 161$，如前所述。
:::

::: pitfall pit:exp-not-a-value (均值不必是可能的取值)
骰子的均值是3.5，但没有哪个骰子会掷出3.5。均值也不是最可能的取值：两个骰子中的较大者的均值为4.47，而最可能的取值是6。均值是平衡点，如@fig:exp-balance所示。一个概率很小但离得很远的取值，可以把均值拉得很远。
:::

::: check chk:exp-discrete
1. 一个随机变量取值为$-1$、$0$、$2$，对应的概率分别为$0.3$、$0.5$、$0.2$。求其期望。
2. 一张彩票售价2欧元。它以概率$0.001$赢得1000欧元，否则什么也赢不到。求一张彩票的期望收益。
3. 设$\mathbb{P}(X = n) = \frac{6}{\pi^2 n^2}$对$n = 1, 2, \ldots$成立。$X$有期望吗？
:::
