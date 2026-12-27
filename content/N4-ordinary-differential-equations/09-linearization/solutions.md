---
title: 答案与解法
---

## 自测

::: answer chk:lzn-equilibria
1. 平衡点满足$y = 0$和$x - x^3 = 0$。它们是$(0, 0)$、$(1, 0)$和$(-1, 0)$。
2. $E' = x_2 x_2' + \sin x_1 \, x_1' = x_2 (-\sin x_1) + \sin x_1 \, x_2 = 0$.
3. $I' = \beta I (S - \rho)$与$\rho = 0.2 / 0.5 = 0.4$。所以$I$增长而$S > 0.4$。
:::

::: answer chk:lzn-linearization
1. $(\sin x + y, x y - y)$的雅可比矩阵是$\begin{pmatrix} \cos x & 1 \\ y & x - 1 \end{pmatrix}$，在原点处为$\begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$。线性化为$y_1' = y_1 + y_2$，$y_2' = -y_2$，是一个鞍点。
2. 在$(0, 0)$处，矩阵是$\begin{pmatrix} 0 & 1 \\ -1 & -3 \end{pmatrix}$，具有$T = -3$、$D = 1$和$T^2 - 4D = 5 > 0$。它是一个稳定节点。
3. $A = \operatorname{diag}(-1, 1)$，所以 $D\varphi_t(\mathbf{0}) = e^{tA} = \operatorname{diag}(e^{-t}, e^t)$。
:::

::: answer chk:lzn-attracting
1. 是的。在原点处的雅可比矩阵是 $\operatorname{diag}(-1, -2)$，因此 $\alpha = -1$，且该定理给出每一个速率 $\mu < 1$。
2. $e^{tA}(0, 1) = (4t e^{-t}, e^{-t})$，其平方长度为$g(t) = (16 t^2 + 1) e^{-2t}$。由$g'(t) = -2 e^{-2t} (16 t^2 - 16 t + 1)$可知，$t \ge 0$的最大值出现在$t = \frac12 + \frac{\sqrt3}{4} \approx 0.933$，此时长度为$1.520$。
3. 在$(1, 1)$处的雅可比矩阵是$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，其特征值为$\pm i$。它们的实部是$0$，不为负。
:::

::: answer chk:lzn-hartman-grobman
1. 在$(2k\pi, 0)$处，特征值是$\pm i$，因此这些点不是双曲点。在$((2k + 1)\pi, 0)$处，特征值是$\pm 1$，这些鞍点是双曲点。
2. 第一组为是：@prop:lzn-one-dimension的证明对$f(x) = -x^3$也成立，因为当$x \to 0$时，$T(x) = \frac{1}{2x^2} - \frac{1}{2\delta^2}$仍趋于$\infty$。第二组为否：共轭把趋近该平衡点的解映为趋近该平衡点的解，而$x' = x$中除$0$外没有这样的解。
3. 特征值是 $3$，对应的特征向量是 $(1, 1)$，以及 $-1$，对应的特征向量是 $(1, -1)$。因此，$E^u$是经过 $(1, 1)$的直线，$E^s$是经过 $(1, -1)$的直线。
:::

::: answer chk:lzn-stable-manifold
1. 每一个解都趋近于$\mathbf{0}$，因此$W^s(\mathbf{0}) = \mathbb{R}^2$。除$\mathbf{0}$外，每一个解在$t \to -\infty$时都是无界的，因此$W^u(\mathbf{0}) = \{ \mathbf{0} \}$。
2. 由@sec:lzn-hartman-grobman给出的解的公式，恰好是满足$y_0 = -x_0^2/3$的那些解。
3. $\mathbf{f}$的稳定流形是$-\mathbf{f}$的不稳定流形。对于$\mathbf{f}$，靠近稳定流形的解在正向时间中远离它，因此小误差会增长。对于$-\mathbf{f}$，它们会趋向于该流形，因此误差保持较小。
:::

::: answer chk:lzn-nonhyperbolic
1. 是的。$V' = 2x(-y - x^3) + 2y(x - y^3) = -2(x^4 + y^4) \le -(x^2 + y^2)^2$，所以$V' \le -V^2$和$V(t) \le V_0 / (1 + V_0 t) \to 0$。线性化是一个中心，无法判断。
2. 在$t = 1/(2 \varepsilon r_0^2) = \frac12$处。
3. 例如 $x' = -x^3$，$y' = -y$。
:::

::: answer chk:lzn-bifurcations
1. 当$r < 0$时有两个平衡点$(\pm\sqrt{-r}, 0)$，其雅可比矩阵为$\operatorname{diag}(\pm 2\sqrt{-r}, -1)$：$(\sqrt{-r}, 0)$是鞍点，$(-\sqrt{-r}, 0)$是稳定节点。当$r = 0$时有一个平衡点$\mathbf{0}$，它不是双曲的。当$r > 0$时没有平衡点。
2. 半径是$\sqrt{0.25} = 0.5$，周期是$2\pi$，因为$\theta' = 1$。
3. 平衡点保持双曲，由@thm:lzn-hartman-grobman可知，其附近的流与线性稳定焦点的流共轭。平衡点附近的周期轨道将映为线性焦点的周期轨道，而后者没有周期轨道。
:::

## 练习题

::: solution exr:lzn-jacobians
1. 平衡点为$(0, 0)$和$(\pm 1, 0)$，雅可比矩阵为$\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & 0 \end{pmatrix}$。在$(0, 0)$处，其特征值为$\pm 1$，是一个鞍点。在$(\pm 1, 0)$处，它为$\begin{pmatrix} 0 & 1 \\ -2 & 0 \end{pmatrix}$，特征值为$\pm i\sqrt2$，是一个中心点。
2. 若$x = 0$，则$y = 0$。若$x \ne 0$，则$y = 2 - x$和$y(x - 1) = 0$，从而得到$(2, 0)$和$(1, 1)$。雅可比矩阵为$\begin{pmatrix} 2 - 2x - y & -x \\ y & x - 1 \end{pmatrix}$。在$(0, 0)$处，其值为$\operatorname{diag}(2, -1)$，是一个鞍点。在$(2, 0)$处，其值为$\begin{pmatrix} -2 & -2 \\ 0 & 1 \end{pmatrix}$，特征值为$-2$和$1$，是一个鞍点。在$(1, 1)$处，其值为$\begin{pmatrix} -1 & -1 \\ 1 & 0 \end{pmatrix}$，特征值为$(-1 \pm i\sqrt3)/2$，是一个稳定焦点。
3. 平衡点具有 $y = x$ 和 $x = x^2$，因此它们是 $(0, 0)$ 和 $(1, 1)$。雅可比矩阵为 $\begin{pmatrix} -2x & 1 \\ 1 & -1 \end{pmatrix}$。在 $(0, 0)$ 处，它有 $D = -1$，特征值为 $(-1 \pm \sqrt5)/2$，是一个鞍点。在 $(1, 1)$ 处，它有 $T = -3$、$D = 1$，特征值为 $(-3 \pm \sqrt5)/2$，是一个稳定节点。
:::

::: solution exr:lzn-damped-pendulum
在$(k\pi, 0)$处的雅可比矩阵是$\begin{pmatrix} 0 & 1 \\ -\cos k\pi & -c \end{pmatrix}$。当$k$为奇数时，它是$\begin{pmatrix} 0 & 1 \\ 1 & -c \end{pmatrix}$，具有$D = -1$，对每一个$c \ge 0$都是鞍点，因此是双曲的。当$k$为偶数时，它是$\begin{pmatrix} 0 & 1 \\ -1 & -c \end{pmatrix}$，具有$T = -c$，以及$D = 1$和$T^2 - 4D = c^2 - 4$。当$c = 0$时，它是中心点，不是双曲的。当$0 < c < 2$时，是稳定的焦点；当$c = 2$时，是稳定的退化结点，其重特征值为$-1$；当$c > 2$时，是稳定的结点；这些均为双曲的。
:::

::: solution exr:lzn-hyperbolic
1. 在$\mathbf{0}$处的雅可比矩阵是$\operatorname{diag}(-1, -2)$。它是双曲的，原点与稳定节点共轭；它吸引所有邻近的解。
2. 矩阵是 $\begin{pmatrix} 0 & 1 \\ 0 & -1 \end{pmatrix}$，特征值为 $0$ 和 $-1$。非双曲型。
3. $(1, 1)$的矩阵是$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，其特征值为$\pm i$。非双曲型。
4. 矩阵是$\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$，具有$D = -1$，因此是一个鞍点，其特征值为$(1 \pm \sqrt5)/2$。双曲型：在$\mathbf{0}$附近，流动与线性鞍点共轭，而@thm:lzn-stable-manifold给出通过$\mathbf{0}$的稳定曲线和不稳定曲线。
:::

::: solution exr:lzn-lotka-volterra
1. 平衡点是 $(0, 0)$ 和 $(c/d, a/b)$。雅可比矩阵是 $\begin{pmatrix} a - b y & -b x \\ d y & -c + d x \end{pmatrix}$，在 $(0, 0)$ 处为 $\operatorname{diag}(a, -c)$，是一个鞍点，在 $(c/d, a/b)$ 处为 $\begin{pmatrix} 0 & -bc/d \\ ad/b & 0 \end{pmatrix}$。
2. 第二个矩阵的迹是$0$，行列式是$ac > 0$，因此特征值是$\pm i\sqrt{ac}$。
3. $H' = \big( d - \frac{c}{x} \big) x (a - by) + \big( b - \frac{a}{y} \big) y (-c + dx) = (dx - c)(a - by) + (by - a)(dx - c) = 0$.
:::

::: solution exr:lzn-competition-rates
1. 雅可比矩阵是 $\begin{pmatrix} 1 - 2x - ay & -ax \\ -by & 1 - bx - 2y \end{pmatrix}$。在 $(0, 0)$处，它是单位矩阵，是一个不稳定节点。在 $(1, 0)$处，它是 $\begin{pmatrix} -1 & -a \\ 0 & 1 - b \end{pmatrix}$，对于 $b > 1$是稳定节点，对于 $b < 1$是鞍点。在 $(0, 1)$处，它是 $\begin{pmatrix} 1 - a & 0 \\ -b & -1 \end{pmatrix}$，对于 $a > 1$是稳定节点，对于 $a < 1$是鞍点。
2. 一个内部均衡解满足$x + ay = 1$、$bx + y = 1$，因此满足$x^* = (1 - a)/(1 - ab)$和$y^* = (1 - b)/(1 - ab)$。当且仅当$1 - a$和$1 - b$与$1 - ab$同号时，二者均为正。
3. 利用$1 - x^* - a y^* = 0$和$1 - b x^* - y^* = 0$，矩阵为$\begin{pmatrix} -x^* & -a x^* \\ -b y^* & -y^* \end{pmatrix}$，迹为$-(x^* + y^*)$，行列式为$x^* y^* (1 - ab)$。
4. 当$a = b = \frac12$时，$(x^*, y^*) = (\frac23, \frac23)$且$T = -\frac43$、$D = \frac13$，又$T^2 - 4D = \frac49 > 0$：是稳定结点，因此两个物种可以共存。当$a = b = 2$时，$(x^*, y^*) = (\frac13, \frac13)$且$D = -\frac13$：是鞍点。接着，$(1, 0)$和$(0, 1)$是稳定结点，其中一个物种灭绝，如@fig:lzn-competition所示。
:::

::: solution exr:lzn-sir-threshold
1. 与@ex:lzn-sir中一样，有$I + S - \rho \ln S = C$且$C = I_0 + S_0 - \rho \ln S_0$。由于$S$递减且$I' = \beta I (S - \rho)$，$I$在$S = \rho$处最大，因此$I_{\max} = C - \rho + \rho \ln \rho$。
2. $S$递减且为正，因此有极限$S_\infty \ge 0$。$R = 1 - S - I$递增且有界，因此$I$也有极限；又因$R' = \gamma I$可积，所以$I(t) \to 0$。若$S_\infty$等于$0$，则$-\rho \ln S \to \infty$与$I + S - \rho \ln S = C$在$I \ge 0$时矛盾。因此$S_\infty > 0$，且第一积分给出$S_\infty - \rho \ln S_\infty = C$。
3. 这里$\rho = 0.4$，且$C = 1 - 0.4 \ln 0.99 = 1.00402$。于是$I_{\max} = C - 0.4 + 0.4 \ln 0.4 = 0.2375$。对$s - 0.4 \ln s - C$使用牛顿法，从$s = 0.05$出发得到$S_\infty = 0.1059$。
:::

::: solution exr:lzn-stable-manifold
1. $x = x_0 e^t$，且$y' = -y + x_0^2 e^{2t}$给出$y = \big( y_0 - \frac{x_0^2}{3} \big) e^{-t} + \frac{x_0^2}{3} e^{2t}$。
2. 当$t \to \infty$时，解趋于$\mathbf{0}$当且仅当$x_0 = 0$：稳定集是$y$轴。当$t \to -\infty$时，解趋于$\mathbf{0}$当且仅当$y_0 = x_0^2/3$：不稳定集是抛物线$y = x^2/3$。矩阵$\operatorname{diag}(1, -1)$的特征向量线是坐标轴。$y$轴就是$E^s$本身，抛物线在$x$轴上与$E^u$在$\mathbf{0}$处相切。
3. 取$v = y + c x^2$，有$v' = -y + x^2 + 2c x^2$，当$c = -\frac13$时等于$-v = -y - c x^2$。所以得到$\mathbf{h}(x, y) = (x, y - x^2/3)$。
:::

::: solution exr:lzn-hopf-polar
1. $w = r^{-2}$满足$w' = -2 r^{-3} r' = -2\mu w + 2$，所以$w = \frac1\mu + \big( r_0^{-2} - \frac1\mu \big) e^{-2\mu t}$和
$$ r(t)^2 = \frac{\mu}{1 + (\mu / r_0^2 - 1) e^{-2\mu t}} \to \mu . $$
2. 圆周$r = \sqrt{-\mu}$是周期轨道。在$r' = r(\mu + r^2)$下，$r$当$r < \sqrt{-\mu}$时减小，当$r > \sqrt{-\mu}$时增大。内部由@thm:foe-phase-line，有$r \to 0$。外部，$w = r^{-2}$满足$w' = -2\mu w - 2$，它在有限时间内达到$0$，因此$r$爆破。
3. 当$\mu > 0$时，对所有$r > 0$都有$r' > 0$，且除$\mathbf{0}$外的每个解都在有限时间内爆破。$\mathbf{0}$附近没有周期轨道，附近的解会离开。
:::

::: solution exr:lzn-saddle-node
1. $y = y_0 e^{-t}$，和 $x = x_0 / (1 + x_0 t)$。
2. 当$x_0 \ge 0$时，解对所有$t \ge 0$存在，并趋于$\mathbf{0}$。当$x_0 < 0$时，它在$t = 1/|x_0|$时到达$-\infty$。因此稳定集是闭半平面$x \ge 0$，而$x_0 < 0$较小且满足$(x_0, 0)$的点具有无界的解。
3. 所有轨道都趋近$x$轴。在右侧它们趋向$\mathbf{0}$，在左侧则远离它。当$r > 0$时，结点$(\sqrt r, 0)$从右侧吸引，鞍点$(-\sqrt r, 0)$起分离作用；当$r < 0$时，所有解向左移动。
:::

::: solution exr:lzn-flow-derivative
由$\varphi_t(x_0, y_0) = \big( x_0 e^{-t}, (y_0 + \frac{x_0^2}{3}) e^t - \frac{x_0^2}{3} e^{-2t} \big)$，
$$ D\varphi_t(x_0, y_0) = \begin{pmatrix} e^{-t} & 0 \\ \frac{2x_0}{3} (e^t - e^{-2t}) & e^t \end{pmatrix} . $$
当$x_0 = 0$时，它是$\operatorname{diag}(e^{-t}, e^t) = e^{tA}$。当$(1, 0)$时，解满足$x(t) = e^{-t}$，且$D\mathbf{f}(\varphi_t(1, 0)) = \begin{pmatrix} -1 & 0 \\ 2e^{-t} & 1 \end{pmatrix}$。$X$的对角元满足$X_{11}' = -X_{11}$和$X_{22}' = X_{22}$。元$c(t) = \frac23 (e^t - e^{-2t})$必须满足$c' = 2e^{-t} X_{11} + c = 2e^{-2t} + c$：确实有$c' = \frac23 e^t + \frac43 e^{-2t} = 2e^{-2t} + c$，且$c(0) = 0$。
:::

::: solution exr:lzn-compute
1. 雅可比矩阵是 $\begin{pmatrix} 0 & 1 \\ 1 & -0.1 \end{pmatrix}$，其特征值为 $\lambda_{u,s} = (-0.1 \pm \sqrt{4.01})/2$，即 $\lambda_u = 0.951249$ 和 $\lambda_s = -1.051249$。特征向量 $(1, \lambda)$ 单位化后为 $\mathbf{v}_u = (0.72455, 0.68923)$ 和 $\mathbf{v}_s = (0.68923, -0.72455)$。
2. 取$\varepsilon = 10^{-6}$和$h = 0.001$时，分支到达第一个最大值$x = 1.3688$，此时$H = -0.0592$，然后折回到最小值$x = 0.4730$，并螺旋进入汇点$(1, 0)$。$H$的值沿分支递减，因为$H' = -0.1 y^2$。
3. 分支在$x = -1.4631$处穿过$y = 0$，接着在$x = 1.5784$处穿过，再在$x = -1.7007$处穿过。在逆时间中，它绕两个汇点向外螺旋。
4. 当$\delta = 0$时，计算出的分支回到鞍点，其最大$x$与$\sqrt2 = 1.41421$相符。该软件包的测试将其检验到$10^{-4}$以内，沿分支的$H = 0$检验到$10^{-9}$以内。
:::

::: solution exr:lzn-lean
第一个定理分部分构造导数：第一分量用`hasFDerivAt_snd`，第二分量用链式法则`HasDerivAt.comp_hasFDerivAt`，其中用到`Real.hasDerivAt_sin`和`hasFDerivAt_fst`，由$\cos 0 = 1$消去因子。`HasFDerivAt.prodMk`将两个分量合并。第二个定理用`HasFDerivAt.fderiv`和`simp`计算`fderiv`。该文件已对照 Mathlib 核对。

```lean
open ContinuousLinearMap

/-- The pendulum field (x1, x2) ↦ (x2, -sin x1) has at the origin the derivative
(y1, y2) ↦ (y2, -y1), the linear field with matrix [[0, 1], [-1, 0]]. -/
theorem pendulum_hasFDerivAt :
    HasFDerivAt (fun p : ℝ × ℝ => (p.2, -Real.sin p.1))
      ((snd ℝ ℝ ℝ).prod (-(fst ℝ ℝ ℝ))) ((0 : ℝ), (0 : ℝ)) := by
  have h1 : HasFDerivAt (fun p : ℝ × ℝ => Real.sin p.1)
      (Real.cos ((0 : ℝ), (0 : ℝ)).1 • fst ℝ ℝ ℝ) ((0 : ℝ), (0 : ℝ)) :=
    (Real.hasDerivAt_sin _).comp_hasFDerivAt _ hasFDerivAt_fst
  simp only [Real.cos_zero, one_smul] at h1
  exact HasFDerivAt.prodMk hasFDerivAt_snd h1.neg

theorem pendulum_jacobian (y : ℝ × ℝ) :
    fderiv ℝ (fun p : ℝ × ℝ => (p.2, -Real.sin p.1)) ((0 : ℝ), (0 : ℝ)) y = (y.2, -y.1) := by
  rw [pendulum_hasFDerivAt.fderiv]
  simp
```
:::

::: solution exr:lzn-quadratic-form
1. 由@lem:lzn-adapted（取$\varepsilon = -\alpha/2$）和范数的等价性，得$|e^{tA}| \le C e^{\alpha t / 2}$，对$e^{tA^\mathsf{T}} = (e^{tA})^\mathsf{T}$也同样成立。因此被积函数以$C^2 e^{\alpha t}$为界，积分收敛。$P$是对称的，且对$\mathbf{y} \ne \mathbf{0}$有$\mathbf{y}^\mathsf{T} P \mathbf{y} = \int_0^\infty |e^{tA}\mathbf{y}|^2 \, dt > 0$。最后
$$ A^\mathsf{T} P + P A = \int_0^\infty \frac{d}{dt} \big( e^{tA^\mathsf{T}} e^{tA} \big) dt = \Big[ e^{tA^\mathsf{T}} e^{tA} \Big]_0^\infty = -I . $$
2. $\frac{d}{dt} V = \mathbf{y}^\mathsf{T}(A^\mathsf{T} P + PA)\mathbf{y} + 2 \mathbf{y}^\mathsf{T} P \mathbf{r}(\mathbf{y}) \le -|\mathbf{y}|^2 + 2 \lVert P \rVert \, |\mathbf{y}| \, |\mathbf{r}(\mathbf{y})|$，当$|\mathbf{r}(\mathbf{y})| \le |\mathbf{y}| / (4 \lVert P \rVert)$时它至多为$-\frac12 |\mathbf{y}|^2$。由$p_1 |\mathbf{y}|^2 \le V \le p_2 |\mathbf{y}|^2$（其中$p_1, p_2 > 0$是$P$的极值特征值）得$V' \le -V/(2p_2)$，所以只要解留在该区域内，就有$V(t) \le e^{-t/(2p_2)} V(0)$。@thm:lzn-attracting的首次离开论证适用于区域内$V$的一个水平集，并给出该定理，其中$\mu = 1/(4 p_2)$，$C = \sqrt{p_2/p_1}$。
3. 取$P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$时，由$A^\mathsf{T} P + PA = \begin{pmatrix} -2a & 4a - 2b \\ 4a - 2b & 8b - 2c \end{pmatrix} = -I$得$a = \frac12$、$b = 1$、$c = \frac92$。其行列式为$\frac54 > 0$。
:::

::: solution exr:lzn-unstable-not-stable
设$E_+$为实部为正的特征值对应的广义特征子空间之和，$E_-$为其余特征值对应的广义特征子空间之和；二者是$A$的不变实子空间，且$\mathbb{R}^n = E_+ \oplus E_-$（@thm:jor-decomposition）。设$\beta > 0$为最小的正实部。对$E_+$上的$-A$和$E_-$上的$A$应用@lem:lzn-adapted，得到内积，使$E_+$上$(A\mathbf{u}, \mathbf{u})_* \ge \frac34 \beta |\mathbf{u}|_*^2$，$E_-$上$(A\mathbf{v}, \mathbf{v})_* \le \frac14 \beta |\mathbf{v}|_*^2$。在$\mathbb{R}^n$上使用$|\mathbf{u} + \mathbf{v}|_*^2 = |\mathbf{u}|_*^2 + |\mathbf{v}|_*^2$。写$\mathbf{y} = \mathbf{x} - \mathbf{p} = \mathbf{u} + \mathbf{v}$，并选取$\delta$，使当$|\mathbf{y}|_* \le \delta$时$\mathbf{r}(\mathbf{y})$的分量满足$|\cdot|_* \le \frac{\beta}{8} |\mathbf{y}|_*$。对$V = |\mathbf{u}|_*^2 - |\mathbf{v}|_*^2$，
$$ V' \ge \tfrac32 \beta |\mathbf{u}|_*^2 - \tfrac12 \beta |\mathbf{v}|_*^2 - \tfrac{\beta}{2} |\mathbf{y}|_*^2 = \beta |\mathbf{u}|_*^2 - \beta |\mathbf{v}|_*^2 = \beta V $$
当$|\mathbf{y}|_* \le \delta$时，取任意小的起点$\mathbf{y}_0 \in E_+$。那么在该起点处$V > 0$，并且只要$|\mathbf{y}|_* \le \delta$成立就有$V(t) \ge e^{\beta t} V(0)$。由于在那里$V \le |\mathbf{y}|_*^2 \le \delta^2$，解必定离开集合$|\mathbf{y}|_* \le \delta$。
:::

::: solution exr:lzn-sinks-conjugate
1. $B = -I + 4J$，其中$J = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，且$-I$与$J$可交换。因此$e^{tB} = e^{-t} e^{4tJ} = e^{-t} R(4t)$。
2. $|\mathbf{h}(\mathbf{y})| = |\mathbf{y}|$，所以$\mathbf{h}$在$\mathbf{0}$处连续，在其他点也连续。反函数是$\mathbf{z} \mapsto R(4 \ln |\mathbf{z}|)\mathbf{z}$，同样连续。且$\mathbf{h}(e^{-t}\mathbf{y}) = R(-4\ln|\mathbf{y}| + 4t) e^{-t} \mathbf{y} = e^{-t} R(4t) \mathbf{h}(\mathbf{y})$。
3. 若$\mathbf{h}$在$\mathbf{0}$处可微，则当$s \to 0^+$时$\mathbf{h}(s\mathbf{e}_1)/s$收敛。但$\mathbf{h}(s\mathbf{e}_1)/s = R(-4 \ln s)\mathbf{e}_1$会无限多次绕单位圆。
:::

::: solution exr:lzn-unstable-manifold
1. $y = y_0 e^t$，$x = \big( x_0 - \frac{y_0^2}{3} \big) e^{-t} + \frac{y_0^2}{3} e^{2t}$。当$t \to -\infty$时，解趋于$\mathbf{0}$当且仅当$x_0 = y_0^2/3$：不稳定集是$x = y^2/3$。当$t \to \infty$时，解趋于$\mathbf{0}$当且仅当$y_0 = 0$：稳定集是$x$轴。
2. 逆转时间得到$x' = x - y^2$，$y' = -y$，并取新名称$X = y$，$Y = x$，得到$X' = -X$，$Y' = Y - X^2$。这就是@eq:lzn-planar-saddle，其中$\lambda = \mu = 1$、$g = 0$、$h = -X^2$。函数$h$不是全局利普希茨的，所以命题需要在正方形$|\mathbf{z}| \le r$（$4r \le \frac14$）上设置截断$h \circ \boldsymbol{\pi}$，其中$h$的利普希茨常数是$2r$。$\psi$的公式给出$\psi(\xi) = \int_0^\infty e^{-s} \xi^2 e^{-2s} \, ds = \xi^2/3$。
3. $\mathbf{h}(x, y) = (x - y^2/3, y)$：令$u = x - y^2/3$，则$u' = -x + y^2 - \frac23 y^2 = -u$。
:::

::: solution exr:lzn-hartman-paper
1. 引理要求$A$可逆且没有模长为$1$的特征值，并要求$\mathbf{F}$有界、连续且为利普希茨的、常数很小。若$\lambda$是$A$的特征值，则$e^\lambda$是$e^A$的特征值（@thm:jor-decomposition把$A$化为三角块），并且当$\operatorname{Re}\lambda \ne 0$时$|e^\lambda| = e^{\operatorname{Re} \lambda} \ne 1$。
2. 用$\mathbf{r} \circ \boldsymbol{\pi}$替换$\mathbf{r}$，其中用到到小球上的径向投影。新向量场是全局利普希茨的，常数接近$A$的常数；它的时间$1$映射是$e^A \mathbf{x} + \mathbf{F}(\mathbf{x})$，其中由常数变易法得$\mathbf{F}(\mathbf{x}) = \int_0^1 e^{(1 - s)A} \mathbf{r}(\boldsymbol{\pi}(\varphi_s(\mathbf{x}))) \, ds$。$\mathbf{F}$有界；根据@thm:cmap-dependence，当球很小时它的利普希茨常数很小。
3. $\mathbf{H}(\varphi_t(\mathbf{x})) = \int_0^1 e^{-sA} \mathbf{h}(\varphi_{s + t}(\mathbf{x})) \, ds = e^{tA} \int_t^{t + 1} \mathbf{g}(u) \, du$，其中$\mathbf{g}(u) = e^{-uA} \mathbf{h}(\varphi_u(\mathbf{x}))$。由于$\mathbf{h}(\varphi_{u + 1}(\mathbf{x})) = e^A \mathbf{h}(\varphi_u(\mathbf{x}))$，$\mathbf{g}$的周期是$1$，而在$[t, t + 1]$上的积分等于在$[0, 1]$上的积分，等于$\mathbf{H}(\mathbf{x})$。若$\mathbf{h} = I + \mathbf{u}$，其中$\mathbf{u}$有界，则$\mathbf{H} = I + \mathbf{U}$，其中$\mathbf{U}(\mathbf{x}) = \int_0^1 e^{-sA} \big( \varphi_s(\mathbf{x}) - e^{sA}\mathbf{x} + \mathbf{u}(\varphi_s(\mathbf{x})) \big) ds$；该式有界，因为$\varphi_s(\mathbf{x}) - e^{sA}\mathbf{x}$在$0 \le s \le 1$上有界（由常数变易法）。$\mathbf{H}$也共轭时间$1$映射，因此由唯一性$\mathbf{H} = \mathbf{h}$。
4. 不能。若共轭$\mathbf{h}$在$\mathbf{0}$处可微且导数$M$可逆，则对$\mathbf{h}(e^{-t}\mathbf{y}) = e^{tB}\mathbf{h}(\mathbf{y})$在$\mathbf{y} = \mathbf{0}$处求导得到$M e^{-t} = e^{tB} M$。于是$e^{tB} = e^{-t} I$，这是错的。因此线性化的特征值是光滑共轭的不变量，只有拓扑共轭才能把节点与焦点等同。
:::

::: solution exr:lzn-kermack-paper
1. 取常速率时，它们的方程是$\frac{dx}{dt} = -\kappa x y$、$\frac{dy}{dt} = \kappa x y - l y$和$\frac{dz}{dt} = l y$。它们是@eq:lzn-sir的对应形式，但用数代替了分数，其中$\beta = \kappa$乘以种群数量，且$\gamma = l$。阈值密度是$l / \kappa$，对应于$\rho = \gamma/\beta$。
2. 当$I_0 \to 0$时，方程为$S_\infty - \rho \ln S_\infty = S_0 - \rho \ln S_0$。令$S = \rho(1 + u)$。则$S - \rho \ln S = \rho \big( 1 + u - \ln(1 + u) \big) - \rho \ln \rho = \rho \big( 1 + \frac{u^2}{2} - \frac{u^3}{3} + \dots \big) - \rho\ln\rho$。到二阶为止，该式关于$u$是偶的，所以$u_\infty \approx -u_0$，也就是当$S_0 = \rho + n$且$n$很小时$S_\infty \approx \rho - n$。
3. $\int_0^\infty 890 \operatorname{sech}^2(0.2 t - 3.4) \, dt = \frac{890}{0.2} \big[ \tanh(0.2t - 3.4) \big]_0^\infty = 4450 (1 + \tanh 3.4) \approx 8890$.
:::
