---
title: 紧算子
---

N3 定义了赋范空间之间的紧算子$T \colon X \to Y$：闭单位球的像相对紧致（@def:asc-compact-operator）。等价地，对于$X$中的每个有界序列$(x_n)$，序列$(T x_n)$都有收敛子列。N3 还证明：核连续的积分算子在$C[a, b]$上是紧的（@thm:asc-integral-operator）；紧算子在算子范数下的极限，若映入巴拿赫空间，仍是紧的（@prop:asc-compact-limit）。本节补充紧算子的代数性质以及主要的例子与反例。

## 有限秩

在$\mathbb{R}^3$中，每个线性映射都是紧的，因为闭有界集是紧集。@fig:fred-ellipsoid展示了对角映射如何作用于单位球。对角算子$D(x_1, x_2, x_3, \ldots) = (x_1, x_2/2, x_3/3, \ldots)$作用于$\ell^2$，由@ex:asc-compact-operators可知它是紧的；它在无穷多个坐标轴上的作用方式相同。单位球在它作用下的像，沿后面的坐标轴越来越细。

::: figure fig:fred-ellipsoid {fig=n7-fred-ellipsoid width=0.95}
左：$\mathbb{R}^3$的单位球。右：在条目$1$、$\frac12$和$\frac14$构成的对角映射作用下的像，是一个半轴为$1$、$\frac12$和$\frac14$的椭球。无限维空间中的紧算子将球映射到一个集合，其半轴或宽度趋于$0$。
:::

::: definition def:fred-finite-rank (有限秩算子)
设$X$和$Y$为赋范空间。若算子$F \in B(X, Y)$的像空间维数有限，则称其为**有限秩算子**。该维数即为$F$的秩。
:::

::: lean def:fred-finite-rank
:::

有限秩算子是紧算子（@ex:asc-compact-operators）。设$y_1, \dots, y_m$为$F$的像空间的一组基，并写出$F x = \sum_i f_i(x) \, y_i$。向量在该基下的坐标在像空间上连续，因为有限维空间中的所有范数等价。因此每个$f_i$都是有界泛函。反之，每个满足$f_i \in X^*$和$y_i \in Y$的映射$x \mapsto \sum_i f_i(x) \, y_i$都是有限秩算子。第9.1节中的算子$A$是$f \mapsto \langle x, f \rangle \, x$，秩为$1$。

::: proposition prop:fred-ideal (紧算子构成一个闭理想)
设$X$、$Y$和$Z$为巴拿赫空间。

1. 从$X$到$Y$的紧算子构成$B(X, Y)$的一个闭子空间。
2. 设$T \in B(X, Y)$为紧算子，$R \in B(W, X)$和$Q \in B(Y, Z)$为有界算子，其中$W$为赋范空间。则$T R$和$Q T$都是紧算子。

特别地，紧算子$X$的全体构成$B(X)$的一个闭双边理想。
:::

::: proof
1. 设$T_1$和$T_2$为紧算子，$c \in \mathbb{K}$，且$(x_n)$有界。取一个子列使$T_1 x_n$收敛，再取一个进一步子列使$T_2 x_n$收敛。沿该子列，$(T_1 + c T_2) x_n$收敛。该集合的闭性由@prop:asc-compact-limit给出。
2. 设$(w_n)$在$W$有界。则$(R w_n)$在$X$有界，所以$(T R w_n)$存在收敛子列。设$(x_n)$在$X$有界，且设$T x_{n_k} \to y$。则$Q T x_{n_k} \to Q y$，因为$Q$连续。
:::

::: lean prop:fred-ideal
:::

## 在 L² 上的积分算子

::: example ex:fred-l2-kernels ($L^2$中的核产生紧算子)
设 $k \in L^2([0, 1]^2)$，设 $T_k$ 为其在 $L^2[0, 1]$（@prop:bop-kernel-bound）上的积分算子。将 $k$沿 $0$延拓至 $\mathbb{R}^2$后，应用 @thm:lsp-dense，可知存在阶梯函数 $s$，使$\lVert k - s \rVert_2$可以任意小。阶梯函数是有限个矩形 $I_i \times J_i$上的有限和（$s(x, y) = \sum_i c_i \mathbf{1}_{I_i}(x) \mathbf{1}_{J_i}(y)$形式）。其对应的算子 $T_s f = \sum_i c_i \big( \int_{J_i} f \big) \mathbf{1}_{I_i}$具有有限秩。由 @prop:bop-kernel-bound 可知 $\lVert T_k - T_s \rVert \le \lVert k - s \rVert_2$。因此 $T_k$ 是有限秩算子的极限，由 @prop:asc-compact-limit 可知它是紧算子。

$V$、$K$和$A$的核是有界的，因此它们位于$L^2([0, 1]^2)$中。所以$V$、$K$和$A$在$L^2[0, 1]$上是紧的。在$C[0, 1]$上，算子$K$和$A$由@thm:asc-integral-operator可知是紧的，而$V$由@exr:asc-volterra-compact可知是紧的。
:::

## 弱收敛

紧算子能改善序列的收敛性。@fig:fred-weak-norm以 $D$ 和单位向量为例展示了这一点。

::: figure fig:fred-weak-norm {fig=n7-fred-weak-norm width=0.95}
左：向量$e_n$是 $\ell^2$ 的单位向量，它们弱收敛于 $0$，且对每个 $n$ 有 $\lVert e_n \rVert = 1$。右：这些向量在对角算子$D$下的像$D e_n = e_n / n$；该对角算子的元素为 $1/n$。这些像的范数$1/n$趋于 $0$。
:::

::: proposition prop:fred-weak-to-norm (紧算子将弱极限映射为极限。)
设$X$和$Y$为赋范空间，$T \colon X \to Y$为紧算子。若在$X$中$x_n \rightharpoonup x$，则$\lVert T x_n - T x \rVert \to 0$。
:::

::: proof
对于$g \in Y^*$，泛函$g \circ T$在$X$上有界，所以$g(T x_n) \to g(T x)$。因此$T x_n \rightharpoonup T x$。假设$\lVert T x_n - T x \rVert$不趋于$0$。那么存在一个$\varepsilon > 0$和一个子序列，使得对每个$k$都有$\lVert T x_{n_k} - T x \rVert \ge \varepsilon$。序列$(x_n)$有界，界由@prop:wtop-bounded给出，因此存在一个进一步子序列，在范数下收敛于$T x_{n_{k_j}} \to y$。范数下的极限也是弱极限，而弱极限由@cor:hahn-separates-points唯一确定。所以$y = T x$，这与$\lVert T x_{n_k} - T x \rVert \ge \varepsilon$矛盾。
:::

::: lean prop:fred-weak-to-norm
:::

右移算子$S$在$\ell^p$上不是紧算子，因为$S e_n = e_{n+1}$和$\lVert e_{n+1} - e_{m+1} \rVert_p = 2^{1/p}$对$n \ne m$成立，所以$(S e_n)$没有收敛子列。同样的结论也适用于$p = \infty$与距离$1$的情况。乘法算子$M$也不是紧算子，且@prop:fred-weak-to-norm证明了这一点。函数$u_n(x) = \sqrt2 \sin(n \pi x)$在$L^2[0, 1]$中构成一组正交归一序列，因此$u_n \rightharpoonup 0$由@prop:wtop-orthonormal得出。分部积分可得
$$ \lVert M u_n \rVert^2 = \int_0^1 x^2 \big( 1 - \cos(2 n \pi x) \big) \, dx = \frac13 - \frac{1}{2 n^2 \pi^2} , $$
趋向于$\frac13$而非$0$。

## 有限秩算子的极限

在希尔伯特空间中，每一个紧算子都是有限秩算子的极限。证明将问题投影到有限网的张成空间上。

::: proposition prop:fred-finite-rank-limit (希尔伯特空间中的有限秩逼近)
设$X$为赋范空间，设$H$为希尔伯特空间，设$T \colon X \to H$为紧算子。对每个$\varepsilon > 0$，存在有限秩算子$F$，使得$\lVert T - F \rVert \le \varepsilon$。
:::

::: proof
设$B$是$X$的闭单位球。集合$T(B)$相对紧，因而全有界。取$x_1, \dots, x_m \in B$，使得$T(B)$中每一点到某个$T x_i$的距离小于$\varepsilon$。设$P$是到由$T x_1, \dots, T x_m$张成的空间$E$的正交投影，该空间是闭的，因为它是有限维的。令$F = P T$，它具有有限秩。对$x \in B$，点$P T x$是$E$中距$T x$最近的点（@thm:lsp-projection）。选取$i$使$\lVert T x - T x_i \rVert < \varepsilon$成立。由于$T x_i \in E$，$\lVert T x - P T x \rVert \le \lVert T x - T x_i \rVert < \varepsilon$。所以$\lVert T - F \rVert \le \varepsilon$。
:::

::: lean prop:fred-finite-rank-limit
:::

证明只需用到到有限维子空间上的、范数为 $1$ 的投影，且这些子空间要靠近紧集$T(B)$。在许多巴拿赫空间中，例如$\ell^p$和$c_0$，坐标投影可以起同样的作用。但一般情形下这并不成立。1973 年，Enflo 构造了一个可分巴拿赫空间$Y$和一个紧算子，该算子映入$Y$，但不是有限秩算子的极限 [@enflo1973]。空间$Y$就是第 1.6 节中的空间，只是不带逼近性质。

闭子空间$E$在$T$下不变，是指$T(E) \subseteq E$。Aronszajn 和 Smith 于 1954 年证明：无限维复巴拿赫空间上的每个紧算子都有一个闭不变子空间，它不是$\{0\}$，也不是整个空间 [@aronszajnsmith1954]。这类空间上的每个有界算子是否都有这样的子空间，这就是不变子空间问题。Lomonosov 于 1973 年证明：对于这类空间上的非零紧算子$T \ne 0$，存在这样的一个闭子空间，它在所有与$T$可交换的有界算子下都不变 [@lomonosov1973]。我们陈述这两个结果，但不给出证明。

::: check chk:fred-compact
1. 算子$x \mapsto (x_1, x_1, 0, 0, \ldots)$在$\ell^2$上是有限秩的吗？写成$\sum_i f_i(x) y_i$。
2. 设 $T$ 在 $X$ 上是紧算子，且 $Q \in B(X)$ 可逆。$Q^{-1} T Q$ 是紧算子吗？
3. $S^* S$在$\ell^2$上是紧算子吗？$I - S S^*$呢？
:::
