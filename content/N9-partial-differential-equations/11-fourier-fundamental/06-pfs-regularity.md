---
title: 光滑解
---

## 当每一个解都是光滑的

魏尔引理（@thm:plp-weyl）指出：局部可积函数若在弱意义下满足$\Delta u = 0$，则它是光滑的。波动方程$u_{tt} = u_{xx}$对每个局部可积的$F$都有弱解$F(x - t)$，带上它的所有间断。基本解则说明了二者的差别。

::: definition def:pfs-hypoelliptic (（超椭圆算子） {lean="none: Mathlib 有分布但没有算子 P(D") on distributions with constant coefficients and no notion of a smooth distribution"}
算子$P(\partial)$在$\mathbb{R}^n$上是**超椭圆算子**，如果满足以下条件：设$U \subseteq \mathbb{R}^n$为开集且$u \in \mathcal{D}'(U)$成立。若$P(\partial)u$是定义在$U$上的光滑函数，则$u$是定义在$U$上的光滑函数。
:::

::: theorem thm:pfs-hypoelliptic (一个光滑的基本解会使所有解都光滑。) {lean="none: Mathlib has no hypoelliptic operators and no convolution of distributions"}
假设 $P(\partial)$ 有一个在 $\mathbb{R}^n \setminus \{ 0 \}$ 上光滑的 fundamental solution $E$，那么 $P(\partial)$ 是 hypoelliptic 的。

反之，若$P(\partial)$是超椭圆算子，则它的每个基本解在$\mathbb{R}^n \setminus \{ 0 \}$上都是光滑的。
:::

::: proof
逆命题是$U = \mathbb{R}^n \setminus \{ 0 \}$时的定义，其中$P(\partial)E = 0$。

先证第一个命题。设$u \in \mathcal{D}'(U)$，$P(\partial)u = f$，其中$f \in C^\infty(U)$。固定$x_0 \in U$。我们把$E$在$0$附近截断为分布$Q$，它满足方程，只差一个光滑的误差项；并在$x_0$附近把$u$写成两部分之和。

*第1步：截断$E$。* 选取$\rho > 0$，使得以$x_0$为中心、半径为$3\rho$的闭球包含在$U$内。令$\theta \in C_c^\infty(\mathbb{R}^n)$在$|x| \le \frac\rho2$时取$1$，在$|x| \ge \rho$时取$0$，并令$Q = \theta E$。由乘积法则，$P(\partial)Q - \theta P(\partial)E$是若干项之和，其中每一项都含有$\theta$的至少$1$阶导数。这些导数在$|x| < \frac\rho2$时以及在$|x| > \rho$时都等于$0$，而$E$在两者之间是光滑的。由于$\theta\delta = \delta$，
$$ P(\partial)Q = \delta - R , \qquad R \in C_c^\infty(\mathbb{R}^n) , \quad R(x) = 0 \text{ for } |x| \ge \rho . $$ {#eq:pfs-parametrix}

*步骤2：检验 $u$.* 设 $\varphi$为在开球 $B(x_0, \rho)$内具有支撑的测试函数。令 $\psi(y) = \langle Q, \varphi(y + \cdot) \rangle$和 $\varphi_R(y) = \int R(z) \varphi(y + z) \, dz$。由 @lem:pfs-testing可知，$\psi$是光滑的且满足 $P(-\partial)\psi = \varphi - \varphi_R$。函数 $\psi$和 $\varphi_R$的支撑位于以 $x_0$为中心、半径为 $2\rho$的闭球 $B$内。因此它们都是 $U$上的测试函数，且满足 $\langle u, \varphi \rangle = \langle u, P(-\partial)\psi \rangle + \langle u, \varphi_R \rangle = \langle f, \psi \rangle + \langle u, \varphi_R \rangle$。

*第3步：把运算从$\varphi$移开。* 设$\chi \in C_c^\infty(U)$在$B$的某个邻域上等于$1$。则$f_1 = \chi f \in C_c^\infty(\mathbb{R}^n)$，且$u_1 = \chi u$是$\mathbb{R}^n$上具有紧支集的分布。在第2步中，可以把$f$换成$f_1$，把$u$换成$u_1$。$Q$和$u_1$都有紧支集，因此是缓增的。对于缓增的$T$和$g, \varphi \in C_c^\infty(\mathbb{R}^n)$，@prop:tdis-convolution-smooth表明$T * g$是光滑函数，且满足$\int (T * g) \, \varphi \, dx = \langle T, \tilde g * \varphi \rangle$。这里$\tilde g(z) = g(-z)$，所以$(\tilde g * \varphi)(y) = \int g(z) \varphi(y + z) \, dz$。取$T = u_1$和$g = R$，得到$\langle u, \varphi_R \rangle = \int (u_1 * R) \varphi \, dx$。取$T = Q$和$g = f_1$，得到
$$ \langle f, \psi \rangle = \int f_1(y) \langle Q, \varphi(y + \cdot) \rangle \, dy = \Big\langle Q, \int f_1(y) \varphi(y + \cdot) \, dy \Big\rangle = \int (Q * f_1) \, \varphi \, dx . $$
中间这一步交换，对$Q$的反射分布来说是同一个命题。

*第4步：完成证明。* 在球$B(x_0, \rho)$上我们得到$u = Q * f_1 + u_1 * R$。两项都是光滑函数。由于$x_0 \in U$是任意的，且这些函数在球相交处一致，所以$u$是$U$上的光滑函数。
:::

满足@eq:pfs-parametrix的分布$Q$称为*参数化子*。它在相差一个光滑项的意义下是算子的逆。

## 三个算子

*拉普拉斯算子。* 当$n \ge 2$时，函数$\Phi$在$0$之外光滑。因此$\Delta$是超椭圆算子。特别地，$U$上的分布$u$若满足$\Delta u = 0$，就是调和函数。这又是魏尔引理，现在对所有分布都成立。

*热算子。* 函数$E$关于@eq:pfs-heat在$t \ne 0$时是光滑的。在点$(x_0, 0)$附近，若$x_0 \ne 0$，则对于小的$t > 0$，$K_t(x)$的每个导数在$Ct^{-N} e^{-|x|^2/(4t)}$以下，其中$C$和$N$为某个常数。当$t \to 0$时，这趋于$0$，且对$|x| \ge \frac{|x_0|}{2}$一致成立。因此，$E$的所有导数连续地延拓到$0$，且$E$在原点外是光滑的。在$\mathbb{R}^n \times \mathbb{R}$的任一开集上满足热方程的每个分布都是该开集上的光滑函数。

*波算子。* $W$的支集包含曲面$|x| = t$，而$W$在该处不光滑。由@thm:pfs-hypoelliptic的逆命题可知，$\Box$不是亚椭圆的。

::: example ex:pfs-cauchy-riemann (柯西-黎曼算子)
设$L = \partial_x + i\partial_y$在$\mathbb{R}^2$上成立。类$C^1$的函数$u$满足$Lu = 0$当且仅当它在$z = x + iy$中全纯。我们有$L(\partial_x - i\partial_y) = \Delta$，且由@thm:lcvx-fundamental-laplace得$\Delta\big( \frac{1}{2\pi} \log|z| \big) = \delta$。于是$E = (\partial_x - i\partial_y) \, \frac{1}{2\pi} \log|z| = \frac{x - iy}{2\pi(x^2 + y^2)} = \frac{1}{2\pi(x + iy)}$满足$LE = \delta$。这些导数是该函数的导数，如第4章所述，因为$\log|z|$及其一阶导数局部可积。$E$在远离$0$处是光滑的。所以$L$是亚椭圆的，且每个满足柯西-黎曼方程的分布都是全纯函数。传输算子$\partial_x + \partial_y$的阶数相同，但不是亚椭圆的：每个只依赖于$x - y$的函数都是解。
:::

::: check chk:pfs-regularity
1. $\frac{d^2}{dx^2} + 1$在$\mathbb{R}$上是否为亚椭圆？看$H(x) \sin x$。
2. 设$n = 3$且$k > 0$。在开集上满足$\Delta u + k^2 u = 0$的每个分布都是光滑函数吗？
3. 函数$u = 1$对$t > 0$、$u = 0$对$t < 0$满足$u_t = \Delta u$，其中$t \ne 0$。这与定理矛盾吗？
:::
