---
title: 不同的子集和
---

$\{1, 2, 4, \dots, 2^{k - 1}\}$的任意两个子集都不可能有相同的和，因为每个整数都有唯一的二进制展开。这样的集合中，最大元素最小能达到多少？二阶矩给出了一个下界。

::: definition def:smm-distinct-sums (互异的子集和)
由$k$个正整数组成的集合$\{x_1, \dots, x_k\}$称为**基于集和互不相同的集合**，是指它的$2^k$个子集具有$2^k$个互不相同的和。这里空子集的和为 0。
:::

::: lean def:smm-distinct-sums
:::

例如，$\{3, 5, 6, 7\}$的子集和互不相同，而$\{1, 2, 3\}$则不然，因为$1 + 2 = 3$。使得$[n]$包含一个$k$个整数的互异子集和集合的最小$n$是多少？我们称它为$k$的最小最大元素。2的幂表明它至多为$2^{k - 1}$。@fig:smm-subset-sums给出了最大元素更小的集合。

::: figure fig:smm-subset-sums {fig=d4-smm-subset-sums width=1}
(a) 卷积与盖伊构造的互异子集和集合，元素个数为$k = 1, \dots, 6$。它们的最大元素1、2、4、7、13和24都是可能的最小值。(b) $\{3, 5, 6, 7\}$的16个子集和在区间0到21上的位置。它们互不相同，在0到21这22个数中有6个没有被取到。
:::

## 计数与二阶矩

第一个界限来自计数。集合中所有 $2^k$ 的和都位于 $[n]$ 内，且互不相同，因此有 $\{0, 1, \dots, kn\}$，进而得到 $2^k \le kn + 1$。于是有 $n \ge (2^k - 1)/k$，取对数得 $k \le \log_2 n + \log_2 \log_2 n + O(1)$。但大多数和集中在中间区域。一个随机子集的和具有均值 $\frac12 \sum x_i$，标准差约为 $n \sqrt{k}$，而非 $nk$。切比雪夫不等式对此给出了精确表述。

::: theorem thm:smm-subset-sums (埃尔德什与莫泽) {lean="none: a second moment bound with real estimates; the proof is long"}
若$\{x_1, \dots, x_k\} \subseteq [n]$具有互异的子集和，则
$$ n \ge \frac{2^{k + 1} - 3}{3 \sqrt{3k}} . $$ {#eq:smm-subset-bound}
所以 $k \le \log_2 n + \frac12 \log_2 \log_2 n + O(1)$。
:::

::: proof
设$\varepsilon_1, \dots, \varepsilon_k$相互独立，每个都以概率$1/2$取0或1；设$X = \sum_i \varepsilon_i x_i$是一个均匀随机子集的和。它的期望为$m = \frac12 \sum_i x_i$。各项相互独立且$\operatorname{Var}(\varepsilon_i x_i) = x_i^2/4$，所以$\sigma^2 = \operatorname{Var} X = \frac14 \sum_{i = 1}^{k} x_i^2 \le k n^2 / 4$。设$\lambda > 1$。由切比雪夫不等式得$\mathbb{P}(\lvert X - m \rvert < \lambda \sigma) \ge 1 - 1/\lambda^2$。现在来计数。这些和互不相同，所以$X$取每个整数值的概率为$2^{-k}$或0。以$m$为中心、长度为$2 \lambda \sigma$的开区间至多包含$2 \lambda \sigma + 1$个整数。因此
$$ 1 - \frac{1}{\lambda^2} \le \mathbb{P}(\lvert X - m \rvert < \lambda \sigma) \le \frac{2 \lambda \sigma + 1}{2^k} \le \frac{\lambda n \sqrt{k} + 1}{2^k} . $$
取$\lambda = \sqrt{3}$，则$1 - 1/\lambda^2 = 2/3$。于是$2^{k + 1}/3 \le \sqrt{3k} \, n + 1$，即@eq:smm-subset-bound。

对于第二个结论，对$2^{k + 1} \le 3 \sqrt{3k} \, n + 3 \le 6 \sqrt{3k} \, n$取对数，得$k \le \log_2 n + \frac12 \log_2 k + O(1)$。计数界对所有充分大的$n$给出$k \le 2 \log_2 n$，因此$\frac12 \log_2 k \le \frac12 \log_2 \log_2 n + \frac12$。
:::

对于$k = 1, \dots, 7$，关于最小最大元素的上界@eq:smm-subset-bound分别为$0.19$、$0.68$、$1.44$、$2.79$、$5.25$、$9.82$和$18.40$。真实值分别为1、2、4、7、13、24和44。该上界的增长速度与$2^k / \sqrt{k}$相同，而真实值与$2^k$之比缓慢下降，从$1/2$降到$0.34$。

埃爾多斯猜想，對於某個常數$c > 0$，最小的最大元素至少為$c \, 2^k$，此猜想尚未解決。康韋與古伊構造的集合的最大元素為 1, 2, 4, 7, 13, 24, 44, 84, 161, 309，等等，且小於$2^k/3$對於$8 \le k \le 14$。

## 寻找最小的最大元素

搜索程序可以找出$k$较小时的最小最大元素。

::: algorithm alg:smm-subset-sums (最小的最大元素)
1. 对$n = k, k + 1, \dots$：把$n$放入集合$S$，并维护由$S$的子集和组成的集合$\Sigma$
2. 按递减顺序逐个尝试小于最后一个元素的$x$；若$x + \Sigma$与$\Sigma$有交集，就跳过这个$x$，因为此时会有两个子集具有相同的和
3. 若剩余还需添加的$r$个元素（每个至多为$x$）不足以使$S$的和达到$2^k - 1$，就放弃这一分支
4. 返回第一个$n$值，以及第一个含$k$个元素的集合$S$
:::

第3步成立，是因为$2^k$个不同的和都落在0与集合元素之和之间。程序`MinLargest`把$\Sigma$表示为一组二进制位，加上$x$就相当于把它平移$x$位。

```go file=examples/D4/secondmoment/secondmoment.go region=subset-sums
if total+r*x-r*(r-1)/2 < 1<<k-1 {
    return nil
}
moved := shift(sums, x)
if count(and(moved, sums)) > 0 {
    continue
}
```

该测试对$k \le 7$检验`MinLargest`，并检验`DistinctSums`接受$\{3, 5, 6, 7\}$而拒绝$\{1, 2, 3\}$。

::: check chk:smm-subset-sums
1. $\{2, 3, 4\}$的子集和是否互不相同？$\{2, 3, 5\}$呢？
2. 在@thm:smm-subset-sums的证明中，为什么$X$取每个值的概率是$2^{-k}$或0？
3. 计算@eq:smm-subset-bound在$k = 10$时的界，并与$(2^{10} - 1)/10$比较。
:::
