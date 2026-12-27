---
title: 有理映射
---

## 几乎处处有定义的映射

投影$[x : y : z] \mapsto [x : y]$在$[0 : 0 : 1]$处没有定义，也没有其他公式能在该点派上用场。我们仍想使用它。在不可约簇上这不会造成问题：两个非空开集总有交集，而态射由它在非空开集上的值唯一确定。

::: definition def:mrat-rational-map (有理映射) {lean="none: Mathlib has no rational maps of quasi-projective varieties as classes of morphisms on open sets"}
设$X$是不可约簇，$Y$是任意拟射影簇。考虑非空开集$U \subseteq X$与态射$\varphi : U \to Y$组成的对$(U, \varphi)$。若$\varphi = \psi$在$U \cap V$上成立，则两对$(U, \varphi)$和$(V, \psi)$等价。**有理映射**$X \dashrightarrow Y$就是这类对的等价类。$X$上的*有理函数*就是有理映射$X \dashrightarrow \mathbb{A}^1$。
:::

这个关系是传递的。若$\varphi = \psi$在$U \cap V$上成立，且$\psi = \chi$在$V \cap W$上成立，则$\varphi = \chi$在$U \cap V \cap W$上成立。这个集合在$U \cap W$中稠密，所以由@prop:mrat-graph可知$\varphi = \chi$在$U \cap W$上成立。

::: definition def:mrat-domain (定义域) {lean="none: Mathlib has no rational maps of quasi-projective varieties, so their domains of definition have no statement there"}
有理映射$\varphi : X \dashrightarrow Y$的**定义域**是其等价类中*所有*对$(U, \varphi_U)$的开集$U$的并。记作$\operatorname{dom} \varphi$。
:::

各态射$\varphi_U$在重叠处一致，因此它们合起来构成一个态射$\operatorname{dom} \varphi \to Y$。它是最大的代表。要确定定义域，一个公式不够。所有代表都要考虑，@sec:mrat-opening中从圆到$\mathbb{P}^1$的映射就是一例。它的定义域是整个圆。

::: example ex:mrat-domain (x/y 在锥面 xw = yz 上的定义域)
设$X = V(xw - yz) \subseteq \mathbb{A}^4$，它是不可约的：多项式$xw - yz$关于$x$是线性的，系数$w$和$-yz$互素，所以它不可约。设$f$是@ex:mrat-two-formulas上的有理函数$x/y = z/w$。它的定义域包含$U = D(y) \cup D(w)$，且没有其他点。先设$p = (a, 0, b, 0)$，其中$a \ne 0$或$b \ne 0$成立。有理函数$g = y/x = w/z$在$p$附近正则，且$g(p) = 0$。若$f$在$p$处正则，则$fg = 1$在$p$附近成立，但$f(p)g(p) = 0$。这类点$p$的闭包包含原点，而定义域的补集是闭集。所以原点也不在定义域中，故$\operatorname{dom} f = U$。
:::

## 函数域

::: definition def:mrat-function-field (函数域) {lean="none: Mathlib has no rational functions on a quasi-projective variety, so the function field as a set of classes of functions is not there"}
设$X$是不可约拟射影簇。簇**$X$的函数域**是$X$上有理函数的集合$k(X)$，带有函数的加法和乘法。
:::

这是一个域：若$f \ne 0$，则$1/f$在$f$正则且不为$0$的非空开集上正则。由下个命题的第3部分，我们可以在仿射开集上计算$k(X)$。

::: proposition prop:mrat-function-field (计算函数域) {lean="none: Mathlib has no function field of a quasi-projective variety, so its identification with the field of fractions of k[X] has no statement there"}
1. 如果$X$是仿射且不可约的，则$k(X)$是$k[X]$的分式域。
2. 若$X \subseteq \mathbb{P}^n$不可约且射影，则$k(X)$是次数相同的齐次形式之商$G/H$的集合，其中$H \notin I(X)$，且当$GH' - G'H \in I(X)$时$G/H = G'/H'$。
3. 如果$X$是不可约且准射影的，且$U \subseteq X$是开集且非空，则$k(U) = k(X)$。
:::

::: proof
1. 因为$X$不可约，所以$k[X]$是整环。若$h \ne 0$，则分式$g/h$是$D(h) \ne \emptyset$上的正则函数。由@lem:mrat-continuous，只有当$g = 0$时，它作为有理函数才为$0$。由@def:mrat-regular，每个有理函数都是某个非空开集上的商$g/h$。
2. 由@def:mrat-regular，每个有理函数都是某个非空开集上的这类商。两个商在一个稠密集上相等，当且仅当$GH' - G'H$在$X$的稠密子集上为零，这时它在$X$上也为零。
3. 由@def:mrat-rational-map，把有理函数限制到较小的非空开集时，它不变。$U$的非空开子集都是$X$中的开集，因此两个域包含相同的等价类。
:::

所以$k(\mathbb{A}^n) = k(\mathbb{P}^n) = k(x_1, \dots, x_n)$，其中对$\mathbb{P}^n$用$x_i/x_0$代替$x_i$。在每种情形中，$k(X)$都是$k$的有限生成扩张。局部环$\mathcal{O}_{X,p}$是$k(X)$的子环：它们包含定义域包含$p$的函数。

## 支配映射与域扩张

有理映射不一定能复合，因为第一个映射的像可能落在第二个映射的定义域之外。像稠密的映射没有这个问题。

::: definition def:mrat-dominant (支配有理映射) {lean="none: Mathlib has no rational maps of quasi-projective varieties, so dominant rational maps have no statement there"}
若有理映射$\varphi : X \dashrightarrow Y$满足$\operatorname{dom} \varphi$的像在$Y$中稠密，则称它为**支配有理映射**。
:::

若$X$不可约且$\varphi$为主导，则$Y$不可约，因为它是不可约集合的闭包。对于有理映射$\psi : Y \dashrightarrow Z$，$\varphi$的像与$\operatorname{dom} \psi$相交。因此，复合映射$\psi \circ \varphi$在$X$的一个非空开子集上定义。若$\psi$也是主导的，则$\psi \circ \varphi$也是主导的。原因在于，$\varphi$的像与开集$\operatorname{dom} \psi$在稠密集上相交，而连续映射$\psi$将其映射到$Z$的一个稠密集上。特别地，$Y$上的有理函数$g$在$k(X)$上有拉回$\varphi^*g = g \circ \varphi$。这给出了$k$-代数的同态$\varphi^* : k(Y) \to k(X)$。它为单射，因为$k(Y)$是域。

::: theorem thm:mrat-function-fields (有理映射与函数域) {lean="none: Mathlib has no rational maps and no function fields of quasi-projective varieties, so the bijection with homomorphisms of fields has no statement there"}
设$X$和$Y$是不可约拟射影簇。映射$\varphi \mapsto \varphi^*$是从支配有理映射$X \dashrightarrow Y$到$k$-代数同态$k(Y) \to k(X)$的双射。它满足$(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$。
:::

::: proof
最后一个公式是$h \circ (\psi \circ \varphi) = (h \circ \psi) \circ \varphi$。把$Y$换成它的非空开子集时，函数域和支配有理映射都不变。所以可以假设$Y$是某个$\mathbb{A}^m$中的闭子集（@prop:mrat-affine-basis）。设$y_1, \dots, y_m \in k[Y]$是坐标。

*单射。* $\varphi$在其定义域上的坐标是有理函数$\varphi^*y_1, \dots, \varphi^*y_m$。所以$\varphi^*$决定$\varphi$。

*满射。* 设$\alpha : k(Y) \to k(X)$是$k$-代数同态。有限多个有理函数$\alpha(y_1), \dots, \alpha(y_m)$中的每一个都在$X$的某个非空开子集上正则。设$U$为这些开子集的交集。它非空，因为$X$不可约。代数$k[Y]$由$y_i$生成，所以$\alpha$把它映到$\mathcal{O}_X(U)$中。由@prop:mrat-to-affine，存在态射$\varphi : U \to Y$，使对所有$g \in k[Y]$都有$\varphi^*g = \alpha(g)$。

我们证明$\varphi$是支配的。若函数$g \in k[Y]$在$\varphi(U)$上为零，则$\alpha(g) = \varphi^*g = 0$。因为$k(Y)$是域，同态$\alpha$是单射。所以$g = 0$。因此除$Y$外没有闭集包含$\varphi(U)$。最后，$\varphi^*$和$\alpha$在$k[Y]$上一致，因而在分式上也一致。
:::

例如，映射$t \mapsto t^2$将$\mathbb{A}^1$映到自身是主导的，其拉回将$k(t)$映到$k(t^2)$。但这并非全部的$k(t)$，因此该映射没有有理逆。

箭头方向反转，如@thm:avar-pullback（@fig:mrat-triangle）所示。环同态$k[Y] \to k[X]$对应多项式映射，域同态$k(Y) \to k(X)$对应支配有理映射。

::: figure fig:mrat-triangle {fig=g7-mrat-triangle width=0.8}
支配有理映射$X \dashrightarrow Y \dashrightarrow Z$与函数域同态。映射在上方，拉回在下方。长箭头表示复合。
:::

## 双有理簇

::: definition def:mrat-birational (双有理等价) {lean="none: Mathlib has no rational maps of quasi-projective varieties and no composition of them, so birational equivalences have no statement there"}
设$X$和$Y$是不可约拟射影簇。**双有理等价**是一个支配有理映射$\varphi : X \dashrightarrow Y$，它有一个支配有理映射$\psi : Y \dashrightarrow X$逆它，即作为有理映射有$\psi \circ \varphi = \mathrm{id}_X$和$\varphi \circ \psi = \mathrm{id}_Y$。若存在这样的映射，则$X$和$Y$是*双有理的*。
:::

::: corollary cor:mrat-birational (双有理的三种刻画) {lean="none: Mathlib has no rational maps and no function fields of quasi-projective varieties, so the three conditions have no statement there"}
对于不可约拟射影簇$X$和$Y$，下列条件等价。

1. $X$和$Y$双有理。
2. 域$k(X)$与域$k(Y)$作为$k$-代数是同构的。
3. 存在非空开集$U \subseteq X$和$V \subseteq Y$，它们是同构的。
:::

::: proof
由@thm:mrat-function-fields知，1与2等价，且3蕴含2，因为$k(U) = k(X)$和$k(V) = k(Y)$（@prop:mrat-function-field）。假设1成立，设$\varphi : X_1 \to Y$和$\psi : Y_1 \to X$为其定义域上的映射。
$$ U = \{ p \in X_1 : \varphi(p) \in Y_1 \} , \qquad V = \{ q \in Y_1 : \psi(q) \in X_1 \} . $$
这些集合是开集且非空的。在$U$上，态射$\psi \circ \varphi$在稠密集上与恒等映射一致，因此$\psi(\varphi(p)) = p$对所有$p \in U$成立。于是$\psi(\varphi(p)) \in X_1$，从而$\varphi(p) \in V$。因此$\varphi(U) \subseteq V$，同理可得$\psi(V) \subseteq U$和$\varphi \circ \psi = \mathrm{id}_V$。所以$\varphi : U \to V$是同构。
:::

::: pitfall pit:mrat-open-sets (双有理不等于同构)
双有理代数簇可以有不同的点，也可以有不同的拓扑结构。例如$\mathbb{A}^2$和$\mathbb{P}^2$双有理，$\mathbb{A}^1$和尖点三次曲线也双有理。双有理等价还可以把整条曲线映到一个点，见下一节。
:::

::: check chk:mrat-rational
1. 有理函数$x/y$在$\mathbb{A}^2$上的定义域是什么？$[x : y] : \mathbb{A}^2 \dashrightarrow \mathbb{P}^1$的定义域是什么？
2. 哪个支配有理映射$\mathbb{A}^1 \dashrightarrow \mathbb{A}^1$对应于配备$x \mapsto t + 1/t$的同态$k(x) \to k(t)$？
3. 包含映射$\mathbb{A}^1 \to \mathbb{A}^2$，$t \mapsto (t, 0)$，是有理映射。为什么函数$x/y$在它下面没有拉回？
:::
