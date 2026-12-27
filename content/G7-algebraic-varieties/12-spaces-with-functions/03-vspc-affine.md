---
title: 没有方程的仿射簇
---

一个$\mathbb{A}^n$的闭子集及其在坐标变换下的像属于不同的集合，但它们是具有相同函数的空间。从现在开始，*仿射簇*是指与某个$\mathbb{A}^n$的闭子集及其正则函数同构的空间。它的环是$k[X] = \mathcal{O}_X(X)$。我们现在可以从环出发。

::: theorem thm:vspc-affine (仿射簇及其环) {lean="none: Mathlib has no affine variety of a reduced affine algebra as a set of points with its coordinate ring, so this theorem has no statement there"}
设$A$是$k$上的仿射代数，除了$0$外不含幂零元。

1. 存在一个仿射簇$X$，其具有$k$-代数上的同构$\alpha : A \to k[X]$。
2. 设$\alpha' : A \to k[X']$是这种类型的另一个同构。则存在唯一的同构$\theta : X' \to X$满足$\theta^* \circ \alpha = \alpha'$。
3. 簇$X$可由其环$A = k[X]$重新得到。映射$p \mapsto \mathfrak{m}_p = \{ f \in A : f(p) = 0 \}$是从$X$到$A$的极大理想集合的双射。闭集对应于对$A$的理想$J$所给出的集合$\{ \mathfrak{m} : \mathfrak{m} \supseteq J \}$。值$f(p)$是唯一满足$f - c \in \mathfrak{m}_p$的$c \in k$。开集$U$上的函数是正则的，当且仅当它在$U$的每一点附近都是商$a/h$，其中$a, h \in A$，且$h$在该点不为零。
:::

::: proof
1. 选取$a_1, \dots, a_n$作为$A$的生成元，令$I$为同态$k[x_1, \dots, x_n] \to A$（$x_i \mapsto a_i$）的核。则$k[x_1, \dots, x_n]/I \cong A$。由于$A$中除$0$外没有幂零元，理想$I$是根理想。令$X = V(I) \subseteq \mathbb{A}^n$。由零点定理可知，在$X$上取值为零的多项式正是$I$中的元素，因此$k[X] = k[x_1, \dots, x_n]/I \cong A$。
2. 我们可以将$X$和$X'$视为仿射空间中的闭子集。由@prop:vspc-to-affine可知，存在唯一的态射$\theta : X' \to X$满足$\theta^* = \alpha' \circ \alpha^{-1}$，且存在唯一的态射$\eta : X \to X'$满足$\eta^* = \alpha \circ \alpha'^{-1}$。于是$(\theta \circ \eta)^* = \eta^* \circ \theta^*$是$k[X]$的恒等态射。由唯一性可知$\theta \circ \eta$是$X$的恒等态射，同样地，$\eta \circ \theta$是$X'$的恒等态射。
3. 这个双射是@thm:avar-dictionary的第3部分。闭集是$V(J)$，其中$J$是$A$的理想；而$p \in V(J)$意为$J \subseteq \mathfrak{m}_p$。函数$f - f(p)$在$p$处取值为零。如果$f - c$在$p$处也取值为零，那么$c = f(p)$。最后一条陈述是主开集上的@thm:mrat-affine-regular。
:::

因此我们可以说“环为$A$的仿射簇”。它的点是$A$的极大理想，并且我们不选取生成元。一个同态$A \to B$给出从$B$对应的簇到$A$对应的簇的态射，且保持复合。

## 一个开集何时是仿射的？

仿射簇的开子集是一个带函数的空间，它可能又是仿射的。对于$f \in k[X]$，集合$D(f)$是仿射的，其环为$k[X]_f$（@prop:mrat-affine-basis）。有一个适用于任意空间的判别法。

::: proposition prop:vspc-affine-test (仿射空间的判别法) {lean="none: the Lean files define spaces with functions, but Mathlib has no affine variety of an affine algebra with its morphism epsilon, so this test has no statement there"}
设$U$是一个带函数的空间，且$A = \mathcal{O}_U(U)$是仿射代数。设$Y$是环为$A$的仿射簇，并设$\varepsilon : U \to Y$是由@prop:vspc-to-affine得到的、对应恒等映射$A \to \mathcal{O}_U(U)$的态射。那么$U$是仿射的，当且仅当$\varepsilon$是同构。
:::

::: proof
取值于域的函数环没有$0$以外的幂零元，因此$Y$存在。如果$\varepsilon$是同构，那么$U$是仿射的。如果$U$是仿射的，那么$U$和$Y$是仿射簇，且$\varepsilon^*$是它们环之间的同构。所以由@thm:vspc-affine的第2部分可知，$\varepsilon$是同构。
:::

对于去掉原点的平面，由@prop:mrat-punctured得$\mathcal{O}_U(U) = k[x, y]$。因此$Y = \mathbb{A}^2$，而$\varepsilon$是包含映射，它漏掉了原点。对于$\mathbb{P}^1$，环是$k$，且$Y$是一个点。函数太少的空间不是仿射的，我们必须在更小的页面上描述它。

::: check chk:vspc-affine
1. 环为$k \times k$的仿射簇是什么？它的极大理想有哪些？
2. 哪个仿射簇的环是$k[x, y]/(xy - 1)$，它同构于$\mathbb{A}^1$的哪个开子集？
3. 为什么不存在环为$k[x]/(x^2)$的仿射簇？
:::
