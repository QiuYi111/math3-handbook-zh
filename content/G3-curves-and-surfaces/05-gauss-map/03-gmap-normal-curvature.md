---
title: 法曲率
---

曲线弯曲有两个原因：它可能在曲面内部弯曲，例如球面上的纬线圈；也可能由于曲面本身在空间中弯曲而弯曲。后一个原因产生法曲率，它只取决于曲线的切方向。

## 曲线的法曲率

本章中，$\mathbf{N}$是曲面的法向量，因此我们用$\mathbf{n}$表示曲线的主法向量，该向量在第一章的Frenet标架中称为$\mathbf{N}$。设$\boldsymbol{\alpha}$是$S$上的曲线，以弧长为参数，满足$\boldsymbol{\alpha}(0) = \mathbf{p}$，单位切向量为$\mathbf{T} = \boldsymbol{\alpha}'(0)$。当曲率$\kappa$不为零时，$\boldsymbol{\alpha}'' = \kappa\,\mathbf{n}$。

::: definition def:gmap-normal-curvature (法曲率)
$\boldsymbol{\alpha}$在$\mathbf{p}$处的**法曲率**是其加速度沿曲面法线方向的分量。
$$ k_n = \langle \boldsymbol{\alpha}''(0), \mathbf{N}(\mathbf{p}) \rangle = \kappa \cos\theta , $$ {#eq:gmap-kn}
其中$\theta$是$\mathbf{n}$与$\mathbf{N}(\mathbf{p})$之间的夹角。当$\kappa = 0$时，有$k_n = 0$。
:::

::: lean def:gmap-normal-curvature
:::

法曲率可看作从侧面沿$\mathbf{T}$方向观察到的曲线曲率：加速度投影到$\mathbf{N}$所确定的直线上。$\boldsymbol{\alpha}''$的其余部分位于切平面内，第八章将称其为测地曲率。与$\mathbf{N}$一样，数值$k_n$随定向改变而变号。

## Meusnier定理

对每个$s$，切线$\boldsymbol{\alpha}'(s)$都与$\mathbf{N}(\boldsymbol{\alpha}(s))$正交。函数$\langle \boldsymbol{\alpha}', \mathbf{N} \circ \boldsymbol{\alpha} \rangle = 0$在$s = 0$处的导数为$\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle + \langle \mathbf{T}, d\mathbf{N}_{\mathbf{p}}(\mathbf{T}) \rangle = 0$，所以
$$ k_n = -\langle d\mathbf{N}_{\mathbf{p}}(\mathbf{T}), \mathbf{T} \rangle = II_{\mathbf{p}}(\mathbf{T}) . $$ {#eq:gmap-kn-second}
右边只依赖于$\mathbf{T}$。这是下一定理的前一半，@fig:gmap-meusnier说明了这一点。

::: theorem thm:gmap-meusnier (梅诺西尔)
$S$上过$\mathbf{p}$且具有相同单位切向量$\mathbf{T}$的所有曲线，其法曲率$II_{\mathbf{p}}(\mathbf{T})$都相同。若$k_n = II_{\mathbf{p}}(\mathbf{T}) \ne 0$，则所有满足$\kappa \ne 0$的这类曲线在$\mathbf{p}$处的密切圆都位于以$\mathbf{p} + \mathbf{N}(\mathbf{p})/k_n$为球心、以$1/\lvert k_n \rvert$为半径的球面上。
:::

::: proof
第一个命题是@eq:gmap-kn-second。对于第二个命题，设$\boldsymbol{\alpha}$为满足$\kappa \ne 0$的这样一条曲线，$\mathbf{c} = \mathbf{p} + \mathbf{n}/\kappa$为其密切圆的圆心。该圆半径为$\rho = 1/\kappa$，位于过$\mathbf{p}$、由$\mathbf{T}$和$\mathbf{n}$张成的平面内。设$\mathbf{o} = \mathbf{p} + \mathbf{N}/k_n$和$R = 1/\lvert k_n \rvert$。向量$\mathbf{o} - \mathbf{c} = \mathbf{N}/k_n - \mathbf{n}/\kappa$与$\mathbf{T}$正交，且由@eq:gmap-kn得
$$ \langle \mathbf{o} - \mathbf{c}, \mathbf{n} \rangle = \frac{\cos\theta}{k_n} - \frac{1}{\kappa} = 0 . $$
所以$\mathbf{o} - \mathbf{c}$垂直于该圆所在平面。圆上每一点$\mathbf{q}$都满足$\lVert \mathbf{q} - \mathbf{o} \rVert^2 = \rho^2 + \lVert \mathbf{c} - \mathbf{o} \rVert^2$，并且
$$ \lVert \mathbf{c} - \mathbf{o} \rVert^2 = \frac{1}{\kappa^2} - \frac{2\cos\theta}{\kappa k_n} + \frac{1}{k_n^2} = \frac{1}{k_n^2} - \frac{1}{\kappa^2} , $$
再次由$\cos\theta = k_n/\kappa$得。所以$\lVert \mathbf{q} - \mathbf{o} \rVert^2 = R^2$。
:::

::: lean thm:gmap-meusnier
:::

定理中的球称为$\mathbf{p}$处沿方向$\mathbf{T}$的Meusnier球。命题的两部分常统称为**Meusnier定理**。曲线的曲率半径$1/\kappa = \cos\theta / k_n$在$\theta = 0$时最大，即其密切平面包含$\mathbf{N}$时。与$\mathbf{N}$成角$\theta$倾斜的平面截曲面所得的曲线，其曲率增大为原来的$1/\cos\theta$倍。

::: figure fig:gmap-meusnier {fig=g3-gmap-meusnier width=1.0}
抛物线$z = x^2/2 + y^2/5$在其最低点$\mathbf{p}$处沿方向$\mathbf{T} = (1, 0, 0)$的Meusnier定理，其中$k_n = 1$。左图：过切线、与$\mathbf{N}$成角$0^\circ$、$35^\circ$和$60^\circ$的平面所截的截面，以及它们在以$\mathbf{p} + \mathbf{N}$为球心、半径为$1$的球面上的密切圆（虚线）。右图：沿$\mathbf{T}$方向观察，各圆是该球面一个大圆的弦。
:::

## 法线截面

满足$\theta = 0$的曲线是由包含$\mathbf{N}$的平面截出的曲线。对每个单位$\mathbf{T} \in T_{\mathbf{p}}S$，过$\mathbf{p}$、由$\mathbf{T}$和$\mathbf{N}(\mathbf{p})$张成的平面是方向为$\mathbf{T}$的[法平面]{.idx}，它在$S$上截出的曲线称为[法截线]{.idx}。

::: proposition prop:gmap-normal-sections (法线截面)
在$\mathbf{p}$附近，方向为$\mathbf{T}$的法平面与$S$交于一条过$\mathbf{p}$、切线为$\mathbf{T}$的正则曲线。它在$\mathbf{p}$处的曲率为$\lvert II_{\mathbf{p}}(\mathbf{T}) \rvert$；当$II_{\mathbf{p}}(\mathbf{T}) \ne 0$时，若$II_{\mathbf{p}}(\mathbf{T}) > 0$，曲线朝$\mathbf{N}$弯曲，若$II_{\mathbf{p}}(\mathbf{T}) < 0$，则背离$\mathbf{N}$弯曲。
:::

::: proof
使用@prop:gmap-height的坐标，结合$S$在$\mathbf{p} = \mathbf{0}$附近的$h$的图像，写出$\mathbf{T} = (\cos\phi, \sin\phi, 0)$。法平面是满足$(t\cos\phi, t\sin\phi, z)$的所有点的集合。图象上的某一点位于其中当且仅当它满足
$$ \boldsymbol{\beta}(t) = \big( t\cos\phi, \ t\sin\phi, \ h(t\cos\phi, t\sin\phi) \big) , $$
当$t$接近$0$时，$\boldsymbol{\beta}$是一条正则曲线。在$t = 0$处，$\boldsymbol{\beta}'(0) = \mathbf{T}$是单位向量，而$\boldsymbol{\beta}''(0) = (0, 0, II_{\mathbf{p}}(\mathbf{T}))$，由@eq:gmap-height可得。所以$\boldsymbol{\beta}''(0) \times \boldsymbol{\beta}'(0)$的长度为$\lvert II_{\mathbf{p}}(\mathbf{T}) \rvert$，即$t = 0$处的曲率（@thm:scv-any-parameter）。加速度指向$+\mathbf{N}$还是$-\mathbf{N}$，取决于$II_{\mathbf{p}}(\mathbf{T})$的符号。
:::

@fig:gmap-normal-sections展示了鞍面$z = (x^2 - y^2)/2$在原点处的法截线。该处$II(\cos\phi, \sin\phi, 0) = \cos^2\phi - \sin^2\phi = \cos 2\phi$，因此当$\lvert\phi\rvert < 45^\circ$时截线向上弯曲，在$45^\circ$处截线二阶近似为直线，超过后则向下弯曲。

::: figure fig:gmap-normal-sections {fig=g3-gmap-normal-sections width=1.0}
左图：鞍面$z = (x^2 - y^2)/2$在原点处的法截线，方向与$x$轴分别成$0^\circ$、$30^\circ$、$45^\circ$、$60^\circ$和$90^\circ$。右图：各截面画在各自平面内，为抛物线$z = \cos(2\phi)\,t^2/2$，顶点处的曲率为$\lvert\cos 2\phi\rvert$。
:::

因此，只要知道法截线的曲率及其符号，就能确定$\mathbf{p}$处的第二基本形式。下一节将讨论在哪些方向上这些曲率最大和最小。

::: check chk:gmap-normal-curvature
1. 在取向外法向量的柱面$x^2 + y^2 = r^2$上，求螺旋线$t \mapsto (r\cos t, r\sin t, ct)$的法曲率。
2. 单位球面上的一条曲线在某点处有$\kappa = 2$。其密切平面与球的法线成什么角度？
:::
