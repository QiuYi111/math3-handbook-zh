---
title: 同构
---

多项式$3 - x + 2x^2$与向量$(3, -1, 2)$是不同的对象。但每个在$\mathcal{P}_2$中关于和与倍数的运算，在$\mathbb{R}^3$中都有对应的运算，只是作用于系数上。第五章利用这一点来检验多项式是否线性无关，通过消元法实现。本节命名这种对应关系，并证明对于任意两个同维数的空间，这种对应关系都存在。

::: definition def:isomorphism (同构)
**同构**是既单射又满射的线性映射$T \colon V \to W$。如果存在从$V$到$W$的同构，就称两个向量空间$V$和$W$同构，并记作$V \cong W$。
:::

同构将$V$中的每一个向量恰好对应到$W$中的一个向量，并且保持向量和与数乘运算。因此，这两个空间具有相同的结构：$V$中关于和与数乘的每一个陈述，在$W$中对应的配对向量上都成立。这个词源自希腊语“相等形状”。

双射有一个逆映射$T^{-1} \colon W \to V$，可以把它的作用撤销，满足$T^{-1}(T\mathbf{v}) = \mathbf{v}$和$T(T^{-1}\mathbf{w}) = \mathbf{w}$。同构的逆映射仍是线性的，所以这种对应是双向的。

::: proposition prop:inverse-linear (逆是线性的)
如果$T \colon V \to W$是同构，则其逆$T^{-1} \colon W \to V$是线性的，且也是同构。因此$S = T^{-1}$是定义在$V$上满足$S \circ T = I$、在$W$上满足$T \circ S = I$的线性映射。
:::

::: proof
设$\mathbf{w}_1$、$\mathbf{w}_2$属于$W$，定义$\mathbf{v}_i = T^{-1}\mathbf{w}_i$。则$T(\mathbf{v}_1 + \mathbf{v}_2) = \mathbf{w}_1 + \mathbf{w}_2$由$T$的线性性质得出。因此$\mathbf{v}_1 + \mathbf{v}_2$是将$T$映射到$\mathbf{w}_1 + \mathbf{w}_2$的向量，即$T^{-1}(\mathbf{w}_1 + \mathbf{w}_2) = T^{-1}\mathbf{w}_1 + T^{-1}\mathbf{w}_2$。同样地，$T(c\mathbf{v}_1) = c\mathbf{w}_1$给出$T^{-1}(c\mathbf{w}_1) = c\,T^{-1}\mathbf{w}_1$。双射的逆仍是双射，所以$T^{-1}$是同构。
:::

::: example ex:isomorphisms (同构)
1. 设$\mathcal{B}$是$V$的一个基，包含$n$个向量。坐标映射$\mathbf{v} \mapsto [\mathbf{v}]_{\mathcal{B}}$把$V$映到$\mathbb{R}^n$，它是线性的；由@prop:coordinates-linear可知它是双射，所以它是同构。它的逆映射把$(c_1, \dots, c_n)$映到$c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$。
2. 系数映射$a_0 + a_1x + \dots + a_nx^n \mapsto (a_0, a_1, \dots, a_n)$说明$\mathcal{P}_n \cong \mathbb{R}^{n+1}$。把矩阵的元素一行接一行地写成一列，说明$\mathbb{R}^{m \times n} \cong \mathbb{R}^{mn}$。
3. 平面$x + y + z = 0$在$\mathbb{R}^3$中与$\mathbb{R}^2$同构：映射$(s, t) \mapsto (s, t, -s - t)$是线性的、单射的，并且到达平面中的每一个点。
4. 每个可逆的$n \times n$矩阵$A$都给出$\mathbb{R}^n$到自身的一个同构，其逆映射为$A^{-1}$。
:::

同构保持一切只由向量加法与数乘表达的性质。它把线性无关的向量组映成线性无关的向量组，把生成集映成生成集，把基映成基。它把每个子空间映成维数相同的子空间。证明见@exr:isomorphism-basis。这就是坐标映射能把关于$V$的问题变成关于$\mathbb{R}^n$的问题、而答案不变的原因。

## 按维度分类

两个空间何时同构？对于有限维空间，一个数值即可决定。

::: theorem thm:isomorphic-iff-dimension (同构空间)
两个有限维向量空间$V$和$W$同构，当且仅当$\dim V = \dim W$。
:::

::: proof
设$T \colon V \to W$是同构。它的核是$\{\mathbf{0}\}$，像是$W$，所以由@eq:rank-nullity-maps得到$\dim V = 0 + \dim W$。反过来，设$\dim V = \dim W = n$，其中$\mathbf{v}_1, \dots, \mathbf{v}_n$是$V$的基，$\mathbf{w}_1, \dots, \mathbf{w}_n$是$W$的基。由@prop:map-from-basis可知，存在线性映射$T$满足$T\mathbf{v}_i = \mathbf{w}_i$。它的像是一个包含所有$\mathbf{w}_i$的子空间，所以是$W$。因此$T$是满射；再由@cor:injective-iff-surjective可知它是单射。
:::

因此，就同构而言，每个有限维数$n$都恰好对应一个实向量空间，$\mathbb{R}^n$是它的一个模型。空间$\mathcal{P}_5$、$\mathbb{R}^{2 \times 3}$和$\mathbb{R}^6$是同一个空间的三种表现。这就是第二章和第三章的矩阵计算适用于所有有限维空间的原因。

证明的同构依赖于两个基的选择。通常没有最佳选择，不同的选择会得到不同的同构。一个维数为$n$的空间$V$不等于$\mathbb{R}^n$：只有在选定一个基之后，它才成为$\mathbb{R}^n$。

::: pitfall pit:isomorphic-not-equal
同构空间不是同一个空间。平面$z = 0$在$\mathbb{R}^3$中与$\mathbb{R}^2$同构，但其向量有三个分量，它并非$\mathbb{R}^2$。此外，$\mathbb{R}^2$不是$\mathbb{R}^3$的子空间，尽管$\mathbb{R}^3$有许多与之同构的子空间。
:::

::: pitfall pit:bijection-not-isomorphism
双射只有当它是线性的时，才是同构。映射$x \mapsto x^3$把$\mathbb{R}$映到自身，它是双射，但不是线性的，所以不是同构。本节的定理对它不适用。
:::

在无限维时，一个空间可以与自身的真子空间同构。在所有序列构成的空间上，右移算子$R$是单射，所以它把该空间同构到它的像，即以0开头的序列。由@prop:subspace-dimension可知，任何有限维空间都不具有这一性质。

## 可逆矩阵定理

一个$n \times n$矩阵$A$给出$\mathbb{R}^n$上的一个算子。它是同构，当且仅当这个映射有逆映射；而由@prop:inverse-linear可知逆映射是线性的，并由@thm:matrix-of-map可知它有矩阵。所以$A$可逆，当且仅当它的映射是同构。本章和第五章的结果给出了这一性质的许多其他形式。我们把它们归纳成一个定理，该定理推广了第三章的@thm:invertible-elementary。

::: theorem thm:invertible-matrix (可逆矩阵定理)
对于一个$n \times n$矩阵$A$，这些陈述是等价的：

1. $A$可逆；
2. 方程组$A\mathbf{x} = \mathbf{0}$只有解$\mathbf{x} = \mathbf{0}$；
3. $A$的列向量线性无关；
4. $A$的列向量张成$\mathbb{R}^n$；
5. $A$的秩是$n$；
6. $A$的简化阶梯形是$I$；
7. $A$是初等矩阵的乘积。
:::

::: proof
由@thm:invertible-elementary可知，陈述1、2、6和7等价。陈述2说明，只有系数全满足$x_j = 0$的组合$x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n$才能使列向量的组合等于$\mathbf{0}$，这就是陈述3。陈述2还说明，$A$的映射的核是$\{\mathbf{0}\}$，即该映射是单射。陈述4说明列空间是$\mathbb{R}^n$，即该映射是满射。由@cor:injective-iff-surjective可知，这两者等价。最后，秩是列空间的维数；由@prop:subspace-dimension可知，$\mathbb{R}^n$的一个子空间的维数等于$n$，当且仅当它就是$\mathbb{R}^n$。因此，陈述4和5等价。
:::

要证明一个矩阵可逆，只需验证七条陈述中的任意一条，其余陈述随之成立。后续章节会增加更多陈述。第七章加入陈述$\det A \neq 0$，第八章加入“0不是$A$的特征值”这一陈述。$A$的行也可以加入该列表，因为$A$可逆当且仅当$A^{\mathsf T}$可逆：$A$的行线性无关，且张成$\mathbb{R}^n$。

::: example ex:invertible-matrix (使用该定理)
列$(1, 2, 3)$、$(0, 1, 4)$和$(5, 6, 0)$张成$\mathbb{R}^3$，当且仅当它们线性无关。对由这些列构成的矩阵进行消元，得到三个主元，所以秩是3；由@thm:invertible-matrix可知，这些列是$\mathbb{R}^3$的一个基。我们不需要单独证明它们张成$\mathbb{R}^3$。
:::

在本书的Lean库中，可逆矩阵定理是以Mathlib的`TFAE`形式呈现的一个命题，即七个命题彼此等价。其证明使用了已证明的第三章四个命题，以及Mathlib关于矩阵秩和列的结果。

::: lean thm:invertible-matrix
:::

::: check chk:isomorphisms
1. 下列哪些空间是同构的：$\mathbb{R}^6$，$\mathcal{P}_5$，$\mathcal{P}_6$，$\mathbb{R}^{2 \times 3}$，$\mathbb{R}^{3 \times 3}$？
2. 证明$(x, y) \mapsto (x + y,\ x - y)$是$\mathbb{R}^2$的同构，并求其逆映射。
3. $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$的列张成$\mathbb{R}^2$吗？用@thm:invertible-matrix判断。
:::
