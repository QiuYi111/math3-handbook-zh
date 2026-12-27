---
title: 闭子群定理
---

$GL(n, \mathbb{R})$ 中若是闭集的子群一定是李群。G4 用矩阵乘积 $e^Xe^Y$ 证明了这个闭子群定理（@thm:lgp-closed-subgroup）。一般李群里没有矩阵。指数映射取而代之，只需一个关于序列的引理就能完成证明。

设 $G$ 是具有李代数 $\mathfrak{g}$ 的李群，$H$ 是一个闭子群。我们在 $\mathfrak{g}$ 上固定一个范数。如果 $H$ 要成为李群，它的李代数必须是
$$ \mathfrak{h} = \{ X \in \mathfrak{g} : \exp(tX) \in H \text{ for all } t \in \mathbb{R} \} . $$ {#eq:gsub-algebra}

## 方向的极限

::: lemma lem:gsub-limit (方向的极限) {lean="none: Mathlib has no exponential map of a Lie group"}
设 $H$ 是 $G$ 的闭子群。设 $X_k \in \mathfrak{g}$，其中 $X_k \ne 0$、$X_k \to 0$，且对所有 $k$ 都有 $\exp X_k \in H$。若 $X_k/|X_k| \to X$，则 $X \in \mathfrak{h}$。
:::

::: proof
固定 $t \in \mathbb{R}$，设 $m_k$为满足 $m_k|X_k| \le t$的最大整数。则 $\big| m_k|X_k| - t \big| \le |X_k| \to 0$。所以
$$ m_kX_k = \big( m_k|X_k| \big) \, \frac{X_k}{|X_k|} \longrightarrow tX . $$
现在 $\exp(m_kX_k) = (\exp X_k)^{m_k} \in H$。指数映射是连续的，且 $H$ 是闭集，所以 $\exp(tX) \in H$。
:::

这个引理说：如果 $H$ 中趋于 $e$ 的一个序列，其方向收敛（@fig:gsub-limit），就能给出 $H$ 的整个单参数子群。沿大致为 $X$ 的方向走小步，累积起来就能沿方向 $X$ 走很远。元素 $X_k$ 不必落在 $\mathfrak{h}$ 中。

::: figure fig:gsub-limit {fig=g12-gsub-limit width=1.0}
极限引理。(a) 元素 $H$ 的对数 $X_k$ 及其倍数 $m_kX_k$ 接近半径为 $t$ 的圆。方向趋于 $X$，最后的倍数趋于 $tX$。(b) 环面上斜率为 $\sqrt 2$ 的稠密直线 $L$，以及它返回纵轴的那些点。这些点在方向 $(0, 1)$ 上趋于 $(0, 0)$。但 $(0, t)$ 只对可数多个 $t$ 属于 $L$。引理不成立，因为 $L$ 不是闭的。
:::

## 定理

::: theorem thm:gsub-closed-subgroup (闭子群是李群) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设 $H$ 是李群 $G$ 的闭子群。则 $H$ 是 $G$ 的嵌入子流形，并且带着这个光滑结构是一个李群。它的李代数是 @eq:gsub-algebra 的子代数 $\mathfrak{h}$。
:::

::: proof
*第 1 步：$\mathfrak{h}$ 是子代数，并且对 $h \in H$ 有 $\operatorname{Ad}(h)\mathfrak{h} = \mathfrak{h}$。* 由定义，$\mathfrak{h}$ 包含其元素的倍数。设 $X, Y \in \mathfrak{h}$，其中 $X + Y \ne 0$。当 $k$ 很大时，由 Baker-Campbell-Hausdorff 公式（@thm:gexp-dynkin，其中 @eq:gexp-remainder）可得
$$ \exp(X/k) \exp(Y/k) = \exp Z_k , \qquad Z_k = \frac{1}{k}(X + Y) + O(k^{-2}) . $$ {#eq:gsub-sum}
所以 $Z_k \to 0$，当 $k$ 很大时，有 $Z_k \ne 0$。方向 $Z_k/|Z_k|$ 趋于 $(X + Y)/|X + Y|$，且 $\exp Z_k \in H$。由 @lem:gsub-limit，得 $X + Y \in \mathfrak{h}$。对于 $h \in H$ 和 $Y \in \mathfrak{h}$，有 $\exp(t\operatorname{Ad}(h)Y) = h\exp(tY)h^{-1} \in H$，由 @thm:gliea-ad，因此 $\operatorname{Ad}(h)Y \in \mathfrak{h}$。对于 $X, Y \in \mathfrak{h}$，曲线 $\operatorname{Ad}(\exp tX)Y$ 因此位于向量空间 $\mathfrak{h}$ 中，其在 $t = 0$ 处的导数 $[X, Y]$ 也位于该向量空间中。

*第 2 步：在 $e$ 附近，只有 $\exp \mathfrak{h}$ 中的元素属于 $H$。* 选取一个向量空间 $\mathfrak{m}$，使得 $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{h}$ 成立。我们断言，存在某个 $\varepsilon > 0$，具有如下性质：若 $Y \in \mathfrak{m}$、$|Y| < \varepsilon$ 且 $\exp Y \in H$，则 $Y = 0$。否则，存在 $Y_k \in \mathfrak{m}$，满足 $Y_k \ne 0$、$Y_k \to 0$ 和 $\exp Y_k \in H$。因为 $\mathfrak{m}$ 的单位球是紧的，所以可取子列，使得 $Y_k/|Y_k| \to Y \in \mathfrak{m}$ 且 $|Y| = 1$。由 @lem:gsub-limit 知 $Y \in \mathfrak{h}$。但 $\mathfrak{m} \cap \mathfrak{h} = \{0\}$，矛盾。

*第 3 步：在 $e$ 处的切片坐标卡。* 令
$$ \Phi \colon \mathfrak{m} \times \mathfrak{h} \to G , \qquad \Phi(Y, X) = \exp Y \, \exp X . $$ {#eq:gsub-phi}
它在 $(0, 0)$ 处的微分是 $(Y, X) \mapsto Y + X$，这是可逆的。由反函数定理，存在以 $0$ 为中心的球 $U_{\mathfrak{m}}$ 和 $U_{\mathfrak{h}}$，使得 $\Phi$ 是 $U_{\mathfrak{m}} \times U_{\mathfrak{h}}$ 到开集 $W$ 的微分同胚。我们取 $U_{\mathfrak{m}}$ 的半径小于 $\varepsilon$。令 $\exp Y \exp X \in W \cap H$。则 $\exp Y \in H$，并且由第 2 步得 $Y = 0$。所以
$$ H \cap W = \Phi(\{0\} \times U_{\mathfrak{h}}) = \exp U_{\mathfrak{h}} . $$ {#eq:gsub-slice}

*第 4 步：整个 $H$。* 由 @eq:gsub-slice 知，$\Phi^{-1}$ 是 $H$ 在 $e$ 处的切片坐标卡。对 $h \in H$，映射 $L_h$ 是 $G$ 到 $L_h(H) = H$ 的微分同胚，因此它把切片坐标卡变为 $h$ 处的切片坐标卡。由 @thm:sie-slice-chart 知，$H$ 是嵌入子流形，且 $T_eH = \mathfrak{h}$。乘法 $H \times H \to G$ 和取逆 $H \to G$ 都光滑，且取值于 $H$。因此由 @thm:sie-immersed-smooth 知，它们作为映入 $H$ 的映射也光滑，于是 $H$ 是李群。包含映射 $H \to G$ 是李群的同态。因此由 @thm:lgp-homomorphism 知，$\mathfrak{h}$ 的括号运算和指数映射就是 $\mathfrak{g}$ 的括号运算和指数映射。
:::

情形 $\mathfrak{h} = 0$ 和 $\mathfrak{h} = \mathfrak{g}$ 都是允许的。在第一种情形中，$H \cap W = \{e\}$ 且 $H$ 是离散的。在第二种情形中，$H$ 是开的。@fig:gsub-chart 画出了集合 $W$，用坐标 $Y$ 把它切成若干个陪集 $gH$。

::: figure fig:gsub-chart {fig=g12-gsub-chart width=1.0}
设 $W$ 是 $e$ 的一个邻域，其中 $G = T^2$ 且 $H = L_{2/3}$。(a) 环面上的 $W$。圆 $H$ 回到 $e$ 的邻域，它的下一段距离为 $1/\sqrt{13} \approx 0.277$。(b) 坐标 $(Y, X)$ 下的 $W$。只有直线 $Y = 0$ 在 $H$ 中。其他每条直线 $Y = c$ 都是陪集 $(\exp Y)H$ 的一部分。
:::

## 由条件定义的子群

由连续函数之间的方程定义的子群是闭的。因此它是李群，只需再求出它的李代数即可。

::: corollary cor:gsub-centralizer (中心化子、正规化子和稳定子) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
设$G$是一个李群。

1. 对于 $G$ 的子集 $S$，中心化子 $Z_G(S) = \{ g : gs = sg \text{ for all } s \in S \}$ 是闭子群。它的李代数是 $\{ X : \operatorname{Ad}(s)X = X \text{ for all } s \in S \}$。
2. 对于一个闭合子群$H$，其正规化子$N_G(H) = \{ g : gHg^{-1} = H \}$也是一个闭合子群。如果$H$是连通的，其李代数是$\{ X : [X, \mathfrak{h}] \subseteq \mathfrak{h} \}$。
3. 设 $G$ 光滑地作用在流形 $M$ 上，$x \in M$。稳定子 $G_x$ 是闭子群。它的李代数是 $\{ X : V_X(x) = 0 \}$，其中 $V_X$ 是 @eq:lgp-generator 的向量场。
:::

::: proof
1\\. 这个集合是若干闭集 $\{ g : gsg^{-1} = s \}$ 的交，所以是闭的。元素 $\exp(tX)$ 与 $s$ 交换，当且仅当 $\exp(t\operatorname{Ad}(s)X) = s\exp(tX)s^{-1} = \exp(tX)$。如果这对所有 $t$ 都成立，在 $0$ 处求导就得到 $\operatorname{Ad}(s)X = X$。反过来，若 $\operatorname{Ad}(s)X = X$，同一个公式表明 $\exp(tX)$ 与 $s$ 交换。

2．$N_G(H)$是所有满足$ghg^{-1} \in H$与$g^{-1}hg \in H$（对每个$h \in H$成立）的$g$组成的集合。对每个$h$，这些都是闭条件。若对所有$t$都有$\exp(tX) \in N_G(H)$，则$\operatorname{Ad}(\exp tX)\mathfrak{h} = \mathfrak{h}$，且在$0$处的导数给出$[X, \mathfrak{h}] \subseteq \mathfrak{h}$。反之，设$[X, \mathfrak{h}] \subseteq \mathfrak{h}$。则$\operatorname{Ad}(\exp tX) = e^{t\operatorname{ad} X}$把$\mathfrak{h}$映到$\mathfrak{h}$，对每个$t$成立。因此由$\exp(\pm tX)$给出的共轭把$\exp \mathfrak{h}$映入$H$。若$H$是连通的，则$\exp \mathfrak{h}$生成它（@lem:lgp-generated），并且$\exp(tX) \in N_G(H)$。

3．$G_x$是闭集$\{x\}$在$g \mapsto gx$下的原像。若对所有$t$都有$\exp(tX)x = x$，则$V_X(x) = 0$。反之，$t \mapsto \exp(tX)x$是$V_X$经过$x$的积分曲线。若$V_X(x) = 0$，常值曲线也是积分曲线，二者相等。
:::

::: example ex:gsub-normalizer (第二部分需要用到连通性。)
设$G = SL(2, \mathbb{R})$，设$H$为满足$n \in \mathbb{Z}$的矩阵$\begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$所成的群。它是闭的且离散，因此$\mathfrak{h} = 0$，且对所有$X$，$[X, \mathfrak{h}] \subseteq \mathfrak{h}$成立。把$H$正规化的元素保持$H$所固定的直线$\mathbb{R}e_1$，因此它是上三角形的。连同对角部分$(a, 1/a)$，它把$n$变成$a^2n$，所以$a = \pm 1$。正规化子的维数是$1$，不是$3$。
:::

::: check chk:gsub-closed
1. @lem:gsub-limit的证明在哪里用到了$H$是闭的？
2. 求$\operatorname{diag}(1, 1, 2)$在$GL(3, \mathbb{R})$中的中心化子的李代数及其维数。
3. 设$H$是$G$的闭子群，且$\mathfrak{h} = 0$。证明$G$的紧子集只含有$H$的有限多个元素。
:::
