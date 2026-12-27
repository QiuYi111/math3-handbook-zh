---
title: 线性系统对所有时间都存在。
---

第二章用矩阵指数求解了系数为常数矩阵$A$的$\mathbf{x}' = A\mathbf{x}$。从现在起，矩阵可以依赖于时间。一般情况下没有解的公式，但解集的结构保持不变，本章研究的就是这种结构。第一个事实是：线性系统不会发生爆破，其解的存在区间与系数的定义区间一样长。

## 定理

设$J$为开区间，且$A \colon J \to \mathbb{R}^{n \times n}$和$\mathbf{b} \colon J \to \mathbb{R}^n$连续。我们研究该系统
$$ \mathbf{x}' = A(t) \mathbf{x} + \mathbf{b}(t) , \qquad t \in J , $$ {#eq:lvar-system}
以及齐次系统
$$ \mathbf{x}' = A(t) \mathbf{x} . $$ {#eq:lvar-homogeneous}
一个解是在$J$的一个子区间上可微的函数，且在该区间上满足方程。我们使用属于$\mathbb{R}^n$上的范数的算子范数$\lVert A(t) \rVert$。

::: theorem thm:lvar-global (线性系统在整个区间上存在)
对于每一个$t_0 \in J$和每一个$\boldsymbol{\xi} \in \mathbb{R}^n$，方程@eq:lvar-system在整个$J$上恰有一个解，且满足$\mathbf{x}(t_0) = \boldsymbol{\xi}$。对于$t \in J$而言，它满足
$$ \lVert \mathbf{x}(t) \rVert \le \Big( \lVert \boldsymbol{\xi} \rVert + \Big| \int_{t_0}^t \lVert \mathbf{b}(s) \rVert \, ds \Big| \Big) \exp \Big| \int_{t_0}^t \lVert A(s) \rVert \, ds \Big| . $$ {#eq:lvar-bound}
:::

::: proof
场$\mathbf{f}(t, \mathbf{x}) = A(t)\mathbf{x} + \mathbf{b}(t)$在$U = J \times \mathbb{R}^n$上连续。在紧区间$K \subset J$上，数$L = \max_K \lVert A \rVert$有限，且
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert = \lVert A(t)(\mathbf{x} - \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert \qquad (t \in K) . $$
所以$\mathbf{f}$对$\mathbf{x}$是局部利普希茨的，由@thm:exu-maximal可知，恰有一个极大解满足$\mathbf{x}(t_0) = \boldsymbol{\xi}$。每个解都是该极大解的限制。由于$\lVert \mathbf{f}(t, \mathbf{x}) \rVert \le \lVert \mathbf{b}(t) \rVert + \lVert A(t) \rVert \, \lVert \mathbf{x} \rVert$，场具有线性增长，而@prop:exu-linear-growth说明该极大解在整个$J$上存在。

对于上界，设 $t \ge t_0$。积分形式的方程给出
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\xi} \rVert + \int_{t_0}^t \lVert \mathbf{b}(s) \rVert \, ds + \int_{t_0}^t \lVert A(s) \rVert \, \lVert \mathbf{x}(s) \rVert \, ds . $$
前两项是$t$的增函数，因此@thm:dep-gronwall的后半部分得到@eq:lvar-bound。对于$t < t_0$，将相同论证应用于$\mathbf{y}(s) = \mathbf{x}(t_0 - s)$，从而解出包含$-A(t_0 - s)$和$-\mathbf{b}(t_0 - s)$的方程组。
:::

该定理对具有光滑系数的非线性方程不成立。方程$x' = x^2$与$x(0) = 1$的解为$1/(1 - t)$，它会使每一个有界区域在$t = 1$之前失效，尽管该场是多项式。线性系统无法做到这一点。其解只能在$J$的末端变得很大，此时$A$或$\mathbf{b}$可能变得很大。

另一个结果是，所有在$J$上的解集，对任意初始时刻都有相同的描述。每一个在$J$上的解，由其在$J$上任一点的值唯一确定，且在$J$上的每一个值都属于某个解。在下一节中，这将被表述为关于向量空间的命题。

## n阶方程

一个阶数为 $n$、在 $J$ 上具有连续系数 $p_0, \dots, p_{n-1}$ 和 $g$ 的线性方程是
$$ y^{(n)} + p_{n-1}(t) y^{(n-1)} + \dots + p_1(t) y' + p_0(t) y = g(t) . $$ {#eq:lvar-order-n}
令$\mathbf{x} = (y, y', \dots, y^{(n-1)})$，它就变成系统@eq:lvar-system。矩阵$A(t)$是伴随矩阵@eq:lsys-companion，其中$p_k(t)$代替$a_k$，且$\mathbf{b}(t) = (0, \dots, 0, g(t))$。函数$y$是@eq:lvar-order-n的解，当且仅当$\mathbf{x}$是该系统的解，因此@thm:lvar-global在$J$上对给定值$y(t_0), y'(t_0), \dots, y^{(n-1)}(t_0)$恰好给出一个解。

@eq:lvar-order-n的首项系数是$1$。方程$a(t) y'' + b(t) y' + c(t) y = 0$只有在除以$a(t)$之后才具有这种形式，且仅在$a$没有零点的区间内成立。$a$的零点将直线分割成若干区间，在每个区间上该定理都成立。在$a$的零点处，解可能变得无穷大。第六章研究这些奇点。

::: example ex:lvar-legendre (一阶勒让德方程)
方程$(1 - t^2) y'' - 2t y' + 2y = 0$的首项系数为$1 - t^2$，零点位于$\pm 1$。在$J = (-1, 1)$上它为
$$ y'' - \frac{2t}{1 - t^2} y' + \frac{2}{1 - t^2} y = 0 , $$
系数连续，且所有解在整个$(-1, 1)$上存在。一个解是$y = t$，它可延拓至$\mathbb{R}$。另一个解是
$$ Q_1(t) = \frac{t}{2} \ln \frac{1 + t}{1 - t} - 1 , $$
我们将在@sec:lvar-second-order中推导。由$L(t) = \frac12 \ln \frac{1 + t}{1 - t}$可得$L' = 1/(1 - t^2)$，直接计算可得
$$ (1 - t^2) Q_1'' - 2t Q_1' + 2 Q_1 = 1 + \frac{1 + t^2}{1 - t^2} - \frac{2t^2}{1 - t^2} - 2 = 0 . $$
如$t \to 1$，$Q_1(t) \to \infty$。所以解在整个区间$(-1, 1)$上存在，正如定理所述，且不会超出其终点。
:::

::: example ex:lvar-airy (阿伊里方程)
方程$y'' = t y$的@ex:foe-airy中的系数为$p_1 = 0$和$p_0 = -t$，在$\mathbb{R}$上连续。因此，每个解在整个$t \in \mathbb{R}$上都存在。以范数$\lVert (y, y') \rVert = \max(|y|, |y'|)$和$\lVert A(t) \rVert = \max(1, |t|)$表示的界@eq:lvar-bound给出$|y(t)| \le C e^{t^2/2}$对$|t| \ge 1$成立。艾里函数的真实增长类似于$e^{\frac23 t^{3/2}}$，要小得多。格隆瓦尔不等式的界往往远离真实情况，但足以排除爆炸。
:::

::: check chk:lvar-global
1. @thm:lvar-global适用于哪些区间上的$t y'' + y' + t y = 0$？
2. 为什么@thm:lvar-global的证明对$x' = x^2$不成立？
3. 使用@eq:lvar-bound来对$x' = (\sin t) x$的解以$x(0) = 1$为界，并与精确解进行比较。
:::
