---
title: 反变函子
---

有些构造会反转箭头。线性映射$T \colon V \to W$给出对偶映射$T' \colon W^{*} \to V^{*}$，它从目标空间的对偶空间指向源空间的对偶空间。集合映射$f \colon X \to Y$将$Y$的子集拉回为$X$的子集。这样的规则是反范畴上的函子。

## 定义

::: definition def:fnt-contravariant (反变函子)
一个从$\mathcal{C}$到$\mathcal{D}$的**反变函子**是函子$F \colon \mathcal{C}^{\mathrm{op}} \to \mathcal{D}$。
:::

::: lean def:fnt-contravariant
:::

展开来说，逆变函子将每个对象$X$分配为一个对象$F(X)$，并将每个$f \colon X \to Y$的$\mathcal{C}$映射为一个态射$F(f) \colon F(Y) \to F(X)$，使得
$$ F(1_X) = 1_{F(X)} , \qquad F(g \circ f) = F(f) \circ F(g) . $$
复合的顺序被反转了，因为$g \circ f$在$\mathcal{C}$中是$f \circ g$在$\mathcal{C}^{\mathrm{op}}$中。在@def:fnt-functor意义上被称为函子的，当需要强调差异时称为协变的。

## 例子

::: example ex:fnt-contravariant (反变函子)
1. *对偶空间。* 将一个定义在$V$上的向量空间$K$映射到其对偶空间$V^{*}$，并将线性映射$T \colon V \to W$映射到其对偶映射$T' \colon W^{*} \to V^{*}$，$T'(\varphi) = \varphi \circ T$（A2，@def:dual-map）。则$(S \circ T)'(\varphi) = \varphi \circ S \circ T = T'(S'(\varphi))$，因此$(S \circ T)' = T' \circ S'$，且$1_V' = 1_{V^{*}}$。这是一个函子$\mathsf{Vect}_K^{\mathrm{op}} \to \mathsf{Vect}_K$。
2. *逆像。* 将集合 $X$ 映射到 $\mathcal{P}(X)$，将映射 $f \colon X \to Y$ 映射到映射 $\mathcal{P}(Y) \to \mathcal{P}(X)$，$T \mapsto f^{-1}(T)$。由于 $(g \circ f)^{-1}(T) = f^{-1}(g^{-1}(T))$，这是一个函子 $\mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$，即反变幂集函子。
3. *开集。* 将空间 $X$ 映射到其开集构成的集合，按包含关系排序。连续映射 $f \colon X \to Y$ 给出从 $Y$ 的开集到 $X$ 的开集的映射 $U \mapsto f^{-1}(U)$，且该映射是单调的。这是一个函子 $\mathsf{Top}^{\mathrm{op}} \to \mathsf{Pos}$。
4. *定义在空间上的函数。* 将空间 $X$ 映射到连续函数环 $C(X, \mathbb{R})$，其定义域为 $X \to \mathbb{R}$，运算为逐点加法和乘法。一个连续映射 $f \colon X \to Y$ 给出映射 $C(Y, \mathbb{R}) \to C(X, \mathbb{R})$，$\varphi \mapsto \varphi \circ f$。这是一个环同态，因为 $(\varphi \psi) \circ f = (\varphi \circ f)(\psi \circ f)$。这是个函子 $\mathsf{Top}^{\mathrm{op}} \to \mathsf{CRing}$。
:::

在底数中，对偶映射具有转置矩阵。因此第1部分说明了$(BA)^{\mathsf T} = A^{\mathsf T} B^{\mathsf T}$，A1通过计算元素证明了这一点。@fig:fnt-dual展示了反转操作。@fig:fnt-power-set比较了两个幂集函子在一个映射上的情况：直接像向前传递，逆像向后传递。

::: figure fig:fnt-dual {fig=f6-fnt-dual width=0.85}
对偶空间作为反转箭头的函子。顶部：线性映射 $A \colon U \to V$ 和 $B \colon V \to W$。底部：它们的对偶映射 $A' \colon V^{*} \to U^{*}$ 和 $B' \colon W^{*} \to V^{*}$，以及 $(BA)' = A' B'$。程序验证了定义性质 $(A' \varphi)(u) = \varphi(Au)$ 和法则 $(BA)^{\mathsf T} = A^{\mathsf T} B^{\mathsf T}$，适用于一个 $3 \times 2$ 和一个 $2 \times 3$ 的矩阵，定义在域 $\mathbb{Q}$ 上。
:::

::: figure fig:fnt-power-set {fig=f6-fnt-power-set width=0.9}
两个幂集函子在映射 $f \colon \{1, 2, 3\} \to \{a, b\}$ 上，具有 $f(1) = f(2) = a$ 和 $f(3) = b$。直接像将 $\{1, 2\}$ 映射到 $\{a\}$，逆像将 $\{b\}$ 映射到 $\{3\}$。程序对所有元素个数不超过三个的集合之间的映射，验证了两个函子的法则。
:::

直接像与逆像在保持的运算上有所不同。逆像保持并、交和补集，而直接像仅保持并。因此$T \mapsto f^{-1}(T)$是布尔代数同态，而$S \mapsto f(S)$不是。

## Hom-函子

每一个局部小范畴中的对象都给出两个到$\mathsf{Set}$的函子，每种类型一个。

::: definition def:fnt-hom-functors (Hom-函子)
设$\mathcal{C}$是局部小的，且$X$是$\mathcal{C}$中的一个对象。

1. **同态函子** $\operatorname{Hom}(X, -) \colon \mathcal{C} \to \mathsf{Set}$将 $Y$映射为 $\operatorname{Hom}(X, Y)$，并将 $g \colon Y \to Y'$映射为映射 $h \mapsto g \circ h$。
2. 同态函子 $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ 将 $Y$ 映射到 $\operatorname{Hom}(Y, X)$，将 $f \colon Y' \to Y$ 映射到从 $\operatorname{Hom}(Y, X)$ 到 $\operatorname{Hom}(Y', X)$ 的映射 $h \mapsto h \circ f$。
:::

::: lean def:fnt-hom-functors
:::

这些定律是$\mathcal{C}$的结合律和恒等律：$(g' \circ g) \circ h = g' \circ (g \circ h)$和$1 \circ h = h$。波浪线表示变量的位置。

Hom-函子会返回熟悉的函子。在$\mathsf{Set}$中，$\operatorname{Hom}(\{\ast\}, Y)$与$Y$之间存在双射，且$\operatorname{Hom}(Y, \{0, 1\})$与$\mathcal{P}(Y)$之间存在双射，通过子集的指示函数。在第二个双射下，$h \mapsto h \circ f$是逆像。在$\mathsf{Vect}_K$中，$\operatorname{Hom}(V, K)$是对偶空间，$h \mapsto h \circ T$是对偶映射。在$\mathsf{Grp}$中，$\operatorname{Hom}(\mathbb{Z}, G)$与$G$之间存在双射，因为从$\mathbb{Z}$出发的同态由$1$的像所确定。因此，对偶空间、逆像和基础集合都是以 Hom-函子的形式出现的。第四章研究与 Hom-函子同构的函子。

::: check chk:fnt-contravariant
1. 设$T \colon \mathbb{R}^2 \to \mathbb{R}^2$为绕右角的旋转。$T'$在对偶基下的矩阵是什么？
2. 设$f \colon \mathbb{Z} \to \mathbb{Z}$，$n \mapsto 2n$。计算$3$的倍数所成集合的$f^{-1}$，以及同一集合的直接像。
3. 在$\mathsf{Set}$中，描述$\operatorname{Hom}(\{0, 1\}, Y)$以及映射$h \mapsto g \circ h$对于$g \colon Y \to Y'$的情况。
:::
