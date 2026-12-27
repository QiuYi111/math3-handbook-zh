---
title: 局部标准型
---

曲线在某个点附近是什么样子？该点的弗雷奈标架是回答这个问题的自然坐标轴，曲线在这些坐标轴下的泰勒展开给出了答案。答案分为三部分，分别对应标架的一个坐标平面；@fig:scv-twisted-cubic中的扭曲三次曲线已经展示了全部三种情况。

## 三个平面

::: definition def:scv-osculating-plane (标架的平面)
设$\boldsymbol{\beta}$是满足$\kappa(s) > 0$的单位速度曲线，$\mathbf{T}, \mathbf{N}, \mathbf{B}$是它在$s$处的弗雷奈标架。过$\boldsymbol{\beta}(s)$且由$\mathbf{T}$与$\mathbf{N}$张成的平面，是曲线在$s$处的**密切平面**。过$\boldsymbol{\beta}(s)$且由$\mathbf{N}$与$\mathbf{B}$张成的平面，是它的**法平面**；过$\boldsymbol{\beta}(s)$且由$\mathbf{T}$与$\mathbf{B}$张成的平面，是它的**从切平面**。
:::

::: lean def:scv-osculating-plane
:::

因此，密切平面是满足$(\mathbf{x} - \boldsymbol{\beta}(s)) \cdot \mathbf{B} = 0$的点$\mathbf{x}$的集合，法平面的法向量是$\mathbf{T}$，从切平面的法向量是$\mathbf{N}$。N2 的密切圆（@def:osculating-circle）位于密切平面内。对于任意参数下的曲线，@eq:scv-frame-any表明：在$t$处的密切平面是过$\boldsymbol{\gamma}(t)$且由$\boldsymbol{\gamma}'(t)$与$\boldsymbol{\gamma}''(t)$张成的平面，其法向量为$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$。

## 展开式

::: proposition prop:scv-canonical-form (局部标准形)
设$\boldsymbol{\beta}$是$C^3$类的单位速度曲线，且$\kappa(0) > 0$；用$\kappa, \kappa', \tau$和$\mathbf{T}, \mathbf{N}, \mathbf{B}$表示它们在$s = 0$处的值。则
$$ \boldsymbol{\beta}(s) - \boldsymbol{\beta}(0) = \Big(s - \frac{\kappa^2 s^3}{6}\Big)\mathbf{T} + \Big(\frac{\kappa s^2}{2} + \frac{\kappa' s^3}{6}\Big)\mathbf{N} + \frac{\kappa\tau s^3}{6}\,\mathbf{B} + \mathbf{R}(s) , $$ {#eq:scv-canonical}
其中当$s \to 0$时，$\lVert \mathbf{R}(s) \rVert / |s|^3 \to 0$。
:::

::: proof
由于$\boldsymbol{\beta}$属于$C^3$类，在每个坐标上应用泰勒定理可得：当$\lVert \mathbf{R}(s) \rVert/|s|^3 \to 0$时，$\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0) = s\boldsymbol{\beta}'(0) + \frac{s^2}{2}\boldsymbol{\beta}''(0) + \frac{s^3}{6}\boldsymbol{\beta}'''(0) + \mathbf{R}(s)$。这里$\boldsymbol{\beta}' = \mathbf{T}$，$\boldsymbol{\beta}'' = \mathbf{T}' = \kappa\mathbf{N}$。在$0$附近，曲率$\kappa = \lVert \mathbf{T}' \rVert$为正，且属于$C^1$类，所以$\mathbf{N} = \mathbf{T}'/\kappa$属于$C^1$类。由弗雷奈公式可得
$$ \boldsymbol{\beta}''' = (\kappa\mathbf{N})' = \kappa'\mathbf{N} + \kappa(-\kappa\mathbf{T} + \tau\mathbf{B}) = -\kappa^2\mathbf{T} + \kappa'\mathbf{N} + \kappa\tau\mathbf{B} . $$
我们将这三个导数代入$s = 0$，并按$\mathbf{T}$、$\mathbf{N}$和$\mathbf{B}$整理项。
:::

设$x, y, z$是$\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$在基$\mathbf{T}, \mathbf{N}, \mathbf{B}$下的坐标。略去高阶项后，@eq:scv-canonical表明
$$ x \approx s , \qquad y \approx \frac{\kappa}{2}s^2 , \qquad z \approx \frac{\kappa\tau}{6}s^3 . $$
这三个函数描述了曲线在框架三个平面上的投影，如@fig:scv-canonical所示。

- 在密切平面内，投影接近抛物线$y = \kappa x^2/2$。曲线朝$\mathbf{N}$弯曲，而满足$y = \kappa x^2/2 + O(x^4)$的密切圆能最好地贴合它。
- 在从切平面内，投影接近三次曲线$z = \kappa\tau x^3/6$。若$\tau \ne 0$，它在原点处有一个拐点。
- 在法平面内，$y \approx \kappa s^2/2$且$z \approx \kappa\tau s^3/6$，所以$z^2 \approx \frac{2\tau^2}{9\kappa}y^3$。投影有一个尖点，即一个尖锐的点：尖端在原点，两条分支沿$\mathbf{N}$延伸。

::: figure fig:scv-canonical {fig=g3-scv-canonical width=1.0}
螺旋线$(\cos(s/\sqrt2), \sin(s/\sqrt2), s/\sqrt2)$在$s = 0$附近，且$\kappa = \tau = 1/2$；图中使用该点处的弗雷奈标架：实线是投影到密切平面、从切平面和法平面上的曲线，虚线是标准形的曲线。中间面板的纵轴和右侧面板的两条轴都经过拉伸。
:::

在$t = 0$处的扭曲三次曲线上，这些近似是精确的。那里的标架是标准基，$s'(0) = 1$、$\kappa = 2$和$\tau = 3$，而@fig:scv-twisted-cubic的投影分别是$y = x^2 = \frac{\kappa}{2}x^2$、$z = x^3 = \frac{\kappa\tau}{6}x^3$和$z^2 = y^3 = \frac{2\tau^2}{9\kappa}y^3$。

## 穿越密切平面

坐标$z$是$\boldsymbol{\beta}(s)$到$\boldsymbol{\beta}(0)$处密切平面的有向距离。这个展开式把该密切平面与所有其他过该点的平面加以比较。

::: proposition prop:scv-osculating-contact (密切平面的接触最密切)
设$\boldsymbol{\beta}$是$C^3$类的单位速度曲线，且$\kappa(0) > 0$；设$P$是过$\boldsymbol{\beta}(0)$、单位法向量为$\mathbf{u}$的平面。距离$d(s) = |(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{u}|$满足：当$s \to 0$时，$d(s)/s^2 \to 0$，当且仅当$P$是密切平面。此时
$$ (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{B} = \frac{\kappa\tau}{6}s^3 + o(s^3) , $$
所以若$\tau(0) \ne 0$，曲线在$\boldsymbol{\beta}(0)$处穿过其密切平面：当$s > 0$较小时，曲线位于$\tau(0)\mathbf{B}$的一侧；当$s < 0$较小时，曲线位于另一侧。
:::

::: proof
由@eq:scv-canonical得$(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{u} = s(\mathbf{T} \cdot \mathbf{u}) + \frac{\kappa}{2}s^2(\mathbf{N} \cdot \mathbf{u}) + O(s^3)$。两边除以$s^2$，则当且仅当$\mathbf{T} \cdot \mathbf{u} = 0$且$\kappa\,\mathbf{N} \cdot \mathbf{u} = 0$时，该式趋于$0$。由于$\kappa > 0$，这意味着$\mathbf{u} = \pm\mathbf{B}$，所以$P$是密切平面。当$\mathbf{u} = \mathbf{B}$时，展开式给出该公式，其主项$\kappa\tau s^3/6$与$\tau s$同号。
:::

因此切线与曲线有一阶接触。每个过切线的平面都在一侧与曲线有二阶接触；只有密切平面与曲线有二阶接触，并且会穿过曲线。@fig:scv-osculating-cross展示了一条螺旋线穿过其密切平面的情况。根据@prop:cur-torsion-zero-planar，在满足$\tau = 0$的点附近，曲线会停留在该点的密切平面内。

::: figure fig:scv-osculating-cross {fig=g3-scv-osculating-cross width=0.6}
螺旋线$(\cos t, \sin t, t/2)$及其在$(1, 0, 0)$处的密切平面。曲线从$-\mathbf{B}$一侧过来（虚线，位于平面后方），沿$\mathbf{T}$方向与平面接触，随后从$\mathbf{B}$一侧离开，因为$\tau > 0$。
:::

现在扭率的正负有了直观图像。若$\tau > 0$，曲线沿$\mathbf{B}$的方向穿过其密切平面，因此像普通螺钉一样向上旋进。若$\tau < 0$，则沿相反方向穿过。

::: check chk:scv-canonical
1. 求螺旋线$(\cos t, \sin t, t)$在$t = 0$处的法平面方程和密切平面方程。
2. 一条曲线具有$\tau(0) < 0$。在$\boldsymbol{\beta}(0)$处，对于小的$s > 0$，$\boldsymbol{\beta}(s)$位于其密切平面的哪一侧？
3. 用@eq:scv-canonical证明：从$\boldsymbol{\beta}(s)$到$\boldsymbol{\beta}(0)$处的切线的距离为$\frac{\kappa}{2}s^2 + O(s^3)$。
:::
