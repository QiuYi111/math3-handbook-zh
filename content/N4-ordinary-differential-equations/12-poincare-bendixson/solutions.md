---
title: 答案与解法
---

## 自我检测

::: answer chk:pbt-cycles
1. 圆$r = 1$和$r = 2$，其中$r' = 0$。对于$0 < r < 1$，有$r' < 0$；对于$1 < r < 2$，有$r' > 0$；而对于$r > 2$，又有$r' < 0$。因此，解在$r = 1$两侧远离，表现为排斥；在$r = 2$两侧趋近，表现为吸引。
2. 如果$\mathbf{x}(t)$是周期解，则对于每一个$c > 0$，$c \, \mathbf{x}(t)$也是周期解。因此，每一个周期轨道的邻域内都包含其他周期轨道，而这些周期轨道都不是极限环。
3. $E = \frac12 (x^2 + y^2)$有$E' = \mu (1 - x^2) y^2$，这是$1 \cdot (1 - 4) \cdot 1 = -3$在$(2, 1)$处的情况。能量减小。
:::

::: answer chk:pbt-limit-sets
1. 解是$(\cos t, \sin t)$，所以$\omega(\boldsymbol{\xi})$就是单位圆。
2. 每个解$(x_0 e^{-t}, y_0 e^{t})$对所有$t \ge 0$都存在。若$y_0 \ne 0$，它离开每个有界集，且$\omega(\boldsymbol{\xi})$为空。若$y_0 = 0$，它趋于$\mathbf{0}$，且$\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$。
3. 不对。解则位于一个紧集内，且由@thm:pbt-limit-set可知其极限集是连通的，而两点构成的集合并非连通的。
:::

::: answer chk:pbt-theorem
1. 它的极限集包含平衡点：正方形的四个角都在其中。
2. 一个周期轨道。该轨道的闭包是平面上的一个紧集，因此@thm:pbt-poincare-bendixson适用，且平衡点不可能位于极限集中。
3. 解$(1 + t, 0)$不在任何紧集内，其$\omega$-极限集为空。
:::

::: answer chk:pbt-transversals
1. 对于第一个系统$\mathbf{f}(s, 0) = (0, -s)$，它在闭合线段的末端$s = 0$处等于$\mathbf{0}$，因此它不是截线。线段$\{ (s, 0) : a < s < 2 \}$满足$a > 0$，是一条截线。对于$x' = x$和$y' = y$，场$(s, 0)$与线段平行，所以它不是截线。
2. 经过平衡点时，$\mathbf{f} = \mathbf{0}$，且对每个$\mathbf{n}$都有$\mathbf{n} \cdot \mathbf{f} = 0$。经过其他每一点都有一条截线，如@def:pbt-transversal后所示。
3. 若$\mathbf{x}(t^*) = \mathbf{x}(\sigma)$，其中$\sigma \in [t_1, t_2]$，则由唯一性得$\mathbf{x}(t^* - r) = \mathbf{x}(\sigma - r)$。当$r > 0$很小时，只要$\sigma = t_1$不成立，该点就在弧上；而由$t^*$的选取，它不在$C$上。因此，解再次到达弧上的唯一点是$\mathbf{q}_1$，它也位于线段上。
:::

::: answer chk:pbt-trapping
1. 在圆$r = 2$上，$r' = 2(1 - 4) < 0$，所以场矢量严格指向圆盘内部，由@lem:pbt-boundary知它是一个捕获区域。它唯一的平衡点是$\mathbf{0}$，其雅可比矩阵为$\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$，迹为$2$，行列式为$2$，所以它排斥。假设成立，定理得出单位圆。
2. 环域内没有平衡点，因此其中任何解的极限集都不包含平衡点。
3. $dE/dt = -x F(x) = -2 \cdot \big( \frac83 - 2 \big) = -\frac43$。能量减少。
:::

::: answer chk:pbt-poincare-map
1. 每转一圈，距离约乘以$0.2$。由于$0.2^k = 10^{-6}$对$k = 6 / \log_{10} 5 \approx 8.6$成立，大约需要$9$圈。
2. $J \nabla H = (H_y, -H_x)$的散度是$H_{yx} - H_{xy} = 0$，所以积分等于$0$，且$P'(0) = 1$。这与这类系统存在闭轨道族相符。
3. $(3 - 2\ln 2) \cdot 5 = 8.07$，它在$11.61$以下时为$3.54$。修正项$7.014 \cdot 5^{-1/3} = 4.10$使它变为$12.17$。
:::

::: answer chk:pbt-next
1. 当$a = 2/3$时，只要$t$和$\frac23 t$都是整数，解就回到起点，首次回到是在$t = 3$。所以每条轨道都是周期轨道，周期为$3$，而$\omega(\boldsymbol{\xi})$是$\boldsymbol{\xi}$的轨道。
2. @thm:pbt-monotone中用到乔丹曲线定理的那一步。环面上的闭合曲线不一定把环面分开，所以解回到截线时可以在先前交点的任一侧。
3. 受迫摆不是自治系统。若把它看成自治系统，就要把时间作为第三个变量，而在三维空间中，该定理不成立。
:::

## 练习题

::: solution exr:pbt-polar-cycle
在$r' = 0$处半径不变，所以周期轨道是圆$r = 1$、$r = 2$和$r = 3$。$r'$的符号在$(0, 1)$上为正，在$(1, 2)$上为负，在$(2, 3)$上为正，在$(3, \infty)$上为负。所以解从两侧趋近$r = 1$和$r = 3$，这两个环吸引；解从两侧远离$r = 2$，这个环排斥。对$|\boldsymbol{\xi}| = \frac52$，半径增大到$3$，所以$\omega(\boldsymbol{\xi})$是圆$r = 3$。沿时间反向，半径减小到$2$，所以$\alpha(\boldsymbol{\xi})$是圆$r = 2$。
:::

::: solution exr:pbt-linear-omega
所有解对所有$t$都存在。$\mathbf{0}$的每个极限集都是$\{ \mathbf{0} \}$；设$\boldsymbol{\xi} = (x_0, y_0) \ne \mathbf{0}$。

1. 解$(x_0 e^{-t}, y_0 e^{-2t})$趋于$\mathbf{0}$，所以$\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$。当$t \to -\infty$时，它离开每个有界集，所以$\alpha(\boldsymbol{\xi})$为空。
2. 轨道是半径为$|\boldsymbol{\xi}|$的圆，运行周期为$2\pi$，而$\omega(\boldsymbol{\xi}) = \alpha(\boldsymbol{\xi})$就是这个圆。
3. 解为$(x_0 e^{t}, y_0 e^{-t})$。$\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$若$x_0 = 0$，否则为空。$\alpha(\boldsymbol{\xi}) = \{ \mathbf{0} \}$若$y_0 = 0$，否则为空。
4. 在极坐标中，$r' = -r$，$\theta' = 1$，所以$r = r_0 e^{-t}$。因此$\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$，且$\alpha(\boldsymbol{\xi})$为空。
:::

::: solution exr:pbt-is-transversal
1. 由$\mathbf{v} = (1, 0)$和$\mathbf{n} = (0, 1)$得$\mathbf{n} \cdot \mathbf{f}(s, 1) = -s - 1$。它在$[-c, c]$上没有零点当且仅当$c < 1$。因此该线段是$0 < c < 1$的截线。
2. 这里$\mathbf{n} \cdot \mathbf{f}(s, 0) = -\sin s$。第一条线段的闭包包含平衡点$(0, 0)$，所以它不是截线。在$[\frac12, 1]$上，$\sin s > 0$，所以第二条是截线。
3. $\mathbf{f}(s, 0) = (0, -s)$。在线段$[a, b]$上，若$0 < a$，则它处处不与$(1, 0)$平行；而取$\mathbf{n} = (0, -1)$时，有$\mathbf{n} \cdot \mathbf{f} = s > 0$。所以轨道从$y > 0$穿到$y < 0$，方向向下，并绕$\mathbf{0}$顺时针运行。
:::

::: solution exr:pbt-annulus
1. $r r' = x x' + y y' = x^2 + y^2 - (x^2 + y^2)(x^2 + 2y^2) = r^2 - r^4 (1 + \sin^2 \theta)$，以及$r^2 \theta' = x y' - y x' = x^2 + y^2$，因为三次项相互抵消：$-x y (x^2 + 2y^2) + y x (x^2 + 2y^2) = 0$。
2. 由于$1 \le 1 + \sin^2 \theta \le 2$，在圆$r = \frac12$上我们有$r' \ge \frac12 (1 - \frac12) > 0$，在圆$r = 2$上我们有$r' \le 2 (1 - 4) < 0$。因此场点严格指向$K = \{ \frac12 \le r \le 2 \}$，这是由@lem:pbt-boundary构成的捕获区域。由于$\theta' = 1$，$K$没有平衡点。由@thm:pbt-poincare-bendixson可知，$\omega(\boldsymbol{\xi})$是每一个$\boldsymbol{\xi} \in K$的周期轨道。
3. 在周期轨道上$r$最小的点处，$r' = 0$，因此$r^2 (1 + \sin^2 \theta) = 1$和$r = (1 + \sin^2 \theta)^{-1/2} \ge 1/\sqrt2$。在$r$最大的点处，也$r' = 0$，且$r \le 1$。所以该轨道位于$1/\sqrt2 \le r \le 1$。
:::

::: solution exr:pbt-polar-map
1. 径向方程是 logistic 型，其解为$r(t) = \big( 1 + (r_0^{-1} - 1) e^{-t} \big)^{-1}$。因为$\theta' = 1$，返回时间为$2\pi$，且
$$ P(r_0) = \big( 1 + (r_0^{-1} - 1) e^{-2\pi} \big)^{-1} . $$
2. 分母在$r_0$中减小，所以$P$增大。$P(r_0) = r_0$表示$(r_0^{-1} - 1)(1 - e^{-2\pi}) = 0$，因此$r_0 = 1$。导数是$P'(r_0) = e^{-2\pi} r_0^{-2} \big( 1 + (r_0^{-1} - 1) e^{-2\pi} \big)^{-2}$，它在$r_0 = 1$处为$e^{-2\pi}$。
3. 用$\partial r / \partial x = x/r$，散度是$2(1 - r) - x^2/r - y^2/r = 2 - 3r$，在单位圆上为$-1$。@eq:pbt-multiplier得出$P'(1) = e^{-2\pi}$。
:::

::: solution exr:pbt-multiplier
1. $r' = r h(r)$的流对$r_0$的导数沿解满足线性方程$u' = \big( h(r) + r h'(r) \big) u$，$u(0) = 1$。在$r = \rho$处系数为$\rho h'(\rho)$，返回时间为$2\pi$，所以$P'(\rho) = e^{2\pi \rho h'(\rho)}$。
2. 场是$x' = x h(r) - y$，$y' = y h(r) + x$。散度为$2h(r) + x h'(r) \frac{x}{r} + y h'(r) \frac{y}{r} = 2h(r) + r h'(r)$。在$r = \rho$上它等于$\rho h'(\rho)$，在一个周期$2\pi$上的积分给出第一部分。
3. $h(r) = (1 - r^2)(r^2 - 4)$有$h'(r) = -2r(r^2 - 4) + 2r(1 - r^2)$，所以$h'(1) = 6$，$h'(2) = -12$。乘数对$r = 1$是$e^{12\pi}$，它排斥；对$r = 2$是$e^{-48\pi}$，它吸引。
:::

::: solution exr:pbt-connected
用$\nabla H = \big( -\frac{2x}{1 + y^2}, -\frac{2y (1 - x^2)}{(1 + y^2)^2} \big)$表示$\mathbf{f} = J \nabla H - \varepsilon H \nabla H$。

1. 在直线$x = 1$上，有$H = 0$和$H_y = 0$，因此$\mathbf{f} = (H_y, -H_x) = (0, \frac{2}{1 + y^2})$。函数$(1, y(t))$在$y + y^3/3 = 2t + c$下是一个解，且$y$遍历所有$\mathbb{R}$，所以这条直线是一个轨道。直线$x = -1$是向下运行的一个轨道。任何起点在$S$的解都无法到达这些直线，否则它就会属于这些轨道，因此$S$是不变集。
2. $\frac{d}{dt} H = \nabla H \cdot J \nabla H - \varepsilon H \lVert \nabla H \rVert^2 = -\varepsilon H \lVert \nabla H \rVert^2$。向量$J \nabla H$和$\nabla H$正交且长度相同，所以$\mathbf{f} = \mathbf{0}$只在$\nabla H = \mathbf{0}$处成立。在$S$中，这意味着$x = 0$和$y = 0$。
3. 在$S$中，$0 < H < 1$除了在$\mathbf{0}$处外，有$H = 1$。沿解$H$递减，因此它有一个极限$h \le H(\boldsymbol{\xi}) < 1$。若$\mathbf{q} \in \omega(\boldsymbol{\xi}) \cap S$，则$H = h$在整个轨道$\mathbf{q}$上成立，而该轨道位于$\omega(\boldsymbol{\xi})$内，由不变性可知。所以$\frac{d}{dt} H = 0$处，$\nabla H(\mathbf{q}) = \mathbf{0}$，且$\mathbf{q} = \mathbf{0}$，这与$H(\mathbf{0}) = 1 > h$矛盾。
4. 由第3部分可知，$\omega(\boldsymbol{\xi})$位于$\bar S \setminus S$之中，即两条直线的并集。若解在后期时间逐渐趋近于某点$(1, y_0)$，则该点位于其中。这些环状结构在某些区间内会接近直线$x = 1$，且这些区间的长度趋向于无限大的$|y|$，因此对任意$y_0$都成立，同样地也适用于$x = -1$。极限集合不连通，但解无界，故@thm:pbt-limit-set不适用。
:::

::: solution exr:pbt-torus
1. 若$\{ j a \} = \{ k a \}$且$j < k$，则$(k - j) a$是整数，$a$是有理数。
2. $N + 1$个数$\{ k a \}$、$0 \le k \le N$位于$[\frac{i}{N}, \frac{i + 1}{N})$中的$N$个区间里，所以其中有两个数$\{ j a \}$和$\{ k a \}$（$j < k$）落在同一个区间内。令$m = k - j \ge 1$。那么$\{ m a \}$等于$\{ k a \} - \{ j a \}$或$1 + \{ k a \} - \{ j a \}$，因此它落在$[0, \frac1N)$或$(1 - \frac1N, 1)$中。由第1部分可知，它不是$0$。
3. 设$\delta = \{ m a \} \in (0, \frac1N)$。数$\{ i m a \} = i \delta$、$0 \le i < 1/\delta$以步长$\delta$遍历$[0, 1)$，所以每个长度为$\frac1N$的区间都包含其中一个数。若$\{ m a \} = 1 - \delta$，则数$\{ i m a \} = 1 - i \delta$也有同样的性质。由于$N$是任意的，该集合是稠密的。满足$k \ge K$的数$\{ k a \}$就是模$1$意义下的数$\{ K a \} + \{ k a \}$，它们是同一集合旋转后的结果，所以也是稠密的。现在设$(u, v)$是环面上的一个点，并设$\boldsymbol{\xi} = (\theta_1, \theta_2)$。取$\tau \in [0, 1)$，使$\theta_1 + \tau \equiv u$成立。在时刻$t = \tau + k$，解位于$(u, \theta_2 + \tau a + k a)$；并且对无穷多个$k$，第二个坐标在模$1$意义下任意接近$v$。所以$(u, v) \in \omega(\boldsymbol{\xi})$。
:::

::: solution exr:pbt-glycolysis-corners
1. 在边$x = x_c$上，导数$x' = -x_c + y (a + x_c^2)$只在顶部的$(x_c, y_c)$处为零，且$y_c = x_c / (a + x_c^2)$。在三条边上，$x' = a y$、$y' = -x^2 b/a$、$(x + y)' = b - x$分别只在$(0, 0)$、$(0, b/a)$、$(b, b/a)$处为零。在底边，$y' = b > 0$。
2. 在$(0, 0)$处，场是$(0, b)$，且$x'' = -x' + a y' + 2 x x' y + x^2 y' = a b > 0$在那里。所以$y \approx b t$和$x \approx \frac12 a b t^2$，位于$K$内。在$(0, b/a)$处，$x' = b > 0$和$y' = 0$。对$y' = b - a y - x^2 y$求导得到$y'' = -a y' - 2 x x' y - x^2 y' = 0$和$y''' = -a y'' - 2 x'^2 y - 4 x x' y' - 2 x x'' y - x^2 y'' = -2 b^2 \cdot \frac{b}{a} < 0$。因此$y(t) = \frac{b}{a} - \frac{b^3}{3a} t^3 + O(t^4)$低于上界而$x$增长，位于$K$内。在$(b, b/a)$处，场是$\frac{b^3}{a} (1, -1)$，沿斜边方向，且$(x + y)'' = -x' < 0$，所以$x + y$低于$b + b/a$，而$x$超过$b$，且$y$低于$b/a$。在$(x_c, y_c)$处，$x' = 0$和$y' = b - y_c (a + x_c^2) = b - x_c < 0$。然后$x'' = -x' + y' (a + x^2) + 2 x x' y = (b - x_c)(a + x_c^2) < 0$，所以$x$低于$x_c$，且$y$低于$y_c$伴随$(x + y)' < 0$。每种情形下，解在小$t > 0$时仍处于$K$内，且@lem:pbt-boundary成立。
3. 该点满足$x + x / (a + x^2) = b + b/a = 8.1$。在$x = 7.9$处左边是$8.0264 < 8.1$，在$x = 8$处是$8.1248 > 8.1$。二分法得到$x_c = 7.9748$和$y_c = 0.1252$。
:::

::: solution exr:pbt-compute
取@alg:pbt-poincare-map在正$x$轴上，步长$h$从$0.004$用于$\mu \le 1$，降到$0.0005$用于$\mu = 10$，并在$P(s) - s$上使用割线法：

| $\mu$ | $s^*$ | $T$ | $(3 - 2\ln 2)\mu$ | $\int_0^T \operatorname{div} \mathbf{f}$ |
|---|---|---|---|---|
| $0.1$ | $2.0001$ | $6.2871$ | $0.161$ | $-0.629$ |
| $0.5$ | $2.0025$ | $6.3807$ | $0.807$ | $-3.240$ |
| $1$ | $2.0086$ | $6.6633$ | $1.614$ | $-7.059$ |
| $2$ | $2.0199$ | $7.6299$ | $3.227$ | $-18.18$ |
| $5$ | $2.0215$ | $11.612$ | $8.069$ | $-85.45$ |
| $10$ | $2.0143$ | $19.078$ | $16.137$ | $-311.8$ |

1. 对于小的$\mu$，周期接近$2\pi = 6.2832$；对于大的$\mu$，它缓慢地趋近于$(3 - 2\ln 2)\mu$：在$\mu = 10$处，主项误差为$2.94$，或$15\%$。
2. $x$的最大值在$x' = y = 0$处取得，因此为$s^*$；由对称性，最大的$|x|$也是$s^*$。对所有这些$\mu$，它始终与$2$相差不超过$0.022$。
3. 当$\mu \le 2$时，用$\delta = 10^{-3}$对$P$作中心差分，可得到与积分算出的数值在前三位数字上相同的结果。当$\mu = 5$或$\mu = 10$时，乘数$e^{-85}$或$e^{-312}$远低于$P$的舍入误差，差商只会得到舍入噪声；只有积分能给出乘数。
:::

::: solution exr:pbt-lean
径向场在$r = 1$处为零，`norm_num`验证了这一点。常数的导数是$0$，即`hasDerivAt_const`；用第一个定理改写目标式，就完成了第二部分。对于极限集，`mem_omegaLimit_iff_frequently`指出：当$\mathbf{p}$的每个邻域$n$对任意大的$t$都与$\varphi_t(\{ \mathbf{p} \})$相交时，$\mathbf{p}$包含在`omegaLimit atTop ϕ {p}`中。这里对每个$t$，$\varphi_t(\mathbf{p}) = \mathbf{p} \in n$都成立。该文件已对照 Mathlib 检查。

```lean
import Mathlib

open Filter Topology

theorem radial_field_one : (1 : ℝ) * (1 - 1 ^ 2) = 0 := by norm_num

theorem radius_one_solves (t : ℝ) :
    HasDerivAt (fun _ : ℝ => (1 : ℝ)) ((1 : ℝ) * (1 - 1 ^ 2)) t := by
  rw [radial_field_one]
  exact hasDerivAt_const t 1

theorem fixed_mem_omegaLimit {α : Type*} [TopologicalSpace α]
    (ϕ : ℝ → α → α) (p : α) (h : ∀ t, ϕ t p = p) :
    p ∈ omegaLimit atTop ϕ {p} := by
  rw [mem_omegaLimit_iff_frequently]
  intro n hn
  refine Frequently.of_forall fun t => ⟨p, rfl, ?_⟩
  show ϕ t p ∈ n
  rw [h t]
  exact mem_of_mem_nhds hn
```
:::

::: solution exr:pbt-semistable
1. 在$r = 1$处$r' = 0$，所以单位圆是周期轨道。对于$0 < r < 1$，$r' > 0$，且$r$单调增加到极限$\le 1$，该极限必是$r(1 - r)^2$的零点，因此是$1$。对于$r_0 > 1$，只要$r \ge r_0$，就有$r' \ge r_0 (r_0 - 1)^2 > 0$，所以$r$无界增长。
2. 这里 $h(r) = (1 - r)^2$ 和 $h'(1) = 0$，所以 $P'(1) = e^0 = 1$ 由 @exr:pbt-multiplier 得出。散度 $2h + r h' = 2(1 - r)^2 - 2r(1 - r)$ 在 $r = 1$ 上为零，所以 @eq:pbt-multiplier 也给出 $1$。
3. 它是一个极限环，因为环形区域$\frac12 < r < 2$内不含其他周期轨道。它不是吸引的，因为从其外部出发的解会离开每一个有界集合。它也不是排斥的，因为从其内部出发的解会趋近于它。
:::

::: solution exr:pbt-omega-intersection
写 $T_s = \{ \varphi_t(\boldsymbol{\xi}) : t \ge s \}$。

1. 若$\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$且$t_k \to \infty$，则对每个$s$，这些点除有限个外都落在$T_s$中，所以$\mathbf{q} \in \overline{T_s}$。反之，若对每个整数$k$都有$\mathbf{q} \in \overline{T_k}$，则存在$t_k \ge k$满足$|\varphi_{t_k}(\boldsymbol{\xi}) - \mathbf{q}| < 1/k$，所以$\mathbf{q} \in \omega(\boldsymbol{\xi})$。
2. 闭集的交集仍是闭集。
3. $\varphi_s(\boldsymbol{\xi})$的尾部是$T_{s + s'}$、$s' \ge 0$。由于尾部递减，$T_u$在$u \ge s$上的闭包的交集等于在$u \ge 0$上的闭包的交集。
4. 若$\boldsymbol{\xi}$在$K$中对所有$t \le 0$成立，则$\alpha(\boldsymbol{\xi})$是$K$中的非空、紧致、连通且不变子集，且$\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \alpha(\boldsymbol{\xi})) \to 0$等于$t \to -\infty$。由$\boldsymbol{\xi}$导出的$\mathbf{y}' = -\mathbf{f}(\mathbf{y})$的解为$\mathbf{y}(t) = \varphi_{-t}(\boldsymbol{\xi})$，它在$K$中对$t \ge 0$成立。其$\omega$-极限集为$\alpha(\boldsymbol{\xi})$，两个场的轨道是相同的集合，因此@thm:pbt-limit-set对$-\mathbf{f}$成立可得该结论。
:::

::: solution exr:pbt-encloses
1. 任取$\boldsymbol{\xi} \in K$。它的解始终在$K$中，而$\omega(\boldsymbol{\xi}) \subseteq K$不含平衡点，所以由@thm:pbt-poincare-bendixson可知它是周期轨道$\Gamma$。
2. 由@thm:phpl-orbit-encloses可知，$\Gamma$内部有一个平衡点，它不在$K$中。集合$\{ r > b \}$连通、无界，且与$\Gamma$不相交，所以它在$\Gamma$之外。因此该平衡点位于圆盘$r < a$内。这个圆盘连通，与$\Gamma$不相交，并且与$\Gamma$的内部相交，所以它在$\Gamma$之内。
3. 由@exr:phpl-dulac-annulus取$B = 1$，在环$D = \{ a' < r < b' \}$上，当$a'$略小于$a$且$b'$略大于$b$、散度仍为负时，$D$中至多有一个闭轨道。第1部分给出了一个。
:::

::: solution exr:pbt-saddle-square
设$\mathbf{f} = J \nabla H - \varepsilon H \nabla H$，其中$H = \sin x \sin y$。其导数为$D\mathbf{f} = J D^2 H - \varepsilon (H D^2 H + \nabla H \nabla H^{\mathsf{T}})$。

1. $Q$的每条边都是轨道的并集：角点是平衡点，开边是轨道，如@eq:pbt-saddle-cycle之后所示。从边界出发的解始终停留在边界上，而@lem:pbt-boundary表明紧集$Q$是捕获区域。
2. 在$\mathbf{c}$处，$\nabla H = \mathbf{0}$，$H = 1$，且$D^2 H = -I$，所以$D\mathbf{f} = -J + \varepsilon I = \begin{pmatrix} \varepsilon & -1 \\ 1 & \varepsilon \end{pmatrix}$，特征值为$\varepsilon \pm i$：这是排斥焦点。在$(0, 0)$处，$H = 0$，$\nabla H = \mathbf{0}$，且$D^2 H = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，所以$D\mathbf{f} = J D^2 H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$，这是鞍点。在其余角点，$D^2 H = \pm \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，所以它们也是鞍点。
3. 在$Q$内，远离$\mathbf{c}$时$\frac{d}{dt} H = -\varepsilon H \lVert \nabla H \rVert^2 < 0$。在周期轨道上，$H$会回到原值，而这对严格递减的函数是不可能的。边界由平衡点和非闭轨道组成。
4. 角点是$Q$中的平衡点且不排斥，因此@thm:pbt-trapping不适用。
:::

::: solution exr:pbt-lienard-apply
1. $g(x) = \mu (x^4 - 1)$是偶函数；$h(x) = x$是奇函数，且在$x > 0$时为正。$G(x) = \mu (x^5/5 - x) = \mu x (x^4/5 - 1)$在$(0, a)$上为负，其中$a = 5^{1/4}$。在$(a, \infty)$上它为正，因为$G' = g > 0$对$x > 1$成立，所以它递增，并趋于$\infty$。由@prop:pbt-lienard可知，恰好存在一个周期轨道。
2. 雷利系统是$x' = y$，$y' = -x + (1 - y^2) y$。由@exr:phpl-lienard可知，它的解满足$u = \sqrt3 \, y$和$w = u'$，从而满足$\mu = 1$下的范德波尔系统。映射$(x, y) \mapsto (u, w) = \big( \sqrt3 \, y, \sqrt3 (-x + (1 - y^2) y) \big)$是平面的微分同胚，其逆为$y = u/\sqrt3$和$x = (1 - y^2) y - w/\sqrt3$，且固定$\mathbf{0}$。它把轨道映为轨道。因此，范德波尔环的唯一性和吸引性也传递到了雷利方程。
3. $G(x) = x^5/5 - \frac53 x^3 + 4x = x \big( \frac15 z^2 - \frac53 z + 4 \big)$，其中$z = x^2$。该二次三项式的判别式为$\frac{25}{9} - \frac{16}{5} = -\frac{19}{45} < 0$，大于0；在$(0, \infty)$上$G > 0$，不变号。因此它没有正零点$a$，假设条件不成立。在这种情况下，根本不存在周期轨道：在 Liénard 平面中，$E = \frac12 (x^2 + y^2)$满足$E' = -x G(x) \le 0$，且仅在$y$轴上取等号，所以$E$沿闭轨道不可能回到原值。
:::

::: solution exr:pbt-bendixson-paper
1. 本迪克松研究一条始终留在有界区域内的半积分曲线。他证明：若其极限点中不含奇点，则这些极限点构成一条闭积分曲线。当奇点只有有限个时，极限集也可以由奇点及连接它们的积分曲线组成。这两种情形分别是@thm:pbt-poincare-bendixson和@cor:pbt-general。他的$X$和$Y$连续，且具有连续的一阶偏导数，这比庞加莱所用的解析函数条件更弱。
2. 他取一条曲线只沿同一方向穿过的线段，如@def:pbt-transversal所示。他把两个交点之间的一段曲线弧与该线段的一部分连接起来，构成一条闭曲线，并论证曲线不能再回到有界部分。他把这条闭曲线分割平面当作已知结论，这在当时是常见做法；约旦曲线定理的第一个严格证明由韦布伦于1905年给出。
3. 他的判据指出：如果在单连通区域中，$\frac{\partial X}{\partial x} + \frac{\partial Y}{\partial y}$保持同一符号且不恒等于$0$，那么该区域内没有闭积分曲线。证明就是把格林公式应用于曲线所围成的区域。@thm:phpl-dulac就是场$B \mathbf{f}$的该判据，本迪克松的情形对应$B = 1$。
:::

::: solution exr:pbt-vanderpol-paper
1. 范德波尔对电压和时间进行缩放后，为三极管电路写出$\ddot v - \varepsilon (1 - v^2) \dot v + v = 0$。它就是@eq:pbt-van-der-pol，其中$x = v$，$\mu = \varepsilon$。该参数衡量非线性阻尼的强度：阻尼在振幅小时输入能量，在振幅大时吸收能量，与振荡电路的恢复力相抗衡。
2. 斜率为$k$的等倾线是曲线$-x + (1 - x^2) y = k y$，即$y = x / (1 - x^2 - k)$。当$k = 0$时，它是$y = x / (1 - x^2)$，渐近线位于$x = \pm 1$；斜率为无穷大的等倾线是$x$轴。在这些曲线上画上斜率为$k$的短线，其中$k = 0, \pm 1, \pm 2$；从$(0.5, 0)$和$(3, 0)$出发追踪这些短线，可得到一条经过$(\pm 2.01, 0)$、接近@fig:pbt-opening的闭曲线。
3. 对于大的$\varepsilon$，他发现周期与$\varepsilon$，即松弛时间，成正比，并描绘了@fig:pbt-relaxation的缓慢积累和快速跃变。主导项$(3 - 2\ln 2)\mu$给出$8.07$关于$\mu = 5$，以及$16.14$关于$\mu = 10$，而计算值为$11.61$和$19.08$。在加入@sec:pbt-poincare-map的修正项$7.014 \, \mu^{-1/3}$后，估计值变为$12.17$和$19.39$，与实际值相差$5\%$和$1.6\%$。
:::
