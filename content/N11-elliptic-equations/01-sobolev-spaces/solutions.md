---
title: 答案与解法
---

## 自我检测

::: answer chk:esb-opening
1. 第$v_k \to 0$项在$L^2$中，但$v_k' = \cos kx$有$\int_{-1}^1 \cos^2 kx \, dx \to 1$。因此唯一的可能极限是$0$，且范数不趋于$0$。
2. 通量$a u'$在两侧相同，因此温度$T$在接合处满足$3 T = 4 - T$。故得$T = 1$。
3. $g = \mathbf{1}_{(0, 1)}$，因为 $\int_0^1 x \varphi' \, dx = -\int_0^1 \varphi \, dx$。
:::

::: answer chk:esb-weak
1. 第一个成立：$g = \frac12 |x|^{-1/2} \operatorname{sgn} x$可积，且在$\pm\varepsilon$处的边界项趋于$0$。第二个不成立：在$0$之外，导数为$-\frac12 |x|^{-3/2} \operatorname{sgn} x$，这在$0$处不是局部可积的。
2. $\partial_2 u = 0$存在，且$\partial_1 \partial_2 u = 0$也存在。导数$\partial_1 u$不存在，因为有跳跃。
3. 使$g = 0$在$(0, 1)$上几乎处处成立。如果康托尔集有正测度，$g$就可能在那里与$0$不同。
:::

::: answer chk:esb-spaces
1. 对所有$p \le \infty$，由于梯度的长度为$1$。是的：对于$x \ne 0$，二阶导数至多为$\frac{C}{|x|}$，这在$\mathbb{R}^3$中可积，且在小球上的边界项趋于$0$。
2. 二阶导数的大小为$|x|^{-a - 2}$，它在$\mathbb{R}^3$中可积当且仅当$a < 1$。
3. 由弱紧性可知，$\nabla u_j$的一个子列在$L^2(U)$中弱收敛于某个$g$。在@eq:esb-weak-derivative中取极限：$\nabla u = g$。
:::

::: answer chk:esb-density
1. 对$L^p(U)$是；对$W^{1,p}(0, 1)$否：对一个测试函数$|\varphi(x)| \le \lVert \varphi' \rVert_{L^1}$而言。若$\varphi_j \to 1$在$W^{1,p}(0, 1)$中，则$\varphi_j' \to 0$，从而$\varphi_j \to 0$一致成立。
2. 这来自光滑化算子（@prop:lsp-mollify）在$L^p$中的收敛性。
3. 是的。$\zeta_j \ge 0$和$\rho_\varepsilon \ge 0$，所以每个$w_j \ge 0$。
:::

::: answer chk:esb-calculus
1. $2u \nabla u$。如果$u$有界，则它属于$L^2(U)$。一般情形下它只属于$L^1(U)$。
2. $\cos x$用于$0 < x < \pi$，并$0$用于$-\pi < x < 0$。
3. $\nabla u \cdot \nabla u_- = -|\nabla u_-|^2$ 几乎处处成立，因此 $\int_U |\nabla u_-|^2 \, dx \le 0$ 和 $\nabla u_- = 0$。
:::

::: answer chk:esb-domains
1. 用$y_1 = \frac{x_1 - x_2}{\sqrt2}$和$y_2 = \frac{x_1 + x_2}{\sqrt2}$代换后，正方形在$0$附近变为$\{ y_2 > |y_1| \}$。因此$\psi(y_1) = |y_1|$。
2. $\nu = \frac{(m \operatorname{sgn} y', -1)}{\sqrt{1 + m^2}}$且$dS = \sqrt{1 + m^2} \, dy'$，对$y' \ne 0$成立。
3. $Rw(y) = |y_n|$不是$C^1$类的。
:::

::: answer chk:esb-traces
1. $\partial U = \{0, 1\}$带有计数测度，$Tu = (u(0), u(1))$对$u$类中的连续函数而言。公式为$\int_0^1 u v' \, dx = -\int_0^1 v u' \, dx + u(1) v(1) - u(0) v(0)$。
2. 对于距离$\partial U$小于$\delta$的点采用$u_\delta = 1$，其余情况采用$0$。在$L^p(U)$中的范数随$\delta$趋近于$0$，但边界值为$1$。
3. 左边是$n \omega_n r^{n - 1}$，右边是$C \omega_n r^n$。所以$C \ge \frac nr$，当$r \to 0$趋近于$\infty$时。
:::

::: answer chk:esb-energy-space
1. 由@prop:esb-zero-boundary可知$1 - |x|$。对$\sqrt{1 - |x|}$，梯度的平方为$\frac{1}{4(1 - |x|)}$，不可积。所以它甚至不属于$H^1(B_1)$。
2. 取测试函数$\psi_j \to u$。由@prop:esb-zero-rules的第1部分得$(\psi_j)_+ \to u_+ = u$。这些函数具有紧支集，用小半径光滑化可得$\varphi_j \ge 0$。
3. 不能。在$1$维中，在$H^1$中收敛蕴含一致收敛，见@exr:esb-product。因此$H_0^1(U)$中的函数在点$0$处的极限为$0$。函数$1 - |x|$在该点的极限为$1$。
:::

::: answer chk:esb-computing
1. $\cos^2 \theta = \frac12 + \frac12 \cos 2\theta$，所以 $E = \pi \cdot 2 \cdot \frac14 = \frac\pi2$。
2. 否，因为$\sum_k k \cdot k^{-2} = \infty$。对第二个，$\sum_k \frac{1}{k \log^2(k + 1)} < \infty$，所以它是迹。
3. 增量$0.40$与$0.20$之比为$\frac12$。其余部分之和为$0.10 + 0.05 + \dots = 0.20$，因此极限约为$3.80$。
:::

## 练习题

::: solution exr:esb-positive-part
对测试函数$\varphi$，有$\int_0^\infty x \varphi' \, dx = -\int_0^\infty \varphi \, dx$。因此弱导数为$\mathbf{1}_{(0, \infty)}$。若$g$是阶跃函数的弱导数，则$\int g \varphi \, dx = -\int_0^\infty \varphi' \, dx = \varphi(0)$。取在$0$附近为$0$的测试函数，可得$g = 0$几乎处处成立，从而对一切$\varphi$有$\varphi(0) = 0$。这是错误的。
:::

::: solution exr:esb-power-line
当$a = 0$时成立，当$a > \frac12$时也成立。当$a \ne 0$时，经典导数$a |x|^{a - 1} \operatorname{sgn} x$是唯一的候选，其平方在$0$处可积当且仅当$2a - 2 > -1$成立。当$a > \frac12$时，函数连续，在$0$处的值为$0$。对$0$两边作分部积分，可知该候选就是弱导数。
:::

::: solution exr:esb-hat
$\int u^2 \, dx = 2 \int_0^h (1 - \frac xh)^2 \, dx = \frac{2h}{3}$，以及$|u'| = \frac1h$在长度为$2h$的区间上，因此$\int u'^2 \, dx = \frac2h$。当$h \to 0$时，函数在$L^2$处趋于$0$，其能量趋于$\infty$。高度为$1$的窄峰在线上代价高昂。
:::

::: solution exr:esb-direction
用$r = |x|$可得$\partial_i v_j = \frac{\delta_{ij}}{r} - \frac{x_i x_j}{r^3}$。平方和为$\frac{n}{r^2} - \frac{2}{r^2} + \frac{1}{r^2} = \frac{n - 1}{r^2}$。

由@prop:cvar-power-integrable，$r^{-p}$在$B_1$上可积当且仅当$p < n$。若所有分量都属于$W^{1,p}(B_1)$，则$0$之外的经典梯度就是弱梯度，因此$p < n$。经旋转可知，只要一个分量满足，结论就成立。反之，设$p < n$。与@prop:esb-powers类似，球面$|x| = \varepsilon$上的积分至多为$C \varepsilon^{n - 1}$，因为$|v| = 1$。它趋于$0$，因为$n \ge 2$。
:::

::: solution exr:esb-constant
在每个球$B \Subset U$上，常数$u_\varepsilon$在$L^1(B)$中收敛，所以它们的极限$u$在$B$上几乎处处为常数。记这个常数为$c(B)$。如果两个球相交，其交集的测度为正，所以对应的常数相等。固定一个球$B_0$。令$V$为所有满足$c(B) = c(B_0)$的球$B \Subset U$的并，$W$为其余球的并。二者都是开集，互不相交，且其并为$U$。由于$U$连通且$V$非空，$W$为空。可数个球覆盖$U$，所以$u = c(B_0)$几乎处处成立。
:::

::: solution exr:esb-product
*第一部分.* 对测试函数$\varphi(x)^2 = 2 \int_{-\infty}^x \varphi \varphi' \, dy \le \int (\varphi^2 + \varphi'^2) \, dy$，由@prop:esb-local-approximation，测试函数在$H^1(\mathbb{R})$中稠密。设$\varphi_j \to u$。则$(\varphi_j)$一致收敛到$u$几乎处处，且该界对$u$成立。因此$H^1(\mathbb{R})$中的函数有界，由@prop:esb-chain可得乘积。

*第二部分.* 设 $s = \log \frac{e}{r}$，因此 $r \, \partial_r s = -1$。对于 $0 < b < 1$ 和 $w = s^b$ 在 $0$ 附近，$B_{1/2}$ 中的能量是
$$ 2\pi \int_0^{1/2} b^2 s^{2b - 2} \, \frac{dr}{r} = 2\pi b^2 \int_{\log 2e}^\infty s^{2b - 2} \, ds , $$
这在恰好当$b < \frac12$时是有限的。对于$u$，我们有$b = \frac13$，且$|x| = \varepsilon$上的边界项趋于$0$，所以$u \in H^1(\mathbb{R}^2)$。对于$u^2$，我们在$0$附近有$b = \frac23$，能量为无穷大。
:::

::: solution exr:esb-interval
设 $w(x) = \int_a^x u' \, dy$。由于 $u' \in L^p(a, b) \subseteq L^1(a, b)$，$w$ 在 $w' = u'$ 几乎处处绝对连续（@thm:ldiff-ftc）。对于一个检验函数 $\varphi$，Fubini 定理给出
$$ \int_a^b w \varphi' \, dx = \int_a^b u'(y) \int_y^b \varphi'(x) \, dx \, dy = -\int_a^b u' \varphi \, dy . $$
所以$u - w$的弱导数为$0$，并且几乎处处有$u - w = c$（@prop:esb-constant）。令$\tilde u = w + c$。由赫尔德不等式，对$y < x$有$|\tilde u(x) - \tilde u(y)| \le \int_y^x |u'| \, dz \le |x - y|^{1 - 1/p} \lVert u' \rVert_{L^p(a, b)}$。

对于逆命题，由$w(x) = w(a) + \int_a^x w' \, dy$得@thm:ldiff-ftc，相同的计算表明$w'$是弱导数。
:::

::: solution exr:esb-indicator
设$g$是$\partial_i \mathbf{1}_{B_1}$在$B_2$上的弱导数。在$B_1$和在$B_2 \setminus \bar B_1$上，函数为常数，因此在$g = 0$处为常数。球面是零测集，所以在$B_2$上几乎处处有$g = 0$对每个$i$成立。由@prop:esb-constant可知，$\mathbf{1}_{B_1}$在$B_2$上几乎处处为常数，这与事实不符。在$U = B_2 \setminus \partial B_1$上，函数在每个连通分支上为常数，因此属于$W^{1,p}(U)$，其梯度为$0$。
:::

::: solution exr:esb-one
假设$U$上的测试函数$\varphi_j$在$W^{1,p}(U)$中收敛到$1$。用$0$延拓后，它们在$W^{1,p}(\mathbb{R}^n)$中收敛到$\mathbf{1}_U$，其梯度收敛到$0$。所以在$\mathbb{R}^n$上有$\nabla \mathbf{1}_U = 0$。由@prop:esb-constant知，$\mathbf{1}_U$几乎处处为常数。但它在$U$上为$1$，在有界集之外为$0$。
:::

::: solution exr:esb-lines
*从线到弱导数。* 设$\varphi$为测试函数。在几乎每条平行于$e_i$的直线上，函数$\tilde u \varphi$在$U$中的紧区间上绝对连续。有限多个这样的区间覆盖了$\varphi$在该直线上的支集，且$\varphi$在这些区间的端点附近为$0$。所以$\int \tilde u \, \partial_i \varphi \, dx_i = -\int \partial_i \tilde u \, \varphi \, dx_i$。再用富比尼定理沿这些直线积分。

*从弱导数到直线。* 由@thm:esb-meyers-serrin，在$W^{1,p}(U)$中存在光滑的$u_j \to u$，满足$\lVert u_{j+1} - u_j \rVert_{W^{1,p}(U)} \le 2^{-j}$。令$v_j = u_{j+1} - u_j$，并设$Q$是$U$中的闭盒子。由赫尔德不等式得$\sum_j \int_Q (|v_j| + |\partial_i v_j|) \, dx < \infty$。所以在几乎每条平行于$e_i$的直线$\ell$上，有$\sum_j \int_{\ell \cap Q} (|v_j| + |\partial_i v_j|) \, dx_i < \infty$。在区间$I$上，$C^1$类函数$v$满足$\max |v| \le \frac{1}{|I|} \int_I |v| + \int_I |v'|$。因此在这条直线上，$u_j$在$\ell \cap Q$上一致收敛，$\partial_i u_j$在$L^1(\ell \cap Q)$中收敛。极限函数绝对连续，其导数是$\partial_i u_j$的极限。

设$\tilde u(x) = \lim u_j(x)$，其中极限存在，其余地方为$\tilde u(x) = 0$。则$\tilde u = u$几乎处处成立。可数个盒子$Q$具有有理顶点，其内部覆盖$U$，且$U$上每条紧区间都被其中有限多个盒子覆盖。因此，在几乎每条直线$\tilde u$上，函数在$U$的每条紧区间上绝对连续。对于几乎每一个$x$，其偏导数是$\partial_i u_j(x)$沿一个子列的极限，该极限为$\partial_i u(x)$，且属于$L^p(U)$。
:::

::: solution exr:esb-max
*第一部分.* $\max(u, v) = v + (u - v)_+$，且$\min(u, v) = u - (u - v)_+$。由@lem:esb-truncation，$\nabla \max(u, v)$在$\{ u > v \}$上为$\nabla u$，在$\{ u \le v \}$上为$\nabla v$；$\nabla \min(u, v)$在这些集合上分别为$\nabla v$和$\nabla u$。在$\{ u = v \}$上，两个梯度几乎处处相等。

*第二部分.* 对$u \in C_c^\infty(\mathbb{R}^n)$，函数$u_+$在$\bar U$上连续，所以其迹为$(u|_{\partial U})_+$。取这样的$u_j \to u$属于$W^{1,p}(U)$。则由@prop:esb-zero-rules得$(u_j)_+ \to u_+$，所以$T((u_j)_+) \to T(u_+)$。又$(Tu_j)_+ \to (Tu)_+$在$L^p(\partial U)$中，因为$|s_+ - t_+| \le |s - t|$。所以$T(u_+) = (Tu)_+$。若把$u$换成$u - v$，并取@thm:esb-trace-kernel，则$(u - v)_+ \in W_0^{1,p}(U)$当且仅当$(Tu - Tv)_+ = 0$。
:::

::: solution exr:esb-second-reflection
设$u$是$C_c^\infty(\mathbb{R}^n)$中某函数的限制。在$x_n = 0$处值相等，因为$3 - 2 = 1$；在$x_n$方向的导数也相等，因为$-3 + 2 \cdot 2 = 1$。其他方向的导数也相等。所以$Eu$是$C^1$类函数。它的一阶导数利普希茨连续，并在$\{ x_n = 0 \}$之外有经典导数。由@prop:esb-lipschitz，这些就是弱二阶导数。经代换$x_n \to -x_n$和$x_n \to -2x_n$，每个阶数至$2$的导数在下半空间上的范数至多为$C \lVert u \rVert_{W^{2,p}(\mathbb{R}^n_+)}$。利用大$|x|$处的截断和如@thm:esb-density-boundary的平移，这些限制在$W^{2,p}(\mathbb{R}^n_+)$中稠密。所以$E$在整个空间上有界。

简单反射在平面下方的导数为 $-\partial_n u$ 在 $x_n$ 中。除非 $\partial_n u = 0$ 在平面上，否则会发生跃变，因此在 $x_n$ 中不存在弱二阶导数。
:::

::: solution exr:esb-point-capacity
设$f = \log \log \frac{e}{|x|}$在$B_1$上，在外部为$f = 0$。令$s = \log \frac er$，则$f$的能量为$n \omega_n \int_0^1 r^{n - 3} s^{-2} \, dr$，当$n \ge 2$时有限；如@ex:esb-loglog中那样，有$f \in H^1(\mathbb{R}^n)$。函数$\xi_k = \min((f - k)_+, 1)$取值于$[0, 1]$，在$0$附近为$1$，并在满足$f > k$的球外为$0$。当$k \to \infty$时，该球的半径趋于$0$。由@lem:esb-truncation
$$ \int |\nabla \xi_k|^2 \, dx \le \int_{\{f > k\}} |\nabla f|^2 \, dx \to 0 . $$
设$\varphi$是定义在$U$上的检验函数，且设$\psi_k = (1 - \xi_k) \varphi$。则$\varphi - \psi_k = \xi_k \varphi$和$\nabla (\xi_k \varphi) = \xi_k \nabla \varphi + \varphi \nabla \xi_k$均在$L^2(U)$中趋于$0$。函数$\psi_k$在$0$附近是$0$的，并具有紧支集，因此用一个小半径的光滑化核可得到一个在$U \setminus \{0\}$上接近$\psi_k$的检验函数。因此，$U$上的每一个检验函数都属于$C_c^\infty(U \setminus \{0\})$的闭包，且两个闭包相等。

对$n = 1$，此说法不成立。由@exr:esb-product，$H^1$中的收敛推出一致收敛，所以在$0$处取零的函数列，其极限在$0$处也为零。
:::

::: solution exr:esb-half-cutoff
*第一部分.* $u$的一阶导数可在积分号下计算，且$\hat u(\xi, 0) = \hat g(\xi)$。取$s = t m$，又因为$1 + 4\pi^2 |\xi|^2 \le 4\pi^2 m^2$，
$$ \int_0^\infty (1 + 4\pi^2 |\xi|^2) \, \chi(tm)^2 \, dt \le 4\pi^2 m A , \qquad \int_0^\infty m^2 \chi'(tm)^2 \, dt = m B . $$
乘以$|\hat g|^2$，并在$\xi$上积分。普朗歇尔定理得出该结论。

*第二部分.* 因为$\chi$和$\chi'$在$L^2$中，函数$\chi^2$具有可积的导数，并趋近于$0$。所以
$$ 4\pi^2 A + B \ge -2 \int_0^\infty 2\pi \chi \chi' \, ds = 2\pi \, \chi(0)^2 = 2\pi . $$
等号在$\chi' = -2\pi \chi$处成立，即$\chi(s) = e^{-2\pi s}$。因此，@prop:esb-half-trace中的常数$5$可以替换为$\sqrt{2\pi} = 2.51$。
:::

::: solution exr:esb-gagliardo
*第一部分.* 设 $h > 0$。过高线 $h$的方法给出
$$ |g(x + h) - g(x)| \le \int_0^h |\partial_t u(x, s)| \, ds + \int_0^h |\partial_x u(x + s, h)| \, ds + \int_0^h |\partial_t u(x + h, s)| \, ds . $$
设$F(s)$和$G(s)$分别为$\partial_t u(\cdot, s)$和$\partial_x u(\cdot, s)$在$L^p(\mathbb{R})$中的范数。由积分的闵可夫斯基不等式
$$ \frac1h \lVert g(\cdot + h) - g \rVert_{L^p} \le \frac2h \int_0^h F(s) \, ds + G(h) = 2 \int_0^1 F(h\sigma) \, d\sigma + G(h) . $$
对变量$h$取$L^p(0, \infty)$范数。再次用闵可夫斯基不等式，第一项至多为$2 \int_0^1 \sigma^{-1/p} \, d\sigma \, \lVert F \rVert_{L^p} = \frac{2p}{p - 1} \lVert F \rVert_{L^p}$。这就是一般$p$下@exr:bop-hardy中的哈代不等式。二重积分为$2 \int_0^\infty h^{-p} \lVert g(\cdot + h) - g \rVert_{L^p}^p \, dh$，所以结论成立。

*第二部分.* 取$g_j \in C_c^\infty(\mathbb{R})$，使$g = \sum_j g_j$在$L^1(\mathbb{R})$中，且对$j \ge 2$有$\lVert g_j \rVert_{L^1} \le 2^{-j}$。取$h_j \in (0, 1]$，使$h_j \lVert g_j' \rVert_{L^1} \le 2^{-j}$，并令$u_j(x, t) = g_j(x) (1 - t/h_j)_+$。则
$$ \lVert u_j \rVert_{L^1} = \tfrac{h_j}{2} \lVert g_j \rVert_{L^1} , \qquad \lVert \partial_x u_j \rVert_{L^1} = \tfrac{h_j}{2} \lVert g_j' \rVert_{L^1} , \qquad \lVert \partial_t u_j \rVert_{L^1} = \lVert g_j \rVert_{L^1} . $$
所以$\sum_j u_j$在$W^{1,1}(\mathbb{R}^2_+)$中收敛，且和的迹是$\sum_j g_j = g$。对于$p = 1$，$L^1$中的每一个函数都是一个迹，而$p > 1$则不是如此。
:::

::: solution exr:esb-h-equals-w
*第一部分.* 函数$w_j - \zeta_j u$在$U$的紧子集之外为$0$，所以由@prop:esb-local-approximation，它属于$W_0^{k,p}(U)$。这些函数的范数之和至多为$\delta$，所以它们的级数在$W^{k,p}(U)$中收敛。其和等于$v - u$，而$W_0^{k,p}(U)$是闭集。

*第二部分.* 如果$u$是连续的，$\zeta_j u$具有紧支集且是连续的。因此可以选取$\varepsilon_j$，使得$|w_j - \zeta_j u| \le 2^{-j} \delta$处处成立。在$\bar U_m$之外，所有含$V_j \subseteq U_m$的项都是$0$，即所有含$j \le m - 1$的项。因此$|v - u| \le \sum_{j \ge m} 2^{-j} \delta = 2^{1 - m} \delta$在$\bar U_m$之外成立。对于每一个$m$，那些距离$\partial U$足够近的$U$上的点，以及那些具有较大$|x|$的点，都位于$\bar U_m$之外。所以$|v - u| \to 0$在这些点上成立。

*第三部分.* 设$v$为第2部分中的函数，以$k = 1$为自变量，且在$\partial U$上满足$v = u$。由第2部分知$v - u$在$\bar U$上连续，因此$v$也连续。
:::

::: solution exr:esb-compute-powers
将`PowerEnergy`代入`examples/N11/sobolev`：

| $a$ | $\varepsilon = 10^{-2}$ | $\varepsilon = 10^{-4}$ | $\varepsilon = 10^{-6}$ |
| --- | --- | --- | --- |
| $0.4$ | $6.05$ | $8.46$ | $9.42$ |
| $0.5$ | $14.47$ | $28.94$ | $43.40$ |
| $0.6$ | $34.20$ | $120.10$ | $335.87$ |

对于$a = 0.4$，能量趋于$\frac{4\pi a^2}{1 - 2a} = 10.05$。对于$a = 0.5$，它等于$\pi \log \frac1\varepsilon$，并且每一步增长相同的量。对于$a = 0.6$，它按$\varepsilon^{-0.2}$增长，最终增长因子为$10^{0.4} = 2.51$。对于$a = 0.4$，缺失的部分占整体的$\varepsilon^{0.2}$，因此，占整体$1$%的部分需要$\varepsilon = 10^{-10}$。
:::

::: solution exr:esb-lean-abs
在$(-1, 0)$上我们有$|x| = -x$，在$(0, 1)$上我们有$|x| = x$。对每一段分部积分。边界项是$0$。

```lean
import Mathlib

open MeasureTheory

theorem abs_weak_deriv {φ : ℝ → ℝ} (hd : Differentiable ℝ φ)
    (hc : Continuous (deriv φ)) (hl : φ (-1) = 0) (hr : φ 1 = 0) :
    ∫ x in (-1 : ℝ)..1, |x| * deriv φ x
      = -∫ x in (-1 : ℝ)..1, (SignType.sign x : ℝ) * φ x := by
  have parts : ∀ a b : ℝ, ∫ x in a..b, x * deriv φ x
      = b * φ b - a * φ a - ∫ x in a..b, φ x := fun a b => by
    simpa using intervalIntegral.integral_mul_deriv_eq_deriv_mul
      (u := fun x => x) (u' := fun _ => 1) (fun x _ => hasDerivAt_id' x)
      (fun x _ => (hd x).hasDerivAt) (by simp) (hc.intervalIntegrable a b)
  have h0 : ∀ᵐ x : ℝ, x ≠ 0 := by simp [ae_iff]
  have hL : ∀ᵐ x : ℝ, x ∈ Set.uIoc (-1 : ℝ) 0 → x < 0 := by
    filter_upwards [h0] with x hx hm
    rw [Set.uIoc_of_le (by norm_num)] at hm
    exact lt_of_le_of_ne hm.2 hx
  have hR : ∀ x : ℝ, x ∈ Set.uIoc (0 : ℝ) 1 → 0 < x := fun x hm => by
    rw [Set.uIoc_of_le (by norm_num)] at hm
    exact hm.1
  have a1 : ∫ x in (-1 : ℝ)..0, |x| * deriv φ x = ∫ x in (-1 : ℝ)..0, φ x := by
    rw [intervalIntegral.integral_congr_ae (g := fun x => -(x * deriv φ x))
      (by filter_upwards [hL] with x hx hm; simp [abs_of_neg (hx hm)]),
      intervalIntegral.integral_neg, parts]
    simp [hl]
  have a2 : ∫ x in (0 : ℝ)..1, |x| * deriv φ x = -∫ x in (0 : ℝ)..1, φ x := by
    rw [intervalIntegral.integral_congr_ae (g := fun x => x * deriv φ x)
      (.of_forall fun x hm => by simp [abs_of_pos (hR x hm)]), parts]
    simp [hr]
  have b1 : ∀ᵐ x : ℝ, x ∈ Set.uIoc (-1 : ℝ) 0 →
      (SignType.sign x : ℝ) * φ x = -φ x := by
    filter_upwards [hL] with x hx hm
    simp [sign_neg (hx hm)]
  have b2 : ∀ᵐ x : ℝ, x ∈ Set.uIoc (0 : ℝ) 1 →
      (SignType.sign x : ℝ) * φ x = φ x :=
    .of_forall fun x hm => by simp [sign_pos (hR x hm)]
  have hφ : ∀ a b : ℝ, IntervalIntegrable φ volume a b :=
    hd.continuous.intervalIntegrable
  have hs : ∀ a b : ℝ, IntervalIntegrable
      (fun x => (SignType.sign x : ℝ) * φ x) volume a b := fun a b => by
    refine (hφ a b).mono_fun ?_ (.of_forall fun x => ?_)
    · exact ((measurable_from_top (f := fun s : SignType => (s : ℝ))).comp
        measurable_sign).aestronglyMeasurable.mul
        hd.continuous.aestronglyMeasurable
    · rcases lt_trichotomy x 0 with h | h | h <;> simp [h]
  have ha : ∀ a b : ℝ, IntervalIntegrable
      (fun x => |x| * deriv φ x) volume a b := fun a b =>
    (continuous_abs.mul hc).intervalIntegrable a b
  rw [← intervalIntegral.integral_add_adjacent_intervals
      (ha (-1) 0) (ha 0 1),
    ← intervalIntegral.integral_add_adjacent_intervals
      (hs (-1) 0) (hs 0 1),
    a1, a2, intervalIntegral.integral_congr_ae b1,
    intervalIntegral.integral_congr_ae b2, intervalIntegral.integral_neg]
  ring
```
:::
