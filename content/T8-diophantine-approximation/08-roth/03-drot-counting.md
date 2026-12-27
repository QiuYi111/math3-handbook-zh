---
title: 大多数单项式位于中间。
---

对辅助多项式而言，每个必须为零的小权重泰勒系数给出一个线性条件。因此需要知道盒子$B = \{I \in \mathbb{Z}^m : 0 \leq i_h \leq d_h \text{ for all } h\}$中有多少个点$I$具有小权重$i_1/d_1 + \dots + i_m/d_m$。盒子共有$N = (d_1 + 1)\cdots(d_m + 1)$个点。权重从$0$到$m$取值，而映射$I \mapsto (d_1 - i_1, \dots, d_m - i_m)$把权重$w$变为$m - w$。所以平均权重是$\frac m2$。

## 引理

::: lemma lem:drot-counting (计数引理) {lean="none: Mathlib has Hoeffding's inequality for sums of independent variables, but not this count"}
设$d_1, \dots, d_m$为正整数，且设$\varepsilon \geq 0$。点$I \in B$的个数为
$$ \frac{i_1}{d_1} + \dots + \frac{i_m}{d_m} \leq \frac m2 - \varepsilon m $$ {#eq:drot-small-weight}
至多为$e^{-2\varepsilon^2m}N$。
:::

::: proof
设$t \geq 0$，记$w(I)$为点$I$的权重。每个满足@eq:drot-small-weight的点都有$t(\frac m2 - \varepsilon m - w(I)) \geq 0$，所以它对该和至少贡献$1$，
$$ S = \sum_{I\in B}e^{t(m/2 - \varepsilon m - w(I))} = e^{-t\varepsilon m}\prod_{h=1}^m\,\sum_{i=0}^{d_h}e^{t(1/2 - i/d_h)} , $$ {#eq:drot-moment}
而其他每个点都贡献一个正数。因此这些点的个数至多为$S$。对盒子的求和可以分解为乘积，因为$B$是各集合$\{0, \dots, d_h\}$的乘积，而和的指数是各指数的乘积。

固定 $h$，并令 $d = d_h$。数字 $y_i = \frac12 - \frac id$ 对于 $i = 0, \dots, d$ 属于 $[-\frac12, \frac12]$，且 $y_{d-i} = -y_i$。因此它们的指数和为
$$ \sum_{i=0}^de^{ty_i} = \sum_{i=0}^d\cosh(ty_i) \leq (d + 1)\cosh\frac t2 \leq (d + 1)\,e^{t^2/8} . $$
第一个不等式成立是因为$\cosh$是偶函数且在$[0, \infty)$上单调递增。第二个不等式逐项比较幂级数：$\cosh u = \sum_k u^{2k}/(2k)!$和$e^{u^2/2} = \sum_k u^{2k}/(2^kk!)$，以及$(2k)! \geq 2^kk!$。

所以 $S \leq e^{-t\varepsilon m + mt^2/8}N$。指数 $-t\varepsilon m + mt^2/8$在 $t = 4\varepsilon$处最小，其值为 $-2\varepsilon^2m$。
:::

证明采用的是*指数矩方法*，单个坐标的界限由关于其均值对称的有界变量的霍夫丁引理@hoeffding1963给出。在概率语言中，我们从$I$中等概率地随机抽取一个点$B$，所有$N$个点的可能性相等。此时坐标$i_1, \dots, i_m$相互独立，因为有限乘积集合上的均匀测度是各个因子上均匀测度的乘积。这就是@eq:drot-moment中的分解，该引理是霍夫丁不等式的特例。

这个界限与$d_h$无关。第8.7节的证明需要这一点，因为它先固定$m$，最后再处理次数。

## 十度的计数

::: example ex:drot-count-ten (每坐标十)
设所有 $d_h = 10$ 和 $\varepsilon = \frac1{10}$。则 @eq:drot-small-weight 表示 $i_1 + \dots + i_m \leq 4m$。对于 $m = 2$，这些是 $1 + 2 + \dots + 9 = 45$ 点。程序会统计其他情况。

| $m$ | 具有 $\sum i_h \leq 4m$ 的点 | $N = 11^m$ | 共享 | $e^{-2\varepsilon^2m}$ |
| --- | --- | --- | --- | --- |
| $2$ | $45$ | $121$ | $0.3719$ | $0.9608$ |
| $4$ | $4341$ | $14641$ | $0.2965$ | $0.9231$ |
| $8$ | $43792749$ | $214358881$ | $0.2043$ | $0.8521$ |
:::

这个界限远不如实际计数：对于$m = 40$和$\varepsilon = \frac1{10}$，份额是$0.024$，界限是$0.449$。@fig:drot-counting同时展示了这两点。

::: figure fig:drot-counting {fig=t8-drot-counting width=0.9}
盒中点的比例$\{0, \dots, 10\}^m$与$i_1 + \dots + i_m \leq 4m$，对于$m = 1, \dots, 40$，以对数尺度表示。实线是$e^{-m/50}$与@lem:drot-counting的界限$\varepsilon = \frac1{10}$，虚线是切比雪夫不等式给出的界限$10/m$。
:::

变量$i_h/d_h$的方差为$\frac{d_h + 2}{12d_h}$，即$\frac1{10}$对于$d_h = 10$，切比雪夫不等式将该比例限制在$\frac{m/10}{(m/10)^2} = \frac{10}m$以内。这优于霍夫丁不等式对$13 \leq m \leq 127$的界限，但其衰减速度仅为$\frac1m$（@exr:drot-chebyshev）。

## 为何一个与两个变量不足以描述问题？

每个小权重的点都给出一个系数在$\mathbb{Q}(\alpha)$中的条件，相当于$n$个有理系数的条件。对于至多$\frac N2$个关于$N$个未知数的条件，需要的份额至多为$\frac1{2n}$。对于$m = 1$，份额约为$\frac12 - \varepsilon$；对于$m = 2$，约为$\frac{(1 - 2\varepsilon)^2}2$。对于$n \geq 2$和较小的$\varepsilon$，两者均大于$\frac1{2n}$。当有两个变量时，必须放弃索引$(\frac12 - \varepsilon)m$，改取更小的索引，这给出了迪逊指数$\sqrt{2n}$（@eq:dsie-dyson-count）。当变量较多时，对于每一个固定的$\varepsilon > 0$，份额趋于$0$。

::: check chk:drot-counting
1. 点数以$\{0, \dots, 4\}^2$与$i_1 + i_2 \leq 3$相加，与@lem:drot-counting对$d_h = 4$、$m = 2$及右侧$\varepsilon$的界限比较。
2. 哪一个$m$使$e^{-2\varepsilon^2m} \leq \frac16$对$\varepsilon = \frac1{10}$成立？
3. 证明中在哪里使用了$y_{d-i} = -y_i$？
:::
