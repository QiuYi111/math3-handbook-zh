---
title: 答案与解法
---

## 自我检测

::: answer chk:unfm-models
1. $z \mapsto e^z$把带状区域映射到$H$上。所以$z \mapsto \frac{e^z - i}{e^z + i}$就是这样的映射。
2. 全纯映射$\mathbb{C} \setminus \{ 0 \} \to \mathbb{D}$是有界的，所以它在$0$处有可去奇点，并可延拓为有界整函数。因此它是常数。
3. $z + 1$没有不动点。映射$- 1/z$恰好固定满足$z^2 = -1$的点，而只有$i$属于$H$。
:::

::: answer chk:unfm-subharmonic
1. $|z|^2$在以$a$为圆心、$s$为半径的圆周上的平均值是$|a|^2 + s^2 \geq |a|^2$。在$|z| = \rho$上有$u = \rho^2$，所以$u_B = \rho^2$。
2. 由平均值性质，$|f(p)|$等于$f$在一个小圆周上平均值的模，后者不超过$|f|$的平均值。这就是局部判别法。
3. 它给出了$W'$的一个边界点。在紧致的$X$上，若$W = X$、$u = 1$和$h = 0$成立，则$\partial W = \varnothing$的条件成立，但$u \leq h$不成立。
:::

::: answer chk:unfm-perron
1. 常数$5$，因为它在$\mathcal{F}$中。
2. 是的，由@prop:unfm-max-subharmonic和@prop:unfm-poisson-modification可得。它包含所有常数，所以包络是$\infty$。
3. $\omega_\Omega = \frac{\log(\rho/|z|)}{\log(\rho/r)}$。当$\rho \to \infty$时，它趋于$1$。
:::

::: answer chk:unfm-green
1. $\log \left| \frac{z + i}{z - i} \right|$，由$z \mapsto \frac{z - i}{z + i}$和$- \log |w|$在$\mathbb{D}$上得到。
2. $|b - a| = |a - b|$和$|1 - \bar{a} b| = |1 - \bar{b} a|$，因为这两个数互为共轭。
3. 函数$z$在$X$上有界且全纯，并且不是常数。由@lem:unfm-liouville可知，$X$没有小的截断函数。所以@thm:unfm-green给出格林函数。
:::

::: answer chk:unfm-theorem
1. $f_p$在$q$附近是单射的，这是该命题的一部分。该估计对任意阶零点$m \geq 1$都成立，因为在$q$附近有$- m \log |z| \geq - \log |z|$。
2. $G_p = - \log |f|$，由@prop:unfm-green-disc及双全纯映射$f$得到。
3. @prop:unfm-dipole的第一部分。闭式$\sigma - d(\frac{\chi}{z})$不是$dS$。否则就会有一个函数只含一个一阶极点。它将是环面到$\mathbb{P}^1$的$1$度映射，即双全纯映射。
:::

::: answer chk:unfm-quotients
1. $\mathbb{D}$两种情况都是如此。两个群都由多于一个生成元自由生成，因此它们不是阿贝尔群。不是双曲型的曲面所对应的群是阿贝尔群。
2. 这个群是阿贝尔群。根据@prop:unfm-list，出现的阿贝尔群是$1$、$\mathbb{Z}$和$\mathbb{Z}^2$。
3. $\log \lambda = \frac{2 \pi^2}{\log 2} \approx 28.48$，所以$\lambda = e^{2 \pi^2/\log 2}$。
:::

::: answer chk:unfm-metrics
1. 度量是$2 m_{\mathbb{D}}$。常数因子$c$不改变$\Delta \log \lambda$，但会把$K$除以$c^2$。所以$K = - \frac{1}{4}$。
2. $\cosh d = 1 + \frac{2}{2 \cdot 1 \cdot 2} = \frac{3}{2}$，所以$d \approx 0.9624$。
3. 函数$e^f$不取值$0$，也不取值$1$，因为$e^g \neq 0$。由@thm:unfm-picard，它是常数。所以连续函数$f$的取值落在离散集合$c + 2 \pi i \mathbb{Z}$中，因此它是常数。$g$也一样。
:::

## 练习题

::: solution exr:unfm-automorphisms
1. 设$g(z) = az + b$。则$g(T(z)) = az + a + b$和$T(g(z)) = az + b + 1$。所以$a = 1$，$g$是平移。
2. 这里$\Gamma$由映射$z \mapsto z + n$组成。每个自同构都有一个提升$g(z) = az + b$，满足$g \Gamma g^{-1} = \Gamma$。映射$g T g^{-1}$是$z \mapsto z + a$，所以$a \mathbb{Z} = \mathbb{Z}$，$a = \pm 1$。取$w = e^{2 \pi i z}$和$c = e^{2 \pi i b}$，自同构就是$w \mapsto cw$和$w \mapsto c/w$，其中$c \neq 0$。它们都是自同构。
:::

::: solution exr:unfm-green-examples
1. $G_a(0) = - \log |a|$。曲线$G_a = t$是圆$|w| = e^{-t}$在 Möbius 映射$\varphi(z) = \frac{z - a}{1 - \bar{a} z}$下的原像。原像是一条圆或一条直线，又位于$\mathbb{D}$中，所以它是一条圆。
2. 设$\sqrt{z}$是实部为正的根。它把该区域映到右半平面，并把$1$映到$1$。然后$s \mapsto \frac{s - 1}{s + 1}$把该半平面映到$\mathbb{D}$，并把$1$映到$0$。所以$G_1(z) = \log \left| \frac{\sqrt{z} + 1}{\sqrt{z} - 1} \right|$。
:::

::: solution exr:unfm-curvature-examples
1. $\log \lambda = a \log |z|$是调和的，所以 $K = 0$。
2. $\Delta |z|^2 = 4$和$\lambda^2 = e^{2 |z|^2}$，所以$K = - 4 e^{- 2 |z|^2}$。
3. $\log \lambda = - \log \cos x$的二阶导数是$\frac{1}{\cos^2 x} = \lambda^2$，所以$K = -1$。该度量是$m_H$在$z \mapsto i e^{iz}$下的拉回。
:::

::: solution exr:unfm-classify
1. $\mathbb{D}$。如果$\mathbb{C}$或$\mathbb{P}^1$覆盖曲面，那么$\pi$将有界，从而是常数。
2. $\mathbb{D}$。该曲面不是紧致的，所以不能用$\mathbb{P}^1$覆盖。覆盖映射$\pi \colon \mathbb{C} \to \mathbb{C} \setminus \mathbb{Z}$将是一个非常数的整函数，且不取$0$和$1$，这与@thm:unfm-picard矛盾。
3. $\mathbb{D}$。由@prop:brc-plane-curve-genus，亏格为$3$。
4. $\mathbb{C}$。曲线通过坐标$x$与$\mathbb{C} \setminus \{ 0 \}$双全纯。
:::

::: solution exr:unfm-plane-not-disc
1. 双全纯映射把格林函数映为格林函数。圆盘由@prop:unfm-green-disc有格林函数，而$\mathbb{C}$由@prop:unfm-compact-no-green和@thm:unfm-green没有格林函数。
2. 由@prop:unfm-models，$\mathbb{C}$的无不动点自同构是平移，且它们可交换。在$H \cong \mathbb{D}$上，映射$z + 1$和$2z$都没有不动点，但$2(z + 1) \neq 2z + 1$。
3. 设$\lambda \, |dz|$是这样的度量。平移是等距，所以$\lambda$是常数。映射$z \mapsto 2z$把$\lambda$变为$2 \lambda$。所以$\lambda = 0$，这是不允许的。圆盘具有这一性质的度量$m_{\mathbb{D}}$。
:::

::: solution exr:unfm-smooth-subharmonic
1. 设$B = \{ |z| \leq \rho \}$和$v = u - u_B + \varepsilon |z|^2$在$B$上。在$\operatorname{int} B$中，有$\Delta v \geq 4 \varepsilon > 0$。在$\operatorname{int} B$的最大值处，两个二阶导数都至多为$0$。所以最大值在$\partial B$上，那里$v = \varepsilon \rho^2$。所以$u - u_B \leq \varepsilon \rho^2$在$B$上。设$\varepsilon \to 0$。
2. 对一个实值函数$\Delta = 4 \, \partial_z \partial_{\bar{z}}$而言。首先$\partial_{\bar{z}} \log(1 + f \bar{f}) = \frac{f \overline{f'}}{1 + f \bar{f}}$。然后
$$ \Delta \log(1 + |f|^2) = 4 \, \frac{f' \overline{f'} (1 + f \bar{f}) - f \overline{f'} f' \bar{f}}{(1 + f \bar{f})^2} = \frac{4 |f'|^2}{(1 + |f|^2)^2} . $$
3. 由第1和第2部分，$\log(1 + |f|^2)$是亚调和的。在紧致曲面上，它是常数。所以它的拉普拉斯算子是$0$，在每张坐标卡上$f' = 0$。
:::

::: solution exr:unfm-no-green
1. 设$h$是$X \setminus \{ p \}$上的正调和函数，在$p$处有对数极点。则$h \to \infty$在$p$处成立。在以$p$为中心的一个小开圆盘之外，该集合是紧致的，所以$h$在$X \setminus \{ p \}$上取到最小值。由@prop:unfm-maximum，$h$是常数，矛盾。
2. 设$h$是$\mathbb{C} \setminus \{ 0 \}$上的正调和函数，在$0$处有对数极点。$h$在$|z| < R$上的限制是正的。由@prop:unfm-green-disc，圆盘$|z| < R$的格林函数为$\log(R/|z|)$（在$z/R$处）。它是这类函数中最小的，所以对每个$R > |z|$都有$h(z) \geq \log(R/|z|)$。于是$h(z) = \infty$，矛盾。同样的论证适用于其他每个极点。
:::

::: solution exr:unfm-flat-cylinder
1. 由$w = e^z$得$|dw| = |w| \, |dz|$。所以$m = \frac{|dw|}{|w|}$。
2. 对每个$r$，长度为$\frac{2 \pi r}{r} = 2 \pi$。面积为$\int_1^R \frac{2 \pi t \, dt}{t^2} = 2 \pi \log R$。在这个度量下，$X$是周长为$2 \pi$的无限圆柱。
3. 现在$|dw| = 2 \pi |w| \, |dz|$，且$m = \frac{|dw|}{2 \pi |w|}$。所以度量依赖于覆盖映射的选取，只有双曲曲面的度量才以这种方式确定。
:::

::: solution exr:unfm-constant-maps
1. 设$\pi \colon M \to X$是一个模型给出的覆盖。全纯映射$f \colon \mathbb{P}^1 \to X$有一个提升$\tilde{f} \colon \mathbb{P}^1 \to M$，由@lem:unfm-cover知它是全纯的。若$f$不是常数，则$\tilde{f}$也不是常数，所以由@prop:rsurf-onto知$M$是紧致的。于是$M = \mathbb{P}^1$，由@prop:unfm-list得$X \cong \mathbb{P}^1$。
2. 将映射与$\mathbb{C} \to \mathbb{C}/\Lambda$复合。表面被$\mathbb{D}$覆盖，因此该复合映射具有一个全纯提升$\mathbb{C} \to \mathbb{D}$，该提升是常数。
:::

::: solution exr:unfm-hyperbolic-maps
1. 设$\pi_X$和$\pi_Y$是$\mathbb{D}$的覆盖。映射$f \circ \pi_X$有一个全纯提升$F \colon \mathbb{D} \to \mathbb{D}$，满足$\pi_Y \circ F = f \circ \pi_X$。设$\tilde{\gamma}$是$\gamma$到$\mathbb{D}$的提升。覆盖映射保持长度。因此$\gamma$的长度等于$\tilde{\gamma}$的长度，$f \circ \gamma = \pi_Y \circ F \circ \tilde{\gamma}$的长度等于$F \circ \tilde{\gamma}$的长度。这至多等于$\tilde{\gamma}$的长度，由@prop:unfm-hyperbolic-metric可知。
2. 由@ex:unfm-rings，覆盖映射的公式为$w = e^{2 \pi i z}$，定义在$H$上。取$y = \operatorname{Im} z$，得$|w| = e^{-2 \pi y}$，所以$\log(1/|w|) = 2 \pi y$，且$|dw| = 2 \pi |w| \, |dz|$。因此给定的度量拉回为$\frac{|dz|}{y} = m_H$。
3. 长度为$\frac{2 \pi r}{r \log(1/r)} = \frac{2 \pi}{\log(1/r)}$，它趋于$0$。
:::

::: solution exr:unfm-prove-perron
1. 取$v_n \in \mathcal{F}$，使$v_n(x_0) \to s(x_0)$且$w_n = (\max(v_1, \dots, v_n))_B$。由 Perron 族的这两条性质，$w_n \in \mathcal{F}$，所以$w_n \leq s$。最大值随$n$递增，由@prop:unfm-poisson-modification，函数$w_n$也递增。因为$v_n(x_0) \leq w_n(x_0) \leq s(x_0)$，所以在$x_0$处的极限是$s(x_0)$。
2. 由 Harnack 原理，$w$是调和的，因为$w(x_0) < \infty$。设$x_1 \in \operatorname{int} B$和$v_n' \in \mathcal{F}$，使$v_n'(x_1) \to s(x_1)$。令$w_n' = (\max(v_1, \dots, v_n, v_1', \dots, v_n'))_B$。它递增到一个函数$w'$，满足$w \leq w' \leq s$和$w'(x_1) = s(x_1)$。因为$w'(x_0) \leq s(x_0) < \infty$，$w'$是调和的。调和函数$w' - w \geq 0$在$x_0$处为$0$，所以由@prop:unfm-maximum知它是$0$。因此$w(x_1) = s(x_1)$。
3. 如果$s(x_0) < \infty$对$\operatorname{int} B$中某一点成立，那么由第2部分，$s$在$\operatorname{int} B$上是调和的。否则$s = \infty$在$\operatorname{int} B$上成立。所以$\{ s < \infty \}$和$\{ s = \infty \}$都是开集。因为$W$连通，所以两者中必有一个是$W$。
:::

::: solution exr:unfm-prove-uniformization
1. 在每个点附近，都有一个全纯函数$F$，满足$|F| = e^{-G_p}$：在$p$之外取$e^{- (G_p + i G_p^*)}$，它在某个圆盘上有共轭函数；在$p$附近取$z e^{- (k + i k^*)}$，满足$k = G_p + \log |z|$。连通集上的两个这样的函数，相差一个模为$1$的常数因子。所以这些函数的芽构成$X$的一个覆盖空间。因为$X$是单连通的，所以它有截面。该截面给出$f_p$。我们有$|f_p| < 1$，因为$G_p > 0$。
2. 设$a = f_p(q)$，$F = \frac{f_p - a}{1 - \bar{a} f_p}$，$h = - \log |F|$，并设$Z$是$F$的零点集。设$v \in \mathcal{F}_q$，$\varepsilon > 0$。那么对零点的任意阶数$m \geq 1$，在$q$处，以及$Z$的其他点处，$v - (1 + \varepsilon) h$趋于$- \infty$。它在某个紧集之外为负。由比较原理，它至多为$0$。所以$G_q \leq h$。在$p$处，这就是$G_q(p) \leq - \log |a| = G_p(q)$。交换$p$和$q$就得到等式。
3. $X \setminus Z$上的调和函数$h - G_q \geq 0$在$p$处是$0$，所以它是$0$。所以$h$在$q$之外有限，且$Z = \{ q \}$。即$f_p$只在$q$处取值$a$。这对每个$q \neq p$都成立，而值$0$只在$p$处取到。所以$f_p$是单射，且$X$与$f_p(X) \subseteq \mathbb{D}$双全纯。这是一个不同于$\mathbb{C}$的单连通区域。由@thm:rmt-riemann-mapping，它与$\mathbb{D}$双全纯。
:::

::: solution exr:unfm-prove-picard
1. 设$f$不取$a \neq b$。那么$\frac{f - a}{b - a}$是一个映射$\mathbb{C} \to \mathbb{C} \setminus \{ 0, 1 \}$。这个曲面有非阿贝尔群，所以它由$\mathbb{D}$覆盖。因为覆盖映射是局部双全纯的，提升$\mathbb{C} \to \mathbb{D}$是全纯的，又由 Liouville 定理知它是常数。所以$f$是常数。
2. $f$的一个不动点是$f \circ f$中的一个，因此$f$没有不动点，且$h$是整函数。它遗漏了$0$，也遗漏了$1$，因为$f(f(z)) = f(z)$会使$f(z)$成为$f$的不动点。所以$h$是一个常数$c \neq 0, 1$。
$$ f(f(z)) - z = c \, (f(z) - z) . $$
导数为$f'(z) \, (f'(f(z)) - c) = 1 - c \neq 0$。因此$f'$无零点，$f'(f(z))$也永不为$c$。整函数$f' \circ f$遗漏了$0$和$c$，所以它是常数。函数$f$不是常数，因为常数函数有不动点。所以$f(\mathbb{C})$是开集，$f'$在其上为常数，因而处处为常数。所以$f(z) = a z + b$。当没有不动点时，$a = 1$且$b \neq 0$。
:::

::: solution exr:unfm-curvature-comparison
1. 度量$\lambda_r \, |dz|$在$|z| < r$上是$m_{\mathbb{D}}$通过$z \mapsto z/r$的拉回，因此其曲率为$-1$。在$|z| \leq r$上，函数$\lambda$有界，并且当$|z| \to r$时$\lambda_r \to \infty$。所以$\lambda/\lambda_r$在点$z_0$处取得最大值。
$$ 0 \geq \Delta \log \lambda - \Delta \log \lambda_r = - K \lambda^2 - \lambda_r^2 \geq \lambda^2 - \lambda_r^2 . $$
所以$\lambda \leq \lambda_r$在$z_0$，然后在$|z| < r$。设$r \to 1$。
2. 设$m_1 = \lambda_1 \, |dz|$和$m_2 = \lambda_2 \, |dz|$是两种这样的度量。由@eq:unfm-metric-change可知，商$\lambda_1/\lambda_2$是定义在$X$上的函数。在其最大值处，$0 \geq \Delta \log \lambda_1 - \Delta \log \lambda_2 = \lambda_1^2 - \lambda_2^2$。因此$\lambda_1 \leq \lambda_2$处处成立，进而$X$上也成立。交换两种度量，可得$\lambda_1 = \lambda_2$。
:::

::: solution exr:unfm-exhaustion
1. 由@thm:unfm-uniformization对于$\Omega_n$，具有格林函数的曲面存在一个双全纯$g_n \colon \Omega_n \to \mathbb{D}$。经过$\mathbb{D}$的一个自同构后得到$g_n(p) = 0$。设$c$为在图表$z$中于$p$处的导数。由于$g_n$是单射的，故有$c \neq 0$。令$f_n = g_n/c$和$R_n = 1/|c|$。从$|w| < R_n$到$|w| < R_{n + 1}$的映射$F = f_{n + 1} \circ f_n^{-1}$具有$F(0) = 0$和$F'(0) = 1$。由$F(R_n \zeta)/R_{n + 1}$的施瓦茨引理得$R_n/R_{n + 1} \leq 1$。
2. 固定$m$。对$n \geq m$，映射$F_n = f_n \circ f_m^{-1}$在$|\zeta| < R_m$上满足条件$R = R_m$。因此这些映射在每个圆盘$|\zeta| \leq \rho < R_m$上有界，且上界为同一个数。由@thm:rmt-montel可知，存在一个子列在紧集上一致收敛，该子列中的$f_n$在$\Omega_m$上也一致收敛。对$m = 1, 2, \dots$重复此过程，每次都取前一子列的子列，并取对角线子列。该子列在每个$\Omega_m$的紧子集上一致收敛，而$X$的每个紧子集都包含在某个$\Omega_m$中。极限$f$在$p$处的导数为$1$，因此它在任何$\Omega_m$上都不恒为常数。由@cor:argp-univalent-limits可知它在每个$\Omega_m$上是单射，因此在$X$上也是单射。
3. $X$中的闭路径是紧集，因此位于某个$\Omega_m$内，并在其中可缩。所以$X$是单连通的，且与单连通区域$f(X) \subseteq \mathbb{C}$双全纯同构。这就是$\mathbb{C}$；或者由@thm:rmt-riemann-mapping可知，它与$\mathbb{D}$双全纯同构。
:::

::: solution exr:unfm-algebraic-functions
1. 设$\pi \colon M \to X$和$\Gamma$如@thm:unfm-quotients所示。设$x(t)$和$y(t)$是定义在$X$上的亚纯函数$x$和$y$分别与$\pi$的复合。它们满足$F = 0$，并且是不变的，因为对$g \in \Gamma$，有$\pi \circ g = \pi$。
2. 在亏格$0$时，我们有$M = X = \mathbb{P}^1$，所以$x(t)$和$y(t)$是有理函数（@prop:rsurf-sphere-functions）。在亏格$1$时，我们有$M = \mathbb{C}$和一个格$\Gamma$，所以它们是椭圆函数。
3. 假设$x(t)$不是常数。对$\mathbb{C}$中不含极限点的集合$E$，在其外部的每个$t$，$(x(t), y(t))$是@thm:brc-algebraic-function的开集$X_0 \subset X$中的一个点，其中$x$是局部坐标。由此得到映射$\varphi \colon \mathbb{C} \setminus E \to X$。它是全纯的，因为$x \circ \varphi = x(t)$在那里全纯。令$t_0 \in E$。当$t \to t_0$时，$x(t)$趋于一点$x_0 \in \mathbb{P}^1$。在$X$中，围绕$x_0$的小圆盘的原像是有限个互不相交的坐标圆盘。因此，$\varphi$把围绕$t_0$的去心圆盘映入其中某一个圆盘。在该圆盘的坐标下，$\varphi$有界，所以$t_0$处的奇点是可去的。因此$\varphi$延拓为全纯映射$\mathbb{C} \to X$。由于$X$是双曲的，$\varphi$有提升$\mathbb{C} \to \mathbb{D}$且为常数。于是$x(t)$是常数，矛盾。所以$x(t)$是常数$c$。多项式$F(c, y)$不为$0$，因为$F$是$y$中次数为正的不可约多项式，而$x - c$不能整除它。所以$y(t)$只取有限个值，因而是常数。
:::

::: solution exr:unfm-compute
1. 数值对圆盘是$0.7012$，对正方形是$0.7644$。正方形的格林函数在极点为$0$时，在$\mathbb{D}$上为正，并在$0$处有对数奇点。正方形的格林函数是$\mathbb{D}$，因此它不是更大的函数。
2. 这些数值为$0.9446$、$1.6296$和$2.3168$。半径每次加倍，数值约增长$\log 2$倍。这与$\log(R/|z|)$在$R = n/2$和$|z| = 4$时相符。这些数值不会保持有界，因为$\mathbb{C}$没有格林函数。
:::

::: solution exr:unfm-lean
两个命题都在 Mathlib 中。

```lean
import Mathlib.Analysis.Complex.CoveringMap

example : IsCoveringMap
    (fun z : ℂ ↦ (⟨Complex.exp z, z.exp_ne_zero⟩ : {z : ℂ // z ≠ 0})) := by
  exact Complex.isCoveringMap_exp

example (z w : ℂ) : Complex.exp z = Complex.exp w ↔
    ∃ n : ℤ, z = w + n * (2 * Real.pi * Complex.I) := by
  exact Complex.exp_eq_exp_iff_exists_int
```
:::
