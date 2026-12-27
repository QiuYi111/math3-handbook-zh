---
title: 切线转向定理
---

八字形自相交，指数为$0$，蚶线也自相交，指数为$2$。一条不自相交的曲线恰好转一圈。这就是**切线转向定理**。霍普夫在1935年用割线给出了一个简短的证明。它是第10章高斯-博内定理的平面情形，第9章使用带有角点的曲线形式。

长度为$L$的闭合曲线$\boldsymbol{\beta}$以周期$L$延拓。它是简单闭曲线（同N2），如果$\boldsymbol{\beta}(s_1) = \boldsymbol{\beta}(s_2)$仅在$s_1 - s_2$是$L$的倍数时成立。根据乔丹曲线定理（@thm:jordan-curve），它的迹围成一个区域，即它的内部。

::: theorem thm:gpc-hopf (切线转向定理)
一条$C^1$类的简单闭合正则平面曲线，其旋转指数为$1$或$-1$。
:::

证明同时考察曲线的所有割线。设$\boldsymbol{\beta}$具有单位速度和周期$L$，且
$$ \Delta = \{ (s_1, s_2) : 0 \le s_1 \le s_2 \le L \} $$
组成一个闭合三角形。在其上定义[割线映射]$\boldsymbol{\psi} : \Delta \to S^1$：
$$ \boldsymbol{\psi}(s_1, s_2) = \begin{cases} \mathbf{T}(s_1) & \text{if } s_1 = s_2 , \\ -\mathbf{T}(0) & \text{if } (s_1, s_2) = (0, L) , \\ \dfrac{\boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1)}{\lVert \boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) \rVert} & \text{otherwise.} \end{cases} $$ {#eq:gpc-secant}
在第三种情形下$0 < s_2 - s_1 < L$，因此分母不为$0$，因为曲线是简单的。

::: lemma lem:gpc-secant (割线映射是连续的)
对于一条$C^1$类的简单闭合正则平面曲线，映射$\boldsymbol{\psi}$在$\Delta$上连续。
:::

::: proof
对所有$s_1, s_2 \in \mathbb{R}$，令
$$ \mathbf{m}(s_1, s_2) = \int_0^1 \mathbf{T}\big(s_1 + u(s_2 - s_1)\big)\,du . $$
被积函数在$(s_1, s_2, u)$处连续，所以$\mathbf{m}$是连续的。由微积分基本定理$\boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) = (s_2 - s_1)\,\mathbf{m}(s_1, s_2)$，且$\mathbf{m}(s, s) = \mathbf{T}(s)$。

在$\Delta$去掉角点$(0, L)$后，向量$\mathbf{m}$不是$\mathbf{0}$：不在对角线上是因为曲线是简单的，在对角线上是因为$\mathbf{T}$是单位向量。在那里$\boldsymbol{\psi} = \mathbf{m}/\lVert \mathbf{m} \rVert$，它是连续的。在角点附近我们利用周期性。对于接近$(0, L)$但不等于它的$(s_1, s_2) \in \Delta$，$0 < s_1 + L - s_2$很小，且
$$ \boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) = -\big( \boldsymbol{\beta}(s_1 + L) - \boldsymbol{\beta}(s_2) \big) = -(s_1 + L - s_2)\,\mathbf{m}(s_2, s_1 + L) . $$
所以在那里$\boldsymbol{\psi} = -\mathbf{m}(s_2, s_1 + L)/\lVert \mathbf{m}(s_2, s_1 + L) \rVert$。当$(s_1, s_2) \to (0, L)$时，它趋于$-\mathbf{m}(L, L)/1 = -\mathbf{T}(L) = -\mathbf{T}(0)$，即角点处的值。
:::

::: proof (@thm:gpc-hopf的证明)
$\boldsymbol{\beta}$的第二个坐标$y$在某参数处取得最小值（@thm:extreme-value）。由@thm:gpc-rotation-integer的第3部分，我们可以从那里开始曲线，所以对所有$s$有$y(s) \ge y(0)$。于是$y'(0) = 0$且$\mathbf{T}(0) = \pm\mathbf{e}_1$。若$\mathbf{T}(0) = -\mathbf{e}_1$，就把曲线关于$y$轴作反射。这改变指数的符号（@exr:gpc-reflection-sign），保持曲线为简单曲线，并保持最低点不变。因此可以假设$\mathbf{T}(0) = \mathbf{e}_1$。

由@lem:gpc-secant和@thm:gpc-lifting，$\boldsymbol{\psi}$在$\Delta$上有角度函数$\Psi$，且$\Psi(0, 0) = 0$。在对角线上，$s \mapsto \Psi(s, s)$是$\mathbf{T}$的角度函数，所以
$$ 2\pi n_{\boldsymbol{\beta}} = \Psi(L, L) - \Psi(0, 0) = \big( \Psi(0, L) - \Psi(0, 0) \big) + \big( \Psi(L, L) - \Psi(0, L) \big) . $$
我们沿着三角形的另外两条边前进，如@fig:gpc-secant所示。

在边缘$s_1 = 0$处，向量$\boldsymbol{\psi}(0, s_2)$从最低点$\boldsymbol{\beta}(0)$指向$\boldsymbol{\beta}(s_2)$，因此其第二个坐标至少为$0$。于是对所有$s_2$都有$\sin\Psi(0, s_2) \ge 0$。连续函数$s_2 \mapsto \Psi(0, s_2)$从$0$开始，不可能经过正弦为负的值。所以它始终位于$[0, \pi]$内，根据中间值定理。它终止于角度$\boldsymbol{\psi}(0, L) = -\mathbf{e}_1$，即$\pi$。因此$\Psi(0, L) = \pi$。

在边$s_2 = L$上，向量$\boldsymbol{\psi}(s_1, L)$从$\boldsymbol{\beta}(s_1)$指向最低点$\boldsymbol{\beta}(L) = \boldsymbol{\beta}(0)$，所以其第二坐标至多为$0$。因此$s_1 \mapsto \Psi(s_1, L)$从$\pi$出发，留在$[\pi, 2\pi]$内，并在角度$\boldsymbol{\psi}(L, L) = \mathbf{e}_1$处结束，该角度为$2\pi$。

兰兰和本一起，所以$2\pi n_{\boldsymbol{\beta}} = \pi + \pi$，因此$n_{\boldsymbol{\beta}} = 1$。反射之前，指标是$1$或$-1$。
:::

::: figure fig:gpc-secant {fig=g3-gpc-secant width=1.0}
霍普夫的证明。左图：一条起始于其最低点$\boldsymbol{\beta}(0)$的简单闭曲线，从$\boldsymbol{\beta}(0)$引出的割线都指向上半平面。右图：三角形$\Delta$。在对角线$\boldsymbol{\psi}$上是切线，左侧边上其角度从$0$增大到$\pi$，上边上从$\pi$增大到$2\pi$。
:::

指标的正负号表示方向。简单闭曲线逆时针走，内部始终在左边，作为N2（@thm:green-general）的正向边界时，其指标为$1$。这一点我们不予证明。证明只用了曲线是简单的以及属于$C^1$类。特别地，证明没有用到若尔当曲线定理。

## 有角点的曲线

多边形或曲面上区域的边界常有角点。只要把每个角点处的转角算进去，这个定理也适用于这类曲线。

设$\boldsymbol{\beta} : [0, L] \to \mathbb{R}^2$是一条简单闭曲线，在划分$0 = s_0 < s_1 < \dots < s_k = L$的每一段$[s_{i-1}, s_i]$上正则且属于$C^1$类。在角点$\boldsymbol{\beta}(s_i)$处，曲线以单位切向量$\mathbf{T}^-_i$（前一段的）到达，以$\mathbf{T}^+_i$（后一段的）离开。在$s_k = L$处，后一段是第一段。若$\mathbf{T}^+_i \ne -\mathbf{T}^-_i$，则该角点处的[外角]{.idx}是满足$\mathbf{T}^+_i = \mathbf{e}(\alpha + \varepsilon_i)$的数$\varepsilon_i \in (-\pi, \pi)$，其中$\alpha$是$\mathbf{T}^-_i$的角。曲线在角点处向左转时，外角为正。若$\mathbf{T}^+_i = -\mathbf{T}^-_i$，则该角点为尖点，曲线在此折返。@fig:gpc-piecewise展示了一条有三个角点的曲线。

::: theorem thm:gpc-hopf-piecewise (有角点曲线的切向转角)
设$\boldsymbol{\beta}$是简单闭曲线，每一段都正则且属于$C^1$类，且没有尖点。设$\theta_i$是$\mathbf{T}$在第$i$段上的角函数，$\varepsilon_i$是其末端的外角。则
$$ \sum_{i=1}^{k} \big( \theta_i(s_i) - \theta_i(s_{i-1}) \big) + \sum_{i=1}^{k} \varepsilon_i = \pm 2\pi . $$ {#eq:gpc-hopf-piecewise}
如果各段属于$C^2$类，则第一个和等于$\int_0^L \kappa_s\,ds$。
:::

左边的值是$2\pi$的整数倍，理由与之前相同：它从$\mathbf{T}(0)$出发，沿切线经过所有各段和角点，最后回到$\mathbf{T}(0)$。霍普夫的证明只需改动一处。在$\Delta$的对角线上，割线映射在每个角点处跳跃，因此要把每个角点替换为从$\mathbf{T}^-_i$到$\mathbf{T}^+_i$的$S^1$弧段，其角为$\varepsilon_i$。霍普夫在论文[@hopf1935，第4节]中就是这样处理角点的。另一种证明把小弧段加在每个角点上，把角点修圆，再对修圆后的曲线应用@thm:gpc-hopf（@exr:gpc-rounded-triangle）。

::: example ex:gpc-polygon-angles (多边形的角)
对一个逆时针走一圈的凸多边形，各段的方向角$\theta_i$不变，所以@eq:gpc-hopf-piecewise中的第一个和为$0$，各外角之和为$2\pi$。角点处的外角等于$\pi$减去内角$\alpha_i$。所以$k\pi - \sum \alpha_i = 2\pi$，凸$k$边形的内角和为$(k - 2)\pi$。对三角形来说，这就是$\pi$。
:::

::: figure fig:gpc-piecewise {fig=g3-gpc-piecewise width=0.7}
一个由两条圆弧和一条线段围成的曲线三角形，按逆时针方向走。每个角点处，箭头标出$\mathbf{T}^-_i$和$\mathbf{T}^+_i$，弧线标出外角$\varepsilon_i$。沿圆弧的切线转角加上三个外角，等于$2\pi$。
:::

@eq:gpc-hopf-piecewise中的和在第9章还会出现，那里讨论曲面上的曲线，切线的转角用测地曲率来度量，并且多出一项与高斯曲率有关的项。

::: check chk:gpc-turning-tangents
1. 对于指标为$0$的八字形曲线，霍普夫的证明中哪一步不成立？
2. 设$C^2$类的简单闭曲线处处满足$\kappa_s > 0$。证明它的旋转指标为$1$。
3. 求沿顺时针走的正方形的各个外角，并验证@eq:gpc-hopf-piecewise。
:::
