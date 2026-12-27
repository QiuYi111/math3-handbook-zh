---
title: 答案与解法
---

## 自我检测

::: answer chk:rotn-homeomorphisms
1. 只有第二个。函数$x + \frac12 \sin 2\pi x$的导数是$1 + \pi \cos 2\pi x$，在$x = \frac12$处为$1 - \pi < 0$，因此该映射不是递增的。函数$x + \frac{1}{2\pi} \cos 2\pi x$的导数是$1 - \sin 2\pi x \ge 0$，仅在点$\frac14 + k$处为零，因此该映射是递增的，并且与平移$1$可交换。映射$2x$的度为$2$。
2. $F(2) = F(0) + 2 = 2.3$，以及 $F^{-1}(1.3) = 1$，因为 $F(1) = F(0) + 1 = 1.3$。
3. $F_{\omega, 1}(0) = \omega$，所以 $f_{\omega, 1}(0) = 0$ 恰好当 $\omega$ 为整数时成立。
:::

::: answer chk:rotn-rotation-number
1. $F^n(x) - x = 3.25 n$，所以 $\rho(F) = 3.25$，而这个圆映射的旋转数是 $\frac14$。
2. 由@eq:rotn-error与$x = 0$，结合$|41.7 - 100 \rho(F)| < 1$，因此$0.407 < \rho(F) < 0.427$。
3. $(F^k)^n(x) - x = F^{kn}(x) - x$，所以 $\big( (F^k)^n(x) - x \big)/n = k \cdot \big( F^{kn}(x) - x \big)/(kn)$，当 n 增大时趋近于 $k \rho(F)$。
:::

::: answer chk:rotn-rational
1. 由@thm:rotn-rational，$p/6$已经是最简分数，所以它模 $1$ 等于 $\frac16$ 或 $\frac56$。
2. 不行。不动点给出 $\rho = 0 = 0/1$，于是每个周期点的最小周期都是 $1$。
3. 点$x_j$的位置，与旋转中$3j/7 \bmod 1$的位置相同。紧跟在$0$后面的点是$\frac17$，而$3j \equiv 1 \pmod 7$给出$j = 5$。所以$x_5$紧跟在$x_0$后面。
:::

::: answer chk:rotn-irrational
1. 不对。数 $\sqrt2 - 1$是无理数，且由 @thm:rotn-rational可知，这样的映射没有周期点。
2. 共轭$h$（即$h \circ f = R_\rho \circ h$）把$x$的轨道映到$h(x)$的轨道上，由@thm:orb-irrational-rotation知其稠密。这个同胚的逆映射$h^{-1}$把稠密集映为稠密集。
3. 由@thm:rotn-poincare，$\omega(x) = \Omega$，即去掉弧段$I_n$后剩下的康托集。点$x$本身不在其中。
:::

::: answer chk:rotn-denjoy
1. $F'(x) = 1 + \frac12 \cos 2\pi x$ 在 $x = 0$ 处从 $\frac32$ 降到 $\frac12$，又在 $x = \frac12$ 处回升到 $\frac32$。所以 $\log F'$ 下降 $\log 3$，再上升 $\log 3$，从而 $V = 2 \log 3 = 2.197$。
2. 这个例子有游移区间，所以由定理$\log f'$，该函数没有有界变差。特别地，连 $C^1$ 的版本也不是 $C^2$。仿射版本在弧段$I_n$的端点处甚至不可导。
3. 不行。它是同胚，但 $F_{\omega, 1}'(\frac12) = 0$，所以它的逆映射在 $f(\frac12)$ 处不可导。
:::

::: answer chk:rotn-staircase
1. 位移 $F(x) - x = \omega + \frac{1}{4\pi} \sin 2\pi x$取遍 $[\omega - \frac{1}{4\pi}, \omega + \frac{1}{4\pi}]$中的所有值。因此，$f$有不动点当且仅当该区间包含一个整数，即当 $\omega$距离某个整数不超过 $1/4\pi = 0.0796$：$\omega \in [0, 0.0796] \cup [0.9204, 1)$。
2. 当 $K = 0$ 时，$\rho(\omega) = \omega$ 严格递增，所以它不在任何区间上恒定。
3. $F_{\omega + 1, 1} = F_{\omega, 1} + 1$，所以 $\rho(\omega + 1) = \rho(\omega) + 1$。值 $\frac32$ 在 $[1.4630, 1.5370]$ 上取到。
:::

::: answer chk:rotn-link-t1
1. 部分商 $a_1 = 1$、$a_2 = 2$、$a_3 = 1$、$a_4 = 2$、$a_5 = 1$ 给出 $q_1 = 1$、$q_2 = 3$、$q_3 = 4$、$q_4 = 11$ 和 $q_5 = 15$。所以前五个最近的返回时间是 $1, 3, 4, 11, 15$，对应的距离分别为 $\| q\rho \| = 0.268$、$0.196$、$0.072$、$0.053$ 和 $0.019$。
2. 轨道$(x_0 + t, y_0 + 2t/5)$首次回到起点是在$t = 5$。因此它在$x$方向绕了$5$圈，而在$y$方向绕了两圈。
3. 一种情况：三条弧的长度都是 $\frac13$。
:::

## 习题

::: solution exr:rotn-rotation-of-rotation
1. $F'(x) = 1 + 8\pi\varepsilon \cos 8\pi x \ge 1 - 8\pi\varepsilon \ge 0$，在$[0, 1]$中至多有有限个零点，因此$F$递增，且$F(x + 1) = F(x) + 1$。由@lem:rotn-lift可知它是圆同胚的提升。由于$\sin(8\pi x + 2\pi) = \sin 8\pi x$，故$F(x + \frac14) = x + \frac12 + \varepsilon \sin 8\pi x = F(x) + \frac14$。
2. $F(0) = \frac14$，由第1部分可得 $F(\frac14) = \frac12$，$F(\frac12) = \frac34$ 和 $F(\frac34) = 1$。所以 $F^4(0) = 1$，$F^{4n}(0) = n$，以及 $\rho(F) = \frac14$。
3. 设 $G(x) = F(x) - \frac14 = x + \varepsilon \sin 8\pi x$。由第1部分可知，$F$是 $G$后接由 $\frac14$所实现的变换，该变换与 $G$可交换，因此 $F^4(x) = G^4(x) + 1$。映射 $G$固定了 $0$和 $\frac18$，单调递增，并在 $(0, \frac18)$上具有 $G(x) > x$。因此它将 $(0, \frac18)$映射到自身，且 $G^4(\frac{1}{16}) > \frac{1}{16}$。故得 $F^4(\frac{1}{16}) \ne \frac{1}{16} + 1$，由 @thm:rotn-rational知该点不是周期点。每个点对 $R_{1/4}$都是周期点，而共轭映射将周期点映为周期点（@thm:orb-conjugacy-keeps），所以 $f$不与 $R_{1/4}$共轭。
:::

::: solution exr:rotn-sine-lift
1. $F'(x) = 1 + 0.2\pi \cos 2\pi x \ge 1 - 0.2\pi > 0$ 且 $F(x + 1) = F(x) + 1$，所以 $F$ 是某个圆同胚的提升。在 $[0, 1)$ 中的不动点满足 $\sin 2\pi x = 0$：它们是 $0$ 和 $\frac12$。
2. $F'(0) = 1 + 0.2\pi = 1.628$，所以 $0$ 排斥；$F'(\frac12) = 1 - 0.2\pi = 0.372$，所以 $\frac12$ 吸引。
3. 不动点给出 $\rho(F) = 0$。在 $(0, \frac12)$ 上，$F(x) > x$，且 $F$ 把该区间映入自身，所以每个这样的点 $x$ 的轨道递增趋于不动点 $\frac12$。在 $(\frac12, 1)$ 上的轨道递减趋于 $\frac12$。所以当 $x \ne 0$ 时 $\omega(x) = \{ \frac12 \}$，且 $\omega(0) = \{ 0 \}$。两者都是周期轨道，正如 @prop:rotn-rational-limit 所述。
:::

::: solution exr:rotn-fixed-point
1. 记 $x_i = F^i(x)$。则 $F^n(x) - x = \sum_{i < n} (F(x_i) - x_i)$ 介于 $n \min (F(y) - y)$ 与 $n \max (F(y) - y)$ 之间。两边除以 $n$，再令 $n \to \infty$。
2. 函数 $F(x) - x$ 连续，周期为 $1$，所以它在 $[0, 1]$ 上取得最小值 $c$，且 $c > 0$。由第1部分，$\rho(F) \ge c > 0$。
3. 若 $\rho(F) = 0$，则由第2部分，不可能对所有 $x$ 都有 $F(x) > x$；同理，也不可能对所有 $x$ 都有 $F(x) < x$。所以 $F(x) - x$ 取到两种符号，由 @thm:intermediate-value 知它在某处为零。
:::

::: solution exr:rotn-arnold-half
1. 取 $k = K/2\pi$，有 $F_{1/2, K}(0) = \frac12 + k \sin 0 = \frac12$ 和 $F_{1/2, K}(\frac12) = 1 + k \sin \pi = 1$。所以 $F^2(0) = 1$，$F^{2n}(0) = n$，以及 $\rho = \frac12$。
2. $S(F_{\omega, K}(S(x))) = -(-x + \omega - k \sin 2\pi x) = x - \omega + k \sin 2\pi x = F_{-\omega, K}(x)$。所以 $F_{-\omega, K}^n = S \circ F_{\omega, K}^n \circ S$，且 $F_{-\omega, K}^n(x) - x = -\big( F_{\omega, K}^n(-x) - (-x) \big)$。两边除以 $n$，得 $\rho(F_{-\omega, K}) = -\rho(F_{\omega, K})$。由于 $F_{1 - \omega, K} = F_{-\omega, K} + 1$，由 @thm:rotn-rotation-number 得 $\rho(F_{1 - \omega, K}) = 1 - \rho(F_{\omega, K})$。
3. 由第2部分可知，$\rho(F_{1 - \omega, K}) = \frac12$当且仅当$\rho(F_{\omega, K}) = \frac12$，且$\rho(F_{1 - \omega, K}) = \frac23$当且仅当$\rho(F_{\omega, K}) = \frac13$。因此，$(\omega, K) \mapsto (1 - \omega, K)$将$T_{1/2}$映射到自身，并将$T_{1/3}$映射到$T_{2/3}$。
:::

::: solution exr:rotn-rotations-conjugate
1. $S(R_\alpha(S^{-1}(x))) = -(-x + \alpha) = x - \alpha$.
2. 映射$g = h \circ S$的度为$(-1)(-1) = 1$，因此它是圆同胚，且由$S^2 = \mathrm{id}$可得$h = g \circ S$。于是$h \circ f \circ h^{-1} = g \circ (S \circ f \circ S) \circ g^{-1}$。映射$S \circ f \circ S$的提升是$x \mapsto -F(-x)$，它递增且度为$1$，如同@exr:rotn-arnold-half，其平移数为$-\rho(F)$。由@prop:rotn-conjugacy得$\rho(h \circ f \circ h^{-1}) = \rho(S \circ f \circ S) = -\rho(f)$。
3. 圆的同胚的度是$\pm 1$。若$h \circ R_\alpha \circ h^{-1} = R_\beta$，则当度为$1$时由@prop:rotn-conjugacy得$\beta \equiv \alpha$，当度为$-1$时由第2部分得$\beta \equiv -\alpha$。反之，由恒等映射和$S$给出这些共轭关系。
:::

::: solution exr:rotn-tongue-half
1. $F(x) = x + \frac12 + \delta + k \sin a$，所以$2\pi F(x) = a + \pi + 2\pi\delta + 2\pi k \sin a$，且$\sin 2\pi F(x) = -\sin(a + 2\pi\delta + 2\pi k \sin a)$。然后$F^2(x) - x - 1 = (F(x) - x - \frac12) + (\delta + k \sin 2\pi F(x)) - \frac12$给出该公式。
2. 令$e = 2\pi\delta + 2\pi k \sin a$。则$\sin(a + e) = \sin a + e \cos a + O(e^2)$，且$k \cdot O(e^2)$是三阶项。因此到三阶有$F^2(x) - x - 1 = 2\delta - k e \cos a = 2\delta - 2\pi k\delta \cos a - \pi k^2 \sin 2a$。
3. 如果$\omega$落在阶梯上，第二部分的表达式取值为$0$，因此$2|\delta| \le 2\pi k |\delta| + \pi k^2 + O(k^3)$，且$\delta = O(k^2)$。于是$2\pi k\delta \cos a = O(k^3)$，并且$a$上的最大值和最小值在$O(k^3)$误差内为$2\delta \pm \pi k^2$。由@eq:rotn-locked，这个阶梯是$|\delta| \le \frac12 \pi k^2 + O(k^3)$，宽度为$\pi k^2 = K^2/4\pi$。当$K = \frac12$时，这等于$0.0199$，与计算出的$0.0195$很接近。
:::

::: solution exr:rotn-composition
1. 因为$F$和$G$可交换，所以$(F \circ G)^n = F^n \circ G^n$。令$y = G^n(0)$。则$(F \circ G)^n(0) = (F^n(y) - y) + G^n(0)$，且由@eq:rotn-error，两项都在$n\rho(F)$和$n\rho(G)$的$1$以内。除以$n$。
2. $F'(x) = 1 + 0.3\pi \sin 2\pi x \ge 1 - 0.3\pi > 0$，同样地$G' > 0$。两者都与整数平移$1$可交换。$F$固定$0$，$G$固定$\frac12$，所以两者的旋转数都是$0$。现在对所有$y$有$F(y) \ge y$和$G(y) \ge y$，所以$F(G(x)) \ge G(x) \ge x$。要取等号需要$G(x) = x$，因而$x \in \frac12 + \mathbb{Z}$，又$F(G(x)) = G(x)$，所以$G(x) \in \mathbb{Z}$；这两者不能同时成立。因此对所有$x$有$F(G(x)) > x$，并由@exr:rotn-fixed-point得$\rho(F \circ G) > 0$。
3. 不能。如果它们可交换，第1部分会给出$\rho(F \circ G) = 0$。
:::

::: solution exr:rotn-pruefer-zeros
1. @sec:rotn-homeomorphisms表明$|N(nT) - (F^n(x) - x)| \le 1$，其中$x = \theta(0)/\pi$。除以$n$并使用@thm:rotn-rotation-number。该极限与$x$无关，因此对所有解都相同。
2. 解为$y = A \sin(ct + \varphi)$，零点相隔$\pi/c$。因此$N(nT) = ncT/\pi + O(1)$，且$\rho(F) = cT/\pi$。
3. 假设$y$的零点是$t_1 < t_2$，并且在$(t_1, t_2)$上$y > 0$；必要时把$y$换成$-y$。则$y'(t_1) > 0$，因为如果$y'(t_1) = 0$，就会导致$y \equiv 0$。在$(t_1, t_2)$上，$(p y')' = -Q y \ge 0$，所以$p y'$不减且保持为正，而$y$在$[t_1, t_2]$上递增。这与$y(t_2) = 0$矛盾。因此对所有$t$有$N(t) \le 1$，并且$\rho(F) = 0$。
:::

::: solution exr:rotn-three-gaps
1. $\rho = 0.41421$，所以$\| \rho \| = 0.4142$，且$\| 2\rho \| = 1 - 0.8284 = 0.1716$和$\| 5\rho \| = 2.0711 - 2 = 0.0711$。
2. 当$N = 2$时，长度为$\{ 0.4142, 0.5858 \}$；当$N = 3$时，长度为$\{ 0.1716, 0.4142 \}$；当$N = 4$时，长度为$\{ 0.1716, 0.2426, 0.4142 \}$；当$N = 5$时，长度为$\{ 0.1716, 0.2426 \}$；当$N = 6$时，长度为$\{ 0.0711, 0.1716, 0.2426 \}$；当$N = 7$时，长度为$\{ 0.0711, 0.1716 \}$。最多只有三种长度，并且$0.1716 + 0.2426 = 0.4142$和$0.0711 + 0.1716 = 0.2427$与@prop:rotn-three-distance在四舍五入后一致。最短的长度是：当$N = 2$时为$\| \rho \|$，当$3 \le N \le 5$时为$\| 2\rho \|$，当$N = 6, 7$时为$\| 5\rho \|$。
3. $\| \rho \| = \rho$和$\| 2\rho \| = 1 - 2\rho$，所以$\| \rho \| - \| 2\rho \| = 3\rho - 1 = 0.2426$和$\| \rho \| - 2 \| 2\rho \| = 5\rho - 2 = \| 5\rho \|$。一般地，$q_{k+1}\rho - p_{k+1} = a_{k+1} (q_k \rho - p_k) + (q_{k-1}\rho - p_{k-1})$，且由@prop:rotn-closest-returns知这两项符号相反。所以$\| q_{k+1}\rho \| = \| q_{k-1}\rho \| - a_{k+1} \| q_k \rho \|$；这里$k = 1$和$a_2 = 2$。
:::

::: solution exr:rotn-inverse
1. 由$\pi \circ F = f \circ \pi$得到$\pi \circ F^{-1} = f^{-1} \circ \pi$，所以$F^{-1}$是$f^{-1}$的提升。令$y = F^{-n}(x)$。则$F^{-n}(x) - x = -(F^n(y) - y)$，按照@eq:rotn-error，它与$-n\rho(F)$相差不超过$1$。除以$n$。
2. $F^{-k} = (F^k)^{-1}$，所以由第1部分及@sec:rotn-rotation-number的第3题得$\rho(F^{-k}) = -\rho(F^k) = -k\rho(F)$。过渡到圆得到$\rho(f^{-1}) = -\rho(f)$。
3. $f^n(x) = x$当且仅当$x = f^{-n}(x)$。这与@thm:rotn-rational一致，因为$p/q$和$-p/q$有相同的分母$q$。
:::

::: solution exr:rotn-staircase-compute
1. 对于$K = 1$，`Tongue`给出了$0.0740$的宽度，$\frac12$的$0.0306$，$\frac13$的$\frac23$，$0.0159$的$\frac14$和$\frac34$，以及$0.0102$的$\frac25$和$\frac35$。通过$0$和$1$步，总宽度$1/\pi = 0.318$中，具有$q \le 5$的步长填满$0.524$的$[0, 1]$，具有$q \le 8$的步长填满$0.577$。
2. 当$K = \frac12$时，$0$和$1$的阶梯总宽度为$1/2\pi = 0.159$，$\frac12$的阶梯宽度为$0.0195$，$\frac13$的阶梯宽度为$0.0042$。满足$q \le 5$的阶梯共占$0.191$，满足$q \le 8$的阶梯共占$0.192$。
3. 当$K = 1$时，总量随$q$缓慢增长，Świątek定理说它趋于$1$。当$K = \frac12$时，新阶梯几乎不增加总量，总量始终远低于$1$。这与Arnold的结果一致：当$K < 1$时，无理旋转数构成一个正长度的集合。
:::

::: solution exr:rotn-lean
Mathlib证明：平移$\alpha$的平移数是$\alpha$（`translationNumber_translate`）；幂的平移数是原数的倍数（`translationNumber_pow`）；用单位元素作共轭不改变平移数（`translationNumber_conj_eq`）。最后一条对提升而言就是@prop:rotn-conjugacy。这三个定理通过改写得出。该文件已与Mathlib核对。

```lean
import Mathlib

open CircleDeg1Lift

/-- The lift `x ↦ x + α` of the rotation by `α` has the translation number `α`. -/
theorem tau_translate (α : ℝ) :
    translationNumber (↑(translate (Multiplicative.ofAdd α)) : CircleDeg1Lift) = α :=
  translationNumber_translate α

/-- Its `n`-th power, the lift `x ↦ x + nα`, has the translation number `nα`. -/
theorem tau_translate_pow (α : ℝ) (n : ℕ) :
    translationNumber ((↑(translate (Multiplicative.ofAdd α)) : CircleDeg1Lift) ^ n) = n * α := by
  rw [translationNumber_pow, translationNumber_translate]

/-- A conjugate `h ∘ (x ↦ x + α) ∘ h⁻¹` by an invertible lift still has the number `α`. -/
theorem tau_conj_translate (h : CircleDeg1Liftˣ) (α : ℝ) :
    translationNumber ((h : CircleDeg1Lift) * ↑(translate (Multiplicative.ofAdd α)) * ↑h⁻¹) = α := by
  rw [translationNumber_conj_eq, translationNumber_translate]
```
:::

::: solution exr:rotn-semiconjugate-rho
1. 对于$0 \le x < 1$，$H(0) \le H(x) \le H(1) = H(0) + 1$，所以$H(x) - x - H(0)$在$[-x, 1 - x]$中，且它在$x = 0$处是$0$，因此它在$(-1, 1)$中。函数$H(x) - x$具有周期$1$，所以该有界性对所有$x$成立。
2. 由归纳法得$H \circ F^n = G^n \circ H$。令$y = H(0)$。则$G^n(y) - y = H(F^n(0)) - H(0)$，根据第1部分，它与$F^n(0)$相差不到$1$。除以$n$：$\rho(G) = \rho(F)$。
3. 能。第2部分只用到了$H(x) - x$有界；而满足$H(x + 1) = H(x) + 1$的连续$H$使$H(x) - x$连续且为周期函数，所以有界。
:::

::: solution exr:rotn-rational-alternate
1. 若$f^q(x) = x$，对$f^q \circ f = f \circ f^q$在$x$处应用链式法则得$(f^q)'(f(x)) f'(x) = f'(x) (f^q)'(x)$，且$f'(x) \ne 0$。这是@prop:orb-cycle-derivative。
2. 由@thm:rotn-rational，$\pi(x)$是周期函数的充要条件是$F^q(x) = x + p$，也就是$g(x) = 0$。在零点处$g'(x) = (F^q)'(x) - 1 \ne 0$，所以该零点是单零点，且$g$在这里变号。在相邻两个零点之间$g$保持同号，所以如果$g$经过一个零点上升，就会经过下一个零点下降，并且$g'$的符号交替变化。
3. 由于$(f^q)' > 0$，周期点在$0 < (f^q)' < 1$时是吸引的，即$g' < 0$；在$g' > 0$时是排斥的。由第2部分，两种周期点在圆周上交替出现。因为$g$的周期是$1$，所以在$[0, 1)$中零点个数为偶数，两种各占一半。由第1部分，一条轨道上的所有$q$个点都是同一种类型，因此吸引轨道和排斥轨道一样多。在@fig:rotn-periodic中，五个实心点和五个空心点交替出现。
:::

::: solution exr:rotn-order
1. $F^{n + q}(x) = F^n(F^q(x)) = F^n(x + p) = F^n(x) + p$。所以对于满足$0 \le j < q$的$n = j + \ell q$，有$F^n(x) + m = F^j(x) + m + \ell p$。
2. 我们还有$F^q(y) = y + p$，因为$F^q$与$F^j$可交换。若$F^k(y) = y + m$，则$\pi(y)$会有周期$k < q$，而@thm:rotn-rational排除了这一点。假设$F^k(y) < y + m$。由于$F^k$递增且与整数平移可交换，有$F^{2k}(y) < F^k(y) + m < y + 2m$，并且在$q$步后得$F^{qk}(y) < y + qm$。但$F^{qk}(y) = y + kp$，所以$kp < qm$。情形$F^k(y) > y + m$与此相同，只是不等号方向相反。
3. 由第1部分，只需比较$F^{j}(x) + m$和$F^{j'}(x) + m'$与$0 \le j, j' < q$。若$j = j'$，两边分别比较$m$和$m'$。否则，对$y = F^{\min(j, j')}(x)$和$k = |j - j'|$应用第2部分：它表明这两个点的比较结果是$jp/q + m$和$j'p/q + m'$，并且两对都不相等。这就得到含$\le$的@eq:rotn-order。把点$F^j(x) + m$按递增顺序排列在长度为$1$的区间上，就得到$x_j$的循环顺序，它与点$jp/q \bmod 1$的循环顺序相同。
:::

::: solution exr:rotn-poincare-limit
1. 由@thm:rotn-poincare可知，$f$将纤维$h^{-1}(t)$映到$h^{-1}(t + \rho)$上，所以它把弧纤维映成弧纤维，并把$E$映到$E$上。弧纤维的内部$J$是一个游荡区间，见@thm:rotn-poincare的证明之后的内容。这些开弧两两不相交，每条都含一个有理点，因此共有可数多条。
2. 设 $U$ 为 $y$ 周围的一段开弧。由于 $y \in \Omega$、$U$ 不在任何纤维中，所以 $h$ 在 $U$ 上不是常值，又由于 $h$ 连续且具有非降的提升，$h(U)$ 含有一段开弧 $V$。$h(x)$ 在 $R_\rho$ 下的轨道是稠密的，所以 $h(f^n(x)) = h(x) + n\rho$ 位于 $V$ 中，对无穷多个 $n \ge 0$ 成立。满足 $h(z)$ 位于 $V$ 中的点 $z$，而该开弧位于 $U$ 两端处 $h$ 的取值之间，它属于 $U$，这是由提升的单调性得出的。所以对无穷多个 $n$ 有 $f^n(x) \in U$，并且 $y \in \omega(x)$。
3. 设$z \in E$位于弧纤维的内部$J$中。若$f^n(x) \in J$$f^m(x) \in J$且$n < m$，则$f^{m - n}(J)$与$J$相交，这是错的。所以$x$的轨道至多一次进入$z$的邻域$J$，于是$z \notin \omega(x)$。结合第2部分，得$\omega(x) = \Omega$。
4. $\Omega$是闭集，因为$E$是开集。设$y \in \Omega$。由第2部分得$y \in \omega(y)$；点$f^n(y)$在$\Omega$中，因为$f(E) = E$，并且与$y$不同，因为没有周期点。所以$y$是$\Omega$中其他点的极限。若$E$是空集，则$\Omega$是圆。否则，设$J \subseteq E$是一个游荡区间，且$x \in J$，并假设$\Omega$包含一条开弧$U$。由第2部分，对某个$n$有$f^n(x) \in U$，但$f^n(x) \in f^n(J) \subseteq E$，而它与$\Omega$不相交。所以$\Omega$没有内点。
:::

::: solution exr:rotn-denjoy-source
1. 兰兰假设返回映射的导数在远离$0$处有界变差，这正是@thm:rotn-denjoy的假设，因此$\log f'$也有界变差[@denjoy1932]。一个$C^2$映射满足这一条件，一个导数为利普希茨连续的$C^1$映射也满足这一条件。
2. 他像@prop:rotn-denjoy-example所示，吹胀一个旋转的轨道，其弧长$\ell_n$之和小于$1$，且长度比值$\ell_{n+1}/\ell_n$趋近于$1$，例如$1/(n^2 + 1)$的倍数。在每条插入的弧上，取一个导数在两端均为$1$、且内部弧长比值接近该比值的映射。则在康托尔集的每个点上，导数是连续的。
3. 在特殊情况下，Denjoy 指出所有积分曲线都汇聚于一个闭集上，该闭集与节线的曲线相交形成一个没有内点的完美集。对于返映射而言，这意味着$\omega(x)$对每一个$x$都是相同的康托尔集$\Omega$，如@exr:rotn-poincare-limit所示。
:::

::: solution exr:rotn-arnold-source
1. 阿诺德的图把这些有理旋转数区域画成舌头：它们从轴$\varepsilon = 0$上的点$\omega = p/q$出发，并随$\varepsilon$增大而变宽[@arnold1961]。在$\varepsilon = 0$附近，$p/q$的舌头宽度为$\varepsilon^q$的量级，正如@exr:rotn-tongue-half对$q = 2$所得出的结果。
2. 这个条件是丢番图的：$|\rho - p/q| \ge c/q^{2 + \tau}$对所有分数成立，其中常数为$c, \tau > 0$。用@sec:rotn-link-t1的语言来说，$\rho$的连分数部分商的增长不能太快，因为$|\rho - p_k/q_k|$与$1/(a_{k+1} q_k^2)$的比值约为@thm:cfr-error。
3. 从测度的意义上讲：当$\varepsilon$很小时，旋转数为无理数的$\omega \in [0, 1]$集合的长度趋于$1$，随着$\varepsilon \to 0$的变化。
:::
