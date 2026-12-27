---
title: 构造连续映射
---

大多数映射都是由更简单的映射构造出来的。本节给出这些规则。规则与N3中相同，证明更简短。

::: proposition prop:tmap-composition (常值映射、恒等映射与复合)
每个常值映射$X \to Y$以及$X$的恒等映射都是连续的。如果$f \colon X \to Y$和$g \colon Y \to Z$是连续的，那么$g \circ f$也是连续的。
:::

::: proof
取值为$c$的常值映射，其原集是$X$或$\varnothing$，视$c \in V$是否成立而定。恒等映射下，$V$就是$V$的原像。对$Z$中的开集$W$，有$(g \circ f)^{-1}(W) = f^{-1}(g^{-1}(W))$，且$g^{-1}(W)$是开集，所以它在$f$下的原像也是开集。
:::

::: lean prop:tmap-composition
:::

设$A$是$X$的子集。形如$U \cap A$的集合（其中$U$是$X$中的开集）构成$A$上的一个拓扑。第三章研究这种拓扑，即子空间拓扑，这里用它来处理限制映射。$A$的闭集是形如$F \cap A$的集合，其中$F$在$X$中是闭集，因为$A \setminus (U \cap A) = (X \setminus U) \cap A$。

如果$f \colon X \to Y$连续且$A \subseteq X$，那么限制$f|_A$也连续，因为$(f|_A)^{-1}(V) = f^{-1}(V) \cap A$。如果$f(X) \subseteq B \subseteq Y$，那么以$B$为目标空间的映射$f$连续，因为$V \cap B$的原像是$f^{-1}(V)$。所以，我们可以缩小连续映射的定义域和目标空间，或扩大目标空间，并保持连续性。

下一个定理将给定在$X$各部分上的映射粘合起来，如@fig:tmap-pasting所示。

::: theorem thm:tmap-pasting (粘合引理)
设$X = A \cup B$，其中$A$和$B$在$X$中是闭集。设$f \colon A \to Y$和$g \colon B \to Y$是连续映射，且$f = g$在$A \cap B$上。则映射$h \colon X \to Y$在$A$上等于$h = f$，在$B$上等于$h = g$，它是连续的。对$X$由闭集组成的有限覆盖，以及对$X$的任意开覆盖，结论同样成立。
:::

::: proof
我们证明两个闭集的情形；@exr:tmap-pasting-proof处理其余情形。设$F$在$Y$中是闭集。则$h^{-1}(F) = f^{-1}(F) \cup g^{-1}(F)$。集合$f^{-1}(F)$在$A$中是闭集，因此它是$C \cap A$一个闭集$C$的$X$，且在$X$中是闭集，因为它是两个闭集的交集。同样地，$g^{-1}(F)$在$X$中是闭集。所以$h^{-1}(F)$是两个闭集的并集，因而也是闭集。
:::

::: figure fig:tmap-pasting {fig=g1-tmap-pasting width=0.95}
(a) 在闭集$A = [0, 1]$上取值为$x$的映射，与在闭集$B = [1, 2]$上取值为$2 - x$的映射，在$1$处取值相同，粘合后的映射连续。(b) 映射$0$定义在$A = [0, 1)$上，映射$1$定义在$B = [1, 2]$上：每一部分上的映射都是连续的，但$A$不是闭集，粘合后的映射在$1$处发生跳跃。
:::

粘贴引理对无限闭覆盖不成立：集合$\{ x \}$在$\mathbb{R}$中是闭集，并且覆盖整个空间，每个映射在这些集合上都是连续的。图@fig:tmap-pasting的（b）部分说明，当某一部分不是闭集时，该引理仍然不成立。

子基（@def:tsp-subbasis）给出的检验比基更简单。

::: proposition prop:tmap-subbasis-test (子基判别法)
设$\mathcal{S}$是$Y$的拓扑的一个子基。映射$f \colon X \to Y$连续，当且仅当对每个$S \in \mathcal{S}$，$f^{-1}(S)$都是开集。
:::

::: proof
这个条件是必要的，因为每个$S \in \mathcal{S}$都是开集。反过来，由@prop:tsp-subbasis-generates可知，$Y$的每个开集都是$\mathcal{S}$中元素的有限交的并。原像保持并和交，所以开集的原像是若干开集的有限交的并，因此是开集。
:::

::: lean prop:tmap-subbasis-test
:::

开射线$(a, \infty)$和$(-\infty, b)$构成$\mathbb{R}$的一个子基。所以，$f \colon X \to \mathbb{R}$连续，当且仅当对所有$a$和$b$，集合$\{ f > a \}$和$\{ f < b \}$都是开集。@exr:tmap-subbasis-order用到了这个判别法。

::: check chk:tmap-building
1. 设当$x \le 0$时$f(x) = x$，当$x \ge 0$时$f(x) = x^2$。证明$f \colon \mathbb{R} \to \mathbb{R}$连续。
2. 设$R$是$\mathbb{R}$，其开集为$\varnothing$、$\mathbb{R}$以及$(a, \infty)$式的集合，其中$a \in \mathbb{R}$。证明从$\mathbb{R}$（带通常拓扑）到$R$的恒等映射连续，而从$R$到$R$的映射$x \mapsto -x$不连续。
3. 用两个既不是开集也不是闭集的不交集合覆盖$\mathbb{R}$，在它们上分别给出连续映射，使粘合后的映射不连续。
:::
