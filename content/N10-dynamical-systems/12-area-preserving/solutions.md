---
title: 答案与解法
---

## 自我检查

::: answer chk:apm-liouville
1. $T_K = S_2 \circ S_1$，其中踢击为$S_1(\theta, r) = (\theta, r + K\sin\theta)$，自由运动为$S_2(\theta, r) = (\theta + r, r)$。逆映射分别为$(\theta, r - K\sin\theta)$和$(\theta - r, r)$。
2. 是，其行列式为$1$。不是：单位圆映成椭圆$x^2/4 + 4y^2 = 1$。
3. 于是$\beta = 4\pi$，而$P$是恒等映射。
:::

::: answer chk:apm-symplectic
1. 是，$\det = 9 - 8 = 1$。迹为$6 > 2$，所以是双曲型的，特征值为$3 \pm 2\sqrt2$。
2. 由凯莱–哈密顿定理$M^2 - tM + I = 0$，所以$M^2 = -I$且$M^4 = I$。
3. $J^{\mathsf T} = -J = J^{-1}$，所以 $J^{\mathsf T} J J = J$。对于 $m = 1$，特征值是 $\pm i$。
:::

::: answer chk:apm-recurrence
1. $f^n(U)$位于半径为$2^{-n} < \frac34$的圆盘内，所以$U$中没有点返回到$U$。该映射把面积乘以$\frac14$。
2. 不存在紧集$D$，使得$v(D) > 0$且$f(D) \subseteq D$，因为$f$使$D$上最大的$x$增大$1$。
3. 如果$0$吸引它附近的所有点，那么由线性性，对每个$\mathbf{x}$都有$A^n \mathbf{x} \to 0$，所以$A^n \to 0$。但$\det A^n = 1$。
:::

::: answer chk:apm-twist
1. 不，$\partial\theta'/\partial r = -1$。它的逆$(\theta + r, r)$是$T_0$，这是一个扭转映射。
2. $h = \frac12 (\theta' - \theta)^2$，其中$\partial_1 \partial_2 h = -1$。@eq:apm-euler-lagrange给出$\theta_{k+1} - 2\theta_k + \theta_{k-1} = 0$，所以$\theta_k = \theta_0 + kr$。
3. 类型$0/1$：$r = 0$，$\sin\theta = 0$，即点$(0, 0)$和$(\pi, 0)$。类型$1/1$：$(0, 2\pi)$和$(\pi, 2\pi)$。
:::

::: answer chk:apm-kam
1. 圆$r = 2\pi/3 + 2\pi k$。圆上的每个点周期都为$3$。
2. 对于$\omega = p_0/q_0$，取$p = p_0$，$q = q_0$，$0$落在@eq:apm-diophantine的左侧。
3. $M = DT_K(0, 0)$的迹为$2 + K$，所以$R = -K/4$。
:::

::: answer chk:apm-billiards
1. 若$\alpha/\pi = p/q$为最简分数，轨道周期为$q$。若$\alpha/\pi$是无理数，由@thm:orb-irrational-rotation，碰撞点在圆周上稠密，但弦始终在半径为$\cos\alpha$的圆外，所以没有轨道在桌面上稠密。
2. 过焦点$(c, 0)$且$c^2 = a^2 - b^2$，得$d = c v_2$，因此$\lambda = b^2 v_1^2 + a^2 v_2^2 - c^2 v_2^2 = b^2$。
3. 它保持面积$ds \, dp$，所以@prop:apm-no-attractor的证明也适用于圆柱。
:::

::: answer chk:apm-chaos
1. 该映射由@thm:apm-poincare-section保持面积，所以乘子之积为$1$，而不是$6$。
2. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$的行列式为$-b = 1$。
3. 没有：每条轨道都位于$J$的一条等值线上。
:::

## 练习题

::: solution exr:apm-symplectic-test
行列式分别为$1$、$1$、$1$和$3$，所以前三个是辛的。第一个的迹为$4$，是双曲型的，特征值为$2 \pm \sqrt3$。第二个的迹为$2$，是抛物型的。第三个的迹为$1$，是椭圆型的，其中$\beta = \pi/3$。
:::

::: solution exr:apm-pi-type
$DT_K(\pi, 0) = \begin{pmatrix} 1 - K & 1 \\ -K & 1 \end{pmatrix}$的迹为$2 - K$。当$0 < K < 4$时该点是椭圆型的，满足$\cos\beta = 1 - K/2$；当$K = 4$时是抛物型的，特征值为重根$-1$。当$K > 4$时是双曲型的，有两个负特征值。当$K$经过$4$时，特征值$e^{\pm i\beta}$在$-1$处相遇，然后沿负实轴分开。
:::

::: solution exr:apm-circle-two
当$4\alpha \in 2\pi\mathbb{Z}$时，$B(s, \alpha) = (s + 2\alpha, \alpha)$的周期为$2$，所以$\alpha = \pi/2$：每条直径都是周期为$2$的轨道。$DB = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$，所以$DB^2 = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix}$，迹为$2$：抛物型。
:::

::: solution exr:apm-inverse
由$\theta' = \theta + r'$和$r' = r + K\sin\theta$得$\theta = \theta' - r'$和$r = r' - K\sin(\theta' - r')$。所以$T_K^{-1}(\theta, r) = (\theta - r, \ r - K\sin(\theta - r))$。令$c = \cos(\theta - r)$，雅可比矩阵为$\begin{pmatrix} 1 & -1 \\ -Kc & 1 + Kc \end{pmatrix}$，行列式为$1 + Kc - Kc = 1$，且$\partial\theta'/\partial r = -1$。
:::

::: solution exr:apm-origin
$DT_K(0, 0) = \begin{pmatrix} 1 + K & 1 \\ K & 1 \end{pmatrix}$的迹为$2 + K$。特征值是$\lambda^2 - (2 + K)\lambda + 1$的根，即$\lambda = \big(2 + K \pm \sqrt{K^2 + 4K}\big)/2$。当$K > 0$时迹大于$2$，该点是双曲型的，特征值为正。当$-4 < K < 0$时迹在$(-2, 2)$中，该点是椭圆型的。
:::

::: solution exr:apm-pendulum
1. 场$(v, -\sin\theta)$的散度为$0$，所以由@thm:dep-liouville，$\varphi_t$保持面积。它是$H = \frac12 v^2 - \cos\theta$的流。
2. 在不动点处，$D\varphi_t = e^{tA}$，其中$A$是线性部分的矩阵（@thm:dep-differentiable）。在$(0, 0)$，$A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$且$e^{tA} = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}$，是椭圆型的，除非$t \in \pi\mathbb{Z}$，此时是$\pm I$，为抛物型。在$(\pi, 0)$，$A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$且$e^{tA} = \begin{pmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{pmatrix}$，当$t \ne 0$时是双曲型的，特征值为$e^{\pm t}$。
3. $\varphi_t$是平面上的保面积微分同胚，因此@prop:apm-no-attractor成立。
:::

::: solution exr:apm-flip
取$\theta_0 = \pi + u$，$\theta_1 = \pi - u$和$\theta_{k+2} = \theta_k$。@eq:apm-lagrange在$k = 0$处给出$2\theta_1 - 2\theta_0 = K\sin\theta_0$，即$-4u = -K\sin u$；在$k = 1$处给出同样结果。动量为$r_0 = 2u$和$r_1 = -2u$，确实$T_K(\pi + u, 2u) = (\pi - u, -2u)$。函数$\sin u / u$在$(0, \pi)$上从$1$降到$0$，所以当且仅当$K > 4$时，$\sin u / u = 4/K$在该区间恰有一个根。
:::

::: solution exr:apm-joachimsthal
1. 当$\tau = 0$时，以及对给定的$\tau > 0$，$\langle A(x + \tau v), x + \tau v \rangle = 1 + 2\tau\langle Ax, v \rangle + \tau^2 \langle Av, v \rangle$等于$1$。于是$\langle Ax', v \rangle = \langle Ax, v \rangle + \tau\langle Av, v \rangle = -\langle Ax, v \rangle$。
2. 令$n = Ax'$，$v' = v - 2\langle v, n \rangle n / \langle n, n \rangle$，所以$\langle n, v' \rangle = -\langle n, v \rangle$。因此$\langle Ax', v' \rangle = -\langle Ax', v \rangle = \langle Ax, v \rangle$。
:::

::: solution exr:apm-ellipse-two
1. 从$x$出发、周期为$2$的弦沿法线$Ax$到达$y = x + \tau Ax$，在$y$处也必须是法线方向，所以$Ay = Ax + \tau A^2 x$平行于$Ax$。因此$A^2 x = (x_1/a^4, x_2/b^4)$平行于$Ax = (x_1/a^2, x_2/b^2)$。这意味着$x_1 x_2 (a^{-2} b^{-4} - a^{-4} b^{-2}) = 0$，所以当$a \ne b$时$x_1 x_2 = 0$，且$x$位于一条坐标轴上。两条轴在其端点处都垂直于椭圆。
2. 椭圆位于半径为$a$的圆盘内，所以长度为$2a$的长轴是直径。沿$u$方向的宽度为$2\sqrt{a^2 u_1^2 + b^2 u_2^2} \ge 2b$，所以短轴是最窄的弦。在@fig:apm-billiard-phase中，短轴是椭圆型的，长轴是双曲型的。
:::

::: solution exr:apm-ellipse-compute
`Bounce`结合`Ellipse{2, 1}`和@fig:apm-ellipse的起始部分得到$J = -0.439989324241$，其漂移量为$3.5 \times 10^{-14}$，经过$1000$次弹跳；它还结合$J = -0.681119179680$，其漂移量为$1.3 \times 10^{-14}$。然后$\lambda = 0.774362$和$1.855693$，以及函数`Tangency`，对@prop:apm-ellipse-caustic的证明进行检验，最多得到$1.7 \times 10^{-13}$和$4.9 \times 10^{-14}$。两个相距$10^{-10}$的轨道，在椭圆中经过$40$次弹跳后相距$8.22 \times 10^{-9}$，在体育场中相距$2.82$。
:::

::: solution exr:apm-lean
```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Matrix

/-- The Jacobian of the standard map has determinant one. -/
theorem standard_jacobian_det (K θ : ℝ) :
    !![1 + K * Real.cos θ, 1; K * Real.cos θ, 1].det = 1 := by
  rw [Matrix.det_fin_two_of]
  ring
```

`Matrix.det_fin_two_of`将`!![a, b; c, d]`的行列式写成`a * d - b * c`，而`ring`证明了$(1 + Kc) - Kc = 1$。该文件已对照 Mathlib 进行检查。
:::

::: solution exr:apm-eigenvalues-proof
第 1 部分：$\det(M^{\mathsf T} J M) = (\det M)^2 \det J$且$\det J = 1$，所以$\det M = \pm 1$。将$M^{\mathsf T} J M = J$左乘$J^{-1}$、右乘$M^{-1}$，得到$M^{-1} = J^{-1} M^{\mathsf T} J$。

第 2 部分：由第 1 部分，$M^{-1}$的特征多项式与$M^{\mathsf T}$的相同，也与$M$的相同。因此，$\lambda$和$1/\lambda$是$M$的特征值，重数相同，因为$\lambda \ne 0$。由于$M$是实数，$\bar\lambda$也是实数，且重数相同。
:::

::: solution exr:apm-recurrence-flow
1. @thm:apm-recurrence的证明只用到$f$是单射、并且保持若尔当可测集的内容不变这一事实；由@thm:change-of-variables可知，这一点在$\mathbb{R}^n$中成立。
2. 由@thm:dep-liouville可知，时间 1 映射$\varphi_1$保持体积。设$E$为$D$中在$\varphi_1$作用下的轨道永不进入$\varepsilon$以内的点的集合。每个直径小于$\varepsilon$的$E$的紧致若尔当可测子集$U$，由第 1 部分可知满足$v(U) = 0$。因此，对每个$\varepsilon$，$E$的内测度为$0$。
:::

::: solution exr:apm-generating-converse
记$F = (X, Z)$，并在一点附近有$y = Y(x, x')$、$y' = Y'(x, x')$。

1. 我们需要$\partial_1 h = -Y$和$\partial_2 h = Y'$。在圆盘上，这样的$h$存在，当且仅当两个混合偏导数相等，即$\partial(-Y)/\partial x' = \partial Y'/\partial x$。
2. 由$X(x, Y(x, x')) = x'$得$\partial Y/\partial x' = 1/X_y$和$\partial Y/\partial x = -X_x/X_y$。由于$Y'(x, x') = Z(x, Y(x, x'))$，故$\partial Y'/\partial x = Z_x - Z_y X_x / X_y = -\det DF / X_y$。因此第一部分的条件为$-1/X_y = -\det DF / X_y$，即$\det DF = 1$。
:::

::: solution exr:apm-period-three
1. 周长$L(s_0, s_1) + L(s_1, s_2) + L(s_2, s_0)$在三元组的紧致集合上连续，因此有最大值。退化三角形的周长至多为$2d$，其中$d$是直径；而内接于该直径的三角形周长更大，这由三角不等式可得。因此，最大值在三个不同的点上取得，重新命名后按逆时针顺序排列。在该点处每个偏导数都为零，即@eq:apm-euler-lagrange对$h = -L$成立。因此，由@thm:apm-generating-function和@prop:apm-billiard-area可知，该三角形是一条轨道，并且绕行一圈。
2. 在圆中，周长最大的三角形是内接等边三角形，其$\alpha = \pi/3$，且圆上每一点都是某个这样的三角形的顶点。
:::

::: solution exr:apm-greene-compute
`PeriodicOrbit`和`Residue`重现了@sec:apm-kam的表格。类型为$144/233$的轨道的残数在$K = 0.95$处为$0.001038$，在$K = 1$处为$388$。对$[0.95, 1]$就残数$0.25$进行二分，得到$K = 0.971637$，接近格林的值。
:::

::: solution exr:apm-last-geometric
1. 在@sec:apm-kam的示意图中，面积通过$C$和$F(C)$下方相等的面积发挥作用；没有这一点，$F(C)$可能完全位于$C$上方。伯克霍夫以同样的方式使用面积：这样的映射不能把一条闭曲线沿环域严格推向它自己的一侧。
2. $F(\theta, r) = (\theta + r - \frac12, \ r + \frac18 r(1 - r))$。不动点需要满足$r(1 - r) = 0$，但在$r = 0$和$r = 1$上，该映射都转动了$\mp\frac12$。它不保持面积。
:::

::: solution exr:apm-chirikov
1. 由$H = \frac12 r^2 + K\cos\theta$得$\theta' = r$和$r' = K\sin\theta$。$\theta = 0$处的鞍点有$H = K$。在分界线$\frac12 r^2 = K(1 - \cos\theta)$上，量在$\theta = \pi$处最大，此时$r^2 = 4K$。
2. 这两个区域分别延伸到$2\sqrt K$和$2\pi - 2\sqrt K$，所以当$4\sqrt K > 2\pi$，即$K > \pi^2/4 = 2.47$时，它们重叠。这比$0.9716$的两倍还大。奇里科夫把高阶共振和混沌层的宽度也考虑进去，从而改进了这一结果[@chirikov1979]。
:::
