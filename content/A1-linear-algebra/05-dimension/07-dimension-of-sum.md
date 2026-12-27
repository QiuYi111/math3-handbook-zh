---
title: 和的维数
---

@sec:subspace-sums构造了两个子空间的和$U + W$与交$U \cap W$。在$\mathbb{R}^3$中，过$\mathbf{0}$的两个不同平面总是相交于一条直线，如@fig:intersection-planes所示，且它们的和是整个$\mathbb{R}^3$。过$\mathbf{0}$的两条直线在$\mathbf{0}$之外不一定相交。维数解释了这一差别：数一数维数就能看出，平面必然相交。

::: theorem thm:dimension-of-sum (和的维数)
设$U$和$W$是有限维向量空间$V$的子空间。那么
$$ \dim (U + W) + \dim (U \cap W) = \dim U + \dim W . $$
:::

::: proof
由@prop:subspace-dimension和@thm:basis-exists，子空间$U \cap W$有基$\mathbf{z}_1, \dots, \mathbf{z}_k$。它在$U$中线性无关，因此可以扩充为$U$的基$\mathbf{z}_1, \dots, \mathbf{z}_k, \mathbf{u}_1, \dots, \mathbf{u}_p$。同理，它可以扩充为$W$的基$\mathbf{z}_1, \dots, \mathbf{z}_k, \mathbf{w}_1, \dots, \mathbf{w}_q$。所以$\dim (U \cap W) = k$、$\dim U = k + p$且$\dim W = k + q$。下面证明向量组
$$ \mathbf{z}_1, \dots, \mathbf{z}_k, \ \mathbf{u}_1, \dots, \mathbf{u}_p, \ \mathbf{w}_1, \dots, \mathbf{w}_q $$
是$U + W$的基。于是$\dim (U + W) = k + p + q$，从而公式成立：$(k + p + q) + k = (k + p) + (k + q)$。

这个向量组张成$U + W$。$U + W$中的每个向量都是$\mathbf{u} + \mathbf{w}$，其中$\mathbf{u}$是$\mathbf{z}_i$与$\mathbf{u}_i$的线性组合，$\mathbf{w}$是$\mathbf{z}_i$与$\mathbf{w}_i$的线性组合。

这个列表是线性无关的。设
$$ a_1\mathbf{z}_1 + \dots + a_k\mathbf{z}_k + b_1\mathbf{u}_1 + \dots + b_p\mathbf{u}_p + c_1\mathbf{w}_1 + \dots + c_q\mathbf{w}_q = \mathbf{0} . $$
向量$\mathbf{y} = c_1\mathbf{w}_1 + \dots + c_q\mathbf{w}_q$在$W$中。由该等式，它也等于$-\sum a_i\mathbf{z}_i - \sum b_i\mathbf{u}_i$，而这在$U$中。所以$\mathbf{y}$在$U \cap W$中，且对某些权$d_i$有$\mathbf{y} = d_1\mathbf{z}_1 + \dots + d_k\mathbf{z}_k$。于是$\sum c_i\mathbf{w}_i - \sum d_i\mathbf{z}_i = \mathbf{0}$是$W$的基的组合，所以所有$c_i$和$d_i$都为0。现在等式变为$\sum a_i\mathbf{z}_i + \sum b_i\mathbf{u}_i = \mathbf{0}$，它是$U$的基的组合，所以所有$a_i$和$b_i$都为0。
:::

这个公式很像两个有限集合的并集元素个数公式：$|S \cup T| + |S \cap T| = |S| + |T|$。证明也是同样的计数，只是用基来计数。这种类比在三子空间处失效：三个有限集合的公式没有维数版本（@exr:three-lines）。

由@thm:direct-sum-criterion，该定理给出了用计数判断直和的方法：和$U + W$是直和，当且仅当$\dim (U + W) = \dim U + \dim W$。该定理还给出了交集维数的下界。由于$U + W$在$V$中，由@prop:subspace-dimension得$\dim (U + W) \le \dim V$，因此
$$ \dim (U \cap W) \ge \dim U + \dim W - \dim V . $$ {#eq:intersection-bound}
在$\mathbb{R}^3$中，对两个平面，下界是$2 + 2 - 3 = 1$，所以它们至少交于一条直线。在$\mathbb{R}^3$中，对两条直线，下界是$1 + 1 - 3 < 0$，看不出任何信息。

## 四维中的例子

在$\mathbb{R}^4$中，凭肉眼无法核对答案，只能靠公式来计算。

::: example ex:sum-r4 ($\mathbb{R}^4$的子空间)
1. 在$\mathbb{R}^4$中，两个平面只能交于$\mathbf{0}$。平面$U = \operatorname{span}(\mathbf{e}_1, \mathbf{e}_2)$和$W = \operatorname{span}(\mathbf{e}_3, \mathbf{e}_4)$满足$U \cap W = \{\mathbf{0}\}$，所以$\dim (U + W) = 4$，且$\mathbb{R}^4 = U \oplus W$。
2. 在$\mathbb{R}^4$中，由@eq:intersection-bound，两个3维子空间至少交于一个平面：$3 + 3 - 4 = 2$。取$U$由$x_1 + x_2 + x_3 + x_4 = 0$给出，$W$由$x_1 = x_2$给出。向量$(1, 1, 0, 0)$在$W$中而不在$U$中，所以$U + W$严格大于$U$，再由@prop:subspace-dimension可知它为$\mathbb{R}^4$。因此$\dim (U \cap W) = 3 + 3 - 4 = 2$。直接计算：交集由$x_1 = x_2$和$2x_1 + x_3 + x_4 = 0$给出，其中两个自由变量是$x_1$和$x_3$。
3. 设$U$由$\mathbf{u}_1 = (1, 0, 1, 0)$和$\mathbf{u}_2 = (0, 1, 0, 1)$张成，$W$由$\mathbf{w}_1 = (1, 1, 0, 0)$和$\mathbf{w}_2 = (0, 0, 1, 1)$张成。两者均为平面。向量$(1, 1, 1, 1)$是$\mathbf{u}_1 + \mathbf{u}_2$，也是$\mathbf{w}_1 + \mathbf{w}_2$，因此它位于两者交集中，交集至少是一条直线。下一段内容证明其恰好是这条直线。
:::

对于由生成向量组给出的$\mathbb{R}^m$的子空间，该定理可以变为具体计算。设$A$的列是$U$的基，$B$的列是$W$的基。那么$U + W$是分块矩阵$[\,A \ B\,]$的列空间，所以$\dim (U + W) = \operatorname{rank} [\,A \ B\,]$。$U \cap W$中的向量是$A\mathbf{x} = B\mathbf{y}$，即$[\,A \ B\,]\begin{bmatrix} \mathbf{x} \\ -\mathbf{y} \end{bmatrix} = \mathbf{0}$的解。在例子的第3部分中，
$$ [\,A \ B\,] = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
秩为3，所以$\dim (U + W) = 3$和$\dim (U \cap W) = 2 + 2 - 3 = 1$。交集是通过$(1, 1, 1, 1)$的直线。特解$(-1, -1, 1, 1)$给出$\mathbf{x} = (-1, -1)$和$\mathbf{y} = (-1, -1)$，而$A\mathbf{x} = -(1, 1, 1, 1)$是该直线上的一个点。

这个计算是一个一般事实的实例。当$A$和$B$的列都线性无关时，把$(\mathbf{x}, -\mathbf{y})$映到$A\mathbf{x}$的映射，从$N([\,A \ B\,])$到$U \cap W$，是一个保持加法与数乘的一一对应。所以$\dim (U \cap W) = \dim N([\,A \ B\,])$，而@eq:dim-column-null再次给出此情形下的定理：$\dim (U + W) + \dim (U \cap W) = \operatorname{rank} [\,A \ B\,] + \dim N([\,A \ B\,])$，其中列数为$\dim U + \dim W$。

本书的Lean库以Mathlib的`finrank`形式陈述了@thm:dimension-of-sum，其中`U ⊔ W`表示并集，`U ⊓ W`表示交集，并用`Submodule.finrank_sup_add_finrank_inf_eq`加以证明。@exr:dimension-of-sum-proof要求在Lean中给出文本的证明。

::: lean thm:dimension-of-sum
:::

::: check chk:dimension-of-sum
1. $U$和$W$是$\mathbb{R}^5$的子空间，每个维度都是3。$\dim (U \cap W)$可能是什么？
2. 在$\mathbb{R}^6$中，两个4维子空间能否只交于$\mathbf{0}$？
3. $U$和$W$是$\mathbb{R}^4$的子空间，满足$\dim U = 2$、$\dim W = 3$和$U \cap W = \{\mathbf{0}\}$。这可能吗？
:::
