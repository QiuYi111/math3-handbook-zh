---
title: 均值为零有区别
---

设$f \in L^1(\mathbb{R})$在$[-r, r]$外为$0$。对几乎每个满足$|x| > r$的$x$，由@lem:hht-away可得，而该式对$p = 1$也成立，依据@thm:hht-kolmogorov，
$$ Hf(x) = \frac1\pi \int \frac{f(y)}{x - y} \, dy = \frac{1}{\pi x} \int f \, dy + \frac{1}{\pi x} \int \frac{y f(y)}{x - y} \, dy . $$ {#eq:hhs-tail}
对于$|x| \ge 2r$，第二项至多为$\frac{2r}{\pi x^2} \lVert f \rVert_1$。因此$Hf$在无穷远处可积当且仅当$\int f = 0$。

## 范数有多大？

设$f_N = 1_{[0, 1]} - 1_{[N, N+1]}$，且$N \ge 1$。所有这些函数在$L^1$中的范数都是$2$，积分都是$0$。取$L(t) = t \log |t|$，$L(0) = 0$，有
$$ Hf_N(x) = \frac1\pi \log \Big| \frac{x (x - N - 1)}{(x - 1)(x - N)} \Big| = F'(x) , \qquad F(x) = \frac1\pi \big( L(x) - L(x - 1) - L(x - N) + L(x - N - 1) \big) . $$ {#eq:hhs-antiderivative}
函数$F$在$\pm\infty$处连续，极限为$0$。变换为$0$，其中商为$-1$，即在$x_{1, 2} = \frac12 (N + 1 \mp \sqrt{N^2 + 1})$处。在此区间内为正，区间外为负$[x_1, x_2]$。由对称性得$F(x_1) = - F(x_2)$。所以
$$ \lVert Hf_N \rVert_1 = 4 F(x_2) = \frac4\pi \big( \log N + 1 + \log 2 \big) + o(1) \qquad (N \to \infty) . $$ {#eq:hhs-growth}
最后一步：$x_2 - N - \frac12 \to 0$。所以$L(x_2) - L(x_2 - 1) = \log N + 1 + o(1)$，而$\pi F(x_2)$的另外两项趋于$2 \cdot \frac12 \log 2$。

对$N = 10$、$100$和$1000$，范数分别为$5.0886$、$8.0193$和$10.9510$。两个差分别为$2.9307$和$2.9317$，都接近$\frac4\pi \log 10 = 2.9317$（@fig:hhs-growth）。每个块两侧都有大小$\frac{1}{\pi |x|}$的尾部，直到距离$N$。这四个尾部给出因子$\frac4\pi$。

::: figure fig:hhs-growth {fig=n13-hhs-growth width=0.95}
$Hf_N$在$L^1(\mathbb{R})$中、对$\log_{10} N$的范数为$N = 1, 2, 4, \dots, 2^{20}$。直线是$\frac4\pi (\log N + 1 + \log 2)$。
:::

所以，积分为$0$对$\lVert Hf \rVert_1$没有给出界。我们寻找一个空间，其范数对$f_N$只像$\log N$那样增长。这个空间是$H^1(\mathbb{R})$。

圆盘上解析函数的 Hardy 空间是 N29 的内容。这里$H^1(\mathbb{R}^n)$是$\mathbb{R}^n$上的函数空间，同字母的 Sobolev 空间是$W^{1,2}(\mathbb{R}^n)$。

::: check chk:hhs-opening
1. 对哪个$c$，$1_{[0, 1]} - c \, 1_{[0, 4]}$的变换是可积的？
2. 由@eq:hhs-growth计算$\lVert Hf_1 \rVert_1$，其中$x_2 = 1 + \frac{\sqrt2}{2}$。
3. 当$x \to \infty$时，求$Hf_N(x)$的首项。
:::
