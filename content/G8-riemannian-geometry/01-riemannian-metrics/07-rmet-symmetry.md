---
title: 对称
---

球面从每一点看、沿每个方向看都一样。圆柱面从每一点看都一样，但绕圆柱和沿圆柱是两个不同的方向。

::: definition def:rmet-homogeneous (齐次与各向同性的流形)
黎曼流形$M$是**齐次黎曼流形**，如果对任意$p, q \in M$都存在$M$的等距变换$\varphi$使得$\varphi(p) = q$。它是**各向同性黎曼流形**，如果对每个$p \in M$和所有单位向量$u, v \in T_pM$都存在等距变换$\varphi$，使得$\varphi(p) = p$且$d\varphi_p u = v$。
:::

在齐次流形上，只需在一点处计算。

::: proposition prop:rmet-models-symmetric (模型是齐次且各向同性的)
设$M$为$\mathbb{R}^n$、$S^n$或$\mathbb{H}^n$。对任意两点$p, q \in M$，以及$T_pM$的任意正交归一基$(u_i)$和$T_qM$的任意正交归一基$(v_i)$，存在等距变换$\varphi$，使得$\varphi(p) = q$，且对每个$i$都有$d\varphi_p u_i = v_i$。
:::

::: proof
只需取一个固定点$p$和一个固定基$(u_i)$，因为可以复合逆变换。对$\mathbb{R}^n$，取$p = 0$和标准基。映射$x \mapsto Ax + q$（其中$A$的列为$v_i$）是等距变换。

对$S^n$，取$p = e_{n+1}$和$u_i = e_i$。列向量为$v_1, \dots, v_n, q$的矩阵$A$是正交的，因为$T_qS^n = q^\perp$。所以$x \mapsto Ax$是$S^n$的等距变换。

对$\mathbb{H}^n$，取相同的$p$、$u_i$和$A$。这些列满足$\langle v_i, v_j \rangle_{\mathrm{L}} = \delta_{ij}$、$\langle v_i, q \rangle_{\mathrm{L}} = 0$和$\langle q, q \rangle_{\mathrm{L}} = -1$。所以$A$保持$\langle \cdot, \cdot \rangle_{\mathrm{L}}$，并把双曲面映到自身。连通的上叶映到$Ae_{n+1} = q$所在的叶，即上叶。对$A^{-1}$同样成立。所以$A$给出$\mathbb{H}^n$的等距变换。
:::

::: example ex:rmet-hyperbolic-distance (双曲空间中的距离)
对$x, y \in \mathbb{H}^n$，有$\cosh d(x, y) = -\langle x, y \rangle_{\mathrm{L}}$。上一个证明中的等距变换$A$使两边不变，所以可以取$x = e_{n+1}$。由@eq:rmet-hyperbolic-polar得到$y = (\sinh r \, \omega, \cosh r)$，其中$r = d(x, y)$，从而$-\langle x, y \rangle_{\mathrm{L}} = \cosh r$。

设$x$和$y$对应于球中的点$a, b$。由@eq:rmet-sigma-inverse，
$$ -\langle x, y \rangle_{\mathrm{L}} = \frac{(1 + |a|^2)(1 + |b|^2) - 4 a \cdot b}{(1 - |a|^2)(1 - |b|^2)} = 1 + \frac{2 |a - b|^2}{(1 - |a|^2)(1 - |b|^2)} . $$
设$p = \kappa(a)$，$q = \kappa(b)$。两边平方可知$|\iota(z) - \iota(w)| = \frac{2|z - w|}{|z| |w|}$，所以$|p - q| = \frac{2|a - b|}{|a + e| |b + e|}$。由高度@eq:rmet-kappa-height，在半空间中得到
$$ d(p, q) = \operatorname{arcosh} \Big( 1 + \frac{|p - q|^2}{2 p_n q_n} \Big) . $$ {#eq:rmet-half-space-distance}
对$p = (-1, 1)$和$q = (1, 1)$，这等于$\operatorname{arcosh} 3 = 1.76275$。
:::

平直环面$\mathbb{R}^n/\Lambda$在$n \ge 2$时是齐次的（由平移），但不是各向同性的。由@prop:rmet-flat-tori的证明，固定$q(0)$的等距变换在此处的微分是$A \in O(n)$，其中$A\Lambda = \Lambda$。这样的$A$只有有限多个，因为$\Lambda$中在$v_i$条件下只有有限多个向量。

## 李群上的度量

设$G$是单位元为$e$的李群。若所有左平移$L_g$都是等距变换，则$G$上的度量称为左不变的。$T_eG$上的每个内积都恰好唯一地延拓成一个这样的度量，使得每个$d(L_g)_e$是从$T_eG$到$T_gG$的等距变换。它是光滑的，因为它在左不变向量场（@prop:lgp-orientable）的标架下的分量是常数。带这样的度量，$G$是齐次的。

::: definition def:rmet-biinvariant (双不变度量)
一个**双不变度量**是李群上的黎曼度量，使得所有左平移和所有右平移都是等距变换。
:::

对$h \in G$，设$\operatorname{Ad}(h)$是映射$x \mapsto hxh^{-1}$在$e$处的微分。它是$T_eG$上的线性映射，关于$h$光滑，且为$\operatorname{Ad}(gh) = \operatorname{Ad}(g)\operatorname{Ad}(h)$。由于$R_h(x) = xh = h(h^{-1}xh)$，我们有$d(R_h)_e = d(L_h)_e \circ \operatorname{Ad}(h^{-1})$。右平移与左平移可交换。因此，对于一个左不变度量，所有$R_h$都是等距变换，当且仅当它们在点$e$处是等距变换，即
$$ \langle \operatorname{Ad}(h)X, \operatorname{Ad}(h)Y \rangle_e = \langle X, Y \rangle_e \qquad \text{for all } h \in G, \ X, Y \in T_eG . $$ {#eq:rmet-ad-invariant}

::: proposition prop:rmet-biinvariant (紧群具有双不变度量)
每个紧致李群$G$，无论连通与否，都有双不变度量。
:::

::: proof
首先，我们需要一个在右平移下不变的积分。设$v_1, \dots, v_n$是$T_eG$的一组基，并设$F_k(g) = d(R_g)_e v_k$。如@prop:lgp-orientable中那样，这些场构成一个光滑标架，且$d(R_h) F_k(g) = F_k(gh)$。设$\mu$是满足$\mu(F_1, \dots, F_n) = 1$的$n$-形式。则$R_h^*\mu = \mu$。用$\mu$给$G$定向，使得$R_h$保持定向。对于光滑函数$u$，@def:stk-integral的积分$\int_G u \, \mu$存在，因为$G$是紧致的，且由@thm:stk-integral-well-defined
$$ \int_G (u \circ R_h) \, \mu = \int_G R_h^*(u\mu) = \int_G u \, \mu . $$ {#eq:rmet-group-integral}

现在，对$T_eG$上的任意内积$\langle \cdot, \cdot \rangle_0$在群上取平均：
$$ \langle X, Y \rangle_e = \int_G u_{X, Y} \, \mu , \qquad u_{X, Y}(g) = \langle \operatorname{Ad}(g)X, \operatorname{Ad}(g)Y \rangle_0 . $$
这是双线性的，也是对称的。对$X \ne 0$，函数$u_{X, X}$是正的，因为$\operatorname{Ad}(g)$可逆，所以$\langle X, X \rangle_e > 0$。对$h \in G$，我们有$u_{\operatorname{Ad}(h)X, \operatorname{Ad}(h)Y}(g) = u_{X, Y}(gh)$，因为$\operatorname{Ad}(g)\operatorname{Ad}(h) = \operatorname{Ad}(gh)$。由@eq:rmet-group-integral，这给出@eq:rmet-ad-invariant。因此，在$e$处取值为$\langle \cdot, \cdot \rangle_e$的左不变度量是双不变的。
:::

一个不紧致的群可能没有这样的度量（@exr:rmet-sl2）。

::: example ex:rmet-su2 (SU(2) 是单位球面)
在复$2 \times 2$矩阵的空间上取内积$\frac12 \operatorname{Re} \operatorname{tr}(X^*Y)$。从任一侧乘一个酉矩阵都保持这个内积。因此，它在$SU(2)$上的限制是一个双不变度量。由@eq:lgp-su2，$SU(2)$中的矩阵$A$的第一列是$(\alpha, \beta)$，满足$|\alpha|^2 + |\beta|^2 = 1$，且$\frac12 \operatorname{Re} \operatorname{tr}(A^*A') = \operatorname{Re}(\bar{\alpha}\alpha' + \bar{\beta}\beta')$是$\mathbb{R}^4$的点积。所以$A \mapsto (\alpha, \beta)$是从$SU(2)$到单位球面$S^3$的等距映射。由@thm:lgp-su2-so3，$SO(3)$是模$\{ 1, -1 \}$的商。带有@prop:rmet-covering-metric的度量时，它与$\mathbb{R}P^3$等距，并且这个度量也是双不变的。
:::

::: check chk:rmet-symmetry
1. $S^2 \times \mathbb{R}$的乘积是齐次的吗？
2. 为什么交换李群上的每个左不变度量都是双不变的？
3. 设$x \in \mathbb{H}^2$有$x_3 = 2$。$x$到$(0, 0, 1)$的距离是多少？
:::
