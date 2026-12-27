---
title: 练习
---

::: exercise exr:refl-norming-x {level=1}
在$L^3[0, 1]$中令$f(t) = t$。求@def:refl-norming的$\lVert f \rVert_3$及范数达到函数$u_f$。验证$\lVert u_f \rVert_{3/2} = 1$和$\int_0^1 f u_f = \lVert f \rVert_3$。然后把$u_f$看作$L^{3/2}$中的向量，并求它在$L^3$中的范数达到函数。
:::

::: exercise exr:refl-c-attain {level=1}
设 $\psi(x) = \sum_{k \ge 1} 2^{-k} x_k$。

1. 证明$\psi$在$\ell^\infty$上和收敛序列空间$c$上的范数都是$1$，且在两者上都达到其范数。
2. 设$x_0 = e_1$。求$c$和$c_0$中点$x_0$到$\ker \psi$的距离。在每个空间中，求出$\ker \psi$中所有与该距离相等的点。
3. 空间$c$不是自反的。解释为什么第1部分不违背第6.7节的James定理。
4. 设 $\chi(x) = \psi(x) - \lim_k x_k$ 在 $c$ 上。证明 $\lVert \chi \rVert = 2$，且 $\chi$ 不取得其范数。
:::

::: exercise exr:refl-finite-dim {level=1}
设$X$是$n$维赋范空间。证明$X^*$和$X^{**}$的维数是$n$，且典范嵌入$J$是满射。因此$X$是自反的。
:::

::: exercise exr:refl-l1-not-attained {level=1}
设 $\varphi(f) = \int_0^1 t f(t) \, dt$。

1. 在$L^1[0, 1]$上，证明$\lVert \varphi \rVert = 1$，不存在满足$\lVert f \rVert_1 \le 1$的$f$使得$\varphi(f) = 1$。
2. 在$L^p[0, 1]$上，$1 < p < \infty$时，求$\lVert \varphi \rVert$以及单位球中满足$\varphi(f) = \lVert \varphi \rVert$的$f$。
:::

::: exercise exr:refl-functional-norms {level=1}
设$w(t) = \cos(\pi t)$和$\varphi(f) = \int_0^1 f w$。求$\varphi$在$L^1[0, 1]$、$L^2[0, 1]$、$L^\infty[0, 1]$和$C[0, 1]$上的范数。$\varphi$在这四个空间中哪一个上达到其范数？
:::

::: exercise exr:refl-half-line {level=1}
在 $(0, \infty)$ 上使用勒贝格测度，设 $\varphi(f) = \int_0^\infty e^{-t} f(t) \, dt$。

1. 对$1 < p < \infty$，求$\lVert \varphi \rVert$在$L^p(0, \infty)$上的值，以及满足$\lVert f \rVert_p = 1$且使其达到的$f$。
2. 求$\lVert \varphi \rVert$在$L^1(0, \infty)$上和$L^\infty(0, \infty)$上的值。它是否能达到？
:::

::: exercise exr:refl-bidual-c {level=2}
设$c$是带$\lVert \cdot \rVert_\infty$的收敛序列空间。由@exr:bop-dual-c，每个$f \in c^*$都恰好对应一个$f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$中的$a = (a_0, a_1, \ldots) \in \ell^1(\mathbb{N}_0)$，且$\lVert f_a \rVert = \lVert a \rVert_1$。

1. 证明$c^{**}$与$\ell^\infty(\mathbb{N}_0)$是等距的，其中$b$通过$f_a \mapsto \sum_{k \ge 0} a_k b_k$作用。
2. 求对应于$J x$的序列$b$，其中$x \in c$。
3. 证明$J(c)$是$b$中满足$b_k \to b_0$的元素集合。求一个在$J(c)$外的$b$，以及它给出的$c^*$上的泛函。
4. 设$T x = (\lim x, x_1 - \lim x, x_2 - \lim x, \ldots)$是从$c$到$c_0$的@prop:bsp-c-c0同构。由本部分与@prop:refl-c0-bidual，$T^{**}$将$\ell^\infty(\mathbb{N}_0)$映入$\ell^\infty$。求$T^{**} b$，并证明$T^{**}$把$J(c)$映满$J(c_0) = c_0$。再由此推出$c$不自反。
5. 设$b = (0, 1, 1, \ldots)$。证明$b$到$J(c)$的距离为$\frac12$。求$T^{**} b$到$c_0$在$\ell^\infty$中的距离，并与$\mathbf{1}$到$c_0$的距离比较。由此推出$\lVert T^{**} \rVert \ge 2$。
:::

::: exercise exr:refl-l1-dual {level=2}
证明@thm:refl-l1-dual对于$[0, 1]$上的勒贝格测度成立。设$\varphi \in L^1[0, 1]^*$。

1. 证明$\nu(A) = \varphi(\mathbf{1}_A)$是满足$\nu \ll m$的符号测度，并求一个可积的$g$满足$\varphi(\mathbf{1}_A) = \int_A g$。
2. 证明 $|g| \le \lVert \varphi \rVert$ 几乎处处成立。
3. 证明 $\varphi = \varphi_g$ 和 $\lVert g \rVert_\infty = \lVert \varphi \rVert$。
4. 设$\mu$是$[0, 1]$的博雷尔集上的计数测度，它不是$\sigma$有限的；设$N \subseteq [0, 1]$不是博雷尔集。证明$\varphi(f) = \sum_{t \in N} f(t)$是$L^1(\mu)$上的有界泛函，且对任何$g \in L^\infty(\mu)$都不是$\varphi_g$。
:::

::: exercise exr:refl-subspace {level=2}
证明 @thm:refl-subspace。设 $\Phi \in M^{**}$。

1. 证明$\tilde\Phi(f) = \Phi(f|_M)$定义了一个$\tilde\Phi \in X^{**}$，从而对某个$x \in X$有$\tilde\Phi = J x$。
2. 证明 $x \in M$。若 $x \notin M$，则使用 @prop:hahn-distance。
3. 证明$\Phi = J_M x$，其中$J_M$是$M$的典范嵌入。每个$h \in M^*$都按@thm:hahn-norming延拓到$X$。
:::

::: exercise exr:refl-ell1-explicit {level=2}
由@thm:bop-dual-ell1，$(\ell^1)^{**}$是$(\ell^\infty)^*$，且$J x$是$\varphi_x(b) = \sum_k x_k b_k$。由@exr:hahn-ellinfty-annihilator，每个$\Phi \in (\ell^\infty)^*$都唯一地恰为$\Phi = \varphi_x + \Psi$，其中$x_k = \Phi(e_k)$、$x \in \ell^1$，且在$c_0$上$\Psi = 0$。

1. 证明 $\lVert \Phi \rVert = \lVert x \rVert_1 + \lVert \Psi \rVert$。
2. 证明点$\Phi$到点$J(\ell^1)$的距离为$\lVert \Psi \rVert$，且$J x$是唯一的最近点。
3. 设$\Phi$为一个Banach极限。求$x$、$\lVert \Phi - J x \rVert$，以及$\Phi$到$J(\ell^1)$的距离。由此推出$\ell^1$不是自反空间。
4. 对$\mathbb{N}$上的计数测度，@thm:refl-ba通过集合函数$\lambda(A) = \Phi(\mathbf{1}_A)$给出$\Phi$。证明$\lambda$可数可加，当且仅当$\Psi = 0$。
:::

::: exercise exr:refl-compute {level=2 compute=true}
使用@alg:refl-modulus中给出的那组结论。

1. 在平面中取$p = 3$和$p = 4$，计算$\ell^p$在$\varepsilon = \frac12$、$1$和$\frac32$处的$\delta_X(\varepsilon)$。与由@prop:bsp-clarkson的证明得到的数$1 - (1 - (\varepsilon/2)^p)^{1/p}$作比较。
2. 对$p = \frac32$做同样的计算，并与Clarkson第二不等式给出的界比较；后者就是同一公式中以$q = 3$代替$p$。
3. 计算$p = 1.1$、$1.01$和$1.001$时的$\delta_X(1)$，并结合$\ell^1$解释@chk:refl-milman-pettis的趋势。
:::

::: exercise exr:refl-lean {level=2 lean=true}
在Lean中使用Mathlib，设`E`为一个实赋范空间。到双对偶空间的典范嵌入为`NormedSpace.inclusionInDoubleDual ℝ E`。证明它保持每个`x : E`的范数，即如@prop:hahn-bidual-isometry所述，并且它是单射。
:::

::: exercise exr:refl-hexagon {level=2}
在平面上，设$\lVert \cdot \rVert_H$是以顶点$(\pm 1, 0)$和$(\pm \frac12, \pm \frac{\sqrt3}{2})$的正六边形为单位球的范数。

1. 证明六边形的每条边在范数$\lVert \cdot \rVert_H$下的长度都是$1$。
2. 证明：当$0 < \varepsilon \le 1$时，$\delta_X(\varepsilon) = 0$；当$1 < \varepsilon \le 2$时，$\delta_X(\varepsilon) > 0$。
3. 设$x = (1, 0)$，$y = (-\frac12, -\frac{\sqrt3}{2})$。证明$\lVert x - y \rVert_H = 2$，并求$\lVert \frac12 (x + y) \rVert_H$。为什么当$\ell^p$，且$1 < p < \infty$时，$\delta_X(2) = 1$成立，而这里不成立？
4. 这个空间是自反的吗？它是一致凸的吗？
:::

::: exercise exr:refl-product {level=2}
设$X$和$Y$为赋范空间，并在$X \times Y$上赋予范数$\lVert x \rVert + \lVert y \rVert$。

1. 证明$(f, g) \mapsto \big( (x, y) \mapsto f(x) + g(y) \big)$是从$X^* \times Y^*$（赋予范数$\max(\lVert f \rVert, \lVert g \rVert)$）到$(X \times Y)^*$的等距同构。
2. 设$X$和$Y$是自反的。证明$X \times Y$是自反的。
3. 证明$L^2[0, 1] \times \ell^3$是自反的，且$\ell^2 \times c_0$不是。
:::

::: exercise exr:refl-kernel-l1 {level=2}
在$L^1[0, 1]$中，设$\varphi(f) = \int_0^1 t f(t) \, dt$，如@exr:refl-l1-not-attained所示，并设$x_0 = 1$。求$x_0$到$\ker \varphi$的距离。证明没有$f \in \ker \varphi$能达到该距离，并找出$f_n \in \ker \varphi$，使$\lVert x_0 - f_n \rVert_1$趋近于该距离。
:::

::: exercise exr:refl-lp-dual-convex {level=3}
本题仅用一致凸性、不使用Radon-Nikodym定理，对$1 < p < \infty$及任意测度证明@thm:refl-lp-dual。设$\varphi \in (L^p)^*$，且$\lVert \varphi \rVert = 1$。

1. 设$\lVert f_n \rVert_p \le 1$，且$\varphi(f_n) \to 1$。利用@prop:bsp-clarkson证明$(f_n)$是柯西序列。其极限$f$满足$\lVert f \rVert_p = 1$和$\varphi(f) = 1$。
2. 设 $h \in L^p$。证明 $t \mapsto \lVert f + t h \rVert_p^p$在 $t = 0$处可导，导数为 $p \int |f|^{p - 1} \operatorname{sgn} f \, h \, d\mu$。使用控制收敛定理。
3. 使用$1 + t \varphi(h) = \varphi(f + t h) \le \lVert f + t h \rVert_p$证明$\varphi = \varphi_{u_f}$。
:::

::: exercise exr:refl-helly {level=3}
证明 @lem:refl-helly。

1. 证明条件1蕴含条件2。
2. 假设条件2成立，且$f_1, \dots, f_n$线性无关。设$T x = (f_1(x), \dots, f_n(x))$，令$U$为半径为$M + \eta$的开球在$T$下的像。证明$U$在$\mathbb{R}^n$中是凸的，并且是开集。若$c = (c_1, \dots, c_n) \notin U$，则用$\mathbb{R}^n$上的线性泛函将$c$与$U$分离，得到矛盾。
3. 去掉线性无关性的假设。
:::

::: exercise exr:refl-milman-pettis-seq {level=3}
本题用一族向量序列代替每个$\varepsilon$对应的单个向量，再次证明@thm:refl-milman-pettis。设$X$为一致凸的巴拿赫空间，设$\Phi \in X^{**}$，且$\lVert \Phi \rVert = 1$，并选取$f_n \in X^*$，使$\lVert f_n \rVert = 1$且$\Phi(f_n) \to 1$。

1. 利用@lem:refl-helly，选取$x_n$，使$\lVert x_n \rVert \le 1 + \frac1n$，且对$k \le n$有$f_k(x_n) = \Phi(f_k)$。证明$(x_n)$是柯西序列。考察$f_n \big( \frac12 (x_n + x_m) \big)$在$m \ge n$时的值。
2. 设$x$为极限，并设$f \in X^*$。选取$y_n$，使$\lVert y_n \rVert \le 1 + \frac1n$、$f(y_n) = \Phi(f)$，且对$k \le n$有$f_k(y_n) = \Phi(f_k)$。证明$\lVert x_n - y_n \rVert \to 0$，并推出$\Phi = J x$。
:::

::: exercise exr:refl-strict-not-enough {level=3}
在$c_0$上令
$$ |||x||| = \lVert x \rVert_\infty + \Big( \sum_{k \ge 1} 2^{-k} x_k^2 \Big)^{1/2} . $$

1. 证明 $|||\cdot|||$ 是一个范数，且满足 $\lVert x \rVert_\infty \le |||x||| \le 2 \lVert x \rVert_\infty$。
2. 证明$(c_0, |||\cdot|||)$是严格凸的。对第二项使用三角不等式取等的情况。
3. 证明$(c_0, |||\cdot|||)$不是一致凸的。
:::

::: exercise exr:refl-linfty-dual-hb {level=3}
本题利用Hahn-Banach定理，并且不借助Banach极限，证明$L^1[0, 1]$在$L^\infty[0, 1]^*$中的像是一个真子空间。然后衡量函数$\Lambda$（见第6.3节）与该像之间的距离。将$C[0, 1]$视为$L^\infty[0, 1]$的一个闭子空间。

1. 证明$L^\infty$中$\mathbf{1}_{[0, 1/2]}$到$C[0, 1]$的距离为$\frac12$。
2. 推出一个$\Theta \in L^\infty[0, 1]^*$，它在$C[0, 1]$上为零，且$\Theta(\mathbf{1}_{[0, 1/2]}) = \frac12$。
3. 证明对每个$h \in L^1[0, 1]$成立$\Theta \ne \varphi_h$。
4. 证明对每个$h \in L^1[0, 1]$都有$\lVert \Lambda - \varphi_h \rVert = 1 + \lVert h \rVert_1$。求$\Lambda$到$L^1[0, 1]$的像的距离。
:::

::: exercise exr:refl-small-p {level=3}
设$0 < p < 1$，并设$L^p[0, 1]$为满足$d(f) = \int_0^1 |f|^p < \infty$的可测$f$的等价类构成的空间。它是一个向量空间，$d(f - g)$是它上面的度量。设$\varphi \colon L^p[0, 1] \to \mathbb{R}$是关于这个度量的线性连续映射。

1. 证明存在$r > 0$，使$d(f) < r$推出$|\varphi(f)| < 1$。
2. 设$\varphi(f) = 1$。在点$s$处，按$\int_0^s |f|^p = \frac12 d(f)$分割$[0, 1]$，并证明有某个$f_1 \in \{ 2 f \mathbf{1}_{[0, s]}, 2 f \mathbf{1}_{(s, 1]} \}$满足$\varphi(f_1) \ge 1$和$d(f_1) = 2^{p - 1} d(f)$。
3. 推出$\varphi = 0$。因此，$L^p[0, 1]$的对偶是$\{ 0 \}$，且$L^p[0, 1]$上没有任何范数给出这个度量。
:::

::: exercise exr:refl-riesz1910 {level=4 source=riesz1910}
Riesz于1910年利用函数及其差分的积分，在不使用测度的情况下求出了$L^p[a, b]$的对偶 [@riesz1910]。本题沿用他的思路，在$[0, 1]$上进行。设$1 < p < \infty$，设$q$为$p$的共轭指数，设$\varphi \in L^p[0, 1]^*$，并设$F(x) = \varphi(\mathbf{1}_{[0, x]})$。

1. 设 $0 = x_0 < x_1 < \dots < x_m = 1$，设 $\Delta F_i = F(x_i) - F(x_{i - 1})$ 和 $\Delta x_i = x_i - x_{i - 1}$。证明
$$ \sum_{i=1}^m \frac{|\Delta F_i|^q}{(\Delta x_i)^{q - 1}} \le \lVert \varphi \rVert^q . $$
用阶梯函数检验$\varphi$。
2. 利用求和形式的Hölder不等式，证明$F$绝对连续。
3. 设 $g = F'$，如 @thm:ldiff-ftc所示。证明 $\lVert g \rVert_q \le \lVert \varphi \rVert$。使用二进制划分、Fatou引理以及$g$的勒贝格点。
4. 证明 $\varphi = \varphi_g$。
:::

::: exercise exr:refl-james1951 {level=4 source=james1951}
设$Z$为第6.4节中詹姆斯的空间，其范数如该节所给。

1. 证明$\lVert \cdot \rVert$是一个范数，并且$\lVert x \rVert_\infty \le \lVert x \rVert \le 2 \lVert x \rVert_2$。因此$\ell^2 \subseteq Z \subseteq c_0$。
2. 设 $s_n = e_1 + \dots + e_n$。证明 $\lVert s_n \rVert = 1$，且对 $m > n$ 有 $\lVert s_m - s_n \rVert = \sqrt2$。
3. 詹姆斯证明了对每个$f \in Z^*$，$\lim_n f(s_n)$都存在。假定这一点，设$\Phi(f) = \lim_n f(s_n)$。证明$\Phi \in Z^{**}$和$\Phi \notin J(Z)$。
4. 证明$(s_n)$的任何子列都不依范数收敛。
:::
