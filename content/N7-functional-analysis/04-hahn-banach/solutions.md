---
title: 答案与解法
---

## 自我检测

::: answer chk:hahn-examples
1. $\lVert (t, t) \rVert_\infty = |t|$，所以是 $\lVert f \rVert = 1$。一个扩张是 $F(x, y) = a x + b y$ 与 $a + b = 1$，其范数是 $|a| + |b|$。这恰好是 $1$ 当且仅当 $a, b \ge 0$。因此，这些扩张是 $F = (a, 1 - a)$ 与 $0 \le a \le 1$，构成一段完整的区间。
2. $\lVert (t, t) \rVert_1 = 2 |t|$，所以 $\lVert f \rVert = \frac12$。一个扩展 $F = (a, b)$ 伴有 $a + b = 1$，其范数为 $\max(|a|, |b|) \ge \frac12 (a + b) = \frac12$，仅当 $a = b = \frac12$ 时取等。因此该扩展是唯一的。
3. 设 $L = \lim x$。若 $L \ge 0$，则 $|x_k - y_k| = |x_k + 1| \to L + 1 \ge 1$ 沿偶 $k$。若 $L < 0$，则 $|x_k - y_k| = |x_k - 1| \to 1 - L > 1$ 沿奇 $k$。在两种情况下皆有 $\lVert x - y \rVert_\infty \ge 1$。
:::

::: answer chk:hahn-analytic
1. $|x| + 2|y|$ 是一个范数，因此它是次线性的。$\max(x, 0)$ 是次线性的，因为它是两个线性映射的最大值。$x^2 + y^2$ 不是，因为将 $(x, y)$ 双倍会使其乘以 $4$。$|x - y| - x$ 是次线性的，因为它是半范数和线性映射的和。
2. $p(t, 0) = \max(t, 0)$的界限$\varphi t \le \max(t, 0)$给出$t > 0$，即$\varphi \le 1$；对于$t < 0$，它给出$\varphi \ge 0$。因此$0 \le \varphi \le 1$。对于$\varphi = \frac12$，$b = \inf_t (\max(t, 1) - \frac{t}{2}) = \frac12$，在$t = 1$处，以及$a = \sup_t (\frac{t}{2} - \max(t, -1)) = \frac12$在$t = -1$处。所以$c = \frac12$是唯一值，且$F(x, y) = \frac12 (x + y)$。
3. 为了证明并集$N_1$是一个子空间，且$g_1$是良定义的。链中任意两对元素可比较，因此$N_1$中的两个向量位于链的一个子空间内，而两对元素在公共点上具有相同的值。
:::

::: answer chk:hahn-normed
1. 对偶范数是 $\lVert \cdot \rVert_1$。对于 $x_0 = (1, 1)$，我们需要 $|a| + |b| = 1$ 和 $a + b = 1$，因此范数化函数是 $(a, 1 - a)$ 且满足 $0 \le a \le 1$。对于 $x_0 = (1, 0)$，我们需要 $a = 1$，所以 $b = 0$，而 $(1, 0)$ 是唯一的。
2. 恰好对于项数有限的 $a$，有 $a_k \ne 0$。对于这样的 $a$，$a_k$ 的符号构成一个 $x \in c_0$，具有 $\varphi_a(x) = \lVert a \rVert_1$。若存在无穷多个 $a_k \ne 0$，则值 $\pm \lVert a \rVert_1$ 需要对所有这些 $k$ 都有 $x_k = \pm \operatorname{sgn} a_k$，且仅有一个符号，而这个 $x$ 不在 $c_0$ 中。
3. $M \subseteq \overline{M}$给出$(\overline{M})^0 \subseteq M^0$。由连续性可知，一个有界$f$若在$M$上等于$0$，则在$\overline{M}$上等于$0$。所以$M^0 \subseteq (\overline{M})^0$。
:::

::: answer chk:hahn-bidual
1. $J$是恒等映射。泛函$J x$把$a \in X^*$映到$\langle a, x \rangle$，所以它在配对中由向量$x$给出，其范数为$\lVert x \rVert_1$。
2. $\Phi(\varphi_a) = \sum_k a_k k/(k + 1)$。若$\Phi = J x$且$x \in c_0$，则$x_k = \Phi(\varphi_{e_k}) = k/(k + 1)$。此序列趋于$1$，所以它不属于$c_0$。
3. 对偶空间$X^*$是完备的，因此$X^{**}$是巴拿赫空间（@prop:bop-dual-complete）。由@prop:hahn-bidual-isometry可知，$J$是从$X$到$J(X)$的等距同构。若$X$是完备的，则$J(X)$是完备的，从而是$X^{**}$中的闭集。若$J(X)$是闭的，则它作为巴拿赫空间的闭子集是完备的。$X$中的柯西序列$(x_n)$给出$(J x_n)$中的柯西序列，后者收敛于某个$J x$。于是$\lVert x_n - x \rVert = \lVert J x_n - J x \rVert \to 0$，所以$X$是完备的。
:::

::: answer chk:hahn-minkowski
1. 对于圆盘，$x \in t C$当且仅当$\lVert x \rVert_2 \le 2 t$，所以$p_C(x) = \lVert x \rVert_2/2$。对于半平面，$(x, y) \in t C$当且仅当$x < t$，所以$p_C(x, y) = \max(x, 0)$。这个$p_C$在半平面$x \le 0$上是$0$。
2. $p_C(-2, 3) = \max(2, -3, 1) = 2$。射线从$C$出发，经过$(-2, 3)/2 = (-1, \frac32)$，位于$x = -1$的一侧。
3. 它包含关于$0$、半径为$\frac12$的圆盘，因此是吸收的。但它不是平衡的：$(1.2, 0)$在它里面，而$(-1.2, 0)$不在。
:::

::: answer chk:hahn-separation
1. 在开单位圆盘上，$2 x + y < \sqrt5$，且$\sqrt5$是上确界。在点$(2, 1)$处，值为$5$。因此这条直线在$\sqrt5 \le c \le 5$时分离。
2. $\mathbb{R}$的非空闭凸子集是闭区间。若$A$和$B$不相交，则一个在另一个的左边，比如$A \subseteq (-\infty, \alpha]$和$B \subseteq [\beta, \infty)$，其中$\alpha = \sup A$且$\beta = \inf B$。于是$\alpha \in A$且$\beta \in B$，所以$\alpha < \beta$，而$c = \frac12 (\alpha + \beta)$严格分离它们。在$\mathbb{R}^2$中，@fig:hahn-strict右图中的两个集合不能严格分离：一个是满足$x y \ge 1$且$x > 0$的集合，另一个是半平面$y \le 0$。
3. 求到$A$中集合$B$的最短距离$2 \delta > 0$。没有紧致性时，下确界可以是$0$，如@fig:hahn-strict的右图所示。
:::

::: answer chk:hahn-banach-limit
1. 假设某$n$项组成的窗口含有幂$2^i < 2^{i+1} < \dots < 2^{i+m-1}$。则$2^i (2^{m-1} - 1) \le n - 1$，所以$2^{m-1} \le n$且$m \le 1 + \log_2 n$。如@ex:hahn-squares中那样，对每个$n$有$0 \le L(x) \le (1 + \log_2 n)/n$，所以$L(x) = 0$。
2. 不是。设$x$为@ex:hahn-squares中的序列，且$y = -x$。则$\limsup x_k = 1$且$\limsup y_k = 0$，因为对每个不是平方数的$k$都有$y \le 0$和$y_k = 0$。但$x + y = 0$，所以$\limsup (x_k + y_k) = 0 \ne 1$。
3. $x - y$只有有限项$\ne 0$，所以它在$c_0$中，并且由@thm:hahn-banach-limit-exists得$L(x - y) = 0$。
:::

::: answer chk:hahn-link-c4
1. 锥$K = \{ A x : x \ge 0 \}$是闭凸集，且$b \notin K$。@cor:hahn-closed-convex给出一个$y$，满足$\sup_{z \in K} \langle y, z \rangle < \langle y, b \rangle$。由于$K$是包含$0$的锥，上确界为$0$。所以对一切$x \ge 0$有$\langle A^T y, x \rangle \le 0$，即$A^T y \le 0$，并且$\langle y, b \rangle > 0$。向量$-y$是法卡斯引理另一系统的解。
2. $T$的值域包含每个只有有限项$\ne 0$的序列，所以在$\ell^2$中稠密。但它不包含$b = (1/k)_k$，因为$T x = b$迫使$x = \mathbf{1}$。所以值域不是闭的。
3. 在$\mathbb{R}^n$中，不可以。非空凸集相对于其仿射包有内点，而且C4分离任意两个非空不相交的凸集（@prop:cvxs-disjoint-separation）。在无限维情形中，这个条件是必要的，正如@ex:hahn-dense-subspace所示。
:::

## 练习题

::: solution exr:hahn-extensions-r3
对于$\lVert \cdot \rVert_1$，$\lVert (t, t, 0) \rVert_1 = 2 |t|$，所以$\lVert f \rVert = \frac12$。扩张$F = (\alpha, \beta, \gamma)$满足$\alpha + \beta = 1$，其范数为$\max(|\alpha|, |\beta|, |\gamma|) \ge \frac12 (\alpha + \beta) = \frac12$。等号成立当且仅当$\alpha = \beta = \frac12$且$|\gamma| \le \frac12$。取$p = \frac12 \lVert \cdot \rVert_1$和$x_0 = (0, 0, 1)$，@prop:hahn-one-step给出$b = \inf_t (|t| + \frac12 - t) = \frac12$和$a = \sup_t (t - |t| - \frac12) = -\frac12$。因此区间$[-\frac12, \frac12]$就是允许值$c = F(x_0) = \gamma$的集合。

对于$\lVert \cdot \rVert_2$，$\lVert f \rVert = 1/\sqrt2$。扩张$F = (\alpha, \beta, \gamma)$满足$\alpha + \beta = 1$和$\alpha^2 + \beta^2 + \gamma^2 \ge \frac12 (\alpha + \beta)^2 = \frac12$，等号仅在$\alpha = \beta = \frac12$且$\gamma = 0$时成立。所以扩张$(\frac12, \frac12, 0)$是唯一的。
:::

::: solution exr:hahn-gauge-square
正方形是$\lVert \cdot \rVert_\infty$的闭单位球，由@prop:hahn-gauge的第5部分可知，它的度量是$\lVert \cdot \rVert_\infty$。对于盒子，$t C$由$-t \le x \le 2 t$和$-3 t \le y \le t$给出。所以$p_C(x, y) = \max(-x, x/2, -y/3, y)$。这些值分别是$p_C(4, 0) = 2$、$p_C(-1, -1) = 1$和$p_C(1, 2) = 2$。它不是半范数，因为$p_C(-4, 0) = 4 \ne p_C(4, 0)$。
:::

::: solution exr:hahn-banach-limit-alternating
$x + S^* x = \mathbf{1}$，所以$L(x) + L(S^* x) = 1$，从而由$L(S^* x) = L(x)$得$L(x) = \frac12$。对于$y$，$S^* y = -y$，所以$L(y) = L(S^* y) = -L(y)$，且$L(y) = 0$。
:::

::: solution exr:hahn-sublinear-check
1. 次线性：$\sup_k (x_k + y_k) \le \sup_k x_k + \sup_k y_k$，并且对$t \ge 0$有$\sup_k t x_k = t \sup_k x_k$。
2. 不是次线性的。取$x = (0, 1, 1, 1, \ldots)$和$y = (1, 0, 1, 1, \ldots)$，则$p(x) = p(y) = 0$，但$p(x + y) = 1$。
3. 次线性的，因为它是半范数$\limsup_k |x_k|$与线性映射$x_1$之和。
4. 不是次线性的。每个次线性的$p$都满足$p(x) + p(-x) \ge p(0) = 0$，但这里$p(e_2) + p(-e_2) = -2$。
5. 次线性的，因为它是一个半范数。它是有限的，因为它不超过$\lVert x \rVert_\infty$。
:::

::: solution exr:hahn-complex-real
1. $(2 + i)(x + i y) = (2x - y) + i (x + 2y)$，所以$u(x, y) = 2x - y$。由于$i z = -y + i x$，$u(i z) = -2y - x$，且$u(z) - i u(i z) = (2x - y) + i (x + 2y) = f(z)$。
2. $|u(x)| \le |f(x)|$给出$\lVert u \rVert \le \lVert f \rVert$。记$f(x) = |f(x)| e^{i \theta}$。如同@thm:hahn-complex的证明，$|f(x)| = f(e^{-i \theta} x) = u(e^{-i \theta} x) \le \lVert u \rVert \lVert x \rVert$。所以$\lVert f \rVert \le \lVert u \rVert$。在第1部分中，$\lVert f \rVert = |2 + i| = \sqrt5$，而$u$在$\mathbb{R}^2$上取欧几里得范数，其范数为$\lVert (2, -1) \rVert_2 = \sqrt5$。
3. 设$X$是复赋范空间。若$M$是子空间且$f \in M^*$，对半范数$p(x) = \lVert f \rVert \lVert x \rVert$应用@thm:hahn-complex。它给出满足$|F| \le p$的$F$，所以$\lVert F \rVert = \lVert f \rVert$。对于$x_0 \ne 0$，在$\mathbb{C} x_0$上定义$g(\lambda x_0) = \lambda \lVert x_0 \rVert$。则$|g(\lambda x_0)| = \lVert \lambda x_0 \rVert$，所以$\lVert g \rVert = 1$，其扩张$f$满足$\lVert f \rVert = 1$和$f(x_0) = \lVert x_0 \rVert$。
:::

::: solution exr:hahn-dual-separable-apps
1. 若$(\ell^\infty)^*$是可分的，则由@prop:hahn-dual-separable知$\ell^\infty$也是可分的。这与@prop:bsp-ellinfty-nonseparable矛盾。
2. $|u(s) - u(t)| \le 2 \lVert u \rVert_\infty$，所以$\lVert \delta_s - \delta_t \rVert \le 2$。一个连续$u$，满足$\lVert u \rVert_\infty = 1$、$u(s) = 1$和$u(t) = -1$时取等号。以$\delta_t$为中心、半径为$1$的开球两两不交，而且这样的球有不可数个。$C[0, 1]^*$的稠密子集与每个球相交，所以它是不可数的。但$C[0, 1]$是可分的，依据系数为有理数的多项式。所以@prop:hahn-dual-separable的逆命题又不成立。
3. $(\ell^1)^* = \ell^\infty$ 等距地，所以 $(\ell^1)^{**}$ 与 $(\ell^\infty)^*$ 等距，根据第 1 部分，它不是可分的。其像 $J(\ell^1)$ 与 $\ell^1$ 等距，所以它是可分的。因此 $J(\ell^1) \ne (\ell^1)^{**}$。
:::

::: solution exr:hahn-distance-plane
1. 设$M = \ker f$，并取$x_1$满足$f(x_1) = 1$。对于$g \in M^0$和$x \in X$，$x - f(x) x_1 \in M$，所以$g(x) = g(x_1) f(x)$。因此$M^0 = \{ \lambda f \}$，而$\lVert \lambda f \rVert \le 1$表示$|\lambda| \le 1/\lVert f \rVert$。由@prop:hahn-distance得$\operatorname{dist}(x_0, M) = \max \lambda f(x_0) = |f(x_0)|/\lVert f \rVert$。
2. $f(x_0) = 5$。对于$\lVert \cdot \rVert_1$、$\lVert \cdot \rVert_2$和$\lVert \cdot \rVert_\infty$，$f = (1, 2)$的对偶范数分别为$\lVert (1, 2) \rVert_\infty = 2$、$\lVert (1, 2) \rVert_2 = \sqrt5$和$\lVert (1, 2) \rVert_1 = 3$。所以距离为$\frac52$、$\sqrt5$和$\frac53$。
3. 对$\lVert \cdot \rVert_1$：$(3, -\frac32)$，因为$x_0 - (3, -\frac32) = (0, \frac52)$。对$\lVert \cdot \rVert_2$：$(2, -1)$，因为$x_0 - (2, -1) = (1, 2)$的长度为$\sqrt5$。对$\lVert \cdot \rVert_\infty$：$(\frac43, -\frac23)$，因为$x_0 - (\frac43, -\frac23) = (\frac53, \frac53)$。这三个点都在同一条直线上。
:::

::: solution exr:hahn-banach-limit-periodic
1. $x + S^* x + (S^*)^2 x = 3 \cdot \mathbf{1}$，因为每个块$0, 1, 2$都旋转了。所以$3 L(x) = 3$和$L(x) = 1$。
2. $\sum_{j < n} (S^*)^j x = (x_1 + \dots + x_n) \mathbf{1}$，所以$n L(x) = x_1 + \dots + x_n$。
3. 设$x = (1, 0, 1, 0, \ldots)$和$y = S^* x = (0, 1, 0, 1, \ldots)$。则$x y = 0$，所以$L(x y) = 0$，而由第2部分得$L(x) L(y) = \frac14$。
:::

::: solution exr:hahn-unique-strictly-convex
1. 设$f$是子空间$M$上的有界泛函。若$f = 0$，则范数为$0$的扩张唯一，即为$0$。否则，可假设$\lVert f \rVert = 1$。设$F_1 \ne F_2$为两个范数均为$1$的扩张。则$G = \frac12 (F_1 + F_2)$延拓了$f$，故$\lVert G \rVert \ge 1$。但$X^*$是严格凸的，所以$\lVert G \rVert < 1$。矛盾。
2. $(\ell^p)^*$与$\ell^q$是等距的（$1 < q < \infty$，见@thm:bop-dual-ellp）。由@prop:bsp-clarkson可知，$\ell^q$是一致凸的，因此是严格凸的。应用第一部分。
3. 这些延拓是$\varphi_b$，其中$b \in \ell^\infty$，$b_1 = 1$，且对$k \ge 2$有$|b_k| \le 1$，因为$\lVert \varphi_b \rVert = \lVert b \rVert_\infty$（@thm:bop-dual-ell1）。这样的延拓有无穷多个。
:::

::: solution exr:hahn-projection-norm
1. 设$f$是$x_0$的范数化泛函（@thm:hahn-norming），并设$P x = f(x) x_0/\lVert x_0 \rVert$。则$P x_0 = x_0$，故$P^2 = P$，且值域为$\mathbb{R} x_0$。又有$\lVert P x \rVert = |f(x)| \le \lVert x \rVert$，以及$\lVert P x_0 \rVert = \lVert x_0 \rVert$。所以$\lVert P \rVert = 1$。
2. $\lVert x_0 \rVert_\infty = 1$，且$\delta_1(u) = u(1)$满足$\lVert \delta_1 \rVert = 1$和$\delta_1(x_0) = 1$。所以$P u = u(1) \, t$是范数为$1$的投影。
3. $g(u) = 2 \int_0^1 u$满足$g(x_0) = 1$，所以$P^2 = P$是投影，值域为$\mathbb{R} x_0$。又$\lVert P u \rVert_\infty = 2 |\int_0^1 u| \le 2 \lVert u \rVert_\infty$，且当且仅当$u = 1$时取等号。所以$\lVert P \rVert = 2$。
:::

::: solution exr:hahn-compute
1. `Gauge`给出了$p_C(3, 3) = 2.25$、$p_C(-2, 0) = 2$、$p_C(1, 1) = 0.75$和$p_C(0, -3) = 2$。在$(1, 1)$处手算：五条边分别给出$(a_i, b_i) = ((2, 1), 4)$、$((-1, 2), 3)$、$((-2, 0), 2)$、$((-1, -2), 3)$和$((2, -1), 4)$。在$(1, 1)$处，五个商分别为$\frac34$、$\frac13$、$-1$、$-1$和$\frac14$，其中最大的是$\frac34$。
2. 借助这六个向量$\pm e_i$，`OneStep`给出了$x_0 = e_3$的区间$[0, 0]$，以及$x_0 = e_1$的区间$[0, 1]$。范数为$1$的延拓$F = (a, b, c)$满足$a + b = 1$和$|a| + |b| + |c| = 1$。所以$c = 0$和$a, b \ge 0$：延拓为$(a, 1 - a, 0)$，其中$0 \le a \le 1$，这与两个区间都相符。
3. `Separate`给出了$z = (-2, -1)$和$c = -8.5$。所以$f(x, y) = -2x - y$，这条线是$2x + y = 8.5$。在$P$上，$2x + y$的值最多为$6$，在$Q$上，它们至少为$11$。两个包络之间的距离是$\lvert z \rvert = \sqrt5 = 5/\lVert (2, 1) \rVert_2$。在添加$(2, 1)$到$Q$之后，程序报告两个包络相交。确实，$(2, 1) = \frac13 (3, 0) + \frac12 (2, 2) + \frac16 (0, 0)$位于$P$的包络内。
:::

::: solution exr:hahn-lean
在 Mathlib 中，`exists_dual_vector`是@thm:hahn-norming的第二部分。其证明用到了`exists_extension_norm_eq`，即保持相同范数的延拓。对于两个点，把它应用于`x - y`。

```lean
import Mathlib.Analysis.Normed.Module.HahnBanach

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example (x : E) (hx : x ≠ 0) : ∃ g : StrongDual ℝ E, ‖g‖ = 1 ∧ g x = ‖x‖ :=
  exists_dual_vector ℝ x (norm_ne_zero_iff.mpr hx)

example (x y : E) (h : x ≠ y) : ∃ g : StrongDual ℝ E, g x ≠ g y := by
  obtain ⟨g, -, hg⟩ := exists_dual_vector ℝ (x - y) (norm_ne_zero_iff.mpr (sub_ne_zero.mpr h))
  refine ⟨g, fun hxy => ?_⟩
  have h0 : g (x - y) = 0 := by rw [map_sub, hxy, sub_self]
  rw [hg] at h0
  exact h (sub_eq_zero.mp (norm_eq_zero.mp h0))
```

该代码已用 Lean 4.36.0 和 Mathlib 验证过。
:::

::: solution exr:hahn-minimal-sublinear
1. 由$f(m) \ge -p(-m)$和$p(-m) \le p(-x) + p(x - m)$得到$p(x - m) + f(m) \ge -p(-x)$，所以$p'$是实数。对$s > 0$，代入$m = s m'$得到$p'(s x) = s \, p'(x)$和$p'(0) = 0$。对$m_1, m_2 \in M$，
$$ p(x + y - m_1 - m_2) + f(m_1 + m_2) \le \big( p(x - m_1) + f(m_1) \big) + \big( p(y - m_2) + f(m_2) \big) , $$
取下确界得到$p'(x + y) \le p'(x) + p'(y)$。取$m = 0$得到$p' \le p$。对$m' \in M$，有$p(m' - m) + f(m) \ge f(m' - m) + f(m) = f(m')$，而$m = m'$给出值$f(m')$。所以在$M$上有$p' = f$。线性泛函$F \le p'$在$M$上有$F \le f$，而$F(-m) \le f(-m)$给出$F \ge f$。所以在$M$上有$F = f$。
2. 设$\mathcal{C}$是一族次线性泛函$q \le p'$组成的链，且$q_0 = \inf_{\mathcal{C}} q$。每个$q$都满足$q(x) \ge -q(-x) \ge -p'(-x)$，所以$q_0$是实数。它还是正齐次的。对$x, y$和$\varepsilon > 0$，取$q_1, q_2 \in \mathcal{C}$使得$q_1(x) < q_0(x) + \varepsilon$和$q_2(y) < q_0(y) + \varepsilon$，并令$q$为两者中较小的一个。则$q_0(x + y) \le q(x) + q(y) < q_0(x) + q_0(y) + 2 \varepsilon$。所以$q_0$是族中的下界，由 Zorn 引理可得一个极小的$q$。
3. 由$q(y + t x_0) \ge t q(x_0) - q(-y)$可知，$q_1$是实数。正齐次性来自$t = s t'$。对于$y, z$和$t, u \ge 0$，
$$ q(y + z + (t + u) x_0) - (t + u) q(x_0) \le \big( q(y + t x_0) - t q(x_0) \big) + \big( q(z + u x_0) - u q(x_0) \big) , $$
所以$q_1$是次可加的。取$t = 0$得到$q_1 \le q$。由极小性得$q_1 = q$。取$t = 1$得到$q(-x_0) = q_1(-x_0) \le q(0) - q(x_0) = -q(x_0)$。当$q(x_0) + q(-x_0) \ge q(0) = 0$时，等号成立。
4. 由第3部分，对所有$x$有$q(-x) = -q(x)$。所以$q(x + y) = -q(-x - y) \ge -q(-x) - q(-y) = q(x) + q(y)$，从而$q$是可加的。对$t \ge 0$和$q(-x) = -q(x)$，当$q(t x) = t q(x)$时，$q$是线性的。于是$F = q$是线性的，且$F \le p' \le p$，并由第1部分延拓$f$。
:::

::: solution exr:hahn-hilbert-strict
1. $K$是凸的，因为$B$和$A$都是凸的。设$b_n - a_n \to k$。$(b_n)$的一个子列收敛到某点$b \in B$，因为$B$是紧的。沿该子列有$a_n \to b - k$，并由$A$是闭集得$b - k \in A$。所以$k = b - (b - k) \in K$。由于$A \cap B = \emptyset$，得$0 \notin K$。
2. 对$k \in K$和$0 < \lambda \le 1$，点$z + \lambda (k - z)$在$K$中。所以$\lVert z + \lambda (k - z) \rVert^2 \ge \lVert z \rVert^2$，即$2 \lambda \langle z, k - z \rangle + \lambda^2 \lVert k - z \rVert^2 \ge 0$。两边除以$\lambda$，再令$\lambda \to 0$，得到$\langle z, k \rangle \ge \lVert z \rVert^2$。
3. 对$a \in A$和$b \in B$，有$f(b) - f(a) = \langle z, b - a \rangle \ge \lVert z \rVert^2 > 0$。所以$\inf_B f - \sup_A f \ge \lVert z \rVert^2$。若$z = b_0 - a_0$，则$f(b_0) - f(a_0) = \lVert z \rVert^2$，此时等号成立。证明只用到$H$的完备性（由@thm:bsp-nearest-point），并未用到 Hahn-Banach 定理。
:::

::: solution exr:hahn-ellinfty-annihilator
1. $c_0$是闭集，且由@ex:hahn-dist-c0得$\operatorname{dist}(\mathbf{1}, c_0) = 1$。由@prop:hahn-distance，存在$g \in c_0^0$，满足$\lVert g \rVert \le 1$和$g(\mathbf{1}) = 1$。于是$\lVert g \rVert \ge g(\mathbf{1})/\lVert \mathbf{1} \rVert_\infty = 1$。
2. 对每个$k$都有$g(e_k) = 0$。若$g = \varphi_b$，则对每个$k$有$b_k = 0$，所以$g = 0$，这与$g(\mathbf{1}) = 1$矛盾。
3. 对每个$n$，把$b_1, \dots, b_n$的符号排成序列$x$，后面补零，则该序列满足$\lVert x \rVert_\infty \le 1$和$f(x) = \sum_{k \le n} |b_k|$。所以$\sum_{k \le n} |b_k| \le \lVert f \rVert$，且$b \in \ell^1$。泛函$h = f - \varphi_b$在每个$e_k$处取值为$0$，因此在$c_{00}$上如此，进而在其闭包$c_0$上也如此。若$\varphi_b + h = \varphi_{b'} + h'$，则由在$e_k$处的值得到$b = b'$，进而得到$h = h'$。
:::

::: solution exr:hahn-separable-dominated
1. 有$p(x) \le p(y) + p(x - y) \le p(y) + C \lVert x - y \rVert$，并且把$x$和$y$互换后同样成立。
2. 设$(x_n)$稠密，按@prop:hahn-separable-case的证明，逐步把$f$延拓到$M_n = M_{n-1} + \mathbb{R} x_n$，每一步取$c = b$。其并集$D$是稠密子空间，其上有一个线性泛函$F_0 \le p$。于是$|F_0(x)| \le \max(p(x), p(-x)) \le C \lVert x \rVert$，所以由第4.1节，$F_0$可以延拓为$X$上的有界泛函$F$。对$x \in X$，取$d_j \in D$使$d_j \to x$。则$F(d_j) \le p(d_j)$，且由第1部分，两边都连续。所以$F(x) \le p(x)$。
3. 答案是$\varphi_a$在$a_k \ge 0$条件下对所有$k$和$\sum_k a_k \le 1$的集合。确实，$F = \varphi_a \le p$与$x = -e_k$得到$-a_k \le 0$，而与$x = e_1 + \dots + e_n$相配则得到$\sum_{k \le n} a_k \le 1$。反过来，每一个$x \in c_0$都有$\sup_k x_k \ge 0$，因为$x_k \to 0$。所以$\sum_k a_k x_k \le (\sum_k a_k) \sup_k x_k \le \sup_k x_k$。
:::

::: solution exr:hahn-moments-1927
1. $|\sum_i a_i c_i| = |f(\sum_i a_i x_i)| \le K \lVert \sum_i a_i x_i \rVert$.
2. 设$N$是这些$x_i$张成的空间，并设$g(\sum_i a_i x_i) = \sum_i a_i c_i$。若$\sum_i a_i x_i = \sum_i a'_i x_i$，则关于$a_i - a'_i$的条件给出$\sum_i a_i c_i = \sum_i a'_i c_i$。所以$g$是良定义的。它是线性的，且$|g(y)| \le K \lVert y \rVert$。由@thm:hahn-norming，它可以延拓为$f \in X^*$，满足$\lVert f \rVert \le K$和$f(x_i) = c_i$。
3. 该条件说的是：对所有$a$和$b$有$|a + b c| \le \max_t |a + b t| = \max(|a|, |a + b|)$。由情形$(a, b) = (0, 1)$得到$|c| \le 1$，而$(1, -1)$得到$|1 - c| \le 1$。所以$0 \le c \le 1$。反之，对$0 \le c \le 1$，$f = \delta_c$满足$\lVert f \rVert = 1$、$f(1) = 1$和$f(t) = c$。所以答案是$[0, 1]$。
4. 取$a = (0, 1, -1)$，则$\sum_i a_i x_i = t - t^2$，且$\lVert t - t^2 \rVert_\infty = \frac14$。该条件要求$|\frac12 - 0| \le \frac14$，这是不成立的。由第1部分，不存在这样的$f$。
:::

::: solution exr:hahn-invariant-mean-1923
1. 每个平均值都至少为$\inf f$，所以$p(f)$是实数；由$n = 1$和$a_1 = 0$得$p(f) \le \sup f$。对$t \ge 0$的齐次性是显然的。设$\varepsilon > 0$，并取$a_1, \dots, a_n$使$f$，取$b_1, \dots, b_m$使$g$，使它们分别与$\varepsilon$和$p(f)$相差不超过$p(g)$。令$F(y) = \frac1n \sum_i f(y + a_i)$和$G(y) = \frac1m \sum_j g(y + b_j)$。则
$$ \frac{1}{n m} \sum_{i, j} (f + g)(x + a_i + b_j) = \frac1m \sum_j F(x + b_j) + \frac1n \sum_i G(x + a_i) \le \sup F + \sup G . $$
所以 $p(f + g) < p(f) + p(g) + 2 \varepsilon$。
2. 取$a_i = i a$对应$i = 1, \dots, n$时，$f(x + i a) - f(x + (i + 1) a)$的平均值相消后等于$(f(x + a) - f(x + (n + 1) a))/n \le 2 \lVert f \rVert_\infty/n$。所以$p(f - \tau_a f) \le 0$。
3. 对@thm:hahn-dominated取$M = \{0\}$，得到一个线性泛函$L \le p$。于是$L(f) \le \sup f$和$L(f) = -L(-f) \ge \inf f$。由第2部分得$L(f - \tau_a f) \le 0$。又对$g = \tau_a f$有$\tau_a f - f = g - \tau_{-a} g$，所以$L(\tau_a f - f) \le 0$。因此$L(\tau_a f) = L(f)$。
4. $1_{A \cup B} = 1_A + 1_B$ 对不相交的 $A, B$ 成立，因此 $\mu$ 是有限可加的。把 $A$ 旋转 $a$ 后，指示函数是 $\tau_{-a} 1_A$，因此 $\mu$ 不变。$n$ 段弧 $[j/n, (j + 1)/n)$ 是 $[0, 1/n)$ 的旋转，且它们划分了 $[0, 1)$，因此 $n \, \mu([0, 1/n)) = L(\mathbf{1}) = 1$。弧 $[0, r/n)$ 是其中 $r$ 段弧的并集，因此其测度为 $r/n$。
:::
