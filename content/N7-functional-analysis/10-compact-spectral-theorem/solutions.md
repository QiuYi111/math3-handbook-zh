---
title: 答案与解法
---

## 自我检测

::: answer chk:cst-examples
1. 对于$\lambda = 0$，解为$u = c_0 + c_1 x$，条件给出$c_0 = 0$和$c_1 = 0$。对于$\lambda = -\nu^2 < 0$，由$u(0) = 0$得$u = c \sinh(\nu x)$，由$u'(1) = c \nu \cosh\nu = 0$得$c = 0$。对于$\lambda = \omega^2 > 0$，有$u = c \sin(\omega x)$和$u'(1) = c \omega \cos\omega = 0$。因此$\omega = (n - \frac12) \pi$，特征值为$\lambda = (n - \frac12)^2 \pi^2$，对应的解为$\sin((n - \frac12) \pi x)$，其中$n \ge 1$。
2. 不是。由@prop:cst-string，当$\lambda \ne 0$时，$u = \lambda K u$恰好等价于$-u'' = \lambda u$。这里$-u'' = \pi^2 \sin(\pi x) + 4 \pi^2 \sin(2 \pi x)$，它不是$u$的倍数。另外$K u \ne 0$，因为$-(K u)'' = u \ne 0$。所以$K u$不是$u$的倍数。
3. $4/\pi^3 - \frac18 = 0.004006$。当$x = \frac12$时，对$n = 1, 3, 5, \ldots$，$\sin(n \pi/2)$等于$1, -1, 1, \ldots$，所以级数为$\frac{4}{\pi^3} (1 - \frac{1}{27} + \frac{1}{125} - \cdots)$。其各项符号交替、绝对值递减，因此和介于第一个和第二个部分和之间。于是第一项大于和$\frac18$。
:::

::: answer chk:cst-theorem
1. $T$的特征值为$1/n$，对应的特征向量为$\delta_n$，即$\ell^2$的单位向量，且$\lVert T \rVert = 1$。所以$\mu_n = 1/n$和$e_n = \delta_n$，相差模为$1$的因子。这里$\ker T = \{0\}$，且$e_n$是完备的。
2. 由@prop:cst-norm-eigenvalue，$1$或$-1$是特征值。由于$1$不是特征值，所以$-1$是特征值，且$\langle x, T x \rangle$在单位特征向量处取值为$-1$。
3. $T x = 0$恰好当且仅当$\langle u, x \rangle = \langle v, x \rangle = 0$，因为$u$和$v$线性无关。所以$\ker T = \{u, v\}^\perp$。另外$T u = u$和$T v = -v$，因此$\mu_1 = 1$、$\mu_2 = -1$、$e_1 = u$、$e_2 = v$（或者按相反顺序，因为$|\mu_1| = |\mu_2|$）。这个展开式就是$T$本身的公式。
:::

::: answer chk:cst-min-max
1. $K 1 = \frac12 x (1 - x)$，所以$R_K(1) = \langle 1, K 1 \rangle / \langle 1, 1 \rangle = \int_0^1 \frac12 x (1 - x) \, dx = \frac{1}{12} = 0.083333$。由@prop:cst-rayleigh-bound，它是$\mu_1 = 1/\pi^2 = 0.101321$的下界，且比它低了百分之$17.8$。检验函数$1$在端点处不为零，所以它离$\sin(\pi x)$很远。
2. 正特征值为$1, \frac13, \frac15, \ldots$，所以$\mu_1^+ = 1$和$\mu_2^+ = \frac13$，其中$e_1^+ = \delta_1$和$e_2^+ = \delta_3$。
3. 对于$j = 1$，该算法给出$\rho_1 = \max \{ R_T(x) : x \in E_m, \, x \ne 0 \}$。如果$E_m \subseteq E_{m'}$，那么在$E_{m'}$上取最大值时可选的向量更多，所以结果至少一样大。
:::

::: answer chk:cst-functions
1. 取$f(\mu) = \mu^2$且$\ker K = \{0\}$，则当$e_n = \sqrt2 \sin(n \pi x)$时$K^2 f = \sum_n \frac{1}{n^4 \pi^4} \langle e_n, f \rangle e_n$成立。特征值为$1/(n^4 \pi^4)$。
2. 模为$1, \frac12, \frac13, \ldots$，所以$s_1 = 1$、$s_2 = \frac12$和$s_3 = \frac13$。
3. 是：$V$是紧的，所以由@prop:fred-ideal，$V V^*$也是紧的。由@thm:sptr-adjoint和@prop:cst-volterra-norm，它的范数是$\lVert V^* \rVert^2 = \lVert V \rVert^2 = 4/\pi^2$。
:::

::: answer chk:cst-hilbert-schmidt
1. 不是。对于单位向量$\delta_n$，$\sum_n \lVert \delta_n \rVert^2 = \infty$。恒等算子也不是紧的，因为当$n \ne m$时$\lVert \delta_n - \delta_m \rVert = \sqrt2$，所以$(\delta_n)$没有收敛子列。
2. $\lVert T \rVert_{\mathrm{HS}}^2 = \int_0^1 \!\! \int_0^1 x^2 y^2 \, dy \, dx = \frac19$，所以$\lVert T \rVert_{\mathrm{HS}} = \frac13$。另外，$T f = \langle x, f \rangle \, x$的秩为一，唯一的非零特征值是$\lVert x \rVert^2 = \frac13$，所以$\lVert T \rVert = \frac13$也成立。秩为一时，这两种范数相等。
3. 对于完备正交系$(u_n)$，$\sum_n \lVert S T u_n \rVert^2 \le \lVert S \rVert^2 \sum_n \lVert T u_n \rVert^2 = \lVert S \rVert^2 \lVert T \rVert_{\mathrm{HS}}^2$。
:::

::: answer chk:cst-mercer
1. $x - y$不是，因为当$x \ne y$时，$k(y, x) = -k(x, y)$与$\overline{k(x, y)}$不同。另外对每个$x$，$k(x, x) = 0$。核$x y$是，因为$\sum_{i, j} \overline{c_i} x_i x_j c_j = |\sum_j c_j x_j|^2 \ge 0$。
2. 该核是$e^x e^y$，由同样的论证可知它是 Mercer 核。它的迹是$\int_0^1 e^{2x} \, dx = (e^2 - 1)/2 = 3.194528$。算子$T f = \langle e^x, f \rangle e^x$的秩为一，所以它唯一的非零特征值就是这个迹，即$\lVert e^x \rVert^2 = (e^2 - 1)/2$。
3. 不是。由@prop:cst-volterra-norm，它的奇异值为$1/((n - \frac12) \pi)$，而$\sum_n 1/((n - \frac12) \pi) = \infty$，与调和级数一样。它是希尔伯特-施密特算子，有$\lVert V \rVert_{\mathrm{HS}}^2 = \frac12$。
:::

::: answer chk:cst-integral-equations
1. 这里 $g = e_2/\sqrt2$，所以当 $n \ne 2$时 $\langle e_n, g \rangle = 0$。由 @thm:cst-hilbert-schmidt-solution 可知，解存在的条件恰好是 $\lambda \ne 4 \pi^2$。它是 $f = 4 \pi^2 \sin(2 \pi x) / (4 \pi^2 - \lambda)$。对于 $\lambda = n^2 \pi^2$（$n \ne 2$），可以加上 $\sin(n \pi x)$ 的任意倍数。
2. $N(100) = \lfloor 10/\pi \rfloor = \lfloor 3.183 \rfloor = 3$的特征值$\pi^2$、$4 \pi^2$和$9 \pi^2 = 88.8$位于$100$之下，而$16 \pi^2 = 157.9$不在其中。
3. 系数$\langle e_1, x \rangle = \sqrt2/\pi$不为$0$，且因子$\lambda \mu_1 / (1 - \lambda \mu_1) = \lambda/(\pi^2 - \lambda)$趋于无穷大。所以$\lVert f \rVert \to \infty$，且$f$接近$\sin(\pi x)$的一个大倍数。在闭形式中，分母含有$\sin\sqrt\lambda \to 0$。
:::

::: answer chk:cst-link-n4
1. 该问题的特征值为 $\lambda_n = n^2 \pi^2 / 4$，对应的特征函数为 $\sin(n \pi t / 2)$。因此 $T_G$ 的特征值为 $4/(n^2 \pi^2)$（$n \ge 1$）。
2. 对于$y = t (1 - t)$、$D(y, y) = \int_0^1 (1 - 2t)^2 + t^2 (1 - t)^2 \, dt = \frac13 + \frac{1}{30} = \frac{11}{30}$和$\langle y, y \rangle = \frac{1}{30}$。所以$R[y] = 11$，以及$\lambda_1 \le 11$。这个上限比$1 + \pi^2 = 10.8696$高$1.2$个百分点。
:::

## 解答

::: solution exr:cst-kernel-quadratic
1. $T f(x) = x^2 \int_0^1 f + \int_0^1 y^2 f(y) \, dy$，因此值域位于$x^2$和$1$的张成空间中，且二者都在值域中。对于$u = a x^2 + b$，
$$ T u = \Big( \frac{a}{3} + b \Big) x^2 + \frac{a}{5} + \frac{b}{3} . $$
在基 $(x^2, 1)$ 下，矩阵为 $\begin{pmatrix} 1/3 & 1 \\ 1/5 & 1/3 \end{pmatrix}$，其特征值为 $\mu = \frac13 \pm \frac{1}{\sqrt5}$，即 $0.780547$ 和 $-0.113880$。方程 $\frac{a}{3} + b = \mu a$ 给出 $b = \pm a/\sqrt5$，因此特征函数为 $x^2 \pm 1/\sqrt5$。其他特征向量位于 $\ker T$，即值域的正交补，因为 $T$ 是自伴算子。
2. 这个和是$\frac23 = \int_0^1 2 x^2 \, dx$。平方和为$2 (\frac19 + \frac15) = \frac{28}{45}$，且
$$ \lVert k \rVert_{L^2}^2 = \int_0^1 \!\! \int_0^1 (x^4 + 2 x^2 y^2 + y^4) \, dy \, dx = \frac15 + \frac29 + \frac15 = \frac{28}{45} , $$
如@prop:cst-hs-compact和@thm:cst-hilbert-schmidt-kernel所述。
3. 不能。Mercer 核给出正算子，而$T$有负的特征值$\frac13 - \frac{1}{\sqrt5}$。直接来看，在点$0$和$1$处，矩阵$\begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}$的行列式为$-1$，因此它不是半正定的。
:::

::: solution exr:cst-hs-volterra
由@prop:cst-volterra-norm和@thm:cst-hilbert-schmidt-kernel可知，
$$ \lVert V^* V \rVert_{\mathrm{HS}}^2 = \int_0^1 \!\! \int_0^1 \big( 1 - \max(x, y) \big)^2 \, dy \, dx = 2 \int_0^1 x (1 - x)^2 \, dx = 2 \cdot \frac{1}{12} = \frac16 , $$
因为当$y \le x$时，被积函数是$(1 - x)^2$。$V^* V$的特征值是$4/((2n - 1)^2 \pi^2)$，所以由@prop:cst-hs-compact得$\sum_n 16/((2n - 1)^4 \pi^4) = \frac16$，从而$\sum_n (2n - 1)^{-4} = \pi^4/96$。
:::

::: solution exr:cst-rayleigh-second
1. 设 $s = x - \frac12$。则 $x (1 - x) = \frac14 - s^2$ 和 $1 - 2x = -2s$，所以 $f$ 是关于 $s$ 的奇函数。当 $n$ 为奇数时，$\sin(n \pi x) = \sin(n \pi/2 + n \pi s) = \pm \cos(n \pi s)$ 是关于 $s$ 的偶函数。因此乘积关于 $s$ 是奇函数，它在 $-\frac12 \le s \le \frac12$ 上的积分为 $0$。
2. $K f$在条件$u(0) = u(1) = 0$下解$-u'' = f$，由此得
$$ K f(x) = \frac{x}{60} - \frac{x^3}{6} + \frac{x^4}{4} - \frac{x^5}{10} , \qquad \langle f, K f \rangle = \frac{1}{8400} , \qquad \langle f, f \rangle = \frac{1}{210} . $$
所以 $R_K(f) = \frac{1}{40} = 0.025$。由第1部分及 @eq:cst-string-expansion得 $\langle f, K f \rangle = \sum_{n \text{ even}} \mu_n |\langle e_n, f \rangle|^2 \le \mu_2 \lVert f \rVert^2$。因此 $R_K(f) \le \mu_2 = 1/(4 \pi^2) = 0.0253303$，而该界比实际值低$1.3$%。函数 $f$ 的形状与 $\sin(2 \pi x)$ 相同：它在 $(0, \frac12)$ 上为正，在 $(\frac12, 1)$ 上为负。
:::

::: solution exr:cst-volterra-square
1. 由@thm:sptr-adjoint得$T^* = (V^*)^2$。设$w = V^2 u$和$z = (V^*)^2 w = T^* T u$。则$w'' = u$和$w(0) = w'(0) = 0$。由于$V^* g(x) = \int_x^1 g$，有$(V^* g)' = -g$和$V^* g(1) = 0$，因此$z'' = w$和$z(1) = z'(1) = 0$。现在设$T^* T u = \mu u$，且$u \ne 0$。则$\mu \lVert u \rVert^2 = \lVert T u \rVert^2 > 0$，因为$V$是一对一的（@prop:bop-volterra-range）。所以$u = z/\mu$连续，进而是$C^4$类函数。由$\mu u = z$得：$\mu u'''' = w'' = u$、$u(1) = u'(1) = 0$、$\mu u''(0) = w(0) = 0$和$\mu u'''(0) = w'(0) = 0$。
2. 设 $\kappa = \mu^{-1/4}$。方程 $u'''' = \kappa^4 u$的解为 $u = A \cos\kappa x + B \sin\kappa x + C \cosh\kappa x + D \sinh\kappa x$。在 $0$处的条件给出 $C = A$和 $D = B$。在 $1$处的条件是
$$ A (\cos\kappa + \cosh\kappa) + B (\sin\kappa + \sinh\kappa) = 0 , \qquad A (\sinh\kappa - \sin\kappa) + B (\cos\kappa + \cosh\kappa) = 0 . $$
行列式是 $(\cos\kappa + \cosh\kappa)^2 - (\sinh^2\kappa - \sin^2\kappa) = 2 + 2 \cos\kappa \cosh\kappa$。因此，解 $u \ne 0$ 存在当且仅当 $1 + \cos\kappa \cosh\kappa = 0$，且此时解在因子上唯一。反之，对于这样的 $u$，令 $d = \mu u - T^* T u$。则 $d'''' = 0$ 满足相同的四个条件，所以 $d$ 是一个三次多项式，具有 $d''(0) = d'''(0) = 0$，一个线性函数具有 $d(1) = d'(1) = 0$，以及 $d = 0$。因此，$T^* T$ 的特征值是 $\kappa_n^{-4}$，均为单根，且 $s_n(T) = \kappa_n^{-2}$。
3. 二分法得到$\kappa_1 = 1.875104$和$\kappa_2 = 4.694091$，所以得到$s_1(T) = 0.284413$和$s_2(T) = 0.045383$。因此$\lVert V^2 \rVert = 0.284413$，小于$\lVert V \rVert^2 = 4/\pi^2 = 0.405285$。
:::

::: solution exr:cst-exp-kernel
1. 写出$u = A + B$，利用$A(x) = e^{-x} \int_0^x e^y f(y) \, dy$和$B(x) = e^x \int_x^1 e^{-y} f(y) \, dy$。然后写出$A' = -A + f$和$B' = B - f$，所以得到$u' = B - A$和$u'' = B - f + A - f = u - 2 f$。也写出$A(0) = 0$和$B(1) = 0$，因此得到$u'(0) = B(0) = u(0)$和$u'(1) = -A(1) = -u(1)$。
2. 设$T u = \mu u$，且$u \ne 0$。则$\mu \ne 0$，因为对连续函数$u$，$T u = 0$给出$u = \frac12 (-(T u)'' + T u) = 0$，而特征函数是连续的。所以$u = T u/\mu$是$C^2$类函数，满足$\mu (-u'' + u) = 2 u$以及那两个条件。因此$u'' = (1 - 2/\mu) u$。若$1 - 2/\mu = \nu^2 \ge 0$，则$u = a \cosh\nu x + b \sinh\nu x$（当$\nu = 0$时，为$a + b x$）。在$0$处的条件给出$a = \nu b$（或$b = a$），于是$u'(1) + u(1)$是$b$乘一个正数，所以$u = 0$。因此$1 - 2/\mu = -\omega^2$，且$\omega > 0$，进而$\mu = 2/(1 + \omega^2)$。然后$u = a \cos\omega x + b \sin\omega x$，且$a = \omega b$，并由$u'(1) = -u(1)$得
$$ b \big( (1 - \omega^2) \sin\omega + 2 \omega \cos\omega \big) = 0 , \qquad \tan\omega = \frac{2 \omega}{\omega^2 - 1} . $$
特征函数是 $\omega \cos\omega x + \sin\omega x$。反之，对于这样的 $\omega$，令 $d = T u - \mu u$。则 $-d'' + d = 0$，其中 $d'(0) = d(0)$ 和 $d'(1) = -d(1)$，且上述情况 $\nu = 1$ 给出 $d = 0$。
3. 前五个根是$\omega = 1.306542$、$3.673194$、$6.584620$、$9.631685$、$12.723241$，对应$\mu = 0.738811$、$0.138004$、$0.045088$、$0.021329$、$0.012279$。它们的和是$0.955511$。所有特征值都为正，所以$T$为正，由@exr:cst-mercer-positive知$k$是 Mercer 核。由@eq:cst-trace得所有特征值之和为$\int_0^1 1 \, dx = 1$。其余部分$0.044489$落在尾部：这些根接近$(n - 1) \pi$，且$\mu_n$按$2/((n - 1)^2 \pi^2)$衰减。
:::

::: solution exr:cst-periodic-kernel
1. 当$n \ge 1$时，$\int_0^1 t^2 \cos(2 \pi n t) \, dt = \frac{1}{2 \pi^2 n^2}$；而由$t$和$1$得$0$。所以$\int_0^1 g(t) \cos(2 \pi n t) \, dt = \frac{1}{4 \pi^2 n^2}$。另外$\int_0^1 g = 0$，由$g(1 - t) = g(t)$得正弦系数为$0$。由@thm:hilb-trig-complete，作变量代换$x = 2 \pi t - \pi$后，$g$在$L^2$中等于它的傅里叶级数之和。级数$\sum_n \cos(2 \pi n t)/(2 \pi^2 n^2)$一致收敛到一个连续函数，且$g$连续，并满足$g(0) = g(1)$。所以二者在每一点相等。
2. 利用$\cos(2 \pi n (x - y)) = \cos 2 \pi n x \cos 2 \pi n y + \sin 2 \pi n x \sin 2 \pi n y$，
$$ k(x, y) = \sum_{n \ge 1} \frac{1}{4 \pi^2 n^2} \big( c_n(x) c_n(y) + s_n(x) s_n(y) \big) , \qquad c_n = \sqrt2 \cos 2 \pi n x , \quad s_n = \sqrt2 \sin 2 \pi n x , $$
在$[0, 1]^2$上一致成立。所以$T_k c_n = c_n/(4 \pi^2 n^2)$，$T_k s_n = s_n/(4 \pi^2 n^2)$和$T_k 1 = 0$。由@thm:hilb-trig-complete，系$1, c_n, s_n$是完备的。所以特征值为$1/(4 \pi^2 n^2)$，每个的重数为$2$，且$\ker T_k$是$1$的张成空间。
3. 由周期性，$\lVert k \rVert_{L^2}^2 = \int_0^1 \int_0^1 g(x - y)^2 \, dy \, dx = \int_0^1 g(t)^2 \, dt = \frac{1}{720}$。由@prop:cst-hs-compact，$\frac{1}{720} = 2 \sum_n \frac{1}{16 \pi^4 n^4}$，所以$\sum_n 1/n^4 = 8 \pi^4/720 = \pi^4/90$。
:::

::: solution exr:cst-sqrt-k
1. 由@prop:cst-square-root可知，$\sqrt{K}$的特征值为$1/(n \pi)$，对应的特征函数为$\sqrt2 \sin(n \pi x)$，且$\ker \sqrt{K} = \ker K = \{0\}$。
2. 在特征函数构成的基底下，$\lVert \sqrt K \rVert_{\mathrm{HS}}^2 = \sum_n 1/(n^2 \pi^2) = \frac16$。但$\sum_n 1/(n \pi) = \infty$，所以$\sqrt K$不是迹类算子。
3. 由@thm:cst-hilbert-schmidt-kernel，$\sqrt K = T_h$，其中$h = \sum_n \frac{2}{n \pi} \sin(n \pi x) \sin(n \pi y)$在$L^2([0, 1]^2)$中，如@eq:cst-kernel-expansion所示。现在$2 \sin a \sin b = \cos(a - b) - \cos(a + b)$，所以
$$ h(x, y) = \frac1\pi \sum_n \frac{\cos(n \pi (x - y)) - \cos(n \pi (x + y))}{n} = \frac1\pi \Big( -\log \Big| 2 \sin \frac{\pi (x - y)}{2} \Big| + \log \Big| 2 \sin \frac{\pi (x + y)}{2} \Big| \Big) . $$
关于$\theta$的级数在$L^2[-\pi, \pi]$中收敛，且为$2\pi$-周期。函数$F(\pi (x \pm y))$在$[0, 1]^2$上满足$\int \!\! \int |F(\pi (x \pm y))|^2 \le \frac{1}{\pi} \int_{-\pi}^{\pi} |F|^2$，所以该代换使函数仍在$L^2([0, 1]^2)$中收敛。商中的因子$2$相互抵消。
:::

::: solution exr:cst-weyl-square
1. 将$-\Delta$作用于$\sin(m \pi x) \sin(n \pi y)$，得到它的$\pi^2 (m^2 + n^2)$倍。所以特征值为$\pi^2 (m^2 + n^2)$，且$\pi^2 (m^2 + n^2) \le t$当且仅当$m^2 + n^2 \le r^2$，其中$r = \sqrt t/\pi$。
2. 给每个被计数的点$(m, n)$分配单位正方形$[m - 1, m] \times [n - 1, n]$。这些正方形互不重叠，且都在四分之一圆盘$Q_r = \{ u, v \ge 0, \, u^2 + v^2 \le r^2 \}$内。所以$N(t) \le \pi r^2/4$。$Q_{r - \sqrt2}$中每一点都落在某个满足$m^2 + n^2 \le r^2$的点的正方形内，所以当$r > \sqrt2$时$N(t) \ge \pi (r - \sqrt2)^2/4$成立。两个界都等于$\pi r^2/4 = t/(4 \pi)$，相差一个趋于$1$的因子。
3. $m^2 + n^2 = 5$ 只适用于 $(1, 2)$ 和 $(2, 1)$，因此 $5 \pi^2$ 是二重的。$50 = 1 + 49 = 25 + 25 = 49 + 1$，所以 $50 \pi^2$ 的重数为 $3$，对应 $(1, 7)$、$(5, 5)$ 和 $(7, 1)$。此外，$65 = 1 + 64 = 16 + 49$ 给出重数 $4$。
:::

::: solution exr:cst-resonance
1. 一个解$f$是连续的，因为$f = 1 + \lambda K f$。所以$f$属于类$C^2$，具有$-f'' = \lambda f$和$f(0) = f(1) = 1$。给定的$f$满足$-f'' = \lambda f$，且$f(0) = f(1) = \cos(\sqrt\lambda/2)/\cos(\sqrt\lambda/2) = 1$。由@prop:cst-string的证明可知$f - 1 = \lambda K f$，因此它是一个解。当$\lambda \ne n^2 \pi^2$对所有$n$成立时，它是唯一的，依据@thm:cst-hilbert-schmidt-solution。
2. $\langle e_n, 1 \rangle = 2 \sqrt2/(n \pi)$ 对于奇数 $n$ 和 $0$ 对于偶数 $n$。对于 $\lambda = 5$，@eq:cst-solution 给出
$$ f(x) = 1 + \sum_{n \text{ odd}} \frac{20 \sin(n \pi x)}{n \pi (n^2 \pi^2 - 5)} . $$
在$x = \frac12$处，$f(\frac12) = 1/\cos(\sqrt5/2) = 2.285969$。取 $n \le 1, 3, 5, 7$ 时的部分和为 $2.307334$、$2.282019$、$2.287286$ 和 $2.285385$。
3. 对于$\lambda = n^2 \pi^2$，方程恰好可解当且仅当$\langle e_n, 1 \rangle = 0$，即当$n$为偶数时。对于$\lambda = 4 \pi^2$，第1部分的公式给出$f = \cos(2 \pi x - \pi)/\cos\pi = \cos(2 \pi x)$，所有解均为$\cos(2 \pi x) + c \sin(2 \pi x)$、$c \in \mathbb{C}$。
:::

::: solution exr:cst-normal
由@thm:fred-schauder可知，$T^*$ 是紧的，因此 $A$ 和 $B$ 也是紧的。它们是自伴的，且 $T = A + i B$。另外，
$$ 4 i (A B - B A) = (T + T^*)(T - T^*) - (T - T^*)(T + T^*) = 2 (T^* T - T T^*) = 0 . $$
应用 @thm:cst-spectral 到 $A$。然后 $H$ 是 $\ker A$ 与 $A$ 的非零特征值 $\alpha_j$ 的特征子空间 $E_j$ 的正交和，这些特征值是可数的，且每个特征子空间都是有限维的。由于 $A B = B A$、$B$ 将每个 $E_j$ 和 $\ker A$ 映射到自身。在 $E_j$ 上，$B$ 是一个在有限维空间上的自伴算子，因此 $E_j$ 有 $B$（@thm:spectral-real，@thm:spec-complex）的正交归一基作为特征向量。在 $\ker A$ 上，$B$ 是由 @prop:cst-invariant 得出的紧自伴算子，因此 @thm:cst-spectral 给出 $\ker A = (\ker A \cap \ker B) \oplus F$，其中 $F$ 由 $B$ 的特征向量张成，其特征值为 $\beta \ne 0$。

这些共同构成一个正交归一序列 $(e_n)$，具有 $A e_n = \alpha_n e_n$、$B e_n = \beta_n e_n$ 和 $(\alpha_n, \beta_n) \ne (0, 0)$。设 $\lambda_n = \alpha_n + i \beta_n \ne 0$，则 $T e_n = \lambda_n e_n$。$H$ 是 $\ker A \cap \ker B$ 与 $e_n$ 的闭包的正交和，并且在 $\ker A \cap \ker B$ 上满足 $T = 0$。因此 $T x = \sum_n \lambda_n \langle e_n, x \rangle e_n$ 由连续性得出。若 $|\lambda_n| \ge \varepsilon > 0$ 对无穷多个 $n$ 成立，则 $\lVert T e_n - T e_m \rVert^2 = |\lambda_n|^2 + |\lambda_m|^2 \ge 2 \varepsilon^2$ 对这些项成立，且 $(T e_n)$ 没有收敛子列。这与紧致性矛盾，故 $|\lambda_n| \to 0$。
:::

::: solution exr:cst-min-max-proof
取$e_m$中的@thm:cst-spectral作为$e_j^+$。对每个$x$，由@eq:cst-expansion得$\langle x, T x \rangle = \sum_m \mu_m |\langle e_m, x \rangle|^2$。

1. 从$E$到$\mathbb{K}^{n-1}$的线性映射$x \mapsto (\langle e_1^+, x \rangle, \dots, \langle e_{n-1}^+, x \rangle)$的核不等于$\{0\}$，因为$\dim E = n$。取核中的一个单位向量$x$。在$\langle x, T x \rangle$中略去含$\mu_m < 0$的项。$e_j^+$中含$j < n$的项为$0$，其余项满足$\mu_j^+ \le \mu_n^+$，因此由贝塞尔不等式得$\langle x, T x \rangle \le \mu_n^+ \sum_m |\langle e_m, x \rangle|^2 \le \mu_n^+$。所以$R_T$在$E$上的最小值至多为$\mu_n^+$。
2. 对于$x = \sum_{j \le n} c_j e_j^+ \ne 0$，$\langle x, T x \rangle = \sum_{j \le n} \mu_j^+ |c_j|^2 \ge \mu_n^+ \sum_j |c_j|^2 = \mu_n^+ \lVert x \rVert^2$。因此在该空间上，$R_T$的最小值为$\mu_n^+$，在$e_n^+$处取得。结合第1部分，@eq:cst-min-max中的最大值存在，且等于$\mu_n^+$。
3. 设 $T$ 有 $p < n$ 个正特征值。如同第1部分，$E$ 包含与 $e_1^+, \dots, e_p^+$ 正交的 $x \ne 0$。于是 $\langle x, T x \rangle$ 中只剩含 $\mu_m < 0$ 的项，故 $R_T(x) \le 0$。从而 @eq:cst-min-max 的右边至多为 $0$，所以该定理需要这个假设。
:::

::: solution exr:cst-mercer-proof
算子$T_k$是正的，因此所有$\mu_n$都是正的。

1. $e_n$ 是连续的，因此 $k_N$ 是连续的，且 $k_N(y, x) = \overline{k_N(x, y)}$。核 $\mu_n e_n(x) \overline{e_n(y)}$ 给出算子 $f \mapsto \mu_n \langle e_n, f \rangle e_n$。因此由 @eq:cst-expansion 得 $\langle f, T_{k_N} f \rangle = \sum_{n > N} \mu_n |\langle e_n, f \rangle|^2 \ge 0$。
2. $k_N(x, x)$是实数。假设$k_N(x_0, x_0) < 0$。由连续性可知存在$\varepsilon > 0$，使得$\operatorname{Re} k_N(x, y) < 0$在$|x - x_0|, |y - x_0| < \varepsilon$上成立。设$f \ge 0$为连续函数，不是$0$，且在该区间外满足$0$。则$\langle f, T_{k_N} f \rangle = \int \!\! \int f(x) \operatorname{Re} k_N(x, y) f(y) \, dy \, dx < 0$，与第1部分矛盾。
3. 由第2部分，对每个$N$有$\sum_{n \le N} \mu_n |e_n(x)|^2 \le k(x, x) \le C = \max_x k(x, x)$。由柯西-施瓦茨不等式，对$N < P$，
$$ \sum_{n = N+1}^{P} \mu_n |e_n(x)| \, |e_n(y)| \le \Big( \sum_{n > N} \mu_n |e_n(x)|^2 \Big)^{1/2} C^{1/2} . $$
4. 对于固定的$x$，当$N \to \infty$趋于无穷时，右边趋近于$0$，且在$y$上一致成立。因此该级数在$y$上绝对且一致收敛，收敛到一个连续函数$h_x$。对于$f \in L^2[a, b]$，逐项积分：$\int h_x(y) f(y) \, dy = \sum_n \mu_n \langle e_n, f \rangle e_n(x) = T_k f(x)$，由@thm:cst-hilbert-schmidt-solution的第一部分得证。所以$\int (h_x(y) - k(x, y)) f(y) \, dy = 0$对每个$f$成立，且$h_x = k(x, \cdot)$，因为两者均为连续函数。
5. 由第4部分，取$y = x$得$\sum_n \mu_n |e_n(x)|^2 = k(x, x)$。部分和连续，且递增收敛到连续的$k(x, x)$，因此由@prop:nsp-dini知其在$[a, b]$上一致收敛。故$\sup_x \sum_{n > N} \mu_n |e_n(x)|^2 \to 0$，并由第3部分知@eq:cst-mercer在$[a, b]^2$上绝对且一致收敛。以$\int |e_n|^2 = 1$为依据，对对角级数逐项积分，得@eq:cst-trace。
:::

::: solution exr:cst-weak-compactness
1. 设$s$为上确界，取$\lVert x_n \rVert \le 1$使$\langle x_n, T x_n \rangle \to s$。由@prop:wtop-sequential和@thm:hilb-riesz-frechet，存在子列弱收敛于某个$x$，且$\lVert x \rVert \le 1$。保留该子列。由@prop:fred-weak-to-norm，$T x_n \to T x$按范数收敛。于是
$$ \langle x_n, T x_n \rangle - \langle x, T x \rangle = \langle x_n, T x_n - T x \rangle + \langle x_n - x, T x \rangle \to 0 , $$
由于第一项至多为 $\lVert T x_n - T x \rVert$，且第二项由弱收敛趋于 $0$。所以 $\langle x, T x \rangle = s$。
2. 设$s > 0$。则$x \ne 0$，且$\langle x/\lVert x \rVert, T x / \lVert x \rVert \rangle = s/\lVert x \rVert^2 \le s$，所以$\lVert x \rVert = 1$。对每个$y$和实数$t$，有$\varphi(t) = \langle x + t y, T(x + t y) \rangle - s \lVert x + t y \rVert^2 \le 0$，其中$\varphi(0) = 0$。因此$\varphi'(0) = 2 \operatorname{Re} \langle y, T x - s x \rangle = 0$。取$y = T x - s x$，由此得$T x = s x$。
3. 由第2部分，$\langle x, T x \rangle \le 0$在球上成立，对$-T$也成立。因此对每个$x$有$\langle x, T x \rangle = 0$，且由@prop:sptr-numerical-norm得$\lVert T \rVert = 0$。对$M$，$\langle f, M f \rangle = \int_0^1 x |f|^2 \le \lVert f \rVert^2 \le 1$。对$f = \sqrt{n}$（在$[1 - 1/n, 1]$上）和$0$（在其余处），$\langle f, M f \rangle = 1 - 1/(2n)$，所以上确界为$1$。若$\langle f, M f \rangle = 1$且$\lVert f \rVert \le 1$，则$\int_0^1 (1 - x) |f|^2 \le \lVert f \rVert^2 - 1 \le 0$，因此$f = 0$几乎处处成立，矛盾。所以上确界取不到，第1部分不成立，因为$M$不是紧的。
:::

::: solution exr:cst-trace-basis
1. 设$R = \sqrt T$（@prop:cst-square-root）。则$\langle u_n, T u_n \rangle = \langle R u_n, R u_n \rangle = \lVert R u_n \rVert^2$。在一组完备的特征向量基（@cor:cst-eigenbasis）中，和为$\sum_n \mu_n = \operatorname{tr} T < \infty$，因此$R$是希尔伯特-施密特算子。和$\sum_n \lVert R u_n \rVert^2$与基无关，故对每个$(u_n)$都等于$\operatorname{tr} T$。
2. $\langle 1, K 1 \rangle = \frac{1}{12}$。对于$u_n = \sqrt2 \cos(n \pi x)$，$K u_n$满足$-w'' = u_n$，且$w(0) = w(1) = 0$，所以
$$ K u_n = \frac{\sqrt2}{n^2 \pi^2} \big( \cos(n \pi x) - 1 + (1 - (-1)^n) \, x \big) . $$
由$\int_0^1 x \cos(n \pi x) \, dx = ((-1)^n - 1)/(n^2 \pi^2)$，当$n$为偶数时得$\langle u_n, K u_n \rangle = 1/(n^2 \pi^2)$，当$n$为奇数时得$1/(n^2 \pi^2) - 8/(n^4 \pi^4)$。由@prop:cst-basel和@exr:cst-hs-volterra，总和为$\frac{1}{12} + \frac16 - \frac{8}{\pi^4} \cdot \frac{\pi^4}{96} = \frac16$。
3. 如同第1部分，$\sum_n \lVert R u_n \rVert^2 < \infty$，所以$R$是希尔伯特-施密特算子。在一组特征向量中，同一和为$\sum_n \mu_n$，所以$\sum_n s_n(T) = \sum_n \mu_n < \infty$。
:::

::: solution exr:cst-schmidt-best
1. $F$在$e_1, \dots, e_{N+1}$张成空间上的限制把$N + 1$维空间映到至多$N$维的空间，因此其核不等于$\{0\}$。设$x = \sum_{n \le N+1} c_n e_n$是其中的单位向量。则$\lVert (T - F) x \rVert^2 = \lVert T x \rVert^2 = \sum_{n \le N+1} s_n^2 |c_n|^2 \ge s_{N+1}^2$。若$T$至多有$N$个奇异值，令$s_{N+1} = 0$。
2. 由@thm:cst-schmidt，前$N$项给出一个秩为$N$的算子，它与$T$的距离为$s_{N+1}$。因此$s_{N+1}(T)$是$T$到秩至多为$N$的算子的最小距离。
3. 设$A_{m-1}$和$B_{n-1}$是第2部分中秩为$m - 1$和$n - 1$的最佳逼近。它们的和的秩至多为$m + n - 2$，所以
$$ s_{m+n-1}(A + B) \le \lVert A - A_{m-1} \rVert + \lVert B - B_{n-1} \rVert = s_m(A) + s_n(B) . $$
现在取$A = T - F$和$B = F$，以及$m = j$和$n = N + 1$。由于$s_{N+1}(F) = 0$，对每个$j$都有$s_{j+N}(T) \le s_j(T - F)$。算子$T - F$是希尔伯特-施密特算子，因为$F$是有限秩的，而@prop:cst-hs-compact给出$\lVert T - F \rVert_{\mathrm{HS}}^2 = \sum_j s_j(T - F)^2 \ge \sum_{n > N} s_n(T)^2$。
4. 核$\sum_{j \le N} a_j(x) b_j(y)$属于秩至多为$N$的算子$f \mapsto \sum_j \langle \overline{b_j}, f \rangle a_j$。由@thm:cst-hilbert-schmidt-kernel及第3部分可知，其在$L^2$中到$k$的距离至少为$(\sum_{n > N} s_n^2)^{1/2}$。@eq:cst-schmidt对$T_k$的前$N$项具有核$\sum_{n \le N} s_n \tilde e_n(x) \overline{e_n(y)}$，其余部分的希尔伯特-施密特范数为$(\sum_{n > N} s_n^2)^{1/2}$。因此它们达到了该上界。
:::

::: solution exr:cst-mercer-positive
$\varphi_{\varepsilon, i}$是实数，而$\langle f, T_k f \rangle \ge 0$给出
$$ \sum_{i, j} \overline{c_i} c_j \int \!\! \int \varphi_{\varepsilon, i}(x) \, k(x, y) \, \varphi_{\varepsilon, j}(y) \, dy \, dx \ge 0 . $$
因为$\varphi_{\varepsilon, i} \ge 0$且积分$1$为1，所以二重积分与$k(x_i, x_j)$的差至多为$|k(x, y) - k(x_i, x_j)|$在$|x - x_i| \le \varepsilon$和$|y - x_j| \le \varepsilon$上的最大值。当$\varepsilon \to 0$时，这个差趋于$0$，因为$k$一致连续。取极限得$\sum_{i, j} \overline{c_i} k(x_i, x_j) c_j \ge 0$。重复的点可以合并，方法是把它们的系数相加，所以该条件对所有点都成立。
:::

::: solution exr:cst-compute
1. @alg:cst-kernel的程序给出这些值。对于$n = 1000$，这些值来自第3部分的闭式，与$n = 10$和$100$的程序结果一致。

| $n$ | $\nu_1$ | $\nu_2$ | $\nu_3$ | 和 |
|---|---|---|---|---|
| 10 | 0.10215865 | 0.02618034 | 0.01212960 | 0.165 |
| 100 | 0.10132952 | 0.02533863 | 0.01126625 | 0.16665 |
| 1000 | 0.10132127 | 0.02533038 | 0.01125799 | 0.1666665 |
| 精确值 | 0.10132118 | 0.02533030 | 0.01125791 | 0.1666667 |

这些误差都是正数。当$j = 1$时，$n^2$乘以误差分别为$0.08375$、$0.08334$和$0.08333$。所以误差接近$1/(12 n^2)$。
2. 所有特征值的和等于矩阵的迹，$\frac1n \sum_{i=1}^{n-1} x_i (1 - x_i) = \frac16 - \frac{1}{6 n^2}$。这是$\int_0^1 x (1 - x) \, dx$的梯形法则，其误差为$-\frac{1}{6 n^2}$。
3. 在端点处，核为$0$。在内部节点处，$a_{ij} = \frac1n k(x_i, x_j) = \frac{1}{n^3} \min(i, j) (n - \max(i, j))$。大小为$n - 1$的二阶差分矩阵$D$，对角线上为$2$，邻侧为$-1$，其逆矩阵为$\min(i, j)(n - \max(i, j))/n$。所以$a = (n^2 D)^{-1}$。$D$的特征值为$4 \sin^2(j \pi/(2 n))$，所以
$$ \nu_j = \frac{1}{4 n^2 \sin^2(j \pi / (2 n))} = \frac{1}{j^2 \pi^2} + \frac{1}{12 n^2} + O\Big( \frac{j^2}{n^4} \Big) . $$
这解释了第1部分：每个小特征值大约偏大$1/(12 n^2)$。$D$的最大特征值接近$4$，所以靠后的$\nu_j$接近$1/(4 n^2)$，远小于$1/(j^2 \pi^2)$。因此总和小于$\frac16$。
:::

::: solution exr:cst-lean
一个经 Mathlib 检验的解是

```lean
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (T : E →L[ℂ] E) (hT : IsCompactOperator T) (hs : (T : E →ₗ[ℂ] E).IsSymmetric) :
    (⨆ μ, Module.End.eigenspace (T : Module.End ℂ E) μ).topologicalClosure = ⊤ :=
  Submodule.topologicalClosure_eq_top_iff.mpr
    (ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot hT hs)

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (T : E →L[ℂ] E) (hT : IsCompactOperator T) (hs : (T : E →ₗ[ℂ] E).IsSymmetric)
    (h : ∀ μ, Module.End.HasEigenvalue (T : Module.End ℂ E) μ → μ = 0) : T = 0 :=
  (ContinuousLinearMap.eq_zero_of_forall_hasEigenvalue_eq_zero hT hs).mp h
```

第一个陈述是@thm:cst-spectral的第3部分：$\ker T$是$0$的特征空间，所以$H$是所有特征空间之和的闭包。第二个陈述是步骤3中过程立即停止的情形：如果$\mu_1 = 0$，那么$\lVert T \rVert = |\mu_1| = 0$。
:::
