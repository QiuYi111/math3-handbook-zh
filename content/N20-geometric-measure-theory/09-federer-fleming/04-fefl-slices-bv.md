---
title: 沿投影切片
---

第8.7节用一个函数切割电流，维数降低一。若同时用$m$个坐标，一个$m$维电流的切片就是一些点。我们证明这些点移动得很慢。

设$I = (i_1 < \dots < i_m)$，设$\pi(x) = (x_{i_1}, \dots, x_{i_m})$为坐标投影$\mathbb{R}^n \to \mathbb{R}^m$，并设$dx^I = dx^{i_1} \wedge \dots \wedge dx^{i_m}$。

::: example ex:fefl-circle-slices (圆的切片)
设$T$为逆时针方向的单位圆，且$\pi(x_1, x_2) = x_1$。对$|y| < 1$，设$s = \sqrt{1 - y^2}$。圆的下半部分向右走，上半部分向左走，所以
$$ T(\psi(x_1) \, \varphi \, dx^1) = \int_{-1}^1 \psi(y) \, \big( \varphi(y, -s) - \varphi(y, s) \big) \, dy . $$
在$y$处的切片是$[\![(y, -s)]\!] - [\![(y, s)]\!]$。当$y$接近$0$时，这两个点随$y$缓慢移动。接近$y = 1$时，它们移动得很快，速度为$\frac{|y|}{s}$。在那里，长度测度的投影具有很大的密度$\frac2s$。在图@fig:fefl-slices中，一条曲线在某些位置上方有一个点，在另一些位置上方有三个点。
:::

::: figure fig:fefl-slices {fig=n20-fefl-slices width=0.95}
（a）一条曲线，以及两个位置 $y$ 和 $y'$ 上方的点和它们的符号。（b）函数 $y \mapsto T_y(\varphi)$，其中 $\varphi$ 是在标记点附近的一个隆起。它有有界变差。
:::

## 切片作为测度

设$T$是维数为$m \ge 1$、具有紧支集的规范流。对$\varphi \in C_c^\infty(\mathbb{R}^n)$，由@eq:curr-product-rule知电流$T \llcorner \varphi$是规范流。它在$\pi$下的像是$\mathbb{R}^m$中最高维的规范流。因此由@thm:curr-top-dimension，存在函数$u_\varphi \in BV(\mathbb{R}^m)$满足
$$ \pi_\#( T \llcorner \varphi ) = [\![\mathbb{R}^m]\!] \llcorner u_\varphi , \qquad \int_{\mathbb{R}^m} \psi \, u_\varphi \, dy = T \big( (\psi \circ \pi) \, \varphi \, dx^I \big) $$ {#eq:fefl-slice-function}
对一切$\psi \in C_c^\infty(\mathbb{R}^m)$。在例子中，$u_\varphi(y)$就是切片在$\varphi$处的值。一般地，我们以此作为定义。设$\nu = \pi_\#( \lVert T \rVert + \lVert \partial T \rVert )$，它是$\mathbb{R}^m$上的有限测度。它的*极大函数*是
$$ M\nu(y) = \sup_{r > 0} \frac{\nu( \overline{B}(y, r) )}{\omega_m r^m} . $$ {#eq:fefl-maximal}

::: theorem thm:fefl-slices-bv (沿投影切片) {lean="none: Mathlib has no currents and no functions of bounded variation of several variables"}
设$T$是$\mathbb{R}^n$上维数为$m \ge 1$、具有紧支集的规范流。

1. 对几乎每个$y \in \mathbb{R}^m$，存在定义在$\operatorname{supp} T \cap \pi^{-1}(y)$上的有限带号测度$T_y$，使得对每个$\varphi \in C_c^\infty(\mathbb{R}^n)$，有 $T_y(\varphi) = u_\varphi(y)$ 对几乎每个$y$ 成立。这些$T_y$在差一个$y$的零测集的意义下唯一，并且 $\int_{\mathbb{R}^m} \mathbf{M}(T_y) \, dy \le \mathbf{M}(T)$。
2. 对$\varphi \in C_c^\infty(\mathbb{R}^n)$有$|Du_\varphi| \le \sup |\varphi| \; \pi_\# \lVert \partial T \rVert + \sup |d\varphi| \; \pi_\# \lVert T \rVert$。
3. 存在常数$c = c(m)$和零测集$N$，使得对$y, y' \notin N$以及所有满足$|\varphi| \le 1$和$\operatorname{Lip}(\varphi) \le 1$的函数$\varphi$，
$$ |T_y(\varphi) - T_{y'}(\varphi)| \le c \, |y - y'| \, \big( M\nu(y) + M\nu(y') \big) . $$ {#eq:fefl-slices-lipschitz}
:::

我们记$T_y = \langle T, \pi, y \rangle$，并称它为$T$在$y$上方的*切片*。当$m = 1$且$\pi(x) = x_i$时，对几乎每个$y$，这就是@def:curr-slice的切片$\langle T, x_i, y \rangle$。在两种情形下，函数$\psi(y)$乘以$\varphi$处切片的积分等于$T(\psi(x_i) \, \varphi \, dx^i)$，并且各$T_y$是唯一的。第3部分说明，如果像平坦范数中那样用检验函数$\varphi$来度量距离，那么每个集合$\{M\nu \le \lambda\}$上的切片都是$y$的利普希茨函数。下一个引理说明，这样的集合是大的。

::: lemma lem:fefl-maximal (极大函数) {lean="none: Mathlib has no functions of bounded variation of several variables"}

1. 设$\nu$是$\mathbb{R}^m$上的有限测度。对$\lambda > 0$，有$|\{ M\nu > \lambda \}| \le \frac{c}{\lambda} \, \nu(\mathbb{R}^m)$。
2. 设 $u \in BV(\mathbb{R}^m)$。存在一个零测集，使得对所有不在其中的 $y, y'$ 有
$$ |u(y) - u(y')| \le c \, |y - y'| \, \big( M|Du|(y) + M|Du|(y') \big) . $$ {#eq:fefl-pointwise}
:::

::: proof
1. 集合$A = \{M\nu > \lambda\}$是开集。因为在一个邻近点周围稍大一些的球，其商仍大于$\lambda$。每个$y \in A$都是一个闭球$\overline{B}$的中心，且$|\overline{B}| < \frac1\lambda \nu(\overline{B})$。这些球的半径有界。由@thm:hcov-besicovitch可知，有$2 \cdot 9^m$族互不相交的此类球覆盖$A$。在每一族中，这些球的体积之和至多为$\frac1\lambda \nu(\mathbb{R}^m)$。

2. 设$y$是$u$（@cor:hcov-lebesgue-points）的勒贝格点，且$u_{y,r}$是$u$在$B(y, r)$上的平均值。由@thm:fper-poincare
$$ |u_{y,r/2} - u_{y,r}| \le \frac{2^m}{\omega_m r^m} \int_{B(y, r)} |u - u_{y,r}| \, dx \le \frac{c \, r}{\omega_m r^m} \, |Du|(B(y, r)) \le c \, r \, M|Du|(y) . $$
半径$r, \frac r2, \frac r4, \dots$求和得$|u(y) - u_{y,r}| \le 2c \, r \, M|Du|(y)$。现在令$r = |y - y'|$。由于$B(y', r) \subset B(y, 2r)$，同样的估计给出$|u_{y',r} - u_{y,2r}| \le c \, r \, M|Du|(y)$。把三个差$u(y) - u_{y,2r}$、$u_{y,2r} - u_{y',r}$和$u_{y',r} - u(y')$相加。
:::

::: proof {of=thm:fefl-slices-bv}
*第二部分.* 由@eq:curr-product-rule得$\partial(T \llcorner \varphi) = (\partial T) \llcorner \varphi - T \llcorner d\varphi$。投影不会增大质量，由@thm:curr-top-dimension得$|Du_\varphi| = \lVert \pi_\# \partial (T \llcorner \varphi) \rVert$。结论得证。

*第一部分.* 设$g$是测度$\pi_\# \lVert T \rVert$关于勒贝格测度的导数。由@thm:hcov-differentiation知，它几乎处处有限，且$\int g \, dy \le \mathbf{M}(T)$。由@eq:fefl-slice-function和勒贝格关于点$y$的定理，$|u_\varphi(y)| \le g(y) \sup |\varphi|$几乎处处成立。设$\mathcal{C}$是$C_c^\infty(\mathbb{R}^n)$中满足以下条件的可数函数集：它是$\mathbb{Q}$上的向量空间，并在一致范数下稠密于$C_c(\mathbb{R}^n)$。我们选取其中的函数，使得每个球$B(0, k)$都包含一部分支集，这部分支集在$C_c(B(0, k))$中稠密。对几乎每一个$y$，映射$\varphi \mapsto u_\varphi(y)$在$\mathcal{C}$上关于$\mathbb{Q}$是线性的，且满足界$g(y) \sup |\varphi|$。所以它可以延拓到$C_c(\mathbb{R}^n)$，成为有符号测度$T_y$，由@thm:hcov-vector-riesz得$\mathbf{M}(T_y) \le g(y)$。

设$\varphi \in C_c^\infty(\mathbb{R}^n)$，且$\varphi_j \in \mathcal{C}$一致收敛于$\varphi$。则$\int |u_{\varphi_j} - u_\varphi| \, dy \le \sup |\varphi_j - \varphi| \; \mathbf{M}(T) \to 0$。所以存在一个子列，使$u_{\varphi_j}(y) \to u_\varphi(y)$几乎处处成立。故$u_\varphi(y) = T_y(\varphi)$几乎处处成立。$T_y$是唯一的，因为它们在$\mathcal{C}$上的值在零测集外已给定。

若$\varphi$的支集不与$\operatorname{supp} T$相交，则$u_\varphi = 0$。取可数多个$\varphi$，可知对几乎每一个$y$，$T_y$的支集包含在$\operatorname{supp} T$中。设$\zeta \in C_c^\infty(\mathbb{R}^m)$。由@eq:fefl-slice-function，对$(\zeta \circ \pi) \varphi$的函数是$\zeta u_\varphi$，所以$T_y((\zeta \circ \pi) \varphi) = \zeta(y) T_y(\varphi)$。对在一致范数下稠密的可数多个$\zeta$和$\varphi$应用这一结论。于是对几乎每一个$y$，$T_y$的支集包含在$\pi^{-1}(y)$中。

*第三部分.* 所有紧支集的光滑函数$\varphi$，满足$|\varphi| \le 1$和$\operatorname{Lip}(\varphi) \le 1$，其集合中有一个可数子集$\mathcal{L}$，在$\operatorname{supp} T$上按一致收敛稠密。对$\varphi \in \mathcal{L}$，第二部分给出$|Du_\varphi| \le \nu$。所以在一个零测集外，对$\varphi$，@eq:fefl-pointwise等于@eq:fefl-slices-lipschitz。取所有$\varphi \in \mathcal{L}$对应零测集的并集。第三部分中的任意利普希茨函数$\varphi$，都是$\mathcal{L}$中函数在$\operatorname{supp} T$上的一致极限。为此，先对它作磨光，再乘以一个从$1$到远处$0$缓慢下降的函数。乘积的利普希茨常数可以为$1 + \delta$，其中$\delta$很小，所以将它除以$1 + \delta$。式@eq:fefl-slices-lipschitz的两边都取极限。
:::

由@eq:fefl-slice-function，测度$T_I = \langle dx^I, \vec{T} \rangle \, \lVert T \rVert$满足$\int \varphi \, (\psi \circ \pi) \, dT_I = \int \psi(y) \, T_y(\varphi) \, dy$。两边作为$\varphi$的函数都是测度，所以对每个有界博雷尔函数$\varphi$，
$$ \int_{\mathbb{R}^n} \varphi \, dT_I = \int_{\mathbb{R}^m} T_y(\varphi) \, dy . $$ {#eq:fefl-slice-measure}

## 可求长电流的切片

::: proposition prop:fefl-slices-whole (可求长电流的切片是整值的。) {lean="none: Mathlib has no currents and no coarea formula"}
设$T$可求长且为正规，由$E, \theta, \tau$给出，维数为$m \ge 1$。对几乎每一个$y \in \mathbb{R}^m$，集合$E \cap \pi^{-1}(y)$是有限的，且
$$ T_y = \sum_{x \in E, \, \pi(x) = y} \operatorname{sgn} \langle dx^I, \tau(x) \rangle \, \theta(x) \, [\![x]\!] . $$ {#eq:fefl-slices-whole}
:::

::: proof
数$\langle dx^I, \tau(x) \rangle$是$\pi$在$T_xE$的一组正交基下的行列式，所以其绝对值是雅可比$J^E \pi(x)$。由@thm:rcfb-coarea，取$k = m$，
$$ T( (\psi \circ \pi) \, \varphi \, dx^I ) = \int_E (\psi \circ \pi) \, \varphi \, \operatorname{sgn} \langle dx^I, \tau \rangle \, \theta \, J^E \pi \, d\mathcal{H}^m = \int_{\mathbb{R}^m} \psi(y) \sum_{x \in E, \, \pi(x) = y} \varphi(x) \operatorname{sgn} \langle dx^I, \tau(x) \rangle \, \theta(x) \, dy . $$
用$1$代替符号并取$\varphi$，在$y$上的积分至多为$\mathbf{M}(T)$。所以对几乎每一个$y$，各$\theta(x)$之和有限，且只有有限多个$x$。结论由@thm:fefl-slices-bv第一部分的唯一性得出。
:::

我们也可以逐个坐标地切。这样可以追踪边界。

::: lemma lem:fefl-iterated (逐个坐标地切割) {lean="none: Mathlib has no currents"}
设$T$为紧支集、维数为$m \ge 2$的正规电流，并令$J = (i_1 < \dots < i_{m-1})$。对几乎每一个$y \in \mathbb{R}^{m-1}$，切片
$$ S^1 = \langle T, x_{i_1}, y_1 \rangle , \quad S^2 = \langle S^1, x_{i_2}, y_2 \rangle , \quad \dots , \quad S_y = S^{m-1} = \langle S^{m-2}, x_{i_{m-1}}, y_{m-1} \rangle $$
作为正规电流存在，且$\partial S_y = (-1)^{m-1} \, (\partial T)_y$，其中$(\partial T)_y$是$\partial T$按$J$中坐标的切片。若$T$可求长，则对几乎每一个$y_1$，$S_y$是维数为$1$的可求长电流，进而对几乎每一个$y_2$也是如此，依此类推。
:::

::: proof
由@thm:curr-slicing，正规电流的几乎每个切片都是正规的。所以对几乎每一个$y_1$，进而对几乎每一个$y_2$，依此类推，$S^k$都存在。由本定理的第一部分，每一步给出因子$-1$。所以$\partial S_y$等于$(-1)^{m-1}$乘以把$\partial T$作同样的$m - 1$次切割所得的电流。对光滑的$f$和正规的$N$，有$\int \psi(r) \langle N, f, r \rangle(\omega) \, dr = N(\psi(f) \, df \wedge \omega)$，如@prop:curr-integral-slices的证明中那样。这样用$m - 1$次。对$\partial T$，最后一步切片作用在$\varphi$上，并与$\psi_1(y_1) \cdots \psi_{m-1}(y_{m-1})$作积分，得到$\partial T( \psi_1(x_{i_1}) \cdots \psi_{m-1}(x_{i_{m-1}}) \, \varphi \, dx^J )$。由@eq:fefl-slice-function，切片$(\partial T)_y$给出相同的数。所以两者对几乎每一个$y$一致。若$T$可求长，则由@prop:curr-integral-slices，每个$S^k$也可求长。

*可测性.* 切片$\langle N, f, r \rangle$在一个形式上的值，是$N(\gamma_k(f - r) \, d\omega) - \partial N(\gamma_k(f - r) \, \omega)$当$k \to \infty$时的极限，其中$\gamma_k$连续且递减到$(-\infty, 0]$的指示函数。若$N$以博雷尔方式依赖于先前的变量，则这些数关于先前的变量是博雷尔的，关于$r$是连续的。所以最后一个切片是$y$的博雷尔函数，而富比尼定理把关于$y_1$、进而$y_2$、依此类推的正规电流及其边界的陈述，化为关于几乎每一个$y$的陈述。
:::

::: check chk:fefl-slices-bv
1. 设平面上的$a = (3, 4)$取$T = [\![0, a]\!]$。计算$T$按$x_1$和按$x_2$的切片，并对两者验证$\int \mathbf{M}(T_y) \, dy \le \mathbf{M}(T)$。
2. 设$T$为@ex:curr-spread的流。对于$\pi = x_1$和$\pi = x_2$，$T_y$分别是什么？
3. 在@ex:fefl-circle-slices中，对$\pi = x_1$，$\nu$是什么？当$y \to 1$时，$M\nu(y)$是否保持有界？
:::
