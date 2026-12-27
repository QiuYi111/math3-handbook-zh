---
title: 格点
---

## 基与余体积

::: definition def:geon-lattice ($\mathbb{R}^n$中的格点)
设$v_1, \dots, v_n$是向量空间$\mathbb{R}^n$（其中$n \geq 1$）的一组基。集合
$$ \Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n = \{ a_1v_1 + \dots + a_nv_n : a_1, \dots, a_n \in \mathbb{Z} \} $$
是一个**欧几里得格点**，简称$\mathbb{R}^n$中的格点。向量$v_1, \dots, v_n$是格点$\Lambda$的*基*。
:::

::: lean def:geon-lattice
:::

设$B$是以$v_1, \dots, v_n$为列的矩阵。则$\det B \neq 0$，且$\Lambda = B\mathbb{Z}^n$。所以每个格点都是标准格点$\mathbb{Z}^n$在可逆线性映射下的像。一个格点可以有许多组基。

::: proposition prop:geon-bases (格点的两组基) {lean="none: Mathlib has no lemma that two bases give the same lattice exactly when they differ by an integer matrix of determinant 1 or -1"}
设$B$和$B'$是可逆的实$n \times n$矩阵。则$B\mathbb{Z}^n = B'\mathbb{Z}^n$当且仅当存在整数矩阵$U$使得$B' = BU$，且满足$\det U = \pm1$。所以$\lvert\det B\rvert$对格点的所有基都是同一个数。
:::

证明是@exr:geon-bases。由上述命题，下面的定义与所选的基无关。

::: definition def:geon-covolume (余体积)
**格点的余体积** $\Lambda = B\mathbb{Z}^n$是 $\operatorname{covol}(\Lambda) = \lvert\det B\rvert$。
:::

::: lean def:geon-covolume
:::

余体积有几何意义。一组基$v_1, \dots, v_n$的*胞*是平行多面体
$$ P = \{ t_1v_1 + \dots + t_nv_n : 0 \leq t_i < 1 \} = B\,[0, 1)^n . $$
它的体积是$\lvert\det B\rvert$（N2，@thm:linear-change-volume）。实数$t_i$的向量$x = \sum t_iv_i$可以唯一地写成$\lambda + p$，其中$\lambda \in \Lambda$且$p \in P$，即取$\lambda = \sum \lfloor t_i \rfloor v_i$。换句话说，
$$ \mathbb{R}^n \text{ is the disjoint union of the sets } \lambda + P, \quad \lambda \in \Lambda . $$ {#eq:geon-tiling}
所以余体积就是每个格点平均占用的空间体积。在@fig:geon-bases中，同一个格点有两组不同的胞，面积相同。

::: figure fig:geon-bases {fig=t2-geon-bases width=0.8}
以$(2, 1)$、$(-1, 2)$为基的格点，以及面积为$5$的胞。长向量$(3, 4)$和$(4, 7)$是另一组基，因为变换矩阵的行是$2, 3$和$1, 2$，行列式为$1$。细长的胞面积同样为$3 \cdot 7 - 4 \cdot 4 = 5$。
:::

## 离散子群

经常给出一个向量群而不指定基，例如理想的像。下一个定理通过点之间的距离来判定一个格点。我们称$\mathbb{R}^n$的子群$\Gamma$是*离散的*，如果每个球中只有$\Gamma$的有限个点。只要$0$附近的一个球中除$0$外不含$\Gamma$的点就够了。这时$\Gamma$中两个点的距离至少是$\varepsilon$，即这个球的半径，而有界集合中只有有限个这样的点。

::: theorem thm:geon-discrete (离散子群) {lean="none: this library has only one direction, for lattices of full rank"}
$\mathbb{R}^n$的子群$\Gamma$是离散的，当且仅当$\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_r$，其中$v_1, \dots, v_r$线性无关且满足$0 \leq r \leq n$。所以$\mathbb{R}^n$中的格点就是张成$\mathbb{R}^n$的离散子群。
:::

::: proof
设$\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_r$由线性无关的向量生成。把它们扩充为$\mathbb{R}^n$的一组基，其矩阵为$B$。点$\gamma = a_1v_1 + \dots + a_rv_r$的坐标是$B^{-1}\gamma = (a_1, \dots, a_r, 0, \dots, 0)$。如果$\gamma$在某个球内，那么$B^{-1}\gamma$的各分量有界。所以整数$a_i$只有有限种取法，$\Gamma$是离散的。

反过来，设$\Gamma$是离散的，$r$是它张成空间的维数。我们对$r$归纳，证明$\Gamma$可以由$r$个线性无关的向量生成。若$r = 0$，则$\Gamma = \{0\}$，向量列表为空。设$r \geq 1$。$\Gamma$的张成空间有一组由$\Gamma$中元素组成的基$w_1, \dots, w_r$。设$V$是$w_1, \dots, w_{r-1}$的张成空间。群$\Gamma \cap V$是离散的，并且张成$V$，所以由归纳假设它是$\mathbb{Z}v_1 + \dots + \mathbb{Z}v_{r-1}$，其中$v_i$线性无关。每个$\gamma \in \Gamma$都可以写成
$$ \gamma = t_1v_1 + \dots + t_{r-1}v_{r-1} + s\,w_r $$ {#eq:geon-discrete-coordinates}
其中$t_i$和$s$是实数。考虑满足$0 \leq t_i < 1$的$\gamma \in \Gamma$，对所有$i$和$0 < s \leq 1$成立。它们都在一个有界集合中，所以只有有限个。向量$w_r$是其中之一。所以我们可以取$s$最小的一个，记为$v_r$，令$s_0 > 0$为它的$s$。

向量$v_1, \dots, v_r$线性无关，因为$s_0 \neq 0$。我们证明它们生成$\Gamma$。取$\gamma \in \Gamma$如@eq:geon-discrete-coordinates所示，再减去$\lfloor s/s_0 \rfloor v_r$。新的最后一个坐标在$[0, s_0)$中。再减去$v_1, \dots, v_{r-1}$的整数倍，使其余坐标都落到$[0, 1)$中。所得$\gamma'$属于$\Gamma$。它的最后一个坐标是$0$，因为若为正，就与$s_0$的选取矛盾。所以$\gamma' \in \Gamma \cap V$属于$\mathbb{Z}v_1 + \dots + \mathbb{Z}v_{r-1}$，从而$\gamma$属于$\mathbb{Z}v_1 + \dots + \mathbb{Z}v_r$。

最后一句中，$r = n$成立当且仅当$\Gamma$张成$\mathbb{R}^n$。
:::

::: example ex:geon-not-discrete (一个稠密群)
群$\mathbb{Z} + \mathbb{Z}\sqrt2$是$\mathbb{R}$的子群，由两个在$\mathbb{R}$上线性无关的向量生成。它不是离散的。$\sqrt2 - 1 = 0.41\ldots$的幂都属于这个群，并且趋向$0$。这是@fig:nfld-real-dense的上半部分。
:::

## 子格

::: proposition prop:geon-index (子格的余体积) {lean="none: Mathlib has no lemma that the covolume of a sublattice is the index times the covolume of the lattice, and the proof through a change of basis is long"}
设$\Lambda$是$\mathbb{R}^n$中的格，设$\Lambda'$是$\Lambda$的有限指数$m$子群。则$\Lambda'$是格，并且
$$ \operatorname{covol}(\Lambda') = m \operatorname{covol}(\Lambda) . $$
反之，若$\Lambda' \subseteq \Lambda$为格，则指数有限。
:::

证明是@exr:geon-index。一个同余关系常常定义一个子格，此时指数就是剩余类的个数。

::: example ex:geon-congruence (由同余关系得到的格)
设$m \geq 1$和$u$为整数。满足$y \equiv ux \pmod m$的$(x, y) \in \mathbb{Z}^2$是满同态$\mathbb{Z}^2 \to \mathbb{Z}/m\mathbb{Z}$，$(x, y) \mapsto y - ux$的核。因此它们构成指数为$m$、余体积为$m$的格。一组基是$(1, u)$，$(0, m)$。
:::

::: check chk:geon-lattices
1. $(1, 2)$，$(3, 4)$是$\mathbb{Z}^2$的一组基吗？如果不是，它们生成的格的指数是多少？
2. 设$\Gamma$是由$\mathbb{R}^2$中的$(1, 0)$、$(0, 1)$和$(\frac12, \frac12)$生成的群。证明它是格，并求其余体积。
3. $\mathbb{R}$的哪些子群是离散的？
:::
