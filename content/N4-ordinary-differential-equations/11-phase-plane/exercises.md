---
title: 练习
---

::: exercise exr:phpl-nullclines-three {level=1}
对每个系统找出零线和平衡点，并说明零线将平面或象限划分出的各个区域中$x'$和$y'$的符号。

1. $x' = x - y$, $y' = 1 - x^2$.
2. $x' = y$, $y' = -x - y$.
3. $x' = x (1 - x - y)$，$y' = y (x - \frac12)$在闭象限$x, y \ge 0$上。
:::

::: exercise exr:phpl-pendulum-energy {level=1}
考虑单摆 $x'' + \sin x = 0$。

1. 证明 $E = \frac12 y^2 - \cos x$ 与 $y = x'$ 沿每条解均为常数。
2. 单摆从最低点$x(0) = 0$出发，初速度为$y(0) = 1$。它能摆多高？
3. 在最低点出发的速度$y(0)$为多大时，单摆能越过最高点？$E$的哪个能级包含分界线？
:::

::: exercise exr:phpl-saddle-index {level=1}
设$\gamma(s) = (\cos 2\pi s, \sin 2\pi s)$为单位圆。

1. 为$\mathbf{f}(x, y) = (x, -y)$计算$I_{\mathbf{f}}(\gamma)$的值，使用@def:phpl-index-curve，并写出$\mathbf{f} \circ \gamma$的一个连续角。
2. 对$\mathbf{f}(x, y) = (y, x)$做同样的计算。这是一个鞍点，它的分界线是两条对角线。
3. 将两个结果与@prop:phpl-index-types进行比较。
:::

::: exercise exr:phpl-duffing-hand {level=2}
考虑无阻尼的杜芬方程$x'' = x - x^3$，写成系统$x' = y$、$y' = x - x^3$。

1. 求势能$V$，平衡点及其类型，并绘制函数$V$的图像。
2. 仿照@fig:phpl-potential，根据能量的等值线手动画出相图。哪些轨道构成“8”字形？它们在哪里与$x$轴相交？
3. 描述$E < 0$时和$E > 0$时的轨道，以及球在这些轨道上的运动。
4. 用程序绘制相图，例如使用Go语言包`phase`中的`Portrait`，并进行比较。然后加入@eq:phpl-duffing中的阻尼，再与@fig:phpl-duffing比较。
:::

::: exercise exr:phpl-lv-averages {level=2}
考虑$x' = x(4 - 2y)$，$y' = y(-3 + x)$。

1. 求开象限中的平衡点$\mathbf{p}$，以及@eq:phpl-lv-integral的首个积分$H$。
2. 求$x$和$y$在每个周期上的平均值，并解释它们为什么不依赖于所选的周期。
3. 求$\mathbf{p}$处的雅可比矩阵及其特征值，并估算小闭合轨道的周期。
4. 证明$x'/x$在一个周期上的平均值为$0$，并利用这次结果给出$y$的平均值的第二种证明。
:::

::: exercise exr:phpl-dulac-find {level=2}
考虑$x' = y$，$y' = -x - y + x^2 + y^2$。

1. 计算该向量场的散度。为什么@thm:phpl-dulac与$B = 1$不能排除闭合轨道？
2. 尝试取$B = e^{kx}$，并求出$k$，使$\operatorname{div}(B \mathbf{f})$在整个平面上同号。
3. 说明该系统没有闭合轨道，并验证平衡点分别为稳定焦点和鞍点。
:::

::: exercise exr:phpl-small-period {level=2}
设$V$是一个在$0$处取极小值的势能，$T$是$x'' = -V'(x)$经过$(a, 0)$的轨道的周期，由@eq:phpl-period给出。

1. 对于$V(x) = \frac12 \omega^2 x^2$，证明$T = 2\pi / \omega$对每一个振幅$a > 0$成立。
2. 对于$V(x) = \frac14 x^4$，用代换$x = a u$证明$T = \frac{4\sqrt2}{a} \int_0^1 \frac{du}{\sqrt{1 - u^4}}$。小振动的周期会怎样变化？
3. 设$V$为$C^3$类函数，满足$V'(0) = 0$和$V''(0) = \omega^2 > 0$，证明当$a \to 0$时$T \to 2\pi/\omega$。为什么这与第2部分不矛盾？
:::

::: exercise exr:phpl-index-higher {level=2}
计算每个场在平衡点$\mathbf{0}$处的索引，其中场用$z = x + iy$表示。

1. $\mathbf{f}(z) = \bar z^2$，即 $(x^2 - y^2, -2xy)$。
2. 对整数$n \ge 1$，考虑$\mathbf{f}(z) = z^n$和$\mathbf{f}(z) = \bar z^n$。
3. $\mathbf{f}(x, y) = (x^2, -y)$。画出$\mathbf{0}$附近的向量场。
4. 为什么这些情况都不违背@prop:phpl-index-types？
:::

::: exercise exr:phpl-lienard {level=2}
考虑$x'' + g(x) x' + x = 0$，其中$g$是$C^1$类函数，写成系统$x' = y$、$y' = -x - g(x) y$。

1. 证明：当$g > 0$处处成立时，不存在闭合轨道。
2. 雷利方程$x'' - (1 - x'^2) x' + x = 0$可写成系统$x' = y$、$y' = -x + y - y^3$。证明闭合轨道必须包围$\mathbf{0}$，且不能位于带状区域$|y| < 1/\sqrt3$中。
3. 证明范德波尔方程与雷利方程有联系：若$x$是雷利方程的解，则$u = \sqrt3 \, x'$是$u'' - (1 - u^2) u' + u = 0$的解。
:::

::: exercise exr:phpl-compute {level=2 compute=true}
用程序画出你自选的一个平面系统的相图，以及它的零倾线和分界线：你可以用@alg:phpl-portrait自己编写龙格-库塔求解器，也可以使用Go语言包`phase`。一个不错的起点是阻尼摆$x' = y$、$y' = -\sin x - \frac12 y$，在$[-2\pi, 2\pi] \times [-3.5, 3.5]$上。

1. 求平衡点、其雅可比矩阵及其类型。
2. 画出零倾线，从网格出发画出轨道，并画出每个鞍点的四条分界线，它们从鞍点出发，沿特征向量方向随时间向前和向后追踪。
3. 用`Index`和`Circle`检验每个平衡点周围小圆的索引。
4. 对于阻尼摆，求最小速度$y_0$，使从位置$(0, y_0)$出发的摆能越过最高点。
:::

::: exercise exr:phpl-lean {level=2 lean=true}
用`HasDerivAt`和`ring`在Lean中证明，单摆的能量$H(x, y) = \frac12 y^2 - \cos x$沿每个解$x' = y$、$y' = -\sin x$的导数为$0$。推得它在定义于$\mathbb{R}$的每个解上为常数。
:::

::: lean exr:phpl-lean
:::

::: exercise exr:phpl-lv-logistic {level=3}
考虑带逻辑增长项的捕食模型：$x' = x(a - e x - b y)$，$y' = y(-c + d x)$，其中$a, b, c, d, e > 0$且$a d > c e$。

1. 证明该系统在开象限$Q$中恰好有一个平衡点$\mathbf{p} = (x^*, y^*)$。
2. 设$H(x, y) = d(x - x^* \log x) + b(y - y^* \log y)$。证明在每个位于$Q$中的解上，$\frac{d}{dt} H(x(t), y(t)) = -d e (x - x^*)^2$成立。
3. 证明每个从$Q$出发的解始终留在$Q$的某个紧子集内，并对所有$t \ge 0$存在。
4. 用第2部分证明：$Q$中不存在闭合轨道，而无需使用@thm:phpl-dulac。
:::

::: exercise exr:phpl-fta {level=3}
设$p(z) = z^n + a_{n-1} z^{n-1} + \dots + a_0$为复系数多项式，且$n \ge 1$，把它看作$\mathbb{R}^2 = \mathbb{C}$上的向量场。

1. 证明当$R > 1 + |a_0| + \dots + |a_{n-1}|$时，在圆$|z| = R$上$|p(z) - z^n| < |z^n|$成立。
2. 用@thm:phpl-index-homotopy证明：半径为$R$的圆关于$p$的索引为$n$。
3. 由@cor:phpl-index-disc推出$p$有零点。
4. 对于$p(z) = z^2 + 1$，用@prop:phpl-index-types求每个零点的索引，并验证@thm:phpl-index-sum。
:::

::: exercise exr:phpl-orbit-count {level=3}
设$\mathbf{f}$是$\mathbb{R}^2$上的$C^2$类函数，只有有限个平衡点，且每个平衡点都满足$\det D\mathbf{f} \ne 0$。

1. 一条闭合轨道$\Gamma$沿顺时针方向运行。设$\gamma$是它沿反方向行进时的参数化。证明$I_{\mathbf{f}}(\gamma) = 1$。
2. 证明一个闭合轨道包围奇数个平衡点，其中索引为$+1$的平衡点比索引为$-1$的平衡点恰好多一个。
3. 对于$x' = y$、$y' = x - x^3$中的@exr:phpl-duffing-hand，一条闭合轨道可以包围哪些平衡点组合？与你之前在那里找到的闭合轨道作比较。
4. 求$x' = x^2 - 1$、$y' = -y(x^2 + 1)$的平衡点及其索引。@thm:phpl-orbit-encloses仍允许哪些闭轨？请排除它们。
:::

::: exercise exr:phpl-dulac-annulus {level=3}
设$D = \{ \mathbf{x} : r_1 < \lVert \mathbf{x} - \mathbf{c} \rVert < r_2 \}$是$W$中的一个环域，设$B$是$\mathbf{f}$在$D$上的杜拉克函数。可以使用以下事实：$D$中两条互不相交且都包围孔洞的简单闭曲线之间围成一个环域$A \subset D$，且格林公式在$A$上成立，其边界包含这两条闭曲线。

1. 证明$D$中的闭合轨道包围着孔洞$\lVert \mathbf{x} - \mathbf{c} \rVert \le r_1$。
2. 证明$D$至多包含一个闭轨。
3. 证明单位圆是@eq:phpl-ring在区域$r > 1/\sqrt2$中的唯一闭轨。
:::

::: exercise exr:phpl-hopf {level=3}
本题用霍夫的方法[@hopf1935]证明@lem:phpl-hopf。设$\gamma \colon [0, 1] \to \mathbb{R}^2$如引理所述，延拓到$\mathbb{R}$上，周期为$1$。选择参数，使$\gamma(0)$在曲线上取得最小的$y$坐标。此时$\gamma'(0)$是水平的。考虑逆时针情形，此时$\gamma'(0)$指向右方。设$T = \{ (s, t) : 0 \le s \le t \le 1 \}$，并令
$$ F(s, t) = \frac{\gamma(t) - \gamma(s)}{\lVert \gamma(t) - \gamma(s) \rVert} \ \text{for} \ s < t , \ (s, t) \ne (0, 1) , \qquad F(s, s) = \frac{\gamma'(s)}{\lVert \gamma'(s) \rVert} , \qquad F(0, 1) = -\frac{\gamma'(0)}{\lVert \gamma'(0) \rVert} . $$

1. 证明$F \colon T \to S^1$是连续的。
2. 证明$\gamma'$的绕数等于$F$的连续角沿从$(0, 0)$到$(1, 1)$的对角线的变化量除以$2\pi$。证明它也等于从$(0, 0)$到$(0, 1)$和从$(0, 1)$到$(1, 1)$两边上变化量之和。
3. 证明：在第一条边上，$F$位于闭上半平面，从$(1, 0)$到$(-1, 0)$；在第二条边上，它位于闭下半平面，从$(-1, 0)$到$(1, 0)$。由此得出绕数为$1$。
4. 顺时针情形如何推出？
:::

::: exercise exr:phpl-volterra-paper {level=4 source=volterra1926}
沃尔泰拉在《自然》杂志上的短文[@volterra1926]解释了第一次世界大战期间亚得里亚海的捕鱼情况。

1. 阅读这篇短文，用@def:phpl-lotka-volterra的记号写出其中关于猎物和捕食者的两个方程。
2. 陈述他的三条定律，并指出@thm:phpl-lotka-volterra中的哪些部分证明了前两条。
3. 捕鱼按两种物种的数量比例移除它们，速率为$\varepsilon$，其中$0 < \varepsilon < a$。写出新的系统，并说明猎物的平均值从$c/d$上升到$(c + \varepsilon)/d$，而捕食者的平均值则从$a/b$下降到$(a - \varepsilon)/b$。这是他的第三定律。
4. 用第3部分说明，为什么捕鱼量减少了，捕食者在捕捞总量中的份额却上升了。
:::

::: exercise exr:phpl-lotka-paper {level=4 source=lotka1925}
Lotka在《@lotka1925》一书的第八章中讨论了宿主与寄生虫。

1. 阅读该章，用@def:phpl-lotka-volterra的记号写出他的两个方程。这四个常数对宿主和寄生虫分别意味着什么？
2. Lotka通过分离变量求出积分曲线。用这种方法从$\frac{dy}{dx} = \frac{y(-c + d x)}{x(a - b y)}$推导出@eq:phpl-lv-integral。
3. 他从接近$\mathbf{p}$的线性方程中求出小振动的周期。证明该周期为$2\pi / \sqrt{a c}$。
4. 将此周期与@ex:phpl-lv-numbers中的周期作比较。一个循环的周期与它的大小有关吗？
:::
