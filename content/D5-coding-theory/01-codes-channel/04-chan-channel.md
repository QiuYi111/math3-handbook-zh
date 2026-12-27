---
title: 二元对称信道
---

到目前为止，对手最多翻转$t$位。真实噪声是随机的：每一位独立地以一个小概率翻转，我们要问一个码以多大概率失败。

::: definition def:chan-bsc (二元对称信道与删除信道)
设$0 \le p \le 1$。**二元对称信道**的交叉概率为$p$，它输入词$x \in \{0, 1\}^n$，输出$y = x + z$。噪声$z \in \mathbb{F}_2^n$取自$n$个空间$\{0, 1\}$的乘积（@def:dp-product-space），其中1的权为$p$，0的权为$1 - p$。**二元擦除信道**的擦除概率为$p$，它独立地以概率$p$把$x$的每一位替换为$?$。
:::

::: lean def:chan-bsc
:::

所以噪声位于有限概率空间上，满足$z_i = 1$的位置是一个错误。对于固定的词$x$，信道以如下概率输出$y$
$$ \mathbb{P}(y \mid x) = p^{d(x, y)} (1 - p)^{n - d(x, y)} , $$ {#eq:chan-bsc-law}
因为$y = x + z$当且仅当$z = x + y$，即权为$d(x, y)$的向量。@fig:chan-channels在一比特上画出了这两个信道。

::: figure fig:chan-channels {fig=d5-chan-channels width=1}
一比特上的两个信道。左图：二元对称信道以概率$p$翻转比特。右图：二元擦除信道以概率$p$把它替换为$?$。
:::

::: algorithm alg:chan-bsc (二元对称信道)
1. 对于$i = 1, 2, \dots, n$
2. | 抽取$u$，在$[0, 1)$上均匀分布
3. | 若$u < p$，令$y_i \leftarrow 1 - x_i$，否则$y_i \leftarrow x_i$
4. 返回 $y$
:::

```go file=examples/D5/channel/channel.go region=bsc
y := make([]int, len(x))
for i, b := range x {
    y[i] = b
    if rng.Float64() < p {
        y[i] = 1 - b
    }
}
return y
```

## 最可能的码字

最大似然解码选取使$\mathbb{P}(y \mid c)$最大的码字$c$。当所有消息等可能时，这就是已知$y$时最可能的码字。

::: proposition prop:chan-ml-nearest (最大似然等于最近码字)
在$0 < p < 1/2$的二元对称信道上，码字使$\mathbb{P}(y \mid c)$最大，当且仅当它使$d(y, c)$最小。所以最大似然解码就是最近码字解码。
:::

::: proof
由@eq:chan-bsc-law，$\mathbb{P}(y \mid c) = (1 - p)^n \lambda^{d(y, c)}$，其中$\lambda = p/(1 - p)$。由于$0 < p < 1/2$，有$0 < \lambda < 1$，所以概率随$d(y, c)$增大而严格递减。
:::

::: lean prop:chan-ml-nearest
:::

当$p = 0$时，信道返回所发送的码字，它是距$y$为0的唯一码字。当$p > 1/2$时，接收端应先把每一位翻转；当$p = 1/2$时，输出不提供任何信息。所以假设$p < 1/2$。

## 码的失败频率

错误个数$\operatorname{wt}(z)$服从二项分布（@prop:dp-binomial），其中$\mathbb{P}(\operatorname{wt}(z) = i) = \binom{n}{i} p^i (1 - p)^{n - i}$，均值为$pn$，方差为$p(1 - p) n$。能纠正$t$个错误的码只在超过$t$个错误发生时失败。

::: example ex:chan-fail-small (重复码与汉明码)
长度为3的重复码恰好在2位或3位翻转时失败，概率为$3p^2(1 - p) + p^3$，当$p = 0.1$时为$0.028$。汉明码恰好在2位或更多位翻转时失败。此时解码器返回距$y$不超过1的码字；由于这些球覆盖所有词（@ex:chan-no-six），这样的码字存在，且它不是$c$。所以汉明码失败的率为$1 - (1 - p)^7 - 7p(1 - p)^6$，当$p = 0.01$时为$0.00203$。不用码时，4位中有差错的概率为$1 - 0.99^4 = 0.0394$。
:::

函数`Simulate`把$10^5$个4位随机数据字通过$p = 0.05$（种子1）的信道。重复方案（12位）失败2799次，预测值为$10^5 (1 - (1 - 3p^2 + 2p^3)^4) = 2868.6 \pm 52.8$。汉明方案（7位）失败4399次，预测值为$4438.1 \pm 65.1$。

重复码越长，失败越少（@fig:chan-repetition）。

::: proposition prop:chan-repetition (重复使失败趋近于 0) {lean="none: the bound for the binomial tail and its limit are not in the module; the proof is long"}
设$0 < p < 1/2$和$n = 2m + 1$。长度为$n$的重复码采用多数投票时，失败的概率为
$$ P_n = \sum_{i=m+1}^{n} \binom{n}{i} p^i (1 - p)^{n - i} \le p \, \bigl(4p(1 - p)\bigr)^m , $$
并且当$m \to \infty$时$P_n \to 0$。
:::

::: proof
投票错误当且仅当至少有$m + 1$份被翻转。当$i \ge m + 1$时，$p^i (1 - p)^{n - i} = p^{m+1} (1 - p)^m \lambda^{i - m - 1} \le p^{m+1} (1 - p)^m$，其中$\lambda = p/(1 - p) < 1$。对$i \ge m + 1$求和，$\binom{n}{i}$之和等于$2^n$的一半，因为$\binom{n}{i} = \binom{n}{n - i}$。所以
$$ P_n \le 2^{2m} p^{m+1} (1 - p)^m = p \, \bigl(4p(1 - p)\bigr)^m . $$
现在 $4p(1 - p) = 1 - (1 - 2p)^2 < 1$，所以该上界趋于 0。
:::

::: figure fig:chan-repetition {fig=d5-chan-repetition width=1}
长度为$n = 1, 3, 5, 7$的重复码的失败概率$P_n$随$p$的变化，纵轴为对数刻度。当$p = 0.1$时，各值分别为$0.1$、$0.028$、$0.0086$和$0.0027$。
:::

代价是速率$1/n$，它趋于0。后面两节说明，固定速率$R > 0$的码也能使失败趋于0。

::: check chk:chan-channel
1. 在$p = 0.2$的二元对称信道上，计算当$x = 00000$和$y = 01001$时的$\mathbb{P}(y \mid x)$。
2. 长度为5的重复码收到$10110$。当$p = 0.1$时最大似然解码返回哪一位？当$p = 0.9$时又返回哪一位？
3. 为什么汉明码在恰好有两位翻转时每次都会失败？
:::
