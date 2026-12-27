---
title: 答案与解法
---

## 检查你的理解

::: answer chk:hrs-opening
1. $\hat f$是$L^{p'}$中的一个函数。它几乎处处有定义，且$S^{n-1}$的测度为$0$。
2. 仅适用于$p = 1$。对于$f(x) = e^{2\pi i x \cdot \xi_0} e^{-\pi|x|^2/N^2}$，我们有$\hat f(\xi_0) = N^n$，但$\lVert f \rVert_p = c N^{n/p}$。
3. 对所有$1 \le p \le 2$成立。在$\mu$的支撑集上应用赫尔德不等式，可得$\lVert \hat f \rVert_{L^2(\mu)}$不超过$C \lVert \hat f \rVert_{p'}$，因为$p' \ge 2$。
:::

::: answer chk:hrs-tt-star
1. $Eg(x) = \sum_j g(\xi_j) e^{2\pi i x \cdot \xi_j}$。在@fig:hrs-opening中，这些点位于另一个空间：$\hat f(\xi)$是$e^{-\pi|\xi|^2}$乘以点的位置为$-x_j$的波之和。
2. $|Eg(x)| \le \int |g| \, d\mu \le \mu(\mathbb{R}^n)^{1/2} \lVert g \rVert_{L^2(\mu)}$。最佳常数是$A = \mu(\mathbb{R}^n)^{1/2}$，因为当$g = 1$且$x = 0$时等号成立。
3. 在第一步中：我们用来与$\hat f$配对的函数$\overline{Rf}$，除了共轭外就是$\hat f$本身。
:::

::: answer chk:hrs-necessary
1. 对任何$n \ge 2$都不成立。方程$\frac{n+3}{2(n+1)} = \frac{n+1}{2n}$推出$n^2 + 3n = n^2 + 2n + 1$，所以$n = 1$。
2. 厚度是$\delta^4$，因此管子的侧边是$\delta^{-1}$和$\delta^{-4}$。条件$\delta \cdot \delta^{-5/p'} \le C \delta^{1/2}$得出$p' \ge 10$。
3. 我们用$e^{-2\pi i x_0 \cdot \xi} 1_{S_\delta}(\xi)$代替$g = 1_{S_\delta}$。
:::

::: answer chk:hrs-stein-tomas
1. 当$p = 2$时，有$a = 0$，并且切片上的估计不随$|t - s|$下降。对$s$的积分会是$\int \varphi(s) \, ds$，而这不能由$\lVert \varphi \rVert_2$控制。
2. @eq:hrs-slice-bounds中的第二个估计。对于超平面，$\check\mu$沿法方向不衰减。第一个估计仍然成立。
3. $\lVert f \rVert_{4/3} \ge c > 0$，因为 $\lVert \hat f \rVert_{L^2(\sigma)} = (4\pi)^{1/2}$。
:::

::: answer chk:hrs-paraboloid
1. $a = \frac12$，$q = 4$和$q' = \frac43$。
2. 对于$t < 0$，解不存在；对于$t > 0$，算子不是酉的。对于$t > 0$，估计仍然成立：@eq:hrs-one-time以同一常数成立，而且@eq:hrs-square中的正方形包含时间为$t + s \ge |t - s|$的算子。
3. 仅当$f = 0$成立。否则在整个$t$上的积分是无穷大。
:::

::: answer chk:hrs-plane
1. $p' = 5$，所以 $q = \frac53$。
2. 对于$\theta' = \theta$和$\theta' = \theta + \pi$。相反点的和为$0$，因此$\Phi$在这些点附近不是单射的。小弧段不包含相反点。
3. 当$p' = 4$时，有$r = 2$，而@eq:hrs-plane-energy中的核$|s - t|^{-1}$不可积。
:::

::: answer chk:hrs-bochner-riesz
1. 当$1 < p < \infty$时成立。区间的指示函数可写成两个平移后的符号函数之和，因此该估计由希尔伯特变换的估计推出。当$p = 1$和$p = \infty$时，它不成立。
2. 它是$\sup m_a = 1$，由普朗歇尔定理可知。
3. 仅在@eq:hrs-polar中的内积分界限由@thm:hrs-stein-tomas确定。
:::

::: answer chk:hrs-torus
1. 对于$12$个点$m = 2k$。两个圆在$k$处相切，所以$k + k$是唯一取值为$m$的和。
2. 和为$m$的点对数量是$1, 2, \dots, N, \dots, 2, 1$。平方和为$\frac{N(2N^2 + 1)}{3}$，远大于$N^2$。因此，对于直线而言，不存在一个固定常数的上界。
3. 当它说$k$位于反射圆上时，这就是条件$l = m - k \in \Lambda$。
:::

::: answer chk:hrs-computing
1. 在每个$\omega_j$处质量为$\frac{2\pi}{M}$的测度的延拓算子。
2. 大于 $2\pi \cdot 50$，至少为 $315$。
3. $b_{2k} = 4$，所以 $16$。
:::

## 练习题

::: solution exr:hrs-end-points
对于$n = 5$：$p = \frac{12}{8} = \frac32$和$p' = 3$。对于$n = 7$：$p = \frac{16}{10} = \frac85$和$p' = \frac83$。
:::

::: solution exr:hrs-cap
在球面上$|\xi - e_3|^2 = 2 - 2\xi_3$。所以$|\xi - e_3| \le \delta$就是条件$1 - \xi_3 \le \frac{\delta^2}{2}$。球面上位于平面$\xi_3 = s$和$\xi_3 = t$之间的部分面积为$2\pi(t - s)$，因此$\sigma(S_\delta) = 2\pi \cdot \frac{\delta^2}{2} = \pi\delta^2$。管的体积是$\pi \big( \frac{1}{12\delta} \big)^2 \cdot \frac{1}{3\delta^2} = \frac{\pi}{432 \, \delta^4}$。
:::

::: solution exr:hrs-radius
由$\int |\hat f|^q \, d\sigma_r = r^{n-1} \int |\hat f(r\omega)|^q \, d\sigma(\omega)$可知，函数$\hat f(r\omega)$是$f_r(x) = r^{-n} f(\frac xr)$在$\omega$处的变换，且$\lVert f_r \rVert_p = r^{-n + n/p} \lVert f \rVert_p = r^{-n/p'} \lVert f \rVert_p$。映射$f \mapsto f_r$是$\mathcal{S}(\mathbb{R}^n)$上的双射。因此最佳常数是$r^{(n-1)/q - n/p'} C$。当$q = 2$时，只要$p' = \frac{2n}{n-1}$成立，该常数就与$r$无关。但由第11.3节可得$C = \infty$。相反，当$p' = 4 = \frac{2n}{n-1}$时，@eq:hrs-zygmund-dual在环面上的常数对所有半径都相同。
:::

::: solution exr:hrs-antipodes
有六组配对：$\pm(5, 0)$、$\pm(0, 5)$、$\pm(3, 4)$、$\pm(3, -4)$、$\pm(4, 3)$和$\pm(4, -3)$。我们有$(8, 4) = (5, 0) + (3, 4)$两种顺序，因此$b_{(8, 4)} = 2$。@thm:hrs-zygmund的证明表明没有其他配对。对于$(8, 6) = 2 \cdot (4, 3)$，我们得到$b_{(8, 6)} = 1$。
:::

::: solution exr:hrs-hyperplane
设$h \in \mathcal{S}(\mathbb{R})$与$\int h = 1$，且设$g \in \mathcal{S}(\mathbb{R}^{n-1})$与$\hat g = 1$在$\psi$的支撑集上成立。对于$f_N(x', x_n) = g(x') \, h(\frac{x_n}{N})$，我们有$\lVert f_N \rVert_p = N^{1/p} \lVert g \rVert_p \lVert h \rVert_p$和$\hat f_N(\xi', 0) = N \hat g(\xi') \hat h(0) = N$在$\psi$的支撑集上成立。因此@eq:hrs-restriction给出对所有$N \ge 1$的$N \, \mu(S)^{1/q} \le C N^{1/p}$，其中常数$C$与$N$无关。由于$\mu(S) > 0$，这迫使$\frac1p \ge 1$成立。
:::

::: solution exr:hrs-tt-star
*1 推出 2。这是 @eq:hrs-dual-bounds 对于 $q = 2$。

*2 推出 1 和 3。* 设$f \in \mathcal{S}(\mathbb{R}^n)$。函数$Rf$有界，所以属于$L^2(\mu)$。在@eq:hrs-duality中取$g = Rf$：
$$ \lVert Rf \rVert_{L^2(\mu)}^2 = \int f \, \overline{E(Rf)} \, dx \le \lVert f \rVert_p \, \lVert E(Rf) \rVert_{p'} \le A \, \lVert f \rVert_p \, \lVert Rf \rVert_{L^2(\mu)} . $$
我们相除得到 1。然后 $\lVert f * \check\mu \rVert_{p'} = \lVert E(Rf) \rVert_{p'} \le A \lVert Rf \rVert_{L^2(\mu)} \le A^2 \lVert f \rVert_p$，这是 3。

*3 推出 1。这是 @eq:hrs-tt-star。
:::

::: solution exr:hrs-constant
由对称性，$E1 = \hat\sigma$。它有界且是径向的。当$r = |x|$很大时，由@eq:hos-sphere得$|E1(x)| \le C r^{-(n-1)/2}$。所以如果$\int_1^\infty r^{n-1-q(n-1)/2} \, dr$有限，那么$\int |E1|^q \, dx$也有限；并且当$q > \frac{2n}{n-1}$时成立。

现在设$q \le \frac{2n}{n-1}$。在每个长度为$\frac12$的区间上，使$|{\cos(2\pi r - \frac{\pi(n-1)}{4})}| \ge \frac{\sqrt3}{2}$成立的集合的测度为$\frac16$。对于$r \ge r_0$，误差项至多为$\frac12 r^{-(n-1)/2}$，所以在这些集合上$|E1| \ge r^{-(n-1)/2}$。因此积分至少为$c \sum_{j \ge j_0} j^{n-1-q(n-1)/2}$，而这个和发散，因为指数不小于$-1$。
:::

::: solution exr:hrs-knapp
设$\psi(\xi_0) > 0$。$\hat f$的平移将$f$乘以一个模为$1$的函数，而旋转不改变范数。所以设$\xi_0 = 0$，并设$0$附近的$S$是$h$的图像，满足$h(0) = 0$和$\nabla h(0) = 0$。于是，对$|y| \le \delta_0$，有$|h(y)| \le C_0 |y|^2$；在这一部分上可取$\psi \ge c$。设$\chi_1 \in C_c^\infty(\mathbb{R}^{n-1})$在单位球上等于$1$，设$\chi_2 \in C_c^\infty(\mathbb{R})$在$[-C_0, C_0]$上等于$1$，并设
$$ \hat f(\xi) = \chi_1\Big( \frac{\xi'}{\delta} \Big) \, \chi_2\Big( \frac{\xi_n}{\delta^2} \Big) \qquad (0 < \delta \le \delta_0) . $$
然后在点$(y, h(y))$上对满足$|y| \le \delta$的点有$\hat f = 1$，所以$\lVert \hat f \rVert_{L^q(\mu)} \ge c \, \delta^{(n-1)/q}$。取$\delta = 1$时的函数$F$，有$f(x) = \delta^{n+1} F(\delta x', \delta^2 x_n)$，所以$\lVert f \rVert_p = \delta^{(n+1)(1 - 1/p)} \lVert F \rVert_p = \delta^{(n+1)/p'} \lVert F \rVert_p$。由界@eq:hrs-restriction得到对所有小的$\delta$成立的不等式$\delta^{(n-1)/q} \le C \delta^{(n+1)/p'}$，这正是@eq:hrs-knapp-condition。
:::

::: solution exr:hrs-scaling
取$f \ne 0$和$f_\lambda(x) = f(\lambda x)$，其中$\lambda > 0$。则$f_\lambda$的解为$u_\lambda(x, t) = u(\lambda x, \lambda^2 t)$。所以$\lVert u_\lambda \rVert_q = \lambda^{-(n+2)/q} \lVert u \rVert_q$且$\lVert f_\lambda \rVert_2 = \lambda^{-n/2} \lVert f \rVert_2$。对$f_\lambda$的界是$\lambda^{n/2 - (n+2)/q} \lVert u \rVert_q \le C \lVert f \rVert_2$，并且$\lVert u \rVert_q > 0$。如果$\lambda$的指数不是$0$，那么$\lambda \to \infty$或$\lambda \to 0$会导出矛盾。所以$\frac{n+2}{q} = \frac n2$。
:::

::: solution exr:hrs-gaussian
设 $\beta = \operatorname{Re} \alpha > 0$、$\gamma = \operatorname{Im} \alpha$ 和 $z(t) = 1 + 4i\alpha t = 1 - 4\gamma t + 4i\beta t$。对于 $t \ne 0$，$z(t)$ 的虚部不是 $0$，且 $z(0) = 1$。因此平方根的主要分支沿 $z(t)$ 是光滑的。由 @thm:ftr-gaussian 及在 $\alpha$ 中的解析延拓，得 $\hat f(\xi) = (\frac\pi\alpha)^{1/2} e^{-\pi^2\xi^2/\alpha}$。我们乘以 $e^{-4\pi^2 it\xi^2}$，得到 $(\frac\pi\alpha)^{1/2} e^{-\pi^2\xi^2 z(t)/\alpha}$。这是变换的
$$ u(x, t) = z(t)^{-1/2} \, e^{-\alpha x^2/z(t)} . $$
我们有$\operatorname{Re} \frac{\alpha}{z} = \frac{1}{|z|^2} \operatorname{Re}(\alpha - 4i|\alpha|^2 t) = \frac{\beta}{|z|^2}$。所以有$D(t) = |z(t)|^2 = 16|\alpha|^2 t^2 - 8\gamma t + 1$
$$ \int_{\mathbb{R}} |u|^6 \, dx = D^{-3/2} \int_{\mathbb{R}} e^{-6\beta x^2/D} \, dx = \Big( \frac{\pi}{6\beta} \Big)^{1/2} \frac{1}{D(t)} , \qquad \int_{\mathbb{R}} \frac{dt}{D(t)} = \frac{2\pi}{\sqrt{64|\alpha|^2 - 64\gamma^2}} = \frac{\pi}{4\beta} . $$
由于$\lVert f \rVert_2^6 = (\frac{\pi}{2\beta})^{3/2}$，比值的六次方是
$$ \Big( \frac{\pi}{6\beta} \Big)^{1/2} \cdot \frac{\pi}{4\beta} \cdot \Big( \frac{2\beta}{\pi} \Big)^{3/2} = \frac{2\sqrt2}{4\sqrt6} = \frac{1}{2\sqrt3} = 12^{-1/2} . $$
:::

::: solution exr:hrs-paraboloid
设$\chi \in C_c^\infty(\mathbb{R}^n)$，其中$\chi \ge 0$，并且对$|\xi| \le 1$有$\chi = 1$；设$\mu$是$S$上的测度，满足$\int G \, d\mu = \int G(\xi, -2\pi|\xi|^2) \, \chi(\xi) \, d\xi$。它关于$\sigma$有光滑密度。函数$-2\pi|\xi|^2$的海森矩阵是单位矩阵的$-4\pi$倍，所以$S$有非零高斯曲率。在$n + 1$维时，对偶指数是$q = \frac{2(n+2)}{n}$。由@thm:hrs-stein-tomas和@lem:hrs-tt-star，可得$\lVert Eg \rVert_q \le C \lVert g \rVert_{L^2(\mu)}$。

*单位球内的频率。* 设$f \in \mathcal{S}(\mathbb{R}^n)$，对$|\xi| > 1$有$\hat f(\xi) = 0$。由@eq:hrs-schrodinger得$u = Eg$，其中$g(\xi, -2\pi|\xi|^2) = \hat f(\xi)$。所以$\lVert u \rVert_q \le C \lVert \hat f \rVert_2 = C \lVert f \rVert_2$。

球体半径为$R$时的频率。设$\hat f(\xi) = 0$对于$|\xi| > R$，且$f_R(x) = f(\frac xR)$。函数$f_R$的变换$R^n \hat f(R\xi)$在$|\xi| > 1$处满足$0$，且$f_R$的解为$u(\frac xR, \frac{t}{R^2})$。第一种情形给出
$$ R^{(n+2)/q} \, \lVert u \rVert_q \le C \, R^{n/2} \, \lVert f \rVert_2 . $$
$R$的两个幂相互抵消，因为$\frac{n+2}{q} = \frac n2$。所以这个常数与$R$无关。

*所有$f$。* 对一切$R$，第二种情形中的函数在$L^2(\mathbb{R}^n)$中稠密。我们像第一种证明那样，利用法图引理得出结论。
:::

::: solution exr:hrs-cone
我们使用坐标 $\xi = (r\cos\theta, r\sin\theta, r)$，其中 $d\sigma = \sqrt2 \, r \, dr \, d\theta$。设 $x = (x', x_3)$，其中 $x' = |x'| (\cos\alpha, \sin\alpha)$。那么
$$ \hat\mu(x) = \int_1^2 e^{-2\pi i r x_3} \Big( \int_0^{2\pi} e^{-2\pi i r|x'| \cos(\theta - \alpha)} \, \psi \, d\theta \Big) \sqrt2 \, r \, dr . $$
对每个$\theta$，$|{\sin(\theta - \alpha)}|$与$|{\cos(\theta - \alpha)}|$中至少有一个不小于$\frac{1}{\sqrt2}$。所以$[0, 2\pi]$可以分成至多$10$个区间。在每个区间上，相位的二阶导数（或一阶导数）的绝对值至少为$\frac{1}{\sqrt2}$，并且是单调的。由@prop:hos-amplitude，对$|x'| \ge 1$有内积分至多为$C|x'|^{-1/2}$，其中$C$与$r$和$\alpha$无关。这就证明了$|x_3| \le 2|x'|$情形的结论。锥的法向量是$(\cos\theta, \sin\theta, -1)$的倍数。所以，没有满足$|x_3| \ge 2|x'|$的单位向量是$S$的法向量；因此在那一部分，@thm:hos-surface-decay的第2部分给出以$|x|$的任意次幂为界的估计。

*方法。* 这个锥是前两个变量的图像。切片$x_3 = t$在$L^2(\mathbb{R}^2)$上有界$C$，并且从$L^1$到$L^\infty$有界，界为$C|t|^{-1/2}$。当$\frac1p = \frac{1 + a}{2}$时，从$L^p$到$L^{p'}$的范数为$C|t|^{-a/2}$，而@thm:hip-hls需要$1 - \frac a2 = \frac1p - \frac{1}{p'} = a$。所以，和平面上的圆一样，有$a = \frac23$、$p = \frac65$和$p' = 6$。又$p < \frac{1}{a} = \frac32$。因此，该界对$1 \le p \le \frac65$成立。锥沿其母线是平的；绕一条母线的盒子，其边长为$1$、$\delta$和$\delta^2$，如@exr:hrs-knapp所示，这说明不可能有更大的$p$。
:::

::: solution exr:hrs-equal
集合$\Lambda$是对称的，所以可以数出所有$b_m$。满足$k = l$的有序对有$N$个。每个$m = 2k$满足$b_m = 1$，它们一共给出$N$。满足$l = -k$的有序对有$N$个，所以$b_0 = N$，从而得到$N^2$。其余$N(N - 2)$个有序对满足$k \ne \pm l$。由@thm:hrs-zygmund的证明，其中两个有序对如果和相同，就只是顺序不同。所以它们给出$\frac{N(N-2)}{2}$个值$m$，满足$b_m = 2$，这些值的总贡献为$2N(N - 2)$。总和为$N + N^2 + 2N^2 - 4N = 3N^2 - 3N$。

现在设$\Lambda$是圆上满足$2z \notin \mathbb{Z}^2$的整点。没有和$k + l$等于$2z$。所有满足$k \ne l$的$N(N-1)$个有序对都给出$b_m = 2$，所以$\lVert P \rVert_4^4 = N + 2N(N - 1) = 2N^2 - N$。
:::

::: solution exr:hrs-critical
*核属于$L^p$。* 设$g \in \mathcal{S}(\mathbb{R}^n)$，并且在单位球上$\hat g = 1$。则$B_1^a g = K_a$，所以$K_a \in L^p$。

*$L^2$中尾部质量的一个界。* 设$e$是单位向量，$R \ge 1$、$h = \frac eR$，并设$M > a + \frac12$是整数。函数$(e^{2\pi i h \cdot x} - 1)^M K_a(x)$的变换是$D(\xi) = \sum_{j=0}^M (-1)^{M-j} \binom Mj m_a(\xi - jh)$。考虑满足$\frac{\xi}{|\xi|} \cdot e \le -\frac12$和$0 < 1 - |\xi| < \frac{1}{4R}$的点$\xi$。对$j \ge 1$
$$ |\xi - jh| \ge \Big( \xi - jh \Big) \cdot \frac{\xi}{|\xi|} \ge 1 - \frac{1}{4R} + \frac{1}{2R} > 1 , $$
所以 $|D(\xi)| = m_a(\xi) \ge (1 - |\xi|)^a$。我们对这些 $\xi$ 进行积分，得到 $\lVert D \rVert_2^2 \ge c R^{-1-2a}$。由普朗歇尔定理
$$ c R^{-1-2a} \le \int_{\mathbb{R}^n} |e^{2\pi i h \cdot x} - 1|^{2M} |K_a(x)|^2 \, dx . $$
我们把积分在$|x| = \varepsilon R$处分开。对更小的$|x|$，第一个因子至多为$(\frac{2\pi|x|}{R})^{2M}$。用@lem:hrs-kernel，这一部分至多为
$$ C R^{-2M} \int_0^{\varepsilon R} \rho^{2M} (1 + \rho)^{-n-1-2a} \rho^{n-1} \, d\rho \le C \big( R^{-2M} + \varepsilon^{2M-1-2a} R^{-1-2a} \big) , $$
因为 $2M > 1 + 2a$。对于一个小的固定值 $\varepsilon$ 和所有大的 $R$，它至多为 $\frac c2 R^{-1-2a}$。在另一部分，第一个因子至多为 $4^M$。所以 $\int_{|x| > \varepsilon R} |K_a|^2 \, dx \ge c' R^{-1-2a}$。

*从$L^2$到$L^p$。* 对$|x| > \varepsilon R$，由@lem:hrs-kernel有$|K_a|^2 \le |K_a|^p \, (C R^{-(n+1)/2-a})^{2-p}$。因此
$$ \int_{|x| > \varepsilon R} |K_a|^p \, dx \ge c'' R^{-1-2a} \, R^{(2-p)(\frac{n+1}{2} + a)} = c'' R^{\, n - p(\frac{n+1}{2} + a)} . $$
由于$K_a \in L^p$，当$R \to \infty$时左边趋于$0$。所以指数为负，也就是$a > \frac np - \frac{n+1}{2}$。
:::

::: solution exr:hrs-foschi
由稠密性和法图引理，只需考虑$f \in \mathcal{S}(\mathbb{R}^n)$。@ex:hrs-gaussian和@exr:hrs-gaussian中的高斯函数表明这些常数不能更小。我们证明它们是足够大的。

*$n = 2$的情形。* 由@eq:hrs-schrodinger和@prop:plch-product，$u(\cdot, t)^2$在$\eta$处的变换为$\int \hat f(\xi) \hat f(\eta - \xi) e^{-4\pi^2 it(|\xi|^2 + |\eta - \xi|^2)} \, d\xi$。令$\xi = \frac\eta2 + w$。则$|\xi|^2 + |\eta - \xi|^2 = \frac12|\eta|^2 + 2|w|^2$。以$\lambda = |w|^2$把$w$写成极坐标，于是$dw = \frac12 \, d\lambda \, d\theta$。除一个模为$1$的因子外，该变换为
$$ \frac12 \int_0^\infty e^{-8\pi^2 it\lambda} \, H(\eta, \lambda) \, d\lambda , \qquad H(\eta, \lambda) = \int_0^{2\pi} \hat f(\tfrac\eta2 + w) \, \hat f(\tfrac\eta2 - w) \, d\theta . $$
先用$x$、再用$t$中的普朗歇尔定理，其中$\lambda$的频率为$4\pi\lambda$。由柯西-施瓦茨不等式得$|H|^2 \le 2\pi \int_0^{2\pi} |\hat f(\frac\eta2 + w)|^2 |\hat f(\frac\eta2 - w)|^2 \, d\theta$。所以
$$ \lVert u \rVert_4^4 = \frac14 \cdot \frac{1}{4\pi} \int_{\mathbb{R}^2} \int_0^\infty |H|^2 \, d\lambda \, d\eta \le \frac{2\pi}{16\pi} \cdot 2 \int_{\mathbb{R}^2} \int_{\mathbb{R}^2} |\hat f(\tfrac\eta2 + w)|^2 \, |\hat f(\tfrac\eta2 - w)|^2 \, dw \, d\eta = \frac14 \, \lVert f \rVert_2^4 . $$

*$n = 1$的情形。* 对$\xi \in \mathbb{R}^3$，设$F(\xi) = \hat f(\xi_1) \hat f(\xi_2) \hat f(\xi_3)$。函数$u(\cdot, t)^3$在$\eta$处的变换是$F(\xi) \, e^{-4\pi^2 it|\xi|^2}$在平面$\xi_1 + \xi_2 + \xi_3 = \eta$上关于$d\xi_1 \, d\xi_2$的积分。这等于$\frac{1}{\sqrt3}$乘以面积。设$w \in \mathbb{R}^2$是以$\frac\eta3 (1, 1, 1)$为原点的平面直角坐标。则$|\xi|^2 = \frac{\eta^2}{3} + |w|^2$。用$\lambda = |w|^2$和$H(\eta, \lambda) = \int_0^{2\pi} F \, d\theta$可同样求得；此时$t$中的频率为$2\pi\lambda$，
$$ \lVert u \rVert_6^6 = \frac13 \cdot \frac14 \cdot \frac{1}{2\pi} \int_{\mathbb{R}} \int_0^\infty |H|^2 \, d\lambda \, d\eta \le \frac{1}{24\pi} \cdot 2\pi \cdot 2 \int_{\mathbb{R}} \int_{\mathbb{R}^2} |F|^2 \, dw \, d\eta = \frac16 \cdot \sqrt3 \, \lVert f \rVert_2^6 = 12^{-1/2} \, \lVert f \rVert_2^6 . $$
最后一步用了如下事实：和为$\eta$与$\eta + d\eta$的两个平面之间的距离是$\frac{d\eta}{\sqrt3}$。

等号成立要求$F$与$\theta$无关。@foschi2007证明了只有形如$e^{-a|x|^2 + b \cdot x + c}$的函数具有这一性质。
:::

::: solution exr:hrs-carleson-sjolin
我们引用对所有$a > 0$成立的$L^4(\mathbb{R}^2)$界，并证明其余部分。由于指数$a$依赖于$p$，我们逐层插值。设$\varphi_k$是在给定$a$下@eq:hrs-shells的壳层。用$\lVert \varphi_k \rVert_{p \to p}$表示乘子为$\varphi_k$的算子在$L^p$上的范数。

*一个壳在$L^4$上。* 我们断言，对$0 < \varepsilon < 1$，$\lVert \varphi_k \rVert_{4 \to 4} \le C_\varepsilon 2^{\varepsilon k}$成立。设$\Psi(s) = \tilde\varphi(2^k(1 - s))$和$\Theta(t) = \int_t^\infty (\tau - t)^{-\varepsilon} \, \Psi''(\tau) \, d\tau$。积分$\int_s^\tau (t - s)^\varepsilon (\tau - t)^{-\varepsilon} \, dt$等于$c_\varepsilon (\tau - s)$，其中$c_\varepsilon > 0$。所以
$$ \Psi(s) = \int_s^\infty (\tau - s) \, \Psi''(\tau) \, d\tau = \frac{1}{c_\varepsilon} \int_s^\infty (t - s)^\varepsilon \, \Theta(t) \, dt , \qquad \varphi_k(\xi) = \frac{1}{c_\varepsilon} \int_0^1 (t - |\xi|^2)_+^\varepsilon \, \Theta(t) \, dt . $$
这里 $y_+ = \max(y, 0)$，且对$t > 1$有 $\Theta(t) = 0$。乘子 $(t - |\xi|^2)_+^\varepsilon$ 等于$\varepsilon$阶平均的乘子（半径为 $\sqrt t$）的 $t^\varepsilon$ 倍。根据引用的界，对$0 < t \le 1$，它在 $L^4$ 上的范数至多为 $C_\varepsilon$。所以 $\lVert \varphi_k \rVert_{4 \to 4} \le C_\varepsilon \int_0^1 |\Theta| \, dt$。作代换 $v = 2^k(1 - t)$ 得 $\Theta(t) = 2^{k(1 + \varepsilon)} \theta(v)$，其中 $\theta(v) = \int_{-\infty}^v (v - u)^{-\varepsilon} \, \tilde\varphi''(u) \, du$。对$v < \frac12$，该函数为 $0$。它局部可积，且当 $v$ 较大时为 $O(v^{-2-\varepsilon})$，因为 $\int \tilde\varphi'' \, du = \int u \, \tilde\varphi'' \, du = 0$。因此 $\int_0^1 |\Theta| \, dt \le 2^{k\varepsilon} \int |\theta| \, dv$。

*一个壳在$L^\infty$上。* 范数至多为$\lVert \check\varphi_k \rVert_1$。当$k \ge 2$且$n = 2$时，我们将@eq:hrs-shell-kernel（满足$N = 1$）在$|x| \ge 1$上积分，并对$|x| \le 1$使用$|\check\varphi_k| \le C2^{-k}$。这得到
$$ \lVert \check\varphi_k \rVert_1 \le C \, 2^{-k} \Big( 1 + \int_{1 \le |x| \le 2^k} |x|^{-1/2} \, dx + 2^{2k} \int_{|x| > 2^k} |x|^{-5/2} \, dx \Big) \le C \, 2^{k/2} . $$

*插值与求和。* 设 $4 \le p \le \infty$。Riesz-Thorin 定理给出 $\lVert \varphi_k \rVert_{p \to p} \le C_\varepsilon 2^{\varepsilon k} 2^{k(\frac12 - \frac2p)}$，且对$n = 2$有 $\frac12 - \frac2p = a(p)$。对$2 \le p \le 4$，我们在 $L^4$ 和 $L^2$ 之间插值，范数至多为 $\max |\tilde\varphi|$，得到 $C_\varepsilon 2^{\varepsilon k}$。因此对$2 \le p \le \infty$
$$ \lVert B_1^a \rVert_{p \to p} \le C + \sum_{k \ge 2} 2^{-ka} \, \lVert \varphi_k \rVert_{p \to p} \le C + C_\varepsilon \sum_{k \ge 2} 2^{k(\max(a(p), 0) + \varepsilon - a)} . $$
当且仅当$\varepsilon < a - \max(a(p), 0)$时，它是有限的。对$p \le 2$，这些界由对偶性得出。
:::

::: solution exr:hrs-compute
程序`examples/N13/restriction`按$|k|^2$列出$k$阶的点，并应用@alg:hrs-energy。对每个满足$N(M) > 0$的$M$，结果等于$3 - \frac{3}{N(M)}$，正如@exr:hrs-equal所述。点的最大数目是$48$，在$M = 5525 = 5^2 \cdot 13 \cdot 17$和$M = 9425 = 5^2 \cdot 13 \cdot 29$处取得。最大值为$3 - \frac{3}{48} = 2.9375$。

没有其他系数能在以$0$为圆心、含$N$个点的圆上取得更大的值。设$A = \sum_k |c_k|^2$。对于$\frac N2$对$\{k, -k\}$中的每一对，令$s = |c_k|^2 + |c_{-k}|^2$和$g = |c_k| |c_{-k}|$，于是$g \le \frac s2$。$s$在所有配对上的总和为$A$。在@thm:hrs-zygmund的证明中，和$m \ne 0$至多为$2A^2 - \sum_k |c_k|^4 - 4 \sum g^2 = 2A^2 - \sum s^2 - 2 \sum g^2$，且$|b_0| \le 2 \sum g$。所以
$$ \lVert P \rVert_4^4 \le 2A^2 - \sum s^2 - 2 \sum g^2 + 4 \Big( \sum g \Big)^2 . $$
右边随每个$g$增大。令$g = \frac s2$，并使用$\sum s^2 \ge \frac2N A^2$。这得到$\lVert P \rVert_4^4 \le 3A^2 - \frac32 \sum s^2 \le (3 - \frac3N) A^2$。对所有圆合在一起，数值$3$仍是最优的，因为$3 - \frac3N$趋于$3$。
:::

::: solution exr:hrs-lean
在 Mathlib 中，第一部分是平面几何定理。由$12$个点组成的集合 `L` 及计数都是有限的，因此`decide`证明了其余部分。

```lean
import Mathlib.Analysis.InnerProductSpace.PiL2
import Mathlib.Geometry.Euclidean.Basic
import Mathlib.Tactic.NormNum

open EuclideanGeometry

/-- Two different circles in the plane have at most two common points. -/
theorem common_point {z w k l p : EuclideanSpace ℝ (Fin 2)} {r : ℝ}
    (hzw : z ≠ w) (hkl : k ≠ l)
    (hk : dist k z = r) (hl : dist l z = r) (hp : dist p z = r)
    (hk' : dist k w = r) (hl' : dist l w = r) (hp' : dist p w = r) :
    p = k ∨ p = l :=
  eq_of_dist_eq_of_dist_eq_of_finrank_eq_two (by simp) hzw hkl
    hk hl hp hk' hl' hp'

/-- The integer points on the circle with radius 5 around 0. -/
def L : Finset (ℤ × ℤ) :=
  (Finset.Icc (-5) 5 ×ˢ Finset.Icc (-5) 5).filter fun k => k.1 ^ 2 + k.2 ^ 2 = 25

example : L.card = 12 := by decide +kernel

theorem count :
    ∑ m ∈ (L ×ˢ L).image (fun p => p.1 + p.2),
      ((L ×ˢ L).filter fun p => p.1 + p.2 = m).card ^ 2 = 396 := by
  decide +kernel
```

该代码已用 Lean 4.36.0 和 Mathlib 检查过。选项`+kernel`将求值交给内核。
:::
