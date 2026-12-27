---
title: 四种变换，一种模式
---

直线上的波是函数$e^{2\pi i x \xi}$，圆上的波是$e_n(\theta) = e^{in\theta}$。对于固定的$\theta$，函数$n \mapsto e^{in\theta}$是$\mathbb{Z}$上的波。在$\mathbb{Z}/N\mathbb{Z}$上，波是$\chi_k(j) = e^{2\pi i jk/N}$。它们都满足同一个方程，
$$ \chi(x + y) = \chi(x) \, \chi(y) , \qquad |\chi(x)| = 1 . $$ {#eq:pont-wave}
每个变换都这样得到：用$f$乘以波的共轭后再积分：

| 群 | 元素 | 波 | $f$的变换 |
| --- | --- | --- | --- |
| 圆 | $\theta$ | $e^{in\theta}$、$n \in \mathbb{Z}$ | $\frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-in\theta} \, d\theta$ |
| $\mathbb{R}$ | $x$ | $e^{2\pi i x\xi}$, $\xi \in \mathbb{R}$ | $\int_{\mathbb{R}} f(x) e^{-2\pi i x \xi} \, dx$ |
| $\mathbb{Z}$ | $n$ | $e^{in\theta}$，其中$\theta$是圆上的点 | $\sum_{n} f(n) e^{-in\theta}$ |
| $\mathbb{Z}/N\mathbb{Z}$ | $j$ | $e^{2\pi i jk/N}$, $k \in \mathbb{Z}/N\mathbb{Z}$ | $\sum_{j} f(j) e^{-2\pi i jk/N}$ |

在每个群上，$f$的积分或求和不会因为把$f$换成平移$f(\cdot - h)$而改变。前面的因子是为了归一化而选的。采用$\frac{1}{2\pi}$时，整个圆的测度为$1$。在最后一行中，我们按点数计算，而第 9 章取的是平均值。

::: example ex:pont-decay (同一个函数在四个群上)
取一个在$0$处有峰值的函数。

1. 在$\mathbb{R}$上定义$f(x) = e^{-|x|}$。则$\hat f(\xi) = \frac{1}{1 + 2\pi i \xi} + \frac{1}{1 - 2\pi i \xi} = \frac{2}{1 + 4\pi^2 \xi^2}$。
2. 在$\mathbb{Z}$上定义$f(n) = 2^{-|n|}$。两个几何级数给出
$$ \sum_{n \in \mathbb{Z}} 2^{-|n|} e^{-in\theta} = \frac{1}{1 - \frac12 e^{-i\theta}} + \frac{1}{1 - \frac12 e^{i\theta}} - 1 = \frac{3}{5 - 4\cos\theta} . $$ {#eq:pont-geometric}
3. 在圆上令$f(\theta) = \frac{3}{5 - 4\cos\theta}$。由@eq:pont-geometric得其系数为$\hat f(n) = 2^{-|n|}$，因为该级数一致收敛。
4. 在$\mathbb{Z}/8\mathbb{Z}$上定义$f(j) = 2^{-|j|}$，其中$|j|$是$j$到$0$的距离，因此$f$取值为$1, \frac12, \frac14, \frac18, \frac1{16}, \frac18, \frac14, \frac12$。该变换在$k = 0$处为$\frac{45}{16}$，在$k = 4$处为$\frac{5}{16}$。
:::

第2项和第3项是同一对数据按两个方向读取的结果。四种情形下变换值都为正；第10.5节解释了这对$f$意味着什么。

四行提出相同的问题，我们一次性为所有群回答这些问题。

- 哪些群有不变积分？（第10.2节）
- $G$中的波是否构成一个带拓扑的群，并在其上定义$\hat f$？（第10.3节和第10.4节）
- 哪些函数是正测度的变换？（第10.5节）
- 哪个因子出现在反演公式中？（第10.6节）
- 波群的波是什么？（第10.7节）

我们构造对偶群，并为每个群证明黎曼-勒贝格引理。我们证明关于$\mathbb{R}^n$的Bochner定理、表中四种情形的逆变换与普朗歇尔定理，以及这些群的乘积的对偶性。一般形式已陈述并注明出处。

::: check chk:pont-examples
1. 证明：$\mathbb{Z}$上满足@eq:pont-wave的函数$\chi$由$\chi(1)$确定。
2. 在 $\theta = 0$ 和 $\theta = \pi$ 处求值 @eq:pont-geometric。
3. $\cos 2\pi x \xi$，对于固定的$\xi \ne 0$，是否是@eq:pont-wave在$\mathbb{R}$上的解？
:::
