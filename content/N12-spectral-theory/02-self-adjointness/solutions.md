---
title: 答案与解法
---

## 自我检测

::: answer chk:sadj-opening
1. 特征值是$\pi + 2\pi k = (2k + 1)\pi$，$k \in \mathbb{Z}$。绝对值最小的两个是$\pi$和$-\pi$。
2. $-i u' = \frac{1}{2} u$的解是$c \, e^{ix/2}$，而$u(0) = 0$迫使$c = 0$，所以$\frac{1}{2}$不是特征值。它在谱中，因为$\bar A_c - \frac{1}{2}$的值域与$e^{ix/2}$正交。
:::

::: answer chk:sadj-adjoint
1. $A$通过连续性延拓为作用于$\mathcal{H}$上的有界算子$\bar A$，其图形是$A$图形的闭包。由于$\langle y, A x \rangle = \langle \bar A^* y, x \rangle$在$x \in D$和$D$上稠密，$A^*$是$\bar A^*$的有界伴随算子，定义在整个$\mathcal{H}$上。
2. 由@prop:sadj-sum-product的第 3 部分，以及$(\bar A_c - z)^* = \bar A_c^* - \bar z$，借助@ex:sadj-momentum-adjoint得$\bar A_c^* = A_c^* = A_{\max}$。因此$\ker(\bar A_c - z)^* = \mathbb{C} e^{i \bar z x}$成立，而@prop:sadj-kernel-range说明$\bar A_c - z$的值域与$e^{i \bar z x}$正交。该值域不稠密，所以对每个$z$都有$z \in \sigma(\bar A_c)$。
:::

::: answer chk:sadj-symmetric
1. $\lVert (A \pm i) x \rVert^2 = \lVert A x \rVert^2 + \lVert x \rVert^2 \pm 2 \operatorname{Re}\big( i \langle A x, x \rangle \big)$，且$\langle A x, x \rangle = \langle x, A x \rangle$是实数，因此最后一项是$0$。两个范数都等于$\big( \lVert A x \rVert^2 + \lVert x \rVert^2 \big)^{1/2}$。
2. 当$\theta = 0$时，$A_\theta$的特征值为$2\pi k$，所以$\lVert R(z) \rVert = \sup_k \frac{1}{|\pi + i - 2\pi k|}$。最接近的特征值是$0$和$2\pi$，距离为$\sqrt{\pi^2 + 1}$，所以$\lVert R(z) \rVert = \frac{1}{\sqrt{\pi^2 + 1}} \approx 0.303$。@prop:sadj-resolvent-bound中的界是$1$。
:::

::: answer chk:sadj-examples
1. 在$(\frac{1}{n + 1}, \frac{1}{n}]$上取$g = n$。每个$n \ge 1$都是特征值，其无穷维特征空间由支集在该区间内的函数构成。谱是本质值域的闭包，即$\{ 1, 2, 3, \dots \}$，而本质值域已经是闭集。
2. $P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$，且由@ex:sadj-multiplication-adjoint可知$M_{2\pi\xi}$是自伴的，所以$P^* = \mathcal{F}^{-1} M_{2\pi\xi}^* \mathcal{F} = P$。它的谱是$2\pi\xi$的本质值域，即$\mathbb{R}$；它没有特征值，因为每个集合$\{ 2\pi\xi = \lambda \}$的测度都为$0$。
:::

::: answer chk:sadj-deficiency
1. 由@thm:sadj-basic-criterion可知自伴算子的指数为$(0, 0)$。算子$-\Delta$在$C_c^\infty(\mathbb{R}^n)$上本质自伴（@prop:sadj-laplacian），所以它的指数（与闭包的指数相同）也是$(0, 0)$。
2. 取$u_+ = \frac{e}{e + 1} e^{-x} \in K_+$，$u_- = \frac{1}{e + 1} e^{x} \in K_-$，以及$x = 1 - u_+ - u_-$。则$x(0) = 1 - \frac{e}{e + 1} - \frac{1}{e + 1} = 0$且$x(1) = 1 - \frac{1}{e + 1} - \frac{e}{e + 1} = 0$，所以$x \in H^1_0(0, 1)$。
:::

::: answer chk:sadj-extensions
1. $\beta = 1$表示$\alpha + e^{-1} = 1 + e^{-1} \alpha$，即$\alpha = 1$。
2. 对满足$u(0) = v(0) = 0$和$u'(1) = v'(1) = 0$的$u$与$v$，边界形式@eq:sadj-boundary-form-interval的每一项都为零，所以$A^*$限制到$B$上是对称的。这两个条件彼此独立，所以$\dim D(B) / D(\bar A) = 4 - 2 = 2$，由@thm:sadj-extensions的第 3 部分可知$B$是自伴的。特征函数是$\sin k x$，其中$k \cos k = 0$，所以特征值为$\big( (n + \frac{1}{2}) \pi \big)^2$，$n = 0, 1, 2, \dots$；当$\lambda \le 0$时无解。
:::

::: answer chk:sadj-conjugation
1. $C$是共轭线性的，$C^2 u(x) = \overline{\overline{u(1 - (1 - x))}} = u(x)$，以及$\langle C u, C v \rangle = \int_0^1 u(1 - x) \overline{v(1 - x)} \, dx = \int_0^1 \overline{v} u \, dx = \langle v, u \rangle$。
2. 不成立：$C(i u) = -i \, C u$。共轭运算与乘以$i$的乘法反对易。
:::

::: answer chk:sadj-weyl
1. 这里 $\psi_m = \cosh \omega x - \omega \frac{\sinh \omega x}{\omega} = e^{-\omega x}$，以及 $\psi_m(b)$，$\psi_m'(b)$趋近于 $0$。左边趋近于 $\int_0^\infty e^{-\sqrt 2 x} \, dx = \frac{1}{\sqrt 2}$，右边趋近于 $\operatorname{Im} m = \frac{1}{\sqrt 2}$。
2. $\frac{1}{4} - \frac{3}{16} = \frac{1}{16}$，所以$a_\pm = \frac{1}{2} \pm \frac{1}{4}$，即$\frac{3}{4}$和$\frac{1}{4}$。由于$x^{3/4}$和$x^{1/4}$在$0$附近都平方可积，$0$属于极限圆情形，正如@prop:sadj-inverse-square对$c < \frac{3}{4}$所述。
:::

::: answer chk:sadj-link-n4
1. $\alpha = 0$，此时$0$处的条件为$u(0) = 0$；$\beta = \frac{\pi}{2}$，此时$1$处的条件为$-u'(1) = 0$。
2. 在每一个正则端点处，$\tau u = z u$的每一个解都在闭区间上连续，因此在$b$附近有界且平方可积。所以所有解在$b$附近都是平方可积的，这是极限圆情形。
:::

## 解法

::: solution exr:sadj-multiplication-adjoint
定义域$D(M_g) = \{ f : g f \in L^2 \}$对每个$f \in L^2$都包含$\chi_{X_n} f$，且$\chi_{X_n} f \to f$，因为$\bigcup_n X_n$的补集是零测集。所以$D(M_g)$是稠密的。若$y \in D(M_{\bar g})$，则对$x \in D(M_g)$有$\langle y, g x \rangle = \int \bar y g x = \langle \bar g y, x \rangle$，因此$M_{\bar g} \subset M_g^*$。

反过来，设$y \in D(M_g^*)$和$w = M_g^* y$。对$h \in L^2$，函数$\chi_{X_n} h$属于$D(M_g)$，且$\chi_{X_n} \bar g y \in L^2$，因为$|g| \le n$在$X_n$上成立。所以
$$ \langle w, \chi_{X_n} h \rangle = \langle y, g \chi_{X_n} h \rangle = \langle \chi_{X_n} \bar g y, h \rangle \quad \text{for all } h , $$
且 $\chi_{X_n} w = \chi_{X_n} \bar g y$ 几乎处处成立。令 $n \to \infty$ 可得 $w = \bar g y$ 几乎处处成立。因此 $\bar g y = w \in L^2$，于是 $y \in D(M_{\bar g})$ 和 $M_g^* y = M_{\bar g} y$。
:::

::: solution exr:sadj-derivative-adjoint
设 $v \in D(D^*)$ 和 $w = D^* v$，因此对所有 $u \in H^1(0, 1)$ 都有 $\int_0^1 \bar v u' = \int_0^1 \bar w u$。取 $u \in C_c^\infty(0, 1)$，@lem:sadj-weak-derivative 推出 $v \in H^1(0, 1)$，其中包含 $v' = -w$。对一般的 $u \in H^1(0, 1)$，分部积分给出
$$ \int_0^1 \bar v u' = \overline{v(1)} u(1) - \overline{v(0)} u(0) - \int_0^1 \bar v' u = \overline{v(1)} u(1) - \overline{v(0)} u(0) + \int_0^1 \bar w u , $$
所以对所有 $u \in H^1$ 都有 $\overline{v(1)} u(1) = \overline{v(0)} u(0)$。取 $u = x$ 和 $u = 1 - x$，得到 $v(1) = v(0) = 0$。反过来，每个 $v \in H^1_0$ 都满足含 $w = -v'$ 的恒等式。因此 $D^* = -\frac{d}{dx}$ 在 $H^1_0(0, 1)$ 上成立。

对 $C_c^\infty(0, 1)$ 上的 $A_c = -i \frac{d}{dx}$，有 $A_c^* = A_{\max} = -i D$（@ex:sadj-momentum-adjoint）；由 @thm:sadj-closable 得 $\bar A_c = A_c^{**} = (-i D)^*$。由 @prop:sadj-sum-product 的第3部分，$(-i D)^* = i D^*$，它在 $H^1_0(0, 1)$ 上是 $-i \frac{d}{dx}$。
:::

::: solution exr:sadj-real-spectrum
$\lVert x f \rVert \le \lVert f \rVert$，因此 $A$ 有界；又由 @ex:sadj-multiplication-adjoint，因为 $x$ 是实数，所以它是自伴的。对 $\lambda \notin [0, 1]$，函数 $\frac{1}{x - \lambda}$ 在 $(0, 1)$ 上有界，乘以它可逆 $A - \lambda$。对 $\lambda \in [0, 1]$，令 $f_n$ 为 $(0, 1) \cap (\lambda - \frac{1}{n}, \lambda + \frac{1}{n})$ 的示性函数。于是 $\lVert (A - \lambda) f_n \rVert \le \frac{1}{n} \lVert f_n \rVert$，因此 $A - \lambda$ 没有有界逆，且 $\lambda \in \sigma(A)$。所以 $\sigma(A) = [0, 1]$。若 $(x - \lambda) f = 0$ 几乎处处成立，则 $\{ \lambda \}$ 外有 $f = 0$，因此没有特征值。函数 $f = 1$ 不在 $A - \frac{1}{2}$ 的值域中：因为 $(x - \frac{1}{2}) g = 1$ 迫使 $g = \frac{1}{x - 1/2}$，而它在 $\frac{1}{2}$ 附近不是平方可积的。
:::

::: solution exr:sadj-half-line-indices
1. 在 $(0, \infty)$ 上，由 @ex:sadj-momentum-indices 得指标为 $(1, 0)$。在 $(-\infty, 0)$ 上，$-i u' = -i u$ 的解 $e^{x}$ 平方可积，而 $e^{-x}$ 不平方可积，因此指标为 $(0, 1)$。两种情形下都有 $n_+ \ne n_-$，所以由 @thm:sadj-extensions 的第3部分，不存在自伴延拓。
2. 其伴随算子在 $H^2(0, \infty)$ 上为 $-\frac{d^2}{dx^2}$。方程 $-u'' = i u$ 是 $u'' = \omega^2 u$，其中 $\omega = \frac{1 - i}{\sqrt 2}$，解为 $e^{\pm \omega x}$。由于 $\operatorname{Re} \omega = \frac{1}{\sqrt 2} > 0$，只有 $e^{-\omega x}$ 平方可积，且它在 $H^2(0, \infty)$ 中。因此 $n_+ = 1$。同样地，$-u'' = -i u$ 是 $u'' = \bar\omega^2 u$，只有 $e^{-\bar\omega x}$ 平方可积，所以 $n_- = 1$。
:::

::: solution exr:sadj-adjoint-graph
因为 $\lVert J(x, y) \rVert^2 = \lVert y \rVert^2 + \lVert x \rVert^2$，且 $J$ 是满射，所以 $J$ 是酉算子，且 $J^2 (x, y) = J(-y, x) = (-x, -y)$。由于 $J$ 保持内积，$n \perp M$ 当且仅当 $J n \perp J M$，所以 $(J M)^\perp = J (M^\perp)$。

现在 $(y, w) \perp J \Gamma(A)$ 意味着 $\langle (y, w), (-A x, x) \rangle = 0$，即对所有 $x \in D(A)$ 都有 $\langle w, x \rangle = \langle y, A x \rangle$。这恰好说明 $y \in D(A^*)$ 和 $A^* y = w$，因为 $D(A)$ 稠密，所以 $w$ 唯一。因此 $\Gamma(A^*) = (J \Gamma(A))^\perp$。正交补是闭的，所以 $A^*$ 是闭的。
:::

::: solution exr:sadj-maximal
$B$ 是对称的，所以 $B \subset B^*$。由 @sec:sadj-adjoint 的第一条规则，$B^* \subset A^* = A$。因此 $B \subset B^* \subset A \subset B$，且它们全都相等。

若$A \subset B$是自伴的，$B$是对称的且$A = B$。对称算子$\bar A_c$在$H^1_0(0, 1)$（@exr:sadj-derivative-adjoint）中属于$A_\theta$，但与之不同，因为$e^{i\theta x} \in D(A_\theta) \setminus H^1_0$，所以它不是自伴的。
:::

::: solution exr:sadj-neumann-domain
这里 $-u'' = i u$ 是 $u'' = \omega^2 u$，而 $-u'' = -i u$ 是 $u'' = \bar\omega^2 u$；其中 $A^* = -\frac{d^2}{dx^2}$ 在 $H^2(0, 1)$ 上。

1. 所以$K_\pm$由$c_\pm$和$s_\pm$张成。关于$x = \frac{1}{2}$，函数$c_\pm$是偶函数，函数$s_\pm$是奇函数，因此$\langle c_\pm, s_\pm \rangle = 0$。由于$c_- = \overline{c_+}$和$s_- = \overline{s_+}$，范数相等。
2. 设$\kappa_1 = \frac{\omega \sinh(\omega / 2)}{\bar\omega \sinh(\bar\omega / 2)}$和$\kappa_2 = \frac{\omega \cosh(\omega / 2)}{\bar\omega \cosh(\bar\omega / 2)}$为共轭数的商，因此有$|\kappa_1| = |\kappa_2| = 1$。由于$c_+'(1) = \omega \sinh \frac{\omega}{2}$和$s_+'(1) = \omega \cosh \frac{\omega}{2}$，函数$c_+ - \kappa_1 c_-$和$s_+ - \kappa_2 s_-$在$1$处具有导数$0$，并由对称性可知在$0$处也有该导数。设$U c_+ = -\kappa_1 c_-$和$U s_+ = -\kappa_2 s_-$为一个单位映射。则$A_U$包含于Neumann扩展中，且二者均为自伴算子，故由@prop:sadj-maximal可知二者相等。
:::

::: solution exr:sadj-bounded-perturbation
$A + B$在$D(A)$上是对称的。由@prop:sadj-sum-product的第3部分可知，$(A + B)^* = A^* + B^* = A + B$，因此$A + B$是自伴算子，且$\sigma(A + B) \subset \mathbb{R}$由@prop:sadj-resolvent-bound得出。对于第二个问题：$-\frac{d^2}{dx^2}$在$H^2(\mathbb{R})$上是自伴的（@prop:sadj-laplacian），而乘以一个有界实值连续函数$q$的运算也是有界且自伴的（@ex:sadj-multiplication-adjoint）。所以是的。
:::

::: solution exr:sadj-bounded-below
方程为 $u'' = (q - \lambda) u$，其中 $q - \lambda \ge -C - \lambda > 0$。令 $t^* = \sup \{ t : u > 0 \text{ on } [0, t] \} > 0$。在 $[0, t^*)$ 上有 $u'' > 0$，所以 $u'$ 增大且 $u' \ge u'(0) = 1$，进而 $u \ge u(0) = 1$。因此 $u$ 不能到达 $0$，$t^* = \infty$，且在 $[0, \infty)$ 上 $u \ge 1$。所以 $u \notin L^2(0, \infty)$，并非 $\tau u = \lambda u$ 的每个解都平方可积。由 @thm:sadj-weyl-alternative 的第1部分，对任意 $z \in \mathbb{C}$，都不是每个解都平方可积，这正是极限点情形。
:::

::: solution exr:sadj-inverse-square
由 @thm:sadj-weyl-alternative 的第1部分，在端点 $0$ 处应用它，只需研究 $z = 0$，即在 $(0, 1)$ 上的 $-u'' + \frac{c}{x^2} u = 0$。当 $a (a - 1) = c$ 时，函数 $x^a$ 是它的解，由此得 @eq:sadj-inverse-square-exponents。实指数 $a$ 的幂 $x^a$ 属于 $L^2(0, 1)$ 当且仅当 $2a > -1$。

1. $c > -\frac{1}{4}$：指数为实数且互异，$x^{a_+}$ 和 $x^{a_-}$ 张成解空间，且 @prop:sadj-inverse-square 之后的文字说明：两者都在 $L^2(0, 1)$ 中当且仅当 $c < \frac{3}{4}$。
2. $c = -\frac{1}{4}$：解为 $x^{1/2}$ 和 $x^{1/2} \log x$，且 $\int_0^1 x \log^2 x \, dx = \frac{1}{4}$ 有限。极限圆。
3. $c < -\frac{1}{4}$：$a_\pm = \frac{1}{2} \pm i \gamma$，其中 $\gamma = \sqrt{-\frac{1}{4} - c}$，且 $|x^{a_\pm}| = x^{1/2}$。实解 $x^{1/2} \cos(\gamma \log x)$ 和 $x^{1/2} \sin(\gamma \log x)$ 平方可积。极限圆。

所以端点 $0$ 是极限点当且仅当 $c \ge \frac{3}{4}$。
:::

::: solution exr:sadj-point-interaction
1. $A$ 是作用在 $C_c^\infty(-\infty, 0)$ 和 $C_c^\infty(0, \infty)$ 上的算子的直和；直和的伴随算子与亏子空间分别是各自直和。由 @exr:sadj-half-line-indices，指标为 $(1, 1) + (1, 1) = (2, 2)$。
2. 对 $u, v \in D(A^*)$，在每条半直线上分部积分两次，得
$$ \langle v, A^* u \rangle - \langle A^* v, u \rangle = \overline{v(0+)} u'(0+) - \overline{v'(0+)} u(0+) - \overline{v(0-)} u'(0-) + \overline{v'(0-)} u(0-) . $$
若 $u$ 和 $v$ 属于 $D(B_\alpha)$，该式等于 $\overline{v(0)} \alpha u(0) - \alpha \overline{v(0)} u(0) = 0$，因为 $\alpha$ 是实数。所以 $B_\alpha$ 对称。至于 @eq:sadj-boundary-form-interval，映射 $u \mapsto (u(0-), u'(0-), u(0+), u'(0+))$ 把 $D(A^*) / D(\bar A)$ 与 $\mathbb{C}^4$ 等同起来。$B_\alpha$ 的两个条件相互独立，所以 $\dim D(B_\alpha) / D(\bar A) = 2$；由 @thm:sadj-extensions 的第3部分，$B_\alpha$ 是自伴的。
3. 特征值是实数。对 $\lambda \ge 0$，半直线上没有非零的平方可积解。对 $\lambda = -\kappa^2 < 0$，平方可积解在左侧为 $a e^{\kappa x}$，在右侧为 $b e^{-\kappa x}$。连续性给出 $a = b$，跃变条件给出 $-2\kappa a = \alpha a$。所以 $\kappa = -\frac{\alpha}{2} > 0$，唯一的特征值是 $-\frac{\alpha^2}{4}$，特征函数为 $e^{-\kappa |x|} = e^{\alpha |x| / 2}$。
:::

::: solution exr:sadj-two-intervals
1. 如同 @ex:sadj-momentum-adjoint，在 $H^1$ 的每个区间上，$A^* = -i \frac{d}{dx}$ 对 $u$ 成立。$K_+$ 由 $(0, 1)$ 上的 $e^{-x}$ 和 $(2, 3)$ 上的 $e^{-x}$ 张成，它们各自经 $0$ 延拓；$K_-$ 同样经 $e^{x}$ 延拓。所以指标为 $(2, 2)$。
2. 对 $u, v \in D(A^*)$，分部积分给出
$$ \langle v, A^* u \rangle - \langle A^* v, u \rangle = -i \big( \langle b_{\mathrm{out}}(v), b_{\mathrm{out}}(u) \rangle - \langle b_{\mathrm{in}}(v), b_{\mathrm{in}}(u) \rangle \big) , $$
内积取 $\mathbb{C}^2$ 中的内积，$u \mapsto (b_{\mathrm{in}}(u), b_{\mathrm{out}}(u))$ 把 $D(A^*) / D(\bar A)$ 与 $\mathbb{C}^4$ 等同。对酉算子 $U$，该形式在维数为 $2$ 的子空间 $b_{\mathrm{out}} = U b_{\mathrm{in}}$ 上为零，所以由 @thm:sadj-extensions 的第3部分，其限制是自伴的。反过来，自伴延拓给出维数为 $2$ 的子空间 $L \subset \mathbb{C}^4$，其上 $|b_{\mathrm{out}}| = |b_{\mathrm{in}}|$ 成立。所以 $b_{\mathrm{in}}$ 在 $L$ 上单射，从而满射到 $\mathbb{C}^2$，$U = b_{\mathrm{out}} \circ b_{\mathrm{in}}^{-1}$ 是酉算子。
3. 对角块 $U = \operatorname{diag}(e^{i\theta_1}, e^{i\theta_2})$ 给出直和 $A_{\theta_1} \oplus A_{\theta_2}$。非对角块 $U$ 的元素为 $a$、$b$，模长为 $1$，它们给出 $u(1) = a u(2)$ 和 $u(3) = b u(0)$，把两个区间粘成周长为 $2$ 的环。
:::

::: solution exr:sadj-astara
1. 由 @prop:sadj-adjoint-graph 和 $(J M)^\perp = J (M^\perp)$（@exr:sadj-adjoint-graph），得 $\Gamma(A)^\perp = J^{-1} \Gamma(A^*) = \{ (-A^* y, y) : y \in D(A^*) \}$。由于 $A$ 是闭的，$\mathcal{H} \oplus \mathcal{H} = \Gamma(A) \oplus \Gamma(A)^\perp$，所以存在 $x \in D(A)$ 和 $y \in D(A^*)$ 使得 $(h, 0) = (x, A x) + (-A^* y, y)$。第二分量给出 $y = -A x$，所以 $A x \in D(A^*)$，即 $x \in D(A^* A)$；第一分量给出 $h = x + A^* A x$。
2. 若$h \perp D(A^* A)$，则将$h = x + A^* A x$如第1部分所述写出。然后$0 = \langle h, x \rangle = \lVert x \rVert^2 + \langle A x, A x \rangle$，因此$x = 0$和$h = 0$。对于$x, x' \in D(A^* A)$，$\langle x', A^* A x \rangle = \langle A x', A x \rangle = \langle A^* A x', x \rangle$，以及$\langle x, A^* A x \rangle = \lVert A x \rVert^2 \ge 0$。
3. 第1部分指出$\operatorname{ran}(A^* A + 1) = \mathcal{H}$。由@prop:sadj-real-point取$\lambda = -1$，可得对称算子$A^* A$是自伴的。
:::

::: solution exr:sadj-punctured-laplacian
$|u|^2 = \frac{e^{-\sqrt 2 r}}{r^2}$，所以$\int_{\mathbb{R}^3} |u|^2 = 4\pi \int_0^\infty e^{-\sqrt 2 r} \, dr = 2\sqrt 2 \, \pi < \infty$。对$r > 0$，$u$光滑，且与$\Delta u = \frac{f''(r)}{r}$、$f = e^{-\omega r}$中的$f'' = \omega^2 f = -i f$相容，所以$-\Delta u = i u$在$0$之外成立。对$\phi \in C_c^\infty(\mathbb{R}^3 \setminus \{0\})$，$\phi$的支集避开$0$附近的一个球；在那里用格林公式得$\langle u, -\Delta \phi \rangle = \langle -\Delta u, \phi \rangle = \langle i u, \phi \rangle$。所以$u \in D(A^*)$和$A^* u = i u$，$u \ne 0$。由@cor:sadj-essential-criterion知$A$不是本质自伴的。函数$C_c^\infty(\mathbb{R}^3)$的检验函数可在$0$处非零，那里$\Delta \frac{1}{r} = -4\pi \delta$，这些函数把$u$排除在伴随算子之外。
:::

::: solution exr:sadj-weyl-1910
1. 由@lem:sadj-weyl-circles的证明得$Q_b(m) = -y P_b |m|^2 + 2 \operatorname{Re}(e m) + d$和$c_b = \frac{\bar e}{y P_b}$。配方得$-y P_b |m - c_b|^2 = -y P_b |m|^2 + 2 \operatorname{Re}(e m) - \frac{|e|^2}{y P_b}$，所以$Q_b(m) = -y P_b |m - c_b|^2 + \frac{|e|^2 + y P_b d}{y P_b}$。因$|e|^2 - a d = |e|^2 + y P_b d = \frac{1}{4}$且$r_b = \frac{1}{2 y P_b}$，最后一项是$\frac{1}{4 y P_b} = y P_b r_b^2$。
2. 对每个$b$都有$m_\infty \in D_b$，所以$|m_\infty - c_b| \le r_b$；再由第1部分得$0 \le Q_b(m_\infty) \le y P_b r_b^2 = \frac{1}{4 y P_b}$。
3. 在极限点情形下$r_b = \frac{1}{2 y P_b} \to 0$，所以由第2部分得$P_b \to \infty$和$Q_b(m_\infty) \to 0$。再由@eq:sadj-weyl-identity得$y \int_0^b |\psi_{m_\infty}|^2 = \operatorname{Im} m_\infty - Q_b(m_\infty) \to \operatorname{Im} m_\infty$。此外$\varphi \notin L^2(0, \infty)$，因为$P_b \to \infty$。平方可积解构成子空间，含$\psi_{m_\infty} \ne 0$而不含$\varphi$，所以维数为$1$。
4. 这里$m_\infty = -\omega$且$\psi = e^{-\omega x}$，另有$\operatorname{Im} m_\infty = \frac{1}{\sqrt 2} = \int_0^\infty e^{-\sqrt 2 x} \, dx$（@chk:sadj-weyl）。
:::

::: solution exr:sadj-von-neumann-1930
1. 设$B$为闭对称扩张，则$A \subset B \subset A^*$。如@thm:sadj-extensions证明的第2部分，$D(B) = D(A) \oplus M$；且@eq:sadj-boundary-form-deficiency表明$M$是从子空间$D_W \subset K_+$到$K_-$的等距映射$W$的图。图范数分别是$\mathcal{H}$在$K_+$和$K_-$上的$\sqrt 2$倍，所以$D_W$闭，因为$D(B)$闭。反之，对这样的$W$，由极化知该形式在$\{ x + u + W u \}$上为零，且此定义域是闭的。
2. 真对称扩张都有真闭对称扩张，即它的闭包；由第1部分，这需要从某个$D_W \ne 0$到$K_-$的等距映射。该映射存在当且仅当$K_+ \ne 0$且$K_- \ne 0$。
3. 由@exr:sadj-half-line-indices，指标为$(1, 0)$。所以$n_- = 0$，不存在真对称扩张；又$n_+ \ne 0$，所以由@thm:sadj-basic-criterion知该算子不自伴。
:::

::: solution exr:sadj-robin-compute
对$h$循环并调用`RobinEigenvalues(h, 3, 0.01)`，得以下数值。

1. 每个$\lambda_k$随$h$增加而增大。在$h = -2.5$、$-2$和$-1.5$处，第二个特征值分别为$-3.1543$、$0$和$2.8543$，因此它在$0$处穿过$h = -2$，此时$F_o(0) = 1 + \frac{h}{2} = 0$。
2. 对$k = 1, 2, 3$，值$h \big( 1 - \lambda_k(h) / (k\pi)^2 \big)$在$h = 100$时为$3.882$、$3.878$、$3.872$，在$h = 1000$时为$3.988$，在$h = 10000$时为$3.999$，因此它们趋于$4$。Robin条件的作用相当于在每个端点外侧距离$\frac{1}{h}$处的Dirichlet条件，所以$\lambda_k \approx \frac{(k\pi)^2}{(1 + 2/h)^2} \approx (k\pi)^2 (1 - \frac{4}{h})$。
3. 当$h = -10$时，前两个特征值为$-100.0181$和$-99.9818$；当$h = -20, -40$时，两者都是$-h^2$（保留四位小数）：特征函数接近$e^{h x}$和$e^{h(1 - x)}$。第三个是$15.0716$、$12.1578$和$10.9332$，逐渐降到$\pi^2 = 9.8696$。
:::

::: solution exr:sadj-lean
这是对@def:sadj-self-adjoint的说明：自伴算子是闭的，因为它等于其伴随算子，而伴随算子由@prop:sadj-adjoint-graph可知是闭的。在Mathlib中，`A.IsClosed`指出`A`的图是闭的。

```lean
import Mathlib

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (A : E →ₗ.[ℂ] E) (hA : IsSelfAdjoint A) : A.IsClosed :=
  hA.isClosed
```

代码已用 Lean 4.36.0 和 Mathlib 检查。
:::
