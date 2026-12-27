---
title: 拓扑群与轨道空间
---

许多空间带有群运算，而且运算是连续的。实数在加法下成群，单位复数在乘法下成群，可逆的$n \times n$矩阵在乘法下成群。用乘积可以说明运算的连续性意味着什么。

::: definition def:spq-topological-group (拓扑群)
**拓扑群**是带有拓扑的群$G$，使得乘积拓扑下的乘法$G \times G \to G$（$(g, h) \mapsto g h$）连续，且逆运算$G \to G$（$g \mapsto g^{-1}$）连续。
:::

::: lean def:spq-topological-group
:::

例子有$(\mathbb{R}^n, +)$、乘法下的非零实数、乘法下的圆$S^1 = \{ z \in \mathbb{C} : |z| = 1 \}$，以及作为$\mathbb{R}^{n^2}$的子空间的可逆矩阵群$GL_n(\mathbb{R})$。在$GL_n(\mathbb{R})$中，乘积的每个元素都是两个因子中元素的多元多项式；逆的每个元素是多项式除以行列式，而行列式不为零。每个群赋予离散拓扑后都是拓扑群。拓扑群的子群在子空间拓扑下仍是拓扑群，这一点由@thm:spq-subspace-universal保证。

对于$g \in G$，左平移$x \mapsto g x$是连续的，因为它是$x \mapsto (g, x)$与乘法的复合。它的逆是由$g^{-1}$给出的平移，所以左平移是$G$的同胚。它把单位元$e$映到$g$。所以拓扑群在每一点附近看起来都相同：$g$的邻域是形如$g N$的集合，其中$N$是$e$的邻域。

群$G$通过同胚作用于空间$X$，是指每个$g \in G$都给出$X$的一个同胚$x \mapsto g \cdot x$，且满足$e \cdot x = x$和$(g h) \cdot x = g \cdot (h \cdot x)$。轨道$G \cdot x = \{ g \cdot x : g \in G \}$是关系$x \sim g \cdot x$的等价类。

::: definition def:spq-orbit-space (轨道空间)
设群 $G$ 以同胚的方式作用在空间 $X$ 上。**轨道空间** $X/G$ 是所有轨道组成的集合，并赋予商拓扑。
:::

::: lean def:spq-orbit-space
:::

轨道空间的商映射具有一般商映射所没有的性质。

::: proposition prop:spq-orbit-open (轨道映射是开的)
设$G$通过同胚作用于$X$。商映射$q \colon X \to X/G$是开映射。
:::

::: proof
设$U$是$X$中的开集。与$U$相交的轨道的并集是$q^{-1}(q(U)) = \bigcup_{g \in G} g \cdot U$，它是开集的并集，因为每个$x \mapsto g \cdot x$都是同胚。所以$q(U)$是$X/G$中的开集。
:::

::: lean prop:spq-orbit-open
:::

第一个例子是圆。群$\mathbb{Z}$通过平移$x \mapsto x + n$作用于$\mathbb{R}$，轨道空间是$\mathbb{R}/\mathbb{Z}$。

::: example ex:spq-r-mod-z (圆表示成 R/Z)
映射$e(t) = (\cos 2\pi t, \sin 2\pi t)$从$\mathbb{R}$到$S^1$是连续的，且$e(t) = e(t')$当且仅当$t - t' \in \mathbb{Z}$。它是开映射：它把每个长度小于$1$的开区间映成开弧，而$\mathbb{R}$的每个开集都是这样的区间的并。所以由@prop:spq-closed-surjection，$e$是商映射，且由@thm:spq-quotient-universal，$\mathbb{R}/\mathbb{Z} \cong S^1$。群$\mathbb{Z}^2$通过平移作用于$\mathbb{R}^2$，同样地，$\mathbb{R}^2/\mathbb{Z}^2 \cong S^1 \times S^1$是环面。
:::

射影空间来自群 $\{ 1, -1 \}$，该群通过 $x \mapsto -x$ 在球面 $S^n \subseteq \mathbb{R}^{n+1}$ 上作用。轨道空间 $\mathbb{R}P^n = S^n/\{ \pm 1 \}$ 是维数为 $n$ 的实射影空间。每个轨道 $\{ x, -x \}$ 是一条过原点的直线与球面的交点对，因此 $\mathbb{R}P^n$ 是过原点的直线空间，属于 $\mathbb{R}^{n+1}$。对于 $n = 1$，单位复数上的映射 $z \mapsto z^2$ 将恰好粘合 $z$ 和 $-z$，从而得到 $\mathbb{R}P^1 \cong S^1$。对于 $n = 2$，我们得到维数为 @fig:spq-gluing-words 的射影平面，通过 @exr:spq-projective-plane 实现。

拓扑群$G$的子群$H$通过$h \cdot x = x h^{-1}$作用于$G$，这是右平移。轨道是陪集$x H$，轨道空间是陪集空间$G/H$。由@prop:spq-orbit-open，它的商映射是开映射。空间$G/H$可能很糟糕：$\mathbb{R}/\mathbb{Q}$具有平凡拓扑（@exr:spq-r-mod-q）。当$H$是闭集时，$G/H$的任意两点都有不相交的邻域（@exr:spq-closed-subgroup）。

::: check chk:spq-groups
1. 证明：在余有限拓扑下，$(\mathbb{Z}, +)$不是拓扑群。利用映射$(m, n) \mapsto m + n$和开集$\mathbb{Z} \setminus \{ 0 \}$。
2. 群$\{ 1, -1 \}$通过$x \mapsto -x$作用于$\mathbb{R}$。证明$\mathbb{R}/\{ \pm 1 \}$同胚于$[0, \infty)$。
3. 设$G$为拓扑群，$U$是$G$中的开集。证明对每个$A \subseteq G$，$U A = \{ u a : u \in U, a \in A \}$都是开集。
:::
