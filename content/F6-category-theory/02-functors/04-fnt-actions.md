---
title: 群作用作为函子
---

从一个小型范畴出发的函子，是将该范畴在另一个范畴中描绘出来的图像。当这个小型范畴是一个群时，其图像就是一个群作用。当它是偏序集时，其图像就是一组集合及其之间的映射。本节可视为关于函子的叙述。

## 作用

设$G$是一个群，$\mathsf{B}G$是其只有一个对象$\ast$（@ex:cat-monoid-category）的范畴。一个函子$F \colon \mathsf{B}G \to \mathsf{Set}$给出一个集合$X = F(\ast)$，并对每个$g \in G$，给出一个映射$F(g) \colon X \to X$。

::: proposition prop:fnt-actions (作用是函子)
设$G$是一个群。函子$F \colon \mathsf{B}G \to \mathsf{Set}$等同于群$G$在集合$X = F(\ast)$（A3，@def:act-action）上的作用：该作用是$g \cdot x = F(g)(x)$，而函子是$F(g) = (x \mapsto g \cdot x)$。
:::

::: proof
函子的法则为$F(1) = 1_X$和$F(gh) = F(g) \circ F(h)$。应用于$x$时，它们表现为$1 \cdot x = x$和$(gh) \cdot x = g \cdot (h \cdot x)$，即作用的两个公理。每个$F(g)$都是双射，其逆映射为$F(g^{-1})$，由@prop:fnt-preserves-iso得出。
:::

::: lean prop:fnt-actions
:::

@fig:fnt-action以这种方式描绘了$S_3$作用于$\{1, 2, 3\}$的过程。该函子将一个对象映射到三个点组成的集合，将每个元素映射为其对应的置换。

::: figure fig:fnt-action {fig=f6-fnt-action width=0.85}
$S_3$对三个点的作用，看作函子$\mathsf{B}S_3 \to \mathsf{Set}$。左图：唯一的对象$\ast$，以及它的六个态射中的两个，$s = (1\,2)$和$t = (1\,2\,3)$。右图：$\ast$的像，即集合$\{1, 2, 3\}$，其中$s$画成黑色，$t$画成强调色，作为点上的映射。程序对全部$36$对元素检验$F(gh) = F(g) \circ F(h)$。
:::

同样的阅读方法也适用于其他目标。

::: example ex:fnt-actions (从群出发的函子)
1. 一个函子 $\mathsf{B}G \to \mathsf{Vect}_K$ 对每个 $g$、满足 $\rho(gh) = \rho(g)\rho(h)$，给出一个空间 $V$ 和 $V$ 的线性同构 $\rho(g)$。这是 $G$ 的一个线性表示，即一个同态 $G \to \mathrm{GL}(V)$。对于 $V = K^n$，它是同态 $G \to \mathrm{GL}_n(K)$。
2. 函子$\mathsf{B}G \to \mathsf{Top}$是$G$用同胚在空间上的作用，例如$\mathbb{Z}$用平移作用在$\mathbb{R}$上。
3. 一个函子$\mathsf{B}\mathbb{Z} \to \mathsf{Set}$由双射$F(1)$固定，因为$F(n) = F(1)^n$。所以它是一个带有其自身一个双射的集合。一个函子$\mathsf{B}(\mathbb{N}, +) \to \mathsf{Set}$是带有一个从它自身到自身的映射的集合，该映射不必是双射。
4. 由@ex:fnt-functors的第4部分可知，函子$\mathsf{B}G \to \mathsf{B}H$是同态$G \to H$。函子$\mathsf{B}G \to \mathsf{Grp}$是$G$通过自同构在群$N$上的作用，也就是一个半直积$N \rtimes G$的数据。
:::

## 集合的图示

设$P$为一个偏序集，视为一个范畴。函子$F \colon P \to \mathsf{Set}$为每个$p \in P$给出一个集合$F(p)$，并在$p \le q$成立时给出一个映射$F(p) \to F(q)$。法则说明，映射$p \le p$是恒等映射，而映射$p \le r$是映射$p \le q$与映射$q \le r$的复合。因此，从$F(p)$到$F(r)$的所有路径映射都一致。

::: example ex:fnt-diagrams (从偏序集出发的函子)
1. 偏序集$\mathbb{N}$及其通常的序。函子$\mathbb{N} \to \mathsf{Set}$是一列集合和映射，
$$ X_0 \xrightarrow{f_0} X_1 \xrightarrow{f_1} X_2 \xrightarrow{f_2} \cdots , $$
因为$m \le n$的映射必须是复合$f_{n-1} \circ \dots \circ f_m$。任何一列映射都以这种方式给出一个函子。
2. $\mathsf{2}$这个范畴。一个函子$\mathsf{2} \to \mathsf{Set}$就是一种映射$X_0 \to X_1$。
3. 空间$X$的开集构成的偏序集，按包含排序。规则把$U$对应到连续函数构成的集合$U \to \mathbb{R}$，把$V \subseteq U$对应到从$U$到$V$的限制映射。这颠倒了序。所以它是从这个偏序集的反范畴到$\mathsf{Set}$的函子。第12章把这样的函子叫作预层。
:::

在每种情况下，从小范畴$\mathcal{I}$出发的函子都是目标范畴中形状为$\mathcal{I}$的图示。第5章取这类图示的极限。

::: check chk:fnt-actions
1. 哪个函子$\mathsf{B}G \to \mathsf{Set}$给出$G$通过左乘在自身上的作用？又哪个给出通过共轭在自身上的作用？
2. 一个函子$\mathsf{B}(\mathbb{Z}/2) \to \mathsf{Set}$是一个集合，附加了什么额外结构？
3. 设$F \colon \mathbb{N} \to \mathsf{Set}$取$F(n) = \{0, 1, \dots, n\}$，映射为包含关系。那么$2 \le 5$的映射是什么？
:::
