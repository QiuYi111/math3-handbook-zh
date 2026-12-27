---
title: 弹簧的方程
---

一个质量$m$悬挂在弹簧上。设$y(x)$为在时刻$x$时物体相对于平衡位置的位移。弹簧对它产生恢复力$-\kappa y$，其中$\kappa > 0$表示弹簧的刚度，因此牛顿定律给出$m y'' = -\kappa y$。以单位使得$m = \kappa = 1$为1时，该式变为
$$ y'' + y = 0 . $$ {#eq:ode-oscillator}
这个方程是二阶的。一个解需要两个初始数值，即位置$y(0)$和速度$y'(0)$。由@thm:sin-cos-derivatives、$\sin'' = -\sin$和$\cos'' = -\cos$可知，所以$a \cos x + b \sin x$是@eq:ode-oscillator在所有实数$a$和$b$上的解。不存在其他解。

::: theorem thm:sin-cos-ode (y'' + y = 0 的解)
设$y : \mathbb{R} \to \mathbb{R}$在$\mathbb{R}$上二阶可导，且$y'' + y = 0$成立。则
$$ y(x) = a \cos x + b \sin x, \qquad a = y(0), \quad b = y'(0) . $$
对于给定的$y(0)$和$y'(0)$，该方程在$\mathbb{R}$上恰好有一个解。
:::

::: proof
设 $z = y - a \cos - b \sin$。则 $z'' + z = 0$、$z(0) = y(0) - a = 0$ 和 $z'(0) = y'(0) - b = 0$。设 $E = z^2 + (z')^2$。则
$$ E' = 2 z z' + 2 z' z'' = 2 z' (z + z'') = 0 , $$
所以$E$由@prop:zero-derivative-constant及$E = E(0) = 0$可知为常数，且平方和为0当且仅当两者皆为0，因此$z = 0$与$y = a \cos + b \sin$。
:::

::: lean thm:sin-cos-ode
:::

证明中的函数$E$是弹簧的能。对每个解$y$，和$y^2 + (y')^2$为常数：弹簧的能加上运动的能保持不变。因此点$(y(x), y'(x))$绕原点作圆周运动，如@fig:ode-harmonic-oscillator所示。

::: figure fig:ode-harmonic-oscillator {fig=n1-harmonic-oscillator width=0.5}
平面上的坐标取为$(y, y')$时，$y'' + y = 0$的解。每个解都沿以原点为圆心、半径为$\sqrt{a^2 + b^2}$的圆顺时针运动，转一圈需要时间$2\pi$。标出的点表示满足$y(0) = 1$、$y'(0) = 0$（即$\cos$）的解在时刻$x = k\pi/4$的位置。
:::

该定理给出了正弦和余弦的第三个描述，继第一章十六节中的级数与圆之后。正弦是唯一具有$y'' = -y$、$y(0) = 0$和$y'(0) = 1$的函数，余弦是唯一具有$y'' = -y$、$y(0) = 1$和$y'(0) = 0$的函数。唯一性也证明了恒等式。固定$c$，令$y(x) = \sin(x + c)$。则$y'' + y = 0$、$y(0) = \sin c$和$y'(0) = \cos c$，因此由@thm:sin-cos-ode。
$$ \sin(x + c) = \sin c \cos x + \cos c \sin x . $$
这是@prop:elem-addition的加法公式，用了新的证明。

每个解都可以写成 $a \cos x + b \sin x = R \cos(x - \varphi)$，其中 $R = \sqrt{a^2 + b^2}$是振幅，相位 $\varphi$满足 $\cos \varphi = a/R$、$\sin \varphi = b/R$。余弦的和角公式说明了这一点。所有解的周期都是 $2\pi$。对于质量为 $m$、刚度为 $\kappa$的弹簧，方程 $my'' + \kappa y = 0$的解是 $a\cos \omega x + b \sin \omega x$，其形式为 $\omega = \sqrt{\kappa/m}$（@exr:ode-oscillator），因此周期是 $2\pi\sqrt{m/\kappa}$。质量越大，摆动越慢；弹簧越硬，摆动越快。

::: check chk:ode-oscillator
1. 用 $y(0) = 2$ 和 $y'(0) = -1$ 解 $y'' + y = 0$。
2. 将$\cos x + \sin x$写成$R \cos(x - \varphi)$的形式。
3. 证明$\sin 2x$不能解$y'' + y = 0$。它能解哪种形式为$y'' + cy = 0$的方程？
:::
