---
title: 体积
---

在定向流形上，度量给出体积形式$dV_g$，其在正交归一基（@def:stk-riemannian-volume）上的值为$1$。射影平面没有定向，因此没有体积形式。但它有面积，而面积不需要符号。

在每一点$p$处，设
$$ |dV_g|(v_1, \dots, v_n) = \sqrt{\det \big( \langle v_i, v_j \rangle \big)} \qquad \text{for } v_1, \dots, v_n \in T_pM . $$ {#eq:rmet-density}
这是这些向量张成的平行六面体的体积（@thm:wedge-gram-volume）。它在每个标准正交基上的值是$1$，且$T_pM$的线性映射$A$把它乘以$|\det A|$，其中$n$-形式带有因子$\det A$。函数$|dV_g|$是$g$的**黎曼密度**。在定向流形上，它是$dV_g$的绝对值，并且在所有情况下我们都把它记作$dV_g$。在坐标图$|dV_g|(\partial_1, \dots, \partial_n) = \sqrt{\det(g_{ij})}$中。

::: proposition prop:rmet-density (以密度为基准的积分)
设$(M, g)$为一个黎曼流形，无论是否连通，无论是否有定向。存在唯一的线性映射$f \mapsto \int_M f \, dV_g$作用于具有紧支撑的连续函数，使得对每个坐标图$x \colon U \to \mathbb{R}^n$及每个$f$，其支撑位于$U$内，
$$ \int_M f \, dV_g = \int_{x(U)} \big( f \sqrt{\det(g_{ij})} \big) \circ x^{-1} \, dx^1 \cdots dx^n . $$ {#eq:rmet-density-chart}
这个积分对$f \ge 0$是$\ge 0$。如果$F \colon N \to M$是等距变换，则$\int_N (f \circ F) \, dV = \int_M f \, dV$。如果$M$有定向且$f$光滑，它就是形式$f \, dV_g$的积分。
:::

::: proof
*两个坐标图一致。* 设$f$的支集位于坐标图$x$和$y$的定义域内，并设$J = \big( \frac{\partial x^i}{\partial y^j} \big)$。由@eq:rmet-change，$\sqrt{\det(\tilde{g}_{ij})} = |\det J| \sqrt{\det(g_{ij})}$。在$\mathbb{R}^n$中换元得到相同的因子$|\det J|$（@thm:change-of-variables）。因此，@eq:rmet-density-chart的右边在两个坐标图中相同。

*存在性。* 设$f$具有紧支集$K$。取坐标图$x_\alpha$，其定义域$U_\alpha$覆盖$M$，并取单位分解$(\rho_\alpha)$，满足$\operatorname{supp} \rho_\alpha \subseteq U_\alpha$（@thm:pou-partition-exists）。只有有限多个$\rho_\alpha$在$K$上不恒为$0$。定义
$$ \int_M f \, dV_g = \sum_\alpha I_\alpha(\rho_\alpha f) , $$ {#eq:rmet-density-sum}
其中$I_\alpha$是@eq:rmet-density-chart在坐标图$x_\alpha$中的右边。它对$f$是线性的，且对$f \ge 0$是$\ge 0$。如果$f$的支集位于坐标为$x$的坐标图的定义域内，且积分$I$，则由第一步得$I_\alpha(\rho_\alpha f) = I(\rho_\alpha f)$。该和是$I(\sum_\alpha \rho_\alpha f) = I(f)$，它等于@eq:rmet-density-chart。

*唯一性。* 满足@eq:rmet-density-chart的线性映射在$\rho_\alpha f$上的取值是$I_\alpha(\rho_\alpha f)$，所以它在$f = \sum_\alpha \rho_\alpha f$上的取值是@eq:rmet-density-sum。因此，该和不依赖于坐标图和单位分解。

*最后两个陈述。* 如果$F$是等距变换，且$x$是$M$的坐标图，则$x \circ F$是$N$的坐标图，度量的分量相同。所以$f \mapsto \int_N (f \circ F) \, dV$满足@eq:rmet-density-chart，唯一性适用。如果$M$有定向，则形式$f \, dV_g$的积分由@eq:stk-volume-chart满足@eq:rmet-density-chart。在负向坐标图中，形式和积分都改变符号。
:::

紧致$M$的体积是$\mathrm{vol}(M) = \int_M 1 \, dV_g$。对于开集或非紧流形，$\mathrm{vol}$是紧支集连续函数$0 \le f \le 1$的积分的上确界，且它可以为$\infty$。在每个坐标图中都为零的集合，例如$S^2$中的圆，不计入（比较@lem:stk-null-sets）。

如果$\pi \colon \tilde{M} \to M$是局部等距且是$k$层覆盖，则$\mathrm{vol}(\tilde{M}) = k \, \mathrm{vol}(M)$，这由支集位于均匀覆盖的坐标图中的单位分解得到。所以$\mathrm{vol}(\mathbb{R}P^2) = \frac12 \cdot 4\pi = 2\pi$。对胞腔积分，得$\mathrm{vol}(\mathbb{R}^n/\Lambda) = |\det(v_1, \dots, v_n)|$。

## 扭曲乘积与淹没

在扭曲乘积$B \times_f F$（其中$\dim F = m$）的乘积坐标图中，$g$的矩阵有块$g_B$和$f^2 g_F$。所以其行列式为$f^{2m} \det g_B \det g_F$，且
$$ dV_g = f^m \, dV_{g_B} \, dV_{g_F} , \qquad \mathrm{vol}(B \times_f F) = \mathrm{vol}(F) \int_B f^m \, dV_{g_B} $$ {#eq:rmet-warped-volume}
对于紧致的$F$。如果$B$非紧，积分仍为上确界。对于旋转度量，以中心为球心、半径为$R$的球体积是$\mathrm{vol}(S^{n-1}) \int_0^R f(r)^{n-1} \, dr$。

::: proposition prop:rmet-submersion-volume (体积与浸没)
设$\pi \colon M \to N$是紧致流形间的黎曼浸没，且所有纤维的体积都是$c$。则$\mathrm{vol}(M) = c \cdot \mathrm{vol}(N)$。
:::

::: proof
在$p \in M$附近取$M$的坐标图$(x, y)$，其中$\pi$是$(x, y) \mapsto x$（@cor:sie-local-forms）。设$X_i$是$N$的坐标场$\partial_{x^i}$的水平提升。在$M$中，$\partial_{x^i} - X_i$是垂直的，所以它是$\partial_{y^k}$的组合。因此，从基$(\partial_{x^i}, \partial_{y^k})$到$(X_i, \partial_{y^k})$的变换行列式为$1$。$X_i$与$\partial_{y^k}$正交，所以$\det(g) = (\det(h) \circ \pi) \cdot \det(g_{\text{fibre}})$。

由 Fubini 定理，对于支集在此坐标图内的连续$f$，
$$ \int_M f \, dV_g = \int_N \Big( \int_{\pi^{-1}(q)} f \, dV \Big) dV_h(q) . $$ {#eq:rmet-coarea}
由单位分解，这对$M$上的每个连续$f$成立。对$f = 1$，内积分是$c$。
:::

::: example ex:rmet-cpn-volume (复射影空间的体积)
$S^{2n+1} \to \mathbb{C}P^n$的纤维是长度为$2\pi$的大圆。$\mathbb{R}^{2n+2}$中的单位球体积为$\frac{\pi^{n+1}}{(n+1)!}$（@thm:volume-ball），由极坐标，其边界体积是它的$2n + 2$倍。所以
$$ \mathrm{vol}(S^{2n+1}) = \frac{2\pi^{n+1}}{n!} , \qquad \mathrm{vol}(\mathbb{C}P^n) = \frac{\mathrm{vol}(S^{2n+1})}{2\pi} = \frac{\pi^n}{n!} . $$
对$n = 1$，这是$\pi$，即半径为$\frac12$的球面的面积。对$n = 2$，$\mathrm{vol}(S^5) = \pi^3 = 31.0063$和$\mathrm{vol}(\mathbb{C}P^2) = \frac{\pi^2}{2} = 4.93480$。对$200000$个随机点求和（其密度为@eq:rmet-fs-chart），在$\mathbb{C}P^1$时得到$3.1460$，在$\mathbb{C}P^2$时得到$4.9375$。
:::

::: check chk:rmet-volume
1. 计算$\mathbb{R}P^3$的体积。
2. 求半径为$R$的圆盘在$\mathbb{H}^2$中的面积。
3. 半平面中$y \ge 1$、$0 \le x \le 1$部分的体积是多少？
:::
