---
title: 练习
---

::: exercise exr:scv-three-curves {level=1}
求下列各曲线的曲率和挠率（@thm:scv-any-parameter）。

1. $(3t - t^3, \, 3t^2, \, 3t + t^3)$.
2. $(e^t, \, e^{-t}, \, \sqrt{2}\,t)$.
3. $(\cosh t, \, \sinh t, \, t)$.

这三条曲线中哪条是广义螺旋线？
:::

::: exercise exr:scv-twisted-cubic-planes {level=1}
求扭三次曲线$(t, t^2, t^3)$在$t = 1$处的密切平面、法平面和从切平面的方程。
:::

::: exercise exr:scv-rigid-matrix {level=1}
1. 求一个恰当刚体运动，把原点映到$(1, 2, 3)$，把标准基$\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$映到标架$\mathbf{T} = \mathbf{e}_2$、$\mathbf{N} = \mathbf{e}_3$、$\mathbf{B} = \mathbf{e}_1$。
2. 设$F_1$和$F_2$是行分别为点$\mathbf{p}_1$和$\mathbf{p}_2$处两个恰当标准正交标架的矩阵。证明把第一个点和标架映到第二个点和标架的刚体运动只有$M(\mathbf{x}) = F_2^{\mathsf T}F_1(\mathbf{x} - \mathbf{p}_1) + \mathbf{p}_2$，并证明它是恰当的。
:::

::: exercise exr:scv-evolute-parabola {level=1}
证明抛物线$y = x^2/2$的渐屈线为$(-t^3, \, 1 + 3t^2/2)$，并把它写成图像$y = 1 + \tfrac{3}{2}\lvert x \rvert^{2/3}$。它在哪些点不是正则的？
:::

::: exercise exr:scv-planar-det {level=2}
1. 设$\boldsymbol{\gamma}$是区间上的一条$C^3$类曲线，且处处满足$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \ne \mathbf{0}$和$\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = 0$。证明$\boldsymbol{\gamma}$位于一个平面内。
2. 设$\boldsymbol{\gamma}(t) = (t, e^{-1/t^2}, 0)$（$t > 0$），$\boldsymbol{\gamma}(t) = (t, 0, e^{-1/t^2})$（$t < 0$），并设$\boldsymbol{\gamma}(0) = \mathbf{0}$。证明$\boldsymbol{\gamma}$是正则的且属于$C^\infty$类，行列式处处为$0$，并且$\boldsymbol{\gamma}$不在任何平面内。
:::

::: exercise exr:scv-cone-helix {level=2}
求圆锥螺旋线$(t\cos t, \, t\sin t, \, t)$的曲率和挠率，它位于圆锥面$x^2 + y^2 = z^2$上。它是广义螺旋线吗？
:::

::: exercise exr:scv-log-spiral {level=2}
求一条平面单位速度曲线，使得$\kappa(s) = 1/s$（$s > 0$），它经过点$\boldsymbol{\beta}(1) = \tfrac{1}{2}(1, -1)$且满足$\mathbf{T}(1) = (1, 0)$。证明它在极坐标下是对数螺线$r = a e^{\varphi}$。
:::

::: exercise exr:scv-sphere-curvature {level=2}
设$\boldsymbol{\beta}$是单位速度曲线，满足$\kappa > 0$，且位于半径为$r$的球面上。证明每一点处都有$\kappa \ge 1/r$，且等号成立当且仅当它是大圆。
:::

::: exercise exr:scv-exp-skew {level=2}
设$K$是实$3 \times 3$矩阵，满足$K^{\mathsf T} = -K$。证明$\exp(K)$是正交矩阵且行列式为$1$。证明$F(s) = \exp((s - s_0)K)F_0$是$F' = KF$的解，且满足$F(s_0) = F_0$，并由此给出@cor:scv-helix-unique中螺旋线的闭式标架。
:::

::: exercise exr:scv-cylinder {level=3}
设$\boldsymbol{\beta}$是单位速度广义螺旋线，满足$\mathbf{T} \cdot \mathbf{u} = \cos\theta$和$0 < \theta < \pi$。设$\boldsymbol{\beta}_\perp = \boldsymbol{\beta} - (\boldsymbol{\beta} \cdot \mathbf{u})\mathbf{u}$是它在垂直于$\mathbf{u}$的平面上的投影。证明$\boldsymbol{\beta}_\perp$的速度为$\sin\theta$，曲率为$\kappa/\sin^2\theta$。由此得出：广义螺旋线位于某条平面曲线之上的柱面上；当$\kappa$为常数时，它是圆柱螺旋线。
:::

::: exercise exr:scv-osculating-sphere {level=3}
设$\boldsymbol{\beta}$为单位速度曲线，具有$\kappa > 0$和$\tau(s_0) \ne 0$，且设$f(s) = \lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert^2$。证明$f'(s_0) = f''(s_0) = f'''(s_0) = 0$当且仅当$\mathbf{c} = \boldsymbol{\beta}(s_0) + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$在$s_0$处成立。此球面是$s_0$处的密切球面。
:::

::: exercise exr:scv-bertrand {level=3}
设$\boldsymbol{\beta}$为单位速度曲线，具有$\kappa > 0$和$\tau \ne 0$。

1. 证明$\boldsymbol{\beta}$是伯特兰曲线当且仅当存在常数$a \ne 0$和$b$满足$a\kappa + b\tau = 1$。证明其伴曲线为$\boldsymbol{\beta} + a\mathbf{N}$，且对应点处切线的夹角为常数。
2. 证明圆柱螺旋线有无穷多条伯特兰伴曲线。
:::

::: exercise exr:scv-unique-direct {level=3}
不用@thm:scv-linear-ode证明@thm:scv-fundamental的第2部分。设两条曲线有相同的$\kappa$和$\tau$，在$s_0$处有相同的标架，并设$f = \mathbf{T}_1 \cdot \mathbf{T}_2 + \mathbf{N}_1 \cdot \mathbf{N}_2 + \mathbf{B}_1 \cdot \mathbf{B}_2$。证明$f' = 0$，由此得出标架相同。
:::

::: exercise exr:scv-rebuild-compute {level=2 compute=true}
曲线$(\cosh t, \sinh t, t)$从$t = 0$起的弧长为$s = \sqrt{2}\sinh t$，且$\kappa(s) = \tau(s) = 1/(2 + s^2)$。用`examples/G3/frenet`中的函数`Rebuild`，由$t = 0$处的点和标架出发，在$[0, 5]$上分别以$n = 25$、$50$和$100$步重建该曲线。将最后一点与精确点比较，并估计该方法的阶数。
:::

::: exercise exr:scv-lean {level=2 lean=true}
在 Mathlib 中，`u ⬝ᵥ v`是向量`Fin 3 → ℝ`的点积，`u ⨯₃ v`是它们的叉积。完成证明：标准正交对$\mathbf{T} \times \mathbf{N}$的副法向量是一个单位向量，且与这两个向量都正交。

```lean
open Matrix

example (T N : Fin 3 → ℝ) (hT : T ⬝ᵥ T = 1) (hN : N ⬝ᵥ N = 1) (hTN : T ⬝ᵥ N = 0) :
    (T ⨯₃ N) ⬝ᵥ T = 0 ∧ (T ⨯₃ N) ⬝ᵥ N = 0 ∧ (T ⨯₃ N) ⬝ᵥ (T ⨯₃ N) = 1 := by
  sorry
```

A1中的哪个恒等式给出了第三部分？
:::

::: lean exr:scv-lean
:::

::: exercise exr:scv-frenet-paper {level=4 source=frenet1852}
阅读 Frenet 1852年的论文[@frenet1852]。他使用切线、主法线和密切平面轴与坐标轴所成角的余弦。他还使用了一段弧的接触角$\omega$和扭角$u$。找出他关于主法线余弦微分的公式，并用@eq:cur-frenet的记号写出。他把哪个关系归于 Lancret？这个关系说明了$\mathbf{N}'$的什么？
:::

::: exercise exr:scv-serret-paper {level=4 source=serret1851}
阅读 Serret 1851年的论文[@serret1851]。找出他关于$d\cos\alpha$、$d\cos\lambda$和$d\cos\xi$的公式，其中$\alpha$、$\xi$和$\lambda$分别是切线、主法线和密切平面轴与某一坐标轴所成的角。用@eq:cur-frenet的记号写出这些公式，并比较他的挠率符号与我们的挠率符号。他最早在何处发表了其中一些结果？
:::

::: exercise exr:scv-bertrand-paper {level=4 source=bertrand1850}
阅读 Bertrand 1850年的回忆录[@bertrand1850]。他根据直纹面所含主法线曲线的数量，把直纹面分为四类。哪一类曲面含有无穷多条这样的曲线？找出他关于两个曲率半径的线性关系，并与@exr:scv-bertrand中的$a\kappa + b\tau = 1$比较。当他的常数为$0$时，他得到什么？
:::
