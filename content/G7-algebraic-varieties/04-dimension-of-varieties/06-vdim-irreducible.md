---
title: 不可约性检验
---

## 超平面上的点

从方程中很难看出一个代数簇是不可约的。通常有更简便的方法：将其映射到一个不可约的代数簇上，并观察其纤维。

::: example ex:vdim-incidence (超平面上的点与经过它的超平面)
在$\mathbb{P}^n$中的一个超平面$a_0x_0 + \dots + a_nx_n = 0$由另一个$\mathbb{P}^n$上的点$a = [a_0 : \dots : a_n]$确定。一个点与其经过的超平面的配对构成闭集。
$$ I = \{ (x, a) \in \mathbb{P}^n \times \mathbb{P}^n : a_0x_0 + \dots + a_nx_n = 0 \} . $$
第二个投影在$a$的纤维就是这个超平面本身，它是一个$\mathbb{P}^{n - 1}$。因此可以预期$I$是不可约的，维数为$n + (n - 1) = 2n - 1$。当$n = 1$时，这是对的：$I$是$[a_0 : a_1] \mapsto [-a_1 : a_0]$的图象，是一条同构于$\mathbb{P}^1$的曲线。
:::

::: theorem thm:vdim-irreducible (由纤维不可约) {lean="none: Mathlib has no theorem on the dimension of fibres of morphisms of varieties, so this criterion for irreducibility has no statement there"}
设$\varphi : X \to Y$是拟射影簇之间的满射态射，并且把闭集映成闭集，例如当$X$是射影的（@cor:mrat-image）时。假设$Y$不可约，并且$\varphi$的所有纤维都不可约，维数都等于$e$。那么$X$不可约，并且$\dim X = \dim Y + e$。
:::

::: proof
设$X_1, \dots, X_l$为$X$的分量。集合$\varphi(X_i)$是闭集，它们的并集是不可约集$Y$。因此其中一些等于$Y$，即那些满足$i \le t$的集合。对于$i \le t$，令$e_i = \dim X_i - \dim Y$，并令$\varphi_i : X_i \to Y$为$\varphi$的限制。

由@thm:vdim-fibres可知，在$Y$的一个非空开子集上，每个纤维$\varphi_i^{-1}(q)$满足$i \le t$，其维数为$e_i$。我们将这个区域进一步缩小，使其不与满足$i > t$的闭集$\varphi(X_i)$相交。取其中一点$q$。纤维$\varphi^{-1}(q)$是不可约的，且是闭集$\varphi_1^{-1}(q), \dots, \varphi_t^{-1}(q)$的并。因此它等于其中之一，比如第一个。故得$e_1 = e$。

现在设$q$是$Y$中的任意一点。集合$\varphi_1^{-1}(q)$非空，因为$\varphi(X_1) = Y$。由@thm:vdim-fibres的第1部分，它的维数至少是$e_1 = e$。它是维数为$e$的不可约集$\varphi^{-1}(q)$的闭子集，所以这两个集合相等。这对每个$q$都成立，因此$X_1 = X$。
:::

在@ex:vdim-incidence中，簇$I$是射影的，所有$\mathbb{P}^n$上的纤维都不可约，维数为$n - 1$。因此$I$不可约，维数为$2n - 1$，这对每个$n \ge 1$都成立。

::: pitfall pit:vdim-closed-map (这个映射必须是闭合的)
设$X = V(xy - 1) \cup \{ (0, 0) \}$，令$\varphi : X \to \mathbb{A}^1$为投影到$x$。所有纤维都是单点，因此是不可约的，维度为$0$，且$\mathbb{A}^1$是不可约的。但$X$有两个连通分支。闭集$V(xy - 1)$的像不是闭集。
:::

## 秩较小的矩阵

把$k$上$m \times n$矩阵与$\mathbb{A}^{mn}$中的点等同起来。秩至多为$r$的矩阵构成闭子集$M_r$，因为它们是所有$r + 1$阶子式的公共零点。

::: definition def:vdim-determinantal (行列式簇)
当$0 \le r \le \min(m, n)$时，**行列式簇**$M_r = M_r(m, n) \subseteq \mathbb{A}^{mn}$是秩至多为$r$的$m \times n$矩阵的集合。
:::

::: lean def:vdim-determinantal
:::

秩为$1$、大小为$2 \times 3$的矩阵有多少个参数？它是列$B \in k^2$与行$C \in k^3$的乘积$BC$。这给出$5$个参数。但对每个$g \ne 0$，矩阵$(gB)(g^{-1}C)$都相同。所以少掉一个参数，我们预期维数为$4$（@fig:vdim-ranks）。一般的证明也一样。

::: figure fig:vdim-ranks {fig=g7-vdim-ranks width=0.72}
$2 \times 3$矩阵按秩的分布示意图。零矩阵是一个点，秩至多为$1$的矩阵构成一个维数为$4$的簇，全体矩阵构成$\mathbb{A}^6$。
:::

::: proposition prop:vdim-determinantal (行列式簇的维数)"}
设$0 \le r \le \min(m, n)$。簇$M_r \subseteq \mathbb{A}^{mn}$不可约，并且
$$ \dim M_r = r(m + n - r) , \qquad mn - \dim M_r = (m - r)(n - r) . $$ {#eq:vdim-determinantal}
:::

::: proof
对于$r = 0$，集合是一个点。设$r \ge 1$。一个矩阵的秩至多为$r$，当且仅当它是某个$m \times r$矩阵与某个$r \times n$矩阵的乘积。因此，该态射
$$ \mu : \mathbb{A}^{m \times r} \times \mathbb{A}^{r \times n} \to M_r , \qquad (B, C) \mapsto BC $$
是满射。它的源空间是维数为$mr + rn$的仿射空间。不可约集的像不可约，因此$M_r$不可约。

设$A = B_0C_0$的秩恰好为$r$。则$B_0$和$C_0$的秩为$r$。我们证明
$$ \mathrm{GL}_r(k) \to \mu^{-1}(A) , \qquad g \mapsto (B_0g, \, g^{-1}C_0) $$ {#eq:vdim-rank-fibre}
是簇的同构。设$BC = A$。$B$的各列张成$A$的列空间，$B_0$的各列也张成同一列空间。所以对唯一的$g \in \mathrm{GL}_r(k)$有$B = B_0g$。于是$B_0(gC) = B_0C_0$。由于线性映射$B_0$是单射，$C = g^{-1}C_0$。所以这个映射是双射。为求其逆，取$B_0$的$r$行，它们构成可逆矩阵$B_0'$，再取$B$的同样这些行，记作$B'$。则$g = (B_0')^{-1}B'$由$B$的各元素的项的多项式给出。

秩恰好为$r$的矩阵构成$M_r$中的一个非空开子集。在该集合上的$\mu$的纤维维数为$\dim \mathrm{GL}_r(k) = r^2$。由@thm:vdim-fibres的第2部分可知，这等于$mr + rn - \dim M_r$。因此$\dim M_r = r(m + n - r)$，且$mn - r(m + n - r) = (m - r)(n - r)$。
:::

$(r + 1) \times (r + 1)$阶子式的个数通常比余维数大得多。对于秩至多为$1$的$2 \times 3$矩阵，有三个子式，余维数为$2$。锥$M_1(2, 3)$对应的射影簇是 Segre 簇$\mathbb{P}^1 \times \mathbb{P}^2 \subseteq \mathbb{P}^5$（@prop:mrat-segre）。其维数为$3 = 4 - 1$，与@lem:vdim-cone一致。

::: check chk:vdim-irreducible
1. 求所有行列式为$0$的$n \times n$矩阵构成的变种的维数，先考虑一个方程的情况，再考虑@eq:vdim-determinantal个方程的情形。
2. 所有形如$(p, q) \in \mathbb{P}^n \times \mathbb{P}^n$与$p = q$的点对构成的变种是否不可约？其第一个投影的纤维是什么？
3. 设$\varphi : X \to Y$如@thm:vdim-irreducible中所述，但只假设纤维不可约，不假设它们的维数相等。求一个可约的$X$。*提示：* 取$X \subseteq \mathbb{P}^1 \times \mathbb{P}^1$。
:::
