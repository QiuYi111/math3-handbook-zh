---
title: 练习
---

::: exercise exr:ncvx-quartic-critical {level=1}
求$f(x) = x^4 - 2x^2$的临界点及其类型，并求出这些点处$f$和$f''$的值。其中哪些是全局最小值点？然后对$g(x) = 3x^4 - 4x^3$做同样的分析，并说明$g$有一个临界点，在该点处$g'' = 0$，它既不是极小值点也不是极大值点。
:::

::: exercise exr:ncvx-saddle-critical {level=1}
设$f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$如@eq:ncvx-saddle所示。

1. 求$f$的临界点以及每个临界点处的海森矩阵。证明$f \ge -\frac14$。
2. 找出海森矩阵不为半正定的点的集合。
3. 比较$f$在两个极小值点中点处的值与$f$在极小值点处的值，由此得出$f$不是凸函数。
:::

::: exercise exr:ncvx-pl-not-convex {level=1}
设 $f(x) = x^2 + 3 \sin^2 x$。

1. 求集合$x$与$f''(x) < 0$的交集。
2. 证明$0$是$f$的唯一极小值点。
3. 说明在PL不等式下，每个临界点都是全局最小值点。由此推出$x^4 - 2x^2$对任何$\mu > 0$都不满足PL不等式。
:::

::: exercise exr:ncvx-strongly-convex-pl {level=2}
由@eq:cvxf-strong-lower证明@prop:ncvx-strongly-convex-pl：在$y$上最小化右边的式子。然后设$f$是L-光滑的非常数函数，且满足常数为$\mu$的PL不等式。利用@eq:cvxf-sufficient-decrease证明$\mu \le L$。给出两个满足PL不等式但不是强凸的函数。
:::

::: exercise exr:ncvx-pl-example {level=2}
完成$f(x) = x^2 + 3 \sin^2 x$中@prop:ncvx-pl-example的证明。证明$f(x) \le 4x^2$，并分别对计划中的三种范围证明$\lvert f'(x) \rvert \ge \lvert x \rvert/2$。由此推出取$\mu = \frac{1}{32}$的PL不等式。
:::

::: exercise exr:ncvx-rayleigh-critical {level=2}
设$A$为对称$n \times n$矩阵，且$R(x) = x^{\mathsf T} A x$在单位球面上。

1. 用正文中的定义证明：$x$是$R$在球面上的临界点，当且仅当存在数$\lambda$使$Ax = \lambda x$成立，并且此时$\lambda = R(x)$。与极小值点处约束$x^{\mathsf T} x = 1$的条件@thm:kkt-licq作比较。
2. 设$A$的行向量为$(2, 1)$和$(1, 2)$。令$x = (\cos \theta, \sin \theta)$，并把$R$写成$\theta$的函数。求它的临界点及其类型，并与$A$的特征向量作比较。
:::

::: exercise exr:ncvx-factorization {level=2}
设$f(u, v) = (uv - 1)^2$在$\mathbb{R}^2$上。

1. 求$f$的所有临界点，并证明每一个局部极小值点都是全局极小值点。
2. 求双曲线 $uv = 1$上某点的海森矩阵。为何它是奇异的？
3. 证明步长为$t$的梯度下降把直线$u = -v$映到它自身。从$(s, -s)$出发时，对哪些步长它会收敛到原点？
4. 证明$f(cu, v/c) = f(u, v)$对$c \ne 0$成立。这得到正文中的哪个矩阵$G$？
:::

::: exercise exr:ncvx-piyavskii-hand {level=2}
用$\varepsilon = 10^{-4}$手动对$f(x) = \lvert x - 0.3 \rvert$在$[0, 1]$上运行@alg:ncvx-piyavskii。

1. 用$L = 1$证明第三个点是$0.3$，且该方法在三次求值后停止。
2. 用$L = 2$求接下来的两个点，并求四次求值后锯齿波的最优值和最小值。若两个间隙的最小值相同，取左边的那个。
:::

::: exercise exr:ncvx-branch-bound-hand {level=2}
解这个整数规划问题
$$ \text{maximize} \quad 3x_1 + 2x_2 \quad \text{subject to} \quad 2x_1 + 2x_2 \le 9 , \quad 3x_1 + x_2 \le 9 , \quad x_1, x_2 \ge 0 \text{ integers} $$
用@alg:ncvx-branch-bound求解每个松弛问题，手动从顶点求解，按深度优先搜索树，先探索子节点$x_j \le \lfloor x_j \rfloor$，并画出每个节点结局的树。把最优解与根松弛的取整解作比较。
:::

::: exercise exr:ncvx-gd-stationary-proof {level=3}
证明@thm:ncvx-gd-stationary。然后说明迭代点满足$\sum_{j \ge 0} \lVert \nabla f(x_j) \rVert^2 < \infty$，因此对每一步$t \in (0, 2/L)$都有$\nabla f(x_k) \to 0$。
:::

::: exercise exr:ncvx-pl-linear-proof {level=3}
证明@thm:ncvx-pl-linear，并说明可以取$C = \sqrt{2(f(x_0) - f_{\inf})/L} / (1 - q)$。
:::

::: exercise exr:ncvx-rayleigh-landscape-proof {level=3}
证明@thm:ncvx-rayleigh-landscape。同时说明$\pm v_i$在球面上是$R$的局部最大值点当且仅当$i = 1$，是局部最小值点当且仅当$i = n$。
:::

::: exercise exr:ncvx-piyavskii-count-proof {level=3}
证明@prop:ncvx-piyavskii-count。对于第2部分，显式写出两个相邻点之间的鼓包函数，并证明它是L-Lipschitz的。
:::

::: exercise exr:ncvx-lojasiewicz {level=4 source=lojasiewicz1963}
S. Łojasiewicz 证明了实解析函数的@eq:ncvx-lojasiewicz[@lojasiewicz1963]。一元函数中的三种情形说明指数衡量的是什么。

1. 设$p$是一个满足$p(0) = p'(0) = 0$且不恒为零的多项式，设$m \ge 2$是它在$0$处零点的阶数。证明在$0$附近@eq:ncvx-lojasiewicz成立，且$\theta = 1 - 1/m$。
2. 设$f(x) = e^{-1/x^2}$定义于$x \ne 0$，且$f(0) = 0$。此函数光滑但不是解析的。证明在$0$附近对每个$\theta \in [\frac12, 1)$都有@eq:ncvx-lojasiewicz不成立。
3. 用步长$t$对$f(x) = x^4$运行梯度下降，从$x_0 > 0$出发，且$8t x_0^2 \le 1$。证明$x_0^{-2} + 8tk \le x_k^{-2} \le x_0^{-2} + 24tk$，从而$x_k$的阶为$k^{-1/2}$。这与指数$\theta = \frac34$有何关系？
:::

::: exercise exr:ncvx-murty-kabadi {level=4 source=murty1987}
K. G. Murty 和 S. N. Kabadi 通过从子集和问题归约证明了@thm:ncvx-local-min-hard[@murty1987]。

1. 证明$D$是协正的，当且仅当$x^{\mathsf T} D x$在单纯形$\{ x \ge 0 : x_1 + \dots + x_n = 1 \}$上的最小值至少为$0$。
2. 证明一个对称矩阵$2 \times 2$，其第$(a, b)$行和第$(b, c)$行中的元素为$a$、$b$和$c$，当且仅当$a \ge 0$、$c \ge 0$和$b \ge -\sqrt{ac}$时，该矩阵是协正的。
3. 若$D$的元素均为整数且不是余正的，则存在一个元素均为有理数的$x \ge 0$，满足$x^{\mathsf T} D x < 0$。为什么给定$x$后，问题“$D$不是余正的吗？”就容易检验了？关于判定这样的$x$是否存在，Murty 和 Kabadi 证明了什么？
:::

::: exercise exr:ncvx-random-starts-compute {level=2 compute=true}
从$[-2, 2]^2$中的$1000$个随机起点出发，以随机种子$12$对@eq:ncvx-saddle运行梯度下降，步数分别为$t = \frac14$和$t = \frac12$。统计终点在$(0, 1)$、在$(0, -1)$、以及相对起点位于直线$y = 0$另一侧的起点数。求迭代点落在鞍点$\frac12$范围内的次数的平均值和最大值。用$y$中单步的映射$\varphi$解释这些计数。在正方形上取一步$t > 1/L$，会破坏@thm:ncvx-saddle-measure-zero的结论吗？
:::

::: exercise exr:ncvx-piyavskii-compute {level=2 compute=true}
在$[0, 1]$上对$f(x) = \cos(20 \pi x) + (x - 0.62)^2$运行 Piyavskii 算法，精度$\varepsilon = 10^{-4}$，先取$L = 65$，再取$L = 130$。比较两种情况的函数求值次数，并与@prop:ncvx-piyavskii-count中的上界比较。为什么$L$越大，求值次数越多，即使两个值都是有效的 Lipschitz 常数？
:::

::: exercise exr:ncvx-lean-cubic {level=2 lean=true}
函数$x^3$在$0$处有一个临界点，该点不是局部极小值点。在Lean中证明：`simp`计算了导数，第二部分取球域`Metric.eventually_nhds_iff`内的点$-\varepsilon/2$。
```lean
import Mathlib
theorem ncvx_cube_critical :
    deriv (fun x : ℝ => x ^ 3) 0 = 0 ∧ ¬ IsLocalMin (fun x : ℝ => x ^ 3) 0 := by
  sorry
```
:::

::: lean exr:ncvx-lean-cubic
:::
