---
title: 正则性与逼近
---

在$\mathbb{R}^n$上，无需检验测度的正则性。若一个集合是可数个紧集的并，则称它是$\sigma$-紧的。

::: theorem thm:rmk-regular (在紧集上有限的测度)
设$X$的每个开集都是$\sigma$-紧的，且设$\mu$是$X$上的博雷尔测度，对每个紧集$K$有$\mu(K) < \infty$。则$\mu$是拉东测度，并且它在每个博雷尔集上是内正则的。
:::

::: proof
由@ex:rmk-functionals中的例4可知，$\Lambda f = \int f \, d\mu$是$C_c(X)$上的正泛函。设$\nu$是由@thm:rmk-riesz得到的拉东测度。

首先，对每一个开集 $U$，有 $\mu(U) = \nu(U)$。将 $U$ 表示为紧集 $K_1 \subseteq K_2 \subseteq \dots$ 的并；有限多个紧集的并仍是紧集。由 @thm:rmk-urysohn-lch 知存在 $f_n$ 满足 $K_n \cup \operatorname{supp} f_{n-1} \prec f_n \prec U$，其中 $\operatorname{supp} f_0 = \varnothing$。于是有 $f_n \le f_{n+1}$，且 $f_n \to \mathbf{1}_U$ 逐点成立，如 @fig:rmk-regular 所示。由单调收敛定理（@thm:mct-monotone）对 $\mu$ 和 $\nu$，
$$ \mu(U) = \lim_n \int f_n \, d\mu = \lim_n \Lambda f_n = \lim_n \int f_n \, d\nu = \nu(U) . $$

接下来，设$E$为博雷尔集，且$\varepsilon > 0$。我们找一个开集$U \supseteq E$和一个闭集$F \subseteq E$，满足$\nu(U \setminus F) < \varepsilon$。把$X = \bigcup_j K_j$写成紧集$K_j$的并。由于$\nu(E \cap K_j) < \infty$，外正则性给出开集$U_j \supseteq E \cap K_j$，满足$\nu(U_j \setminus (E \cap K_j)) < \varepsilon 2^{-j-1}$。于是$U = \bigcup_j U_j$是开集，$U \supseteq E$，且$\nu(U \setminus E) < \varepsilon/2$。对$X \setminus E$同样处理，得到开集$W \supseteq X \setminus E$，满足$\nu(W \cap E) < \varepsilon/2$。令$F = X \setminus W$。

现在$U \setminus F$是开集，所以$\mu(U \setminus F) = \nu(U \setminus F) < \varepsilon$。由此，当$\mu(E) < \infty$时，得到$\mu(U) < \mu(E) + \varepsilon$和$\mu(F) > \mu(E) - \varepsilon$；当$\mu(E) = \infty$时，得到$\mu(F) = \infty$。闭集$F$是紧集$F \cap (K_1 \cup \dots \cup K_j)$的并，所以由@thm:salg-continuity，它们的测度趋于$\mu(F)$。因此$\mu$在$E$上外正则且内正则。
:::

::: figure fig:rmk-regular {fig=n6-rmk-regular width=0.95}
增加到$U = (0, 4)$（阴影部分）的函数。紧集$L_n = [2^{-n}, 4 - 2^{-n}]$增加到$U$。函数$f_n$在$L_n$上是$1$，在$L_{n+1}$之外是$0$，因此$L_n \prec f_n \prec U$，且在$f_n$的支持集上是$f_{n+1} = 1$。针对$n = 1, \dots, 4$绘制，带有$\int f_n \, dx = 4 - 3 \cdot 2^{-n-1}$。
:::

在$\mathbb{R}^n$中，每一个开集$U \ne \mathbb{R}^n$都是点集$x \in U$的紧集的并，且满足$|x| \le k$与$d(x, \mathbb{R}^n \setminus U) \ge 1/k$。因此，每一个在$\mathbb{R}^n$上对紧集取有限值的博雷尔测度都是拉东测度。这适用于勒贝格测度、函数@def:omeas-stieltjes的勒贝格-斯蒂尔杰斯测度，以及在每个有界集上$g \ge 0$可积的$\mu(E) = \int_E g \, dm_n$。这也适用于$\mathbb{R}^n$的每一个开集或闭集。

## 用连续函数逼近

::: theorem thm:rmk-cc-dense (连续函数的稠密性)
设$\mu$是$X$上的拉东测度，且$1 \le p < \infty$。则$C_c(X)$在$L^p(\mu)$中稠密。
:::

::: proof
若一个函数$f \in C_c(X)$，则有$|f|^p \le \lVert f \rVert_X^p \mathbf{1}_{\operatorname{supp} f}$，因此$f \in L^p(\mu)$。由@thm:lsp-dense的第1部分和闵可夫斯基不等式，只需对一个满足$\mu(E) < \infty$的博雷尔集$E$逼近$\mathbf{1}_E$。设$\varepsilon > 0$。@prop:rmk-inner-finite给出紧集$K \subseteq E$，满足$\mu(E \setminus K) < \varepsilon$；外正则性给出开集$U \supseteq E$，满足$\mu(U \setminus E) < \varepsilon$。取$g$，使$K \prec g \prec U$。则$|g - \mathbf{1}_E| \le \mathbf{1}_{U \setminus K}$，所以$\lVert g - \mathbf{1}_E \rVert_p^p \le \mu(U \setminus K) < 2 \varepsilon$。
:::

对于$p = \infty$，该定理不成立（@exr:rmk-cc-not-dense-linf）。在$L^p$中的函数在范数意义下接近一个连续函数。卢辛定理指出：当我们去掉一个测度很小的集合时，可使一个可测函数变为连续函数。

::: proposition prop:rmk-lusin (卢辛定理)
设$\mu$是$X$上的拉东测度，且$f : X \to \mathbb{R}$是博雷尔可测函数，在一个有限测度的集合之外满足$f = 0$。对每一个$\varepsilon > 0$，存在$g \in C_c(X)$，使得$\mu(\{f \ne g\}) < \varepsilon$。
:::

证明见@exr:rmk-lusin。在$[0, 1]$上配以勒贝格测度时，有理数的指示函数在零测集之外与$g = 0$一致，但它在任何点都不连续。

::: check chk:rmk-regularity
1. 将$U = (0, 1)$表示为一个递增的紧集的并。
2. $\mathbb{R}$的每个开集都是$\sigma$-紧的。为什么$\mu = \sum_{k \ge 1} \delta_{1/k}$不是$\mathbb{R}$上的拉东测度？
3. 证明@thm:rmk-cc-dense时，在哪里对$p = \infty$失效？
:::
