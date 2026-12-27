---
title: 分布的形状
---

@fig:bdi-opening的条形图从$k = 0$上升到$k = 7$，然后下降。对于公平硬币，条形图是对称的。本节我们找出条形图在哪里上升和下降，并找出最可能的成功次数。@fig:bdi-shapes展示了三个例子。

::: figure fig:bdi-shapes {fig=s21-bdi-shapes width=0.95}
$\operatorname{Bin}(10, p)$在$p = 0.2$、$p = 0.5$和$p = 0.8$时的分布。对于$p = 0.5$，图表关于5对称。$p = 0.2$和$p = 0.8$的图表互为镜像。
:::

## 从一根条形到下一根条形

::: proposition prop:bdi-ratio (两个相邻条形的比值)
设$X$服从分布$\operatorname{Bin}(n, p)$，其中$0 < p < 1$。对于$0 \le k \le n - 1$，
$$ \frac{P(X = k + 1)}{P(X = k)} = \frac{n - k}{k + 1} \cdot \frac{p}{q}. $$
:::

::: proof
由@prop:bnt-rise，$\binom{n}{k+1} = \binom{n}{k} \frac{n - k}{k + 1}$。所以
$$ \frac{P(X = k + 1)}{P(X = k)} = \frac{\binom{n}{k+1} p^{k+1} q^{n-k-1}}{\binom{n}{k} p^k q^{n-k}} = \frac{n - k}{k + 1} \cdot \frac{p}{q}. $$
:::

当比值大于1时，$k + 1$处的条形比$k$处的条形高，即当$(n - k)p > (k + 1)q$时。展开并利用$p + q = 1$：这等价于$np - kp > kq + q$，也就是$k + 1 < (n + 1)p$。因此，当$k + 1 < (n + 1)p$时条形上升，当$k + 1 > (n + 1)p$时条形下降。

::: proposition prop:bdi-mode (最可能的成功次数)
设$X$服从分布$\operatorname{Bin}(n, p)$，具有$0 < p < 1$，且设$m = (n + 1)p$。

（a）如果$m$不是整数，那么$X$最可能的取值是整数$\lfloor m \rfloor$，即不超过$m$的最大整数。

（b）如果$m$是整数，则$m - 1$和$m$的可能性相等，且它们都是$X$最可能的取值。
:::

::: proof
根据上面的论证，当$k + 1 < m$时$P(X = k + 1) > P(X = k)$，当$k + 1 > m$时$P(X = k + 1) < P(X = k)$。在（a）中，条形图上升到$\lfloor m \rfloor$处的条形，之后下降。在（b）中，$k + 1 = m$时比值恰好为1，因此$m - 1$和$m$处的条形相等，其余条形都更低。
:::

::: example ex:bdi-mode (罚球)
对于$n = 10$和$p = 0.7$，$m = 11 \cdot 0.7 = 7.7$。因此最可能的投篮命中次数是7，如@fig:bdi-opening所示。对于$p = 0.75$，有$m = 8.25$，最可能的次数是8。
:::

::: example ex:bdi-two-modes (两个最可能的值)
掷一枚骰子11次。这里$m = 12 \cdot \frac{1}{6} = 2$是一个整数。因此出现1个6和出现2个6的可能性相等：
$$ P(X = 1) = 11 \cdot \frac{5^{10}}{6^{11}}, \qquad P(X = 2) = 55 \cdot \frac{5^9}{6^{11}} = 11 \cdot \frac{5^{10}}{6^{11}}. $$
每者都约为0.296。六点数的均值为$\frac{11}{6} \approx 1.83$，位于两者之间。
:::

## 对称

如果$X$是成功次数，那么$n - X$就是失败次数。失败的概率为$q$，因此$n - X$服从$\operatorname{Bin}(n, q)$分布。于是$\operatorname{Bin}(n, q)$的条形图是$\operatorname{Bin}(n, p)$的条形图在镜中的镜像，就像@fig:bdi-shapes中的$p = 0.2$和$p = 0.8$那样。对于$p = q = \frac{1}{2}$，条形图是自身在镜中的镜像，因为$\binom{n}{k} = \binom{n}{n-k}$可由@thm:cmb-symmetry说明。对于$p < \frac{1}{2}$，高柱位于左侧，短柱组成的长尾位于右侧。

::: pitfall pit:bdi-likely (最可能的值未必很可能)
最可能的成功次数，其概率也可能很小。抛一枚公平硬币100次，出现50次正面是最可能的结果，但$P(X = 50) = \binom{100}{50} \frac{1}{2^{100}} \approx 0.080$。因此，在13组这样的实验中，有12组的正面次数不是50。最可能值附近的几个数合起来，出现的可能性就大。例如，$P(45 \le X \le 55) \approx 0.73$。
:::

::: check chk:bdi-shape
1. 求$\operatorname{Bin}(15, 0.3)$和$\operatorname{Bin}(19, 0.25)$最可能的成功次数。
2. 对于$\operatorname{Bin}(10, 0.7)$，用@prop:bdi-ratio计算$\frac{P(X = 8)}{P(X = 7)}$。哪根条形更高？
3. 利用对称性，由@ex:bdi-free-throws求出$\operatorname{Bin}(10, 0.3)$的$P(X = 7)$。
4. 对于哪一个$p$，$X = 0$最可能是$\operatorname{Bin}(4, p)$的值？
:::
