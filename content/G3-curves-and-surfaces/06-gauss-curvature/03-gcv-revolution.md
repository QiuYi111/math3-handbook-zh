---
title: 旋转曲面
---

旋转曲面上，高斯曲率沿每条纬线为常数，因此它们是单变量函数。当轮廓曲线以弧长参数化时，高斯曲率有一个简短的公式，其在曲面上的积分可以写成闭式。

## 旋转曲面的高斯曲率

::: proposition prop:gcv-revolution (旋转曲面的曲率)
设$(\varphi(v), \psi(v))$为一条轮廓曲线，满足$\varphi > 0$和$\varphi'^2 + \psi'^2 = 1$，并设$\mathbf{x}(u, v) = (\varphi(v)\cos u, \ \varphi(v)\sin u, \ \psi(v))$用坐标图的法向量。则
$$ K = -\frac{\varphi''}{\varphi} , \qquad H = \frac{1}{2}\Big( \varphi''\psi' - \varphi'\psi'' - \frac{\psi'}{\varphi} \Big) . $$ {#eq:gcv-revolution}
:::

::: proof
由@ex:gmap-revolution、$E = \varphi^2$、$F = 0$、$G = 1$、$e = -\varphi\psi'$、$f = 0$和$g = \varphi''\psi' - \varphi'\psi''$。由@eq:gcv-formulas，
$$ K = \frac{eg}{EG} = -\frac{\varphi''\psi'^2 - \varphi'\psi'\psi''}{\varphi} . $$
对$\varphi'^2 + \psi'^2 = 1$求导得$\varphi'\varphi'' + \psi'\psi'' = 0$，因此$-\varphi'\psi'\psi'' = \varphi'^2\varphi''$。于是分子为$\varphi''(\psi'^2 + \varphi'^2) = \varphi''$。$H$的公式是$(eG + gE)/(2EG)$。
:::

高斯曲率仅依赖于$\varphi$，而$\varphi$是第一基本形式中的唯一函数$E = \varphi^2$$F = 0$$G = 1$。第七章表明这并非偶然。当轮廓向轴线弯曲时，$\varphi'' < 0$和$K > 0$；当它远离轴线弯曲时，$K < 0$。

::: example ex:gcv-revolution-examples (球面、圆柱面和圆锥面)
1. 半径为$r$的球面以单位速度有轮廓$\varphi(v) = r\cos(v/r)$、$\psi(v) = r\sin(v/r)$。于是$\varphi'' = -\varphi/r^2$，$K = 1/r^2$。
2. 圆柱面有$\varphi = r$，半顶角为$\alpha$的圆锥面有$\varphi(v) = v\sin\alpha$、$\psi(v) = v\cos\alpha$。在这两者中都有$\varphi'' = 0$，因此$K = 0$。
:::

@fig:gcv-revolution-profiles给出了一条带有细腰和隆起的轮廓曲线，以及它旋转生成的曲面。

::: figure fig:gcv-revolution-profiles {fig=g3-gcv-revolution-profiles width=0.8}
左图：按弧长参数化的轮廓曲线$\varphi(s) = 1.2 + 0.5\sin s$、$-\pi \le s \le \pi$，以及轴线。右图：旋转曲面，其中$K = 0.5\sin s/(1.2 + 0.5\sin s)$。在隆起处（$0 < s < \pi$），轮廓向轴线弯曲，$K > 0$；在细腰处（$-\pi < s < 0$），它背离轴线弯曲，$K < 0$。
:::

## 总曲率

::: definition def:gcv-total-curvature (总曲率)
设$R = \mathbf{x}(Q)$是某坐标图中的一个区域，如@def:ffm-area所示。其**总曲率**为
$$ \iint_R K \, dA = \iint_Q K\,\sqrt{EG - F^2} \, du \, dv . $$
对于不在一个图表内部的区域，且为紧致曲面时，我们将其沿曲线分割成若干部分，并将各部分的积分相加。
:::

::: lean def:gcv-total-curvature
:::

被积函数是$K$乘以@eq:ffm-area的面积元素，因此总曲率不依赖于坐标图或切口，如同面积一样。对于@prop:gcv-revolution在$a \le v \le b$上的表面，面积元素是$\varphi\,du\,dv$，且
$$ \iint K \, dA = \int_0^{2\pi} \!\! \int_a^b -\frac{\varphi''}{\varphi}\,\varphi \, dv \, du = -2\pi \big( \varphi'(b) - \varphi'(a) \big) . $$ {#eq:gcv-revolution-total}
对于单位球面，$\varphi(v) = \cos v$在$[-\pi/2, \pi/2]$上，且总曲率是$-2\pi(-1 - 1) = 4\pi$。总曲率仅取决于轮廓在两端的斜率。

::: proposition prop:gcv-torus-total (环面的总曲率)
在@eq:gmap-torus的环面上，外侧一半$\cos v > 0$的总曲率为$4\pi$，内侧一半$\cos v < 0$的总曲率为$-4\pi$，整个环面的总曲率为$0$。
:::

::: proof
由@eq:gmap-torus得$\sqrt{EG - F^2} = R(A + R\cos v)$，又由@eq:gcv-torus得$K\sqrt{EG - F^2} = \cos v$。该坐标图覆盖环面，至多除去两个圆，它们的面积为$0$。外侧一半给出$\int_0^{2\pi}\!\int_{-\pi/2}^{\pi/2} \cos v \, dv\,du = 2\pi \cdot 2 = 4\pi$，内侧一半给出$2\pi\int_{\pi/2}^{3\pi/2} \cos v\,dv = -4\pi$。
:::

@fig:gcv-torus展示了两个半部分和密度$\cos v$。环面的总曲率与$A$和$R$无关，球面的总曲率与半径无关。第10章证明，每个紧致曲面的总曲率是$2\pi$乘以一个仅取决于其拓扑的整数：球面为$2$，环面为$0$。

::: figure fig:gcv-torus {fig=g3-gcv-torus width=1.0}
左图：环面，其中$A = 2$、$R = 0.8$，外侧一半（$K > 0$）和内侧一半（$K < 0$）用两种颜色表示。右图：$K$作为$v$的函数（实线），以及$K\,dA$的密度$\cos v$（阴影）。轴上、轴下的阴影面积相等，所以总曲率为$0$。
:::

::: check chk:gcv-revolution
1. 用@eq:gcv-revolution-total求单位球面上纬度$v_0$以上的球冠的总曲率，并与@ex:ffm-cap中的面积作比较。
2. $K$在@fig:gcv-revolution-profiles的曲面何处最大？该处的值是多少？
:::
