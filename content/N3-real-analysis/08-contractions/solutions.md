---
title: 答案与解法
---

## 自我检测

::: answer chk:cmap-banach
1. 是的，根据$L = \tfrac12$，因为$|f(x) - f(y)| = \tfrac12 |x - y|$。不动点是$2$，且$f^n(0) = 2 - 2^{1-n}$。
2. 在$[0, \tfrac13]$上，映射的值在$[0, \tfrac19]$中，且$|x^2 - y^2| = (x + y) |x - y| \le \tfrac23 |x - y|$。所以它是压缩比为$L = \tfrac23$的压缩映射。在$[0, 1]$上则不是，因为它有两个不动点$0$和$1$。
3. 由@eq:cmap-distance-bound可知，距离最多为$10^{-3}/(1 - \tfrac12) = 2 \cdot 10^{-3}$。
:::

::: answer chk:cmap-linear
1. 这里 $T^2 = 0$，因此该级数是 $I + T$，其行分别为 $(1, a)$ 和 $(0, 1)$。它对每个 $a$ 都收敛，且 $(I - T)(I + T) = I - T^2 = I$。
2. 是的：每行中对角线上的元素$3$大于其他元素的和$2$。这个常数是$L = \tfrac23$。
3. 差值为$\sum_{k \ge 2} T^k$，范数至多为$\sum_{k \ge 2} 2^{-k} = \tfrac12$。
:::

::: answer chk:cmap-integral-equations
1. 这里$\lambda = \tfrac12$，且在$[0, 1]^2$上$|k| \le 1$。所以$\lVert \lambda K \rVert \le \tfrac12$，映射$f \mapsto x + \lambda K f$是 Banach 空间$C[0, 1]$中的压缩映射，压缩常数为$\tfrac12$。
2. 迭代值为 $f_1 = 1 + t$ 和 $f_2 = 1 + t + t^2/2$。它们是指数级数的部分和，解为 $e^t$。
3. 由归纳法得$V^n 1 = t^n/n!$，所以$\lVert V^n \rVert \ge 1/n!$。把$M = 1$代入界@eq:cmap-volterra-bound，得$\lVert V^n \rVert \le 1/n!$，所以$\lVert V^n \rVert = 1/n!$。
:::

::: answer chk:cmap-picard
1. 由于$|\partial f/\partial y| = |t \cos y| \le 2$，中值定理给出$L = 2$。函数$f$连续，所以由@thm:cmap-picard-lindelof可知，在$[0, 2]$上恰有一个解。
2. 对最大范数来说，它不是压缩映射：取$y = 1$和$z = 0$，则$\Phi y - \Phi z = t$，其范数为$3$。对$\lVert \cdot \rVert_2$来说它是压缩映射，常数为$\tfrac12$，因为$K = 2 = 2L$。
3. 对$y = e^t$在$[0, 1]$上，$e^{-t} y(t) = 1$，所以$\lVert y \rVert_1 = 1$。对$y = t$在$[0, 2]$上，$t e^{-t}$的最大值在$t = 1$处取得，所以$\lVert y \rVert_1 = 1/e$。
:::

::: answer chk:cmap-parameters
1. 映射$f(x, \mu) = \tfrac12 \cos x + \mu$关于$x$是压缩映射，满足$L = \tfrac12$，且$|f(x, \mu) - f(x, \nu)| = |\mu - \nu|$。由@prop:cmap-parameter和$M = 1$可知，$p$是 Lipschitz 的，Lipschitz 常数为$1/(1 - \tfrac12) = 2$。
2. 这里$f = g$，所以$\varepsilon = 0$，且由$|\cos| \le 1$得$L = 1$。由@thm:cmap-dependence得$|y(t) - z(t)| \le 10^{-3} e^5 \approx 0.148$。
3. 条件1不成立，因为没有$L < 1$对所有$\mu$都成立：当$\mu = 1$时，映射是恒等映射。当$\mu < 1$时，不动点是$0$；当$\mu = 1$时，每个点都是不动点。
:::

::: answer chk:cmap-fractals
1. 点$1$到$\{ 0 \}$的距离是$1$，所以$d_H(\{ 0 \}, [0, 1]) = 1$。同样，点$2$给出$d_H([0, 1], [0, 2]) = 1$。
2. 吸引子是区间$[0, 1]$，因为$[0, \tfrac12] \cup [\tfrac12, 1] = [0, 1]$，且吸引子唯一。
3. 映射$\tfrac12 (x + v_i)$固定顶点$v_i$。设$x \in F$。则对每个$n$，有$f_i^n(x) \in F$，且由@thm:cmap-banach得$f_i^n(x) \to v_i$。由于$F$是闭集，所以$v_i \in F$。
:::

::: answer chk:cmap-beyond
1. 该条件成立，因为$|f'(x)| = x/\sqrt{x^2 + 1} < 1$。但$f(10) = \sqrt{101} > 10$，所以$f$不把$[0, 10]$映入自身。
2. 设$f(x) = 4x^3 - 6x^2 + 3x$。则$f'(x) = 3(2x - 1)^2 \ge 0$，$f(0) = 0$，$f(1) = 1$，所以$f$把$[0, 1]$映入自身。它的不动点是$2x(2x - 1)(x - 1)$的根，即$0$、$\tfrac12$和$1$。
3. 不能。如果旋转角不是$2\pi$的整数倍，圆周上就没有不动点。
:::

## 练习题

::: solution exr:cmap-constants
1. 它是以$L = \tfrac12$为压缩比的压缩映射，因为$|\sin x - \sin y| \le |x - y|$。不动点是$p \approx 1.4987$。
2. 在$[0, \infty)$上，$|f(x) - f(y)| = |x - y|/((1 + x)(1 + y))$，且当$x, y \to 0$时比值趋于$1$，所以没有$L < 1$成立。该映射把$[\tfrac12, 1]$映入$[\tfrac12, \tfrac23]$，在那里比值至多为$\tfrac49$。不动点是$(\sqrt5 - 1)/2 \approx 0.618$。
3. 它是以$L = \tfrac12$为压缩比的压缩映射，因为$|f(x, y) - f(x', y')| = \max(|y - y'|/2, \, |x - x'|/3)$。不动点满足$x = y/2$和$y = x/3 + 1$，所以是$(\tfrac35, \tfrac65)$。
4. 在$[1, \infty)$、$|\sqrt x - \sqrt y| = |x - y|/(\sqrt x + \sqrt y) \le \tfrac12 |x - y|$上，固定点是$1$。在$[0, 1]$上，该映射有两个固定点$0$和$1$，因此它不是压缩映射。
:::

::: solution exr:cmap-cosine
1. 数值为$x_1 = 1$、$x_2 = 0.5403$、$x_3 = 0.8576$、$x_4 = 0.6543$和$x_5 = 0.7935$。
2. 这里$d(x_0, x_1) = 1$和$L = \sin 1 \approx 0.8415$。界$L^n/(1 - L) \le 10^{-6}$需要$n \ge 90.7$，所以$n = 91$。
3. $L \, |x_{n-1} - x_n|/(1 - L) \le 10^{-6}$这个界第一次在$n = 40$时成立，此时$x_{40} = 0.7390851$。后验界所需的步数不到一半。
:::

::: solution exr:cmap-neumann-matrix
1. 对于$k = 1$这是$T$。如果它对$k$成立，那么$T^{k+1} = T^k T$的右上角元素是$a^k b + k a^{k-1} b \, a = (k + 1) a^k b$。
2. 这两个和分别为$\sum a^k = 1/(1 - a)$和$\sum k a^{k-1} b = b/(1 - a)^2$。因此，该和矩阵的两行是$(1/(1 - a), \, b/(1 - a)^2)$和$(0, 1/(1 - a))$。再乘以行分别为$(1 - a, -b)$和$(0, 1 - a)$的$I - T$，乘积为$I$。
3. 最大范数下，范数是最大的行和，为$\tfrac12 + 4 > 1$。但$\lVert T^k \rVert = 2^{-k} + 8k \, 2^{-k}$，这个级数收敛。所以第一个假设$\sum \lVert T^k \rVert < \infty$成立，且$(I - T)^{-1}$的两行是$(2, 16)$和$(0, 2)$。
:::

::: solution exr:cmap-jacobi-practice
1. 把其他项的行和除以对角线项，得$\tfrac24$、$\tfrac35$和$\tfrac36$，所以$L = \tfrac35$。
2. 步骤得出$x_1 = (1.5, 1.6, 1.5)$、$x_2 = (0.725, 0.7, 0.7167)$和$x_3 = (1.1458, 1.1683, 1.1458)$。先验界是$L^3 \cdot 1.6/(1 - L) = 0.864$，后验界是$1.5 \cdot 0.4683 = 0.702$，真实误差是$0.168$。
3. 步骤得出$(1.5, 1.3, 0.8167)$、$(0.9708, 1.0792, 0.9785)$和$(0.9856, 1.0115, 0.9986)$，误差为$0.0144$。
4. 设这个步长把$x$变成$u$，把$x'$变成$u'$，并令$e = x - x'$、$e' = u - u'$。则$a_{ii} e'_i = -\sum_{j < i} a_{ij} e'_j - \sum_{j > i} a_{ij} e_j$。假设$|e'_j| \le L \lVert e \rVert$对$j < i$成立。因为$L < 1$，每一项都不超过$|a_{ij}| \, \lVert e \rVert$，所以$|e'_i| \le \lVert e \rVert \sum_{j \ne i} |a_{ij}|/|a_{ii}| \le L \lVert e \rVert$。对$i$归纳可得$\lVert e' \rVert \le L \lVert e \rVert$。
:::

::: solution exr:cmap-a-posteriori
1. 由三角不等式，$d(x_n, x_{n+1}) \le d(x_n, p) + d(p, f(x_n)) \le (1 + L) \, d(x_n, p)$。
2. 由归纳法得 $d(x_{n-1}, x_n) \le L^{n-1} d(x_0, x_1)$。乘以 $L/(1 - L)$。
3. 这里$p = 0$和$d(x_n, p) = L^n$。先验界是$L^n (1 - L)/(1 - L) = L^n$，后验界是$L (L^{n-1} - L^n)/(1 - L) = L^n$。两者都是精确的。第一部分的下界是$L^n (1 - L)/(1 + L)$，它更小。
:::

::: solution exr:cmap-volterra-sine
1. 设 $V f(t) = \int_0^t (t - s) f(s) \, ds$。对于 $f(s) = s^k$，$V f(t) = t^{k+2}/((k + 1)(k + 2))$。所以 $f_1 = t$，$f_2 = t - t^3/6$和$f_3 = t - t^3/6 + t^5/120$。
2. 这些迭代项是$\sin t$的级数的部分和。分部积分得$\int_0^t (t - s) \sin s \, ds = t - \sin t$，所以$f = \sin$是这个方程的解。由@thm:cmap-volterra可知，它是唯一的解。
3. 由@thm:ftc-first可知，$\int_0^t (t - s) f(s) \, ds$的导数是$\int_0^t f(s) \, ds$。所以一个解满足$f(0) = 0$、$f'(t) = 1 - \int_0^t f$和$f'' = -f$。反过来，若$f'' = -f$满足这些初值，则$f' = 1 - \int_0^t f$；再利用上面的分部积分再积分一次，就得到该方程。
:::

::: solution exr:cmap-segment-square
1. $S$的每个点都在$Q$中，而点$(x, 1)$到$S$的距离为$1$，所以$d_H(S, Q) = 1$。角点$(0, 1)$和$(1, 1)$到$S$的距离都为$1$，且$S$的每个点到某个角点的距离都不超过$\tfrac12$，所以$d_H(S, V) = 1$。$Q$的中心到$V$的距离为$\sqrt2/2$，且$Q$中没有点比它更远，所以$d_H(V, Q) = \sqrt2/2$。
2. 中心到边界的距离是$\tfrac12$，且没有点更远。所以该距离是$\tfrac12$。
3. 设 $\delta = d_H(A, B)$。则对每个 $a \in A$，有 $d(a, B) \le \delta$，所以 $A \subseteq B_\delta$，同样地，有 $B \subseteq A_\delta$。若 $A \subseteq B_\varepsilon$ 且 $B \subseteq A_\varepsilon$，则每个 $d(a, B)$ 和每个 $d(b, A)$ 至多为 $\varepsilon$，因此 $\delta \le \varepsilon$。
:::

::: solution exr:cmap-no-fixed-point
1. 对于$x \ge 1$，$f(x) > x \ge 1$。并且$f(x) - f(y) = (x - y)(1 - 1/(xy))$。对于$X$中$x \ne y$的两点，$xy > 1$，所以这个因子在$(0, 1)$中。
2. 不动点应满足$1/x = 0$。当$x, y \to \infty$时，比值$1 - 1/(xy)$趋于$1$，所以$f$没有收缩常数$L < 1$，而@thm:cmap-banach要求这样的常数。空间$X$是完备的但不紧致，所以@prop:cmap-edelstein也不适用。
3. 这里 $x_{n+1}^2 = x_n^2 + 2 + 1/x_n^2 \ge x_n^2 + 2$，以及 $x_0^2 = 1$。由归纳法得 $x_n^2 \ge 2n + 1$。
:::

::: solution exr:cmap-grid-constant
1. 设 $c = e^{K t_{j-1}}$ 和 $u = Kh$。梯形法则给出 $\tfrac{h}{2} c (1 + e^u)$，积分值为 $c (e^u - 1)/K$。比值为 $\tfrac{u}{2} (e^u + 1)/(e^u - 1) = \tfrac{u}{2} \coth(\tfrac{u}{2})$，且 $u/2 = Lh$。
2. 设 $\delta = \lVert y - y' \rVert_K$，则 $|y_j - y'_j| \le \delta e^{K(t_j - a)}$。由 @eq:cmap-lipschitz，
$$ |z_i - z'_i| \le L \delta \sum_{j=1}^{i} \tfrac{h}{2} \big( e^{K(t_{j-1} - a)} + e^{K(t_j - a)} \big) = L \delta \, Lh \coth(Lh) \, \frac{e^{K(t_i - a)} - 1}{K} , $$
对每个网格格，由第1部分可知。乘以$e^{-K(t_i - a)}$，并利用$L/K = \tfrac12$。
3. 当$x \to 0$时，$x \coth x = x \cosh x/\sinh x \to 1$，所以$q \to \tfrac12$。函数$x \coth x$在$(0, \infty)$上递增，且$\tfrac12 \coth \tfrac12 \approx 1.082$。因此，对$Lh \le \tfrac12$，有$q \le 0.541$。
:::

::: solution exr:cmap-ode-dependence
1. 集合$[a, b] \times P$是紧的，映射$(t, \mu) \mapsto f(t, y(t), \mu)$在它上面连续，所以一致连续。因此，对$\varepsilon > 0$，存在$\delta > 0$，使得当$d(\mu, \nu) < \delta$时，对所有$t$，都有$|f(t, y(t), \mu) - f(t, y(t), \nu)| \le \varepsilon$。于是$\lVert \Phi_\mu y - \Phi_\nu y \rVert_\infty \le (b - a) \varepsilon$。
2. 设$X = C([a, b], \mathbb{R}^n)$，对$K = 2L$取范数$\lVert \cdot \rVert_K$。由@thm:cmap-picard-lindelof的证明可知，每个$\Phi_\mu$都是压缩映射，常数为$\tfrac12$。因为$\lVert \cdot \rVert_K \le \lVert \cdot \rVert_\infty$，第1部分给出@prop:cmap-parameter的条件2。所以$\mu \mapsto y_\mu$在范数$\lVert \cdot \rVert_K$下连续，由@eq:cmap-weighted-equivalent可知，在最大范数下也连续。
3. 差$f(t, x, \mu) - f(t, x, \nu) = (\mu - \nu) x$在$x$中无界，所以不存在这样的$\varepsilon$。解是$e^{\mu t}$，并且由关于参数的$\mu$上的中值定理，$|e^{\mu t} - e^{\nu t}| \le |\mu - \nu| \, t e^t$。
:::

::: solution exr:cmap-ifs-compute
1. 包`examples/N3/ifs`含两种算法，分别画谢尔宾斯基三角形和巴恩斯利蕨。
2. 从$2^k \times 2^k$像素的完整网格出发，迭代在$3^k$个像素处停止：当$k = 3$时经过$4$步得到$27$；当$k = 6$时经过$7$步得到$729$；当$k = 8$时经过$9$步得到$6561$。若从角落的一个像素出发，在$k = 6$的网格上，最终也停在同样的$729$个像素上。
3. 在混沌游戏的$100000$个点中，去掉前$20$个，其余点标出$8521$个像素。从这些像素开始做集合迭代，$17$步后停止在$8980$个像素上。混沌游戏很少访问蕨的细小部分，而集合迭代会把这些部分填满。
:::

::: solution exr:cmap-lean
变量声明了一个非空的完备度量空间 $X$。

```lean
open Function

variable {X : Type*} [MetricSpace X] [CompleteSpace X] [Nonempty X]
  {K : NNReal} {f : X → X}

example (hf : ContractingWith K f) : IsFixedPt f (ContractingWith.fixedPoint f hf) :=
  hf.fixedPoint_isFixedPt

example (hf : ContractingWith K f) {x : X} (hx : IsFixedPt f x) :
    x = ContractingWith.fixedPoint f hf :=
  hf.fixedPoint_unique hx

example (hf : ContractingWith K f) (x : X) (n : ℕ) :
    dist (f^[n] x) (ContractingWith.fixedPoint f hf) ≤ dist x (f x) * (K : ℝ) ^ n / (1 - K) :=
  hf.apriori_dist_iterate_fixedPoint_le x n

example [CompleteSpace (Set.Icc (0 : ℝ) 1)] [Nonempty (Set.Icc (0 : ℝ) 1)]
    (g : Set.Icc (0 : ℝ) 1 → Set.Icc (0 : ℝ) 1) (hg : ∀ x, (g x : ℝ) = Real.cos x)
    (hc : ContractingWith K g) :
    ∃! p : Set.Icc (0 : ℝ) 1, Real.cos p = p := by
  refine ⟨ContractingWith.fixedPoint g hc, ?_, fun q hq => ?_⟩
  · rw [← hg]
    exact congrArg Subtype.val hc.fixedPoint_isFixedPt
  · exact hc.fixedPoint_unique (Subtype.ext ((hg q).trans hq))

example {R : Type*} [NormedRing R] [CompleteSpace R] (x : R) (h : ‖x‖ < 1) :
    (1 - x) * ∑' k : ℕ, x ^ k = 1 :=
  mul_neg_geom_series x h
```

集合$[0, 1]$在$\mathbb{R}$中是闭的，所以这个子类型是完备的，并且非空。例子把这两个事实作为实例参数，其中`isClosed_Icc.completeSpace_coe`证明了第一个。常数$K = \sin 1$来自中值定理，如@exr:cmap-cosine所示。
:::

::: solution exr:cmap-power-contraction
1. 设$g = f^m$，设$p$为其不动点。则$g(f(p)) = f(g(p)) = f(p)$，所以$f(p)$是$g$的不动点，且$f(p) = p$。$f$的每一个不动点都是$g$的不动点，因此$p$是唯一的。
2. 对于$r = 0, \dots, m - 1$，序列$f^{km + r}(x_0) = g^k(f^r(x_0))$当$k \to \infty$时趋近于$p$。这些$m$序列共同包含所有迭代项，因此$f^n(x_0) \to p$。
3. 对$k$归纳可得$|\Phi^k y(t) - \Phi^k z(t)| \le \dfrac{L^k (t - a)^k}{k!} \lVert y - z \rVert_\infty$。从$k$到$k + 1$这一步，把这个界代入@eq:cmap-picard-difference并积分。因为$c^m/m! \to 0$，映射$\Phi^m$对某个$m$是压缩映射，第1部分和第2部分就给出这个定理。
:::

::: solution exr:cmap-attractor-points
1. $k$个映射的复合，若各自的常数为$L_i \le L$，则复合的常数为$L^k$。映射$f_w$把$F$映入$F$，且$F$是完备的，所以$f_w$在$F$中有不动点。由唯一性，它就是$X$中的不动点$p_w$。
2. 因为$F = H^k(F)$，$F$是长度$k$的词对应的集合$f_w(F)$的并集。每个$f_w$至多把距离乘以$L^k$。
3. 所有$p_w$都在闭集$F$中，所以它们的闭包也在$F$中。设$x \in F$，$k \ge 1$。由第2部分，对长度$k$的词$w$，有$x \in f_w(F)$。又有$p_w = f_w(p_w) \in f_w(F)$，所以$d(x, p_w) \le L^k \operatorname{diam} F$。它趋于$0$。
4. 对由数字$0$和$1$组成的词$d_1 \cdots d_k$，有$f_w(x) = 0.d_1 \cdots d_k + 2^{-k} x$，这是$2$进制的表示。所以$p_w$是二进制数字无限重复$d_1 \cdots d_k$的数。这些数在吸引子$[0, 1]$中稠密。
:::

::: solution exr:cmap-cantor-ifs
1. 映射$f_1$把三进制数字右移一位，并在最前面放$0$；$f_2$则在最前面放$2$。所以$f_1(C) \cup f_2(C)$是所有数字都是$0$或$2$的数的集合，由@prop:cpt-cantor-digits可知它就是$C$。由于吸引子唯一，它就是$C$。
2. 第@eq:cpt-cantor-step步说$C_{n+1} = H(C_n)$，且$C_0 = [0, 1]$。@thm:cmap-hutchinson给出$d_H(C_n, C) \le 3^{-n} d_H([0, 1], C)$，且$d_H([0, 1], C) = \tfrac16$。这得到$\tfrac16 3^{-n}$，优于@ex:cmap-hausdorff-cantor的界$\tfrac12 3^{-n}$。
3. 吸引子是由各项均满足$a_k \in \{ 0, 3 \}$的数$\sum_k a_k 4^{-k}$所组成的集合，如同第 1 部分中的情形。它是@exr:cpt-box-dimension的集合$D$，因为从$D_n$到$D_{n+1}$的这一步正是该系统的算子$H$。
:::

::: solution exr:cmap-edelstein-iterates
1. 若$x_n \ne p$，则$d(x_{n+1}, p) = d(f(x_n), f(p)) < d(x_n, p)$。若$x_n = p$，所有后续项均为$0$。
2. 空间是紧致的，因此存在一个子列$x_{n_k}$收敛到某个$q$。那么$d(q, p) = \lim d(x_{n_k}, p) = r$。映射$f$是连续的，所以$x_{n_k + 1} \to f(q)$，且$d(f(q), p) = \lim d(x_{n_k + 1}, p) = r$。
3. 若$r > 0$，则$q \ne p$，且$d(f(q), p) = d(f(q), f(p)) < d(q, p) = r$。这与第2部分矛盾，所以$r = 0$。
4. 由中值定理，存在$\xi$介于$x$与$y$之间，使得$(\sin x - \sin y)/(x - y) = \cos \xi$。当$x, y \to 0$时，这个比值趋向于$1$。
:::

::: solution exr:cmap-bielecki
1. 设 $|f| \le R$。函数 $k$在紧集 $\Delta \times [-R, R]$上是一致连续的。对于 $t < t'$，
$$ Ff(t') - Ff(t) = g(t') - g(t) + \int_a^t \big( k(t', s, f(s)) - k(t, s, f(s)) \big) ds + \int_t^{t'} k(t', s, f(s)) \, ds , $$
每一项在$t' - t$较小时都较小。
2. 设$\delta = \lVert f - h \rVert_K$。则
$$ |Ff(t) - Fh(t)| \le L \int_a^t |f(s) - h(s)| \, ds \le L \delta \int_a^t e^{K(s - a)} \, ds \le \frac{L}{K} \delta e^{K(t - a)} . $$
所以 $\lVert Ff - Fh \rVert_K \le \tfrac12 \delta$。空间 $C[a, b]$ 加上 $\lVert \cdot \rVert_K$ 是完备的，且 @thm:cmap-banach 恰好给出一个解。
3. 这里$k(t, s, u) = e^{s - t} \arctan u$和$g(t) = t$。由于$|\arctan u - \arctan v| \le |u - v|$和$e^{s - t} \le 1$在$\Delta$上成立，第 2 部分适用，取$L = 1$。
4. 取$g = y_0$和$k(t, s, u) = f(s, u)$，其中不依赖于$t$。则方程为@eq:cmap-ivp-integral。
:::

::: solution exr:cmap-self-similar
1. 函数$\varphi(s) = \sum r_i^s$在$[0, \infty)$上连续且严格递减，满足$\varphi(0) = m \ge 1$和$\varphi(s) \to 0$。因此它恰好在一点处取值$1$。
2. 对于康托尔集，$2 \cdot 3^{-s} = 1$给出$s = \log 2/\log 3 \approx 0.631$。对于谢尔宾斯基三角形，$3 \cdot 2^{-s} = 1$给出$s = \log 3/\log 2 \approx 1.585$。对于科赫曲线，$s = \log 4/\log 3 \approx 1.262$。对于比值$\tfrac12$和$\tfrac14$，令$u = 2^{-s}$。则$u + u^2 = 1$，所以$u = (\sqrt5 - 1)/2$和$s = \log((1 + \sqrt5)/2)/\log 2 \approx 0.694$。
3. $3^k$个三角形$f_w(T)$覆盖了长度为$k$的词，覆盖$F$，其中$T$是三个顶点所构成的三角形。每个三角形都位于边长为$2^{-k}$的正方形内，因此$N(2^{-k}) \le 3^k$。这$3^k$个点$f_w(0)$位于$F$内，是$2^{-k}$的倍数所构成网格中的不同点。边长为$2^{-k}$的正方形中至多包含$4$个这样的网格点，因此$N(2^{-k}) \ge 3^k/4$。于是$\log N(2^{-k})/\log 2^k \to \log 3/\log 2$，并且@exr:cpt-box-dimension的论证可推广到所有$s \to 0$。
4. 这里$3 \cdot 2^{-s} = 1$，所以$s = \log 3/\log 2 > 1$。吸引子是$[0, 1]$，因为$H([0, 1]) = [0, \tfrac12] \cup [\tfrac14, \tfrac34] \cup [\tfrac12, 1] = [0, 1]$，其盒计数维数是$1$。各图像有重叠，所以各副本会把一些点重复计算。Hutchinson 证明了：当一个开集$U$的各像$f_i(U)$互不相交地包含在$U$中时，这两个维数相等 [@hutchinson1981]。
:::
