---
title: 练习
---

::: exercise exr:jac-euclidean {level=1}
求所有沿一条直线$\mathbb{R}^n$的雅可比场，并为每种场构造一个直线族。
:::

::: exercise exr:jac-equator {level=1}
求半轴为$1, 1, 2$的椭球面赤道上的第一个共轭点。对哪些$c$，它是椭球面$1, 1, c$上绕行半圈之后遇到的点？
:::

::: exercise exr:jac-tangential {level=1}
证明：$f(t)\gamma'(t)$是雅可比场，当且仅当$f$是线性的。这些场中哪些在两个点处为零？
:::

::: exercise exr:jac-product-conjugate {level=1}
求单位速度测地线在$S^2 \times \mathbb{R}$上的所有共轭点及其重数。
:::

::: exercise exr:jac-wronskian {level=2}
证明@lem:jac-wronskian。如果$J$和$V$在同一点处为零，这条引理说明了什么？
:::

::: exercise exr:jac-two-zeros {level=2}
证明：一个在$\gamma$的两个点上为零的雅可比场，在每一点处都与$\gamma'$正交。
:::

::: exercise exr:jac-sphere-determinant {level=2}
在标准正交基下，计算$d(\exp_p)_v$在$S^n$上的行列式。它在何处等于$0$？
:::

::: exercise exr:jac-conjugate-symmetric {level=2}
设$q$沿$\gamma$与$p$共轭。证明$p$沿反向测地线与$q$共轭，且具有相同的重数。
:::

::: exercise exr:jac-revolution {level=2}
设$\gamma$是度量$dr^2 + f(r)^2 d\theta^2$下的单位速度测地线，从$\partial_r$到$\gamma'$的夹角为$\psi$。

1. 将雅可比场$\partial_\theta$沿$\gamma$分裂为其沿$\gamma'$的部分和垂直于它的部分。
2. 设$r'(t_1) = r'(t_2) = 0$，其中$t_1 < t_2$，且$\gamma$不是圆$r = \text{const}$。证明$\gamma(t_1)$与$\gamma(t_2)$共轭。
:::

::: exercise exr:jac-boundary-values {level=3}
设$\gamma \colon [0, b] \to M$是一条端点不共轭的测地线。证明：对$u \in T_{\gamma(0)}M$和$w \in T_{\gamma(b)}M$，恰有一个雅可比场满足$J(0) = u$和$J(b) = w$。在大圆上取$b = \pi$时，会出什么问题？
:::

::: exercise exr:jac-cpn-ball {level=3}
证明$\mathbb{C}P^n$中半径为$r \le \frac{\pi}{2}$的球的体积为$\frac{\pi^n}{n!} \sin^{2n} r$。将它与$r = \frac{\pi}{2}$时的@ex:rmet-cpn-volume作比较。
:::

::: exercise exr:jac-linear-growth {level=3}
找出一个曲面，它满足$K \le 0$，但沿着任意一条测地线$\gamma$，其附近均不为平坦；然而沿$\gamma$的所有满足$J(0) = 0$的雅可比场都有$|J(t)| = t \, |J'(0)|$。（可尝试$dx^2 + f(x)^2 dy^2$。）
:::

::: exercise exr:jac-biinvariant {level=3}
设$G$是一个带有双不变度量的紧致李群，$\gamma(t) = \exp(tX)$带有一个左不变场$X$，其长度为$1$。

1. 证明在左不变标架中$R_\gamma = -\frac{1}{4} (\operatorname{ad} X)^2$，并证明该矩阵在平行标架中也是常数。
2. 利用$\operatorname{ad} X$的特征值，求$e$沿$\gamma$的共轭点。可能出现哪些重数？
3. 在$S^3$上验证这个结果。
:::

::: exercise exr:jac-hypersurface-focal {level=3}
设$S \subset \mathbb{R}^n$为一个超曲面，在$p$处具有单位法向量$\nu$，设$\kappa$为$S_\nu$的最大特征值。

1. 证明：当$\kappa > 0$时，$p + t\nu$（其中$t > 0$）上的第一个焦点在$t = \frac{1}{\kappa}$处；当$\kappa \le 0$时，没有焦点。
2. 设$\kappa > 0$和$q = p + t\nu$满足$t > 0$。证明$p$是$q$到$S$的距离在$t < \frac{1}{\kappa}$处的严格局部极小值，且不是$t > \frac{1}{\kappa}$处的局部极小值。
:::

::: exercise exr:jac-four-cusps {level=4 source=itohkiyohara2004}
设$E$为三个半轴都不同的椭球面，$p \in E$为非脐点。则$p$的共轭点轨迹恰有四个尖点[@itohkiyohara2004]。这里$\rho(\alpha)$是@eq:jac-envelope的长度。

1. 设$p$为轴的端点。利用$E$的反射，找出四个满足$\rho' = 0$的方向。
2. 用程序对三个轴以及椭球面上的另外五个点统计尖点个数。
3. 当$p$趋近于一个脐点时，$\rho$会发生什么变化？
:::

::: exercise exr:jac-analytic {level=4 source=ambrose1956}
设$M$和$M'$是同维数的连通实解析黎曼流形，它们上面的所有测地线都在全部时间上存在。设$\varphi$是从连通开集$U \subseteq M$到$M'$的某个开集上的等距映射。可以使用如下事实：解析度量的$\exp$是解析的。

1. 设$M$是单连通的。证明$\varphi$可延拓为局部等距映射$\Phi \colon M \to M'$。（沿曲线延伸，在固定半径的球上使用@eq:jac-cartan-map中的映射。）
2. 设$M'$也是单连通的。证明$\Phi$是等距映射。如果没有关于$M'$的条件，这还成立吗？
3. 证明在光滑度量下第1部分不成立。安布罗斯在何处假定了解析性[@ambrose1956]？
:::

::: exercise exr:jac-hundred {level=2 compute=true}
在半轴分别为$1$、$1.2$和$1.5$的椭球面上，选$100$个点，并在每个点处选一个方向。用`First`计算到第一个共轭点的长度。报告最小、最大和平均长度，并把它们与$K$取极值时的$\pi/\sqrt{K}$作比较。
:::

::: exercise exr:jac-lean {level=2 lean=true}
在 Lean 中证明：如果$f'' = -kf$且$g'' = -kg$，那么$f'g - fg'$的导数是$0$。在曲面上，这就是@lem:jac-wronskian。

```lean
example (k f g f' g' : ℝ → ℝ) (hf : ∀ t, HasDerivAt f (f' t) t)
    (hf' : ∀ t, HasDerivAt f' (-k t * f t) t) (hg : ∀ t, HasDerivAt g (g' t) t)
    (hg' : ∀ t, HasDerivAt g' (-k t * g t) t) (t : ℝ) :
    HasDerivAt (fun s => f' s * g s - f s * g' s) 0 t := by
  sorry
```
:::
