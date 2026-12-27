---
title: 按弧长重新参数化
---

一条道路的形状不依赖于我们沿其行驶的速度。曲线的速度则依赖于行驶速度。在本节中，我们将两者分开：我们改变参数，使速度变为1，此时参数变为曲线上从起点到当前点的距离。

::: definition def:reparametrization (重参数化)
设$\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$为$C^1$类曲线，$\varphi \colon J \to I$为两区间间的双射，属$C^1$类，且对每个$u \in J$有$\varphi'(u) \ne 0$。曲线$\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi \colon J \to \mathbb{R}^n$是$\boldsymbol{\gamma}$的**重参数化**。若$\varphi' > 0$则保持方向，若$\varphi' < 0$则反转方向。
:::

::: lean def:reparametrization
:::

两条曲线的轨迹相同。由链式法则，$\boldsymbol{\delta}$的速度为$\boldsymbol{\delta}'(u) = \varphi'(u) \, \boldsymbol{\gamma}'(\varphi(u))$，是$\boldsymbol{\gamma}$在同一点速度的倍数。因此切线不变，正则曲线的重参数化仍是正则的。由于$\varphi'$连续且永不为零，由介值定理，它在$J$上符号不变。

::: proposition prop:cur-length-invariant (长度与参数无关。)
闭区间上$C^1$类曲线$\boldsymbol{\gamma}$的重参数化$\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$与原曲线$\boldsymbol{\gamma}$长度相同。
:::

::: proof
让$\varphi \colon [c, d] \to [a, b]$保持方向，所以$\varphi' > 0$，$\varphi(c) = a$和$\varphi(d) = b$。由@thm:arc-length-integral及N1的代入规则（@thm:substitution），
$$ L(\boldsymbol{\delta}) = \int_c^d \lVert \boldsymbol{\gamma}'(\varphi(u)) \rVert \, \varphi'(u) \, du = \int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt = L(\boldsymbol{\gamma}) . $$
若$\varphi' < 0$，则$|\varphi'| = -\varphi'$，两端互换，同样的计算得到相同结果。
:::

::: lean prop:cur-length-invariant
:::

## 弧长函数

设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$为一条正则曲线。其**弧长函数**表示从起点沿曲线的距离：
$$ s(t) = \int_a^t \lVert \boldsymbol{\gamma}'(u) \rVert \, du , \qquad a \le t \le b . $$ {#eq:cur-arc-length-function}
由@thm:arc-length-integral，$s(t)$是$\boldsymbol{\gamma}$在$[a, t]$上的长度。N1 的第一基本定理（@thm:ftc-first）给出$s'(t) = \lVert \boldsymbol{\gamma}'(t) \rVert$，且因曲线正则该值为正。因此$s$从$s(a) = 0$增大到$s(b) = L$，即曲线的长度。

::: definition def:unit-speed (单位速度)
$C^1$类曲线$\boldsymbol{\beta}$若对每个$s$有$\lVert \boldsymbol{\beta}'(s) \rVert = 1$，则称它具有**单位速度**，或按弧长参数化。
:::

::: lean def:unit-speed
:::

单位速度曲线在$[0, L]$上从$s_0$到$s_1$的一段长度为$\int_{s_0}^{s_1} 1 \, ds = s_1 - s_0$。此时参数就是沿曲线的距离，如同公路上的里程碑。

::: theorem thm:arc-length-parametrization (按弧长重新参数化) {lean="none: the proof needs a C^1 inverse of the arc length function, and it is long"}
设$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$是一条长度为$L$的正则曲线，其弧长函数为$s$。则$s$是从$[a, b]$到$[0, L]$的双射，其逆函数为$t = s^{-1}$，且属于类$C^1$，该弧长参数化为
$$ \boldsymbol{\beta}(\sigma) = \boldsymbol{\gamma}(t(\sigma)) , \qquad 0 \le \sigma \le L , $$
具有单位速度。
:::

::: proof
函数$s$连续且递增，因为$s' > 0$，所以它是从$[a, b]$到$[0, L]$的双射。由反函数定理（@thm:inverse-derivative），其反函数$t$可导，且
$$ t'(\sigma) = \frac{1}{s'(t(\sigma))} = \frac{1}{\lVert \boldsymbol{\gamma}'(t(\sigma)) \rVert} , $$
它作为连续函数的复合仍连续。所以$t$是$C^1$类，且$t' > 0$，$\boldsymbol{\beta}$是保持方向的重参数化。由链式法则，
$$ \lVert \boldsymbol{\beta}'(\sigma) \rVert = \lVert \boldsymbol{\gamma}'(t(\sigma)) \rVert \, t'(\sigma) = 1 . $$
:::

新参数$\sigma$是$s(t)$，即从起点出发的距离，从现在起我们也用$s$来表示它。一条正则曲线对于每一种起点和方向的选择，都有一个弧长参数化：@exr:cur-unit-speed-unique表明，同一曲线的两个单位速度参数化之间相差$s \mapsto \pm s + c$。

::: example ex:cur-arc-length-examples (按弧长参数化的曲线)
1. 圆$(r\cos t, r\sin t)$的速度为$r$，所以$s = rt$，且$\boldsymbol{\beta}(s) = (r\cos(s/r), r\sin(s/r))$。
2. 螺旋线$(r\cos t, r\sin t, ct)$的速度为$w = \sqrt{r^2 + c^2}$，所以$s = wt$，且$\boldsymbol{\beta}(s) = \big( r\cos(s/w), \, r\sin(s/w), \, cs/w \big)$。
3. 螺线$\boldsymbol{\gamma}(t) = (e^t\cos t, e^t\sin t)$的速度为$\sqrt{2} \, e^t$，所以从$t = 0$算起$s(t) = \sqrt{2}(e^t - 1)$。反解为$t = \ln(1 + s/\sqrt{2})$，且$\boldsymbol{\beta}(s) = (1 + s/\sqrt{2}) \big( \cos\ln(1 + s/\sqrt{2}), \, \sin\ln(1 + s/\sqrt{2}) \big)$。
:::

::: pitfall pit:cur-arc-length-explicit (弧长参数很少明确给出。)
对抛物线$(t, t^2)$，弧长函数是$s(t) = \tfrac{1}{2} t\sqrt{1 + 4t^2} + \tfrac{1}{4}\ln\big(2t + \sqrt{1 + 4t^2}\big)$，它不能用初等函数反解。对椭圆，函数$s$本身也不是初等函数。所以例题中我们用给出的参数计算，而在定义和证明中用弧长参数。下一节先用弧长参数定义曲率，再给出对任意参数的公式。
:::

::: remark rem:cur-regular-needed (为何曲线必须是正则的)
曲线$\boldsymbol{\gamma}(t) = (t^3, t^3)$在$[-1, 1]$上描绘对角线的一段，其速度$(3t^2, 3t^2)$在$t = 0$处为$\mathbf{0}$。从$t = 0$算起的弧长函数是$s = \sqrt{2} \, t^3$，所以$t = (s/\sqrt{2})^{1/3}$，它在$s = 0$处不可导。单位速度参数化$(s/\sqrt{2}, s/\sqrt{2})$在这里仍然存在，但不是@def:reparametrization意义上的重参数化。摆线在尖点处停住，其单位切向量在尖点处跳变，尖点附近不存在$C^1$类的单位速度参数化。
:::

::: check chk:cur-arc-parameter
1. 求曲线$(3\cos t, 3\sin t, 4t)$从$t = 0$开始的弧长函数及其以弧长为参数的参数化形式。
2. $\boldsymbol{\gamma}(t) = (\cos t^2, \sin t^2)$（$t \ge 0$）是圆$(\cos u, \sin u)$（$u \ge 0$）的重参数化吗？它是否正则？
:::
