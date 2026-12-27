---
title: 忠实模的迹形式
---

第四章使用了伴随模的迹形式。其他模也会给出通常更容易计算的迹形式，例如$\operatorname{tr}(xy)$在$\mathfrak{sl}_n$上的形式。

## 非退化的迹形式

当只有$x = 0$在$V$上作用为$0$时，$L$-模$V$称为忠实的。因此$x \mapsto x_V$是从$L$到$\mathfrak{gl}(V)$的一个子代数的同构。回想$\beta_V(x, y) = \operatorname{tr}(x_Vy_V)$（@def:kill-trace-form）。

::: proposition prop:ssla-trace-nondegenerate (忠实模的迹形式) {lean="none: needs Cartan's criterion, which Mathlib has only in an auxiliary form"}
设$L$是$\mathbb{C}$上的半单李代数，$V$是$L$的有限维忠实模。则迹形式$\beta_V$是非退化的。
:::

::: proof
设 $S$ 为 $\beta_V$ 的根，即 $x \in L$ 中所有 $\beta_V(x, y) = 0$ 对应的 $y \in L$ 构成的空间。该形式是不变的（@prop:kill-invariant），因此 $S = L^{\perp}$ 是 $L$ 的理想（@prop:kill-perp-ideal）。设 $S_V \subseteq \mathfrak{gl}(V)$ 为 $S$ 的像。对所有 $x, y \in S$，有 $\operatorname{tr}(x_Vy_V) = 0$。因此 $S_V$ 是可解的（由 Cartan 判据 @thm:kill-cartan-solvable）。由于 $V$ 是忠实的，$S \cong S_V$，且 $S$ 是 $L$ 的一个可解理想。由于 $\operatorname{Rad} L = 0$，$S = 0$。
:::

::: example ex:ssla-trace-forms (是否忠实，是否半单)
1. $\mathfrak{sl}_2$的模$V(m)$对$m \ge 1$是忠实的：作用的核是理想，$h$不作用为$0$，且$\mathfrak{sl}_2$是单模（@thm:lalg-sl2-simple）。对于$m = 0$，该形式为$0$。
2. 在$V(m)$上，有$ef v_i = (i + 1)(m - i)v_i$和$h^2v_i = (m - 2i)^2v_i$。对$i$的求和是
$$ \beta_{V(m)}(e, f) = \frac{m(m + 1)(m + 2)}{6}, \qquad \beta_{V(m)}(h, h) = \frac{m(m + 1)(m + 2)}{3} . $$ {#eq:ssla-trace-vm}
对于数对$(e, e)$、$(f, f)$、$(e, h)$和$(h, f)$，乘积会使$h$的特征值发生移动，因此其迹为$0$。所以$\beta_{V(m)}$等于$\tfrac16m(m + 1)(m + 2)$倍的$\operatorname{tr}(xy)$形式的$\mathbb{C}^2$。对于$m = 2$，因子是$4$，如$\kappa = 4\operatorname{tr}(xy)$所示。
3. $\mathfrak{b}_2$的模$\mathbb{C}^2$是忠实的。但$\operatorname{tr}(E_{12}y) = y_{21} = 0$对所有$y \in \mathfrak{b}_2$成立。因此该形式是退化的，$\mathfrak{b}_2$不是半单的。
:::

## 对偶基底

设$\beta$是定义在$L$上的非退化对称双线性型，设$x_1, \dots, x_d$是$L$的一个基。映射$y \mapsto \beta(\,\cdot\,, y)$是从$L$到$L^*$的同构。因此存在唯一的$y_1, \dots, y_d \in L$使得
$$ \beta(x_i, y_j) = \delta_{ij} . $$ {#eq:ssla-dual}
我们称$y_1, \dots, y_d$为$x_1, \dots, x_d$在$\beta$下的对偶基。这个同构把它映到A2（@def:dual-basis）的对偶基。每个$z \in L$的坐标为
$$ z = \sum_j \beta(z, y_j)x_j = \sum_j \beta(z, x_j)y_j . $$ {#eq:ssla-coordinates}
为验证第二个方程，对两边取$\beta(\,\cdot\,, x_i)$。第一个方程已用$y_i$验证。

::: algorithm alg:ssla-dual-basis (形式下的对偶基)
输入：对称型的矩阵$G$，其元素为$\beta(x_i, x_j)$，定义在$\mathbb{Q}$上。输出：满足$y_i = \sum_j Q_{ij}x_j$的矩阵$Q$，或指出$\beta$是退化的。

1. 对于每一个$i$，求解线性方程组$Gq = u_i$，其中$u_i$是第$i$个单位向量。
2. 若一个系统无解，则$\beta$是退化的。停止。
3. 返回矩阵$Q$，其第$i$行为方程$i$的解$q$。
:::

$Gq$的第$k$个元素是$\beta(x_k, \sum_j q_jx_j)$，所以步骤1是@eq:ssla-dual。矩阵$Q$是$G^{-1}$，它是对称的。

::: example ex:ssla-dual-sl2 ($\mathfrak{sl}_2$中的对偶基)
在$\mathbb{C}^2$上给定$\operatorname{tr}(xy)$，基上的非零值为$\operatorname{tr}(ef) = 1$和$\operatorname{tr}(h^2) = 2$。因此，$e, h, f$的对偶基是$f, \tfrac12h, e$（@fig:ssla-dual-bases）。在$\kappa = 4\operatorname{tr}(xy)$下，对偶基是$\tfrac14f, \tfrac18h, \tfrac14e$：形式变为原来的若干倍时，对偶基就缩小到原来的若干分之一。
:::

::: figure fig:ssla-dual-bases {fig=a9-ssla-dual-bases width=0.75}
左侧是$\mathfrak{sl}_2$的基$e, h, f$，右侧是在$\mathbb{C}^2$的迹形式下的对偶基。三条线连接值为$1$的配对，其余六个值为$0$。
:::

::: example ex:ssla-dual-sl3 ($\mathfrak{sl}_3$中的对偶基)
取$\mathfrak{sl}_3$的基$E_{ij}$，由$i \neq j$、$H_1 = E_{11} - E_{22}$和$H_2 = E_{22} - E_{33}$组成，配以形式$\operatorname{tr}(xy)$。由于$\operatorname{tr}(E_{ij}E_{kl})$在$(k, l) = (j, i)$时为$1$，其余情况为$0$，所以$E_{ij}$的对偶向量是$E_{ji}$。在$H_1, H_2$上，该形式的矩阵为
$$ \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} \quad \text{with the inverse} \quad \frac13\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} . $$
所以，$H_1$和$H_2$的对偶向量分别是$\tfrac13(2H_1 + H_2) = \tfrac13\operatorname{diag}(2, -1, -1)$和$\tfrac13(H_1 + 2H_2) = \tfrac13\operatorname{diag}(1, 1, -2)$。
:::

## 对两个基的作用

对于不变形式，$\operatorname{ad} x$在两个基下的矩阵密切相关。

::: lemma lem:ssla-dual-action (对偶基中的伴随映射) {lean="none: a computation in dual bases for the Casimir element, which Mathlib does not have"}
设$L$是定义在域$k$上的李代数，配备一个非退化的对称不变双线性型$\beta$。设$x_1, \dots, x_d$为一组基，其对偶基为$y_1, \dots, y_d$。设$x \in L$和$[x, x_i] = \sum_j a_{ij}x_j$。则$[x, y_i] = -\sum_j a_{ji}y_j$。
:::

::: proof
由@eq:ssla-coordinates可知，$[x, y_i]$中$y_j$的系数为$\beta([x, y_i], x_j) = \beta(x_j, [x, y_i])$。该形式不变，$\beta([u, v], w) = \beta(u, [v, w])$。所以
$$ \beta(x_j, [x, y_i]) = \beta([x_j, x], y_i) = -\beta([x, x_j], y_i) = -\sum_l a_{jl}\,\beta(x_l, y_i) = -a_{ji} . $$
:::

对于$x = h$在$\mathfrak{sl}_2$中，数字$a_{ii}$在基$e, h, f$下是$2, 0, -2$。在对偶基$f, \tfrac12h, e$中，元素$h$的特征值是$-2, 0, 2$，正如引理所述。

::: check chk:ssla-trace-forms
1. 求$\mathfrak{sl}_2$中$e + f$、$e - f$、$h$在$\operatorname{tr}(xy)$下的对偶基。
2. 设$V$是忠实的$L$-模。$V \oplus V$是忠实的吗？两个迹形式之间有何关系？
3. 在$\mathfrak{so}_3$中，取基$e_1, e_2, e_3$，并让$v \mapsto e_i \times v$作用在$\mathbb{C}^3$上。此时$\operatorname{tr}(e_ie_j) = -2\delta_{ij}$。求对偶基。
:::
