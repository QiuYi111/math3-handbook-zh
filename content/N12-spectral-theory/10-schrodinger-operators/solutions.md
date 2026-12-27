---
title: 答案与解法
---

## 自测

::: answer chk:schr-opening
1. $\frac1{n^2}$减小到$0$，所以$\frac14 - \frac1{n^2}$增大到$\frac14$。
2. 因为$E_n - E_1 = \frac14 \big( 1 - \frac1{n^2} \big)$，所以系数是$1 - \frac1{n^2}$，其中$n \ge 2$。
:::

::: answer chk:schr-ladder
1. 由@eq:schr-ladder，$a + a^* = \sqrt 2 \, x$，所以$x \varphi_n = (a \varphi_n + a^* \varphi_n)/\sqrt 2$，其中$a \varphi_n = \sqrt n \, \varphi_{n-1}$，$a^* \varphi_n = \sqrt{n+1} \, \varphi_{n+1}$。
2. $a^* f = 0$在分布意义下意味着$f' = x f$，所以$(e^{-x^2/2} f)' = 0$且$f = c \, e^{x^2/2}$，而后者仅在$c = 0$时属于$L^2$。
:::

::: answer chk:schr-mehler
1. 该公式关于$x$和$y$对称。在$x = 0$处，积分为$(2\pi \sinh 2t)^{-1/2} \pi^{-1/4} \int e^{-A y^2} \, dy$，其中$A = \frac{\cosh 2t}{2 \sinh 2t} + \frac12 = \frac{e^{2t}}{2 \sinh 2t}$，且$\sqrt{\pi/A} = \sqrt{2\pi \sinh 2t} \, e^{-t}$。因此它等于$e^{-t} \pi^{-1/4} = e^{-t} \varphi_0(0)$。
2. 由$(\cosh 2t - 1)/\sinh 2t = \tanh t$，$K_t(x, x) = (2\pi \sinh 2t)^{-1/2} e^{-x^2 \tanh t}$，以及$\tanh t > 0$。
:::

::: answer chk:schr-ccr
1. $e^{isP}$是平移$(e^{isP} f)(x) = f(x + s)$，$e^{itQ}$是乘以$e^{itx}$。在$x = 0$处，左边为$(e^{itQ} \varphi_0)(s) = e^{its} \varphi_0(s)$，右边为$e^{ist} (e^{isP} \varphi_0)(0) = e^{ist} \varphi_0(s)$。
2. $\binom{N}{0} = 1$：每个本征值都是单重的，如@cor:schr-oscillator-spectrum所述。
:::

::: answer chk:schr-radial
1. $\Delta (x_1 + i x_2)^\ell = \ell(\ell - 1)(x_1 + i x_2)^{\ell - 2} (1 + i^2) = 0$.
2. $u'' = (-1 + r/4) e^{-r/2}$，所以$\tau_0 u = -u'' - u/r = -\frac r4 e^{-r/2} = -\frac14 u$。取$Y = 1 \in \mathcal{H}_0$，@eq:schr-radial给出$(-\Delta - 1/|x|) e^{-|x|/2} = -\frac14 e^{-|x|/2}$。
:::

::: answer chk:schr-hydrogen
1. 本征值$-\frac1{16}$对应$n = 2$，而含有$\ell$的分量需要$n \ge \ell + 1 = 3$。在第4步中，满足$\ell \ge n$的系数都为零。
2. $-\frac94$，基态为$e^{-3|x|/2} = \psi_0(3x)$。按$3$伸缩后，平均半径$3$除以$3$，所以它等于$1$。
:::

::: answer chk:schr-virial
1. $\psi = r^{-1} u_{21} Y$，其中$Y$与$x_3/r$成正比，所以$\langle 1/r \rangle = \int_0^\infty r^3 e^{-r/2} \, dr / 768 = 96/768 = \frac18$。这里$x \cdot \nabla V = 1/r$，所以@eq:schr-virial的右边是$\frac18$，左边是$2T = -2E = \frac18$。
2. $|x|^2$是$2$次齐次的，所以$\beta = -2$不在$(0, \frac32)$中，$|x|^2$也不在$L^2 + L^\infty$中。事实上，它的所有本征值都是正的。
:::

::: answer chk:schr-stability
1. 写$-\Delta = \frac12 (-\Delta) + \frac12 (-\Delta)$。由@eq:schr-stability取$Z = 2$得$\frac12 (-\Delta) - \frac{1}{|x|} = \frac12 \big( -\Delta - \frac{2}{|x|} \big) \ge -\frac12$，经平移后，$\frac12 (-\Delta) - \frac{1}{|x - y|}$也满足同样的结论。因此该算子至少为$-1$。
2. $\int_{|x| > 1} |x|^{-5\beta/2} \, dx = 4\pi \int_1^\infty r^{2 - 5\beta/2} \, dr$有限当且仅当$\beta > \frac65$。
:::

::: answer chk:schr-computing
1. 函数$u_{n\ell}$主要分布在$n^2$量级的半径上（@exr:schr-mean-values中的平均半径为$n(2n + 1)$），在更远处按$e^{-r/(2n)}$衰减。在“壁”处要达到固定的相对误差，$R$需为$n^2$量级。
2. $\varphi_0(1) = \pi^{-1/4} e^{-1/2} \approx 0.4556$，$\varphi_1(1) = \sqrt 2 \, \varphi_0(1) \approx 0.6443$，$\varphi_2(1) = (\sqrt 2 \, \varphi_1(1) - \varphi_0(1))/\sqrt 2 = \varphi_0(1)/\sqrt 2 \approx 0.3221$，即$\frac{2 - 1}{\sqrt 2 \, \pi^{1/4}} e^{-1/2}$。
:::

::: answer chk:schr-link-n9
1. $x_1 x_2 = r^2 Y$，且$\Delta(r^2 Y) = (2 + 4) Y + \Delta_S Y = 0$，所以$-\Delta_S Y = 6 Y$。
2. $u_{32} = r^3 e^{-r/6}$乘以$r^2$，再乘以$x_3/r$处的勒让德多项式，得$(3x_3^2 - |x|^2)/2$。因此本征向量为$(3x_3^2 - |x|^2) e^{-|x|/6}$，差一个常数倍。
:::

::: solution exr:schr-commutator
由$iP = \frac{d}{dx}$，得$(Q \pm iP)/\sqrt 2 = (x \pm \frac{d}{dx})/\sqrt 2$。于是
$$ [a, a^*] = \tfrac12 [Q + iP, Q - iP] = \tfrac12 \big( -i[Q, P] + i[P, Q] \big) = \tfrac12 (1 + 1) = 1 , $$
且$2 a^* a = (Q - iP)(Q + iP) = Q^2 + P^2 + i[Q, P] = Q^2 + P^2 - 1$。
:::

::: solution exr:schr-phi-two
取$e = e^{-x^2/2}$，则$(x - \frac{d}{dx})((2x^2 - 1) e) = (4x^3 - 6x) e$，所以$\varphi_3 = \frac{(4x^3 - 6x) e}{\sqrt 3 \cdot \sqrt 2 \cdot \sqrt 2 \, \pi^{1/4}} = \frac{2x^3 - 3x}{\sqrt 3 \, \pi^{1/4}} e$。@eq:schr-hermite给出$(48\sqrt\pi)^{-1/2} (8x^3 - 12x) e$，结果相同。再看$(x + \frac{d}{dx})((2x^2 - 1) e) = 4x e$，得$a \varphi_2 = \frac{2x}{\pi^{1/4}} e = \sqrt 2 \, \varphi_1$。对$f = (2x^2 - 1) e$，有$f'' = (2x^4 - 11x^2 + 5) e$和$-f'' + x^2 f = (10x^2 - 5) e = 5f$。利用$\int x^2 e^{-x^2} = \frac{\sqrt\pi}{2}$和$\int x^4 e^{-x^2} = \frac{3\sqrt\pi}{4}$，得$\lVert \varphi_2 \rVert^2 = \frac{1}{2\sqrt\pi} (3\sqrt\pi - 2\sqrt\pi + \sqrt\pi) = 1$和$\langle \varphi_0, \varphi_2 \rangle \propto \int (2x^2 - 1) e^{-x^2} \, dx = 0$。
:::

::: solution exr:schr-planar-degeneracy
由@eq:schr-oscillator-multiplicity结合$n = 2$可知，特征值的重数为$\binom{N + 1}{1} = N + 1$：$k_1 = 0, \ldots, N$和$k_2 = N - k_1$。对于$N = 2$，特征向量为$\varphi_2(x_1) \varphi_0(x_2) = \frac{2x_1^2 - 1}{\sqrt{2\pi}} e^{-|x|^2/2}$、$\varphi_1(x_1) \varphi_1(x_2) = \frac{2 x_1 x_2}{\sqrt\pi} e^{-|x|^2/2}$和$\varphi_0(x_1) \varphi_2(x_2) = \frac{2x_2^2 - 1}{\sqrt{2\pi}} e^{-|x|^2/2}$。
:::

::: solution exr:schr-helium-ion
由@eq:schr-product及$\ell = 0$与$g = e^{-r}$，结合$\Delta e^{-r} = (1 - 2/r) e^{-r}$，故得$-\Delta f - 2f/r = -f$。对于上界，令$f \in C_c^\infty(\mathbb{R}^3)$和$f = e^{-r} g$。则有$|\nabla f|^2 = e^{-2r} (|\nabla g|^2 - \frac{x}{r} \cdot \nabla |g|^2 + |g|^2)$。结合$F = e^{-2r} x/r$、$\operatorname{div} F = e^{-2r} (2/r - 2)$以及@prop:schr-ground-state的截断，
$$ \lVert \nabla f \rVert^2 = \int e^{-2r} |\nabla g|^2 \, dx + \int \Big( \frac2r - 2 \Big) |f|^2 \, dx + \lVert f \rVert^2 , $$
所以$\langle f, (-\Delta - 2/|x|) f \rangle = \int e^{-2r} |\nabla g|^2 \, dx - \lVert f \rVert^2 \ge -\lVert f \rVert^2$。由截断论证可知$e^{-r}$是特征向量，因此$-1$是下界。这就是$-Z^2/4$在$Z = 2$时的情形，基态为$e^{-Zr/2}$，正如尺度关系所示。
:::

::: solution exr:schr-mehler-trace
$e^{-t \bar H}$在基$\varphi_n$下对角，其特征值为正数$e^{-(2n+1)t} \to 0$，因此它是紧的、正的了，且其奇异值就是这些特征值。它们的和为$e^{-t} \sum_n e^{-2nt} = \frac{e^{-t}}{1 - e^{-2t}} = \frac{1}{2 \sinh t}$，因此$e^{-t \bar H}$是迹类算子，且迹为此和。另一方面，由@chk:schr-mehler得$K_t(x, x) = (2\pi \sinh 2t)^{-1/2} e^{-x^2 \tanh t}$，所以
$$ \int K_t(x, x) \, dx = \frac{1}{\sqrt{2\pi \sinh 2t}} \sqrt{\frac{\pi}{\tanh t}} = \frac{1}{\sqrt{4 \sinh t \cosh t \cdot \sinh t/\cosh t}} = \frac{1}{2 \sinh t} . $$
:::

::: solution exr:schr-oscillator-n
*基底。* 由菲布尼定理，$\varphi_k$是正交归一的。为证完备性，对$n$归纳。设$f \in L^2(\mathbb{R}^n)$与所有$\varphi_k$正交，且对$j \ge 0$，令$F_j(x') = \int f(x', x_n) \varphi_j(x_n) \, dx_n$（$x' \in \mathbb{R}^{n-1}$）。由菲布尼定理及$x_n$中的帕塞瓦尔恒等式，对几乎处处的$x'$，有$\sum_j \lVert F_j \rVert^2 = \lVert f \rVert^2$。每个$F_j$在$\mathbb{R}^{n-1}$上均与所有$\varphi_{k'}$正交，因此由归纳假设得$F_j = 0$，进而$f = 0$。

*闭包。* 设 $\Lambda u = \sum_k (2|k| + n) \langle \varphi_k, u \rangle \varphi_k$ 在 $\{ u : \sum_k (2|k| + n)^2 |\langle \varphi_k, u \rangle|^2 < \infty \}$ 上，是一个自伴算子。对于 $f \in \mathcal{S}(\mathbb{R}^n)$，$\langle \varphi_k, H f \rangle = \langle H \varphi_k, f \rangle = (2|k| + n) \langle \varphi_k, f \rangle$，有 $H \subset \Lambda$ 和 $\bar H \subset \Lambda$。$\varphi_k$ 的有限和属于 $\mathcal{S}(\mathbb{R}^n)$，而 $u \in D(\Lambda)$ 的部分和在 $\Lambda$ 的图范数下收敛到 $u$。因此 $\Lambda \subset \bar H$，且 $\bar H = \Lambda$。其谱是闭集 $\{ 2N + n \}$。

*计数。* $k$（满足$|k| = N$）是将$N$个球放入$n$个盒子的方法：这等于$\binom{N + n - 1}{n - 1}$，即在$N + n - 1$个位置中选出$n - 1$块隔墙的位置。
:::

::: solution exr:schr-heisenberg
$x = (a + a^*)/\sqrt 2$和$\frac{d}{dx} = (a - a^*)/\sqrt 2$。所以$x \varphi_n = (\sqrt n \, \varphi_{n-1} + \sqrt{n+1} \, \varphi_{n+1})/\sqrt 2$和$\varphi_n' = (\sqrt n \, \varphi_{n-1} - \sqrt{n+1} \, \varphi_{n+1})/\sqrt 2$，两者都有平方范数$\frac{n + (n + 1)}{2} = n + \frac12$。乘积是$(n + \frac12)^2 \ge \frac14$，仅当$n = 0$时取等。对于@thm:uncp-heisenberg的傅里叶变换，有$\hat{f'}(\xi) = 2\pi i \xi \hat f(\xi)$，因此$\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$，且@thm:uncp-heisenberg，$\lVert x f \rVert \lVert \xi \hat f \rVert \ge \frac{1}{4\pi} \lVert f \rVert^2$变为$\lVert x f \rVert \lVert f' \rVert \ge \frac12$，适用于单位$f$。当且仅当为高斯函数时取等，而$\varphi_0$就是一个例子。
:::

::: solution exr:schr-harmonic-dimension
$\Delta p = \sum_k \big( x_3^k \Delta' p_k + k(k - 1) x_3^{k-2} p_k \big)$，其中$\Delta' = \partial_1^2 + \partial_2^2$。$x_3^k$的系数是$\Delta' p_k + (k + 2)(k + 1) p_{k+2}$，因此$\Delta p = 0$当且仅当递推关系成立。给定$p_0$和$p_1$，它定义了所有$p_k$，且都是$\ell - k$次齐次的；对$k > \ell$，它给出$0$，因为$\Delta'$消去次数不超过$1$的多项式。所以$p \mapsto (p_0, p_1)$是从$h_\ell$到维数为$(\ell + 1) + \ell = 2\ell + 1$的空间的双射（当$\ell = 0$时不存在$p_1$，维数为$1$）。
:::

::: solution exr:schr-ground-state
设 $\Phi = r^{\ell + 1} e^{-\kappa r}$，则 $u = \Phi v$。于是 $u'^2 = \Phi^2 v'^2 + \Phi \Phi' (v^2)' + \Phi'^2 v^2$，并利用分部积分得 $\int u'^2 = \int \Phi^2 v'^2 - \int (\Phi''/\Phi) u^2$。此处
$$ \frac{\Phi''}{\Phi} = \Big( \frac{\ell + 1}{r} - \kappa \Big)^2 - \frac{\ell + 1}{r^2} = \frac{\ell(\ell + 1)}{r^2} - \frac{2\kappa(\ell + 1)}{r} + \kappa^2 , $$
以及$2\kappa(\ell + 1) = 1$，由此得到恒等式。因此该式为至少$-\kappa^2 \lVert u \rVert^2$。取$v = \eta(r/R)(1 - \eta(r/\varepsilon))$，满足$\eta = 1$在$[0, 1]$上、$0$在$[2, \infty)$上。则$\int \Phi^2 v'^2 \le C(\varepsilon^{2\ell + 1} + R^{2\ell + 1} e^{-2\kappa R}) \to 0$，因此下界为$-\kappa^2$。对$f = \sum_{\ell, m} r^{-1} u_{\ell m} Y_{\ell m}$，取有限和，其中$u_{\ell m} \in C_c^\infty(0, \infty)$，由@prop:schr-radial-reduction得$\langle f, H f \rangle = \sum \langle u_{\ell m}, \tau_\ell u_{\ell m} \rangle$。由于$\tau_\ell$是实数，实部与虚部相加，和至少为$-\sum_{\ell, m} \frac{1}{4(\ell + 1)^2} \lVert u_{\ell m} \rVert^2 \ge -\frac14 \lVert f \rVert^2$。
:::

::: solution exr:schr-laguerre
1. 利用$\kappa = \frac{1}{2n}$和$s = r/n$，第二步的方程变为$s v'' + (2\ell + 2 - s) v' + (n - \ell - 1) v = 0$，即带有$\alpha = 2\ell + 1$和$k = n - \ell - 1$的拉盖尔方程。其多项式解由常数项决定，如同第二步一样，因此$v_{n\ell}(r) = L_{n - \ell - 1}^{(2\ell + 1)}(r/n) / \binom{n + \ell}{n - \ell - 1}$。
2. 由$\int_0^\infty r^m e^{-cr} \, dr = m!/c^{m+1}$：
$$ u_{20} = \tfrac14 r (1 - \tfrac r4) e^{-r/4} , \quad u_{21} = \tfrac{1}{16\sqrt 3} r^2 e^{-r/4} , $$
$$ u_{30} = \tfrac{1}{3\sqrt 6} r (1 - \tfrac r3 + \tfrac{r^2}{54}) e^{-r/6} , \quad u_{31} = \tfrac{1}{27\sqrt 3} r^2 (1 - \tfrac{r}{12}) e^{-r/6} , \quad u_{32} = \tfrac{1}{324\sqrt{15}} r^3 e^{-r/6} . $$
对于正交性，$(1 - \frac r4)(1 - \frac r3 + \frac{r^2}{54}) = 1 - \frac{7r}{12} + \frac{11 r^2}{108} - \frac{r^3}{216}$，并有 $q = \frac{12}{5}$，$\int_0^\infty r^2 (\cdots) e^{-5r/12} \, dr = q^3 (2 - \frac72 q + \frac{22}{9} q^2 - \frac59 q^3) = q^3 (2 - 8.4 + 14.08 - 7.68) = 0$。
3. $u_{30}$在$r^2 - 18r + 54 = 0$成立处取零，即$r = 9 \pm 3\sqrt 3 \approx 3.80$和$14.20$；$u_{31}$在$r = 12$处取零。这些是@fig:schr-hydrogen图 (b) 中的零点。
:::

::: solution exr:schr-mean-values
1. 设$J_m = \int_0^\infty r^m e^{-r/n} \, dr = m! \, n^{m+1}$。则$\langle r \rangle = J_{2n+1}/J_{2n} = n(2n + 1)$和$\langle 1/r \rangle = J_{2n-1}/J_{2n} = 1/(2n^2)$。维里定理给出$\langle V \rangle = 2E = -1/(2n^2)$，结果相同。
2. $\langle r^2 \rangle = J_{2n+2}/J_{2n} = (2n + 1)(2n + 2) n^2$，因此方差为$n^2 (2n + 1)$，相对离散度为$1/\sqrt{2n + 1} \to 0$。该态集中在半径$2n^2$附近；当$\ell$最大时，它类似圆轨道，即玻尔模型中半径为玻尔半径$2$的$n^2$倍的轨道。
:::

::: solution exr:schr-oscillator-virial
1. $\Delta(x \cdot \nabla f) = 2\Delta f + x \cdot \nabla \Delta f$，所以$[\Delta, x \cdot \nabla] = 2\Delta$和$[-\Delta, A] = -2\Delta$。又有$|x|^2 x \cdot \nabla f - x \cdot \nabla (|x|^2 f) = -2|x|^2 f$。
2. 由@prop:schr-oscillator-n，$2N + n$的特征子空间由满足$|k| = N$的$\varphi_k$张成，这些向量属于$\mathcal{S}(\mathbb{R}^n)$。由于$H$在$\mathcal{S}$和$A \psi \in \mathcal{S}$上是对称的，有$\langle \psi, H A \psi \rangle - \langle \psi, A H \psi \rangle = \lambda \langle \psi, A\psi \rangle - \lambda \langle \psi, A \psi \rangle = 0$。由第 1 部分得$[H, A] = 2(-\Delta) - 2|x|^2$，因此$\lVert \nabla \psi \rVert^2 = \lVert |x| \psi \rVert^2$。
3. 由@prop:ston-dilation的第 2 部分，$\frac{d}{d\theta} U(\theta) \psi = A \psi$在$\theta = 0$处成立，且$A$在$\mathcal{S}$上是斜对称的。因此在$\theta = 0$处有$\frac{d}{d\theta} \langle \psi_\theta, H \psi_\theta \rangle = 2 \lambda \operatorname{Re} \langle \psi, A \psi \rangle = 0$，而$E'(1) = 2T - 2\langle \psi, |x|^2 \psi \rangle$。
:::

::: solution exr:schr-planar-oscillator
1. 设$\mu = |m|$、$f = e^{im\theta} R(r)$和$R = \Phi w$，并有$\Phi = r^\mu e^{-r^2/2}$。则$H f = e^{im\theta} (-R'' - R'/r + (\mu^2/r^2 + r^2) R)$，且由$\Phi'/\Phi = \mu/r - r$进行计算可得
$$ -R'' - \frac{R'}{r} + \Big( \frac{\mu^2}{r^2} + r^2 \Big) R = \Phi \Big( -w'' - \Big( \frac{2\mu + 1}{r} - 2r \Big) w' + (2\mu + 2) w \Big) . $$
取$w(r) = y(r^2)$和$s = r^2$，当$y = L_k^{(\mu)}$时括号内为$-4(s y'' + (\mu + 1 - s) y') + (2\mu + 2) y = (4k + 2\mu + 2) y$。此外$f = (x_1 \pm i x_2)^\mu L_k^{(\mu)}(|x|^2) e^{-|x|^2/2}$属于$\mathcal{S}(\mathbb{R}^2)$。
2. $2(2k + |m| + 1) = 2N + 2$表示$2k + |m| = N$，因此$m \in \{ -N, -N + 2, \ldots, N \}$，有$N + 1$个值，每个对应一个$k$。具有不同$m$的函数正交，因此这些是$N + 1$个正交特征向量，数量与@exr:schr-planar-degeneracy的计数一致，它们构成该特征子空间的一个基。
3. $\partial_\theta = x_1 \partial_2 - x_2 \partial_1$与$\Delta$和$|x|^2$可交换：可直接验证，也可由旋转保持两者得到；并且$-i\partial_\theta f = m f$。
:::

::: solution exr:schr-explicit-bound
1. 当$V_2 = 0$时，上界为$-N^4/(64\pi^2 \alpha^3 (1 - \alpha))$。函数$\alpha^3 (1 - \alpha)$在$\alpha = \frac34$处取得最大值$\frac{27}{256}$，从而得到$-\frac{256 N^4}{64 \cdot 27 \pi^2} = -\frac{4N^4}{27\pi^2}$。
2. $\lVert V_Z \rVert_2^4 = (4\pi Z^2)^2 = 16\pi^2 Z^4$，所以第 1 部分给出$-\frac{64 Z^4}{27}$。并且$-\Delta + V_Z \ge -\Delta - Z/|x| \ge -Z^2/4$。
3. $\frac{64 Z^4}{27} < \frac{Z^2}{4}$恰对$Z < \sqrt{27}/16 \approx 0.325$成立。当$Z$很大时，$-\Delta + V_Z$的基态位于单位球内尺度$1/Z$处，那里$V_Z$就是库仑势，因此底部接近$-Z^2/4$。只依赖$\lVert V \rVert_2$的界，由尺度分析必须是$\lVert V \rVert_2^4$阶，而这正是$Z^4$。
:::

::: solution exr:schr-schrodinger1926a
1. 取紧支集远离$0$的测试函数$\eta$，$\int (|\nabla(\psi + \varepsilon\eta)|^2 - |\psi + \varepsilon\eta|^2/r - E|\psi + \varepsilon\eta|^2)$在$\varepsilon = 0$处的导数为$2 \operatorname{Re} \int (-\Delta \bar\psi - \bar\psi/r - E\bar\psi) \eta$。它对$\eta$和$i\eta$都为零，因此$-\Delta \psi - \psi/r = E\psi$。
2. 利用$\frac{d}{dr} = 2\kappa \frac{d}{dz}$和$r = z/(2\kappa)$，方程变为$2\kappa (z v'' + (2\ell + 2 - z) v') + (1 - 2\kappa(\ell + 1)) v = 0$；除以$2\kappa$。
3. 在积分号下，$z t^2 + (b - z) t - a = -(z t(1 - t) + a - bt)$和$\frac{d}{dt} \big( e^{zt} t^a (1 - t)^{b-a} \big) = e^{zt} t^{a-1} (1 - t)^{b-a-1} (z t(1 - t) + a - bt)$。所以$z w'' + (b - z) w' - a w = -[e^{zt} t^a (1 - t)^{b-a}]_0^1 = 0$，作为$a > 0$和$b - a > 0$。也$w(0) = \int_0^1 t^{a-1} (1 - t)^{b-a-1} \, dt > 0$。带有$t = 1 - \sigma/z$，
$$ w(z) = e^z z^{a-b} \int_0^z e^{-\sigma} \sigma^{b-a-1} (1 - \sigma/z)^{a-1} \, d\sigma . $$
在$[0, z/2]$上，最后一个因子介于两个常数之间，并趋于$1$，因此由控制收敛定理可知该部分趋于$\Gamma(b - a)$。在$[z/2, z]$上的部分至多是$e^{-z/2}$乘以$z$的幂，且趋于$0$。
4. $a > 0$表示$\kappa > 1/(2\ell + 2)$。那么$r^{\ell+1} e^{-\kappa r} w(2\kappa r)$是位于$0$处的$O(r^{\ell+1})$解，因此根据步骤2，它与$C \ne 0$相$C u_0$，其行为类似于$\Gamma(b - a) (2\kappa)^{a-b} e^{\kappa r} r^{\ell + 1 + a - b}$，具有$\ell + 1 + a - b = -1/(2\kappa)$。所以$u_0 \notin L^2$。在物理单位下设$x = \rho y$，其中$\rho = \hbar^2/(2me^2)$。则$-\frac{\hbar^2}{2m} \Delta_x - \frac{e^2}{|x|} = \frac{e^2}{\rho} \big( -\Delta_y - \frac{1}{|y|} \big)$，且缩放是单位缩放至因子，因此能级为$\frac{2me^4}{\hbar^2} \cdot \big( -\frac{1}{4n^2} \big) = -\frac{m e^4}{2\hbar^2 n^2}$。
:::

::: solution exr:schr-pauli1926
1. $L$是常数，因为力是中心力。则$\frac{d}{dt} (2 p \times L) = -\frac{2}{r^3} x \times (x \times p) = \frac{2p}{r} - \frac{2x (x \cdot p)}{r^3}$，且$\frac{d}{dt} \frac{x}{r} = \frac{2p}{r} - \frac{2x(x \cdot p)}{r^3}$等于$\dot x = 2p$。所以$\dot A = 0$。由于$p \perp L$和$(p \times L) \cdot x = L \cdot (x \times p) = |L|^2$，得$|A|^2 = 4|p|^2 |L|^2 - 4|L|^2/r + 1 = 4H|L|^2 + 1$。
2. $M$与$H$对易，因此它在特征子空间上作用，具有$[L_j, M_k] = i\epsilon_{jkl} M_l$和$[M_j, M_k] = -4iE \epsilon_{jkl} L_l/(-4E) = i \epsilon_{jkl} L_l$。故得$[K_j, K_k] = \frac14 i \epsilon_{jkl} (L_l + M_l + M_l + L_l) = i \epsilon_{jkl} K_l$，对$N$同样成立，且有$[K_j, N_k] = \frac14 i\epsilon_{jkl}(L_l - M_l + M_l - L_l) = 0$。接着考虑$|K|^2 - |N|^2 = \frac12 (L \cdot M + M \cdot L) = 0$和$|K|^2 + |N|^2 = \frac12 (|L|^2 + |M|^2)$。由$|A|^2 = 4E(|L|^2 + 1) + 1$得$|M|^2 = -|L|^2 - 1 - \frac{1}{4E}$。所以$2|K|^2 = \frac12 (-1 - \frac{1}{4E})$，即$4|K|^2 + 1 = -\frac{1}{4E}$。
3. 在不可约分量上，所以$4j(j + 1) + 1 = (2j + 1)^2 = -1/(4E)$，且由$E = -1/(4n^2)$与$n = 2j + 1$，以及由@thm:schr-hydrogen，每一个正整数$n$都会出现。两个具有相同$j$的可交换角动量，作用于一个维数为$(2j + 1)^2 = n^2$的空间上是不可约的。根据角动量相加规则，$L = K + N$将其分解为值$\ell = 0, 1, \ldots, 2j = n - 1$，每个值出现一次，以及$\sum_{\ell < n} (2\ell + 1) = n^2$。
:::

::: solution exr:schr-compute-radial
利用$h = 0.01$和$R = 200$，可得$\ell \le 2$与$n \le 4$的值见@sec:schr-computing表。其余的为：

| $\ell$ | $n$ | 计算值 | 误差 |
| --- | --- | --- | --- |
| $1$ | $5$ | $-0.0099999938$ | $6 \cdot 10^{-9}$ |
| $2$ | $5$ | $-0.0099999951$ | $5 \cdot 10^{-9}$ |
| $2$ | $6$ | $-0.0069385999$ | $5.8 \cdot 10^{-6}$ |
| $3$ | $4$ | $-0.0156250002$ | $-2 \cdot 10^{-10}$ |
| $3$ | $5$ | $-0.0099999982$ | $2 \cdot 10^{-9}$ |
| $3$ | $6$ | $-0.0069413306$ | $3.1 \cdot 10^{-6}$ |
| $3$ | $7$ | $-0.0049424733$ | $1.6 \cdot 10^{-4}$ |

$\ell = 0$和$n = 1$的值偏离了$1.6 \cdot 10^{-6}$，差商的误差为$h^2/64$。$n = 6$和$7$的值因墙壁的影响而过高：$r^n e^{-r/(2n)}$在$r = 2n^2$处最大，在$r = 200$处仍约为其最大值的$1\%$，对于$n = 6$和$10\%$而言是$n = 7$的情况。当使用$R = 300$时，$n = 7$的误差降至$1.3 \cdot 10^{-7}$；当使用$R = 400$时，降至$2 \cdot 10^{-10}$。
:::

::: solution exr:schr-lean-hermite
```lean
import Mathlib

open Polynomial

theorem hermite_three : hermite 3 = X ^ 3 - 3 * X := by
  rw [hermite_succ, hermite_succ, hermite_one]
  simp only [derivative_sub, derivative_mul, derivative_X, derivative_one]
  ring
```

`hermite_succ`展开 `hermite 3` 两次，直到 `hermite 1 = X`，其中 `derivative` 引理在途中计算导数，而 `ring` 汇总各项。手动计算时，进行 $He_1 = x$、$He_2 = x^2 - 1$ 和 $He_3 = x(x^2 - 1) - 2x = x^3 - 3x$。然后 $2^{3/2} He_3(\sqrt 2 \, x) = 2^{3/2} (2\sqrt 2 \, x^3 - 3\sqrt 2 \, x) = 8x^3 - 12x = H_3(x)$。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
