---
title: 三系列定理
---

一个级数即使其各 terms 的方差之和发散，也可能收敛。在@chk:slaw-random-series中，项$X_k$以概率$2^{-k}$取$\pm 2^k$，否则取$0$。于是$\operatorname{Var}(X_k) = 2^k$，但$\sum_k \mathbb{P}(X_k \ne 0) = 1$，因此由博雷尔-坎泰利第一引理，只有有限项不为$0$，从而级数收敛。大的取值很少出现，因此无关紧要。方法是把它们截掉。

::: definition def:slaw-truncation (截断)
设$X$是随机变量，且$c > 0$。$X$在水平$c$处的截断为$Y = X \mathbf{1}\{|X| \le c\}$。它被$c$所界，因此具有所有阶矩，并且在事件$\{|X| \le c\}$上有$Y = X$。
:::

对于级数$\sum_n X_n$和水平$c$，三个数列衡量它可能不收敛的三种方式。@fig:slaw-truncation以一项为例展示了它们：超出水平的部分、截断的均值及其离散程度。

::: figure fig:slaw-truncation {fig=p3-slaw-truncation width=0.8}
一个重尾分布的密度：自由度为1.5的学生 t 分布于水平$c = 2$处截断。$\pm c$之外的两个阴影尾给出$\mathbb{P}(|X| > c)$，即第一个级数。截断$Y$定义在$[-c, c]$上；它的均值（标记点）和方差（一个标准差的线段）给出第二和第三个级数。
:::

## 定理

::: theorem thm:slaw-three-series (柯尔莫哥洛夫三系列定理)
设$X_1, X_2, \ldots$相互独立，设$c > 0$，且设$Y_n = X_n \mathbf{1}\{|X_n| \le c\}$。则$\sum_n X_n$几乎必然收敛当且仅当三个级数
$$ \text{(i)} \ \sum_n \mathbb{P}(|X_n| > c) , \qquad \text{(ii)} \ \sum_n \mathbb{E}[Y_n] , \qquad \text{(iii)} \ \sum_n \operatorname{Var}(Y_n) $$
它们都收敛。如果其中一项发散，则$\sum_n X_n$几乎必然发散。
:::

最后一句来自0-1律：级数以概率$0$或$1$收敛，而定理说该概率不是$1$。由于条件与水平无关，只要对某个水平三组级数都收敛，那么对每个$c > 0$它们都收敛。这个结论就是**三组级数定理**。

::: proof
充分性。假设三个级数都收敛。由（iii）及将@thm:slaw-variance-series应用于$Y_n - \mathbb{E}[Y_n]$，级数$\sum_n (Y_n - \mathbb{E}[Y_n])$几乎必然收敛。由（ii），级数$\sum_n Y_n$几乎必然收敛。由（i）及Borel–Cantelli第一引理（@thm:borel-cantelli-first），几乎必然地，$|X_n| > c$只对有限多个$n$成立。因此，对所有足够大的$n$，都成立$X_n = Y_n$，且$\sum_n X_n$几乎必然收敛。

必要性。假设$\sum_n X_n$几乎必然收敛。则$X_n \to 0$几乎必然成立，因此事件$\{|X_n| > c \text{ for infinitely many } n\}$的概率为$0$。事件$\{|X_n| > c\}$相互独立，所以由Borel–Cantelli第二引理（@thm:borel-cantelli-second），级数（i）收敛。与充分性部分一样，对所有足够大的$n$，都成立$X_n = Y_n$，因此$\sum_n Y_n$几乎必然收敛。

对于（iii），我们用一个副本使均值变为$0$。在乘积空间$(\Omega \times \Omega, \mathbb{P} \otimes \mathbb{P})$（N6，@def:fub-product-measure）上，令$Y_n(\omega, \omega') = Y_n(\omega)$，令$Y'_n(\omega, \omega') = Y_n(\omega')$，并令$Z_n = Y_n - Y'_n$。这些$Z_n$相互独立：对有限多个$k$和$A_k, B_k \in \sigma(X_k)$，$\bigcap_k (A_k \times B_k)$关于测度$\mathbb{P} \otimes \mathbb{P}$的测度为$\prod_k \mathbb{P}(A_k) \, \mathbb{P}(B_k)$，且这些矩形构成π-系，生成$\sigma(X_k) \otimes \sigma(X_k)$（@thm:indep-pi-system）。它们均值为$0$，并满足界$|Z_n| \le 2c$和$\operatorname{Var}(Z_n) = 2 \operatorname{Var}(Y_n)$。$\sum_n Y_n$和$\sum_n Y'_n$都几乎必然收敛，所以$\sum_n Z_n$几乎必然收敛，且其部分和$T_n$有界。选取$\lambda$使$\mathbb{P}(\sup_n |T_n| \le \lambda) \ge \frac12$。由@lem:slaw-lower-maximal，对每个满足$\sum_{k \le n} \operatorname{Var}(Y_k) > 0$的$n$，
$$ \frac12 \le \mathbb{P}\Big( \max_{k \le n} |T_k| \le \lambda \Big) \le \frac{(\lambda + 2c)^2}{2 \sum_{k \le n} \operatorname{Var}(Y_k)} . $$
所以$\sum_k \operatorname{Var}(Y_k) \le (\lambda + 2c)^2$，且（iii）收敛。

对于（ii），由（iii）和@thm:slaw-variance-series，级数$\sum_n (Y_n - \mathbb{E}[Y_n])$几乎必然收敛。级数$\sum_n Y_n$也几乎必然收敛。所以存在一个结果，在这两个级数都收敛，而在该结果下，它们的差$\sum_n \mathbb{E}[Y_n]$作为数值级数也收敛。
:::

副本$Y'_n$是一种对称化：$Z_n = Y_n - Y'_n$是对称的，且无论$Y_n$的均值如何，它都有均值$0$。许多关于随机级数的证明都使用这个技巧。

## 例子

::: example ex:slaw-random-exponents (随机指数)
设$U_n$在$[0, 1]$上服从均匀分布，且$\varepsilon_n$为公平符号，三者相互独立，设$X_n = \varepsilon_n n^{-1/2 - U_n}$。每一项的大小介于$n^{-3/2}$与$n^{-1/2}$之间，两个级数的项属于@ex:slaw-power-signs，其中一个收敛，另一个发散。

取$c = 1$。则$|X_n| \le 1$，所以（i）为$0$。$X_n$的分布是对称的，所以$\mathbb{E}[Y_n] = 0$，且（ii）为$0$。对于（iii），
$$ \operatorname{Var}(Y_n) = \mathbb{E}[n^{-1 - 2U_n}] = \int_0^1 n^{-1-2u} \, du = \frac{1 - n^{-2}}{2 n \log n} \quad (n \ge 2) , $$
并且 $\sum_n 1/(n \log n) = \infty$。因此该级数几乎必然发散。

程序对这些方差求和：$2.2447$加到$N = 10^3$，$2.5912$加到$N = 10^6$。和按$\frac12 \log \log N$增长，从$10^3$到$10^6$时上升了$0.35$。到$10^6$项为止的一条路径看起来像收敛级数，只有定理才能表明它发散。
:::

::: example ex:slaw-rare-terms (稀少的大项)
对于@chk:slaw-random-series这一级数，取$c = 1$。则（i）为$\sum_k 2^{-k} = 1$，且对每个$k$有$Y_k = 0$，因此（ii）和（iii）为$0$。该定理证实了级数几乎必然收敛，尽管方差之和为无穷大。
:::

::: example ex:slaw-positive-terms (非负项级数)
设$X_n \ge 0$相互独立。取$c = 1$。$Y_n$的方差至多为$\mathbb{E}[Y_n^2] \le \mathbb{E}[Y_n]$，因为$0 \le Y_n \le 1$。所以（ii）收敛时（iii）也收敛。由于$\min(X_n, 1) = \mathbf{1}\{X_n > 1\} + X_n \mathbf{1}\{X_n \le 1\}$，级数（i）与（ii）相加得
$$ \sum_n \Big( \mathbb{P}(X_n > 1) + \mathbb{E}[X_n \mathbf{1}\{X_n \le 1\}] \Big) = \sum_n \mathbb{E}[\min(X_n, 1)] . $$
简而言之，$\sum_n X_n < \infty$几乎必然当且仅当$\sum_n \mathbb{E}[\min(X_n, 1)] < \infty$。
:::

::: algorithm alg:slaw-three-series (离散分布的三个级数)
对于由每个$n$处的取值及其概率给出的分布，程序把@thm:slaw-three-series的三个级数在水平$c$处相加到$N$。每一项都是精确的，所以唯一的误差是$N$之后的部分。测试在$\pm 1/n$这些项上进行，其中前两个级数为$0$，第三个级数为$\sum_n n^{-2} = \pi^2/6$。

```go file=examples/P3/series/series.go region=three
for n := 1; n <= N; n++ {
    vals, probs := law(n)
    e1, e2 := 0.0, 0.0
    for i, x := range vals {
        if math.Abs(x) > c {
            p += probs[i] // the first series: a value beyond the level
            continue
        }
        e1 += probs[i] * x // the truncated mean and second moment
        e2 += probs[i] * x * x
    }
    m += e1
    v += e2 - e1*e1
}
return p, m, v
```
:::

::: check chk:slaw-three-series
1. 设$X_n$相互独立且均值为$1/n^2$的指数分布。$\sum_n X_n$几乎必然收敛吗？用$c = 1$的三级数法，并给出一个直接的论证。
2. 假设三个级数在$c = 1$时收敛。直接证明级数（i）在$c = 2$时收敛。
3. $X_n = \varepsilon_n$以概率$1/n^2$，否则为$X_n = 0$。分别用定理和Borel–Cantelli引理判断$\sum_n X_n$的收敛性。
:::
