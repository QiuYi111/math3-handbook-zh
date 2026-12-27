---
title: 答案与解法
---

## 自我检测

::: answer chk:refl-examples
1. 设 $f = \mathbf{1}_{[0, 1/2]}$。则 $\lVert f \rVert_p = 2^{-1/p}$ 和 $|f|^{p - 1} \operatorname{sgn} f = f$。因此 $u_f = 2^{(p - 1)/p} f = 2^{1/q} \mathbf{1}_{[0, 1/2]}$。
2. 这里 $q = \frac43$，以及 $\lVert \varphi_g \rVert = \lVert g \rVert_{4/3} = \big( \int_0^1 t^{8/3} \, dt \big)^{3/4} = (\frac{3}{11})^{3/4}$。它在 $u_g \in L^4$处取得，是 $g$作为 $L^{4/3}$的向量的归一化函数。由于 $q - 1 = \frac13$，因此是 $u_g = t^{2/3} / (\frac{3}{11})^{1/4}$。
3. 一个具有$\int |f|^p \, d\mu < \infty$的函数有$f(a) = 0$，所以$L^p(\mu) = \{ 0 \}$。它的对偶是$\{ 0 \}$，也有$L^q(\mu) = \{ 0 \}$。因此$g \mapsto \varphi_g$是等距变换，没有矛盾。
:::

::: answer chk:refl-lp-dual
1. $\varphi = \varphi_g$ 与 $g = 1$ 在 $[0, \frac12]$ 上，$g = -2$ 在 $(\frac12, 1]$ 上。与 $q = \frac32$、$\lVert \varphi \rVert = \lVert g \rVert_{3/2} = \big( \frac12 + \frac12 \cdot 2^{3/2} \big)^{2/3} = \big( \frac{1 + 2 \sqrt2}{2} \big)^{2/3}$。
2. 它使用了每个$\mathbf{1}_A \in L^p$的$A$，一致收敛性使得$s_k$收敛于$L^p$，$\int_{E_n} |g|^q \le n^q \mu(E_n)$是有限的，并且Radon-Nikodym定理适用。
3. 对于$A = [0, x]$，$F(x) = \nu(A) = \int_0^{1/2} \min(t, x) \, dt$。这是$\frac{x}{2} - \frac{x^2}{2}$对于$x \le \frac12$，以及$\frac18$对于$x \ge \frac12$。所以$g(s) = \frac12 - s$在$[0, \frac12]$上，而$g = 0$在$(\frac12, 1]$上。借助$q = \frac32$，$\lVert \varphi \rVert = \big( \int_0^{1/2} (\frac12 - s)^{3/2} \, ds \big)^{2/3} = \big( \frac25 \cdot 2^{-5/2} \big)^{2/3} = \frac{1}{2 \cdot 5^{2/3}} \approx 0.171$。
:::

::: answer chk:refl-l1-dual
1. $a_n(t) = \frac{1}{2n} \to 0$，所以 $\Lambda(t) = 0$。$a_n(\mathbf{1}_{[0, 1/2]}) = 1$对于 $n \ge 2$，所以 $\Lambda = 1$。$\mathbf{1}_{\mathbb{Q} \cap [0, 1]} = 0$几乎处处成立，所以 $\Lambda = 0$。
2. $\ell^p$的对偶是$\ell^q$，适用于$1 < p < \infty$，而$\ell^1$的对偶是$\ell^\infty$，如@thm:bop-dual-ellp和@thm:bop-dual-ell1所示。在$\mathbb{N}$上的计数测度是$\sigma$-有限的。
3. 对于$n \ge 1/c$，$a_n(f) = a_n(g)$。所以$a(f) - a(g)$仅有有限项$\ne 0$，其$\limsup$和$\liminf$为$0$。由@thm:hahn-banach-limit-exists，得$L(a(f) - a(g)) = 0$。
:::

::: answer chk:refl-reflexive
1. 第$c_{00}$项不完整，而赋范空间是完备的。直接地：$c_{00}^*$等于$\ell^1$，而$c_{00}^{**}$等于$\ell^\infty$，至于$c_0$。序列$\mathbf{1}$不在$J(c_{00})$中。
2. $b = e_1 + e_2$，因为 $\sum_k a_k b_k = a_1 + a_2$。是的：$b \in c_0$，而且它是 $J(e_1 + e_2)$。
3. 不对。对偶$c^*$依@exr:bop-dual-c与$\ell^1$等距同构，且是可分的。因此该引理不适用。空间$c$依@chk:refl-properties不是反射的。
:::

::: answer chk:refl-milman-pettis
1. $x = s_n = e_1 + \dots + e_n$。则对$i \le n$，$\lVert s_n \rVert_\infty = 1 = \lVert \Phi \rVert$且$\varphi_{e_i}(s_n) = 1 = \Phi(\varphi_{e_i})$。
2. $\delta_X(1) = 0$. 对于 $x = (1, 0)$ 和 $y = (\frac12, \frac12)$，$\lVert x \rVert_1 = \lVert y \rVert_1 = 1$，$\lVert x - y \rVert_1 = 1$ 和 $\lVert \frac12 (x + y) \rVert_1 = 1$。
3. 它用到$J(X)$在$X^{**}$中闭，而这一点成立是因为$X$完备且$J$保持范数。对每个$\varepsilon$，向量$J x_0$与$\Phi$的距离小于$2 \varepsilon$，所以$\Phi$位于$J(X)$的闭包中。
:::

::: answer chk:refl-properties
1. 不对。空间$c_0$是$c$的一个闭子空间，且不是自反的。由@thm:refl-subspace可知，$c$也不是自反的。
2. 不对。向量 $(0, y)$ 构成一个与 $\ell^1$ 等距的闭子空间。
3. 由有界逆定理，$\hat T(x + \ker T) = T x$是$X / \ker T$到$Y$的同构。核是闭集，所以由@cor:refl-quotient可知$X / \ker T$是反射空间，且由@prop:refl-isomorphic可知$Y$也是反射空间。
:::

::: answer chk:refl-attain
1. $\lVert \varphi_b \rVert = \lVert b \rVert_2 = \sqrt2$，且范数在$u = b / \sqrt2$处取得。@prop:refl-no-nearest的证明给出$z = x_0 - \frac{\varphi_b(x_0)}{\varphi_b(u)} u = e_1 - \frac12 (e_1 + e_2) = (\frac12, -\frac12, 0, \ldots)$，距离为$\frac{1}{\sqrt2}$。
2. 是的。$|\int_0^1 t f(t) \, dt| \le \int_0^1 t \, dt \, \lVert f \rVert_\infty = \frac12 \lVert f \rVert_\infty$，而$f = 1$得出$\frac12$。
3. $\varphi(t) = \frac18 - \frac38 = -\frac14$，所以由@eq:refl-kernel-distance得距离为$\frac14$。但此距离取不到，因为$\varphi$取不到它的范数。
:::

## 练习题

::: solution exr:refl-norming-x
$\lVert f \rVert_3 = (\int_0^1 t^3)^{1/3} = 4^{-1/3}$，所以$u_f = t^2 / \lVert f \rVert_3^2 = 4^{2/3} t^2$。于是$\lVert u_f \rVert_{3/2}^{3/2} = 4 \int_0^1 t^3 = 1$，且$\int_0^1 t \cdot 4^{2/3} t^2 = 4^{2/3}/4 = 4^{-1/3}$。在$L^{3/2}$中，指数为$\frac32 - 1 = \frac12$，所以$u_f$的规范函数是$|u_f|^{1/2} / \lVert u_f \rVert_{3/2}^{1/2} = 4^{1/3} t = f / \lVert f \rVert_3$。
:::

::: solution exr:refl-c-attain
1. $|\psi(x)| \le \sum_k 2^{-k} |x_k| \le \lVert x \rVert_\infty$，且$\mathbf{1} \in c \subseteq \ell^\infty$给出$\psi(\mathbf{1}) = 1$。
2. 在$\lVert \psi \rVert = 1$和$\psi(e_1) = \frac12$这两个空间上，由@eq:refl-kernel-distance得距离为$\frac12$。设$z \in \ker \psi$满足$\lVert e_1 - z \rVert_\infty = \frac12$。则$u = 2 (e_1 - z)$满足$\lVert u \rVert_\infty = 1$和$\psi(u) = 1$，从而迫使式$u_k = 1$对每个$k$成立。因此$z = e_1 - \frac12 \mathbf{1} = (\frac12, -\frac12, -\frac12, \ldots)$。在$c$中，这是唯一的最近点。在$c_0$中，不存在这样的点，因为$\mathbf{1} \notin c_0$。
3. James定理指出，一个非自反空间存在某个有界泛函取不到其范数。但这并不意味着每个泛函都取不到范数。第4部分给出了$c$上的这样一个泛函。
4. $|\chi(x)| \le \lVert x \rVert_\infty + |\lim x| \le 2 \lVert x \rVert_\infty$。设$x^{(n)}$当$k \le n$时等于$1$，当$k > n$时等于$-1$。则$\chi(x^{(n)}) = (1 - 2^{-n}) - 2^{-n} + 1 = 2 - 2^{1 - n} \to 2$。若$\lVert x \rVert_\infty \le 1$且$\chi(x) = 2$，则$\psi(x) = 1$且$\lim x = -1$。但$\psi(x) = 1$迫使对每个$k$，$x_k = 1$成立。
:::

::: solution exr:refl-finite-dim
设$e_1, \dots, e_n$是$X$的一个基。每个$X$上的线性泛函都是有界的（@cor:nsp-finite-dim），所以$X^*$是对偶空间（即代数对偶空间），其对偶基是$e_1^*, \dots, e_n^*$。因此$\dim X^* = n$，同理$\dim X^{**} = n$。映射$J$是线性的，并且保持范数（@prop:hahn-bidual-isometry），所以它是单射。同维有限维空间之间的一一线性映射是满射。
:::

::: solution exr:refl-l1-not-attained
1. 由@prop:refl-holder-norm得$\lVert \varphi \rVert = \lVert t \rVert_\infty = 1$。假设$\lVert f \rVert_1 \le 1$且$\varphi(f) = 1$。则$\int (1 - t) |f| = \int |f| - \int t |f| \le 1 - \varphi(f) = 0$。所以$f = 0$几乎处处成立，且$\varphi(f) = 0$，矛盾。
2. $\lVert \varphi \rVert = \lVert t \rVert_q = (q + 1)^{-1/q}$。由@prop:refl-holder-norm，最大值在$g(t) = t$作为$L^q$向量的规范函数处取得，即$f = t^{q - 1} / \lVert t \rVert_q^{q - 1} = (q + 1)^{(q - 1)/q} t^{q - 1}$。
:::

::: solution exr:refl-functional-norms
在$L^1$上：$\lVert w \rVert_\infty = 1$，且范数取不到，如同@exr:refl-l1-not-attained，因为$|w| < 1$在$(0, 1)$上成立。在$L^2$上：$\lVert w \rVert_2 = 1/\sqrt2$，在$\sqrt2 \cos(\pi t)$处取得。在$L^\infty$上：$\lVert w \rVert_1 = \int_0^1 |\cos(\pi t)| \, dt = 2/\pi$，在$\operatorname{sgn} w$处取得；该函数在$[0, \frac12)$上为$1$，在$(\frac12, 1]$上为$-1$。在$C[0, 1]$上：由@exr:bop-riesz-1909的第2部分，范数仍为$2/\pi$。它取不到：$\int f w = \int |w|$与$|f| \le 1$迫使$f = \operatorname{sgn} w$，其中$w \ne 0$，而该函数在$\frac12$处跳跃。所以$\varphi$在$L^2$和$L^\infty$上取到其范数。
:::

::: solution exr:refl-half-line
1. 这里$\varphi = \varphi_g$且$g(t) = e^{-t}$，而$(0, \infty)$上的勒贝格测度是$\sigma$-有限的。由@prop:refl-holder-norm得$\lVert \varphi \rVert = \lVert g \rVert_q = \big( \int_0^\infty e^{-q t} \, dt \big)^{1/q} = q^{-1/q}$。范数在$u_g = e^{-(q - 1) t} / \lVert g \rVert_q^{q - 1} = q^{(q - 1)/q} e^{-(q - 1) t}$处取得。
2. 在$L^1$上，范数为$\lVert g \rVert_\infty = 1$。它取不到：$\varphi(f) = 1$与$\lVert f \rVert_1 \le 1$相乘得$\int (1 - e^{-t}) |f| \le 0$，因此$f = 0$。在$L^\infty$上，范数为$\lVert g \rVert_1 = 1$，在$f = 1$处取得。
:::

::: solution exr:refl-bidual-c
1. 映射$a \mapsto f_a$是$\ell^1(\mathbb{N}_0)$到$c^*$上的等距同构。由@thm:bop-dual-ell1，在指标集$\mathbb{N}_0$上，$\ell^1(\mathbb{N}_0)$上的每个泛函都形如$a \mapsto \sum_{k \ge 0} a_k b_k$，其中某个$b \in \ell^\infty(\mathbb{N}_0)$，其范数为$\lVert b \rVert_\infty$。将这两个映射复合即得结论。
2. $(J x)(f_a) = f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$。因此对$k \ge 1$，有$b_0 = \lim x$和$b_k = x_k$。
3. 由第2部分，每个$J x$满足$b_k = x_k \to \lim x = b_0$。反过来，若$b_k \to b_0$，则$x = (b_1, b_2, \ldots) \in c$满足$J x = b$。序列$b = (0, 1, 1, \ldots)$满足$b_k \to 1 \ne 0$，所以它在$J(c)$之外。它给出泛函$f_a \mapsto \sum_{k \ge 1} a_k$。因此$c$不是自反的。
4. 每个$a \in \ell^1$按$z \mapsto \sum_{k \ge 1} a_k z_k$作用在$c_0$上。于是$(T^* a)(x) = a_1 \lim x + \sum_{k \ge 1} a_{k + 1} (x_k - \lim x)$，所以$T^* a = f_{a'}$，其中$a'_0 = a_1 - \sum_{k \ge 2} a_k$且对$k \ge 1$有$a'_k = a_{k + 1}$。对于$b \in \ell^\infty(\mathbb{N}_0)$，
$$ (T^{**} b)(a) = \sum_{k \ge 0} a'_k b_k = a_1 b_0 + \sum_{k \ge 2} a_k (b_{k - 1} - b_0) . $$
所以$T^{**} b = (b_0, b_1 - b_0, b_2 - b_0, \ldots)$，这就是$T$的公式，其中用$b_0$代替$\lim x$。它是$\ell^\infty$上的满射，逆映射为$z \mapsto (z_1, z_2 + z_1, z_3 + z_1, \ldots)$。由第3部分，$b \in J(c)$当且仅当$b_k \to b_0$，即当且仅当$T^{**} b \in c_0$。因此$T^{**}$把$J(c)$映到$c_0$上，把$c^{**}$的其余部分映到$\ell^\infty \setminus c_0$上。这个集合非空，所以$J(c) \ne c^{**}$。
5. 设$\beta \in J(c)$，所以$\beta_k \to \beta_0$。则$\lVert b - \beta \rVert_\infty \ge \max \big( |\beta_0|, \lim_k |1 - \beta_k| \big) = \max(|\beta_0|, |1 - \beta_0|) \ge \frac12$，由$\beta = \frac12 \mathbf{1}$得$\frac12$。由第4部分，$T^{**} b = (0, 1, 1, \ldots)$。每个$z \in c_0$满足$\lVert T^{**} b - z \rVert_\infty \ge \lim_k |1 - z_k| = 1$，由$z = 0$得$1$。同样的论证给出从$\mathbf{1}$到$c_0$的距离为$1$。由于$T^{**}$把$J(c)$映到$c_0$上，所以$1 = \operatorname{dist}(T^{**} b, c_0) \le \lVert T^{**} \rVert \operatorname{dist}(b, J(c)) = \frac12 \lVert T^{**} \rVert$。因此$T^{**}$使这个距离加倍，且$\lVert T^{**} \rVert \ge 2$。
:::

::: solution exr:refl-l1-dual
1. 每个$\mathbf{1}_A$都属于$L^1$，且$\nu$是可加的，因为$\varphi$是线性的。对于两两不相交的$A_k$，设其并为$A$，且$B_n = A_1 \cup \dots \cup A_n$$\lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_1 = m(A \setminus B_n) \to 0$，所以$\nu(B_n) \to \nu(A)$。若$m(A) = 0$，则$\mathbf{1}_A = 0$在$L^1$中为零，且$\nu(A) = 0$。Radon-Nikodym 定理（@thm:radn-radon-nikodym）给出$g$。
2. 设$c > \lVert \varphi \rVert$，并假设$B = \{ |g| > c \}$满足$m(B) > 0$。函数$f = m(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$满足$\lVert f \rVert_1 = 1$。由第1部分和线性性得$\varphi(f) = m(B)^{-1} \int_B |g| > c$，这是不可能的。
3. 由第1部分和线性性，对每个简单函数$s$，有$\varphi(s) = \int s g$。由第2部分和 Hölder 不等式，$\varphi$和$\varphi_g$都有界，且简单函数在$L^1$中稠密（@thm:lsp-dense）。所以$\varphi = \varphi_g$。第2部分给出$\lVert g \rVert_\infty \le \lVert \varphi \rVert$，Hölder 不等式给出$\lVert \varphi \rVert \le \lVert g \rVert_\infty$。
4. 满足$\int |f| \, d\mu = \sum_t |f(t)| < \infty$的 Borel 函数$f$只在可数多个点上$\ne 0$。所以级数绝对收敛，且$|\varphi(f)| \le \sum_t |f(t)| = \lVert f \rVert_1$。唯一的$\mu$-零测集是$\varnothing$，所以$L^\infty(\mu)$是有界 Borel 函数空间。若$\varphi = \varphi_g$，则对每个$t$有$g(t) = \varphi_g(\mathbf{1}_{\{t\}}) = \varphi(\mathbf{1}_{\{t\}}) = \mathbf{1}_N(t)$。所以$g = \mathbf{1}_N$，它不是 Borel 函数，矛盾。
:::

::: solution exr:refl-subspace
1. 限制映射$f \mapsto f|_M$是从$X^*$到$M^*$的线性映射，且满足$\lVert f|_M \rVert \le \lVert f \rVert$。因此$|\tilde\Phi(f)| \le \lVert \Phi \rVert \lVert f \rVert$。由于$X$是自反的，$\tilde\Phi = J x$。
2. 若$x \notin M$，则$\operatorname{dist}(x, M) > 0$，因为$M$是闭的；由@prop:hahn-distance得$f \in M^0$，且满足$f(x) > 0$。但$f|_M = 0$，所以$f(x) = \tilde\Phi(f) = \Phi(0) = 0$。
3. 设$h \in M^*$，并设$f \in X^*$是$h$的延拓（@thm:hahn-norming）。则$\Phi(h) = \Phi(f|_M) = \tilde\Phi(f) = f(x) = h(x)$，因为$x \in M$。所以$\Phi = J_M x$。
:::

::: solution exr:refl-ell1-explicit
1. 由三角不等式和$\lVert \varphi_x \rVert = \lVert x \rVert_1$得$\le$。设$\eta > 0$。选取$n$使$\sum_{k > n} |x_k| < \eta$成立，并选取$b$使$\lVert b \rVert_\infty \le 1$和$\Psi(b) > \lVert \Psi \rVert - \eta$成立。令$b'_k = \operatorname{sgn} x_k$对$k \le n$，令$b'_k = b_k$对$k > n$。则$\lVert b' \rVert_\infty \le 1$，且$b' - b$只有有限个非零项$\ne 0$，所以$\Psi(b') = \Psi(b)$。又有$\varphi_x(b') \ge \sum_{k \le n} |x_k| - \sum_{k > n} |x_k| \ge \lVert x \rVert_1 - 2 \eta$。因此$\Phi(b') \ge \lVert x \rVert_1 + \lVert \Psi \rVert - 3 \eta$。
2. 对于$y \in \ell^1$，$\Phi - J y = \varphi_{x - y} + \Psi$是$\Phi - J y$的分解。由第1部分，$\lVert \Phi - J y \rVert = \lVert x - y \rVert_1 + \lVert \Psi \rVert$。它至少为$\lVert \Psi \rVert$，等号恰好当$y = x$时成立。
3. 由@thm:hahn-banach-limit-exists得$\Phi(e_k) = 0$，因为$e_k \to 0$。所以$x = 0$且$\Psi = \Phi$。由于$|\Phi(b)| \le \lVert b \rVert_\infty$且$\Phi(\mathbf{1}) = 1$，$\lVert \Phi - J x \rVert = \lVert \Phi \rVert = 1$；由第2部分，从$\Phi$到$J(\ell^1)$的距离是$1$。所以$\Phi \notin J(\ell^1)$，且$\ell^1$不是自反的。
4. $\lambda(A) = \sum_{k \in A} x_k + \Psi(\mathbf{1}_A)$的第一项是可数可加的，因为$x \in \ell^1$。所以，$\lambda$可数可加当且仅当$\lambda_\Psi(A) = \Psi(\mathbf{1}_A)$可数可加。如果$\Psi = 0$，则它可数可加。设$\Psi \ne 0$。取值有限的序列在$\ell^\infty$中稠密，因此对某个$A$有$\lambda_\Psi(A) \ne 0$。但对每个$k$，都有$\lambda_\Psi(\{ k \}) = \Psi(e_k) = 0$。如果$\lambda_\Psi$可数可加，那么$\lambda_\Psi(A) = \sum_{k \in A} \lambda_\Psi(\{ k \}) = 0$。
:::

::: solution exr:refl-compute
1. 在$K = 720$角的情况下，`Modulus`给出了$0.00524$、$0.04354$、$0.16694$，对应于$p = 3$和$0.00098$，以及$0.01601$、$0.09072$对应于$p = 4$。对于$p = 4$，在$\varepsilon = \frac12$和$\varepsilon = 1$处的值分别是@chk:bsp-convexity和@ex:bsp-delta-numbers。该公式给出的数值在$2 \cdot 10^{-5}$范围内一致。对于$p \ge 2$，来自@prop:bsp-clarkson证明的界限是平面的模。
2. 对于$p = \frac32$，程序给出$0.01588$、$0.06712$、$0.17378$，而$q = 3$的界为$0.00524$、$0.04353$、$0.16694$。模更大，且该界对$p < 2$不紧。
3. 程序给出$\delta_X(1) \approx 0.0132$、$0.00131$和$0.000131$。当$p \to 1$时，模趋于$0$，约为$0.13 (p - 1)$。对于平面中的$\ell^1$，由@chk:refl-milman-pettis得$\delta_X(1) = 0$。
:::

::: solution exr:refl-lean
在 Mathlib 中，`NormedSpace.inclusionInDoubleDualLi`是典范线性等距嵌入。其证明范数保持的部分使用了`exists_dual_vector''`，即@thm:hahn-norming中的范数化泛函。线性等距是单射。

```lean
import Mathlib.Analysis.Normed.Module.DoubleDual

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example (x : E) : ‖NormedSpace.inclusionInDoubleDual ℝ E x‖ = ‖x‖ :=
  (NormedSpace.inclusionInDoubleDualLi (E := E) ℝ).norm_map x

example : Function.Injective (NormedSpace.inclusionInDoubleDual ℝ E) :=
  (NormedSpace.inclusionInDoubleDualLi (E := E) ℝ).injective
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

::: solution exr:refl-hexagon
1. 从$(1, 0)$到$(\frac12, \frac{\sqrt3}{2})$的边是向量$(-\frac12, \frac{\sqrt3}{2})$，它是六边形的一个顶点。因此其范数为$1$，其余各边由对称性得出。
2. 对于$\varepsilon \le 1$，设$x = (1, 0)$和$y = x + \varepsilon (-\frac12, \frac{\sqrt3}{2})$。两者位于同一条边上，其中点也在该边上。所以$\lVert \frac12 (x + y) \rVert_H = 1$且$\delta_X(\varepsilon) = 0$。设$\varepsilon > 1$。单位球中满足$\lVert x - y \rVert_H \ge \varepsilon$的点对$(x, y)$构成紧集，因此下确界能取到。若它为$0$，则$\lVert x + y \rVert_H = 2$，且$\frac12 (x + y)$的一个范数化泛函$f$满足$f(x) = f(y) = 1$。于是从$x$到$y$的线段在直线$f = 1$上，又在六边形的边界上，故在同一条边上。于是$\lVert x - y \rVert_H \le 1$，矛盾。
3. 范数$\lVert v \rVert_H$是向量$v$与六条边的外法向量（长度为$\frac{2}{\sqrt3}$，方向角为$30^\circ, 90^\circ, \dots, 330^\circ$）的最大内积。对于$x - y = (\frac32, \frac{\sqrt3}{2})$，最大值在$30^\circ$处取得，其值为$2$。对于$\frac12 (x + y) = (\frac14, -\frac{\sqrt3}{4})$，其值为$\frac12$。所以$\delta_X(2) \le \frac12$。在严格凸空间中，$\lVert x \rVert, \lVert y \rVert \le 1$和$\lVert x - y \rVert = 2$推出$y = -x$，因此中点为$0$，且$\delta_X(2) = 1$。该六边形不是严格凸的。
4. 这个空间是自反的，因为它的维数是有限的（@exr:refl-finite-dim）。它不是一致凸的，由第2部分可知。
:::

::: solution exr:refl-product
1. 设 $h_{(f, g)}(x, y) = f(x) + g(y)$。则 $|h_{(f, g)}(x, y)| \le \max(\lVert f \rVert, \lVert g \rVert) (\lVert x \rVert + \lVert y \rVert)$。向量 $(x, 0)$ 和 $(0, y)$ 表明 $\lVert h_{(f, g)} \rVert \ge \lVert f \rVert$ 和 $\ge \lVert g \rVert$。每一个 $h \in (X \times Y)^*$ 都与 $h_{(f, g)}$ 和 $f(x) = h(x, 0)$ 垂直，且与 $g(y) = h(0, y)$ 垂直。
2. 设$\Phi \in (X \times Y)^{**}$。由第1部分，$f \mapsto \Phi(h_{(f, 0)})$是$X^*$上的有界泛函，因此$J x$对某个$x \in X$成立。同理，$g \mapsto \Phi(h_{(0, g)})$是$J y$。于是$\Phi(h_{(f, g)}) = f(x) + g(y) = h_{(f, g)}(x, y)$，所以$\Phi$是$(x, y)$在典范嵌入下的像。
3. $L^2[0, 1]$和$\ell^3$是自反的（@prop:refl-ellp），因此由第2部分，它们的乘积是自反的。在$\ell^2 \times c_0$中，向量$(0, y)$构成一个闭子空间，它等距于$c_0$。由@thm:refl-not-reflexive、@prop:refl-isomorphic和@thm:refl-subspace可知，$\ell^2 \times c_0$不是自反的。
:::

::: solution exr:refl-kernel-l1
由@exr:refl-l1-not-attained和$\lVert \varphi \rVert = 1$可知，$\varphi$不达到其范数。由于$\varphi(x_0) = \frac12$，@eq:refl-kernel-distance给出距离$\frac12$，且由@prop:refl-no-nearest知$\ker \varphi$中没有点达到该距离。设$u_n = n \mathbf{1}_{[1 - 1/n, 1]}$，其中$\lVert u_n \rVert_1 = 1$且$\varphi(u_n) = 1 - \frac{1}{2n}$。如@prop:refl-no-nearest的证明中那样，带有$c_n = \varphi(x_0) / \varphi(u_n) = \frac{n}{2n - 1}$的$f_n = x_0 - c_n u_n$属于$\ker \varphi$，且$\lVert x_0 - f_n \rVert_1 = c_n \to \frac12$。
:::

::: solution exr:refl-lp-dual-convex
1. 当$n, m \to \infty$时，$\varphi \big( \frac12 (f_n + f_m) \big) \to 1$，且$\lVert \frac12 (f_n + f_m) \rVert_p \ge \varphi \big( \frac12 (f_n + f_m) \big)$。若对某个大的$n, m$有$\lVert f_n - f_m \rVert_p \ge \varepsilon$，则由@prop:bsp-clarkson得$\lVert \frac12 (f_n + f_m) \rVert_p \le 1 - \delta(\varepsilon)$，其中$\delta(\varepsilon) > 0$。因此$(f_n)$是柯西序列。其极限$f$满足$\lVert f \rVert_p \le 1$和$\varphi(f) = 1$，所以$\lVert f \rVert_p = 1$。
2. 对实数$a, b$，$t \mapsto |a + t b|^p$的导数为$p |a + t b|^{p - 1} \operatorname{sgn}(a + t b) \, b$。当$|t| \le 1$时，其绝对值至多为$p (|a| + |b|)^{p - 1} |b|$。函数$(|f| + |h|)^{p - 1} |h|$可积，因为$(|f| + |h|)^{p - 1} \in L^q$。由中值定理和控制收敛定理，$\int |f + t h|^p$的差商收敛于$p \int |f|^{p - 1} \operatorname{sgn} f \, h$。
3. 设$G(t) = \lVert f + t h \rVert_p$。由第2部分和$G(0) = 1$得$G'(0) = \int |f|^{p - 1} \operatorname{sgn} f \, h = \int u_f h$。函数$G(t) - 1 - t \varphi(h)$满足$\ge 0$，且在$t = 0$处为$0$。因此它在该点的导数为$0$，且$\varphi(h) = \int u_f h$。对于任意范数$\varphi \ne 0$，对此取$\varphi / \lVert \varphi \rVert$。该论证不需要$\sigma$有限性。
:::

::: solution exr:refl-helly
1. 取条件1中的$x$，有$|\sum_i a_i c_i| = |(\sum_i a_i f_i)(x)| \le (M + \eta) \lVert \sum_i a_i f_i \rVert$。设$\eta \to 0$。
2. 映射$T$映满$\mathbb{R}^n$：否则存在某个$a \ne 0$与$T(X)$正交，于是$\sum_i a_i f_i = 0$。选取$x_j$使$T x_j = e_j$。集合$U$是凸的。若$x$在开球内，则对小$t$，$x + \sum_j t_j x_j$也在开球内，且$T$把它映到$T x + t$。所以$U$是开集。若$c \notin U$，则@thm:hahn-separation-open在$\mathbb{R}^n$中给出$a \ne 0$，其中对$u \in U$有$\sum_i a_i u_i < \sum_i a_i c_i$。对所有$U$，左端的上确界为$(M + \eta) \lVert \sum_i a_i f_i \rVert$。结合条件2，$(M + \eta) \lVert \sum_i a_i f_i \rVert \le M \lVert \sum_i a_i f_i \rVert$，所以$\sum_i a_i f_i = 0$，再由独立性得$a = 0$。所以$c \in U$。
3. 若所有$f_i = 0$，条件2给出$c = 0$，且$x = 0$成立。否则选一个极大线性无关子族$f_{i_1}, \dots, f_{i_r}$，并写$f_j = \sum_l \lambda_{j l} f_{i_l}$。条件2取$a = e_j - \sum_l \lambda_{j l} e_{i_l}$给出$c_j = \sum_l \lambda_{j l} c_{i_l}$。第2部分对该子族得到的向量$x$满足对每个$j$有$f_j(x) = c_j$。
:::

::: solution exr:refl-milman-pettis-seq
1. 设$\varepsilon > 0$且$\delta = \delta_X(\varepsilon) > 0$。对$m \ge n$，有$f_n(x_m) = \Phi(f_n) = f_n(x_n)$，所以$\lVert \frac12 (x_n + x_m) \rVert \ge \Phi(f_n)$。向量$u = x_n / (1 + \frac1n)$和$v = x_m / (1 + \frac1n)$都在单位球内，且$\lVert \frac12 (u + v) \rVert \ge \Phi(f_n) / (1 + \frac1n)$。对大的$n$，这大于$> 1 - \delta$，所以$\lVert u - v \rVert < \varepsilon$且$\lVert x_n - x_m \rVert < 2 \varepsilon$。
2. 现在$f_n(y_n) = \Phi(f_n) = f_n(x_n)$，所以$\lVert \frac12 (x_n + y_n) \rVert \ge \Phi(f_n)$。第1部分的论证给出：对大的$n$有$\lVert x_n - y_n \rVert < 2 \varepsilon$。于是$y_n \to x$，且$f(x) = \lim_n f(y_n) = \Phi(f)$。由于$f$任意，$\Phi = J x$。任一范数的$\Phi \ne 0$都是范数$1$的$\lVert \Phi \rVert$倍，所以$J$是满射。
:::

::: solution exr:refl-strict-not-enough
1. 设$N(x) = (\sum_k 2^{-k} x_k^2)^{1/2}$。它是加权内积的范数，且$N(x) \le (\sum_k 2^{-k})^{1/2} \lVert x \rVert_\infty = \lVert x \rVert_\infty$。因此$|||\cdot|||$是范数，并满足两个界。
2. 设$|||x||| = |||y||| = 1$和$|||x + y||| = 2$。对$\lVert \cdot \rVert_\infty$和对$N$的两个三角不等式都必须是等式。对$N$，柯西-施瓦茨不等式取等给出$y = \lambda x$，其中$\lambda \ge 0$，因为$x \ne 0$。然后由$|||y||| = \lambda |||x|||$得$\lambda = 1$，所以$x = y$。
3. 由第1部分可知，该恒等式是$(c_0, \lVert \cdot \rVert_\infty)$到$(c_0, |||\cdot|||)$的同构。由@thm:refl-not-reflexive和@prop:refl-isomorphic可知，新空间不是自反的。由@thm:refl-milman-pettis可知，它不是一致凸的。
:::

::: solution exr:refl-linfty-dual-hb
1. 常数$\frac12$的距离是$\frac12$。设$f$连续，令$v = f(\frac12)$，并令$\eta > 0$。由连续性，在$\frac12$左侧的某个区间上$|1 - f| > |1 - v| - \eta$，在右侧的某个区间上$|f| > |v| - \eta$。两个区间都有正测度。所以$\lVert \mathbf{1}_{[0, 1/2]} - f \rVert_\infty \ge \max(|1 - v|, |v|) - \eta \ge \frac12 - \eta$。
2. 由@prop:hahn-distance，存在$\Theta \in L^\infty[0, 1]^*$满足：在$C[0, 1]$上$\Theta = 0$，且$\lVert \Theta \rVert \le 1$和$\Theta(\mathbf{1}_{[0, 1/2]}) = \frac12$。
3. 假设$\Theta = \varphi_h$。则对每个连续函数$f$都有$\int f h = 0$。每个$\mathbf{1}_{[a, b]}$都是连续函数序列$f_n$在每一点处的极限，且满足$|f_n| \le 1$。由控制收敛定理得$\int_a^b h = 0$。因此对每个$x$都有$\int_0^x h = 0$，又由@thm:ldiff-ftc可知几乎处处有$h = 0$。于是得$\varphi_h(\mathbf{1}_{[0, 1/2]}) = 0 \ne \frac12$。
4. 由@prop:refl-linfty-dual和@prop:refl-holder-norm得$\lVert \Lambda - \varphi_h \rVert \le \lVert \Lambda \rVert + \lVert \varphi_h \rVert = 1 + \lVert h \rVert_1$。设$\eta > 0$，并由控制收敛定理选取$c \in (0, 1)$满足$\int_0^c |h| < \eta$。设$f = \mathbf{1}_{[0, c]} - \mathbf{1}_{(c, 1]} \operatorname{sgn} h$，满足$\lVert f \rVert_\infty \le 1$。对$n > 1/c$有$a_n(f) = 1$，因此$\Lambda(f) = 1$。又有$\int f h = \int_0^c h - \int_c^1 |h| \le 2 \eta - \lVert h \rVert_1$。所以$(\Lambda - \varphi_h)(f) \ge 1 + \lVert h \rVert_1 - 2 \eta$。点$\Lambda$到$L^1$的像的距离为$1$，仅当$h = 0$时取到。这再次证明了@prop:refl-linfty-dual的第二个结论。
:::

::: solution exr:refl-small-p
1. $\varphi$在$0$和$\varphi(0) = 0$处连续。因此，存在某个$r > 0$，当$d(f) = d(f - 0) < r$成立时，有$|\varphi(f)| < 1$。
2. 函数$x \mapsto \int_0^x |f|^p$连续（由控制收敛定理可知），其值从$0$变到$d(f)$。因此存在这样的$s$。由$\varphi(f \mathbf{1}_{[0, s]}) + \varphi(f \mathbf{1}_{(s, 1]}) = 1$，两项中至少有一项不小于$\frac12$，它的两倍为$f_1$。其值为$d(2 f \mathbf{1}_A) = 2^p \cdot \frac12 d(f) = 2^{p - 1} d(f)$。
3. 假设$\varphi \ne 0$，并选取$f$使$\varphi(f) = 1$成立。对$f_k / \varphi(f_k)$反复应用第2部分。由$\varphi(f_k) \ge 1$，除以它不会增大$d$，因此$\varphi(f_k) \ge 1$且$d(f_k) \le 2^{k (p - 1)} d(f)$。由$p < 1$，当$k$足够大时$d(f_k) < r$成立，与第1部分矛盾。范数应满足$\lVert 2 f \rVert = 2 \lVert f \rVert$，但$d(2 f) = 2^p d(f)$。此外，非零赋范空间$\ne \{ 0 \}$可由@thm:hahn-norming得到非零泛函$\ne 0$。
:::

::: solution exr:refl-riesz1910
1. 设$c_i = |\Delta F_i|^{q - 1} \operatorname{sgn}(\Delta F_i) / (\Delta x_i)^{q - 1}$，并设$f = \sum_i c_i \mathbf{1}_{(x_{i - 1}, x_i]}$。由$\mathbf{1}_{(x_{i - 1}, x_i]} = \mathbf{1}_{[0, x_i]} - \mathbf{1}_{[0, x_{i - 1}]}$几乎处处成立，可得$\varphi(f) = \sum_i c_i \Delta F_i = S$，即左边的和。由$(q - 1) p = q$得$\lVert f \rVert_p^p = \sum_i |c_i|^p \Delta x_i = S$。所以$S \le \lVert \varphi \rVert S^{1/p}$，且$S^{1/q} \le \lVert \varphi \rVert$。
2. 设$(a_j, b_j)$是$[0, 1]$中互不相交的区间。添上间隙即得一个划分。第1部分给出了所选区间上的和下界，因为其余各项均$\ge 0$。由$q/p = q - 1$及赫尔德不等式可得
$$ \sum_j |\Delta F_j| = \sum_j \frac{|\Delta F_j|}{(\Delta x_j)^{1/p}} (\Delta x_j)^{1/p} \le \lVert \varphi \rVert \Big( \sum_j (b_j - a_j) \Big)^{1/p} . $$
所以$F$是绝对连续的。
3. $F(0) = \varphi(0) = 0$，所以由@thm:ldiff-ftc得$F(x) = \int_0^x g$。在第$n$层的二进划分上，令$D_n$为阶梯函数，它在每个区间上等于$\Delta F_i / \Delta x_i$，即$g$在该区间上的平均值。在$g$的一个勒贝格点$x$处，长度为$2^{-n}$的二进区间$I \ni x$含于$B(x, 2^{-n})$内，所以$|D_n(x) - g(x)|$至多是$|g - g(x)|$在该球上平均值的两倍。因此几乎处处有$D_n \to g$。由第1部分，$\int |D_n|^q \le \lVert \varphi \rVert^q$，由法图引理得$\int |g|^q \le \lVert \varphi \rVert^q$。
4. $\varphi(\mathbf{1}_{[0, x]}) = F(x) = \int \mathbf{1}_{[0, x]} g$，因此$\varphi = \varphi_g$在阶梯函数上成立。两者都在$L^p$上有界，且阶梯函数是稠密的（@thm:lsp-dense）。所以$\varphi = \varphi_g$。
:::

::: solution exr:refl-james1951
1. 对一个固定的链，$x \mapsto (x_{k_i} - x_{k_{i + 1}})_i$是到$\mathbb{R}^{n - 1}$的线性映射，其值的欧几里得范数是半范数。半范数的上确界仍是半范数。若$\lVert x \rVert = 0$，则所有$x_k$都相等，且由$x_k \to 0$得$x = 0$。链$k < m$给出$|x_k - x_m| \le \lVert x \rVert$，而$m \to \infty$给出$|x_k| \le \lVert x \rVert$。每个下标至多出现在两个平方中，且$(s - t)^2 \le 2 s^2 + 2 t^2$。因此和至多为$4 \lVert x \rVert_2^2$。
2. 沿一个链，$(s_n)_{k_i} - (s_n)_{k_{i + 1}}$只在链从$k_i \le n$跳到$k_{i + 1} > n$处$\ne 0$，这样至多跳一次，此时它为$1$。链$(n, n + 1)$给出$1$。对$s_m - s_n = e_{n + 1} + \dots + e_m$，这样的跳至多有两次，而链$(n, n + 1, m + 1)$有两次。
3. $\Phi$是线性的，且由第2部分得$|f(s_n)| \le \lVert f \rVert$，所以$\lVert \Phi \rVert \le 1$。由第1部分，坐标泛函$y \mapsto y_k$有界。若$\Phi = J x$，则对每个$k$都有$x_k = \lim_n (s_n)_k = 1$，且$x$不是零序列。
4. 由第2部分，对$m \ne n$有$\lVert s_m - s_n \rVert = \sqrt2$。所以任何子序列都不是柯西序列。
:::
