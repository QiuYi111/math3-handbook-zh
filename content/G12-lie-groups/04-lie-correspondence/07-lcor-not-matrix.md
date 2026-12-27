---
title: 一个不是矩阵群的群
---

每一个有限维李代数根据阿多定理都是矩阵代数。我们现在证明，一个连通李群未必是矩阵群。

由极分解（@thm:gsub-polar）可知，每个$g \in SL(2, \mathbb{R})$都可唯一写成$R(\theta)e^X$，其中$R(\theta)$是旋转矩阵，$X$是迹为$0$的对称矩阵，且$(R(\theta), X) \mapsto R(\theta)e^X$是微分同胚。矩阵$X$构成一个平面，它与一个开圆盘微分同胚。因此$SL(2, \mathbb{R})$与开实心环面$S^1 \times \mathbb{R}^2$微分同胚（@fig:lcor-sl2）。它的万有覆叠群与$\mathbb{R} \times \mathbb{R}^2$微分同胚，覆叠的核是$\mathbb{Z}$，由$\theta \mapsto R(\theta)$的提升的端点$0 \le \theta \le 2\pi$生成。

::: figure fig:lcor-sl2 {fig=g12-lcor-sl2 width=1.0}
(a) $SL(2, \mathbb{R})$作为开实心环面。中间的圆是旋转构成的群。(b) 万有覆叠群的一部分，呈无限实心圆柱。轴上的标记点位于$I$的上方。它们是覆叠的核，绕环面一周就向上走一步。
:::

::: theorem thm:lcor-not-matrix ($SL(2, \mathbb{R})$的万有覆叠群不是矩阵群) {lean="none: the statement uses the universal covering group, which Mathlib does not have"}
设$p \colon \widetilde G \to SL(2, \mathbb{R})$为万有覆叠，并设$F \colon \widetilde G \to GL(n, \mathbb{C})$为连续同态，其中$n \ge 1$任意。则$F$在$\ker p \cong \mathbb{Z}$上是平凡的。所以$F$不是单射；并且对任意$n$，作为李群，$\widetilde G$都不与$GL(n, \mathbb{C})$的李子群同构。
:::

思路是：$F$还有另一种描述。它的微分可延拓到$\mathfrak{sl}(2, \mathbb{C})$，而在那里群是单连通的，并且是矩阵群。

::: proof
由@thm:gexp-continuous-smooth知，同态$F$是光滑的。用$dp$把$\widetilde G$的李代数与$\mathfrak{sl}(2, \mathbb{R})$等同起来，并令$\varphi = dF \colon \mathfrak{sl}(2, \mathbb{R}) \to \mathfrak{gl}(n, \mathbb{C})$。置
$$ \varphi_{\mathbb{C}}(X + iY) = \varphi(X) + i\varphi(Y) , \qquad X, Y \in \mathfrak{sl}(2, \mathbb{R}) . $$
这是$\mathfrak{sl}(2, \mathbb{C})$上的复线性映射。它保持括号，因为$\varphi_{\mathbb{C}}([Z, Z']) = [\varphi_{\mathbb{C}}(Z), \varphi_{\mathbb{C}}(Z')]$两边都是复双线性的，并且对实数的$Z$和$Z'$成立。

群$SL(2, \mathbb{C})$是单连通的（@ex:lcor-integrate）。由@thm:lcor-integrate知，映射$\varphi_{\mathbb{C}}$可积分成实李群的同态$\Phi \colon SL(2, \mathbb{C}) \to GL(n, \mathbb{C})$。设$j \colon SL(2, \mathbb{R}) \to SL(2, \mathbb{C})$为包含映射。从连通群$\widetilde G$出发的同态$\Phi \circ j \circ p$和$F$有相同的微分$\varphi$。所以$F = \Phi \circ j \circ p$，且$F$在$\ker p$上是平凡的。由于$\ker p$不平凡，$F$不是单射。
:::

这个证明表明，$\mathfrak{sl}(2, \mathbb{R})$的每个有限维表示都能积分到$SL(2, \mathbb{R})$，尽管这个群不是单连通的。$SL(2, \mathbb{R})$中的闭路可以在$SL(2, \mathbb{C})$中收缩。

::: check chk:lcor-not-matrix
1. 证明使用了$SL(2, \mathbb{C})$的哪一个性质，而$SL(2, \mathbb{R})$没有具备？
2. $U(n)$的万有覆叠群是矩阵群吗？
3. $\widetilde G$的代数是否有忠实表示？
:::
