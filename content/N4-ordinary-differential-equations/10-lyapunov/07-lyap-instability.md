---
title: 不稳定与李雅普诺夫函数的寻找
---

要证明不稳定，我们需要一个函数：它在$\mathbf{p}$附近沿解增大，至少在一个区域内如此，而解能从任意接近$\mathbf{p}$的点进入该区域。切塔耶夫定理正是这样表述的。本节最后一部分把本章方法在吸引域中给出的区域与直接计算的结果作比较。

## 切塔耶夫定理

::: theorem thm:lyap-chetaev (切塔耶夫不稳定定理)
设$\mathbf{p}$为一个平衡点，设$B_r$为以$\mathbf{p}$为中心、半径为$\overline{B}_r \subseteq W$的球，且$V \colon B_r \to \mathbb{R}$属于类$C^1$。假设$G \subseteq B_r$是一个开集，使得

1. 每一个以$\mathbf{p}$为心的球都与$G$相交。
2. $V > 0$ 和 $\dot V > 0$ 在 $G$ 上，
3. 在 $B_r$ 中，$V = 0$ 在 $G$ 的每个边界点处。

然后 $\mathbf{p}$ 是不稳定的。
:::

::: proof
思路：从$G$出发的解不能穿过$G$的边界离开，也不能一直留在$G$的紧子集里，因为$V$在那里可以任意增大。

取$\varepsilon$，使得$0 < \varepsilon < r$。我们证明，以$\mathbf{p}$为心的每个球$B_\delta$内都有一个点，使它的解离开$\overline{B}_\varepsilon$。按条件1选取$\boldsymbol{\xi} \in G \cap B_\delta$，再令$a = V(\boldsymbol{\xi}) > 0$。假设$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$在它存在的整个区间内都留在$\overline{B}_\varepsilon$中，对所有$t \ge 0$成立。由@thm:exu-blowup，它就可以对所有$t \ge 0$存在。

解保持在$G$中。若不然，设$t_1$是第一个使$\mathbf{x}(t_1) \notin G$的时刻。在$[0, t_1)$上，解位于$G$中，那里$\dot V > 0$，所以那里$V(\mathbf{x}(t)) \ge a$，由连续性得$V(\mathbf{x}(t_1)) \ge a$。但$\mathbf{x}(t_1)$是$G$在$B_r$中的边界点，由条件3得$V(\mathbf{x}(t_1)) = 0$。矛盾。

所以 $V(\mathbf{x}(t)) \ge a$ 对所有 $t \ge 0$ 成立，且 $\mathbf{x}(t)$ 在集合 $K = \{ \mathbf{x} \in \overline{G} \cap \overline{B}_\varepsilon : V(\mathbf{x}) \ge a \}$ 中。这个集合是紧集。它不包含 $G$ 的边界点，由条件3可知，因此 $K \subseteq G$ 和 $\dot V > 0$ 在 $K$ 上成立。设 $m > 0$ 为 $\dot V$ 在 $K$ 上的最小值。由 @eq:lyap-chain 和 $V(\mathbf{x}(t)) \ge a + mt$，其趋于 $\infty$。但 $V$ 在紧集 $K$ 上是有界的。这一矛盾说明解会离开 $\overline{B}_\varepsilon$，因而 $\mathbf{p}$ 不是稳定的。
:::

最简单的情形取$G = \{ \mathbf{x} \in B_r : V(\mathbf{x}) > 0 \}$。此时由连续性可知条件3成立。所以，当$V(\mathbf{p}) = 0$时，$\mathbf{p}$不稳定，此时$V$在任意接近$\mathbf{p}$的点处取正值，且在$B_r$上除$\mathbf{p}$外处处有$\dot V > 0$。这就是李雅普诺夫本人的不稳定定理。它涵盖了源点的情形，即线性化的所有特征值实部为正（@exr:lyap-source）。

::: example ex:lyap-cubic-unstable (向外推的三次项)
取$x_1' = -x_2 + x_1^3$、$x_2' = x_1 + x_2^3$，其中$V = x_1^2 + x_2^2$。
$$ \dot V = 2 x_1 (-x_2 + x_1^3) + 2 x_2 (x_1 + x_2^3) = 2 (x_1^4 + x_2^4) , $$
除$\mathbf{0}$外，它处处为正。所以$\mathbf{0}$不稳定。与之对比的是@ex:lyap-cubic-pair，它有相同的线性化，是一个中心，原点是渐近稳定的。在这里，$V$沿每条不恒为$\mathbf{0}$的解都增大，并且@exr:lyap-cubic-blowup表明解甚至在有限时间内到达无穷远。
:::

::: example ex:lyap-inverted-pendulum (倒立摆)
从竖直向上位置量起，取摆角为$u$，并令$v = u'$。由于$\sin(u + \pi) = -\sin u$，单摆方程化为$u' = v$、$v' = \sin u$。此处能量方法不适用，因为竖直位置是能量的鞍点，不是极值点。改为取$V = uv$。于是
$$ \dot V = v \cdot v + u \sin u = v^2 + u \sin u , $$
在$0 < \lVert (u, v) \rVert < \pi$上它为正，因为$u \sin u > 0$在$0 < |u| < \pi$上成立。取$r = 1.2$和$G = \{ (u, v) \in B_r : uv > 0 \}$。以$\mathbf{0}$为心的每个球都与$G$相交，在$G$上有$V > 0$、$\dot V > 0$，并且$G$在$B_r$中的边界位于坐标轴上，那里$V = 0$。由@thm:lyap-chetaev，竖直向上位置不稳定。@fig:lyap-chetaev画出了这个区域。这里$V$在$\mathbf{0}$附近取负值，位于第二、第四象限，所以李雅普诺夫的最简单情形不适用。区域$G$正是切塔耶夫补充的内容。
:::

::: figure fig:lyap-chetaev {fig=n4-lyap-chetaev width=1.0}
倒立摆 $u' = v$、$v' = \sin u$ 与 $V = uv$。区域 $G$（阴影部分）由第一和第三象限内位于虚线圆周（半径为 $1.2$）内部的点组成，其中满足 $V > 0$。在该区域内，有 $\dot V = v^2 + u \sin u > 0$。起始于 $G$ 附近原点的轨道会离开该圆，而来自其他两个象限的轨道则进入 $G$ 或经过该区域。
:::

::: pitfall pit:lyap-chetaev-boundary (边界条件)
@thm:lyap-chetaev的条件 3 是必需的。对于渐近稳定的系统$x_1' = -x_1$、$x_2' = -x_2$，取$V = 1 - x_1^2 - x_2^2$和$G = \{ \mathbf{x} \in B_1 : x_1 > 0 \}$。那么在$G$上有$V > 0$和$\dot V = 2(x_1^2 + x_2^2) > 0$，且以$\mathbf{0}$为中心的每个球都与$G$相交。条件 3 不成立，因为在边界点$(0, x_2)$处有$V = 1 - x_2^2 > 0$，但原点仍然是稳定的。
:::

## 寻找李雅普诺夫函数

没有通用方法能求出李雅普诺夫函数。在实践中，我们从三个来源尝试候选函数。其一，是附近系统的能量或首次积分。其二，是线性化系统的李雅普诺夫方程给出的二次型（@cor:lyap-linearization）。其三，是带有自由系数的若干项之和，选取这些系数，使$\dot V$具有确定的符号，如@ex:lyap-find-quadratic所示。每个候选函数都给出吸引域中的一个区域，而各区域可能差别很大。

对于阻尼摆$x_1' = x_2$、$x_2' = -\sin x_1 - \frac12 x_2$，我们得到三个回答。

1. @ex:lyap-pendulum-quadratic的二次型在吸引域中给出一个椭圆$V \le c_1$。函数`LargestLevel`求得$c_1 \approx 9.28$，该椭圆的面积为$\pi c_1 / \sqrt{\det P} \approx 14.14$。
2. 借助拉西尔原理的能量（@ex:lyap-damped-pendulum）给出区域$|x_1| < \pi$、$|x_2| < 2 \cos(x_1/2)$，其中$E < 2$。其面积为$\int_{-\pi}^{\pi} 4 \cos(x_1/2) \, dx_1 = 16$。
3. 在盒子$[-2\pi, 2\pi] \times [-4, 4]$中$201 \times 129$个点的网格上用@alg:lyap-basin计算，取$T = 200$，标出$47\%$为盒子中会被吸引到$\mathbf{0}$的部分，面积约为$47.3$。

前两个回答是证明，第三个是计算，它在吸引域边缘附近可能出错。吸引域比两个已证明的区域都大得多：它包含许多长条形的点带，这些点会翻过顶部一次或多次后才稳定下来。李雅普诺夫函数只能看到一个由其某个等值集围成的区域，而真正的吸引域未必具有这样的形状。

::: check chk:lyap-instability
1. 使用$V = x^2$证明$0$对于$x' = x^3$是不稳定的。
2. 对于鞍点$x_1' = x_1$、$x_2' = -x_2$，对$V = x_1^2 - x_2^2$计算$\dot V$，并针对@thm:lyap-chetaev求出区域$G$。
3. 为什么@ex:lyap-inverted-pendulum不把$G$取成整个球$B_r$去掉中心后的部分？
:::
