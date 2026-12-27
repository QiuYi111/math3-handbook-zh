---
title: 阿贝尔群
---

首先假设括号为零。第一章的两个事实在本章中处处用到（@thm:gliea-ad，@eq:gliea-ad-exp）。对$g \in G$和$X \in \mathfrak{g}$，有$g \exp(X) g^{-1} = \exp(\operatorname{Ad}(g) X)$，以及
$$ \operatorname{Ad}(\exp X) = e^{\operatorname{ad} X} , \qquad \operatorname{ad} X(Y) = [X, Y] . $$ {#eq:gexp-ad}

::: lemma lem:gexp-commuting (可交换的元素) {lean="none: Mathlib has the exponential map only for matrices and normed algebras, not for a Lie group"}
设$X, Y \in \mathfrak{g}$，且$[X, Y] = 0$。则$\exp X \exp Y = \exp(X + Y) = \exp Y \exp X$。
:::

::: proof
由@eq:gexp-ad，对每个$s$都有$\operatorname{Ad}(\exp sX) Y = e^{s \operatorname{ad} X} Y = Y$。所以$\exp(sX) \exp(tY) \exp(-sX) = \exp(tY)$成立，因而$\exp(sX)$与$\exp(tY)$对所有$s$和$t$都可交换。于是$\gamma(t) = \exp(tX) \exp(tY)$是从$\mathbb{R}$到$G$的同态。它光滑，在$0$处的速度为$X + Y$。由@thm:lgp-exponential，$\gamma(t) = \exp(t(X + Y))$。令$t = 1$。
:::

在阿贝尔群中，该引理对所有$X$和$Y$成立，因此$\exp$是从向量空间$\mathfrak{g}$到$G$的同态。它的核是$\mathfrak{g}$的一个子群，且$\exp$在$0$附近是单射的，所以核是离散的。我们需要这些子群。

## 向量空间的离散子群

一个李群的子群$\Gamma$若是离散的，则存在$e$的一个邻域，其中除了$e$之外不含$\Gamma$的任何元素。设$\Gamma$是$\mathbb{R}^n$的一个离散子群。每个球内至多包含$\Gamma$的有限多个元素。若无限多个，则其中必有两个彼此任意接近，它们的差将是$\Gamma$中的一个短元素。

::: lemma lem:gexp-discrete (向量空间的离散子群)
设$\Gamma$是$\mathbb{R}^n$的一个离散子群。则存在线性无关的向量$v_1, \dots, v_k$，满足$\Gamma = \mathbb{Z} v_1 + \dots + \mathbb{Z} v_k$。
:::

::: proof
我们对欧几里得空间的维数$n$作归纳。如果$\Gamma = \{0\}$，取$k = 0$。否则，令$v_1$为$\Gamma$中除$0$以外的最短向量。这样的向量存在，因为每个球中只包含$\Gamma$的有限多个元素。令$p$为到与$v_1$正交的空间$W$的正交投影。

*群$p(\Gamma)$在$W$中是离散的。* 设$\gamma \in \Gamma$且$p(\gamma) \ne 0$。从$\gamma$中减去$m v_1$的某个倍数，其中$m \in \mathbb{Z}$，使得$\gamma$沿$v_1$方向的分量长度不超过$\frac{1}{2} |v_1|$。这样不改变$p(\gamma)$，且$\gamma$仍不为$0$。由于$v_1$是最短向量，$|v_1|^2 \le |\gamma|^2 \le |p(\gamma)|^2 + \frac{1}{4} |v_1|^2$。所以$|p(\gamma)| \ge \frac{\sqrt{3}}{2} |v_1|$。

*一个基。* 由归纳法，存在$v_2, \dots, v_k \in \Gamma$，使得$p(v_2), \dots, p(v_k)$线性无关，并且它们张成$p(\Gamma)$（在$\mathbb{Z}$上）。于是$v_1, \dots, v_k$线性无关。对于$\gamma \in \Gamma$，存在整数$m_i$，使得$p(\gamma) = \sum_{i \ge 2} m_i p(v_i)$，因此$\delta = \gamma - \sum_{i \ge 2} m_i v_i$属于$\Gamma \cap \mathbb{R} v_1$。减去$v_1$的倍数$m_1 v_1$，于是剩下一个长度至多为$\frac{1}{2} |v_1|$的向量。它属于$\Gamma$，所以它是$0$。因此$\gamma = \sum_{i \ge 1} m_i v_i$。
:::

::: lean lem:gexp-discrete
:::

@fig:gexp-discrete展示了从$v_1$到$v_2$的步骤。该引理要求$\Gamma$是离散的。子群$\mathbb{Z} + \mathbb{Z}\sqrt{2}$⊂$\mathbb{R}$对每个$m \ge 1$都包含$(\sqrt{2} - 1)^m$，这些元素趋近于$0$。A4证明了$\mathbb{Z}^n$的每个子群都是自由基，秩至多为$n$（@thm:snf-submodule-free）。这里$\Gamma$并没有放在一个群$\mathbb{Z}^n$里面来考察。

::: figure fig:gexp-discrete {fig=g12-gexp-discrete width=0.8}
$\mathbb{R}^2$的一个离散子群。除了$0$之外，没有其他元素落在以最短向量$v_1$为半径的圆内。这些元素位于平行的直线上，这些直线之间的距离至少为$\frac{\sqrt{3}}{2} |v_1|$。下一条直线上的任一元素$v_2$都能补全一组基。
:::

## 连通阿贝尔群

::: theorem thm:gexp-abelian (连通阿贝尔李群) {lean="none: Mathlib has no exponential map of a Lie group"}
设$G$是一个维数为$n$的连通阿贝尔李群。

1. 映射$\exp \colon \mathfrak{g} \to G$是到$G$上的同态，在每一点都是局部微分同胚，其核$\Gamma$是离散的。
2. $G$同构于$T^k \times \mathbb{R}^{n - k}$，其中$k$是$\Gamma$的一组基中向量的个数。
3. $k$是使存在李群的单射同态$T^l \to G$的最大$l$。因此，满足$0 \le k \le n$的各个群$T^k \times \mathbb{R}^{n - k}$互不同构。
:::

::: proof
1. 阿贝尔群的李代数中的括号为$0$（@cor:gliea-center），所以由@lem:gexp-commuting可知$\exp$是同态。它的像是包含$e$的一个邻域的子群（@prop:lgp-exp-local）。由@lem:lgp-generated可知，它是$G$。在$0$附近，映射$\exp$是微分同胚。由于$\exp(X_0 + X) = \exp(X_0) \exp(X)$，它在每个$X_0$附近也是微分同胚。特别地，它在$0$附近是单射，所以$\Gamma$是离散的。
2. 设$v_1, \dots, v_k$是$\Gamma$中的向量（由@lem:gexp-discrete给出），把它们扩充为$\mathfrak{g}$的一组基$v_1, \dots, v_n$。映射
$$ (e^{2\pi i t_1}, \dots, e^{2\pi i t_k}, t_{k + 1}, \dots, t_n) \longmapsto \exp(t_1 v_1 + \dots + t_n v_n) $$
是良定义的，因为$\exp v_i = e$对于$i \le k$。它是映射到$G$的同态。它是单射的，因为$\sum t_i v_i \in \Gamma$意味着$t_i \in \mathbb{Z}$对于$i \le k$，且$t_i = 0$对于$i > k$。两者$(t_i) \mapsto (e^{2\pi i t_1}, \dots, t_n)$和$\exp$都是局部微分同胚，因此该映射也是局部微分同胚。一个双射的局部微分同胚是微分同胚。
3. 设$F \colon T^l \to T^k \times \mathbb{R}^{n - k}$是李群的单射同态。它在$\mathbb{R}^{n - k}$上的投影是一个紧致子群。它是$\{0\}$，因为$v \ne 0$的倍数$mv$无界。因此$F$记入$T^k$。由$F \circ \exp = \exp \circ \, dF_e$（@thm:lgp-homomorphism），又因为$\exp$在$0$附近是单射，映射$dF_e$是单射，所以$l \le k$。$T^k$的包含给出$l = k$。
:::

连同点和直线在内，@fig:gexp-abelian是维数不超过$2$的完整列表。群$\mathbb{C}^\times$是圆柱：它的指数映射是$e^z$，核为$2\pi i \mathbb{Z}$，所以$\mathbb{C}^\times \cong S^1 \times \mathbb{R}$。

::: figure fig:gexp-abelian {fig=g12-gexp-abelian width=1.0}
维数为$1$和$2$的连通阿贝尔李群，除去直线$\mathbb{R}$：圆$S^1$、平面$\mathbb{R}^2$、圆柱$S^1 \times \mathbb{R}$和环面$T^2$。在后三个对象上，画出了$\mathfrak{g}$的坐标直线的像。
:::

同样，每个商$\mathbb{C}/\Lambda$若由一个有两个独立生成元的离散子群得到，作为实李群都是环面$T^2$。

定理要求群是连通的：$\mathbb{R}^\times \cong \{\pm 1\} \times \mathbb{R}$有两个连通分支。

::: check chk:gexp-abelian
1. 向量$(2, 0)$、$(1, 1)$和$(0, 2)$生成$\mathbb{Z}^2$的一个子群。像@lem:gexp-discrete的证明中那样，找出一个最短向量和一组基。
2. @thm:gexp-abelian中的哪个群是所有元素为正的可逆对角$2 \times 2$矩阵构成的群？
3. @lem:gexp-commuting的逆命题成立吗？假设$\exp(sX)$和$\exp(tY)$对所有$s, t \in \mathbb{R}$都可交换。$[X, Y]$是什么？
:::
