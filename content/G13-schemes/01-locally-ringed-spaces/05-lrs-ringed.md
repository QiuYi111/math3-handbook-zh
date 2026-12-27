---
title: 环化空间
---

## 定义

::: definition def:lrs-ringed (环化空间)
**环化空间**是一对$(X, \mathcal{O}_X)$，由一个拓扑空间$X$和$X$上的环层$\mathcal{O}_X$组成。层$\mathcal{O}_X$称为$X$的**结构层**。它在$U$上的截面称为$U$上的*函数*，它在$x$处的茎记作$\mathcal{O}_{X,x}$。

一个*环空间之间的态射*$(X, \mathcal{O}_X) \to (Y, \mathcal{O}_Y)$是一对$(f, f^\flat)$，由一个连续映射$f : X \to Y$和一个$Y$上的环层之间的态射组成
$$ f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X . $$
:::

::: lean def:lrs-ringed
:::

因此，对于每个开集$V \subseteq Y$，存在一个环同态$f^\flat_V : \mathcal{O}_Y(V) \to \mathcal{O}_X(f^{-1}(V))$，并且这些同态与限制映射相容。我们把$f^\flat(h)$看作$h$沿$f$的拉回。当函数是映射时，它通常就是$h \circ f$。一般情况下，$f$不能决定$f^\flat$。

由@eq:lrs-stalk-map可知，态射$f^\flat$对每个$x \in X$给出茎上的一个环同态。
$$ f^\flat_x : \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x} , \qquad h_{f(x)} \mapsto f^\flat(h)_x . $$ {#eq:lrs-stalk-ring}

$f : X \to Y$和$g : Y \to Z$的复合给出映射$g \circ f$和同态$\mathcal{O}_Z(V) \to \mathcal{O}_Y(g^{-1}(V)) \to \mathcal{O}_X(f^{-1}(g^{-1}(V)))$。在茎上，这个复合表现为$(g \circ f)^\flat_x = f^\flat_x \circ g^\flat_{f(x)}$。因此，环化空间构成一个范畴。一个态射是同构当且仅当$f$是同胚，且$f^\flat$是层的同构。我们通常把$(X, \mathcal{O}_X)$写作$X$，把$(f, f^\flat)$写作$f$。

## 例

::: example ex:lrs-ringed (五个环化空间)
1. *连续函数。*设$\mathcal{C}_X(U)$是拓扑空间$X$上连续函数$U \to \mathbb{R}$所成的环。那么$(X, \mathcal{C}_X)$是一个环空间。连续映射$f : X \to Y$给出一个态射，其中$f^\flat(h) = h \circ f$。
2. *正则函数。* G7中的每个带函数空间（@def:vspc-space），因而每个预簇，都是带有正则函数层的环化空间。
3. 一个有限集。设$X$有$n$个点，这些点都是开点，设$\mathcal{O}_X(U)$为所有函数$U \to k$所构成的环。这些函数是局部常数，因此$\mathcal{O}_X = \underline{k}$，且$\Gamma(X, \mathcal{O}_X) = k^n$。对于$n = 2$和$1 + 1 \ne 0$，这是抛物线与$y = 1$的交点。
4. *单点。* 一个点上的环层就是一个环$A$。对每个环$A$都得到一个环化空间$(\{\ast\}, A)$。当$A = k[\varepsilon]$时，它是双点。
5. 两点。@ex:lrs-two-point的空间带有环同态$R \to K$。
:::

环$k \times k$在第三个例子中属于两个点，但它也给出只有一个点的环化空间。下一节将排除后一种情形。

::: example ex:lrs-map-from-point (从一个点出发的态射)
设$P = (\{\ast\}, A)$，设$Y$为一个带环空间。一个态射$P \to Y$由一个点$y \in Y$、其像，以及对所有包含$y$的开集$V$相容的环同态$\mathcal{O}_Y(V) \to A$构成。（对于$V$没有$y$时，目标是零环。）这些等价于从余极限的一个同态。因此，一个态射$P \to Y$是由一个点$y$与一个环同态$\mathcal{O}_{Y,y} \to A$构成。对于一个点$Y = (\{\ast\}, B)$，态射$P \to Y$就是反向的环同态$B \to A$。
:::

## 有函数的空间

在一个定义在$k$上的带函数空间$X$中，一个芽$h_x$有值$h(x) \in k$，这给出一个环同态$\mathcal{O}_{X,x} \to k$。该同态是满射，因为存在常值函数。若$h(x) \ne 0$，则由@def:vspc-space的第三个条件，$1/h$是$x$附近的开集$D(h)$上的正则函数，因此$h_x$是单位。若$h(x) = 0$，则$h_x$不是单位，否则$h_x g_x = 1$会给出$0 \cdot g(x) = 1$。因此，值为$0$的芽恰好是非单位元。

在G7中，态射是一种具有性质的映射：其复合式$h \circ \varphi$是正则的。对于带局部环的空间，同态$f^\flat$是一个额外的数据。当$f^\flat$在$k$上是线性的时，这两种概念一致。

::: proposition prop:lrs-functions (带函数的空间是环化空间) {lean="none: the proof is long and is left to a later pass"}
设$k$是一个代数闭域，设$X$和$Y$是G7意义下定义在$k$上的带函数空间。

1. $X$连同其正则函数构成一个环化空间。$\mathcal{O}_X$在$U$上的一个截面是一个函数$U \to k$，并且由它的取值决定。
2. 规则$\varphi \mapsto (\varphi, \varphi^*)$，连同$\varphi^*(h) = h \circ \varphi$，是从带函数空间的态射$X \to Y$到环化空间的态射$(f, f^\flat) : X \to Y$的一个双射；其中，环化空间的态射满足所有同态$f^\flat_V$都是$k$-线性的。
:::

其证明参见@exr:lrs-functions。

::: remark rem:lrs-linear (为何需要线性？)
复共轭是域$\mathbb{C}$的一个自同构。与恒等映射一起，它给出从点$(\{\ast\}, \mathbb{C})$到自身的环化空间态射。它并不具有$(\varphi, \varphi^*)$的形式，并且它不是$\mathbb{C}$-线性的。在第4章中，域$k$是基域，线性性变为态射保持基域这一条件。
:::

::: check chk:lrs-ringed
1. 从$(\{\ast\}, \mathbb{Z})$到$(\{\ast\}, \mathbb{Q})$的态射是什么？另一个方向上的态射又是什么？
2. 设$X$是有限集，配备离散拓扑，且$\mathcal{O}_X = \underline{k}$。$\mathcal{O}_{X,x}$是什么？
3. 给出两个具有相同连续映射的不同环空间态射。
:::
