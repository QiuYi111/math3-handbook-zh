---
title: 韦伊技巧
---

从$\mathfrak{sl}(2, \mathbb{R})$到$\mathfrak{sl}(2, \mathbb{C})$这一步在最后的证明中也适用于其他实形式。对于紧致形式$\mathfrak{su}(n)$，它将紧群的表示联系到复群的表示。韦伊于1925年使用了这一方法。

在复空间上的有限维表示$\Phi \colon SL(n, \mathbb{C}) \to GL(V)$若满足$\Phi(g)$的每一项是$g$的各分量的全纯函数（按@def:gliea-complex-lie-group的意义），则称为全纯表示。这等价于$d\Phi_I$是复线性的：在$g$处的微分是$gZ \mapsto \Phi(g) \, d\Phi_I(Z)$。

::: proposition prop:lcor-unitary-trick ($SU(n)$和$SL(n, \mathbb{C})$的表示) {lean="none: the proof needs the integration of homomorphisms of Lie algebras, which this library has not stated yet"}
设 $n \ge 2$，设 $V$为一个有限维的复向量空间。限制与微分给出以下之间的双射：

- $SL(n, \mathbb{C})$在$V$上的全纯表示；
- $SU(n)$在$V$上的连续表示；
- $\mathfrak{sl}(n, \mathbb{C})$在$V$上的复线性表示；
- $\mathfrak{su}(n)$在$V$上的实线性表示。

这四个相互关联的表示有相同的不变子空间。这四种表示中的每一个都是不可约表示的直和。
:::

::: proof
*代数。*由@eq:gliea-skew-hermitian，每个$Z \in \mathfrak{sl}(n, \mathbb{C})$都可唯一写成$X + iY$，其中$X, Y \in \mathfrak{su}(n)$。因此$\mathfrak{su}(n)$的实线性表示$\varphi$恰有一个复线性延拓$\varphi_{\mathbb{C}}(X + iY) = \varphi(X) + i\varphi(Y)$。它保持括号，因为$\varphi_{\mathbb{C}}([Z, Z']) = [\varphi_{\mathbb{C}}(Z), \varphi_{\mathbb{C}}(Z')]$的两边都是复双线性的，并且在$Z, Z' \in \mathfrak{su}(n)$上一致。所以它是$\mathfrak{sl}(n, \mathbb{C})$的表示。

*群.* 群$SU(n)$是单连通的（@thm:gsub-pi1-classical）。所以微分给出了从$SU(n)$的光滑表示到$\mathfrak{su}(n)$的光滑表示的双射（@thm:lcor-integrate），并且每个连续表示都是光滑的（@thm:gexp-continuous-smooth）。由@thm:gsub-polar知，$SL(n, \mathbb{C})$与$SU(n)$和一个实向量空间的乘积微分同胚，所以它也是单连通的。因此，每个$\varphi_{\mathbb{C}}$都可积分成$SL(n, \mathbb{C})$的表示$\Phi$，而且由于$\varphi_{\mathbb{C}}$是复线性的，这个表示是全纯的。$\Phi$限制在$SU(n)$上的微分是$\varphi$。所以这四组表示一一对应。

*不变子空间。* 设$W \subseteq V$是子空间。若连通群保持$W$，则其代数也保持，这由$t \mapsto F(\exp tX)w$的导数得到。若代数保持$W$，则指数映射像也保持，而它们生成该群。并且$\varphi$保持$W$当且仅当$\varphi_{\mathbb{C}}$保持，因为$W$是复子空间。代数$\mathfrak{sl}(n, \mathbb{C})$是半单的（@ex:kill-semisimple），所以由@thm:ssla-weyl，它的表示是不可约表示的和。由本步骤的第一部分，同样结论对其余三种也成立。
:::

韦伊走的是相反的方向。对紧群，可以通过在群上取平均得到一个不变内积，从而得到不变子空间的补空间。该命题把它们对应到$\mathfrak{sl}(n, \mathbb{C})$上。“酉技巧”这个名字指的就是这一步。

::: example ex:lcor-su2-reps ($SU(2)$和$SO(3)$的表示)
设$V_m$为两个变量$z_1, z_2$中次数为$m$的齐次多项式空间，维数为$m + 1$。群$SL(2, \mathbb{C})$通过$(gf)(z) = f(g^{-1}z)$作用于此空间，且该作用是全纯的。由@prop:lcor-unitary-trick可知，空间$V_m$在群$SU(2)$下不可约，当且仅当它在群$\mathfrak{sl}(2, \mathbb{C})$下不可约。

确实如此。对角矩阵$\operatorname{diag}(a, a^{-1})$通过$a^{m - 2j}$作用在$z_1^jz_2^{m - j}$上；当$a$选得当时，这些数两两不同。所以非零不变子空间$W$含有一个单项式。代数中的元素$\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$通过$-z_2\partial/\partial z_1$作用，其转置通过$-z_1\partial/\partial z_2$作用。它们把一个单项式带到所有其他单项式。所以$W = V_m$。由@thm:sltw-classification知，这些都是$\mathfrak{sl}(2, \mathbb{C})$的不可约表示，因而也是$SU(2)$的不可约表示。

元素$-1 \in SU(2)$通过$(-1)^m$作用在$V_m$上。由@cor:lcor-descend知，表示$V_m$恰好来自$SO(3)$，当且仅当$m$是偶数。所以$SO(3)$的不可约复表示的维数是$1, 3, 5, \dots$，每个维数各有一个。
:::

::: pitfall pit:lcor-holomorphic (只有全纯的那些)
群 $SL(2, \mathbb{C})$ 在不要求全纯时，有更多的表示。映射 $g \mapsto \bar g$ 在 $\mathbb{C}^2$ 上是一一的。在 $SU(2)$ 上，它同构于 $g \mapsto g$，但在 $SL(2, \mathbb{C})$ 上不是，因为迹函数 $\overline{\operatorname{tr} g}$ 和 $\operatorname{tr} g$ 是不同的函数。
:::

::: check chk:lcor-unitary-trick
1. 证明中哪些步骤需要 $SU(n)$ 和 $SL(n, \mathbb{C})$ 是单连通的？
2. 对这两个群，若用 $U(1)$ 和 $\mathbb{C}^\times$ 代替 $SU(n)$ 和 $SL(n, \mathbb{C})$，该命题是否成立？
3. 哪些表示 $V_m$ 是 $SO(3)$ 的维数小于 $6$ 的表示？
:::
