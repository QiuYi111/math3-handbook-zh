---
title: 答案与解法
---

## 自我检测

::: answer chk:lyap-stability
1. $x' = 0$的每个解都是常数，所以对一切$t$有$|x(t) - 0| = |\xi|$，取$\delta = \varepsilon$即可。因此$0$是稳定的。它不是渐近稳定的，因为满足$\xi \ne 0$的解都不趋于$0$。
2. 解为$x(t) = \xi / (1 - t\xi)$。当$\xi > 0$时，无论$\xi$多小，解都在$t \to 1/\xi$时趋于$\infty$。所以对任何$\delta$，都无法保证$\varepsilon = 1$成立，因此$0$是不稳定的。当$\xi < 0$时，解对一切$t \ge 0$都存在，且$|x(t)| = |\xi| / (1 + t|\xi|) \to 0$。
3. 解为$(\xi_1 e^{at}, \xi_2 e^{-t})$。当$a \le 0$时稳定，当$a < 0$时渐近稳定。当$a = 0$时，点$(\xi_1, 0)$都是平衡点，因此不会被原点吸引。
:::

::: answer chk:lyap-functions
1. $\dot V = 2x \cdot (-x^3) = -2x^4 \le 0$，且$V$除$0$外处处为正。因此$V$是$\mathbb{R}$上的李雅普诺夫函数，$0$是稳定的。
2. $\dot V = 2 x_1 x_2 + 2 x_2 (-x_1) = 0$，所以$V$是一个李雅普诺夫函数，且$\mathbf{0}$是稳定的。它不是渐近稳定的：$V$沿每条解保持不变，因此具有$V(\boldsymbol{\xi}) > 0$的解会停留在其圆周上。
3. $\dot V = 2 x_1 (-x_1 + x_2) - 2a x_2^2 = -2 (x_1^2 - x_1 x_2 + a x_2^2)$的形式$x_1^2 - x_1 x_2 + a x_2^2$在$1 - 4a \le 0$时非负。因此每一个$a \ge \frac14$都成立，例如$a = 1$。
:::

::: answer chk:lyap-asymptotic
1. $\dot V = -2 x_1^2 - 2 x_2^2 + 2 x_1 x_2^2$。在$(2, 3)$处，它为$-8 - 18 + 36 = 10 > 0$，所以$V$在$\mathbb{R}^2$上不严格。令$x_1 = r\cos\theta$、$x_2 = r\sin\theta$，则$x_1 x_2^2 \le r^3 \cdot \frac{2}{3\sqrt3}$，$\cos\theta \sin^2\theta$的最大值。所以对$0 < r^2 < \frac{27}{4}$有$\dot V < 0$。
2. 平衡点是$0$和$\pm 1$。由相线可知，区间$(-1, 1)$内的解趋于$0$，而满足$|\xi| > 1$的解则远离$0$。因此，吸引域是$(-1, 1)$。
3. 经过第二个平衡点$\mathbf{q}$的解是常数，因此它不会趋近于$\mathbf{p}$。
:::

::: answer chk:lyap-linear
1. 对于对角阵$A$，方程在对角线上写为$2 a_i p_{ij}$，在非对角线上写为$(a_i + a_j) p_{ij}$。所以$P = \operatorname{diag}(\frac12, \frac16)$。
2. $A$的特征值为$a$和$-1$。由@thm:lyap-equation可知，正定解存在当且仅当$a < 0$。对于$a = 1$，方程根本没有解，因为$a + (-1) = 0$（@exr:lyap-sylvester）。
3. 转置该方程：$P^{\mathsf T}$是$A^{\mathsf T} P^{\mathsf T} + P^{\mathsf T} A = -Q^{\mathsf T} = -Q$的解。若解唯一，则$P^{\mathsf T} = P$。
:::

::: answer chk:lyap-lasalle
1. $\dot V = 0$处处成立，因此$E$是整个圆盘。每个以$\mathbf{0}$为中心的圆都是一个轨道，所以圆盘是不变的，且$M$就是整个圆盘。定理仅说明解会保持在圆盘附近，这一点我们早已知道。
2. $\varphi_t(\boldsymbol{\xi}) = (\xi_1 e^{-t}, \xi_2 e^{-2t}) \to \mathbf{0}$，所以 $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$。
3. $\dot V = 2 x_1 x_2 + 2 x_2 (-x_1 - x_2) = -2 x_2^2$，所以$Z$是$x_1$轴。在$Z$中的轨道上，$x_2 = 0$对所有$t$成立，因此$x_2' = -x_1 = 0$。唯一的此类轨道是$\{ \mathbf{0} \}$，且$\mathbf{0}$是渐近稳定的。
:::

::: answer chk:lyap-gradient-hamiltonian
1. 第一个是$V = x_1^2 + 2 x_2^2$的梯度系统。第二个不是，因为$\partial f_1 / \partial x_2 = 1$和$\partial f_2 / \partial x_1 = -1$。它是$H = \frac12 (x_1^2 + x_2^2)$的哈密顿系统。
2. $H = \frac12 x_2^2 + \frac12 x_1^2 - \frac13 x_1^3$给出$\partial H / \partial x_2 = x_2$和$-\partial H / \partial x_1 = -x_1 + x_1^2$。平衡点是$\mathbf{0}$和$(1, 0)$。在$\mathbf{0}$处，黑塞矩阵为$I$，是严格极小值，因此$\mathbf{0}$是稳定的。在$(1, 0)$处，黑塞矩阵为$\operatorname{diag}(-1, 1)$；取$u = x_1 - 1$时，线性化为$u' = x_2$、$x_2' = u$，特征值为$\pm 1$，所以$(1, 0)$不稳定。
3. 不对。线性化是负的黑塞矩阵，它是对称矩阵，特征值为实数。
:::

::: answer chk:lyap-instability
1. 对$x \ne 0$有$\dot V = 2x \cdot x^3 = 2x^4 > 0$，且在$0$附近$V > 0$。由@thm:lyap-chetaev的最简单情形，$0$不稳定。
2. $\dot V = 2 x_1 \cdot x_1 - 2 x_2 \cdot (-x_2) = 2 (x_1^2 + x_2^2)$。取$G = \{ \mathbf{x} \in B_1 : |x_1| > |x_2| \}$。其中$V > 0$且$\dot V > 0$；在$B_1$中它的边界上，$|x_1| = |x_2|$且$V = 0$。
3. 在第二和第四象限$V = uv < 0$，因此条件2在那里不成立。
:::

## 练习题

::: solution exr:lyap-scalar
1. 在$\mathbb{R}$上严格成立$\dot V = -2x^4$。每个集合$V \le c$都是紧区间$[-\sqrt c, \sqrt c]$，所以由@prop:lyap-sublevel，每个解都趋于$0$。
2. 对$(-1, 1)$严格成立$\dot V = -2x^2 (1 - x^2)$。对$c < 1$，区间$[-\sqrt c, \sqrt c]$位于吸引域内，所以$(-1, 1)$也位于吸引域内。
3. 对$(-\pi, \pi)$严格成立$\dot V = -2x \sin x$，因为对$0 < |x| < \pi$有$x \sin x > 0$。当$c < \pi^2$时，区间$[-\sqrt c, \sqrt c]$表明$(-\pi, \pi)$位于吸引域内。
:::

::: solution exr:lyap-vdot
1. $\dot V = 2 x_1 (-x_1 + x_2) + 2 x_2 (-x_1 - x_2) = -2 (x_1^2 + x_2^2)$。该函数在$\mathbb{R}^2$上严格，且原点是全局渐近稳定的。
2. $\dot V = 0$。由@thm:lyap-stability，原点是稳定的，但不是渐近稳定的，因为每个解都停留在各自的圆上。
3. $\dot V = -2 x_1^4 + 2 x_1 x_2 - 2 x_1 x_2 - 2 x_2^4 = -2 (x_1^4 + x_2^4)$。该函数在$\mathbb{R}^2$上严格，且原点是全局渐近稳定的。
:::

::: solution exr:lyap-equation-practice
1. 取$P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$时，
$$ A^{\mathsf T} P + PA = \begin{pmatrix} -2a & a - 3b \\ a - 3b & 2b - 4c \end{pmatrix} . $$
设其等于 $-I$ 得到 $a = \frac12$、$b = \frac16$ 和 $c = \frac13$。
2. $a = \frac12 > 0$和$\det P = \frac16 - \frac{1}{36} = \frac{5}{36} > 0$，所以$P$是正定的，依据@thm:positive-definite-tests。
3. $\dot V = 2 \mathbf{x}^{\mathsf T} P A \mathbf{x} = \mathbf{x}^{\mathsf T} (A^{\mathsf T} P + PA) \mathbf{x} = -\lVert \mathbf{x} \rVert^2$.
:::

::: solution exr:lyap-gradient-check
1. $\partial f_1 / \partial x_2 = -1 = \partial f_2 / \partial x_1$。对$V = x_1^2 + x_1 x_2 + x_2^2$，向量场是$-\nabla V$。
2. $\partial f_1 / \partial x_2 = 1$ 和 $\partial f_2 / \partial x_1 = -1$。
3. $H = x_1 x_2$，因为$\partial H / \partial x_2 = x_1$和$-\partial H / \partial x_1 = -x_2$。原点是$H$的一个鞍点，而非严格极值点，因此该命题不适用。
:::

::: solution exr:lyap-cubic-friction
1. $Z$就是$x_1$轴。在$Z$中的轨道上，对所有$t$有$x_2 = 0$，所以$x_2' = -x_1 = 0$。因此，$Z$中只有$\{ \mathbf{0} \}$。
2. 每个圆盘$V \le c$都是紧的，且由@prop:lyap-sublevel正向不变。它的集合$E$是该圆盘中$x_1$轴上的线段，且$M = \{ \mathbf{0} \}$如第1部分。由@thm:lyap-lasalle，每个解都趋于$\mathbf{0}$。
3. $\dot V = 2 x_1^3 x_2 + 2 x_2 (-x_1^3 - x_2) = -2 x_2^2$。在$\{ x_2 = 0 \}$的一条轨道上，$x_2' = -x_1^3 = 0$，所以$x_1 = 0$。集合$V \le c$是紧致的，且第 1 和第 2 部分仍然适用。
:::

::: solution exr:lyap-basin-open
1. 由于$\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$，存在$T$使$\varphi_T(\boldsymbol{\xi}) \in B_\eta$。流的定义域是开的，且流在其上连续，所以存在以$\boldsymbol{\xi}$为中心的球$B$，使得对$\boldsymbol{\zeta} \in B$，$\varphi_T(\boldsymbol{\zeta})$有定义且位于$B_\eta$中。于是$\varphi_t(\boldsymbol{\zeta}) = \varphi_{t - T}(\varphi_T(\boldsymbol{\zeta})) \to \mathbf{p}$，所以$B \subseteq \mathcal{A}(\mathbf{p})$。
2. 路径$t \mapsto \varphi_t(\boldsymbol{\xi})$，$0 \le t \le T$，将$\boldsymbol{\xi}$连接到吸引域内$B_\eta$的一点，因为吸引域是不变的。球$B_\eta$是道路连通的。所以吸引域中任意两点都可由其中的路径相连。
3. 平衡点是$0$和$\pm 1$。由相线可知，满足$\xi > 0$的解趋于$1$，其余解则不然。因此$\mathcal{A}(1) = (0, \infty)$。
:::

::: solution exr:lyap-exponential
1. 在$B_\rho$上，$\dot V \le 0$。一个离开$\{ V \le c \}$的解，在$B_\rho$内首次出现$V > c$的时刻，$V$不增加。这就是@prop:lyap-sublevel中的论证。
2. $\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2 \le -V / (2\nu)$。因此$\frac{d}{dt} \big( e^{t/(2\nu)} V \big) \le 0$，由此得到所给界。
3. $\mu \lVert \mathbf{x}(t) - \mathbf{p} \rVert^2 \le V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) e^{-t/(2\nu)} \le \nu \lVert \boldsymbol{\xi} - \mathbf{p} \rVert^2 e^{-t/(2\nu)}$。两边开平方。
4. $P$的特征值为$\frac{17}{8} \pm \frac{\sqrt{17}}{8}$，所以$\nu \approx 2.640$，$1/(4\nu) \approx 0.095$。$A$的特征值实部为$-\frac14$。该界正确，但收敛慢，因为$Q = I$不匹配该系统的衰减。
:::

::: solution exr:lyap-pendulum-level
1. 由@cor:lyap-linearization在$\mathbf{p} = \mathbf{0}$处的证明，$\dot V = -\lVert \mathbf{x} \rVert^2 + 2 \mathbf{x}^{\mathsf T} P \mathbf{g}$。$P\mathbf{x}$的第二个分量为$\frac12 x_1 + 2 x_2$，所以$2 \mathbf{x}^{\mathsf T} P \mathbf{g} = (x_1 + 4 x_2)(x_1 - \sin x_1)$。
2. $|x_1 + 4 x_2| \le 5 \lVert \mathbf{x} \rVert$和$|x_1 - \sin x_1| \le \lVert \mathbf{x} \rVert^3 / 6$，因此第二项最多为$\frac56 \lVert \mathbf{x} \rVert^4$。
3. 所以对$0 < \lVert \mathbf{x} \rVert^2 < \frac65$有$\dot V < 0$。在椭圆$V \le c$上，$\lVert \mathbf{x} \rVert^2 \le c / 1.6096$，当$c < 1.9315$时小于$\frac65$。该椭圆是紧的，而@prop:lyap-sublevel把它纳入吸引域。
:::

::: solution exr:lyap-circle-outside
1. $\frac{d}{dt} r^2 = 2 x_2^2 (1 - r^2) \le 0$而$r^2 \ge 1$。单位圆是不变的，因此由唯一性可知，位于其外的解无法到达它。所以$r^2$不会增加且始终大于$1$。
2. $c = (r^2 - 1)^2 \ge 1$，且$V \le c$即$r^2 \le 1 + \sqrt c$，是一个闭盘。它紧且正向不变，因为$\dot V \le 0$。$E$是单位圆加上盘内$x_1$轴上的线段。在轴上，只有原点是轨道，因此$M$是圆加上原点。
3. 解到$M$的距离趋近于$0$，且解始终距离原点至少$1$。因此其到圆的距离趋近于$0$。
:::

::: solution exr:lyap-source
1. $-A$的特征值实部为负，所以$(-A)^{\mathsf T} P + P(-A) = -I$有正定解$P$。这正是$A^{\mathsf T} P + PA = I$。
2. 其中$\mathbf{f}(\mathbf{x}) = A\mathbf{y} + \mathbf{g}(\mathbf{x})$，$\dot V = \lVert \mathbf{y} \rVert^2 + 2 \mathbf{y}^{\mathsf T} P \mathbf{g} \ge \big( 1 - 2 \lVert P \rVert \omega(r) \big) \lVert \mathbf{y} \rVert^2$。取$\rho$满足$\omega(\rho) < 1/(4 \lVert P \rVert)$。
3. $V(\mathbf{p}) = 0$，其他地方$V > 0$，除$\mathbf{p}$外$B_\rho$上$\dot V > 0$。取不含$\mathbf{p}$的$G = B_\rho$。条件3成立，因为$B_\rho$中$G$的唯一边界点是$\mathbf{p}$。
4. $A = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$的特征值为$\frac12 (1 \pm i\sqrt3)$，因此原点是不稳定的。
:::

::: solution exr:lyap-compute
1. $A = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$，其特征值为$\frac12 (-1 \pm i\sqrt3)$和$P = \begin{pmatrix} 3/2 & -1/2 \\ -1/2 & 1 \end{pmatrix}$。
2. `LargestLevel`给出$c \approx 2.30$。椭圆的面积为$\pi c / \sqrt{\det P} = \pi c / \sqrt{5/4} \approx 6.46$。
3. 约$37.5\%$的网格点被吸引，形成一个面积约为$13.5$的区域。
4. 被吸引的点填满原点附近一个近似圆形的区域，该区域约为椭圆面积的两倍。它的边界是一条闭曲线，是范德波尔方程的周期轨道按逆向时间运行得到的。第12章研究这类轨道。
:::

::: solution exr:lyap-lean
由链式法则，$V' = 2 x x' + 2 y y' = -2x^2 - 2y^2$。在 Lean 中，`HasDerivAt.pow`和`HasDerivAt.add`给出导数，而`ring`符合这个形式。函数$V$的导数不是正的，因此由`antitone_of_hasDerivAt_nonpos`可知它是单调非增的；`show`陈述了符号条件，`nlinarith`验证了它。该文件已对照 Mathlib 检查过。

```lean
theorem lyap_deriv (x y : ℝ → ℝ) (t : ℝ)
    (hx : HasDerivAt x (-x t) t) (hy : HasDerivAt y (-y t) t) :
    HasDerivAt (fun t => x t ^ 2 + y t ^ 2) (-2 * (x t ^ 2 + y t ^ 2)) t := by
  have h := (hx.pow 2).add (hy.pow 2)
  convert h using 1
  push_cast
  ring

theorem lyap_antitone (x y : ℝ → ℝ)
    (hx : ∀ t, HasDerivAt x (-x t) t) (hy : ∀ t, HasDerivAt y (-y t) t) :
    Antitone (fun t => x t ^ 2 + y t ^ 2) := by
  apply antitone_of_hasDerivAt_nonpos (fun t => lyap_deriv x y t (hx t) (hy t))
  intro t
  show -2 * (x t ^ 2 + y t ^ 2) ≤ 0
  nlinarith [sq_nonneg (x t), sq_nonneg (y t)]
```
:::

::: solution exr:lyap-basin-exact
1. $u' = -x_1' / x_1^2 = (x_1 - x_1^2 x_2) / x_1^2 = u - x_2$，并且$x_2 = \xi_2 e^{-t}$。函数$C e^t + \frac12 \xi_2 e^{-t}$满足这个线性方程，而$u(0) = 1/\xi_1$确定$C$。
2. 设$\xi_1 \xi_2 < 2$。则$C = (2 - \xi_1 \xi_2) / (2 \xi_1) \ne 0$。$u$的零点需要满足$e^{2t} = -\xi_2 / (2C) = \xi_1 \xi_2 / (\xi_1 \xi_2 - 2)$。当$0 \le \xi_1 \xi_2 < 2$时，右边不是正的；当$\xi_1 \xi_2 < 0$时，右边落在$(0, 1)$中，从而得到$t < 0$。所以当$t \ge 0$时，$u$没有零点，并且$|u| \ge |C| e^t - \frac12 |\xi_2| \to \infty$。因此$x_1 = 1/u \to 0$。当$\xi_1 = 0$时，对一切$t$都有$x_1 = 0$。
3. 现在$C$和$\xi_1$符号相反，而$\frac12 \xi_2$与$\xi_1$同号。所以$u$在$e^{2t} = -\xi_2 / (2C) = \xi_1 \xi_2 / (\xi_1 \xi_2 - 2)$处有一个零点，并且$x_1 = 1/u$在那里趋于$\pm\infty$。
4. $C = 0$，所以$x_1 = \xi_1 e^t$，$x_2 = \xi_2 e^{-t}$，且对一切$t$都有$x_1 x_2 = 2$。双曲线的每条分支是一条轨道，在每条轨道上$x_1 \to \pm\infty$。
5. 第2至第4部分给出$\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$。在$\Omega_{c^*}$上，$x_1^2 + x_2^2 \le c^*$，因此$|x_1 x_2| \le \frac12 c^* = 8/(3\sqrt3) \approx 1.54 < 2$。
:::

::: solution exr:lyap-sylvester
1. 取$P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$，则$L(P) = \begin{pmatrix} -2b & a - c \\ a - c & 2b \end{pmatrix}$。它等于$0$当且仅当$b = 0$且$a = c$。它等于$-I$仅当$-2b = -1$且$2b = -1$，这是不可能的。
2. $A^{\mathsf T} \mathbf{u} \mathbf{w}^{\mathsf T} = \lambda \mathbf{u} \mathbf{w}^{\mathsf T}$，并且$\mathbf{u} \mathbf{w}^{\mathsf T} A = \mathbf{u} (A^{\mathsf T} \mathbf{w})^{\mathsf T} = \mu \mathbf{u} \mathbf{w}^{\mathsf T}$。
3. $A^{\mathsf T}$与$A$具有相同的特征值。若$\lambda + \mu = 0$成立，则非零矩阵$\mathbf{u} \mathbf{w}^{\mathsf T}$位于$L$的核中，扩展至复矩阵。其实部和虚部均为实矩阵，且其中一个是$0$。
4. 若$A$可对角化，则$A^{\mathsf T}$也可对角化，并且以$\mathbf{u}_1, \dots, \mathbf{u}_n$为特征向量基。这$n^2$个矩阵$\mathbf{u}_i \mathbf{u}_j^{\mathsf T}$构成复$n \times n$矩阵空间的一组基；由第2部分，它们是$L$的特征向量，对应特征值$\lambda_i + \lambda_j$。当没有和为$0$时，$L$在复矩阵上可逆，从而在实矩阵上也可逆。
:::

::: solution exr:lyap-cubic-blowup
1. $(x_1^2 + x_2^2)^2 = x_1^4 + x_2^4 + 2 x_1^2 x_2^2$，并且$0 \le 2 x_1^2 x_2^2 \le x_1^4 + x_2^4$。所以$\frac12 V^2 \le x_1^4 + x_2^4 \le V^2$，而$\dot V = 2(x_1^4 + x_2^4)$介于$V^2$和$2V^2$之间。
2. 沿解有$V > 0$，且$\frac{d}{dt} \frac1V = -\dot V / V^2 \le -1$。所以$\frac{1}{V(t)} \le \frac{1}{v_0} - t$，当$t \ge 1/v_0$时它不为正。
3. $\frac{d}{dt} \frac1V \ge -2$，所以$\frac{1}{V(t)} \ge \frac{1}{v_0} - 2t$，并且在每个区间$[0, t_1]$上，若$t_1 < 1/(2v_0)$，则$V(t) \le v_0 / (1 - 2 v_0 t)$有界。由@thm:exu-blowup，解在那里存在。
4. 最大区间的右端点$T$位于$[1/(2v_0), 1/v_0]$中。由@thm:exu-blowup，当$t \to T$时解离开每个紧集；又因为$V$递增，所以$V \to \infty$。
:::

::: solution exr:lyap-krasovskii
1. $\mathbf{f}(\mathbf{x}) = \int_0^1 D\mathbf{f}(s\mathbf{x}) \mathbf{x} \, ds$，因为$\mathbf{f}(\mathbf{0}) = \mathbf{0}$。对每个矩阵$B$，有$\mathbf{x}^{\mathsf T} B \mathbf{x} = \frac12 \mathbf{x}^{\mathsf T} (B + B^{\mathsf T}) \mathbf{x}$，而假设给出$\mathbf{x}^{\mathsf T} D\mathbf{f}(s\mathbf{x}) \mathbf{x} \le -\frac12 \lVert \mathbf{x} \rVert^2$。由柯西-施瓦茨不等式，$\lVert \mathbf{x} \rVert \lVert \mathbf{f}(\mathbf{x}) \rVert \ge \frac12 \lVert \mathbf{x} \rVert^2$。
2. $\nabla V = 2 D\mathbf{f}^{\mathsf T} \mathbf{f}$，所以$\dot V = 2 \mathbf{f}^{\mathsf T} D\mathbf{f} \, \mathbf{f} = \mathbf{f}^{\mathsf T} (D\mathbf{f} + D\mathbf{f}^{\mathsf T}) \mathbf{f} \le -\lVert \mathbf{f} \rVert^2$。
3. 由第1部分，$V(\mathbf{x}) \ge \frac14 \lVert \mathbf{x} \rVert^2$，所以除$\mathbf{0}$外$V$为正，并且$\{ V \le c \}$是闭集，位于半径为$2\sqrt c$的球内。由第2部分，除$\mathbf{0}$外$\dot V < 0$。所以每个$\Omega_c$都在吸引域内，它们的并集为$\mathbb{R}^n$。
4. $D\mathbf{f} + D\mathbf{f}^{\mathsf T} + I = \begin{pmatrix} -3 - 6 x_1^2 & 2 \\ 2 & -3 - 6 x_2^2 \end{pmatrix}$的迹为负，行列式$(3 + 6x_1^2)(3 + 6x_2^2) - 4 \ge 5$，所以它是负定的。
:::

::: solution exr:lyap-lyapunov-paper
1. 李雅普诺夫研究一个机械系统的给定运动以及从它附近出发的扰动运动。变量$x_1, \dots, x_n$是扰动运动相对给定运动的偏差，所以给定运动是$\mathbf{x} = \mathbf{0}$，也就是我们的$\mathbf{p}$。若对偏差的每个界限，都能找到初始偏差的一个界限，使得偏差在所有后续时刻都保持在该界限内，则称该运动是稳定的，即@def:lyap-stable。
2. 他的函数$V$是定号的，这是@def:lyap-function的条件1。稳定性定理要求沿扰动运动方程的导数具有相反符号或为零，这是条件2。对于渐近稳定性，他要求该导数是反号的定号函数，就像严格李雅普诺夫函数那样。他允许系数依赖时间的方程，因此还要求$V$的界对所有时刻都成立。
3. 他的定理要求一个$V$，它的导数是定号的，并且在$\mathbf{0}$任意近处的点取导数符号的值。这是@thm:lyap-chetaev之后最简单的情形，其中$G$是$V$取该符号的点集。
4. 考虑常系数线性系统，其特征根的实部为负。他证明，对每个给定的二次型$W$，存在二次型$V$，其导数为$W$，并且当$W$是定号时$V$也是定号。取$W = -\mathbf{x}^{\mathsf T} Q \mathbf{x}$和$V = \mathbf{x}^{\mathsf T} P \mathbf{x}$时，这就是@thm:lyap-equation中从1到2的那一步。
:::

::: solution exr:lyap-lasalle-paper
1. 用我们的记号：$V$属于$C^1$类，解$\varphi_t(\boldsymbol{\xi})$在$t \ge 0$上有界，且$V$沿它不增加，因为在一个包含该解的区域上$\dot V \le 0$。结论是，该解趋于$\{ \dot V = 0 \}$中的最大不变集。
2. $\Omega$是闭集，位于$K$内，所以是紧集。设$\mathbf{q} = \lim \varphi_{s_k}(\boldsymbol{\xi})$是$\Omega$中的一点，并设$t \ge 0$属于$J(\mathbf{q})$。由@prop:dep-flow-continuous和@thm:exu-flow，$\varphi_t(\mathbf{q}) = \lim \varphi_{t + s_k}(\boldsymbol{\xi}) \in \Omega$。所以经过$\mathbf{q}$的解保持在$K$内，由@thm:exu-blowup知它对一切$t \ge 0$存在，并且$\Omega$是正不变的。由于在$\Omega \subseteq K$上$\dot V \le 0$，所以可应用@thm:lyap-lasalle。其集合$M$位于$\{ \mathbf{x} \in K : \dot V(\mathbf{x}) = 0 \}$的最大不变子集内，因此解趋于该集合。
3. 取有界区域$\{ V < \ell \}$，在其上$\dot V \le 0$，围绕$V$取最小值的平衡点。从该区域出发的解保持在区域内，所以有界；若$\{ \dot V = 0 \}$中的最大不变集就是该平衡点，则解趋于它。所以该区域位于吸引域内。这是@prop:lyap-sublevel，但不需要$\dot V$严格为负。
4. $\dot E = x_2 (-x_1 + x_1^3 - x_2) + (x_1 - x_1^3) x_2 = -x_2^2 \le 0$。对$c < \frac14$，令$\Omega = \{ |x_1| < 1, E \le c \}$。在$|x_1| = 1$处有$E \ge \frac14$，所以$\Omega$是闭且（有）界的；$\Omega$中的解不能到达直线$|x_1| = 1$。在$\Omega$内位于$\{ x_2 = 0 \}$的一条轨道上，有$x_2' = -x_1 + x_1^3 = 0$，所以$x_1 = 0$。因此$M = \{ \mathbf{0} \}$，并且所有从$\Omega$出发的解都趋于$\mathbf{0}$。每个满足$|x_1| < 1$和$E < \frac14$的点都在这样的集合中。
:::
