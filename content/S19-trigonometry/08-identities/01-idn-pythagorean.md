---
title: 勾股恒等式
---

同一个数的正弦和余弦不是独立的。如果你知道其中一个，你就可以知道另一个，只是符号可能不同。在本节中，我们证明连接它们的方程，以及由此导出的两个方程。

## 正弦与余弦一起

::: theorem thm:idn-pythagorean (勾股恒等式)
对每一个实数 $t$，
$$ \sin^2 t + \cos^2 t = 1 . $$ {#eq:idn-pythagorean}
:::

::: proof
由@def:rad-trig可知，点$P(t) = (\cos t, \sin t)$位于单位圆上。因此，它到$O = (0, 0)$的距离为1。根据距离公式@eq:pyt-distance，
$$ 1 = OP(t) = \sqrt{(\cos t - 0)^2 + (\sin t - 0)^2} = \sqrt{\cos^2 t + \sin^2 t} . $$
两边平方。
:::

方程 @eq:idn-pythagorean 就是**勾股恒等式**。这个名字来自它的证明：距离公式是对图 @fig:idn-opening 中直角三角形的勾股定理，两条直角边为 $|\cos t|$ 和 $|\sin t|$，斜边为 1。当 $0 < t < \frac{\pi}{2}$ 时，它就是 @prop:rtt-basic 的 (c) 部分。现在它对所有实数都成立。用角度表示时，对任意角 $\theta$，它写成 $\sin^2\theta + \cos^2\theta = 1$。

::: example ex:idn-check (精确值验证)
当 $t = \frac{5\pi}{6}$ 时，$\sin t = \frac12$，$\cos t = -\frac{\sqrt3}{2}$。于是 $\sin^2 t + \cos^2 t = \frac14 + \frac34 = 1$。余弦的负号无关紧要，因为负数的平方是正的。
:::

恒等式的三种形式很有用：
$$ \sin^2 t = 1 - \cos^2 t, \qquad \cos^2 t = 1 - \sin^2 t, \qquad (1 - \cos t)(1 + \cos t) = \sin^2 t . $$
第三种形式用的是平方差公式 @thm:sp-difference-squares：$(1 - \cos t)(1 + \cos t) = 1 - \cos^2 t$。

## 正切

将恒等式除以$\cos^2 t$。在$\cos t \ne 0$成立时可以这样做，即当$\tan t$有定义时。

::: corollary cor:idn-tangent (正切与余弦)
对每一个实数$t$，满足$\cos t \ne 0$，
$$ 1 + \tan^2 t = \frac{1}{\cos^2 t} . $$ {#eq:idn-tangent}
:::

::: proof
将@eq:idn-pythagorean两边除以$\cos^2 t$：
$$ \frac{\sin^2 t}{\cos^2 t} + 1 = \frac{1}{\cos^2 t} . $$
第一项是 $\left(\frac{\sin t}{\cos t}\right)^2 = \tan^2 t$。
:::

所以正切大时余弦小。例如，$\tan t = 3$ 给出 $\cos^2 t = \frac{1}{10}$ 和 $|\cos t| = \frac{1}{\sqrt{10}} \approx 0.316$。同样地，当 $\sin t \ne 0$ 时除以 $\sin^2 t$，得到
$$ \frac{1}{\tan^2 t} + 1 = \frac{1}{\sin^2 t} \quad \text{where } \sin t \ne 0 \text{ and } \cos t \ne 0 . $$

## 圆上的每一个点

勾股恒等式说明点$(\cos t, \sin t)$位于单位圆上。反过来也成立：单位圆上的每一个点都有这种形式。

::: proposition prop:idn-converse (两个数的平方和为1)
设 $a$ 和 $b$ 是满足 $a^2 + b^2 = 1$ 的数。则存在数 $t$，使 $\cos t = a$ 且 $\sin t = b$。在 $0 \le t < 2\pi$ 中这样的 $t$ 恰好有一个。
:::

::: proof
点$Q = (a, b)$到$O$的距离为$\sqrt{a^2 + b^2} = 1$，因此它位于单位圆上。设$t$为从$(1, 0)$到$Q$沿逆时针方向的弧长。则$0 \le t < 2\pi$且$P(t) = Q$，所以$\cos t = a$且$\sin t = b$。$[0, 2\pi)$中的两个数在圆上的对应点不同，因为它们不共终边。因此$t$在此区间内是唯一的。
:::

例如，$\left(\frac35\right)^2 + \left(\frac45\right)^2 = 1$。所以存在数 $t$，使 $\cos t = \frac35$ 且 $\sin t = \frac45$。它位于 0 与 $\frac{\pi}{2}$ 之间，计算器给出 $t \approx 0.927$。每组勾股数 $a^2 + b^2 = c^2$ 都给出这样的点 $\left(\frac{a}{c}, \frac{b}{c}\right)$。

::: example ex:idn-sum-abs (一个下界)
证明对每一个$t$都成立$|\sin t| + |\cos t| \ge 1$。

两边均为非负数，因此只需比较它们的平方。由@eq:idn-pythagorean，
$$ \big(|\sin t| + |\cos t|\big)^2 = \sin^2 t + 2|\sin t \cos t| + \cos^2 t = 1 + 2|\sin t\cos t| \ge 1 . $$
等号成立当且仅当 $\sin t = 0$ 或 $\cos t = 0$，也就是 $\frac{\pi}{2}$ 的整数倍处。
:::

::: check chk:idn-pythagorean
1. 用精确值验证$t = \frac{4\pi}{3}$的勾股恒等式。
2. 求当$\tan t = \frac12$时的$\cos^2 t$。
3. 是否存在一个数 $t$，具有 $\sin t = 0.6$ 和 $\cos t = 0.7$？请说明理由。
:::
