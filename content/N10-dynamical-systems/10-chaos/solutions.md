---
title: 答案与解法
---

## 自我检测

::: answer chk:chao-definition
1. 不是。它是传递的，因为每条轨道都稠密（@thm:orb-irrational-rotation），但它没有周期点，而且它是等距映射，所以没有敏感依赖性。
2. $T \circ T$有四圈，每圈都以斜率$\pm 4$映射到$[0, 1]$，所以每圈各有一个不动点：$0$、$\frac25$、$\frac23$和$\frac45$。点$\frac25$和$\frac45$构成一个$2$周期轨道。
3. 证明需要：对每个$x$，都存在一个远离$x$的完整周期轨道，因为它要把未知的$m - k$所对应的$p$与$f^{m-k}(q)$作比较。同一轨道上的两个不同点做不到这一点。
:::

::: answer chk:chao-entropy
1. $i < n + 1$的上确界不小于$i < n$的上确界。所以一个$(n, \varepsilon)$-分离集也是$(n + 1, \varepsilon)$-分离集。
2. $h(f) = 0$，因为$d(f(x), f(y)) \le d(x, y)$得出$d_n = d$（@exr:chao-rotation-entropy）。
3. $\log 3$；$\log(1 + \sqrt3) = 1.005$，这是以$(1, 1, 1)$、$(1, 1, 1)$和$(1, 1, 0)$为行的矩阵的佩龙根的对数，该矩阵的特征多项式为$-x (x^2 - 2x - 2)$。
:::

::: answer chk:chao-interval-entropy
1. 两个映射都是单调的，所以各自都有$\ell(f^n) = 1$和$h(f) = 0$。
2. $\ell(f^n) \le 3^n$，所以$h(f) \le \log 3$。
3. $3$-周期吸引几乎所有的轨道，但熵计算的是所有轨道。有一个周期为$3$的点，就必然有各种周期的点（@thm:logi-sharkovskii），而$3$不是$2$的幂。不趋向该周期的轨道构成一个康托尔集，并且它们彼此分离。
:::

::: answer chk:chao-lyapunov
1. $\lambda(p_\mu) = \log |f_\mu'(p_\mu)| = \log |2 - \mu|$，当$\mu = 1$和$\mu = 3$时，它等于$0$。
2. $\log 3$和$-\log 2$，对应的向量是$(1, 0)$和$(0, 1)$。
3. 我们关心的指数属于吸引子。暂态让轨道到达吸引子，并避免初值影响平均值。
:::

::: answer chk:chao-attractors
1. $\bigcap_n [-2^{-n}, 2^{-n}] = \{ 0 \}$。由于$f(x) = 2x/(1 + x^2)$，有$f([-2, 2]) = [-1, 1]$和$f([-1, 1]) = [-1, 1]$，所以吸引集是$[-1, 1]$。它包含排斥不动点$0$和吸引不动点$\pm 1$。
2. 见@exr:chao-henon-basics：逆映射为$(x, y) \mapsto (y/b, \, x - 1 + a y^2/b^2)$，且两个映射均连续。
3. 若$f(K)$在$K$的内部，则$f$把$K$的一个邻域映入$K$，该邻域中的点都趋近于吸引集。对恒等映射有$f(K) = K$，而$K$外的任何点都不趋近于$K$。
:::

::: answer chk:chao-shadowing
1. $\lambda u^u_k - e^u_k = \sum_{j \ge 0} \lambda^{-j} e^u_{k+j} - e^u_k = \sum_{j \ge 0} \lambda^{-(j+1)} e^u_{k+1+j} = u^u_{k+1}$，且$\lambda^{-1} u^s_k - e^s_k = -\sum_{j \ge 0} \lambda^{-j} e^s_{k-j} = u^s_{k+1}$。
2. $u^s_k = 0$且$u^u_k = \delta/(\lambda - 1)$，所以$\tilde x_k = \tilde y_k + \frac{\delta}{\lambda - 1} e_u$且$|u_k| = 0.618\,\delta$。
3. 沿$e_u$，映射按因子$\lambda > 1$放大。从固定的$u^u_0$向前迭代时，误差每一步都乘以$\lambda$而增大。向后迭代时，误差被除以$\lambda$，级数收敛。
:::

::: answer chk:chao-dimension
1. $1$且$2$。点$1, \frac12, \ldots, \frac1k$两两相距至少$\varepsilon$，需要$k$个盒子，而$[0, \frac1k]$还需要大约$k$个盒子。所以$N(\varepsilon) \approx 2k$且$\log N / \log(1/\varepsilon) \to \frac12$。
2. $D_{KY} = 2 + 0.5/2 = 2.25$。对于猫映射有$\lambda_1 + \lambda_2 = 0$，所以$j = 2$且$D_{KY} = 2$。
3. 这些像铺满$[0, 1]$，因此吸引子是$[0, 1]$，维数为$1 = \log 4 / \log 4$。
:::

## 练习题

::: solution exr:chao-tripling-exponent
1. $E'(x) = 3$在每个点成立，因此@eq:chao-mean-log的每一项都是$\log 3$。
2. $E$把小于$\frac16$的距离放大为原来的三倍。$3^n \cdot 2$中的点$j/(2 \cdot 3^n)$是$(n, \frac16)$-分离的，因为至少为$1/(2 \cdot 3^n)$的距离经过至多$n - 1$次三倍放大后会达到$\frac16$。反之，对$\varepsilon \le \frac16$，距离在$\varepsilon 3^{1-n}$以内的点在$n$步内仍保持在$\varepsilon$以内，因此$r(n, \varepsilon) \le 3^{n-1}/\varepsilon + 1$。所以$h(E) = \log 3$。
:::

::: solution exr:chao-rotation-entropy
1. $|f^i(x) - f^i(y)| = 2^{-i} |x - y| \le |x - y|$，所以$d_n = d$；又如同在@prop:chao-rotation中一样，有$s(n, \varepsilon) = s(1, \varepsilon) \le 1/\varepsilon + 1$。
2. 同理：$d(f^i x, f^i y) \le d(x, y)$给出$d_n = d$。
:::

::: solution exr:chao-identity
1. 每个点都是不动点，所以周期点稠密。恒等映射不具有传递性，因为$f^n(U) = U$会遗漏一个与它不相交的$V$，而$d_n = d$排除了敏感依赖性。
2. 每个点的周期都是$3$，所以周期点稠密。一小段弧$U$的像为$U$、$U + \frac13$和$U + \frac23$，它们遗漏了大多数开弧，所以$R_{1/3}$不是传递的。它是等距映射，所以不具有敏感性。
3. 对任意$\delta$，它都具有敏感依赖性，因为$|2^n x - 2^n y| = 2^n |x - y|$。它的唯一周期点是$0$，而轨道一旦离开某个开集就永不返回该开集，所以它不满足其余两个条件中的任何一个。
:::

::: solution exr:chao-exponent-periodic
1. $T$有两个不动点$0$和$\frac23$，它们都满足$|T'| = 2$，指数为$\log 2$。$L$有不动点$0$，满足$L'(0) = 4$，指数为$\log 4$；还有不动点$\frac34$，满足$L'(\frac34) = -2$，指数为$\log 2$。
2. $p_\mu = 0.6875$和$f_\mu'(p_\mu) = 2 - \mu = -1.2$，所以$\lambda = \log 1.2 = 0.182 > 0$，而$p_\mu$具有排斥作用。
3. 每个@eq:chao-mean-log周期中的一个项是$\log |f_\mu'(\frac12)| = \log 0 = -\infty$。
:::

::: solution exr:chao-doubling-devaney
1. $D^n(x) = 2^n x \bmod 1$是弧上的映射$x \mapsto 2^n x - j$，映射到$[0, 1]$。
2. 每一个开集$U$当中，当$n$足够大时都包含这样的弧段，因此$D^n(U)$就是整个圆周，并且与每一个$V$相交。周期点$k/(2^n - 1)$由@prop:orb-doubling-periodic可知是稠密的，而圆周是无限的，因此@thm:chao-banks表明存在敏感依赖。
3. $\delta = \frac14$ works：一个点$y \ne x$在$\varepsilon$内部$d(D^n x, D^n y) = 2^n d(x, y)$只要这个值小于$\frac14$，因此距离会经过$\frac14$于某个$n$。
:::

::: solution exr:chao-tent-laps
1. $T^n$在$2^n$个区间$[j 2^{-n}, (j + 1) 2^{-n}]$上都是线性的，斜率为$\pm 2^n$，且斜率的符号交替变化。
2. $f$将$[0, 1]$映入$[0, f(c)] \subseteq [0, c]$，而$f$在那里增大。所以$f^{n-1}$在$[0, f(c)]$上增大，且$f^n = f^{n-1} \circ f$与$f$有两个相同的分支。于是由@thm:chao-misiurewicz-szlenk得$h(f) = 0$。对于$f_\mu$，$f_\mu(\frac12) = \mu/4 \le \frac12$即$\mu \le 2$。
3. 初始为$[0, 1] \mapsto 1$。由于$\frac12$在内部且$f_4([0, \frac12]) = f_4([\frac12, 1]) = [0, 1]$，第一步得$[0, 1] \mapsto 2$。第二步和第三步得$[0, 1] \mapsto 4$和$[0, 1] \mapsto 8$，所以$\ell_1, \ell_2, \ell_3 = 2, 4, 8$。
:::

::: solution exr:chao-two-cycle-exponent
1. 一个$2$-循环的指数为$\frac12 \log |(f^2)'(q_1)|$，并且$(f^2)'(q_1) = 5 - (\mu - 1)^2 = 4 + 2\mu - \mu^2$。
2. 乘子在$\mu = 3$处为$1$，在$\mu = 1 + \sqrt6$处为$-1$，所以那里指数为$0$。在乘子为$0$的$\mu = 1 + \sqrt5$处，指数为$-\infty$。
3. 在图中，指数从$\mu = 3$处的$0$下降，在$3.236$处出现向下的尖峰，再回升到$3.449$处的$0$。
:::

::: solution exr:chao-middle-half
1. $f_1([0, 1]) \cup f_2([0, 1]) = [0, \frac14] \cup [\frac34, 1]$是第一阶段；把$H$作用于第$k$阶段得到下一阶段。所以$H^k([0, 1])$是第$k$阶段，其极限$C_{1/4}$由@thm:cmap-hutchinson可知是吸引子。
2. 第$k$阶段由$2^k$个区间组成，每个区间长为$4^{-k}$，相邻区间之间的间隙至少长$2 \cdot 4^{-k}$。如同在@prop:chao-box-cantor中一样，有$2^{k-1} \le N(4^{-k}) \le 2^k$和$\log 2^k / \log 4^k = \frac12$。
:::

::: solution exr:chao-kaplan-yorke
1. 猫映射：$2$。赫诺映射：$1 + 0.4195/1.6235 = 1.258$。洛伦兹系统：$2 + 0.908/14.57 = 2.062$。
2. 部分和$S_j = \lambda_1 + \cdots + \lambda_j$至少为$0$，且$S_j + \lambda_{j+1} < 0$，所以$0 \le S_j / |\lambda_{j+1}| < 1$。
3. $j = 1$，且$D_{KY} = 1 + \lambda_1/|\lambda_2|$，其中$0 < \lambda_1 < |\lambda_2|$。面积以速率$\lambda_1 + \lambda_2 < 0$缩小，所以吸引子的面积为$0$。
:::

::: solution exr:chao-henon-basics
1. 由$X = 1 - a x^2 + y$和$Y = b x$得到$x = Y/b$和$y = X - 1 + a Y^2/b^2$，因此逆存在且连续。
2. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$的行列式为$-b$。$R_1, \ldots, R_n$的对角元之积为$|\det DH^n| = |b|^n$，所以@eq:chao-qr中的两个平均值恰好相加为$\log |b|$。
3. $x = 1 - a x^2 + bx$给出$1.4 x^2 + 0.7 x - 1 = 0$，所以$x = 0.6314$或$x = -1.1314$，此时$y = 0.3x$：即点$(0.6314, 0.1894)$和$(-1.1314, -0.3394)$。
:::

::: solution exr:chao-lyapunov-compute
1. 从$(0, 0)$出发，经过$1000$步后，对$n = 10^3, \ldots, 10^6$，第一个指数依次为$0.4083, 0.4267, 0.4180, 0.4195$。它缓慢趋近，速率为$n^{-1/2}$，与随机平均的速率相同。该和与$\log 0.3$只差舍入误差，小于$10^{-13}$，见@exr:chao-henon-basics。
2. 取$h = 0.01$和$T = 1000$时：$0.9053, -0.0008, -14.571$。取$h = 0.005$时：对$T = 1000$有$0.9019, -0.0012, -14.567$，对$T = 4000$有$0.9080, -0.0001, -14.5745$。只有$\lambda_1$的第一位小数和$\lambda_3$的两位小数是稳定的。取$h = 0.005$时，和与$10^{-5}$相差$-\frac{41}{3} = -13.6667$；取$h = 0.01$时相差$2 \cdot 10^{-4}$，好得多，因为和的误差仅来自龙格-库塔法的步长。
3. 赫诺映射的$D_{KY} = 1.258$与洛伦兹系统的$2.062$。盒计数$1.23$低于$1.258$。盒计数趋近极限很慢，而@eq:chao-kaplan-yorke是这一吸引子的一个猜想。
:::

::: solution exr:chao-lean
```lean
import Mathlib.Analysis.Calculus.Deriv.Comp
import Mathlib.Analysis.Calculus.Deriv.Mul

/-- The map `x ↦ 2x` on the real line. -/
def dbl (x : ℝ) : ℝ := 2 * x

theorem dbl_hasDerivAt (x : ℝ) : HasDerivAt dbl 2 x := by
  show HasDerivAt (fun y : ℝ => 2 * y) 2 x
  simpa using (hasDerivAt_id' x).const_mul (2 : ℝ)

/-- At the fixed point `0`, by the chain rule along the orbit. -/
theorem dbl_iterate_hasDerivAt_zero (n : ℕ) : HasDerivAt dbl^[n] (2 ^ n) 0 :=
  HasDerivAt.iterate (hf := dbl_hasDerivAt 0) (hx := by simp [dbl]) (n := n)

theorem dbl_iterate (n : ℕ) : dbl^[n] = fun x => 2 ^ n * x := by
  induction n with
  | zero => funext x; simp
  | succ n ih =>
    funext x
    rw [Function.iterate_succ_apply', ih]
    simp only [dbl]
    ring

/-- At every point. -/
theorem dbl_iterate_hasDerivAt (n : ℕ) (x : ℝ) : HasDerivAt dbl^[n] (2 ^ n) x := by
  rw [dbl_iterate]
  simpa using (hasDerivAt_id' x).const_mul ((2 : ℝ) ^ n)
```

该文件已对照 Mathlib 检查。`HasDerivAt.iterate`需要一个不动点，因为它把同一个导数相乘$n$次；在其他点上，则由迭代的求导公式完成。
:::

::: solution exr:chao-banks-finite
1. 每个点都是周期的，且每个集合$\{ x \}$都是开集。由于$f$只有一个周期，某些$f^n$把$x$映到任意给定的$y$，所以$f$是传递的。当$\varepsilon$小于两点间的最小距离时，距$x$$\varepsilon$以内的$y$只有$x$，因此不存在敏感依赖。该证明在第一步就失败：$X$有限，且只有一个周期轨道。
2. $|2^n x - 2^n y| = 2^n |x - y|$无界增长。映射$\log$把它共轭到$\mathbb{R}$上的$u \mapsto u + \log 2$，后者是等距映射。
3. 设$h \colon X \to Y$是$f$到$g$的共轭，且$\delta$在$f$处可行。映射$h^{-1}$一致连续，所以存在$\delta' > 0$，使得当$d(u, v) < \delta'$时$d(h^{-1} u, h^{-1} v) < \delta$。对$u \in Y$和$\varepsilon > 0$，取$\eta$，使得当$d(x, y) < \eta$时$d(h x, h y) < \varepsilon$。$f$在$x = h^{-1}(u)$处对$\eta$的敏感依赖性给出$y$和$n$，于是$v = h(y)$与$u$的距离小于$\varepsilon$，且$d(g^n u, g^n v) \ge \delta'$。
:::

::: solution exr:chao-entropy-power
1. 固定 $m$，并用 $0 \le r < m$ 写出 $n = qm + r$。然后 $a_n \le q a_m + a_r$（含 $a_0 = 0$），以及 $\limsup a_n/n \le a_m/m$。对 $m$ 取下确界得到 $\limsup a_n / n \le \inf a_m/m \le \liminf a_n/n$。
2. 记$g = f^k$，并记度量$d^g_n$和$d^f_n$。由于$d^g_n \le d^f_{nk}$，对$f$而言，一个$(n, \varepsilon)$-分离的$g$集也是$(nk, \varepsilon)$-分离的，所以$h(g) \le k h(f)$。反之，由一致连续性，存在$\eta$，使得当$d(x, y) < \eta$时，对$i < k$有$d(f^i x, f^i y) < \varepsilon$。于是$g$的一个$(n, \eta)$-覆盖集对$f$是$(nk, \varepsilon)$-覆盖的。取@eq:chao-r-s，有$s_f(nk, 2\varepsilon) \le r_f(nk, \varepsilon) \le r_g(n, \eta) \le s_g(n, \eta)$，所以$k h(f, 2\varepsilon) \le h(g, \eta) \le h(g)$。
3. $h(f_\mu^2) = 2 h(f_\mu)$是第二部分的特例，且$h(L^3) = 3 \log 2$。
:::

::: solution exr:chao-doubling-shadowing
1. 按@thm:chao-shadowing选取提升，并对$k \ge N$令$e_k = 0$。则$2u_k - e_k = \sum_{j \ge 1} 2^{-j} e_{k+j} = u_{k+1}$，所以$\tilde x_k = \tilde y_k + u_k$满足$\tilde x_{k+1} = 2 \tilde x_k$，且$|u_k| \le \delta \sum_{j \ge 0} 2^{-(j+1)} = \delta$。
2. 有限伪轨道的影子满足$|u_k| \le (1 - 2^{k-N}) \delta$，因为对$j \ge N$有$e_j = 0$。与$x_0$的距离在$2^{-N} \delta$以内的一点，经过步长$k \le N$的一步后，最多偏离$y_k$的距离$2^{k-N} \delta$。所以它也以精度$\delta$影子该伪轨道，影子点不唯一。当$k \ge 0$时，两个影子点始终彼此距离不超过$2\delta < \frac14$，而$D$会使这样的距离加倍，所以它们相同。
3. 二进制浮点数加倍并舍去整数部分是精确的。因此，该程序计算的是所存数值（一个二进制有理数）的真实轨道，它经过与二进制位数相等的步数后到达$0$。这条轨道影子自身，且不是典型的。
:::

::: solution exr:chao-entropy-factor
1. 对于$x \le \frac12$，$T(T x) = T(2x) = T(D x)$。对于$x \ge \frac12$，$T(T x) = T(2 - 2x) = T(2x - 1) = T(D x)$，因为$T(1 - y) = T(y)$。映射$T$在圆上是连续的，因为$T(0) = T(1)$，且是满射的。
2. 由@thm:chao-entropy-conjugacy和@ex:chao-doubling-entropy得$h(T) \le h(D) = \log 2$。
3. 由@eq:orb-doubling-binary知$\pi(s) = \sum_i s_i 2^{-i-1}$连续、满射，且$\pi \circ \sigma = D \circ \pi$。它不是共轭，因为$\pi(0111\ldots) = \pi(1000\ldots)$。
:::

::: solution exr:chao-akm
1. 把$X$的覆盖$\mathcal{U}_m$和覆盖$\mathcal{U}_n$分别用$f^m$拉回，它们的交集构成覆盖$\mathcal{U}_{m+n}$，因此$N(\mathcal{U}_{m+n}) \le N(\mathcal{U}_m) N(\mathcal{U}_n)$。@exr:chao-entropy-power的第一部分适用于$\log N(\mathcal{U}_n)$。
2. 设$\mathcal{U}$是由直径小于$\varepsilon$的开集构成的覆盖。$(n, \varepsilon)$-分离集的任意两点不会落在$\mathcal{U}_n$的同一个集合里，所以$s(n, \varepsilon) \le N(\mathcal{U}_n)$。反之，设$\varepsilon$是$\mathcal{U}$的勒贝格数。以$(n, \frac\varepsilon3)$-生成集中任一点为心、半径为$\frac\varepsilon3$的每个$d_n$球都含于$\mathcal{U}_n$的某个集合，所以$N(\mathcal{U}_n) \le r(n, \frac\varepsilon3)$。取极限得$h(f) = h_{AKM}(f)$。
3. 共轭$h$把$X$的有限开覆盖映为$Y$的有限开覆盖，且$h(\mathcal{U}_n) = (h \mathcal{U})_n$。
:::

::: solution exr:chao-lorenz-paper
1. 设$x_0, \ldots, x_{p-1}$为一个周期轨。由链式法则并在拐角处取单侧导数，在每个$x_0$的一侧都有$|(g^p)'| > 1$，所以邻近点会远离，该周期轨是排斥的。洛伦兹映射的每个周期轨都是排斥的，这暗示吸引子上的解不是周期的，正如洛伦兹所论证的。
2. 由$(1, 1, 1)$可知，在快速的第一次摆动中，到$t = 0.23$时欧拉解的坐标$x$与龙格-库塔解已相差超过$1$。海恩法与洛伦兹法同为二阶，直到$t = 10.5$其误差都不超过$1$。每一步都会产生误差，其增长如同起点的扰动，速率为$\lambda_1$。
3. 计算出的解是时间$0.01$映射的伪轨道，误差很小。如果影子定理成立，它就将接近真实解，吸引子的形状也会正确。洛伦兹吸引子包含原点处的平衡点，不是双曲集，因此@thm:chao-shadowing和鲍恩引理不能直接适用。
:::
