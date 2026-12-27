---
title: 霍普夫引理与强最大值原理
---

## 边界处的导数

若定义域连通，带有内部最大值的调和函数必为常数。霍普夫为这一结论给出了一个证明，只用弱最大值原理和一个好的比较函数。证明从边界开始。在$u$取最大值的边界点处，沿外法向量方向的导数不是负的。下一个引理给出 N9 中霍普夫引理的一般形式，它说这个导数是正的。

::: lemma lem:emx-hopf (霍普夫引理)
设$B = B_R(y)$是一个球，且有$x_0 \in \partial B$和$\nu = (x_0 - y) / R$。设$L$在$B$中是非散度形式的，且一致椭圆，系数有界。设$u$在$B$上属于$C^2$类，在$B \cup \{ x_0 \}$上连续，在$B$中$Lu \le 0$，且对所有$x \in B$有$u(x) < u(x_0)$。假设下列条件之一成立：

1. $c = 0$在$B$中；
2. 在$B$中$c \ge 0$，且在$u(x_0) \ge 0$；
3. $u(x_0) = 0$，且$c$可以是任何符号。

则，
$$ \liminf_{t \to 0^+} \frac{u(x_0) - u(x_0 - t \nu)}{t} > 0 . $$ {#eq:emx-hopf}
:::

::: proof
*准备。* 球$B_{R/2}(x_0 - \frac R2 \nu)$只在$x_0$处与$\partial B$相切。用这个球代替$B$。此时$u$在$\bar B$上连续，且在$\bar B \setminus \{ x_0 \}$上$u < u(x_0)$。设其中心为$0$，其半径仍记为$R$。

*三种情形用一个算子。* 令$m = u(x_0)$和$w = u - m$，则在$B$中$w < 0$。令$L_+ = L_0 + c_+$，其中$L_0 = L - c$。则在$B$中$L_+ w \le 0$。在情形 1 和 2 中，有$c_+ = c$和$L_+ w = Lu - cm \le 0$。在情形 3 中，有$w = u \le 0$和$L_+ u = Lu + c_- u \le 0$。

*比较函数。* 在环$D = \{ \frac R2 < |x| < R \}$中，取$h(x) = e^{-k |x|^2} - e^{-k R^2}$，其中$k > 0$是一个数（@fig:emx-hopf）。则在$D$中$h > 0$，且对$|x| = R$有$h = 0$。我们有$\partial_i h = -2k x_i e^{-k|x|^2}$和$\partial_{ij} h = (4k^2 x_i x_j - 2k \delta_{ij}) e^{-k|x|^2}$，其中$\delta_{ij}$在$i = j$时为$1$，否则为$0$。由于$h \le e^{-k|x|^2}$和$a_{ii} \le a_1$，
$$ L_+ h \le e^{-k|x|^2} \Big( -4k^2 a_0 \frac{R^2}4 + 2k \big( n a_1 + R \lVert b \rVert_\infty \big) + \sup_B c_+ \Big) . $$
当$k$大时，括号里的数是负的。我们固定这样的$k$。则在$D$中$L_+ h < 0$。

*比较。* 在内球面 $|x| = \frac R2$ 上，连续函数 $w$ 的值至多为 $-\delta$，对某些 $\delta > 0$ 成立。选取 $\varepsilon > 0$，使其在 $\varepsilon h \le \delta$ 处成立。那么 $w + \varepsilon h \le 0$ 在两个球面上均成立，且 $L_+ (w + \varepsilon h) \le 0$ 在 $D$ 内成立。因此 $w \le -\varepsilon h$ 在 $D$ 内由 @thm:emx-weak，第二部分得出。利用 $w(x_0) = 0$ 可得
$$ \frac{u(x_0) - u(x_0 - t\nu)}{t} \ge \varepsilon \, \frac{h(x_0 - t \nu)}{t} \longrightarrow 2 \varepsilon k R \, e^{-k R^2} > 0 \qquad (t \to 0^+) . $$
:::

::: figure fig:emx-hopf {fig=n11-emx-hopf width=0.95}
(a) $U$中一个在$x_0$处与边界相切的球，以及阴影标出的环$\frac R2 < |x - y| < R$。(b) 在半径上函数$h$（对$R = 1$和$k = 2, 4, 8$，并除以它在$\frac R2$处的值）。在$|x| = R$上它为$0$，斜率不为$0$。当$k$大时，它在整个环中沿半径是凸的，这给出$L_+ h < 0$。
:::

引理需要在$x_0$处有一个*内球*，即$U$中的一个球，其边界经过$x_0$。当边界属于$C^2$类时，每个点都有这样的内球。但在角度小于$\pi$的角点处没有这样的内球，引理在那里不成立（@exr:emx-corner）。记住第三种情形：如果接触点处的值为$0$，那么$c$的符号不起作用。

## 内部无最大值

::: theorem thm:emx-strong (强最大值原理)
设$U$连通，有界或无界均可。设$L$在$U$中为非散度形式的均匀椭圆算子，其系数有界。设$u$在$U$上属于$C^2$类，且满足$Lu \le 0$；再设$u$在$U$中取得最大值$M$，即在$U$中有$u \le M$，且对某个$x_1 \in U$有$u(x_1) = M$。假设满足$c = 0$，或满足$c \ge 0$且$M \ge 0$，或满足$M = 0$。则在$U$中有$u = M$。
:::

::: proof
设$K = \{ x \in U : u(x) = M \}$且$V = U \setminus K$。集合$V$是开集，并假设它非空。由于$U$连通且$K$非空，所以$V$在$U$中不是闭集。因此存在一点$p \in K$属于$V$的闭包。选取$r > 0$使$B_{2r}(p) \subset U$，并选取一点$y \in V$使$|y - p| < r$。

设$R$是满足$B_R(y) \cap K = \emptyset$的最大半径。于是$0 < R \le |y - p| < r$，从而$\bar B_R(y) \subset U$，且球面$\partial B_R(y)$上存在一点$x_0 \in K$。在球内$u < M = u(x_0)$。由@lem:emx-hopf知，$u$在点$x_0$沿方向$x_0 - y$的导数为正。但$u$在内部点$x_0$处取得最大值，故$\nabla u(x_0) = 0$。矛盾，因此$V$是空集。
:::

对于上解，把定理应用于$-u$。我们陈述$M = 0$的情形。

::: corollary cor:emx-positive (正的或零)
设$U$连通，设$L$如@thm:emx-strong中所述，其中$c$可正可负。设$u$在$U$上属于$C^2$类，且满足$u \ge 0$与$Lu \ge 0$。则在$U$中或有$u > 0$，或在$U$中或有$u = 0$。在第一种情形下，设$x_0 \in \partial U$有一个内球，并设$u$在$U \cup \{ x_0 \}$上属于$C^1$类，且满足$u(x_0) = 0$。则$u$在$x_0$处沿该球的外法线方向的导数为负。
:::

::: proof
如果$u$在$U$的某点等于$0$，则$-u$在该点取得最大值$0$，且@thm:emx-strong给出$u = 0$。最后一句话在情况 3 中，对球内的$-u$由@lem:emx-hopf得到。
:::

::: example ex:emx-ordered (两个不同的有序解不能相碰)
设$U$连通，设$f$在$\mathbb{R}$上属于$C^1$类，再设$u \le v$是$-\Delta u = f(u)$的两个有界解，它们在$U$上属于$C^2$类。它们的差$w = v - u \ge 0$满足
$$ -\Delta w = f(v) - f(u) = -c \, w , \qquad c(x) = -\int_0^1 f' \big( u(x) + s w(x) \big) \, ds . $$ {#eq:emx-difference}
函数$c$有界，符号未知。由@cor:emx-positive，要么处处$w > 0$，要么处处$w = 0$。因此两个不同的有序解绝不相碰。
:::

::: check chk:emx-strong
1. 在证明@lem:emx-hopf时，为什么要在一个环中工作，而不是在整个球中？
2. 函数$u = x_1^2$在$U = \mathbb{R}^2$中沿一条直线取得最小值$0$，且$-\Delta u = -2$。这与@cor:emx-positive为何不矛盾？你能找到一个有界函数$c$，使得$-\Delta u + cu \ge 0$吗？
3. 设$U$是两个不相交的球的并集。给出一个非常数函数，满足$\Delta u = 0$，并在$U$中取得最大值。
4. 在连通的$U$中，设$-\Delta u = u - u^3$满足$-1 \le u \le 1$。证明$u = 1$、$u = -1$或$-1 < u < 1$在$U$中。
:::
