---
title: 答案与解法
---

## 自我检测

::: answer chk:bder-frechet
1. 展开：$\lVert a + h \rVert^2 - \lVert a \rVert^2 - 2 a \cdot h = \lVert h \rVert^2$，结果为$o(\lVert h \rVert)$。映射$h \mapsto 2 a \cdot h$是线性的，因此它是$Df(a)$。
2. 映射$\delta$是线性的，并且$|\delta(f)| \le \lVert f \rVert_\infty$，因此它是有界的。由@ex:bder-linear-bilinear的第2部分可知，$D\delta(f) = \delta$对每个$f$成立。
3. 由@eq:bder-inverse-derivative与$A = I$，导数为$H \mapsto -H$。Neumann级数$(I + H)^{-1} = I - H + H^2 - \cdots$具有相同的线性项，其余级数的范数至多为$\lVert H \rVert^2 / (1 - \lVert H \rVert)$。
:::

::: answer chk:bder-examples
1. 展开 $(f + h)^3 = f^3 + 3 f^2 h + 3 f h^2 + h^3$。所以 $DF(f) h = 3 \int_0^1 f^2 h$，余项最多为 $(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$。
2. 由@prop:bder-superposition与$g = \exp$，得$DN(0) h = e^0 h = h$。所以$DN(0)$是$C[0, 1]$的恒等式。
3. 设 $q(\gamma, \eta) = \frac12 \int_0^1 \gamma' \cdot \eta' \, dt$。它是双线性的，且 $|q(\gamma, \eta)| \le \frac12 \lVert \gamma' \rVert_\infty \lVert \eta' \rVert_\infty \le \frac12 \lVert \gamma \rVert_{C^1} \lVert \eta \rVert_{C^1}$。由 @eq:bder-bilinear及链式法则，得 $DE(\gamma) h = q(h, \gamma) + q(\gamma, h) = \int_0^1 \gamma' \cdot h'$。
:::

::: answer chk:bder-gateaux
1. 对于$t \ne 0$，$f(tu, tw)/t = u w^2 / (u^2 + w^2)$，所以$\partial_v f(0) = u w^2 / (u^2 + w^2)$。它不是线性的：方向$(1, 0)$和$(0, 1)$得到$0$，但它们的和$(1, 1)$得到$\frac12$。
2. 对于$v \ne 0$，商$\lVert t v \rVert / t = (|t|/t) \lVert v \rVert$在$t > 0$时为$\lVert v \rVert$，在$t < 0$时为$-\lVert v \rVert$。因此该极限不存在，范数在$0$处沿任意方向$v \ne 0$都没有方向导数。
3. 商是$\big( (f(0) + t h(0))^2 - f(0)^2 \big)/t = 2 f(0) h(0) + t h(0)^2$，所以$\partial_h \delta(f) = 2 f(0) h(0)$。
:::

::: answer chk:bder-rules
1. 设 $b(x, y) = x \cdot y$ 在 $\mathbb{R}^n$ 上。由 @cor:bder-product-rule 知函数 $\gamma \cdot \gamma$ 的导数为 $2 \gamma \cdot \gamma'$。它是常数 $1$，所以其导数为 $0$。
2. 两次使用乘积法则得 $Df(A) H = H A^2 + A H A + A^2 H$。
3. 从$0$到$x$的线段位于球内，而球是凸集。由@thm:bder-mean-value得，$\lVert f(x) - f(0) \rVert \le 2 \lVert x \rVert < 2$。
:::

::: answer chk:bder-c1
1. 对于$x \ne 0$、$f'(x) = 2|x|$，以及在$0$处，商$f(h)/h = |h|$趋近于$0$。因此$f' = 2|x|$是连续的，且$f$是$C^1$。由@prop:bder-c1-strict可知，在$0$处的严格导数为$f'(0) = 0$。
2. 我们有$(DF(f) - DF(g)) h = 2 \int_0^1 (f - g) h$，其绝对值至多为$2 \lVert f - g \rVert_1 \lVert h \rVert_\infty$。对于反向不等式，令$h_n = \max(-1, \min(1, n(f - g)))$。则有$\lVert h_n \rVert_\infty \le 1$和$|(f - g) h_n - |f - g|| \le 1/n$，所以$2 \int (f - g) h_n \to 2 \lVert f - g \rVert_1$。
3. 由@eq:bder-strict与$A = 0$可知，对$\varepsilon > 0$存在$\delta > 0$，使得$\lVert f(x) - f(x') \rVert \le \varepsilon \lVert x - x' \rVert$对$x, x' \in B(a, \delta)$成立，$x \ne x'$。
:::

::: answer chk:bder-inverse
1. 由@eq:bder-inverse-derivative-g，$g'(2) = 1/f'(g(2)) = 1/f'(1) = \frac14$。
2. 对于 $a \ne 0$，其导数 $2a$ 可逆，局部逆分别为 $\sqrt{y}$（对应 $a > 0$）和 $-\sqrt{y}$（对应 $a < 0$）。在 $0$ 处不存在，因为 $f(x) = f(-x)$ 和 $f$ 在 $0$ 附近的任意区间上均不满足单射性。
3. 由于$F(0) = 0$，局部逆具有$G(0) = 0$，且$DG(0) = DF(0)^{-1}$。因此$DG(0) c = \int_0^x c(s) \, ds$。
:::

::: answer chk:bder-implicit
1. 对于每一个$x$，映射$y \mapsto y^3 + y$在$\mathbb{R}$上是递增且满射的，因此存在唯一的$y = g(x)$。由于$D_2 F = 3 y^2 + 1 > 0$，在每一点处的@thm:bder-implicit-function表明$g$是$C^1$，具有$g'(x) = 1/(3 g(x)^2 + 1)$。所以$g'(0) = 1$。
2. 这里$D_2 F(0, 0) = 2y = 0$，因此不可逆。当$x \ge 0$时，解集为$y = \pm x^{3/2}$。每个$x > 0$上方都有两个点，因此在$(0, 0)$附近，它不是$x$轴上方的函数图像。
3. 由$x = 0.3473$得$3 x^2 - 3 = -2.638$，所以$dx/dc = -1/(3x^2 - 3) = 0.379$。
:::

::: answer chk:bder-newton
1. 这里 $Df(A) S = AS + SA$。步骤 $S$求解赛尔维斯特方程 $AS + SA = C - A^2$，下一个迭代值是 $A + S$。
2. 这里$r = \min(\rho, \frac18)$，和$0.1 < \frac18$。由$2\beta L = 4$得到$\lVert x_1 - p \rVert \le 0.04$、$\lVert x_2 - p \rVert \le 0.0064$和$\lVert x_3 - p \rVert \le 1.7 \cdot 10^{-4}$。
3. 对于$\lambda = 0$，映射$F(u) = Tu$是线性的，具有$DF(u) = T$。该步骤求解了$T s = -T u$，因此$s = -u$和$u + s = 0$。
:::

## 练习题

::: solution exr:bder-linear-bilinear-maps
1. 映射$L$是线性的，且$|L(f)| \le \lVert f \rVert_\infty \int_0^1 x \, dx = \frac12 \lVert f \rVert_\infty$。因此$DL(f) = L$余$0$。
2. 展开：$Q(f + h) - Q(f) = f(0) h(1) + h(0) f(1) + h(0) h(1)$。因此$DQ(f) h = f(0) h(1) + h(0) f(1)$，余项$h(0) h(1)$最多为$\lVert h \rVert_\infty^2$。
3. 映射$P$是双线性的，且$|P(f, g)| \le \lVert f \rVert_\infty \lVert g \rVert_\infty$。由@eq:bder-bilinear得$DP(f, g)(h, k) = \int_0^1 (h g + f k)$，余项$\int_0^1 h k$至多为$\lVert (h, k) \rVert^2$。
:::

::: solution exr:bder-cube-integral
1. 由$(f + h)^3 - f^3 - 3 f^2 h = 3 f h^2 + h^3$可知，余项至多为$(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$。映射$h \mapsto 3 \int f^2 h$是线性的，其范数至多为$3 \lVert f \rVert_\infty^2$。
2. 我们有$(DF(f) - DF(g)) h = 3 \int_0^1 (f^2 - g^2) h$，和$|f^2 - g^2| = |f + g| \, |f - g| \le (\lVert f \rVert_\infty + \lVert g \rVert_\infty) \lVert f - g \rVert_\infty$。
3. 若$\int_0^1 f^2 h = 0$对所有$h$成立，则$h = f^2$得出$\int_0^1 f^4 = 0$，因此$f = 0$。反之$DF(0) = 0$。所以$f = 0$是唯一的临界点。
:::

::: solution exr:bder-gateaux-examples
1. 对于$w \ne 0$，$f(tu, tw)/t = u^2 w / (t^2 u^4 + w^2) \to u^2 / w$。对于$w = 0$，$f(tu, 0) = 0$。映射$v \mapsto \partial_v f(0)$不是线性的：$(1, 1)$得到$1$，但$(1, 0)$和$(0, 1)$得到$0$。在抛物线$y = x^2$上，当$x \ne 0$时，$f = x^4 / (2 x^4) = \frac12$，所以$f$在$0$处不连续。
2. 在$a = (1, 0)$附近，$|1 + t v_1| > |t v_2|$和$1 + t v_1 > 0$对于小的$t$成立，因此$f(a + t v) = 1 + t v_1$，商为$v_1$。映射$v \mapsto v_1$是线性的且有界。在$a = (1, 1)$及小的$t$处，$f(a + tv) = \max(1 + t v_1, 1 + t v_2)$成立。这是$1 + t \max(v_1, v_2)$对于$t > 0$，以及$1 + t \min(v_1, v_2)$对于$t < 0$。因此，$\partial_v f(1, 1)$仅当$v_1 = v_2$时存在，且$f$在$(1, 1)$处没有Gâteaux导数。
:::

::: solution exr:bder-chain-examples
1. 映射$\sin \circ F$中，$F(f) = \int_0^1 f^2$。由链式法则及@ex:bder-square-integral可知，其导数为$h \mapsto 2 \cos\big( \int_0^1 f^2 \big) \int_0^1 f h$。
2. 映射是线性映射$f \mapsto \int_0^1 f$之后的$s \mapsto s^2$。它的导数是$h \mapsto 2 \big( \int_0^1 f \big) \big( \int_0^1 h \big)$。
3. 映射是对$N(f) = e^f$积分。由@prop:bder-superposition得$DN(f) h = e^f h$，所以导数是$h \mapsto \int_0^1 e^{f(x)} h(x) \, dx$。
:::

::: solution exr:bder-square-inverse
1. $(A + H)^2 - A^2 - (AH + HA) = H^2$，以及$\lVert H^2 \rVert \le \lVert H \rVert^2$。导数在与$A$相容的方向$H$上为$2AH$。当$A$与所有算符相容时，在所有$H$上为$2AH$，例如当$A = cI$成立时。
2. 由数学归纳法。$n = 1$的情形是$H \mapsto H$。对于$n \ge 2$，写出$A^n = A \cdot A^{n-1}$，并使用复合函数的求导法则：导数为$H A^{n-1} + A \sum_{k = 0}^{n - 2} A^k H A^{n - 2 - k}$，即所要求的和。
3. 若$\operatorname{inv}$可微，则对$A \operatorname{inv}(A) = I$应用乘积法则得$H A^{-1} + A \, D\operatorname{inv}(A) H = 0$，因此$D\operatorname{inv}(A) H = -A^{-1} H A^{-1}$。该计算假设导数存在。它找到了唯一的候选解，但导数的存在性还需依靠@prop:bder-inverse-operators的余项界限。
:::

::: solution exr:bder-gateaux-discontinuous
1. 过原点的直线是$x = 0$或$y = mx$。直线$x = 0$仅在原点与抛物线相交。直线$y = m x$在$x^2 = m x$处与它相交，交点为$x = 0$和$x = m$。
2. 设$v \ne 0$。由第1部分可知，满足$f(t v) = 1$的点$t v$至多对应一个值$t_1 \ne 0$。当$0 < |t| < |t_1|$时，$f(tv) = 0$，所以$f(tv)/t \to 0$。零映射是线性的且有界。
3. 点$(1/n, 1/n^2)$趋近于原点，在原点处$f = 1$，而$f(0) = 0$。
:::

::: solution exr:bder-mean-value-bound
1. 设$c = \cos(x + y)$和$s = \sin(x - y)$。则$Df(x, y) h = \frac12 \big( c (h_1 + h_2), \, -s (h_1 - h_2) \big)$，且
$$ |Df(x, y) h|^2 = \tfrac14 \big( c^2 (h_1 + h_2)^2 + s^2 (h_1 - h_2)^2 \big) \le \tfrac14 \big( (h_1 + h_2)^2 + (h_1 - h_2)^2 \big) = \tfrac12 |h|^2 . $$
所以 $\lVert Df \rVert \le 1/\sqrt2$。平面是凸的，因此 @thm:bder-mean-value 得到 $|f(p) - f(q)| \le |p - q|/\sqrt2$。
2. 我们有 $f(1) - f(0) = (1, 1)$ 和 $f'(\xi) = (2\xi, 3\xi^2)$。第一个坐标迫使 $\xi = \frac12$，然后得到 $3\xi^2 = \frac34 \ne 1$。不等式成立：$|(1, 1)| = \sqrt2 \le \max_{[0, 1]} |f'| = \sqrt{13}$。
3. 由@eq:bder-mean-value与$T = I$得$\lVert f(x) - f(x') - (x - x') \rVert \le \frac12 \lVert x - x' \rVert$。三角不等式给出了这两个界限。
:::

::: solution exr:bder-superposition-l1
1. 若$N$在$0$处可导，则$DN(0) h = \partial_h N(0)$由@prop:bder-frechet-gateaux得出。由于$|\sin s - s| \le |s|^3/6$，得$\lVert \sin(th)/t - h \rVert_1 \le t^2 \lVert h \rVert_\infty^3 / 6 \to 0$。因此$\partial_h N(0) = h$。
2. 帐篷的底边为$2/n$，高为$\pi$，因此$\lVert h_n \rVert_1 = \pi/n$。由于$s \ge \sin s$适用于$s \ge 0$，被积函数$|\sin h_n - h_n|$为$h_n - \sin h_n$。在帐篷的每一半中代入$s = h_n(x)$，其中$|dx| = ds/(n\pi)$：
$$ \lVert \sin \circ h_n - h_n \rVert_1 = \frac{2}{n\pi} \int_0^\pi (s - \sin s) \, ds = \frac{2}{n\pi} \Big( \frac{\pi^2}{2} - 2 \Big) = \frac{\pi^2 - 4}{n\pi} . $$
3. $N$在$0$处沿$h_n$方向的余项是$\sin \circ h_n - h_n$。它对所有$n$与$\lVert h_n \rVert_1$之比为$(\pi^2 - 4)/\pi^2 \approx 0.59$，而$\lVert h_n \rVert_1 \to 0$。所以@eq:bder-frechet不成立。
:::

::: solution exr:bder-strict-needed
1. $|f(x) - x| \le 2 x^2$，所以 $(f(x) - f(0))/x \to 1$。
2. 对于$x \ne 0$，$f'(x) = 1 + 4x \sin(1/x) - 2 \cos(1/x)$。在$x = 1/(2\pi n)$处该导数为$-1$，在$x = 1/(2\pi n + \pi)$处为$3$。区间上可微的单射函数是单调的，所以其导数保持同号。每个包含$0$的区间都含有这两类点，所以$f$在该区间上不是单射的。
3. 若$f$在$0$处有严格导数$1$，则在$0$附近有$|f(x) - f(x') - (x - x')| \le \frac12 |x - x'|$，从而$|f(x) - f(x')| \ge \frac12 |x - x'|$，且$f$在$0$附近是单射的。这与第2部分矛盾。不成立的假设是$C^1$：$f'$在$0$处不连续，因为在$0$附近能取到值$-1$和$3$。
:::

::: solution exr:bder-newton-compute
程序`newtonbvp`给出以下数值；另一个使用相同网格的程序也会得到相同的数字。

1. 这些步长为$0.1395$、$1.045 \cdot 10^{-3}$、$6.02 \cdot 10^{-8}$，约为$10^{-16}$。比值$\lVert s_{k+1} \rVert / \lVert s_k \rVert^2$分别为$0.054$和$0.055$。下一个比值没有意义，因为步长已在舍入误差的量级。
2. $u(\tfrac12)$的值在$0.1405449$处为$n = 49$，在$0.1405406$处为$n = 99$，在$0.1405396$处为$n = 199$。网格点上的最大误差分别为$5.69 \cdot 10^{-6}$、$1.42 \cdot 10^{-6}$和$3.56 \cdot 10^{-7}$。将$h$减半会使误差除以$4$，因此误差的阶为$h^2$。
3. 在$n = 99$的网格上，上解在$\lambda = 1$时为$u(\tfrac12) = 4.0914$，在$\lambda = 2$时为$2.8954$，在$\lambda = 3$时为$1.9751$。对于$\lambda = 1$，以$c x(1 - x)$开始且$c \le 10$的起始值会得到下解，以$12 \le c \le 26$开始的起始值会得到上解。当$c$更大时，该方法有时会失效，例如在$c = 28$处。对于$\lambda = 3$，转变发生在$c = 4$和$c = 6$之间。随着$\lambda$增大，两个解彼此靠近，得到上解的起始值向下移动。
4. 对于$\lambda = 4$，迭代值不会收敛，其中一些值会变得很大。从$u = 0$可知，该方法在$\lambda = 3.513$时收敛，满足$u(\tfrac12) = 1.164$，而在$\lambda = 3.514$时失效。两个解在$\lambda = 3.5138$附近相遇，此时$DF$不可逆。对于微分方程，该值是将$\frac{\theta}{4} \tanh \frac{\theta}{4} = 1$代入$\lambda = \theta^2 / (2 \cosh^2(\theta/4))$所得，结果为$\lambda = 3.5138$。
:::

::: solution exr:bder-lean
引理`IsBoundedBilinearMap.hasFDerivAt`给出了导数，而`IsBoundedBilinearMap.deriv_apply`说明了`h.deriv p q = b (p.1, q.2) + b (q.1, p.2)`，即@eq:bder-bilinear。

```lean
import Mathlib

theorem bilinear_hasFDerivAt {𝕜 E F G : Type*} [NontriviallyNormedField 𝕜]
    [NormedAddCommGroup E] [NormedSpace 𝕜 E] [NormedAddCommGroup F] [NormedSpace 𝕜 F]
    [NormedAddCommGroup G] [NormedSpace 𝕜 G] {b : E × F → G}
    (h : IsBoundedBilinearMap 𝕜 b) (p : E × F) :
    HasFDerivAt b (h.deriv p) p :=
  h.hasFDerivAt p

example (p : ℝ × ℝ) :
    HasFDerivAt (fun q : ℝ × ℝ => q.1 * q.2)
      ((isBoundedBilinearMap_mul (𝕜 := ℝ) (A := ℝ)).deriv p) p :=
  bilinear_hasFDerivAt isBoundedBilinearMap_mul p
```
:::

::: solution exr:bder-global-inverse
1. 如同证明@thm:bder-inverse-function的第2步一样，$\lVert D\varphi_y(x) \rVert = \lVert A^{-1}(A - Df(x)) \rVert \le \frac12$对所有$x$成立。空间$X$是凸的，因此$\varphi_y$是以$\frac12$为常数的压缩映射，依据@thm:bder-mean-value。
2. 空间$X$是完备的，因此由@thm:cmap-banach可知，每个$\varphi_y$恰好有一个不动点，即$f(x) = y$恰好有一个解。所以$f$是一个双射。证明的第三步给出$\lVert x - x' \rVert \le 2\beta \lVert f(x) - f(x') \rVert$对所有$x, x'$成立，因此$g$是以$2\beta$为常数的利普希茨函数。
3. 证明的第5步和第6步在每一点都适用，因为由@prop:bder-inverse-operators可知$Df(x)$可逆，且$\lVert Df(x)^{-1} \rVert \le 2\beta$。
4. 对于$f(x) = 2x + \sin x$取$A = 2$，于是$\beta = \frac12$且$|f'(x) - 2| = |\cos x| \le 1 = 1/(2\beta)$。所以$f$是$\mathbb{R}$的双射。对于$F(u) = u' + \frac14 \sin u$取$A u = u'$，其中$\beta \le 2$如@ex:bder-riccati所述。由@prop:bder-superposition有$DF(u) h - A h = \frac14 \cos(u) h$，又由$\lVert \frac14 \cos(u) h \rVert_\infty \le \frac14 \lVert h \rVert_{C^1}$得$\lVert DF(u) - A \rVert \le \frac14 \le 1/(2\beta)$。所以$u' + \frac14 \sin u = c$，从而对每个$c \in C[0, 1]$，$u(0) = 0$恰有一个解。
:::

::: solution exr:bder-inverse-from-implicit
设在开集$Y \times U$上$F(y, x) = f(x) - y$。它是$C^1$的，$F(f(a), a) = 0$，且$D_2 F(f(a), a) = Df(a)$可逆。将$X$和$Y$互换后的@thm:bder-implicit-function，给出开集$V_0 \ni f(a)$和$W_0 \ni (f(a), a)$，以及一个$C^1$映射$g \colon V_0 \to X$，满足$g(f(a)) = a$。对于$(y, x) \in W_0$，$f(x) = y$成立当且仅当$y \in V_0$且$x = g(y)$。

选取开集$V_1 \ni f(a)$和$U_1 \ni a$，使得$V_1 \times U_1 \subseteq W_0$。令$V_2 = V_1 \cap V_0 \cap g^{-1}(U_1)$和$U_2 = U_1 \cap f^{-1}(V_2)$。两者都是开集，因为$f$和$g$连续，并且它们分别包含$f(a)$和$a$。对$y \in V_2$，点对$(y, g(y))$在$W_0$中，所以$f(g(y)) = y$，且$g(y) \in U_2$。对$x \in U_2$，点对$(f(x), x)$在$W_0$中，所以$x = g(f(x))$。因此$f$把$U_2$双射到$V_2$上，其逆为$g$。这里$D_1 F = -I$和$D_2 F = Df$，所以由@eq:bder-implicit-derivative得$Dg(y) = Df(g(y))^{-1}$。
:::

::: solution exr:bder-newton-schulz
1. 由@eq:bder-inverse-derivative，得$Df(B) S = -B^{-1} S B^{-1}$。方程$Df(B) S = -f(B)$可写为$B^{-1} S B^{-1} = B^{-1} - A$，因此$S = B - BAB$且$N(B) = B + S = 2B - BAB$。
2. $I - A(2 B_k - B_k A B_k) = I - 2 A B_k + (A B_k)^2 = (I - A B_k)^2$.
3. 设$q = \lVert I - A B_0 \rVert < 1$。由第2部分可知，$\lVert I - A B_k \rVert \le q^{2^k}$。则$B_k - A^{-1} = -A^{-1}(I - A B_k)$的范数至多为$\lVert A^{-1} \rVert q^{2^k} \to 0$。每一步只用算子的乘积与和，不用逆。
:::

::: solution exr:bder-bratu-contraction
1. 设$v = e^u$，它连续。函数$K v$是$C^2$，具有$-(Kv)'' = v$及零边界值，这一点可通过写出$Kv(x) = (1 - x) \int_0^x s v(s) \, ds + x \int_x^1 (1 - s) v(s) \, ds$并两次求导来验证。
2. 对于$u \in E$，$\lVert T u \rVert_\infty \le \frac18 \lVert e^u \rVert_\infty \le e^{0.15}/8 = 0.1452 \le 0.15$。对于$u, v \in E$，中值定理给出$|e^{u(x)} - e^{v(x)}| \le e^{0.15} |u(x) - v(x)|$，所以$\lVert T u - T v \rVert_\infty \le \frac{e^{0.15}}{8} \lVert u - v \rVert_\infty$。
3. 集合$E$在巴拿赫空间$C[0, 1]$中是闭的，所以由@thm:cmap-banach可知，它在$E$中恰有一个不动点。取$u(\tfrac12) = 0.1405$的网格解与此一致，精确解满足$u(\tfrac12) = 0.140539$。
4. 核$G$非负，且对$u \ge 0$有$e^u \ge 1$。所以$u = K(e^u) \ge K(1) = x(1 - x)/2$。
:::

::: solution exr:bder-operator-exp
1. $\sum \lVert A^k \rVert / k! \le \sum \lVert A \rVert^k / k! = e^{\lVert A \rVert}$，且$L(X)$是完备的（@thm:nsp-bounded-continuous），所以该级数由@thm:nsp-absolute-series收敛。
2. 幂$(A + H)^k$是$2^k$个$k$个因子的乘积之和，每个因子是$A$或$H$。不含$H$的乘积之和为$A^k$，恰含一个$H$的乘积之和为$P_k(A) H$，其余各项的范数至多为$(a + t)^k$中对应项的范数。按权重$1/k!$对$k$求和，所得余项的范数至多为$e^{a + t} - e^a - t e^a$，即$o(t)$。级数$\sum P_k(A)/k!$在$L(L(X))$中收敛，因为$\lVert P_k(A) \rVert \le k a^{k - 1}$。
3. 每一项$A^j H A^m - B^j H B^m$满足$j + m = k - 1$时，是$j + m$项的和，其中各项依次相消，每项含一个因子$A - B$，所以其范数至多为$(k - 1) R^{k - 2} \lVert A - B \rVert \lVert H \rVert$。这样的项共有$k$个。于是$\lVert D\exp(A) - D\exp(B) \rVert \le \sum_k \frac{k(k - 1)}{k!} R^{k - 2} \lVert A - B \rVert = e^R \lVert A - B \rVert$。
4. 由第2部分，$D\exp(0) = P_1(0) = I$可逆。在$0$处应用@thm:bder-inverse-function。
5. 若$AH = HA$，则$P_k(A) H = k A^{k - 1} H$，且$\sum_{k \ge 1} k A^{k - 1} H / k! = \exp(A) H$。设$A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$和$H = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$。由于$A^2 = 0$，仅有$P_1$、$P_2$和$P_3$有贡献，且$D\exp(A) H = H + \frac12 (AH + HA) + \frac16 AHA$。此处$AH + HA = I$和$AHA = A$，所以
$$ D\exp(A) H = \begin{pmatrix} \frac12 & \frac16 \\ 1 & \frac12 \end{pmatrix} \ne \begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix} = (I + A) H = \exp(A) H . $$
:::

::: solution exr:bder-lyusternik-graves
1. 这样的$r$存在，因为$Df$在$a$处连续。注意$\lVert R \rVert > 0$。
2. 由迭代的定义可知，$Df(a)(x_{k+1} - x_k) = Df(a) R (y - f(x_k)) = y - f(x_k)$。
$$ y - f(x_{k+1}) = y - f(x_k) - (f(x_{k+1}) - f(x_k)) = -\big( f(x_{k+1}) - f(x_k) - Df(a)(x_{k+1} - x_k) \big) . $$
若$x_k$和$x_{k+1}$位于$\bar B(a, r)$中，则由@eq:bder-mean-value（取$T = Df(a)$）可得$\lVert y - f(x_{k+1}) \rVert \le \frac{1}{2 \lVert R \rVert} \lVert x_{k+1} - x_k \rVert \le \frac12 \lVert y - f(x_k) \rVert$。
3. 设$d = \lVert y - f(a) \rVert$。由归纳法，$\lVert y - f(x_k) \rVert \le 2^{-k} d$且$\lVert x_{k+1} - x_k \rVert \le \lVert R \rVert 2^{-k} d$。因此有$\lVert x_k - a \rVert \le 2 \lVert R \rVert d < r$，且所有$x_k$都在该球内，这就验证了归纳步骤成立。该序列是柯西序列，其极限$x$位于$\bar B(a, r)$中，并且由连续性得$f(x) = \lim f(x_k) = y$。
4. $Df(0) h = -h_3$，其右逆为$R s = (0, 0, -s)$。因此，以$0$为中心的每个球，其像都包含一个以$0$为中心的区间，$f(0, 0, -s) = s$也说明了这一点。该映射在$0$附近不是单射：$f$在整个曲面$x_3 = x_1^2 + x_2^2$上恒等于$0$。
:::

::: solution exr:bder-kantorovich
1. 这里$q'(t) = \gamma t - 1 < 0$对$t < 1/\gamma$、$q(0) = \eta \ge 0$和$t^* \le 1/\gamma$成立。设$0 \le t_k \le t^*$，其中$t_k < 1/\gamma$。则$q(t_k) \ge 0$，因此$t_{k+1} \ge t_k$。由凸性得$0 = q(t^*) \ge q(t_k) + q'(t_k)(t^* - t_k)$，除以$q'(t_k) < 0$得$t_{k+1} \le t^*$。所以$(t_k)$单调递增且有上界$t^*$。由连续性，其极限$s$满足$q(s) = 0$；又由$s \le t^*$得$s = t^*$。（对$h = \frac12$，由于$t_k < t^*$，由第4部分可知$t_k < 1/\gamma$成立。）
2. 对$k = 0$，两个界都成立，因为$\lVert x_1 - x_0 \rVert = \eta = t_1$。假设它们对$k$成立。则$\lVert x_{k+1} - x_0 \rVert \le t_{k+1} < t^*$和$\lVert Df(x_{k+1}) - Df(x_0) \rVert \le L t_{k+1}$，因此由@prop:bder-inverse-operators得$\lVert Df(x_{k+1})^{-1} \rVert \le \beta/(1 - \gamma t_{k+1})$。由于$f(x_k) + Df(x_k)(x_{k+1} - x_k) = 0$，由更强的中值界得$\lVert f(x_{k+1}) \rVert \le \frac12 L (t_{k+1} - t_k)^2$。对二次函数$q$，相应的泰勒步骤是精确的：$q(t_{k+1}) = \frac12 \gamma (t_{k+1} - t_k)^2$。所以
$$ \lVert x_{k+2} - x_{k+1} \rVert \le \frac{\beta}{1 - \gamma t_{k+1}} \cdot \frac{L}{2} (t_{k+1} - t_k)^2 = \frac{q(t_{k+1})}{-q'(t_{k+1})} = t_{k+2} - t_{k+1} . $$
对于更强的中值界，将@lem:bder-mean-value-curve中的论证应用于$t$所成的集合：对$s \le t$有$\lVert \varphi(s) - \varphi(0) \rVert \le \psi(s) - \psi(0) + \varepsilon s + \varepsilon$，并有$\varphi(t) = f(x + t d) - t Df(x) d$和$\psi(t) = \frac12 L t^2 \lVert d \rVert^2$。
3. 由界$\lVert x_{k+1} - x_k \rVert \le t_{k+1} - t_k$，$(x_k)$是柯西序列，因为$(t_k)$收敛。其极限$p$满足$\lVert p - x_0 \rVert \le t^*$，且$\lVert f(x_{k+1}) \rVert \le \frac12 L (t_{k+1} - t_k)^2 \to 0$给出$f(p) = 0$。
4. 对$h = \frac12$，$q(t) = \frac{\gamma}{2} (t - 1/\gamma)^2$有重根$t^* = 1/\gamma$。开平方的牛顿步为$t_{k+1} - t^* = \frac12 (t_k - t^*)$，所以$t^* - t_k = 2^{-k} t^*$。
:::
