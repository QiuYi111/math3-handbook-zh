---
title: 卡坦子代数
---

对于$\mathfrak{sl}_3$的空间$L_0$本身是$H$。对于$\operatorname{diag}(1, 1, -2)$的直线而言，它更大。本节说明$L_0 = H$一旦$H$成为最大的环面子代数。

## 极大环面子代数的中心化子

对于李代数$L$的子集$K$，我们用$C_L(K)$表示所有满足$[x, y] = 0$对所有$y \in K$都成立的$x \in L$组成的集合。这是$K$的中心化子。由雅可比恒等式可知它是一个子代数：$[[x, x'], y] = [x, [x', y]] - [x', [x, y]] = 0$。对于环面子代数$H$，有$C_L(H) = L_0$。

::: theorem thm:rtsp-centralizer (极大环面子代数的中心化子)
设$L$是$\mathbb{C}$上的半单李代数，$H$是$L$的极大环面子代数。则$C_L(H) = H$。
:::

::: proof
设 $C = C_L(H)$。由 @prop:rtsp-toral-abelian得 $H \subseteq C$。我们分六步证明 $C \subseteq H$。

*步骤1：如果$x \in C$，那么$x_s \in C$和$x_n \in C$。* 设$h \in H$。由$[x, h] = 0$，抽象若尔当分解给出$[x_s, h] = [x_n, h] = 0$（@thm:ssla-abstract-jordan）。

*步骤2：如果$x \in C$，那么$x_s \in H$。* 由步骤1，$x_s$与$H$可交换。由@prop:rtsp-commuting-toral，$H + \mathbb{C}x_s$是一个环面子代数。它包含$H$，且$H$是极大的。所以$x_s \in H$。

*步骤3：形式$\kappa$在$C$上是非退化的。* 因为$C = L_0$，这就是@prop:rtsp-orthogonality的第3部分。

*步骤4：$C$是一个幂零李代数。* 设$x \in C$。由步骤2，$x_s \in H$，所以$x_s$与$C$可交换，且$\operatorname{ad}_C x = \operatorname{ad}_C x_n$。算子$\operatorname{ad} x_n$在$L$上是幂零的，从而在$C$上也是幂零的。因此，对每个$x \in C$，$\operatorname{ad}_C x$都是幂零的；由@thm:nsol-engel，$C$是幂零的。

*步骤5：$C$是阿贝尔的。* 由步骤4和@prop:nsol-nilpotent-solvable，$C$可解。所以$\operatorname{ad}_L C$是$\mathfrak{gl}(L)$的可解子代数。由@cor:nsol-triangular，$L$有一组基，使所有$x \in C$对应的$\operatorname{ad} x$都是上三角矩阵。对$y \in [C, C]$，$\operatorname{ad} y$的矩阵是上三角矩阵的交换子的和，所以它的对角元为$0$。于是，$\operatorname{ad} x \operatorname{ad} y$是上三角矩阵，对角元为$0$，且
$$ \kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) = 0 \qquad \text{for } x \in C,\ y \in [C, C] . $$
因为$[C, C] \subseteq C$，第三步得到$[C, C] = 0$。

*步骤6：如果$x \in C$，那么$x_n = 0$。* 由步骤1，$x_n \in C$。设$c \in C$。由步骤5，$[x_n, c] = 0$，所以$\operatorname{ad} x_n$与$\operatorname{ad} c$可交换。因为$\operatorname{ad} x_n$是幂零的，乘积$\operatorname{ad} x_n \operatorname{ad} c$也是幂零的，它的迹$\kappa(x_n, c)$为$0$。由步骤3，$x_n = 0$。

所以对每个$x \in C$，有$x = x_s$；由步骤2，$x_s \in H$。
:::

::: lean thm:rtsp-centralizer
:::

::: corollary cor:rtsp-form-on-h ($H$的形式)
设$H$是$L$的一个极大对角子代数。$\kappa$在$H$上的限制是非退化的。因此，对每个$\lambda \in H^*$，恰有一个$t_\lambda \in H$满足
$$ \lambda(h) = \kappa(t_\lambda, h) \qquad \text{for all } h \in H, $$ {#eq:rtsp-t-lambda}
且$\lambda \mapsto t_\lambda$是向量空间的同构$H^* \to H$。
:::

::: proof
由@thm:rtsp-centralizer和$H = L_0$，$\kappa$在$L_0$上非退化（@prop:rtsp-orthogonality）。所以线性映射$H \to H^*$、$t \mapsto \kappa(t, \,\cdot\,)$是单射。两个空间维数相同，因此它是同构。它的逆映射是$\lambda \mapsto t_\lambda$。
:::

::: lean cor:rtsp-form-on-h
:::

::: example ex:rtsp-t-sl3 ($t_\lambda$在$\mathfrak{sl}_3$中的元素)
由@prop:kill-sl-n，$\kappa(x, y) = 6\operatorname{tr}(xy)$在$\mathfrak{sl}_3$上成立。设$\alpha = \varepsilon_1 - \varepsilon_2$和$t = \tfrac16\operatorname{diag}(1, -1, 0)$。对$h = \operatorname{diag}(h_1, h_2, h_3)$，得到$\kappa(t, h) = h_1 - h_2 = \alpha(h)$。所以$t_\alpha = \tfrac16(E_{11} - E_{22})$。对$\lambda = \varepsilon_1$，矩阵$\tfrac16E_{11}$也给出$\kappa$-值$h_1$，但它的迹为$\tfrac16$，且不在$H$中。我们减去$I$的一个倍数，它的迹形式与$H$给出$0$：$t_{\varepsilon_1} = \tfrac16\operatorname{diag}(\tfrac23, -\tfrac13, -\tfrac13) = \tfrac1{18}\operatorname{diag}(2, -1, -1)$。
:::

## 没有半单元素的定义

托拉子代数的定义使用了若尔当分解。存在另一种描述，它在每一个李代数中都成立。对于一个子代数$K \subseteq L$，其正规化子[正规化子]{.idx}是
$$ N_L(K) = \{x \in L : [x, K] \subseteq K\} . $$
它是包含$K$的子代数，且$K$是它的理想。

::: definition def:rtsp-cartan (卡坦子代数)
设$L$是$\mathbb{C}$上的有限维李代数。$L$的一个**卡坦子代数**是幂零子代数$K$，满足$N_L(K) = K$。
:::

::: lean def:rtsp-cartan
:::

::: proposition prop:rtsp-toral-cartan (最大的环面子代数是卡坦子代数) {lean="none: needs toral subalgebras, which Mathlib does not have"}
设$H$是半单李代数$L$的一个极大环面子代数。则$H$是$L$的一个卡坦子代数。因此，$\mathbb{C}$上的每个半单李代数都有一个非零的卡坦子代数。
:::

::: proof
$H$是阿贝尔的，所以是幂零的。设$x \in N_L(H)$和$h \in H$。则$[h, x] \in H$，且$H$是阿贝尔的，所以$(\operatorname{ad} h)^2x = [h, [h, x]] = 0$。算子$\operatorname{ad} h$可对角化，所以$\ker(\operatorname{ad} h)^2 = \ker \operatorname{ad} h$，且$[h, x] = 0$。这对所有$h \in H$都成立，所以由@thm:rtsp-centralizer，$x \in C_L(H) = H$。最后的结论由@lem:rtsp-toral-exists得出。
:::

::: example ex:rtsp-cartan-tests (三个测验)
1. 迹为 $0$ 的对角矩阵构成 $\mathfrak{sl}_n$ 的一个卡坦子代数（$n \geq 2$）。若矩阵 $x$ 对所有对角矩阵 $h$ 都满足 $[h, x]$，则对所有$i \neq j$和所有这样的$h$，有$(h_i - h_j)x_{ij} = 0$，所以$x_{ij} = 0$。
2. 在$\mathfrak{sl}_2$中，线$\mathbb{C}e$是幂零的，但$[h, e] = 2e$。因此其正规化子包含$h$。正规化子是$\mathbb{C}e \oplus \mathbb{C}h$，因为$[f, e] = -h$不在$\mathbb{C}e$中。所以$\mathbb{C}e$不是Cartan子代数。
3. 设$L$为海森堡代数，其中$[p, q] = z$和$z$为中心元素。$L$是幂零的，并且等于其自身的正规化子，因此$L$是它自身的一个卡坦子代数。它没有其他的卡坦子代数。设$K \neq L$为一个子代数。若$z \notin K$，则$[z, K] = 0$表明$z \in N_L(K)$。若$z \in K$，则$[L, K] \subseteq \mathbb{C}z \subseteq K$和$N_L(K) = L$。在两种情况下均有$N_L(K) \neq K$。
:::

第三个例子说明，卡坦子代数一般不必是阿贝尔的。在半单代数中，每一个卡坦子代数都是最大的托尔子代数。这是下面定理的一个推论。

## $H$的选择

$L$的两个极大环面子代数可以不同。在$\mathfrak{sl}_2$中，直线$\mathbb{C}h$和$\mathbb{C}(e + f)$都是极大的。选择会影响后面的内容吗？答案来自谢瓦莱的一个定理。我们只陈述它，不给出证明。其中的乘积是$L$的自同构：若$\operatorname{ad} x$是幂零的，则$\exp(\operatorname{ad} x)$是$L$的自同构。事实上，$D = \operatorname{ad} x$是一个导子，所以$\frac{D^n}{n!}[y, z] = \sum_{i + j = n} [\frac{D^i}{i!}y, \frac{D^j}{j!}z]$。对$n$的求和是有限的，因为$D$是幂零的，且$\exp(-D)$是$\exp D$的逆。

::: theorem thm:rtsp-conjugacy (谢瓦莱共轭定理（不证明）) {lean="none: Mathlib has no conjugacy theorem for Cartan subalgebras"}
设$L$是定义在$\mathbb{C}$上的半单李代数，$K$和$K'$是$L$的卡坦子代数。则存在ad幂零元素$x_1, \dots, x_r \in L$，使得自同构$g = \exp(\operatorname{ad} x_1) \cdots \exp(\operatorname{ad} x_r)$满足$g(K) = K'$。
:::

证明见文献@humphreys1972第16节，那里讨论了特征为$0$的代数闭域上的所有李代数。为便于说明，我们用了其中两个推论；本章没有证明依赖它们。

- $L$的每个卡坦子代数都是极大环面子代数，因为某个$g$把它映到其中一个极大环面子代数上。因此，它的维数只取决于$L$。这个数称为$L$的秩[半单李代数的秩]{.idx}。
- 我们从$K$和$K'$中得到的函数，在$\lambda \mapsto \lambda \circ g^{-1}$这个由$K^*$到$(K')^*$的线性映射下是相互对应的。

对于$\mathfrak{sl}_n$，两个结论均可通过线性代数（@exr:rtsp-sln-conjugate）证明。

::: check chk:rtsp-cartan
1. 证明中@thm:rtsp-centralizer的哪些步骤在$\mathfrak{sl}_3$的$\operatorname{diag}(1, 1, -2)$的第$H$条线上不成立？
2. 设$L$有基$x, y$，且$[x, y] = y$。$\mathbb{C}x$是卡坦子代数吗？$\mathbb{C}y$是吗？
3. 在$\mathfrak{sl}_3$中，求$\alpha = \varepsilon_2 - \varepsilon_3$对应的$t_\alpha$，并计算$\alpha(t_\alpha)$。
:::
