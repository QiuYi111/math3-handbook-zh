---
title: 答案与解法
---

## 自我检测

::: answer chk:rmt-space
这里$\lVert z \rVert_{K_n} = \frac{n}{n + 1} < 1$，所以$\rho(z, 0) = \sum_{n \ge 1} 2^{-n} \frac{n}{n + 1} = 1 - \sum_{n \ge 1} \frac{2^{-n}}{n + 1}$。取$\sum_{n \ge 1} \frac{x^{n}}{n + 1} = \frac{-\log(1 - x) - x}{x}$，在$x = \frac12$处代入，得到$1 - (2 \log 2 - 1) = 2 - 2 \log 2 \approx 0.6137$。对一般的$m$，各项为$2^{-n} (\frac{n}{n + 1})^m$，当$m \to \infty$时，对每个$n$都趋于$0$。前$N$项之后的余项小于$2^{-N}$，所以$\rho(z^m, 0) \to 0$，这正如所要求的，因为$z^m \to 0$在$\mathbb{D}$上局部一致收敛。
:::

::: answer chk:rmt-montel
(a) 正规：$|z^n + 1/n| \le 2$在$\mathbb{D}$上。(b) 不正规：在$z = 1/2$处，值$e^{n/2}$没有收敛子列。(c) 正规：在$\bar D(0, r)$上，界为$\frac{1}{1 - r}$，所以该族局部有界，可以应用蒙泰尔定理。
:::

::: answer chk:rmt-roots
取主值根$h(z) = \sqrt z$。那么$h(U)$是右半平面$\{ \operatorname{Re} w > 0 \}$，$-h(U)$是左半平面。以$-1$为心、不碰到$h(U)$的最大圆盘是$D(-1, 1)$，因为$-1$到虚轴的距离是$1$。
:::

::: answer chk:rmt-theorem
映射 $f(z) = \frac{z - i}{z + i}$ 将 $\mathbb{H}$ 映射到 $\mathbb{D}$，伴随 $f(i) = 0$ 和 $f'(z) = \frac{2i}{(z + i)^2}$，得到 $f'(i) = \frac{2i}{(2i)^2} = -\frac{i}{2}$。乘以 $i$：黎曼映射为 $i \frac{z - i}{z + i}$，其在 $i$ 处的导数为 $\frac12$。共形半径为 $2$。
:::

::: answer chk:rmt-proof
因式是 $\frac{1}{|Q'(0)|} = \frac{1 + |c|}{2 \sqrt{|c|}} = \frac{1.36}{1.2} \approx 1.133$。
:::

::: answer chk:rmt-simply-connected
(a) 否：圆周$|z| = 2$绕$0 \notin U$一次。(b) 是，由@ex:rmt-complement，取射线$E = [0, \infty)$。(c) 是：补集是$[0, 1)$与$\{ |z| \ge 1 \}$的并，是闭的、连通的无界集。(d) 否：圆周$|z| = \frac12$绕$0$一次。
:::

::: answer chk:rmt-boundary
兰兰的映射$f/2$是正规化的，因此其像包含$D(0, \frac14)$。所以$f(\mathbb{D})$包含$D(0, \frac12)$。
:::

::: answer chk:rmt-computing
由@eq:rmt-koebe-step可知，该因式为$\frac{1 + 0.64}{2 \cdot 0.8} = \frac{1.64}{1.6} = 1.025$。
:::

## 练习题

::: solution exr:rmt-locally-bounded
(a) 是：$|z^n| \le 1$ 在 $\mathbb{D}$ 上。 (b) 是。紧集 $K \subseteq \mathbb{D}$ 位于一个圆盘 $|z| \le r$ 内，其中 $r < 1$，并且 $n r^n \to 0$，所以 $\sup_n n r^n$ 是有限的。 (c) 否：紧集 $\{ \frac12 \}$ 有 $\sup_n \frac{n}{2} = \infty$。 (d) 是：在 $|z| \le r$ 上，每个映射都以 $\frac{1}{1 - r}$ 为界。
:::

::: solution exr:rmt-normal-which
在 $\mathbb{D}$ 上，该函数族以 $1$ 为界，因此由蒙特尔定理可知它是正规族；事实上，$z^n \to 0$ 局部一致成立。在 $\{ |z| > 1 \}$ 上，有 $|2^n| \to \infty$，因此即使是在点 $2$ 处，也没有子列收敛。在 $D(1, \frac12)$ 上，该函数族不正规。假设有一个子列在那里局部一致收敛到 $g$。在 $D(1, \frac12) \cap \mathbb{D}$ 上，极限是 $0$，因此由恒等定理得 $g = 0$（@thm:cif-identity）。但在 $z = 1.2$ 处，该子列趋于 $\infty$。
:::

::: solution exr:rmt-half-planes
映射$f(z) = \frac{z - 1}{z + 1}$把右半平面映到$\mathbb{D}$上，因为$|z - 1| < |z + 1|$当且仅当$\operatorname{Re} z > 0$。它是莫比乌斯映射，所以是单射，且$f(1) = 0$。它的导数$\frac{2}{(z + 1)^2}$在$1$处为$\frac12$。所以$f$是黎曼映射，共形半径为$2$。点$1$到边界的距离是$d = 1$，确实有$1 \le 2 \le 4$。
:::

::: solution exr:rmt-bounded-compact
称集合为$B$。它局部有界，因此由蒙特尔定理可知它是正规的，其在$H(U)$中的闭包是紧致的。集合$B$是闭集：若$\rho(f_k, f) \to 0$且$f_k \in B$，则对每个$z$都有$f_k(z) \to f(z)$，所以$|f(z)| \le 1$。因此$B$等于其闭包且是紧致的。
:::

::: solution exr:rmt-slit-plane
主平方根把 $\mathbb{C} \setminus (-\infty, 0]$ 双射到右半平面，并取 $1$ 到 $1$，且在该处导数为 $\frac12$。映射 $\frac{w - 1}{w + 1}$ 把 @exr:rmt-half-planes 的右半平面映到 $\mathbb{D}$ 上，在 $1$ 处导数为 $\frac12$。因此 $f$ 是到 $\mathbb{D}$ 上的共形映射，且 $f(1) = 0$、$f'(1) = \frac12 \cdot \frac12 = \frac14$。共形半径为 $4$，到边界的距离为 $1$，所以 @eq:rmt-conformal-radius 的上界可以达到。
:::

::: solution exr:rmt-plane-not-disc
1. 一个共形映射$f \colon \mathbb{C} \to \mathbb{D}$是有界的整函数，因此由@thm:cif-liouville可知它是常数函数。常数函数不是单射的。
2. 设 $g \colon \mathbb{D} \setminus \{ 0 \} \to \mathbb{D}$ 是共形的。它在 $0$ 附近有界，因此根据 @thm:laur-riemann-removable 可全纯延拓到 $\mathbb{D}$，并满足 $|g| \le 1$。该延拓不是常数，所以 $g(\mathbb{D})$ 是开集（@thm:argp-open-mapping），且 $w = g(0)$ 位于 $\mathbb{D}$ 中。由于 $g$ 把 $\mathbb{D} \setminus \{ 0 \}$ 映到 $\mathbb{D}$ 上，存在 $z_1 \ne 0$ 使 $g(z_1) = w$。在 $\mathbb{D}$ 中取分别以 $0$ 和 $z_1$ 为中心、互不相交的圆盘 $D_0$ 和 $D_1$。集合 $g(D_0) \cap g(D_1)$ 是 $w$ 的一个开邻域，所以它含有某个点 $w' \ne w$。于是 $w' = g(p) = g(q)$，其中 $p \in D_0$、$q \in D_1$，并且由 $g(0) = w$ 得 $p \ne 0$。因此 $g$ 在 $\mathbb{D} \setminus \{ 0 \}$ 的两个点处都取值 $w'$，这是矛盾。
:::

::: solution exr:rmt-positive-real
设 $f \in \mathcal{P}$ 和 $g = \frac{f - 1}{f + 1}$。由于当 $\operatorname{Re} f > 0$ 时 $|f - 1| < |f + 1|$，映射 $g$ 把 $\mathbb{D}$ 映入 $\mathbb{D}$，且 $g(0) = 0$。由施瓦茨引理得 $|g(z)| \le |z|$。现在 $f = \frac{1 + g}{1 - g}$，所以
$$ |f(z)| \le \frac{1 + |g(z)|}{1 - |g(z)|} \le \frac{1 + |z|}{1 - |z|}, $$
因为 $t \mapsto \frac{1 + t}{1 - t}$ 在 $[0, 1)$ 上递增。在 $|z| \le r$ 上，$\mathcal{P}$ 中的每个函数都以 $\frac{1 + r}{1 - r}$ 为界。所以 $\mathcal{P}$ 局部有界，由蒙特尔定理可知它是正规族。
:::

::: solution exr:rmt-annulus
假设 $g^2 = z$ 在 $A$ 上。那么 $g$ 没有零点，且 $2 g g' = 1$，所以 $\frac{g'}{g} = \frac{1}{2z}$。设 $\gamma$ 是圆周 $|z| = \frac32$。那么 $\oint_\gamma \frac{g'}{g} \, dz = \oint_{g \circ \gamma} \frac{dw}{w} = 2\pi i \, n(g \circ \gamma, 0)$ 是 $2\pi i$ 的整数倍，这由 @thm:cint-index-integer 得出。但 $\oint_\gamma \frac{dz}{2z} = \pi i$。这是矛盾。
:::

::: solution exr:rmt-conformal-radius
（a）映射$e^z$把带状区域双射到$\mathbb{H}$上，并把$\frac{i\pi}{2}$映到$i$。映射$h(w) = i \frac{w - i}{w + i}$是$\mathbb{H}$的黎曼映射，基点为$i$，且满足$h'(i) = \frac12$。映射$h(e^z)$在$\frac{i\pi}{2}$处的导数为$\frac12 \cdot i$。所以黎曼映射为$f(z) = -i \, h(e^z)$，满足$f'(\frac{i\pi}{2}) = \frac12$，共形半径为$2$。到边界的距离为$d = \frac{\pi}{2}$，且$\frac{\pi}{2} \le 2 \le 2\pi$。

（b）映射$z^2$把象限双射到$\mathbb{H}$上，并把$1 + i$映到$2i$。映射$\frac{w - 2i}{w + 2i}$把$\mathbb{H}$映到$\mathbb{D}$上，在$2i$处的导数为$\frac{4i}{(4i)^2} = -\frac{i}{4}$。复合映射在$1 + i$处的导数为$-\frac{i}{4} \cdot 2(1 + i) = \frac{1 - i}{2} = \frac{\sqrt{2}}{2} e^{-i\pi/4}$。所以黎曼映射为$f(z) = e^{i\pi/4} \frac{z^2 - 2i}{z^2 + 2i}$，满足$f'(1 + i) = \frac{\sqrt{2}}{2}$，共形半径为$\sqrt{2}$。这里$d = 1$，且$1 \le \sqrt{2} \le 4$。
:::

::: solution exr:rmt-real-symmetric
令$g(z) = \overline{f(\bar z)}$。它在$U$上全纯，因为它在每一点的幂级数是$f$的共轭级数。它是$U$到$\mathbb{D}$的双射，且满足$g(a) = \overline{f(a)} = 0$和$g'(a) = \overline{f'(a)} = f'(a) > 0$。由@thm:rmt-uniqueness得$g = f$。当$x \in U$为实数时，这给出$f(x) = \overline{f(x)}$，所以$f(x)$是实数。
:::

::: solution exr:rmt-montel-converse
假设一个正规族$\mathcal{F}$在局部上无界。则存在一个紧集$K \subseteq U$和$f_n \in \mathcal{F}$，满足$\sup_K |f_n| \ge n$。一个子列在$K$上一致收敛到一个连续函数$f$，该函数在$K$上有界，设其有界为$C$。于是对子列中足够大的$n$，有$\sup_K |f_n| \le C + 1$，矛盾。
:::

::: solution exr:rmt-vitali
由蒙特尔定理，$(f_n)$的每一个子列都有一个进一步的子列在局部上一致收敛。设$g$和$h$为两个这样的极限。两者在$z \in E$上均等于$\lim f_n(z)$，因此在$E$上$g = h$，且在$U$上$g = h$，由恒等定理（@thm:cif-identity）。称这个公共极限为$f$。假设$f_n \not\to f$在局部上一致成立。则存在一个紧集$K$、一个$\varepsilon > 0$以及一个子列满足$\sup_K |f_n - f| \ge \varepsilon$。该子列有一个进一步的子列在局部上一致收敛，其极限为$f$，这与假设矛盾。
:::

::: solution exr:rmt-automorphisms
1. 如果$T$是$\mathbb{D}$的自同构，那么$f^{-1} \circ T \circ f$是$U$到自身的全纯双射。反之，如果$S$是$U$的自同构，那么映射$T = f \circ S \circ f^{-1}$是$\mathbb{D}$的自同构，且$S = f^{-1} \circ T \circ f$。
2. 如果$S(a) = a$，那么$T(0) = 0$，所以由@thm:conf-disc-automorphisms得$T(w) = e^{i\theta} w$。由链式法则得$S'(a) = (f^{-1})'(0) \, e^{i\theta} f'(a) = e^{i\theta}$。如果$S'(a) > 0$，那么$e^{i\theta} = 1$，且$S$是恒等映射。
3. 对于$b \in U$，映射$S = f^{-1} \circ \varphi_{-f(b)} \circ f$是$U$的自同构，满足$S(a) = b$，因为$\varphi_{-f(b)}(0) = f(b)$。把这个映射记作$S_b$。于是$S_c \circ S_b^{-1}$是$U$的自同构，把$b$映到$c$。
:::

::: solution exr:rmt-quarter
1. 写成$g(z) = \sum_{k \le 1} c_k z^k$，其中$c_1 = 1$，$c_0 = b_0$，$c_{-n} = b_n$。在$z = r e^{i\theta}$上，有$\bar g = \sum_k \bar c_k r^k e^{-ik\theta}$和$dg = \sum_k k c_k r^k e^{ik\theta} \, i \, d\theta$。下标$k$不同的项的乘积在$[0, 2\pi]$上的积分为$0$，所以
$$ \frac{1}{2i} \oint \bar g \, dg = \pi \sum_k k |c_k|^2 r^{2k} = \pi \Big( r^2 - \sum_{n \ge 1} n |b_n|^2 r^{-2n} \Big). $$
因为$g$是单射，圆的像是若尔当曲线，积分就是它所围成的有界区域的面积，面积不为负。所以对每个$N$，都有$\sum_{n \le N} n |b_n|^2 r^{-2n} \le r^2$。令$r \to 1$，再令$N \to \infty$。
2. 函数$f(z)/z$在$\mathbb{D}$上无零点，因为$0$是$f$唯一的零点，且是单零点。所以$f(z^2)/z^2$有全纯平方根，该平方根在$0$处的值为$1$（@cor:cint-log-simply-connected），且$h$全纯。由于$h(-z) = -z \sqrt{f(z^2)/z^2} = -h(z)$，它是奇函数。如果$h(z_1) = h(z_2)$，那么$f(z_1^2) = f(z_2^2)$，所以$z_1^2 = z_2^2$，且$z_1 = \pm z_2$。如果$z_1 = -z_2$，那么$h(z_1) = -h(z_2) = -h(z_1)$，所以$h(z_1) = 0$，且$z_1 = z_2 = 0$。因此$h$是单射。它的级数是$h(z) = z + \frac{a_2}{2} z^3 + \dots$，所以在$|z| > 1$上$g(z) = 1/h(1/z) = z - \frac{a_2}{2} z^{-1} + \dots$。映射$g$是单射，因此由第 1 部分得$|b_1| = \frac{|a_2|}{2} \le 1$。
3. 映射$F = \frac{w f}{w - f}$是$f$后接一个莫比乌斯映射，所以是单叶的，且$F(0) = 0$。它的级数为$F(z) = f(z) \big( 1 + \frac{f(z)}{w} + \dots \big) = z + \big( a_2 + \frac1w \big) z^2 + \dots$。由第 2 部分，$|a_2 + \frac1w| \le 2$，所以$\frac{1}{|w|} \le 2 + |a_2| \le 4$。
:::

::: solution exr:rmt-caratheodory
1. 写成$z = z_0 + \rho e^{i\theta}$。弧$C_\rho$对应$\theta$的一个区间，该区间长度小于$\pi$。由柯西–施瓦茨不等式，
$$ L(\rho)^2 = \Big( \int |g'(z)| \, \rho \, d\theta \Big)^2 \le \pi \rho^2 \int |g'(z)|^2 \, d\theta. $$
除以$\rho$，并在$\rho \in (\delta, \sqrt\delta)$上积分。右边变为$\pi$乘以$|g'|^2$在$\mathbb{D}$的一部分上的积分，这部分是其像的面积，至多为$\operatorname{area}(U)$。由于$\int_\delta^{\sqrt\delta} \frac{d\rho}{\rho} = \frac12 \log \frac1\delta$，函数$L(\rho)^2$在区间上的最小值至多为$\frac{2\pi \operatorname{area}(U)}{\log(1/\delta)}$。
2. 假设$g$不是一致连续的。那么存在$\varepsilon > 0$和$z_n, z_n'$，满足$|z_n - z_n'| \to 0$和$|g(z_n) - g(z_n')| \ge \varepsilon$。取子列后，二者都趋于一点$z_0$，且$|z_0| = 1$，因为$g$在$\mathbb{D}$的紧子集上一致连续。可以取$\varepsilon < \operatorname{dist}(g(0), J)$。按提示中针对$\frac{\varepsilon}{3}$的方式选取$\eta < \frac{\varepsilon}{3}$，再取充分小的$\delta$，使得第 1 部分的界小于$\eta^2$，且$0 \notin D(z_0, \sqrt\delta)$。取第 1 部分中的$\rho$。曲线$g(C_\rho)$的长度小于$\eta$，所以它有端点$p, q$；这些端点位于$J$上，因为当$|z| \to 1$时，$g(z)$会离开$U$的每个紧子集。所以$|p - q| < \eta$，并且$J$中从$p$到$q$的一段弧$\beta$的直径小于$\frac{\varepsilon}{3}$。曲线$g(C_\rho)$把$U$分成两部分，边界分别是$g(C_\rho) \cup \beta$和$g(C_\rho)$加另一段弧。一部分是$g(D(z_0, \rho) \cap \mathbb{D})$，另一部分包含$g(0)$。位于$g(C_\rho) \cup \beta$内的那部分直径小于$\frac{2\varepsilon}{3}$，且其边界与$J$相交，而$g(0)$在该部分中，因为$\varepsilon < \operatorname{dist}(g(0), J)$。所以$g(D(z_0, \rho) \cap \mathbb{D})$就是这部分。当$n$充分大时，$z_n$和$z_n'$都在$D(z_0, \rho)$中，所以$|g(z_n) - g(z_n')| < \varepsilon$，矛盾。$\mathbb{D}$上的一致连续函数可以连续延拓到$\bar{\mathbb{D}}$，因为它把柯西序列映成柯西序列，而$\mathbb{C}$是完备的（@def:cmpl-complete）。
:::

::: solution exr:rmt-square-compute
1. 辛普森法则，通过将$t = 1 - s^2$代入第一个积分以消除在$1$处的奇点，得到$K = 1.311029$和$\int_0^1 (1 + t^4)^{-1/2} \, dt = 0.927037 = K/\sqrt{2}$。映射$G$将@eq:rmt-square映射到$(-1, 1)$上，并将$1$映射到$Q$右侧面的中点$\frac12$。因此$A \int_0^1 (1 + t^4)^{-1/2} \, dt = \frac12$，积分值为$\frac{1}{2A} = \frac{K}{\sqrt{2}}$。
2. 测试`TestSquare`在`riemannmap_test.go`中做的是：用一条绕$Q$的边界一圈的曲线并取$400$个采样点来调用`New`，然后重复调用`Step`，再调用`Bounds`。经过$200$步后，区间为$[1.8094, 1.8666]$，经过$400$步后为$[1.8312, 1.8602]$。两者都包含$\sqrt{2} K = 1.854075$。
3. 从表中可知，当$n = 50, 100, 200, 400$时，$n (1 - r_n)$分别为$5.4$、$5.8$、$6.1$和$6.2$，所以$C \approx 6.2$。区间的宽度为$|F_n'(a)| (\frac{1}{r_n} - 1) \approx 1.85 \cdot \frac{6.2}{n}$。当$n \approx 11\,500$时，它小于$10^{-3}$。采样点也必须随之加密，因为采样误差必须保持在$10^{-3}$以下。
:::

::: solution exr:rmt-lean
第一个命题是`BoundedContinuousFunction.arzela_ascoli`，其中紧集$\bar D(0, R)$作为取值集合。第二个命题是`TendstoLocallyUniformlyOn.differentiableOn`，即 Mathlib 中的魏尔斯特拉斯定理。

```lean
example {α : Type*} [TopologicalSpace α] [CompactSpace α]
    (A : Set (BoundedContinuousFunction α ℂ)) (R : ℝ)
    (hA : ∀ f ∈ A, ∀ x, ‖f x‖ ≤ R)
    (hE : Equicontinuous fun f : A => (f : α → ℂ)) :
    IsCompact (closure A) :=
  BoundedContinuousFunction.arzela_ascoli (Metric.closedBall 0 R)
    (isCompact_closedBall 0 R) A (fun f x hf => by simpa using hA f hf x) hE

example {U : Set ℂ} (hU : IsOpen U) {F : ℕ → ℂ → ℂ} {f : ℂ → ℂ}
    (hF : ∀ n, DifferentiableOn ℂ (F n) U)
    (hlim : TendstoLocallyUniformlyOn F f Filter.atTop U) :
    DifferentiableOn ℂ f U :=
  hlim.differentiableOn (Filter.Eventually.of_forall hF) hU
```
:::
