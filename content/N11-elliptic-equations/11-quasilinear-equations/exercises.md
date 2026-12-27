---
title: 练习
---

$U$是一个有界开集，$Q$是如@def:eql-quasilinear所述的算子，“薄膜”指最小曲面方程的解。

::: exercise exr:eql-constants {level=1}
设 $|\nabla u| \le M$。求面积密度矩阵 $D^2 G(\nabla u)$ 及在 @eq:eql-minimal-surface-open 中的矩阵的最优常数 $a_0$ 和 $a_1$。计算在 $M = 1$ 和 $M = 3$ 下，两者的比值 $\frac{a_1}{a_0}$。为何同一方程的两种形式具有不同的比值？
:::

::: exercise exr:eql-linear {level=1}
1. 每个仿射函数对每一个$Q$都满足$Qu = 0$。
2. 设 $u \in C^2(U)$ 对每个 $Q$ 都满足 $Qu = 0$，其中系数为常数。证明：若 $U$ 连通，则 $u$ 是仿射的。
3. 求解 $Qu = 0$ 在 $n = 1$ 中的所有解。
:::

::: exercise exr:eql-height {level=1}
1. 两个环的半径分别为 $10$ 厘米和 $15$ 厘米。它们之间作为图形的薄膜最大高度是多少？
2. 小环的半径是$10$厘米。另一个环的半径必须多大，才能达到$20$厘米的高度？
3. 求两环（半径分别为 $1$ 和 $2$）之间满足 $c = \frac12$ 的薄膜高度。
:::

::: exercise exr:eql-shift {level=1}
下面哪些映射 $T \colon \mathbb{R} \to \mathbb{R}$ 有界 @eq:eql-a-priori？哪些有不动点？

1. $T(x) = x + 1$.
2. $T(x) = 1 - x^3$.
3. $T(x) = x^2 + 1$.
4. $T(x) = 2x$.
:::

::: exercise exr:eql-annulus {level=2}
设$U = \{ x \in \mathbb{R}^2 : 1 < |x| < R \}$和$h \in \mathbb{R}$。证明存在一个薄膜$u \in C^2(U) \cap C(\bar U)$，其对$|x| = R$有$u = 0$，对$|x| = 1$有$u = h$，当且仅当$|h| \le \operatorname{arcosh} R$。它是径向的吗？如果内导线的高度为$0$，外导线的高度为$h$，情况会如何？
:::

::: exercise exr:eql-no-comparison {level=2}
考虑球 $|x| < \sqrt{2n}$ 中的问题 $-\Delta u = u + |\nabla u|^2$，边界上取 $u = 0$。

1. 证明$u = \frac n2 - \frac{|x|^2}{4}$是一个解。找出另一个解。
2. @thm:eql-comparison的证明在哪一步失败了？
3. 证明存在$-\Delta u = -u + |\nabla u|^2$的比较。
:::

::: exercise exr:eql-slope-circle {level=2}
设 $g$ 在 $\partial U$ 上满足有界斜率条件，斜率常数为 $K$。

1. 证明 $|g(x) - g(y)| \le K |x - y|$ 在 $\partial U$ 上成立。
2. 证明单位圆上的$g = |x_1|$是利普希茨连续的，但不满足任何$K$的条件。
3. 设$\partial U$包含一条线段。证明$g$在此线段上是仿射的。这说明什么关于正方形上的光滑数据？
:::

::: exercise exr:eql-scherk {level=2}
求所有形如 $u(x, y) = f(x) + g(y)$ 的 @eq:eql-lagrange 的解。它们在哪些正方形上存在？对每个圆盘和每个 $s > 0$，找出该圆盘上最大斜率为 $s$ 的此类解。
:::

::: exercise exr:eql-first-variation {level=2}
设$u \in C^1(\bar U)$和$\varphi \in C_c^\infty(U)$，且设$a(s) = \mathcal{A}(u + s\varphi)$。

1. 计算 $a'(0)$，并在 $u \in C^2(U)$ 时推出 @eq:eql-minimal-surface。
2. 计算 $a''(s)$，并证明 $a''(s) \ge \int_U \frac{|\nabla \varphi|^2}{W^3} \, dx$，其中 $W = \sqrt{1 + |\nabla (u + s\varphi)|^2}$。
3. 设 $u$ 是薄膜，满足 $|\nabla u| \le M$，并设 $|\nabla \varphi| \le 1$。证明 $\mathcal{A}(u + \varphi) - \mathcal{A}(u) \ge \frac12 (1 + (M + 1)^2)^{-3/2} \int_U |\nabla \varphi|^2 \, dx$。
:::

::: exercise exr:eql-bounded-right {level=3}
设$U$为光滑的。考虑
$$ -\Delta u = f(\nabla u) \ \text{ in } U , \qquad u = 0 \ \text{ on } \partial U , $$
其中 $f \in C^\infty(\mathbb{R}^n)$。

1. 设 $f(p) = \frac{1}{1 + |p|^2}$。用 @thm:eql-leray-schauder 和 @thm:ecz-solvability 证明存在解 $u \in C^{2,\gamma}(\bar U)$。
2. 证明它是唯一的。
3. 设 $|f(p)| \le C_0 (1 + |p|)^\beta$ 与 $\beta < 1$。证明存在解。
:::

::: exercise exr:eql-one-plus {level=3}
设 $U$ 光滑且连通，设 $\lambda_1$ 是 $-\Delta$ 在 $U$ 中边界值为 $0$ 的主特征值。考虑 $U$ 中的问题 $-\Delta u = 1 + |\nabla u|^2$，在 $\partial U$ 上取 $u = 0$。

1. $w = e^u$解的是哪一个线性问题？
2. 证明存在解$u \in C^2(\bar U)$当且仅当$\lambda_1 > 1$。
3. 设$U$是$\mathbb{R}^3$中半径为$R$的球。对于哪些$R$，存在解？请写下来。
4. 圆盘和区间各自的关键尺寸是多少？与@ex:eql-one-dimension比较。
:::

::: exercise exr:eql-curvature {level=3}
设$U \subset \mathbb{R}^2$是有界区域，它的边界曲线光滑，且每一点的曲率至少为$\frac1R > 0$。那么该边界可由外法向量$e(\theta) = (\cos \theta, \sin \theta)$的角$\theta$参数化为$x(\theta)$，且$x'(\theta) = \varrho(\theta) \, (-\sin \theta, \cos \theta)$，其中$\varrho \le R$是曲率半径。

1. 把$(x(\theta) - x(0)) \cdot e(\theta)$表示成$\varrho$的积分并计算。
2. 证明$U$是半径为$R$的一致凸集。
3. 写出$\partial U$的最小曲率所对应的常数@eq:eql-slope-constant。
4. 求半轴为$a > b$的椭圆对应的最小$R$。把$a = 2$、$b = 1$和$g = x_1^2$情形下的界$K$与单位圆情形的界作比较。
:::

::: exercise exr:eql-interior-bound {level=3}
设$u > 0$是$B_R \subset \mathbb{R}^n$中的$C^3$类曲面。设$a_{ij}$是由@eq:eql-minimal-surface-open、$W = \sqrt{1 + |\nabla u|^2}$和$u_0 = u(0)$构成的矩阵。

1. 对方程求导，并证明$\sum a_{ij} \, \partial_{ij} W \ge \frac2W \sum a_{ij} \, \partial_i W \, \partial_j W$。
2. 设$\varphi = \big( 1 - \frac{|x|^2}{R^2} - \frac{u}{2u_0} \big)_+$，$\eta = e^{\kappa \varphi} - 1$，其中$\kappa > 0$。证明：在$\eta W$取得正最大值的点处，有$\sum a_{ij} \, \partial_{ij} \eta \le 0$。
3. 设$W^* = \max \big( \sqrt2, \frac{32 u_0}{R} \big)$和$\kappa = \frac{32 n u_0^2}{R^2} + 1$。证明在这类点处有$W \le W^*$。
4. 推出$W(0) \le (e^{\kappa / 2} + 1) \, W^*$，并由此得到@eq:eql-interior-bound。
:::

::: exercise exr:eql-far-change {level=3}
这是存在性的第二种证明，不用不动点，也不要求区域光滑。设$G$如@eq:eql-divergence所述。设$g$在$\bar U$上是利普希茨的，并且在$\partial U$上满足有界斜率条件，常数为$K$。

1. 求一个函数$\tilde G \in C^\infty(\mathbb{R}^n)$，使得在$|p| \le K$上$\tilde G = G$，并且@eq:edg-convex成立。
2. 证明$\int_U \tilde G(\nabla v) \, dx$在满足$v - g \in H_0^1(U)$的$v \in H^1(U)$中取最小值$u$。
3. 证明对$x \in U$和$x_0 \in \partial U$，$|u(x) - g(x_0)| \le K |x - x_0|$成立。
4. 证明$u$是利普希茨的，常数为$K$，并且在$U$中满足$\operatorname{div} \nabla G(\nabla u) = 0$。
:::

::: exercise exr:eql-leray-schauder {level=4 source=lerayschauder1934}
Leray 和 Schauder 对$t = 1$的证明比不动点定理更强。设$X$和$T$如@thm:eql-leray-schauder所述，并设$\Sigma$为所有满足$x = tT(x)$的$(t, x) \in [0, 1] \times X$组成的集合。

1. 证明$\Sigma$是紧的。
2. 假设$\Sigma$的每个连通分支都不同时与$t = 0$和$t = 1$相交。那么$\Sigma = \Sigma_0 \cup \Sigma_1$，其中这两个紧集不相交，并且$(0, 0) \in \Sigma_0$成立，而$\Sigma$中所有满足$t = 1$的点都在$\Sigma_1$中。为什么？
3. 设$\chi$是连续函数，在$\Sigma_0$上$\chi = 1$，在$\Sigma_1$上$\chi = 0$，且$0 \le \chi \le 1$。利用$(t, x) \mapsto \big( \chi(t, x), \, \rho(tT(x)) \big)$的一个不动点导出矛盾，其中$\rho$是@thm:eql-leray-schauder证明中的映射。
4. 写出结论，并用@fig:eql-homotopy(a) 检验它。
:::

::: exercise exr:eql-serrin {level=4 source=serrin1969}
设$U$是光滑的，设$\partial U$的平均曲率处处非负，且设$g \in C^\infty(\bar U)$。设$d(x)$是到$\partial U$的距离。可以用到以下事实：$d$在$\{ x \in \bar U : d(x) \le \delta_0 \}$上光滑，其中$\delta_0 > 0$，并且在该集合上有$\Delta d = - \sum_i \frac{\kappa_i}{1 - \kappa_i d}$，其中$\kappa_i$是$\partial U$在最近点处的主曲率。

1. 证明在$d \le \delta_0$上有$\Delta d \le 0$。
2. 设$v = g + \psi(d)$，其中$\psi' \ge 1$且$\psi'' \le 0$。证明
$$ (1 + |\nabla v|^2) \, \Delta v - \sum_{i,j} \partial_i v \, \partial_j v \, \partial_{ij} v \le \psi'' + C_1 \, (\psi')^2 , $$
其中$C_1$仅依赖于$U$和$\lVert g \rVert_{C^2(\bar U)}$。
3. 求$\psi$，使得存在某个$\delta \le \delta_0$，满足$\psi(0) = 0$、$\psi' \ge 1$，并且在$[0, \delta]$与$\psi(\delta) \ge 2 \max |g|$上$\psi'' + C_1 (\psi')^2 \le 0$。
4. 可得最小曲面方程的狄利克雷问题有光滑解。
:::

::: exercise exr:eql-critical {level=2 compute=true}
外环的半径是$3$，高度是$0$。在网格上使用@alg:eql-newton，沿半径方向的步数分别为$16$、$32$和$64$。

1. 取一个水平的圆内环，半径为$1$，高度为$h$。利用最内侧三角形的斜率求出临界高度，并与$\operatorname{arcosh} 3$比较。
2. 倾斜内环，使其在$\theta$角处的高度为$h \, (1 + \frac12 \cos \theta)$。对于哪些$h$，@prop:eql-annulus能排除薄膜的存在？最高点处的斜率说明了什么？
:::

::: exercise exr:eql-lean-catenary {level=2 lean=true}
设$c > 0$。在 Lean 中证明悬链线$r(s) = c \cosh \frac sc$满足$\frac{r}{\sqrt{1 + (r')^2}} = c$。这就是第一积分@eq:eql-first-integral，其中的变量是高度$s$。
:::

## 谈谈它

1. 方案的第 2 步使用平面，而平面能解每一个方程$Qu = 0$。这种方法不用费力就能得到什么，又看不到什么？
2. 一个程序计算出了环上的薄膜，图像看起来不错。在你相信它之前，你会要求给出哪些数字？
3. Leray-Schauder 定理给出解，但不能计算解；冻结迭代法可以算出一个解。什么时候你会更愿意用前者？

项目：让程序@sec:eql-computing在内环附近加密网格。求出内环为椭圆时的临界高度，并把它随半轴比变化的曲线画出来。
