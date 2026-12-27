---
title: 一切都可以从半角的正切得到
---

一个角的正弦和余弦由$\sin^2 x + \cos^2 x = 1$联系在一起。要从一个求另一个，就得开平方。在本节中，我们用一个数$t$同时表示它们，不用开平方。然后我们用这个数找出所有边长为整数的直角三角形。

## 用$t$的分数表示正弦和余弦

::: theorem thm:dha-t (由$t$求正弦和余弦)
设$x$是一个角，满足$\cos\frac{x}{2} \ne 0$，并设$t = \tan\frac{x}{2}$。那么
$$ \sin x = \frac{2t}{1 + t^2} , \qquad \cos x = \frac{1 - t^2}{1 + t^2} , $$ {#eq:dha-t}
如果还有$\cos x \ne 0$，那么$\tan x = \frac{2t}{1 - t^2}$。
:::

::: proof
令$b = \frac{x}{2}$。由@eq:dha-double，并且由于$\cos^2 b + \sin^2 b = 1$，
$$ \sin x = \frac{2\sin b \cos b}{\cos^2 b + \sin^2 b} , \qquad \cos x = \frac{\cos^2 b - \sin^2 b}{\cos^2 b + \sin^2 b} . $$
把每个分数的分子和分母都除以$\cos^2 b$，它不为0。于是$\frac{\sin b}{\cos b} = t$给出这两个公式。$\tan x$的公式是@eq:dha-tan-double，其中取$a = b$。
:::

这些都是**半角正切公式**。角度$x$与$\cos\frac{x}{2} = 0$是$\pi$的奇数倍，例如$\pi$和$-\pi$。对于其他角度，函数$x$的三个三角函数分子分母均为关于$t$的多项式。第12章利用这一点，将某些三角方程转化为关于$t$的方程。

::: example ex:dha-t-2 (从$t$到三个函数)
设 $\tan\frac{x}{2} = 2$。则
$$ \sin x = \frac{4}{5} , \qquad \cos x = \frac{1 - 4}{5} = -\frac35 , \qquad \tan x = \frac{4}{1 - 4} = -\frac43 . $$
不需要开平方，也不需要选择符号。
:::

::: pitfall pit:dha-lost-pi ($t$所缺的角)
$t = \tan\frac{x}{2}$的值对$x = \pi$不存在。因此，适用于$t$的方法无法求出方程的解$x = \pi$。例如，$\sin x + \cos x = -1$变为$2t + 1 - t^2 = -1 - t^2$，所以$t = -1$和$x = -\frac{\pi}{2}$。但$x = \pi$也是解。务必单独检验$x = \pi$。
:::

## 具有有理坐标的圆上的点

点$\left(\frac35, \frac45\right)$在单位圆上，因为$\frac{9}{25} + \frac{16}{25} = 1$。它的两个坐标都是分数。我们现在找出所有这样的点。思路在于@fig:dha-rational：画出经过点$A = (-1, 0)$且斜率为分数的直线。

::: figure fig:dha-rational {fig=s19-dha-rational width=0.7}
过$A = (-1, 0)$的直线，斜率分别为$t = \frac13$、$\frac12$和$\frac23$，与单位圆再次相交于坐标为分数的点。
:::

::: proposition prop:dha-rational-points (单位圆的有理点)
对于每一个有理数$t$，该点
$$ P_t = \left( \frac{1 - t^2}{1 + t^2} , \frac{2t}{1 + t^2} \right) $$
兰兰在单位圆上，且其坐标是有理数。单位圆上除$A = (-1, 0)$外，每一个具有有理坐标的点都是$P_t$，对应一个有理数$t$。
:::

::: proof
$P_t$的坐标是有理数的分数，因此是有理数。该点在圆上，因为$\left(1 - t^2\right)^2 + (2t)^2 = 1 + 2t^2 + t^4 = \left(1 + t^2\right)^2$。

现在设$(x, y)$为圆上坐标为有理数的点，且不同于$A$。则$x \ne -1$，因为$A$是具有$x = -1$的圆上的唯一一点。设$t = \frac{y}{x + 1}$为有理数。则$y = t(x + 1)$，且$x^2 + y^2 = 1$变为$x^2 + t^2(x + 1)^2 = 1$。将1移到左边并因式分解：
$$ (x + 1)\left( \left(1 + t^2\right)x - \left(1 - t^2\right) \right) = 0 . $$
第一个因数不为 0，所以 $x = \frac{1 - t^2}{1 + t^2}$，然后 $y = t(x + 1) = \frac{2t}{1 + t^2}$。因此 $(x, y) = P_t$。
:::

证明得到$t$作为直线$AP$的斜率。由@fig:dha-half可知，当$P$是角$x$的顶点时，该斜率为$\tan\frac{x}{2}$。设$x$是一个不是$\pi$的奇数倍的角。则@prop:dha-rational-points说明$\cos x$和$\sin x$均为有理数，当且仅当$\tan\frac{x}{2}$为有理数。这在圆上可读作@thm:dha-t。

## 勾股数

勾股数（@def:pyth-triple）是一组整数$a$、$b$、$c$，满足$a^2 + b^2 = c^2$。除以$c^2$：则$\left(\frac{a}{c}, \frac{b}{c}\right)$是单位圆上具有有理坐标的点。因此，勾股数与有理点是同一事物的两种表现形式。

::: example ex:dha-triples (分数产生的三元组)
设$m$和$n$为整数，且满足$0 < n < m$，取$t = \frac{n}{m}$。将$P_t$的两个坐标的分子和分母同时乘以$m^2$：
$$ P_t = \left( \frac{m^2 - n^2}{m^2 + n^2} , \frac{2mn}{m^2 + n^2} \right) , \qquad \text{so} \qquad \left(m^2 - n^2\right)^2 + (2mn)^2 = \left(m^2 + n^2\right)^2 . $$
所以$m^2 - n^2$、$2mn$、$m^2 + n^2$是勾股数，对每一个这样的$m$和$n$都成立：

| $m$, $n$ | 2, 1 | 3, 2 | 4, 1 | 4, 3 | 5, 2 | 5, 4 |
| --- | --- | --- | --- | --- | --- | --- |
| 三元组 | 3, 4, 5 | 5, 12, 13 | 15, 8, 17 | 7, 24, 25 | 21, 20, 29 | 9, 40, 41 |

这里出现了S12中的三元组8、15、17，其直角边顺序相反。
:::

每一组$a$、$b$、$c$都给出第一象限内的一个有理点$\left(\frac{a}{c}, \frac{b}{c}\right)$，由@prop:dha-rational-points，这个点是$P_t$，其中$t = \frac{n}{m}$是 0 与 1 之间的分数。所以每个三边都是整数的直角三角形，都与表中规则给出的三角形形状相同。对于边长为 3、4、5 的三角形，角$x$对边 4，得到$\tan\frac{x}{2} = \frac{4/5}{1 + 3/5} = \frac12$。

::: check chk:dha-tangent-half
1. 设 $\tan\frac{x}{2} = \frac13$。求 $\sin x$、$\cos x$ 和 $\tan x$。
2. 求$m = 6$和$n = 1$的三元组，并验证它。
3. 哪个$t$的值对应点$\left(\frac{5}{13}, \frac{12}{13}\right)$？
:::
