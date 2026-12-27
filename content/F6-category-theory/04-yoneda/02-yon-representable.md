---
title: 预层与可表示函子
---

函子$\operatorname{Hom}(-, X)$是众多函子$\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$中的一个。本节命名了这类函子的一般类型，并指出那些与同态函子同构的函子。许多常见的构造都属于这一类。

## 预层

::: definition def:yon-presheaf (预层)
设$\mathcal{C}$为一个范畴。在$\mathcal{C}$上的**反演函子**是函子$F \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$。反演函子之间的态射是自然变换。对于一个小范畴$\mathcal{C}$，在$\mathcal{C}$上的反演函子构成函子范畴$[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$（@def:fnt-functor-category）。
:::

::: lean def:yon-presheaf
:::

一个预层为每个对象 $X$ 给出一个集合 $F(X)$，对每个 $f \colon Y \to X$，给出一个反向方向的映射 $F(f) \colon F(X) \to F(Y)$，带有 $F(1_X) = 1_{F(X)}$ 和 $F(g \circ f) = F(f) \circ F(g)$。$F(X)$ 中的元素是 $F$ 在 $X$ 处的元素。一个自然变换 $\alpha \colon F \Rightarrow G$ 对每个 $X$ 有一个映射 $\alpha_X \colon F(X) \to G(X)$，其在 $f \colon Y \to X$ 上的平方为 $\alpha_Y \circ F(f) = G(f) \circ \alpha_X$。我们用 $\operatorname{Nat}(F, G)$ 表示从 $F$ 到 $G$ 的自然变换类。当 $\mathcal{C}$ 较小时，它是一个集合。

::: example ex:yon-presheaves (预层)
1. *Hom-函子。* 对于一个局部小范畴中的每个对象$X$，$\operatorname{Hom}(-, X)$是一个层，满足$\operatorname{Hom}(f, X) \colon h \mapsto h \circ f$(@def:fnt-hom-functors)。
2. *子集与开集。* 反变幂集函子 $\mathcal{P} \colon \mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$将 $f$ 映射为 $T \mapsto f^{-1}(T)$（@ex:fnt-contravariant）。同样地，$X \mapsto \mathcal{T}_X$，即一个空间 $X$ 的开集构成的集合，是定义在 $\mathsf{Top}$ 上的一个预层 $\mathcal{T}$，因为连续映射的逆像将开集映为开集。对偶空间 $V \mapsto V^{*}$ 作为集合，是定义在 $\mathsf{Vect}_K$ 上的一个预层。
3. *右作用。* 一个在$\mathsf{B}G$上的预层是集合$X = F(\ast)$，带有映射$F(g)$，使得$F(g h) = F(h) \circ F(g)$成立。在$x \cdot g = F(g)(x)$下，这表示为$x \cdot (g h) = (x \cdot g) \cdot h$和$x \cdot 1 = x$，即$G$在$X$上的右作用。预层$\operatorname{Hom}(-, \ast)$是$G$自身通过右乘法作用，$h \cdot g = h g$。
4. *图。* 一个在平行对@ex:cat-finite上的预层，包含$u, v \colon 0 \to 1$，是由两个集合$F(0)$和$F(1)$以及两个映射$F(u), F(v) \colon F(1) \to F(0)$构成的。称$F(0)$为顶点，称$F(1)$为边。边$e$从顶点$F(u)(e)$指向顶点$F(v)(e)$。因此，预层是一个有向图，其中允许存在环和两个顶点之间多条边。预层之间的态射是顶点上的映射和边上的映射，且保持每条边的端点。
5. *限制。* 设$X$为一个空间，以其开集的包含关系进行排序。预层$U \mapsto C(U, \mathbb{R})$将$V \subseteq U$映射为函数$C(U, \mathbb{R}) \to C(V, \mathbb{R})$的限制。此情形得名“预层”，第12章将对此进行研究。
:::

## 可表函子

::: definition def:yon-representable (可表函子)
设$\mathcal{C}$是一个局部小范畴。若存在一个对象$A$以及一个自然同构$\alpha \colon \operatorname{Hom}(-, A) \Rightarrow F$，则称$F$在$\mathcal{C}$上的预层是**可表示的**。这对$(A, \alpha)$称为$F$的一个表示，而$A$表示$F$。同样地，若一个函子$G \colon \mathcal{C} \to \mathsf{Set}$与$\operatorname{Hom}(A, -)$对某个对象$A$存在自然同构，则称该函子是可表示的。
:::

::: lean def:yon-representable
:::

同态函子是可表示的，其中$\alpha$是恒等映射。第一个有趣的例子是幂集。

::: proposition prop:yon-power-set (幂集是可以表示的)
反变幂集函子 $\mathcal{P} \colon \mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$ 由 $\{0, 1\}$ 表示。映射 $\alpha_X \colon \operatorname{Hom}(X, \{0, 1\}) \to \mathcal{P}(X)$、$\chi \mapsto \chi^{-1}(1)$ 构成一个自然同构。
:::

::: proof
每一个$\alpha_X$都是双射。它的逆映射将一个子集$S$送至其指示函数，该函数在$S$上为$1$，在$S$上为$0$。关于自然性，设$f \colon Y \to X$和$\chi \colon X \to \{0, 1\}$。则
$$ \alpha_Y(\chi \circ f) = (\chi \circ f)^{-1}(1) = f^{-1}(\chi^{-1}(1)) = \mathcal{P}(f)(\alpha_X(\chi)) . $$
所以$f$的平方是可交换的，而$\alpha$是一个自然同构（@def:fnt-natural-iso）。
:::

::: lean prop:yon-power-set
:::

@fig:yon-representable画出一个三元素集合的双射。同样的证明适用于空间，仅有一个变化：两个点的集合需要一种拓扑，使得$\chi$连续当且仅当$\chi^{-1}(1)$是开集。Sierpiński空间$S = \{0, 1\}$，其开集为$\varnothing$、$\{1\}$和$S$（G1，@ex:tsp-five），就是这种空间。

::: figure fig:yon-representable {fig=f6-yon-representable width=0.85}
@prop:yon-power-set的双射关系对应于$X = \{1, 2, 3\}$。左图：八个$X$的子集，按包含关系排序。右图：八个$\chi \colon X \to \{0, 1\}$的映射，每个写作单词$\chi(1)\chi(2)\chi(3)$，位于子集$\chi^{-1}(1)$的位置。程序验证$\chi \mapsto \chi^{-1}(1)$是双射，并且是自然的：对所有元素个数不超过三个的集合之间的映射$f$，都有$(\chi \circ f)^{-1}(1) = f^{-1}(\chi^{-1}(1))$。
:::

::: proposition prop:yon-sierpinski (开集是映射到谢尔宾斯基空间的函数。)
在 $\mathsf{Top}$ 上的开集预层 $\mathcal{T}$ 由 Sierpiński 空间 $S$ 表示。映射 $\operatorname{Hom}(X, S) \to \mathcal{T}_X$、$\chi \mapsto \chi^{-1}(1)$ 构成一个自然同构。
:::

::: proof
设$\chi \colon X \to S$为任意映射。集合$\varnothing$和$S$的逆像分别为$\varnothing$和$X$，它们都是开集。因此，$\chi$连续当且仅当$\chi^{-1}(1)$是开集。故$\chi \mapsto \chi^{-1}(1)$是从连续映射$X \to S$到$X$的开集的双射，其逆映射为$U$的指示函数。自然性体现在@prop:yon-power-set证明中的计算过程。
:::

::: lean prop:yon-sierpinski
:::

@fig:yon-sierpinski展示了一个包含三个点及其一个开集的集合，其映射关系如$S$所示。

::: figure fig:yon-sierpinski {fig=f6-yon-sierpinski width=0.8}
左图：空间$X = \{a, b, c\}$，其开集为$\varnothing$、$\{a\}$、$\{a, b\}$和$X$，以嵌套方框形式绘制。右图：Sierpiński空间$S$，包含一个开点$1$。开集$U = \{a, b\}$是映射$\chi_U$，由$\chi_U(a) = \chi_U(b) = 1$和$\chi_U(c) = 0$构成，以斜体颜色标出。程序列出了一个三元素集合上的$29$种拓扑，并验证每种拓扑中映射到$S$的连续函数与开集是否通过$\chi \mapsto \chi^{-1}(1)$匹配。
:::

可表函子在协变函子中与在预层中同样常见。在下一个例子中，第1至第3项是协变函子，第4项是预层。

::: example ex:yon-representable (可表函子)
1. *群。* 忘记函子 $U \colon \mathsf{Grp} \to \mathsf{Set}$ 由 $\mathbb{Z}$ 表示。映射 $\operatorname{Hom}(\mathbb{Z}, G) \to U(G)$、$\varphi \mapsto \varphi(1)$ 是双射，因为群同态 $\varphi$ 由 $\varphi(1)$ 决定，且每一个 $g \in G$ 都给出 $n \mapsto g^n$。它是自然的，因为对每个群同态 $\psi \colon G \to G'$ 都有 $\psi(\varphi(1)) = (\psi \circ \varphi)(1)$。
2. *环。* 忘记函子 $\mathsf{CRing} \to \mathsf{Set}$ 由 $\mathbb{Z}[x]$ 表示，由 $\varphi \mapsto \varphi(x)$ 表示。 对于交换环 $R$，存在唯一的同态 $\mathbb{Z} \to R$，且 A4、@prop:pring-universal 可以以唯一的方式扩展为到 $x \mapsto r$ 的同态，对每个 $r \in R$。
3. *空间。* 忘记函子 $\mathsf{Top} \to \mathsf{Set}$ 由具有一个点的空间 $\{\ast\}$ 表示，由 $f \mapsto f(\ast)$ 给出。从一个只有一个点的空间到任意空间的映射都是连续的。
4. *线性形式。* 对偶空间作为在$\mathsf{Vect}_K$上的预层，是$\operatorname{Hom}(-, K)$，因为$V$上的线性形式是线性映射$V \to K$。所以$K$表示它，其中$\alpha$是恒等映射。
:::

下一个例子需要一个两个变量的多项式环的商环。设$\mathbb{Z}[x, x^{-1}]$为环$\mathbb{Z}[x, y]/(xy - 1)$，其中$y$的类是$x$的类的逆。

::: proposition prop:yon-ring-units (单位是可表示的)
将环 $R$ 映射到其单位集 $R^{\times}$（A4, @def:rng-unit），并将同态映射到其限制的函子 $\mathsf{CRing} \to \mathsf{Set}$ 由 $\mathbb{Z}[x, x^{-1}]$ 表示。该双射将 $\varphi$ 映射到 $\varphi(x)$。
:::

::: proof
同态保持$1$，因此它将单位$a$及其逆元$b$映射为单位$\varphi(a)$及其逆元$\varphi(b)$。所以该函子是良定义的。由A4，@prop:rquo-universal，同态$\mathbb{Z}[x, y]/(xy - 1) \to R$等价于核包含$xy - 1$的同态$\Phi \colon \mathbb{Z}[x, y] \to R$。由A4，@prop:pring-universal，对$\mathbb{Z}[x]$和随后对$\mathbb{Z}[x][y]$应用，这样的$\Phi$等价于$R$中的对$(a, b) = (\Phi(x), \Phi(y))$，且满足$ab = 1$。单位恰好有一个逆元，因此这些对对应于$R$的单位$a$。此双射是自然的，因为同态$R \to R'$在两边以相同方式作用于$a$。
:::

::: lean prop:yon-ring-units
:::

在每个例子中，表示由一个元素决定。对于 $\mathcal{P}$，这个元素是 $\{1\}$，它是 $\{0, 1\}$ 中恒等映射的像。对于 $U$ 中的群，这个元素是 $1 \in \mathbb{Z}$，而对于单位，则是 $x$。下一节的 Yoneda 引理将表明这种情况总是成立。

::: check chk:yon-representable
1. 证明在$\mathsf{Set}$上的预层$X \mapsto \mathcal{P}(X) \times \mathcal{P}(X)$由一个含有四个元素的集合表示。
2. 在关于平行对的预层的图中，$\operatorname{Hom}(-, 0)$和$\operatorname{Hom}(-, 1)$的顶点与边是什么？
3. $\{0, 1\}$的哪个子集对应于$\{0, 1\}$在@prop:yon-power-set下的恒等映射？$S$的哪个开集对应于$S$在@prop:yon-sierpinski下的恒等映射？
:::
