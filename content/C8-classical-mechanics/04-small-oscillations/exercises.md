---
title: 练习
---

::: exercise exr:sosc-two-masses {level=1}
两个质量均为$m$的物体位于两墙之间，由三根刚度均为$k$的弹簧连接。求沿直线运动时各固有频率和振型。
:::

::: exercise exr:sosc-free-chain {level=1}
三个质量均为$m$的物体排在一条直线上，由两根劲度为$k$的弹簧连接，此外没有其他约束。求三个根$\lambda$及对应的振型。哪一个是零模态？
:::

::: exercise exr:sosc-peak {level=1}
对于$y'' + 0.1y' + y = \cos\Omega t$，求周期解在$\Omega = 0.9$、$1$、$1.1$和$2$处的振幅。哪个位置的振幅最大？最大振幅是多少？
:::

::: exercise exr:sosc-well {level=1}
求 $L = \frac12v^2 - \frac12q^2 - \frac1q$ 在 $q > 0$ 上的平衡点。它是否稳定？求小振荡的频率。
:::

::: exercise exr:sosc-equilibria {level=2}
证明 @prop:sosc-equilibria。
:::

::: exercise exr:sosc-double {level=2}
从两个方程@eq:lagm-double-equations出发，在$\theta_1 = \theta_2 = 0$处线性化，求出$\nu^2 = 2 \mp \sqrt2$。然后在$\theta_1 = 0$、$\theta_2 = \pi$处做同样的线性化，并描述线性系统在这些点的运动。
:::

::: exercise exr:sosc-beat-period {level=2}
在@ex:sosc-beats中，@eq:sosc-beats里的两个振幅都带有频率为$\frac12(\nu_2 - \nu_1)$的慢变因子。说明为什么拍的周期是$2\pi/(\nu_2 - \nu_1)$，而不是这个时间的两倍。证明弱弹簧时它接近$2\pi\sqrt{g/\ell}/\eta$。
:::

::: exercise exr:sosc-co2-modes {level=2}
求出@ex:sosc-co2在任意比值$r > 0$下的根及形状。当$r \to \infty$如何变化时，三个模态会发生什么变化？
:::

::: exercise exr:sosc-stiffer {level=2}
证明@prop:sosc-stiffer。举例说明当$n = 1$时，若没有对$U_0$的条件，第2部分不成立。
:::

::: exercise exr:sosc-two-forms {level=2}
证明不存在一个基，使得$\mathbb{R}^2$同时使$\frac12(x^2 - y^2)$和$xy$对角化。
:::

::: exercise exr:sosc-normal-modes {level=3}
用@eq:sosc-reduced的矩阵$A$证明@thm:sosc-normal-modes。
:::

::: exercise exr:sosc-lagrange-dirichlet {level=3}
证明 @thm:sosc-lagrange-dirichlet。说明在何处使用了极小值是严格的，以及为何一个邻域就足够。
:::

::: exercise exr:sosc-chain {level=3}
证明@prop:sosc-chain。再证明这$n$个振型两两正交。
:::

::: exercise exr:sosc-interlace {level=3}
证明@prop:sosc-interlace。再说明当$\lambda_k$互不相等，且没有振型$s_k$落在$H$中时，对一切$k$都有$\lambda_k < \lambda_k' < \lambda_{k+1}$。
:::

::: exercise exr:sosc-rayleigh1877 {level=4 source=rayleigh1877}
在《声学理论》中，瑞利根据对弦形状的猜测求出弦的最低频率。长度为$l$、密度为$\rho$、张力为$F$的弦具有能量$\frac12\rho\int y_t^2\,dx$和$\frac12F\int y_x^2\,dx$。它的两端$x = \pm l/2$固定。取形状$y = 1 - \lvert 2x/l\rvert^n$，其中$n \ge 1$。

1. 证明两能量之比为$\nu^2 = \frac{2(n + 1)(2n + 1)}{2n - 1}\,\frac{F}{\rho l^2}$。
2. 求最佳的$n$，以及此时的因子值。与$n = 1$和$n = 2$时的因子比较，再与真实因子$\pi^2$比较。
3. 证明满足$y(\pm l/2) = 0$的每种形状给出的因子都不小于$\pi^2$。令$y = \cos(\pi x/l)\,w$。
:::

::: exercise exr:sosc-kapitza1951 {level=4 source=kapitza1951}
卡皮察用一根$15$到$30$厘米长的杆，由缝纫机电机驱动，做成了稳定的倒立摆。电机每分钟转$2000$到$7000$转，振幅只有几毫米。他通过把角度分成慢变和快变两部分来解释这一现象。跟随他的方法研究$q'' = -\frac1\ell(g - d\,\Omega^2\cos\Omega t)\sin q$。

1. 设$q = \bar{q} + \xi$，其中$\xi$又小又快。只保留最大的快变项，即$\xi'' = \frac{d\,\Omega^2}{\ell}\cos\Omega t\sin\bar{q}$，其中$\bar{q}$保持不变，求$\xi$。
2. 将$\sin q$按$\xi$展开到一阶，并对一个周期取平均。证明$\bar{q}'' = -\frac{g}{\ell}\sin\bar{q} - \frac{d^2\Omega^2}{2\ell^2}\sin\bar{q}\cos\bar{q}$。
3. 将其写成$\bar{q}'' = -V'(\bar{q})$。求出所有平衡点及其稳定性。什么时候竖直位置是稳定的？杆最多倾斜多少就会倒下？
4. 哪些步骤未被证明？
:::

::: exercise exr:sosc-compute {level=2 compute=true}
用`Inverted`计算倒立摆在$d/\ell = 0.1$、$g/\ell = 1$时的迹，$\Omega = 10, 10.5, \dots, 20$。这些速率中第一个满足$\lvert\operatorname{tr}M\rvert < 2$的是哪个？把这些值与$2 - 4\pi^2(\frac12\alpha^2 - 1/\Omega^2)$比较。
:::

::: exercise exr:sosc-lean {level=2 lean=true}
在 Lean 中证明：正定矩阵的特征值为正；且当$T_0$和$U_0$都正定时，对满足$U_0x = \lambda T_0x$、$x \ne 0$的所有$\lambda$都为正。有用的结论是`Matrix.PosDef.eigenvalues_pos`和`Matrix.PosDef.dotProduct_mulVec_pos`。

```lean
import Mathlib.Analysis.Matrix.PosDef

open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (A : Matrix n n ℝ) (hA : A.PosDef) (i : n) :
    0 < hA.isHermitian.eigenvalues i := by
  sorry

example {n : Type*} [Fintype n] (T U : Matrix n n ℝ) (hT : T.PosDef) (hU : U.PosDef)
    (x : n → ℝ) (hx : x ≠ 0) (c : ℝ) (h : U *ᵥ x = c • (T *ᵥ x)) : 0 < c := by
  sorry
```
:::
