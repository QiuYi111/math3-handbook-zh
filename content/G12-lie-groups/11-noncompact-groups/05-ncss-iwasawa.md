---
title: Iwasawa 分解
---

Gram-Schmidt 过程将矩阵 $SL(n, \mathbb{R})$ 写成 $kan$，其中 $k$ 正交，$a$ 为对角矩阵且对角元素为正，$n$ 为上三角矩阵且对角元素为 1（@lem:mahl-kan）。这三个部分在每一个 $G$ 中都有其意义。我们沿用第 11.4 节中对 $\theta$、$\mathfrak{a}$ 和 $\mathfrak{a}^+$ 的选择，并令 $A = \exp\mathfrak{a}$ 和 $N = \exp\mathfrak{n}$。

::: lemma lem:ncss-triangular (一个适配基) {lean="none: the proof is long and is left to a later pass"}
$\mathfrak{g}$ 有一组基，它关于 $\kappa_\theta$ 正交归一。在这组基下，$\operatorname{ad} U$ 在 $U \in \mathfrak{k}$ 上是斜对称的，$\operatorname{ad} H$ 在 $H \in \mathfrak{a}$ 上是对角的，$\operatorname{ad} X$ 在 $X \in \mathfrak{n}$ 上是严格上三角的。
:::

::: proof
修正 $H_0 \in \mathfrak{a}^+$。取空间 $\mathfrak{g}_\beta$ 关于 $\beta \in \Phi \cup \{0\}$ 的正交基，並將所有向量按數字 $\beta(H_0)$ 的大小順序排列。若 $X \in \mathfrak{g}_\alpha$ 與 $\alpha \in \Phi^+$，則 $\operatorname{ad} X$ 將 $\mathfrak{g}_\beta$ 映射為 $\mathfrak{g}_{\alpha + \beta}$，且 $(\alpha + \beta)(H_0) > \beta(H_0)$。因此 $\operatorname{ad} X$ 將基中的每個向量映射為前面若干向量的線性組合。其餘部分為 @lem:ncss-brackets。
:::

::: theorem thm:ncss-iwasawa (Iwasawa 分解) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设 $G$ 是连通李群，其半单李代数为 $\mathfrak{g} \ne 0$。

1. $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{a} \oplus \mathfrak{n}$.
2. $A$、$N$ 和 $AN$ 是闭的、单连通的子群，且对 $a \in A$ 有 $aNa^{-1} = N$。映射 $\exp \colon \mathfrak{a} \to A$ 和 $\exp \colon \mathfrak{n} \to N$ 是微分同胚。
3. 映射 $K \times A \times N \to G$，$(k, a, n) \mapsto kan$，是微分同胚。
:::

第三部分是 $G$ 的 **Iwasawa 分解**。对 $g = kan$，我们用 $\log a$ 表示使 $\exp H = a$ 的 $H \in \mathfrak{a}$。

::: proof
我们使用 @lem:ncss-triangular 给出的基。

*第一部分。* 对 $\alpha \in \Phi^+$ 和 $X \in \mathfrak{g}_{-\alpha}$，有 $X = (X + \theta X) - \theta X \in \mathfrak{k} + \mathfrak{n}$。由于 $\mathfrak{g}_0 = \mathfrak{m} \oplus \mathfrak{a}$，这三个空间张成 $\mathfrak{g}$。设 $U + H + X = 0$，其中 $U \in \mathfrak{k}$、$H \in \mathfrak{a}$、$X \in \mathfrak{n}$。那么 $\operatorname{ad} U = -\operatorname{ad} H - \operatorname{ad} X$ 既是斜对称的又是上三角的，所以它是 $0$。其余部分的对角元素是 $\operatorname{ad} H = 0$。所以 $U = H = X = 0$，因为 $\operatorname{ad}$ 是单射。

*第二部分，群 $N$。* 李代数 $\mathfrak{n}$ 是幂零的，因为足够多个严格上三角矩阵的乘积是 $0$。由 @prop:gexp-nilpotent，$\exp\mathfrak{n}$ 是以 $\mathfrak{n}$ 为李代数的连通李子群，且 $\exp \colon \mathfrak{n} \to N$ 是局部微分同胚。矩阵 $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$ 通过有限的对数级数确定 $\operatorname{ad} X$，因此也确定 $X$。所以 $\exp$ 在 $\mathfrak{n}$ 上是单射。设 $\exp X_i \to g$ 在 $G$ 中。于是矩阵 $\operatorname{ad} X_i = \log\operatorname{Ad}(\exp X_i)$ 收敛，所以 $X_i \to X \in \mathfrak{n}$ 且 $g = \exp X$。因此 $N$ 是闭的，且 $\exp \colon \mathfrak{n} \to N$ 是微分同胚。

*群 $A$ 和 $AN$。* 同样的论证适用于 $A$，只需用正对角矩阵的对数。这样的矩阵若其极限可逆，则极限仍是正的。由 $\operatorname{Ad}(a)\mathfrak{n} = \mathfrak{n}$ 得到 $aNa^{-1} = N$，所以 $AN$ 是一个群。设 $a_in_i \to g$。$\operatorname{Ad}(a_in_i)$ 的对角部分是 $\operatorname{Ad}(a_i)$。它收敛到 $\operatorname{Ad}(g)$ 的对角部分，后者是上三角的且可逆。所以 $\log a_i$ 收敛，$a_i \to a \in A$ 且 $n_i \to a^{-1}g \in N$。因此 $AN$ 是闭的，$A \times N \to AN$ 是同胚。所以这三个群都同胚于向量空间。

*第三部分，单射。* 设 $g \in K \cap AN$。则 $\operatorname{Ad}(g)$ 是正交的、上三角的，且对角元素为正，所以它是 $1$。取 $g = an$，这给出 $\operatorname{Ad}(a) = 1$，$a = e$，进而 $n = e$。所以 $K \cap AN = \{e\}$。若 $kan = k'a'n'$，则 $k = k'$ 且 $an = a'n'$，同时 $a = a'$ 且 $n = n'$。

*微分。* 取 $U \in \mathfrak{k}$、$H \in \mathfrak{a}$、$X \in \mathfrak{n}$，沿 $k\exp(sU)$、$a\exp(sH)$、$\exp(sX)n$ 移动三个因式。所得乘积为
$$ k \cdot \exp(sU)\exp(sH)\exp(s\operatorname{Ad}(a)X) \cdot an . $$ {#eq:ncss-moved}
它在$s = 0$处的导数是$U + H + \operatorname{Ad}(a)X$经左平移和右平移后的像。由第1部分可知，该向量仅当$U = H = X = 0$时为$0$。因此，此映射是局部微分同胚，其像集是开集。

*满射。* 设 $k_ia_in_i \to g$。群 $\operatorname{Ad}(K)$ 是紧的，所以选取子列后有 $\operatorname{Ad}(k_i) \to \operatorname{Ad}(k)$，其中 $k \in K$。于是 $\operatorname{Ad}(a_in_i)$ 收敛。同上可得 $a_i \to a \in A$ 且 $n_i \to n \in N$。所以对 $g_i = k_ia_in_i$，$k_i = g_i(a_in_i)^{-1}$ 也收敛，且其极限落在闭群 $K$ 中。因此 $g \in KAN$。像集既开又闭，而 $G$ 是连通的。
:::

所以 $AN$ 在 $G/K$ 上简朴传递地作用：对每个点，恰有一个元素把 $eK$ 送到该点。对 $SL(2, \mathbb{R})$，空间 $G/K$ 是上半平面，且
$$ \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix} \operatorname{diag}(\sqrt y, 1/\sqrt y) \cdot i = x + iy . $$ {#eq:ncss-half-plane}
这三个群各自的轨道见 @fig:ncss-iwasawa。

::: figure fig:ncss-iwasawa {fig=g12-ncss-iwasawa width=1.0}
$K$、$A$、 $N$ 在上半平面中的轨道。$K$ 绕 $i$ 旋转。$A$ 沿从 $0$ 出发的射线移动，$N$ 沿水平线移动。
:::

::: pitfall pit:ncss-orders (因子的顺序)
$kan$ 的逆是 $n^{-1}a^{-1}k^{-1}$，所以 $G = NAK$ 也成立，只是因子换了位置。对 $g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$，当写成 $kan$ 时对角因子是 $\operatorname{diag}(2.2361, 0.4472)$，当写成 $nak$ 时对角因子是 $\operatorname{diag}(0.7071, 1.4142)$。第二个结论由 $g(i) = \frac{3 + i}{2}$ 和 @eq:ncss-half-plane 推出。本章采用 $kan$。各书的约定不同。
:::

::: corollary cor:ncss-kak (分解 $K\overline{A^+}K$) {lean="none: the proof needs the Cartan decomposition of a group, which this library has not stated yet"}
每个 $g \in G$ 都可以写成 $k_1\exp(H)k_2$，其中 $k_1, k_2 \in K$ 且 $H \in \overline{\mathfrak{a}^+}$。元素 $H$ 是唯一的。
:::

我们写作 $\overline{A^+} = \exp\overline{\mathfrak{a}^+}$。对于 $SL(n, \mathbb{R})$，矩阵 $\exp H$的元素是 $g$的奇异值，按降序排列（@cor:spec-svd）。

::: proof
设 $g = k\exp X$，其中 $X \in \mathfrak{p}$。由 @thm:ncss-a-conjugate 得 $X = \operatorname{Ad}(k')H$，其中 $H \in \mathfrak{a}$。轨道 $WH$ 与 $\overline{\mathfrak{a}^+}$ 相交（@prop:wgrp-fundamental-domain）。由于 $W$ 是 $N_K(\mathfrak{a})$ 的像，我们可以改变 $k'$，使 $H \in \overline{\mathfrak{a}^+}$。于是 $g = kk'\exp(H)k'^{-1}$。

设 $g = k_1\exp(H)k_2$。取 @thm:ncss-cartan 中的 $\Theta$，得到 $\Theta(g)^{-1}g = k_2^{-1}\exp(2H)k_2 = \exp(2\operatorname{Ad}(k_2^{-1})H)$。所以 $g$ 决定 $\operatorname{Ad}(k_2^{-1})H \in \mathfrak{p}$。若 $H'$ 是另一种选择，则 $H$ 和 $H'$ 在 $\operatorname{Ad}(K)$ 下共轭，所以它们落在 $W$ 的同一个轨道里（@cor:ncss-orbits）。这个轨道在 $\overline{\mathfrak{a}^+}$ 中只有一个点。
:::

外因子并不唯一。如果$m \in K$与$\exp H$可交换，则$k_1m$和$m^{-1}k_2$也可交换。在双曲盘中，这些是极坐标：$k_1$表示方向，$H$表示到中心的距离（@fig:ncss-kak）。在中心处没有方向。

::: figure fig:ncss-kak {fig=g12-ncss-kak width=0.6}
双曲圆盘中的极坐标。对 $H = \operatorname{diag}(t, -t)$，点 $k\exp(H) \cdot 0$ 到中心的距离为 $2t$。这些圆对应 $t = 0.25, 0.5, 0.75, \dots$。
:::

::: check chk:ncss-iwasawa
1. 该定理对 $SL(n, \mathbb{C})$ 给出哪三个群？对紧群又给出哪几个？
2. 把$\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$写成$kan$。
:::
