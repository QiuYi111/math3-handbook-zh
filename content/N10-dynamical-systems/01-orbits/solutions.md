---
title: 答案与解法
---

## 自测

::: answer chk:orb-systems
1. $D(\frac15) = \frac25$、$D^2(\frac15) = \frac45$和$D^3(\frac15) = \frac35$。对帐篷映射，$T(\frac15) = \frac25$、$T^2(\frac15) = \frac45$和$T^3(\frac15) = 2 - \frac85 = \frac25$。
2. $0$ 和 $1 - 1/3.9 = \frac{29}{39} = 0.7436$。
3. 映射$\varphi_t(x) = \operatorname{sign}(x) |x|^{3^t}$满足$\varphi_0 = \mathrm{id}$和$\varphi_{t+s} = \varphi_t \circ \varphi_s$，因为$(|x|^{3^s})^{3^t} = |x|^{3^{t+s}}$以及$\varphi_1(x) = x^3$。在$t = 0$处求导得到场$f(x) = (\ln 3) \, x \ln |x|$，其中$f(0) = 0$。
:::

::: answer chk:orb-orbits
1. 在$D$下，轨道是$\frac15, \frac25, \frac45, \frac35, \frac15, \ldots$，预周期为$0$，周期为$4$。在$T$下，轨道是$\frac15, \frac25, \frac45, \frac25, \ldots$，预周期为$1$，周期为$2$。
2. 对于$x \mapsto x/2$，对于每一个$x$都有$\omega(x) = \{ 0 \}$。对于$x \mapsto -x$而言，轨道是$x, -x, x, \ldots$，所以$\omega(x) = \{ x, -x \}$。
3. 否：$T([0, \frac12]) = [0, 1]$。是：两点都是不动点。
:::

::: answer chk:orb-periodic
1. 这些点是在$k = 1, \ldots, 6$下取的$\frac{k}{7}$。这些循环是$\{ \frac17, \frac27, \frac47 \}$和$\{ \frac37, \frac67, \frac57 \}$。
2. 因为$7$是质数，$P_7 = 2^7 - 2 = 126$，所以共有$126 / 7 = 18$个循环。
3. $T(\frac25) = \frac45$和$T(\frac45) = 2 - \frac85 = \frac25$，且这两个点都不固定。
:::

::: answer chk:orb-cobweb
1. 当$\mu = 0.5$时，$[0, 1]$中唯一的不动点是$0$，且$f'(0) = 0.5$，因此是吸引的。当$\mu = 2$时，$f'(0) = 2$和$0$是排斥的，而$p = \frac12$满足$f'(p) = 0$，因此是吸引的。当$\mu = 3.5$时，$0$是排斥的，$p = \frac57$满足$f'(p) = -1.5$，因此它也是排斥的。
2. 不动点是$0$和$1$。导数$2 - 2x$在$0$处为$2$，该点排斥；在$1$处为$0$，该点吸引。
3. 当$f'(x) = 2x$时，倍增因子为$f'(0) f'(-1) = 0$，因此周期是超吸引的。
:::

::: answer chk:orb-conjugacy
1. $h(0) = 0$和$h(\frac23) = \sin^2(\pi/3) = \frac34$是$L$的不动点，是$4x(1 - x) = x$的解。
2. 不对。不动点$0$在$x \mapsto 2x$时排斥，在$x \mapsto x/2$时吸引，而共轭把它映成同类型的不动点，依据是@thm:orb-conjugacy-keeps。
3. 不对。@ex:orb-tent-factor的半共轭$k$从$D$出发，它有一个不动点$0$在圆上，到达$T$，它有两个不动点$0$和$\frac23$。半共轭把不动点映成不动点，但不一定覆盖全部不动点。
:::

::: answer chk:orb-circle
1. $F(x) = 3x$是提升，所以度数是$3$。不动点满足$3x - x \in \mathbb{Z}$，所以它们是$0$和$\frac12$。
2. 每一点的素周期都是$8$，因为$\frac38$已化为最简分数。
3. $n = 5$: $5\sqrt2 = 7.0711$, 所以 $d(R_\alpha^5(0), 0) = 0.0711$。
:::

::: answer chk:orb-flows-maps
1. 循环$r = 1$的周期是$\pi$，因为$\theta$经过时间$\pi$增加了$2\pi$。每一点经过时间$\pi$都会回到这条半直线上。
2. $P(0.5, 0.5) = (0.680, 0.267)$.
3. 单点恒等映射的悬系是一个圆，绕行时间为$1$。对$x \mapsto -x$，两段$\{ -1 \} \times [0, 1]$和$\{ 1 \} \times [0, 1]$首尾相接拼成一个圆，它就是一条周期为$2$的周期轨道。
:::

## 练习题

::: solution exr:orb-squaring-orbits
我们有 $f^n(x) = x^{2^n}$。点 $0$ 和 $1$ 是固定的，而 $-1$ 最终也会被固定，因为 $f(-1) = 1$。对于 $0 < |x| < 1$，轨道从第一步开始便递减至 $0$，却永远达不到它，因此 $x$ 不是最终周期的，且 $\omega(x) = \{ 0 \}$。对于 $|x| > 1$，轨道递增至 $\infty$，且 $\omega(x)$ 为空集。负数没有原像，$0$ 只有一个原像 $0$，而每一个 $y > 0$ 都有两个原像 $\pm \sqrt y$。
:::

::: solution exr:orb-quadratic-minus-one
1. $x^2 - 1 = x$给出$x = (1 \pm \sqrt5)/2$，即$1.618$和$-0.618$。由于$f'(x) = 2x$，导数为$3.236$和$-1.236$，且两个不动点均被排斥。
2. $f(0) = -1$和$f(-1) = 0$。乘数是$f'(0) f'(-1) = 0 \cdot (-2) = 0$。
3. $f^2(x) - x = (x^2 - 1)^2 - 1 - x = x^4 - 2x^2 - x = x (x + 1)(x^2 - x - 1)$。方程的根是$0$、$-1$以及两个不动点，所以$\{ 0, -1 \}$是唯一的$2$-周期。
:::

::: solution exr:orb-classify
1. 函数$\cos x - x$的导数为$-\sin x - 1 \le 0$，具有孤立零点，因此严格递减且有一个零点$p = 0.739085$。然后$\cos'(p) = -0.6736$，且$p$吸引；李雅普诺夫图呈螺旋收敛。
2. $x^3 = x$给出$-1$、$0$和$1$。导数$3x^2$在$\pm 1$处为$3$，具有排斥作用，而在$0$处为$0$，具有吸引作用。
3. $\frac12 x + \frac1x = x$给出$x = \sqrt2$。导数$\frac12 - 1/x^2$在该处的值为$0$，所以$\sqrt2$具有吸引性。这是$x^2 - 2$的牛顿映射。
:::

::: solution exr:orb-doubling-prime
1. 由$|\operatorname{Per}_n(D)| = 2^n - 1$得$P_1 = 1$、$P_2 = 2$、$P_3 = 6$、$P_4 = 12$、$P_5 = 30$、$P_6 = 54$、$P_7 = 126$和$P_8 = 255 - 1 - 2 - 12 = 240$。
2. $p$的约数是$1$和$p$，所以$P_p = (2^p - 1) - P_1 = 2^p - 2$。由@lem:orb-prime-period可知，每个素周期为$p$的循环恰好有$p$个点，且不同的循环互不相交。
3. 周期的数量$P_p / p$是整数，因此$p$整除$2^p - 2$。
:::

::: solution exr:orb-floyd
1. $\frac1{10}$的轨道是$\frac1{10}, \frac15, \frac25, \frac45, \frac35, \frac15, \ldots$。在第3步，配对$(s, r)$分别是$(\frac15, \frac25)$、$(\frac25, \frac35)$、$(\frac45, \frac25)$和$(\frac35, \frac35)$，因此循环以$k = 4$结束。第4步将$s$从$\frac1{10}$移动到$\frac15$，并将$r$从$\frac35$移动到$\frac15$，所以$\mu = 1$。第5步统计$\lambda = 4$。
2. 若$e \ge 1$，则$p$为奇数，且$2p/q = p / (2^{e-1} q')$已化为最简形式；减去一个整数不会改变分母。若$q$为奇数，$2p \bmod q$与$q$互素，因此分母保持为$q$。所以$D^j(x)$在$j \le e$和$q'$之后的分母均为$2^{e - j} q'$。由@prop:orb-doubling-periodic可知，周期点是分母为奇数的分数，因此预周期为$e$。
3. 设$y = D^e(x) = r/q'$，其中$r$与$q'$互素。则$D^\lambda(y) = y$表示$2^\lambda r \equiv r \pmod{q'}$，当且仅当$2^\lambda \equiv 1 \pmod{q'}$成立，因为$r$在模$q'$下可逆。
:::

::: solution exr:orb-power-conjugacy
1. $h(2x) = 2^\gamma x^\gamma$等于$3 h(x)$当$2^\gamma = 3$成立，因此$\gamma = \log 3 / \log 2 = 1.585$。
2. 在$(0, \infty)$上，$h$和$h^{-1}(y) = y^{1/\gamma}$均光滑且导数为正。由于$1/\gamma < 1$，函数$h^{-1}$在$0$处的差商$y^{1/\gamma}/y$趋近于$\infty$。
3. 共轭映射把$f$唯一的固定点$0$映到$g$唯一的固定点$0$。如果它在$0$处可微，那么对$h(2x) = 3h(x)$在该点求导，就会得到$2h'(0) = 3h'(0)$，从而$h'(0) = 0$。于是由对$h^{-1} \circ h = \mathrm{id}$应用链式法则可知，$h^{-1}$在$0$处不可微。
:::

::: solution exr:orb-two-cycle-born
1. 当平方根$\mu \to 3$趋近于$\sqrt{(\mu + 1)(\mu - 3)}$时，且$0$，$q_{1,2} \to 4/6 = \frac23$。
2. 当$\mu > 1$时，乘数$m(\mu) = 4 + 2\mu - \mu^2$递减，其中$m(3) = 1$，且$m(1 + \sqrt6) = 4 + 2 + 2\sqrt6 - (7 + 2\sqrt6) = -1$。所以当$\mu > 1 + \sqrt6$时，$m(\mu) < -1$，且由@prop:orb-repelling应用于$f^2$可知，该周期是排斥的。
3. 在$\mu = 4$处，循环是$(5 \mp \sqrt5)/8$，即$0.3455$和$0.9045$，乘数为$4 + 8 - 16 = -4$。由于$\cos(2\pi/5) = (\sqrt5 - 1)/4$，得到$h(\frac25) = \sin^2(\pi/5) = \frac12 (1 - \cos(2\pi/5)) = (5 - \sqrt5)/8$，同理可得$h(\frac45) = (5 + \sqrt5)/8$。帐篷循环的乘数也是$2 \cdot (-2) = -4$。这与@thm:orb-conjugacy-keeps之后的说明一致，因为$h$是$(0, 1)$上的微分同胚。
:::

::: solution exr:orb-degree-power
1. $z = e^{2\pi i x}$给出$z^d = e^{2\pi i d x}$，因此该映射是$x \mapsto dx \bmod 1$，其提升为$dx$，度数为$d$。
2. $\bar z = e^{-2\pi i x}$给出度数$-1$，而$z^2 \bar z^5 = e^{2\pi i (2 - 5) x}$给出度数$-3$。
3. 设$f$不经过点$\pi(c)$，且设$F$为一个提升。则$F(\mathbb{R})$是一个不包含$c + \mathbb{Z}$中任何点的区间，因此它位于某个$(c + k, c + k + 1)$中。对所有$n$，都有$|F(x + n) - F(x)| = |n \deg f| < 1$，所以$\deg f = 0$。
:::

::: solution exr:orb-degree-minus-one
1. 设$F$为一个提升，且$G(x) = F(x) - x$。则$G(x + 1) = G(x) - 2$，所以在$[0, 1)$上，函数$G$取遍$(G(0) - 2, G(0)]$中的所有值。该区间包含两个整数，它们分别在两个不同的点上取得，而这样的每个点都是不动点。对于$x \mapsto -x$，条件是$2x \in \mathbb{Z}$，这给出$0$和$\frac12$。
2. 旋转$R_\alpha$（其中$\alpha \notin \mathbb{Z}$）的度数为$1$，且没有不动点。恒等映射的度数为$1$，且每一点都是不动点。
3. $\deg f^2 = (-1)^2 = 1$，以及第一部分中$f$的两个固定点由$f^2$所固定。
:::

::: solution exr:orb-suspension
1. 流在模$\mathbb{Z}^2$下为$\varphi_t(x, y) = (x + t, y + \alpha t)$。点$(0, y)$第一次回到圆$x = 0$是在$t = 1$时，回到点$(1, y + \alpha) \equiv (0, y + \alpha)$。
2. 映射$(y, s) \mapsto (s, y + \alpha s)$从$\mathbb{S} \times [0, 1]$到环面，将$(y, 1)$和$(R_\alpha(y), 0)$映射到同一个点$(0, y + \alpha)$。因此，它在粘合空间上是有定义的，并且是环面的一个同胚。它将$\psi_t$映射到$\varphi_t$，对小的$t$成立，因而对所有$t$都成立。
3. 设$(a, b)$为环面上的一个点，且$\varepsilon > 0$。一个点的轨道与圆$x = 0$相交于$R_\alpha$的一条正向轨道，由@thm:orb-irrational-rotation可知，该轨道进入$(0, b - \alpha a)$的$\varepsilon$范围内。流动时间$a$后，两点经过相同的平移，因此轨道进入$(a, b)$的$\varepsilon$范围内。
:::

::: solution exr:orb-count-periodic
1. 程序包`iterate`给出$|\operatorname{Per}_n(T)| = 2^n$，正如@sec:orb-periodic所证明的。
2. 一个双精度程序求得以下符号变化的次数为$n = 1, \ldots, 14$：

| $n$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $2^n$ | $128$ | $256$ | $512$ | $1024$ | $2048$ | $4096$ | $8192$ | $16384$ |
| $N = 10^5$ | $128$ | $254$ | $502$ | $982$ | $1928$ | $3760$ | $7218$ | $13560$ |
| $N = 10^6$ | $128$ | $254$ | $508$ | $1006$ | $2004$ | $3982$ | $7874$ | $15468$ |

对于$n \le 6$，两个网格都给出$2^n$。

3. 由@prop:orb-tent-logistic可知，$L^n$的各圈是$h$作用下$T^n$的各圈$[j/2^n, (j + 1)/2^n]$的像。在中间附近，$h' \approx \pi/2$，圈的宽度约为$1.6 \cdot 2^{-n}$。在两端附近，$h(x) \approx (\pi x/2)^2$和$1 - h(1 - x) \approx (\pi x/2)^2$，因此圈窄得多，而位于拐角两侧的两个交叉点彼此靠得很近。最后两个交叉点，即$1 - 1/(2^n - 1)$和$1 - 1/(2^n + 1)$的像，相距约$\pi^2 \, 8^{-n}$。对于$n = 8$，它们为$0.9999621$和$0.9999626$，位于两个网格的同一对相邻点之间，因此它们的符号变化相互抵消。网格可能漏掉两个间距小于其网格间距的点，而两个点的最小距离按$8^{-n}$的速度缩小。
:::

::: solution exr:orb-lean
该映射把$0$映到$-1$，把$-1$映到$0$。目标展开为`f^[2] 0 = 0`后，`norm_num`计算$f^{[2]}(0)$。点$0$不是不动点，因为$f(0) = -1$。Mathlib 的`Function.minimalPeriod_eq_prime`表明：如果$p$是素数，且$x$是周期为$p$的非不动周期点，那么$x$的最小周期为$p$。该文件已对照 Mathlib 检查。

```lean
import Mathlib

open Function

/-- The map x ↦ x² - 1 sends 0 to -1 and -1 back to 0. -/
theorem zero_isPeriodicPt_two :
    IsPeriodicPt (fun x : ℝ => x ^ 2 - 1) 2 0 := by
  show (fun x : ℝ => x ^ 2 - 1)^[2] 0 = 0
  norm_num

theorem zero_not_fixed : ¬ IsFixedPt (fun x : ℝ => x ^ 2 - 1) 0 := by
  unfold IsFixedPt
  norm_num

theorem zero_minimalPeriod :
    minimalPeriod (fun x : ℝ => x ^ 2 - 1) 0 = 2 :=
  minimalPeriod_eq_prime zero_isPeriodicPt_two zero_not_fixed
```
:::

::: solution exr:orb-neutral-cases
1. 对于$0 < |x| < 1$，我们有$|x - x^3| = |x| (1 - x^2) < |x|$，且$x - x^3$与$x$同号。所以$|x_n|$递减到极限$c$，并满足$c = c(1 - c^2)$，即$c = 0$，且$0$以$U = (-1, 1)$吸引。如同@sec:orb-cobweb中一样，$1/(x - x^3)^2 = 1/x^2 + 2 + O(x^2)$，所以$x_n \sim 1/\sqrt{2n}$。对于$x + x^3$，$|f(x)| = |x| (1 + x^2) > |x|$。若一条轨道始终留在$(-r, r)$内，其模长会增大到一个不同于$0$的不动点；而这样的不动点不存在，所以$0$是排斥的。
2. 对于$f(x) = -x + x^3$，二阶迭代为$f^2(x) = x - 2x^3 + O(x^5)$，第1部分的论证表明$0$吸引$f^2$，因此也吸引$f$。直接可得$|f(x)| = |x| (1 - x^2) < |x|$。对于$-x - x^3$，我们得到$f^2(x) = x + 2x^3 + O(x^5)$和$|f(x)| > |x|$，所以$0$排斥。
3. 设 $p$ 吸引 $|f'(p)| > 1$。将 $f$ 替换为 $f^2$，后者在 $p$ 处具有相同的 $U$ 和导数 $f'(p)^2$，我们可以假设 $f'(p) > 1$。我们还可以将 $U$ 替换为其包含 $p$ 的分量 $I$，因为 $f(I)$ 是连通的，包含 $p$ 且位于 $U$ 内。存在一个 $r > 0$，其满足 $f(x) > x$（对于 $p < x \le p + r$），且满足 $p + r \in I$。若对所有满足 $z > p$ 的 $z \in I$ 都有 $f(z) > z$，则 $p + r$ 的轨道会增大且不趋近于 $p$。否则，存在一个 $z \in I$、$z > p + r$，满足 $f(z) \le z$，且 $f(x) - x$ 在 $(p + r, z]$ 内有一个零点 $q$。不动点 $q \in I$ 不趋近于 $p$。两种情形均不可能。若 $p$ 是排斥的且 $|f'(p)| < 1$，则由 @thm:orb-attracting 可知，所有接近 $p$ 的点的轨道将保持在接近 $p$ 的区域，这与定义矛盾。
:::

::: solution exr:orb-conjugacy-keeps
1. 若$f^{n_k}(x) \to q$，则$g^{n_k}(h(x)) = h(f^{n_k}(x)) \to h(q)$。所以$h(\omega(x)) \subseteq \omega(h(x))$。逆映射$h^{-1}$是$g$到$f$的共轭，同样的论证可得$h^{-1}(\omega(h(x))) \subseteq \omega(x)$。
2. 设$U$是$p$的一个邻域，如@def:orb-attracting-point所示，$V = h(U)$是$h(p)$的一个邻域。则$g(V) = h(f(U)) \subseteq V$，且$g^n(h(x)) = h(f^n(x)) \to h(p)$对$x \in U$成立。对于一个排斥的$p$，设$y = h(x) \in V$，其中$y \ne h(p)$。则$x \in U$，$x \ne p$，因此$f^n(x) \notin U$对某个$n$成立，且$g^n(y) = h(f^n(x)) \notin h(U) = V$，因为$h$是一一对应的。逆命题由$h^{-1}$得出。
3. 第1部分中的包含关系证明仅使用$h$的连续性。设$X$为紧集，且$g^{n_k}(h(x)) \to r$。$f^{n_k}(x)$的一个子列收敛于某点$q \in \omega(x)$，由连续性得$h(q) = r$。
:::

::: solution exr:orb-subgroup-rotation
1. 设 $a > 0$。若 $a \notin G$，则在 $G \cap (a, 2a)$ 中有 $g_1 > g_2$，且 $g_1 - g_2 \in G \cap (0, a)$，这不可能。所以 $a \in G$。对于 $g \in G$，$G$ 的元素 $g - \lfloor g/a \rfloor a$ 在 $[0, a)$ 中，因此是 $0$，且 $G = a\mathbb{Z}$。若 $a = 0$，则对每个 $\varepsilon > 0$，存在一个 $g \in G$ 满足 $0 < g < \varepsilon$，且 $g$ 的倍数覆盖每一个长度为 $\varepsilon$ 的区间。
2. 若$\mathbb{Z} + \alpha\mathbb{Z} = a\mathbb{Z}$，则$1 = ka$和$\alpha = ja$对整数$j$和$k$成立，且$\alpha = j/k$为有理数。
3. 由第1和第2部分可知，对每个$\varepsilon > 0$，存在整数$n \ne 0$和$m$，满足$|n\alpha + m| < \varepsilon$。若需要，将$n$替换为$-n$后，$k = |n| \ge 1$和$R_\alpha^k$会使每个点移动小于$\varepsilon$，但不会移动$0$。@thm:orb-irrational-rotation证明的末尾表明，$0$的正向轨道会经过每一个长度为$\varepsilon$的弧段。$x$的正向轨道是$0$平移$x$后的结果，因此它也是稠密的。
:::

::: solution exr:orb-chebyshev
1. $C(\cos \theta) = 2\cos^2 \theta - 1 = \cos 2\theta$。当$x \le \frac12$时，$k(T(x)) = \cos 2\pi x$；当$x \ge \frac12$时，$k(T(x)) = \cos(2\pi - 2\pi x) = \cos 2\pi x$。并且$C(k(x)) = \cos 2\pi x$。映射$k$从$1$递减到$-1$，因此它是从$[0, 1]$到$[-1, 1]$的同胚。
2. 取$a(x) = (1 - x)/2$即可：$L(a(x)) = 4 \cdot \frac{1 - x}{2} \cdot \frac{1 + x}{2} = 1 - x^2$和$a(C(x)) = (2 - 2x^2)/2 = 1 - x^2$。于是$a \circ k$是从$T$到$L$的共轭，且$a(k(x)) = \frac12 (1 - \cos \pi x) = \sin^2(\pi x/2) = h(x)$。
3. $C^3(\cos \theta) = \cos 8\theta$，当$8\theta = \pm \theta + 2\pi j$时它等于$\cos \theta$。因此周期为$3$的点是$\cos(2\pi j/7)$（$j = 0, \ldots, 3$）和$\cos(2\pi j/9)$（$j = 0, \ldots, 4$），共八个点，其中$j = 0$只计一次。不动点是$1$和$\cos(2\pi/3) = -\frac12$。两个$3$-周期分别是$\{ \cos \frac{2\pi}{7}, \cos \frac{4\pi}{7}, \cos \frac{6\pi}{7} \}$和$\{ \cos \frac{2\pi}{9}, \cos \frac{4\pi}{9}, \cos \frac{8\pi}{9} \}$。
:::

::: solution exr:orb-newton-doubling
1. 函数$\cot(\pi\theta)$在$(0, 1)$上从$+\infty$递减到$-\infty$，因此$h$是到$\mathbb{R}$上的同胚。二倍角公式$\cot 2\phi = (\cot^2 \phi - 1)/(2\cot \phi)$给出$N(\cot \phi) = \cot 2\phi$，且$\cot$的周期为$\pi$。
2. 把$\theta = 0$映到$\infty$。于是$h$是从圆周到$\mathbb{R} \cup \{ \infty \}$（也是一个圆）的同胚。方程$N \circ h = h \circ D$在$\theta = \frac12$处成立，其中两边都等于$\infty$，因为$h(\frac12) = 0$；在$\theta = 0$处也成立，其中两边都等于$\infty$。
3. $D$的周期点是稠密的，且$D$具有稠密轨道，由@prop:orb-doubling-periodic和@sec:orb-circle可知。一个同胚保持这两个性质。$2$-循环$\{ \frac13, \frac23 \}$来自$D$，产生$N$的$2$-循环$\{ 1/\sqrt3, -1/\sqrt3 \}$；确实如此$N(1/\sqrt3) = \frac12 (1/\sqrt3 - \sqrt3) = -1/\sqrt3$。
4. 该论证基于两个步骤：余切的二倍角公式，以及无穷远点，它使得$h$成为两个圆之间的同胚。比较你的论证与德韦纳（Devaney）的论证中这两个步骤出现的顺序。
:::

::: solution exr:orb-poincare-torus
1. 庞加莱沿一条闭合曲线切开环面，积分曲线横穿这条曲线但不与它接触；他称这样的曲线为“无接触的循环”。设曲线上一点处的积分曲线下一次与曲线相交，该交点的像称为该点的*后继*。
2. 取截面中三个按循环顺序排列的点。这些点的积分曲线在返回前扫过的环面带状区域不会相交，因为两个解不会相遇。因此，返回也保持相同的循环顺序，返回映射是圆上的一个度为$1$的同胚。
3. 对于$R_\alpha$，每次返回的平均旋转为$\alpha$，模$1$。庞加莱发现，当这个数值为有理数时存在闭合积分曲线，当为无理数时则不存在。这与@thm:orb-irrational-rotation一致：当有理数$\alpha$时，返回映射的每条轨道都是周期性的；当无理数$\alpha$时，没有任何轨道是周期性的。第六章为每一个圆同胚定义了该数值。
:::
