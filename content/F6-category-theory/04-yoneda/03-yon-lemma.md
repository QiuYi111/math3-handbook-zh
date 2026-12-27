---
title: Yoneda引理
---

从同态函子出发的自然变换看起来是个大对象：范畴中每个对象上有一个映射，每个态射有一个方块。本节说明它其实只是一个元素。这就是**Yoneda引理**。证明让元素$1_X$走过一个方块，和@thm:yon-cayley的证明一样。

## 引理

设$F$是定义在$\mathcal{C}$上的预层，设$X$是某个对象。自然变换$\alpha \colon \operatorname{Hom}(-, X) \Rightarrow F$有一个分量$\alpha_X \colon \operatorname{Hom}(X, X) \to F(X)$，且$\operatorname{Hom}(X, X)$有一个特殊元素$1_X$。

::: theorem thm:yon-lemma (Yoneda引理)
设$\mathcal{C}$是一个局部小范畴，设$F$是$\mathcal{C}$上的预层，设$X$是$\mathcal{C}$中的一个对象。

1. 映射
$$ \theta \colon \operatorname{Nat}(\operatorname{Hom}(-, X), F) \to F(X) , \qquad \alpha \mapsto \alpha_X(1_X) , $$
是双射。它的逆映射把$x \in F(X)$送到变换$\alpha^x$，其分量为$\alpha^x_Y(f) = F(f)(x)$，其中$f \colon Y \to X$。
2. 设$\mathcal{C}$是小范畴。则$\theta$对$X$和$F$都是自然的。对$h \colon X' \to X$，以及对预层之间的态射$\beta \colon F \Rightarrow G$，
$$ \theta(\alpha \circ \operatorname{Hom}(-, h)) = F(h)(\theta(\alpha)) , \qquad \theta(\beta \circ \alpha) = \beta_X(\theta(\alpha)) . $$
:::

::: lean thm:yon-lemma
:::

这里$\operatorname{Hom}(-, h) \colon \operatorname{Hom}(-, X') \Rightarrow \operatorname{Hom}(-, X)$是变换$g \mapsto h \circ g$。它是自然的，因为$h \circ (g \circ f) = (h \circ g) \circ f$。

::: proof
证明分为五个步骤。

1. *$\alpha^x$是自然的。* 设$x \in F(X)$，$g \colon Y' \to Y$。对$f \colon Y \to X$，
$$ F(g)(\alpha^x_Y(f)) = F(g)(F(f)(x)) = F(f \circ g)(x) = \alpha^x_{Y'}(f \circ g) , $$
因为$F$反转复合。右边是$\alpha^x_{Y'}$作用于$\operatorname{Hom}(g, X)(f)$，所以$g$对应的方块可交换。
2. *$\theta(\alpha^x) = x$.* 根据定义，$\theta(\alpha^x) = \alpha^x_X(1_X) = F(1_X)(x) = x$。
3. *每个$\alpha$都是$\alpha^x$，其中$x = \theta(\alpha)$。* 设$\alpha$是自然的，$f \colon Y \to X$。对$f$，$\alpha$的方块说明$\alpha_Y(h \circ f) = F(f)(\alpha_X(h))$对所有$h \in \operatorname{Hom}(X, X)$成立。取$h = 1_X$：
$$ \alpha_Y(f) = F(f)(\alpha_X(1_X)) = F(f)(\theta(\alpha)) = \alpha^{\theta(\alpha)}_Y(f) . $$
4. *$\theta$是双射。* 第2步和第3步说明$x \mapsto \alpha^x$是$\theta$的右逆和左逆。
5. *自然性。* 对$h \colon X' \to X$，变换$\alpha \circ \operatorname{Hom}(-, h)$把$1_{X'}$送到$\alpha_{X'}(h)$。由第3步，这等于$F(h)(\theta(\alpha))$。对$\beta \colon F \Rightarrow G$，变换$\beta \circ \alpha$把$1_X$送到$\beta_X(\alpha_X(1_X)) = \beta_X(\theta(\alpha))$。
:::

第3步就是全部想法，@fig:yon-lemma把它画了出来。$\alpha$关于$f$的方块，把元素$1_X$一边送到$f$，另一边送到$\theta(\alpha)$。方块可交换，所以$\alpha_Y(f)$由$\theta(\alpha)$决定。@thm:yon-cayley的证明中的右乘法，起的是映射$\operatorname{Hom}(f, X)$的作用。

::: figure fig:yon-lemma {fig=f6-yon-lemma width=0.85}
证明的方块。左：$\alpha \colon \operatorname{Hom}(-, X) \Rightarrow F$关于$f \colon Y \to X$的自然性方块。右：同一方块在元素层面的样子。恒等映射$1_X$沿上边送到$x = \alpha_X(1_X)$，沿左边送到$f$，所以$\alpha_Y(f) = F(f)(x)$。程序在平行对构型上取$200$个随机图作为预层，列出从$\operatorname{Hom}(-, 0)$到$\operatorname{Hom}(-, 1)$的每个自然变换，并逐一验证这个等式。
:::

第2部分的两个方程说明两个方块可交换，一个对应态射$h$，一个对应预层之间的态射$\beta$。@fig:yon-naturality画出了这两个方块。换句话说：$\theta$不依赖于对象和预层的命名方式。

::: figure fig:yon-naturality {fig=f6-yon-naturality width=0.9}
$\theta$的自然性。左：在$X$中，对应$h \colon X' \to X$。右：在$F$中，对应$\beta \colon F \Rightarrow G$。每个方块左侧的竖直映射，与$\operatorname{Hom}(-, h)$和$\beta$复合。程序检验这两个方块：在平行对构型上分别取$h = u$和$h = v$的随机图预层，以及在随机图之间由搜索找到的$10$个态射$\beta$。
:::

## 例子

该引理在每个范畴中形式不同。

::: example ex:yon-lemma (四个范畴中的Yoneda引理)
1. *群。* 设$\mathcal{C} = \mathsf{B}G$，设$F$是$G$在集合$Y$上的右作用，如@ex:yon-presheaves。预层$\operatorname{Hom}(-, \ast)$是$G$配以右乘法，自然变换是满足$\sigma(h g) = \sigma(h) \cdot g$的映射$\sigma \colon G \to Y$。引理说，由$\sigma(g) = \sigma(1) \cdot g$可知$\sigma$由$\sigma(1)$决定，且每个$y \in Y$都给出一个。当$Y = G$时，这就是@thm:yon-cayley。
2. *偏序集。* 设$P$是偏序集，$D$是下集。设$F(y)$在$y \in D$时有一个元素，否则没有元素。由于$D$是下集，这是一个预层。自然变换$\operatorname{Hom}(-, x) \Rightarrow F$对每个$y \le x$是从一个单元素集合到$F(y)$的映射。当$\mathord{\downarrow} x \subseteq D$时这样的映射有一个，否则没有。引理说：这样的自然变换存在，当且仅当$x \in D$。
3. *图。* 在平行对中，$\operatorname{Hom}(-, 0)$是只有一个顶点且没有边的图，$\operatorname{Hom}(-, 1)$是两个不同顶点之间有一条边的图。从第一个图到图$F$的态射选取图$F$的一个顶点。从第二个图到图的态射选取一条边及其两个端点。引理说明了同样的内容：$F(0)$是顶点的集合，$F(1)$是边的集合。
4. *集合。* 设 $\mathcal{C} = \mathsf{Set}$ 和 $F = \mathcal{P}$。自然变换 $\operatorname{Hom}(-, X) \Rightarrow \mathcal{P}$ 与子集 $S \subseteq X$ 相匹配。针对 $S$ 的变换将 $f \colon Y \to X$ 映射到 $f^{-1}(S)$。
:::

$F = \operatorname{Hom}(-, Y)$的情形重要到需单独列出。它是下一节的基础。

::: corollary cor:yon-hom (同态函子之间的变换)
设$\mathcal{C}$是局部小范畴。每个自然变换$\alpha \colon \operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, Y)$都等于$\operatorname{Hom}(-, h)$，即与$h$复合；且这样的态射$h \colon X \to Y$恰好只有一个，即$h = \alpha_X(1_X)$。
:::

::: proof
由@thm:yon-lemma，$\alpha = \alpha^h$，其中$h \in \operatorname{Hom}(X, Y)$恰好有一个，即$h = \alpha_X(1_X)$。对$f \colon Z \to X$，$\alpha^h_Z(f) = \operatorname{Hom}(f, Y)(h) = h \circ f$。所以$\alpha^h = \operatorname{Hom}(-, h)$。
:::

::: lean cor:yon-hom
:::

## 协变形式

关于$\mathcal{C}$的每个命题，都有一个关于$\mathcal{C}^{\mathrm{op}}$（@thm:cat-duality）的对偶命题。函子$G \colon \mathcal{C} \to \mathsf{Set}$是$\mathcal{C}^{\mathrm{op}}$上的预层，且$\operatorname{Hom}_{\mathcal{C}^{\mathrm{op}}}(-, A) = \operatorname{Hom}_{\mathcal{C}}(A, -)$。所以该引理还有第二种形式。

::: corollary cor:yon-covariant (共变杨氏引理)
设$\mathcal{C}$是局部小范畴，$G \colon \mathcal{C} \to \mathsf{Set}$是函子，$A$是对象。映射$\alpha \mapsto \alpha_A(1_A)$是从$\operatorname{Nat}(\operatorname{Hom}(A, -), G)$到$G(A)$的双射。它的逆映射把$a \in G(A)$送到变换，其分量为$f \mapsto G(f)(a)$，其中$f \colon A \to Y$。
:::

::: proof
把@thm:yon-lemma用于$\mathcal{C}^{\mathrm{op}}$上的预层$G$和对象$A$。$\mathcal{C}$中的态射$f \colon A \to Y$就是$\mathcal{C}^{\mathrm{op}}$中的态射$Y \to A$，而$G$把它送到$G(f)$。
:::

::: lean cor:yon-covariant
:::

协变形式回答了一个关于运算的问题。设$U \colon \mathsf{Grp} \to \mathsf{Set}$是遗忘函子。自然变换$\tau \colon U \Rightarrow U$对每个群给出一个映射$\tau_G \colon G \to G$，且对每个同态$\psi$满足$\psi(\tau_G(g)) = \tau_{G'}(\psi(g))$。映射$g \mapsto g^n$就是这样的运算。还有别的吗？由@ex:yon-representable，$U \cong \operatorname{Hom}(\mathbb{Z}, -)$。所以这些运算通过@cor:yon-covariant与$U(\mathbb{Z}) = \mathbb{Z}$中的元素对应，对应$n$的运算是$g \mapsto g^n$。在所有群上定义、并与所有同态交换的一元运算，都是幂运算。

::: check chk:yon-lemma
1. 对$\mathsf{Set}$上的预层$\mathcal{P}$，取$X = \{1, 2, 3\}$。写出$S = \{1, 2\}$对应的变换$\alpha^S$，并写出它在映射$f \colon \{a, b\} \to X$、$f(a) = 1$、$f(b) = 3$处的取值。
2. 设$F$是有一个顶点和两个环的图。从$\operatorname{Hom}(-, 1)$到$F$的图态射有多少个？
3. 由@cor:yon-covariant可知，从遗忘函子$\mathsf{CRing} \to \mathsf{Set}$到自身的自然变换共有多少个？描述它们。
:::
