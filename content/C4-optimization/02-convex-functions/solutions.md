---
title: 答案与解法
---

## 自我检测

::: answer chk:cvxf-definition
对：它是三个仿射函数的逐点最大值，而每个仿射函数都是凸函数。它在 0 处的下水平集是$\{ (x, y) : x + y \le 0 , \ 2x - y \le 0 \}$，即平面上满足$2x \le y \le -x$的部分。它是两个半平面的交集，因此是凸的；事实上，凸函数的每个下水平集都是凸集。
:::

::: answer chk:cvxf-operations
范数$\lVert x \rVert$是凸的，仿射函数$1 - x_1$也是凸的，所以它们的逐点最大值是凸的（由@prop:cvxf-supremum）。映射$x \mapsto x_1 + x_2$是线性的，$t \mapsto t^2$是凸的，所以$(x_1 + x_2)^2$是凸的（由@prop:cvxf-operations的仿射代换）。两个凸函数之和仍是凸的。
:::

::: answer chk:cvxf-first-order
黑塞矩阵的行是$(2, 1)$和$(1, 2)$，特征值为$1$和$3$。它是正定的，所以$f$严格凸。梯度$(2x + y - 3, \ x + 2y)$在$(2, -1)$处为零，而$f(2, -1) = 4 - 2 + 1 - 6 = -3$是最小值。
:::

::: answer chk:cvxf-strong-smooth
黑塞矩阵的行是$(4, 2)$和$(2, 4)$，特征值为$2$和$6$。所以$\mu = 2$、$L = 6$、$\kappa = 3$。在$p = (1, 0)$处有$f(p) = 2$和$\nabla f(p) = (4, 2)$。下降引理表明$f(0, 0) \le 2 + \langle (4, 2), (-1, 0) \rangle + 3 \cdot 1 = 1$，而确实有$f(0, 0) = 0$。
:::

::: answer chk:cvxf-subgradients
对于$\lvert x \rvert + x^2$，@prop:cvxf-subdifferential-rules的规则2给出$\partial f(0) = [-1, 1] + \{ 0 \} = [-1, 1]$。对于$\max(x, 2x, 0)$，三个函数在$0$处的值都是$0$，所以由规则3，$\partial f(0)$是$\{ 1, 2, 0 \}$的凸包，即区间$[0, 2]$。两者都包含$0$，所以$0$是两个函数的极小值点。对于第二个函数，每个$x \le 0$都是极小值点。
:::

::: answer chk:cvxf-conjugate
对于$\lvert x \rvert$，由@sec:cvxf-conjugate的第5条，共轭在$[-1, 1]$上为$0$，其余处为$+\infty$。对于$-\log x$，当$y \ge 0$时函数$yx + \log x$无界。对于$y < 0$，最大值在$x = -1/y$处取得，所以$f^*(y) = -1 - \log(-y)$。在$x = 2$处有$y = -1$：$f(2) + f^*(-1) = -\log 2 - 1 \approx -1.693$，它至少为$\langle 2, -1 \rangle = -2$。
:::

::: answer chk:cvxf-quasiconvex
不对。点$(1, 0)$和$(0, 1)$都在值为0的下水平集内，但它们的中点满足$f = \frac14$。在该象限上它也不是拟凸的：$(4, \frac14)$和$(\frac14, 4)$都满足$f = 1$，但它们的中点满足$f = 2.125^2 > 1$。它在象限内是对数凹的，因为$\log f = \log x_1 + \log x_2$是凹函数。
:::

## 练习题

::: solution exr:cvxf-normal-cone
1. $g \in \partial \iota_C(x)$表示对一切$y$都有$\iota_C(y) \ge \langle g, y - x \rangle$。这对$y \notin C$成立；对$y \in C$，它表示$\langle g, y - x \rangle \le 0$。对每个$y$，这些$g$组成的集合都是经过原点的闭半空间，所以它们的交集是闭凸锥。
2. 在中心处为$\{ 0 \}$。在$(1, \frac12)$处为射线$\{ (t, 0) : t \ge 0 \}$。在$(1, 1)$处为该象限$\{ (s, t) : s, t \ge 0 \}$。
3. 射线$\{ t x : t \ge 0 \}$：由柯西–施瓦茨不等式，对圆盘内的一切$y$都有$\langle g, y - x \rangle \le 0$，当且仅当$g$是$x$的非负倍数。
:::

::: solution exr:cvxf-quasiconvex-line
在 $\mathbb{R}$ 中，凸集是区间。如果 $f$ 具有三种形状之一且 $s < t < u$ 成立，则 $f(t) \le \max(f(s), f(u))$ 成立，因此每个子水平集都是区间。反之，设 $f$ 为准凸函数，$c$ 是 $f$ 在闭区间 $[a, b]$ 上的最小值点。如果 $f$ 在 $[a, c]$ 上不是非增的，则存在 $s < t \le c$ 使得 $f(s) < f(t)$；那么 $s$ 和 $c$ 位于水平集 $\max(f(s), f(c)) < f(t)$ 上，但 $t$ 不在，这是不可能的。同样地，$f$ 在 $[c, b]$ 上是非减的。现在设 $c_k$ 在 $[-k, k]$ 上最小化 $f$。如果一个子列收敛到 $c$，则对于那些 $k$，$f$ 在 $[-k, c_k]$ 上是非增的，且在 $[c_k, k]$ 上是非减的，由连续性可知，$f$ 在 $c$ 处达到最小值并在此之后递增。如果 $c_k \to +\infty$，则对所有足够大的 $k$，$f$ 在 $[-k, c_k]$ 上是非增的，因此 $f$ 是单调的；$c_k \to -\infty$ 情况相同。
:::

::: solution exr:cvxf-monotone-convex
设 $z_t = x + t(y - x)$。对于 $s < t$，$\varphi'(t) - \varphi'(s) = \langle \nabla f(z_t) - \nabla f(z_s), y - x \rangle = \frac{1}{t - s} \langle \nabla f(z_t) - \nabla f(z_s), z_t - z_s \rangle \ge 0$。因此 $\varphi$对每条直线都是凸的，进而 $f$也是凸的：$x, y$的凸性不等式在 $0$和 $1$处等价于 $\varphi$的凸性不等式。
:::

::: solution exr:cvxf-logistic
1. $\nabla \ell(x) = -b \sigma(-u) a$，因为$\frac{d}{du} \log(1 + e^{-u}) = -\sigma(-u)$。再次求导，并利用$\sigma' = \sigma (1 - \sigma)$和$b^2 = 1$，可得$\sigma(-u)(1 - \sigma(-u)) a a^{\mathsf T} = \sigma(u) \sigma(-u) a a^{\mathsf T}$。
2. 因子$p(1 - p)$（其中$p = \sigma(u)$）位于$(0, \frac14]$内，而$a a^{\mathsf T}$的特征值为$\lVert a \rVert^2$和0。因此$0 \preceq \nabla^2 \ell \preceq \frac14 \lVert a \rVert^2 I$，由@prop:cvxf-hessian-bounds可得$L = \frac14 \lVert a \rVert^2$。在$x = 0$处等号成立，所以不存在更小的$L$。
3. 对于$n \ge 2$，黑塞矩阵在垂直于$a$的方向上有特征值$0$。对于$n = 1$，当$u \to \infty$时$\sigma(u) \sigma(-u) \to 0$。两种情况下都没有$\mu > 0$能从下方压住黑塞矩阵。加入岭项后，$\mu = \lambda$，且$L = \frac14 \lVert a \rVert^2 + \lambda$。
:::

::: solution exr:cvxf-self-conjugate
由$y = x$，@eq:cvxf-fenchel-young得$2 f(x) \ge \lVert x \rVert^2$，故$f \ge q$对$q = \frac12 \lVert \cdot \rVert^2$。若$g \le h$，则$\langle y, x \rangle - h(x) \le \langle y, x \rangle - g(x)$，所以$h^* \le g^*$。因此$f = f^* \le q^* = q$，且$f = q$。
:::

::: solution exr:cvxf-norm-conjugate
1. 若$\lVert y \rVert_* \le 1$，则对一切$x$都有$\langle y, x \rangle \le \lVert x \rVert$，所以上确界为$0$，在$x = 0$处取到。若$\lVert y \rVert_* > 1$，则存在$x$使$\lVert x \rVert \le 1$且$\langle y, x \rangle > 1$。于是$\langle y, tx \rangle - \lVert tx \rVert \ge t (\langle y, x \rangle - 1) \to \infty$。
2. $\lVert \cdot \rVert_1$的单位球上的线性函数，其最大值在某个顶点$\pm e_i$处取得，所以对偶范数是$\max_i \lvert y_i \rvert$。对于欧氏范数，由柯西–施瓦茨不等式得$\langle y, x \rangle \le \lVert y \rVert$，等号在$x = y / \lVert y \rVert$处成立。
3. 把$x$写成$r u$，其中$r \ge 0$，且$\lVert u \rVert_1 = 1$。于是$\sup_x (\langle y, x \rangle - \frac12 \lVert x \rVert_1^2) = \sup_{r \ge 0} (r \lVert y \rVert_\infty - \frac12 r^2) = \frac12 \lVert y \rVert_\infty^2$。
:::

::: solution exr:cvxf-subdifferential-sum
对于$g_i \in \partial f_i(x)$，把两个不等式@eq:cvxf-subgradient相加。对于$g \in \partial \phi(Ax + b)$，$\phi(Ay + b) \ge \phi(Ax + b) + \langle g, A(y - x) \rangle = h(x) + \langle A^{\mathsf T} g, y - x \rangle$。对于最大值$f$，若$g_i \in \partial f_i(x)$，则$f(y) \ge f_i(y) \ge f(x) + \langle g_i, y - x \rangle$，因为$f_i(x) = f(x)$。用权重$1 - t$和$t$把这两个不等式组合起来。两个次微分都是凸集，所以这些组合恰好构成整个凸包。
:::

::: solution exr:cvxf-linear-fractional
对于$x \in P$，取$s = 1/(c^{\mathsf T} x + d) > 0$和$z = sx$时满足$Gz = s Gx \le hs$和$c^{\mathsf T} z + ds = 1$，且$a^{\mathsf T} z + bs$等于这个比在$x$处的值。反之，设$(z, s)$可行。若$s > 0$，则$x = z / s$属于$P$，并给出同样的值。若$s = 0$，则$Gz \le 0$且$c^{\mathsf T} z = 1$，所以对一切$x \in P$和$t \ge 0$都有$z \ne 0$和$x + tz \in P$；而这对有界的$P$是不可能的。所以两个问题有相同的值。
:::

::: solution exr:cvxf-legendre-compute
1. 最大误差约为$5 \cdot 10^{-5}$，出现在$y = \pm 4$附近。函数$yx - f(x)$的最大值点$x^* = \operatorname{sign}(y) \sqrt{\lvert y \rvert}$与网格点的距离不超过$h/2$，其中$h = 0.01$，所以误差不超过$\frac12 f''(x^*) (h/2)^2 = \lvert x^* \rvert h^2 / 4$，且在$\lvert x^* \rvert = 2$处最大。
2. 二共轭是 $\cos$ 在 $[0, 4\pi]$ 上的凸包。它等于 $-1$ 在 $[\pi, 3\pi]$ 上的值，在 $[0, \pi]$ 上，它是从 $(0, 1)$ 出发、与 $1 - \cos x = x \sin x$ 图像在根 $x_0 \approx 2.331$ 处相切的直线，之后是 $\cos$ 本身。两者在 $[x_0, \pi]$ 处一致，在 $[3\pi, 4\pi - x_0]$ 与 $4\pi - x_0 \approx 10.235$ 上一致，并且在两端 $0$ 和 $4\pi$ 处一致。
:::

::: solution exr:cvxf-lean-convex
```lean
import Mathlib

theorem convexOn_sq_add_norm :
    ConvexOn ℝ Set.univ (fun x : ℝ => x ^ 2 + ‖x‖) :=
  (Even.convexOn_pow even_two).add convexOn_univ_norm
```

`Even.convexOn_pow`说明，对偶数$n$，$x^n$在$\mathbb{R}$上为凸函数；`convexOn_univ_norm`说明范数是凸函数；`ConvexOn.add`说明两个凸函数之和是凸函数。
:::

::: solution exr:cvxf-first-order-proof
1. 严格不等式给出$f(x) > f(z) + \langle \nabla f(z), x - z \rangle$和$f(y) > f(z) + \langle \nabla f(z), y - z \rangle$。加权求和得到$(1 - t) f(x) + t f(y) > f(z) + \langle \nabla f(z), (1 - t) x + t y - z \rangle = f(z)$。
2. 定理的第1部分给出$f(m) \ge f(x) + \frac12 \langle \nabla f(x), y - x \rangle$。结合$f(m) < \frac12 f(x) + \frac12 f(y)$，可得$f(y) > f(x) + \langle \nabla f(x), y - x \rangle$。
3. 对于$x \ne y$、$y^4 - x^4 - 4x^3 (y - x) = (y - x)^2 (y^2 + 2xy + 3x^2)$和$y^2 + 2xy + 3x^2 = (y + x)^2 + 2x^2 > 0$，除非$x = y = 0$。因此，第2部分的严格不等式成立，且$x^4$是严格凸的，尽管$f''(0) = 0$。正定的海森矩阵足以保证严格凸性，但并非必要条件。
:::

::: solution exr:cvxf-continuity-proof
第1步。交叉多面体$S$的每个顶点$x \pm \delta e_i$都是顶点的凸组合，所以由$S$上的詹森不等式得$f \le M$，其中$M$是顶点处的最大值。它包含球$B(x, \delta / \sqrt{n})$；取$2r = \delta / \sqrt{n}$。第2步。对于$\lVert h \rVert < 2r$，$f(x) \le \frac12 f(x + h) + \frac12 f(x - h)$，所以$f(x + h) \ge 2 f(x) - M$。所以$\lvert f \rvert$在$B(x, 2r)$上有界，且$f$在此处的变化至多为$2(M - f(x))$。第3步。点$w$位于$B(x, 2r)$中，且$z = (1 - \theta) y + \theta w$，其中$\theta = \lVert z - y \rVert / (\lVert z - y \rVert + r)$。由凸性得$f(z) - f(y) \le \theta (f(w) - f(y)) \le \frac{\lVert z - y \rVert}{r} \cdot 2 (M - f(x))$。交换$y$和$z$即得利普希茨界。
:::

::: solution exr:cvxf-cocoercive-proof
1. $g$与$f$相差一个线性函数，因此是凸函数且L-光滑，其光滑性由$\nabla g(z) = \nabla f(z) - \nabla f(x)$给出，且在$z = x$处为零。由@thm:cvxf-first-order可知，$x$最小化了$g$。
2. 由@eq:cvxf-sufficient-decrease对$g$在$y$处适用，得$g(x) \le g\big(y - \frac1L \nabla g(y)\big) \le g(y) - \frac{1}{2L} \lVert \nabla f(y) - \nabla f(x) \rVert^2$。写出$g(x)$和$g(y)$。
3. 交换$x$和$y$同样可得$f(y) \le f(x) - \langle \nabla f(y), x - y \rangle - \frac{1}{2L} \lVert \nabla f(x) - \nabla f(y) \rVert^2$。两者相加是@eq:cvxf-cocoercive。
:::

::: solution exr:cvxf-fenchel-history
1. 对于固定的$y$，函数$xy - f(x)$是严格凹的，其导数为$y - f'(x)$，在$x = (f')^{-1}(y)$处为零。因此$g(y) = f^*(y)$。由于$f'' > 0$，反函数$x(y)$可微。对$g(y) = x(y) y - f(x(y))$求导得$g'(y) = x(y) + (y - f'(x(y))) x'(y) = x(y)$。所以$g' = (f')^{-1}$，且$g$的变换为$f$，这可由同样的计算或由@thm:cvxf-biconjugate得到。
2. $L'(v) = mv = p$，所以$v = p/m$和$H(p) = pv - \frac12 m v^2 = \frac{p^2}{2m}$，这就是动能。
:::
