---
title: 李雅普诺夫函数
---

单摆@eq:exu-pendulum、$x_1' = x_2$、$x_2' = -\sin x_1$没有初等函数解。我们仍能看出它的最低位置是稳定的。能量$E(\mathbf{x}) = \frac12 x_2^2 + 1 - \cos x_1$沿每条解都是常数，因为
$$ \frac{d}{dt} E(\mathbf{x}(t)) = x_2 x_2' + \sin x_1 \, x_1' = -x_2 \sin x_1 + x_2 \sin x_1 = 0 . $$
在原点附近，除$\mathbf{0}$外$E$都严格为正，而其小的等值线是围绕$\mathbf{0}$的闭合曲线。从一条小等值线出发的解始终留在其上，因此始终留在$\mathbf{0}$附近。李雅普诺夫的想法是保留这个论证，抛掉物理内容。任何在平衡点处有严格极小值、且沿解不增大的函数都能起同样的作用。

## 沿解的导数

设$U \subseteq W$为开集，$V \colon U \to \mathbb{R}$为$C^1$类函数。函数$V$沿系统$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的解的导数是函数
$$ \dot V(\mathbf{x}) = \nabla V(\mathbf{x}) \cdot \mathbf{f}(\mathbf{x}) , \qquad \mathbf{x} \in U . $$ {#eq:lyap-vdot}
对于保持在$U$中的解$\mathbf{x}(t)$，N2的链式法则给出
$$ \frac{d}{dt} V(\mathbf{x}(t)) = \nabla V(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = \dot V(\mathbf{x}(t)) . $$ {#eq:lyap-chain}
@eq:lyap-vdot的右端只需要$V$和$\mathbf{f}$，不需要解。若$U$上$\dot V \le 0$，则只要解仍在$U$内，$V$就沿解不增。第一积分（@def:exu-first-integral）就是情形$\dot V = 0$。

::: example ex:lyap-find-quadratic (一个未知系数的二次函数)
取该系统
$$ x_1' = -x_1 - 2 x_1 x_2 , \qquad x_2' = -x_2 + x_1^2 . $$ {#eq:lyap-level-system}
它在$\mathbf{0}$附近唯一的平衡点是$\mathbf{0}$。取$V = a x_1^2 + b x_2^2$，其中$a, b > 0$。则
$$ \dot V = 2 a x_1 (-x_1 - 2 x_1 x_2) + 2 b x_2 (-x_2 + x_1^2) = -2 a x_1^2 - 2 b x_2^2 + (2b - 4a) x_1^2 x_2 . $$
$3$次项可以取正号也可以取负号，因此我们取$b = 2a$将其消去。取$a = 1$得$V = x_1^2 + 2 x_2^2$和$\dot V = -2 x_1^2 - 4 x_2^2 = -2V$。由@eq:lyap-chain得，沿每条解都有$V(\mathbf{x}(t)) = V(\boldsymbol{\xi}) e^{-2t}$。
:::

在@fig:lyap-level-sets中，$V$的等值线是椭圆，且在每个椭圆上场都指向内部。因此解沿每条椭圆向内穿过一次，永不返回。

::: figure fig:lyap-level-sets {fig=n4-lyap-level-sets width=1.0}
系统@eq:lyap-level-system取$V = x_1^2 + 2 x_2^2$时有$\dot V = -2V$。左图：椭圆$V = 0.5$、$1$、$2$和$3$，标出每条椭圆上十二个点处的场方向。每根箭头都指向椭圆内部。右图：从椭圆$V = 3.5$上八个点出发的轨道向内穿过更小的椭圆。
:::

## 李雅普诺夫定理

::: definition def:lyap-function (李雅普诺夫函数)
设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的一个平衡点，并设$U \subseteq W$是包含$\mathbf{p}$的开集。若函数$V \colon U \to \mathbb{R}$为$C^1$类，且满足以下条件，则称它是$\mathbf{f}$在$\mathbf{p}$处的**李雅普诺夫函数**：

1. $V(\mathbf{p}) = 0$且对每个$\mathbf{x} \in U$、当$\mathbf{x} \ne \mathbf{p}$时$V(\mathbf{x}) > 0$，并且
2. 对每个$\mathbf{x} \in U$，$\dot V(\mathbf{x}) \le 0$。
:::

::: lean def:lyap-function
:::

条件1说明$V$在$\mathbf{p}$处有严格最小值，其值为$0$。一个在$\mathbf{p}$处有严格最小值的函数，当减去它在$\mathbf{p}$处的函数值后，就成为这样的$V$，而$\dot V$保持不变。

::: theorem thm:lyap-stability (李雅普诺夫稳定性定理)
设$\mathbf{f}$在开集$W \subseteq \mathbb{R}^n$上为$C^1$类，且$\mathbf{p} \in W$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点。若$\mathbf{f}$在$\mathbf{p}$处有李雅普诺夫函数，则$\mathbf{p}$是稳定平衡点。
:::

::: proof
计划：一个从$V$较小处开始的解，无法越过以$\mathbf{p}$为中心的球面上的$V$的值。

设$V \colon U \to \mathbb{R}$为李雅普诺夫函数，且设$\varepsilon > 0$。如@def:lyap-stable之后所述，可以把$\varepsilon$取得更小，因此不妨假设闭球$\overline{B}_\varepsilon$包含于$U$。球面$S_\varepsilon = \{ \mathbf{x} : \lVert \mathbf{x} - \mathbf{p} \rVert = \varepsilon \}$是紧集，且在其上$V > 0$，所以$m = \min_{S_\varepsilon} V$为正。因为$V$连续且$V(\mathbf{p}) = 0$，所以存在$\delta \in (0, \varepsilon)$，使得对一切$\mathbf{x} \in B_\delta$都有$V(\mathbf{x}) < m$。

设$\boldsymbol{\xi} \in B_\delta$，并设$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$是最大解，其存在区间为$J(\boldsymbol{\xi})$。我们断言：$\mathbf{x}(t) \in B_\varepsilon$对所有$t \ge 0$（属于$J(\boldsymbol{\xi})$）成立。若不然，则存在首次时刻$t_1 > 0$使$\lVert \mathbf{x}(t_1) - \mathbf{p} \rVert = \varepsilon$，因为到$\mathbf{p}$的距离是连续的，且在$t = 0$时小于$\varepsilon$。在$[0, t_1]$上解位于$\overline{B}_\varepsilon \subseteq U$内，因此由@eq:lyap-chain和$\dot V \le 0$，函数$t \mapsto V(\mathbf{x}(t))$在其中不增加。所以$V(\mathbf{x}(t_1)) \le V(\boldsymbol{\xi}) < m$。但$\mathbf{x}(t_1) \in S_\varepsilon$，而此处$V \ge m$。矛盾证明了断言。

所以解在紧集$\overline{B}_\varepsilon \subseteq W$中，对所有$t \ge 0$都成立。将@thm:exu-blowup应用于紧集$[0, T] \times \overline{B}_\varepsilon$，可知解对所有$t \ge 0$都存在。结合上面的断言，即得@eq:lyap-stable。
:::

## 例子

::: example ex:lyap-pendulum (单摆)
对于单摆@eq:exu-pendulum，设$U = \{ \mathbf{x} : |x_1| < 2\pi \}$。在$U$上，除$\mathbf{0}$外，能量$E = \frac12 x_2^2 + 1 - \cos x_1$都为正，因为当$0 < |x_1| < 2\pi$时，$1 - \cos x_1 > 0$成立，且$\dot E = 0$。所以$E$是李雅普诺夫函数，由@thm:lyap-stability可知最低位置是稳定的。

它不是渐近稳定的。设$\boldsymbol{\xi} \in U$与$\boldsymbol{\xi} \ne \mathbf{0}$。则$E(\varphi_t(\boldsymbol{\xi})) = E(\boldsymbol{\xi}) > 0$对所有$t$成立。若$\varphi_t(\boldsymbol{\xi})$趋近于$\mathbf{0}$，则由连续性可知$E(\varphi_t(\boldsymbol{\xi}))$将趋近于$E(\mathbf{0}) = 0$。

有摩擦时，方程变为$x_1' = x_2$，$x_2' = -\sin x_1 - b x_2$，其中$b > 0$。现在$\dot E = x_2 (-\sin x_1 - b x_2) + x_2 \sin x_1 = -b x_2^2 \le 0$。所以$E$仍是李雅普诺夫函数，且$\mathbf{0}$是稳定的。除$x_2 = 0$时外，能量都减小。而@fig:lyap-opening提示解趋向于$\mathbf{0}$。由于$\dot E$在整个$x_1$轴上恒为零，@thm:lyap-stability无法说明这一点。第10.5节对此作了说明（@ex:lyap-damped-pendulum）。
:::

::: example ex:lyap-center-cubic (线性化是中心)
取$x_1' = x_2$，$x_2' = -x_1 - x_2^3$。在$\mathbf{0}$处的线性化为$x_1' = x_2$，$x_2' = -x_1$，是一个中心，所以第九章的方法无法判定。取$V = x_1^2 + x_2^2$，则
$$ \dot V = 2 x_1 x_2 + 2 x_2 (-x_1 - x_2^3) = -2 x_2^4 \le 0 . $$
因此 $V$ 是 $U = \mathbb{R}^2$ 上的一个 Lyapunov 函数，并且 $\mathbf{0}$ 是稳定的。三次项起弱摩擦的作用。由于在 $x_1$ 轴上 $\dot V = 0$，这还不能表明解趋于 $\mathbf{0}$。它们确实如此，由 @exr:lyap-cubic-friction。
:::

::: pitfall pit:lyap-not-definite (不是正函数)
条件$\dot V \le 0$本身说明不了任何问题。对于鞍点$x_1' = -x_1$，$x_2' = x_2$，函数$V = x_1^2$满足$\dot V = -2 x_1^2 \le 0$，但原点是稳定的。（这句存疑）-> 原文是"but the origin is unstable"，应译为"但原点是不稳定的"。函数不满足条件1，因为对每个$x_2$都有$V(0, x_2) = 0$。要检查@def:lyap-function的两个条件，每个条件都要在整个$\mathbf{p}$邻域上成立，而不仅是在坐标轴上。
:::

::: check chk:lyap-functions
1. 对$V = x^2$和$x' = -x^3$计算$\dot V$。@thm:lyap-stability给出什么？
2. 证明$V = x_1^2 + x_2^2$是系统$x_1' = x_2$，$x_2' = -x_1$在$\mathbf{0}$处的李雅普诺夫函数。$\mathbf{0}$是否渐近稳定？
3. 对于$x_1' = -x_1 + x_2$，$x_2' = -x_2$，求$a > 0$，使得$V = x_1^2 + a x_2^2$处处满足$\dot V \le 0$。
:::
