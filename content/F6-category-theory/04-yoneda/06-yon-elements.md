---
title: 元素范畴
---

$F$的普遍元素是具有从每个元素恰好一个态射的元素。这听起来像一个终对象，且在由$F$的元素构成的范畴中，它确实是一个终对象。

::: definition def:yon-elements (元素范畴)
设$F$是$\mathcal{C}$上的预层。**元素范畴**$\operatorname{el}(F)$的对象是二元组$(X, x)$，其中$X$是$\mathcal{C}$的对象，且$x \in F(X)$。态射$(Y, y) \to (X, x)$是$\mathcal{C}$中的态射$f \colon Y \to X$，满足$F(f)(x) = y$。复合与恒等态射都取自$\mathcal{C}$。对函子$G \colon \mathcal{C} \to \mathsf{Set}$，范畴$\operatorname{el}(G)$有相同的对象，而态射$(X, x) \to (Y, y)$是满足$G(f)(x) = y$的$f \colon X \to Y$。
:::

::: lean def:yon-elements
:::

复合仍是$\operatorname{el}(F)$的态射。若对$g \colon Z \to Y$有$F(f)(x) = y$和$F(g)(y) = z$，则$F(f \circ g)(x) = F(g)(F(f)(x)) = z$。恒等态射$1_X$是$(X, x) \to (X, x)$的态射，因为$F(1_X) = 1_{F(X)}$。这些法则在$\mathcal{C}$中成立，故在此也成立。映射$(X, x) \mapsto X$，$f \mapsto f$，是函子$\operatorname{el}(F) \to \mathcal{C}$。

回顾@sec:eqv-invariance：若每个对象都恰有一个到它的态射，则该对象称为*终对象*；若它到每个对象都恰有一个态射，则称为*始对象*。

::: theorem thm:yon-elements (表示就是终对象) {lean="none: this library has only the form for a covariant functor, not the criterion for representability"}
设 $F$ 是一个在局部小范畴 $\mathcal{C}$ 上的预层。$\operatorname{el}(F)$ 的终对象恰好是 $F$ 的万有元素。因此，$F$ 可表示当且仅当 $\operatorname{el}(F)$ 有一个终对象。对于一个函子 $G \colon \mathcal{C} \to \mathsf{Set}$，$\operatorname{el}(G)$ 的始对象恰好是 $G$ 的万有元素。
:::

::: proof
$\operatorname{el}(F)$中指向$(Y, y) \to (A, a)$这类态射，就是满足$F(f)(a) = y$的态射$f \colon Y \to A$。因此$(A, a)$是终对象，当且仅当对每个$(Y, y)$，这样的$f$恰有一个。这正是@def:yon-universal-element。由@prop:yon-universal可知，$F$可表示，当且仅当它有万有元素。协变情形同理，只需把$\operatorname{el}(G)$中的箭头反向。
:::

由@thm:yon-elements可知，@thm:yon-unique只是一个简单事实的特例：范畴中的两个终对象之间，恰有一个同构。每个终对象到另一个终对象恰有一个态射，到自身也恰有一个态射，即恒等态射。

::: example ex:yon-elements (元素范畴)
1. *幂集。* 对$\mathsf{Set}$上的预层$\mathcal{P}$，$\operatorname{el}(\mathcal{P})$的一个对象是带子集$(Y, T)$的集合。态射$(Y, T) \to (X, S)$是满足$f^{-1}(S) = T$的映射$f$。对象$(\{0, 1\}, \{1\})$是终对象，正如@prop:yon-power-set所说。
2. *群作用。* 设$F$是群$G$在集合$X$上的右作用，即$\mathsf{B}G$上的预层。$\operatorname{el}(F)$的对象是$X$的点，态射$y \to x$是满足$x \cdot g = y$的元素$g$。每个态射都有逆元$g^{-1}$，所以$\operatorname{el}(F)$是群胚，称为*作用群胚*。两个点同构，当且仅当它们在同一轨道中；$x$的自同构构成$x$的稳定子。点$x$是终对象，当且仅当对每个$y$，恰有一个$g$使$x \cdot g$成立。因此$F$可表示，当且仅当该作用是传递的，且所有稳定子都平凡。此时$X$就是$G$作用于自身的复本，即$\operatorname{Hom}(-, \ast)$。
3. *图.* 设$F$是一个图，即平行对$u, v \colon 0 \to 1$上的预层。$\operatorname{el}(F)$的对象是顶点$(0, p)$和边$(1, e)$。除恒等态射外，每个边$e$有两个从顶点到它的态射：$u$来自其源点，$v$来自其目标点。一个顶点$(0, p)$是终对象，当且仅当它是唯一的元素，此时$F$是图$\operatorname{Hom}(-, 0)$，有一个顶点且没有边。一条边是终对象，当且仅当它对每个顶点和每条边都恰好有一个指向它的态射；这仅在$F$是图$\operatorname{Hom}(-, 1)$时成立，该图有两个顶点和一条连接它们的边。
:::

@fig:yon-elements画出了$S_3$作用于三个点的作用群胚。它有三个对象，两两同构，每对对象之间有两个态射。没有终对象，所以该作用不可表示。其稳定子有两个元素，因此它不是$S_3$在自身上的作用。

::: figure fig:yon-elements {fig=f6-yon-elements width=0.85}
左：$S_3$通过$x \cdot g = g^{-1}(x)$作用于$\{1, 2, 3\}$的元素范畴。左图：该作用作为$\mathsf{B}S_3$上的预层，含$s = (1\,2)$和$t = (1\,2\,3)$。右图：作用群胚，有三个对象，态射$s$用墨色表示，$t$用强调色表示。态射$g \colon y \to x$表示$x \cdot g = y$。程序构造元素范畴，得到$18$个态射，每个都可逆，每对对象之间有两个态射，且没有终对象。当$S_3$作用在自身上时，程序得到$36$个态射和六个终对象。
:::

$\mathcal{C}$上预层的元素范畴，是预层的元素与$\mathcal{C}$的态射相遇的地方。第五章用它把每个预层构造为可表预层的余极限。

::: check chk:yon-elements
1. 在图$\operatorname{Hom}(-, 1)$的元素范畴中，哪个对象是终对象？
2. 对于遗忘函子 $U \colon \mathsf{Grp} \to \mathsf{Set}$，证明 $(\mathbb{Z}, 1)$ 在 $\operatorname{el}(U)$ 中是初始的。
3. 设$G = \mathbb{Z}/4$在自身上右作用，又通过$x \cdot g = x + g \bmod 2$作用于集合$\{0, 1\}$。这个作用中，每个元素范畴有多少个终对象？
:::
