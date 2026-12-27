---
title: 四个群，一个李代数
---

设$G_0 = SU(2) \times SU(2)$，其极大环面$T_0$由数对$(d(s), d(t))$组成，其中$d(t) = \operatorname{diag}(e^{it}, e^{-it})$。中心是$\{(\pm1, \pm1)\}$，同构于$\mathbb{Z}/2 \times \mathbb{Z}/2$。它的子群有平凡子群、三个阶为$2$的子群，以及整个中心。李代数为$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$的连通群都能写成$G_0/\Gamma$，其中$\Gamma$是离散的中心子群，因为$G_0$是单连通的（@thm:lcor-universal-cover-group）。因此$\Gamma$是这五个之一。

::: proposition prop:ccls-four-groups (具有李代数$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$的群) {lean="none: the proof needs the universal covering group, which Mathlib does not have"}
李代数同构于$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$的每个连通李群，都恰好同构于以下之一
$$ SU(2) \times SU(2) , \quad SO(3) \times SU(2) , \quad SO(4) , \quad SO(3) \times SO(3) . $$
:::

::: proof
由@cor:lcor-equivalence，群$G_0/\Gamma$与群$G_0/\Gamma'$同构，当且仅当$G_0$的某个自同构把$\Gamma$映为$\Gamma'$。两个因子$\mathfrak{su}(2)$是李代数仅有的单理想（@thm:kill-simple-ideals）。因此$G_0$的自同构或者保持两个因子$SU(2)$不变，或者交换它们。在第一种情形，它固定中心的每个元素，因为每个因子只有一个阶为$2$的元素$-1$。在第二种情形，它交换$(-1, 1)$和$(1, -1)$，并固定$(-1, -1)$。交换映射$(a, b) \mapsto (b, a)$属于第二种情形。因此，五个子群中能被自同构互换的只有两个，它们的生成元分别是$(-1, 1)$和$(1, -1)$。

关于这两个子群的商分别是$SO(3) \times SU(2)$和$SU(2) \times SO(3)$。关于整个中心的商是$SO(3) \times SO(3)$。关于$(-1, -1)$的商是$SO(4)$，这是由@thm:lcor-low-rank得到的。
:::

## 同样的群作为格

把$i\mathfrak{t}$的点写成$(x, y)$，其中两个矩阵分别是$\operatorname{diag}(x, -x)$和$\operatorname{diag}(y, -y)$。对于商$G = G_0/\Gamma$，李代数和空间$i\mathfrak{t}$都不变。但@def:wint-cocharacter-lattice的余特征格$X_*(T) = \{ H \in i\mathfrak{t} : \exp(2\pi iH) = e \}$改变了，因为在$G$中会有更多元素$\exp(2\pi iH)$成为$e$。在$G_0$中，我们有$\exp(2\pi iH) = (d(2\pi x), d(2\pi y))$。这恰好当$x, y \in \tfrac{1}{2}\mathbb{Z}$时等于$(\pm1, \pm1)$。因此我们得到@fig:ccls-lattices和这张表。

| 群 | $X_*(T)$ | $\pi_1(G)$ | $Z(G)$的阶 |
|---|---|---|---|
| $SU(2) \times SU(2)$ | $\mathbb{Z}^2$ | $0$ | $4$ |
| $SO(3) \times SU(2)$ | $\tfrac{1}{2}\mathbb{Z} \times \mathbb{Z}$ | $\mathbb{Z}/2$ | $2$ |
| $SO(4)$ | $\mathbb{Z}^2 \cup \big((\tfrac{1}{2}, \tfrac{1}{2}) + \mathbb{Z}^2\big)$ | $\mathbb{Z}/2$ | $2$ |
| $SO(3) \times SO(3)$ | $\tfrac{1}{2}\mathbb{Z} \times \tfrac{1}{2}\mathbb{Z}$ | $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $1$ |

::: figure fig:ccls-lattices {fig=g12-ccls-lattices width=1.0}
李代数为$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$的三个群的余特征格。箭头表示余根$(\pm1, 0)$和$(0, \pm1)$，它们在三个群中相同。实心点是余根之和。空心点是格中的其他点。
:::

$G_0$的余根是$(\pm1, 0)$和$(0, \pm1)$，它们也不变：@thm:mtor-su2-root从李代数中求出它们。它们生成格$\mathbb{Z}^2$。因此表中的每一行
$$ \pi_1(G) \cong X_*(T)/\mathbb{Z}\Phi^\vee , $$ {#eq:ccls-first-pi1}
其中$\mathbb{Z}\Phi^\vee$是余根生成的格。在第10.3节中，这对所有紧连通群成为一个定理。

这张表也说明了怎样看出$SO(4)$和$SO(3) \times SU(2)$不同。两种情形下，$X_*(T)$都由$\mathbb{Z}\Phi^\vee$再添一个关于$\mathbb{Z}\Phi^\vee$的类组成。对$SO(3) \times SU(2)$，新类里有一个余根的一半。对$SO(4)$则没有。所以我们需要格，还要知道余根在格中的位置。

::: pitfall pit:ccls-same-invariants (具有相同不变量的群)
两个紧连通群可以有不同的李代数同构、中心同构、基本群同构，但仍然不同。例子是$SO(4)$和$SO(3) \times SU(2)$这一对。
:::

::: check chk:ccls-opening
1. 四个群中，哪一个是把$SU(2) \times SU(2)$对由$(1, -1)$生成的子群取商得到的？
2. 找出$X_*(T)$中$SO(4)$的一个元素，它不是余根之和。
3. 点$(\tfrac{1}{2}, 0)$在$SO(3) \times SU(2)$的格中。对这个$H$，$SU(2) \times SU(2)$中哪个元素是$\exp(2\pi iH)$？
:::
