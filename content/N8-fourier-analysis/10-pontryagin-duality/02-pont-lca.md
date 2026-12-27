---
title: 局部紧阿贝尔群
---

拓扑群是群运算连续的群（@def:spq-topological-group）。为了做积分，我们需要许多紧支函数，所以要求空间局部紧。

::: definition def:pont-lca (LCA群)
**局部紧阿贝尔群**，或称LCA群，是其拓扑为Hausdorff且局部紧的阿贝尔拓扑群。
:::

::: lean def:pont-lca
:::

我们采用加法记号写$G$，单位元记作$0$。函数$f$在$G$上平移$h \in G$后是$\tau_h f(x) = f(x - h)$。

**圆群**$\mathbb{T}$是群$\mathbb{R}/2\pi\mathbb{Z}$配上商拓扑。映射$\theta \mapsto e^{i\theta}$把它同构为模为$1$的复数在乘法下构成的群，即A3和N6中的圆群。对$\mathbb{T}$中的点，我们相加角度。对波的值，我们用复数，因此到$\mathbb{T}$的映射是取模为$1$的函数。

::: example ex:pont-groups (例子)
1. 群$\mathbb{R}^n$、$\mathbb{T}$和$\mathbb{Z}$都是LCA群。每个带离散拓扑的阿贝尔群，例如有限群，也是LCA群。
2. 若$G$和$H$是LCA群，则$G \times H$也是LCA群。一个例子是环面$\mathbb{T}^m$。
3. 任何紧阿贝尔群的乘积，例如$\mathbb{T}^{\mathbb{N}}$，根据蒂科诺夫定理（@thm:tych-tychonoff），都是一个紧阿贝尔群。
4. 群$\mathbb{R}^{\mathbb{N}}$和$\mathbb{Q}$连同它们的通常拓扑不是局部紧的。配上离散拓扑后，$\mathbb{Q}$是LCA群。
5. 对每个素数$p$，数论使用$p$进数域$\mathbb{Q}_p$。它的加法群是LCA群。这里的一切都与它无关。
:::

@fig:pont-groups显示了第10.1节的四个群。

::: figure fig:pont-groups {fig=n8-pont-groups width=0.95}
群$\mathbb{R}$和$\mathbb{Z}$（左）以及群$\mathbb{T}$和$\mathbb{Z}/8\mathbb{Z}$（右），其中$0$的邻域用强调色标出。在$\mathbb{R}$和$\mathbb{T}$中，它由距离小于$\frac12$的点组成。在离散群中，点$0$是开集。
:::

## 哈尔测度

由@thm:rmk-haar，每个LCA群$G$都有哈尔测度$\mu$，即满足$\mu(h + E) = \mu(E)$的非零Radon测度$\mu \ne 0$。任何其他哈尔测度都是$c\mu$，其中$c > 0$。N6陈述这个定理而不加证明[@haar1933；@weil1940]，我们也一样。在我们的例子中，测度是显式的。在不另外说明时，我们在$\mathbb{R}^n$上取勒贝格测度，在$\mathbb{T}$上取测度$\frac{d\theta}{2\pi}$，在离散群上取计数测度。我们用$dx$表示$G$的一个固定哈尔测度，用$L^p(G)$表示其复$L^p$空间。

由此可得三个事实。

- 非空开集$U$满足$\mu(U) > 0$。否则，每个紧集都能被$U$的有限多个平移覆盖，其测度为$0$，由正则性得$\mu = 0$。所以几乎处处相等的两个连续函数相等。
- 该测度在$x \mapsto -x$下不变。确实，$E \mapsto \mu(-E)$是哈尔测度，所以它是$c\mu$。若$K$是$0$的紧邻域，则$E = K \cup (-K)$满足$0 < \mu(E) = \mu(-E) = c\mu(E) < \infty$，从而$c = 1$。
- 若某点具有正测度，则$G$是离散的。此时所有点的测度都相同，所以测度有限的紧集是有限集。$0$的某个邻域于是是有限Hausdorff空间，而$\{0\}$是开集。

我们用 $C_c(G)$ 表示具有 $f, g$ 连续且紧支的复值函数 $f + ig$。它们在 $L^1(G)$ 中是稠密的，依据 @thm:rmk-cc-dense。

::: lemma lem:pont-translation (平移的连续性) {lean="none: Mathlib has no continuity of translation in L1 of a locally compact group"}
1. 设$f \in C_c(G)$，$\varepsilon > 0$。存在$0$的邻域$U$，使得对所有$x \in G$和$h \in U$都有$|f(x - h) - f(x)| < \varepsilon$。
2. 设$f \in L^1(G)$。则$h \mapsto \tau_h f$是从$G$到$L^1(G)$的连续映射，且$\lVert \tau_h f \rVert_1 = \lVert f \rVert_1$。
:::

::: proof
1. 设$A = \operatorname{supp} f$，设$W$是$0$的紧邻域。当$h \in W$时，只要$x$在紧集$A' = A \cup (A + W)$中，差就不为零。满足$|f(x - h) - f(x)| < \varepsilon$的点对$(x, h)$构成的集合是开集，并包含$A' \times \{0\}$。由管形引理（@thm:tcpt-tube），它包含$A' \times U$，其中$U \subseteq W$是$0$的某个邻域。
2. 由于测度不变，范数相等。若$f \in C_c(G)$，第1部分给出$h \in U$时的$\lVert \tau_h f - f \rVert_1 \le \varepsilon \mu(A')$。一般的$f$有$g \in C_c(G)$满足$\lVert f - g \rVert_1 < \varepsilon$，于是有$\lVert \tau_h f - f \rVert_1 \le 2\varepsilon + \lVert \tau_h g - g \rVert_1$。在任意$h_0$处的连续性由$\lVert \tau_h f - \tau_{h_0} f \rVert_1 = \lVert \tau_{h - h_0} f - f \rVert_1$得出。
:::

## 卷积

在$\mathbb{R}^n$上，两个可积函数的卷积由Fubini定理（@thm:fub-fubini）定义。该定理需要σ-有限测度，这在$\mathbb{R}$配上离散拓扑时不成立。所以我们从$C_c(G)$开始，这里的积分是有限和的极限，再通过稠密性延拓。

::: lemma lem:pont-sums (卷积作为求和的极限) {lean="none: Mathlib has no approximation of a convolution by sums on a locally compact group"}
设$f, g \in C_c(G)$。则$(f * g)(x) = \int_G f(x - y) g(y) \, dy$定义了一个函数$f * g \in C_c(G)$。对每个$\varepsilon > 0$和$0$的每个邻域$V$，存在点$y_1, \dots, y_m$和函数$h_1, \dots, h_m \in C_c(G)$，满足$h_j \ge 0$、$\operatorname{supp} h_j \subseteq y_j + V$，且在$\operatorname{supp} g$上$\sum_j h_j = 1$，使得
$$ \Big\lVert f * g - \sum_{j=1}^m c_j \, \tau_{y_j} f \Big\rVert_1 \le \varepsilon , \qquad c_j = \int_G g h_j \, dy . $$ {#eq:pont-sums}
:::

::: proof
设$A$和$B$分别是$f$和$g$的支集，并设$\delta > 0$。对$f$和$\delta$，从@lem:pont-translation的第1部分取$U$。则$h \in U$时$|f(x - h - y) - f(x - y)| < \delta$成立，所以$f * g$连续。它在紧集$A + B$之外为零。设$W$是$0$在$U \cap V$内的紧邻域。有限多个$y + W$的内点（$y \in B$）覆盖$B$，而@prop:rmk-partition-unity给出函数$h_j$，它们在$B$上的和为$1$，支集在$y_j + W$内。对$y \in y_j + W$，有$|f(x - y) - f(x - y_j)| < \delta$。因此
$$ \Big| (f * g)(x) - \sum_j c_j f(x - y_j) \Big| \le \sum_j \int_G |f(x - y) - f(x - y_j)| \, |g(y)| \, h_j(y) \, dy \le \delta \lVert g \rVert_1 $$
对每个$x$。由于$y_j \in B$，左边两个函数在$A + B$之外都为零。所以@eq:pont-sums中的范数至多为$\delta \lVert g \rVert_1 \, \mu(A + B)$，我们取$\delta$足够小。
:::

::: proposition prop:pont-l1-algebra (代数$L^1(G)$) {lean="none: Mathlib has no convolution algebra L1 of a locally compact group"}
1. 对$f, g \in C_c(G)$，有$f * g = g * f$和$\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$。该乘积恰有一种方式延拓为$L^1(G)$上的连续乘积，于是$L^1(G)$是交换Banach代数。
2. 若$f \in L^1(G)$和$g \in C_c(G)$，则$f * g$是连续函数$x \mapsto \int_G f(y) g(x - y) \, dy$。
3. 代数 $L^1(G)$ 有单位当且仅当 $G$ 是离散的。
:::

::: proof
1. 作代换$y \mapsto x - y$得$f * g = g * f$。在@eq:pont-sums中有$\sum_j |c_j| \le \int |g| \sum_j h_j = \lVert g \rVert_1$，所以对每个$\varepsilon$都有$\lVert f * g \rVert_1 \le \varepsilon + \lVert g \rVert_1 \lVert f \rVert_1$。稠密子空间$C_c(G)$上的有界双线性映射可延拓到$L^1(G)$，有界性和交换性在取极限后仍成立。设$f, g, k \in C_c(G)$。@lem:pont-sums的证明给出点$z_l$和数$d_l$，它们对$(f * g) * k$和$g * k$都适用。由于$f * \tau_z g = \tau_z (f * g)$，$(f * g) * k$和$f * (g * k)$都是和$\sum_l d_l \tau_{z_l} (f * g)$的极限。所以乘法满足结合律。
2. 设$f_n \in C_c(G)$，且$f_n \to f$在$L^1(G)$中。函数$f_n * g$在$L^1(G)$中收敛到$f * g$。它们一致收敛到命题中的积分，误差至多为$\lVert f_n - f \rVert_1 \sup |g|$。所以两个极限一致。
3. 若$G$是离散的，且每点的测度为$m$，则$0$处取$\frac1m$、其他位置取$0$的函数是单位元。现在设$G$不是离散的，且$u$是单位元。点的测度为$0$，所以由正则性存在开集$V \ni 0$满足$\int_V |u| < 1$。由@thm:rmk-urysohn-lch，存在连续函数$g$，满足$g(0) = 1$、$0 \le g \le 1$，且支集紧含于$V \cap (-V)$。由第2部分，处处有$u * g = g$，但$|(u * g)(0)| = \big| \int u(y) g(-y) \, dy \big| \le \int_V |u| < 1$，矛盾。
:::

当$G$具有可数基时，弗比尼定理适用，且$f * g$在几乎每一个$x$处由积分给出，如同N6所述。在$\mathbb{T}$上，测度$\frac{d\theta}{2\pi}$给出了第一章中的卷积。在$\mathbb{Z}/N\mathbb{Z}$上，以计数测度$f * g$而言是求和，因此它是$N$倍的@def:fagr-convolution的卷积，而后者是一个平均值。

::: check chk:pont-lca
1. 哪些群$\mathbb{Z}$、$\mathbb{T}^2$、$\mathbb{R} \times \mathbb{Z}/2\mathbb{Z}$是紧致的，哪些是离散的？
2. 当每个点的质量为$\frac1N$时，$L^1(\mathbb{Z}/N\mathbb{Z})$的单位是什么？
3. 在$\mathbb{R}$上计算$f * f$，其中$f = 1$在$[0, 1]$上成立，而$0$在其他各处成立。
:::
