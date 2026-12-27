---
title: 练习
---

::: exercise exr:nwtn-center-of-mass {level=1}
三个质量为$1$、$2$和$3$的质点分别从$(0, 0, 0)$、$(3, 0, 0)$和$(0, 2, 0)$出发，具有速度$(1, 0, 0)$、$(0, 1, 0)$和$(0, 0, 1)$。它们构成一个封闭系统，受成对相反方向的力作用。求它们在每个时刻$t$的质心位置。
:::

::: exercise exr:nwtn-escape-speed {level=1}
设$m = k = 1$。求$r = 4$处的逃逸速度。一质点从$r = 4$出发，速率为$1$，方向不在过中心的直线上。求它远离中心时的速率。
:::

::: exercise exr:nwtn-circular-energy {level=1}
证明在开普勒问题中，半径为$r_0$的圆周轨道具有$E = U/2 = -k/(2r_0)$，其动能为$-E$。
:::

::: exercise exr:nwtn-equal-masses {level=1}
两个质量为$m$的质点相互吸引，作用力为$U = -Gm^2/r$。它们绕其质心在半径为$R$的同一个圆周上运动。证明其周期为$4\pi\sqrt{R^3/(Gm)}$。
:::

::: exercise exr:nwtn-central-planar {level=2}
证明@prop:nwtn-central-planar的第3部分：如果$\mathbf{M} = \mathbf{0}$成立，则运动轨迹位于通过$\mathbf{0}$的一条直线上。
:::

::: exercise exr:nwtn-third-law {level=2}
利用@cor:nwtn-areal和椭圆的面积$\pi ab$，在@prop:nwtn-third-law中证明$T = 2\pi\sqrt{ma^3/k}$。
:::

::: exercise exr:nwtn-hyperbola {level=2}
在@fig:nwtn-conics中，从$v = 1.6$出发得到一条双曲线。求$E$、$e$、远离中心处的速率$v_\infty$以及碰撞参数$M/v_\infty$。证明速度方向转过角度$\chi$，其中$\sin(\chi/2) = 1/e$，并计算$\chi$。
:::

::: exercise exr:nwtn-virial {level=2}
对于一个有界开普勒轨道，若满足$M > 0$，设$\langle f \rangle$为$f$在一个周期内的平均值。对$m\,\mathbf{x} \cdot \mathbf{x}'$求导，可得$2\langle \frac12 m\lvert\mathbf{x}'\rvert^2 \rangle = -\langle U \rangle$。求出运行轨道的两个平均值。
:::

::: exercise exr:nwtn-galilean-dimension {level=2}
写出映射@eq:nwtn-galilean的$g(s, \mathbf{u}, \mathbf{b}, R)$。求出$g(s, \mathbf{u}, \mathbf{b}, R) \circ g(s', \mathbf{u}', \mathbf{b}', R')$和$g(s, \mathbf{u}, \mathbf{b}, R)^{-1}$的参数。利用（G4，@prop:sie-orthogonal-group），证明伽利略群是一个维度为10的流形，其乘法和逆运算都是光滑的。
:::

::: exercise exr:nwtn-quartic {level=2}
单位质量在势能$U(x) = x^4/4$中运动，初始能量为$E = 1/4$。证明其周期为$4K(1/\sqrt2)$，即@prop:nwtn-pendulum-period中振幅为$\pi/2$的单摆周期。代入$x = \cos\varphi$。
:::

::: exercise exr:nwtn-runge-lenz {level=3}
证明@thm:nwtn-runge-lenz的第一部分。使用（A1，@exr:double-cross）中的规则$\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = \mathbf{b}(\mathbf{a} \cdot \mathbf{c}) - \mathbf{c}(\mathbf{a} \cdot \mathbf{b})$。
:::

::: exercise exr:nwtn-pendulum-elliptic {level=3}
设$T(A) = 4K(\sin(A/2))$如@prop:nwtn-pendulum-period中所给。证明$T$在$(0, \pi)$上单调递增，$T(A) > 2\pi$，当$A \to \pi$时$T(A) \to \infty$，且$T(A) = 2\pi(1 + A^2/16) + O(A^4)$。
:::

::: exercise exr:nwtn-rosette {level=3}
设 $U = -k/r + c/r^2$，其中$k > 0$，且$M^2 + 2mc > 0$。证明$u = 1/r$满足$\ddot u + \gamma^2 u = mk/M^2$，其中$\gamma^2 = 1 + 2mc/M^2$。证明在非圆的有界轨道上，最近点每绕一圈转过$2\pi/\gamma - 2\pi$。对于@fig:nwtn-rosette的场，求$\gamma^2$、$r_{\max}$以及这个角度。
:::

::: exercise exr:nwtn-kepler-contraction {level=3}
设 $0 \le e < 1$ 和 $\varphi(u) = \ell + e\sin u$。证明 $\lvert \varphi(u) - \varphi(v) \rvert \le e\lvert u - v \rvert$，且 $u_{j+1} = \varphi(u_j)$ 对每个 $u_0$ 都收敛于开普勒方程的解 $u^*$。当 $u_0 = \ell$ 时，证明 $\lvert u_j - u^* \rvert \le e^{j+1}$。当 $e = 0.44$ 时，要达到 $10^{-12}$，这个界需要多少步？
:::

::: exercise exr:nwtn-bertrand {level=4 source=bertrand1873}
按 [@arnold1989, §8] 中的提示证明@thm:nwtn-bertrand。设$m = 1$和$W(x) = x^2/2 + U(M/x)$。

1. 证明从一个最近点到下一个最近点的角度为$\Phi = 2\int_{x_1}^{x_2} dx/\sqrt{2(E - W(x))}$，其中$W(x_1) = W(x_2) = E$。
2. 证明：对于接近半径为$r$的圆的轨道，该角度趋近于$\Phi_c = 2\pi\sqrt{U'/(3U' + rU'')}$。
3. 假设所有 $M > 0$ 的有界轨道都是闭合的，并视为已知：并非所有轨道都是圆，且$\Phi$对所有轨道都相同。证明：$U = ar^\alpha$属于以下三种情形之一：$\alpha > -2$、$\alpha \ne 0$或$U = b\log r$，并且$\Phi_c = 2\pi/\sqrt{\alpha + 2}$。
4. 证明：当$\alpha > 0$时，$\Phi \to \pi$当$E \to \infty$；当$\alpha < 0$时，$\Phi \to 2\pi/(2 + \alpha)$当$E \to 0$。由此得出结论。
:::

::: exercise exr:nwtn-newton-areas {level=4 source=newton1687}
牛顿用多边形证明了面积定律 [@newton1687, 第一卷, 命题1]。一个物体在时间$h$内匀速运动，然后受到一个指向中心$\mathbf{0}$的推力，再匀速运动，如此循环：$\mathbf{x}_{j+1} = \mathbf{x}_j + h\mathbf{v}_j$和$\mathbf{v}_j = \mathbf{v}_{j-1} + c_j\mathbf{x}_j$，其中数字为$c_j$。

1. 证明$\mathbf{x}_j \times \mathbf{v}_j$对所有$j$都相同，因此三角形$\mathbf{0}\mathbf{x}_j\mathbf{x}_{j+1}$的面积相等。
2. 给出牛顿关于平行线与等底等高的三角形的论证形式。
3. 证明光滑情形下的逆命题（第一卷，命题2）：如果$\mathbf{M}$是常数且$\mathbf{x} \ne \mathbf{0}$，则力平行于$\mathbf{x}$。
:::

::: exercise exr:nwtn-compute {level=2 compute=true}
用包`kepler`中的`OrbitElements`和`Step`，以$h = T/1000$和$h = T/4000$的步长对运行轨道积分十个周期。检查$T = 14.993321$，并找出$\mathbf{A}$和$E$的最大变化量，以及十个周期后与起点的距离。它们如何随$h$变化？
:::

::: exercise exr:nwtn-lean-torque {level=2 lean=true}
在 Mathlib 中，`crossProduct x y`是`x y : Fin 3 → ℝ`的叉积，关于`x`和`y`是双线性的，`cross_self`表明`crossProduct x x = 0`。证明@prop:nwtn-central-planar中的这一步$\mathbf{x} \times (c\mathbf{x}) = \mathbf{0}$。

```lean
example (x : Fin 3 → ℝ) (c : ℝ) : crossProduct x (c • x) = 0 := by
  sorry
```
:::
