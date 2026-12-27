---
title: 答案与解法
---

## 检查题的答案

::: answer chk:eei-opening
1. 一点也不。如果$u(x)$是一根弦的本征函数，那么$u(1 - x)$是另一根弦的本征函数，具有相同的$\lambda$。
2. 靠近$x = \frac12$的质量。那里弦的振动最明显，靠近$x = 0$处几乎不动。
3. 乘以$u$并积分，得$\int_U A \nabla u \cdot \nabla u \, dx = \lambda \int_U \rho u^2 \, dx$。左端为正，因为在$\partial U$上$u = 0$，且$u \ne 0$。
:::

::: answer chk:eei-symmetric
1. 关键的一步是$T$自伴、$a$是内积。完备性和极小-极大公式都依赖于此。
2. 由@eq:eei-two-sided和@cor:eei-monotone的第2部分，对$\rho = 1$有$\frac{1}{100} \lambda_1^0 \le \lambda_1 \le \lambda_1^0$，其中取值为$\lambda_1^0$。对单位圆盘，这两个值是$0.0578$和$5.783$。
3. 当$\rho$增大时，负的商也会增大。在$(0, 1)$上考虑$-u'' - 20u = \lambda \rho u$，有$\lambda_1 = \frac{\pi^2 - 20}{\rho}$。这就是$\rho = 1$情形下的$-10.13$，以及$\rho = 2$情形下的$-5.07$。
4. 是的，它们是正弦函数乘积的有限和。因此，光滑数据足以保证特征函数的光滑性，但并非必要条件。
:::

::: answer chk:eei-neumann
1. 若$\mu = 0$，取测试函数$u$，得$\nabla u = 0$；又因$U$连通，$u$为常数。所以$0$是简单特征值。对两个圆盘，每个圆盘上为常数的函数构成的空间维数为$2$，且$\mu_2 = 0$。
2. 取 $v = 1$ 代入 @eq:eei-neumann-weak：$0 = \mu_k \int_U \psi_k \, dx$，以及 $\mu_k > 0$。
3. $\mu_2 = \pi^2 / a^2 > \pi^2$这并不矛盾。对这个较小的集合，值上升；对另一个集合，值下降，所以不存在统一的规律。
4. $H_0^1(U) \subset H^1(U)$，且商相同。因此$\mu_k$的最小值是在更多空间$E$上取的。
:::

::: answer chk:eei-principal
1. 又是$\pi^2 + 4$。映射$x \mapsto 1 - x$改变$u'$和$b$的符号，漂移把墨水推向另一侧壁。
2. 在关于因子过大的断言中，它排除了$u_R$是$S$自身的不动点。若没有这一点，我们就不能断言$\lVert u_R \rVert = R$。
3. $\lambda_1$变为$\lambda_1 + \beta$，$\varphi_1$保持不变。
4. 由@thm:eei-principal第3部分，$0$不是特征值。所以@cor:esc-fredholm恰好给出一个解。若$f \ge 0$，则在$\partial U$上$L(-u) \le 0$且$-u = 0$，再由@thm:eei-maximum得$-u \le 0$。
5. 不对。对于对称算子$w = \varphi_2$，在这所有点上都有$\frac{Lw}{w} = \lambda_2 > \lambda_1$。
:::

::: answer chk:eei-nodal
1. $u_t = 2 \sin x \sin y \, (\cos y + t \cos x)$。当$|t| \le 1$时，节点集是$y = \arccos(-t \cos x)$在$0 < x < \pi$上的图像，把正方形分成两部分。当$|t| > 1$时，它是$y$轴上的图像。
2. 特征值是$8$，列表$2, 5, 5, 8$给出$k = 4$。这里柯朗界可以取到。
3. 由@eq:eei-piece，函数$u \mathbf{1}_N$的商为$\lambda$。我们需要它属于$H_0^1(N)$。取$u > 0$满足$N$，令$v = (u - \varepsilon)_+ \mathbf{1}_N$并令$\zeta_j \in C_c^\infty(U)$在$H^1(U)$中收敛到$u$。函数$\min(v, (\zeta_j)_+)$在$N$内具有紧支集。它们在$H^1$中有界，并在$L^2$中收敛到$v$。因此$v$是$H_0^1(N)$中的弱极限；当$\varepsilon \to 0$时，我们得到$u \mathbf{1}_N \in H_0^1(N)$。
4. 在最后一步。函数$w$可以在一个圆盘上取$0$，而在另一个圆盘上不取。
:::

::: answer chk:eei-shape
1. $\varphi'(l)^2 = \frac{2\pi^2}{l^3}$，且$V \cdot \nu$在右端为$l$，在左端为$0$。公式给出$-\frac{2\pi^2}{l^2}$。这是$\frac{\pi^2}{l^2 (1 + t)^2}$在$t = 0$处的导数。
2. $\varphi = 2 \sin \pi x \sin \pi y$在边$x = 1$上有$\partial_x \varphi = -2\pi \sin \pi y$。平方的积分是$2\pi^2$。所以速率是$-2\pi^2$，而给定函数在$0$处的导数与之相同。
3. 这一变化可以把二重特征值分裂成两个平滑依赖于$t$的值，它们在$t = 0$处交叉。函数$\lambda_2(U_t)$是较小者，它在那里可能出现角点。
4. $C_1 = 1$，所以$\lambda_1 \ge \frac{1}{|U|^2}$。对于区间，真值是$\frac{\pi^2}{|U|^2}$。
:::

::: answer chk:eei-ground-state
1. 有多个地方需要修改。$\alpha = m^{1/(p-2)}$需要$p \ne 2$。在第3部分，因子$\frac12 - \frac1p$必须为正，并且$\lVert w \rVert_{L^p}^{p-2} \ge m$只有在$p > 2$时才是$\lVert w \rVert_{L^p}$的下界。在@eq:eei-ladder中，到$x_*$的距离增大，因为$p - 1 > 1$；但当$p \le 2$时，数值也会下降。
2. $R^{-2/(p-2)} \, u(x/R)$。区域越大，解越小。
3. 左边的因式是$\frac14 + \frac12 = \frac34$。对$\frac12 u'^2 + \frac14 u^4 = \frac14 M^4$在$U$上积分，并使用$\int u'^2 = \int u^4$：得到$\frac34 \int u^4 = \frac14 M^4$。在两端都有$u'^2 = \frac12 M^4$和$x \cdot \nu = \frac12$，因此右边也是$\frac14 M^4$。
4. 两次分部积分得到 $\lambda_1 \int_U u \varphi_1 \, dx = \mu \int_U u \varphi_1 \, dx + \int_U u^{p-1} \varphi_1 \, dx$。最后一个积分是正的，所以 $\lambda_1 > \mu$。
:::

::: answer chk:eei-stable
1. $u = 0$不稳定：$f'(0) = 1$，并且在大球中，$-\Delta$的第一个特征值小于$1$。$u = 1$是稳定的，因为$f'(1) = -2 < 0$。
2. 条件是$\frac{\pi^2}{l^2} \ge 1$，所以$l \le \pi$。
3. 取$v = g' = \frac{1}{\sqrt2} (1 - g^2) > 0$。方程的导数是$-v'' = f'(g) \, v$。
4. 我们除以$\varphi = u_y$，引理需要$\varphi > 0$。之后我们再次用它来处理$g' > 0$，使得极限$g_-$和$g_+$存在且不同。
:::

::: answer chk:eei-computing
1. 有一个未知数，矩阵是$(8)$。所以$\lambda_1 = 8$。只有一个分量的向量只有一个商，这个商既是最大值，也是最小值。
2. 所有向量都保持为正，并且由@exr:eei-perron可知，只有特征值$\lambda_1$有正特征向量。
3. 每对相邻元素仅在程序访问其中第二个元素时进行一次比较。
4. 矩阵是 $\begin{pmatrix} 18 & 4.5 \\ -22.5 & 18 \end{pmatrix}$。它的特征值是 $18 \pm i \sqrt{101.25} = 18 \pm 10.06 \, i$。它们不是实数，尽管微分算子的所有特征值都是实数。
:::

## 练习题的解答

::: solution exr:eei-neumann-rectangle
设$u_{jk} = \cos \frac{j\pi x}{l} \cos \frac{k\pi y}{h}$。则$-\Delta u_{jk} = \mu_{jk} u_{jk}$成立，其中所取的数为@eq:eei-rectangle，而$\partial_\nu u_{jk} = 0$在四条边上成立。对闭包上的$v \in C^\infty$，格林公式给出@eq:eei-neumann-weak。这些$v$在$H^1$中稠密，因此对所有$v \in H^1$都成立。

这些乘积在$L^2$中构成完备系。设$u$与所有这些乘积都正交。对固定的$k$，函数$\int_0^h u(x, y) \cos \frac{k\pi y}{h} \, dy$关于$x$与所有$\cos \frac{j\pi x}{l}$都正交，所以对几乎所有的$x$它等于$0$。因此，对几乎所有的$x$，函数$u(x, \cdot)$与所有$\cos \frac{k\pi y}{h}$都正交，所以它等于$0$。

设$u$是$\mu$的特征函数。在$u$的方程中取$v = u_{jk}$，在$u_{jk}$的方程中取$v = u$。两边左边相同，所以$(\mu - \mu_{jk}) \int u \, u_{jk} = 0$。如果$\mu$不在列表中，则$u = 0$。

设$l \ge h$。则$\mu_2 = \frac{\pi^2}{l^2}$，并且$\mu_3$是$\frac{\pi^2}{h^2}$和$\frac{4\pi^2}{l^2}$中较小的一个。所以只有在$l = h$时$\mu_2 = \mu_3$才成立，即正方形的情形。
:::

::: solution exr:eei-drift-length
取$u = e^{bx/2} v$，方程$Lu = \lambda u$变为$-v'' = \big( \lambda - \frac{b^2}{4} \big) v$，且$v(0) = v(l) = 0$成立。所以
$$ \lambda_1 = \frac{\pi^2}{l^2} + \frac{b^2}{4} , \qquad \varphi_1 = e^{bx/2} \sin \frac{\pi x}{l} . $$
由@thm:eei-maximum可知，最大原理对$L - \mu$成立，当且仅当$\mu < \lambda_1$。它对每个长度都成立，当且仅当$\mu \le \frac{b^2}{4}$。无漂移时，没有$\mu > 0$具有这个性质。
:::

::: solution exr:eei-product
节点集由直线$x = \frac\pi2$、$y = \frac\pi3$和$y = \frac{2\pi}{3}$组成。节点域有$2 \cdot 3 = 6$个。特征值是$4 + 9 = 13$。数$j^2 + k^2$组成的列表以$2, 5, 5, 8, 10, 10, 13, 13$开头，所以$13$排在第$7$位。该定理允许有$7$个节点域，而实际有$6$个。
:::

::: solution exr:eei-tanh
我们有$u' = \frac{1}{\sqrt2} (1 - u^2)$，因此$u'' = -\sqrt2 \, u u' = -u (1 - u^2)$。它满足$-u'' = u - u^3$。

如果$u$解这个方程，那么$u(\sqrt\kappa \, x)$解带因子$\kappa$的方程。所以$\tanh \big( \sqrt{\frac\kappa2} \, x \big)$是解。接近$-1$的值与接近$1$的值之间的层，其宽度约为$\kappa^{-1/2}$。当$\kappa \to \infty$时，它收缩到点$0$；当$x \ne 0$时，解收敛到$x$的符号。
:::

::: solution exr:eei-constants
1. @eq:eei-minmax中的商在$c = 0$时乘以$\frac\alpha\beta$。所以特征值是$\frac\alpha\beta \lambda_k$。
2. 如果$u$是$U$中对应于$\lambda_k$的特征函数，那么$v(x) = u(x/R)$是$RU$中的特征函数，因为每次求导都会给出因子$\frac1R$。特征值是$\lambda_k / R^2$。
3. 每单位长度的质量是原来的$\frac14$，所以$\lambda_k$变为$4 \lambda_k$。频率$\omega_k = \sqrt{\lambda_k}$加倍。弦的声音升高一个八度。
:::

::: solution exr:eei-second
由@prop:psv-first得$\lambda_1 < \lambda_2$，并且$\varphi_1$符号不变，设为$\varphi_1 > 0$。由于$\lambda_2 \ne \lambda_1$，函数$u$与$\varphi_1$正交。所以$\int_U u \varphi_1 \, dx = 0$和$u \ne 0$，于是$u$取两种符号。这至少给出两个节点域。@thm:eei-courant取$k = 2$时至多给出两个。
:::

::: solution exr:eei-gradient-drift
1. 我们有 $\nabla u = e^{-h} (\nabla v - v \nabla h)$ 和
$$ \Delta u = e^{-h} \big( \Delta v - 2 \nabla h \cdot \nabla v - v \Delta h + |\nabla h|^2 v \big) . $$
在$-\Delta u - 2 \nabla h \cdot \nabla u$中，含有$\nabla h \cdot \nabla v$的项相互抵消，且$-|\nabla h|^2 v + 2 |\nabla h|^2 v = |\nabla h|^2 v$。其余部分即为结论。
2. 因子$e^{-h}$为正且光滑。因此$L$与$-\Delta + q$具有相同的特征值，且满足$q = |\nabla h|^2 + \Delta h$。设$-\Delta v + qv = \lambda v$带有复数$v \ne 0$。乘以$\bar v$并积分：$\int (|\nabla v|^2 + q |v|^2) = \lambda \int |v|^2$，所以$\lambda$为实数。主特征值是最小的一个，且由@eq:eei-minmax得出。
$$ \lambda_1(L) = \min \Big\{ \int_U \big( |\nabla v|^2 + (|\nabla h|^2 + \Delta h) \, v^2 \big) \, dx : v \in H_0^1(U) , \ \lVert v \rVert = 1 \Big\} . $$
3. $-\operatorname{div}(e^{2h} \nabla u) = e^{2h} (-\Delta u - 2 \nabla h \cdot \nabla u) = e^{2h} Lu$。所以$Lu = \lambda u$$-\operatorname{div}(\rho \nabla u) = \lambda \rho u$，其中$\rho = e^{2h}$。
4. 令$-2h' = b$，所以$h = -\frac{bx}{2}$。于是$h'^2 + h'' = \frac{b^2}{4}$和$u = e^{bx/2} v$，如例子中一样。
:::

::: solution exr:eei-neumann-proof
*第1部分.* 设$b(u, v) = \int_U (\nabla u \cdot \nabla v + uv) \, dx$。这是$H = H^1(U)$的内积。对$u \in L^2(U)$，设$Gu \in H$是满足$b(Gu, v) = \int_U uv \, dx$对所有$v \in H$成立的函数（@thm:hilb-riesz-frechet）。$G$到$H$的限制$T$是紧的，因为对 Lipschitz 区域$H^1(U) \to L^2(U)$是紧的（@thm:esm-rellich-kondrachov）。它关于$b(Tu, u) = \lVert u \rVert^2 > 0$是自伴的，对所有$u \ne 0$成立。因此@thm:eei-spectrum的证明逐字适用。它给出数$\kappa_k \to \infty$和完备标准正交系$\psi_k$，满足$b(\psi_k, v) = \kappa_k \int_U \psi_k v \, dx$。这正是@eq:eei-neumann-weak，其中$\mu_k = \kappa_k - 1$。$b$的极小极大公式中的商是$\frac{\lVert \nabla u \rVert^2}{\lVert u \rVert^2} + 1$，我们减去$1$。这个商等于$\ge 0$，所以$\mu_1 \ge 0$。由@chk:eei-neumann第一个问题的答案，$0$是单特征值。

*第2部分.* 见那里的最后一个答案。

*第3部分.* 设$u = \sum_k c_k \psi_k$。因为$\psi_1$是常数，所以$u - u_U = \sum_{k \ge 2} c_k \psi_k$。由@thm:eei-spectrum的第2部分对$b$取用，得$\lVert \nabla u \rVert^2 = \sum_k \mu_k c_k^2$。所以
$$ \lVert \nabla u \rVert^2 \ge \mu_2 \sum_{k \ge 2} c_k^2 = \mu_2 \, \lVert u - u_U \rVert^2 , $$
等号在$u = \psi_2$时成立。
:::

::: solution exr:eei-simple
1. 由@lem:esb-truncation，$|u| \in H_0^1(U)$成立，其中$a(|u|, |u|) = a(u, u)$。所以$|u|$也有商$\lambda_1$。由$|u| = \sum_i c_i \varphi_i$可知$\sum_i (\lambda_i - \lambda_1) c_i^2 = 0$。所有项都$\ge 0$，所以$|u|$是$\lambda_1$的特征函数之和。同样，$u_+ = \frac12 (u + |u|)$是特征函数，或为$0$。
2. 设$\eta \in C_c^\infty(U)$，在$B$上$0 \le \eta \le 1$且$\eta = 1$，并设$z = \log(w + \varepsilon)$。测试函数$\frac{\eta^2}{w + \varepsilon}$属于$H_0^1(U)$，并给出
$$ \int_U \big( 2 \eta \, A \nabla z \cdot \nabla \eta - \eta^2 A \nabla z \cdot \nabla z \big) \, dx = \int_U (\lambda_1 \rho - c) \, \frac{w}{w + \varepsilon} \, \eta^2 \, dx . $$
设$C$是$|\lambda_1 \rho - c|$的一个界。则
$$ a_0 \int_U \eta^2 |\nabla z|^2 \, dx \le 2 a_1 \int_U \eta \, |\nabla z| \, |\nabla \eta| \, dx + C |U| \le \frac{a_0}{2} \int_U \eta^2 |\nabla z|^2 \, dx + \frac{2 a_1^2}{a_0} \int_U |\nabla \eta|^2 \, dx + C |U| . $$
所以$\int_B |\nabla z|^2 \, dx$有界，且不含$\varepsilon$。
3. 函数$z_\varepsilon = \log(1 + \frac w\varepsilon)$与$z$相差一个常数，并且在$w = 0$处为$0$。对$B$中的$p = 2$使用@prop:esm-zero-set，给出$\lVert z_\varepsilon \rVert_{L^2(B)} \le C'$对所有$\varepsilon$成立。当$\varepsilon \to 0$时，函数$z_\varepsilon$在每个$w > 0$的点处递增到$\infty$。由单调收敛，这些点在$B$中构成零测集。
4. 设$w \ge 0$是特征函数，并设$w = 0$在一个正测度集上成立。则这在某个球内成立，并且在该球内几乎处处有$w = 0$。设$G$是$U$中那些点的集合：在这些点附近，$w = 0$几乎处处成立。它是开的且非空。设$x \in U$是$G$中点的极限，并设$B$是以$x$为中心的球，其闭包在$U$内。则在$B$的一部分上$w = 0$成立，所以由第3部分得$x \in G$。由于$U$连通，所以$G = U$且$w = 0$，这是错的。所以几乎处处$w > 0$。

现在设$u$是$\lambda_1$的特征函数。如果$u_+$和$u_-$都不等于$0$，那么它们几乎处处都为正，这是不可能的。因此$u$保持同号，且几乎处处不为$0$。如果$\lambda_1$不是单重特征值，就会有两个具有$\langle u, \tilde u \rangle_\rho = 0$的特征函数。但$u \tilde u$保持同号。
:::

::: solution exr:eei-triangle
1. 设 $\xi \in C_c^\infty(U)$。如同证明 @prop:eei-positive-stable 时一样，将 $-\Delta w \ge \kappa w$ 乘以 $\xi^2 / w$，得到 $\kappa \int \xi^2 \le \int |\nabla \xi|^2$。这些函数在 $H_0^1(U)$ 中稠密，因此第一个特征值是 $\ge \kappa$。
2. 高度是$h = \frac{\sqrt3}{2}$，且$l_1 + l_2 + l_3 = h$在$U$中。$l_i$的梯度是单位向量，当$i \ne j$时满足$\nabla l_i \cdot \nabla l_j = -\frac12$。因此$\Delta w = 2 \sum l_k \cdot (-\frac12) = -h$。由均值不等式得$w \le \big( \frac h3 \big)^3$。故$\frac{-\Delta w}{w} \ge \frac{27}{h^2} = 36$。
3. $w$ 是利普希茨的，且 $0$ 在 $\partial U$ 上成立，并且 $\int |\nabla w|^2 = \int w \, (-\Delta w) = h \int w$ 也成立。$w$ 的均值是 $\frac{2}{5!} h^3 = \frac{h^3}{60}$，$w^2$ 的均值是 $\frac{2 \cdot 2^3}{8!} h^6 = \frac{h^6}{2520}$。商为 $\frac{2520}{60 \, h^2} = \frac{42}{h^2} = 56$。
4. $v$的每一项都是一个线性函数的正弦，该线性函数的梯度长度为$\frac{2\pi}{h}$。因此$-\Delta v = \frac{4\pi^2}{h^2} v = \frac{16\pi^2}{3} v$。三个角$\frac{2\pi l_i}{h}$之和为$2\pi$。对于这样的角，正弦之和是一个乘积，且
$$ v = 4 \sin \frac{\pi l_1}{h} \sin \frac{\pi l_2}{h} \sin \frac{\pi l_3}{h} . $$
在$U$中我们有$0 < l_i < h$，所以$v > 0$，且$v = 0$在$\partial U$上成立。第1部分取$w = v$得到$\lambda_1 \ge \frac{16\pi^2}{3}$，取$v$作为试探函数得到$\le$。
:::

::: solution exr:eei-translation
1. 对于$V = e$，集合$U_t$是$U$的平移，因此$\lambda(t)$为常数。故对每个$e$都有$\int_{\partial U} (\partial_\nu \varphi)^2 \, \nu \cdot e \, dS = 0$，这意味着$\int_{\partial U} (\partial_\nu \varphi)^2 \, \nu \, dS = 0$。对于$V = (-y, x)$，映射$x \mapsto x + tV$是旋转乘以$\sqrt{1 + t^2}$。所以$\lambda(t) = \frac{\lambda}{1 + t^2}$在$t = 0$处的导数为$0$，且
$$ \int_{\partial U} (\partial_\nu \varphi)^2 \, (x \nu_2 - y \nu_1) \, dS = 0 . $$
2. 设 $X = (e \cdot \nabla u) \nabla u - \frac12 |\nabla u|^2 e + F(u) e$。则
$$ \operatorname{div} X = \nabla (e \cdot \nabla u) \cdot \nabla u + (e \cdot \nabla u) \Delta u - \tfrac12 \, e \cdot \nabla |\nabla u|^2 + f(u) \, e \cdot \nabla u = 0 , $$
因为第一项和第三项抵消，第二项和第四项也抵消。在$\partial U$上有$\nabla u = (\partial_\nu u) \nu$且$F(u) = 0$，所以$X \cdot \nu = \frac12 (\partial_\nu u)^2 \, e \cdot \nu$。散度定理给出对每个$e$的结论。
3. 当且仅当$\partial_\nu u$在整个$\partial U$上为零时成立。恒等式的第一个分量是$(\partial_\nu u)^2 \nu_1$的积分，只有满足$\nu_1 > 0$的点才贡献。因此在$\partial_\nu u = 0$处也成立。这种情况确实会出现：在一个球中取$u = \psi - \psi(x_0)$，它有径向 Neumann 特征函数$\psi$，再在边界上取一点$x_0$。
:::

::: solution exr:eei-pohozaev-ball
1. 设$f(u) = \mu u + u^5$，且$F(u) = \frac\mu2 u^2 + \frac16 u^6$。在@thm:eei-pohozaev的证明中，把$\frac1p |u|^p$换成$F(u)$进行计算，得
$$ \int_B \big( 3 F(u) - \tfrac12 |\nabla u|^2 \big) \, dx = \frac12 \int_{\partial B} (\partial_\nu u)^2 \, dS , \qquad \int_B |\nabla u|^2 \, dx = \int_B u f(u) \, dx . $$
这里 $3F(u) - \frac12 u f(u) = \mu u^2$，这就是恒等式。由 @cor:emx-positive 对 $-\Delta - \mu$ 得到 $\partial_\nu u < 0$ 在 $\partial B$ 上成立，因此 $\mu > 0$。球体的第一个特征值是 $\pi^2$，对应的特征函数为 $\frac{\sin \pi r}{r}$。@chk:eei-ground-state 的最后一部分给出 $\mu < \pi^2$。
2. 设 $s = 1 + \frac{r^2}{3}$。则 $w' = -\frac r3 s^{-3/2}$，且
$$ (r^2 w')' = -r^2 s^{-3/2} + \frac{r^4}{3} s^{-5/2} = -r^2 s^{-5/2} = -r^2 w^5 . $$
所以 $-\Delta w = w^5$。具有 $w(0) = 1$ 的径向解是唯一的，且对所有 $r$ 均为正。
3. $-\Delta w_\varepsilon = \varepsilon^{-5/2} w(x/\varepsilon)^5 = w_\varepsilon^5$对于$|x| = 1$我们有$w_\varepsilon = \varepsilon^{1/2} \big( \varepsilon^2 + \frac13 \big)^{-1/2} \approx \sqrt3 \, \varepsilon^{1/2}$，它趋近于$0$。在中心处$w_\varepsilon(0) = \varepsilon^{-1/2} \to \infty$。因此这些函数几乎是满足零边界值的解，并且其最大值可以任意大。对于略低于$6$的$p$，对应的解与它们相似。这是图中趋于无穷的那一支。
:::

::: solution exr:eei-minimizer
1. 设 $\xi \in C_c^\infty(B)$。函数 $s \mapsto E_B(u + s\xi)$在 $s = 0$处取得最小值。其在此处的二阶导数为 $\int (|\nabla \xi|^2 - (1 - 3u^2) \xi^2) \, dx \ge 0$，且 $f'(u) = 1 - 3u^2$。
2. 使用不等式$\frac12 a^2 + \frac12 b^2 \ge ab$，取$a = w'$和$b = \frac{1}{\sqrt2} (1 - w^2)$。乘积$ab$是右边的导数。当$w' = \frac{1}{\sqrt2} (1 - w^2)$成立时，等号成立，这就是轮廓线所满足的方程。设$u$为轮廓，$B = (\alpha, \beta)$和$w = u + \xi$。右边的积分只依赖于$w(\alpha) = u(\alpha)$和$w(\beta) = u(\beta)$。因此$E_B(w)$至少等于这个数，而$E_B(u)$等于它。
3. 在$B_R$中，函数$0$具有能量$\frac14 |B_R|$，其增长类似于$R^n$。设$\xi \in C_c^\infty(B_R)$满足$0 \le \xi \le 1$，$\xi = 1$在$B_{R-1}$中，且$|\nabla \xi| \le 2$成立。函数$\xi$的能量只来自壳层$B_R \setminus B_{R-1}$，且至多为$C R^{n-1}$。当$R$很大时，该值更小。常数$1$和$-1$具有能量$0$，因此它们是极小值点。
:::

::: solution exr:eei-perron
1. 对于$x \in \Sigma$，向量$Mx$的分量都为正，因为$x \ge 0$有一个分量不是$0$。映射$x \mapsto Mx / \sum_i (Mx)_i$是从紧凸集$\Sigma$到其自身的连续映射。因此它有不动点$x$，且$Mx = \mu x$满足$\mu = \sum_i (Mx)_i > 0$。向量$x = \frac1\mu Mx$的分量都为正。
2. 设$\ell$的项均为正，且满足$\ell^{\mathsf T} M = \mu' \ell^{\mathsf T}$。则有$\mu' \, \ell \cdot x = \ell \cdot Mx = \mu \, \ell \cdot x$和$\ell \cdot x > 0$，因此得$\mu' = \mu$。设$Mz = \lambda z$满足$z \ne 0$，并令$|z|$为各数$|z_i|$组成的向量。则有$|\lambda| \, |z_i| \le \sum_j M_{ij} |z_j|$。乘以$\ell_i$并相加，得$|\lambda| \, \ell \cdot |z| \le \mu \, \ell \cdot |z|$。
3. 设$y \ge 0$为特征向量。与$\ell$作乘积，如同第2部分那样，可知它的特征值是$\mu$。它的分量为正，因为$y = \frac1\mu My$。设$s$为满足$y - sx \ge 0$的最大数。如果$y - sx \ne 0$，则$y - sx = \frac1\mu M(y - sx)$的分量为正，而$s$可以更大。因此$y = sx$。
4. 第1部分是使用 Schauder 定理的步骤。那里，用范数有界的正函数集替代$\Sigma$，并且需要函数$w$，因为$Gu$的积分在积分为$1$的正函数上没有正的下界。第3部分是定理的第4部分：将倍数调低或调高，直到相切。条件“严格正”替代了“正分量”。
:::

::: solution exr:eei-general-domains
1. 对于$w > 0$，不等式$Lw \ge \lambda w$在$U$中意味着$\lambda \le \inf_U \frac{Lw}{w}$。因此这就是@cor:eei-min-max。
2. 函数$w$如果在$U_{j+1}$下对$\lambda$是允许的，那么在$U_j$下对相同的$\lambda$也是允许的。因此$\lambda_1(L, U_j) \ge \lambda_1(L, U_{j+1}) \ge \lambda_1(L, U)$。取$w = 1$时，我们可以取$\lambda = \min c$。所以该序列有极限$\lambda_* \ge \lambda_1(L, U)$。第3部分的函数$\varphi$满足$L\varphi = \lambda_* \varphi$。它在定义中是允许的，由此得到$\lambda_1(L, U) \ge \lambda_*$。
3. 固定 $x_0 \in U_1$，令 $\varphi_j$ 为 $U_j$ 中满足 $\varphi_j(x_0) = 1$ 的主特征函数。设 $K$ 是 $U$ 的紧连通子集，且满足 $x_0 \in K$。当 $j$ 足够大时，它位于 $U_j$ 中。第10章中关于 $L - \lambda_1(L, U_j)$ 的 Harnack 不等式把 $\varphi_j$ 在 $K$ 上的值限制在一个与 $j$ 无关的数以下。由 @thm:esc-interior 可知，$\varphi_j$ 在 $C^{2,\gamma}$ 的紧子集上有界。取对角子列，它连同其一阶和二阶导数在紧子集上一致收敛。极限满足 $\varphi \ge 0$、$\varphi(x_0) = 1$ 和 $L\varphi = \lambda_* \varphi$。由 @cor:emx-positive 得 $\varphi > 0$。由第2部分得 $\lambda_* = \lambda_1(L, U)$。

文章还表明：在边界条件的弱形式下，特征函数在差一个常数因子的意义下是唯一的，并且最大值原理恰好对 $\lambda_1 > 0$ 成立。
:::

::: solution exr:eei-three-dimensions
1. 设 $W(u) = \frac14 (1 - u^2)^2$。则 $W'(u) = -(u - u^3) = \Delta u$。所以
$$ \frac{d}{dt} E_R(u^t) = \int_{B_R} \big( \nabla u^t \cdot \nabla \partial_t u^t + \Delta u^t \, \partial_t u^t \big) \, dx = \int_{B_R} \operatorname{div} \big( \partial_t u^t \, \nabla u^t \big) \, dx . $$
2. 由@prop:emx-bernstein可知，$|\nabla u|$被常数$C$所限制。由于$\partial_t u^t > 0$，第1部分给出
$$ E_R(u) \le E_R(u^T) + C \int_{\partial B_R} \int_0^T \partial_t u^t \, dt \, dS = E_R(u^T) + C \int_{\partial B_R} (u^T - u) \, dS . $$
最后一项至多为 $C' R^2$。我们证明 $E_R(u^T) \to 0$ 对 $T \to \infty$ 和固定 $R$ 成立。连续函数 $z = 1 - u^T$ 递减趋于 $0$，因此由 Dini 定理可知，它们在 $\bar B_{R+1}$ 上一致收敛。这些函数满足 $-\Delta z = -u^T (1 + u^T) \, z$，且右边项也一致趋于 $0$。由 @thm:ecz-interior 和 @thm:esm-embedding 及 $p > 3$，还可得 $\nabla z \to 0$ 在 $\bar B_R$ 上一致成立。
3. 设$\varphi = \partial_3 u$，且对$i = 1, 2$有$\sigma = \partial_i u / \partial_3 u$。如同证明@thm:eei-de-giorgi-plane时一样，$\operatorname{div}(\varphi^2 \nabla \sigma) = 0$。这里$\int_{B_R} \varphi^2 \sigma^2 \le \int_{B_R} |\nabla u|^2 \le 2 E_R(u) \le C R^2$。由引理可知，两个商都是常数。所以$\nabla u$的方向是常数，等值面是平面。
4. 没有条件时，$u(x', x_3)$在$x_3 \to \pm\infty$时的极限是$x' \in \mathbb{R}^2$的函数。它们满足同一个方程，而且是稳定的，因为$u$是稳定的。在平面上，每个稳定的有界解只依赖于一个变量：稳定性给出线性方程的一个正解$\varphi$，在定理的证明中用它代替$\partial_y u$。因此，$x_3 \to +\infty$的极限是$\pm 1$或一个轮廓。它在半径为、高为$R$的圆柱中的能量至多为$C R^2$。于是第2部分的论证可以用这个极限代替$1$。
:::

::: solution exr:eei-compute-nodal
该代码在网格上使用`NodalDomains`，并将计数与$jk$进行比较。只有当位置为$1$、$2$和$6$时，计数才等于位置编号，即对应于$(j, k) = (1, 1)$、$(1, 2)$和$(2, 3)$。最后十个特征函数的位置为$41$、$42$、$43$、$44$、$45$、$46$、$46$、$46$、$49$和$49$，以及它们的商。
$$ \frac{30}{41} , \ \frac{24}{42} , \ \frac{18}{43} , \ \frac{32}{44} , \ \frac{30}{45} , \ \frac{27}{46} , \ \frac{35}{46} , \ \frac{7}{46} , \ \frac{10}{49} , \ \frac{14}{49} . $$
最大的是$\frac{35}{46} = 0.761$，在$(5, 7)$处。它大于$0.692$。这不矛盾：@eq:eei-pleijel是关于极限的论断，而@eq:eei-weyl-two中的第二项在这里仍然很大。

对于乘积$\frac{jk}{\text{place}}$，其上极限为$\frac2\pi = 0.637$。在边长为$a$和$b$的矩形上，由均值不等式$\lambda \ge \frac{2\pi^2 jk}{ab}$和韦伊定律可得位置$\approx \frac{ab \, \lambda}{4\pi} \ge \frac\pi2 jk$。
:::

::: solution exr:eei-lean-perron
$\mu^2 - (a + d) \mu + ad - bc = 0$较大的根是$\mu = \frac12 (a + d + s)$，其中$s^2 = (a - d)^2 + 4bc$。由于$s > |a - d|$，我们有$\mu > a$和$\mu > 0$。方程的第一行给出特征向量$(b, \mu - a)$。关于$a$的假设未被使用。

```lean
import Mathlib

/-- A real 2 x 2 matrix with positive entries has a positive eigenvalue with a positive eigenvector. -/
theorem perron_two (a b c d : ℝ) (_ha : 0 < a) (hb : 0 < b) (hc : 0 < c) (hd : 0 < d) :
    ∃ μ x y : ℝ, 0 < μ ∧ 0 < x ∧ 0 < y ∧ a * x + b * y = μ * x ∧
      c * x + d * y = μ * y := by
  have hbc : 0 < b * c := mul_pos hb hc
  set s := Real.sqrt ((a - d) ^ 2 + 4 * (b * c))
  have h2 : s ^ 2 = (a - d) ^ 2 + 4 * (b * c) := Real.sq_sqrt (by positivity)
  have h1 : |a - d| < s := by
    rw [← Real.sqrt_sq_eq_abs]
    exact Real.sqrt_lt_sqrt (sq_nonneg _) (by linarith)
  have h3 := (abs_lt.mp h1).1
  have h4 := (abs_lt.mp h1).2
  refine ⟨(a + d + s) / 2, b, (a + d + s) / 2 - a, by linarith, hb, by linarith, by ring, ?_⟩
  linear_combination (-1 / 4) * h2
```
:::
