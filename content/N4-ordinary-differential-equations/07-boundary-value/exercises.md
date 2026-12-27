---
title: 练习
---

::: exercise exr:bvp-simple {level=1}
1. 解$[0, 1]$上的$y'' = 1$，满足$y(0) = y(1) = 0$，并将答案与@ex:bvp-green-tent对照。
2. 解$[0, 1]$上的$y'' = 1$，满足$y(0) = 0$和$y'(1) = 0$。
3. 证明：当$y'(0) = y'(1) = 0$时，$y'' = 1$无解；并用@thm:bvp-alternative解释。
:::

::: exercise exr:bvp-which {level=1}
对每个问题，判断它没有解、有唯一解还是有无穷多个解，并求出解。

1. $y'' + y = 0$定义在$[0, \pi]$上，满足$y(0) = 0$和$y'(\pi) = 1$。
2. $y'' + y = 0$定义在$[0, \pi]$上，满足$y'(0) = 0$和$y'(\pi) = 1$。
3. $y'' + y = 0$定义在$[0, \frac{\pi}{2}]$上，满足$y(0) = 1$和$y(\frac{\pi}{2}) = 0$。
4. $y'' + 4y = 0$定义在$[0, \pi]$上，满足$y(0) = y(\pi) = 0$。
:::

::: exercise exr:bvp-neumann {level=1}
考虑$[0, \pi]$上的$-y'' = \lambda y$，满足$y'(0) = y'(\pi) = 0$。

1. 对于$\lambda = -\mu^2 < 0$，用$\cosh$和$\sinh$写出解，并直接说明只有$y = 0$满足条件。
2. 求特征值和特征函数，并与@prop:bvp-dirichlet-eigen比较。
:::

::: exercise exr:bvp-cable {level=1}
1. 证明：对任意$t_0$和$c$，$y = \frac1k \cosh\big( k (t - t_0) \big) + c$都满足悬挂缆索的方程$y'' = k \sqrt{1 + y'^2}$。
2. 求满足$k = 1$、通过点$(-1, 2)$和$(1, 2)$的悬链线，以及它的最低点。
3. 现在两根杆子的高度不同：$y(-1) = 0$和$y(1) = 1$，但仍有$k = 1$。写出关于$t_0$和$c$的两个方程，并数值求解。
:::

::: exercise exr:bvp-green-mixed {level=2}
考虑$[0, 1]$上的$-y'' = g$，满足$y(0) = 0$和$y'(1) = 0$。

1. 证明齐次问题只有零解$0$。
2. 按@thm:bvp-green求$u$和$v$，并证明$-y''$在这些条件下的格林函数是$G(t, s) = \min(t, s)$。
3. 用它解$g = 1$的问题，并将答案与@exr:bvp-simple对照。
:::

::: exercise exr:bvp-green-helmholtz {level=2}
考虑$[0, 1]$上的$-y'' + y = g$，满足$y(0) = y(1) = 0$。

1. 证明它的格林函数为
$$ G(t, s) = \frac{\sinh\big( \min(t, s) \big) \, \sinh\big( 1 - \max(t, s) \big)}{\sinh 1} . $$
2. 验证$G \ge 0$，这正是@prop:bvp-green-sign所预测的；并验证$G$是对称的。
3. 取$g = 1$求解，并说明解为$1 - \frac{\cosh(t - \frac12)}{\cosh \frac12}$。
:::

::: exercise exr:bvp-shooting-linear {level=2}
考虑$[0, 1]$上的$y'' = -y + t$，满足$y(0) = 0$和$y(1) = 2$。

1. 求$y(t; m)$的闭式表达式，以及@eq:bvp-miss中的函数$F(m)$。
2. 说明解的斜率为$m = 1 + \frac{1}{\sin 1} = 2.18840$。
3. 从$m_0 = 0$和$m_1 = 1$做一次割线步，并用@prop:bvp-shooting说明为什么它给出精确的斜率。
:::

::: exercise exr:bvp-tridiagonal-small {level=2}
考虑$[0, 1]$上的$-y'' = t$，满足$y(0) = y(1) = 0$；并用取$h = \frac14$的网格。

1. 写出三个方程@eq:bvp-scheme，用@alg:bvp-tridiagonal手算求解。给出主元$m_1$、$m_2$、$m_3$。
2. 求出精确解，说明计算出的值在网格点上恰好精确。用@thm:bvp-finite-difference的证明来解释这一点。
:::

::: exercise exr:bvp-solvability {level=2}
考虑$[0, \pi]$上的$y'' + y = g$，满足$y(0) = y(\pi) = 0$。

1. 对于$g = \sin 2t$，验证@prop:bvp-solvability的条件，并证明解为$-\frac13 \sin 2t + c \sin t$。
2. 对于$g = \sin t$，证明无解。
3. 对于$g = t - \frac{\pi}{2}$，判断是否有解；如有，求出一个解。
:::

::: exercise exr:bvp-compute {level=2 compute=true}
1. 用自己编写的龙格-库塔求解器编写程序@alg:bvp-shooting，或使用 Go 程序包`bvp`。对$y'' = \frac32 y^2$、$y(0) = 4$和$y(1) = 1$，计算函数$F(m)$在$m$从$-50$到$0$之间、以$1$为步长各点的值，找出符号变化的位置，并求出两个斜率至$8$位数字。将第一个结果与精确解$4/(1 + t)^2$对照。
2. 解$[0, 1]$上的$-y'' + y = 1$，满足$y(0) = y(1) = 0$；用@alg:bvp-tridiagonal求解，取$n = 10, 20, 40, 80$。与@exr:bvp-green-helmholtz的精确解比较，验证当$n$加倍时，误差约下降$4$，且始终低于@thm:bvp-finite-difference中的界。
3. 用打靶法解同一个问题，并在$t = \frac12$处比较两种方法。
:::

::: exercise exr:bvp-lean {level=2 lean=true}
在$t = \frac12$处，@eq:bvp-green-tent中的帐篷函数$G_0(\frac12, s)$在$s \le \frac12$时等于$\frac{s}{2}$，在$s \ge \frac12$时等于$\frac{1 - s}{2}$；而边界值为零的$-y'' = 1$的解在这一点满足$y(\frac12) = \frac18$。在 Lean 中证明：
$$ \int_0^{1/2} \frac{s}{2} \, ds + \int_{1/2}^1 \frac{1 - s}{2} \, ds = \frac18 , $$
其中积分用`intervalIntegral`表示。
:::

::: lean exr:bvp-lean
:::

::: exercise exr:bvp-periodic {level=3}
考虑$[0, 2\pi]$上的$y'' + y = g$，满足周期条件$y(0) = y(2\pi)$、$y'(0) = y'(2\pi)$。

1. 证明齐次问题的解空间维数为$2$。
2. 证明该问题有解当且仅当$\int_0^{2\pi} g(t) \cos t \, dt = 0$且$\int_0^{2\pi} g(t) \sin t \, dt = 0$。要用到满足$y_p(0) = y_p'(0) = 0$的解$y_p(t) = \int_0^t \sin(t - s) g(s) \, ds$。
3. 求$g = \cos 2t$时的所有解。
:::

::: exercise exr:bvp-maximum-q {level=3}
1. 证明$y = \sin t$在$q = 1$时于$[0, \pi]$上满足$y'' + q y \ge 0$，并且有内部极大值，因此@thm:bvp-maximum不能推广到$q > 0$的情形。
2. 设$\omega = \frac32$。证明：$y = \frac{1}{\omega^2} \Big( \frac{\cos\big( \omega (t - \frac{\pi}{2}) \big)}{\cos \frac{\omega \pi}{2}} - 1 \Big)$在$[0, \pi]$上满足$-y'' - \omega^2 y = 1$和$y(0) = y(\pi) = 0$，并且$y(\frac{\pi}{2}) < 0$。
3. @prop:bvp-green-sign的证明中，哪一步对$q = -\omega^2$不成立？
:::

::: exercise exr:bvp-monotone {level=3}
设$f$在$[a, b] \times \mathbb{R}$上连续，并且对每个固定的$t$，关于$y$单调不减。

1. 证明：对于$y(a) = \alpha$、$y(b) = \beta$，$y'' = f(t, y)$在任意区间$[a, b]$上至多有一个解。
2. 把这一结论应用于$y'' = y^3$和$y'' = 2 \arctan y$。
3. @fig:bvp-opening中的方程$y'' = \frac32 y^2$有两个解，它们的边界值相同。指出第一部分论证在这两个解上失效的地方。
:::

::: exercise exr:bvp-green-trace {level=3}
设$G_0$为@eq:bvp-green-tent中的核函数。

1. 计算$\int_0^1 G_0(t, t) \, dt$。
2. 利用@eq:bvp-green-eigen证明$s \mapsto G_0(t, s)$的正弦系数为$\frac{2 \sin n\pi t}{n^2 \pi^2}$。
3. 如第8章所证明，假设$G_0(t, s) = \sum_{n \ge 1} \frac{2 \sin (n\pi t) \sin (n\pi s)}{n^2 \pi^2}$，且该级数在正方形上一致收敛。令$s = t$，两边积分，并得出$\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$。
:::

::: exercise exr:bvp-fourier-tent {level=3}
1. 用两次分部积分，求出@ex:bvp-sine-series的系数$b_n$。
2. 如第8章所证明，假设$t(1 - t)$的正弦级数收敛于$t(1 - t)$。令$t = \frac12$，并证明
$$ 1 - \frac{1}{3^3} + \frac{1}{5^3} - \frac{1}{7^3} + \cdots = \frac{\pi^3}{32} . $$
3. 计算这个级数前$10$项的和，并与$\frac{\pi^3}{32}$比较。
:::

::: exercise exr:bvp-green-paper {level=4 source=green1828}
格林1828年的论文@green1828解决了如下问题：给定闭合曲面上的值$\bar V$时，求函数$V$在该曲面内部的势$V$。在第5条中，他引入一个函数$U$，它在曲面上为零，并在内部一点$p$附近表现为$1/r$，其中$r$是到$p$的距离。他在$p$处得到$V$，它是$\bar V$与$U$的法向导数之积在曲面上的积分。

1. 阅读第5条，并用一个与大地相连的导体以及位于$p$的单位电荷，解释$U$是什么。
2. 在一维情形下，设$-y'' = g$在$[0, 1]$上满足$y(0) = \alpha$，$y(1) = \beta$。将拉格朗日恒等式@eq:bvp-lagrange分别在$[0, s]$和$[s, 1]$上积分，取$z = G_0(\cdot, s)$，并证明
$$ y(s) = \int_0^1 G_0(t, s) \, g(t) \, dt + \alpha \, \partial_t G_0(0, s) - \beta \, \partial_t G_0(1, s) = \int_0^1 G_0(t, s) \, g(t) \, dt + \alpha (1 - s) + \beta s . $$
3. 匹配这个公式中的各个部分与格林公式中的对应部分：哪个对象扮演了$U$的角色，哪个对象扮演了其在表面上的法向导数的角色？
:::

::: exercise exr:bvp-bratu-paper {level=4 source=bratu1914}
兰兰在[@bratu1914]书的第27至31节中，采用皮卡方法处理问题@eq:bvp-bratu。

1. 证明当$\theta = \sqrt{2\lambda} \cosh \frac{\theta}{4}$成立时，@eq:bvp-bratu-solution是$u'' + \lambda e^u = 0$满足$u(0) = u(1) = 0$的解。
2. 证明当$x \tanh x = 1$且$x = \frac{\theta}{4}$时，直线与曲线相切。数值求解这个方程，并证明$\lambda_c = 3.5138$。
3. 兰兰指出，当$\lambda$小于$(1.8745 \ldots)^2 / b^2$时，在长度为$b$的区间上有两个解：恰好等于该值时有其中一个解，大于该值时没有解。与$b = 1$的第二部分比较，并通过变量替换$t = b \tau$解释因子$1/b^2$。
4. 用有限差分法和牛顿法求解$\lambda = 1$，分别从起始值$y = 0$和$y = 4 \sin \pi t$出发，将$u(\frac12)$与@sec:bvp-nonlinear的表格进行比较。
:::
