---
title: 面积公式
---

我们证明 $\int_A Jf$ 是像的面积，按重数计算。思路是把 $A$ 分成小块，在每块上 $f$ 近似线性，并在每块上使用 @prop:arco-linear。首先要说明公式右边有意义。

## 像与重数

对 $A \subset \mathbb{R}^m$ 和 $y \in \mathbb{R}^N$，满足 $f(x) = y$ 的点 $x \in A$ 的个数为 $\mathcal{H}^0(A \cap f^{-1}(y)) \in \{0, 1, \dots, \infty\}$。

::: lemma lem:arco-images (像集是可测的)
设 $1 \le m \le N$，且设 $f \colon \mathbb{R}^m \to \mathbb{R}^N$ 具有常数 $L$。

1. 对每个集合 $A \subset \mathbb{R}^m$，有 $\mathcal{H}^m(f(A)) \le L^m |A|$。特别地，$f$ 把测度为 $0$ 的集合映成 $\mathcal{H}^m$ 测度为 $0$ 的集合。
2. 若 $A$ 是 Lebesgue 可测的，则 $f(A)$ 是 $\mathcal{H}^m$-可测的，函数 $y \mapsto \mathcal{H}^0(A \cap f^{-1}(y))$ 也是。
:::

::: proof
第一部分由 @prop:haus-lipschitz 与 $\mathcal{H}^m(A) = |A|$ 一起得出（@thm:hcov-lebesgue）。

对第二部分，把 $A = K_1 \cup K_2 \cup \dots \cup Z$ 写成紧集 $K_j$ 与 $|Z| = 0$ 之并。各集合 $f(K_j)$ 是紧的，且 $\mathcal{H}^m(f(Z)) = 0$。所以 $f(A)$ 可测。

对 $i \in \mathbb{N}$，设 $\mathcal{Q}_i$ 是 $\mathbb{R}^m$ 中边长为 $2^{-i}$ 的半开二进立方体。函数
$$ N_i(y) = \sum_{Q \in \mathcal{Q}_i} 1_{f(A \cap Q)}(y) $$ {#eq:arco-counting}
由已证的结果可知它是可测的。它是 $\mathcal{Q}_i$ 中在 $A$ 里、位于 $y$ 上方的立方体的个数。把一个立方体再细分，这个数不会变小。若在 $y$ 上方有 $q$ 个 $A$ 中不同的点，那么当 $i$ 足够大时，它们落在不同的立方体中，因此 $N_i(y) \ge q$。于是 $N_i(y)$ 递增趋于 $\mathcal{H}^0(A \cap f^{-1}(y))$，故后者可测。
:::

## 定理

::: theorem thm:arco-area (面积公式)
设 $1 \le m \le N$，$f \colon \mathbb{R}^m \to \mathbb{R}^N$ 为利普希茨映射（原文为 利普希茨），且 $A \subset \mathbb{R}^m$ 勒贝格可测。则
$$ \int_A Jf(x) \, dx = \int_{\mathbb{R}^N} \mathcal{H}^0 \big( A \cap f^{-1}(y) \big) \, d\mathcal{H}^m(y) . $$ {#eq:arco-area}
两边都可以是无穷，而且此时两边同为无穷。
:::

这就是**面积公式**。若 $f$ 在 $A$ 上单射，则右边为 $\mathcal{H}^m(f(A))$。

::: proof
把右边记为 $\mu(A)$。若 $A$ 是两两不交的可测集 $A_1, A_2, \dots$ 的并，则点的个数相加，由单调收敛定理得 $\mu(A) = \sum_j \mu(A_j)$。左边也有同样的性质。若 $|A| = 0$，则两边都等于 $0$：右边被积函数在 $f(A)$ 之外为零，而由 @lem:arco-images，该集合的测度为 $0$。所以可以去掉 $f$ 不可微的零测集。剩下的 $A$ 是一部分的并：在每部分上 $Df$ 分别单射或不单射。我们依次处理这两部分。

*第一步：$Df(x)$对所有$x \in A$都是单射的。* 设$t > 1$。我们取Borel集$E_i$和@lem:lipf-linearization中的矩阵$T_i$，并定义$A_i = A \cap E_i$（@fig:arco-pieces）。映射$f$在$E_i$上是单射的，因此$\mu(A_i) = \mathcal{H}^m(f(A_i))$。由@eq:lipf-linearization可知，映射$f \circ T_i^{-1}$在集合$T_i(A_i)$上的值恒为$t$，其逆映射同样具有这一性质。结合@prop:haus-lipschitz与$\mathcal{H}^m(T_i(A_i)) = \det T_i \, |A_i|$，可得
$$ t^{-m} \det T_i \, |A_i| \le \mu(A_i) \le t^m \det T_i \, |A_i| . $$ {#eq:arco-piece-image}
现设 $x \in A_i$ 和 $M = Df(x) \, T_i^{-1}$。由 @eq:lipf-linearization-derivative，对一切 $w$ 有 $\frac1t |w| \le |Mw| \le t|w|$。所以 $M^{\mathsf T} M$ 的特征值在 $t^{-2}$ 与 $t^2$ 之间，且 $t^{-m} \le J_M \le t^m$。由于 $J_M = Jf(x) / \det T_i$，对 $A_i$ 积分得
$$ t^{-m} \det T_i \, |A_i| \le \int_{A_i} Jf \, dx \le t^m \det T_i \, |A_i| . $$ {#eq:arco-piece-integral}
所以有 $t^{-2m} \int_{A_i} Jf \le \mu(A_i) \le t^{2m} \int_{A_i} Jf$。对 $i$ 求和，得到关于 $A$ 的同一不等式。数 $\int_A Jf$ 和 $\mu(A)$ 与 $t$ 无关。当 $t \to 1$ 时二者相等。

*步骤 2：对任何 $x \in A$，$Df(x)$ 都不是单射。* 于是 $Jf = 0$ 在 $A$ 上成立，须证 $\mu(A) = 0$。只需证 $\mathcal{H}^m(f(A)) = 0$，并可设 $|A| < \infty$。对 $0 < \varepsilon \le 1$，令
$$ F(x) = (f(x), \varepsilon x) \in \mathbb{R}^N \times \mathbb{R}^m . $$ {#eq:arco-epsilon-map}
这个映射是利普希茨的、单射的，且对一切 $x \in A$，$DF(x)$ 是单射。我们有 $DF^{\mathsf T} DF = Df^{\mathsf T} Df + \varepsilon^2 I$。该矩阵的最小特征值是 $\varepsilon^2$，因为 $Df(x)$ 有核。其余特征值至多为 $L^2 + \varepsilon^2$，其中 $L$ 是 $f$ 的常数。所以 $JF \le \varepsilon \, (L^2 + 1)^{(m-1)/2}$ 在 $A$ 上成立，对 $F$ 用步骤 1 即得
$$ \mathcal{H}^m(F(A)) = \int_A JF \, dx \le \varepsilon \, (L^2 + 1)^{(m-1)/2} |A| . $$
投影 $(y, z) \mapsto y$ 的常数为 $1$，并把 $F(A)$ 映到 $f(A)$ 上。所以 $\mathcal{H}^m(f(A))$ 有同样的上界。令 $\varepsilon \to 0$，它变为 $0$。
:::

::: figure fig:arco-pieces {fig=n20-arco-pieces width=0.95}
(a) 矩形 $1 \le r \le 2$，$0 \le \theta \le \frac\pi2$ 分成 $24$ 块。(b) 它们在 $f(r, \theta) = (r \cos \theta, r \sin \theta)$ 下的像。每块的像都接近它在某个线性映射下的像（虚线）。本例中每个虚线矩形的面积恰好等于圆环相应块的面积。
:::

步骤 2 说明临界点集的像很小：*若 $f \colon \mathbb{R}^m \to \mathbb{R}^N$ 是利普希茨的且 $m \le N$，则 $\{Jf = 0\}$ 的像的 $\mathcal{H}^m$ 测度为 $0$*。当 $m = N$ 时，这就是仅对利普希茨映射成立的萨德定理。

## 开集上的映射

设 $U \subset \mathbb{R}^m$ 为开集，$f \colon U \to \mathbb{R}^N$ 在 $U$ 的每个紧子集上为利普希茨。则 @eq:arco-area 对所有可测集 $A \subset U$ 成立。事实上，$U$ 是可数个闭包在 $U$ 内的开球 $B_j$ 之并。由 @thm:lipf-kirszbraun，存在 $\mathbb{R}^m$ 上的利普希茨映射 $f_j$，在 $B_j$ 上 $f_j = f$，因而在 $B_j$ 上 $Jf_j = Jf$。把 $A$ 分成不交的可测集 $A_j \subset B_j$，对 $f_j$ 和 $A_j$ 用该定理，再相加。本节和 @sec:arco-coarea 的其他结果对这类映射同样成立，但有一点要注意：$f$ 在 $U$ 上的雅可比式可能无界，所以对变号的函数 $g$，必须知道 $g \, Jf$ 可积；仅 $g$ 可积还不够。@lem:arco-images 第 1 部分的估计需要在整个 $A$ 上的一个常数 $L$。此后不再另行说明。开集上属于 $C^1$ 类的映射都是这种映射。

## 变量替换

::: corollary cor:arco-change (变量替换)
设 $1 \le m \le N$，$f \colon \mathbb{R}^m \to \mathbb{R}^N$ 为利普希茨映射。对每个勒贝格可测函数 $g \colon \mathbb{R}^m \to [0, \infty]$
$$ \int_{\mathbb{R}^m} g(x) \, Jf(x) \, dx = \int_{\mathbb{R}^N} \Big( \sum_{x \in f^{-1}(y)} g(x) \Big) d\mathcal{H}^m(y) . $$ {#eq:arco-change}
若 $g$ 是实值的且可测，$g \, Jf$ 可积，则对 $\mathcal{H}^m$ 几乎每个 $y$，该和绝对收敛，且上式成立。若 $f$ 在可测集 $A$ 上单射，则对每个函数 $h \colon \mathbb{R}^N \to [0, \infty]$，只要 $h \circ f$ 在 $A$ 上可测，例如对每个博雷尔函数，
$$ \int_A h(f(x)) \, Jf(x) \, dx = \int_{f(A)} h \, d\mathcal{H}^m . $$ {#eq:arco-change-injective}
:::

::: proof
把 $g = \sum_j c_j 1_{A_j}$ 写成和式，其中 $c_j > 0$，各集合 $A_j$ 可测。对每个可测的 $g \ge 0$ 都可以这样做，因为 $g$ 是递增简单函数列的极限。对 $A_j$ 把 @eq:arco-area 乘以 $c_j$，再相加。右边对 $j$ 求和的项是 $c_j \, \mathcal{H}^0(A_j \cap f^{-1}(y))$，也就是 $g(x)$ 对点 $x \in f^{-1}(y)$ 求和。这等于 @eq:arco-change。

对实函数 $g$，分别对正部 $g^+$ 和负部 $g^-$ 用上述结果。两边积分都有限，所以对几乎每个 $y$，两个和都有限，可以相减。最后一个公式取 $g = 1_A \cdot (h \circ f)$。在 $y \in f(A)$ 上，该和只有一项 $h(y)$；在其他点上为 $0$。
:::

对 $m = N$ 和微分同胚 $f$，这就是 @thm:cvar-change-of-variables。现在 $f$ 不必光滑或单射；$\det Df = 0$ 的点不造成影响。

::: example ex:arco-square-map (计两次数的映射)
设$f(z) = z^2$在单位圆盘$D$上，设$h \ge 0$是定义在$D$上的博雷尔函数。对每个$y \in D$，$y \ne 0$，其上方都有两个点$\pm z$（@fig:arco-multiplicity）。因此，@eq:arco-change与$g = h \circ f$给出
$$ \int_D h(z^2) \, 4 |z|^2 \, dz = 2 \int_D h(y) \, dy . $$
对$h(y) = |y|^{-1}$，左边为$4 \, |D| = 4\pi$。因此$\int_D |y|^{-1} dy = 2\pi$，正如极坐标所证实的。
:::

::: figure fig:arco-multiplicity {fig=n20-arco-multiplicity width=0.95}
单位圆盘上的映射$z \mapsto z^2$。(a) 两个相对的扇形以及点$z$和$-z$。(b) 两个扇形的像相同，都是角为原来两倍的扇形，且两个点都位于点$z^2$的上方。对圆盘内每个$y \ne 0$，位于点$y$上方的点的个数都是$2$。
:::

::: check chk:arco-area
1. 为什么$N_i$在@eq:arco-counting中通常小于$y$上方的点数？
2. 设$f \colon \mathbb{R} \to \mathbb{R}$是利普希茨连续的，且在$[0, 1]$上是常数。面积公式对$A = [0, 1]$说明什么？$\mathcal{H}^0(A \cap f^{-1}(y))$有多大？
3. 证明中哪里用到了$f$几乎处处可微？
:::
