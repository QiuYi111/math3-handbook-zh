---
title: 一个基的判别式
---

@sec:nrmd-opening中的行列式，由一组基的所有乘积的迹得到，现在有了名称和三条性质。它是某个嵌入矩阵行列式的平方；换基时，它乘以一个平方因子；对于$\mathcal{O}_K$的一组基，它与基的选取无关。

## 定义与平方公式

::: definition def:nrmd-discriminant (基的判别式)
设$K$是次数为$n$的数域，$w_1, \dots, w_n$是$K$在$\mathbb{Q}$上的一组基。**基的判别式**是由乘积的迹组成的矩阵的行列式，
$$ \operatorname{disc}(w_1, \dots, w_n) = \det\bigl(\operatorname{Tr}(w_i w_j)\bigr)_{1 \le i, j \le n} . $$ {#eq:nrmd-disc}
:::

::: lean def:nrmd-discriminant
:::

它是一个有理数。它不为零，因为可分扩张的迹形式是非退化的（A7，@lem:intx-trace-form）。如果所有$w_i$都是$K$中的整数，则它属于$\mathbb{Z}$，由@prop:nrmd-embeddings可知。$w_i$的阶没有影响，因为置换以相同方式改变行和列。

对于$K = \mathbb{Q}(\sqrt 5)$和基$1, \omega$（其中$\omega = (1 + \sqrt 5)/2$），@fig:nrmd-trace-form给出了迹表。这里$\omega^2 = \omega + 1$的迹为$3$，判别式为$2 \cdot 3 - 1 \cdot 1 = 5$。

::: figure fig:nrmd-trace-form {fig=t2-nrmd-trace-form width=0.62}
左边是$\mathbb{Q}(\sqrt 5)$的基$1, \omega$的乘积，右边是它们的迹。右边表格的行列式就是判别式$5$。
:::

::: proposition prop:nrmd-square (判别式是某个行列式的平方)
设$\sigma_1, \dots, \sigma_n$是$K$到$\mathbb{C}$的嵌入。那么
$$ \operatorname{disc}(w_1, \dots, w_n) = \det\bigl(\sigma_i(w_j)\bigr)^2 . $$ {#eq:nrmd-square}
:::

::: proof
设矩阵$S$的第$i$行第$j$列的元素为$\sigma_i(w_j)$。$S^{\mathsf T}S$的第$j$行第$l$列的元素是$\sum_i \sigma_i(w_j)\sigma_i(w_l) = \sum_i \sigma_i(w_j w_l)$，它等于$\operatorname{Tr}(w_j w_l)$，由@eq:nrmd-absolute得到。因此判别式为$\det(S^{\mathsf T}S) = \det(S)^2$。
:::

::: lean prop:nrmd-square
:::

数$\det(S)$可以是无理的，也可以不是实数。对于$1, \sqrt 2$，它是$-2\sqrt 2$；对于$1, i$，它是$-2i$。它们的平方分别是$8$和$-4$。

::: example ex:nrmd-area (一个面积)
设$d > 0$为无平方因子数，$d \ne 1$，且$K = \mathbb{Q}(\sqrt d)$。把$\alpha$画在平面上的点$(\sigma_1(\alpha), \sigma_2(\alpha))$处。基$w_1, w_2$给出两个向量，由@eq:nrmd-square可知，它们张成的平行四边形面积为$\lvert\det(S)\rvert = \sqrt{\operatorname{disc}(w_1, w_2)}$。在@fig:nrmd-area中，面积分别为$\sqrt 5$（对应$1, \omega$）和$\sqrt 8$（对应$1, \sqrt 2$）。

对于$d < 0$，我们把$\alpha$画在点$(\operatorname{Re}\alpha, \operatorname{Im}\alpha)$处。对于$w_1 = a_1 + b_1 i$和$w_2 = a_2 + b_2 i$，第二个嵌入是第一个嵌入的复共轭，且$\det(S) = -2i(a_1 b_2 - a_2 b_1)$。因此判别式是$-4$乘以面积的平方。对于$1, i$，面积是$1$，判别式是$-4$。
:::

::: figure fig:nrmd-area {fig=t2-nrmd-area width=0.95}
$\mathbb{Q}(\sqrt 5)$和$\mathbb{Q}(\sqrt 2)$中的整数画在点$(\sigma_1(\alpha), \sigma_2(\alpha))$处。整基$1, \omega$和$1, \sqrt 2$对应的平行四边形面积分别为$\sqrt 5$和$\sqrt 8$。这两个面积的平方就是判别式。
:::

## 基变换

::: proposition prop:nrmd-change (基变换)
设$w_1, \dots, w_n$和$v_1, \dots, v_n$是$K$关于$\mathbb{Q}$的基，且满足$v_i = \sum_j p_{ij} w_j$，并设$P = (p_{ij})$。则
$$ \operatorname{disc}(v_1, \dots, v_n) = \det(P)^2 \operatorname{disc}(w_1, \dots, w_n) . $$ {#eq:nrmd-change}
因此，$K$的所有基的判别式符号相同。如果两组基张成$K$的同一个子群，那么它们的判别式相等。
:::

::: proof
公式是 A7，@eq:intx-disc-change。它也由@prop:nrmd-square得出，因为$\sigma_i(v_j)$的矩阵是$S P^{\mathsf T}$。数$\det(P)$是有理数且不为零，所以它的平方是正数。如果两个基张成同一个子群，则$P$和$P^{-1}$的元素属于$\mathbb{Z}$。因此$\det(P)$是$1$或$-1$，其平方是$1$。
:::

::: lean prop:nrmd-change
:::

例如，$1, 5\sqrt 3$是把$1, \sqrt 3$的第二个元素乘以$5$得到的。因此它的判别式是$25 \cdot 12 = 300$。

::: definition def:nrmd-field-discriminant (数域的判别式)
数域$K$的**判别式**是$K$的一个整基的判别式。我们把它记作$d_K$。
:::

::: lean def:nrmd-field-discriminant
:::

由@thm:nfld-integral-basis可知整基存在，而任意两个整基张成同一个群$\mathcal{O}_K$。因此$d_K$是良好定义的，并且是一个带符号的非零整数。对于$K = \mathbb{Q}$，基为$1$，且$d_{\mathbb{Q}} = 1$。对于无平方因子的$d \neq 0, 1$，A7，@prop:intx-discriminant给出
$$ d_{\mathbb{Q}(\sqrt d)} = \begin{cases} d & \text{if } d \equiv 1 \pmod 4 , \\ 4d & \text{if } d \equiv 2, 3 \pmod 4 . \end{cases} $$ {#eq:nrmd-quadratic}
因此$\mathbb{Q}(\sqrt 5)$、$\mathbb{Q}(\sqrt 2)$、$\mathbb{Q}(\sqrt 3)$、$\mathbb{Q}(i)$和$\mathbb{Q}(\sqrt{-5})$的判别式分别为$5$、$8$、$12$、$-4$和$-20$。对于二次域，判别式确定了这个域，因为由$d_K$可以还原出$d$。在更高次数时，不同的域可以有相同的判别式。

::: pitfall pit:nrmd-not-a-basis (仅对一组基成立)
定义要求恰好有$n$个元素，并且这些元素构成$K$的一组基。如果$n$个元素在$\mathbb{Q}$上线性相关，那么行列式@eq:nrmd-disc为$0$，因为各行具有同样的线性相关关系。元素多于或少于$n$个的列表没有判别式。
:::

::: check chk:nrmd-basis
1. 用迹计算$\operatorname{disc}(1, \sqrt{-5})$，再用嵌入计算一次。
2. 设$w_1, w_2, w_3$的判别式为$-23$。求$\operatorname{disc}(w_1, w_2 + 4w_1, 2w_3)$。
3. 求$1, \sqrt 3$在由点$(\sigma_1(\alpha), \sigma_2(\alpha))$构成的平面中对应的平行四边形的面积。
4. $\mathbb{Q}(\sqrt 5)$的整基的判别式可以是$15$吗？
:::
