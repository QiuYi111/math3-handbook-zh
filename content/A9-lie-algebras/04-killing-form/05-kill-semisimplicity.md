---
title: 半单性的卡坦判别法
---

第三章称：当且仅当$L \neq 0$且$\operatorname{Rad} L = 0$时，$L$是半单的。

## 阿贝尔理想与形式的根

::: lemma lem:kill-abelian-ideal (阿贝尔理想与一切元素正交)
设$L$是定义在任意域上的李代数，设$I$是$L$的一个阿贝尔理想。则$I \subseteq \operatorname{rad} \kappa$。
:::

::: proof
设$x \in I$和$y \in L$，并令$\varphi = \operatorname{ad} x \operatorname{ad} y$。由于$I$是理想，$\varphi(L) \subseteq I$且$\operatorname{ad} y(I) \subseteq I$。由于$I$是阿贝尔的，$\operatorname{ad} x(I) = 0$。因此$\varphi^2(L) \subseteq \varphi(I) \subseteq \operatorname{ad} x(I) = 0$。幂零映射的迹为$0$，所以$\kappa(x, y) = 0$。
:::

::: lean lem:kill-abelian-ideal
:::

::: lemma lem:kill-rad-solvable (基灵型的根是可解的)
设$L$是$k \subseteq \mathbb{C}$上的李代数。则$\operatorname{rad} \kappa$是可解理想，所以$\operatorname{rad} \kappa \subseteq \operatorname{Rad} L$。
:::

::: proof
令$S = \operatorname{rad} \kappa$。由@prop:kill-perp-ideal，它是理想。由@prop:kill-ideal-restriction，$\kappa_S$是$\kappa$在$S$上的限制，即$0$。所以由@cor:kill-solvable-killing，$S$是可解的。由$\operatorname{Rad} L$的定义，它包含于$\operatorname{Rad} L$。
:::

::: lean lem:kill-rad-solvable
:::

对$\mathfrak{b}_2$，维数分别为$2$和$3$。但这两个空间同时是$0$，这正是判别条件。

## 准则

::: theorem thm:kill-cartan-semisimple (半单性的卡坦判别法)
设$L \neq 0$是$k \subseteq \mathbb{C}$上的李代数。则当且仅当它的基灵型非退化（@def:form-nondegenerate）时，$L$是半单的。
:::

::: lean thm:kill-cartan-semisimple
:::

这个定理是**半单性的卡坦判别法**。

::: proof
假设$L$是半单的。则由@lem:kill-rad-solvable，$\operatorname{rad} \kappa \subseteq \operatorname{Rad} L = 0$，所以$\kappa$非退化。

假设$\kappa$是非退化的，且$I$是$L$的一个阿贝尔理想。则$I \subseteq \operatorname{rad} \kappa = 0$由@lem:kill-abelian-ideal得出。因此$L$没有非零的阿贝尔理想，且由@prop:nsol-no-abelian知它是半单的。
:::

证明的后半部分不需要对域作任何假设：在任何域上，只要$L \neq 0$的基灵型非退化，它就是半单的。前半部分在特征$2$时失效。@exr:kill-char-two表明，在特征$2$的域上，$\mathfrak{sl}_3$是半单的，尽管它的基灵型$6\operatorname{tr}(xy)$在那里是$0$的。

## 例子

::: example ex:kill-semisimple (贯穿全书的代数)
设 $k \subseteq \mathbb{C}$。

1. 对$n \ge 2$，$\mathfrak{sl}_n$是半单的。由@prop:kill-sl-n，只需$\operatorname{tr}(xy)$在$\mathfrak{sl}_n$上非退化。设$x$的迹为$0$，且对所有迹为$0$的$y$，有$\operatorname{tr}(xy) = 0$。这对$y = I$也成立，且$\mathfrak{gl}_n = \mathfrak{sl}_n + kI$。所以对所有$i$和$j$，$0 = \operatorname{tr}(xE_{ji}) = x_{ij}$成立，且$x = 0$。
2. 对$n \ge 3$，$\mathfrak{so}_n$是半单的。这里$\operatorname{tr}(x(E_{ij} - E_{ji})) = x_{ji} - x_{ij} = -2x_{ij}$，所以只有$x = 0$与一切元素正交，常数$n - 2$不是$0$。
3. 对$n \ge 1$，$\mathfrak{sp}_{2n}$是半单的。$\mathfrak{sp}_{2n}$的复线性张成就是在$\mathbb{C}$上的同一个代数。它包含$y = \bar{x}^{\mathsf T}$：取$x$，因为$x = Jx^{\mathsf T}J$给出$x^{\mathsf T} = JxJ$。所以若$x$与$\mathfrak{sp}_{2n}$正交，则$0 = \operatorname{tr}(x\bar{x}^{\mathsf T}) = \sum_{i,j} |x_{ij}|^2$，从而$x = 0$。
4. 由第4.1节和第4.3节可知，代数$\mathfrak{b}_2$、$\mathfrak{n}_3$和$\mathfrak{gl}_n$的基灵型退化。所以它们不是半单的。
:::

当$\kappa$退化时，其根是一个非零可解理想，而$k$上的线性代数可以找到它。

::: algorithm alg:kill-radical (基灵型的根)
输入：维数为$d \ge 1$的李代数$L$在$\mathbb{Q}$上的结构常数。输出：$\operatorname{rad} \kappa$的一组基，以及$L$是否半单的答案。

1. 求$\kappa$在@alg:kill-gram下的矩阵$K$。
2. 将$K$在$\mathbb{Q}$上化为简化行阶梯形，并读出满足$Kv = 0$的向量$v$所构成空间的基。
3. 返回$L$中坐标对应的元素。若没有，则$L$是半单的。否则不是。
:::

由@def:form-nondegenerate，满足$Kv = 0$的坐标$v$正是根基的坐标，第3步的答案是@thm:kill-cartan-semisimple。对$\mathfrak{gl}_2$，Go 包中的函数`Radical`返回唯一的向量$(1, 0, 0, 1)$，即单位矩阵。对$\mathfrak{n}_3$，它返回整个空间。

::: check chk:kill-semisimplicity
1. 设$L$在$\mathbb{C}$上维数为$3$，具有$[t, u] = u$、$[t, v] = -v$和$[u, v] = 0$。求$\kappa$的秩。$L$是半单的吗？
2. 利用基灵型证明：对半单的$L$，$Z(L) = 0$。
3. 设$L$是域$k \subseteq \mathbb{C}$上的半单李代数。映射$\operatorname{ad} \colon L \to \mathfrak{gl}(L)$是单射吗？
:::
