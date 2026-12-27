---
title: 切割距离
---

## 只看大块的范数

$L^1$范数逐点比较两个函数。我们需要一种范数，能在大块上比较两个函数，而不受单个格子的噪声影响。

::: definition def:glim-cut-norm (割范数)
有界对称函数$U$的**割范数**为
$$ \lVert U \rVert_\square = \sup_{S, T \subseteq [0, 1]} \Big\lvert \int_{S \times T} U(x, y) \, dx \, dy \Big\rvert , $$ {#eq:glim-cut-norm}
其中$S$和$T$遍历所有博雷尔集。
:::

集合$S$和$T$可以相交，也可以相等。对实数$c$，有$\lVert U + V \rVert_\square \le \lVert U \rVert_\square + \lVert V \rVert_\square$和$\lVert cU \rVert_\square = \lvert c \rvert \lVert U \rVert_\square$，因为对每一对集合这两个不等式都成立。还有$\lVert U \rVert_\square \le \lVert U \rVert_1$。若$\lVert U \rVert_\square = 0$，则$U = 0$几乎处处成立。证明如下：设$s$是有限个函数$c_i \mathbf{1}_{S_i \times T_i}$的和，满足$\lVert U - s \rVert_1 \le \eta$（@thm:lsp-dense）。那么$\int U s = 0$，且对每个$\eta > 0$都有$\int U^2 = \int U (U - s) \le \eta \sup \lvert U \rvert$。

下一个引理将集合替换为函数，对于阶梯函数，它使上确界变为有限的最大值。

::: lemma lem:glim-cut-functions (集合与函数)
设$U$是一个有界对称函数。

1. 对所有博雷尔函数$f, g \colon [0, 1] \to [0, 1]$，有$\displaystyle \Big\lvert \int_{[0, 1]^2} f(x) \, U(x, y) \, g(y) \, dx \, dy \Big\rvert \le \lVert U \rVert_\square$。
2. 设$U$是阶梯函数，分块为$J_i \times J_j$，取值为$u_{ij}$，其中$J_i$的长度为$\alpha_i$，且$1 \le i, j \le k$。那么
$$ \lVert U \rVert_\square = \max_{I, J \subseteq \{1, \dots, k\}} \Big\lvert \sum_{i \in I} \sum_{j \in J} \alpha_i \alpha_j u_{ij} \Big\rvert . $$ {#eq:glim-cut-steps}
:::

::: proof
思路：积分关于$f$是线性的，所以它的最大值在$f$只取0和1时取得。

*第一部分.* 固定$g$，令$h(x) = \int_0^1 U(x, y) g(y) \, dy$。由@thm:fub-fubini，积分为$\int_0^1 f h \, dx$。当$0 \le f \le 1$时，它介于$\int_{\{h < 0\}} h$和$\int_{\{h > 0\}} h$之间。因此存在集合$S$，用函数$\mathbf{1}_S$代替$f$，积分绝对值不会变小。同理，用$\mathbf{1}_T$代替$g$。

*第二部分.* 设$f_i$和$g_j$分别是$f$在$J_i$上的平均值、$g$在$J_j$上的平均值，只对长度为正的区间而言。第一部分的积分是$\sum_{i, j} \alpha_i \alpha_j u_{ij} f_i g_j$。固定$g_j$后，它是每个$f_i \in [0, 1]$的线性函数，所以最大值和最小值在$f_i \in \{0, 1\}$时取得。$g_j$也是如此。这样的取值对应$f = \mathbf{1}_S$和$g = \mathbf{1}_T$，其中$S$和$T$是若干区间$J_i$的并。
:::

如果$f$和$g$取值于$[-1, 1]$，第一部分的界要乘以4（@exr:glim-cut-functions）。

::: example ex:glim-sixteen (十六对集合)
设$W_1$是阶梯函数，两个块的长度为$\frac{1}{2}$，取值如下；又设$W_2 = \frac{1}{2}$。那么$U = W_1 - W_2$仍是阶梯函数：
$$ W_1 \colon \begin{pmatrix} 0.8 & 0.1 \\ 0.1 & 0.7 \end{pmatrix} , \qquad U \colon \begin{pmatrix} 0.3 & -0.4 \\ -0.4 & 0.2 \end{pmatrix} . $$
由@eq:glim-cut-steps，我们检验集合$I, J \in \{\emptyset, \{1\}, \{2\}, \{1, 2\}\}$。这得到16对集合，其中7对含空集，值为0。其余各对的取值$u_{ij}$之和列在下表中。

| $I$ 和 $J$ | $J = \{1\}$ | $J = \{2\}$ | $J = \{1, 2\}$ |
| --- | --- | --- | --- |
| $I = \{1\}$ | $0.3$ | $-0.4$ | $-0.1$ |
| $I = \{2\}$ | $-0.4$ | $0.2$ | $-0.2$ |
| $I = \{1, 2\}$ | $-0.1$ | $-0.2$ | $-0.3$ |

每个块的面积是$\frac{1}{4}$，所以$\lVert U \rVert_\square = \frac{0.4}{4} = 0.1$。和的绝对值最大时只取一个块，而不是整个正方形。作为对比，$\lVert U \rVert_1 = \frac{1.3}{4} = 0.325$，而边密度相差$\frac{0.3}{4} = 0.075$。
:::

@fig:glim-cut-norm展示了一个更大的例子，其中最优集合$T$不是区间。

::: figure fig:glim-cut-norm {fig=d7-glim-cut-norm width=1}
差值的割范数。（a）、（b）是两个阶梯函数$W_1$和$W_2$，各有六个长度为$\frac{1}{6}$的块。（c）是差值$U = W_1 - W_2$，红色表示正值，蓝色表示负值；集合对$S$（行）和$T$（列）使积分的绝对值最大，这是在全部$64 \cdot 64$对集合中找出的。$S \times T$的格子加了深色边框。
:::

对图来说，割范数就是我们在第4章学过的那个数。设$G$是顶点为$1, \dots, n$、取值为$0 \le p \le 1$的图。由@eq:glim-cut-steps，
$$ \lVert W_G - p \rVert_\square = \frac{1}{n^2} \max_{X, Y \subseteq V(G)} \big\lvert e(X, Y) - p \, \lvert X \rvert \, \lvert Y \rvert \big\rvert , $$ {#eq:glim-discrepancy}
其中$e(X, Y)$是满足$x \in X$且$y \in Y$的顶点对$(x, y)$中互为边的对数。因此，图序列按@def:szrl-quasirandom的意义以密度$p$是拟随机的，当且仅当$\lVert W_{G_n} - p \rVert_\square \to 0$。

::: pitfall pit:glim-small-cut-norm (割范数小，L1 范数大)
设$G$是$n$个顶点的随机图，$p = \frac{1}{2}$。那么$\lVert W_G - \frac{1}{2} \rVert_\square$以高概率很小（@ex:szrl-random-graph），但对每个图$G$都有$\lVert W_G - \frac{1}{2} \rVert_1 = \frac{1}{2}$。许多关于$L^1$的论证在割范数下失效。例如，割范数下$U_n \to 0$不能推出$U_n^2 \to 0$。
:::

## 点的另一种顺序

对图来说，顶点的名称无关紧要。对图元来说，重新命名是$[0, 1]$到自身的一个保测映射。

博雷尔映射$\varphi \colon [0, 1] \to [0, 1]$称为*保测的*，如果对每个博雷尔集$S \subseteq [0, 1]$都有$\lvert \varphi^{-1}(S) \rvert = \lvert S \rvert$。*重排*是保测映射$\varphi$，并且存在博雷尔映射$\psi \colon [0, 1] \to [0, 1]$，使得对几乎每个$x$都有$\psi(\varphi(x)) = x$。对有界对称函数$U$，令
$$ U^\varphi(x, y) = U(\varphi(x), \varphi(y)) . $$ {#eq:glim-rearranged}

例如，$1, \dots, n$的一个排列$\sigma$给出一个重排，把每个区间$I_i$移到$I_{\sigma(i)}$。如果$G'$是把$G$的顶点重新排序得到的，那么$W_{G'}$就是某个这样的$\varphi$对应的$W_G^\varphi$。映射$x \mapsto 2x \bmod 1$保测，但不是重排，因为它把两个点映到同一处。

::: lemma lem:glim-rearrange (重排规则)
设$\varphi$为一个重排，设$\psi$如定义所示。

1. $\psi$也是一个重排，且$\varphi(\psi(y)) = y$对几乎每一个$y$成立。如果$\varphi_1$和$\varphi_2$都是重排，那么$\varphi_1 \circ \varphi_2$也是一个重排。
2. 对于每个有界对称函数$U$和每个图$H$，我们有$\lVert U^\varphi \rVert_\square = \lVert U \rVert_\square$、$\lVert U^\varphi \rVert_1 = \lVert U \rVert_1$和$t(H, U^\varphi) = t(H, U)$。
3. 设$S_1, \dots, S_k$是$[0, 1]$的博雷尔集划分。存在重排$\varphi$，使得除零测集外，$\varphi$把$S_1, \dots, S_k$映成从左到右依次排列的区间。
:::

::: proof
*第一部分.* 设$S$是一个博雷尔集。集合$\psi^{-1}(S)$和$\varphi^{-1}(\psi^{-1}(S))$的测度相同，且第二个集合在去掉一个零测集后等于$S$。因此$\psi$是保测的。设$E$为满足$\varphi(\psi(y)) \ne y$的$y$所构成的集合。集合$\varphi^{-1}(E)$由满足$\varphi(\psi(\varphi(x))) \ne \varphi(x)$的$x$构成。它是零测集，因此$\lvert E \rvert = 0$。对于复合情形，设$\psi_1$和$\psi_2$分别属于$\varphi_1$和$\varphi_2$，并取$\psi_2 \circ \psi_1$。对于零测集$N$之外的所有$z$，我们都$\psi_1(\varphi_1(z)) = z$，且$\varphi_2^{-1}(N)$是零测集。

*第二部分.* 若$x_1, \dots, x_h$是$[0, 1]$上服从均匀分布的独立随机点，则$\varphi(x_1), \dots, \varphi(x_h)$也是。因此，对每个有界博雷尔函数$F$，都有$\int F(\varphi(x_1), \dots, \varphi(x_h)) \, dx = \int F(x_1, \dots, x_h) \, dx$。这就得到了关于$t(H, U)$以及$L^1$范数的结论。对于割范数，设$S$和$T$为博雷尔集，且$S' = \psi^{-1}(S)$、$T' = \psi^{-1}(T)$。则对几乎每个$x$，都有$\mathbf{1}_S(x) = \mathbf{1}_{S'}(\varphi(x))$，对$T$同样成立。因此
$$ \int_{S \times T} U^\varphi = \int \mathbf{1}_{S'}(\varphi(x)) \, U(\varphi(x), \varphi(y)) \, \mathbf{1}_{T'}(\varphi(y)) \, dx \, dy = \int_{S' \times T'} U . $$
这得到$\lVert U^\varphi \rVert_\square \le \lVert U \rVert_\square$。另一个不等式是对$U^\varphi$和$\psi$的相同陈述，因为$(U^\varphi)^\psi = U$几乎处处成立。

*第三部分.* 设 $c_i = \lvert S_1 \rvert + \dots + \lvert S_{i-1} \rvert$ 和 $F_i(x) = \lvert S_i \cap [0, x] \rvert$。对 $x \in S_i$，设 $\varphi(x) = c_i + F_i(x)$。函数 $F_i$ 连续且不减。对 $0 \le s \le \lvert S_i \rvert$，设 $z$ 为满足 $F_i(z) = s$ 的最大点。满足 $x \in S_i$ 且 $\varphi(x) \le c_i + s$ 的点集是 $S_i \cap [0, z]$，其测度为 $s$。因此 $\varphi$ 将 $S_i$ 上的勒贝格测度传递到 $[c_i, c_i + \lvert S_i \rvert]$ 上的勒贝格测度，且 $\varphi$ 是保测变换。对 $c_i \le y < c_i + \lvert S_i \rvert$，设 $\psi(y)$ 为满足 $x$ 且满足 $F_i(x) = y - c_i$ 的最小点，并设 $\psi(1) = 1$。在这些区间上，$\psi$ 是递增的，因此 $\psi$ 是一个博雷尔函数。若 $x \in S_i$ 且 $\psi(\varphi(x)) \ne x$，则要么 $\varphi(x) = c_i + \lvert S_i \rvert$，要么 $F_i$ 在某个区间 $[x', x]$ 上为常数，且该区间满足 $x' < x$。在两种情况下，$x$ 属于那些 $F_i$ 为常数的可数多个最大区间的并集，或 $x$ 是满足 $F_i(x) = \lvert S_i \rvert$ 的最小点。这些区间均与 $S_i$ 相交于零测集。
:::

::: definition def:glim-cut-distance (切割距离)
两个图元$U$和$W$的**割距离**是
$$ \delta_\square(U, W) = \inf_\varphi \lVert U - W^\varphi \rVert_\square , $$ {#eq:glim-cut-distance}
其中$\varphi$遍历$[0, 1]$的所有排列。对于具有至少一个顶点的图$G$和$G'$，我们记为$\delta_\square(G, W) = \delta_\square(W_G, W)$和$\delta_\square(G, G') = \delta_\square(W_G, W_{G'})$。
:::

两个图的顶点数可以不同，顶点叫什么名字也不重要。设$\varphi$是一个重排。由@lem:glim-rearrange的第1部分可知，当$\chi$遍历所有重排时，$\varphi \circ \chi$也在忽略零测集的意义下遍历所有重排。因此$\delta_\square(U, W^\varphi) = \delta_\square(U, W)$。

::: proposition prop:glim-pseudometric (距离的规则)
对于图元$U$、$V$和$W$，我们有$\delta_\square(U, W) = \delta_\square(W, U)$和$\delta_\square(U, W) \le \delta_\square(U, V) + \delta_\square(V, W)$。此外还有$\delta_\square(U, W) \le \lVert U - W \rVert_\square \le \lVert U - W \rVert_1$。
:::

::: proof
设$\varphi$是一个重排，并设$\psi$如定义中所述。则$\lVert U - W^\varphi \rVert_\square = \lVert (U - W^\varphi)^\psi \rVert_\square = \lVert U^\psi - W \rVert_\square$。这就得到了对称性。现在设$\lVert U - V^\varphi \rVert_\square \le \delta_\square(U, V) + \eta$和$\lVert V - W^\chi \rVert_\square \le \delta_\square(V, W) + \eta$。映射$\chi \circ \varphi$是一个重排，且
$$ \lVert U - W^{\chi \circ \varphi} \rVert_\square \le \lVert U - V^\varphi \rVert_\square + \lVert (V - W^\chi)^\varphi \rVert_\square \le \delta_\square(U, V) + \delta_\square(V, W) + 2 \eta . $$
这对每个$\eta > 0$成立。最后一项使用了映射$\varphi(x) = x$。
:::

不同的图元可以有割距离为0，而且@eq:glim-cut-distance中的下确界不一定能取到最小值（见@exr:glim-distance-zero）。若$\delta_\square(U, W) = 0$，我们就说$U$和$W$*等价*。由@prop:glim-pseudometric可知，这是一个等价关系；而$\delta_\square$是这些等价类所成集合上的一个度量。

::: remark rem:glim-other-forms (距离的其他形式)
有些书取$\lVert U^\varphi - W^\chi \rVert_\square$对所有保测映射对$\varphi$和$\chi$的下确界，例如$x \mapsto 2x \bmod 1$也允许取。这样得到的数相同［@lovasz2012，第8.2节］。我们不使用这个事实。
:::

## 计数引理

现在我们联系@sec:glim-opening中的两个结论。如果两个图元的割距离很小，那么它们所有的密度也都相差很小。

::: theorem thm:glim-counting (图瓦伦计数引理)
设$H$是一个图，设$U$和$W$是图元。则
$$ \lvert t(H, U) - t(H, W) \rvert \le e(H) \, \delta_\square(U, W) . $$ {#eq:glim-counting}
:::

::: proof
思路：一条边一条边地把$U$换成$W$，每次只改$H$的一条边。每一步只有被积函数的一个因子发生变化，其余部分是$x_a$的一个函数与$x_b$的一个函数的乘积。

由@lem:glim-rearrange，对每个重排$\varphi$都有$t(H, W^\varphi) = t(H, W)$。因此只需证明界$e(H) \lVert U - W \rVert_\square$。设$e_1, \dots, e_m$是$H$的边。设$t_j$是对边$e_1, \dots, e_j$取因子$W$、对其他边取因子$U$的积分。则$t_0 = t(H, U)$且$t_m = t(H, W)$。我们证明$\lvert t_{j-1} - t_j \rvert \le \lVert U - W \rVert_\square$。

设$e_j = ab$。在$t_{j-1} - t_j$的被积函数中，除其他$m - 1$条边的因子外，还有一个因子$U(x_a, x_b) - W(x_a, x_b)$。固定除顶点$a$和$b$以外的所有顶点的变量。由于$H$没有重边，没有别的因子同时含有$x_a$和$x_b$。于是其余因子的乘积取形式$f(x_a) \, g(x_b)$，其中$f$和$g$的值都在$[0, 1]$中。由@lem:glim-cut-functions的第1部分，
$$ \Big\lvert \int f(x_a) \big( U(x_a, x_b) - W(x_a, x_b) \big) g(x_b) \, dx_a \, dx_b \Big\rvert \le \lVert U - W \rVert_\square . $$
对其他变量的积分，由@thm:fub-fubini可得结论。
:::

$[0, 1]$中的值对$f$和$g$是必需的。对$H = K_2$，该界说的是边密度至多相差割距离。在@ex:glim-sixteen中，这一点就是$0.075 \le 0.1$。借助@ex:glim-half-graph，我们现在知道对折叠后的半图及其极限有$\lvert t(H, F_n) - t(H, W) \rvert \le \frac{e(H)}{n}$。对于三角形，这意味着$t(K_3, F_n) \to \frac{1}{4}$。

::: check chk:glim-cut-distance
1. 求由两个块组成的分段函数的割范数，两块的长度都是$\frac{1}{2}$，取值分别为$u_{11} = u_{22} = 1$和$u_{12} = u_{21} = -1$。
2. 设$G$是一个有100个顶点且$\delta_\square(G, \frac{1}{2}) \le 0.01$的图。对$G$，你能得到边密度和三角形密度的什么界？
3. 设$G$和$G'$是具有相同顶点$1, \dots, n$的图，且$G'$比$G$多$m$条边，并包含$G$的所有边。证明$\lVert W_{G'} - W_G \rVert_\square = \frac{2m}{n^2}$。
:::
