---
title: 一般定理及其条件
---

我们对基本立体证明了高斯定理。我们遇到的大多数立体都能切成有限多个基本立体，就像第13章把平面区域切成基本区域那样（@prop:green-pieces）。于是定理对整个立体成立。每个内表面属于两块，两块的向外法向量在那里方向相反，所以穿过内表面的通量相互抵消。剩下的就是整个立体边界上的通量。

::: theorem thm:gauss-general (高斯定理，或散度定理) {lean="none: the statement uses closed surfaces made of several patches with the outward normal, which this library has not defined yet"}
设$E \subseteq \mathbb{R}^3$是紧集，其边界$\partial E$是有限多个闭曲面的并，每个闭曲面由有限多个正则曲面片组成，并设$\partial E$取向外法向量$\mathbf{n}$。设$\mathbf{F}$是在包含$E$的开集上属于$C^1$类的向量场。则
$$ \iint_{\partial E} \mathbf{F} \cdot \mathbf{n} \, dS = \iiint_E \operatorname{div} \mathbf{F} \, dV . $$ {#eq:sg-gauss-general}
:::

公式@eq:sg-gauss-general称为**散度定理**，也叫高斯定理。这里不证明它在一般情形下的成立。如果把$E$切成沿面相接的基本立体，证明就是把@thm:gauss-elementary对这些小块求和。要对每个$E$证明这个定理，要么需要这样的切割，而这可能很难找到，要么需要体积G4中流形的工具。该定理在$\mathbb{R}^n$中也成立，边界是$n - 1$维的。

## 条件

定理的每个条件都不可缺少。我们看看去掉某个条件会出什么问题。

第一，场必须在整个$E$上属于$C^1$类。平方反比场$\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$在原点以外由@ex:sg-radial可知散度为0。它在半径为$a$的球面上流出的通量由@ex:surf-inverse-square为$4\pi$，而不是0。定理不适用，因为$\mathbf{E}$在原点处没有定义，而原点在球内。平面中的角度场@prop:green-angle-field也有同样的情形，原来的正确译文保留？不。

第二，法向量必须指向$E$的外部。对带孔的立体，外法向量在内边界上指向孔内。对于原点周围半径$a < b$的两个球面之间的球壳$E$，外法向量在外球面上是$\mathbf{x}/b$，在内球面上是$-\mathbf{x}/a$。这里平方反比场在包含$E$的开集上属于$C^1$类，并且
$$ \iint_{\partial E} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi - 4\pi = 0 = \iiint_E 0 \, dV . $$
定理成立，穿过外球面的通量等于穿过内球面的通量。

第三，边界必须由曲面片组成。它必须几乎处处有法向量，而且必须可定向，这样才能定义通量。立体的边界总可以用外法向量定向。棱和顶点（例如盒子或圆柱上的）是允许的：它们在曲面片的边上，内容为零。

::: example ex:sg-shell (球壳)
设$E$为球壳$1 \le \lVert \mathbf{x} \rVert \le 2$，并设$\mathbf{F} = \lVert \mathbf{x} \rVert^2 \mathbf{x}$。由@exr:sg-product-rules的乘积法则，$\operatorname{div} \mathbf{F} = 3\lVert \mathbf{x} \rVert^2 + \nabla(\lVert \mathbf{x} \rVert^2) \cdot \mathbf{x} = 5 \lVert \mathbf{x} \rVert^2$。在球坐标（@thm:spherical-integral）中，
$$ \iiint_E 5 \rho^2 \, dV = \int_0^{2\pi} \int_0^\pi \int_1^2 5 \rho^4 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi (2^5 - 1) = 124\pi . $$
在外球面上$\mathbf{F} \cdot \mathbf{n} = 2^3 = 8$，在内球面上$\mathbf{F} \cdot \mathbf{n} = -1$。通量分别为$8 \cdot 16\pi = 128\pi$和$-4\pi$，总和为$124\pi$。
:::

## 用同样的方式看斯托克斯定理

@thm:stokes-surface有同样的结构：曲面被分成若干片，内部边上的线积分相互抵消。它的条件也属于同一类。场必须在曲面上属于$C^1$类。对于绕$z$轴的角度场$(-y, x, 0)/(x^2 + y^2)$，单位圆盘沿其边界的环量为$2\pi$，但旋度在轴外为$\mathbf{0}$。定理不适用，因为场在圆盘中心没有定义。曲面必须可定向，其边界要取诱导定向。

这两个定理与格林定理还有一个共同点：它们都说明，某个导数在一个集合上的积分等于它在边界上的积分，正如微积分基本定理对区间所说的那样：
$$ \int_a^b f'(t) \, dt = f(b) - f(a) . $$
第16章把它们都写成同一个公式：$\int_M d\omega = \int_{\partial M} \omega$。

::: check chk:sg-general
1. 设$E$为原点周围半径1和3的两个球面之间的立体。用两种方法计算$\mathbf{F} = (x, y, z)$从$E$流出的通量。
2. $\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$从盒子$[1, 2] \times [-1, 1] \times [-1, 1]$流出的通量等于0吗？为什么？
:::
