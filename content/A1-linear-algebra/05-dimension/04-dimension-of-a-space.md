---
title: 维数
---

一个空间有许多基。平面$\mathbb{R}^2$有基$\mathbf{e}_1, \mathbf{e}_2$和基$(1, 2), (3, 4)$，以及无穷多个其他基。它们都包含两个向量。交换引理表明，在每一个有限维空间中都是如此，因此基中的向量个数是空间的一个性质。

::: theorem thm:dimension-well-defined (所有基的长度相同)
设$\mathbf{u}_1, \dots, \mathbf{u}_m$和$\mathbf{w}_1, \dots, \mathbf{w}_n$是向量空间$V$的两个基。则$m = n$。
:::

::: proof
$\mathbf{u}_i$是独立的，且它们位于$\mathbf{w}_j$的张成空间中，该张成空间是$V$。因此，由@thm:exchange得$m \le n$。将两个基的作用互换，同样可得$n \le m$。
:::

::: definition def:dimension (维度)
有限维向量空间$V$的**维数**是$V$的一个基所含向量的个数。记作$\dim V$。
:::

由@thm:basis-exists可知，每一个有限维空间都有一个基，且由@thm:dimension-well-defined可知，其所有基所含向量的个数相同。零空间的基为空集，所以$\dim \{\mathbf{0}\} = 0$。

::: example ex:dimensions (已知空间的维数)
1. $\dim \mathbb{R}^n = n$，这是由标准基得出的。在任意域上，$\dim \mathbb{F}^n = n$。
2. $\dim \mathcal{P}_n = n + 1$，这是由基$1, x, \dots, x^n$得出的。计数中包含常数多项式1。
3. $\dim \mathbb{R}^{m \times n} = mn$，这是由@ex:bases中的基$E_{ij}$得出的。
4. 平面$x + y + z = 0$的维数是2，每条通过$\mathbf{0}$的直线的维数是1。
5. 汉明码@sec:other-fields是$\mathbb{F}_2^7$的一个4维子空间。它的4个特解构成一组基，它们的$2^4 = 16$种组合构成16个码字。
:::

最后一个例子说明了有限域上维数的用途。一个维数为$d$的$\mathbb{F}_2^n$的子空间恰好有$2^d$个向量，因为由@prop:unique-combination，每个向量都是$d$个基向量的一种组合，且每个系数为0或1。

## 维度与秩

@sec:bases找到了矩阵的零空间和列空间的基：零空间的特解，以及列空间的主元列。特解有$n - r$个，主元列有$r$个，其中$r = \operatorname{rank} A$。所以，对于一个$m \times n$矩阵
$$ \dim C(A) = \operatorname{rank} A , \qquad \dim N(A) = n - \operatorname{rank} A . $$ {#eq:dim-column-null}
@thm:rank-nullity现在变为$\dim C(A) + \dim N(A) = n$。这个形式只用到两个空间：$C(A)$和$N(A)$。第二章数了主元，而这个数目可能取决于行变换的顺序；@thm:rref-unique表明它并不取决于顺序。维数给出了第二个理由，因为$\dim C(A)$只取决于列。

## 子空间

子空间不能比包含它的空间更大。下一个命题把这一点说清楚。

::: proposition prop:subspace-dimension (子空间的维数)
设$W$是有限维空间$V$的子空间。那么$W$也是有限维的，并且$\dim W \le \dim V$。若$\dim W = \dim V$，则$W = V$。
:::

::: proof
@sec:bases表明$W$是有限维的。$W$的基是$V$中一个线性无关的列表，所以由@thm:basis-exists，它可以扩充为$V$的基。因此$\dim W \le \dim V$。若$\dim W = \dim V$，则扩充时不会添加向量，所以$W$的基张成$V$，从而$W = V$。
:::

@rem:subspaces-of-r3列出了我们所知道的$\mathbb{R}^3$的子空间：$\{\mathbf{0}\}$、过$\mathbf{0}$的直线和平面，以及$\mathbb{R}^3$。现在我们知道，没有别的了。$\mathbb{R}^3$的子空间的维数可以是0、1、2或3。1维子空间是一个非零向量的张成，即一条直线。2维子空间是两个线性无关向量的张成，即一个平面。3维子空间由@prop:subspace-dimension可知就是$\mathbb{R}^3$。@fig:subspace-lattice展示了这四类子空间组成的一条链。

::: figure fig:subspace-lattice {fig=a1-subspace-lattice width=0.95}
$\mathbb{R}^3$的一条子空间链，每个维数各一个。（a）零空间，维数为0。（b）一条直线，维数为1。（c）包含这条直线的平面，维数为2。（d）整个空间，维数为3。由@prop:subspace-dimension，每当子空间变大一步，维数也随之增大。
:::

## 数一数就够了

在已知维数为$n$的空间中，$n$个向量只需满足基的两个性质之一即可。这省了一半的工作。

::: corollary cor:n-vectors-basis (通过计数来检验一个基)
设 $\dim V = n$，设 $\mathbf{v}_1, \dots, \mathbf{v}_n$为 $n$个 $V$向量。

1. 如果它们线性无关，那么它们就是$V$的基。
2. 如果它们张成$V$，那么它们就是$V$的基。
:::

::: proof
第一部分：由@thm:basis-exists把这个列表扩充成一组基。由@thm:dimension-well-defined，这组基有$n$个向量，所以扩充时不会添加向量，这个列表本身就是一组基。第二部分：由@thm:basis-exists，这个列表中包含一组基。这组基有$n$个向量，所以它就是整个列表。
:::

结合@thm:exchange，这给出了对维数为$n$的空间的三条规则。多于$n$个向量必线性相关。少于$n$个向量不能张成。恰好$n$个向量在它们线性无关时，或在它们张成空间时，就构成一组基。对于$\mathbb{R}^n$，第三条规则重复了@thm:invertible-elementary的一部分：当方阵$A$的$n$个列向量线性无关时，$A$可逆，所以$A\mathbf{x} = \mathbf{b}$对每个$\mathbf{b}$都有解。

::: example ex:counting (用计数判断基)
1. 向量$(1, 2, 3)$、$(0, 1, 2)$和$(0, 0, 1)$是$\mathbb{R}^3$的一组基。它们线性无关：设任一线性关系$a(1, 2, 3) + b(0, 1, 2) + c(0, 0, 1) = \mathbf{0}$，看第一个分量可得$a = 0$，再看第二个分量可得$b = 0$，最后看第三个分量可得$c = 0$。
2. 多项式$1$、$1 + x$和$(1 + x)^2$是$\mathcal{P}_2$的一组基。它们的次数分别为0、1和2，由最高次项向下运用相同的论证可知它们是线性无关的。
3. 矩阵$\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$、$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$、$\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$张成所有对称$2 \times 2$矩阵构成的空间，并且它们线性无关。所以这个空间的维数是3，任意3个线性无关的对称$2 \times 2$矩阵都是它的一组基。
:::

本书的Lean库把$\dim V$定义为Mathlib的`Module.finrank`，即一组基的长度。它用自身的@thm:exchange证明了@thm:dimension-well-defined，并用Mathlib中关于`finrank`的结论证明了@prop:subspace-dimension和@cor:n-vectors-basis。

::: lean def:dimension
:::

::: check chk:dimension
1. $3 \times 3$上三角矩阵空间的维数是多少？
2. 向量$(1, 1, 0, 0)$、$(0, 1, 1, 0)$和$(0, 0, 1, 1)$能否张成$\mathbb{R}^4$？
3. 一个子空间$W$包含$\mathcal{P}_3$，满足$1$、$x$、$x^2$和$x^3 + x$。$W$是什么？
:::
