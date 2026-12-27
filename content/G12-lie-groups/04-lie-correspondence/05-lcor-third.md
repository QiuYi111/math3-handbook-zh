---
title: 李的第三定理
---

每个李代数都来自某个李群吗？对于$\mathfrak{gl}(n, \mathbb{R})$的子代数，答案是可以，依据是@thm:lcor-subgroup。一般情况下，我们只有一个带括号的向量空间。本节为两大类代数构造相应的群。其余情形则使用本书不加证明而陈述的一个定理。

## 单连通群的半直积

设$N$和$H$是李群，其李代数分别为$\mathfrak{n}$和$\mathfrak{h}$。若$H$通过自同构$\alpha_h$光滑地作用于$N$，则$H$通过$d(\alpha_h)_e$作用于$\mathfrak{n}$，且$\mathfrak{h}$通过导子$\delta(A)$作用于$\mathfrak{n}$。这些是@prop:gliea-semidirect-algebra的数据。现在我们从$\delta$开始。

::: lemma lem:lcor-semidirect (通过导子求作用的积分) {lean="none: the proof needs the integration of homomorphisms of Lie algebras, which this library has not stated yet"}
设$N$和$H$为单连通李群，设$\delta \colon \mathfrak{h} \to \operatorname{Der}(\mathfrak{n})$为李代数的同态。存在一个半直积$N \rtimes H$，其李代数为$\mathfrak{n} \oplus \mathfrak{h}$，括号为@eq:gliea-semidirect-bracket。该群是单连通的。
:::

::: proof
*第1步：$\mathfrak{n}$的自同构。* 空间$\operatorname{Der}(\mathfrak{n})$是$\mathfrak{gl}(\mathfrak{n})$的子代数。由@thm:lcor-integrate，映射$\delta$积分成一个同态$a \colon H \to GL(\mathfrak{n})$，$h \mapsto a_h$，且$a_{\exp A} = e^{\delta(A)}$。若$D$是导子，则$e^{tD}$是$\mathfrak{n}$的自同构：对$X, Y \in \mathfrak{n}$，曲线$e^{tD}[X, Y]$和$[e^{tD}X, e^{tD}Y]$都满足$u' = Du$，且满足$u(0) = [X, Y]$。群$H$由$\exp \mathfrak{h}$生成，所以每个$a_h$都是$\mathfrak{n}$的自同构。

*第 2 步：$N$ 的自同构。* 由 @cor:lcor-simply-connected-iso，每个 $a_h$ 都可积分成 $N$ 的自同构 $\alpha_h$。自同构 $\alpha_{hh'}$ 与 $\alpha_h \circ \alpha_{h'}$ 有相同的微分 $a_ha_{h'}$，所以它们相等。

*第 3 步：映射 $(h, n) \mapsto \alpha_h(n)$ 是光滑的。* 设 $O$ 是 $\mathfrak{n}$ 中 $0$ 的开邻域，使得 $\exp$ 将它微分同胚地映到开集 $W \subseteq N$ 上。我们有 $\alpha_h(\exp X) = \exp(a_hX)$，这是 $(h, X)$ 的光滑函数。因此该映射在 $H \times W$ 上光滑。设 $n_0 \in N$。由于 $N$ 是连通的，$n_0 = w_1 \cdots w_m$，其中 $w_i \in W$ 或 $w_i^{-1} \in W$。对 $n = n_0w$，取 $w \in W$，
$$ \alpha_h(n) = \alpha_h(w_1) \cdots \alpha_h(w_m) \, \alpha_h(n_0^{-1}n) . $$
每个因子都是关于$(h, n)$的光滑函数，定义在$H \times n_0W$上。

*第4步。* 所以定义了$N \rtimes H$（@def:gliea-semidirect）。由@prop:gliea-semidirect-algebra，其李代数具有引理中的括号，导子为$\frac{d}{dt}\big|_{t = 0} \, a_{\exp tA} = \delta(A)$。这个流形是$N \times H$，因此它是单连通的。
:::

## 定理

::: theorem thm:lcor-lie-third (李的第三定理) {lean="none: the proof needs the theorem of Ado, which Mathlib does not have"}
设$\mathfrak{g}$为有限维的实李代数。存在一个单连通李群，其李代数与$\mathfrak{g}$同构，且该群在同构意义下是唯一的。
:::

这是**李的第三定理**。唯一性由@cor:lcor-simply-connected-iso给出。我们分两种情形证明存在性：$\mathfrak{g}$的中心是$0$的情形，以及$\mathfrak{g}$可解的情形。第一种情形包含所有半单代数。一般情形使用阿多定理，A9在@sec:ssla-limits中不加证明地陈述了它：特征为$0$的域上的每个有限维李代数都有一个有限维忠实表示。

::: proof
*情形 1：中心为 $0$。* $\operatorname{ad} \colon \mathfrak{g} \to \mathfrak{gl}(\mathfrak{g})$ 的核是中心（@prop:lalg-adjoint）。所以 $\mathfrak{g}$ 同构于 $\mathfrak{gl}(\mathfrak{g})$ 的子代数 $\operatorname{ad} \mathfrak{g}$，而它是 $GL(\mathfrak{g})$ 的李代数。由 @thm:lcor-subgroup，$GL(\mathfrak{g})$ 中存在连通李子群 $G_1$，其李代数为 $\operatorname{ad} \mathfrak{g}$。它的万有覆盖群是单连通的，且具有相同的李代数。

*情形2：$\mathfrak{g}$可解。* 我们对$\dim \mathfrak{g}$归纳。$\mathfrak{g} = 0$时，取只有一个元素的群。设$\mathfrak{g} \ne 0$。由于$\mathfrak{g}$可解，$[\mathfrak{g}, \mathfrak{g}] \ne \mathfrak{g}$。设$\mathfrak{n}$是余维为$1$且包含$[\mathfrak{g}, \mathfrak{g}]$的子空间，并设$x \in \mathfrak{g}$满足$x \notin \mathfrak{n}$。则$[\mathfrak{g}, \mathfrak{n}] \subseteq [\mathfrak{g}, \mathfrak{g}] \subseteq \mathfrak{n}$，所以$\mathfrak{n}$是理想，且它是可解的（@prop:nsol-solvable-closed）。由归纳法，存在单连通群$N$，其李代数为$\mathfrak{n}$。设$\delta \colon \mathbb{R} \to \operatorname{Der}(\mathfrak{n})$为$\delta(s) = s \operatorname{ad} x$在$\mathfrak{n}$上的限制。由@lem:lcor-semidirect，存在单连通群$N \rtimes \mathbb{R}$，其李代数为$\mathfrak{n} \oplus \mathbb{R}$，括号为
$$ [(X, s), (Y, t)] = ([X, Y] + s[x, Y] - t[x, X], \, 0) . $$
这是$X + sx$与$Y + tx$在$\mathfrak{g}$中的括号。因此$(X, s) \mapsto X + sx$是从这个代数到$\mathfrak{g}$的同构。

*一般情形，由阿多定理。* $\mathfrak{g}$在有限维实空间$V$上的忠实表示使$\mathfrak{g}$同构于$\mathfrak{gl}(V)$的子代数。接下来像情形1那样，但用$GL(V)$代替$GL(\mathfrak{g})$。
:::

情形2的证明还说明更多。每一步的流形都是$N \times \mathbb{R}$。所以，可解李代数维数为$d$的单连通李群，微分同胚于$\mathbb{R}^d$。

::: pitfall pit:lcor-ado (阿多定理没有说明的事)
阿多定理使每个有限维*代数*成为矩阵代数。但它并没有使单连通的*群*成为矩阵群。证明中的$GL(V)$的子群具有正确的李代数，但它的万有覆叠群可能没有忠实表示。第4.7节有一个例子。
:::

## 所有具有一个代数的连通群

::: corollary cor:lcor-equivalence (具有给定李代数的群) {lean="none: the statement uses the universal covering group, which Mathlib does not have"}
设$G$是单连通李群，其李代数为$\mathfrak{g}$。

1. 如果$\Gamma$是$G$中心的一个离散子群，则$G/\Gamma$是一个连通李群，其李代数同构于$\mathfrak{g}$，且$\pi_1(G/\Gamma) \cong \Gamma$。每一个李代数同构于$\mathfrak{g}$的连通李群，都同构于其中某一个。
2. 两个这样的群$G/\Gamma$和$G/\Gamma'$同构，当且仅当存在$G$的自同构$f$，使得$f(\Gamma) = \Gamma'$。
3. $f \mapsto df_e$是从$G$的自同构群$\operatorname{Aut}(G)$到$\operatorname{Aut}(\mathfrak{g})$的同构。
:::

::: proof
1\. 离散子群是闭的，并且$\Gamma$是正规的，因为它是中心的。由@cor:gsub-quotient-group，商$G/\Gamma$是李群，且投影$q \colon G \to G/\Gamma$是同态，其微分的核为$0$，并且是满射。所以$q$是$G/\Gamma$的万有覆盖，且$\pi_1(G/\Gamma) \cong \ker q = \Gamma$（@thm:lcor-universal-cover-group）。反之，设$G'$是连通李群，并带有同构$\varphi \colon \mathfrak{g} \to \mathfrak{g}'$。它积分成同态$F \colon G \to G'$。由@lem:lcor-covering-hom，$F$是满射，其核$\Gamma$是离散且中心的。诱导映射$G/\Gamma \to G'$是李群的双射同态，因此是同构（@cor:gliea-bijective）。

2\. 设$q$和$q'$是两个投影。若$f(\Gamma) = \Gamma'$，则$q' \circ f$的核为$\Gamma$，并诱导同构$G/\Gamma \to G/\Gamma'$。反之，设$F \colon G/\Gamma \to G/\Gamma'$是同构。$\mathfrak{g}$的同构$(dq'_e)^{-1} \circ dF \circ dq_e$积分成$G$的自同构$f$。同态$q' \circ f$和$F \circ q$有相同的微分，因此相等。它们的核分别是$f^{-1}(\Gamma')$和$\Gamma$。

3\. 这是$H = G$的@cor:lcor-simply-connected-iso，其中@thm:lcor-integrate唯一。
:::

要列出李代数$\mathfrak{g}$的连通群，需要三个信息：单连通群、它的中心，以及$\operatorname{Aut}(\mathfrak{g})$对中心离散子群的作用。

::: example ex:lcor-so4-groups (具有代数$\mathfrak{so}(4)$的群)
我们将在@thm:lcor-low-rank中看到，$SU(2) \times SU(2)$是$SO(4)$的universal covering group，其核为$\{(1, 1), (-1, -1)\}$。设$G = SU(2) \times SU(2)$，其中心为$\{1, -1\} \times \{1, -1\}$（@ex:gliea-center-sun）。该群有五个子群，对应五个商群，如@fig:lcor-groups所示：

| $\Gamma$ | $G/\Gamma$ |
| --- | --- |
| $\{(1, 1)\}$ | $SU(2) \times SU(2)$ |
| $\{(1, 1), (-1, 1)\}$ | $SO(3) \times SU(2)$ |
| $\{(1, 1), (1, -1)\}$ | $SU(2) \times SO(3)$ |
| $\{(1, 1), (-1, -1)\}$ | $SO(4)$ |
| 中心 | $SO(3) \times SO(3)$ |

$G$的自同构$(p, q) \mapsto (q, p)$把第二个子群映到第三个子群，所以这两个群同构。没有自同构把第四个子群映到第二个或第三个子群。要看清这一点，注意$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$恰有两个单理想，就是两个直和项（@thm:kill-simple-ideals）。因此$G$的自同构保持或交换子群$SU(2) \times \{1\}$和$\{1\} \times SU(2)$。于是它保持中心中落在其中之一但不等于单位元的元素的集合$\{(-1, 1), (1, -1)\}$。因此它固定$(-1, -1)$。

所以，在同构意义下，具有李代数$\mathfrak{so}(4)$的连通李群恰好有四个。群$SO(4)$和$SO(3) \times SU(2)$的基本群都有两个元素，但它们不同构。
:::

::: figure fig:lcor-groups {fig=g12-lcor-groups width=1.0}
具有李代数$\mathfrak{so}(4)$的群。每条竖线表示一个二叶覆盖，从上面的群覆盖到下面的群。每个群旁边是$SU(2) \times SU(2)$之中心的子群$\Gamma$，其中$\pm$表示元素$\pm 1$。虚线连接的两个群同构。
:::

::: example ex:lcor-axb (具有代数$x \mapsto ax + b$的群)
设$\mathfrak{g}$以$x, y$为基，具有$[x, y] = y$。由@prop:lalg-dim-two可知，这是维度为$2$的非阿贝尔李代数中，唯一的一个，至多同构。案例2的构造得到群$\mathbb{R} \rtimes \mathbb{R}$。
$$ (b, s)(b', s') = (b + e^sb', \, s + s') . $$
这是实直线上映射$x \mapsto e^sx + b$构成的群。它单连通。中心中的元素$(b, s)$满足：对所有$b'$和$s'$，有$b + e^sb' = b' + e^{s'}b$。取$b' = 0$可得$b = 0$，进而得到$e^s = 1$。因此中心是平凡的，由@cor:lcor-equivalence可知，这是具有李代数$\mathfrak{g}$的唯一的连通李群。
:::

::: check chk:lcor-third
1. 哪些连通李群的李代数是$\mathbb{R}$？
2. 情况2的证明在哪里用到了$\mathfrak{g}$可解？
3. 设$G$是一个连通李群，其中心为$\{e\}$，设$\mathfrak{g}$为其李代数。$G$是矩阵群吗？
:::
