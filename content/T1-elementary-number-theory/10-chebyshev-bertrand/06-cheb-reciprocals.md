---
title: 素数倒数的和
---

平方数在整数中极为稀少，且$\sum 1/n^2$收敛。质数则要频繁得多。1737年，欧拉证明了质数上的$1/p$之和为无穷大，并指出其行为类似于$\sum 1/n$的对数[@euler1737]。下面的证明沿用了他的思路，并给出了一个明确的上界。

::: proposition prop:cheb-reciprocals (欧拉的发散性)
对每一个实数 $x \geq 2$，
$$
\sum_{p \leq x} \frac{1}{p} > \log \log x - 1 .
$$
所以，素数上的$1/p$之和发散。
:::

::: proof
设$P(x) = \prod_{p \leq x} (1 - 1/p)^{-1}$。每个因子都是一个几何级数，$(1 - 1/p)^{-1} = \sum_{k \geq 0} p^{-k}$。将有限个级数相乘。乘积中的每一项都是$1/m$，对应一个数$m$，其所有质因数都不超过$x$。由唯一分解定理（@thm:fundamental-theorem-arithmetic），每个这样的$m$恰好出现一次。每一个满足$m \leq x$的数都是这样的数，因此由@lem:arf-harmonic可知，
$$
P(x) \geq \sum_{m \leq x} \frac{1}{m} > \log x .
$$
对于$0 \leq t \leq 1/2$，
$$
-\log(1 - t) = t + \frac{t^2}{2} + \frac{t^3}{3} + \cdots \leq t + \frac{t^2}{2}(1 + t + t^2 + \cdots) = t + \frac{t^2}{2(1 - t)} \leq t + t^2 .
$$
取$P(x)$的对数，并令$t = 1/p$：
$$
\log \log x < \log P(x) = \sum_{p \leq x} -\log\Big(1 - \frac1p\Big) \leq \sum_{p \leq x} \frac1p + \sum_{p \leq x} \frac{1}{p^2} .
$$
最后一个和小于 $\sum_{n \geq 2} \frac{1}{n(n - 1)} = 1$，这证明了上界。
:::

@fig:cheb-reciprocals把这个和与$\log \log x$进行比较。差值很快稳定下来：在$x = 10$处为$0.342$，在$x = 100$处为$0.276$，在$x = 10^6$处为$0.2615$。

::: figure fig:cheb-reciprocals {fig=t1-cheb-reciprocals width=0.85}
$\sum_{p \leq x} 1/p$随$x \leq 10^6$变化，在$x$的对数尺度上，画出了它与$\log \log x + 0.2615$（实曲线）以及@prop:cheb-reciprocals的下界$\log \log x - 1$（虚线）的对比。
:::

1874年，梅滕斯证明了这个差值有极限 [@mertens1874]：
$$
\sum_{p \leq x} \frac{1}{p} = \log \log x + M + E(x), \qquad |E(x)| \leq \frac{c}{\log x} ,
$$
其中$c$是常数，$M = 0.2614972\ldots$是梅塞尔-梅滕斯常数。这个和增长得非常缓慢：它首次超过3时，对应的素数是$5195977$；直到接近$x = 2 \cdot 10^{18}$时，它才超过4。

该命题给出了存在无穷多个素数的另一种证明。它还说明：素数并不像平方数那样稀少，也不像2的幂那样稀少。埃尔德什于1938年找到了一种仅统计整数的发散性证明@erdos1938。@exr:cheb-erdos-reciprocals在此基础上继续展开。

::: check chk:cheb-reciprocals
1. 计算$\sum_{p \leq 30} 1/p$，并将它与$\log \log 30 - 1$和$\log \log 30 + M$比较。
2. 证明 $\prod_{p \leq x}(1 - 1/p) < 1/\log x$ 对于 $x \geq 2$。
3. 为何$\sum_{p} 1/p^2$收敛？
:::
