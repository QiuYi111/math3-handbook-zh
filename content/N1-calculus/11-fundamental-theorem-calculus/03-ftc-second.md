---
title: 不定积分与第二形式
---

第一种形式产生一个具有给定导数的函数。这类函数有专称。

::: definition def:antiderivative (原函数)
设$f$是在区间$I$上的一个函数。函数$G$在$I$上是$f$在$I$上的**原函数**，当且仅当$G$在$I$上可导，且$G'(x) = f(x)$对所有$x \in I$成立。若$I$包含端点，则该端点处的导数为单侧导数，如@def:differentiable-on所示。
:::

例如，$x^3/3$和$x^3/3 + 7$是$x^2$在$\mathbb{R}$上的反导函数，根据幂函数法则（@prop:power-rule）。第一种形式给出了每一个连续函数的反导函数。

::: corollary cor:ftc-antiderivative-exists (连续函数具有原函数。)
每一个在$[a, b]$上连续的函数$f$，在其定义域$[a, b]$上都有一个原函数，即其积分函数$F(x) = \int_a^x f$。
:::

::: proof
这是@cor:ftc-continuous。
:::

::: lean cor:ftc-antiderivative-exists
:::

## 两个原函数相差一个常数

如果$G$是$f$的原函数，那么$G + C$对于每个常数$C$也是原函数，因为常数的导数为0。@fig:ftc-antiderivative-family展示了这样的函数族。在某个区间上，没有其他原函数。

::: figure fig:ftc-antiderivative-family {fig=n1-antiderivative-family width=0.8}
$F(x) + C$的反导函数在$f(x) = x^2 - 1$上，满足$[-2, 2]$，且具有$F(x) = x^3/3 - x$和$C = -1, -0.5, 0, 0.5, 1$。每条曲线都是$F$的垂直平移。在$x_0 = 1.5$处，五条切线互相平行，斜率为$f(1.5) = 1.25$。
:::

::: proposition prop:antiderivatives-differ-by-constant (原函数相差一个常数。)
设$G$和$H$是同一函数$f$在区间$I$上的原函数。则存在常数$C$，使得$G(x) = H(x) + C$对所有$x \in I$成立。
:::

::: proof
设 $D = G - H$。则 $D$在 $I$上可导，且 $D' = f - f = 0$（@thm:derivative-rules）。设 $x < y$为 $I$上的两个点。函数 $D$在 $[x, y]$上连续，因为可导函数必连续（@thm:differentiable-continuous），端点处的单侧情况证明类似。此外，$D$在 $(x, y)$上可导。中值定理（@thm:mean-value）表明，在 $(x, y)$内存在一点 $c$，使得
$$ D(y) - D(x) = D'(c) (y - x) = 0 . $$
所以$D$在$I$上的所有点都取相同的值$C$。这是函数$D$的@prop:zero-derivative-constant。
:::

::: pitfall pit:ftc-not-an-interval
这个命题需要定义在一个区间上。函数 $D(x) = 0$（当 $x < 0$ 时）、$D(x) = 1$（当 $x > 0$ 时），在其定义域 $\mathbb{R} \setminus \{0\}$ 的每一点处导数都是 0，但不是常数。因此，在中间有断点的定义域上，两个原函数可以在断点的一侧相差一个常数，在另一侧相差另一个常数。对于 $\mathbb{R} \setminus \{0\}$ 上的 $1/x^2$，凡是当 $x < 0$ 时等于 $-1/x + C_1$、当 $x > 0$ 时等于 $-1/x + C_2$ 的函数，都是它的原函数。
:::

## 第二种形式

第二种形式可以从任意一个原函数来计算积分。它不需要积分函数，也不需要$f$连续。

::: theorem thm:ftc-second (微积分基本定理，第二形式)
设$G$在$[a, b]$上可导，且其导数$G'$在$[a, b]$上可积，则
$$ \int_a^b G'(x) \, dx = G(b) - G(a) . $$ {#eq:ftc-second}
:::

::: proof
设$P = \{x_0, \dots, x_n\}$是$[a, b]$的一个划分。在每一子区间$[x_{k-1}, x_k]$上，函数$G$连续，并且在$(x_{k-1}, x_k)$上可导。由中值定理（@thm:mean-value）可知，存在点$c_k$在$(x_{k-1}, x_k)$内，使得
$$ G(x_k) - G(x_{k-1}) = G'(c_k) \, \Delta x_k . $$
值$G'(c_k)$位于$G'$在该部分上的下确界$m_k$与上确界$M_k$之间。我们乘以$\Delta x_k > 0$并沿$k$求和。中间的和式是望远镜和：
$$ L(G', P) \le \sum_{k=1}^{n} \big( G(x_k) - G(x_{k-1}) \big) = G(b) - G(a) \le U(G', P) . $$
所以数$G(b) - G(a)$位于每个划分$P$对应的下和与上和$G'$之间。由于$G'$是可积的，其积分是具有这一性质的唯一数值（@def:riemann-integral）。因此$\int_a^b G' = G(b) - G(a)$。
:::

证明不使用求和的极限。对于每一个划分，中值定理在每一段内选取一个标签，使得黎曼和（@def:riemann-sum）恰好等于$G(b) - G(a)$。差值$G(b) - G(a)$是若干小变化的和，每个小变化是斜率乘以宽度。

我们写作
$$ [G]_a^b = G(b) - G(a) . $$
对于连续被积函数，第二个形式也可从第一个形式推出，如下一备注所示。

::: remark rem:ftc-second-from-first
设$f$在$[a, b]$上连续，且$G$是$f$在$[a, b]$上的一个原函数。积分函数$F$也是一个原函数（@cor:ftc-antiderivative-exists），因此$G = F + C$由@prop:antiderivatives-differ-by-constant得。然后
$$ [G]_a^b = \big( F(b) + C \big) - \big( F(a) + C \big) = F(b) - F(a) = \int_a^b f . $$
这个证明需要$f$连续。@thm:ftc-second的证明只需要求$G'$可积。
:::

## 计算积分

第二种形式将积分的计算转化为寻找原函数的过程。

::: example ex:ftc-powers (幂)
对于每个整数$n \ge 0$，幂函数法则（@prop:power-rule）给出$(x^{n+1})' = (n + 1) x^n$。因此$x^{n+1}/(n+1)$是$x^n$在$\mathbb{R}$上的一个原函数，对所有实数$a$和$b$成立。
$$ \int_a^b x^n \, dx = \frac{b^{n+1} - a^{n+1}}{n + 1} . $$
对于$n = 1$和$n = 2$而言，这是@exr:ri-integral-x，在使用定义时需要平方和。利用线性性质，每个多项式都有一个多项式反导函数。$f(x) = 0.6 + 1.2x - 0.35x^2$在$[0, 3]$上从@fig:ri-riemann-sum-tags到的积分是
$$ \int_0^3 f = \Big[ 0.6x + 0.6x^2 - \frac{0.35}{3} x^3 \Big]_0^3 = 1.8 + 5.4 - 3.15 = 4.05 . $$
:::

::: example ex:ftc-roots (根与负指数)
1. 对于$x > 0$，@cor:der-rational-power得出$\big( \tfrac23 x^{3/2} \big)' = x^{1/2}$。所以
$$ \int_1^4 \sqrt{x} \, dx = \Big[ \tfrac23 x^{3/2} \Big]_1^4 = \tfrac23 (8 - 1) = \tfrac{14}{3} . $$
2. 在$[0, 1]$上，函数$G(x) = \tfrac23 x^{3/2}$在0处也有右导数：
$$ \lim_{h \to 0^+} \frac{G(h) - G(0)}{h} = \lim_{h \to 0^+} \tfrac23 h^{1/2} = 0 = \sqrt{0} . $$
所以$G$是$\sqrt{x}$在$[0, 1]$上的一个原函数，且$\int_0^1 \sqrt{x} \, dx = \tfrac23$。第十章的项目中使用了这个值。
3. 在$[1, 2]$，$(-1/x)' = 1/x^2$，所以$\int_1^2 dx/x^2 = \big[ -1/x \big]_1^2 = -\tfrac12 + 1 = \tfrac12$。
:::

::: pitfall pit:ftc-unbounded
计算
$$ \int_{-1}^{1} \frac{dx}{x^2} = \Big[ -\frac1x \Big]_{-1}^{1} = -1 - 1 = -2 $$
错了。被积函数为正，根据顺序性质（@thm:integral-properties），不可能得到负值。函数$1/x^2$在0处无定义，且在0附近无界，因此它在$[-1, 1]$上不可积，而$-1/x$不是在$[-1, 1]$上的原函数。使用第二种形式之前，需检查$G$在整个闭区间上可导。第12章将积分定义为反常积分，并说明其值为无穷大。
:::

第二种形式不需要连续导数。第七章研究了函数$G(x) = x^2 \sin(1/x)$在$x \ne 0$中关于$G(0) = 0$（@exr:der-x2-sin）的情况。其导数是
$$ G'(x) = 2x \sin(1/x) - \cos(1/x) \quad (x \ne 0) , \qquad G'(0) = 0 , $$
其中$\sin$和$\cos$是第16章的函数。在$[-1, 1]$处，导数被3所限制，并且除在0点外连续，因此是可积的（@exr:ri-finitely-many-discontinuities）。第二种形式给出$\int_{-1}^1 G' = G(1) - G(-1) = 2 \sin 1$。第一种形式在0点无法提供信息，因为$G'$在该点不连续。

::: remark rem:ftc-hypotheses
假设$G'$可积不能被舍去。导数可以在闭区间上无界（@exr:ftc-needs-integrable），此时它不可积。维塔拉于1881年发现一个函数$G$，在$[0, 1]$上有有界的导数，但该函数不可积（@exr:ftc-volterra）。对于这样的$G$，式子@eq:ftc-second的左边在第10章的意义下没有意义。勒贝格积分通过测度与积分消除了第二个问题，但并未解决第一个问题。
:::

::: check chk:ftc-second
1. 计算 $\int_0^2 (3x^2 - 4x + 1) \, dx$ 和 $\int_1^9 \frac{dx}{\sqrt{x}}$。
2. 求$f(x) = 2x$在$\mathbb{R}$上的所有原函数，并找出满足$G(1) = 5$的那个。
3. 为什么对 $\int_{-1}^1 x^{-1/3} \, dx$ 不能用第二形式，而取原函数 $\tfrac32 x^{2/3}$？
:::
