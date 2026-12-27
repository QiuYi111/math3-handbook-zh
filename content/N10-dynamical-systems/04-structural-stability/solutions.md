---
title: 答案与解法
---

## 自我检测

::: answer chk:sst-idea
1. $g(x) - f(x) = 0.1x$在$[0, 1]$上具有上确界$0.1$，其导数为$0.1$。所以$d_1(f, g) = 0.1 + 0.1 = 0.2$。
2. 是的。设$\alpha = \log 3 / \log 2$和$h(x) = \operatorname{sign}(x) |x|^\alpha$，是$\mathbb{R}$的一个同胚。则$h(2x) = 2^\alpha h(x) = 3h(x)$，所以$h \circ f = g \circ h$对$f(x) = 2x$和$g(x) = 3x$成立。不存在矛盾：$h'(0) = 0$，因此$h$在固定点$0$处不可微，且$h$不是光滑共轭。
3. 设 $\varepsilon > 0$。若 $\alpha$为有理数，则选取一个无理数 $\beta$满足 $|\alpha - \beta| < \varepsilon$；若 $\alpha$为无理数，则选取一个有理数。则 $d_1(R_\alpha, R_\beta) = |\alpha - \beta| < \varepsilon$。其中一个旋转存在周期点，另一个不存在，而共轭映射将周期点映射到周期点，因此二者不共轭。
:::

::: answer chk:sst-persistence
1. 这里 $p = 0$、$A = 2$ 和 $L = (2 - 1)^{-1} = 1$。在半径为 $r$ 的球上，$d_1(f, g) = \delta \sup |\cos x| + \delta \sup |\sin x| = \delta(1 + \sin r)$，因此 @eq:sst-move 得到 $|p_g| \le 2\delta(1 + \sin r)$。从 $0$ 出发进行一步 $\Phi$ 得到 $\Phi(0) = -L(g(0) - 0) = -\delta$。不动点满足 $x = -\delta \cos x$，所以它是 $-\delta + O(\delta^3)$；该上界约为真实距离的两倍。
2. 由于$0.2 < 0.385$，存在三个不动点，即方程$x^3 - x - 0.2 = 0$的根：$-0.879$、$-0.209$和$1.088$。最外侧两个具有$3p^2 > 1$且吸引；中间一个排斥。
3. 取$J_i$的一个端点$p_i \pm r$，且该端点在$(0, 1)$内；在$J_i$上应用中值定理和条件$|f' - 1| \ge c_1$，可得$|f(x) - x| \ge c_1 r$。当$\varepsilon \le c_1 r$时，变化量$|g(x) - f(x)| < \varepsilon$不能使这个符号改变，所以$g(x) - x$在跨越$J_i$时仍然变号，并因此有一个零点。仅靠界$\varepsilon \le c_1$，只能保证在$J_i$上的$g' - 1$远离$0$，从而至多有一个零点，却不能保证一定有一个零点。
:::

::: answer chk:sst-cat-map
1. $A(0.3, 0.9) = (1.5, 1.2)$，所以 $f_A(0.3, 0.9) = (0.5, 0.2)$。$A^{-1}(0.3, 0.9) = (-0.6, 1.5)$，所以 $f_A^{-1}(0.3, 0.9) = (0.4, 0.5)$。
2. $A^2 = \left(\begin{smallmatrix} 5 & 3 \\ 3 & 2 \end{smallmatrix}\right)$和$A^3 = \left(\begin{smallmatrix} 13 & 8 \\ 8 & 5 \end{smallmatrix}\right)$，所以$\det(A^3 - I) = 12 \cdot 4 - 8 \cdot 8 = -16$。$A^3$的迹是$18 = \lambda^3 + \lambda^{-3}$，且$18 - 2 = 16$，正如@eq:sst-cat-count所说。
3. 不对。它的唯一特征值是$1$，其模为$1$。该映射是$(x, y) \mapsto (x + y, y)$，因此$f^k(x, y) = (x + ky, y)$。一个点是周期点当且仅当$ky \in \mathbb{Z}$对某个$k \ge 1$成立，即当$y$为有理数时；$x$是任意的。
:::

::: answer chk:sst-expanding
1. 是的，升力$F(x) = 3x + 0.1 \sin 2\pi x$有$F'(x) = 3 + 0.2\pi \cos 2\pi x \ge 3 - 0.2\pi = 2.37 > 1$，和$F(x + 1) - F(x) = 3$，所以次数是$3$。
2. 这里 $c = \frac12$。轨道是 $x_0 = 0.3$，$x_1 = 0.6 + 0.12 \sin 0.6\pi = 0.7141$，和 $F(x_1) = 1.3113$，所以 $x_2 = 0.3113$。因此 $b_0 = 0$，$b_1 = 1$ 和 $b_2 = 0$，且 $h(0.3)$ 在 $[\frac14, \frac38)$中。完整值为 $h(0.3) = 0.3353$。
3. 将$x = 0$代入@eq:sst-expanding-equation得$H(0) = H(F(0)) = 2H(0)$，因此$H(0) = 0$。更一般地，若$f(p) = p$，则$h(p) = h(f(p)) = E_2(h(p))$，所以$h(p)$是$E_2$的不动点，且唯一为$0$。
:::

::: answer chk:sst-peixoto
1. $\gamma(0) = 2\arctan 1 = \frac{\pi}{2}$直线$x = 0$是$t = 0$，其中$\cosh t = 1$。因此不稳定分支在$y = 0.15 \cdot \frac{\pi}{2} = 0.236$处相交，稳定分支在$y = -0.15(\pi - \frac{\pi}{2}) = -0.236$处相交。
2. 除$0$之外的每一个轨道在两个系统中都是一个圆，且方向相同，第一个系统的周期为$2\pi$，第二个系统的周期为$\pi$。共轭保持周期，因此它们不共轭。恒等映射将第一个系统的每一个轨道映射到第二个系统的对应轨道，且方向相同，因此它们在拓扑上等价。
3. 平衡点是$(0, 0)$和$(\pm 1, 0)$，其线性化分别为$\operatorname{diag}(1, -1)$和$\operatorname{diag}(-2, -1)$。因此$(0, 0)$是一个双曲鞍点，而$(\pm 1, 0)$是双曲稳定点。由于$y = y_0 e^{-t}$，具有$y_0 \ne 0$的轨道不是闭合的，在$y = 0$上除了平衡点外没有闭合轨道。唯一的鞍点是$(0, 0)$。离开它的轨道是$0 < x < 1$和$-1 < x < 0$这两段$x$轴上的线段，它们趋向于稳定点。因此不存在鞍点连接，条件1和2成立。在正方形边界上，向量场指向内部，因为在$x = \pm 2$处$x' = \mp 6$，在$y = \pm 2$处$y' = \mp 2$。
:::

::: answer chk:sst-morse-smale
1. $\partial_x V = -2\pi \sin 2\pi x$和$\partial_y V = 0$，因此临界点构成两个圆$x = 0$和$x = \frac12$。海森矩阵是$\operatorname{diag}(-4\pi^2 \cos 2\pi x, 0)$，它是奇异的，所以它们是退化的。它们也不是孤立的。
2. 轨道是曲线 $\tan \pi y = k \tan \pi x$，而 $(\frac14, \frac14)$ 给出 $k = 1$，即对角线 $y = x$。在 $0 < x < \frac12$ 上，有 $x' = 2\pi \sin 2\pi x > 0$，因此轨道从最大值 $(0, 0)$ 开始，当 $t \to -\infty$ 时，结束于最小值 $(\frac12, \frac12)$。
3. 一条鞍连通线在每端都有一个鞍点@def:sst-saddle-connection。从源到汇的轨道位于源的开不稳定集和汇的开吸引域内。它们的交集是开集，因此附近系统仍具有这样的轨道，且没有任何因素会破坏它。
:::

::: solution exr:sst-c1-distance
1. $g - f = 0.01 \sin 10x$在$[0, 1]$上具有上确界$0.01$，其导数$0.1 \cos 10x$在$x = 0$处具有上确界$0.1$。所以$d_1(f, g) = 0.11$。
2. $g - f = \delta x^2 (1 - x)$在$\frac{4}{27}\delta$处取得最大值$x = \frac23$。其导数$\delta(2x - 3x^2)$介于$-\delta$与$x = 1$之间，在$\frac13 \delta$处为$x = \frac13$。因此$d_1(f, g) = \frac{4}{27}\delta + \delta = \frac{31}{27}\delta$。
3. 周期差为$F$和$G - k$的提升，其中$k$为整数，而$G - 1 - F = 0.05 \sin 2\pi x$给出最小值。它的上确界为$0.05$，其导数$0.1\pi \cos 2\pi x$的上确界为$0.1\pi$。所以$d_1(f, g) = 0.05 + 0.1\pi = 0.364$。
:::

::: solution exr:sst-cat-fixed
$A - I = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$，所以$(A - I)(x, y) = (x + y, x)$。如果两个坐标都是整数，则$x \in \mathbb{Z}$，所以$x = 0$在$[0, 1)$中，然后$y \in \mathbb{Z}$，所以$y = 0$。唯一的不动点是$0$，且$|\det(A - I)| = |0 - 1| = 1$，正如@lem:sst-lattice-count所述。
:::

::: solution exr:sst-cat-fifth
在坐标$(5x, 5y)$中，该映射为$(i, j) \mapsto (2i + j, i + j) \bmod 5$。从$(1, 0)$可知轨道是
$$ (1, 0), (2, 1), (0, 3), (3, 3), (4, 1), (4, 0), (3, 4), (0, 2), (2, 2), (1, 4) , $$
然后再一次到达$(1, 0)$。所以素数周期是$10$，$G_5$的$25$个点中有$10$个在这条轨道上。经过五步后，轨道到达$(\frac45, 0) = -(\frac15, 0)$。事实上$A^5 = M^{10} \equiv F_4^2 I = 9I \equiv -I$模$5$，因此$f_A^5(x) = -x$在整个$G_5$上成立。
:::

::: solution exr:sst-linear-line
1. $f'(x) = 1 + a(1 - 2x)$位于$1 - |a|$与$1 + |a|$之间，因此$f' > 0$。由$f(0) = 0$和$f(1) = 1$可知，$f$是$[0, 1]$上的单调微分同胚。其不动点满足$a x(1 - x) = 0$，因此为$0$和$1$，对应的乘子分别为$f'(0) = 1 + a$和$f'(1) = 1 - a$。
2. 两个乘子都不同于 $1$，因此两个不动点都是双曲的，且 @thm:sst-interval成立。对于 $a > 0$，有 $f(x) > x$在 $(0, 1)$上成立，因此内部的每条轨道都趋近于吸引不动点 $1$，且满足 $f'(1) = 1 - a < 1$。
3. 对于$a = 0$，$f$是恒等映射。每个点的乘子均为$1$，因此该定理不适用，恒等映射在结构上不稳定：第1部分中的映射可以任意接近它，且仅有两个不动点。
:::

::: solution exr:sst-cat-period-two
1. $A^2 - I = \left(\begin{smallmatrix} 4 & 3 \\ 3 & 1 \end{smallmatrix}\right)$，行列式为$4 - 9 = -5$。
2. 我们需要$4x + 3y \in \mathbb{Z}$和$3x + y \in \mathbb{Z}$。将第一个式子减去第二个式的三倍得到$-5x \in \mathbb{Z}$，所以$x = i/5$，然后得到$y \equiv -3x$。五个解分别是$0$、$(\frac15, \frac25)$、$(\frac25, \frac45)$、$(\frac35, \frac15)$和$(\frac45, \frac35)$。
3. $f_A(\frac15, \frac25) = (\frac45, \frac35)$和$f_A(\frac45, \frac35) = (\frac{11}{5}, \frac75) \equiv (\frac15, \frac25)$。也包括$f_A(\frac25, \frac45) = (\frac85, \frac65) \equiv (\frac35, \frac15)$和$f_A(\frac35, \frac15) = (\frac75, \frac45) \equiv (\frac25, \frac45)$。四个点中没有一个是固定的，因为$0$是唯一的不动点（@exr:sst-cat-fixed），所以它们构成两个周期为$2$的轨道。
:::

::: solution exr:sst-cubic
1. $g_\varepsilon - f = -\varepsilon x$在$[-1, 1]$上具有上确界$|\varepsilon|$，其导数为$-\varepsilon$。所以$d_1(f, g_\varepsilon) = 2|\varepsilon|$。
2. 固定点满足$x^3 = \varepsilon x$，因此它们是$0$和$\pm\sqrt\varepsilon$。由于$g_\varepsilon'(x) = 1 + 3x^2 - \varepsilon$，乘子为$g_\varepsilon'(0) = 1 - \varepsilon \in (0, 1)$和$g_\varepsilon'(\pm\sqrt\varepsilon) = 1 + 2\varepsilon > 1$。这三个点都是双曲点；$0$吸引，$\pm\sqrt\varepsilon$排斥。
3. 对于$\varepsilon < 0$，方程$x(x^2 - \varepsilon) = 0$仅有根$0$，因为$x^2 - \varepsilon > 0$。因此，映射$g_\varepsilon$任意接近$f$，在$\varepsilon < 0$时有一个固定点接近$0$，而在半径大于$\sqrt\varepsilon$的$0$附近的每一个球内，有三个固定点存在于$\varepsilon > 0$中。无论选择$r$和$\varepsilon$在@thm:sst-persistence中的何种值，都无法使每个映射在该球内恰好有一个固定点。靠近非超几何固定点的固定点个数是不稳定的。
:::

::: solution exr:sst-pendulum-connection
1. 沿解，$\frac{d}{dt} E = y y' + \sin x \cdot x' = y(-\sin x) + y \sin x = 0$ 对于 $\varepsilon = 0$。鞍点 $(\pm\pi, 0)$ 具有 $E = 1$，而 $E = 1$ 意味着 $y^2 = 2(1 + \cos x) = 4\cos^2(x/2)$。在 $-\pi < x < \pi$ 上，水平集由两条曲线 $y = \pm 2\cos(x/2)$ 组成，其中不含平衡点，因此每条都是轨道。在上曲线 $x' = y > 0$ 上，所以 $x$ 从 $-\pi$ 增加到 $\pi$：轨道从 $(-\pi, 0)$ 到 $(\pi, 0)$。在下曲线则反向运行。两者均为鞍点连接。
2. $\frac{d}{dt} E = y(-\sin x - \varepsilon y) + y \sin x = -\varepsilon y^2$。沿着不是平衡点的轨道，$y$只在孤立时刻消失，因为$y \equiv 0$在一个区间上迫使$\sin x = 0$。所以$E$严格递减。从$(-\pi, 0)$到$(\pi, 0)$的轨道两端都会有$E \to 1$，这是不可能的；返回的轨道也是如此。
3. 不。在区域 $[-\pi, \pi] \times [-2, 2]$ 内，阻尼场与无阻尼场在 $d_1 \le 3\varepsilon$ 范围内接近，它们没有鞍结，等价映射将鞍结映射到鞍结。在 $0$ 处的中心也发生断裂，如 @prop:sst-center 所示。
:::

::: solution exr:sst-doubling-first-order
1. 共轭方程是 $F_\varepsilon(x) + u_\varepsilon(F_\varepsilon(x)) = 2x + 2u_\varepsilon(x)$。将 $u_\varepsilon = \varepsilon u_1 + O(\varepsilon^2)$ 和 $F_\varepsilon(x) = 2x + O(\varepsilon)$ 代入，并比较阶数为 $\varepsilon$ 的项，得到 $\sin 2\pi x + u_1(2x) = 2u_1(x)$。这是一个形式计算：它假设了 $u_1(F_\varepsilon(x)) = u_1(2x) + o(1)$，而这一假设成立，因为 $u_1$ 是连续的。
2. 各项有界$2^{-k-1}$，所以级数由魏尔斯特拉斯判别法一致收敛，且$u_1$连续且周期性。然后
$$ 2u_1(x) - u_1(2x) = \sum_{k \ge 0} 2^{-k} \sin(2^{k+1}\pi x) - \sum_{k \ge 0} 2^{-k-1} \sin(2^{k+2}\pi x) = \sin 2\pi x , $$
第二个和是第一个和去掉其项$k = 0$。解在$P$中是唯一的，因为该方程是压缩映射$u \mapsto \frac12(\sin 2\pi x + u(2x))$的不动点方程。
3. $0.12 \cdot 0.665 = 0.080$与真正的$0.0635$相反。值$\varepsilon = 0.12$并不小，高阶项使一阶值大约降低$20$个百分点。项$k$在$u_1$中的导数对每一个$k$而言大小为$\pi$，因此导数级数发散。这是$h - x$在@fig:sst-expanding中的粗糙性。
:::

::: solution exr:sst-gradient-torus
1. $\nabla V = (-2\pi \sin 2\pi x, \, -4\pi \sin 4\pi y)$在$x \in \{0, \frac12\}$和$y \in \{0, \frac14, \frac12, \frac34\}$处消失。Hessian为$\operatorname{diag}(-4\pi^2 \cos 2\pi x, \, -16\pi^2 \cos 4\pi y)$。极大值点为$(0, 0)$和$(0, \frac12)$，对应$V = 2$；极小值点为$(\frac12, \frac14)$和$(\frac12, \frac34)$，对应$V = -2$；鞍点为$(\frac12, 0)$、$(\frac12, \frac12)$、$(0, \frac14)$和$(0, \frac34)$，对应$V = 0$。所有八个临界点均为非退化的。
2. 流动由$x' = 2\pi \sin 2\pi x$、$y' = 4\pi \sin 4\pi y$给出，经过临界点的圆$x = \text{const}$和$y = \text{const}$是不变的。在$(\frac12, 0)$和$(\frac12, \frac12)$处，$x$方向收缩，$y$方向扩张。它们的不稳定流形是$x = \frac12$上终止于两侧极小值点的线段；它们的稳定流形是圆$y = 0$和$y = \frac12$去掉极大值点后的部分。在$(0, \frac14)$和$(0, \frac34)$处，情况正好相反：不稳定流形是圆$y = \frac14$和$y = \frac34$去掉极小值点后的部分，稳定流形是$x = 0$上两极大值点之间的线段。
3. 临界点是非退化的，且没有周期轨道，因此满足条件1。鞍点的不稳定流形位于$x = \frac12$或$y = \frac14, \frac34$上，鞍点的稳定流形位于$y = 0, \frac12$或$x = 0$上。这些直线只在鞍点处相交，所以一个鞍点的不稳定流形与另一个鞍点的稳定流形没有交点。其他交点要么落在极小值的开吸引域上，要么落在极大值的开不稳定集上，且都是横截相交。因此，这个流是Morse-Smale流。
:::

::: solution exr:sst-persistence-family
1. $D_x f_\mu(p) - 1 = 0.2(1 - 3p^2)$和$\partial_\mu f_\mu = 0.2$，所以@eq:sst-branch得出$p'(\mu) = -0.2/(0.2(1 - 3p^2)) = 1/(3p^2 - 1)$。对$\mu = p^3 - p$求导得到$1 = (3p^2 - 1)p'$，结果相同。
2. $f_0'(1) = 0.6$，所以 $L = -2.5$。从 $f_0$ 到 $f_{0.01}$ 的变化是常数 $0.002$，所以 $d_1 = 0.002$，而 @eq:sst-move 得到 $|p_g - 1| \le 2 \cdot 2.5 \cdot 0.002 = 0.01$。证明中的常数是 $\eta = 0.1$、$r = 0.08$ 和 $\varepsilon = 0.016$，因此定理成立。线性估计是 $p'(0) \cdot 0.01 = 0.005$，真正的不动点是 $1.00496$。
3. $f_\mu'(p) = 1.2 - 0.6p^2$ 比 $1$ 小当且仅当 $p^2 > \frac13$，比 $-1$ 大当且仅当 $p^2 < \frac{11}{3}$。
:::

::: solution exr:sst-periodic-persistence
1. 由链式法则，$D(g^k)(x) = Dg(g^{k-1}(x)) \cdots Dg(x)$，$f$也类似。设$K_j = f^j(K)$，设$W$是$K_0 \cup \cdots \cup K_{k-1}$在$U$中的紧邻域。对$j$归纳，可得：当$d_1(f, g) \to 0$在$W$上成立时，$g^j \to f^j$在$K$上一致成立。因为若$g^j(x)$接近$f^j(x)$，则$g^{j+1}(x) - f^{j+1}(x) = (g - f)(g^j(x)) + f(g^j(x)) - f(f^j(x))$，而由$f$在$W$上的一致连续性，两项都很小。同理，由$Df$在$W$上的一致连续性可知，每个因子$Dg(g^j(x))$都接近$Df(f^j(x))$，而$k$个有界因子的乘积连续地依赖于这些因子。
2. 将@thm:sst-persistence应用于$f^k$及其双曲不动点$p$。当$g$在轨道附近足够接近$f$时，第1部分使$d_1(f^k, g^k)$在$p$附近的一个球内很小，因此$g^k$在这个球内有唯一的不动点$q$，且它是双曲的。当$j < k$时，点$g^j(q)$接近互不相同的点$f^j(p)$，所以这些点互不相同，$q$的素周期为$k$。
:::

::: solution exr:sst-homoclinic-dense
1. $a(m) e_u = m - b(m) e_s$，模$\mathbb{Z}^2$后是稳定直线上的点$-b(m) e_s$。同时位于两条直线上的点，其正向轨道和反向轨道都趋向$0$，所以是同宿点，除非它是$0$。由于不稳定直线的斜率是无理数，它只在$0$处与$\mathbb{Z}^2$相交，因此当$m \ne 0$时，有$a(m) e_u \ne 0$∈$T^2$。
2. 由$m_1 = a + b$和$m_2 = as - b/s$得到$a(m) = (m_1 + s m_2)/(1 + s^2)$，所以$\alpha = 1/(1 + s^2)$且$\beta = s/(1 + s^2)$，其中$\alpha/\beta = 1/s$是无理数。数$m_1 + s m_2$在$\mathbb{R}$中稠密：对任意$t$，由@thm:orb-irrational-rotation选取$m_2$，使$s m_2 \bmod 1$与$t \bmod 1$只差$\varepsilon$以内，再选$m_1$来确定整数部分。因此$a(m)$是稠密的。
3. 映射$t \mapsto t e_u$从$\mathbb{R}$到$T^2$连续，所以它把稠密集$\{a(m)\}$映成直线之像的一个稠密子集。由@prop:sst-cat-dense-lines，这个像在$T^2$中稠密。因此，同宿点在$T^2$中稠密。
:::

::: solution exr:sst-expanding-reversing
1. 现在$F(x + 1) = F(x) + d$且$d \le -2$，而$S(u)(x) = (F(x) - dx + u(F(x)))/d$和前面一样把$P$映射到$P$内。因为$\lVert S(u) - S(v) \rVert_\infty \le \lVert u - v \rVert_\infty / |d|$，它是压缩映射。
2. $F^n$在偶数$n$时递增，在奇数$n$时递减，$d^n$也是如此。因此$H_n = F^n/d^n$在每一个$n$上递增，且$H_n(x + 1) = (F^n(x) + d^n)/d^n = H_n(x) + 1$。@thm:sst-expanding的其余证明不变。$H$是非减函数。若它在$[x, y]$上为常数，则它在$F^n$的像区间上也为常数，该区间长度至少为$\mu^n(y - x)$。所以$H$是$H \circ F = d H$上的同胚。
3. 由于$F$从$F(0) = 0$递减，恰有一个$c \in (0, 1)$满足$F(c) = -1$。于是$H(c) = H(-1)/(-2) = (H(0) - 1)/(-2) = \frac12$。所以两条弧是$[0, c)$和$[c, 1)$，而$h$分别把它们映到$[0, \frac12)$和$[\frac12, 1)$上，这两条弧被$E_{-2}$映到圆上。
:::

::: solution exr:sst-upright-torus
1. $\partial_\theta V = (R + r\cos\varphi)\cos\theta$且$\partial_\varphi V = -r \sin\varphi \sin\theta$。因为$R + r\cos\varphi > 0$，临界点满足$\theta = \pm\frac\pi2$，进而$\sin\varphi = 0$。四个临界点分别是：极大点$(\frac\pi2, 0)$，$V = R + r$；鞍点$(\frac\pi2, \pi)$，$V = R - r$；鞍点$(-\frac\pi2, \pi)$，$V = -(R - r)$；以及极小点$(-\frac\pi2, 0)$，$V = -(R + r)$。在每个临界点，混合偏导数为零，黑塞矩阵为$\operatorname{diag}(-(R + r\cos\varphi)\sin\theta, \, -r\cos\varphi\sin\theta)$，其符号依次为$(-, -)$、$(-, +)$、$(+, -)$和$(+, +)$。
2. $\varphi' = r\sin\varphi\sin\theta$在$\varphi = \pi$上为零，因此圆是不变的，在其上$\theta' = -(R - r)\cos\theta$。在$-\frac\pi2 < \theta < \frac\pi2$上，$\theta$从$\frac\pi2$减少到$-\frac\pi2$；在$\frac\pi2 < \theta < \frac{3\pi}2$上，它从$\frac\pi2$增加到$\frac{3\pi}2$，即$-\frac\pi2$。因此，该圆由两个鞍点和两条从上鞍点到下鞍点的轨道组成，均为鞍点连接。
3. $\partial_\theta V_\delta = \partial_\theta V$，所以再次有$\theta = \pm\frac\pi2$，然后$\partial_\varphi V_\delta = \mp r\sin\varphi + \delta\cos\varphi = 0$，于是$\tan\varphi = \pm\delta/r$。对每个符号，这在$\varphi$中都有两个解：共有四个临界点，都靠近原来的临界点；当$\delta$很小时它们非退化，因为黑塞矩阵变化了$O(\delta)$。但$\varphi' = -\partial_\varphi V_\delta = \delta$在$\varphi = \pi$处，所以该圆不再不变。鞍点移到上侧的$\varphi = \pi + \arctan(\delta/r)$和下侧的$\varphi = \pi - \arctan(\delta/r)$。数值上，当$R = 2$、$r = 1$和$\delta = 0.1$时，上鞍点不稳定流形的两个分支都趋向极小点，并且到下鞍点的距离不小于$0.78$。
:::

::: solution exr:sst-anosov
1. 闭流形上的微分同胚$f$称为U-系统，如果每一点的切空间都能连续地分解为$E^s_x \oplus E^u_x$，且在$Df$下不变，使得对某个$\lambda < 1$，$\lVert Df^n v \rVert \le C\lambda^n \lVert v \rVert$在$E^s$上成立，$\lVert Df^{-n} v \rVert \le C\lambda^n \lVert v \rVert$在$E^u$上成立。对流的分解多出第三个直和项，即向量场的方向。对猫映射，$E^s_x$和$E^u_x$是每一点处分别过$e_s$和$e_u$的直线，且$C = 1$，$\lambda = (3 - \sqrt5)/2$。
2. 他证明：闭黎曼流形若截面曲率全为负，则其测地流是一个U-系统。负曲率使与测地线正交的雅可比场呈指数增长或衰减，它们给出稳定方向和不稳定方向。
3. 在@thm:sst-cat-map的证明中，扰动是平面上的$\mathbb{Z}^2$-周期映射，周期性使它们有界，并把它们放进同一个带有上确界范数的巴拿赫空间。一般的闭流形不能用线性空间覆盖。阿诺索夫沿着轨道使用连续截面，通过指数映射在局部坐标卡中表示它们，而流形的紧致性给出了周期情形下由周期性得到的统一界。分解的连续性以及统一常数$C$和$\lambda$，取代了$A$的固定特征直线。他还证明了这些测地流是遍历的，推广了霍夫在曲面上的工作。读者应对照专著核对精确的陈述。
:::

::: solution exr:sst-peixoto-paper
1. 紧致可定向曲面上的一个$C^1$向量场是结构稳定的，当且仅当三个条件成立。它有有限个奇点和有限条闭轨，且所有闭轨都是通有的（双曲的）。没有轨道连接两个鞍点，并且每条轨道的$\alpha$-极限集和$\omega$-极限集都是奇点或闭轨。这就是@thm:sst-peixoto，只是把条件3用极限集来表述。
2. 他在向量场空间上使用$C^1$拓扑：若两个向量场本身及其一阶导数都一致接近，就称这两个向量场接近。这是@def:sst-c1-distance的$C^1$距离所给出的拓扑，在坐标卡中理解。
3. 鞍点连接可以通过在场的一个连接点附近的小盒子里对场作微小旋转来消除。这个旋转使不稳定分界轨移到稳定分界轨的一侧，就像$\varepsilon$在@prop:sst-saddle-connection中的情形，而且不会产生新的连接。读者应查阅该论文核对细节。
:::

::: solution exr:sst-compute-periods
1. 包中的函数`GridPeriod`、`Order`和`Pisano`结果一致，且当$3 \le N \le 200$时周期等于$\pi(N)/2$，其中$\pi(N)$在$N \ge 3$中为偶数。最大周期是$300$，出现在$N = 150$；周期只在$N = 10$和$N = 50$处等于$3N$。
2. 由于$F_{m+1} = F_m + F_{m-1} \equiv F_{m-1}$，卡西尼恒等式给出$F_{m-1}^2 \equiv (-1)^m$模$F_m$。于是$M^m = \left(\begin{smallmatrix} F_{m+1} & F_m \\ F_m & F_{m-1} \end{smallmatrix}\right) \equiv F_{m-1} I$，且$A^m = M^{2m} \equiv F_{m-1}^2 I \equiv (-1)^m I$。当$m$为偶数时，这等于$I$，因此周期整除$m$；当$m$为奇数时，$A^{2m} \equiv I$，因此周期整除$2m$。
3. $F_{10} = 55$得到$10$，$F_{11} = 89$得到$22$，$F_{12} = 144$得到$12$，$F_{13} = 233$得到$26$，且$F_{14} = 377$得到$14$。在每种情况下，周期都是$m$或$2m$本身。
:::

::: solution exr:sst-lean
对于写成`!![a, b; c, d]`的矩阵，引理`Matrix.det_fin_two_of`计算其行列式。引理`Matrix.mul_fin_two`将两个这样的矩阵相乘，`Matrix.one_fin_two`将单位矩阵写成相同形式。`norm_num`完成算术运算，两个显式矩阵的差则逐项计算。下面的文件在 Mathlib 中编译，且只使用所示的窄导入。

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.LinearAlgebra.Matrix.Notation
import Mathlib.Tactic.FinCases
import Mathlib.Tactic.NormNum

/-- The matrix of the cat map. -/
def catA : Matrix (Fin 2) (Fin 2) ℤ := !![2, 1; 1, 1]

/-- The cat map preserves area: det A = 1. -/
theorem catA_det : catA.det = 1 := by
  rw [catA, Matrix.det_fin_two_of]
  norm_num

/-- A² = [[5, 3], [3, 2]]. -/
theorem catA_sq : catA * catA = !![5, 3; 3, 2] := by
  rw [catA, Matrix.mul_fin_two]
  norm_num

/-- det(A² - I) = -5, so f_A has five points of period dividing 2. -/
theorem catA_sq_sub_one_det : (catA * catA - 1).det = -5 := by
  rw [catA_sq, Matrix.one_fin_two]
  have : (!![5, 3; 3, 2] - !![1, 0; 0, 1] : Matrix (Fin 2) (Fin 2) ℤ) = !![4, 3; 3, 1] := by
    ext i j
    fin_cases i <;> fin_cases j <;> rfl
  rw [this, Matrix.det_fin_two_of]
  norm_num
```
:::
