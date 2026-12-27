---
title: 随机变量的函数
---

一家商店以厘米为单位测量零件的长度$X$，报告用毫米表示为$10X$。一位物理学家知道粒子的速度$V$，想求它的能量$\frac12 m V^2$。这两种情况下，新的随机变量$Y = g(X)$都来自旧的随机变量；我们想从$X$的分布求$Y$的分布。

## 新变量是一个随机变量

第一个问题是：$g(X)$是不是随机变量。对$Y = g(X)$，事件$\{Y \le y\}$是$\{X \in B\}$，其中$B = g^{-1}((-\infty, y])$，即一条半直线的原像。所以只需保证每个这样的$B$都是集合，使$\mathbb{P}(X \in B)$有意义。

::: proposition prop:rv-function-of-rv (随机变量的函数)
设$X$为一个随机变量且$g : \mathbb{R} \to \mathbb{R}$。若$g$是连续的，或单调的，则$g(X)$是一个随机变量。
:::

::: proof
映射$g \circ X$是定义在$\Omega$上的函数。由@prop:rv-halflines可知，只需证明对每个$y$，$\{g(X) \le y\}$是一个事件。设$B = g^{-1}((-\infty, y])$，于是有$\{g(X) \le y\} = X^{-1}(B)$。由于$X$是随机变量，当$B$为博雷尔集时，$X^{-1}(B)$是一个事件。

若$g$是非减函数且$x \in B$，则每个$x' < x$都有$g(x') \le g(x) \le y$，因此$x' \in B$。所以$B$是一个向左无界的区间，或$\emptyset$，或$\mathbb{R}$。对于非增的$g$，同样的论证给出一个向右无界的区间。区间是贝尔集。

如果$g$连续，$B$的补集$U = g^{-1}((y, \infty))$是开集，且$\mathbb{R}$的每个开集都是端点有理数的可数个开区间的并。因此$U$是博雷尔集，$B$也是博雷尔集。
:::

::: lean prop:rv-function-of-rv
:::

一个在有限多个点处不连续的函数，例如整数部分$\lfloor x \rfloor$，也能定义一个随机变量：将$\mathbb{R}$分成有限多个区间，并对每个区间分别进行论证。

## 先看分布函数

安全方法根据定义求出$F_Y$：将$\{Y \le y\}$表示为关于$X$的事件，然后计算其概率。最简单的情况是线性映射。

::: example ex:rv-linear (线性尺度变换)
设$Y = aX + b$，其中$a > 0$。则$\{Y \le y\} = \{X \le \frac{y - b}{a}\}$，所以
$$ F_Y(y) = F_X\left(\frac{y - b}{a}\right) . $$
若$X$有连续密度$f_X$，则由导数的链式法则，$f_Y(y) = \frac{1}{a} f_X\left(\frac{y - b}{a}\right)$。对以厘米计量的那个量，$Y = 10X$的密度为$\frac{1}{10} f_X(\frac{y}{10})$：图形宽十倍、低十倍，因此面积仍为1。
:::

对于$a < 0$不等式方向反转：$\{Y \le y\} = \{X \ge \frac{y - b}{a}\}$，而@exr:rv-linear-density则要求在该情况下求出$F_Y$和$f_Y$。

::: example ex:rv-square (均匀分布的点的平方)
设$X$在$[-1, 1]$上服从均匀分布，其密度为$\frac12$，并设$Y = X^2$。对于$0 < y \le 1$，
$$ F_Y(y) = \mathbb{P}(-\sqrt{y} \le X \le \sqrt{y}) = \frac{2\sqrt{y}}{2} = \sqrt{y} . $$
所以$F_Y = 0$在$(-\infty, 0]$上，$F_Y(y) = \sqrt{y}$在$[0, 1]$上，$F_Y = 1$在$[1, \infty)$上。这个函数在0和1处以外都连续，且在那两处以外都有连续导数，因此由@prop:rv-density-facts
$$ f_Y(y) = \frac{1}{2\sqrt{y}} \qquad \text{for } 0 < y < 1 , $$
在其余地方，$f_Y = 0$。@fig:rv-density-transform说明了原因：$x$轴上的每一段都对应到$y$轴上的两段，而在$y = 0$附近，映射把一段长的区间压缩成一段短的区间。
:::

::: figure fig:rv-density-transform {fig=p1-density-transform width=1.0}
点$X$在$[-1, 1]$上服从均匀分布时，它的平方$Y = X^2$。（a）密度$f_X = \frac12$作用于$[-1, 1]$，阴影部分是集合$\{X^2 \le \frac14\} = \{-\frac12 \le X \le \frac12\}$。（b）映射$x \mapsto x^2$把两个阴影半段都送到$[0, \frac14]$。（c）密度$f_Y(y) = \frac{1}{2\sqrt y}$，在同一概率$\frac12$的阴影部分覆盖$[0, \frac14]$。
:::

## 变量替换公式

当$g$严格单调且光滑时，分布函数法可给出适用于所有情况的公式。

::: theorem thm:density-transform (单调函数的密度)
设$X$有密度$f_X$，它在开区间$I$外为0，且在$I$上连续。设$g : I \to \mathbb{R}$具有连续导数，且对所有$x \in I$都有$g'(x) \neq 0$。设$J = g(I)$，令$h : J \to I$为$g$的反函数。则$Y = g(X)$的密度为
$$ f_Y(y) = f_X(h(y)) \, \lvert h'(y) \rvert \qquad \text{for } y \in J , $$
对$y \notin J$，有$f_Y(y) = 0$。
:::

::: proof
由于$g'$在区间$I$上连续且永不为零，由介值定理（N1，第5章），它保持同样的符号。因此$g$严格单调且为单射，$J$是开区间，且$h$具有连续导数$h'(y) = 1 / g'(h(y))$（N1，第7章）。

设$g$为递增函数，固定$y \in J$和一点$c \in I$。则$\{Y \le y\} = \{X \le h(y)\}$，所以
$$ F_Y(y) = \mathbb{P}(X \le c) + \int_c^{h(y)} f_X(x) \, dx = \mathbb{P}(X \le c) + \int_{g(c)}^{y} f_X(h(s)) \, h'(s) \, ds , $$
作代换$x = h(s)$（N1，第12章）。被积函数在$J$上连续，因此由微积分基本定理，$F_Y$在$J$上的导数为$f_X(h(y)) h'(y)$。当$J$时，$F_Y = 0$；当$J$时，$F_Y = 1$。

如果$g$递减，则$\{Y \le y\} = \{X \ge h(y)\}$，同样的步骤给出导数$-f_X(h(y)) h'(y)$，其中$h' < 0$。两种情况下，导数都是$f_X(h(y)) \lvert h'(y) \rvert$。

函数$F_Y$在$\mathbb{R}$上连续：它在$J$内部可导，在$J$的端点处，由概率的连续性，它趋于0或1。除$J$的至多两个端点外，它的导数连续，因此由@prop:rv-density-facts中的逆定理，这个导数是$Y$的密度。
:::

::: lean thm:density-transform
:::

因子$\lvert h'(y) \rvert$是映射的伸缩倍数。当$g$把长区间压缩成短区间时，同样的概率挤在更短的长度上，所以密度升高。检验结果的一个好办法是它积分等于1。

::: example ex:rv-exponential-from-uniform (例题：由均匀分布得到指数分布)
设 $U$ 在 $(0, 1)$ 上服从均匀分布，设 $\lambda > 0$，且设 $Y = -\frac{1}{\lambda} \ln U$。求 $Y$ 的分布。

这里$I = (0, 1)$和$g(u) = -\frac{1}{\lambda} \ln u$有$g'(u) = -\frac{1}{\lambda u} < 0$。它将$I$映射到$J = (0, \infty)$，逆映射为$h(y) = e^{-\lambda y}$和$h'(y) = -\lambda e^{-\lambda y}$。由@thm:density-transform，对$y > 0$，
$$ f_Y(y) = 1 \cdot \lvert -\lambda e^{-\lambda y} \rvert = \lambda e^{-\lambda y} , $$
当$y \le 0$时，$f_Y = 0$。所以$Y$服从速率为$\lambda$的指数分布。能产生均匀分布随机数的计算机因此也能产生指数分布的随机数，@sec:rv-quantiles把这一想法变成了一般方法。
:::

## 离散随机变量

对于一个离散的$X$，无需计算导数，方法更简短。如果$X$取值为$x_1, x_2, \ldots$，则$Y = g(X)$取值为$g(x_k)$，且
$$ p_Y(y) = \sum_{k \,:\, g(x_k) = y} p_X(x_k) . $$
例如，若$X$在$\{-2, -1, 0, 1, 2\}$上服从均匀分布，则$X^2$的概率为$p(0) = \frac15$、$p(1) = \frac25$和$p(4) = \frac25$。取值映射到同一个像的$X$的概率会合并。

::: pitfall pit:rv-transform-branches (漏掉伸缩因子，或漏掉第二支)
对上面的$Y = X^2$，常见的错误答案是$f_Y(y) = f_X(\sqrt y) = \frac12$。它漏掉了两样东西：缺少因子$\lvert h'(y) \rvert = \frac{1}{2\sqrt{y}}$，也漏掉了分支$x = -\sqrt{y}$。@thm:density-transform只对一对一的$g$成立。对于其他$g$，回到$F_Y$，或者把定义域分成$g$单调的几段，再把结果相加。
:::

::: check chk:rv-transformations
1. 设$X$在$[0, 1]$上服从均匀分布。求$Y = 3X + 2$的密度。
2. 设$X$服从速率为1的指数分布。求$\sqrt{X}$的分布函数。
3. 设$X$以概率$0.1, 0.2, 0.3, 0.4$取值$-1, 0, 1, 2$。求$\lvert X \rvert$的概率质量函数。
:::
