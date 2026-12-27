---
title: 梯度、旋度和散度
---

向量微积分的三个算子构成一条链条。梯度将一个函数变为一个向量场，旋度将一个向量场变为另一个向量场，散度将一个向量场变为一个函数：
$$ \text{functions} \xrightarrow{\ \nabla \ } \text{vector fields} \xrightarrow{\ \operatorname{curl} \ } \text{vector fields} \xrightarrow{\ \operatorname{div} \ } \text{functions} . $$
连续两步总是得到 0，如@fig:sg-vector-identities所示。

::: figure fig:sg-vector-identities {fig=n2-vector-identities width=0.95}
$\mathbb{R}^3$中的grad、curl和div链。每条箭头都是一个算子。链下方的两条曲线箭头表示组合$\operatorname{curl} \nabla$和$\operatorname{div} \operatorname{curl}$，它们等于0。链上方是对应每一步的定理：曲线上的梯度定理、曲面上的斯托克斯定理以及立体中的高斯定理。
:::

::: proposition prop:curl-grad-zero (梯度的旋度为零)
设$f$在开集$U \subseteq \mathbb{R}^3$上属于类$C^2$。则$\operatorname{curl} \nabla f = \mathbf{0}$在$U$上成立。
:::

::: proof
由$\nabla f = (f_x, f_y, f_z)$可知，旋度的第一个坐标是$\partial_y f_z - \partial_z f_y = f_{zy} - f_{yz}$。根据施瓦茨定理（@thm:schwarz），它等于0。其余两个坐标则通过字母循环移动得到。
:::

::: lean prop:curl-grad-zero
:::

::: proposition prop:div-curl-zero (旋度的散度为零)
设$\mathbf{F} = (P, Q, R)$在开集$U \subseteq \mathbb{R}^3$上属于类$C^2$。则$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$在$U$上成立。
:::

::: proof
由@eq:sg-curl，
$$ \operatorname{div} \operatorname{curl} \mathbf{F} = (R_{yx} - Q_{zx}) + (P_{zy} - R_{xy}) + (Q_{xz} - P_{yz}) . $$
根据施瓦茨定理，六个项成对抵消。
:::

::: lean prop:div-curl-zero
:::

两个恒等式符合积分定理。如果$\mathbf{F} = \nabla f$，则由梯度定理（@thm:gradient-theorem）可知，$\mathbf{F}$沿每条闭合曲线的环量为0。斯托克斯定理说明，$\operatorname{curl} \mathbf{F}$通过每个小圆盘的通量为0，因此$\operatorname{curl} \mathbf{F} = \mathbf{0}$由@prop:sg-curl-circulation得出。同样地，@eq:sg-closed-curl表明，旋度穿出每个闭合曲面的通量为0，然后@eq:sg-div-limit给出$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$。

## 反向问题

每个旋度为零的场都是某个函数的梯度吗？每个散度为零的场都是某个场的旋度吗？在凸集上，两个答案都是肯定的。关于旋度，这就是第12章的@thm:poincare-lemma：在星形开集（例如凸集）上，满足$\operatorname{curl} \mathbf{F} = \mathbf{0}$的$C^1$类场是某个函数的梯度。关于散度，我们在一个盒子上证明。满足$\operatorname{curl} \mathbf{A} = \mathbf{G}$的场$\mathbf{A}$是$\mathbf{G}$的**向量势**。

::: proposition prop:sg-vector-potential (一个盒子上的矢量势) {lean="none: the proof needs differentiation under the integral sign in each coordinate, and it is long"}
设$U$为开盒子，$\mathbf{G} = (G_1, G_2, G_3)$在$U$上属于$C^2$类且满足$\operatorname{div} \mathbf{G} = 0$，$(x_0, y_0, z_0)$是$U$中的一点。定义$\mathbf{A} = (A_1, A_2, 0)$为
$$ A_1 = \int_{z_0}^{z} G_2(x, y, t) \, dt - \int_{y_0}^{y} G_3(x, s, z_0) \, ds , \qquad A_2 = -\int_{z_0}^{z} G_1(x, y, t) \, dt . $$
则在$U$上有$\operatorname{curl} \mathbf{A} = \mathbf{G}$。
:::

::: proof
$(A_1, A_2, 0)$的旋度是$(-\partial_z A_2, \ \partial_z A_1, \ \partial_x A_2 - \partial_y A_1)$。根据微积分基本定理，$-\partial_z A_2 = G_1$和$\partial_z A_1 = G_2$，因为$A_1$的第二项与$z$无关。对于第三个坐标，我们对积分号下求导，依据@lem:tech-differentiate-under，这成立是因为$\mathbf{G}$属于$C^2$类函数：
$$ \partial_x A_2 - \partial_y A_1 = -\int_{z_0}^{z} \big( \partial_x G_1 + \partial_y G_2 \big)(x, y, t) \, dt + G_3(x, y, z_0) . $$
由于$\operatorname{div} \mathbf{G} = 0$，被积函数是$-\partial_t G_3(x, y, t)$，因此积分是$G_3(x, y, z) - G_3(x, y, z_0)$，第三个坐标是$G_3(x, y, z)$。
:::

向量势并不唯一。若$\operatorname{curl} \mathbf{A} = \mathbf{G}$，则对每个属于$C^2$类的函数$f$，也有$\operatorname{curl}(\mathbf{A} + \nabla f) = \mathbf{G}$，由@prop:curl-grad-zero得之。

::: example ex:sg-potential-rotation (常量场的势)
设$\mathbf{G} = (0, 0, 1)$和$(x_0, y_0, z_0) = \mathbf{0}$。公式给出$A_1 = -y$和$A_2 = 0$，所以$\mathbf{A} = (-y, 0, 0)$，且确实$\operatorname{curl} \mathbf{A} = (0, 0, 0 - (-1)) = (0, 0, 1)$。由@ex:sg-rotation旋转$\frac{1}{2}(-y, x, 0)$得到另一个向量势。两者相差$\frac{1}{2}(y, x, 0) = \nabla(\frac{1}{2} x y)$。
:::

对于有孔洞的集合，答案可能是“否”。围绕$z$轴的角场在不含该轴的空间中具有旋度$\mathbf{0}$，但其沿单位圆的环量是$2\pi$，因此它在该区域不是梯度场。反平方场$\mathbf{E}$在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上的散度为0。如果它是旋度场，那么根据@eq:sg-closed-curl，单位球面的通量应为0。然而通量是$4\pi$，所以$\mathbf{E}$在$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上不是旋度场。一个集合的孔洞决定了这些问题是“是”还是“否”。这一思想引出了体积G4的de Rham上同调。

## 拉普拉斯算子及其他规则

复合运算$\operatorname{div} \nabla$不为0：它是拉普拉斯运算$\Delta f = f_{xx} + f_{yy} + f_{zz}$。利用高斯定理，它给出梯度的通量，
$$ \iint_{\partial E} \nabla f \cdot \mathbf{n} \, dS = \iiint_E \Delta f \, dV . $$ {#eq:sg-laplacian-flux}
左边的被积函数$\nabla f \cdot \mathbf{n}$是$f$在向外法向方向上的导数。因此，如果$f$是调和函数，则$f$在每个球面上的平均坡度为0。在@exr:sg-green-identities中，你由此公式推导出格林恒等式。

运算符也满足乘积法则，这可由偏导数的乘积法则（@exr:sg-product-rules）得出：
$$ \operatorname{div}(f \mathbf{F}) = \nabla f \cdot \mathbf{F} + f \operatorname{div} \mathbf{F} , \qquad \operatorname{curl}(f \mathbf{F}) = \nabla f \times \mathbf{F} + f \operatorname{curl} \mathbf{F} . $$ {#eq:sg-product-rules}

::: check chk:sg-identities
1. 通过计算两个算子，验证@prop:div-curl-zero对$\mathbf{F} = (x^2 y, \ y z^2, \ x z)$成立。
2. 使用公式@prop:sg-vector-potential求$\mathbf{G} = (y, z, x)$的向量势，借助$(x_0, y_0, z_0) = \mathbf{0}$。先验证$\operatorname{div} \mathbf{G} = 0$。
:::
