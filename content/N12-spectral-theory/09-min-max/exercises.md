---
title: 练习
---

::: exercise exr:mmax-interval-trial {level=1}
设$A$为$(0, 1)$上的狄利克雷拉普拉斯算子，其形式$q(u) = \lVert u' \rVert^2$定义在$H_0^1(0, 1)$上，且$\mu_1 = \pi^2$。计算$u(x) = x(1 - x)$和$u(x) = \sin \pi x + b \sin 3\pi x$的瑞利商，并解释为何二者都至少为$\pi^2$。
:::

::: exercise exr:mmax-two-dimensional {level=1}
设$L \subset Q(A)$的维数为$2$。由@eq:mmax-mu可知，$\mu_2(A)$至多等于$q(u)/\lVert u \rVert^2$在$L$上的最大值。对于$(0, 1)$的狄利克雷拉普拉斯算子以及$x(1 - x)$与$x(1 - x)(1 - 2x)$张成的空间，证明该最大值为$42$，并与$4\pi^2$比较。
:::

::: exercise exr:mmax-intervals {level=1}
设 $(a, b) \subset (c, d)$。证明通过 $0$ 的扩展将 $H_0^1(a, b)$ 映射到 $H_0^1(c, d)$ 且保持形式，并将 @cor:mmax-monotone 的第2部分与特征值 $\pi^2 k^2 / (b - a)^2$ 对比验证。
:::

::: exercise exr:mmax-square-count {level=1}
对于单位正方形上的狄利克雷拉普拉斯算子，证明$N(\lambda)$是满足$j^2 + k^2 < \lambda / \pi^2$的整数对$j, k \ge 1$的个数。计算$N(100)$和$N(200)$，并将其与$\lambda / (4\pi)$进行比较。
:::

::: exercise exr:mmax-core {level=2}
@prop:mmax-core需要形式核心，而不仅需要稠密子空间。设$A = -\Delta_{(0,1)}^N$为$(0, 1)$的诺伊曼拉普拉斯算子，其形式$\lVert u' \rVert^2$定义在$H^1(0, 1)$上，特征值为$\pi^2 (k - 1)^2$；并设$C = C_c^\infty(0, 1)$，它在$L^2(0, 1)$中稠密。

1. 证明：当$C$取此值时，@prop:mmax-core的右边是$\pi^2 k^2$，因此该公式不成立。
2. 找出@prop:mmax-core的证明中失效的步骤，并说明$C$不是$A$的形式核心。
:::

::: exercise exr:mmax-monotone {level=2}
证明@cor:mmax-monotone。第 1 部分对$A$使用@eq:mmax-mu，对$A'$使用@prop:mmax-core，并在$q'$的形式核心的各子空间上进行；第 2 部分证明以取值为$0$的方式延拓，会把$Q_U$映到$Q_V$中并保持形式。
:::

::: exercise exr:mmax-ritz {level=2}
证明@prop:mmax-ritz。对$h$的前$k$个特征向量张成的空间，用@eq:mmax-mu处理$A$；并对$A$分别压缩到$L$和$L'$，使用@thm:man-courant-fischer。
:::

::: exercise exr:mmax-hydrogen {level=2}
设$H = -\Delta - 1/|x|$在$\mathbb{R}^3$上。

1. 检查@ex:mmax-gaussian中$u_a = e^{-a|x|^2/2}$的三个积分。
2. 对于$u = e^{-b|x|}$且$b > 0$，说明它属于$H^1(\mathbb{R}^3) = Q(H)$，证明$q(u)/\lVert u \rVert^2 = b^2 - b$。求出最佳的$b$，并证明$e^{-|x|/2}$是$H$的特征函数，特征值为$-\frac14$。
:::

::: exercise exr:mmax-triangle {level=2}
设 $S = (0, 1)^2$，设 $T = \{ (x, y) \in S : y < x \}$。

1. 证明对每一个$k$都成立$\mu_k(-\Delta_T) \ge \mu_k(-\Delta_S)$。
2. 证明：$\sin \pi j x \sin \pi k y - \sin \pi k x \sin \pi j y$与$j > k \ge 1$在$\partial T$上为零，并且是$-\Delta_T$的特征函数。
3. 将$u \in Q_T$按$u(y, x) = -u(x, y)$延拓到$S$。在$Q_S$的反对称函数上应用极小极大原理，证明$\mu_1(-\Delta_T) = 5\pi^2$。
:::

::: exercise exr:mmax-temple {level=3}
@thm:mmax-temple的这个双边形式归功于加藤。设$A$为自伴算子，设$u \in D(A)$满足$\lVert u \rVert = 1$、$e = \langle u, A u \rangle$和$\delta^2 = \lVert A u \rVert^2 - e^2$，并设$\alpha < e < \beta$满足$\sigma(A) \cap (\alpha, \beta) = \{ \mu \}$。

1. 将$(t - \alpha)(t - \beta)$与$\mu_u$相乘并积分，证明：若$\delta^2 < (e - \alpha)(\beta - e)$，则$\mu_u((\alpha, \beta)) > 0$。
2. 分别将$(t - \mu)(t - \beta)$和$(t - \mu)(t - \alpha)$积分，证明$e - \frac{\delta^2}{\beta - e} \le \mu \le e + \frac{\delta^2}{e - \alpha}$。
3. 证明@thm:mmax-temple是左不等式的$\alpha < \inf \sigma(A)$情形。
:::

::: exercise exr:mmax-square-well {level=3}
设 $H_\lambda = -\frac{d^2}{dx^2} - \lambda \mathbf{1}_{(-1, 1)}$ 与 $\lambda > 0$。

1. 对于$j \ge 1$，令$\varphi_j(x) = \sin(j\pi(x + 1)/2)$在$(-1, 1)$上成立，在外部为$0$。用@lem:mmax-glazman证明：$N(0, H_\lambda)$至少等于满足$j\pi/2 < \sqrt\lambda$的$j \ge 1$的个数。
2. 证明：负特征值$-\kappa^2$对应的特征函数要么是偶函数，满足$k \tan k = \kappa$，要么是奇函数，满足$-k \cot k = \kappa$；其中$k^2 + \kappa^2 = \lambda$且$0 < k < \sqrt\lambda$。
3. 由此推出：$H_\lambda$的负特征值个数恰好等于满足$j\pi/2 < \sqrt\lambda$的整数$j \ge 0$的个数。与第1部分比较。
:::

::: exercise exr:mmax-weak-existence {level=3}
设$V$为实数且有界，满足$\int |V| \, dx < \infty$和$c = -\int V \, dx > 0$，对$\int |x| |V| \, dx$不做任何假设。使用试探函数$e^{-\varepsilon |x|}$及控制收敛定理，证明对每一个$\lambda > 0$，$H_\lambda = -\frac{d^2}{dx^2} + \lambda V$都有负特征值，并且$\mu_1(H_\lambda) \le -\frac{\lambda^2 c^2}{4} + o(\lambda^2)$当$\lambda \to 0$时成立。
:::

::: exercise exr:mmax-two-dimensions {level=3 source=simon1976}
在二维中，弱势阱也能产生束缚态，但能量指数级地小 [@simon1976]。设$V$为有界的实值函数，支集在单位圆盘内，且$c = -\int V \, dx > 0$；令$H = -\Delta + \lambda V$定义在$H^2(\mathbb{R}^2)$上，其中$\lambda > 0$。

1. 证明 $\sigma_{ess}(H) = [0, \infty)$。
2. 对于$R > 1$，令$\varphi = 1$在$|x| \le 1$上成立，$\varphi = 1 - \log |x| / \log R$在$1 \le |x| \le R$上成立，外部为$\varphi = 0$。证明$\varphi \in H^1(\mathbb{R}^2)$满足$\lVert \nabla \varphi \rVert^2 = 2\pi / \log R$，且$\lVert \varphi \rVert^2 \le \pi R^2$。
3. 选取$R$，证明$H$有负特征值$E \le -\frac{\lambda c}{2\pi} e^{-8\pi/(\lambda c)}$。
4. 为什么这里的$e^{-\varepsilon |x|}$在@prop:mmax-weak-coupling中不起作用？
:::

::: exercise exr:mmax-weyl-box {level=3}
设 $R = (0, a) \times (0, b)$。

1. 证明$N(\lambda, -\Delta_R)$和$N(\lambda, -\Delta_R^N)$都等于$\frac{ab}{4\pi} \lambda + O(\sqrt\lambda)$，方法是计算椭圆四分之一中的格点数。
2. 设$U$为网格$2^{-j} \mathbb{Z}^2$中边长为$2^{-j}$的有限个闭方格的并集的内部。使用@thm:mmax-bracketing可证明$N(\lambda, -\Delta_U) / \lambda \to |U| / (4\pi)$当$\lambda \to \infty$时成立。
3. 设$U$有界且开，假设与$\partial U$相交的网格正方形$2^{-j} \mathbb{Z}^2$的总面积趋于$0$。证明$N(\lambda, -\Delta_U) / \lambda \to |U| / (4\pi)$。这是韦伊定律，不含@eq:eei-weyl-two中的下一项。
:::

::: exercise exr:mmax-fischer1905 {level=4 source=fischer1905}
菲舍尔 [@fischer1905] 和库朗 [@courant1920] 也使用了该原理的极大极小形式。设$A$为自伴且从下方有界，其形式为$q$。

1. 证明：对每个$k \ge 1$成立
$$ \mu_k(A) = \sup_{y_1, \ldots, y_{k-1} \in \mathcal{H}} \ \inf \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in Q(A) , \ u \ne 0 , \ u \perp y_1, \ldots, y_{k-1} \Big\} . $$
对于“$\ge$”，将$k$维子空间与$y_j$的补集相交。对于“$\le$”，取特征向量作为$y_j$；若特征向量不足，则使用$E((-\infty, \mu_k - \varepsilon))$。
2. 设$\mu_k(A; z_1, \ldots, z_m)$为@eq:mmax-mu在$Q(A) \cap \{ z_1, \ldots, z_m \}^\perp$的子空间上的最小-最大值。证明$\mu_k(A) \le \mu_k(A; z_1, \ldots, z_m) \le \mu_{k+m}(A)$。
:::

::: exercise exr:mmax-temple1928 {level=4 source=temple1928}
坦普尔 [@temple1928] 注意到，用同样的数据无法改进他的界。沿用@thm:mmax-temple的记号。

1. 设$\nu$为一个特征值。证明：当$u$属于$\mu_1$的一个特征向量与$\nu$的一个特征向量张成的空间时，@eq:mmax-temple的左不等式取等号。
2. 给定数$e < \nu$和$s > e^2$。证明：$\{ \mu_1 \} \cup [\nu, \infty)$上存在一阶矩为$e$、二阶矩为$s$的概率测度，当且仅当$e - (s - e^2)/(\nu - e) \le \mu_1 < e$。
3. 由此推出：仅依赖于$e$、$\lVert A u \rVert^2$和$\nu$的$\mu_1$的任何下界，都不会比坦普尔的下界更好。
:::

::: exercise exr:mmax-compute-quartic {level=2 compute=true}
用`examples/N12/minmax`中的`Quartic`，计算$-\frac{d^2}{dx^2} + x^4$的瑞利–里茨界和坦普尔界，取$n = 2, 4, \ldots, 30$个埃尔米特函数。找出使下界为正的最小$n$，以及使上下界一致到$10^{-5}$的最小$n$。然后用`Temple`代替`Nu`，并以真值$\mu_2 = 3.7996730298$替换，测量下界改善了多少。
:::

::: exercise exr:mmax-lean-top {level=2 lean=true}
设`E`为非平凡的有限维实内积空间，`T : E →ₗ[ℝ] E`满足`T.IsSymmetric`。这是@thm:man-courant-fischer的最高特征值。在 Lean 中用 Mathlib 证明：`⟪T x, x⟫ / ‖x‖ ^ 2`在`x ≠ 0`上的上确界是`T`的特征值，使用`LinearMap.IsSymmetric.hasEigenvalue_iSup_of_finiteDimensional`。
:::

## 谈谈它

- 每一个试探函数都会给出一个上界，而下界则需要了解整个谱的情况。
- 高斯函数对氢原子基态的误差为$15$%，对四次势的误差为$2$%。真特征函数的形状中，什么决定了这一点？
- 为什么弱势阱在一维和二维中能产生束缚态，在三维中却不能？把答案与哈代不等式联系起来。
- 项目：用@thm:mmax-bracketing和$3 \cdot 4^j$个方格，计算 L 形区域的$N(\lambda, -\Delta_U)$的上下界，并观察$N(\lambda)/\lambda$趋于$\frac{3}{4\pi}$的速度。
