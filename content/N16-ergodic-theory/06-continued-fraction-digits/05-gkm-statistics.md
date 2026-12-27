---
title: 几乎所有数的数位
---

现在遍历定理给出一条又一条规律。我们用$c_k = \mu(I(k))$表示首位数字为$k$的点的测度。由@eq:gkm-gauss-measure
$$ c_k = \log_2 \frac{1 + \frac1k}{1 + \frac{1}{k+1}} = \log_2 \Big( 1 + \frac{1}{k(k + 2)} \Big) . $$ {#eq:gkm-law}

::: corollary cor:gkm-frequencies (数字与词语的频次)
对于几乎所有$x$，同时对任意长度$r \ge 1$的所有词$w$，满足$(a_j, \dots, a_{j+r-1}) = w$的位置$j \le n$所占的比例在$n \to \infty$时趋于$\mu(I(w))$。特别地，数字$k$出现的频率为$c_k$。
:::

::: proof
从第$j$位开始的数位恰好以$w$开头，当且仅当$G^{j-1}x \in I(w)$。因此，这一比例是沿轨道的有界函数$1_{I(w)}$的平均值。由@cor:bkh-time-space和@thm:gkm-ergodic，它在除零测集$Z_w$外收敛。词只有可数多个，所以这些$Z_w$的并集是零测集。
:::

::: example ex:gkm-shares (圆周率与分布律)
分布律及$\pi$的前$1000$位中数字所占的比例如下：

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ | $\ge 10$ |
| --- | --- | --- | --- | --- | --- | --- |
| $c_k$ | 0.4150 | 0.1699 | 0.0931 | 0.0589 | 0.0406 | 0.1375 |
| $\pi$ | 0.413 | 0.178 | 0.082 | 0.065 | 0.040 | 0.140 |

这对$(1, 1)$的频率是$\mu(I(1, 1)) = \log_2 \frac{10}{9} = 0.1520$（@exr:gkm-pair），且$c_1^2 = 0.1723$。因此相邻数字不是独立的。
:::

## 数字的平均值

::: theorem thm:gkm-khinchin (辛钦常数)
对于几乎每一个$x$，前$n$个数字的几何平均值收敛，且
$$ (a_1 a_2 \cdots a_n)^{1/n} \to K_0 = \prod_{k=1}^\infty \Big( 1 + \frac{1}{k(k+2)} \Big)^{\log_2 k} = 2.685452\dots $$ {#eq:gkm-khinchin}
$K_0$是**辛钦常数**。
:::

::: proof
左边取对数后，是沿$x$的轨道对$f(x) = \log a_1(x)$取的平均值。我们有$f \ge 0$和$\int f \, d\mu = \sum_k c_k \log k \le \frac{1}{\log 2} \sum_k \frac{\log k}{k^2} < \infty$。所以$f$可积，对几乎所有$x$，这些平均值趋于$\int f \, d\mu = \log K_0$。
:::

算术平均值不同。这里$f = a_1$，且$\sum_k k \, c_k = \infty$，因为$k^2 c_k \to \frac{1}{\log 2}$。所以@thm:bkh-birkhoff不适用于$a_1$，但对每个$K$而言，它适用于$\min(a_1, K)$。这表明算术平均值几乎对每一个$x$（@exr:gkm-arithmetic）趋近于$\infty$。对于$\pi$的前$1000$位数字，几何平均值是$2.663$，算术平均值是$28.1$。数字$a_{431} = 20776$贡献了$20.8$的$28.1$。

## 分母的增长

数$\log q_n$不是一个函数沿轨道的和。但$\frac{1}{q_n(x)}$与乘积$x \cdot Gx \cdots G^{n-1}x$很接近。

::: lemma lem:gkm-levy-sum (分母作为乘积)
对于每一个$x \in X$和每一个$n \ge 1$，都有$\Big\lvert \log q_n(x) + \sum_{j=0}^{n-1} \log G^j x \Big\rvert \le 2$。
:::

::: proof
由@prop:gkm-convergents的第3部分，对$z \in X$和$k \ge 1$有$\frac{p_k(z)}{q_k(z)} = \frac{q_{k-1}(Gz)}{q_k(z)}$。将其用于$z = G^j x$和$k = n - j$。乘积相消（望远镜相消），并结合$q_0 = 1$，
$$ \prod_{j=0}^{n-1} \frac{p_{n-j}(G^j x)}{q_{n-j}(G^j x)} = \prod_{j=0}^{n-1} \frac{q_{n-j-1}(G^{j+1} x)}{q_{n-j}(G^j x)} = \frac{1}{q_n(x)} . $$
现在将每个因子$\frac{p_k(z)}{q_k(z)}$替换为$z$。由@eq:gkm-error及@prop:gkm-convergents中的界，
$$ \Big\lvert \frac{z \, q_k(z)}{p_k(z)} - 1 \Big\rvert < \frac{q_k}{p_k} \cdot \frac{1}{q_k q_{k+1}} \le \frac{1}{F_k F_{k+2}} \le \frac12 . $$
对于$\lvert u - 1 \rvert \le \frac12$我们有$\lvert \log u \rvert \le 2 \lvert u - 1 \rvert$。因此因子与$z$的对数至多相差$\frac{2}{F_k F_{k+2}}$。由于$F_{k+2} - F_k = F_{k+1}$，这是$\frac{2}{F_k F_{k+1}} - \frac{2}{F_{k+1} F_{k+2}}$，且对$k \ge 1$的求和为$2$。
:::

::: theorem thm:gkm-levy (莱维常数)
对于几乎每一个 $x$
$$ \frac1n \log q_n(x) \to \frac{\pi^2}{12 \log 2} = 1.186569\dots \qquad \text{and} \qquad \frac1n \log m(I_n(x)) \to -\frac{\pi^2}{6 \log 2} . $$ {#eq:gkm-levy}
第一个极限是**莱维常数**。
:::

::: proof
由@lem:gkm-levy-sum可知，第一个极限是轨道上$f(x) = -\log x \ge 0$的平均值的极限。其积分是$\frac{1}{\log 2} \int_0^1 \frac{-\log x}{1 + x} dx$。在$[\varepsilon, 1]$（@thm:integration-by-parts）上分部积分，并令$\varepsilon \to 0$。边界项$\log \varepsilon \log(1 + \varepsilon)$趋于$0$，所以
$$ \int_0^1 \frac{-\log x}{1 + x} \, dx = \int_0^1 \frac{\log(1 + x)}{x} \, dx = \int_0^1 \sum_{k \ge 1} \frac{(-1)^{k+1} x^{k-1}}{k} \, dx = \sum_{k \ge 1} \frac{(-1)^{k+1}}{k^2} . $$
在最后一步中，交错级数到$k$项的部分和的误差不超过$\frac{x^k}{k+1}$，其积分趋于$0$。对偶数$k$，$\sum \frac{1}{k^2} = \frac{\pi^2}{6}$的相应项（@prop:hilb-basel）之和为$\frac14 \cdot \frac{\pi^2}{6}$。因此最后的级数为$\frac{\pi^2}{6} - 2 \cdot \frac{\pi^2}{24} = \frac{\pi^2}{12}$。现在$f$可积，由@thm:bkh-birkhoff得到第一个极限。第二个极限由@eq:gkm-length得到。
:::

对于$\pi$和$n = 1000$，商是$1.1778$（@fig:gkm-levy）。

::: figure fig:gkm-levy {fig=n16-gkm-levy width=0.85}
商$\frac1n \log q_n$分别对应$\pi$（粗线）、$e$（虚线）和十个随机数（细线）。水平线是莱维常数。
:::

## 一位十进制小数有多大价值

假设你知道$x$的$n$位小数。它们把$x$限制在区间$J_n(x) = \big[ \frac{j}{10^n}, \frac{j+1}{10^n} \big)$内。设$d_n(x)$为它们确定的连分数位数：即满足$J_n(x) \cap X \subseteq I_d(x)$的最大$d$。

::: theorem thm:gkm-lochs (洛克斯定理)
对于几乎每一个 $x$
$$ \frac{d_n(x)}{n} \to \frac{6 \log 2 \log 10}{\pi^2} = 0.970270\dots $$ {#eq:gkm-lochs}
:::

::: proof
设$\eta = \frac{\pi^2}{6 \log 2}$，且$x \in X$满足@eq:gkm-levy。对每一个$d$，点$x$在$I_d(x)$内部，且$J_n(x)$收缩至$x$。因此$d_n(x) \to \infty$。

*上界。* 取$d = d_n(x)$，有$10^{-n} = m(J_n(x)) \le m(I_d(x))$。所以$\frac{n \log 10}{d} \ge -\frac1d \log m(I_d(x)) \to \eta$，且$\limsup \frac{d_n}{n} \le \frac{\log 10}{\eta}$。

*下界。* 即使很短的一个区间$J_n(x)$也可能跨过$I_d(x)$的端点。这种情况很少。固定$0 < \delta < 1$，并令$r = r_n = \lfloor (1 - \delta) \frac{n \log 10}{\eta} \rfloor$。由@eq:gkm-levy知，对几乎所有$x$，所有足够大的$n$都满足
$$ m(I_r(x)) \ge e^{-(1 + \delta) \eta r} \ge 10^{-(1 - \delta^2) n} . $$ {#eq:gkm-lochs-long}
设$E_n$为满足@eq:gkm-lochs-long和$d_n(x) < r$的$x \in X$组成的集合。除去有理点，它是可数个区间的并，因为$d_n$和$I_r$在区间$J_n$与秩为$r$的区间的交集上为常数。对这样的$x$，区间$J_n(x)$除去有理点并不包含在$I_r(x)$内，所以它包含$I_r(x)$的一个端点。因此$x$距离某个端点不超过$10^{-n}$。在秩为$r$的一个区间$I$内，这些点的测度至多为$2 \cdot 10^{-n} \le 2 \cdot 10^{-\delta^2 n} m(I)$。对所有区间求和：$m(E_n) \le 2 \cdot 10^{-\delta^2 n}$。对$n$的求和有限。由@prop:mct-borel-cantelli知，几乎所有$x$只属于有限多个$E_n$，因此对所有足够大的$n$有$d_n(x) \ge r_n$。由此得，对几乎所有$x$有$\liminf \frac{d_n}{n} \ge (1 - \delta) \frac{\log 10}{\eta}$。取$\delta = \frac12, \frac13, \frac14, \dots$
:::

对于$\pi$，前$1000$位小数确定$968$位数字（@fig:gkm-lochs）。

::: figure fig:gkm-lochs {fig=n16-gkm-lochs width=0.75}
差$d_n - 0.9703 \, n$对$\pi$随已知小数位数$n$的变化。曲线在大数位处下降，因为确定这些数位需要许多小数位。黑色粗线段表示在$a_{431} = 20776$处的下降。
:::

::: check chk:gkm-statistics
1. 几乎所有$x$的数位中，不超过$2$的数位占多大比例？
2. 对于一个随机的$x$，大约需要多少位小数才能得到连分数的$1000$位？
:::
