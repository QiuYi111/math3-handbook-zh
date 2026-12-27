---
title: 答案与解法
---

## 自我检验

::: answer chk:qiso-opening
1. 至多$1$，因为每个数的移动距离至多为$\frac12$。
2. 不对。在坐标轴上，距离$n$趋于$|a|n$和$|b|n$，所以$|a| = |b| = 1$。接着，从$(0, 0)$到$(n, n)$的距离$2n$趋于$\sqrt2 \, n$，这个差值无界。
:::

::: answer chk:qiso-definition
1. 将每个坐标四舍五入到最接近的整数。这会使点的移动最多为$\frac{\sqrt2}{2}$。
2. 这里$D = 1$，而$S_H$由$H$中满足$|h| \leq 3$的$h \neq 0$构成，因此$S_H = \{ 2, -2 \}$。常数为$L = 3$和$C = 1$。对于$H$的生成元$2$，我们有$|h| = 2|h|_H$，所以当$C = 0$时，最佳常数为$L = 2$。
3. 对于边$1$、$3$和$5$都是匹配边的路径，像的长度为$2$。
:::

::: answer chk:qiso-svarc-milnor
1. 紧集 $K = [-\frac12, \frac12]$ 给出 $D = \frac12$。然后 $S = \{ \pm 1, \pm 2 \}$ 和 $L = 2D + 1 = 2$。
2. $\epsilon = \pi$。半径为$\pi$的开球是去掉一个点的圆周，并且它是均匀覆盖的。半径更大时，开球是整个圆周，而它不被直线均匀覆盖。
3. 是的。环带的基本群是$\mathbb{Z}$，因此这是@cor:qiso-universal-cover。覆盖空间是一个条带$\mathbb{R} \times [0, 1]$，但它的度量不是平面的度量。
:::

::: answer chk:qiso-surface
1. 现在$\cosh c = \cosh a \cosh b$。当$a$很大时，有$\cosh a \approx \frac12 e^a$，因此$c \approx a + b - \log 2$。沿两条直角边走的路线几乎是最短的。在平面上，当$a = b$时，$c$将是$\frac{1}{\sqrt2}(a + b)$。
2. 这些数字是$0, 3, 2, 1, 4, 7, 6, 5, 8, 11, 10, 9$，然后又回到$0$。
3. 直角三角形有两个相等的角$\frac{\pi}{4g}$，因此它的两条直角边相等。一条直角边是内切圆半径，另一条是某一边的一半。
:::

::: answer chk:qiso-invariants
1. 不对。$\mathbb{Z} \times \mathbb{Z}/2$有这样的元素，并且它与指数为$2$的子群$\mathbb{Z}$准等距。
2. $K = 1$和$M = \max(\rho, 4)$。因此，$R$包含所有长度不超过$\max(\rho, 4)$且在$G$中为$1$的词。
3. 它有$61$个邻居：通过移动到达的有$2$个，通过改变灯的状态到达的有$59$个。
:::

::: answer chk:qiso-quasigeodesics
1. 第一个是1。$\gamma(s)$与$\gamma(t)$的距离至少为$|s - t|$，至多为$|s - t| + \sqrt{|s - t|} \leq 2|s - t| + 1$。第二个不是1，因为$\gamma(n)$与$\gamma(n + 1)$的距离大于$2n$。
2. 那个角落到对角线的距离是$\frac{n}{\sqrt2}$。
:::

::: answer chk:qiso-cones
1. 它是$1$。满足$(-1)^n = 1$的$n$属于$\omega$。
2. 点$(0, 3) \in \mathbb{R}^2$，由于$\frac{\sqrt n}{n} \to 0$。
3. 它又是$[0, \infty)$，距离照常。证明同@ex:qiso-cone-lattice。
:::

::: answer chk:qiso-rigidity
1. 满足$n = 1$的第一行，也满足第二行。$G$有一个有限指数的子群，同构于$\mathbb{Z}$。它不一定同构于$\mathbb{Z}$，$\mathbb{Z} \times \mathbb{Z}/2$和无限二面体群就是例子。
2. $4$和$8$是$2$的幂，因此$BS(1, 4)$和$BS(1, 8)$是准等距的。$2$和$3$不是同一个整数的幂，因此$BS(1, 2)$和$BS(1, 3)$也不是。
:::

## 练习题

::: solution exr:qiso-sine
导数$2 + \cos x$介于$1$与$3$之间。由中值定理$|x - y| \leq |f(x) - f(y)| \leq 3|x - y|$。这得到$L = 3$和$C = 0$。另外$|\sin x - \sin y| \leq 2$，因此$2|x - y| - 2 \leq |f(x) - f(y)| \leq 2|x - y| + 2$。这得到$L = 2$和$C = 2$。映射$f$是连续的，且无上界或下界，所以是满射。
:::

::: solution exr:qiso-square
点$n$和点$n + 1$之间的距离是$1$，它们的像之间的距离是$2n + 1$。对于$n > L + C$来说，这大于$L \cdot 1 + C$。因此没有常数可行。
:::

::: solution exr:qiso-bounded
若$X$中所有距离都不超过$D$，则从$X$到一个点的映射满足$d(x, x') - D \leq 0 \leq d(x, x') + D$，且是满射。因此它是以$(1, D)$为准等距常数的准等距映射。反过来，设$X$与一个点准等距。由@prop:qiso-inverse可知，存在从$X$到一个点的准等距映射。它的下界是$\frac1L d(x, x') - C \leq 0$，所以所有距离都不超过$LC$。
:::

::: solution exr:qiso-translations
不存在这样的$v$。若$v = 0$，则每个$n$都固定每个点，@def:qiso-geometric-action的性质2不成立。若$v \neq 0$，设$K$是紧集。则所有集合$K + nv$都离直线$\mathbb{R}v$不超过一个固定距离。它们不能覆盖平面，性质3不成立。
:::

::: solution exr:qiso-composite
设 $d = d(x, x')$。两个上界给出
$$ d(f_2(f_1(x)), f_2(f_1(x'))) \leq L_2(L_1 d + C_1) + C_2 = L_1L_2 \, d + (L_2C_1 + C_2) . $$
两个下界给出至少 $\frac{1}{L_2} \big( \frac{1}{L_1} d - C_1 \big) - C_2 = \frac{1}{L_1L_2} d - \frac{C_1}{L_2} - C_2$。由于 $L_2 \geq 1$，我们有 $\frac{C_1}{L_2} \leq L_2C_1$。

现在设两者都是准等距映射，且 $z \in Z$。存在 $y \in Y$ 满足 $d(f_2(y), z) \leq C_2$，也存在 $x \in X$ 满足 $d(f_1(x), y) \leq C_1$。于是 $d(f_2(f_1(x)), f_2(y)) \leq L_2C_1 + C_2$，所以 $f_2(f_1(x))$ 到 $z$ 的距离至多为 $L_2C_1 + 2C_2$。
:::

::: solution exr:qiso-half-line
设$f \colon \mathbb{R} \to [0, \infty)$是一个具有常数$(L, C)$的准等距嵌入。对于整数$m \geq 0$，有$|f(\pm m) - f(0)| \geq \frac{m}{L} - C$。因此，对$m \to \infty$有$f(m) \to \infty$和$f(-m) \to \infty$，因为这些值非负。

设 $n \geq 0$ 与 $v = f(n) \geq f(0)$。取满足 $f(-m) \geq v$ 的最小的 $m \geq 0$。若 $m = 0$，则 $f(0) = v$。若 $m > 0$，则 $f(-(m - 1)) < v$，且$f$每走一步至多变化 $L + C$。两种情形下都有 $|f(-m) - f(n)| \leq L + C$。下界给出
$$ n \leq n + m = |n - (-m)| \leq L(L + C + C) . $$
这对大的$n$不成立。另一个证明使用锥体。由@thm:qiso-cone-invariant可知，得到一个连续的单射映射$\hat f \colon \mathbb{R} \to [0, \infty)$，满足$|\hat f(s) - \hat f(t)| \geq \frac1L |s - t|$。它是单调的，因此在$\mathbb{R}$的一半上是有界的，这导致矛盾。
:::

::: solution exr:qiso-dihedral
两个映射的复合是$x \mapsto x + 1$或其反函数。$D_\infty$中的所有元素形式为$x \mapsto \pm x + n$，其中$n \in \mathbb{Z}$。

第一种方法：映射$x \mapsto x + n$构成一个指数为$2$的子群，且与$\mathbb{Z}$同构。使用@prop:qiso-first的第2部分。

第二种方法：$D_\infty$通过等距作用在$\mathbb{R}$上，并且$[0, 1]$的平移覆盖$\mathbb{R}$。设$B$是$x$周围半径为$r$的球。若$\gamma(y) = \pm y + n$，且$\gamma B$与$B$相交，那么$|\pm x + n - x| \leq 2r$，而且这对有限多个$n$成立。所以该作用是几何的。由@thm:qiso-svarc-milnor，$D_\infty$拟等距于$\mathbb{R}$，因而拟等距于$\mathbb{Z}$。
:::

::: solution exr:qiso-polygon
由于 $n \geq 5$，我们有 $\cot \frac{\pi}{n} > 1$。设 $\cosh r = \cot \frac{\pi}{n}$，并取一个直角三角形，其两条直角边长为 $r$。它的锐角相等，且由 @eq:qiso-right-triangle可知，它们满足 $\cot \alpha = \cosh r$，因此 $\alpha = \frac{\pi}{n}$。将 $2n$个图形围绕一个点放置，每个图形是下一个图形的镜像。该点处的角度之和为 $2n \cdot \frac{\pi}{n} = 2\pi$。我们得到一个正 $n$边形，每个顶点处的角为 $\frac{2\pi}{n}$，角度和为 $2\pi$。一半的边长是直角边，所以 $\cosh \frac s2 = \cot \frac{\pi}{n}$。外接圆半径是斜边，所以 $\cosh R = \cot^2 \frac{\pi}{n}$。

对于亏格$3$，有$n = 12$和$\cot \frac{\pi}{12} = 2 + \sqrt3 = 3.7321$。所以$s = 2 \cdot 1.9917 = 3.9833$，由$\cosh R = 7 + 4\sqrt3 = 13.928$得$R = 3.3258$。当$n$很大时，边长无界：$\cot \frac{\pi}{n} \approx \frac{n}{\pi}$，所以$s \approx 2 \log \frac{2n}{\pi}$。
:::

::: solution exr:qiso-heisenberg
设$f \colon H(\mathbb{Z}) \to \mathbb{Z}^3$是一个具有常数$(L, C)$的准等距嵌入。对于$m \geq 1$，考虑满足$|p|, |q| \leq m$和$|r| \leq m^2$的元素$z^r y^q x^p$。它们互不相同，共有$(2m + 1)^2(2m^2 + 1) \geq 8m^4$个。由@prop:wmet-heisenberg-centre可知，它们的长度至多为$(4m + 4) + 2m = 6m + 4$。因此，它们的像位于以$f(1)$为中心、半径为$\varrho = L(6m + 4) + C$的球内。该球中至多有$(2\varrho + 1)^3 \leq cm^3$个点，且存在一个与$m$无关的常数$c$。

两个具有相同像的元素之间的距离至多为$LC$。因此，至多有$M$个元素具有相同的像，其中$M$是半径为$LC$的$H(\mathbb{Z})$中的球内元素的个数。故对所有$m$有$8m^4 \leq M c m^3$。当$m$较大时，此结论不成立。
:::

::: solution exr:qiso-tree-plane
设$f \colon \mathbb{H}^2 \to T_3$是常数为$(L, C)$的准等距嵌入，其中$T_3$的边长为$1$。设$\ell$是经过$p \in \mathbb{H}^2$的一条直线，设$x, x'$是$\ell$上到$p$的距离为$\varrho$的两个点。设$m$是$T_3$中从$f(x)$到$f(x')$的测地线的中点。

两条弧都接近 $m$。在上弧上从 $x$ 到 $x'$ 选取点，步长不超过 $1$。这些点的像的步长不超过 $L + C$。在树 $m$ 中，$f(x)$ 与 $f(x')$ 被分离。因此，两个相邻像之间的测地线包含 $m$。我们得到上弧上的一个点 $u$ 满足 $d(f(u), m) \leq L + C$，同样地，得到下弧上的一个点 $w$。所以
$$ d(u, w) \leq L \big( 2(L + C) + C \big) = E , $$
并且$E$与$\varrho$无关。

$u$离$x$和$x'$很远。我们有$d(m, f(x)) = \frac12 d(f(x), f(x')) \geq \frac{\varrho}{L} - \frac C2$。所以$d(f(u), f(x)) \geq \frac{\varrho}{L} - \frac{C}{2} - L - C$，且$d(u, x) \geq \frac1L \big( d(f(u), f(x)) - C \big)$。这随着$\varrho$趋于无穷，对$x'$也成立。取$\varrho$足够大，使得两个距离都超过$2E$。

*矛盾。* 从$u$到$w$的测地线与$\ell$交于点$c$。设$x$是两个端点中位于$p$与$c$同一侧的那个。则
$$ d(c, x) = |\varrho - d(p, c)| = |d(p, u) - d(p, c)| \leq d(u, c) . $$
所以$d(u, x) \leq 2d(u, c) \leq 2d(u, w) \leq 2E$，产生矛盾。同样的证明适用于欧几里得平面。
:::

::: solution exr:qiso-tree-cone
设$T = T_k$和$Q = \operatorname{Cone}_\omega(T)$。设$\xi = [x_n]$和$\eta = [y_n]$是$Q$上的两个不同点。设$c_n \colon [0, 1] \to T$以恒定速度沿从$x_n$到$y_n$的测地线运动。则$c(t) = [c_n(t)]$满足$d_\omega(c(s), c(t)) = |s - t| \, d_\omega(\xi, \eta)$，因此其像$I$是从$\xi$到$\eta$的一段弧。

*满足 $0 < t < 1$ 的点 $m = c(t)$ 位于每条从 $\xi$ 到 $\eta$ 的路径上。* 假设一条路径不经过 $m$。这条路径是紧的，所以其上每一点到 $m$ 的距离都至少为 $\epsilon > 0$。选取路径上的点 $\xi = \zeta_0, \zeta_1, \dots, \zeta_q = \eta$，使 $d_\omega(\zeta_{i-1}, \zeta_i) < \epsilon$，并设 $\zeta_i = [z^i_n]$，其中 $z^0_n = x_n$、$z^q_n = y_n$。在这棵树中，从 $x_n$ 到 $y_n$ 的测地线包含在从 $z^{i-1}_n$ 到 $z^i_n$ 的测地线的并中。所以对每个 $n$，都存在一个 $i$，使 $m_n = c_n(t)$ 位于从 $z^{i-1}_n$ 到 $z^i_n$ 的测地线上。由于 $i$ 只有有限多个，存在一个 $i$ 属于 $\omega$ 中所有 $n$。对这些 $n$，有 $d(m_n, z^i_n) \leq d(z^{i-1}_n, z^i_n)$。所以 $d_\omega(m, \zeta_i) \leq d_\omega(\zeta_{i-1}, \zeta_i) < \epsilon$，矛盾。

*一条弧。* 设$A$是从$\xi$到$\eta$的一条弧。则$I \subseteq A$。去掉一个内点后，这条弧不再连通，两个端点位于不同的连通分支中。$I$是连通的，且包含这两个端点，因此$I = A$。

*三个分支。* 设$\xi = [x_n]$是$Q$的任意一点。不妨取一个顶点$x_n$，因为改变不超过 $\frac12$ 没有影响。顶点$x_n$有三个不同的邻点。从这三个邻点出发，不回头地走到距离$x_n$为 $n$ 的顶点$y^1_n, y^2_n, y^3_n$。于是，对$i \neq j$，$x_n$是$y^i_n$到$y^j_n$的测地线的中点。因此$\xi$是从$[y^i_n]$到$[y^j_n]$的弧的中点，且这两点之间的每条路径都经过$\xi$。这三个点分别位于$Q$去掉$\xi$后的三个不同的路径连通分支中。
:::

::: solution exr:qiso-volume
设$G = \pi_1(M)$通过覆叠变换作用在$X$上，生成集$S$有限。设$q \colon X \to M$是覆叠映射。它是局部等距，因此保持路径长度，$X$的距离就是@cor:qiso-universal-cover的度量。所以该作用是几何的。它保持体积，因为覆叠变换保持黎曼度量。

*第一个估计。* 设$\mu$为满足$s \in S$的最大的$d(x_0, sx_0)$。由性质 2，靠近$x_0$的点$gx_0$只有有限多个，所以$r = \frac12 \min \{ d(x_0, gx_0) : g \neq 1 \}$是正数。（若$G$是平凡的，就取$r = 1$。）以点$gx_0$为中心、半径为$r$的开球两两不相交，且每个球的体积都是$v > 0$。当$|g| \leq s$时，这些球都位于以$x_0$为中心、半径为$\mu s + r$的球内。所以$b(s) \, v \leq V(\mu s + r)$。

*第二个估计。* 设$D$使得$X$中每一点到$x_0$的轨道的距离至多为$D$，并设$(L, C)$是轨道映射的常数。若$d(x, x_0) \leq s$，取$g$使$d(x, gx_0) \leq D$。则$d(x_0, gx_0) \leq s + D$，所以$|g| \leq L(s + D + C)$。因此半径为$s$的球被$b(L(s + D + C))$个体积为$V(D)$的球覆盖，且$V(s) \leq V(D) \, b(L(s + D + C))$。

设$A$为$\mu$、$r$、$\frac1v$、$V(D)$和$L(D + C + 1)$中的最大值。由于$b$和$V$是不减的，因此两个结论均成立。米尔诺利用这一比较将$M$的曲率转化为$\pi_1(M)$的增长性[@milnor1968]。
:::

::: solution exr:qiso-orbit-constants
有$3193$个长度不超过$4$的元素，因此该列表也包含$1807$个长度为$5$的元素。程序给出

| $C$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- |
| 最佳 $L$ | $3.0571$ | $2.8571$ | $2.6571$ | $2.4571$ |

列表中最小的商$\frac{d(0, \gamma 0)}{|\gamma|}$是$1.2242$。所以@eq:qiso-embedding的下界在$L = 1$和$C = 0$时成立，上界决定结果。长度为$5$的最大距离是$5 \cdot 2r = 15.2857$，所以$L = 2r - \frac{C}{5}$且$2r = 3.0571$。

对整个群而言，较大的$C$并无帮助。如果我们反复交叉相对边，中心点位于同一条直线上，且长度至多为$n$的元素会使$0$移动$2rn$。其长度为$n$，因为$d(0, \gamma 0) \leq 2r|\gamma|$。所以$2rn \leq Ln + C$对所有$n$成立，且$L \geq 2r$。借助$C = 0$和$L = 2r$，上侧对所有元素成立。程序仅对列表中的元素测试了下侧。
:::

::: solution exr:qiso-lean-composite
$f_2$的上界用于点$f_1(x)$和$f_1(x')$。$f_1$的界乘以$L_2 \geq 0$。其余部分是线性的。

```lean
example {X Y Z : Type*} [PseudoMetricSpace X]
    [PseudoMetricSpace Y] [PseudoMetricSpace Z]
    {f₁ : X → Y} {f₂ : Y → Z} {L₁ C₁ L₂ C₂ : ℝ} (hL₂ : 0 ≤ L₂)
    (h₁ : ∀ x x', dist (f₁ x) (f₁ x') ≤ L₁ * dist x x' + C₁)
    (h₂ : ∀ y y', dist (f₂ y) (f₂ y') ≤ L₂ * dist y y' + C₂)
    (x x' : X) :
    dist (f₂ (f₁ x)) (f₂ (f₁ x'))
      ≤ L₁ * L₂ * dist x x' + (L₂ * C₁ + C₂) := by
  have h := mul_le_mul_of_nonneg_left (h₁ x x') hL₂
  linarith [h₂ (f₁ x) (f₁ x')]
```
:::
