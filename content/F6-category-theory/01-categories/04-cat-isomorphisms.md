---
title: 同构与群胚
---

每本早期的书都提出了自己对“相同”的理解：集合之间的双射、群之间的同构、线性空间之间的线性同构、拓扑空间之间的同胚。每一种都是具有相同类型逆映射的映射。本节首次统一地提出这一概念，仅使用箭头来表示，并考察其中每一个箭头都可逆的范畴。

## 同构

::: definition def:cat-isomorphism (同构)
设$\mathcal{C}$为一个范畴。若存在态射$g \colon Y \to X$，使$g \circ f = 1_X$和$f \circ g = 1_Y$成立，则态射$f \colon X \to Y$是*同构*。这样的$g$是$f$的一个*逆*。若两个对象$X$和$Y$之间有同构$X \to Y$，则它们是**同构对象**，记作$X \cong Y$。
:::

::: lean def:cat-isomorphism
:::

这两个等式表示一对三角形交换，一个在$X$处，一个在$Y$处。两个都需要。在$\mathsf{Set}$中，包含映射$f \colon \{0\} \to \{0, 1\}$和常值映射$g \colon \{0, 1\} \to \{0\}$满足$g \circ f = 1_{\{0\}}$，但$f \circ g$不是恒等映射。

::: proposition prop:cat-inverse-unique (逆是唯一的)
一个同构 $f \colon X \to Y$ 恰好有一个逆。我们记作 $f^{-1}$。
:::

::: proof
设$g$和$g'$都是$f$的逆。则
$$ g = g \circ 1_Y = g \circ (f \circ g') = (g \circ f) \circ g' = 1_X \circ g' = g' . $$
:::

::: lean prop:cat-inverse-unique
:::

该证明只用到了公理，所以在每个范畴中都成立。A3 中“群元素只有一个逆元”的证明，就是$\mathsf{B}G$的情形。类似的计算还能得到复合的规则。

::: proposition prop:cat-iso-compose (同构的复合)
设$f \colon X \to Y$和$g \colon Y \to Z$是同构。则$1_X$是同构，$f^{-1}$是同构，其逆为$f$，且$g \circ f$是同构，其逆为$f^{-1} \circ g^{-1}$。因此$\cong$是$\mathcal{C}$对象上的等价关系。
:::

::: proof
恒等态射是它自己的逆，因为$1_X \circ 1_X = 1_X$。$f^{-1}$的等式就是$f$的等式反过来读。对于复合，
$$ (f^{-1} \circ g^{-1}) \circ (g \circ f) = f^{-1} \circ (g^{-1} \circ g) \circ f = f^{-1} \circ f = 1_X , $$
同样地，$(g \circ f) \circ (f^{-1} \circ g^{-1}) = 1_Z$。
:::

::: lean prop:cat-iso-compose
:::

## 前面几本书中各范畴的同构

::: example ex:cat-iso-concrete (具有结构的集合的同构)
1. 在$\mathsf{Set}$中，同构是双射，因为一个函数有反函数当且仅当它是双射（F1）。
2. 在$\mathsf{Grp}$中，同构是双射同态。双射同态$f$的逆函数仍是同态（A3）：$f^{-1}(ab) = f^{-1}(f(f^{-1}(a)) f(f^{-1}(b))) = f^{-1}(a) f^{-1}(b)$。同样的结论也成立于$\mathsf{Ring}$、$\mathsf{Vect}_K$和$\mathsf{Mod}_R$。
3. 在$\mathsf{Top}$中，同构是同胚（G1，@def:tmap-homeomorphism）。
4. 在$\mathrm{Mat}_K$中，同构是可逆方阵。若有逆矩阵，则矩阵$A \colon m \to n$满足$m = n$，因为它给出线性同构$K^m \to K^n$。因此$m \cong n$当且仅当$m = n$。
5. 在$\mathsf{B}M$中，同构是幺半群$M$中的可逆元素。在$\mathsf{B}(\mathbb{N}, +)$中，只有$0$是同构；在$\mathsf{B}(\mathbb{Z}, \cdot)$中，只有$1$和$-1$是同构。
:::

第1项和第2项隐藏着一个差别。在$\mathsf{Grp}$中，一个态射是同构，当且仅当它是双射。在$\mathsf{Top}$中，这一点不成立。

::: pitfall pit:cat-bijective-not-iso (一个双射态射不必是同构。)
在$\mathsf{Top}$中，从$[0, 1)$到圆周$S^1$的映射$w(t) = (\cos 2\pi t, \sin 2\pi t)$是连续双射，但它的逆不连续（G1，@ex:tmap-wrap）。所以$w$不是$\mathsf{Top}$中的同构。在$\mathsf{Pos}$中，从只含$0 \le 0$和$1 \le 1$的集合$\{0, 1\}$到链$0 < 1$的恒等映射是单调双射，但它的逆不单调。同构是态射在所在范畴中的性质，而不是底层函数的性质。
:::

在薄范畴中，只要有反向箭头，就自动有逆。

::: proposition prop:cat-poset-iso (预序中的同构)
在预序范畴中，$x \cong y$当且仅当$x \le y$和$y \le x$。在偏序范畴中，唯一的同构是恒等态射。
:::

::: proof
若$x \le y$和$y \le x$，则两个箭头的复合是箭头$x \to x$和$y \to y$。在薄范畴中，这些是恒等箭头，因此这两个箭头互为逆箭头。反之，一个同构$x \to y$及其逆箭头给出$x \le y$和$y \le x$。在偏序中，这两个关系由反对称性得到$x = y$，且唯一的箭头$x \to x$是$1_x$。
:::

::: lean prop:cat-poset-iso
:::

所以在$12$的因数中，唯一的同构是$6$个恒等态射。测试`TestDivisorsOf12`用`fincat`中的函数`Inverse`检验这一点：它在反向同态集中搜索满足@def:cat-isomorphism的两个等式的态射。在$\mathbb{Z}$上的整除预序中，对象$n$和$-n$是同构对象，但并不相等。

## 群胚

::: definition def:cat-groupoid (群胚)
**群胚**是每个态射都是同构的范畴。
:::

::: lean def:cat-groupoid
:::

::: example ex:cat-groupoids (群胚)
1. 对群$G$，范畴$\mathsf{B}G$是群胚，因为每个元素都有逆元。反之，若$\mathsf{B}M$是群胚，则它的幺半群$M$是群。只有一个对象的群胚就是一个群。
2. 每个离散范畴都是群胚，因为恒等态射是同构。
3. 集合上的等价关系$\sim$是预序，由@prop:cat-poset-iso，它的范畴是群胚，因为$x \sim y$给出$y \sim x$。
4. 有限集及其间的双射构成一个群胚。两个有限集在其中是同构对象，当且仅当元素个数相同，所以它的同构类就是自然数。
5. 对任意范畴$\mathcal{C}$，$\mathcal{C}$的对象及其同构由@prop:cat-iso-compose构成一个群胚。它是$\mathcal{C}$的*核心*。第4项的群胚是有限集范畴的核心。
:::

测试`TestCyclicGroup`构造@fig:cat-monoid中的$\mathsf{B}(\mathbb{Z}/3)$，并为它的三个态射各找到一个逆。

一个群胚是有多个对象的群。在群胚中，每个对象 $X$ 都有从它到自身的同构构成的群，即它的*自同构群* $\mathcal{C}(X, X)$。如果 $f \colon X \to Y$ 是一个同构，那么 $g \mapsto f \circ g \circ f^{-1}$ 是从 $\mathcal{C}(X, X)$ 到 $\mathcal{C}(Y, Y)$ 的群同构。因此，在一个所有对象都同构的群胚中，所有自同构群都同构，正如一个群的共轭子群彼此同构。

群胚出现在拓扑学中。一个空间的点以及它们之间的路径，在同伦意义下（G1，@def:fsp-homotopy），构成一个群胚，称为基本群胚。某一点处的自同构群就是该点的基本群。

::: check chk:cat-isomorphisms
1. 在$\mathsf{B}(\mathbb{Z}/6, \cdot)$（$\mathbb{Z}/6$的乘法幺半群的范畴）中，哪些态射是同构？
2. 映射$x \mapsto x^3$是否是$\mathsf{Set}$中从$\mathbb{R}$到$\mathbb{R}$的同构？是否是$\mathsf{Top}$中的同构？是否是$\mathsf{Vect}_{\mathbb{R}}$中的同构？
3. 给出一个态射$f$和一个态射$g$，使得$g \circ f = 1$但$f \circ g \neq 1$在$\mathsf{B}\,\mathsf{Set}(\mathbb{N}, \mathbb{N})$中成立。
:::
