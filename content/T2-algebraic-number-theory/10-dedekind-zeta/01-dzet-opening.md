---
title: 莱布尼茨与类数
---

莱布尼茨的级数是
$$ 1 - \frac13 + \frac15 - \frac17 + \frac19 - \cdots = \frac{\pi}{4} . $$ {#eq:dzet-leibniz}
本节用两种方法计算$\mathbb{Z}[i]$的理想个数。一种计数看圆盘，另一种看素数，两者合起来证明了@eq:dzet-leibniz。

## 第一次计数：一个圆盘

设$I(X)$是$\mathbb{Z}[i]$中范数不超过$X$的非零理想个数。每个理想都是主理想，且$(\alpha)$有四个生成元$\alpha, i\alpha, -\alpha, -i\alpha$。$(x + yi)$的范数是$x^2 + y^2$。因此$4I(X)$就是$\mathbb{Z}^2$中除$0$外、位于半径$\sqrt X$的圆盘内的点数。这个圆盘面积是$\pi X$，我们预计$I(X)$约为$\frac{\pi}{4}X$。当$X = 100$时，计数为$79$，而$\frac{\pi}{4} \cdot 100 = 78.5\ldots$。误差至多是常数乘以$\sqrt X$，因为只有圆上的单位方格会扰动计数。@thm:dzet-lattice-count使这一点精确成立。

## 第二次计数：素数

设$a_m$为$\mathbb{Z}[i]$中范数为$m$的理想个数。素理想的唯一分解给出：对互素的$m$与$m'$，有$a_{mm'} = a_ma_{m'}$。素数$p \equiv 1 \pmod 4$有两个范数为$p$的素理想，所以$a_{p^k} = k + 1$。素数$p \equiv 3 \pmod 4$有一个范数为$p^2$的素理想，所以$a_{p^k}$在$k$为偶数时等于$1$，在$k$为奇数时等于$0$。当$p = 2$时，有$a_{2^k} = 1$。设$\chi_{-4}$在模$4$的类$1$、$2$、$3$、$4$上依次取$1$、$0$、$-1$、$0$。那么三种情况就是同一个公式：
$$ a_m = \sum_{b \mid m} \chi_{-4}(b) . $$ {#eq:dzet-gauss-coefficients}
两边都是乘性的，而且当$m = p^k$时，和式为$1 + \chi_{-4}(p) + \dots + \chi_{-4}(p)^k$。

现在我们对所有 $m \leq X$ 求和。数 $b$ 整除 $\lfloor X/b \rfloor$ 的 $m \leq X$，所以 $I(X) = \sum_{b \leq X} \chi_{-4}(b)\lfloor X/b \rfloor$。我们将求和在 $\sqrt X$ 处拆开。

- 当$b \leq \sqrt X$时，用$X/b$代替$\lfloor X/b \rfloor$。这让和式改变至多$\sqrt X$。
- 当$b > \sqrt X$时，我们计数满足$(b, e)$且$be \leq X$的配对，并先固定$e$。这里$e < \sqrt X$。区间上$\chi_{-4}(b)$的和的绝对值至多为$1$。因此这部分的绝对值至多为$\sqrt X$。

因此，有$I(X) = X\sum_{b \leq \sqrt X} \chi_{-4}(b)/b + E$，且$\lvert E \rvert \leq 2\sqrt X$。将它除以$X$，再让$X$趋于无穷。第一种计数给出极限$\pi/4$，第二种计数给出$1 - \frac13 + \frac15 - \cdots$。这就证明了@eq:dzet-leibniz。

## 公式中包含的内容

数$\pi/4$是圆盘面积除以单位个数。在另一个判别式为$d$的虚二次域$K$中，还多了三条事实。格$\mathcal{O}_K$的基本格面积为$\sqrt{\lvert d \rvert}/2$，而不是$1$。单位根有$w$个，而不是$4$个。理想类有$h$个，每类各有自己的格。这表明
$$ \sum_{m=1}^{\infty} \frac{\chi_d(m)}{m} = \frac{2\pi h}{w\sqrt{\lvert d \rvert}} . $$ {#eq:dzet-imaginary}
对于$d = -4$，有$h = 1$且$w = 4$，右边是$\pi/4$。函数$\chi_d$是第八章（@def:qfld-character）的特征，只需知道素数的分裂情况。但右边含有类数。

::: example ex:dzet-two-series (又两个级数)
对于$d = -3$我们有$h = 1$和$w = 6$，所以公式说明
$$ 1 - \frac12 + \frac14 - \frac15 + \frac17 - \frac18 + \cdots = \frac{\pi}{3\sqrt3} = 0.604\ldots . $$
对于$d = -23$，前$1000$项之和$\chi_{-23}(m)/m$为$1.96\ldots$。右边是$h \cdot \pi/\sqrt{23} = 0.655\ldots \cdot h$。符合条件的整数$h$是$3$。这样，对素数及其分裂情况求和，就能求出@ex:fcls-minus-23的类数。
:::

本章分四步，对每个数域证明这类公式。

1. Dirichlet 级数系数之和决定其极点（@sec:dzet-series）。
2. 一个大的区域中大约含其体积除以格的基本体积那么多个格点（@sec:dzet-counting）。
3. 一个类的理想是某个锥中某个格的格点（@sec:dzet-ideals）。
4. 以上合起来给出该域 ζ 函数的极点（@sec:dzet-formula）。

::: check chk:dzet-opening
1. 先由$\mathbb{Z}^2$中的点求$\mathbb{Z}[i]$的$I(10)$，再由@eq:dzet-gauss-coefficients求一次。
2. @eq:dzet-imaginary对$d = -8$预测什么值（取$h = 1$和$w = 2$）？写出该级数中不为$0$的前六项。
3. 为什么$\chi_{-4}(d)$在任意整数区间上的和只能取$-1$、$0$或$1$？
:::
