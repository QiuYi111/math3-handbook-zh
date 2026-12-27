---
title: 答案与解法
---

## 自我检测

::: answer chk:phpl-portraits
1. 平衡点满足$y = 0$和$x(x - 1) = 0$，所以它们是$(0, 0)$和$(1, 0)$。雅可比矩阵是$\begin{pmatrix} 0 & 1 \\ -1 + 2x & 0 \end{pmatrix}$。在$(1, 0)$处，特征值为$\pm 1$，是鞍点。在$(0, 0)$处，特征值为$\pm i$。该系统是保守的，具有$V = \frac12 x^2 - \frac13 x^3$和$V''(0) = 1 > 0$，所以由@cor:phpl-minimum可知$(0, 0)$是中心。
2. 不。若解在$\mathbf{p}$点两次经过，则为周期解，第二次经过后会重复第一次之后所走的弧段。因此，在$\mathbf{p}$附近，轨道是一条切线为$\mathbf{f}(\mathbf{p})$的弧，而非两条相交的弧。只有通过平衡点才可能形成八字形，此时它由三条轨道组成，如@fig:phpl-potential所示。
3. $\mathbf{f}(\frac12, 1) = (1, \frac12 - \frac18 - \frac14) = (1, \frac18)$，向右上方并略微向上。
:::

::: answer chk:phpl-nullclines
1. $x'$的零轨是抛物线$y = x^2$，$y'$的零轨是直线$x = 2$。它们相交于$(2, 4)$，这是唯一的平衡点。
2. 在两条直线$x + 2y > 3$和$x + y > 2$都成立的上方区域，有$x' < 0$和$y' < 0$，所以向量场指向左下方。
3. $\mathbf{f}(2, 5) = \mathbf{0}$。若$\mathbf{x}(t) \to \mathbf{p}$，则$\mathbf{x}' = \mathbf{f}(\mathbf{x}) \to \mathbf{f}(\mathbf{p})$；而一个极限非零的导数会使$\mathbf{x}$无界。
:::

::: answer chk:phpl-conservative
1. $V'(x) = x - x^3$，所以$V(x) = \frac12 x^2 - \frac14 x^4$。平衡点是$(0, 0)$和$(\pm 1, 0)$。由$V''(x) = 1 - 3x^2$可知，点$(0, 0)$是中心（见@cor:phpl-minimum），而$(\pm 1, 0)$是鞍点，其特征值为$\pm\sqrt2$（见@thm:phpl-energy）。
2. 靠近稳定焦点的所有轨道都收敛到它，且$E$沿这些轨道保持不变。因此，$E$在整个$\mathbf{p}$的邻域内都等于$E(\mathbf{p})$。于是$\partial E / \partial y = y$将在一个开集上为零，这是不可能的。@thm:phpl-energy的对称性还给出了另一个理由：它会把稳定焦点变成不稳定焦点。
3. $V(x) = 2x^2 + \frac14 x^4$满足$V''(0) = 4$，所以小振动的周期是$2\pi / \sqrt4 = \pi$。
:::

::: answer chk:phpl-lotka-volterra
1. 这里$a = 3$、$b = 1$、$c = 2$和$d = \frac12$，所以$\mathbf{p} = (c/d, a/b) = (4, 3)$。每个周期内$y$的平均值是$3$。
2. 在最大值$x' = 0$处，因此$y = a/b$。沿该闭轨，$x$增加而$y < a/b$减少，同时$y > a/b$也减少，因此最大值是该闭轨上位于直线$y = a/b$上、且在$\mathbf{p}$右侧的点。
3. $H(x, y) = \varphi(x) + \psi(y)$，其中$\varphi(x) = d x - c \log x \ge \varphi(c/d)$且$\psi(y) = b y - a \log y \to \infty$，当$y \to 0$时。若$y(t) \to 0$，则$H(x(t), y(t)) \to \infty$，但$H$沿解保持不变。
:::

::: answer chk:phpl-index
1. $\mathbf{f}(\gamma(s)) = (\cos 2\pi s, -\sin 2\pi s)$有连续的角$-2\pi s$，所以指数是$-1$。
2. $0$。如果指数不是$0$，@cor:phpl-index-disc会在$D$中给出$\mathbf{f}$的一个零点。
3. 在$\gamma$的任何一点上，$\mathbf{f}$与$\mathbf{g}$的方向都不相反，否则$\mathbf{f} \cdot \mathbf{g} < 0$。因此，@thm:phpl-index-homotopy的第2部分适用。
:::

::: answer chk:phpl-equilibrium-index
1. $\det \begin{pmatrix} 2 & 1 \\ 1 & -3 \end{pmatrix} = -7 < 0$，所以由@prop:phpl-index-types知指数是$-1$。
2. 不对。由@thm:phpl-orbit-encloses可知，闭轨环绕的平衡点的指数之和为$1$，但鞍点的指数之和只能是$0$、$-1$或$-2$。
3. 每个点的指数都是$\pm 1$。指数为$+1$的平衡点有$n_+$个，指数为$-1$的平衡点有$n_-$个，$n_+ + n_- = 3$，$n_+ - n_- = 1$，所以恰好有一个是鞍点。
:::

::: answer chk:phpl-dulac
1. 不对。散度是$3x^2 + 3y^2$，它等于$\ge 0$，仅在$\mathbf{0}$处为零，因此$B = 1$是平面上的杜拉克函数，且@thm:phpl-dulac成立。
2. $x' = y$，$y' = x$是$-\nabla V$对于$V(x, y) = -x y$的。系统$x' = y$，$y' = -x$不是梯度系统：由$-V_x = y$和$-V_y = -x$可得$V_{xy} = -1$和$V_{yx} = 1$。它还有闭合轨道，而梯度系统不可能有闭合轨道。
3. 当$e = 0$时，@ex:phpl-dulac-lv处处给出$\operatorname{div}(B\mathbf{f}) = 0$。因此$B$不是杜拉克函数，因为其散度在开集上为零。
:::

## 习题

::: solution exr:phpl-nullclines-three
1. $x'$的零线是直线$y = x$，$y'$的零线是两条直线$x = \pm 1$。平衡点是$(1, 1)$和$(-1, -1)$。在直线$y = x$下方，场满足$x' > 0$；在其上方，场满足$x' < 0$。在带状区域$|x| < 1$内，场满足$y' > 0$；在该区域之外，场满足$y' < 0$。三个竖直条带与直线$y = x$把平面分成六个区域，四种符号组合都能出现。
2. 零线是$y = 0$和$y = -x$，它们只在平衡点$\mathbf{0}$相交。在四个区域中，$(x', y')$的符号分别为：$(+, -)$在$y > 0$，$y > -x$；$(+, +)$在$y > 0$，$y < -x$；$(-, +)$在$y < 0$，$y < -x$；$(-, -)$在$y < 0$，$y > -x$。
3. $x' = 0$在轴$x = 0$和直线$x + y = 1$上，$y' = 0$在轴$y = 0$和直线$x = \frac12$上。平衡点为$(0, 0)$、$(1, 0)$和$(\frac12, \frac12)$。在开象限$x' > 0$中，直线$x + y = 1$的下方有$x' < 0$，上方有$y' > 0$；当$x > \frac12$时$y' < 0$，当$x < \frac12$时。
:::

::: solution exr:phpl-pendulum-energy
1. $\frac{d}{dt}\big( \frac12 y^2 - \cos x \big) = y y' + x' \sin x = -y \sin x + y \sin x = 0$.
2. $E = \frac12 - 1 = -\frac12$。在转向点$y = 0$处，所以$\cos a = \frac12$且$a = \frac{\pi}{3}$。
3. 当它到达$x = \pi$且$y \ne 0$时，就越过顶部；即当$E > E(\pi, 0) = 1$时，也就是当$\frac12 y(0)^2 - 1 > 1$时，或$|y(0)| > 2$时。分界线位于水平线$E = 1$上，如@fig:phpl-opening所示。
:::

::: solution exr:phpl-saddle-index
1. $\mathbf{f}(\gamma(s)) = (\cos 2\pi s, -\sin 2\pi s) = (\cos(-2\pi s), \sin(-2\pi s))$。角$-2\pi s$是连续的，并变化了$-2\pi$，所以指数是$-1$。
2. $\mathbf{f}(\gamma(s)) = (\sin 2\pi s, \cos 2\pi s) = (\cos(\frac{\pi}{2} - 2\pi s), \sin(\frac{\pi}{2} - 2\pi s))$。该角变化了$-2\pi$，所以指数是$-1$。
3. $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$和$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$的行列式都为$-1$，由@prop:phpl-index-types可得$-1$。
:::

::: solution exr:phpl-duffing-hand
1. $V'(x) = x^3 - x$，所以$V(x) = \frac14 x^4 - \frac12 x^2$，这是一个双阱，包含$V(\pm 1) = -\frac14$和一个隆起$V(0) = 0$。平衡点是$(0, 0)$，因$V''(0) = -1$而为鞍点；以及$(\pm 1, 0)$，因$V''(\pm 1) = 2$而为中心。
2. 能量是$E = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$。能量水平$E = 0$是八字形曲线$y^2 = x^2 - \frac12 x^4$。它由鞍点和两条从鞍点出发又回到鞍点的轨道组成，一条在$x > 0$，一条在$x < 0$；它与$x$轴交于$0$和$\pm\sqrt2$。
3. 当$-\frac14 < E < 0$时，这个等能线由两条闭曲线组成，各围绕一个中心：小球在一个势阱中振动。当$E > 0$时，它是一条围绕三个平衡点的闭曲线：小球从一个势阱越过隆起滚到另一个势阱，再滚回来。能量水平$E = -\frac14$由这两个中心组成。
4. 程序显示出同样的图景。有阻尼时，闭轨变为螺旋线，最终趋向焦点$(\pm 1, 0)$，八字形曲线则分解为@fig:phpl-duffing的四条分界线。
:::

::: solution exr:phpl-lv-averages
1. 这里$a = 4$、$b = 2$、$c = 3$、$d = 1$，所以$\mathbf{p} = (3, 2)$和$H(x, y) = x - 3 \log x + 2 y - 4 \log y$。
2. 由@thm:phpl-lotka-volterra可知，每个周期的平均值都是$c/d = 3$和$a/b = 2$，因为证明只用到$\log x$和$\log y$在一个周期后回到各自初值这一点。
3. 在$\mathbf{p}$处的雅可比矩阵是$\begin{pmatrix} 4 - 2y & -2x \\ y & x - 3 \end{pmatrix} = \begin{pmatrix} 0 & -6 \\ 2 & 0 \end{pmatrix}$，其特征值为$\pm i\sqrt{12}$。小振动的周期接近$2\pi / \sqrt{12} = 1.8138$。经过$(4, 2)$的闭轨周期为$1.8259$，用龙格-库塔法算出。
4. $\frac1T \int_0^T \frac{x'}{x} \, dt = \frac{\log x(T) - \log x(0)}{T} = 0$，且$\frac{x'}{x} = 4 - 2y$。所以$4 - 2 \cdot \frac1T \int_0^T y \, dt = 0$，而$y$的平均值是$2$。
:::

::: solution exr:phpl-dulac-find
1. $\operatorname{div} \mathbf{f} = \frac{\partial y}{\partial x} + \frac{\partial}{\partial y}(-x - y + x^2 + y^2) = -1 + 2y$。它在直线$y = \frac12$上变号，因此$B = 1$不是平面上的杜拉克函数。
2. $\operatorname{div}(e^{kx} \mathbf{f}) = k e^{kx} y + e^{kx}(-1 + 2y) = e^{kx}\big( (k + 2) y - 1 \big)$。当$k = -2$时，它对所有点都给出$-e^{-2x} < 0$。
3. 所以$B = e^{-2x}$是平面上的杜拉克函数，由@thm:phpl-dulac可知不存在闭轨。平衡点为$(0, 0)$和$(1, 0)$。在$(0, 0)$处，雅可比矩阵$\begin{pmatrix} 0 & 1 \\ -1 + 2x & -1 + 2y \end{pmatrix}$的迹为$-1$，行列式为$1$，特征值为$\frac{-1 \pm i\sqrt3}{2}$，是稳定焦点。在$(1, 0)$处，行列式为$-1$，是鞍点。
:::

::: solution exr:phpl-small-period
1. 取$e = \frac12 \omega^2 a^2$，由@eq:phpl-period可得$T = 2 \int_{-a}^a \frac{dx}{\omega \sqrt{a^2 - x^2}} = \frac{2}{\omega} \big[ \arcsin \frac{x}{a} \big]_{-a}^{a} = \frac{2\pi}{\omega}$。
2. 取$e = \frac14 a^4$，有$2(e - V) = \frac12 (a^4 - x^4)$，再令$x = a u$，得到$T = 2 \int_{-a}^a \frac{\sqrt2 \, dx}{\sqrt{a^4 - x^4}} = \frac{2\sqrt2}{a} \int_{-1}^1 \frac{du}{\sqrt{1 - u^4}} = \frac{4\sqrt2}{a} \int_0^1 \frac{du}{\sqrt{1 - u^4}}$。该积分等于$1.3110$，所以$T = 7.4163 / a$。小振动的周期趋于$\infty$。
3. 取$V(0) = 0$。则$2V(x) = x^2 q(x)$，其中$q(x) = 2 \int_0^1 (1 - s) V''(s x) \, ds$，它属于$C^1$类，且满足$q(0) = \omega^2$。所以$w(x) = x \sqrt{q(x)}$在$0$附近属于$C^1$类，满足$w'(0) = \omega$和$w^2 = 2V$。设能量为$e$的轨道在$a_- < 0 < a_+$处转向。作代换$w(x) = \sqrt{2e} \sin\varphi$，得到$dx = \sqrt{2e} \cos\varphi \, d\varphi / w'(x)$和$\sqrt{2e - w^2} = \sqrt{2e} \cos\varphi$，所以。
$$ T = 2 \int_{-\pi/2}^{\pi/2} \frac{d\varphi}{w'(x(\varphi))} . $$
当$a \to 0$时，$e \to 0$和$x(\varphi) \to 0$一致地成立，所以$T \to 2\pi / w'(0) = 2\pi / \omega$。在第2部分中$V''(0) = 0$，因此假设不成立，极限$\infty$正是$2\pi/\omega$对$\omega = 0$的预测。
:::

::: solution exr:phpl-index-higher
1. 在单位圆$\bar z^2 = e^{-2 i \varphi}$上，其角$-2\varphi$变化了$-4\pi$。指数是$-2$。
2. $z^n = e^{i n \varphi}$的指数是$n$，$\bar z^n$的指数是$-n$。所以每个整数都是某个平衡点的指数。
3. $\mathbf{f}(\cos\varphi, \sin\varphi) = (\cos^2\varphi, -\sin\varphi)$的第一个分量$\ge 0$，且它只在$\varphi = \pm\frac{\pi}{2}$处$(0, \mp 1)$。所以其角保持在$[-\frac{\pi}{2}, \frac{\pi}{2}]$，变化为$0$。指数是$0$。在$\mathbf{0}$附近，场在$y$轴以外处处向右，并指向$x$轴。左侧的轨道像在节点处那样汇入，右侧的轨道像在鞍点处那样离开：该点是鞍结点。
4. 当$n \ge 2$以及在第三部分中，$\det D\mathbf{f}(\mathbf{0}) = 0$，所以@prop:phpl-index-types不适用。当$n = 1$时，行列式分别为$1$和$-1$，指数与之一致。
:::

::: solution exr:phpl-lienard
1. $\operatorname{div} \mathbf{f} = -g(x) < 0$，所以$B = 1$是平面上的杜拉克函数，且@thm:phpl-dulac排除了闭轨。
2. 唯一的平衡点是 $\mathbf{0}$，因此由 @thm:phpl-orbit-encloses可知，存在一个闭合轨道环绕它。发散量为 $1 - 3y^2$，在带状区域 $|y| < 1/\sqrt3$上为正。该带状区域是凸的，因此其中每一个简单闭合曲线的内部都包含在该区域内，而 @thm:phpl-dulac与$B = 1$表明，不存在位于该带状区域内的闭合轨道。
3. 对瑞利方程求导。由于$\big( (1 - x'^2) x' \big)' = (1 - 3x'^2) x''$，函数$v = x'$满足$v'' - (1 - 3v^2) v' + v = 0$。由$u = \sqrt3 \, v$可知，这变为$u'' - (1 - u^2) u' + u = 0$，即带有$\mu = 1$的范德波尔方程。
:::

::: solution exr:phpl-compute
1. 对于阻尼摆，平衡点是 $(k\pi, 0)$。雅可比矩阵是 $\begin{pmatrix} 0 & 1 \\ -\cos x & -\frac12 \end{pmatrix}$。在 $(2k\pi, 0)$处，特征值是 $-\frac14 \pm 0.9682 i$，为稳定焦点。在 $((2k + 1)\pi, 0)$处，特征值是 $0.7808$ 和 $-1.2808$，为鞍点，对应的特征向量是 $(1, 0.7808)$ 和 $(1, -1.2808)$。
2. 零轨线是$y = 0$（当$x'$时）和$y = -2 \sin x$（当$y'$时）。鞍点$(\pi, 0)$的不稳定分界线终止于焦点$(0, 0)$和$(2\pi, 0)$：能量$\frac12 y^2 - \cos x$在这些线上从$1$开始并逐渐减小，因此无法到达下一个鞍点。稳定分界线分别从左侧上方和右侧下方进入。每条轨道最终都终止于相邻两条鞍点稳定分界线之间的带状区域内的焦点。
3. `Index`给出$1$，表示以每个焦点为圆心、半径为$0.5$的圆，以及以每个鞍点为圆心、半径为$-1$的圆。
4. $(\pi, 0)$处从左上进来的稳定分界线与$y$轴相交于$y = 3.0885$。在其下方，经过$(0, y_0)$的轨道会螺旋进入$(0, 0)$；在其上方，轨道会经过$x = \pi$并螺旋进入$(2\pi, 0)$。因此，当$y_0 > 3.0885$时，单摆会越过顶部，而在无摩擦时只需$y_0 > 2$。
:::

::: solution exr:phpl-lean
令$H(t) = \frac12 y(t)^2 - \cos x(t)$。幂函数求导法则给出第一项的导数$2 y(t) \cdot (-\sin x(t)) / 2$，链式法则给出$\cos x(t)$的导数$-\sin x(t) \cdot y(t)$。两者之差为$0$，`simp`和`ring`验证了这一点。在$\mathbb{R}$上处处导数为$0$的函数是常数函数，即`is_const_of_deriv_eq_zero`。该文件已与 Mathlib 核对。

```lean
open Real

theorem pendulum_energy_deriv (x y : ℝ → ℝ) (t : ℝ)
    (hx : HasDerivAt x (y t) t) (hy : HasDerivAt y (-Real.sin (x t)) t) :
    HasDerivAt (fun s => y s ^ 2 / 2 - Real.cos (x s)) 0 t := by
  have h := ((hy.pow 2).div_const 2).sub hx.cos
  convert h using 1
  simp
  ring

theorem pendulum_energy_const (x y : ℝ → ℝ)
    (hx : ∀ t, HasDerivAt x (y t) t) (hy : ∀ t, HasDerivAt y (-Real.sin (x t)) t) (t : ℝ) :
    y t ^ 2 / 2 - Real.cos (x t) = y 0 ^ 2 / 2 - Real.cos (x 0) := by
  have h : ∀ s, HasDerivAt (fun s => y s ^ 2 / 2 - Real.cos (x s)) 0 s :=
    fun s => pendulum_energy_deriv x y s (hx s) (hy s)
  exact is_const_of_deriv_eq_zero (fun s => (h s).differentiableAt) (fun s => (h s).deriv) t 0
```
:::

::: solution exr:phpl-lv-logistic
1. 在$Q$中，$y' = 0$需要$x = c/d$，然后$x' = 0$需要$a - e c/d - b y = 0$。所以$\mathbf{p} = (x^*, y^*)$需要$x^* = c/d$和$y^* = \frac{a d - c e}{b d} > 0$。
2. 由于$a = e x^* + b y^*$和$c = d x^*$，系统化为$x' = x\big( -e(x - x^*) - b(y - y^*) \big)$，$y' = d \, y (x - x^*)$。所以
$$ \frac{d}{dt} H = d \Big( 1 - \frac{x^*}{x} \Big) x' + b \Big( 1 - \frac{y^*}{y} \Big) y' = -d e (x - x^*)^2 - d b (x - x^*)(y - y^*) + b d (y - y^*)(x - x^*) , $$
这就是$-d e (x - x^*)^2$。
3. $H$是$x$的函数与$y$的函数之和，当$0$时和当$\infty$时，这个和都趋于$\infty$。因此，集合$K = \{ H \le H(x(0), y(0)) \}$是$Q$的紧子集。由第2部分可知，$H$不会增加，所以解在$t \ge 0$内始终位于$K$中，而@thm:exu-blowup表明它对所有$t \ge 0$都存在。
4. 在周期为$T$的闭合轨道上，$0 = H(T) - H(0) = -d e \int_0^T (x - x^*)^2 \, dt$，因此$x \equiv x^*$。然后$x' = 0$给出$y \equiv y^*$，该轨道是平衡点，而非闭合轨道。
:::

::: solution exr:phpl-fta
1. 在$|z| = R$上且$R > 1$时，$|p(z) - z^n| \le \sum_{k < n} |a_k| R^k \le R^{n-1} \sum_{k < n} |a_k| < R^n = |z^n|$。
2. 根据第1部分，场$p$和$z^n$在圆上永远不会方向相反，因此根据@thm:phpl-index-homotopy的第2部分，它们具有相同的索引。$z^n$的索引是$n$，因为$(R e^{i\varphi})^n$的角度为$n\varphi$。
3. 指数$n$不是$0$，所以$p$在半径为$R$的圆盘内有一个零点，依据@cor:phpl-index-disc。
4. 零点是 $\pm i$。作为平面的映射，$z \mapsto p(z)$在 $z_0$处的雅可比矩阵为乘以 $p'(z_0)$的矩阵，其行列式为 $|p'(z_0)|^2 = |2 z_0|^2 = 4 > 0$。因此，两个零点的索引均为 $+1$，它们的和 $2$等于大圆的索引 $n = 2$。
:::

::: solution exr:phpl-orbit-count
1. 设$\Gamma$的周期为$T$，并令$\gamma(s) = \mathbf{x}(-sT)$。则$\gamma$逆时针运行，且$\mathbf{f}(\gamma(s)) = \mathbf{x}'(-sT) = -\gamma'(s)/T$。曲线乘以$-1$不改变它的环绕数，因此$I_{\mathbf{f}}(\gamma)$是$\gamma'$的环绕数，而根据@lem:phpl-hopf这个环绕数为$1$。
2. 根据@thm:phpl-orbit-encloses，内部的指数之和为$1$，而根据@prop:phpl-index-types，每个指数都是$\pm 1$。所以$n_+ - n_- = 1$，且$n_+ + n_- = 2 n_- + 1$是奇数。
3. 中心$(\pm 1, 0)$具有索引$+1$，鞍点$(0, 0)$具有索引$-1$。一个闭合轨道恰好包围一个中心，且不包含其他任何平衡点，或者包围全部三个平衡点。这些轨道具有$E < 0$和$E > 0$在@exr:phpl-duffing-hand中的情形。
4. 平衡点为 $(\pm 1, 0)$。在 $(1, 0)$ 处，雅可比矩阵为 $\operatorname{diag}(2, -2)$，是一个索引为 $-1$ 的鞍点。在 $(-1, 0)$ 处，它为 $\operatorname{diag}(-2, -2)$，是一个索引为 $+1$ 的节点。因此，闭轨线会环绕 $(-1, 0)$ 而不会环绕 $(1, 0)$。但在直线 $x = -1$ 上，场是 $(0, -2y)$，所以该直线由轨道构成，任何环绕 $(-1, 0)$ 的闭轨线都必须穿过它。因此不存在闭轨线。直接地：$x$ 单独满足 $x' = x^2 - 1$，因此它是单调的，除非为常数，否则不可能是周期解。
:::

::: solution exr:phpl-dulac-annulus
1. 设$\Gamma \subset D$为一个闭轨。闭盘$\lVert \mathbf{x} - \mathbf{c} \rVert \le r_1$是连通的，并且不与$\Gamma$相交，因此它位于$\Gamma$内部或外部。集合$\lVert \mathbf{x} - \mathbf{c} \rVert \ge r_2$是连通的、无界的，并且不与$\Gamma$相交，因此它位于外部。如果该盘也位于外部，则$\Gamma$的内部将包含于$D$中，而对$\Gamma$内部的@thm:phpl-dulac的证明将导致矛盾。所以该盘位于$\Gamma$内部。
2. 设$\Gamma_1 \ne \Gamma_2$是$D$中的闭合轨道。它们互不相交；由第1部分可知，它们都环绕孔洞，因此围成一个环$A \subset D$。在$A$上应用格林定理可得
$$ \iint_A \operatorname{div}(B\mathbf{f}) \, dx \, dy = \pm \oint_{\Gamma_1} B (f \, dy - g \, dx) \pm \oint_{\Gamma_2} B (f \, dy - g \, dx) . $$
沿轨道 $dx = f \, dt$ 和 $dy = g \, dt$，所以 $f \, dy - g \, dx = 0$，右边是 $0$。左边的被积函数是连续的，具有单一符号，且在开集 $A$ 上不恒为 $0$，因此左边不为 $0$，矛盾。
3. $r > 1/\sqrt2$ 中的闭轨道是紧致的，因此位于一个环 $1/\sqrt2 < r < r_2$ 内。在该环中，$\operatorname{div} \mathbf{f} = 2 - 4r^2 < 0$ 成立，所以 $B = 1$ 是一个杜拉克函数，根据第2部分，该环至多有一个闭轨道。单位圆就是一个这样的轨道。
:::

::: solution exr:phpl-hopf
1. 在非对角线且不在$(0, 1)$上的点处，$F$是连续的，因为$\gamma$在$[0, 1)$上是单射，所以$\gamma(t) \ne \gamma(s)$。在点$(s_0, s_0)$附近，$\gamma(t) - \gamma(s) = \int_s^t \gamma'(u) \, du = (t - s)\big( \gamma'(s_0) + o(1) \big)$，所以$F(s, t) \to \gamma'(s_0)/\lVert \gamma'(s_0) \rVert$。在$(0, 1)$附近，利用周期性，由$t - 1 - s < 0$，有$\gamma(t) - \gamma(s) = \gamma(t - 1) - \gamma(s) = (t - 1 - s)\big( \gamma'(0) + o(1) \big)$，所以$F \to -\gamma'(0)/\lVert \gamma'(0) \rVert$。
2. 在对角线$F(s, s) = \gamma'(s)/\lVert \gamma'(s) \rVert$上，其环绕数与$\gamma'$相同。设$\alpha$为对角线路径，$\beta$为沿两边的路径。先走$\alpha$，再逆向走$\beta$；这样得到一条闭合曲线$\sigma$，位于$T$中。同伦$\lambda \sigma$、$0 \le \lambda \le 1$始终在凸集$T$内，并结束于常数路径$(0, 0)$。由@thm:phpl-index-homotopy可知，曲线$F \circ \sigma$关于$\mathbf{0}$的环绕数等于常数曲线的环绕数，即$0$。因此，沿$\alpha$和沿$\beta$的角变化量相等。
3. $F(0, t)$是从最低点$\gamma(0)$指向$\gamma(t)$的方向，因此其第二个坐标是$\ge 0$。它从$\gamma'(0)/\lVert \gamma'(0) \rVert = (1, 0)$开始，到$F(0, 1) = (-1, 0)$结束。在闭合上半平面中，一个连续的角度恰好变化了$\pi$。在第二段路径中，$F(s, 1) = (\gamma(0) - \gamma(s))/\lVert \gamma(0) - \gamma(s) \rVert$的第二个坐标是$\le 0$，并从$(-1, 0)$延伸到$F(1, 1) = (1, 0)$：再次变化了$\pi$。总变化量为$2\pi$，因此环绕数是$1$。
4. 如果$\gamma$顺时针运行，$\tilde\gamma(s) = \gamma(1 - s)$逆时针运行，其环绕数为$1$。由于$\tilde\gamma'(s) = -\gamma'(1 - s)$沿着$\gamma'$的反方向运行，旋转了$\pi$，因此$\gamma'$的环绕数为$-1$。
:::

::: solution exr:phpl-volterra-paper
1. 维塔利方程对猎物是$x' = x(a - b y)$，对捕食者是$y' = y(-c + d x)$。其中$a$是没有捕食者的猎物增长率，$c$是没有猎物的捕食者死亡率，$b$和$d$是相遇速率。
2. 周期律指出，种群数量呈周期性变化，其周期仅依赖于常数和初始值。守恒平均律指出，一个周期内的平均值与初始值无关。这两条是@thm:phpl-lotka-volterra和@eq:phpl-lv-averages的第一个陈述。
3. 新系统是$x' = x(a - \varepsilon - b y)$，$y' = y(-c - \varepsilon + d x)$，形式上仍为@def:phpl-lotka-volterra，其中$a - \varepsilon > 0$和$c + \varepsilon$代替了$a$和$c$。通过@eq:phpl-lv-averages，平均值为$(c + \varepsilon)/d$和$(a - \varepsilon)/b$。
4. 战争期间$\varepsilon$较小。由第3部分可知，捕食者的平均值上升，猎物的平均值下降，所以捕食者在捕获量中的份额上升，正如达安孔纳所发现的那样。
:::

::: solution exr:phpl-lotka-paper
1. Lotka模型中的宿主扮演猎物$x$的角色，寄生虫扮演捕食者$y$的角色。常数$a$是在没有寄生虫时宿主的增长率，$c$是在没有宿主时寄生虫的减少率。常数$b$是寄生虫消灭宿主的速率，$d$是宿主供养寄生虫的速率。
2. 分离变量得 $\frac{a - b y}{y} \, dy = \frac{-c + d x}{x} \, dx$。积分得 $a \log y - b y = -c \log x + d x + \text{const}$，即 $H(x, y) = \text{const}$。
3. 代入$x = c/d + u$和$y = a/b + v$后，线性方程为$u' = -\frac{b c}{d} v$和$v' = \frac{a d}{b} u$。因此$u'' = -a c \, u$，周期为$2\pi / \sqrt{a c}$。
4. 对于@ex:phpl-lv-numbers，$a c = 2$且$2\pi/\sqrt2 = 4.4429$。周期从$4.4455$到$5.3754$随循环的大小而增大，所以小振荡的周期只是小循环的极限情形。
:::
