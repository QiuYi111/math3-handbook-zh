---
title: 答案与解法
---

## 自我检测

::: answer chk:hgr-linear-maps
1. $\operatorname{diag}(2, 1)$有特征值$1$，不是双曲的。$\operatorname{diag}(3, \frac13)$是双曲的，其中$E^u$是$x$轴，$E^s$是$y$轴。行向量为$(1, 1)$和$(1, 0)$的矩阵有特征值$\phi = \frac{1 + \sqrt 5}{2}$和$-1/\phi$，因为$\mu^2 - \mu - 1 = 0$。它是双曲的，$E^u$由$(\phi, 1)$张成，$E^s$由$(-1/\phi, 1)$张成。
2. $\gamma = \log 4 / \log \frac12 = -2$。过$(1, 1)$的曲线是$y = 1/x^2$，其中$x > 0$。
3. 它的矩阵满足$\mu^2 = -\frac14$，所以特征值是$\pm \frac i2$，模为$\frac12$。因为$A^2 = -\frac14 I$，每两步把一点$z$映到$-z/4$。也就是说，轨道每隔一步绕原点转一次；平均来看，每步缩小到原来的$\frac12$倍。
:::

::: answer chk:hgr-hyperbolic
1. 在$0$处的导数为$\operatorname{diag}(\frac12, 3)$，因此$0$是一个鞍点。
2. 当$a = 0$时，映射是$(1 + y, \, 0.3 x)$，只有一个不动点$(\frac{10}{7}, \frac37)$。导数的行是$(0, 1)$和$(0.3, 0)$，特征值为$\pm \sqrt{0.3} = \pm 0.5477$，所以这个不动点是吸引子。
3. 是的：$e^{-1}$和$e^{-2}$都小于$1$，这正是@prop:hgr-time-one对稳定结点所作的预测。
:::

::: answer chk:hgr-theorem
1. $T(u)$的稳定部分是$u_s$和$\Phi(u)_s$在$f^{-1}(x)$处的值。所以$f^{-1}$必须定义在整个$\mathbb{R}^n$上，并且连续，才能使$T(u)$连续。
2. 这里 $F = (y^2, 0)$，所以 $u_u = 0$。$f^{-k}(x, y)$的第二个坐标是 $y/2^k$，所以 $u_s = -\sum_{k \ge 1} 2^{-(k-1)} y^2 4^{-k} = -\frac{y^2}{4} \cdot \frac87 = -\frac{2y^2}{7}$。因此 $h(x, y) = (x - \frac27 y^2, \, y)$，且 $h(f(x, y)) = (\frac x2 + y^2 - \frac87 y^2, \, 2y) = (\frac12 (x - \frac27 y^2), \, 2y)$。
3. 只有$h = I$：由@lem:hgr-unique与$F = G = 0$得到的解$u = 0$是唯一的有界解。
:::

::: answer chk:hgr-flows
1. $h_s(\mathbf{0}) = e^{-sB} h(\varphi_s(\mathbf{0})) = e^{-sB} h(\mathbf{0}) = \mathbf{0}$，因为$\mathbf{0}$是一个平衡点。
2. 在一条解上，$z = y + c x^2$有$z' = 2y + x^2 - 2c x^2$，而$z' = 2z$需要$1 - 2c = 2c$，所以$c = \frac14$和$h(x, y) = (x, y + x^2/4)$。
3. 是的。要证明$h_s - I$有界，用到了@eq:hgr-voc，它给出了$\varphi_s - e^{sB}$的界；还用到了对每个$s$，$\varphi_s$都是同胚。
:::

::: answer chk:hgr-not-smooth
1. $h(x) = x^3$，因为 $(2x)^3 = 8x^3$。
2. $\frac19 = (\frac13)^2$是阶数为$2$的共振。产物$2^{-m_1} 3^{-m_2}$与$m_1 + m_2 \ge 2$永远不等于$\frac12$或$\frac13$，所以$\frac12$和$\frac13$不是共振。
3. $h(f(x, y)) = (2x, \, 3y + x^2 + 4c x^2)$ 和 $A h(x, y) = (2x, \, 3y + 3c x^2)$，所以 $c = -1$。
:::

::: answer chk:hgr-periodic-orbits
1. $Df^2(p_0) = Df(p_1) Df(p_0) = \operatorname{diag}(\frac23, \frac34)$这个周期是双曲的，具有吸引性，尽管每个因子都是鞍点。
2. 乘子为$1$、$e^{-0.4\pi} = 0.2846$和$e^{-0.2\pi} = 0.5335$。该周期是双曲且吸引的。
3. 流动使$\Gamma$的点沿$\Gamma$移动，而$\varphi_T$把它们全部固定，因此切向量$\mathbf{f}(\mathbf{p})$是$1$的特征向量。映射通过跳跃的方式移动周期点，动力学没有固定的方向。
:::

::: answer chk:hgr-koenigs
1. 随着$w = 1/x$，该映射变为$w \mapsto (w + 1)/\lambda$，且$w + \frac{1}{1 - \lambda}$乘以$1/\lambda$。因此$\varphi(x) = \dfrac{(1 - \lambda) x}{1 - \lambda + x}$具有$\varphi(0) = 0$、$\varphi'(0) = 1$和$1/\varphi(f(x)) = 1/(\lambda \varphi(x))$。
2. 设$\varphi = x + 4x^2 + \frac{32}{3} x^3 + c x^4 + \cdots$。由$f^2$、$f^3$和$f^4$可得，$\varphi(f(x))$中$x^4$的系数是$4 \cdot 1 + \frac{32}{3} \cdot \frac34 + \frac{c}{16} = 12 + \frac{c}{16}$。令其等于$\frac c2$，得$c = \frac{192}{7}$。
3. 该公式需除以 $\lambda^n$。对于 $\lambda = 0$，不存在与 $x \mapsto \lambda x = 0$ 的共轭，因为 $h \circ f = 0$ 会使 $h$ 成为常数。
:::

## 练习题

::: solution exr:hgr-which-hyperbolic
第一个矩阵是双曲的，以$E^u$为$x$轴，以$E^s$为$y$轴。绕直角旋转的特征值是$\pm i$，剪切的重特征值是$1$；两者都不是双曲的。第四个矩阵有$\mu^2 - 3\mu + 1 = 0$，因此$\mu = \frac{3 \pm \sqrt 5}{2}$，即$2.618$和$0.382$。它是双曲的，其中$E^u$由$(\phi, 1)$张成，$E^s$由$(1, -\phi)$张成，其中$\phi = \frac{1 + \sqrt 5}{2}$。最后一个矩阵是旋转，其特征值为$0.6 \pm 0.8 i$，模为$1$，不是双曲的。
:::

::: solution exr:hgr-three-by-three
特征值$3$的广义特征空间由$e_1$和$e_2$张成，$\frac12$有特征向量$e_3$。因此$E^u = \operatorname{span}(e_1, e_2)$和$E^s = \operatorname{span}(e_3)$。对所有整数$k$，轨道都是$A^k x = (3^k + k 3^{k-1}, \, 3^k, \, 2^{-k})$。当$k \to \infty$时，前两个坐标的增长类似于$k 3^{k-1}$和$3^k$，第三个坐标趋于$0$。当$k \to -\infty$时，前两个坐标趋于$0$，第三个坐标的增长类似于$2^{|k|}$。该点不在任何子空间中，且轨道在两个方向上都无界，正如@prop:hgr-splitting第3部分所述。
:::

::: solution exr:hgr-time-one-eigenvalues
若$B$的特征值为$\mu_1, \mu_2$，则$e^B$有$e^{\mu_1}, e^{\mu_2}$，由若尔当标准形或由@prop:hgr-time-one可知。由于$|e^\mu| = e^{\operatorname{Re} \mu}$，模为$1$当且仅当$\operatorname{Re} \mu = 0$。矩阵$B$的行向量为$(1, -1)$和$(1, 1)$，其特征值为$1 \pm i$，而$e^B = e \begin{pmatrix} \cos 1 & -\sin 1 \\ \sin 1 & \cos 1 \end{pmatrix}$具有复特征值$e^{1 \pm i}$，其模为$e$。
:::

::: solution exr:hgr-henon-fixed
对于$a = 0.3$和$b = 0.3$，不动点满足$0.3 x^2 + 0.7 x - 1 = 0$，所以$x = (-0.7 \pm 1.3)/0.6$，即$x = 1$和$x = -\frac{10}{3}$。不动点是$(1, 0.3)$和$(-\frac{10}{3}, -1)$。导数的迹为$-0.6 x$，行列式为$-0.3$。在$(1, 0.3)$处，特征值满足$\mu^2 + 0.6 \mu - 0.3 = 0$，所以$\mu = -0.3 \pm \sqrt{0.39}$，即$0.3245$和$-0.9245$：吸引点。在$(-\frac{10}{3}, -1)$处，特征值满足$\mu^2 - 2\mu - 0.3 = 0$，所以$\mu = 1 \pm \sqrt{1.3}$，即$2.1402$和$-0.1402$：鞍点。一般地，当$a = 0$时，$a x^2 + 0.7 x - 1 = 0$有实根；当$a \ne 0$且$0.49 + 4a \ge 0$时也有实根。因此，$H$有不动点当且仅当$a \ge -0.1225$。
:::

::: solution exr:hgr-classify
首先假设$\lambda, \mu > 0$，且两者都小于$1$。选取$\alpha > 0$使$\lambda^\alpha = \mu$，即$\alpha = \log \mu / \log \lambda$，并令$h(x) = \operatorname{sign}(x) |x|^\alpha$。它是$\mathbb{R}$的同胚，且$h(\lambda x) = \lambda^\alpha h(x) = \mu h(x)$。当两者都大于$1$时，同样的公式成立；当两者都是负数时也成立，因为此时$h(\lambda x) = \operatorname{sign}(\lambda) |\lambda|^\alpha h(x)$满足$|\lambda|^\alpha = |\mu|$。

反过来，设$h$将$x \mapsto \lambda x$共轭到$x \mapsto \mu x$。$\mathbb{R}$上的一个同胚是严格单调的。若$h$是递增的，则$x \mapsto \mu x = h(\lambda h^{-1}(x))$递增当且仅当$\lambda > 0$，而当$h$是递减时，同样成立，因为两次反向操作会相互抵消。因此$\lambda$与$\mu$具有相同的符号。共轭将趋近于不动点$0$的轨道映射到趋近于$h(0) = 0$的轨道，因为$0$是两个映射的唯一不动点。所以$|\lambda| < 1$当且仅当$|\mu| < 1$。
:::

::: solution exr:hgr-adapted-two
1. 特征多项式是 $\mu^2 - \mu + \frac12$，根为 $\frac{1 \pm i}{2}$，模为 $\frac{1}{\sqrt 2}$，因此 $A$是收缩的。但 $A e_2 = (1, 1)$的长度为 $\sqrt 2$，所以欧几里得算子范数至少为 $\sqrt 2$。
2. $A(x, y) = (y, \, y - x/2)$，所以 $\lVert A(x, y) \rVert^2 = y^2 + (2y - x - y)^2 = y^2 + (y - x)^2 = x^2 - 2xy + 2y^2$，是 $x^2 + (2y - x)^2 = 2x^2 - 4xy + 4y^2$的一半。
3. 向量$w = (1, \lambda)$与$\lambda = \frac{1 + i}{2}$是特征向量。它的实部和虚部$u = (1, \frac12)$与$v = (0, \frac12)$构成一个基，在这个基下，$A$的作用相当于$\frac12 \begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$，即先旋转后缩放$\frac{1}{\sqrt 2}$。$(x, y)$在这个基下的坐标是$(x, \, 2y - x)$，其范数是这些坐标的欧几里得范数。
:::

::: solution exr:hgr-planar-conjugacy
由@exr:hgr-classify，$h_1(x) = \operatorname{sign}(x) |x|^\alpha$与$2^{-\alpha} = \frac13$，故得$\alpha = \log 3 / \log 2 = 1.585$，$x/2$共轭于$x/3$。且$h_2(y) = \operatorname{sign}(y) |y|^\beta$与$2^\beta = 5$，故得$\beta = \log 5 / \log 2 = 2.322$，$2y$共轭于$5y$。然后$h(x, y) = (h_1(x), h_2(y))$将$\operatorname{diag}(\frac12, 2)$共轭于$\operatorname{diag}(\frac13, 5)$。两个指数均超过$1$，所以$h$在$0$处可微，其导数为$Dh(0) = 0$，而具有指数$1/\alpha$和$1/\beta$的$h^{-1}$则不可微。
:::

::: solution exr:hgr-power-conjugacy
$h(x) = \operatorname{sign}(x) |x|^\alpha$满足$\alpha = \log 3 / \log 2$。由于$\alpha > 1$，$h(x)/x \to 0$，所以$h'(0) = 0$。逆映射$\operatorname{sign}(y) |y|^{1/\alpha}$满足$|y|^{1/\alpha} / |y| \to \infty$，且在$0$处不可微。若$k$在$0$处可微，对$k(x/2) = k(x)/3$在$0$处求导得$k'(0)/2 = k'(0)/3$，所以$k'(0) = 0$。
:::

::: solution exr:hgr-koenigs-second
由$f = \lambda x + x^2$、$\varphi(f(x)) = \lambda x + (1 + a \lambda^2) x^2 + (2a\lambda + b \lambda^3) x^3 + O(x^4)$及此必须等于$\lambda x + \lambda a x^2 + \lambda b x^3 + O(x^4)$。所以$a(\lambda - \lambda^2) = 1$与$b(\lambda - \lambda^3) = 2a\lambda$，即
$$ a = \frac{1}{\lambda (1 - \lambda)}, \qquad b = \frac{2}{\lambda (1 - \lambda)(1 - \lambda^2)} . $$
对于$\lambda = \frac12$而言，这些是$4$和$2 / \frac{3}{16} = \frac{32}{3}$。
:::

::: solution exr:hgr-cycle-multipliers
1. $r$的方程不涉及$\theta$，而$r = 1$是它的平衡点，因此单位圆是周期为$2\pi$的周期轨道。每个解在时间$2\pi$后都回到截面，所以庞加莱映射是$r' = r - r^3$的时间$2\pi$映射$R$。$r - r^3$在$1$处的导数是$-2$，由一维情形下的@prop:hgr-time-one得$R'(1) = e^{-4\pi}$。乘子是$1$和$e^{-4\pi} = 3.5 \times 10^{-6}$。
2. 在直角坐标系中，该场为$(x(1 - r^2) - y, \, y(1 - r^2) + x)$，散度为$2(1 - r^2) - 2r^2 = 2 - 4r^2$。在圆周上，它为$-2$，且$\exp \int_0^{2\pi} (-2) \, dt = e^{-4\pi}$。
3. 新的乘子是 $e^{2\pi c}$。当 $c \ne 0$时，周期是双曲的，当 $c > 0$时，是鞍点。
:::

::: solution exr:hgr-saddle-unstable
由@thm:hgr-hartman-grobman可知，存在同胚$h \colon U \to V$，使得$h(p) = 0$和$h \circ f = A \circ h$在$U \cap f^{-1}(U)$上成立。取关于$p$的闭球$N \subseteq U$，以及在适配范数下关于$0$的球$D$，满足$D \subseteq h(N)$。对$p$的每个邻域$W$，集合$h(W \cap N)$中都有一点$z = (z_s, z_u)$满足$z_u \ne 0$。若对$x = h^{-1}(z)$有$f^k(x)$对所有$k$都留在$N$内，那么对所有$k$有$h(f^k(x)) = A^k z$，且$\lVert (A^k z)_u \rVert \ge \lambda^{-k} \lVert z_u \rVert \to \infty$。但$h(N)$有界，矛盾。
:::

::: solution exr:hgr-adapted-necessary
1. 若$A v = \mu v$且$v \ne 0$，对复数情形，对$A^k v = \mu^k v$的实部和虚部取范数：它们都不超过$\lambda^k$乘以一个常数，因此对所有$k$有$|\mu|^k \le C \lambda^k$，且$|\mu| \le \lambda$。
2. 对于$A = \begin{pmatrix} \rho & 1 \\ 0 & \rho \end{pmatrix}$和$0 < \rho < 1$，有$A^k = \rho^k I + k \rho^{k-1} N$。若存在满足$\lVert A x \rVert \le \rho \lVert x \rVert$的范数，就会得到$\lVert A^k \rVert \le \rho^k$；而由范数等价性，对某个常数$c > 0$有$\lVert A^k e_2 \rVert \ge c k \rho^{k-1}$。因此$\lambda = \rho$不可能成立。
3. 若$A = P D P^{-1}$，其中$D$在$\mathbb{C}$上为对角矩阵，则$\lVert x \rVert = \max_i |(P^{-1} x)_i|$限制在实向量上得到$\lVert A x \rVert \le \rho \lVert x \rVert$，其中$\rho$是谱半径。分别在$E^s$和$E^u$上进行这一构造，得到$\lambda = \max(\rho_s, \rho_u)$。
:::

::: solution exr:hgr-continuous-dependence
当$F = 0$时，映射$f$就是$A$本身，而@eq:hgr-operator的算子是$T_G(u)_s = A u_s \circ A^{-1} + G(I + u)_s \circ A^{-1}$和$T_G(u)_u = A^{-1}(u_u \circ A - G(I + u)_u)$。它是一个收缩映射，收缩常数为$\kappa = \lambda + \delta$，因为$\lambda(1 + \delta) \le \lambda + \delta$。对固定的$u$，有$\lVert T_G(u) - T_{G'}(u) \rVert_\infty \le \lVert G - G' \rVert_\infty$。于是
$$ \lVert u_G - u_{G'} \rVert_\infty = \lVert T_G(u_G) - T_{G'}(u_{G'}) \rVert_\infty \le \kappa \lVert u_G - u_{G'} \rVert_\infty + \lVert G - G' \rVert_\infty , $$
由此得到含有$C = 1/(1 - \lambda - \delta)$的界。
:::

::: solution exr:hgr-resonant-family
1. @prop:hgr-no-c2的证明在把$2$和$4$替换为$\lambda$和$\lambda^2$后依然成立。一阶情形得到$L = \operatorname{diag}(a, d)$，因为$\lambda \ne \lambda^2$。在二阶情形中，第二分量里$x^2$的系数左边是$d + \lambda^2 \alpha$，右边是$\lambda^2 \alpha$，所以$d = 0$。
2. 该条件$g(\lambda x) = \lambda^2 g(x) - x^2$对$g(x) = c x^2 \log|x|$成立。由于$g(\lambda x) = \lambda^2 g(x) + c \lambda^2 \log \lambda \, x^2$，我们需要$c = -1/(\lambda^2 \log \lambda)$。与@prop:hgr-no-c2相同，$g$是$C^1$。
3. 当$h(x, y) = (x, y + c x^2)$时，条件是$1 + c \lambda^2 = \mu c$，其解为$c = 1/(\mu - \lambda^2)$。
:::

::: solution exr:hgr-koenigs-repelling
由于$f'(0) \ne 0$，逆函数定理在$0$附近给出一个$C^2$逆$g$，满足$g(0) = 0$和$g'(0) = 1/\lambda$，且$0 < |1/\lambda| < 1$。将@thm:hgr-koenigs应用于$g$，可知$\varphi(x) = \lim (1/\lambda)^{-n} g^n(x) = \lim \lambda^n g^n(x)$是一个$C^1$微分同胚，满足$\varphi \circ g = \varphi / \lambda$。把$x$替换为$f(x)$，得到$\varphi(x) = \varphi(f(x))/\lambda$。对$f(x) = 2x + x^2 = (1 + x)^2 - 1$，函数$\varphi(x) = \log(1 + x)$满足$\varphi(f(x)) = 2 \log(1 + x)$，且到二阶为$\varphi(x) = x - \frac12 x^2$。由唯一性，它就是Koenigs函数。
:::

::: solution exr:hgr-compute-grid
1. 使用包`linearize`、`Saddle{Ls: 0.5, Lu: 3, F: ...}`和`Residual`在网格上得到最大误差：$n = 5$时为$5 \times 10^{-5}$，$n = 10$时为$9 \times 10^{-8}$，$n = 15$时约为$10^{-15}$；增加项数也不改变结果。
2. 级数的项是$F(f^k(z)) / \lambda_u^{k+1}$和$\lambda_s^{k-1} F(f^{-k}(z))$，且$F$在半径为$2$的圆盘外为零。对$0$的稳定曲线和不稳定曲线之外的点，正向和反向轨道最终永远离开该圆盘，两个和都有限。除$0$以外的网格点都属于这种情况，$15$项就覆盖了全部这些点，误差也表明了这一点。在两条曲线附近，轨道停留更久，但因子$|F(w)| \le 0.2 \lVert w \rVert^2$仍使各项小于两个收敛速率。
3. 差商给出$0.2$的利普希茨常数为$0.58$，$2$的为$5.8$。前者已大于$\frac12$，但方法仍然有效，因为@lem:hgr-unique的假设是充分的，但并非必要。取$2$时方法失效：`Inverse`在$441$个网格点中约有$190$个不收敛，而$h(f(z)) = A h(z)$的最大误差约为$3$。
:::

::: solution exr:hgr-lean
一个$2 \times 2$阶矩阵由`!![a, b; c, d]`给出，其行列式为$ad - bc$（`Matrix.det_fin_two_of`），迹为$a + d$（`Matrix.trace_fin_two_of`）。对于$A$，这些值分别为$2 \cdot \frac12 - 0 = 1$和$2 + \frac12 = \frac52$，而`norm_num`同时实现了两个目标。特征多项式为$\mu^2 - \frac52 \mu + 1 = (\mu - 2)(\mu - \frac12)$。该定义是`noncomputable`，因为实数的除法是如此。该文件已与Mathlib核对。

```lean
import Mathlib

/-- The diagonal matrix with the entries 2 and 1/2. -/
noncomputable def hgrA : Matrix (Fin 2) (Fin 2) ℝ := !![2, 0; 0, 1 / 2]

theorem hgrA_det : hgrA.det = 1 := by
  rw [hgrA, Matrix.det_fin_two_of]
  norm_num

theorem hgrA_trace : hgrA.trace = 5 / 2 := by
  rw [hgrA, Matrix.trace_fin_two_of]
  norm_num

/-- The characteristic polynomial μ² - (5/2) μ + 1 vanishes at 2 and at 1/2. -/
theorem hgrA_roots :
    (2 : ℝ) ^ 2 - 5 / 2 * 2 + 1 = 0 ∧ (1 / 2 : ℝ) ^ 2 - 5 / 2 * (1 / 2) + 1 = 0 := by
  norm_num
```
:::

::: solution exr:hgr-hartman
1. Hartman引理考虑形式为$x \mapsto Ax + F(x)$的映射，其中$A$是双曲的，$F$在$\mathbb{R}^n$上很小且利普希茨常数很小，这正是@prop:hgr-cutoff所产生的情形。该引理断言存在形式为$I + u$的同胚，其$u$有界，将映射共轭到$A$，正如@lem:hgr-unique那样。
2. 两种论证都把$u$分解为稳定部分和不稳定部分，并分别沿正向或反向轨道求解。在@lem:hgr-unique中，小的利普希茨常数使算子成为压缩映射，并使$f$可逆。读者应检查它在Hartman估计中的何处用到。
3. 本章从映射过渡到流，靠的是唯一性，如@thm:hgr-flows所示；可与Hartman得到与整个流可交换的共轭的方法相比较。
:::

::: solution exr:hgr-grobman
1. Grobman考虑自治系统$\mathbf{x}' = B\mathbf{x} + \mathbf{g}(\mathbf{x})$，其线性部分没有实部为零的特征值。他断言，在平衡点附近存在同胚，把它的解映到线性系统的解。
2. 这些假设说明$\mathbf{0}$是双曲平衡点，所以@thm:hgr-flows给出该同胚。
3. 方程$x' = x - x^3$有双曲平衡点$0$，线性部分为$x' = x$。它还有两个平衡点$\pm 1$，而$x' = x$只有一个。整个$\mathbb{R}$上的流的共轭把平衡点映到平衡点。因此两个流在$\mathbb{R}$上不共轭。
:::
