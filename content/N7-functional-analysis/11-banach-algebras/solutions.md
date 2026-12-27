---
title: 答案与解法
---

## 自我检测

::: answer chk:gelf-examples
1. $\cos^2 t = \frac12 + \frac14 e^{2 i t} + \frac14 e^{-2 i t}$，所以 $c_0 = \frac12$，$c_{\pm 2} = \frac14$，其他系数是 $0$，其范数是 $1$。
2. 取 $f(t) = 1 - e^{i t} + e^{-i t} = 1 - 2 i \sin t$。然后 $\lVert f \rVert_W = 3$，以及 $|f(t)| = \sqrt{1 + 4 \sin^2 t} \le \sqrt5$，所以 $\lVert f \rVert_\infty = \sqrt5 \approx 2.236$。
3. 平均数是$1/(2 + \cos t)$的系数$c_0$，即$\frac{1}{\sqrt3}$。
:::

::: answer chk:gelf-algebras
1. $(1 - a)^{-1} - 1 = \sum_{n \ge 1} a^n$，和 $\lVert \sum_{n \ge 1} a^n \rVert \le \sum_{n \ge 1} \lVert a \rVert^n = \lVert a \rVert / (1 - \lVert a \rVert)$。
2. $z - f$在$C[-1, 2]$中可逆，当且仅当它没有零点，即$\sigma(f) = f([-1, 2]) = [0, 4]$和$r(f) = 4$。此外$\lVert f^n \rVert^{1/n} = (4^n)^{1/n} = 4$。
3. $N^2 = 0$。对于$z \ne 0$，$(z - N)^{-1} = (z + N) / z^2$，而$N$不可逆。所以$\sigma(N) = \{0\}$和$r(N) = 0$，而$\lVert N \rVert = 1$。
:::

::: answer chk:gelf-characters
1. 设$\varphi$为一个特征。则$\varphi(1) = 1$，因此$\ker \varphi$是余维为$1$的子空间，且不包含$1$。其闭包是一个包含$\ker \varphi$的子空间。它不包含$1$，因为每个满足$\lVert 1 - a \rVert < 1$的$a$都可逆，所以$\varphi(a) \ne 0$。因此闭包是$\ker \varphi$。
2. 理想$\{ f : f(\frac12) = 0 \}$，即$\delta_{1/2}$的核。
3. 不对，它是一个真理想，并且包含在理想$\{ f : f(0) = 0 \}$中。它更小，因为$f(s) = s$在第二个理想中，但不在第一个理想中。
:::

::: answer chk:gelf-transform
1. $\hat{x}(e^{i t}) = e^{i t} + e^{-i t} = 2 \cos t$，所以 $\sigma(x) = [-2, 2]$。
2. 不对。变换$1 + w + w^2$在$w = e^{2 \pi i / 3} \in \mathbb{T}$处为零。
3. 由@prop:gelf-disc及@thm:gelf-transform的第3部分，得$r(x) = \max_{|w| \le 1} |\sum_n x_n w^n| \ge \sum_n x_n = \lVert x \rVert_1$，结合$w = 1$。另外$r(x) \le \lVert x \rVert_1$。
:::

::: answer chk:gelf-c-star
1. $\lVert u \rVert^2 = \lVert u^* u \rVert = \lVert 1 \rVert = 1$，同样地$\lVert u^* \rVert = 1$。设$z \in \sigma(u)$。则$|z| \le 1$，且$z \ne 0$，因为$u$可逆。由$z^{-1} - u^{-1} = z^{-1} u^{-1} (u - z)$得$z^{-1} \in \sigma(u^{-1})$，所以$|z^{-1}| \le \lVert u^* \rVert = 1$。因此$|z| = 1$。
2. $\lVert a \rVert^2 = \lVert a^* a \rVert \le \lVert a^* \rVert \lVert a \rVert$，所以 $\lVert a \rVert \le \lVert a^* \rVert$。将此结果应用于 $a^*$，其中 $(a^*)^* = a$。
3. $h^2 = I$，且$h$的特征值为$1$和$-1$，因此$\sigma(h) = \{1, -1\}$和$r(h) = 1$。由于$h$交换了坐标，故$\lVert h \rVert = 1 = r(h)$。
:::

::: answer chk:gelf-functional-calculus
1. $f(T) = \frac16 P_1 + P_2 = \frac{1}{30} \begin{pmatrix} 10 & -10 \\ -10 & 25 \end{pmatrix}$，其各行是$(\frac13, -\frac13)$和$(-\frac13, \frac56)$。由于$\det T = 6$，$T^{-1} = \frac16 \begin{pmatrix} 2 & -2 \\ -2 & 5 \end{pmatrix}$，得到同一个矩阵。
2. 在$\sigma(T) \subseteq \mathbb{R}$上，$\overline{u} = u$。所以$T^* = \overline{u}(T) = u(T) = T$。
3. $\ell^2$中的下标从1开始，如第3章那样。则$(S^*)^* S^* = S S^* = P$，是到$\{ x : x_1 = 0 \}$上的正交投影（@prop:bop-shift-isometry）。$P$是正的，且满足$P^2 = P$，因此$|S^*| = P$。$P$的值域是闭的，它在$U (P x) = S^* x$上给出，并且$U e_1 = 0$。由于$S^* e_1 = 0$，有$U = S^*$，但它不是酉的。
:::

::: answer chk:gelf-applications
1. $\sigma(T_g) = g([0, 1]) = [0, \frac14]$.
2. $M_g^* M_g = M_{|g|^2} = I$和$M_g M_g^* = I$，所以$M_g$是酉的。由@cor:gelf-multiplication得$\sigma(M_g) = \{ e^{i \theta} : 0 \le \theta \le \pi \}$，即圆的上半部分。
3. $(f * f)(x)$是区间$[0, 1] \cap [x - 1, x]$的长度：在$[0, 1]$上为$x$，在$[1, 2]$上为$2 - x$，其余处为$0$。此外还有$\varphi_\xi(f) = (1 - e^{-i \xi}) / (i \xi)$。分部积分给出$\varphi_\xi(f * f) = (2 e^{-i \xi} - 1 - e^{-2 i \xi}) / \xi^2 = - (1 - e^{-i \xi})^2 / \xi^2$，它等于$\varphi_\xi(f)^2$。
:::

## 练习题

::: solution exr:gelf-inverse-l1
1. $\lVert \frac12 e_1 \rVert_1 = \frac12 < 1$和$e_1^n = e_n$。由@prop:gelf-units-open，其逆为$\sum_{n \ge 0} 2^{-n} e_n$。确实$(e_0 - \frac12 e_1) * \sum_n 2^{-n} e_n = \sum_n 2^{-n} e_n - \sum_n 2^{-n-1} e_{n+1} = e_0$。
2. 在$\ell^1(\mathbb{Z})$中，$e_1 - \frac12 e_0 = e_1 * (e_0 - \frac12 e_{-1})$。这里$e_1$的逆是$e_{-1}$，而$e_0 - \frac12 e_{-1}$的逆是$\sum_{n \ge 0} 2^{-n} e_{-n}$，如第1部分所述。所以逆为$\sum_{n \ge 0} 2^{-n} e_{-n-1}$。在$\ell^1(\mathbb{N})$中，由@prop:gelf-disc得特征$\varphi_{1/2}$，于是有$\varphi_{1/2}(e_1 - \frac12 e_0) = 0$。可逆的$a$对每个特征都满足$\varphi(a) \varphi(a^{-1}) = 1$，所以$e_1 - \frac12 e_0$在那里不可逆。
:::

::: solution exr:gelf-c2
1. 设$\epsilon_1 = (1, 0)$和$\epsilon_2 = (0, 1)$。对特征$\varphi$，有$\varphi(\epsilon_j)^2 = \varphi(\epsilon_j)$、$\varphi(\epsilon_1) \varphi(\epsilon_2) = \varphi(0) = 0$和$\varphi(\epsilon_1) + \varphi(\epsilon_2) = \varphi(1) = 1$。因此其中一个值为$1$，另一个为$0$，且$\varphi(a) = a_1$或$\varphi(a) = a_2$。两个映射都是特征，所以$\Delta(\mathbb{C}^2)$有两个点，且由@thm:gelf-transform的第2部分得$\sigma(a) = \{a_1, a_2\}$。
2. 设$E_{j k}$为矩阵单位，设$\varphi$为特征。由于$E_{1 2}^2 = 0$，$\varphi(E_{1 2}) = 0$，同样地$\varphi(E_{2 1}) = 0$。则$\varphi(E_{1 1}) = \varphi(E_{1 2}) \varphi(E_{2 1}) = 0$，$\varphi(E_{2 2}) = \varphi(E_{2 1}) \varphi(E_{1 2}) = 0$，以及$\varphi(I) = \varphi(E_{1 1} + E_{2 2}) = 0$。但对特征有$\varphi(I) = 1$，矛盾。
:::

::: solution exr:gelf-c-star-ck
1. $f \mapsto \overline{f}$是共轭线性的，$\overline{\overline{f}} = f$和$\overline{f g} = \overline{g} \, \overline{f}$。另外$\lVert \overline{f} f \rVert_\infty = \max |f|^2 = \lVert f \rVert_\infty^2$。
2. 这个映射是共轭线性的，且满足$(x^*)^* = x$。对于乘积，$((x * y)^*)_n = \sum_k \overline{x_k} \, \overline{y_{-n-k}} = \sum_k (x^*)_{-k} (y^*)_{n+k} = (y^* * x^*)_n$。范数保持不变，因为$x^*$与$x$有相同的模长。取$x = e_0 + e_1 - e_2$，则$x^* = e_0 + e_{-1} - e_{-2}$。$1 + w - w^2$与$1 + w^{-1} - w^{-2}$的乘积是$3 - w^2 - w^{-2}$，所以$x^* x = 3 e_0 - e_2 - e_{-2}$。又有$\lVert x^* x \rVert_1 = 5$和$\lVert x \rVert_1^2 = 9$。所以$\ell^1(\mathbb{Z})$在赋予该对合后不是C*-代数。
:::

::: solution exr:gelf-weighted
1. 映射 $x \mapsto (2^{|n|} x_n)$是$\ell^1_\omega(\mathbb{Z})$到$\ell^1(\mathbb{Z})$的等距变换，因此该空间是完备的。由于$2^{|n|} \le 2^{|k|} \, 2^{|n - k|}$，第11.1节的计算得到$\lVert x * y \rVert_\omega \le \lVert x \rVert_\omega \lVert y \rVert_\omega$。单位是$e_0$，其范数为$1$。
2. 设$\varphi$为特征，且$w = \varphi(e_1)$。则$w \ne 0$，因为$e_1$有逆$e_{-1}$。由@lem:gelf-character-norm，对每个$n \in \mathbb{Z}$都有$|w|^n = |\varphi(e_n)| \le \lVert e_n \rVert_\omega = 2^{|n|}$。当$n \to \infty$时得$|w| \le 2$，当$n \to -\infty$时得$|w| \ge \frac12$。有限序列稠密且$\varphi$连续，所以$\varphi(x) = \sum_n x_n w^n$。反之，对$\frac12 \le |w| \le 2$有$|w^n| \le 2^{|n|}$，所以级数绝对收敛，且由第11.1节的分组知它是乘法的。由@thm:gelf-transform的第2部分得$\sigma(e_1) = \{ w : \frac12 \le |w| \le 2 \}$。
3. 变换$2 - w$在$w = 2$处为零，所以$2 e_0 - e_1$在$\ell^1_\omega(\mathbb{Z})$中不可逆。在$\mathbb{T}$上，$2 - w$没有零点，所以它在$\ell^1(\mathbb{Z})$中可逆，逆为$\sum_{n \ge 0} 2^{-n-1} e_n$。这个逆满足$\lVert \cdot \rVert_\omega = \sum_n \frac12 = \infty$。
:::

::: solution exr:gelf-bidisc
1. $\ell^1(\mathbb{N})$的证明使用索引对：双重级数绝对收敛，可以重新分组。单位是$e_{0 0}$。
2. 设$\varphi$为特征，$w_1 = \varphi(e_{1 0})$和$w_2 = \varphi(e_{0 1})$。由于$e_{1 0}^n = e_{n 0}$的范数为$1$，$|w_1|^n \le 1$和$|w_1| \le 1$，同样地$|w_2| \le 1$。由$e_{j k} = e_{1 0}^j e_{0 1}^k$，$\varphi(e_{j k}) = w_1^j w_2^k$，再结合连续性便得该公式。反之，闭双圆盘上的每一点都给出一个特征，依据是绝对收敛和重新分组。从双圆盘到$\Delta$的映射是一一的，因为$\varphi(e_{1 0})$和$\varphi(e_{0 1})$能还原该点。它对弱*拓扑连续，因为每个$\varphi(x)$都是$w_1$和$w_2$的多项式的一致极限。由@thm:tcpt-homeomorphism，它是同胚。
3. 不对，它的变换$1 - \frac12 w_1 - \frac12 w_2$在$(1, 1)$处为零。
:::

::: solution exr:gelf-cos-squared
1. $(2 + \cos t)^2$在$W$中且没有零点，所以由@thm:gelf-wiener得$f \in W$。又$f$是$1/(2 + \cos t)$与自身的乘积，由@eq:gelf-two-plus-cos知它在$W$中，且由@eq:gelf-product知$W$对乘积封闭。
2. 由@eq:gelf-product，$c_n = \frac13 \sum_k (-r)^{|k| + |n - k|}$。设$n \ge 0$。对$0 \le k \le n$，指数为$n$，其中$k$满足$n + 1$。对$k = -j$和$k = n + j$，当$j \ge 1$时，指数为$n + 2 j$。因此
$$ c_n = \frac13 (-r)^n \Big( n + 1 + \frac{2 r^2}{1 - r^2} \Big) = \frac13 (-r)^n \Big( n + \frac{1 + r^2}{1 - r^2} \Big) . $$
这里$1 + r^2 = 8 - 4 \sqrt3 = 4 r$且$1 - r^2 = 4 \sqrt3 - 6 = 2 \sqrt3 \, r$，所以分数是$\frac{2}{\sqrt3}$。这给出$n \ge 0$的公式，又因$f$是偶数，故$c_{-n} = c_n$。数值上，$c_0 = 0.384900$，$c_1 = -0.192450$，$c_2 = 0.075499$。
3. $(-1)^n c_n = |c_n|$，所以 $\lVert f \rVert_W = \sum_n (-1)^n c_n = f(\pi) = 1$。
:::

::: solution exr:gelf-not-dense
1. $\hat{x}(e^{i t}) = \sum_n x_n e^{i n t}$一致收敛，且对$n \ge 1$有$\frac{1}{2 \pi} \int_0^{2 \pi} e^{i n t} \, dt = 0$。所以均值为$x_0 = \hat{x}(0)$。
2. 假设$\lVert \hat{x} - g \rVert_\infty < \frac12$。由于$g(0) = 0$，故$|\hat{x}(0)| < \frac12$。在圆$g = 1$上，因此$\operatorname{Re} \hat{x}(e^{i t}) > \frac12$，而第1部分的均值的实部为$> \frac12$。这与$|\hat{x}(0)| < \frac12$矛盾。所以$g \in C(\overline{\mathbb{D}})$与该值域的距离至少为$\frac12$。
:::

::: solution exr:gelf-c1
1. $(f g)' = f' g + f g'$，所以$\lVert f g \rVert \le \lVert f \rVert_\infty \lVert g \rVert_\infty + \lVert f' \rVert_\infty \lVert g \rVert_\infty + \lVert f \rVert_\infty \lVert g' \rVert_\infty \le \lVert f \rVert \lVert g \rVert$。如果$(f_n)$是柯西序列，则$f_n \to f$且$f_n' \to h$一致收敛，而$f_n(x) = f_n(0) + \int_0^x f_n'$给出$f(x) = f(0) + \int_0^x h$。所以$f \in A$，$f' = h$且$f_n \to f$在$A$中成立。单位元是$1$，其范数为$1$。
2. 每个$\delta_s$都是一个特征。设$\varphi$是一个特征，且$s = \varphi(u)$。对$z \notin [0, 1]$，$z - u$在$A$中的逆是$1/(z - x)$，所以$\varphi(u) \ne z$且$s \in [0, 1]$。则对每个多项式$p$，有$\varphi(p) = p(s)$。多项式在$A$中稠密：给定$f$和$\varepsilon > 0$，取一个多项式$q$满足$\lVert f' - q \rVert_\infty < \varepsilon$（@thm:sw-stone-weierstrass）且$p(x) = f(0) + \int_0^x q$。则$\lVert f - p \rVert < 2 \varepsilon$。由于$\varphi$连续（@lem:gelf-character-norm），故$\varphi = \delta_s$。
3. $\hat{u} = u$在$[0, 1]$上，所以$r(u) = \lVert \hat{u} \rVert_\infty = 1$，而$\lVert u \rVert = 1 + 1 = 2$。
:::

::: solution exr:gelf-exponential
1. $\sum_n \lVert a^n \rVert / n! \le e^{\lVert a \rVert}$，因此该级数绝对收敛。两个绝对收敛级数的柯西乘积，以及因$a b = b a$而成立的二项式公式，给出$e^a e^b = \sum_n \sum_k \frac{a^k b^{n-k}}{k! \, (n - k)!} = e^{a + b}$。所以$e^a e^{-a} = e^0 = 1$。
2. 对一个特征$\varphi$，由连续性得$\varphi(e^a) = \sum_n \varphi(a)^n / n! = e^{\varphi(a)}$。根据@thm:gelf-transform的第2部分，得$\sigma(e^a) = \{ e^{\varphi(a)} : \varphi \in \Delta(A) \} = \{ e^z : z \in \sigma(a) \}$。
3. 对合保持范数（@chk:gelf-c-star），因此它连续，且$(e^{i h})^* = \sum_n (-i h)^n / n! = e^{-i h}$。由$1$和$h$生成的闭子代数是交换的，由其中第1部分得$e^{i h} e^{-i h} = 1 = e^{-i h} e^{i h}$。
:::

::: solution exr:gelf-polar
1. $T^* T$是以$0$和$1$为对角元的对角矩阵，它是一个投影，所以$|T| = T^* T$。它的值域由$e_2$张成，且$U e_2 = T e_2 = e_1$，$U e_1 = 0$。所以$U = T$，且$T = T |T|$。
2. $M_g^* M_g = M_{|g|^2}$，且$M_{|g|}$在此平方下为正，因此$|M_g| = M_{|g|}$由@prop:gelf-square-root的第一部分得出。设$Z = \{ g = 0 \}$，并将$v = g / |g|$从$Z$上移除，将$v = 0$置于$Z$上。则$U = M_v$。确实$M_v M_{|g|} = M_g$。函数$M_{|g|}$的值域的闭包是所有满足$f = 0$在$Z$上的$f$的集合：对于这样的$f$，$f_n = f \, \mathbf{1}_{\{|g| > 1/n\}} / |g|$给出$M_{|g|} f_n \to f$。在其上$M_v$保持范数，而在其正交补空间上$M_v = 0$成立。
3. <u>Let</u> $T$是正规的。那么$T^* T$是正规的，且$|T| = f(T^* T)$属于交换的$C^*(T)$。所以$|T|$与$T$、与$|T|^{-1}$可交换，并且$|T| U = |T| T |T|^{-1} = T = U |T|$。反过来，设$U |T| = |T| U$，由@prop:gelf-square-root的第3部分，$U$是酉的。取伴随，得$|T| U^* = U^* |T|$。于是$T T^* = U |T| \, |T| U^* = |T| U U^* |T| = |T|^2 = T^* T$。
:::

::: solution exr:gelf-real-mazur
1. 乘积是结合的、交换的，并且是复双线性的，有$i (x + i y) = - y + i x$和单位元$1 + i 0$。设$\lVert x + i y \rVert_0 = \lVert x \rVert + \lVert y \rVert$。由三角不等式得$\lVert z w \rVert_0 \le \lVert z \rVert_0 \lVert w \rVert_0$。向量$e^{i \theta} (x + i y)$是$(x \cos \theta - y \sin \theta) + i (x \sin \theta + y \cos \theta)$，所以$\lVert z \rVert_1 = \sup_\theta \lVert e^{i \theta} z \rVert_0$。因此对$\lambda \in \mathbb{C}$有$\lVert \lambda z \rVert_1 = |\lambda| \lVert z \rVert_1$，且$\lVert z \rVert_0 \le \lVert z \rVert_1 \le 2 \lVert z \rVert_0$，所以范数完备。又$\lVert e^{i \theta} z w \rVert_0 \le \lVert e^{i \theta} z \rVert_0 \lVert w \rVert_0 \le \lVert z \rVert_1 \lVert w \rVert_1$。范数$\lVert z \rVert_2 = \sup \{ \lVert z w \rVert_1 : \lVert w \rVert_1 \le 1 \}$是次可乘的，有$\lVert 1 \rVert_2 = 1$，且满足$\lVert z \rVert_1 / \lVert 1 \rVert_1 \le \lVert z \rVert_2 \le \lVert z \rVert_1$。
2. 设$z = \alpha + i \beta$，$q = a^2 - 2 \alpha a + \alpha^2 + \beta^2 \in A$。则$q = (a - z)(a - \overline{z})$在$B$中成立。若$q \ne 0$，则$q$在$A$中有逆，因此在$B$中也有逆；又因$B$是交换的，$a - z$在$B$中可逆。这与$z \in \sigma_B(a)$矛盾。所以$q = 0$。由@prop:gelf-spectrum，谱$\sigma_B(a)$非空。
3. 设 $a \in A$ 和 $\alpha + i \beta \in \sigma_B(a)$。若 $\beta = 0$，则 $(a - \alpha)^2 = 0$，且 $a = \alpha 1$，因为 $A$ 没有零因子。若 $\beta \ne 0$，则 $j = (a - \alpha) / \beta$ 满足 $j^2 = -1$。所以要么 $A = \mathbb{R} 1$，要么 $A$ 中包含某个 $j$，满足 $j^2 = -1$。在第二种情况下，每个 $a \notin \mathbb{R} 1$ 都是 $\alpha + \beta j'$ 与 $j'^2 = -1$ 的乘积。于是 $(j' - j)(j' + j) = 0$，故 $j' = \pm j$，且 $A = \mathbb{R} 1 + \mathbb{R} j$，它同构于 $\mathbb{C}$。
:::

::: solution exr:gelf-isometric-transform
1. 若变换保持范数，则$\lVert a^2 \rVert = \lVert \hat{a}^2 \rVert_\infty = \lVert \hat{a} \rVert_\infty^2 = \lVert a \rVert^2$。反之，由归纳法得$\lVert a^{2^k} \rVert = \lVert a \rVert^{2^k}$。所以由@prop:gelf-radius得$r(a) = \lim_k \lVert a^{2^k} \rVert^{2^{-k}} = \lVert a \rVert$，且由@thm:gelf-transform的第3部分得$\lVert \hat{a} \rVert_\infty = r(a)$。
2. 对$u(x) = x$，$\lVert u^2 \rVert = 1 + 2 = 3$，且$\lVert u \rVert^2 = 4$。
:::

::: solution exr:gelf-wiener-two
使用$\ell^1(\mathbb{Z}^2)$，族$(x_{m n})$满足$\sum |x_{m n}| < \infty$，以及乘积$(x * y)_{m n} = \sum_{j, k} x_{j k} \, y_{m - j, \, n - k}$。与第11.1节相同，这是一个以$e_{0 0}$为单位元的交换Banach代数。设$\varphi$为一个特征，$w_1 = \varphi(e_{1 0})$，$w_2 = \varphi(e_{0 1})$。由于$e_{1 0}$及其逆$e_{-1, 0}$的范数都为$1$，故$|w_1| \le 1$且$|w_1^{-1}| \le 1$，所以$|w_1| = 1$，同理$|w_2| = 1$。由连续性，$\varphi(x) = \sum x_{m n} w_1^m w_2^n$，且$\mathbb{T}^2$的每一点都给出一个特征。取$w_1 = e^{i s}$和$w_2 = e^{i t}$时，$x = (c_{m n})$的变换是$f(s, t) \ne 0$。由@thm:gelf-transform的第4部分，$x$有逆$y$。把在$(s, t)$处的特征作用于$x * y = e_{0 0}$，得$f(s, t) \sum y_{m n} e^{i (m s + n t)} = 1$。
:::

::: solution exr:gelf-c-star-norm
1. 若$z - a$有逆$b$，则$\pi(b)$是$z - \pi(a)$的逆，因为$\pi(1) = 1$。所以在$\sigma(\pi(a)) \subseteq \sigma(a)$，且$r(\pi(a)) \le r(a)$。
2. $a^* a$和$\pi(a^* a) = \pi(a)^* \pi(a)$是自伴的。由@eq:gelf-c-star及@prop:gelf-self-adjoint-real的第2部分，得$\lVert \pi(a) \rVert^2 = \lVert \pi(a^* a) \rVert = r(\pi(a^* a)) \le r(a^* a) = \lVert a^* a \rVert = \lVert a \rVert^2$。
3. 如果两个范数都使该代数成为C*-代数，那么恒等映射在两个方向上都是第2部分所述的那类映射。因此每个范数都不大于另一个。
:::

::: solution exr:gelf-gelfand1941
1. 由@prop:gelf-maximal的第1部分，极大理想就是各个特征的核。所以$a$属于根基当且仅当对每个特征都有$\varphi(a) = 0$，也就是当且仅当$\hat{a} = 0$。由@thm:gelf-transform的第3部分和@prop:gelf-radius，这成立当且仅当$\lVert a^n \rVert^{1/n} \to 0$。
2. 代换$y \mapsto x - y$给出$f * g = g * f$。由富比尼定理，$\int_0^1 |f * g| \le \int_0^1 |g(y)| \int_y^1 |f(x - y)| \, dx \, dy \le \lVert f \rVert_1 \lVert g \rVert_1$。结合律也以同样方式得到。
3. 由归纳法，$|f^{* n}(x)| \le \lVert f \rVert_\infty^n x^{n-1} / (n - 1)!$：这一步是$\int_0^x \lVert f \rVert_\infty \lVert f \rVert_\infty^n y^{n-1} / (n - 1)! \, dy = \lVert f \rVert_\infty^{n+1} x^n / n!$。在$[0, 1]$上积分。
4. 范数是次可乘的，因为$\lVert f * g + \lambda g + \mu f \rVert_1 + |\lambda \mu| \le (\lVert f \rVert_1 + |\lambda|)(\lVert g \rVert_1 + |\mu|)$，且单位元是$(0, 1)$。设$\varphi$是一个特征。对有界$f$，第3部分和@lem:gelf-character-norm给出$|\varphi(f, 0)|^n = |\varphi(f^{* n}, 0)| \le \lVert f \rVert_\infty^n / n!$。所以$|\varphi(f, 0)| \le \lVert f \rVert_\infty (n!)^{-1/n} \to 0$。有界函数在$L^1[0, 1]$中稠密，且$\varphi$连续，所以对每个$f$有$\varphi(f, 0) = 0$，且$\varphi(f, \lambda) = \lambda$。根基就是这个特征的核，即$L^1[0, 1] \times \{0\}$。若$L^1[0, 1]$有特征$\psi$，就会得到$A_1$的特征$(f, \lambda) \mapsto \psi(f) + \lambda$，但它不是这种形式。所以$L^1[0, 1]$没有任何特征。
:::

::: solution exr:gelf-gelfandnaimark1943
1. 对于$h = h^*$和实数$t$，$\lVert h + i t \rVert^2 = \lVert (h - i t)(h + i t) \rVert = \lVert h^2 + t^2 \rVert \le \lVert h \rVert^2 + t^2$。写出$\omega(h) = \alpha + i \beta$。然后$\alpha^2 + (\beta + t)^2 = |\omega(h + i t)|^2 \le \lVert h \rVert^2 + t^2$，因此$2 \beta t \le \lVert h \rVert^2$对所有$t$成立，并且$\beta = 0$。对于$p = a^* a$，其中$\lVert p \rVert \le 1$，$\sigma(p) \subseteq [0, 1]$，所以由@prop:gelf-self-adjoint-real的第2部分得$\lVert 1 - p \rVert = r(1 - p) \le 1$。然后$1 - \omega(p) = \omega(1 - p) \le 1$，并且$\omega(p) \ge 0$。缩放得到$\omega(a^* a) \ge 0$对每个$a$成立。
2. 对所有$\lambda \in \mathbb{C}$，$\omega((a + \lambda b)^* (a + \lambda b)) \ge 0$。取$\lambda = 1$和$\lambda = i$即得$\omega(b^* a) = \overline{\omega(a^* b)}$，再由柯西-施瓦茨不等式的证明得$|\omega(a^* b)|^2 \le \omega(a^* a) \, \omega(b^* b)$。由这个不等式，$N$是所有满足：对每个$c \in A$都有$\omega(c^* a) = 0$的$a$组成的集合，因此它是一个子空间。对$a \in N$和$b \in A$，$\omega((b a)^* (b a)) = \omega((b^* b a)^* a) = 0$。
3. $\sigma(a^* a) \subseteq [0, \lVert a \rVert^2]$，因为$r(a^* a) = \lVert a^* a \rVert = \lVert a \rVert^2$。设$C$是由$1$和$a^* a$生成的闭子代数，是一个交换C*-代数，且$k = \lVert a \rVert^2 - a^* a$。@lem:gelf-permanence的证明在$A$中代替$B(H)$成立，因此$\sigma_C(k) = \sigma(k) \subseteq [0, \lVert a \rVert^2]$。由@thm:gelf-naimark可知存在一个自伴$c \in C$，满足$\hat{c} = \sqrt{\hat{k}}$，所以$c^2 = k$。于是$\lVert a \rVert^2 b^* b - b^* a^* a b = (c b)^* (c b)$，第一部分给出该不等式。
4. 由第3部分，$\lVert [a b] \rVert^2 = \omega(b^* a^* a b) \le \lVert a \rVert^2 \lVert [b] \rVert^2$。所以$\pi_\omega(a)$在$A / N$上定义明确，以$\lVert a \rVert$为界，并可延拓到$H_\omega$。它在$a$中是线性的，且是乘法的。另外$\langle [c], \pi_\omega(a) [b] \rangle = \omega(c^* a b) = \langle \pi_\omega(a^*) [c], [b] \rangle$，还有$\langle [1], \pi_\omega(a) [1] \rangle = \omega(a)$。
5. $a^* a$在$C$中的变换在$C$的某个特征$\psi$处取值为$\lVert a^* a \rVert = \lVert a \rVert^2$，因为$\sigma(a^* a) \subseteq [0, \lVert a \rVert^2]$包含$r(a^* a)$。这里$\lVert \psi \rVert = 1 = \psi(1)$由@lem:gelf-character-norm得出。根据@thm:hahn-norming的复形式（@exr:hahn-complex-real的第3部分），$\psi$扩展为$A$上的线性映射$\omega$，具有$\lVert \omega \rVert = 1$，即一个状态。然后是$\lVert \pi_\omega(a) [1] \rVert^2 = \omega(a^* a) = \lVert a \rVert^2$和$\lVert [1] \rVert^2 = \omega(1) = 1$，因此得到$\lVert \pi_\omega(a) \rVert \ge \lVert a \rVert$。根据第4部分，$\bigoplus_\omega H_\omega$上的直和$\pi(a) = \bigoplus_\omega \pi_\omega(a)$具有$\lVert \pi(a) \rVert = \sup_\omega \lVert \pi_\omega(a) \rVert = \lVert a \rVert$。
:::

::: solution exr:gelf-fft-aliasing
1. 如同第11.1节所述，利用$s = \sqrt{a^2 - 1}$和$r = a - s$，方程$z^2 + 2 a z + 1$的根为$-r$和$-1/r$，以及$1/r - r = 2 s$。因此$\frac{1}{a + \cos t} = \frac{1}{s} \sum_n (-r)^{|n|} e^{i n t}$。
2. 调用`Inverse(Seq{Lo: -1, C: []float64{0.5, 2, 0.5}}, N)`，并把$n = 0$对应的元素与$1/\sqrt3$比较。误差是$\sum_{m \ne 0} d_{m N} = \frac{2}{\sqrt3} \frac{r^N}{1 - r^N}$，因为$N$是偶数。

| $N$ | $d_0$中的误差 | 公式 |
| --- | --- | --- |
| $4$ | $5.983064 \cdot 10^{-3}$ | $5.983064 \cdot 10^{-3}$ |
| $8$ | $3.068319 \cdot 10^{-5}$ | $3.068319 \cdot 10^{-5}$ |
| $16$ | $8.15283 \cdot 10^{-10}$ | $8.15283 \cdot 10^{-10}$ |
| $32$ | $0$ | $5.76 \cdot 10^{-19}$ |

对于$N = 32$，误差低于双精度表示的舍入精度。
3. 对于$a = 1.01$、$s = 0.141774$和$r = 0.868226$。误差是$\frac{2}{s} \frac{r^N}{1 - r^N}$：它对$N = 128$是$1.97 \cdot 10^{-7}$，对$N = 256$是$2.75 \cdot 10^{-15}$。所以$N = 256$。零点$-r$和$-1/r$现在接近圆周，因此系数衰减缓慢，因子$1/s \approx 7.05$较大。
:::

::: solution exr:gelf-lean
```lean
import Mathlib.Analysis.Normed.Algebra.GelfandFormula
import Mathlib.Analysis.Complex.Basic

open Filter Topology ENNReal

example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] (a : A) :
    Tendsto (fun n : ℕ => (‖a ^ n‖₊ : ℝ≥0∞) ^ (1 / n : ℝ)) atTop
      (𝓝 (spectralRadius ℂ a)) :=
  spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius a

example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] [NormOneClass A]
    (a : A) (n : ℕ) :
    spectralRadius ℂ a ≤ (‖a ^ (n + 1)‖₊ : ℝ≥0∞) ^ (1 / (n + 1) : ℝ) := by
  simpa using spectrum.spectralRadius_le_pow_nnNorm_pow_one_div ℂ a n
```

Mathlib 采用`ℝ≥0∞`中的谱半径，因此范数在此处被转换。第二句话是不等式$r(a) \le \lVert a^{n+1} \rVert^{1/(n+1)}$，它由$z^{n+1} \in \sigma(a^{n+1})$在$z \in \sigma(a)$下推出，而`NormOneClass A`是$\lVert 1 \rVert = 1$条件，该条件出自@def:gelf-banach-algebra。
:::
