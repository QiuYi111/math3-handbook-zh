---
title: 练习
---

::: exercise exr:uni-list {level=1}
将单位根写成形式 $a + bi$，并在平面上绘制每组集合。

（a）六次单位根。（b）八次单位根。（c）带有条件$a \ge 0$和$b \ge 0$的十二次单位根。
:::

::: exercise exr:uni-powers {level=1}
设$n = 7$和$\omega = \cos\frac{2\pi}{7} + i\sin\frac{2\pi}{7}$。将每个数写成$\omega^k$的形式，其中$0 \le k \le 6$。

(a) $\omega^{15}$ (b) $\omega^{-3}$ (c) $\omega^{50}$ (d) $\overline{\omega^5}$ (e) $\omega^4\,\omega^6$
:::

::: exercise exr:uni-cube-roots {level=1}
求每个数的所有立方根。将（a）和（b）的根写成$a + bi$的形式，将（c）的根写成极坐标形式。

(a) $27$ (b) $-i$ (c) $1 + i$
:::

::: exercise exr:uni-square-roots {level=1}
用@ex:uni-square-root的方法，求形式为$a + bi$的平方根。

(a) $-3 - 4i$ (b) $8 - 6i$ (c) $2i$
:::

::: exercise exr:uni-is-root {level=1}
下列各数中，哪些是单位根？对于每个是单位根的数，给出满足$z^n = 1$的最小$n \ge 1$。

(a) $-1$ (b) $i$ (c) $\frac{1 + i}{\sqrt{2}}$ (d) $1 + i$ (e) $\frac{-1 + \sqrt{3}\,i}{2}$ (f) $\frac{1 + i}{2}$
:::

::: exercise exr:uni-quadratic {level=2}
解下列方程，并通过代入检验每个方程的一个解。

(a) $z^2 - (3 + i)\,z + (2 + 2i) = 0$ (b) $z^2 + iz + 2 = 0$
:::

::: exercise exr:uni-z6 {level=2}
解$z^6 + 7z^3 - 8 = 0$。将六个解都写成$a + bi$的形式。（先写出$u = z^3$。）
:::

::: exercise exr:uni-sum-cos7 {level=2}
证明 $\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7} = -\frac{1}{2}$。
:::

::: exercise exr:uni-power-sums {level=2}
设$\omega = \cos 60^\circ + i\sin 60^\circ$。计算下列各式，并说明理由：

(a) $1 + \omega^2 + \omega^4$ (b) $\omega + \omega^3 + \omega^5$ (c) $\sum_{k = 0}^{5} \omega^{3k}$ (d) $(1 + \omega)(1 + \omega^5)$
:::

::: exercise exr:uni-primitive-list {level=2}
对于$n = 6$、$n = 8$和$n = 10$，列出满足$0 \le k \le n - 1$的整数$k$，使得$\omega^k$是$n$次本原单位根。每种情况下有多少个本原根？将六次本原单位根写成$a + bi$的形式。
:::

::: exercise exr:uni-hexagon {level=2}
一个正六边形的中心为$2 + i$，一个顶点为$4 + i$。求其余五个顶点，用$a + bi$的形式表示，并给出精确值。
:::

::: exercise exr:uni-third-vertex {level=2}
设 $a = 1 + i$ 和 $b = 4 + 2i$。求满足条件的两个点 $c$，使得 $a$、$b$、$c$为等边三角形的三个顶点。
:::

::: exercise exr:uni-z4-real {level=2}
（a）解 $z^4 = -4$。

（b）展开 $(z - (1 + i))(z - (1 - i))$ 和 $(z + 1 - i)(z + 1 + i)$。证明两个结果的乘积为 $z^4 + 4$。因此 $z^4 + 4$ 是两个具有实系数的二次因式的乘积。
:::

::: exercise exr:uni-cos-sum-alpha {level=3}
设 $n \ge 2$，设 $\alpha$ 为一个实数。证明
$$ \sum_{k = 0}^{n - 1} \cos\left(\alpha + \frac{2\pi k}{n}\right) = 0 \quad\text{and}\quad \sum_{k = 0}^{n - 1} \sin\left(\alpha + \frac{2\pi k}{n}\right) = 0. $$
:::

::: exercise exr:uni-golden {level=3}
（a）在五次单位根构成的正五边形中，从$1$到$\omega^2$的对角线长度为$|1 - \omega^2|$。证明对角线长度与边长之比为$\frac{1 + \sqrt{5}}{2}$。

（b）推导出 $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$。
:::

::: exercise exr:uni-order-divides {level=3}
设$\zeta$为一个$n$次单位根，设$d$是满足$\zeta^d = 1$的最小整数$d \ge 1$。证明：$d$整除$n$，并且$\zeta$是$d$次本原单位根。用十二次单位根核对计数$12 = 1 + 1 + 2 + 2 + 2 + 4$（@fig:unity-primitive）。
:::

::: exercise exr:uni-circle-triangle {level=3}
设$a$、$b$、$c$都在单位圆上，且$a + b + c = 0$。证明三角形$abc$是等边三角形。
:::

::: exercise exr:uni-sum-squares {level=3}
设$n \ge 2$，并设$z$为单位圆上一点。证明：点$z$到$n$个顶点$1, \omega, \dots, \omega^{n - 1}$的距离平方和为$2n$。结果与$z$无关。
:::

::: exercise exr:uni-binomial {level=4 source=andreescu2005}
设 $n \ge 1$。证明
$$ \binom{n}{0} + \binom{n}{3} + \binom{n}{6} + \dots = \frac{1}{3}\left(2^n + 2\cos\frac{n\pi}{3}\right), $$
其中左边的求和遍历二项式系数$\binom{n}{k}$，下标$k$为3的倍数。
:::

::: exercise exr:uni-napoleon {level=4 source=coxeter1967}
在三角形的每条边上向外作一个等边三角形。证明这三个等边三角形的中心构成一个等边三角形。
:::

## 讨论一下

1. 有位朋友先写了$i = \sqrt{-1}$，然后写了$\sqrt{-1}\,\sqrt{-1} = \sqrt{1} = 1$。找出@pit:uni-root-sign中的错误，并商定一种表示负数平方根的方法。
2. 向一位朋友解释：为什么$n$次单位根是某个正多边形的顶点。请说明旋转角度$\omega$，不要使用正弦和余弦的公式。
3. 实数方程$x^n = 1$有一个或两个解，而复数方程$z^n = 1$有$n$个解。为什么$y = x^n - 1$的图像没有显示其余的解？什么样的图像能显示它们？
4. 探究：在圆上标出十二次单位根。对于每个从1到6的$m$，从$1$出发，把每个点与沿圆周前进$m$步后的点相连。对于哪个$m$，一条闭合路径会经过所有十二个点？与@prop:uni-primitive比较。
