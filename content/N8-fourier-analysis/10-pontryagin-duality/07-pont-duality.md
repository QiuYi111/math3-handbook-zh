---
title: 庞特里亚金对偶性
---

对偶$\hat G$是LCA群，因此它也有对偶$\hat{\hat G}$。对$x \in G$，令
$$ e_x \colon \hat G \to \mathbb{T} , \qquad e_x(\chi) = \chi(x) . $$ {#eq:pont-evaluation}
由$\hat G$中乘积的定义，这是一个同态。它连续，因为$\chi \in W(\{x\}, \varepsilon)$推出$|e_x(\chi) - 1| < \varepsilon$。所以$e_x$是$\hat G$的一个特征，且$e_{x+y} = e_x e_y$。@fig:pont-double-dual展示了值$\chi(x)$的两种作用。

::: figure fig:pont-double-dual {fig=n8-pont-double-dual width=0.95}
$\mathbb{Z}/8\mathbb{Z}$上的值$\chi_k(j) = e^{2\pi i jk/8}$，每个都画成一只指向方向$e^{2\pi i jk/8}$的手。第$k = 3$行是该群的$\chi_3$。第$j = 2$列是对偶群的$e_2$。
:::

::: theorem thm:pont-duality (庞特里亚金对偶性) {lean="none: Mathlib has the Pontryagin dual but not the duality theorem"}
设$G$是LCA群。映射$x \mapsto e_x$是从$G$到$\hat{\hat G}$的拓扑群同构。
:::

这就是**庞特里亚金对偶定理**。我们对下列群证明它：
$$ G = \mathbb{R}^n \times \mathbb{T}^m \times \mathbb{Z}^k \times F \qquad (F \text{ finite}) . $$ {#eq:pont-elementary}

::: proof
首先，设$G$是@thm:pont-dual-examples中的四个群之一。

- $G = \mathbb{R}$。这里$\hat G$是$\mathbb{R}$，$e_x$是函数$\xi \mapsto e^{2\pi i x \xi}$。将定理的第1部分应用于这第二行，就得到该命题。
- $G = \mathbb{T}$。这里$\hat G$是$\mathbb{Z}$，$e_\theta$是函数$n \mapsto e^{in\theta}$。定理的第3部分就是该命题。
- $G = \mathbb{Z}$。这里$\hat G$是$\mathbb{T}$，$e_n$是函数$\theta \mapsto e^{in\theta}$。第2部分就是该命题。
- $G = \mathbb{Z}/N\mathbb{Z}$。这里$\hat G$是$\mathbb{Z}/N\mathbb{Z}$，$e_j$是函数$k \mapsto e^{2\pi i jk/N}$。第4部分就是该命题。

现设该命题对$G$和$H$成立。将@prop:pont-dual-product使用两次，由$\widehat{G \times H} \cong \hat G \times \hat H$的对偶是$\hat{\hat G} \times \hat{\hat H}$。配对$(e_x, e_y)$对应于$e_{(x, y)}$，因为$(\chi \otimes \psi)(x, y) = \chi(x) \psi(y)$。所以该命题对$G \times H$成立。有限阿贝尔群是循环群的乘积，因此由归纳法可得@eq:pont-elementary。
:::

一般$G$的情形，我们只陈述定理，不予证明。庞特里亚金对紧群及具有可数基的离散群证明了该定理@pontryagin1934，范·坎彭将其推广到LCA群@vankampen1935。魏尔的著作中有一个用积分的证明@weil1940。经典的证明利用结构定理：每个LCA群都有一个开子群，同构于$\mathbb{R}^n \times K$，且$K$紧。

对偶性使@thm:pont-compact-discrete成为等价：若$\hat G$离散，则$G \cong \hat{\hat G}$紧；若$\hat G$紧，则$G$离散。它也解释了反演中的符号。若$f$和$\hat f$可积，则
$$ \hat{\hat f}(e_x) = \int_{\hat G} \hat f(\chi) \, \overline{\chi(x)} \, d\chi = f(-x) $$ {#eq:pont-twice}
对几乎每个$x$。

## 子群与商群

设$H$是$G$的闭子群，$\pi \colon G \to G/H$是投影映射。商群$G/H$是LCA群：因为$H$闭，所以它是豪斯多夫的；开映射$\pi$把紧邻域映到紧邻域。$H$的零化子是
$$ H^\perp = \{ \chi \in \hat G : \chi(x) = 1 \text{ for all } x \in H \} , $$ {#eq:pont-annihilator}
$\hat G$的闭子群。

::: proposition prop:pont-subgroups (子群与商群) {lean="none: Mathlib has no annihilators of closed subgroups in the Pontryagin dual"}
设$H$是LCA群$G$的闭子群。

1. 映射$\omega \mapsto \omega \circ \pi$是拓扑群同构$\widehat{G/H} \cong H^\perp$。
2. $G$中使每个$\chi \in H^\perp$都等于$1$的点，正是$H$中的点，所以把$\hat{\hat G}$与$G$等同后，有$(H^\perp)^\perp = H$。把特征限制到$H$上，得到一个同构$\hat G / H^\perp \cong \hat H$。
:::

::: proof
1. $G$上在$H$上取值为$1$的特征可经$\pi$分解，且由商拓扑可知分解出的特征是连续的。所以该映射是双射同态。当$K \subseteq G$紧时，$\omega \circ \pi \in W(K, \varepsilon)$等价于$\omega \in W(\pi(K), \varepsilon)$。因此，如果每个紧集$C \subseteq G/H$都是某个紧集$K$的$\pi(K)$，则两个拓扑一致。$C$可被$0$的紧邻域$L$的像的有限多个平移覆盖，设这些平移为$\pi(x_1), \dots, \pi(x_r)$。那么$K = \pi^{-1}(C) \cap \bigcup_i (x_i + L)$紧，且$\pi(K) = C$。
2. 本部分要用到@thm:pont-duality对$G$、$G/H$、$\hat G / H^\perp$成立，所以这里只证明到该定理已证的范围为止。设$x \notin H$。则$\pi(x) \ne 0$，且由$G/H$的对偶性，存在特征$\omega$，使$\omega(\pi(x)) \ne 1$。所以$\omega \circ \pi \in H^\perp$在$x$处不等于$1$，第一个结论成立。现在把第1部分用于$\hat G$的子群$H^\perp$。$\hat G / H^\perp$的对偶是零化子$(H^\perp)^\perp = H$，其中$x \in H$是由特征$\chi H^\perp \mapsto \chi(x)$给出的。再取一次对偶，由$\hat G / H^\perp$的对偶性可知，这个群是$\hat H$，且$\chi H^\perp$对应于$\chi$到$H$的限制。
:::

@fig:pont-subgroups展示了一个有限情形，其中两部分均已证明。

::: figure fig:pont-subgroups {fig=n8-pont-subgroups width=0.9}
左图：圆上的$G = \mathbb{Z}/12\mathbb{Z}$和子群$H = \{0, 3, 6, 9\}$（填色）。右图：对偶$\hat G = \mathbb{Z}/12\mathbb{Z}$和零化子$H^\perp = \{0, 4, 8\}$（填色）。每个多边形连接一个陪集中的点，所以$G/H$中有$3$个像$H^\perp$这样的元素，$\hat G/H^\perp$中有$4$个像$H$这样的元素。
:::

::: example ex:pont-subgroups (格)
设$G = \mathbb{R}^n$，设$L$是一个格。特征$e^{2\pi i x \cdot \xi}$在$L$上等于$1$当且仅当$\xi$属于对偶格$L^*$（@def:psum-lattice-dual），所以$L^\perp = L^*$。环面$\mathbb{R}^n / L$的对偶是$L^*$，$L$的对偶是$\mathbb{R}^n / L^*$。在泊松求和公式（@thm:psum-lattice）中，$f$在$L$上的和等于$\hat f$在$L^\perp$上的和，只相差测度的因子。
:::

::: check chk:pont-duality
1. 对$G = \mathbb{T}$，$e_x$是什么？$e_x$上的群运算是什么？
2. 设$G = \mathbb{Z}$和$H = 5\mathbb{Z}$。求$H^\perp \subseteq \mathbb{T}$和$\hat G / H^\perp$。
3. 是否存在LCA群$G$满足$\hat G \cong \mathbb{Q}$，其中$\mathbb{Q}$具有离散拓扑？这样的群是紧的吗？
:::
