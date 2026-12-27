---
title: 普遍性质
---

前面几卷用从对象出发或指向对象的映射来定义若干对象。自由群、多项式环和张量积就是例子。每个定义之后都证明了该对象在同构意义下唯一，而每次证明用的都是同一个论证。本节把这些定义写成表示，并一次性证明唯一性。

## 普遍元素

由 Yoneda 引理，自然变换$\operatorname{Hom}(-, A) \Rightarrow F$就是元素$a \in F(A)$。变换$\alpha^a$把$f \colon Y \to A$送到$F(f)(a)$。它同构当且仅当它的每个映射都是双射，而这是对$(A, a)$的性质。

::: definition def:yon-universal-element (普遍元素)
设$\mathcal{C}$是局部小范畴，$F$是$\mathcal{C}$上的预层。$F$的一个**万有元素**是一个对$(A, a)$，由一个对象$A$和一个元素$a \in F(A)$组成，使得对每个对象$Y$和每个$y \in F(Y)$，都恰有一个态射$f \colon Y \to A$满足$F(f)(a) = y$。对于函子$G \colon \mathcal{C} \to \mathsf{Set}$，万有元素是一个对$(A, a)$，满足$a \in G(A)$，使得对每个$Y$和$y \in G(Y)$，都恰有一个$f \colon A \to Y$满足$G(f)(a) = y$。
:::

::: lean def:yon-universal-element
:::

::: proposition prop:yon-universal (万有元素就是表示)
设$F$是局部小范畴上的预层。对$(A, a)$是$F$的万有元素，当且仅当$\alpha^a \colon \operatorname{Hom}(-, A) \Rightarrow F$是自然同构。所以由$\alpha \mapsto (A, \alpha_A(1_A))$，$F$的表示$(A, \alpha)$与万有元素一一对应。对于函子$\mathcal{C} \to \mathsf{Set}$也一样，用$\operatorname{Hom}(A, -)$。
:::

::: proof
映射$\alpha^a_Y$把$f$送到$F(f)(a)$。所以，$(A, a)$是普遍的，恰好当每个$\alpha^a_Y$都是双射；由@thm:fnt-componentwise-iso，这又恰好当自然变换$\alpha^a$是同构。由@thm:yon-lemma，每个$\alpha \colon \operatorname{Hom}(-, A) \Rightarrow F$恰好是一个$a$的$\alpha^a$，即$a = \alpha_A(1_A)$。协变情形由@cor:yon-covariant同样可得。
:::

::: lean prop:yon-universal
:::

当一个定理说$(A, a)$是某个函子的万有元素时，我们就说$A$连同$a$具有**万有性质**。@sec:yon-representable中的例子都是万有性质。对于幂集，$(\{0, 1\}, \{1\})$是$\mathcal{P}$的万有元素：每个子集$T \subseteq Y$都恰是一个映射$f \colon Y \to \{0, 1\}$下的$f^{-1}(\{1\})$。对于群，$(\mathbb{Z}, 1)$是遗忘函子的万有元素。

## 前面各卷中的普遍性质

下面每个定理都在它所在的卷中证明过。这里把它看作一个万有元素。

::: example ex:yon-universal (普遍性质作为表示)
1. *自由群。* 设$S$为一个集合。函子$\mathsf{Grp} \to \mathsf{Set}$将$G$映射到映射集$S \to G$，并将$\psi$映射到$f \mapsto \psi \circ f$，具有万有元素$(F(S), \iota)$，其中$\iota \colon S \to F(S)$是生成元的包含映射。这即是A3，@thm:pres-universal：对每个映射$f \colon S \to G$，存在唯一的同态$\varphi$，使得$\varphi \circ \iota = f$成立。
2. *多项式环。* 设$R$为交换环。函子$\mathsf{CRing} \to \mathsf{Set}$，$S \mapsto \operatorname{Hom}(R, S) \times S$，有万有元素$(R[x], (\iota, x))$，其中$\iota \colon R \to R[x]$是常值映到常数的包含映射。这是A4，@prop:pring-universal。
3. *分式域。* 设$R$为整环，$\mathcal{F}$为域及环同态构成的范畴。把$K$映到单射同态$R \to K$所成集合的函子$\mathcal{F} \to \mathsf{Set}$有万有元素$(\operatorname{Frac} R, a \mapsto a/1)$。这是A4，@thm:idom-universal。域的同态是单射，因此该函子把态射映为相应集合之间的映射。
4. *商环。* 设$I$是环$R$的理想。把$S$映到满足$I \subseteq \ker \varphi$的同态$\varphi \colon R \to S$所成集合的函子$\mathsf{Ring} \to \mathsf{Set}$有万有元素$(R/I, \pi)$，其中$\pi(a) = a + I$。这是A4，@prop:rquo-universal。
5. *张量积。* 设$V$和$W$为域$K$上的向量空间。将$U$映射到双线性映射$V \times W \to U$的集合的函子$\mathsf{Vect}_K \to \mathsf{Set}$具有万有元素$(V \otimes W, \otimes)$。这便是张量积（A2，@def:tp-tensor-product）的定义。
6. *空间的乘积。* 设$X$和$Y$为空间。在$\mathsf{Top}$上的预层$Z \mapsto \operatorname{Hom}(Z, X) \times \operatorname{Hom}(Z, Y)$有万有元素$(X \times Y, (p_1, p_2))$。集合映射$Z \to X \times Y$由它的两个坐标确定；由G1，@thm:spq-product-universal可知，它连续当且仅当这两个坐标都连续。
7. *商空间。* 设$q \colon X \to Y$为商映射。把$Z$映到在每个集合$q^{-1}(y)$上都取常值的连续映射$g \colon X \to Z$所成集合的函子$\mathsf{Top} \to \mathsf{Set}$有万有元素$(Y, q)$。这是G1，@thm:spq-quotient-universal。
:::

第1至第5部分和第7部分中，函子是协变的，态射$f$从$A$出发。第6部分中它是预层，态射$f$进入$A$。@fig:yon-universal把这四个性质画成同一个三角形：给定的映射$a$、测试映射$y$，以及唯一一个满足$F(f)(a) = y$的态射$f$，用虚线表示。

::: figure fig:yon-universal {fig=f6-yon-universal width=1.0}
四个普遍性质在一个图形中。在每个三角形中，顶部箭头是普遍元素$a$，斜线箭头是测试元素$y$，虚线箭头是将$a$映射到$y$的那个态射。每个面板使用自身卷册的字母。从左到右：自由群在$S$（A3），商环在$R/I$（A4），张量积在$V \otimes W$（A2），以及$X$的一个商空间$Y$（G1）。程序在小数据上验证每个性质。在自由群在$s$和$t$中，当$s \mapsto (1\,2)$和$t \mapsto (1\,2\,3)$属于$S_3$时，长度不超过$3$的约化词的映射保持乘积。对于每个$n \le 6$，存在一个尊重$1$、求和与乘积的映射$\mathbb{Z}/6 \to \mathbb{Z}/n$，当且仅当$n$整除$6$。在$2^{16}$个映射$\mathbb{F}_2^2 \times \mathbb{F}_2^2 \to \mathbb{F}_2$中，恰好$16$个是双线性的，每个对应于$\mathbb{F}_2^4$上的一个线性形式。对于集合$X$上的每一种$355$种拓扑（共四个点），令$q \colon X \to Y$为将两点粘合得到的商空间。则$g \mapsto g \circ q$将从$Y$到Sierpiński空间的连续映射与从$X$中在粘合对上恒定的连续映射一一对应。
:::

## 唯一性，一步到位

前面各卷都证明了自己的对象在同构意义下唯一。Yoneda 引理一步给出了所有这些证明。

::: theorem thm:yon-unique (万有元素是唯一的)
设$F$是局部小范畴上的预层，$(A, a)$和$(B, b)$是$F$的万有元素。恰有一个态射$h \colon A \to B$满足$F(h)(b) = a$，且$h$是同构。对函子$G \colon \mathcal{C} \to \mathsf{Set}$，恰有一个$h \colon A \to B$满足$G(h)(a) = b$，且它是同构。
:::

::: proof
由@prop:yon-universal、$\alpha^a \colon \operatorname{Hom}(-, A) \Rightarrow F$和$\alpha^b \colon \operatorname{Hom}(-, B) \Rightarrow F$可知，这些都是自然同构。因此，$\gamma = (\alpha^b)^{-1} \circ \alpha^a$是从$\operatorname{Hom}(-, A)$到$\operatorname{Hom}(-, B)$的自然同构。由@cor:yon-iso知，$\gamma = \operatorname{Hom}(-, h)$是同构$h \colon A \to B$，满足$h = \gamma_A(1_A)$。则有$\alpha^b_A(h) = \alpha^a_A(1_A)$，即表示$F(h)(b) = a$。若$h' \colon A \to B$也具有$F(h')(b) = a$，则有$\alpha^b_A(h') = \alpha^b_A(h)$，且$h' = h$，因为$\alpha^b_A$是单射的。共变情形与@cor:yon-covariant相同，或可通过将第一种情形应用于$\mathcal{C}^{\mathrm{op}}$得到。
:::

::: lean thm:yon-unique
:::

应用于@ex:yon-universal，该定理说明如下。以$S$为生成元的两个自由群之间，恰有一个保持$S$不变的同构。两个$V$与$W$的张量积之间，恰有一个把$v \otimes w$映到$v \otimes' w$的线性同构，这是A2的第2部分，@thm:tp-universal。两个$X$与$Y$的乘积之间，恰有一个保持投影的映射，且它是同胚。这些以前各有单独的证明，现在每项只需一步。

这一定理也解释了为什么称“那个”自由群或“那个”张量积是合理的。这个对象本身并不唯一，但任意两种选择之间有一个特定的同构；从一种选择出发作出的每一个构造，都可以沿这个同构移到另一种选择上。

::: check chk:yon-universal
1. 把二元多项式环$R[x, y]$写成函子$\mathsf{CRing} \to \mathsf{Set}$的万有元素。
2. $(\{0, 1\}, \{0\})$也是$\mathcal{P}$的万有元素吗？如果是，它与$(\{0, 1\}, \{1\})$之间由@thm:yon-unique引入的同构$h$是什么？
3. 设$X$和$Y$是集合。$X \times Y$连同它的两个投影，是$\mathsf{Set}$上哪个预层的万有元素？
:::
