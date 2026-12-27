---
title: 长方体及简单立体的高斯定理
---

立体边界是闭合曲面，我们给它取向外法向量。场从立体流出的通量，就是$\mathbf{F} \cdot \mathbf{n}$在边界上的积分。高斯定理指出，这个通量等于散度的三重积分。其证明就是矩形上格林定理的证明，只是多一维。

## 一个盒子

设$Q = [a_1, b_1] \times [a_2, b_2] \times [a_3, b_3]$为长方体，把场写成$\mathbf{F} = (F_1, F_2, F_3)$。边界$\partial Q$有六个面，如@fig:sg-gauss-box所示。面$x_1 = b_1$的外法向量是$\mathbf{e}_1$，面$x_1 = a_1$的外法向量是$-\mathbf{e}_1$。其余四个面的法向量为$\pm \mathbf{e}_2$和$\pm \mathbf{e}_3$。

::: figure fig:sg-gauss-box {fig=n2-gauss-box width=0.6}
长方体的六个面，每个面中心处画有向外单位法向量。面$x_1 = a_1$和$x_1 = b_1$的法向量是$-\mathbf{e}_1$和$\mathbf{e}_1$，所以这两个面只看到场的第一个分量$F_1$。平行于$x_1$轴的线段从一个面进入长方体，从另一个面穿出。
:::

::: theorem thm:gauss-box (长方体的高斯定理)
设$Q$是$\mathbb{R}^3$内的一个盒子，设$\mathbf{F}$是在包含$Q$的开集上的$C^1$类向量场。则
$$ \iint_{\partial Q} \mathbf{F} \cdot d\mathbf{S} = \iiint_Q \operatorname{div} \mathbf{F} \, dV , $$ {#eq:sg-gauss-box}
其中$\partial Q$取向外法向量。
:::

::: proof
我们证明法向量为$\pm \mathbf{e}_1$的两个面给出$\iiint_Q \partial F_1 / \partial x_1 \, dV$。对其他两对面用同样的论证，得到$\partial F_2 / \partial x_2$和$\partial F_3 / \partial x_3$的积分，它们的和是@eq:sg-gauss-box。

在面$x_1 = b_1$上$\mathbf{F} \cdot \mathbf{n} = F_1$，在面$x_1 = a_1$上$\mathbf{F} \cdot \mathbf{n} = -F_1$。每个面都是矩形$A = [a_2, b_2] \times [a_3, b_3]$平移得到的，且$dS = dx_2 \, dx_3$。所以两个面给出
$$ \iint_A \big( F_1(b_1, x_2, x_3) - F_1(a_1, x_2, x_3) \big) \, dx_2 \, dx_3 = \iint_A \int_{a_1}^{b_1} \frac{\partial F_1}{\partial x_1}(x_1, x_2, x_3) \, dx_1 \, dx_2 \, dx_3 , $$
固定$(x_2, x_3)$，由$x_1$中的微积分基本定理可得。函数$\partial F_1 / \partial x_1$在$Q$上连续，所以由富比尼定理（@thm:fubini-box）把累次积分化为$\iiint_Q \partial F_1 / \partial x_1 \, dV$。
:::

::: lean thm:gauss-box
:::

同样的证明对$\mathbb{R}^n$中的长方体也成立，它有$2n$个面。对$n = 2$，这就是矩形上格林定理的通量形式（@prop:green-flux-form）。

::: example ex:sg-cube-again (第14章的立方体)
在@ex:surf-cube-flux中，场$\mathbf{F}(\mathbf{x}) = \mathbf{x}$穿过单位立方体的通量为3。其散度为3，立方体体积为1，由@thm:gauss-box立得3。对立方体$[0, 2]^3$，它给出$3 \cdot 8 = 24$；对单位立方体上的场$(x^2, \ y^2, \ z^2)$，它给出$\iiint (2x + 2y + 2z) \, dV = 3$。
:::

现在我们证明@eq:sg-div-limit。设$Q_h$为边长为$h$、中心为$\mathbf{p}$的立方体。由@thm:gauss-box知，从$Q_h$流出的通量为$\iiint_{Q_h} \operatorname{div} \mathbf{F} \, dV$。设$\varepsilon > 0$。由于散度连续，当$h$足够小时，它在$Q_h$上的值与$\operatorname{div} \mathbf{F}(\mathbf{p})$之差小于$\varepsilon$。因此，通量与$h^3 \operatorname{div} \mathbf{F}(\mathbf{p})$之差至多为$h^3 \varepsilon$。这等于@eq:sg-div-limit。

## 基本立体

两个函数图像之间的立体，是@def:elementary-region中基本区域在空间中的类比。使用高斯定理时，我们需要在三个方向上都得到这样的描述。

::: definition def:elementary-solid (基本立体)
一个集合$E \subseteq \mathbb{R}^3$是**基本立体**，如果它在每个坐标方向上都具有以下形式。对于坐标$z$：
$$ E = \{ (x, y, z) : (x, y) \in D, \ \varphi(x, y) \le z \le \psi(x, y) \} , $$
其中$D$是$xy$平面上的一个基本区域，且$\varphi \le \psi$是在$D$上连续、在$D$内部属于$C^1$类的函数。对于坐标$x$和$y$，情形相同，只需互换字母的角色。此外，$E$的边界由有限多个正则曲面片组成。
:::

::: lean def:elementary-solid
:::

盒子、四面体、球体和实心圆柱都是基本立体。对于半径为$a$的球体，区域$D$是半径为$a$的圆盘，且$\psi = -\varphi = \sqrt{a^2 - x^2 - y^2}$。该函数在圆周$x^2 + y^2 = a^2$上没有导数，所以定义只要求在$D$内部有导数。实心圆锥不是基本立体，因为它的顶点是$D$内部的一点，而$\varphi$在该点没有导数。基本立体的边界有三部分，如图@fig:sg-gauss-elementary所示：顶部是$\psi$的图像，底部是$\varphi$的图像，侧壁是满足$(x, y, z)$、且$(x, y)$在$\partial D$上、$\varphi \le z \le \psi$的点的集合。侧壁是竖直的，也可能是空的。

::: figure fig:sg-gauss-elementary {fig=n2-gauss-elementary width=0.75}
位于下方$\varphi$的图像与上方$\psi$的图像之间的立体，底面是$xy$平面内的圆盘$D$。向外的法向量在顶部向上，在底部向下，在竖直的侧壁上水平指向外侧。一条竖直线段从底部进入这个立体，从顶部穿出。
:::

::: theorem thm:gauss-elementary (基本立体的高斯定理) {lean="none: the proof needs flux integrals over the curved faces of an elementary solid, and it is long"}
设$E$为一个基本立体，设$\mathbf{F}$为定义在包含$E$的开集上的$C^1$类向量场。则
$$ \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div} \mathbf{F} \, dV , $$ {#eq:sg-gauss}
其中$\partial E$的法向量指向外部。
:::

::: proof
记$\mathbf{F} = (P, Q, R)$。我们证明
$$ \iint_{\partial E} (0, 0, R) \cdot d\mathbf{S} = \iiint_E \frac{\partial R}{\partial z} \, dV $$ {#eq:sg-gauss-third}
使用$E$在$z$方向上的描述。方向$x$和$y$上的描述给出$P$和$Q$的同样公式，三者之和为@eq:sg-gauss。

在侧壁上，法向量是水平的，所以$(0, 0, R) \cdot \mathbf{n} = 0$，侧壁的贡献为0。顶部是$D$上$\psi$的图像，其外法向量向上。对场$(0, 0, R)$应用@eq:surf-graph-flux，顶部的贡献为$\iint_D R(x, y, \psi(x, y)) \, dA$。如果$\psi$只在$D$内部有导数（例如球体），我们对$D$内部的较小区域应用@eq:surf-graph-flux，并让这些区域扩大到$D$，如@ex:surf-hemisphere-graph所示。被积函数$R(x, y, \psi(x, y))$在$D$上连续，所以极限仍是同一个积分。这个极限的细节我们略去。底部是$\varphi$的图像，其外法向量向下，与函数图像的法向量方向相反，所以底部的贡献为$-\iint_D R(x, y, \varphi(x, y)) \, dA$。三部分合起来，
$$ \iint_{\partial E} (0, 0, R) \cdot d\mathbf{S} = \iint_D \big( R(x, y, \psi) - R(x, y, \varphi) \big) \, dA = \iint_D \int_{\varphi(x, y)}^{\psi(x, y)} \frac{\partial R}{\partial z} \, dz \, dA , $$
由$z$方向上的微积分基本定理。右边由夹在两图像之间的立体的富比尼定理等于$\iiint_E \partial R / \partial z \, dV$，即@eq:mult-fubini-solid。
:::

## 例子

::: example ex:sg-gauss-cylinder (圆柱体)
设$E$为实心圆柱$x^2 + y^2 \le 4$，$0 \le z \le 3$，$\mathbf{F} = (x^3, \ y^3, \ z^2)$。求穿过侧面和两个底面的通量需要算三个积分。用高斯定理，$\operatorname{div} \mathbf{F} = 3x^2 + 3y^2 + 2z$，在柱坐标系中
$$ \iiint_E \operatorname{div} \mathbf{F} \, dV = \int_0^3 \int_0^{2\pi} \int_0^2 (3s^2 + 2z) \, s \, ds \, d\theta \, dz = \int_0^3 2\pi (12 + 4z) \, dz = 72\pi + 36\pi = 108\pi . $$
:::

取$\mathbf{F} = (x, 0, 0)$、$(0, y, 0)$或$(0, 0, z)$时，都有$\operatorname{div} \mathbf{F} = 1$；由定理，通量等于$E$的体积。这三个场的平均是$\mathbf{x}/3$，所以
$$ \operatorname{vol}(E) = \frac{1}{3} \iint_{\partial E} \mathbf{x} \cdot \mathbf{n} \, dS . $$ {#eq:sg-volume-flux}
对于半径为$a$的球体，在球面上$\mathbf{x} \cdot \mathbf{n} = a$，公式给出$\frac{1}{3} a \cdot 4\pi a^2 = \frac{4}{3}\pi a^3$。

## 用数值验证定理

例子中的函数`FluxOut`逐面计算流出盒子的通量，每个面用中点法则。函数`DivIntegral`在$m^3$个小盒上用中点法则计算散度的三重积分。通量循环把法向量为$\pm \mathbf{e}_k$的两个面配成一对，正如@thm:gauss-box的证明中那样：

```go file=examples/N2/boxflux/boxflux.go region=flux
sum := 0.0
for k := 0; k < 3; k++ {
    i, j := (k+1)%3, (k+2)%3 // the coordinates along the two faces
    hi, hj := (b[i]-a[i])/float64(m), (b[j]-a[j])/float64(m)
    for s := 0; s < m; s++ {
        for t := 0; t < m; t++ {
            var p, q [3]float64 // the matching points on the two faces
            p[i] = a[i] + (float64(s)+0.5)*hi
            p[j] = a[j] + (float64(t)+0.5)*hj
            q = p
            p[k], q[k] = b[k], a[k]
            sum += (F(p)[k] - F(q)[k]) * hi * hj
        }
    }
}
return sum
```

对于@ex:sg-gauss-cylinder中的场，在盒子$[0, 1] \times [0, 2] \times [0, 3]$上，两个函数都给出$48$，只差中点法则的误差。该误差按$1/m^2$的规律下降（@exr:sg-box-compute）。

::: check chk:sg-gauss
1. 用@thm:gauss-box计算$\mathbf{F} = (xy, \ yz, \ zx)$流出单位立方体$[0, 1]^3$的通量。
2. 用@eq:sg-volume-flux计算顶点为$\mathbf{0}$、$\mathbf{e}_1$、$\mathbf{e}_2$和$\mathbf{e}_3$的四面体的体积。为什么$\mathbf{x} \cdot \mathbf{n} = 0$在它的三个面上？
:::
