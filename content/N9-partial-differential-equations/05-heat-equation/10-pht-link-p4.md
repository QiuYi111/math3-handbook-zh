---
title: 链接：布朗运动
---

本节把热核看作概率密度。

## 两个时钟 {#sec:pht-p4-link link=P4}

水分子向墨水粒子的各个方向推动。其路径的模型是布朗运动（@def:brown-brownian）。P3 构造了它，P4 研究其路径。对于 $n = 1$，从 $0$ 出发的布朗运动在时刻 $B_t$ 的位置具有均值为 $0$、方差为 $t$ 的正态分布（@prop:brown-increments）。因此，根据 @def:normal-law，其密度为
$$ \frac{1}{\sqrt{2\pi t}} \, e^{-x^2/(2t)} = K_{t/2}(x) . $$ {#eq:pht-brownian-density}
这就是时间$\frac t2$时的热核。在分析中，方程为$u_t = \Delta u$，一维中的均方距离为$2t$（@prop:pht-kernel）。在概率论中，方差为$t$，$B_t$的密度$p$满足$p_t = \frac12 p_{xx}$。把一个公式从一本书搬到另一本书时，先要看看用的是哪一种时间。

同样的情况也适用于$\mathbb{R}^n$，其中$B_t$有$n$个独立坐标，因为核可以写成乘积形式：$K_t(x) = \prod_i K_t(x_i)$，右边是一维情形的核。粒子$x + \sqrt2 \, B_t$的密度为$y \mapsto K_t(x - y)$。因此，有界初值对应的解@eq:pht-solution是所有路径的平均：
$$ u(x, t) = \mathbb{E} \, g\big( x + \sqrt2 \, B_t \big) . $$ {#eq:pht-mean}

::: example ex:pht-brownian (三个事实，读两遍)
规则$K_s * K_t = K_{s+t}$说明：路径在两个分别的时间区间上的独立增量相加，等于跨越这两个区间的增量。在$K_t$下，$|x|^2$的期望是$2nt$，即$\mathbb{E}\, |\sqrt2 \, B_t|^2$。对于有界初值，最大原理$\inf g \le u \le \sup g$说明：均值介于初值取值的下界和上界之间。
:::

阿尔伯特·爱因斯坦于1905年根据推力彼此独立，推导出了描述粒子密度的热方程@einstein1905。他说明了如何由均方距离求出一摩尔中的分子数。

::: check chk:pht-p4-link
1. 布朗运动满足$|B_1| \le 1$的概率是多少？用$\operatorname{erf}$表示。
2. 把$u_t = \frac12 u_{xx}$的解写成平均值的形式，初值$g$有界且连续；并用热核表示。
3. 利用@ex:pht-gaussian来计算$\mathbb{E} \cos B_t$。
:::
