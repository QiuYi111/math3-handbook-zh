---
title: 正弦和余弦
---

中学里，$\sin x$是直角三角形两条边的比，那个角是$x$，而角的大小用单位圆上一段弧的长度来度量。这里的每一步都用到了本书尚未建立起来的几何知识：曲线的长度需要把第10章的积分用到曲线上，这要等到 N2。所以我们像定义$\exp$那样，用级数定义正弦和余弦，由级数证明它们的法则，最后在第6节再与圆相遇。

::: definition def:sin (正弦)
**正弦**是函数$\sin : \mathbb{R} \to \mathbb{R}$，定义为
$$ \sin x = \sum_{k=0}^\infty \frac{(-1)^k x^{2k+1}}{(2k + 1)!} = x - \frac{x^3}{6} + \frac{x^5}{120} - \frac{x^7}{5040} + \cdots . $$ {#eq:elem-sin-series}
:::

::: definition def:cos (余弦)
**余弦**是函数$\cos : \mathbb{R} \to \mathbb{R}$，定义为
$$ \cos x = \sum_{k=0}^\infty \frac{(-1)^k x^{2k}}{(2k)!} = 1 - \frac{x^2}{2} + \frac{x^4}{24} - \frac{x^6}{720} + \cdots . $$ {#eq:elem-cos-series}
:::

这两个级数对每个$x$都绝对收敛：它们的项在符号上就是$\exp |x|$的级数的项，所以@thm:comparison-test适用。正弦只有奇次幂，所以$\sin(-x) = -\sin x$；余弦只有偶次幂，所以$\cos(-x) = \cos x$。在0处，$\sin 0 = 0$，$\cos 0 = 1$。$\exp$的级数分成偶次项和奇次项，配上交替的符号后，就分别成为$\cos$和$\sin$的级数。在复数的范围内（本卷不使用复数），这就成为欧拉公式$e^{ix} = \cos x + i \sin x$；本章的注释有更多说明。

## 导数

::: theorem thm:sin-cos-derivatives (正弦和余弦的导数)
$\sin$和$\cos$在$\mathbb{R}$上可导，且
$$ \sin' = \cos , \qquad \cos' = -\sin . $$
:::

::: proof
两者都是收敛半径为无穷大的幂级数。由@thm:power-series-differentiable，我们可以逐项求导。$(-1)^k x^{2k+1}/(2k + 1)!$这一项的导数是$(-1)^k x^{2k}/(2k)!$，即余弦级数中的项。$(-1)^k x^{2k}/(2k)!$这一项的导数在$k = 0$时为0；在$k \ge 1$时为
$$ \frac{(-1)^k x^{2k-1}}{(2k - 1)!} = -\frac{(-1)^{k-1} x^{2(k-1)+1}}{(2(k - 1) + 1)!} , $$
即正弦级数中编号为$k - 1$的项的相反数。
:::

::: lean thm:sin-cos-derivatives
:::

所以$\sin'' = -\sin$，$\cos'' = -\cos$。这两个函数都满足方程$y'' + y = 0$。第17章证明，这个方程的每个解都是$a \cos + b \sin$，并且$\sin$和$\cos$分别是满足初值条件$y(0) = 0, y'(0) = 1$和$y(0) = 1, y'(0) = 0$的解。

下一个证明的方法值得学习。要证明两个表达式相等，只需证明它们的差的导数为0，并且在某一点处为0。

::: proposition prop:sin-sq-add-cos-sq (正弦和余弦的勾股定理)
对每个实数$x$，$\sin^2 x + \cos^2 x = 1$。特别地，$|\sin x| \le 1$和$|\cos x| \le 1$。
:::

::: proof
设$f = \sin^2 + \cos^2$。由@thm:sin-cos-derivatives和乘积法则，$f' = 2 \sin \cos + 2 \cos \cdot (-\sin) = 0$。由@prop:zero-derivative-constant，$f$是常数，且$f(0) = 0 + 1 = 1$。
:::

从级数中很难看出界$|\sin x| \le 1$。当$x = 10$时，各项先增大到$10^9/9! = 2756$，然后才减小，并相互抵消到$\sin 10 = -0.544$。

## 和角公式

::: proposition prop:elem-addition (和角公式)
对所有实数$x$和$y$，
$$ \sin(x + y) = \sin x \cos y + \cos x \sin y , \qquad \cos(x + y) = \cos x \cos y - \sin x \sin y . $$ {#eq:elem-addition}
:::

::: proof
固定$y$，令
$$ f(x) = \sin(x + y) - \sin x \cos y - \cos x \sin y , \qquad g(x) = \cos(x + y) - \cos x \cos y + \sin x \sin y . $$
由@thm:sin-cos-derivatives和链式法则，$f' = g$，$g' = -f$。所以$(f^2 + g^2)' = 2 f g - 2 g f = 0$，$f^2 + g^2$是常数。在$x = 0$处，有$f(0) = \sin y - \sin y = 0$和$g(0) = \cos y - \cos y = 0$。因此$f^2 + g^2 = 0$处处成立，于是$f = g = 0$。
:::

取$y = x$，得到倍角公式$\sin 2x = 2 \sin x \cos x$和$\cos 2x = \cos^2 x - \sin^2 x = 1 - 2 \sin^2 x$。用$-y$代替$y$，得到$\cos(x - y) = \cos x \cos y + \sin x \sin y$。@exr:elem-addition-series要求直接用级数给出@eq:elem-addition的第二个证明，方法是用柯西乘积，就像对$\exp$所做的那样。

## 用级数计算

当$|x| \le 2$时，两个级数的项从第二项起绝对值递减，因为相邻两项之比的绝对值最多为$x^2/6 \le \tfrac23$。所以@thm:alternating-series-test把值夹在任意两个相邻的部分和之间。例如$0 \le x \le 2$时，
$$ 1 - \frac{x^2}{2} \le \cos x \le 1 - \frac{x^2}{2} + \frac{x^4}{24} , \qquad x - \frac{x^3}{6} \le \sin x \le x . $$ {#eq:elem-sin-cos-bounds}
这些界限是下一节的工具。在$x = 1$处，它们给出$0.5 \le \cos 1 \le 0.5417$；真实值为$\cos 1 = 0.540302$。更多项能得到更多有效数字：$\cos 1$的前$x^6$项和前$x^8$项和分别为$0.5402778$和$0.5403026$。

::: check chk:elem-sin-cos
1. 求$\sin^2 x$和$\cos(x^2)$的导数。
2. 用@eq:elem-sin-cos-bounds标出$\sin \tfrac12$的上界和下界。
3. 由@eq:elem-addition和@prop:sin-sq-add-cos-sq证明$\cos 2x = 2 \cos^2 x - 1$。
:::
