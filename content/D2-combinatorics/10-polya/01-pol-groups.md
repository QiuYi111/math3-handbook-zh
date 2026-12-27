---
title: 排列群
---

一个对象的对称会置换它的各个部分。立方体旋转会置换它的6个面，项链转动会置换珠子的位置，图的顶点重新标号会置换顶点对。一个对象的对称有两个性质：两个对称依次进行，结果仍是一个对称；每个对称都能被撤销。本节把这两个性质写成定义，并证明本章要用到的一个关于这类集合的事实。

## 置换群

与D1一样，有限集合$X$的一个置换是一个双射$X \to X$。我们用$g h$表示复合$g \circ h$，它先作用$h$，用$e$表示恒等置换。

::: definition def:pol-permutation-group (置换群)
有限集$X$上的一个**置换群**，是$X$的置换组成的一个非空集合$G$，使得对所有$g, h \in G$，都有$g h \in G$和$g^{-1} \in G$。
:::

::: lean def:pol-permutation-group
:::

若$g \in G$，则$e = g g^{-1} \in G$。因此每个置换群都含有恒等置换。它的元素个数$\lvert G \rvert$称为它的阶。本章将介绍四个例子。

1. $\{0, 1, \dots, n - 1\}$上的循环群$C_n$包含$n$个转动$\rho^r : i \mapsto i + r \pmod{n}$，其中$0 \le r < n$。因为$\rho^r \rho^s = \rho^{r+s}$且$(\rho^r)^{-1} = \rho^{n-r}$，所以它是阶为$n$的置换群。
2. 二面体群$D_n$在相同位置上包含$n$次旋转和$n$次反射$\tau_r : i \mapsto r - i \pmod{n}$。将位置放在正$n$边形的顶点上。那么旋转就是它的旋转，而$\tau_r$是它的镜像反射。你可以验证$\tau_r \tau_s = \rho^{r-s}$、$\tau_r \rho^s = \tau_{r-s}$和$\rho^s \tau_r = \tau_{r+s}$，因此$D_n$是一个阶为$2n$的置换群。
3. 对称群$S_n$包含$[n]$的全部$n!$个置换。
4. 立方体的旋转构成其6个面、8个顶点和12条棱上的置换群。我们下面求出该群的阶数。

## 作用、轨道与稳定子

给立方体的面染色，得到的不是某一个面，但旋转也会让染色移动。所以我们需要一个群：它一方面置换一个集合，另一方面移动另一个集合的元素。

设$G$是$X$上的置换群，$Y$是有限集。假设每个$g \in G$都给出$Y$的一个置换$y \mapsto g \cdot y$，并且对所有$g, h \in G$和$y \in Y$，都有$(g h) \cdot y = g \cdot (h \cdot y)$。那么，我们说$G$作用在$Y$上。因为$e \cdot y = e \cdot (e \cdot y)$且$y \mapsto e \cdot y$是双射，所以$e \cdot y = y$。于是$g^{-1} \cdot (g \cdot y) = e \cdot y = y$，因此$g^{-1}$也能撤销$g$在$Y$上的作用。

第一个例子是$Y = X$，带有$g \cdot x = g(x)$。第二个例子是颜色染色的集合$Y$，其中$X$的染色方式。一个染色是指映射$f : X \to K$到有限颜色集$K$的函数，我们让
$$ g \cdot f = f \circ g^{-1} . $$ {#eq:pol-colouring-action}
$g \cdot f$在点$g(x)$处的颜色，就是$f$在点$x$处的颜色，所以$g$带着点一起移动颜色。规则$(g h) \cdot f = f \circ h^{-1} \circ g^{-1} = g \cdot (h \cdot f)$成立，@eq:pol-colouring-action中的逆元正是为保证它成立。

让$G$作用在$Y$上。$y \in Y$的轨道是集合$G \cdot y = \{ g \cdot y : g \in G \}$，它的稳定子群是集合$G_y = \{ g \in G : g \cdot y = y \}$。如果存在$g \in G$使得$y' = g \cdot y$，就记作$y \sim y'$。这个关系是自反的，因为$e \cdot y = y$。它是对称的，因为$y = g^{-1} \cdot y'$。它是传递的，因为$g' \cdot (g \cdot y) = (g' g) \cdot y$。所以它是一个等价关系，轨道就是它的等价类。轨道把$Y$分成互不相交的部分；按对称性计数，就是数轨道。

对于立方体的染色，当一个旋转能将一种染色变为另一种时，这两种染色属于同一个轨道。@fig:pol-opening中的10个立方体代表了每一个轨道的一个染色。对于长度为$n$、由$k$个字母构成的词，位置的循环$\rho$作用于@eq:pol-colouring-action，并将每个字母移动一位。这些轨道对应于D1和第七章中的项链。

## 轨道-稳定子群定理

@fig:pol-necklace-orbits展示了长度为4的16个二进制词在$C_4$作用下的情况。轨道包含1、4、4、2、4和1个词。$0000$的稳定子是$C_4$全体。$0101$的稳定子是$\{ e, \rho^2 \}$，$0011$的稳定子是$\{ e \}$。在每个轨道中，轨道大小乘以稳定子大小等于4。

::: figure fig:pol-necklace-orbits {fig=d2-pol-necklace-orbits width=1.0}
长度为4的16个二进制词分成6个轨道。每一列是一个轨道，顶部是该轨道中词的个数，底部是使其中一个词保持不变的转动。彩色列对应的轨道，其稳定子只含1个元素。每一列的两个数相乘都等于$\lvert C_4 \rvert = 4$。
:::

::: theorem thm:pol-orbit-stabilizer (轨道-稳定子定理)
设置换群$G$作用在有限集$Y$上，并设$y \in Y$。那么稳定子$G_y$是一个置换群，并且
$$ \lvert G \cdot y \rvert \cdot \lvert G_y \rvert = \lvert G \rvert . $$
:::

::: proof
若$g \cdot y = y$且$h \cdot y = y$，则$(g h) \cdot y = g \cdot y = y$且$g^{-1} \cdot y = g^{-1} \cdot (g \cdot y) = y$。所以$G_y$对乘法和取逆都封闭，并且包含$e$。

将$G$中的元素按轨道的$g \cdot y$点排序。固定$z = g_0 \cdot y$在轨道中。若$g \cdot y = z$，则$(g_0^{-1} g) \cdot y = g_0^{-1} \cdot z = y$，因此$g_0^{-1} g \in G_y$与$g = g_0 h$关于$h \in G_y$。反之，对每个$h \in G_y$都有$(g_0 h) \cdot y = g_0 \cdot y = z$。映射$h \mapsto g_0 h$是单射的，因此恰好有$\lvert G_y \rvert$个$G$的元素将$y$映射到$z$。轨道中的每个$\lvert G \cdot y \rvert$点都对应如此数量，且$G$中的每一个元素都将$y$映射到其中某个点。
:::

::: lean thm:pol-orbit-stabilizer
:::

这个定理可以求出立方体旋转群的阶。旋转可以把顶面变到6个面中的任何一个，所以顶面的轨道有6个元素。使顶面位置不变的旋转也使底面不变，所以它是绕竖直轴旋转$0$、$90$、$180$或$270$度。顶面的稳定子有4个元素，所以这个群有$6 \cdot 4 = 24$个元素。

这个定理也解释了D1中除法为什么失效。若$G$作用在$Y$上，且每个稳定子都是$\{e\}$，那么每个轨道有$\lvert G \rvert$个元素，共有$\lvert Y \rvert / \lvert G \rvert$个轨道。把$n$个人安排在一张圆桌旁，每种安排只被$e$保持，所以在那里除法成立。像$0101$这样的词，稳定子更大、轨道更小，所以除法失效。

::: check chk:pol-groups
1. 证明位置的集合$\{0, \dots, 5\}$上的转动$\rho^0$和$\rho^3$构成置换群，并求词$001001$在$C_6$作用下的轨道和稳定子。
2. 求单词$0110$在$D_4$作用下的轨道和稳定子，并验证@thm:pol-orbit-stabilizer。
3. 使用@thm:pol-orbit-stabilizer求正四面体的旋转数目。
:::
