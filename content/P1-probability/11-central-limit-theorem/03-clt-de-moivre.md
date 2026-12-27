---
title: 棣莫弗-拉普拉斯定理
---

中心极限定理的第一个情形是二项分布。1733年，阿伯拉罕·棣莫弗发现，当$p = \frac12$时，二项概率的概率值趋于正态曲线，并把这一结果印在了自己著作的第二版中@demoivre1738。拉普拉斯在1812年将其推广到一般的$p$@laplace1812。该证明不需要新的工具：只需斯特林公式（@thm:stirling）和对数函数的泰勒展开。它还比一般定理给出更多信息，因为它描述了每一个单个概率$\mathbb{P}(S_n = k)$。

固定$0 < p < 1$，令$q = 1 - p$。设$S_n$服从参数为$n$和$p$的二项分布（@def:binomial），其均值为$np$，方差为$npq$。记$\varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$为标准正态密度，并
$$ x_k = \frac{k - np}{\sqrt{npq}} $$
其中$k$是标准化后的值。相邻的值$x_k$和$x_{k+1}$之间的距离为$h = \frac{1}{\sqrt{npq}}$。

::: theorem thm:de-moivre-laplace (棣莫弗与拉普拉斯)
设$S_n$服从参数为$n$和$p \in (0, 1)$的二项分布，设$q = 1 - p$，并令$Z_n = \frac{S_n - np}{\sqrt{npq}}$。

1. 局部形式。对于每一个$A > 0$，
$$ \max_{k \,:\, |x_k| \le A} \Big| \frac{\sqrt{npq} \; \mathbb{P}(S_n = k)}{\varphi(x_k)} - 1 \Big| \to 0 \quad \text{as } n \to \infty . $$ {#eq:clt-local}
2. 积分形式。对所有 $a < b$，$\mathbb{P}(a \le Z_n \le b) \to \Phi(b) - \Phi(a)$成立。对每个实数 $x$，$\mathbb{P}(Z_n \le x) \to \Phi(x)$成立。
:::

::: lean thm:de-moivre-laplace
:::

局部形式表明：$\mathbb{P}(S_n = k) \approx \frac{1}{\sqrt{npq}} \varphi(x_k)$。也就是说，位于$k$处的条带，其高度几乎等于均值为$np$、方差为$npq$的正态密度。两者之比趋于 1，且对距离均值不超过$A$个标准差的$k$一致成立。

::: proof
局部形式。在本证明中，$o(1)$是当$n \to \infty$时趋于 0 的量，并且对满足$|x_k| \le A$的$k$一致成立。令$x = x_k$，于是$k = np + x\sqrt{npq}$且$n - k = nq - x\sqrt{npq}$。因为$|x| \le A$，$\frac kn \to p$和$\frac{n - k}{n} \to q$都一致趋于无穷。特别地，$k$和$n - k$趋于无穷。

斯特林公式给出，当$m \to \infty$时$m! = \sqrt{2\pi m} \, (m/e)^m (1 + o(1))$。把它用于$\mathbb{P}(S_n = k) = \frac{n!}{k! \, (n-k)!} p^k q^{n-k}$中的$n!$、$k!$和$(n - k)!$。$e$的幂次相互抵消，因为$k + (n - k) = n$，并且
$$ \mathbb{P}(S_n = k) = \sqrt{\frac{n}{2\pi k (n - k)}} \; \Big(\frac{np}{k}\Big)^k \Big(\frac{nq}{n - k}\Big)^{n-k} (1 + o(1)) . $$
平方根是$\frac{1}{\sqrt{2\pi npq}} (1 + o(1))$，因为$\frac{k(n - k)}{n^2} \to pq$一致成立。

对于这两个幂，写出$k = np(1 + u)$和$n - k = nq(1 + v)$，其中
$$ u = x \sqrt{\frac{q}{np}} , \qquad v = -x \sqrt{\frac{p}{nq}} . $$
$|u|$和$|v|$都至多为$\frac{c}{\sqrt n}$，其中常数$c$依赖于$A$、$p$和$q$。这些幂的对数是
$$ L = -np(1 + u) \ln(1 + u) - nq(1 + v) \ln(1 + v) . $$
函数$g(u) = (1 + u)\ln(1 + u)$在$[-\frac12, \frac12]$上满足$g(0) = 0$、$g'(0) = 1$、$g''(0) = 1$，且三阶导数有界。由带拉格朗日余项的泰勒定理（@thm:taylor-lagrange），当$|u| \le \frac12$时$g(u) = u + \frac{u^2}{2} + r(u)$，其中$|r(u)| \le C|u|^3$。现在合并各项：

1. 线性项相互抵消：$np \, u + nq \, v = x\sqrt{npq} - x\sqrt{npq} = 0$。
2. 二次项给出$\frac12 (np \, u^2 + nq \, v^2) = \frac12 (x^2 q + x^2 p) = \frac{x^2}{2}$。
3. 余项至多为$C(np|u|^3 + nq|v|^3) \le \frac{2Cc^3}{\sqrt n}$。

所以$L = -\frac{x^2}{2} + o(1)$，且$e^L = e^{-x^2/2}(1 + o(1))$。再结合平方根，得$\mathbb{P}(S_n = k) = \frac{1}{\sqrt{npq}} \varphi(x_k) (1 + o(1))$，即@eq:clt-local。

积分形式。事件$a \le Z_n \le b$就是存在满足$a \le x_k \le b$的$k$，使得$S_n = k$。取$A = \max(|a|, |b|)$。由局部形式，
$$ \mathbb{P}(a \le Z_n \le b) = \sum_{a \le x_k \le b} h \, \varphi(x_k) \, (1 + o(1)) . $$
$x_k$点在$[a, b]$中构成步长为$h \to 0$的网格。因此$\sum h\varphi(x_k)$是$\int_a^b \varphi$的黎曼和，且趋近于$\Phi(b) - \Phi(a)$。因子$1 + o(1)$使该和的变化最多为$o(1)$倍的有界量。

对于$\mathbb{P}(Z_n \le x)$，令$A > |x|$。由切比雪夫不等式（@thm:chebyshev-inequality）得$\mathbb{P}(Z_n < -A) \le \frac{1}{A^2}$，同理可得$\Phi(-A) \le \frac{1}{A^2}$。因此
$$ |\mathbb{P}(Z_n \le x) - \Phi(x)| \le |\mathbb{P}(-A \le Z_n \le x) - (\Phi(x) - \Phi(-A))| + \frac{2}{A^2} . $$
第一项趋于 0，因此左边的上极限至多为 $\frac{2}{A^2}$。由于 $A$是任意的，左边趋于 0。
:::

该证明也说明了误差的大小。第3步中的余项量级为$\frac{|x|^3}{\sqrt n}$。其符号与$x^3(q - p)$的符号一致，当$p = \frac12$时，该余项在该量级下为零。因此，对于对称硬币，近似值更优，且在均值附近比在尾部更精确。@fig:clt-de-moivre对比了两种情况在$p = 0.3$下的结果。

::: figure fig:clt-de-moivre {fig=p1-de-moivre width=1}
在图中，二项概率$\mathbb{P}(S = k)$（其中$p = 0.3$）以条形表示，并画出均值为$np$、方差为$np(1 - p)$的正态密度曲线。左图：$n = 10$，条形与曲线的最大差距为$0.0168$，均值处条形与曲线之比为$0.969$。右图：$n = 100$，差距为$0.0018$，比值为$0.997$。$n = 10$的条形向右偏斜；当$n = 100$时偏斜较小。
:::

::: example ex:clt-tosses (一万次抛掷)
掷一枚公平硬币10000次。出现正面的次数$S$的期望值为5000，标准差为$\sqrt{10000 \cdot \frac14} = 50$。积分形式给出
$$ \mathbb{P}(4950 \le S \le 5050) = \mathbb{P}(-1 \le Z \le 1) \approx \Phi(1) - \Phi(-1) \approx 0.6827 . $$
精确值为 $0.6875$。差异来自两端的数值 4950 和 5050：两者各自的概率均为 $\frac{1}{50}\varphi(1) \approx 0.0048$，而积分对每个数值只计入了一半。@sec:clt-uses通过连续性修正解决了这个问题。在 @ex:lln-poll 中，弱大数定律需要成千上万次抛掷才能得到一个粗略的界限。而在这里，只要一个 $\Phi$ 值，就能给出三位正确的数字。
:::

## 高尔顿板

1889年，弗朗西斯·高尔顿描述了一台演示@galton1889定理的机器。小球穿过由钉子组成的三角形。每经过一个钉子，小球以概率$\frac12$向左或向右落下，经过$n$行后落入$n + 1$个槽之一。小球向右走$k$次时落入第$k$个槽，因此它所在的槽服从参数为$n$和$\frac12$的二项分布。各槽中球堆的高度呈现局部形式的曲线。**高尔顿板**就是这样一种机器，或者它的模拟。

::: algorithm alg:galton-board (高尔顿板)
输入：行数$n$和球数$m$。输出：各槽的计数$c_0, \ldots, c_n$。
1. 对$k = 0, \ldots, n$，设定 $c_k = 0$
2. 对$b = 1, \ldots, m$：
3. | 集合 $k = 0$
4. | 对于$r = 1, \ldots, n$：以概率$\frac12$，设定$k = k + 1$
5. | 集合 $c_k = c_k + 1$
6. 返回 $c_0, \ldots, c_n$
:::

::: lean alg:galton-board
:::

`examples/P1/galton`中的 Go 函数`Board`就是该算法。调用`rng.IntN(2)`相当于抛一枚公平硬币。

```go file=examples/P1/galton/galton.go region=board
counts := make([]int, rows+1)
for b := 0; b < balls; b++ {
    k := 0 // the number of steps to the right
    for r := 0; r < rows; r++ {
        if rng.IntN(2) == 1 {
            k++
        }
    }
    counts[k]++
}
return counts
```

每个计数$c_k$服从参数为$m$和$\binom{n}{k}2^{-n}$的二项分布，因此其期望值为$m\binom nk 2^{-n}$。@fig:clt-galton-board展示了一块有12行和1000个球的装置。测试将10000个球从12行落下，并通过卡方统计量$\sum_k \frac{(c_k - e_k)^2}{e_k}$将观测值与期望值进行比较。该值为$14.68$，远低于$32.9$，即正确装置在概率为$0.001$的情况下不会超过的临界值。

::: figure fig:clt-galton-board {fig=p1-galton-board width=1}
(a) 一块有 12 行钉子的高尔顿板。图中画出的路径向右走 5 次，落入第 5 个槽。(b) 1000 个模拟球在各槽中的计数用条形表示，期望计数$1000 \binom{12}{k} 2^{-12}$用点表示，均值为 6、方差为 3 的正态密度乘以 1000 用曲线表示。第 6 个槽有 231 个球，期望为$225.6$；第 5 个槽有 203 个球，期望为$193.4$。
:::

::: pitfall pit:clt-small-p (p 小时需要 n 大)
当$np$或$nq$较小时，即使$n$很大，近似也很差。设$n = 1000$，$p = 0.002$，则均值为 2，标准差为$1.413$。正态曲线在 0 以下区域给出了大量概率，而二项分布在这里的概率为 0。正态近似给出$\mathbb{P}(S \ge 8) \approx 4.95 \cdot 10^{-5}$，但精确值为$0.00108$，大了 22 倍。均值为 2 的泊松分布（@thm:poisson-limit）给出$0.00110$。一个常见的经验规则是：要求$npq \ge 10$后，才可用正态曲线近似二项分布。
:::

::: check chk:clt-de-moivre
1. 用局部形式近似计算一枚公平硬币抛掷100次恰好出现50次正面的概率。
2. 当$p$取什么值时，证明第 3 步中的余项会以$\frac{1}{\sqrt n}$的阶消失？为什么？
3. 一个高尔顿板有20行。大约95%的球会落在哪两个桶之间？
:::
