---
title: 连续性
---

本章中，$X$、$Y$和$Z$是拓扑空间（@def:tsp-topology），映射$f \colon X \to Y$是任意函数。对于$V \subseteq Y$，其原像为$f^{-1}(V) = \{ x \in X : f(x) \in V \}$。原像保持并集、交集和补集：$f^{-1}(\bigcup_i V_i) = \bigcup_i f^{-1}(V_i)$、$f^{-1}(\bigcap_i V_i) = \bigcap_i f^{-1}(V_i)$和$f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$。

::: definition def:tmap-continuous (连续映射)
当对$Y$的每个开集$V$，$f^{-1}(V)$都在$X$中是开集时，映射$f \colon X \to Y$是**连续的**。
:::

::: lean def:tmap-continuous
:::

当$X$和$Y$是度量空间并具有各自的度量拓扑时，由@thm:mcont-open-preimage（即用开集刻画连续性的定理）可知，这就是 N3 中的连续性。所以，N3 证明连续的每个映射，例如$\mathbb{R}^n$上关于坐标的多项式，在这里也是连续的。

::: example ex:tmap-sierpinski (西尔宾斯基空间上的映射)
设$S = \{ 0, 1 \}$为西尔宾斯基空间，其开集为$\varnothing$、$\{ 1 \}$和$S$。在四个映射$S \to S$中，恒等映射和两个常值映射是连续的。交换$0$和$1$的映射不连续：开集$\{ 1 \}$的原像是$\{ 0 \}$，它不是开集。
:::

还有两种情况不用证明。如果$X$具有离散拓扑，那么每个映射$X \to Y$都连续，因为$X$的每个子集都是开集。如果$Y$具有平凡拓扑，那么每个映射$X \to Y$都连续，因为$\varnothing$和$Y$的原像分别是$\varnothing$和$X$。从$(X, \mathcal{T})$到$(X, \mathcal{T}')$的恒等映射连续，当且仅当每个$\mathcal{T}'$-开集都是$\mathcal{T}$-开集，也就是当$\mathcal{T}$比$\mathcal{T}'$更细时（@def:tsp-finer）。

N3 还定义了在一点处的连续性。用邻域（@def:tsp-neighbourhood）代替球，该定义依然成立。

::: definition def:tmap-continuous-at (一点处的连续性)
一个映射$f \colon X \to Y$在$x \in X$处连续，当且仅当对于$f(x)$的每一个邻域$V$，都存在$x$的一个邻域$U$，使得$f(U) \subseteq V$成立。
:::

::: lean def:tmap-continuous-at
:::

::: theorem thm:tmap-equivalent-forms (连续性的等价形式)
对于映射$f \colon X \to Y$，这些陈述是等价的。

1. 映射$f$是连续的。
2. 每个$Y$中闭集的原像在$X$中都是闭集。
3. 映射$f$在$X$的每一点处连续。
4. 对于拓扑$Y$（@def:tsp-basis）的一个基$\mathcal{B}$，每个满足$B \in \mathcal{B}$的集合$f^{-1}(B)$都是开集。
:::

::: proof
(1) 与 (2) 等价，因为$f^{-1}(Y \setminus F) = X \setminus f^{-1}(F)$，而一个集合是闭集当且仅当它的补集是开集。

(1) 推出 (3)。设 $V$是 $f(x)$的一个邻域。它包含一个开集 $W$，满足 $f(x) \in W$。则 $U = f^{-1}(W)$是开集且满足 $x$，因此它是 $x$的一个邻域，且 $f(U) \subseteq W \subseteq V$。

(3) 推出 (1)。设$V$在$Y$中是开集，并设$x \in f^{-1}(V)$。那么$V$是$f(x)$的一个邻域，所以$x$的某个邻域$U$满足$f(U) \subseteq V$。取开集$O_x$使得$x \in O_x \subseteq U$。于是$O_x \subseteq f^{-1}(V)$，而$f^{-1}(V)$是开集族$O_x$的并，因此是开集。

(1) 推出 (4)，因为基的每个元素都是开集。(4) 推出 (1)：每个开集$V$都是$\mathcal{B}$中元素的并$\bigcup_i B_i$，所以$f^{-1}(V) = \bigcup_i f^{-1}(B_i)$是开集。
:::

::: lean thm:tmap-equivalent-forms
:::

形式 (4) 意味着只需检验少数开集。对于映射$f \colon X \to \mathbb{R}$，开区间构成一组基，所以当每个$f^{-1}((a, b))$都是开集时，$f$连续。@exr:tmap-closure-image给出另一种形式：$f$连续当且仅当对每个$A \subseteq X$都有$f(\overline{A}) \subseteq \overline{f(A)}$（@def:tsp-closure）。

::: check chk:tmap-continuity
1. 设 $X = \{ a, b \}$，其开集为 $\varnothing$、$\{ a \}$ 和 $X$。哪些映射 $X \to \mathbb{R}$ 是连续的？
2. 证明：从$\mathbb{R}$出发，配备余有限拓扑到自身的每一个单射映射都是连续的。
3. 证明$f \colon X \to Y$在$x$连续，当且仅当对每个$f(x)$的邻域$V$，$f^{-1}(V)$都是$x$的邻域。
:::
