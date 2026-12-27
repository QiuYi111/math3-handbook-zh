---
title: 使用连通性
---

连通性是拓扑性质，因此可以用来说明两个空间不互为同胚。应用于整个空间时，它仅能区分少数空间：$\mathbb{R}$、$\mathbb{R}^2$和圆都是连通的。应用于去掉一个点后的空间时，它可以区分更多的空间。

## 割点

::: definition def:mcon-cut-point (割点)
设 $X$ 是一个连通的度量空间。当 $X \setminus \{ p \}$ 不连通时，点 $p \in X$ 称为 $X$ 的一个**割点**。
:::

::: lean def:mcon-cut-point
:::

::: proposition prop:mcon-cut-points (同胚保持割点)
设$h \colon X \to Y$是一个同胚，且设$p \in X$。则$X \setminus \{ p \}$与$Y \setminus \{ h(p) \}$是同胚的，且具有相同数量的连通分支。特别地，若$X$是连通的，则$p$是$X$的一个割点当且仅当$h(p)$是$Y$的一个割点。
:::

::: proof
$h$限制在$X \setminus \{ p \}$上，是到$Y \setminus \{ h(p) \}$的连续双射，其逆是$h^{-1}$的限制，也连续。所以这两个空间同胚。同胚$g$把每个分支$C$映为另一个空间的一个分支：由@thm:mcon-image可知$g(C)$连通，所以它包含在一个分支$D$中；而$g^{-1}(D)$是包含$C$的连通集，所以它等于$C$。因此$g$给出了两个空间的分支之间的一一对应。
:::

::: lean prop:mcon-cut-points
:::

集合$X \setminus \{ p \}$的连通分支数是点$p$的一个性质，这种性质在同胚映射下保持不变。因此，对于每一个$k$，两个同胚的空间中，去掉后能使$k$的连通分支数发生变化的点的个数相同。

::: example ex:mcon-line-plane (直线与平面)
直线$\mathbb{R}$和平面$\mathbb{R}^2$不同胚。$\mathbb{R}$的每个点都是割点，因为$\mathbb{R} \setminus \{ p \}$不是一个区间。平面没有割点。设$x, y$是$\mathbb{R}^2 \setminus \{ p \}$中的点。如果从$x$到$y$的线段不经过$p$，它就把它们连起来。否则，取一点$z$，使它不在经过$x$和$y$的直线上。从$x$到$z$和从$z$到$y$的线段都不经过$p$，合起来把$x$和$y$连起来。所以$\mathbb{R}^2 \setminus \{ p \}$是道路连通的，由@thm:mcon-path-connected，它也是连通的。对每个$n \ge 2$，同样的论证在$\mathbb{R}^n$中也成立。
:::

该论证无法区分$\mathbb{R}^2$与$\mathbb{R}^3$，因为两者均无割点。它们不互为同胚是布劳威尔的一个定理，其证明需要代数拓扑的工具。

::: example ex:mcon-intervals-circle (区间与圆)
1. 区间$[0, 1]$、$[0, 1)$和$(0, 1)$两两不同胚。区间$(0, 1)$的每个点都是割点。区间$[0, 1)$有一个不是割点的点，即点$0$；区间$[0, 1]$有两个不是割点的点，分别是$0$和$1$。
2. 圆$S$没有割点。若$p = (\cos s, \sin s)$，则$S \setminus \{ p \}$是区间$(s, s + 2\pi)$在映射$t \mapsto (\cos t, \sin t)$下的像，因此是连通的。每个含有多个点的区间都有割点，所以$S$不与任何区间同胚。这就是@exr:mcont-circle-interval的结果。
:::

## 字母表中的字母

把大写字母画成平面中线段的并（或线段与弧的并），如@fig:mcon-letters所示。哪些字母彼此同胚？割点就能回答其中大部分问题。

::: example ex:mcon-letters (字母 T、O 和 X)
1. 在字母 T 中，移除三条臂交汇的点会留下三个连通部分；移除其他任何一点最多会留下两个连通部分。
2. 在字母 O（一个圆）中，去掉任意一点后只剩一个连通分支。
3. 在字母X中，去掉交叉点后剩下四个连通部分。

所以 T 有一个三阶点，X 有一个四阶点，O 没有割点。由@prop:mcon-cut-points知，这三个字母彼此不互为同胚。
:::

::: figure fig:mcon-letters {fig=n3-mcon-letters width=0.7}
把字母 T、O、X 去掉一个点，用空心表示被去掉的点。颜色标出剩下的连通分支：T 有三个，O 有一个，X 有四个。
:::

@exr:mcon-letters以相同方式对整个字母表进行排序。一些字母对需要超过切割点。字母 I 和 S 是同胚的：每个字母都是$[0, 1]$经由一个连续单射的像，该单射是@thm:mcont-compact-bijection下的同胚映射到其像上。因此，I 和 S 都同胚于$[0, 1]$。

## 不动点与常值映射

连通性也通过@cor:mcon-ivt给出了存在性结果。

::: example ex:mcon-fixed-point (区间上的一个定点)
设$f \colon [0, 1] \to [0, 1]$连续。函数$g(x) = f(x) - x$连续，且$g(0) = f(0) \ge 0$，$g(1) = f(1) - 1 \le 0$。由@cor:mcon-ivt，存在$x$使$g(x) = 0$，即$f(x) = x$。这就是 N1 的@prop:fixed-point-interval。
:::

一个空间 $X$ 具有[不动点性质]{.idx}，当且仅当每个连续映射 $X \to X$ 都有一个不动点。这是一个拓扑性质。如果 $h \colon X \to Y$ 是一个同胚，$f \colon Y \to Y$ 是连续的，则 $h^{-1} \circ f \circ h$ 有一个不动点 $x$，且 $h(x)$ 是 $f$ 的不动点。圆周不具有这一性质，因为以角度 $\pi$ 旋转会移动每个点。因此，这又是一个证明圆周与 $[0, 1]$ 不是同胚的第二类证明。

最后一次使用将连通性与完全不连通性联系在一起。

::: proposition prop:mcon-constant (连续映射到完全不连通空间)
设$X$是连通的，设$Y$是完全不连通的。每个连续映射$f \colon X \to Y$都是常值的。
:::

::: proof
像$f(X)$由@thm:mcon-image可知是连通的。$Y$的连通子集都落在一个分支里，而这里的分支都是点。所以$f(X)$至多含一个点。
:::

::: lean prop:mcon-constant
:::

所以，一个只取有理数值的连续函数$f \colon \mathbb{R} \to \mathbb{R}$是常数函数，因为它的值构成$\mathbb{Q}$中的一个连通子集。同样的结论也适用于从区间到康托尔集或到$\mathbb{Q}_p$的连续映射。

::: check chk:mcon-uses
1. 字母 L 中哪些点是割点？字母 E 中有多少个点，去掉后剩下三个连通分支？
2. 设$L = ([0, 1) \times \{ 0 \}) \cup (\{ 0 \} \times [0, 1))$，这是一个张开双臂的 L 形。$L$与$(0, 1)$同胚吗？与$[0, 1)$同胚吗？
3. $(0, 1)$是否有不动点性质？$\mathbb{R}$呢？
:::
