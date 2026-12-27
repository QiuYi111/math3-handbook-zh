---
title: 多个子空间的直和
---

A1，@sec:subspace-sums将两个子空间$U$和$W$合成一个和空间$U + W$，当其中每个向量以唯一方式分解时，称为直和（@def:direct-sum-two）。检验方法是$U \cap W = \{0\}$（@thm:direct-sum-criterion）。具有三个特征值的算子会将空间分解为三个特征子空间，而若尔丹标准形可能需要更多的块。因此，我们需要有限个子空间的直和。始终设$V$是定义在域$F$上的向量空间。

::: definition def:inv-direct-sum-family (子空间的直和)
设$V_1, \dots, V_k$是$V$的子空间。它们的和$V_1 + \dots + V_k$是所有向量$v_1 + \dots + v_k$构成的集合，其中对每个$j$，$v_j$属于$V_j$。当该和中的每一个向量都能唯一地表示为$v_1 + \dots + v_k$，其中$v_j$属于$V_j$时，称此和为子空间的**直和**。此时我们写作$V_1 \oplus \dots \oplus V_k$，并称$v_j$为向量在$V_j$中的分量。
:::

::: lean def:inv-direct-sum-family
:::

和是子空间：它包含$0 = 0 + \dots + 0$，且这种向量的和与倍数仍具有相同形式。对于$k = 2$，其定义是A1的直和。下一个定理给出了检验和的五种方法。第三种方法是将A1的检验方法逐个应用于一个子空间。

::: theorem thm:inv-direct-sum-many (直和的判定) {lean="none: this library has the tests 1 and 2 for a family and the dimension test only for two subspaces, not the third test"}
设$V_1, \dots, V_k$是$V$的子空间，且设$S = V_1 + \dots + V_k$。下列陈述等价：

1. 和是直和；
2. 若对每个$j$都有$v_j$属于$V_j$，且$v_1 + \dots + v_k = 0$，则$v_j = 0$；
3. $V_j \cap (V_1 + \dots + V_{j-1}) = \{0\}$对于$j = 2, \dots, k$。

当每个$V_j$是有限维时，它们也等价于：

4. $\dim S = \dim V_1 + \dots + \dim V_k$;
5. 如果$\mathcal{B}_j$是$V_j$对于每个$j$的基，那么将$\mathcal{B}_1, \dots, \mathcal{B}_k$首尾相连得到的列表是$S$的基。
:::

::: proof
1推出2：零向量的分解是$0 + \dots + 0$，再由1，它没有其他分解。2推出1：若对每个$j$都有$v_1 + \dots + v_k = w_1 + \dots + w_k$，其中$v_j, w_j$属于$V_j$，则$(v_1 - w_1) + \dots + (v_k - w_k) = 0$，故$v_j = w_j$。

2 推出 3：设$v$属于$V_j$，且$v = v_1 + \dots + v_{j-1}$，其中$v_i$在$V_i$中。于是$v_1 + \dots + v_{j-1} + (-v) + 0 + \dots + 0 = 0$，所以各分量都是$0$，并且$v = 0$。3 推出 2：假设$v_1 + \dots + v_k = 0$，且并非所有$v_j$都是$0$。设$j$是使$v_j \neq 0$成立的最大下标。那么$j \geq 2$，因为当$j = 1$时$v_1 = 0$。向量$v_j = -(v_1 + \dots + v_{j-1})$是$V_j \cap (V_1 + \dots + V_{j-1})$中的非零向量，这与 3 矛盾。

2推出5：合并后的列表生成$S$，因为每个$v_j$都是$\mathcal{B}_j$的线性组合。取合并列表的一个等于$0$的线性组合，令$w_j$为它由$\mathcal{B}_j$中各向量构成的部分。则$w_1 + \dots + w_k = 0$，其中$w_j$属于$V_j$，所以由2，每个$w_j = 0$。列表$\mathcal{B}_j$线性无关，故$w_j$的权重都是$0$。5推出2：若$v_1 + \dots + v_k = 0$，把每个$v_j$用基$\mathcal{B}_j$表示。这是合并列表的一个等于$0$的线性组合，所以它的权重都是$0$，且每个$v_j = 0$。

5 和 4：拼成的列表张成$S$，共有$\dim V_1 + \dots + \dim V_k$个向量。$S$的张成列表是基，当且仅当它的长度等于$\dim S$（A1，@thm:basis-exists和@cor:n-vectors-basis）。所以 5 成立当且仅当 4 成立。
:::

::: example ex:inv-three-lines-direct (空间中的三条直线)
设$V_1$、$V_2$和$V_3$为$\mathbb{R}^3$经过$(1, 0, 0)$、$(1, 1, 0)$和$(1, 1, 1)$的直线。这三个向量是上三角矩阵的列向量，其行列式为$1$，因此它们构成一组基。根据测试5，$\mathbb{R}^3 = V_1 \oplus V_2 \oplus V_3$。将$v = (2, 3, 5)$分解，从下往上求解$a(1, 0, 0) + b(1, 1, 0) + c(1, 1, 1) = v$：$c = 5$，$b = -2$和$a = -1$。各部分分别为$(-1, 0, 0)$、$(-2, -2, 0)$和$(5, 5, 5)$。
:::

::: pitfall pit:inv-pairwise (配对还不够。)
对于多于两个的子空间，即使每一对$i \neq j$都满足$V_i \cap V_j = \{0\}$，和也不一定是直和。在$\mathbb{R}^2$中，三条不同的直线都经过$0$，它们两两只交于$0$，但它们张成的空间是一个平面，维数为$2 < 1 + 1 + 1$（A1，@pit:three-lines）。判定 3 把每个子空间与前面所有子空间的和比较，而不是与每一个单独的子空间比较。
:::

@fig:inv-direct-sum-lines展示了平面中的情况$k = 2$。两条通过$0$的不同直线$U$和$W$产生$\mathbb{R}^2 = U \oplus W$，而向量的分量是平行四边形的边。

::: figure fig:inv-direct-sum-lines {fig=a2-inv-direct-sum-lines width=0.6}
平面是直线$U$和$W$的直和。向量$v = (4, 3)$以唯一方式分解为$u + w$，其中$u = (3, 1)$在$U$上，$w = (1, 2)$在$W$上。
:::

到目前为止，子空间存在于一个空间$V$中。我们也可以从彼此没有共同点的空间出发，构建一个包含每个空间副本的空间。

::: definition def:inv-external-direct-sum (外直和)
设$V_1, \dots, V_k$为$F$上的向量空间。它们的**外直和**$V_1 \oplus \dots \oplus V_k$是形如$(v_1, \dots, v_k)$的列表，其中$v_j$属于$V_j$，其和与倍数按分量逐项进行。
:::

::: lean def:inv-external-direct-sum
:::

每个向量空间的规则逐项成立，因此外部直和是一个向量空间，其零元为 $(0, \dots, 0)$。空间 $F^n$ 是 $n$ 个 $F$ 的外部直和。若 $\mathcal{B}_j$ 是 $V_j$ 的一组基，则由 $\mathcal{B}_j$ 中一个元素和其他所有元素为 $0$ 组成的列表构成一组基。因此，维数为 $\dim V_1 + \dots + \dim V_k$。

::: proposition prop:inv-internal-external (内和与外和)
设$V_1, \dots, V_k$是$V$的子空间。从外部直和到$V$的映射$\sigma(v_1, \dots, v_k) = v_1 + \dots + v_k$是线性的，其像为$V_1 + \dots + V_k$。该映射是一一对应的，当且仅当和$V_1 + \dots + V_k$是直和。
:::

::: proof
这个映射是线性的，因为$V$中的和满足线性性质。它的像集是所有形式为$v_1 + \dots + v_k$的和的集合。它的核是所有满足$v_1 + \dots + v_k = 0$的列表的集合。一个线性映射是一对一的，当且仅当它的核是$\{0\}$；而核是$\{0\}$，当且仅当检验2成立。
:::

::: lean prop:inv-internal-external
:::

所以，子空间的直和通过映射$\sigma$与外部直和同构。这就是两者使用同一符号$\oplus$的原因。在本书余下部分，由上下文说明我们指的是哪一种。

::: example ex:inv-eigenspace-sum (特征空间)
设$T$是有限维空间$V$上的一个算子，具有互异的特征值$\lambda_1, \dots, \lambda_k$和对应的特征子空间$E_1, \dots, E_k$。将各个特征子空间的基依次连接起来，所得向量组线性无关（A1，@prop:eig-union-independent；该证明对任意域成立）。由测试5可知，和$E_1 + \dots + E_k$是直和。A1，@thm:diagonalizable-criterion指出，$T$可对角化当且仅当$\dim E_1 + \dots + \dim E_k = \dim V$。由测试4可知，这意味着
$$ V = E_1 \oplus E_2 \oplus \dots \oplus E_k . $$
:::

::: check chk:inv-direct-sums
$\mathbb{R}^3$是经过$(1, 0, 0)$、$(0, 1, 0)$和$(1, 1, 0)$的直线的直和吗？@thm:inv-direct-sum-many中的哪个判定不成立？
:::
