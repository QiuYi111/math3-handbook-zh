---
title: 正交补
---

过原点的平面$\mathbb{R}^3$有法向量$\mathbf{n}$，该平面是所有与$\mathbf{n}$正交的向量组成的集合。反过来看：与该平面中每个向量都正交的所有向量构成一条过$\mathbf{n}$的直线。这条直线与平面只在$\mathbf{0}$处相交，两者合起来是整个空间：每个向量都是直线上的一个向量与平面上的一个向量之和。本节把“直线与法平面”这对结构推广到每个有限维内积空间的每个子空间。对于矩阵，这对结构给出第五章在@fig:four-subspaces中画出的四个子空间之间的正交性。

## 定义

::: definition def:orthogonal-complement (正交补)
设$W$是内积空间$V$的子空间。$W$的**正交补**是集合
$$ W^{\perp} = \{ \mathbf{v} \in V : \langle \mathbf{v}, \mathbf{w} \rangle = 0 \text{ for every } \mathbf{w} \in W \} . $$
:::

符号$W^{\perp}$读作“W 的正交补”。向量$\mathbf{v}$与$W$正交，是指它与$W$中每个向量都正交，所以$W^{\perp}$是与$W$正交的全体向量。

::: proposition prop:orth-complement-subspace (正交补是子空间)
设$W$是内积空间$V$的一个子空间。

1. $W^{\perp}$是$V$的子空间，且$W \cap W^{\perp} = \{\mathbf{0}\}$。
2. 若$W = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$，则向量$\mathbf{v}$属于$W^{\perp}$当且仅当对所有$i = 1, \dots, k$，$\langle \mathbf{v}, \mathbf{w}_i \rangle = 0$。
3. 若$U \subseteq W$，则$W^{\perp} \subseteq U^{\perp}$。另外$\{\mathbf{0}\}^{\perp} = V$，$V^{\perp} = \{\mathbf{0}\}$。
:::

::: proof
1. 对每个$\mathbf{w}$，$\langle \mathbf{0}, \mathbf{w} \rangle = 0$，所以$\mathbf{0} \in W^{\perp}$。若$\mathbf{u}$和$\mathbf{v}$都在$W^{\perp}$中，且$c$是一个数，则对$W$中的每个$\mathbf{w}$，$\langle \mathbf{u} + c\mathbf{v}, \mathbf{w} \rangle = \langle \mathbf{u}, \mathbf{w} \rangle + c\langle \mathbf{v}, \mathbf{w} \rangle = 0$。若$\mathbf{v}$既在$W$中又在$W^{\perp}$中，它就与自身正交，所以$\langle \mathbf{v}, \mathbf{v} \rangle = 0$；由正定性，$\mathbf{v} = \mathbf{0}$。
2. 如果$\mathbf{v}$与每一个$\mathbf{w}_i$和$\mathbf{w} = c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k$都正交，则$\langle \mathbf{v}, \mathbf{w} \rangle = c_1\langle \mathbf{v}, \mathbf{w}_1 \rangle + \dots + c_k\langle \mathbf{v}, \mathbf{w}_k \rangle = 0$。其逆命题成立，因为每一个$\mathbf{w}_i$都在$W$中。
3. 一个向量如果与$W$中每个向量都正交，那么它也与较小集合$U$中每个向量都正交。每个向量都与$\mathbf{0}$正交。$V^{\perp}$中的向量既在$V$中又在$V^{\perp}$中，所以由第1部分，它是$\mathbf{0}$。
:::

第2部分把$W^{\perp}$的计算变成有限个方程：只需对一组生成向量检验，而不必对$W$中无限多个向量逐个检验。

::: example ex:orth-complements (正交补)
1. 在$\mathbb{R}^3$中，设$L$是过$\mathbf{n} = (1, 2, 2)$的直线。那么由第2部分，$L^{\perp}$是平面$x + 2y + 2z = 0$。@fig:complement-line-plane展示了这对子空间。
2. 在$\mathbb{R}^2$中，$x$轴的正交补是$y$轴。
3. 设$V$为在$\langle p, q \rangle = \int_0^1 p q \, dx$上次数不超过1的多项式，设$W$为常数。多项式$a + bx$属于$W^{\perp}$当且仅当$\langle a + bx, 1 \rangle = a + b/2 = 0$。所以$W^{\perp}$是由$x - \tfrac12$张成的直线，即@fig:function-angle图(b)中的函数。
:::

::: figure fig:complement-line-plane {fig=a1-complement-line-plane width=0.6}
过$\mathbf{n} = (1, 2, 2)$的直线$L$及其正交补$L^{\perp}$，即平面$x + 2y + 2z = 0$。向量$(3, 3, 0)$分解为$(1, 2, 2) + (2, 1, -2)$，两部分各在一方。
:::

## 再谈四个子空间

向量$\mathbf{x}$属于零空间$N(A)$当且仅当$A\mathbf{x} = \mathbf{0}$。逐行来看，这说明$\mathbf{x}$与$A$的每一行都正交。这些行张成行空间$C(A^{\mathsf T})$，所以@prop:orth-complement-subspace的第2部分给出下一定理的一半。

::: proposition prop:fundamental-orthogonality (四个子空间的正交性)
对于每个$m \times n$矩阵$A$，
$$ N(A) = C(A^{\mathsf T})^{\perp} \quad\text{in } \mathbb{R}^n, \qquad N(A^{\mathsf T}) = C(A)^{\perp} \quad\text{in } \mathbb{R}^m . $$ {#eq:orth-four-subspaces}
:::

::: proof
$A\mathbf{x}$的$i$元是$A$的第$i$行与$\mathbf{x}$的点积。所以逐行来看，$A\mathbf{x} = \mathbf{0}$当且仅当$\mathbf{x}$与每一行都正交，再由@prop:orth-complement-subspace的第2部分，当且仅当$\mathbf{x}$属于$C(A^{\mathsf T})^{\perp}$。把$A$换成$A^{\mathsf T}$：$A^{\mathsf T}$的行是$A$的列，因此$N(A^{\mathsf T}) = C(A)^{\perp}$。
:::

@fig:row-null-orthogonal展示了一个$2 \times 3$矩阵的前一半。后一半是“左零空间”这一名称的由来：向量$\mathbf{y}$若满足$\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$，就与每一列都正交。对图中的矩阵，$\operatorname{rank} A = 2$，所以由@eq:dim-column-null，$\dim N(A) = 3 - 2 = 1$，且$1 + 2 = 3$。这个计数不是偶然。

::: figure fig:row-null-orthogonal {fig=a1-row-null-orthogonal width=0.6}
对于行向量为$(1, 0, -1)$和$(1, 1, 1)$的$A$，行空间$C(A^{\mathsf T})$是$\mathbb{R}^3$中的平面，零空间$N(A)$是过$(1, -2, 1)$的直线。这条直线与平面垂直。
:::

## $\mathbb{R}^n$中的正交补

::: theorem thm:complement (正交补集)
设$W$是$\mathbb{R}^n$的子空间，内积取点积。则
$$ \mathbb{R}^n = W \oplus W^{\perp}, \qquad \dim W + \dim W^{\perp} = n, \qquad (W^{\perp})^{\perp} = W . $$ {#eq:orth-complement}
:::

::: proof
设$k = \dim W$，并设$\mathbf{w}_1, \dots, \mathbf{w}_k$是$W$的基；若$k = 0$，则$W^{\perp} = \mathbb{R}^n$，且三个命题都成立。设$A$是$k \times n$矩阵，其行向量为$\mathbf{w}_1^{\mathsf T}, \dots, \mathbf{w}_k^{\mathsf T}$。则$C(A^{\mathsf T}) = W$，且由@prop:fundamental-orthogonality，$W^{\perp} = N(A)$。这些行向量线性无关，所以由@thm:row-rank-column-rank，$\operatorname{rank} A = \dim C(A^{\mathsf T}) = k$。由@eq:dim-column-null，
$$ \dim W^{\perp} = \dim N(A) = n - \operatorname{rank} A = n - k . $$
和$W + W^{\perp}$是直和，由@thm:direct-sum-criterion可知，因为$W \cap W^{\perp} = \{\mathbf{0}\}$。由@thm:dimension-of-sum，$\dim(W + W^{\perp}) = \dim W + \dim W^{\perp} - \dim(W \cap W^{\perp}) = k + (n - k) - 0 = n$；再由@prop:subspace-dimension，$W + W^{\perp} = \mathbb{R}^n$。

关于最后一个结论：$W$中每个$\mathbf{w}$都与$W^{\perp}$中每个向量正交，所以$W \subseteq (W^{\perp})^{\perp}$。对$W^{\perp}$应用第二个结论，得到$\dim (W^{\perp})^{\perp} = n - (n - k) = k = \dim W$。由@prop:subspace-dimension，维数相同的$(W^{\perp})^{\perp}$的子空间就是它本身。
:::

::: lean thm:complement
:::

证明利用$\mathbb{R}^n$上的点积，把$W^{\perp}$转化为零空间。@sec:gram-schmidt中的@cor:orth-complement-any在每个有限维内积空间中证明了同样的三个命题，只是用正交归一基代替矩阵。在无限维空间中，第三个命题可能不成立；A2就是这样的例子。

在$W = C(A^{\mathsf T})$下，定理说明$N(A)$和$C(A^{\mathsf T})$把$\mathbb{R}^n$分解，并且行空间是零空间的正交补：$C(A^{\mathsf T}) = N(A)^{\perp}$。每个$\mathbb{R}^n$中的$\mathbf{x}$都等于$\mathbf{x}_r + \mathbf{x}_n$，其中$\mathbf{x}_r$在行空间中，$\mathbf{x}_n$在零空间中，并且$A\mathbf{x} = A\mathbf{x}_r$。同样地，$\mathbb{R}^m = C(A) \oplus N(A^{\mathsf T})$。这正是第5章的承诺，而@fig:four-subspaces的图现在有了直角。

::: example ex:orth-complement-r4 ($\mathbb{R}^4$中的一个补空间)
设$W$是$\mathbf{w}_1 = (1, 1, 0, 0)$和$\mathbf{w}_2 = (0, 1, 1, 1)$在$\mathbb{R}^4$中张成的子空间。求$W^{\perp}$的一组基。

当且仅当$x_1 + x_2 = 0$且$x_2 + x_3 + x_4 = 0$成立时，向量$\mathbf{x}$属于$W^{\perp}$。这正是$A\mathbf{x} = \mathbf{0}$，系数为$\mathbf{w}_1$和$\mathbf{w}_2$。矩阵已经处于阶梯形，主元在第1列和第2列，自由变量是$x_3$和$x_4$。特解为
$$ \mathbf{s}_1 = (1, -1, 1, 0) \quad (x_3 = 1, x_4 = 0), \qquad \mathbf{s}_2 = (1, -1, 0, 1) \quad (x_3 = 0, x_4 = 1) . $$
所以$\dim W^{\perp} = 2 = 4 - \dim W$，正如@thm:complement所说。验证：$\mathbf{s}_1 \cdot \mathbf{w}_1 = 0$、$\mathbf{s}_1 \cdot \mathbf{w}_2 = -1 + 1 = 0$、$\mathbf{s}_2 \cdot \mathbf{w}_1 = 0$和$\mathbf{s}_2 \cdot \mathbf{w}_2 = -1 + 1 = 0$。基$\mathbf{s}_1, \mathbf{s}_2$不正交，因为$\mathbf{s}_1 \cdot \mathbf{s}_2 = 2$。基$\mathbf{s}_1$、$\mathbf{s}_2 - \mathbf{s}_1 = (0, 0, -1, 1)$正交；@sec:gram-schmidt把这一步变成了一种方法。
:::

::: pitfall pit:orth-perpendicular-planes
两个子空间在平常意义下可以“垂直”，却不是正交补，甚至不是正交的。$\mathbb{R}^3$中的平面$z = 0$和平面$x = 0$成直角相交，但两者都包含$\mathbf{e}_2 = (0, 1, 0)$，而它不与自己正交。平面$z = 0$的正交补是$z$轴所在的直线，并且$2 + 1 = 3$。$\mathbb{R}^n$中满足$U \subseteq W^{\perp}$的两个子空间$U$和$W$有$\dim U + \dim W \le n$，所以$\mathbb{R}^3$中的两个平面永远不可能正交。
:::

::: check chk:complements
1. 求$\mathbb{R}^3$中由$(1, 0, 1)$和$(0, 1, 1)$张成的平面$W$的$W^{\perp}$。
2. 一个$3 \times 5$矩阵$A$的秩为2。$C(A^{\mathsf T})^{\perp}$和$C(A)^{\perp}$的维数分别是多少？
3. 在$\mathbb{R}^3$中，经过$(1, 1, 1)$的直线是经过$(1, -1, 0)$的直线的正交补吗？
:::
