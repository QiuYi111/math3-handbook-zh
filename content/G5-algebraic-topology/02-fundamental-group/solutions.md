---
title: 答案与解法
---

## 自我检测

::: answer chk:fgrp-examples
1. $\omega_3(s) = e^{6\pi i s} = \omega_1(s)^3$. 当$-4\pi s$是$\pi$的奇数倍时，环$\omega_{-2}$位于$(-1, 0)$，即在$s = \tfrac14$和$s = \tfrac34$处；这样的情况共两次。
2. 不。仅当$f(1 - t) = x_0$时才有$H(1, t) = f(1 - t)$，即$x_0$。终点沿$f$向后移动。
3. 对角线$s \mapsto q(s, s)$就是环$(\omega_1, \omega_1)$，其中$m = n = 1$。
:::

::: answer chk:fgrp-path-homotopy
1. 是：$\mathbb{R}^2$是凸的。在$t = \tfrac12$处的直线同伦是$s \mapsto (\cos \pi s, 0)$，它在$s = \tfrac12$处经过$0$。因此它离开了$\mathbb{R}^2 \setminus \{ 0 \}$。
2. 不。在$s = \tfrac12$处，路径$(f \cdot g) \cdot h$位于$g(1) = z$，而$f \cdot (g \cdot h)$位于$f(1) = y$。它们速度不同，类别相同。
3. $\psi(s) = \min(2s, 1)$。在$[0, \tfrac12]$上，$f(\psi(s)) = f(2s)$；在$[\tfrac12, 1]$上，$f(\psi(s)) = f(1) = y = c_y(2s - 1)$。
:::

::: answer chk:fgrp-group
1. 对于单个点，唯一的环是常值环，因此该群是平凡的。割平面关于$(1, 0)$是星形的。从$(1, 0)$到割平面中一点$x$的线段由点$(1 - t, 0) + t x$组成，其第二坐标为$t x_2$。若$x_2 \ne 0$，则该线段与$x$轴只在$(1, 0)$处相交。若$x_2 = 0$，则$x_1 > 0$，整个线段位于正$x$轴上。两种情形下，线段都不碰到被挖去的半直线，因此由@exr:fgrp-star-shaped知该群是平凡的。
2. $\beta_h[f] = [c_{x_0} \cdot f \cdot c_{x_0}] = [f]$，所以$\beta_h$是恒等映射。
3. $X$不是路径连通的，因此不是单连通的。但$x_0$处的环的像集是连通的，且落在包含$x_0$的圆盘内。该圆盘是凸的，所以在每一点处$\pi_1(X, x_0)$都是平凡的。
:::

::: answer chk:fgrp-functor
1. $f \circ \gamma$是常值环，所以$f_*$是平凡同态。
2. $i_*$映到平凡群$\pi_1(\mathbb{R}^2)$，所以它是平凡的。对$\pi_1(S^1)$则推不出任何结论：平凡同态可以从任何群出发。只有收缩才迫使$i_*$为单射，而$S^1$不是$\mathbb{R}^2$的收缩。
3. $h(t) = e^{2\pi i t}$是环$\omega_1$。第1部分给出$\mathrm{id} = \beta_{\omega_1} \circ \mathrm{id}$，所以$\beta_{\omega_1}$是恒等映射。这与公式$\beta_{\omega_1}[f] = [\omega_1]^{-1} [f] [\omega_1]$一致，因为$\pi_1(S^1) \cong \mathbb{Z}$是阿贝尔群。
:::

::: answer chk:fgrp-circle
1. $\tilde{f}(s) = 3 + s^2$. 然后 $\deg f = 4 - 3 = 1$.
2. 提升$\tilde{f}$把$I$映入$p^{-1}(U_+)$，即两两不相交的开区间$(k - \tfrac12, k + \tfrac12)$的并集。由于$I$连通，$\tilde{f}(I)$落在其中一个开区间里。所以$\tilde{f}(1) - \tilde{f}(0)$是一个整数，其绝对值小于$1$，它等于$0$。
3. $(1, 0) + (0, 1) - (1, 0) = (0, 1)$，即$b$的类。
4. 各步是$\sigma((1, 0), (0, 1)) = \tfrac{\pi}{2}$、$\sigma((0, 1), (-1, -1)) = \operatorname{atan2}(1, -1) = \tfrac{3\pi}{4}$和$\sigma((-1, -1), (1, 0)) = \operatorname{atan2}(1, -1) = \tfrac{3\pi}{4}$。总和为$2\pi$，所以次数是$1$。
5. 顶点$(1, 0)$在正轴上，该顶点处的两条边都在此处接触轴。按规则，从$(0, -1)$到$(1, 0)$的边向上穿过，因为$-1 < 0 \le 0$；而从$(1, 0)$到$(0, 1)$的边没有穿过。计数为$1$，即次数。若两条边都计入，计数为$2$；若都不计入，计数为$0$。
:::

::: answer chk:fgrp-applications
1. 不。映射$x \mapsto -x$把圆环映到自身，并且在那里没有不动点。
2. 这里$c_1 = 0$和$c_0 = 1$，所以每个$R > 1$都成立，例如$R = 2$。
3. 两个带孔空间$\mathbb{R}^3 \setminus \{ y \} \simeq S^2$和$\mathbb{R}^4 \setminus \{ y \} \simeq S^3$都是单连通的。它们的群相同，所以该证明不产生矛盾。
:::

::: answer chk:fgrp-link-n2
1. 由第2.7节的命题，$w(\boldsymbol{\gamma}, \mathbf{p})$是$\hat{\gamma}$的次数。从$(\tfrac12, 0)$到$0$的线段避开圆，所以由该命题后面的段落，这两点给出相同的值。当$\mathbf{p} = 0$时，环$\hat{\gamma}$绕单位圆两圈，所以$w = 2$。当$\mathbf{p} = (2, 0)$时，$\hat{\gamma}$的第一个坐标至多为$1 - 2 < 0$，所以$\hat{\gamma}$位于左半平面，其次数为$0$，与@exr:fgrp-punctured-plane的解法相同。
2. $f \circ \gamma = \omega_3$的次数为$3$。辐角原理说明，计入重数后，$f$在圆内有$3$个零点：即$0$处$3$重的一个零点。
:::

## 练习题

::: solution exr:fgrp-star-shaped
设$f$是$a$处的环。令$H(s, t) = (1 - t) f(s) + t a$。点$H(s, t)$位于从$a$到$f(s)$的线段上，所以它在$A$中。有$H(0, t) = H(1, t) = a$，所以$H$是从$f$到$c_a$的路径同伦，且$\pi_1(A, a)$是平凡的。$A$是路径连通的，因为从$a$到各点的线段把$a$与每个点连接起来。对另一点$x_0$，由@thm:fgrp-basepoint，群$\pi_1(A, x_0)$同构于$\pi_1(A, a)$。
:::

::: solution exr:fgrp-power-degree
乘积$\omega_1 \cdot \omega_1 \cdots \omega_1$（括号在右边）是一个次数为$n$的环，因为次数是同态。由@thm:fgrp-circle，$(1, 0)$处次数相同的两个环路径同伦，所以它与$\omega_n$路径同伦。用复数记号可写成$g(\omega_1(s)) = e^{2\pi i n s} = \omega_n(s)$。对次数为$k$的环$f$，有$[f] = [\omega_1]^k$，所以$g_*[f] = [\omega_n]^k$，其次数为$n k$。因此$g_*$是乘以$n$，它是$\mathbb{Z}$的同构，当且仅当$n = \pm 1$。
:::

::: solution exr:fgrp-torus-meridian
由@cor:fgrp-torus，$(\omega_m, \omega_n) \simeq_p a$当且仅当$(m, n) = (1, 0)$。环$s \mapsto (\omega_1(s), \omega_1(2s(1 - s)))$的第二个坐标的提升为$2s(1 - s)$，它的起点和终点都在$0$，所以其次数为$0$。第一个坐标的次数为$1$，因此该环与$a$路径同伦。$a \cdot b \cdot \bar{b}$的类为$(1, 0) + (0, 1) - (0, 1) = (1, 0)$。
:::

::: solution exr:fgrp-punctured-plane
从椭圆到单位圆的直线同伦$(1 - t)\gamma(s) + t \omega_1(s) = ((3 - 2t) \cos 2\pi s, \sin 2\pi s)$从不经过$0$。对归一化后的环应用@lem:fgrp-degree-homotopy，椭圆的次数为$1$。环$\gamma - (5, 0)$的第一个坐标为$3 \cos 2\pi s - 5 \le -2$，所以它位于左半平面；在那里辐角有连续的取值分支，取值在$(\tfrac{\pi}{2}, \tfrac{3\pi}{2})$中。提升始终停留在一个长度为$\tfrac12$的区间内，所以次数为$0$。对于最后的结论，径向收缩$r(x) = x / |x|$由@prop:htpy-punctured-space和@thm:fgrp-homotopy-invariance诱导出同构$\pi_1(\mathbb{R}^2 \setminus \{ 0 \}, (1, 0)) \to \pi_1(S^1, (1, 0))$。绕$0$的次数为$\deg \circ \, r_*$，由@thm:fgrp-circle知它是到$\mathbb{Z}$的同构。所以两个环同类的充要条件是次数相同。
:::

::: solution exr:fgrp-lean-circle
Mathlib 将该定理证明为`AddCircle.windingNumberIso`，对满足`p > 0`的每个圆`AddCircle p`。条件`0 < p`作为`Fact`的实例传入，这部分由我们提供。同构是一个函数而不是一个证明，所以该陈述用`Nonempty`把它包起来。

```lean
import Mathlib.Topology.Covering.FundamentalGroupCircle

example (x : AddCircle (1 : ℝ)) :
    Nonempty (FundamentalGroup (AddCircle (1 : ℝ)) x ≃* Multiplicative ℤ) := by
  have : Fact ((0 : ℝ) < 1) := ⟨one_pos⟩
  exact ⟨AddCircle.windingNumberIso x⟩
```

Mathlib 的绕数是`AddCircle.windingNumber`，且`AddCircle.windingNumber_zsmulLoop`指出，绕$n$圈的环的绕数为$n$，正如$\deg \omega_n = n$所示。
:::

::: solution exr:fgrp-basepoint-iso
对$x_0$处的环$f$，有$\beta_{h \cdot k}[f] = [\overline{h \cdot k} \cdot f \cdot h \cdot k]$。$h \cdot k$的反向为$\bar{k} \cdot \bar{h}$，直接检验公式即可看出。所以$\beta_{h \cdot k}[f] = [\bar{k} \cdot (\bar{h} \cdot f \cdot h) \cdot k] = \beta_k \beta_h [f]$，其中利用@prop:fgrp-path-laws的第1部分移动括号，这给出一个由重新参数化得到的路径同伦。若$h$是满足$h \simeq_p c_{x_0}$的环，则由@lem:fgrp-product-classes得$\bar{h} \cdot f \cdot h \simeq_p c_{x_0} \cdot f \cdot c_{x_0}$，再由@prop:fgrp-path-laws的第2部分，这等于$\simeq_p f$。又由第3部分得$h \cdot \bar{h} \simeq_p c_{x_0}$，所以$\beta_{\bar{h}} \beta_h = \beta_{h \cdot \bar{h}} = \mathrm{id}$，同理$\beta_h \beta_{\bar{h}} = \beta_{\bar{h} \cdot h} = \mathrm{id}$。
:::

::: solution exr:fgrp-product-group
该映射是良定义的：从$\gamma$到$\gamma'$的路径同伦$F$给出路径同伦$\mathrm{pr}_X \circ F$和$\mathrm{pr}_Y \circ F$。它是同态，因为由@eq:fgrp-product，作为映射有$\mathrm{pr}_X \circ (\gamma \cdot \delta) = (\mathrm{pr}_X \circ \gamma) \cdot (\mathrm{pr}_X \circ \delta)$，对$\mathrm{pr}_Y$也一样。对于$x_0$处的环$\alpha$和$y_0$处的环$\beta$，由@thm:spq-product-universal知环$s \mapsto (\alpha(s), \beta(s))$连续，并且它映到$([\alpha], [\beta])$。所以该映射是满射。设$\gamma = (\alpha, \beta)$映到$(1, 1)$，并有从$\alpha$到$c_{x_0}$的路径同伦$H$和从$\beta$到$c_{y_0}$的路径同伦$G$。则由@thm:spq-product-universal知$(s, t) \mapsto (H(s, t), G(s, t))$连续。它在$t = 0$处为$\gamma$，在$t = 1$处为常值；它在$s = 0$处为$(x_0, y_0)$，在$s = 1$处也是如此。所以$[\gamma] = 1$，核是平凡的。由归纳法得$\pi_1((S^1)^n) \cong \mathbb{Z}^n$。其次，由@prop:fgrp-sphere得$\pi_1(S^1 \times S^2) \cong \mathbb{Z} \times \{ 1 \} \cong \mathbb{Z}$，且$\pi_1(S^1 \times D^2) \cong \mathbb{Z}$和$\pi_1(S^1 \times I) \cong \mathbb{Z}$，因为$D^2$和$I$是凸的。这些空间都不是单连通的。
:::

::: solution exr:fgrp-abelian-basepoint
由@thm:fgrp-basepoint后面的公式，在$\gamma = [\bar{h} \cdot h'] \in \pi_1(X, x_1)$下$\beta_{h'}[f] = \gamma^{-1} \beta_h[f] \gamma$成立。若该群是阿贝尔群，则$\beta_{h'} = \beta_h$，因为$\pi_1(X, x_1) \cong \pi_1(X, x_0)$也是阿贝尔的。反之，取$x_1 = x_0$、令$h = c_{x_0}$，并取$h'$为$x_0$处的任意环。则$\beta_h$是恒等映射，且$\beta_{h'}$是用$[h']$作共轭。若对所有$h'$二者都相同，则每个元素与每个$[h']$交换，因此该群是阿贝尔群。
:::

::: solution exr:fgrp-topological-group
乘积$f \ast g$是连续的，因为它是乘法$G \times G \to G$与$(f, g)$的复合。若$F$和$G'$分别是从$f$到$f_1$以及从$g$到$g_1$的路径同伦，则$F \ast G'$是从$f \ast g$到$f_1 \ast g_1$的路径同伦，因为$e e = e$。现在，$(f \cdot c_e) \ast (c_e \cdot g)$在$[0, \tfrac12]$上是$f(2s) e = f(2s)$，在$[\tfrac12, 1]$上是$e \, g(2s - 1)$，即$f \cdot g$。由于$f \cdot c_e \simeq_p f$和$c_e \cdot g \simeq_p g$，得到$f \cdot g \simeq_p f \ast g$。同样地，$(c_e \cdot f) \ast (g \cdot c_e) = g \cdot f$也成立，因此$g \cdot f \simeq_p f \ast g$也成立。于是$[f][g] = [g][f]$。对于$S^1 \subseteq \mathbb{C}$，这与$\pi_1(S^1) \cong \mathbb{Z}$一致；而对于环面$S^1 \times S^1$，它在每个因子上的乘积下构成一个拓扑群，具有$\mathbb{Z}^2$。
:::

::: solution exr:fgrp-simply-connected-paths
设$X$是单连通的，并设$f$和$g$是从$x_0$到$x_1$的路径。则$f \cdot \bar{g}$是以$x_0$为基点的环路，因此$f \cdot \bar{g} \simeq_p c_{x_0}$。由@prop:fgrp-path-laws得$f \simeq_p f \cdot \bar{g} \cdot g \simeq_p c_{x_0} \cdot g \simeq_p g$。反之，若任意两端相同的两条路径都路径同伦，则每个以$x_0$为基点的环路都与$c_{x_0}$路径同伦，且$X$按假设是路径连通的。
:::

::: solution exr:fgrp-mobius-boundary
在@ex:htpy-mobius的模型中，边$y = 1$从$(0, 1)$到$(1, 1)$，并被粘合到$(0, -1)$。边$y = -1$从$(0, -1)$到$(1, -1)$，并被粘合到$(0, 1)$。令$g(s, 1) = e^{\pi i s}$和$g(s, -1) = -e^{\pi i s}$。这符合粘合关系，因为$g(0, 1) = 1 = g(1, -1)$和$g(0, -1) = -1 = g(1, 1)$。因此得到一个连续双射$E \to S^1$（@thm:spq-quotient-universal），它从紧致空间映到豪斯多夫空间，且由@thm:tcpt-homeomorphism得$E \cong S^1$。令$e$先沿边$y = 1$走，再沿边$y = -1$走：在$[0, \tfrac12]$上为$e(s) = (2s, 1)$，在$[\tfrac12, 1]$上为$e(s) = (2s - 1, -1)$。于是$g \circ e = \omega_1$，所以$[e]$生成$\pi_1(E) \cong \mathbb{Z}$。

@ex:htpy-mobius的同伦$H$使$e$在环路$H_t \circ e$中移动，这些环路沿高度$1 - t$和$-(1 - t)$绕行。在$t = 1$处，该环路沿$C$同方向绕行两次。由@thm:fgrp-homotopy-invariance的第1部分，$e$在$\pi_1(M)$中的同伦类是这个环路同伦类的共轭。由于$\pi_1(M) \cong \pi_1(C) \cong \mathbb{Z}$是阿贝尔群，这个共轭就是它本身，即为生成元的$2$倍。所以包含映射$i \colon E \to M$诱导出乘以$\pm 2$的映射。若存在收缩$\rho \colon M \to E$，则会得到$\rho_* i_* = \mathrm{id}$在$\mathbb{Z}$上成立，从而$2 \rho_*(1) = \pm 1$，而它在$\mathbb{Z}$中无解。
:::

::: solution exr:fgrp-compute-polygons
这个包的测试得到以下结果。

| 多边形 | 次数 | 角度和 | 上 | 下 |
| --- | --- | --- | --- | --- |
| 正方形，顺时针 | $-1$ | $-2\pi$ | $0$ | $1$ |
| 五角星 | $2$ | $4\pi$ | $2$ | $0$ |
| 顶点在$(1, 0)$的五角星 | $2$ | $4\pi$ | $2$ | $0$ |
| $\omega_3$, $12$个顶点 | $3$ | $6\pi$ | $3$ | $0$ |
| $\omega_{-2}$, $9$个顶点 | $-2$ | $-4\pi$ | $0$ | $2$ |
| $0$的平方 | $0$ | $0$ | $1$ | $1$ |

$\omega_n$这个多边形的顶点在角度$2\pi k n / m$处。每一步都是把角度$2\pi n / m$约化到$(-\pi, \pi]$中。若$m > 2|n|$，则$|2\pi n / m| < \pi$，没有发生约化，总和为$2\pi n$。若$m = 2|n|$，该步为$\pi$，每条边经过$0$；包对$\omega_2$报告了这一点，它有$4$个顶点。若$m < 2|n|$，该步为$2\pi n / m - 2\pi j$，其中$j \ne 0$，次数是$n - j m \ne n$。对于$\omega_2$且$3$个顶点的情形，包求出次数为$-1$。
:::

::: solution exr:fgrp-homotopy-lifting
正方形是紧致的，所以$F$是一致连续的，且$\delta$存在。对于$z \in I \times I$，点$z_k$位于从$(0, 0)$到$z$的线段上，这条线段在凸正方形内，且$|z_{k+1} - z_k| = |z| / N \le \sqrt{2} / N < \delta$。所以$|F(z_{k+1}) - F(z_k)| < 2$，且$F(z_{k+1}) \ne -F(z_k)$。函数$\sigma(u, v)$在$v \ne -u$处连续，因为$\operatorname{atan2}$在半直线$\{ (x, 0) : x \le 0 \}$之外连续。所以每一项以及$\tilde{F}$都在$z$中连续。单位向量$F(z_{k+1})$是把$F(z_k)$旋转角度$\sigma(F(z_k), F(z_{k+1}))$得到的。所以$F(z)$是把$F(0, 0) = p(\tilde{x}_0)$旋转角度之和得到的，这个和是$p(\tilde{F}(z))$。最后，$\tilde{F}(0, 0) = \tilde{x}_0$，因为此时所有$z_k$都是$(0, 0)$，且每个$\sigma$都是$0$。
:::

::: solution exr:fgrp-borsuk-ulam
1. 设$\tilde{f}$是$h \circ \omega_1$的一个提升。对于$s \in [0, \frac12]$，$p(\tilde{f}(s + \frac12)) = h(-\omega_1(s)) = h(\omega_1(s)) = p(\tilde{f}(s))$。所以$\tilde{f}(s + \frac12) - \tilde{f}(s)$是$[0, \frac12]$上的连续整值函数，是常数$k$，如@lem:fgrp-unique-lift的证明所示。则$\deg h = (\tilde{f}(1) - \tilde{f}(\frac12)) + (\tilde{f}(\frac12) - \tilde{f}(0)) = 2k$。用复数表示的映射$z \mapsto z^2$是偶函数，其次数为$2$（@exr:fgrp-power-degree）。
2. 投影$(x_1, x_2, x_3) \mapsto (x_1, x_2)$是从闭上半球面到$D^2$的连续双射，其连续逆映射为$(x_1, x_2) \mapsto (x_1, x_2, \sqrt{1 - x_1^2 - x_2^2})$。所以$g$与该逆映射的复合是映射$D^2 \to S^1$，它在$S^1$上与$h$一致。因此$h$延拓为$D^2$，并由@prop:htpy-nullhomotopic-extends是零伦的。从$h$到常值映射的同伦$H$给出映射$(s, t) \mapsto H(\omega_1(s), t)$，它满足@lem:fgrp-degree-homotopy。所以$\deg h = 0$，这是偶数。
3. 距离$d(x, F)$要求$F \ne \emptyset$。如果$F_1$和$F_2$都为空，则$F_3 = S^2$，且它包含每一对$x$、$-x$。如果其中一个为空，就用另一个代替它。这三个集合仍然覆盖$S^2$，且其中一个新集合里的对跖点对，也落在原来的某个集合中。因此设$F_1$和$F_2$非空，并设$f(x) = (d(x, F_1), d(x, F_2))$，这是一个连续映射$S^2 \to \mathbb{R}^2$。由@thm:fgrp-borsuk-ulam-two存在$x$满足$f(x) = f(-x)$。若$d(x, F_1) = 0$，则$x \in F_1$，因为$F_1$是闭集，并且$d(-x, F_1) = 0$，所以$-x \in F_1$。对$F_2$同样成立。否则，$x$和$-x$都不属于$F_1 \cup F_2$，所以两者都属于$F_3$。
:::

::: solution exr:fgrp-sphere
对于$n \ge 1$，$\mathbb{R}^{n+1} \setminus \{ 0 \}$是路径连通的：若$x$与$y$之间的线段不经过$0$，就沿该线段连接它们；否则，就通过$x$与$y$所定直线外的一点连接它们，如@ex:mcon-line-plane所示。映射$x \mapsto x / |x|$把它映到$S^n$上，所以$S^n$是路径连通的。

设$f$是$x_0$处的环路。开半球$U_v = \{ x \in S^n : x \cdot v > 0 \}$和$v \in S^n$覆盖$S^n$。由@thm:cpt-lebesgue-number存在$0 = s_0 < s_1 < \dots < s_m = 1$，使得每个$f([s_{j-1}, s_j])$都位于一个半球$U_{v_j}$中。中心投影$c(x) = x / (x \cdot v_j)$在$U_{v_j}$上连续，取值为平面$L = \{ y : y \cdot v_j = 1 \}$中的点。它的逆是$y \mapsto y / |y|$，所以它是到$L$的同胚。它把$U_{v_j}$中的大圆弧，即$U_{v_j}$与过$0$的平面的交，映成$L$中的线段。设$g_j$是从$f(s_{j-1})$到$f(s_j)$的弧；它在$c$下的像是其两端像之间的线段。$f$限制在$[s_{j-1}, s_j]$上，沿$I$走，在$U_{v_j}$中与$g_j$路径同伦，因为$c$把凸集$L$中的直线同伦映回$U_{v_j}$。所以在重参数化意义下（@lem:fgrp-reparametrize），有$f \simeq_p g_1 \cdot g_2 \cdots g_m$。

每个大圆都是$S^n \cap V$，其中$V$是$2$维平面。对$n \ge 2$，有$V \ne \mathbb{R}^{n+1}$，所以$S^n \cap V$在$S^n$中闭且内部为空：对$V$的每一点，$S^n$中都有不在$V$上的点任意接近它。内部为空的有限个闭集之并也有空内部，所以它不是$S^n$的全部。设$N$是新圈外的一点。则圈位于$S^n \setminus \{ N \}$中，由$N$的球极投影（@prop:tcpt-sphere的证明，先经旋转把$N$移到北极），它同胚于$\mathbb{R}^n$。由@ex:fgrp-convex，圈在那里与$c_{x_0}$道路同伦，因而在$S^n$中也如此。
:::

::: solution exr:fgrp-no-fixed-point
令$H(z, t) = ((1 - t) g(z) - t z) / |(1 - t) g(z) - t z|$。分母从不为$0$。若$(1 - t) g(z) = t z$，则取长度得$1 - t = t$，所以$t = \tfrac12$且$g(z) = z$，已被排除。所以$H$是从$g$到$z \mapsto -z$的同伦，它把$g(z)$沿从$g(z)$到$-z$的较短弧移动，并避开$z$。对跖映射是$I$上的$\omega_1(s + \tfrac12)$，其提升为$s + \tfrac12$，所以其度数为$1$。由@lem:fgrp-degree-homotopy，$\deg g = 1$。所以次数不同于$1$的映射一定有不动点。
:::

::: solution exr:fgrp-poincare
设$\gamma$是$\mathbb{C} \setminus \{ 0 \}$中$1$处的环路，记作$\gamma = |\gamma| e^{2\pi i \tilde{u}}$，其中$\tilde{u}$是$\gamma / |\gamma|$在$\tilde{u}(0) = 0$下的提升。函数$L(s) = \log|\gamma(s)| + 2\pi i \tilde{u}(s)$连续，满足$e^{L(s)} = \gamma(s)$，且起点为$0$。因此它是$\log z$沿$\gamma$的延拓，终点为$L(1) = 2\pi i \tilde{u}(1) = 2\pi i \deg \gamma$。同样，$\sqrt{\gamma(s)}$延拓为$e^{L(s)/2}$，终点为$e^{\pi i \deg \gamma} = (-1)^{\deg \gamma}$。映射$[\gamma] \mapsto \deg \gamma$和$[\gamma] \mapsto (-1)^{\deg \gamma}$是到$\mathbb{Z}$和$\{ \pm 1 \}$上的同态。一般而言，如@fig:fgrp-lifting-square所示，一个路径同伦可分成小方块，在每个小方块上延拓所得的值不变。因此这些值的变化只依赖于环路的同伦类，并且保持乘积。这给出了从$\pi_1$到庞加莱变化群的同态，且是满射，因此该群是$\pi_1$的商群。
:::

::: solution exr:fgrp-borsuk-antipodes
顶点位于$0$的正四面体，从$0$处看，各顶点两两成$\arccos(-\tfrac13)$角。从$0$处看，每个面都位于面心$v$的$\arccos(\tfrac13) < \tfrac{\pi}{2}$角范围内。因此它的投影位于开半球$\{ x : x \cdot v > 0 \}$内，而开半球不含任何一对对径点。四个投影面都是闭集，并覆盖$S^2$，所以四个闭集不足以迫使出现一对对径点。对于最后一个论断，由@thm:fgrp-borsuk-ulam-two可得$x$且$f(x) = f(-x) = -f(x)$，从而$f(x) = 0$。
:::
