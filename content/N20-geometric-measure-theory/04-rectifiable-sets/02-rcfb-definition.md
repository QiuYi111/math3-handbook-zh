---
title: 可求长集
---

全章中$m$和$n$都是整数，且$1 \le m \le n$。若一个集合是$\mathcal{H}^m$-可测的，就称它可测。

::: definition def:rcfb-rectifiable (可求长集)
可测集$E \subset \mathbb{R}^n$称为$m$-**可求长集**，如果存在可数多个利普希茨映射$f_i \colon \mathbb{R}^m \to \mathbb{R}^n$，使得
$$ \mathcal{H}^m \Big( E \setminus \bigcup_i f_i(\mathbb{R}^m) \Big) = 0 . $$ {#eq:rcfb-rectifiable}
:::

有些书说“可数$m$-可求长”。对于$m = 0$，同样的说法得到的是可数集，我们不考虑这种情况。由@thm:lipf-kirszbraun，只需每个$f_i$定义在$\mathbb{R}^m$的某个子集上。

这个定义允许两种情形，而“曲面”一词并不会让人想到它们。每个满足$\mathcal{H}^m(E) = 0$的集合$E$都是$m$-可求长的。而且$E$可以有无限测度：整个$\mathbb{R}^m$都是$m$-可求长的。但$f_i$把球$B(0, k)$映到测度至多为$\operatorname{Lip}(f_i)^m \omega_m k^m$的集合。所以可求长集是可数个有限测度集合的并：它的测度是*σ-有限*的。

::: pitfall pit:rcfb-null (零测集可以很怪)
对零测集而言，可求长性没有意义。平面上维数为$\frac12$的康托尔集是$1$-可求长的，因为它的长度为$0$。在关于可求长集的陈述中，总要读作“除去一个$\mathcal{H}^m$测度为零的集合”。
:::

::: example ex:rcfb-dense (一个长度有限的稠密集)
设$q_1, q_2, \dots$为$\mathbb{Q}^2$中的点，设$S_j$为长度为$2^{-j}$、中心为$q_j$的线段，方向任意。集合$E = \bigcup_j S_j$是$1$-可求长的，且$\mathcal{H}^1(E) \le \sum_j 2^{-j} = 1$。它在平面上稠密，如@fig:rcfb-dense所示。$E$的闭包面积无限，所以闭包不能说明$E$。我们将看到，尽管如此，$E$在几乎每个点处都有切线，因为这样的点附近的其他线段总长度很小。
:::

::: figure fig:rcfb-dense {fig=n20-rcfb-dense width=0.9}
(a) 如@ex:rcfb-dense中那样的集合的前$60$条线段，在一个正方形内。这里的长度衰减比$2^{-j}$慢，以便看到更多线段。(b) (a) 中的小正方形放大后的图。其中大部分长度来自一条线段。
:::

## 紧的部分

测度论中有两个事实经常使用。设$E$可测且$\mathcal{H}^m(E) < \infty$。则测度$\mathcal{H}^m \llcorner E$是Radon测度（@sec:hcov-densities），并且是内正则的（@prop:rmk-inner-finite）。因此，在零测集之外，$E$包含互不相交的紧集$K_1, K_2, \dots$，满足$\mathcal{H}^m(E \setminus \bigcup_i K_i) = 0$。对σ-有限测度，我们对可数多个部分分别应用这一结论。特别地，在零测集之外，具有σ-有限测度的可测集是Borel集。

设 $M \subset \mathbb{R}^n$，并假设每个 $x \in M$ 都有一个开邻域 $W$，使得 $M \cap W$ 是 $C^1$ 类函数 $\varphi \colon U \to T^\perp$ 的图像。这里 $T \in \mathbf{G}(n, m)$，且 $U \subset T$ 是开集。则 $M$ 是一个 $m$ 维的$C^1$类*子流形*。*切空间* $T_xM$ 是 $D\varphi$ 在 $x$ 下方的点处的图像。我们可以取 $T = T_xM$，再取一个更小的 $U$，在它上面，对给定的 $\varepsilon > 0$，有 $|D\varphi| \le \varepsilon$。

::: theorem thm:rcfb-c1 (可求长集与 $C^1$ 类曲面)
可测集 $E \subset \mathbb{R}^n$ 是 $m$-可求长的，当且仅当存在可数多个 $C^1$ 类的 $m$ 维子流形 $M_i$，满足 $\mathcal{H}^m(E \setminus \bigcup_i M_i) = 0$。
:::

::: proof
首先假设这样的 $M_i$ 存在。以有理点为球心、有理数为半径的球构成开集的一个可数基。因此，每个 $M_i$ 都是可数多个函数 $\varphi \colon U \to T^\perp$ 的图像的并，这些函数定义在球 $U$ 上，且满足 $|D\varphi| \le 1$。映射 $u \mapsto u + \varphi(u)$ 在 $U$ 上是利普希茨的，并由 @thm:lipf-kirszbraun 延拓到 $T \cong \mathbb{R}^m$。所以 $E$ 是可求长的。

反过来，只需在零测集之外覆盖 $f(\mathbb{R}^m)$，且只需对一个利普希茨映射 $f$ 证明。由 @thm:lipf-lusin 可知，存在 $C^1$ 类映射 $g_j$，满足 $|\{f \ne g_j\}| < \frac1j$。集合 $Z = \bigcap_j \{f \ne g_j\}$ 是零测集，所以 $\mathcal{H}^m(f(Z)) = 0$，且
$$ f(\mathbb{R}^m) \subset f(Z) \cup \bigcup_j g_j(\mathbb{R}^m) . $$
设 $g$ 为 $g_j$ 之一。在一个球上，$g$ 是利普希茨的，所以 @sec:arco-area 在那里适用。由面积公式（@thm:arco-area），$Dg$ 不是单射的那些点的像，其测度至多为 $\int 0 \, dx = 0$。

设 $Dg(u)$ 是单射，$T$ 为其像，$P$ 为到 $T$ 上的正交投影。映射 $P \circ g$ 在 $u$ 处的导数可逆。由反函数定理（@thm:bder-inverse-function），它将 $u$ 的一个开邻域 $U$ 映为 $T$ 中的开集，其逆映射 $\psi$ 是 $C^1$ 类。所以 $g(U)$ 是 $(I - P) \circ g \circ \psi$ 的图像，是一个子流形。可数多个这样的 $U$ 覆盖所有这些点 $u$。
:::

下一个引理具有大多数证明所需要的形式：带有一个小常数的图的紧致片段。

::: lemma lem:rcfb-pieces (几乎平坦的片段)
设 $E \subset \mathbb{R}^n$ 是 $m$-可求长的，且 $\varepsilon > 0$。存在互不相交的紧集 $K_1, K_2, \dots \subset E$，满足 $\mathcal{H}^m(E \setminus \bigcup_i K_i) = 0$，使得对每个 $i$ 下式成立。$K_i$ 位于某个 $T_i \in \mathbf{G}(n, m)$ 中开球 $U_i$ 上 $C^1$ 函数 $\varphi_i \colon U_i \to T_i^\perp$ 的图像 $G_i$ 中，其利普希茨常数为 $\varepsilon$。
:::

::: proof
按上述方法用可数多个图覆盖 $M_i$ 的每个 @thm:rcfb-c1，其中在每个球上 $|D\varphi| \le \varepsilon$。这得到测度有限的图 $G_1, G_2, \dots$。集合 $E_i = E \cap G_i \setminus (G_1 \cup \dots \cup G_{i-1})$ 可测且互不相交，并且几乎覆盖 $E$。在每个 $E_i$ 中选取互不相交的紧集，使它除一个零测集外被这些紧集覆盖，再把它们全部排成一个序列。
:::

对于图映射 $g_i(u) = u + \varphi_i(u)$，取 $T_i \cong \mathbb{R}^m$，有
$$ |u - v| \le |g_i(u) - g_i(v)| \le \sqrt{1 + \varepsilon^2} \, |u - v| . $$ {#eq:rcfb-graph-map}
所以，在零测集之外，可求长集由紧致片段组成，每个片段都是 $\mathbb{R}^m$ 的紧致子集，且距离几乎不变。

::: check chk:rcfb-definition
1. $\mathbb{Q}^2$ 是平面上一个 $1$-可求长子集吗？平面本身是 $1$-可求长的吗？
2. $\mathbb{R}^n$ 中哪些可测集是 $n$-可求长的？
3. 证明 @thm:rcfb-c1 时，哪里用到了 $f$ 是利普希茨的，而不仅仅是连续的？
:::
