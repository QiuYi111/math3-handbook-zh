---
title: 自由阿贝尔群
---

向量$e_1 = (1, 0)$和$e_2 = (0, 1)$生成$\mathbb{Z}^2$，而且还不止如此：$\mathbb{Z}^2$的每个元素都恰好以一种方式写成组合$x e_1 + y e_2$。向量$u = (2, 1)$和$v = (3, 2)$也是如此。要表示$(x, y) = a u + b v$，我们解$2a + 3b = x$和$a + 2b = y$，得到
$$ a = 2x - 3y, \qquad b = 2y - x , $$
对于任意整数$x$和$y$，它们都是整数。向量$(2, 1)$和$(1, 3)$不能生成$\mathbb{Z}^2$。同样的计算得到$a = (3x - y)/5$和$b = (2y - x)/5$，当$(x, y) = (1, 0)$时它们不是整数。@fig:fab-lattice-bases展示了三组向量对。能生成$\mathbb{Z}^2$的一对向量，它们张成的平行四边形面积为1，且不包含网格中的其他点。$(2, 1)$和$(1, 3)$张成的平行四边形面积为5，内部还有四个点。

::: figure fig:fab-lattice-bases {fig=a3-fab-lattice-bases width=1.0}
$\mathbb{Z}^2$中的三对向量及它们张成的平行四边形。（a）标准基。（b）向量$(2, 1)$和$(3, 2)$构成$\mathbb{Z}^2$的另一组基；它们的平行四边形面积为1。（c）向量$(2, 1)$和$(1, 3)$张成指数为5的子格；它们平行四边形内部的四个点不是这两个向量的整数组合。
:::

## 基

::: definition def:fab-free-abelian (自由阿贝尔群)
阿贝尔群$F$的一个*基*是$F$中元素的一个列表$f_1, \dots, f_n$，使得$F$的每个元素都恰好以一种方式写成组合$a_1 f_1 + \dots + a_n f_n$，其中$a_i$是整数。**自由阿贝尔群**是有有限基的阿贝尔群。平凡群也算作自由的，它的基是空列表。
:::

列表$f_1, \dots, f_n$是$F$的基，当且仅当映射$\mathbb{Z}^n \to F$，$(a_1, \dots, a_n) \mapsto a_1 f_1 + \dots + a_n f_n$，是同构。若$f_i$生成$F$，则该映射是满射；若唯一等于$0$的组合中所有$a_i = 0$都成立，则该映射是单射。所以，有$n$个基元素的自由阿贝尔群同构于$\mathbb{Z}^n$。这相当于向量空间的基（@def:basis），只是把域中的标量换成了整数。

这个类比有局限。自由阿贝尔群是无挠的，因为若$n f = 0$且$n \neq 0$，则$f$的每个系数都是$0$。所以$\mathbb{Z}/2$不是自由的：它的生成元$1$满足$2 \cdot 1 = 0$。在向量空间中，每个线性无关的列表都能扩充成基，但$2 \in \mathbb{Z}$线性无关，却不能作为$\mathbb{Z}$的基的一部分，因为$\mathbb{Z}$的基只有$1$和$-1$。

## 换基

把$\mathbb{Z}^n$中的向量$f_1, \dots, f_n$写成$n \times n$矩阵$B$的各行。组合$a_1 f_1 + \dots + a_n f_n$是行向量$aB$，其中$a = (a_1, \dots, a_n)$。

::: proposition prop:fab-unimodular ($\mathbb{Z}^n$的基)
$n \times n$整数矩阵$B$的各行构成$\mathbb{Z}^n$的基，当且仅当$\det B = \pm 1$。
:::

::: proof
假设行向量构成一组基。每个$e_i$都是行向量的整数线性组合，因此存在一个整数矩阵$C$，满足$CB = I$。由乘积法则（@thm:det-product）可知，$\det C \cdot \det B = 1$。两个因子均为整数，所以$\det B = \pm 1$。

反过来，假设$\det B = \pm 1$。由@prop:adjugate，$B^{-1} = (\det B)^{-1} \operatorname{adj} B = \pm \operatorname{adj} B$。伴随矩阵由$B$的余子式构成，它们都是整数。所以$C = B^{-1}$是整数矩阵。每个$x \in \mathbb{Z}^n$都等于$x = (xC) B$，即用系数$xC$把各行作整数组合。这个组合是唯一的，因为$aB = a'B$两边乘以$C$后得到$a = a'$。
:::

行列式为$\pm 1$的整数方阵叫*幺模矩阵*。这些矩阵在乘法下构成群$\mathrm{GL}_n(\mathbb{Z})$，因为幺模矩阵的逆仍是行列式为$\pm 1$的整数矩阵。对于$u = (2, 1)$和$v = (3, 2)$，行列式为$2 \cdot 2 - 1 \cdot 3 = 1$，本节开头关于$a$和$b$的公式就是逆矩阵。对于$(2, 1)$和$(1, 3)$，行列式为$5$。

## 秩

群$\mathbb{Z}^2$有由两个元素组成的基，看起来它所有的基都有两个元素。对向量空间，这是维数不变性。在$\mathbb{Z}$上，我们把它归为计数。

::: theorem thm:fab-rank-invariant (秩的定义是明确的)
若$\mathbb{Z}^m \cong \mathbb{Z}^n$，则$m = n$。因此，任何自由阿贝尔群的两个基都具有相同数量的元素。
:::

::: proof
设$\varphi \colon \mathbb{Z}^m \to \mathbb{Z}^n$是同构。它把$2\mathbb{Z}^m$，即所有双倍数$2x$构成的集合，满射到$2\mathbb{Z}^n$，因为$\varphi(2x) = 2\varphi(x)$且$\varphi$是满射。所以$\varphi$诱导出同构
$$ \mathbb{Z}^m / 2\mathbb{Z}^m \to \mathbb{Z}^n / 2\mathbb{Z}^n . $$
$\mathbb{Z}^m$中的向量属于$2\mathbb{Z}^m$，当且仅当它的坐标全是偶数。所以两个向量在同一个陪集中，当且仅当它们的坐标模2同余，商群有$2^m$个元素。同样，第二个商群有$2^n$个元素。因此$2^m = 2^n$和$m = n$。
:::

::: definition def:fab-rank (秩)
自由阿贝尔群$F$的**秩**是$F$的一组基的元素个数。由@thm:fab-rank-invariant，它与基的选取无关。
:::

## 自由群的子群

在维数为$n$的向量空间中，每个子空间的维数至多为$n$。对$\mathbb{Z}^n$的子群也一样，但证明不同，因为这里不能做除法。

::: theorem thm:fab-subgroup-free ($\mathbb{Z}^n$的子群)
$\mathbb{Z}^n$的每个子群$H$都是自由的，秩至多为$n$。
:::

::: proof
我们对 $n$ 进行归纳。对于 $n = 0$，群 $\mathbb{Z}^0$ 是平凡群，$H$ 也是平凡群。

设$n \geq 1$，设$\pi \colon \mathbb{Z}^n \to \mathbb{Z}$把向量映到它的最后一个坐标。像$\pi(H)$是$\mathbb{Z}$的子群，所以由@thm:cos-subgroups-of-z，对某个整数$d \geq 0$有$\pi(H) = d\mathbb{Z}$。核$H' = \{ h \in H : \pi(h) = 0 \}$是$\mathbb{Z}^{n-1}$的一个复制$\mathbb{Z}^{n-1} \times \{0\}$的子群。由归纳假设，$H'$有基$h_1, \dots, h_k$，满足$k \leq n - 1$。

若$d = 0$，则$H = H'$成立，得证。否则选取$h \in H$满足$\pi(h) = d$。我们证明$h_1, \dots, h_k, h$是$H$的一个基。设$x \in H$。则$\pi(x) = cd$对某个整数$c$成立，所以$x - ch$在$H$中，且最后一个坐标为$0$。因此$x - ch \in H'$，且$x - ch = a_1 h_1 + \dots + a_k h_k$。这可将$x$表示为一个线性组合。对于唯一性，假设$a_1 h_1 + \dots + a_k h_k + ch = 0$。应用$\pi$：$cd = 0$，故$c = 0$。于是$a_1 = \dots = a_k = 0$，因为$h_i$构成$H'$的一个基。所以$H$是秩为$k + 1 \leq n$的自由模。
:::

这个证明是将矩阵化为阶梯形的一种证明方式。在它所构建的基中，每个向量的最后一个非零项都比前一个向量更靠右。有两点需要注意。秩为$n$的子群不一定就是整个$\mathbb{Z}^n$；子群$2\mathbb{Z}$是$\mathbb{Z}$的秩为1的子群。一个$H$的基不一定能扩充成$\mathbb{Z}^n$的基。@sec:fab-structure找到$\mathbb{Z}^n$的一个基和$H$的一个基，这两个基可以相互配合。

::: corollary cor:fab-subgroup-fg (子群是有限生成的)
每一个有限生成阿贝尔群的子群都是有限生成的。
:::

::: proof
设$G$由$n$个元素生成，设$\varphi \colon \mathbb{Z}^n \to G$是@prop:fab-quotient-of-zn的映射，且设$H \leq G$。原像$\varphi^{-1}(H)$是$\mathbb{Z}^n$的一个子群，因此由@thm:fab-subgroup-free可知它有有限基。基向量的像生成$\varphi(\varphi^{-1}(H)) = H$，因为$\varphi$是满射。
:::

::: check chk:fab-free
1. $\begin{pmatrix} 3 & 5 \\ 4 & 7 \end{pmatrix}$的各行构成$\mathbb{Z}^2$的一个基吗？把$(1, 0)$写成它们的线性组合。
2. 证明$\mathbb{Z}/3$没有基。
3. 设 $H = \{(x, y) \in \mathbb{Z}^2 : x + y \text{ is even}\}$。仿照证明 @thm:fab-subgroup-free来找出 $H$的一个基。
:::
