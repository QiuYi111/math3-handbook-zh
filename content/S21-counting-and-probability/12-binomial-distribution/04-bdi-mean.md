---
title: 均值与方差
---

提出问题的玩家平均每10次投篮命中7个，这与$10 \cdot 0.7 = 7$相符。要从期望值的定义出发证明这一规则，我们需要求和$\sum_k k \binom{n}{k} p^k q^{n-k}$。第11章提供了一种更简便的方法。我们将成功次数表示为若干指示变量的和。

## 把成功次数表示成和

设$X$为$n$次伯努利试验中的成功次数。对于$j = 1, \dots, n$，设$I_j$为事件“第$j$次试验是成功”的指示变量。在每个结果中，$I_1 + I_2 + \dots + I_n$对每次成功加1，对每次失败加0。所以
$$ X = I_1 + I_2 + \dots + I_n. $$
每个$I_j$取1的概率是$p$，取0的概率是$q$。因此$E(I_j) = p$，且$\operatorname{Var}(I_j) = p(1 - p)$，如@sec:rvr-spread所示。

::: theorem thm:bdi-mean (二项分布的均值和方差)
如果$X$服从分布$\operatorname{Bin}(n, p)$，则
$$ E(X) = np, \qquad \operatorname{Var}(X) = np(1 - p), \qquad \sigma = \sqrt{np(1 - p)}. $$
:::

::: proof
由期望的线性性质 @thm:rvr-linearity，
$$ E(X) = E(I_1) + \dots + E(I_n) = p + \dots + p = np. $$
各次试验相互独立，所以每两个指示变量都是独立的随机变量。再由@thm:rvr-independent后面的规则可得
$$ \operatorname{Var}(X) = \operatorname{Var}(I_1) + \dots + \operatorname{Var}(I_n) = np(1 - p). $$
标准差是方差的平方根。
:::

期望的证明不需要独立性，但方差的证明需要。公式仅依赖于$n$和$p$，因此对具有分布$\operatorname{Bin}(n, p)$的每一个随机变量都成立。

::: example ex:bdi-check-four (用表格验证)
对于$\operatorname{Bin}(4, \frac{1}{6})$，@ex:bdi-four的表格给出
$$ E(X) = \frac{0 \cdot 625 + 1 \cdot 500 + 2 \cdot 150 + 3 \cdot 20 + 4 \cdot 1}{1296} = \frac{864}{1296} = \frac{2}{3}, $$
并且$np = 4 \cdot \frac{1}{6} = \frac{2}{3}$。又$E(X^2) = \frac{500 + 4 \cdot 150 + 9 \cdot 20 + 16}{1296} = 1$，所以由@thm:rvr-shortcut得$\operatorname{Var}(X) = 1 - \frac{4}{9} = \frac{5}{9}$。这与$np(1 - p) = 4 \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{5}{9}$一致。
:::

::: example ex:bdi-free-mean (罚球)
对于$n = 10$和$p = 0.7$：$E(X) = 7$，$\operatorname{Var}(X) = 10 \cdot 0.7 \cdot 0.3 = 2.1$，$\sigma \approx 1.45$。在大约70%的比赛中，她投中6、7或8个球，落在均值的一个标准差范围内。
:::

::: example ex:bdi-hundred (一百次抛掷)
抛一枚公平硬币100次。出现正面的次数，均值为50，标准差为$\sqrt{100 \cdot \frac{1}{2} \cdot \frac{1}{2}} = 5$。用计算机对公式求和，得到$P(40 \le X \le 60) \approx 0.965$。因此，在100组这样的实验中，约有96组正面的次数落在均值±2个标准差范围内。
:::

## 成功比例

$n$次试验中的成功比例是$\frac{X}{n}$。由@prop:rvr-linear和@prop:rvr-var-linear，取$a = \frac{1}{n}$，可得
$$ E\left(\frac{X}{n}\right) = \frac{np}{n} = p, \qquad \operatorname{Var}\left(\frac{X}{n}\right) = \frac{np(1 - p)}{n^2} = \frac{p(1 - p)}{n}. $$
比例的标准差是$\sqrt{\frac{p(1 - p)}{n}}$。它随$n$的增大而变小，但变得很慢：试验次数变为4倍时，标准差只变成一半。对于一枚公平硬币，100次抛掷时为0.05，10000次抛掷时为0.005。

::: figure fig:bdi-grow {fig=s21-bdi-grow width=0.95}
抛$\frac{X}{n}$次公平硬币时，正面比例的分布，分别对应$n$、$n = 10$、$n = 40$和$n = 160$。每个$n$的图表中，条形位于$\frac{k}{n}$，高度为$n\,P(X = k)$，因此三张图表的面积相同。随着$n$增大，图表在$\frac{1}{2}$附近变窄，并呈现钟形。
:::

@fig:bdi-grow展示了$n$取三个不同值时的比例分布。图表在$p$附近变窄。这就是为什么次数很多的试验能够测量$p$。图表也呈现出钟形，即S22中的正态曲线。

::: pitfall pit:bdi-due (尾数不会注定出现)
连续出现6次正面后，许多玩家认为反面现在更可能出现，这样比例就能回到$\frac{1}{2}$。但各次试验是独立的，所以下一次抛掷出现正面的概率仍是$\frac{1}{2}$，和之前一样。比例会以另一种方式接近$\frac{1}{2}$。多出的6个正面仍然存在，但在之后的1000次抛掷中，它们只占整体的很小一部分。
:::

::: check chk:bdi-mean
1. 求$\operatorname{Bin}(50, 0.2)$的期望、方差和标准差。
2. 一个服从二项分布的随机变量，其期望为6，方差为4.2。求$n$和$p$。
3. 抛一枚骰子180次。求出现6点的次数的期望和标准差，以及出现6点的比例的期望和标准差。
4. 当$n$固定时，$p$取什么值时，方差$np(1 - p)$最大？
:::
