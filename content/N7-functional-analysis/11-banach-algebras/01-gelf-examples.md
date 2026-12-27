---
title: 维纳引理
---

本节提出引言中的问题。本节定义了绝对收敛傅里叶级数构成的代数，手算其中一个逆，并概述本章其余部分如何一般地回答这个问题。

## 维纳代数

设$c = (c_n)_{n \in \mathbb{Z}}$为一个序列，满足$\sum_n |c_n| < \infty$。级数$f(t) = \sum_n c_n e^{i n t}$在$\mathbb{R}$上一致收敛，因为$|c_n e^{i n t}| = |c_n|$。所以$f$是连续的，并且具有周期$2 \pi$。逐项积分：
$$ \frac{1}{2 \pi} \int_0^{2 \pi} f(t) \, e^{-i k t} \, dt = c_k \qquad (k \in \mathbb{Z}) . $$
所以$f$决定了它的系数，这些系数就是其傅里叶系数。**维纳代数**$W$是这些函数$f$的集合，配备范数$\lVert f \rVert_W = \sum_n |c_n|$。由于$|f(t)| \le \sum_n |c_n|$，最大范数满足$\lVert f \rVert_\infty \le \lVert f \rVert_W$。

每个三角多项式都在$W$中。每个以$2 \pi$为周期且有连续导数的连续函数也在其中，但我们不需要这一点。函数$f(t) = \sum_{n \ge 1} n^{-2} \cos (n t)$属于$W$，且满足$\lVert f \rVert_W = 2 \sum_{n \ge 1} \frac{1}{2 n^2} = \frac{\pi^2}{6}$。

## 乘积

设$f = \sum_k a_k e^{i k t}$和$g = \sum_m b_m e^{i m t}$属于$W$。二重级数$\sum_{k, m} a_k b_m e^{i (k + m) t}$绝对收敛，所以可以按$n = k + m$把它的项分组：
$$ f(t) g(t) = \sum_n d_n e^{i n t} , \qquad d_n = \sum_k a_k b_{n - k} . $$ {#eq:gelf-product}
这里 $\sum_n |d_n| \le \sum_n \sum_k |a_k| |b_{n - k}| = \sum_k |a_k| \sum_m |b_m|$。所以 $f g \in W$ 和
$$ \lVert f g \rVert_W \le \lVert f \rVert_W \, \lVert g \rVert_W . $$
序列$d$是序列$a$和$b$的卷积。因此$W$对乘积封闭，且范数满足乘积不等式。这就是11.2节所说的巴拿赫代数结构。

## 引理

如果$f \in W$有零点，那么$1/f$根本没有定义。如果$f$没有零点，那么$1/f$连续且有周期$2 \pi$。说$1/f$属于$W$就是**维纳引理**。这并不显然：连续且以$2 \pi$为周期的函数未必属于$W$，而$1/f$的系数公式也不能给出系数之和的界。

维纳在1932年证明了该引理[@wiener1932]。他先证明$1/f$在每个点附近与一个属于$W$的函数一致，再用单位分解把这些局部部分拼起来，并且需要控制每一部分的范数$\lVert \cdot \rVert_W$。11.4节只用几行就证明了该引理，形式为@thm:gelf-wiener。

## 一个例子

设$f(t) = 2 + \cos t$，则$f$的系数为$c_0 = 2$和$c_{\pm 1} = \frac12$，且$1 \le f \le 3$。令$z = e^{i t}$和$r = 2 - \sqrt3 \approx 0.267949$。由于$r + 1/r = 4$，
$$ 2 + \cos t = \frac{z^2 + 4 z + 1}{2 z} = \frac{(z + r)(z + 1/r)}{2 z} . $$
利用$1/r - r = 2 \sqrt3$作部分分式分解，得
$$ \frac{1}{2 + \cos t} = \frac{1}{\sqrt3} \Big( \frac{1}{1 + r z} - \frac{r}{z + r} \Big) . $$
在圆$|z| = 1$上，有$|r z| < 1$和$|r / z| < 1$，所以两项都是几何级数：
$$ \frac{1}{1 + r z} = \sum_{n \ge 0} (-r)^n z^n , \qquad - \frac{r}{z + r} = - \frac{r / z}{1 + r / z} = \sum_{n \ge 1} (-r)^n z^{-n} . $$
因此
$$ \frac{1}{2 + \cos t} = \frac{1}{\sqrt3} \sum_{n \in \mathbb{Z}} (-r)^{|n|} e^{i n t} . $$ {#eq:gelf-two-plus-cos}
系数依次为$\frac{1}{\sqrt3} \approx 0.577350$、$-\frac{r}{\sqrt3} \approx -0.154701$、$\frac{r^2}{\sqrt3} \approx 0.041452$等，比值为$-r$。这就是@fig:gelf-opening中的直线。它们的模之和为
$$ \Big\lVert \frac{1}{f} \Big\rVert_W = \frac{1}{\sqrt3} \Big( 1 + \frac{2 r}{1 - r} \Big) = \frac{1}{\sqrt3} \cdot \frac{1 + r}{1 - r} = 1 , $$
这是因为$(1 + r)/(1 - r) = (3 - \sqrt3)/(\sqrt3 - 1) = \sqrt3$。符号交替，所以这个和是$1/f$在$t = \pi$处的值，也是它的最大值。

几何衰减来自$z^2 + 4 z + 1$的零点$-r$和$-1/r$。它们在单位圆外，距单位圆的距离分别为内侧$1 - r$、外侧$1/r - 1$。零点越靠近单位圆，衰减越慢。

## 本章计划

计算使用了$f$的特殊形式。对于一般的$f \in W$，不存在部分分式，$1/f$的系数也没有公式。格尔福德的证明只用了代数$W$及其范数。第11.2节定义了巴拿赫代数，并把第8章的谱推广到这类代数。第11.3节研究特征，即满足$\varphi(a b) = \varphi(a) \varphi(b)$的非零线性映射$\varphi$。第11.4节把每个元素对应为特征空间上的一个函数，并证明了维纳引理。第11.5和11.6节引入了对合，并把这套理论应用于希尔伯特空间上的正规算子。

::: check chk:gelf-examples
1. 求$\cos^2 t$的系数及其在$W$中的范数。
2. 找出一个$f \in W$，满足$\lVert f \rVert_\infty < \lVert f \rVert_W$。
3. 使用@eq:gelf-two-plus-cos求$\frac{1}{2 \pi} \int_0^{2 \pi} \frac{dt}{2 + \cos t}$。
:::
