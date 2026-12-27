---
title: 四条直线
---

## 定理

我们回到@sec:grsm-opening这个问题。设$L_1, \dots, L_4$是$\mathbb{P}^3$中的四条直线，其普吕克坐标为$p_1, \dots, p_4 \in k^6$。一条直线$p$与这四条直线均相交当且仅当
$$ Q(p) = 0 \quad \text{and} \quad B(p_1, p) = B(p_2, p) = B(p_3, p) = B(p_4, p) = 0 . $$ {#eq:grsm-system}
数$b_{ij} = B(p_i, p_j)$说明四条直线中哪些彼此相交。由它们我们构造
$$ x = b_{12}b_{34} , \quad y = b_{13}b_{24} , \quad z = b_{14}b_{23} , \qquad \Delta = x^2 + y^2 + z^2 - 2xy - 2yz - 2zx . $$ {#eq:grsm-delta}
如果我们把其中一个向量$p_i$乘以$c \in k^*$，那么$x$、$y$和$z$都乘以$c$，而$\Delta$乘以$c^2$。因此，条件$\Delta \ne 0$仅取决于直线。

::: theorem thm:grsm-four-lines (四条直线）{lean="none: Mathlib 无 Grassmannian G(2, 4) as a variety, so the two lines that meet four general lines have no statement there"}
设$k$是一个任意特征的代数闭域。

1. 若$\Delta \ne 0$，则$\mathbb{P}^3$中恰好有两条直线与四条直线$L_1, \dots, L_4$都相交。条件$\Delta \ne 0$在不可约簇$\mathrm{Gr}(2, 4)^4$的一个非空开子集上成立。
2. 设$L_1, L_2, L_3$两两异面，且$L_4$与$L_2$异面。则存在坐标$(u, v)$，使得这些直线分别为$u = 0$、$v = 0$、$u = v$和$u = Av$，并有一个$2 \times 2$矩阵$A$。公共截线对应于$A$的特征方向。若$A$有两个不同的特征值，则有两条；若$A$只有一个特征值且不是数量矩阵，则有一条。若$A$是数量矩阵，则有无穷多条。利用@ex:grsm-four-equations的普鲁克坐标，得到$\Delta = (\operatorname{tr} A)^2 - 4 \det A$。
:::

::: proof
1. *两条截线。* 我们有$b_{ii} = 2Q(p_i) = 0$。所以对称矩阵$(b_{ij})$的对角元为零，展开其行列式得到$\det (b_{ij}) = \Delta$。令$\Delta \ne 0$。则$p_1, \dots, p_4$线性无关，因为它们之间的一个关系式会是$(b_{ij})$的行之间的一个关系式。设$M$为它们在$k^6$中的张成，并设$M^\perp$为所有满足$B(p_i, p) = 0$（对所有$i$）的$p$构成的空间。形式$B$在$k^6$上非退化，所以$\dim M^\perp = 6 - 4 = 2$。它在$M$上非退化，因为$\Delta \ne 0$，所以$M \cap M^\perp = 0$且$k^6 = M \oplus M^\perp$。因此$B$在$M^\perp$上也非退化。

   设$m, n$为$M^\perp$的一组基。由@eq:grsm-system可知，截线是$[s : t] \in \mathbb{P}^1$的零点，这些零点满足
$$ Q(sm + tn) = Q(m)s^2 + B(m, n)st + Q(n)t^2 . $$ {#eq:grsm-pencil-form}
   在基$m, n$下，矩阵$B$的行列式为$4Q(m)Q(n) - B(m, n)^2 \ne 0$。因此，形式@eq:grsm-pencil-form的判别式不是$0$。该形式不是$0$，而是两个线性形式的乘积（@prop:pvar-line-hypersurface）。如果这两个线性形式成比例，则该形式将是$c(\alpha s + \beta t)^2$，其判别式为$(2c\alpha\beta)^2 - 4c^2\alpha^2\beta^2 = 0$。因此恰好有两个零点。这在特征$2$下同样成立。

   *开集。* 由@prop:vdim-product可知，簇$\mathrm{Gr}(2, 4)^4$是不可约的。在每四个坐标图的乘积中，$\Delta$是坐标图坐标的多项式。因此$\Delta \ne 0$是一个开条件。由第2部分（它不使用第1部分）可知，对角元为$0$和$1$的对角矩阵$A$给出四条直线，满足$\Delta = 1$。因此该开集非空。
2. *坐标。* 设$L_i = \mathbb{P}(U_i)$，其对应平面为$U_i \subset k^4$。由于$U_1 \cap U_2 = 0$，我们有$k^4 = U_2 \oplus U_1$，我们把向量写成$(u, v)$，其中$u \in U_2$和$v \in U_1$。所以$L_1$是$u = 0$，$L_2$是$v = 0$。平面$U_3$与$U_1$和$U_2$都只交于$0$，因此两个投影$U_3 \to U_2$和$U_3 \to U_1$都是同构。因此$U_3$是一个同构$U_1 \to U_2$的图像。我们选取$U_1$的一组基，并取其像作为$U_2$的一组基。于是$L_3$是$u = v$。平面$U_4$与$U_2$只交于$0$。因此它是线性映射$U_1 \to U_2$的图像，即$L_4$是$u = Av$。

   *截线。* 由@ex:grsm-golden（其论证对每个矩阵$A$都成立）可知，截线是直线$T_a$，其中$a$是$A$的特征向量。成比例的向量给出同一条直线。不同的特征方向给出不同的直线，因为$T_a$与$L_2$交于$[a : 0]$。$k$上的$2 \times 2$矩阵若特征值不同，就有两个特征方向。如果唯一的特征值是$\lambda$，则特征方向是$\ker(A - \lambda)$的特征方向。这个核的维数为$1$，或者它是$k^2$且$A = \lambda$。

   *数字$\Delta$。* 用@ex:grsm-four-equations的坐标得到$b_{12} = b_{13} = b_{23} = b_{24} = 1$、$b_{14} = \det A$和$b_{34} = 1 - \operatorname{tr} A + \det A$。因此得到$y = 1$、$z = \det A$和$x = y + z - \operatorname{tr} A$。由于$\Delta = (x - y - z)^2 - 4yz$，我们得到$\Delta = (\operatorname{tr} A)^2 - 4\det A$。
:::

在第2部分中，恰好有两条截线当且仅当$\Delta \ne 0$，因为$\Delta$是$A$的特征多项式的判别式。

前三条直线的截线$T_a$覆盖点$[u : v]$，使得$u$与$v$成比例，即二次曲面$u_0v_1 = u_1v_0$（@fig:grsm-ruling）。直线$L_4$与它交于两点、交于一点，或位于其上。

::: figure fig:grsm-ruling {fig=g7-grsm-ruling width=0.7}
三条异面直线位于一个二次曲面上，它们的截线是另一族的直线。第四条直线与该曲面交于两点。过其中每一点都有一条直线与这四条直线都相交。
:::

## 如何计算截线

::: algorithm alg:grsm-transversals (四条直线的公共截线)
*输入：* 域$K$上四条直线的普鲁克坐标$p_1, \dots, p_4$。*输出：* $K$上与这四条直线都相交的直线，或者回答“在$K$的代数闭包上有无穷多条”。

1. 求出所有满足$p \in K^6$且$B(p_i, p) = 0$对所有$i = 1, 2, 3, 4$成立的向量空间的一组基。
2. 如果维度至少为$3$，回答“无穷多个”并停止。
3. 设$m, n$为基。计算形式@eq:grsm-pencil-form。若所有系数均为$0$，回答“无穷多个”并停止。
4. 求$\mathbb{P}^1(K)$中形式$[s : t]$的零点。返回直线$sm + tn$。
:::

第二步的答案是正确的：维度至少为$3$的空间会产生维度至少为$2$的射影空间。它与超曲面$Q = 0$的交集维度至少为$1$（@cor:vdim-many-equations）。函数`Transversals`在`examples/G7/grassmannian`中适用于$\mathbb{F}_p$。对于黄金比例矩阵，该函数在$\mathbb{F}_{11}$上找到两条直线，在$\mathbb{F}_5$上找到一条直线，而在$\mathbb{F}_2$和$\mathbb{F}_3$上找不到直线。

## 特殊位置的规则

还有一种更早的方法可以得到数字2：把直线移动到一个特殊位置，在那里可以直接看出答案。

::: proposition prop:grsm-rules (空间中直线的条件) {lean="none: Mathlib has no lines and planes of P^3 with the incidence of lines, so these conditions on lines in space have no statement there"}
设$M, M'$是$\mathbb{P}^3$中的直线，$P, P'$是点，$H, H'$是平面。

1. 若$M$和$M'$恰好交于一点$P$且位于平面$H$中，则与两者都相交的直线是过$P$的直线和位于$H$中的直线。
2. 若$P \notin M$，则过$P$且与$M$相交的直线构成由$P$和$M$确定的平面中过$P$的直线束。若$M \not\subset H$，则$H$中与$M$相交的直线构成$H$中过$M \cap H$的直线束。
3. 若$P \in H$、$P \notin M$和$M \not\subset H$，则直线束$(P, H)$中恰好有一条直线与$M$相交。
4. 如果$P \ne P'$，则恰好有一条直线经过$P$和$P'$。如果$H \ne H'$，则恰好有一条直线位于$H$和$H'$中。如果$P \notin H$，则没有一条直线既经过$P$又位于$H$中。
:::

::: proof
1. 设$L$与两条直线都相交。若$P \notin L$，则$L$与$M$、$M'$分别交于$H$中两个不同的点，所以$L \subset H$。反之，过$P$的直线与两条都相交，$H$中的直线也与两条都相交，因为同一平面内的两条直线必相交。
2. 过$P$和$M$上一点的直线位于由$P$和$M$确定的平面内，且该平面内的每条直线都与$M$相交。$H$中的一条直线与$M$交于$M \cap H$中的一个点，且这样的点只有一个。
3. 直线与$M$的公共点必为点$M \cap H$。它不同于$P$，因此有且仅有一条直线。
4. 这是线性代数。
:::

十九世纪，人们把这些规则写成乘积与和。对旗$P \in M \subset H$，令$\sigma_1$表示条件“与$M$相交”，$\sigma_2$表示“包含$P$”，$\sigma_{11}$表示“位于$H$中”。令$\sigma_{21}$表示“包含$P$且位于$H$中”，$\sigma_{22}$表示“是$M$”。乘积表示两个条件都成立，各自针对自己的旗。和表示其中一个条件成立。于是这些规则为
$$ \sigma_1^2 = \sigma_2 + \sigma_{11} , \quad \sigma_1\sigma_2 = \sigma_1\sigma_{11} = \sigma_{21} , \quad \sigma_1\sigma_{21} = \sigma_2^2 = \sigma_{11}^2 = \sigma_{22} , \quad \sigma_2\sigma_{11} = 0 . $$ {#eq:grsm-rules}
我们现在可以像在环中一样进行计算：
$$ \sigma_1^4 = (\sigma_2 + \sigma_{11})^2 = \sigma_2^2 + 2\sigma_2\sigma_{11} + \sigma_{11}^2 = 2\sigma_{22} . $$ {#eq:grsm-sigma-four}
这种用条件进行计算的方法叫**舒伯特演算**。结果表明，两条直线能与四条给定直线都相交。

::: example ex:grsm-special (这个计算说明了什么)
设$L_1$和$L_2$交于点$P$，张成平面$H$。设$L_3$和$L_4$交于$P'$，张成$H'$，且$P \notin H'$和$P' \notin H$。由规则1，公共截线包含$P$或位于$H$中，并且它包含$P'$或位于$H'$中。由规则4，这样的直线恰好有两条：直线$PP'$和直线$H \cap H'$。它们不同，因为$P \notin H'$。

所以@eq:grsm-sigma-four是这四条直线处于这种特殊位置时的真命题。它能说明其他位置的情况吗？不能，除非证明数目保持不变。对于我们的问题，我们有证明。这里$b_{12} = b_{34} = 0$，所以$x = 0$和$\Delta = (y - z)^2$。这不为$0$。假设$\Delta = 0$。如果四个点$p_i$线性相关，就有无穷多条直线与四条都相交。如果它们线性无关，则$B$在它们的张成空间上退化，因此在其正交空间上也退化。于是形式@eq:grsm-pencil-form的判别式为$0$，它并不恰好有两个零点。但这里恰好有两条截线。@thm:grsm-four-lines中的数字2对所有满足$\Delta \ne 0$的直线都成立，包括特殊情形和一般情形。
:::

其他问题中，这一步更难。在舒伯特的时代，人们假定这个数保持不变，只要它是有限的。希尔伯特第十五问题要求给出一个证明@hilbert1902b。下面的定理是答案的一种形式。我们不加以证明地叙述它。$k^n$中的一个*完全旗*$E$是指@eq:grsm-flag中那样的子空间链，而$X_I(E)$是把旗$E$代入后得到的舒伯特簇，以代替标准旗的舒伯特簇。它在$\mathrm{Gr}(r, n)$中的余维数是$r(n - r) - d(I)$。

::: theorem thm:grsm-schubert (舒伯特演算的陈述) {lean="none: Mathlib has no Schubert varieties with their intersections and no cohomology of Grassmannians, so Schubert calculus has no statement there"}
设$k$是特征为$0$的代数闭域，且设$0 < r < n$。

1. 设$X_{I_1}, \dots, X_{I_m}$的余维数之和为$r(n - r)$。存在由完全旗组成的列表$(E^1, \dots, E^m)$的一个非空开集，使得$X_{I_1}(E^1) \cap \dots \cap X_{I_m}(E^m)$是有限集。该集合中点的个数$N(I_1, \dots, I_m)$对开集中的所有列表都相同。
2. 存在一个交换环，其加法群以元素$\sigma_I$为基底（每个舒伯特胞对应一个元素），使得$N(I_1, \dots, I_m)$等于乘积$\sigma_{I_1} \cdots \sigma_{I_m}$中点类的系数。
:::

第1部分由Kleiman关于一般平移的定理@kleiman1974推出。第2部分见@kleimanlaksov1972，以及@eisenbudharris2016的第3章和第4章。对于$\mathrm{Gr}(2, 4)$，该环有六个基元素：$1$和$\sigma_1, \sigma_2, \sigma_{11}, \sigma_{21}, \sigma_{22}$，其乘积满足@eq:grsm-rules。@exr:grsm-catalan和@exr:grsm-quintic在其他格拉斯曼流形中应用了该定理。

::: check chk:grsm-four-lines
1. 直线$L_1, L_2, L_3$两两异面，$L_4$位于由它们的截线构成的二次曲面上，属于$L_1$所决定的族。共有多少条公截线？$A$是什么？
2. 如果$L_1$同时与$L_2$和$L_3$相交，计算$\Delta$。在这种情况下，该定理说明了什么？
3. 使用@eq:grsm-rules求$\sigma_1^3$，并说明结果的含义。
:::
