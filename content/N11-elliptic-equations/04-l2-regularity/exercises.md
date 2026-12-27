---
title: 练习
---

$U$是$\mathbb{R}^n$的非空开子集，$D_k^h$是差商@eq:edq-quotient。

::: exercise exr:edq-square-root {level=1}
计算$u(x) = x |x|$在$\mathbb{R}$上当$h > 0$时的差商$D^h u$。证明它一致收敛到$2 |x|$。函数$u$在弱意义下有哪个二阶导数？
:::

::: exercise exr:edq-angles {level=1}
设$s$为角点函数@eq:edq-corner。对哪些角$\omega$，$\nabla s$在$S_\omega$的闭包上连续？对哪些角，$s \in H^3(S_\omega)$成立？别忘了使$s$成为多项式的那些角。
:::

::: exercise exr:edq-saddle {level=1}
在平面中对$u = x_1^2 - x_2^2$、$A = I$、$f = 0$、$m = 0$、$\rho = r$和$R = 2r$分别计算@eq:edq-caccioppoli的两边。右边比左边大多少倍？
:::

::: exercise exr:edq-line {level=1}
设$f \in L^2(0, 1)$，设$u \in H_0^1(0, 1)$是$-u'' = f$的弱解。由弱导数的定义直接证明$u' \in H^1(0, 1)$。然后对$f(x) = x^{-1/4}$求出$u$，并判断$u \in C^2[0, 1]$是否成立。
:::

::: exercise exr:edq-fourier {level=2}
用傅里叶变换证明$U = \mathbb{R}^n$和$p = 2$情形下的@prop:edq-quotients第2部分。只对某一个序列$h_j \to 0$假设该界成立。再证明：若$\partial_k u \in L^2(\mathbb{R}^n)$，则$h \to 0$时$\lVert D_k^h u \rVert \to \lVert \partial_k u \rVert$。
:::

::: exercise exr:edq-rectangle {level=2}
设$U = (0, a) \times (0, b)$。证明对一切$u \in H^2(U) \cap H_0^1(U)$都有$\int_U |D^2 u|^2 \, dx = \int_U (\Delta u)^2 \, dx$。先取正弦函数乘积的有限和。
:::

::: exercise exr:edq-liouville {level=2}
设$u$是$\mathbb{R}^n$上的有界调和函数。对$u$及其导数使用Caccioppoli不等式，证明$u$是常数。
:::

::: exercise exr:edq-lipschitz-wall {level=2}
在$(0, 1)$上解$-(a u')' = 0$，条件为$u(0) = 0$、$u(1) = 1$和$a(x) = 1 + |x - \frac12|$。证明$u \in H^2(0, 1)$，证明$u$不属于$C^2$类，并证明$u \notin H^3(0, 1)$。这个例子完善了本章的哪个定理？
:::

::: exercise exr:edq-neumann {level=2}
设$U = \{ x_n > 0 \}$和$f \in L^2(U)$，设$u \in H^1(U)$对一切$v \in H^1(U)$满足$\int_U (\nabla u \cdot \nabla v + uv) \, dx = \int_U f v \, dx$。

1. 用$v = -D_l^{-h} D_l^h u$检验$l < n$，并证明$\lVert \partial_l \nabla u \rVert \le \lVert f \rVert$。
2. 证明$u \in H^2(U)$，并证明在迹的意义下，$\partial U$上$\partial_n u = 0$。
:::

::: exercise exr:edq-hole {level=3}
设$n \ge 2$，设$A$在$B_R$上满足@eq:ewk-elliptic，设$u \in H^1(B_R)$是$-\operatorname{div}(A \nabla u) = 0$的弱解。矩阵$A$只是可测的。

1. 证明存在常数$C_1$，它只依赖于$n$、$a_0$和$a_1$，使得当$2\rho \le R$时$\int_{B_\rho} |\nabla u|^2 \, dx \le C_1 \int_{B_{2\rho} \setminus B_\rho} |\nabla u|^2 \, dx$成立。
2. 两边加上$C_1 \int_{B_\rho} |\nabla u|^2 \, dx$（“补洞”）。得出存在$C$和$\alpha > 0$，使得
$$ \int_{B_r} |\nabla u|^2 \, dx \le C \Big( \frac rR \Big)^{2\alpha} \int_{B_R} |\nabla u|^2 \, dx \qquad (0 < r \le R) . $$
:::

::: exercise exr:edq-curvature-neumann {level=3}
设$U \subset \mathbb{R}^2$有界，边界属于$C^2$类，设$v$在$\bar U$上属于$C^3$类，且在$\partial U$上满足$\partial_\nu v = 0$。证明@eq:edq-curvature成立，其中用切向导数$\partial_\tau v$代替$\partial_\nu v$。对凸区域上的Neumann问题，由此得到什么？
:::

::: exercise exr:edq-mixed {level=3}
设扇形$S_\omega$的角点处，在边$\theta = 0$上$u = 0$，在边$\theta = \omega$上$\partial_\nu u = 0$。求满足这些条件、且$\beta > 0$最小的调和函数$r^\beta g(\theta)$。对哪些$\omega$，它属于$H^2(S_\omega)$？在一条直边（$\omega = \pi$）上，当条件由一种变为另一种时，会发生什么？
:::

::: exercise exr:edq-drift {level=3}
设$b$可测，在球$B_R$中满足$|b| \le M$，且设$u \in H^1(B_R)$是$-\Delta u + b \cdot \nabla u = 0$的弱解。证明
$$ \int_{B_{R/2}} |D^2 u|^2 \, dx \le C \Big( M^2 + \frac{1}{R^2} \Big) \int_{B_R} |\nabla u|^2 \, dx $$
其中常数$C$只依赖于$n$。只用@thm:edq-interior来说明二阶导数存在，并用@lem:ewk-hessian得到估计。然后给出一个$1$维的反例，其中内球上$u \notin H^3$。
:::

::: exercise exr:edq-plate {level=3}
设$U$有界，$f \in L^2(U)$，设$u \in H_0^2(U)$是固定板问题（@prop:ewk-plate）中$\Delta^2 u = f$的弱解。证明对每个$V \Subset U$，都有$u \in H^4(V)$。先考虑$w = \Delta u$，它只在$L^2(U)$中，并把它磨光。
:::

::: exercise exr:edq-nirenberg {level=4 source=nirenberg1955}
Nirenberg针对任意偶数阶$2m$的方程使用了差商。设$W$有界且开，设$a_{\alpha\gamma}$在$\mathbb{R}^n$上有界且Lipschitz连续，其中$|\alpha| = |\gamma| = m$。令$a(u, v) = \sum_{\alpha, \gamma} \int a_{\alpha\gamma} \, \partial^\alpha u \, \partial^\gamma v \, dx$，假设对所有$v \in H_0^m(W)$有Gårding不等式$a(v, v) \ge c_0 \lVert v \rVert_{H^m}^2 - C_0 \lVert v \rVert^2$，其中$c_0 > 0$。设$f \in L^2(W)$，设$u \in H^m(W)$对所有$v \in H_0^m(W)$满足$a(u, v) = \int_W f v \, dx$。

1. 设$\zeta \in C_c^\infty(W)$和$w = \zeta u$。证明对一切$v \in H_0^m(W)$有$|a(w, v)| \le K \lVert v \rVert_{H^{m-1}}$，其中$K = C ( \lVert u \rVert_{H^m(W)} + \lVert f \rVert_{L^2(W)} )$。
2. 用$v = D_k^{-h} D_k^h w$作检验，并用与$h$无关的常数估计$\lVert D_k^h w \rVert_{H^m}$。
3. 得出对每个$V \Subset W$，都有$u \in H^{m+1}(V)$。
:::

::: exercise exr:edq-polygon {level=4 source=grisvard1985}
这是Grisvard多边形理论的第一步。设$\pi < \omega < 2\pi$和$\alpha = \frac\pi\omega$。设$f \in L^2(S_\omega)$，设$u \in H_0^1(S_\omega)$是$-\Delta u = f$的弱解。假设当$r > \frac12$时$u = 0$。证明存在数$c$，使得$u - c \, s \in H^2(S_\omega)$。

1. 设$\beta_j = j\alpha$，把$u = \sum_j u_j(r) \sin \beta_j \theta$和$f$按同样方式展开。令$r = e^t$、$u_j = r y_j$和$g_j = r f_j$。证明$\big( (\partial_t + 1)^2 - \beta_j^2 \big) y_j = -g_j$。
2. 利用$t$中的傅里叶变换，求一个解$\tilde y_j \in L^2(\mathbb{R})$，并给出$\beta_j^2 \tilde y_j$、$\beta_j \tilde y_j'$和$\tilde y_j''$在$L^2(\mathbb{R})$中不依赖于$j$的估计。
3. 证明$j \ge 2$时$\tilde y_j = y_j$。当$j = 1$时有什么不同？
:::

::: exercise exr:edq-grading {level=2 compute=true}
1. 由@ex:edq-rates中均匀网格的能量误差，求L形域角点处的指数$\alpha$。
2. 对$1 < g < \frac32$，你预计由@eq:edq-graded得到能量范数下的什么阶数？用`examples/N11/regularity`中的函数计算$g = 1.25$和$g = 1.5$的误差，并进行比较。
:::

::: exercise exr:edq-lean-parts {level=2 lean=true}
在Lean中证明整数上步长为$1$的法则@eq:edq-parts。若$v \colon \mathbb{Z} \to \mathbb{R}$在有限集之外为$0$，则对每个$u \colon \mathbb{Z} \to \mathbb{R}$都有$\sum_x u(x) ( v(x + 1) - v(x) ) = \sum_x v(x) ( u(x - 1) - u(x) )$。使用`finsum`。
:::

## 讨论

- 为什么每点处的一个数，即Laplace算子，就足以控制所有二阶导数，而且只是在平均意义下？
- 证明@thm:edq-interior的哪些步骤对波动方程不成立？哪些对热传导方程不成立？
- 一位工程师说：“我把网格处处加密，直到误差足够小。”什么时候这样做是浪费？如何从计算出的数值中看出？
- 项目：从一块橡胶或布料上剪出一个L形，然后拉其两个端点。第一次出现折痕或裂纹的位置在哪里？再尝试一个内角为圆弧形的情况。
