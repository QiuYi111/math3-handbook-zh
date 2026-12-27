---
title: 练习
---

::: exercise exr:mcont-epsilon-delta {level=1}
不使用@prop:mcont-composition，只用$\varepsilon$和$\delta$证明这些映射是连续的。

1. 证明乘积映射$(x, y) \mapsto xy$从$\mathbb{R}^2$（赋以$d_\infty$）到$\mathbb{R}$，在点$(a, b)$处连续。使用$xy - ab = (x - a) y + a (y - b)$。
2. 对$(0, \infty)$上的映射$x \mapsto 1/x$，在点$a$处证明：当$\delta = \min(a/2, a^2 \varepsilon / 2)$时结论成立。
3. 映射$(x, y) \mapsto \max(x, y)$从$\mathbb{R}^2$（赋以$d_\infty$）到$\mathbb{R}$。证明它是 Lipschitz 映射，Lipschitz 常数为$1$。
:::

::: exercise exr:mcont-evaluation-lipschitz {level=1}
设$C[0, 1]$赋以一致距离$d_\infty$。

1. 证明$f \mapsto f(0) + f(1)$是 Lipschitz 映射，Lipschitz 常数为$2$，且不存在更小的常数满足条件。
2. 证明$f \mapsto \max_{[0, 1]} f$是 Lipschitz 映射，Lipschitz 常数为$1$。
3. 证明$f \mapsto \int_0^1 f(t)^2\, dt$是连续的，且它不是利普希茨映射。使用常数函数$f = c$。
:::

::: exercise exr:mcont-half-line {level=1}
1. 证明$x \mapsto x/(1 - x)$是从$(0, 1)$到$(0, \infty)$的同胚，并求其反函数。
2. 找出一个从$(0, 1)$到$\mathbb{R}$的同胚，该同胚由第1部分中的映射以及对数函数构造而成。
3. 证明开单位圆盘$\mathbb{R}^2$与$\mathbb{R}^2$是同胚的，映射为$x \mapsto x/(1 - d_2(x, 0))$。
:::

::: exercise exr:mcont-distance-continuous {level=2}
设$X$为一个度量空间，给$X \times X$赋予乘积度量$d_1((x, y), (x', y')) = d(x, x') + d(y, y')$（@def:ms-product-metric）。

1. 证明 $|d(x, y) - d(x', y')| \le d(x, x') + d(y, y')$。推得距离 $d \colon X \times X \to \mathbb{R}$ 是一个 Lipschitz 映射，其常数为 $1$。
2. 推导出$x_n \to x$和$y_n \to y$蕴含$d(x_n, y_n) \to d(x, y)$。
3. 证明对角线$\{ (x, x) : x \in X \}$在$X \times X$中是闭集。
:::

::: exercise exr:mcont-lipschitz-uniform {level=2}
1. 证明：将常数为$L_1$的利普希茨映射与常数为$L_2$的利普希茨映射复合后，所得映射是常数为$L_1 L_2$的利普希茨映射。
2. 证明一个具有某个指数$\alpha$的霍尔德连续映射是均匀连续的。
3. 设$f \colon [a, b] \to \mathbb{R}$满足$|f(x) - f(y)| \le C |x - y|^\alpha$且$\alpha > 1$。证明$f$可微，其导数为$f' = 0$，并推得$f$为常数。
4. 证明：在有界度量空间上，一个关于指数$\alpha$的霍尔德连续映射，对于每个指数$\beta < \alpha$都是霍尔德连续的。
:::

::: exercise exr:mcont-square-not-uniform {level=2}
1. 证明 $f(x) = x^2$ 在 $\mathbb{R}$ 上不是一致连续的，以点 $n$ 和 $n + 1/n$ 为例。
2. 求$x^2$在$[-R, R]$上的连续模，并验证其趋近于$0$。
3. 证明$\sin(1/x)$在$(0, 1]$上不是一致连续的，而$x \sin(1/x)$是一致连续的。
4. 证明$\sqrt{x}$在$[0, \infty)$上是一致连续的，但在此区间上不是利普希茨函数。
:::

::: exercise exr:mcont-closed-graph {level=2}
映射$f \colon X \to Y$的图像是集合$G = \{ (x, f(x)) : x \in X \}$，它是$X \times Y$的子集，赋以乘积度量$d_1$。

1. 证明连续映射的图形是闭集。
2. 设当$x \ne 0$时$f(x) = 1/x$，且$f(0) = 0$。证明$f$的图像在$\mathbb{R}^2$中为闭集，并且$f$不连续。
3. 设$Y$为紧集，且$f$的图像为闭集。证明$f$连续。取$x_n \to x$，并证明$f(x_n)$的每一子列都有一个进一步的子列收敛于$f(x)$。
:::

::: exercise exr:mcont-pasting {level=2}
1. 设$X = A \cup B$，且$A$与$B$为闭集；设$f \colon X \to Y$在$A$上和$B$上连续。证明$f$连续，并满足@thm:mcont-open-preimage中的（3）。
2. 证明当$A$和$B$为开集时，结论同样成立。
3. 以$X = \mathbb{R}$为例，说明当$A$为闭集而$B$为开集时，该命题不成立。
4. 证明这个映射是连续的：它在$[0, 1]$上为$x \mapsto x$，在$[1, 2]$上为$x \mapsto 2 - x$。
:::

::: exercise exr:mcont-lean {level=2 lean=true}
在 Mathlib 中，`Continuous f`表示`f`是连续的，`LipschitzWith K f`表示`f`是 Lipschitz 映射，Lipschitz 常数为`K`。在 Lean 中证明$x \mapsto d(x, p)$在度量空间上连续，且由`Continuous.dist`给出；并证明距离函数在$X \times X$上连续，且由`continuous_dist`给出。证明 Lipschitz 映射连续，且由`LipschitzWith.continuous`给出。然后由`Metric.continuous_iff`推出用$\varepsilon$和$\delta$表述的连续性。
:::

::: lean exr:mcont-lean
:::

::: exercise exr:mcont-closed-map {level=3}
如果对$X$的每个闭集$F$，$f(F)$都在$Y$中为闭集，则称映射$f \colon X \to Y$是闭的。

1. 证明从紧空间到度量空间的连续映射是闭映射。
2. 证明闭的连续双射是同胚。由此再次得到@thm:mcont-compact-bijection。
3. 证明@ex:mcont-circle-bijection的映射$f$不是闭映射，并取$[0, 2\pi)$中的闭集$[\pi, 2\pi)$。
4. 证明从$\mathbb{R}^2$到$\mathbb{R}$的投影$(x, y) \mapsto x$不是闭映射，以双曲线$xy = 1$为例。证明当$K$为紧集时，该投影在$\mathbb{R} \times K$上的限制是闭映射。
:::

::: exercise exr:mcont-heine-cantor-lebesgue {level=3}
用勒贝格数证明@thm:mcont-heine-cantor。设$f \colon K \to Y$在紧空间$K$上连续，且$\varepsilon > 0$。

1. 证明集合$U_x = f^{-1}(B(f(x), \varepsilon/2))$（其中$x \in K$）构成$K$的一个开覆盖。
2. 设 $\delta$ 为这个覆盖的勒贝格数（@thm:cpt-lebesgue-number）。证明 $d(y, z) < \delta$ 蕴含 $d(f(y), f(z)) < \varepsilon$。
3. 解释该证明在$(0, 1]$上对$f(x) = 1/x$为何失效。
:::

::: exercise exr:mcont-circle-interval {level=3}
设$S$为$\mathbb{R}^2$中的单位圆。本题通过去掉一个点，说明$S$与$[0, 1]$不同胚，尽管两者都是紧致的。

1. 假设$h \colon S \to [0, 1]$是同胚，且设$p \in S$满足$h(p) = \tfrac12$。证明存在一个连续映射$\gamma \colon [0, 1] \to S$，使得$p$不在其像中，且$h(\gamma(0)) < \tfrac12$和$h(\gamma(1)) > \tfrac12$。使用圆的一段弧。
2. 将中间值定理（@thm:intermediate-value）应用于$h \circ \gamma$，得出矛盾。
3. 同样地，证明$\mathbb{R}^2$和$\mathbb{R}$不是同胚的。
4. 证明$[0, 1]$与$[0, 1)$不是同胚的，且$(0, 1)$与$[0, 1)$不是同胚的。
:::

::: exercise exr:mcont-totally-bounded-image {level=3}
1. 设$f \colon X \to Y$一致连续，设$A \subseteq X$完全有界。证明$f(A)$完全有界。
2. 证明连续映射不一定把一个完全有界集映为完全有界集。
3. 推导出：$\mathbb{R}^m$的有界集上的连续函数是一致连续且有界的。
4. 设$f \colon (0, 1) \to \mathbb{R}$一致连续。证明$f$可延拓为$[0, 1]$上的连续函数，且满足@thm:cmpl-extension。
:::

::: exercise exr:mcont-distance-compact-closed {level=3}
对于度量空间中非空集合$A$和$B$，设$d(A, B) = \inf \{ d(a, b) : a \in A, b \in B \}$。

1. 设$K$和$L$为非空紧集。证明存在点$a \in K$和$b \in L$，使得$d(a, b) = d(K, L)$成立。
2. 设$K$为紧集，$F$为$\mathbb{R}^m$中的闭集，二者均非空。证明存在点$a \in K$和$b \in F$，使得$d(a, b) = d(K, F)$成立。考虑$F$中到$K$的距离不超过$d(K, F) + 1$的点构成的闭有界集。
3. 证明第2部分在$\ell^2$中不成立。使用集合$K = \{ 0 \}$和点$(1 + 1/n) e^{(n)}$。
:::

::: exercise exr:mcont-tietze {level=4 source=tietze1915}
蒂策于1915年证明：度量空间闭集上的连续函数可延拓到整个空间；当函数有界时，延拓保持相同的界。设$A$是度量空间$X$中的一个非空闭集，并设$f \colon A \to [-1, 1]$连续。

1. 设$u \colon A \to [-c, c]$连续，且$c > 0$成立。证明存在一个连续函数$v \colon X \to [-c/3, c/3]$，使得对所有$x \in A$有$|u(x) - v(x)| \le 2c/3$。用@prop:mcont-urysohn表示$u \le -c/3$成立的集合和$u \ge c/3$成立的集合，并考虑其中一个集合为空的情况。
2. 不断应用第1部分，先对$f$应用，再对误差应用，得到连续的$v_n \colon X \to \mathbb{R}$，使得在$A$上$|v_n| \le \tfrac13 (\tfrac23)^{n-1}$和$|f - (v_1 + \dots + v_n)| \le (\tfrac23)^n$成立。
3. 证明$F = \sum_n v_n$是$X$上的连续函数，取值在$[-1, 1]$中，且在$A$上满足$F = f$。关于连续性，将$F$与一个球上的部分和比较，并用$\varepsilon/3$的论证。
4. 设$f \colon A \to \mathbb{R}$连续且无界。证明$f$可延拓为$X$上的连续函数。对$\mathbb{R}$到$(-1, 1)$的同胚与$f$的复合映射应用第3部分，并在该延拓取值为$\pm 1$的闭集上修正它。
:::

::: exercise exr:mcont-hilbert-curve {level=4 source=hilbert1891}
希尔伯特于1891年给出了一个从$[0, 1]$到正方形$Q = [0, 1]^2$上的连续满射。对于$n \ge 0$，将$Q$分割成$4^n$个边长为$2^{-n}$的闭正方形，并将$[0, 1]$分割成$4^n$个区间$I_{n,k} = [k 4^{-n}, (k + 1) 4^{-n}]$。希尔伯特将这些正方形排成$Q_{n,0}, \dots, Q_{n,4^n - 1}$，使得相邻编号的两个正方形共有一条边，并且$Q_{n,k}$是$Q_{n+1,4k}, \dots, Q_{n+1,4k+3}$的并集。这样的列表视为给定。

1. 对于每一个$n$，设$h_n \colon [0, 1] \to Q$为一个连续映射，满足对每个$k$都有$h_n(I_{n,k}) \subseteq Q_{n,k}$，例如连接正方形中心的多边形。证明对$m \ge n$及所有$t$有$d_2(h_m(t), h_n(t)) \le \sqrt 2 \cdot 2^{-n}$。
2. 推导出$h_n$一致收敛于连续映射$h \colon [0, 1] \to Q$，且$h(I_{n,k}) \subseteq Q_{n,k}$。
3. 证明$h$是满射。利用@thm:mcont-compact-image，证明$h([0, 1])$是闭集，且与每个正方形$Q_{n,k}$相交。
4. 证明当$|s - t| \le 4^{-n}$时$d_2(h(s), h(t)) \le \sqrt 5 \cdot 2^{-n}$成立。由此推出$h$是指数为$\tfrac12$的赫尔德连续映射。
5. 利用@thm:mcont-compact-bijection，以及@exr:mcont-circle-interval的方法，证明$h$不是单射。
:::

::: exercise exr:mcont-modulus-compute {level=2 compute=true}
1. 为@alg:mcont-modulus编写一个程序。在$\sqrt{x}$上，于点$i/1024$（$i = 0, \dots, 1024$）处检验该程序，将结果与$\omega(\delta) = \sqrt{\delta}$比较，再用随机数据检验所有点对。
2. 设$f(x) = x \log x$定义在$[0, 1]$上，且$f(0) = 0$。计算点$i/4096$处的样本，对步长$\delta = 2^{-k}$（$k = 2, \dots, 10$）计算连续模。将其与$\delta \log(1/\delta)$比较，并对点$(\log \delta, \log \omega(\delta))$拟合一条直线。$f$是利普希茨函数吗？它是指数为$\tfrac12$的赫尔德连续函数吗？
3. 设$W(x) = \sum_{k=0}^{11} 2^{-k/2} \cos(2^k \pi x)$。对$W$重复第2部分，并将斜率与$\tfrac12$比较。
:::
