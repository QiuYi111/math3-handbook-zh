---
title: 标准极限
---

有几个极限在后面的各章中反复出现。下面每个证明都用趋于0的简单数列来估计误差。所用的工具是F1第7章的伯努利不等式$(1 + h)^n \ge 1 + nh$（其中$h \ge -1$）和二项式定理。

## $n$的幂

我们知道$1/n \to 0$和$1/\sqrt{n} \to 0$（@ex:seq-limit-proofs）。同样的论证对每个整数$k \ge 1$给出$1/\sqrt[k]{n} \to 0$：给定$\varepsilon$，取$N > 1/\varepsilon^k$。由于$0 < 1/n^k \le 1/n$，也有$1/n^k \to 0$。

## 等比数列

::: proposition prop:geometric-sequence-limit (等比数列)
设 $r \in \mathbb{R}$。

1. 如果 $\lvert r \rvert < 1$，那么 $r^n \to 0$。
2. 如果 $r = 1$，那么 $r^n \to 1$。
3. 若$r = -1$或$\lvert r \rvert > 1$，则$(r^n)$发散。
:::

::: proof
1. 若$r = 0$，则无需证明。否则$1/\lvert r \rvert > 1$，所以$1/\lvert r \rvert = 1 + h$，其中$h > 0$。由伯努利不等式得$(1 + h)^n \ge 1 + nh > nh$，于是
$$ \lvert r^n - 0 \rvert = \frac{1}{(1 + h)^n} < \frac{1}{nh} . $$
右边由@thm:limit-algebra趋近于0，夹逼定理得$\lvert r^n \rvert \to 0$，所以$r^n \to 0$。

2. 这个数列是常数数列。

3. 当$r = -1$时，这就是@ex:seq-alternating-diverges。若$\lvert r \rvert > 1$，则写$\lvert r \rvert = 1 + h$，其中$h > 0$。于是$\lvert r^n \rvert \ge 1 + nh$。只要$n > M/h$，它就大于任意给定的$M$。所以$(r^n)$无界，由@prop:convergent-bounded可知它发散。
:::

::: lean prop:geometric-sequence-limit
:::

证明中的界$1/(nh)$远不够精确。当$r = 0.5$时，有$h = 1$；在$n = 10$处，该界为$0.1$，而$0.5^{10} \approx 0.00098$。界弱一些也没关系，只要它趋于0。@fig:seq-geometric-sequences展示了三种不同的情形。

::: figure fig:seq-geometric-sequences {fig=n1-geometric-sequences width=1}
当$n = 0$到30时，等比数列$r^n$的图像。(a) 当$r = 0.5$时，各项每步减半，趋于0。(b) 当$r = -0.8$时，符号每步改变，各项从两侧趋于0，但更慢。(c) 当$r = 1.1$时，各项无限增大；$1.1^{30} \approx 17.4$。
:::

## 方根

::: proposition prop:seq-root-of-constant (常数的方根)
如果 $c > 0$，那么 $\sqrt[n]{c} \to 1$。
:::

::: proof
若$c = 1$，则该数列是常数数列。设$c > 1$。则$\sqrt[n]{c} > 1$，所以$\sqrt[n]{c} = 1 + h_n$，其中$h_n > 0$。由伯努利不等式得
$$ c = (1 + h_n)^n \ge 1 + n h_n , \qquad \text{so} \qquad 0 < h_n \le \frac{c - 1}{n} . $$
由夹逼定理$h_n \to 0$，故得$\sqrt[n]{c} = 1 + h_n \to 1$。若$0 < c < 1$，则由@thm:limit-algebra的第4部分得$1/c > 1$和$\sqrt[n]{c} = 1/\sqrt[n]{1/c} \to 1/1 = 1$。
:::

当$c = 1000$时，该界给出$\sqrt[n]{1000} \le 1 + 999/n$，但这个界很弱；事实上$\sqrt[10]{1000} \approx 1.995$和$\sqrt[100]{1000} \approx 1.072$。

::: proposition prop:seq-nth-root-n ($n$的$n$次方根)
$\sqrt[n]{n} \to 1$.
:::

::: proof
当$n \ge 2$时，有$\sqrt[n]{n} > 1$，所以$\sqrt[n]{n} = 1 + h_n$，其中$h_n > 0$。伯努利不等式只能给出$h_n \le (n - 1)/n$，它不趋于0。我们再用二项式定理展开式中的一项。展开式的各项都是正的，所以
$$ n = (1 + h_n)^n \ge 1 + n h_n + \binom{n}{2} h_n^2 > \frac{n (n - 1)}{2} h_n^2 . $$
两边除以$n(n - 1)/2$，得$h_n^2 < 2/(n - 1)$，所以$0 < h_n < \sqrt{2/(n - 1)}$。由于$1/\sqrt{n}$也趋于0，右边趋于0，所以由夹逼定理得$h_n \to 0$。
:::

@fig:seq-nth-root-n中的数列下降得很慢：$\sqrt[50]{50} \approx 1.081$和$\sqrt[1000]{1000} \approx 1.0069$。@exr:seq-nth-root-amgm用算术—几何平均不等式给出了另一种证明。

::: figure fig:seq-nth-root-n {fig=n1-nth-root-n width=1}
数列$\sqrt[n]{n}$在$n = 1$到50之间的图像。它从1上升，在$n = 3$处达到最大值$\sqrt[3]{3} \approx 1.442$，然后下降，趋于1。虚线曲线是证明中的界$1 + \sqrt{2/(n - 1)}$。
:::

## 幂与指数函数的比较

$n$的幂会增大；当$r > 1$时，$r^n$也会增大，但指数增长得更快。

::: proposition prop:seq-power-over-exp (幂与指数函数的比较)
设$k$为一个自然数且$r > 1$，则$n^k / r^n \to 0$。
:::

::: proof
写$r = 1 + h$，其中$h > 0$。当$n > k + 1$时，由二项式定理，只保留一项，得
$$ r^n = (1 + h)^n \ge \binom{n}{k + 1} h^{k+1} = \frac{n (n - 1) \cdots (n - k)}{(k + 1)!} h^{k+1} . $$
对$n \ge 2k$，$k + 1$个因子$n - j$（其中$j \le k$）每一个都至少为$n/2$，所以$r^n \ge (n/2)^{k+1} h^{k+1} / (k + 1)!$。于是
$$ 0 < \frac{n^k}{r^n} \le \frac{2^{k+1} (k + 1)!}{h^{k+1}} \cdot \frac{1}{n} , $$
常数乘以$1/n$。由夹逼定理得$n^k / r^n \to 0$。
:::

前几项可能造成误导。对$n^2 / 2^n$，各项为$0.5, 1, 1.125, 1, 0.78, \dots$；当$n = 10$时，该项约为$0.098$，当$n = 20$时约为$0.00038$。对$n^{10}/1.1^n$，各项在很长一段时间内一直增大：最大值在$n = 105$附近，约为$7.3 \times 10^{15}$，之后指数部分才占优势。

::: check chk:seq-standard-limits
1. 求 $\lim (2^n + 3^n)/(4^n)$ 和 $\lim (5^n + n)/(5^n - n)$。
2. 使用伯努利不等式求出对所有$n \ge N$成立的$N$与$0.9^n < 0.01$。
3. 当$n = 10$时，$n^3$和$1.5^n$哪个更大？当$n = 30$时呢？
:::
