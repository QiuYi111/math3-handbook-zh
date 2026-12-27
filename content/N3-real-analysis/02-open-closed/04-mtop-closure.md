---
title: 内点、闭包和边界
---

每个集合都夹在一个开集和一个闭集之间。它内部最大的开集是它的内部，包含它的最小闭集是它的闭包。N2 曾在$\mathbb{R}^n$中用球定义了这些集合，同样的定义适用于每个度量空间。

::: definition def:mtop-interior (内部)
设$A \subseteq X$。若某个球$B(x, r)$包含在$A$中，则点$x$是$A$的内点。$A$的所有内点组成的集合称为$A$的**内部**，记作$\operatorname{int} A$。
:::

::: lean def:mtop-interior
:::

::: definition def:mtop-closure (闭包)
设$A \subseteq X$。$A$的**闭包**是满足$d(x, A) = 0$的点$x \in X$组成的集合$\overline{A}$。也就是说，若每个球$B(x, r)$都包含$A$中的点，则$x \in \overline{A}$。
:::

::: lean def:mtop-closure
:::

::: definition def:mtop-boundary (边界)
$A \subseteq X$的**边界**是集合$\partial A = \overline{A} \setminus \operatorname{int} A$。点$x$在$\partial A$中，当且仅当每个以$x$为中心的球都包含$A$中的点和$X \setminus A$中的点。
:::

::: lean def:mtop-boundary
:::

闭包的两种形式一致，因为$d(x, A) = \inf_{a \in A} d(x, a)$等于0，当且仅当$A$中的点可以任意接近$x$（@def:ms-distance-to-set）。边界的两种形式一致，因为$x \notin \operatorname{int} A$表示每个以$x$为中心的球都与$X \setminus A$相交。对于一个平面集合，@fig:mtop-interior-closure-boundary画出了这三个集合。

::: figure fig:mtop-interior-closure-boundary {fig=n3-mtop-interior-closure-boundary width=1}
一个平面集合$A$以及由它得到的三个集合。首先是$A$：一个区域，其上边界在$A$中（实线），下边界不在$A$中（虚线）；还有一列$A$中的点，趋近于$A$外的点$p$。其次是内部，即边界内部的开区域。第三是闭包，即包含整个边界、这列点和$p$的区域。第四是边界，即整个边界、这列点和$p$。
:::

::: theorem thm:mtop-closure-limits (闭包、内部与极限)
设 $A \subseteq X$。

1. 闭包$\overline{A}$是$A$中收敛点列的极限组成的集合。它也是$A$与它的极限点的并集。
2. 闭包$\overline{A}$是闭集，并且它包含在每一个包含$A$的闭集中。因此，$A$是闭集当且仅当$A = \overline{A}$。
3. 内部$\operatorname{int} A$是开集，并且包含位于$A$内的每一个开集。因此$A$是开集当且仅当$A = \operatorname{int} A$。
4. 闭包的补集是补集的内部：$X \setminus \overline{A} = \operatorname{int} (X \setminus A)$。
:::

::: proof
关于第1条：若$x \in \overline{A}$，取$a_n \in A$满足$d(a_n, x) < 1/n$，则$a_n \to x$。反之，若$a_n \in A$且$a_n \to x$，则每个以$x$为中心的球都包含某个$a_n$，所以$x \in \overline{A}$。$\overline{A}$中的点要么属于$A$，要么每个以它为中心的球都包含$A$中不同于它的点，这时它是极限点。

第四部分由定义得出。点$x$不在$\overline{A}$中，当且仅当以$x$为中心的某个邻域避开$A$，即位于$X \setminus A$内。

关于第3条：设$x \in \operatorname{int} A$，且$B(x, r) \subseteq A$。由@prop:mtop-ball-open可知，$B(x, r)$的每个点$y$都有一个球$B(y, s)$包含在$B(x, r)$中，所以$y$是$A$的内点。因此$B(x, r) \subseteq \operatorname{int} A$，且$\operatorname{int} A$是开集。若$U \subseteq A$是开集，则$U$的每个点都有一个球包含在$U$中，因而包含在$A$中，所以$U \subseteq \operatorname{int} A$。

第2条由第3、4条取补集得到。集合$\overline{A}$是开集$\operatorname{int}(X \setminus A)$的补集，所以它是闭集。若$F \supseteq A$是闭集，则$X \setminus F$是包含在$X \setminus A$中的开集，所以它包含在$\operatorname{int}(X \setminus A) = X \setminus \overline{A}$中，因此$\overline{A} \subseteq F$。
:::

::: lean thm:mtop-closure-limits
:::

由第2部分可知，$A$的闭包是包含$A$的所有闭集的交集；由第3部分可知，内部是所有含于$A$的开集的并。边界$\partial A = \overline{A} \cap \overline{X \setminus A}$是闭集，因为它是两个闭集的交集。

::: example ex:mtop-closure-examples (内部、闭包和边界)
1. 在$\mathbb{R}$中，集合$A = [0, 1)$的内部是$(0, 1)$，闭包是$[0, 1]$，边界是$\{0, 1\}$。
2. 在$\mathbb{R}$中，集合$\mathbb{Q}$的内部为空，因为每个区间都包含无理数；闭包是$\mathbb{R}$，因为每个区间都包含有理数。它的边界就是整个$\mathbb{R}$。
3. 在$\mathbb{R}^2$中，集合$A = \{ (x, y) : y > 0 \} \cup \{ (0, -1) \}$的内部是开上半平面，闭包是闭上半平面加上$(0, -1)$，边界是$x$轴加上$(0, -1)$。
4. 在 $C[0, 1]$ 中，连同 $d_\infty$，@ex:mtop-closed-depends 的集合 $F$ 是闭集，且内部为空。以 $f \in F$ 为中心的每个球都包含 $f + \tfrac{r}{2}$，而该点不在 $F$ 中。
:::

## 一个球的闭包

在$\mathbb{R}^n$中，开球$B(x, r)$的闭包是闭球$\overline{B}(x, r)$。这解释了符号的含义，但在一般的度量空间中，这种情况可能不成立。开球的闭包始终包含在相同半径的闭球内，因为闭球是一个包含开球的闭集（第2部分）。这两个集合可能不同。

::: example ex:mtop-discrete-closure (一个闭包不是闭球的球)
设$X$带有离散度量且至少有两个点。开球$B(x, 1)$是$\{x\}$，它是闭集，因此其闭包是$\{x\}$。闭球$\overline{B}(x, 1)$就是整个$X$（@ex:ms-ball-gallery）。第二个例子：设$X = [0, 1] \cup \{2\}$带有$\mathbb{R}$的距离。球$B(1, 1)$是$(0, 1]$，其闭包是$[0, 1]$，闭球$\overline{B}(1, 1)$是$[0, 1] \cup \{2\}$（@fig:mtop-discrete-closure）。
:::

::: figure fig:mtop-discrete-closure {fig=n3-mtop-discrete-closure width=0.85}
左：集合$X$的五点离散度量。以$x$为球心、半径为 1 的开球是$\{x\}$，其闭包也是如此，而半径为 1 的闭球是整个$X$。右：空间$X = [0, 1] \cup \{2\}$。$B(1, 1)$的闭包是$[0, 1]$，而闭球$\overline{B}(1, 1)$也包含点$2$.
:::

所以我们用$\overline{B(x, r)}$表示开球的闭包，用$\overline{B}(x, r)$表示闭球，两者可能不同。在赋范空间中，例如$\mathbb{R}^n$、$\ell^\infty$或$C[a, b]$，二者一致。若$d(x, y) = r$，则满足$0 < t < 1$的点$y_t = x + t(y - x)$位于$B(x, r)$内，并在$t \to 1$时趋近于$y$。

::: check chk:mtop-closure
1. 求$\{1/n : n \ge 1\}$在$\mathbb{R}$中的内部、闭包和边界。
2. 求平面中集合$\{ (x, y) : 0 < x^2 + y^2 \le 1 \}$的内部、闭包和边界。
3. 证明：对$X$的子集$A$和$B$，有$\overline{A \cup B} = \overline{A} \cup \overline{B}$。
:::
