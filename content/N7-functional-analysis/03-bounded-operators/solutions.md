---
title: 答案与解法
---

## 自测

::: answer chk:bop-examples
1. $V x^2 = x^3/3$和$M x^2 = x^3$。对于$K x^2$，解$-u'' = x^2$，边界条件$u(0) = u(1) = 0$。再得$u = -x^4/12 + a x + b$，其中$b = 0$且$a = \frac1{12}$，所以$K x^2 = (x - x^4)/12$。
2. $S x = (0, 1, 2, 3, 0, \ldots)$，所以$S^* S x = x$。$S^* x = (2, 3, 0, \ldots)$，所以$S S^* x = (0, 2, 3, 0, \ldots)$。
3. 对$y < x$，$V f(x) - V f(y) = \int_y^x f = \int_0^1 \mathbb{1}_{[y, x]} f$。由柯西-施瓦茨不等式，其绝对值至多为$\lVert \mathbb{1}_{[y, x]} \rVert \, \lVert f \rVert = \sqrt{x - y} \, \lVert f \rVert$。所以$V f$一致连续。
:::

::: answer chk:bop-norm
1. 对角矩阵把$(x_1, x_2)$映为$(3 x_1, -4 x_2)$，所以它的范数至多为$4$；取$e_2$可得$4$。对行，由柯西-施瓦茨不等式有$|x_1 + 2 x_2 + 2 x_3| \le 3 \lVert x \rVert_2$，等号在$x = (1, 2, 2)/3$处取到。所以其范数为$3$，即该行的欧几里得范数。
2. $|2 - x| \le 2$在$[0, 1]$上成立，且对每个$c > 0$，$|2 - x| > 2 - c$在$[0, c)$上成立，所以$\lVert g \rVert_\infty = 2$。由@prop:bop-mult-norm，得$\lVert M_g \rVert = 2$。对$f \ne 0$，只要$x > 0$且$f(x) \ne 0$，就有$(2 - x)^2 f(x)^2 < 4 f(x)^2$，而且这构成一个正测度集。所以$\lVert M_g f \rVert < 2 \lVert f \rVert$。
3. $\lVert T_y x \rVert = |\varphi(x)| \, \lVert y \rVert$。对$\lVert x \rVert \le 1$取上确界。
:::

::: answer chk:bop-inverse
1. 利用$\lambda = 1$和$g = e^x$，得到$f(x) = e^x + \int_0^x e^{x - y} e^y \, dy = (1 + x) e^x$。验证：$V f(x) = \int_0^x (1 + y) e^y \, dy = x e^x$，且$f - V f = e^x$。
2. 是的。在$g(x) = x + 2 \ge 2$下，$M + 2 I = M_g$成立。由@exr:bop-mult-range可知其逆为$M_{1/(x + 2)}$，由@prop:bop-mult-norm可知其范数为$\lVert 1/(x + 2) \rVert_\infty = \frac12$。
3. $\lVert \lambda V \rVert = 2 |\lambda|/\pi$除以@ex:bop-volterra-norm，且当$|\lambda| < \pi/2$成立时，这小于$1$。对于更大的$|\lambda|$，我们需要幂次的界$V^n$。
:::

::: answer chk:bop-dual
1. 该泛函是$\varphi_b$，其中$b = (1, -2, 3, 0, \ldots)$。它在$\ell^1$上的范数为$\lVert b \rVert_\infty = 3$，在$\ell^2$上的范数为$\lVert b \rVert_2 = \sqrt{14}$，在$c_0$上的范数为$\lVert b \rVert_1 = 6$。
2. 这里$b_k = 2^{-k}$。在$\ell^1$上，范数为$\lVert b \rVert_\infty = \frac12$，在$e_1$处取到。在$\ell^2$上，范数为$(\sum_k 4^{-k})^{1/2} = 1/\sqrt3$，在$x = b/\lVert b \rVert_2$处取到。在$c_0$上，范数为$\lVert b \rVert_1 = 1$，但取不到：若$\sum_k 2^{-k} x_k = 1$且$|x_k| \le 1$，则对所有$k$都有$x_k = 1$。
3. 在最后一步：$c_{00}$在$\ell^p$中稠密，其中$p < \infty$。在$\ell^\infty$中，序列$(1, 1, \ldots)$与$c_{00}$的距离为$1$。
:::

::: answer chk:bop-measures
1. 这个测度是$\delta_0 + \delta_{1/2} + \delta_1$，总变差为$3$。因此范数是$3$，且$u = 1$达到该范数。
2. 这个测度是$x \, dx - \delta_1$。两部分相互奇异，因此范数为$\int_0^1 x \, dx + 1 = \frac32$。该范数取不到：满足$u$和$|u| \le 1$且在$\frac32$处取值的函数，必须几乎处处满足$u = 1$，并且满足$u(1) = -1$，但没有连续的$u$能做到这一点。
3. 由$-|u| \le u \le |u|$和正性得$|f(u)| \le f(|u|)$。由$|u| \le \lVert u \rVert_\infty \cdot 1$得$f(|u|) \le \lVert u \rVert_\infty f(1)$。所以$\lVert f \rVert \le f(1)$，而$u = 1$使等号成立。
:::

::: answer chk:bop-kernel-range
1. $\ker S^* = \{ t e_1 : t \in \mathbb{R} \}$，且值域为$\ell^2$，因为$S^* (S x) = x$。两者都是闭集。
2. $F = x^{1/2}$绝对连续，且$F(0) = 0$，但$F'(x)^2 = 1/(4x)$不可积。所以$F' \notin L^2$，且$x^{1/2}$不在值域中。对$x^{3/4}$，$F'(x)^2 = \frac{9}{16} x^{-1/2}$可积，所以$x^{3/4} = V(\frac34 x^{-1/4})$在值域中。
3. $M + I = M_{x + 1}$，且$|x + 1| \ge 1$，所以$\lVert (M + I) f \rVert \ge \lVert f \rVert$，其中$c = 1$。$M - \frac12 I = M_{x - 1/2}$没有下界：对$f_n = \sqrt{n} \, \mathbb{1}_{[1/2, 1/2 + 1/n]}$，$\lVert f_n \rVert = 1$且$\lVert (M - \frac12 I) f_n \rVert^2 = n \int_0^{1/n} t^2 \, dt = 1/(3 n^2)$。
:::

::: answer chk:bop-isometry
1. 映射$P$是线性的，它只改变项的顺序，因此保持范数，且$P^2 = I$，所以它是满射。由极化恒等式，它保持内积。因此$P$是酉变换。
2. 不是。$S^* e_1 = 0$，而$\lVert e_1 \rVert = 1$。
3. $\langle f, u_1 \rangle = \frac12$. $\langle f, u_2 \rangle = \sqrt2 \int_0^{1/2} \cos(2\pi x) \, dx = 0$. $\langle f, u_3 \rangle = \sqrt2 \int_0^{1/2} \sin(2\pi x) \, dx = \sqrt2 \cdot 2/(2\pi) = \sqrt2/\pi$.
:::

## 练习题

::: solution exr:bop-mult-square
$\lVert g \rVert_\infty = 1$，所以由@prop:bop-mult-norm得$\lVert M_g \rVert = 1$。对$f \ne 0$，只要$0 < x < 1$且$f(x) \ne 0$，就有$x^4 f(x)^2 < f(x)^2$，所以$\lVert M_g f \rVert < \lVert f \rVert$。对$f = 1$，$\lVert M_g 1 \rVert^2 = \int_0^1 x^4 \, dx = \frac15$，所以比值为$1/\sqrt5 \approx 0.447$。对$f_n$，$\lVert f_n \rVert = 1$且
$$ \lVert M_g f_n \rVert^2 = n \int_{1 - 1/n}^1 x^4 \, dx = \frac{n}{5} \Big( 1 - \big( 1 - \tfrac1n \big)^5 \Big) \ge \big( 1 - \tfrac1n \big)^4 . $$
所以比值至少为$(1 - 1/n)^2$，且趋近于$1$。
:::

::: solution exr:bop-volterra-small
$V^2 1 = x^2/2$、$V^3 1 = x^3/6$和$V^2 x = V(x^2/2) = x^3/6$。于是$\lVert V^3 1 \rVert^2 = \int_0^1 x^6/36 \, dx = \frac1{252}$，所以$\lVert V^3 1 \rVert = 1/\sqrt{252} \approx 0.0630$。由于$\lVert 1 \rVert = 1$，这低于上界$1/3! \approx 0.167$。@prop:bop-volterra-powers的更精确上界$1/(2! \sqrt{30}) \approx 0.0913$更接近。
:::

::: solution exr:bop-functional-norm
这个测度是$\nu = \delta_0 + \delta_1 - 2 m$，其中$m$是勒贝格测度。三个部分两两奇异，因此$\lVert f \rVert = |\nu|([0, 1]) = 1 + 1 + 2 = 4$。范数取不到：满足$|u| \le 1$且取值为$4$的函数，必须几乎处处满足$u(0) = u(1) = 1$和$u = -1$，但不存在连续的$u$能做到这一点。设$u = -1$在$[\delta, 1 - \delta]$上，$u(0) = u(1) = 1$；且$u$在$[0, \delta]$和$[1 - \delta, 1]$上是线性的。两段线性部分的积分为$0$，所以$\int_0^1 u = -(1 - 2\delta)$，且$f(u) = 2 + 2 (1 - 2\delta) = 4 - 4\delta$。当$\delta = 0.02$时，这等于$3.92$。
:::

::: solution exr:bop-matrix-norm
$A^{\mathsf{T}} A$的行是$(1, 2)$和$(2, 5)$，特征值为$3 \pm 2\sqrt2 = (1 \pm \sqrt2)^2$。所以$\lVert A \rVert = 1 + \sqrt2 \approx 2.414$。在最大范数下，$\lVert A x \rVert_\infty \le \max(|x_1| + 2|x_2|, |x_2|) \le 3 \lVert x \rVert_\infty$，且$x = (1, 1)$给出$3$：范数是最大的行和$3$。在$\lVert \cdot \rVert_1$下，$\lVert A x \rVert_1 \le |x_1| + 3 |x_2| \le 3 \lVert x \rVert_1$，且$x = e_2$给出$3$：范数是最大的列和$3$。
:::

::: solution exr:bop-dual-c
1. $|f_a(x)| \le |a_0| \, |\lim x| + \sum_{k \ge 1} |a_k| |x_k| \le \lVert a \rVert_1 \lVert x \rVert_\infty$。对下界，固定$n$，令$x = (\operatorname{sgn} a_1, \dots, \operatorname{sgn} a_n, \operatorname{sgn} a_0, \operatorname{sgn} a_0, \ldots)$。则$\lim x = \operatorname{sgn} a_0$和$f_a(x) \ge |a_0| + \sum_{k \le n} |a_k| - \sum_{k > n} |a_k|$，后者趋于$\lVert a \rVert_1$。
2. $f$限制在$c_0$上的限制是某个$b \in \ell^1$对应的$\varphi_b$，且$b_k = f(e_k)$（@thm:bop-dual-ell1，@exr:nsp-dual-c0）。令$k \ge 1$和$a_0 = f(\mathbf{1}) - \sum_{k \ge 1} b_k$时$a_k = b_k$。对满足$L = \lim x$的$x = L \mathbf{1} + y$，
$$ f(x) = L f(\mathbf{1}) + \sum_{k \ge 1} b_k (x_k - L) = L a_0 + \sum_{k \ge 1} a_k x_k = f_a(x) . $$
若$f = f_a$，则$a_k = f(e_k)$对$k \ge 1$和$a_0 = f(\mathbf{1}) - \sum_{k \ge 1} a_k$成立，因此$a$是唯一的。
3. 两个不等距同构的空间，其对偶空间可以等距同构。所以对偶空间不能决定原空间。
:::

::: solution exr:bop-resolvent-lambda
由@prop:bop-volterra-powers，$\lambda^n V^n$在$y < x$上的核是$\lambda^n (x - y)^{n-1}/(n - 1)!$。积分算子之和的核是各算子核之和，对$N$归纳可得结论。对$f - 2 V f = x$，@thm:bop-volterra-inverse配以$\lambda = 2$给出
$$ f(x) = x + 2 \int_0^x e^{2(x - y)} y \, dy = x + \Big( \frac{e^{2x} - 1}{2} - x \Big) = \frac{e^{2x} - 1}{2} . $$
核对：$F = V f = (e^{2x} - 1)/4 - x/2$具有$F(0) = 0$，且$F' = f$与$x + 2 F = (e^{2x} - 1)/2$一致。
:::

::: solution exr:bop-schur-hilbert-kernel
核$1/(x + y)$是正的且对称的。由给定的积分$\int_0^\infty y^{-1/2}/(x + y) \, dy = \pi x^{-1/2}$，所以@prop:bop-schur的两个条件均成立，其中$\alpha = \beta = \pi$。因此$\lVert T \rVert \le \pi$成立。这是希尔伯特不等式的连续形式，且$\pi$仍是最佳常数。
:::

::: solution exr:bop-mult-range
1. 若$|g| \ge c$，则$1/g \in L^\infty$，且$M_{1/g} M_g = M_g M_{1/g} = I$。反之，设$R = M_g^{-1}$。则$\lVert f \rVert = \lVert R M_g f \rVert \le \lVert R \rVert \, \lVert M_g f \rVert$。令$0 < c < 1/\lVert R \rVert$和$A = \{ |g| < c \}$。若$m(A) > 0$，则由$f = \mathbb{1}_A$得$\lVert M_g f \rVert \le c \lVert f \rVert < \lVert f \rVert / \lVert R \rVert$，这是错误的。所以$|g| \ge c$几乎处处成立。
2. 若$g \ne 0$几乎处处成立，则$g f = 0$迫使$f = 0$几乎处处成立。若$Z = \{ g = 0 \}$有正测度，则$M_g \mathbb{1}_Z = 0$成立。为求密度，令$A_n = \{ |g| \ge 1/n \}$和$u \in L^2[0, 1]$。则$u \mathbb{1}_{A_n} = M_g (u \mathbb{1}_{A_n}/g)$，且$|u \mathbb{1}_{A_n}/g| \le n |u|$。集合$A_n$递增到满测度集，所以由单调收敛定理得$\lVert u - u \mathbb{1}_{A_n} \rVert \to 0$。
3. 值域是$\{ u : u/(x - \frac12) \in L^2[0, 1] \}$。由第2部分知它稠密。它不包含$1$，因为$1/(x - \frac12)^2$在$\frac12$附近不可积。稠密子空间若不是整个空间，就不是闭的。
:::

::: solution exr:bop-weighted-shift
1. $\lVert T x \rVert_2^2 = \sum_k w_k^2 x_k^2 \le \sup_k w_k^2 \lVert x \rVert_2^2$，且$T e_k = w_k e_{k+1}$给出$\lVert T \rVert \ge |w_k|$。还有$T^n e_k = w_k w_{k+1} \cdots w_{k+n-1} e_{k+n}$。因此由$n$，$T^n$又是一个加权移位，权重为这些乘积，同样的论证给出它的范数。
2. 对于$w_k = 1/k$，乘积为$1/(k (k + 1) \cdots (k + n - 1))$，在$k = 1$处最大，此时为$1/n!$。因此$\sum_n \lVert \lambda^n T^n \rVert \le e^{|\lambda|}$，而@prop:cmap-neumann使$I - \lambda T$可逆。
3. $(I - \lambda T)^{-1} e_1 = \sum_n \lambda^n T^n e_1 = \sum_{n \ge 0} (\lambda^n/n!) e_{n+1}$，即数列$(1, \lambda, \lambda^2/2!, \lambda^3/3!, \ldots)$。验证：若$y_{n+1} = \lambda^n/n!$，则对$n \ge 1$有$\lambda (T y)_{n+1} = \lambda \cdot \frac1n \cdot \lambda^{n-1}/(n - 1)! = y_{n+1}$，所以$y - \lambda T y = e_1$。
:::

::: solution exr:bop-unbounded-functional
1. $|f(x_n)| = n$，而$\lVert x_n \rVert = 1$，所以不存在$C$使$|f(x)| \le C \lVert x \rVert$对所有$x$成立。
2. 设$z \in X$，并令$v_n = x_n/n$。则$f(v_n) = 1$和$\lVert v_n \rVert = 1/n$。向量$z - f(z) v_n$在$\ker f$中，且趋于$z$。所以$\ker f$稠密。它不是整个$X$，因为$f(x_1) = 1$，所以它不是闭的。
:::

::: solution exr:bop-k-norm
函数$u = \sin(\pi x)/\pi^2$是$-u'' = \sin(\pi x)$的解，并满足$u(0) = u(1) = 0$。该问题两个解之差是线性的，且在两端取值为$0$，因此为$0$。由于$K f$在$f = \sin(\pi x)$时是该问题的解（第3.1节），故有$K \sin(\pi x) = \sin(\pi x)/\pi^2$。函数$K$的核为正且对称，因此@prop:bop-schur适用于$p = q = \sin(\pi x)$和$\alpha = \beta = 1/\pi^2$。所以$\lVert K \rVert \le 1/\pi^2$，而$f = \sin(\pi x)$给出等号。上界$1/\sqrt{90} \approx 0.1054$比$1/\pi^2 \approx 0.1013$高约$4\%$。
:::

::: solution exr:bop-hardy
1. 核为$1/x$，当$y < x$时；否则为$0$。于是$\int_0^x x^{-1} y^{-1/2} \, dy = 2 x^{-1/2}$，且$\int_y^\infty x^{-1} x^{-1/2} \, dx = 2 y^{-1/2}$。因此$\alpha = \beta = 2$，且$\lVert P \rVert \le 2$。
2. $\lVert f_\varepsilon \rVert^2 = \int_1^\infty x^{-1-2\varepsilon} \, dx = 1/(2\varepsilon)$. 对于 $x \ge 1$，
$$ P f_\varepsilon(x) = \frac1x \int_1^x y^{-1/2-\varepsilon} \, dy = \frac{x^{-1/2-\varepsilon} - x^{-1}}{\frac12 - \varepsilon} . $$
函数$x^{-1}$在$[1, \infty)$上的范数为$1$。由三角不等式，$\lVert P f_\varepsilon \rVert \ge (1/\sqrt{2\varepsilon} - 1)/(\frac12 - \varepsilon)$。所以$\lVert P f_\varepsilon \rVert / \lVert f_\varepsilon \rVert \ge (1 - \sqrt{2\varepsilon})/(\frac12 - \varepsilon)$，当$\varepsilon \to 0$时它趋于$2$。因此$\lVert P \rVert = 2$。
:::

::: solution exr:bop-bounded-below-open
1. $\lVert A x \rVert \ge \lVert T x \rVert - \lVert (T - A) x \rVert \ge (c - \lVert A - T \rVert) \lVert x \rVert$。所以以$T$为中心、半径为$c$的球由有下界的算子组成。
2. $\lVert (S - \lambda I) x \rVert \ge \lVert S x \rVert - |\lambda| \, \lVert x \rVert = (1 - |\lambda|) \lVert x \rVert$. 由于 $|\lambda| < 1$、$v \in \ell^2$ 和 $v \ne 0$，令 $y = (S - \lambda I) x$，于是有 $y_1 = -\lambda x_1$ 和 $y_{k + 1} = x_k - \lambda x_{k + 1}$。和 $\sum_k y_k \lambda^{k - 1}$ 绝对收敛，并且它是一个 telescoping 级数，收敛到 $-\lambda x_1 + \sum_{k \ge 1} (x_k \lambda^k - x_{k + 1} \lambda^{k + 1}) = 0$。由于 $v_k = \overline{\lambda}^{k - 1}$，该和是 $y$ 与 $v$ 的内积，因此 $y$ 与 $v$ 正交。由 @thm:bop-closed-range 知，像空间是闭的。它不包含 $v$，因为 $\langle v, v \rangle \ne 0$。
3. $S - \lambda I = -\lambda (I - S/\lambda)$和$\lVert S/\lambda \rVert = 1/|\lambda| < 1$。所以@prop:cmap-neumann使其可逆。
:::

::: solution exr:bop-dual-c0-attain
1. 若仅有$a_1, \dots, a_n$非零，则$a_1, \dots, a_n$的符号后接零项给出$\lVert a \rVert_1$。反之，设$\lVert x \rVert_\infty \le 1$和$\varphi_a(x) = \lVert a \rVert_1$。则$\sum_k (|a_k| - a_k x_k) = 0$中每一项至少为$0$，因此在$a_k \ne 0$处有$|x_k| = 1$。由于$x_k \to 0$，仅有有限个$a_k$非零。
2. 若$|b_k| = \lVert b \rVert_\infty$，则$x = (\operatorname{sgn} b_k) e_k$达到范数。反之，设$b \ne 0$，$\lVert x \rVert_1 \le 1$和$\varphi_b(x) = \lVert b \rVert_\infty$。则$\lVert b \rVert_\infty \le \sum_k |b_k| |x_k| \le \lVert b \rVert_\infty \sum_k |x_k| \le \lVert b \rVert_\infty$。所以只要$x_k \ne 0$，就有$|b_k| = \lVert b \rVert_\infty$，且存在$x_k \ne 0$。
3. 对于$b \ne 0$，设$x_k = \operatorname{sgn}(b_k) |b_k|^{q-1}/\lVert b \rVert_q^{q-1}$，为@thm:bop-dual-ellp证明的测试向量。由于$(q - 1) p = q$，$\lVert x \rVert_p = \lVert b \rVert_q^{q/p - q + 1} = 1$，和$\varphi_b(x) = \lVert b \rVert_q^q/\lVert b \rVert_q^{q-1} = \lVert b \rVert_q$。
:::

::: solution exr:bop-riesz-1909
1. 在黎曼-斯蒂尔切斯和$\sum_i u(t_i) (\alpha(x_i) - \alpha(x_{i-1}))$中，只有端点为$\frac12$的区间才会产生非$0$的项。若$\frac12 = x_j$，这些项之和为$u(t_j) - u(t_{j+1})$。端点$t_j$和$t_{j+1}$都在$\frac12$的网格范围内，因此由$u$的连续性，它趋于$0$。若$\frac12$不是划分点，该和为$0$。所以积分为$0$。划分$0 < \frac12 < 1$给出变差$2$，且没有划分能给出更多。因此$\alpha$不由该泛函决定，而等式$V_a^b(\alpha) = \lVert f \rVert$需要第3.5节的归一化条件。
2. 由@prop:bv-smooth-integrator得，$\int_0^1 u \, d\alpha = \int_0^1 u \, \alpha' = \int_0^1 u w$。由@prop:bv-lipschitz得，$V_0^1(\alpha) = \int_0^1 |w|$。该泛函的密度为$w$，因此其范数为$\int_0^1 |w|$（@prop:radn-density-parts）。
3. 由线性性可知，矩决定了多项式上的$\Lambda$。这些多项式根据魏尔斯特拉斯定理（@thm:sw-weierstrass）在$C[0, 1]$中是稠密的，且$\Lambda$是连续的。因此，具有相同矩的两个泛函相等。对于$\Lambda(u) = \int_0^1 u - u(\frac12)$，其矩为$\Lambda(x^k) = 1/(k + 1) - 2^{-k}$。阶数为$0$的矩是$0$。
:::

::: solution exr:bop-schur-1911
1. $\lVert a \rVert_2^2 = \sum_k k^{-1-\varepsilon} \le 1 + \int_1^\infty x^{-1-\varepsilon} \, dx = 1 + 1/\varepsilon$.
2. 对$x \in [i, i + 1]$和$y \in [j, j + 1]$，有$x^{-s} \le i^{-s}$，$y^{-s} \le j^{-s}$和$x + y \ge i + j - 1$。因此每一项$a_i a_j/(i + j - 1)$至少不小于$x^{-s} y^{-s} (x + y)^{-1}$在单位正方形$[i, i + 1] \times [j, j + 1]$上的积分。这些正方形覆盖$[1, \infty)^2$。
3. 用$y = x t$可得内层积分是$x^{-s} \int_{1/x}^\infty t^{-s}/(1 + t) \, dt$。由于$\int_0^{1/x} t^{-s}/(1 + t) \, dt \le \int_0^{1/x} t^{-s} \, dt = x^{s-1}/(1 - s)$，二重积分至少为
$$ I(s) \int_1^\infty x^{-2s} \, dx - \frac{1}{1 - s} \int_1^\infty x^{-1-s} \, dx = \frac{I(s)}{\varepsilon} - \frac{1}{s (1 - s)} . $$
4. 由第1至第3部分可知，
$$ \lVert H \rVert \ge \frac{\langle H a, a \rangle}{\lVert a \rVert_2^2} \ge \frac{I(s)/\varepsilon - 1/(s (1 - s))}{1 + 1/\varepsilon} = \frac{I(s) - \varepsilon/(s (1 - s))}{1 + \varepsilon} . $$
对于 $\frac14 \le s \le \frac34$，$I$ 的被积函数至多为 $(t^{-1/4} + t^{-3/4})/(1 + t)$，它是可积的，因此由控制收敛，$I$ 在 $\frac12$ 处连续。由 $t = r^2$，$I(\frac12) = 2 \int_0^\infty dr/(1 + r^2) = \pi$。由于 $s \to \frac12$，$\varepsilon \to 0$，并且该界趋于 $\pi$。由 @thm:bop-hilbert-inequality，$\lVert H \rVert = \pi$。
:::

::: solution exr:bop-compute
用$\tau = 10^{-12}$在`Hilbert`的各段上计算`Norm`，得到这些值。

| $n$ | $\lVert H_n \rVert$ | $\pi - \lVert H_n \rVert$ | $(\pi - \lVert H_n \rVert) \log n$ |
|---|---|---|---|
| 10 | $1.7519197$ | $1.38967$ | $3.200$ |
| 100 | $2.1826961$ | $0.95890$ | $4.416$ |
| 1000 | $2.4431516$ | $0.69844$ | $4.825$ |
| 2000 | $2.5013338$ | $0.64026$ | $4.867$ |

差距的衰减速度比任何 $n$ 的幂都慢。在这个范围内，它接近于 $5/\log n$。如果这种趋势持续下去，一个 $0.1$ 的差距将需要接近 $e^{50}$ 的 $n$。幂方法仍然收敛得很快，因为比值 $(\sigma_2/\sigma_1)^2$ 在 $n = 10$ 处为 $0.04$，而在 $n = 1000$ 处为 $0.26$。

对于@alg:bop-discretize的矩阵，其值如下。

| $n$ | $V$ | $K$ |
|---|---|---|
| 10 | $0.6353102$ | $0.1021586$ |
| 100 | $0.6366067$ | $0.1013295$ |
| 1000 | $0.6366196$ | $0.1013213$ |
| 极限 | $2/\pi = 0.6366198$ | $1/\pi^2 = 0.1013212$ |

$V$的值从下方上升到$2/\pi$，正如边界$\lVert P V P \rVert \le \lVert V \rVert$所要求的那样。$K$的值从上方下降到$1/\pi^2$，误差为$8.4 \cdot 10^{-4}$、$8.3 \cdot 10^{-6}$和$8.3 \cdot 10^{-8}$。每个误差大约是前一个误差的$1/100$，因此其数量级为$h^2$。
:::

::: solution exr:bop-lean
在 Mathlib 中，`E →L[ℝ] F`是有界线性映射构成的空间，配备算子范数`ContinuousLinearMap.opNorm`。引理`le_opNorm`给出它的定义界限。泛函`f : StrongDual ℝ E`是映射`E →L[ℝ] ℝ`，因此同一条引理也适用。

```lean
import Mathlib.Analysis.Normed.Operator.Basic

variable {E F : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [NormedAddCommGroup F] [NormedSpace ℝ F]

example (T : E →L[ℝ] F) (x : E) : ‖T x‖ ≤ ‖T‖ * ‖x‖ :=
  T.le_opNorm x

example (f : StrongDual ℝ E) (x : E) : ‖f x‖ ≤ ‖f‖ * ‖x‖ :=
  f.le_opNorm x
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
