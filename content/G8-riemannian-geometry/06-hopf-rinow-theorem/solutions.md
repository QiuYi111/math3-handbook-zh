---
title: 答案与解法
---

## 自我检测

::: answer chk:hori-opening
1. 对于使线段包含$0$的那些点对$p, q$，有$q = -sp$，其中$s > 0$。对于其他所有点对，线段位于$M$中。
2. 不存在最短曲线，并且$d(p, q) = 2|p|$，理由相同。
3. 不。如果从$p$到$q$的线段与开圆盘$|x| < 1$相交，则距离是位于$\{|x| \ge 1\}$中包含圆弧的一条曲线的长度。$M$中的任何曲线都没有这样的长度。如果线段仅与圆相切，则该线段缺少一个点，因此也不存在最短曲线。
:::

::: answer chk:hori-complete
1. 带平面的度量时，它不完备，因为从$0$出发的射线在时间$1$停止。带$\mathbb{H}^2$的度量时，它完备，因为$\mathbb{H}^2$完备。
2. 仅对$a = 1$，即挖去一点的平面成立。对$a \ne 1$，绕圆周平行移动的转角为$2\pi a$。对$a \notin \mathbb{Z}$，它不是恒等映射，但在平面的一个开子集上是恒等映射。对$a = 2, 3, \dots$，极坐标中的映射$(r, \theta) \mapsto (r, a\theta)$到平面是局部等距，且由@thm:rgeo-isometry-rigidity可知，任意两个这样的映射只相差一个运动。它不是单射。
3. 不是：如果$\dim M \ge 1$，则不是。若去掉该点后其余部分完备，它就会与$M$中含有该点的连通分支的一个真开子集等距。这与@prop:hori-extension矛盾。
:::

::: answer chk:hori-theorem
1. 在$A$的定义中，它是$[\delta, r]$的一部分，以及从$s$到$s + \delta' < r$这一步中。
2. 所有满足$0 \le t < 1$的$t$：从$(-1 + t, 0)$到$q$的距离是$2 - t$。在$t = 1$处，测地线停止。
3. 不对。该定理是关于连通流形的。不同连通分支中的点之间不存在曲线，也不存在距离。
:::

::: answer chk:hori-consequences
1. 是的：满足$\lambda > 0$和$A \in O(n)$的映射$x \mapsto \lambda A x$是等距，并且具有传递性。所以由@prop:hori-homogeneous可知它是完备的。（由$x \mapsto (\log|x|, x/|x|)$可知，它与$\mathbb{R} \times S^{n-1}$等距。）
2. 全都完备，因为紧致流形上的每种度量都是完备的。
3. $\rho(x, y) = y$，例如$f = 2/y$。
:::

::: answer chk:hori-length-spaces
1. 是的，从$x$到$y$的线段长度为$|x_1 - y_1| + |x_2 - y_2|$。最短路径并不唯一：沿着矩形两条边走的路径长度等于其对角线长度。
2. 否。在$\mathbb{Q}$中的连续曲线都是常值曲线，因此不同点之间不存在曲线。
3. 在证明半径为$R$的球是紧的这一步。完备空间的闭子集是完备的，而只有完备且具有有限覆盖的空间才是紧的。
:::

::: answer chk:hori-coverings
1. 在那里，我们只知道从一点$F(x)$出发的$N$的测地线可以延伸到任意时间。
2. 是的。例如设$M$是两个长度分别为$1$和$2$的圆的不交并，$N$是长度为$1$的圆。在$F$的每个连通分支上，它分别是单层和双层的覆盖。
3. 不对：把平面中的开圆盘包含进平面，是一个局部等距。
:::

::: answer chk:hori-closed
1. 是的。它在$\mathbb{R}^3$中是闭曲面，因此是完备的，但不紧致。由@prop:hori-ray可知，从每个点都有一条射线出发。
2. 这些环不在同一个紧致集合内，所以阿斯科利定理给不出极限。也不存在对所有点都适用的$\delta > 0$。
3. 没有贡献。这个类是平凡的，其中最短的环是常值环。
:::

::: answer chk:hori-myers-steenrod
1. 映射$\varphi$是黎曼流形$\mathbb{R}^n$的等距变换。所以$\varphi(x) = Ax + b$，其中$A \in O(n)$。
2. 假设$y \notin \varphi(M)$。集合$\varphi(M)$是紧的，因此$y$到它有一个距离$\eta > 0$。令$y_0 = y$，并令$y_{k+1} = \varphi(y_k)$。对$k > j$，有$d(y_j, y_k) = d(y_0, y_{k-j}) \ge \eta$。于是$(y_k)$没有收敛子列，这与$M$是紧的相矛盾。
3. 映射$\iota \circ \varphi_k$不必有界。按$k e_1$平移所得的映射没有收敛子列。
:::

::: answer chk:hori-computing
1. 它使点沿闭合测地线移动。作为集合的环没有改变。
2. 这些点始终位于该纬线以上的闭合帽中，因为这个帽包含帽内任意两个相近点之间的最短测地线。由@prop:hori-shorten可知，极限是闭合测地线或常值曲线。这个帽内不含大圆，所以极限是常值曲线，长度趋于$0$。
3. 下界是$\sqrt5 = 2.236$，因为$g \ge dx^2 + dy^2$。沿$y = 0$走一次、沿$x = 0$走两次的环属于该类，其长度为$3$，因为在这些线段上$h = 0$。
:::

## 练习题

::: solution exr:hori-ball
$B$不完整。（b）集合$B$在$B$中是闭合且有界的，但不是紧集。（c）点列$(1 - \frac1k) e_1$在$B$中构成一个柯西序列，却没有极限。（d）测地线$t \mapsto te_1$在时间$1$处终止。
:::

::: solution exr:hori-closed-subset
$N$是一个维度为$1$、带有参数$x > 0$的连通流形。对于一个维度为$1$且不紧致的连通流形，单位速度测地线是弧长作为参数的曲线。因此，$N$恰好是完整的，当且仅当其长度在两个方向上都是无限的。对于$x \to \infty$，其长度至少等于$x$的值之差。对于$x \to 0$，函数$\sin(1/x)$交替取值$1$和$-1$，无限次地，在两个这样的点之间，长度至少为$2$。因此，$N$是完整的，并且与$\mathbb{R}$等距。点$(\frac{1}{k\pi}, 0)$属于$N$，收敛于$(0, 0) \notin N$，所以$N$不是闭集。
:::

::: solution exr:hori-lattice
与@ex:hori-torus-classes一样，$w \in \Lambda$类中最短的环的长度是$|w|$。长度分别是$1$、$\frac{\sqrt5}{2} = 1.118$，对于和$(\frac32, 1)$则是$\frac{\sqrt{13}}{2} = 1.803$。$\Lambda$中的向量形如$(m + \frac{k}{2}, k)$，其中$m, k \in \mathbb{Z}$。当$k = 0$且$m \ne 0$时，长度至少是$1$。当$k \ne 0$时，长度大于$1$，因为$|k| \ge 1$，且当$|k| = 1$时$m + \frac{k}{2} \ne 0$。所以最小长度是$1$。
:::

::: solution exr:hori-two-planes
设$h$为$\mathbb{H}^2$在圆盘模型上的度量，该模型与$\mathbb{R}^2$微分同胚。对于$r > 0$，度量$r^2 h$的测地线与$h$的测地线相同，只差参数的常数倍，因此它是完备的。其曲率是$-\frac{1}{r^2}$。等距变换保持$K$，所以这些度量彼此不等距，也都不与平直度量等距。
:::

::: solution exr:hori-bounded-distance
若$M$是紧的，则连续函数$d$在$M \times M$上有界。若$d$有界且$M$完备，则$M$是$M$中的闭且有界子集。由@thm:hori-hopf-rinow(b)可知它是紧的。
:::

::: solution exr:hori-divergent
设$M$完备。假设$c \colon [0, \infty) \to M$的长度$\ell$有限。则对所有$t$有$d(c(0), c(t)) \le \ell$。所以$c$始终位于紧集$\bar{B}_\ell(c(0))$中，不会离开每个紧集。

设$M$不完备。存在一条单位速度的测地线$\gamma$，其最大区间的右端点为$b < \infty$，且可设$0$在该区间内。我们断言：$\gamma$在$[0, b)$上会离开每个紧集。若不然，则存在紧集$K$和时刻$t_k \to b$，使得$\gamma(t_k) \in K$。取子列后，有$\gamma(t_k) \to x \in K$。类似于@thm:hori-hopf-rinow证明中从(c)到(d)的一步，@lem:rgeo-uniformly-normal在$x$处表明$\gamma$在$b$之后仍有定义，矛盾。故$c(t) = \gamma(\frac{bt}{1 + t})$，其中$t \ge 0$，是一条离开每个紧集的光滑曲线，且其长度为$b$。
:::

::: solution exr:hori-product
由@exr:rgeo-product可知，$M \times N$的测地线是$(\gamma, \sigma)$的测地线$M$与$N$的测地线的对。若两个因子都完备，则每一对测地线都定义在全体时间上。设乘积完备，令$\gamma$为$M$的测地线，且$\sigma$为常值。测地线$(\gamma, \sigma)$延拓到$\mathbb{R}$，其第一分量延拓到$\gamma$。所以$M$完备，$N$同理。
:::

::: solution exr:hori-larger
$M$的每个因子对$g'$都完备，因此可设$M$连通。每条曲线对$g$的长度不小于对$g'$的长度，所以$d \ge d'$。$d$的柯西序列也是$d'$的柯西序列。故它在$M$的拓扑中收敛到一点。距离$d$给出相同的拓扑，所以该序列在$d$中收敛。由@thm:hori-hopf-rinow知$g$完备。
:::

::: solution exr:hori-killing
设$c$为积分曲线。$\varphi_s$是$X$的局部流，由等距变换组成，且$d\varphi_s$把$X_{c(t)}$映到$X_{c(t + s)}$。所以$|X|$沿$c$为常数，其值为$a$。假设$c$的最大区间有右端点$b < \infty$。对$0 \le t < b$，$c$在$[0, t]$上的长度为$at \le ab$。所以$c$在$[0, b)$上都位于其所在分支中以$c(0)$为心、半径为$ab$的闭球内。由@thm:hori-hopf-rinow，该球是紧的。但由@prop:vff-escape知$c$会离开每个紧集，矛盾。左端点用$-X$处理。
:::

::: solution exr:hori-isotropic
*完备。* 设$\gamma$是其最大区间$(a, b)$上单位速度的测地线，并假设$b < \infty$。选取$t_0 \in (a, b)$，使$b - t_0 < t_0 - a$成立。由于$M$是各向同性的，存在等距变换$\varphi$，满足$\varphi(\gamma(t_0)) = \gamma(t_0)$和$d\varphi(\gamma'(t_0)) = -\gamma'(t_0)$。曲线$t \mapsto \varphi(\gamma(2t_0 - t))$是测地线。在$t_0$处，它的点和速度都与$\gamma$相同，所以它与$\gamma$重合。它在$t < 2t_0 - a$上有定义，且$2t_0 - a > b$。这矛盾了。左端点用$\gamma$处理。

*齐性。* 设$p \ne q$。由@thm:hori-hopf-rinow，存在从$p$到$q$的单位速度测地线$\gamma \colon [0, r] \to M$。固定$\gamma(\frac{r}{2})$并在该处反向$\gamma$的等距变换$\varphi$满足$\varphi(\gamma(t)) = \gamma(r - t)$。所以$\varphi(p) = q$。
:::

::: solution exr:hori-no-conjugate
由于$M$完备，$\exp_p$在$T_pM$上有定义。由@thm:jac-conjugate-critical，其导数在每个$v \ne 0$处可逆，因为$\exp_p v$沿$t \mapsto \exp_p(tv)$不与$p$共轭。在$0$处，该导数是恒等映射。所以$h = \exp_p^* g$是$T_pM$上的黎曼度量，且$\exp_p$是从$(T_pM, h)$到$M$的局部等距映射。曲线$t \mapsto tv$被映成测地线，所以它们是$h$的测地线。它们定义在全体时间上，并且是所有过$0$的$h$的测地线。由@thm:hori-hopf-rinow，(a)推出(d)，$(T_pM, h)$完备。

由@thm:hori-covering知$\exp_p \colon T_pM \to M$是覆盖映射。$M$单连通且$T_pM$连通，所以它是同胚（@cor:covr-simply-connected-lift）。双射的局部微分同胚是微分同胚。

设$|v| = 1$，$t > 0$，$q = \exp_p(tv)$。存在从$p$到$q$的最短测地线，所以有$q = \exp_p w$满足$|w| = d(p, q)$。由于$\exp_p$是单射，$w = tv$且$d(p, q) = t$。对$0 \le s \le t$，三角不等式给出$d(\gamma(s), \gamma(t)) \ge t - s$，对$\gamma(t) = \exp_p(tv)$成立；而$\gamma$的长度给出相反的不等式。所以$\gamma$是一条射线。
:::

::: solution exr:hori-line
$K$非空，因为$M$连通而$M \setminus K$不连通。选取$p_k \in U$和$q_k \in V$，使它们到$K$的距离趋于$\infty$。从$p_k$到$q_k$的最短测地线会碰到$K$，因为$U$和$V$是$M \setminus K$的不同分支。设$\gamma_k \colon [-a_k, b_k] \to M$是这条单位速度测地线，且$\gamma_k(0) \in K$。则$a_k \ge d(p_k, K) \to \infty$，类似地$b_k \to \infty$。

$K$各点处的单位向量构成紧集。所以取子列后有$\gamma_k'(0) \to v$，它是$K$中某点处的单位向量。对$t \in \mathbb{R}$，令$\gamma(t) = \gamma_v(t)$。由@thm:rgeo-geodesic-flow，点$\gamma_w(t)$连续依赖于$w$和$t$，所以对每个$t$有$\gamma_k(t) \to \gamma(t)$。对$s, t \in \mathbb{R}$和充分大的$k$，有$d(\gamma_k(s), \gamma_k(t)) = |s - t|$。取极限得$d(\gamma(s), \gamma(t)) = |s - t|$，所以$\gamma$是直线。
:::

::: solution exr:hori-deck
*一个类。* 从$z$到$\tau(z)$的曲线给出$\tilde{M}$中$M$里的一个环。对一切$z$，所有这些环属于同一个类$\mathcal{C}$。事实上，设$c_0$从$z$到$\tau(z)$，$c_1$从$w$到$\tau(w)$，$\alpha$是从$z$到$w$的曲线。由于$\tilde{M}$单连通，以$c_0$、$c_1$、$\alpha$和$\tau \circ \alpha$为边的方形可以由映射$H(s, t)$填满。由$\pi \circ \tau = \pi$，映射$\pi \circ H(s, \cdot)$都是环。

反过来，设$H$是$M$中环的同伦，起点为环$\pi \circ c_0$，把它提升到$\tilde{H}$，且$\tilde{H}(0, \cdot) = c_0$。曲线$s \mapsto \tilde{H}(s, 1)$和$s \mapsto \tau(\tilde{H}(s, 0))$是同一条曲线的提升，起点相同，所以它们相等。因此$\mathcal{C}$的每个环都有从某个$z$到$\tau(z)$的提升。若$\mathcal{C}$是平凡的，则常值环也有这样的提升，而$\tau$会固定一点。但这样$\tau = 1$。

1. 由@thm:hori-closed-geodesic，$\mathcal{C}$中含有长度最小为$\ell > 0$的环。它有从某个$z_0$到$\tau(z_0)$的提升，所以$d(z_0, \tau(z_0)) \le \ell$。对每个$z$，距离$d(z, \tau(z))$是环属于$\mathcal{C}$的曲线长度的下确界，所以它至少是$\ell$。
2. $[0, \ell]$上的环$\pi \circ \gamma$属于$\mathcal{C}$，且长度为$\ell$。所以由定理，它是闭测地线：对所有$t$有$\pi(\gamma(t + \ell)) = \pi(\gamma(t))$。曲线$t \mapsto \gamma(t + \ell)$和$t \mapsto \tau(\gamma(t))$是同一条曲线的提升，且在$t = 0$处取值都为$\tau(z)$。所以它们相等。
:::

::: solution exr:hori-unit-balls
不能。设$(x_k)$是柯西序列。存在$m$，使得对所有$k \ge m$有$d(x_m, x_k) \le 1$。这些点都在紧集$\bar{B}_1(x_m)$中，所以有子列收敛，进而整个序列收敛。由@thm:hori-hopf-rinow知$M$完备。
:::

::: solution exr:hori-every-metric
(i)推出(ii)和(iii)：紧流形对每种度量都完备，且$M \times M$上的连续函数$d$有界。

(ii)推出(i)。每个流形都有度量，所以由@thm:hori-nomizu-ozeki第2部分，$M$有距离有界的度量。由(ii)它完备。由@exr:hori-bounded-distance知$M$是紧的。

(iii)推出(i)。由同一定理的第1部分，$M$有完备度量。由(iii)，其距离有界，所以$M$是紧的。
:::

::: solution exr:hori-ambrose
1. 投影$\mathbb{R}^2 \to \mathbb{R}^2/\mathbb{Z}^2$是局部等距映射，它在开集上的限制也是。环面上的每个点都是某个$x$的像，其中$|x_1|, |x_2| \le \frac12$，且$|x| \le \frac{1}{\sqrt2} < 1$。所以$F$是满射。$\mathbb{Z}^2$中落在$D$里的唯一点是$0$，所以$(0, 0)$的像上只覆盖一个点。$(\frac12, \frac12)$的像上覆盖四个点$(\pm\frac12, \pm\frac12)$，而这一类中的其余点的范数都大于$1$。覆盖连通空间的覆盖映射，所有纤维的点数相同。所以$F$不是覆盖映射。
2. 导数$dF_x$是单射，且$\dim M = \dim N$，所以$F$是局部微分同胚。设$g$和$h$分别是$M$和$N$的度量，且$g' = F^* h$。这是$M$上的黎曼度量，满足$g'(v, v) = |dF v|^2 \ge g(v, v)$。由@exr:hori-larger，$g'$完备。映射$F \colon (M, g') \to N$是局部等距映射，所以@thm:hori-covering同时给出这两个结论。
:::

::: solution exr:hori-bump
1. 长度分别是 $1$、$1$ 和 $1.4679$。前两个环是线段 $y = 0$ 和 $x = 0$。第三个环绕过凸起部分，例如经过点 $(-0.21, 0.21)$。
2. 映射$(x, y) \mapsto (\pm x, \pm y)$不改变$h$，因此它们是环面的等距变换。这些映射将类$(1, 1)$映射到类$(\pm 1, \pm 1)$。所以这四个类具有相同的最短长度。
3. 从$(0, 0)$出发，沿$y = 0$走到$(1, 0)$，再沿$x = 1$走到$(1, 1)$。这个闭合路径属于$(1, 1)$类。在两条线段上高度均为$0$，因此长度为$2$。
:::

::: solution exr:hori-lean
假设`h`指出，$X$在Mathlib意义下是一个proper space。其余内容在库中：proper space是完备的，它的闭有界集是紧致的。

```lean
example {X : Type*} [MetricSpace X]
    (h : ∀ (x : X) (r : ℝ), IsCompact (Metric.closedBall x r)) :
    (∀ s : Set X, IsClosed s → Bornology.IsBounded s → IsCompact s) ∧ CompleteSpace X := by
  haveI : ProperSpace X := ⟨h⟩
  exact ⟨fun _ hc hb => Metric.isCompact_of_isClosed_isBounded hc hb, inferInstance⟩
```
:::
