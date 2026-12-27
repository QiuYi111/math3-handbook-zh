---
title: 试验、生日与优惠券
---

本节把本章的工具用于四个经典实验。独立试验给出二项分布和几何分布。生日问题和优惠券收集问题都是关于有放回随机抽取的问题，它们的答案常常出人意料。

## 二项分布

进行$n$次独立试验，每次成功的概率为$q$，在第3节的乘积空间中进行。设$X$为成功次数。

::: proposition prop:dp-binomial (二项分布)
对于$k = 0, 1, \dots, n$，
$$ \mathbb{P}(X = k) = \binom{n}{k} q^k (1 - q)^{n - k} . $$
$X$的均值是$nq$，方差是$nq(1 - q)$。
:::

::: proof
一个结果是长度为$n$的$\{0, 1\}$上的词，包含$k$个1的词其权重为$q^k (1 - q)^{n - k}$。由@thm:count-subsets可知，这样的词共有$\binom{n}{k}$个。均值和方差来自@ex:dp-variance-trials。
:::

::: lean prop:dp-binomial
:::

由二项式定理可知，这些概率之和等于$(q + (1 - q))^n = 1$。这个分布称为二项分布$\operatorname{Bin}(n, q)$，@fig:binomial-bars画出了$n = 10$时的分布。

::: figure fig:binomial-bars {fig=d1-binomial-bars width=1.0}
$n = 10$时，成功概率分别为$q = 0.2$、$0.5$和$0.8$的二项分布。每根柱的高度是$\mathbb{P}(X = k)$。峰值在期望$nq$附近，用三角形标出。情形$q = 0.8$是情形$q = 0.2$的镜像，因为成功与失败互换。
:::

## 等待成功

现在设$W$为很长一串试验中首次成功出现的试验编号。首次成功出现在第$k$次试验之后，当且仅当前$k$次试验都失败，所以
$$ \mathbb{P}(W > k) = (1 - q)^k \qquad \text{and} \qquad \mathbb{P}(W = k) = (1 - q)^{k - 1} q . $$ {#eq:dp-geometric}
这是几何分布。在$n$次试验的样本空间中，只有当某次试验成功时，$W$才有定义。因此我们考察$W_n = \min(W, n + 1)$，当所有$n$次试验都失败时，它等于$n + 1$。用指示变量之和可以求出它的期望。

::: proposition prop:dp-tail-sum (由尾部求期望)
一个取值于$\{0, 1, \dots, m\}$的随机变量$Y$具有$\mathbb{E}[Y] = \sum_{k=0}^{m-1} \mathbb{P}(Y > k)$。特别是
$$ \mathbb{E}[W_n] = \sum_{k=0}^{n} (1 - q)^k = \frac{1 - (1 - q)^{n+1}}{q} . $$
:::

::: proof
对每个结果，$Y = \sum_{k=0}^{m-1} \chi_{\{Y > k\}}$，因为恰好有$Y$个指示变量为1：即满足$k < Y$的那些。利用期望的线性性取期望。当$W_n$且$m = n + 1$时，事件$\{W_n > k\}$就是“前$k$次试验都失败”，其中$k \le n$；几何级数给出闭式解。
:::

::: lean prop:dp-tail-sum
:::

当$n$增大时，$\mathbb{E}[W_n]$增大到$1/q$。因此从长远看，你平均需要等待$1/q$次试验才成功一次，成功概率为$q$：例如掷骰子，平均掷6次才出现一次6点。包含无限多个结果的空间能容纳所有试验序列，并精确给出$\mathbb{E}[W] = 1/q$。P1构建了这样的空间，下面我们使用值$1/q$。

## 生日问题

一间房里至少要有多少人，才可能其中两人同一天生日？假设$N$种生日等可能，且$N = 365$，每个人的生日相互独立。$n$个生日构成一个长度为$n$、字母表大小为$N$的词，所有词的权重都是$N^{-n}$。

::: proposition prop:birthday (生日问题)
$n$人有$n$个不同生日的概率是
$$ q_n = \frac{N (N - 1) \cdots (N - n + 1)}{N^n} = \prod_{i=0}^{n-1} \Bigl(1 - \frac{i}{N}\Bigr) \le \exp\Bigl(-\frac{n(n - 1)}{2N}\Bigr) . $$ {#eq:dp-birthday}
同一天生日的人数之对的期望值是$\binom{n}{2} / N$。
:::

::: proof
由$n$个不同字母组成的词，是从$n$个人到$N$天的单射，根据@thm:count-injections，共有$N^{\underline{n}}$个这样的词。再除以$N^n$。对于上界，对每个因子使用$1 - x \le e^{-x}$，再乘以$0 + 1 + \dots + (n - 1) = n(n - 1)/2$。对于配对，设$A_{ij}$为第$i$人与第$j$人生日相同的事件。其概率为$1/N$，而@eq:dp-count-mean把$\binom{n}{2}$个这样的项加总起来。
:::

::: lean prop:birthday
:::

当$N = 365$时，同一天生日的概率$1 - q_n$在$n = 23$处超过$1/2$，此时约为$0.507$。23人时有$\binom{23}{2} = 253$对，每对生日相同的概率为$1/365$，因此平均有$0.69$对匹配。@fig:birthday-curve显示了整条曲线，它上升很快：50人时，同一天生日几乎必然。这个界说明了原因：当$n^2$与$N$相当时，生日重复就变得可能，所以大约在$\sqrt{N}$次抽取后，而不是$N$次。

::: figure fig:birthday-curve {fig=d1-birthday-curve width=0.9}
$1 - q_n$是$n$人中至少两人同一天生日的概率，其中$N = 365$。虚线是由@eq:dp-birthday得到的下界$1 - \exp(-n(n-1)/730)$，几乎与它重合。圆点是@alg:simulate-finite次模拟（共$T = 20\,000$轮）的估计值。概率在$n = 23$处超过$1/2$。
:::

模拟持续抽取生日，直到出现重复：

```go file=examples/D1/simulate/simulate.go region=birthday
seen := make([]bool, days)
for i := 0; i < n; i++ {
    d := r.IntN(days) // the birthday of person i
    if seen[d] {
        return true
    }
    seen[d] = true
}
return false
```

## 优惠券收集者问题

每盒谷物食品中有一张优惠券，是$n$种中的一种，每种出现的概率为$1/n$，各盒相互独立。平均要买多少盒才能集齐全部$n$种？设$T$为这个盒数。我们用$H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$表示第$n$个调和数。

::: proposition prop:coupon-collector (优惠券收集者问题)
盒数的期望值是$\mathbb{E}[T] = n H_n$。
:::

::: proof
把买盒过程分成若干阶段。阶段$i$（$i = 0, 1, \dots, n - 1$）从你已有$i$种时开始，到带来一种新优惠券的那盒结束。设$T_i$为阶段$i$的盒数，则$T = T_0 + T_1 + \dots + T_{n-1}$。在阶段$i$，每盒带来新种类的概率为$(n - i)/n$，与之前的盒无关。因此$T_i$是成功概率为此值的等待时间，其平均值为$n/(n - i)$。由线性性，
$$ \mathbb{E}[T] = \sum_{i=0}^{n-1} \frac{n}{n - i} = n \Bigl(\frac{1}{n} + \frac{1}{n - 1} + \dots + \frac{1}{1}\Bigr) = n H_n . $$
:::

::: lean prop:coupon-collector
:::

最后几个阶段最慢：最后一种本身就平均需要$n$盒。第16章表明$H_n$介于$\ln n$和$\ln n + 1$之间，所以$\mathbb{E}[T]$接近$n \ln n$。当$n = 50$种时，$\mathbb{E}[T] = 50 H_{50} \approx 225$。@fig:coupon-collector把公式与模拟结果作了比较。

::: figure fig:coupon-collector {fig=d1-coupon-collector width=0.9}
(a) $n$种优惠券时盒数的期望值$n H_n$（实线），曲线$n \ln n$（虚线），以及2000轮模拟的平均值（圆点）。(b) 当$n = 10$时，十个阶段的均值$10/(10 - i)$，它们加起来是$10 H_{10} \approx 29.3$；最后一个阶段最长。
:::

模拟持续抽样，直到每种类型都出现为止：

```go file=examples/D1/simulate/simulate.go region=coupons
have := make([]bool, n)
kinds, draws := 0, 0
for kinds < n {
    c := r.IntN(n) // the kind of the next coupon
    draws++
    if !have[c] {
        have[c] = true
        kinds++
    }
}
return draws
```

::: check chk:dp-trials
1. 均匀硬币掷6次。求恰好出现3次正面和至少出现1次正面的概率。
2. 至少要有多少人，才能使同一天生日的人数之对的期望值至少为1？
3. 求$\mathbb{E}[T]$，即优惠券收集问题中当$n = 4$时的期望值。
:::
