---
title: 弹性
---

## 能量只看到应变

由@ex:esy-elastic-coefficients，弹性势能密度为$A \nabla u : \nabla u = 2\mu |e(u)|^2 + \lambda (\operatorname{div} u)^2$。对每个反对称矩阵$\nabla u$，它为$0$。因此，对任何$\lambda$和$\mu$，Legendre 条件都不成立，而且它必然不成立：刚体的微小旋转不耗费任何能量（@fig:esy-shear）。那么秩为$1$的矩阵呢？

::: figure fig:esy-shear {fig=n11-esy-shear width=0.95}
一个正方形在三个线性位移下的变形。（a）剪切$u(x) = (s x_2, 0)$，其中$s = 0.5$。（b）其梯度的对称部分给出$u(x) = \frac s2 (x_2, x_1)$，它改变对角线的长度。（c）其反对称部分给出$u(x) = \frac s2 (x_2, -x_1)$，即一阶旋转。（b）与（c）之和为（a）。
:::

我们有$|\operatorname{sym}(p \otimes q)|^2 = \frac12 |p|^2 |q|^2 + \frac12 (p \cdot q)^2$和$\operatorname{tr}(p \otimes q) = p \cdot q$，因此
$$ A (p \otimes q) : (p \otimes q) = \mu \, |p|^2 |q|^2 + (\lambda + \mu) (p \cdot q)^2 . $$ {#eq:esy-lame-hadamard}
若$s = (p \cdot q)^2 / (|p|^2 |q|^2) \in [0, 1]$，则$|p| = |q| = 1$的最小值在$s = 0$或$s = 1$处取得。因此，Legendre-Hadamard 条件成立当且仅当$\mu > 0$和$\lambda + 2\mu > 0$，且常数为$a_0 = \min(\mu, \lambda + 2\mu)$。除以材料密度后，$\mu$和$\lambda + 2\mu$分别是介质中两种波波速的平方。第一类波中，质点横穿波的传播方向运动；第二类波中，质点沿波的传播方向运动。

对常数$\lambda$和$\mu$，解的存在性现在由@cor:esy-existence推出。但机器零件由多种材料组成，此时$\lambda$和$\mu$会发生跳跃。@cor:esy-existence和 Gårding 不等式都不适用。能量控制应变，我们需要用应变来估计梯度。

## Korn不等式

::: theorem thm:esy-korn (Korn不等式)
设$U \subset \mathbb{R}^n$为开集。则对所有$u \in H_0^1(U; \mathbb{R}^n)$
$$ \int_U |\nabla u|^2 \, dx \le 2 \int_U |e(u)|^2 \, dx . $$ {#eq:esy-korn}
等号成立当且仅当$\operatorname{div} u = 0$。
:::

::: proof
先写出$u \in C_c^\infty(U; \mathbb{R}^n)$。由@eq:esy-strain
$$ |e(u)|^2 = \tfrac14 \sum_{i,j} ( \partial_i u^j + \partial_j u^i )^2 = \tfrac12 |\nabla u|^2 + \tfrac12 \sum_{i,j} \partial_i u^j \, \partial_j u^i . $$
在最后一个求和中，我们分部积分两次，导数互换位置：
$$ \int_U \partial_i u^j \, \partial_j u^i \, dx = - \int_U u^j \, \partial_i \partial_j u^i \, dx = \int_U \partial_j u^j \, \partial_i u^i \, dx . $$
右端关于$i$和$j$的和是$\int (\operatorname{div} u)^2 \, dx$。所以
$$ \int_U |e(u)|^2 \, dx = \tfrac12 \int_U |\nabla u|^2 \, dx + \tfrac12 \int_U (\operatorname{div} u)^2 \, dx . $$ {#eq:esy-korn-identity}
两边在$H^1$的范数意义下都是连续的。因此该恒等式对所有$u \in H_0^1(U; \mathbb{R}^n)$成立，并包含了两个命题。
:::

这是零边界值的 **Korn 不等式**。在某一点，$\nabla u$可以很大，而$e(u) = 0$。在整个区域上积分便排除了这种情况，因为如果边界被固定，物体就不能旋转。常数$2$是最优的（@exr:esy-korn-sharp）。

::: corollary cor:esy-elasticity (被夹持的物体)
设$U \subset \mathbb{R}^n$有界，直径为$d$。设$\lambda$和$\mu$是定义在$U$上的有界可测函数，且对某个常数$m_0 > 0$有$2\mu \ge m_0$和$2\mu + n\lambda \ge m_0$。那么，对每个$f \in L^2(U; \mathbb{R}^n)$，恰有一个位移$u \in H_0^1(U; \mathbb{R}^n)$满足
$$ \int_U \big( 2\mu \, e(u) : e(\varphi) + \lambda \operatorname{div} u \, \operatorname{div} \varphi \big) \, dx = \int_U f \cdot \varphi \, dx \qquad \text{for all } \varphi \in H_0^1(U; \mathbb{R}^n) , $$ {#eq:esy-elastic-weak}
且$\lVert \nabla u \rVert \le \frac{2d}{\pi m_0} \lVert f \rVert$。它是$\int_U \big( \mu |e(v)|^2 + \frac\lambda2 (\operatorname{div} v)^2 - f \cdot v \big) \, dx$在$v \in H_0^1(U; \mathbb{R}^n)$上的唯一极小化函数。
:::

::: proof
对于对称矩阵$e$，柯西–施瓦茨不等式给出$(\operatorname{tr} e)^2 \le n |e|^2$。因此若$\lambda \ge 0$，则$2\mu |e|^2 + \lambda (\operatorname{tr} e)^2$至少为$2\mu |e|^2$；若$\lambda < 0$，则至少为$(2\mu + n\lambda) |e|^2$。两种情形下它都至少为$m_0 |e|^2$。令$a(u, \varphi)$为@eq:esy-elastic-weak的左端。由@thm:esy-korn
$$ a(u, u) \ge m_0 \int_U |e(u)|^2 \, dx \ge \frac{m_0}{2} \, \lVert \nabla u \rVert^2 . $$
由$\lVert u \rVert \le \frac d\pi \lVert \nabla u \rVert$（@prop:psv-poincare），该形式是强制的，且由@thm:hilb-lax-milgram可得$u$。用$u$作为测试函数检验此界。该形式是对称的。对于$v = u + w$，能量是$u$的能量加上$\frac12 a(w, w)$，且当$w \ne 0$时该能量为正。
:::

Legendre-Hadamard 条件允许 $\lambda > -2\mu$，推论需要 $\lambda > -\frac2n \mu$。在两者之间，$u(x) = x$的能量密度为负。一个具有恒定 $\lambda$ 和 $\mu$ 的固定体是稳定的，但其自由部分则不稳定。

## 受拉杆件

::: example ex:esy-bar (一端受拉的物体)
一根杆件$0 < x_1 < \ell$在变量$x_2$、$x_3$下的横截面为矩形。它固定在$x_1 = 0$处，使其上的点可在此平面内滑动；在$x_1 = \ell$处，它受到按单位面积计的拉力$T$。其他各面无外力作用。我们尝试$u = (\varepsilon x_1, -\nu \varepsilon x_2, -\nu \varepsilon x_3)$：杆伸长到原来的$1 + \varepsilon$倍，变细到原来的$1 - \nu\varepsilon$倍。

应变是 $\varepsilon \operatorname{diag}(1, -\nu, -\nu)$，应力恒定且为对角矩阵，因此 $\operatorname{div} \sigma = 0$。若 $\sigma_{22} = \sigma_{33} = 0$，则边界无约束，即 $\lambda (1 - 2\nu) = 2\mu\nu$。所以
$$ \nu = \frac{\lambda}{2 (\lambda + \mu)} , \qquad T = \sigma_{11} = E \varepsilon , \quad E = \lambda (1 - 2\nu) + 2\mu = \frac{\mu (3\lambda + 2\mu)}{\lambda + \mu} . $$ {#eq:esy-young}
量$E$是*杨氏模量*，$\nu$是*泊松比*。

对于屈服强度为$\lambda = 121$ GPa 和 $\mu = 81$ GPa 的钢材，其弹性模量分别为$\nu = 0.2995$ 和 $E = 210.5$ GPa。施加$0.1$ GPa 的拉力（相当于每平方厘米约一吨的重量），会使长度为$1$ m 的杆件伸长$0.1 / 210.5$ m，即$0.475$ mm。厚度为$1$ cm 的杆件会变薄$1.4$ 个百万分之一米。
:::

推论$n = 3$的条件是$\mu > 0$和$3\lambda + 2\mu > 0$。它们成立当且仅当$E > 0$和$-1 < \nu < \frac12$。对于$\nu \to \frac12$，我们有$\lambda \to \infty$，在极限情况下，物体保持其体积，就像橡胶几乎一样。

这条杆并未在其整个边界上被夹紧。对于这类问题，Korn不等式需要另一种形式。

::: remark rem:esy-korn-second (无边界值的 Korn 不等式)
设$U$为有界且连通的利普希茨域。存在一个仅依赖于$U$的常数$C$，使得对所有$u \in H^1(U; \mathbb{R}^n)$
$$ \int_U |\nabla u - W|^2 \, dx \le C \int_U |e(u)|^2 \, dx , $$ {#eq:esy-korn-second}
其中$W$是$\nabla u$在$U$上的平均值的反对称部分。因此，小应变下的物体几乎像刚体一样运动：发生平移和旋转$W$。证明比上述证明更复杂，我们不予给出。Nitsche 提供了一个简短的证明@nitsche1981，Horgan 的综述@horgan1995则给出了$C$的应用和数值。如果$u = 0$在$\partial U$的一部分上成立，且该部分面积为正，则@eq:esy-korn-second以及$H^1(U) \to L^2(U)$的紧致性可得出一个不依赖于$W$的界。因此，如@fig:esy-opening所示，仅在一端固定物体时，其位移恰好唯一。
:::

::: check chk:esy-elasticity
1. 计算@eq:esy-korn-identity在$u = \nabla \psi$且$\psi \in C_c^\infty(U)$时的两边。$\int |\nabla u|^2 / \int |e(u)|^2$有多大？
2. 设 $u(x) = Wx$，其反对称矩阵为 $W \ne 0$。@thm:esy-korn中的哪一假设不成立？
3. 计算 $\nu$ 和 $E$，对于 $\lambda = \mu$ 和 $\lambda = 0$。
:::
