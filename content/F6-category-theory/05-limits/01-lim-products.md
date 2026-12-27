---
title: 积与和
---

最简单的普遍性质涉及一个对象，或两个并列的对象。本节在一般范畴中命名这些性质，并在集合、群、环、向量空间、空间和偏序集等情形中发现它们。在每种情况下，该对象在同构意义下是唯一的，且所有情形的证明完全相同。

## 终端对象与初始对象

第三章曾简要提及这些对象（@sec:eqv-invariance）。下面给出它们的定义。

::: definition def:lim-terminal (终端对象与初始对象)
设 $\mathcal{C}$ 为一个范畴。$\mathcal{C}$ 中的对象 $T$ 是一个**终对象**，当每个对象 $X$ 恰好有一个态射 $X \to T$。$I$ 是一个**始对象**，当每个对象 $X$ 恰好有一个态射 $I \to X$。
:::

::: lean def:lim-terminal
:::

$\mathcal{C}$的初始对象是$\mathcal{C}^{\mathrm{op}}$的终端对象。因此，每一个关于终端对象的陈述，通过对偶原理（@thm:cat-duality），都可转化为一个关于初始对象的陈述。

::: example ex:lim-terminal (终端对象与初始对象)
1. *集合。* 每个只有一个元素的集合$\{\ast\}$在$\mathsf{Set}$中是终集，因为唯一的映射$X \to \{\ast\}$是常值映射。空集是始集，因为唯一的映射$\varnothing \to X$是空映射。
2. *群。* 费尔马群 $\{1\}$ 是 $\mathsf{Grp}$ 中的终对象和始对象。一个同态 $\{1\} \to G$ 必须将 $1$ 映射到 $1$。零空间在 $\mathsf{Vect}_K$ 中也是终对象和始对象，理由相同。
3. *环。* 零环 $\{0\}$ 是 $\mathsf{Ring}$ 中的终对象。环 $\mathbb{Z}$ 是初始对象：一个同态 $\mathbb{Z} \to R$ 将 $1$ 映射到 $1$，因此它将 $n$ 映射到 $n \cdot 1$。
4. *空间。* 一个点在$\mathsf{Top}$中是终端，空空间是初始的。
5. *偏序集。* 在偏序集的范畴中，两个对象之间至多存在一个态射。因此，$x$是终对象当且仅当$y \le x$对所有$y$成立，即当且仅当$x$是最大元素。初始对象是最小元素。偏序集$\mathbb{Z}$既没有最小元素，也没有最大元素。
:::

::: proposition prop:lim-terminal-unique (终端对象是唯一的)
设$T$和$T'$是某个范畴的终端对象。存在唯一的态射$T \to T'$，且它是同构。对于两个初始对象也成立。
:::

::: proof
设$f \colon T \to T'$和$g \colon T' \to T$为唯一的态射。则$g \circ f$和$1_T$均为态射$T \to T$。由于$T$是终对象，因此这样的态射只有一个，所以$g \circ f = 1_T$。同样地，$f \circ g = 1_{T'}$成立。因此$f$是同构，并且是唯一的态射$T \to T'$。初始对象的情况是上述命题的对偶陈述。
:::

::: lean prop:lim-terminal-unique
:::

## 乘积

两个集合的积自带两个投影，进入该积的映射是一对映射。定义保持这一性质并省略了元素。

::: definition def:lim-product (积与和)
设 $\mathcal{C}$ 为一个范畴，设 $(X_i)_{i \in I}$ 为一个以集合 $I$ 为索引的对象族。一族对象的**范畴积**是对象 $P$ 以及投影态射 $p_i \colon P \to X_i$，使得满足以下条件：对每个对象 $T$ 以及每个族的态射 $f_i \colon T \to X_i$，存在唯一一个态射 $u \colon T \to P$，使得对所有 $i$ 都有 $p_i \circ u = f_i$。

一个**余积**是某个族的物体$S$，带有形如$\iota_i \colon X_i \to S$的态射，即包含映射，使得对每个族$f_i \colon X_i \to T$，都存在唯一一个$v \colon S \to T$，满足对所有$i$都有$v \circ \iota_i = f_i$。
:::

::: lean def:lim-product
:::

我们用$\prod_i X_i$表示一个积，用$\coprod_i X_i$表示一个余积。对于两个对象，我们用$X \times Y$和$X \sqcup Y$表示。一对$f$、$g$的态射$u$是$\langle f, g \rangle \colon T \to X \times Y$，态射$v$是$[f, g] \colon X \sqcup Y \to T$。$\mathcal{C}$中的余积是$\mathcal{C}^{\mathrm{op}}$中的积。

空族的乘积是一个对象$P$，从每个$T$恰好有一个态射，因为该族的$f_i$是空的。因此它是一个终对象。同样地，空族的余积是一个初始对象。一族的两个乘积彼此同构，且存在唯一一个保持投影的同构。证明见@prop:lim-terminal-unique，而@sec:lim-general则对所有极限统一证明了这一点。

@fig:lim-product画出两个集合的性质图。

::: figure fig:lim-product {fig=f6-lim-product width=0.85}
两个集合的积。左图：两个映射$f \colon T \to X$和$g \colon T \to Y$恰好通过投影$p_1$和$p_2$由一个映射$\langle f, g \rangle$（虚线表示）因子化。右图：$X = \{a, b\}$、$Y = \{1, 2, 3\}$和$X \times Y$作为六个点组成的网格，其中$p_1$和$p_2$分别从列和行读出。该程序检验了这两个集合以及所有元素个数不超过三个的集合$T$是否满足该性质。它还检验了具有六个元素且映射到$X$和$Y$的集合不满足该性质。
:::

::: example ex:lim-products (六类商品)
1. *集合。* 卡尔特积 $X \times Y$ 配合两个投影，是 $\mathsf{Set}$ 中的一个积。对于 $f \colon T \to X$ 和 $g \colon T \to Y$，映射 $u(t) = (f(t), g(t))$ 满足 $p_1 \circ u = f$ 和 $p_2 \circ u = g$。它是唯一的，因为这两个方程确定了 $u(t)$ 的两个坐标。同样的证明适用于一个族，其中 $\prod_i X_i$ 是一族 $(x_i)_{i \in I}$ 的集合。
2. *群。* 直积 $G \times H$ (A3, @def:sdp-direct-product) 是 $\mathsf{Grp}$ 中的一个积。投影是同态。对于同态 $f$ 和 $g$，集合上的映射 $\langle f, g \rangle$ 是同态，因为 $(f(st), g(st)) = (f(s), g(s)) (f(t), g(t))$。它是唯一的，因为它是唯一的集合映射。
3. *环。* 乘积环 $R \times S$(A4, @def:rcrt-product-ring) 是 $\mathsf{Ring}$中的一个乘积，由相同的证明可得。它的单位元是 $(1, 1)$，且 $\langle f, g \rangle$将 $1$映射到它。
4. *向量空间。* 空间$V \times W$中的数对，以坐标方式定义运算，是$\mathsf{Vect}_K$中的积，再次具有$\langle f, g \rangle (t) = (f(t), g(t))$。
5. *空间。* 集合$X \times Y$配备乘积拓扑是一个$\mathsf{Top}$中的乘积。投影映射是连续的，一个映射进入$X \times Y$是连续的，当且仅当两个坐标都是（G1，@thm:spq-product-universal）。在无限乘积（G1，@def:spq-box）上，盒拓扑也使投影映射连续，但它不满足该性质：对角映射$\mathbb{R} \to \mathbb{R}^{\mathbb{N}}$的坐标是连续的，但在该拓扑下它本身不连续。
6. *偏序集（Posets）。* 在偏序集中，一对态射$t \to x$和$t \to y$表示$t$是$x$和$y$的下界。因此，$x$和$y$的乘积是一个下界$p$，并且对每个下界$t$，都有$t \le p$。它是最大下界$x \wedge y$。在$12$的因数按整除关系构成的偏序集（@ex:cat-divisors）中，$4$和$6$的乘积是$\gcd(4, 6) = 2$。
:::

在前五种情形中，乘积的底层集合就是各底层集合的乘积。@sec:lim-preservation说明了这一规律。乘积不一定存在。在$\{0, 1\}$中，$0$与$1$之间没有序关系，而$0$与$1$没有乘积，因为它们没有下界。@sec:lim-construction表明，域的范畴中，$\mathbb{F}_2$与$\mathbb{F}_3$没有乘积。

## 余积

余积是对偶概念，且在不同范畴之间差异更大。

::: example ex:lim-coproducts (五个范畴中的余积)
1. *集合。* 不相交并集$X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$（带有$\iota_1(x) = (x, 1)$和$\iota_2(y) = (y, 2)$）是$\mathsf{Set}$中的余积。给定$f \colon X \to T$和$g \colon Y \to T$，映射$[f, g]$在第一个副本上等于$f$，在第二个副本上等于$g$，而方程$v \circ \iota_1 = f$和$v \circ \iota_2 = g$在每个副本上唯一确定了$v$。$2$元集合与$3$元集合的余积有$5$个元素，乘积有$6$个元素。
2. *阿贝尔群。* 直和$A \oplus B$（即群$A \times B$，带有$\iota_1(a) = (a, 0)$和$\iota_2(b) = (0, b)$）是$\mathsf{Ab}$中的余积。给定同态$f \colon A \to C$和$g \colon B \to C$，映射$[f, g](a, b) = f(a) + g(b)$是同态，因为$C$是阿贝尔群。它是唯一的，因为$(a, b) = \iota_1(a) + \iota_2(b)$。向量空间的直和以同样的方式是$\mathsf{Vect}_K$中的余积。
3. *群。* 设$G$和$H$为群。它们的自由积$G \ast H$是具有呈现（A3，@def:pres-presentation）的群，其生成元是$G \sqcup H$的元素，其关系来自$G$的乘积关系和$H$的乘积关系。对$g, g' \in G$中的元素，这些关系即$[g][g'] = [g g']$，对$H$也是如此。由这些关系可知，映射$\iota_1(g) = [g]$和$\iota_2(h) = [h]$都是同态。设$\varphi \colon G \to K$和$\psi \colon H \to K$为同态。对$x \in G$中的元素，把$[x]$送到$\varphi(x)$；对$y \in H$中的元素，把$[y]$送到$\psi(y)$。这个生成元映射保持关系，因为$\varphi$和$\psi$都是同态。于是，由 von Dyck 定理（A3，@thm:pres-dyck）可知，恰好存在一个同态$[\varphi, \psi]$将其扩张。因此，$G \ast H$是$\mathsf{Grp}$中的余积。
4. *空间。* 赋予两个嵌入映射以最终拓扑的不交并集$X \sqcup Y$是$\mathsf{Top}$中的余积。从它出发的映射连续，当且仅当它的两个限制都连续（G1，@thm:tmap-final-universal）。
5. *偏序集。* 与乘积对偶地，在偏序集中，$x$和$y$的余积是最小上界$x \vee y$。在$12$的因数中，它是最小公倍数。
:::

在$\mathsf{Grp}$中，积与余积相距甚远。群$\mathbb{Z} \times \mathbb{Z}$是阿贝尔群。群$\mathbb{Z} \ast \mathbb{Z}$是两个生成元$a$和$b$上的自由群。原因是，从$\mathbb{Z} \ast \mathbb{Z}$到$K$的同态，等价于从$K$中取一对元素；同样，从以$a$和$b$为生成元的自由群出发的同态，也等价于取一对元素。于是，由@thm:yon-unique可知这两个群同构。所以，在$\mathbb{Z} \ast \mathbb{Z}$中$ab \ne ba$。群$\mathbb{Z}/2 \ast \mathbb{Z}/2$是无限的，尽管两个因子都是有限的。让$s(x) = -x$和$t(x) = 1 - x$作用在$\mathbb{Z}$上。二者阶数都是$2$，因此各自给出一个从$\mathbb{Z}/2$到$\mathbb{Z}$的双射群的同态，而$[s, t]$是从$\mathbb{Z}/2 \ast \mathbb{Z}/2$到该群的同态。这两个生成元的乘积的像是$s \circ t \colon x \mapsto x - 1$，其阶为无限。所以，生成元的乘积在$\mathbb{Z}/2 \ast \mathbb{Z}/2$中也是无限阶。

## 一个物体，两种角色

在$\mathsf{Ab}$中，直和既是积又是余积，且用的是同一个对象$A \times B$。@fig:lim-coproduct把它画在集合的不交并集旁边。

::: figure fig:lim-coproduct {fig=f6-lim-coproduct width=0.9}
左：$\mathsf{Set}$中的余积。集合$X$和$Y$通过$\iota_1$和$\iota_2$进入$X \sqcup Y$，给定两个映射$f \colon X \to T$和$g \colon Y \to T$，恰好有一个映射$[f, g]$（虚线）使平方交换。右：在$\mathsf{Ab}$中，直和$A \oplus B$有包含映射$\iota_1$、$\iota_2$和投影映射$p_1$、$p_2$，因此它既是积又是余积。程序对$X = \{a, b\}$、$Y = \{1, 2, 3\}$以及至多含三个元素的每个$T$检查$X \sqcup Y$的性质，并对到$\mathbb{Z}/n$的同态检查$\mathbb{Z}/2 \oplus \mathbb{Z}/3$，其中$n \le 6$成立。程序还检查方程$p_1 \iota_1 = 1$、$p_2 \iota_1 = 0$、$p_1 \iota_2 = 0$、$p_2 \iota_2 = 1$和$\iota_1 p_1 + \iota_2 p_2 = 1$。
:::

@fig:lim-coproduct中的方程刻画了这种情况。设$A$、$B$和$S$为阿贝尔群，同态为$\iota_1 \colon A \to S$、$\iota_2 \colon B \to S$、$p_1 \colon S \to A$和$p_2 \colon S \to B$。假设$p_1 \iota_1 = 1_A$、$p_2 \iota_2 = 1_B$、$p_2 \iota_1 = 0$、$p_1 \iota_2 = 0$和$\iota_1 p_1 + \iota_2 p_2 = 1_S$成立。则$(S, p_1, p_2)$是积。给定$f \colon T \to A$和$g \colon T \to B$，态射$u = \iota_1 f + \iota_2 g$满足$p_1 u = f$和$p_2 u = g$。若$u'$是另一个这样的态射，则$u' = (\iota_1 p_1 + \iota_2 p_2) u' = \iota_1 f + \iota_2 g = u$。对偶证明表明，$(S, \iota_1, \iota_2)$是余积。第九章把这样的对象称为双积，它是阿贝尔范畴的基础。

在$\mathsf{Set}$、$\mathsf{Grp}$和$\mathsf{Top}$中，积与余积不同。在$\mathsf{Ab}$中，无穷积与无穷余积也不同。族$(\mathbb{Z})_{n \in \mathbb{N}}$的余积是只有有限个非零项的序列构成的子群，$[f_n]$把$(a_n)$送到$f_n(a_n)$的有限和。该群是可数的，而积$\mathbb{Z}^{\mathbb{N}}$不是，因此二者不同构。

::: check chk:lim-products
1. 找出具有最小元素而没有最大元素的偏序集所构成的范畴的终对象和初对象。
2. 在$\mathsf{Set}$中，写出从$\mathbb{Z}$到$\mathbb{Z} \times \mathbb{Z}$的映射$\langle f, g \rangle$，其两个分量分别为$f(t) = t^2$和$g(t) = t + 1$。
3. 在$12$的因数中，求$3$和$4$的积与余积。
:::
