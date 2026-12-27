---
title: 域上的二次型
---

本节中，$K$ 是特征不等于 $2$ 的域，$V$ 是 $K$ 上维数为 $n$ 的有限维向量空间。由 @thm:form-polarization，$V$ 上的二次型 $Q$ 唯一确定一个对称双线性型 $B$，满足 $Q(x) = B(x, x)$。且
$$ Q(x + y) = Q(x) + 2B(x, y) + Q(y) . $$ {#eq:lqfm-polar}
$n$ 是 $Q$ 的*秩*。本章中每个二次型都是非退化的，即 $B$ 非退化（@def:form-nondegenerate）。所以 $0$ 是唯一满足对所有 $y \in V$ 都有 $B(x, y) = 0$ 的向量 $x$。

若两个形式等价，即存在线性同构 $\varphi : V \to V'$ 使 $Q'(\varphi(x)) = Q(x)$ 成立，我们记 $Q \cong Q'$。我们记 $Q \perp Q'$ 表示*正交和*，即在 $V \oplus V'$ 上的形式 $Q(x) + Q'(x')$。对 $a_1, \dots, a_n \in K^\times$，令 $\langle a_1, \dots, a_n \rangle$ 为形式 $a_1x_1^2 + \dots + a_nx_n^2$。由 @thm:form-orthogonal-basis，每个形式都等价于这样的*对角形式*。*判别式* $d(Q)$ 是 $B$ 的矩阵的行列式在群 $K^\times/K^{\times 2}$ 中的类。由 @def:form-congruent，它不依赖于基。对对角形式，它就是 $a_1a_2 \cdots a_n$ 的类。我们把 $K^\times/K^{\times 2}$ 中的类和它的元素用同一字母表示，所以 $d(Q) = -1$ 表示 $-1$ 的类等于判别式。

关于子空间有两个常用事实。设 $W \subseteq V$ 是子空间，$B$ 在其上非退化。设 $W^\perp$ 是所有满足对每个 $w \in W$ 都有 $B(x, w) = 0$ 的 $x$ 构成的空间。则 $W \cap W^\perp = 0$ 且 $\dim W + \dim W^\perp = n$（@exr:form-perp-dim）。因此 $V = W \oplus W^\perp$，而 $Q$ 是它在 $W$ 和 $W^\perp$ 上的限制的正交和，这两个限制都非退化。特别地，若 $Q(v) = a \neq 0$，则
$$ Q \cong \langle a \rangle \perp Q' , \qquad d(Q') = a\,d(Q) . $$ {#eq:lqfm-split}
这里$Q'$是$Q$在空间$v^\perp$上的限制。

## 带零点的形式

::: definition def:lqfm-isotropic (各向同性形式、普遍形式、双曲形式)
设$Q$是定义在$V$上的非退化二次型。

1. $Q$ 的*零点*是指满足 $Q(x) = 0$ 的向量 $x \neq 0$。**各向同性形式**是有零点的形式。没有零点的形式是*各向异性*的。
2. 若对某个 $x \in V$ 有 $Q(x) = a$，就说 $Q$ *表示* $a \in K^\times$。**普遍形式**是能表示 $K^\times$ 中每个元素的形式。
3. 设 $H$ 是 $K^2$ 上的形式 $xy$。**双曲形式**是等价于正交和 $H^m = H \perp \dots \perp H$ 的形式，其中 $m \geq 0$，$H$。
:::

::: lean def:lqfm-isotropic
:::

形式$H$的矩阵在对角线上是$0$，其余两个位置是$\frac12$。因此$d(H) = -\frac14 = -1$。由$xy = \bigl(\frac{x + y}2\bigr)^2 - \bigl(\frac{x - y}2\bigr)^2$可知$H \cong \langle 1, -1 \rangle$。

::: proposition prop:lqfm-isotropic (一个零点产生一个双曲部分) {lean="none: Mathlib has isotropic and anisotropic forms, but not the splitting of a hyperbolic plane"}
设 $Q$ 是特征不为 $2$ 的域 $K$ 上的非退化二次型。

1. 若 $Q$ 是各向同性的，则 $Q \cong H \perp Q'$，其中 $Q'$ 的秩为 $n - 2$，并且 $Q$ 是普遍形式。
2. 秩为 $2$ 的形式是各向同性的，当且仅当它的判别式为 $-1$。秩为 $2$ 的各向同性形式都等价于 $H$。
:::

::: proof
1. 设 $Q(e) = 0$，$e \neq 0$。由于 $B$ 非退化，存在 $w$ 使 $B(e, w) \neq 0$。把 $w$ 乘以一个数，可使 $B(e, w) = \frac12$。令 $f = w - Q(w)e$。则 $B(e, f) = \frac12$，$Q(f) = Q(w) - 2Q(w)B(e, w) = 0$。所以 $Q(xe + yf) = 2xyB(e, f) = xy$。向量 $e$ 与 $f$ 线性无关，因为 $B(e, e) = 0$，$B(e, f) \neq 0$。它们张成的空间 $W$ 上，$Q$ 是形式 $H$，它非退化。所以 $V = W \oplus W^\perp$。形式 $H$ 在 $(a, 1)$ 处取值 $a$，所以 $Q$ 是普遍形式。

2. 若 $Q$ 的秩为 $2$ 且各向同性，则由第1部分得 $Q \cong H$，且 $d(Q) = -1$。现在设 $Q = \langle a, b \rangle$，$ab = -c^2$。则 $Q(c, a) = ac^2 + ba^2 = a(c^2 + ab) = 0$。
:::

@fig:lqfm-hyperbolic 说明了 $H$ 在 $\mathbb{R}$ 上的情形。两个域上都有这两条过零点的直线，而且在每个域上，零点只在这两条线上。

::: figure fig:lqfm-hyperbolic {fig=t5-lqfm-hyperbolic width=0.62}
图示：形式 $H = xy$ 在整坐标点 $(x, y)$ 处（坐标从 $-3$ 到 $3$）的取值。该形式只在两条直线上取 $0$，别处都不取。这些曲线为 $xy = 2$ 和 $xy = -2$。每个值 $a \neq 0$ 都会出现，例如在 $(a, 1)$ 处。
:::

::: corollary cor:lqfm-represents (取值的零点，多一个变量) {lean="none: the proof needs the splitting of a hyperbolic plane, which Mathlib does not have"}
设 $Q$ 非退化，$a \in K^\times$。则 $Q$ 表示 $a$ 当且仅当 $Q \perp \langle -a \rangle$ 是各向同性的。
:::

::: proof
若$Q(x) = a$，则$(x, 1)$是$Q(x) - ay^2$的零点。设$(x, y)$为这种形式的零点。若$y \neq 0$，则$Q(y^{-1}x) = a$。若$y = 0$，则$x$是$Q$的零点，且$Q$由@prop:lqfm-isotropic普遍成立。
:::

::: pitfall pit:lqfm-universal (全指性并不意味着各向同性)
形式$x^2 + y^2$在$\mathbb{F}_3$上取值为$1 = 1 + 0$和$2 = 1 + 1$。所以它是全指的，但它没有非平凡零点。它的判别式是$1$，而$-1$在$\mathbb{F}_3$中不是平方数。第二个陷阱是符号：秩为$2$时有零点的条件是$d = -1$，而不是$d = 1$。
:::

## 消去

我们能否从两个等价形式中去掉相同的部分？对于整数这不成立（@exr:lqfm-cancellation-integers）。在域上，维特于1937年证明了这是允许的[@witt1937]。在A2中这是个练习题（@exr:form-witt-cancellation），我们在这里加以证明。

::: theorem thm:lqfm-cancellation (维特消去定理) {lean="none: Mathlib has no Witt cancellation theorem"}
设$K$是特征不等于$2$的域，$Q$、$Q_1$、$Q_2$是$K$上的非退化二次型。若$Q_1 \perp Q \cong Q_2 \perp Q$，则$Q_1 \cong Q_2$。
:::

这就是**维特消去定理**。

::: proof
*计划。* 我们一次消去一个变量。为此，我们需要$V$的一个同构，它保持二次型，并把给定向量映到取值相同的另一个向量。反射可以做到这一点。

*第一步：消去一个变量就够了。* 设$Q \cong \langle a_1, \dots, a_r \rangle$。如果秩为$1$的形式可以消去，那么就可以先消去$\langle a_r \rangle$，再消去$\langle a_{r - 1} \rangle$，依此类推。所以设$Q = \langle a \rangle$。于是存在空间$V$上的形式$F$和向量$v, w \in V$，满足$F(v) = F(w) = a \neq 0$，使得$F$与$v^\perp$上的$Q_1$等价，也与$w^\perp$上的$Q_2$等价。若$\sigma : V \to V$是线性的，满足$F(\sigma(x)) = F(x)$和$\sigma(v) = w$，则$\sigma$把$v^\perp$映满$w^\perp$，且$Q_1 \cong Q_2$。

*第二步：反射。* 设$B$是$F$的双线性型。对满足$F(u) \neq 0$的$u \in V$，令
$$ s_u(x) = x - \frac{2B(x, u)}{F(u)}u . $$ {#eq:lqfm-reflection}
于是$F(s_u(x)) = F(x) - \frac{4B(x, u)^2}{F(u)} + \frac{4B(x, u)^2}{F(u)} = F(x)$。所以$s_u$保持该形式不变。

*第三步：向量$u$。* 由@eq:lqfm-polar得$F(v + w) + F(v - w) = 2F(v) + 2F(w) = 4a \neq 0$。所以这两个数中有一个不是$0$。

若$F(v - w) \neq 0$，取$u = v - w$。有$F(u) = 2a - 2B(v, w) = 2B(v, u)$。所以$s_u(v) = v - u = w$，且$\sigma = s_u$具有所需的性质。

若$F(v + w) \neq 0$，取$u = v + w$。现在$F(u) = 2a + 2B(v, w) = 2B(v, u)$。所以$s_u(v) = v - u = -w$，且$\sigma = -s_u$具有所需的性质。
:::

::: theorem thm:lqfm-decomposition (维特分解) {lean="none: Mathlib has no Witt decomposition"}
设$Q$是域$K$上的非常数二次型，其特征不为$2$。则
$$ Q \cong H^m \perp Q_0 $$ {#eq:lqfm-decomposition}
其中$m \geq 0$是一个数，$Q_0$是各向异性型，它可能是零秩的（秩为$0$）。数$m$和$Q_0$的类由$Q$唯一确定。数$m$是$V$的一个子空间的最大维数，$Q$在该子空间上恒等于$0$。
:::

数$m = m(Q)$是$Q$的**维特指数**，而$Q_0$是它的*各向异性部分*。

::: proof
*存在性。* 若$Q$是各向异性的，取$m = 0$。否则，由@prop:lqfm-isotropic得$Q \cong H \perp Q'$，再对$Q'$继续。秩会不断变小，所以这个过程会停止。

*唯一性。* 设$H^m \perp Q_0 \cong H^{m'} \perp Q_0'$，其中$m \leq m'$。消去$H^m$，得到$Q_0 \cong H^{m' - m} \perp Q_0'$。若$m' > m$，则右边有非平凡零点，而左边没有。所以$m' = m$且$Q_0 \cong Q_0'$。

*子空间。* 在$H^m$中，满足$y_1 = \dots = y_m = 0$的向量构成一个$m$维子空间，$Q$在该子空间上恒等于$0$。现在设$W$是一个$r \geq 1$维子空间，$Q$在它上面恒等于$0$。我们来证明$m \geq r$。设$e_1, \dots, e_r$是$W$的一组基。由于$B$非退化，$V$上的$r$个线性型$B(e_i, \cdot)$线性无关。所以存在向量$w$，使得$B(e_1, w) = \frac12$，且对所有$i > 1$都有$B(e_i, w) = 0$。令$f = w - Q(w)e_1$。与@prop:lqfm-isotropic中一样，$e_1$和$f$张成一个具有形式$H$的空间。由@eq:lqfm-polar，$B$在$W$上恒等于$0$，所以$e_2, \dots, e_r$与$e_1$和$f$都正交。经过$r$步这样的操作后，得到$Q \cong H^r \perp Q'$。由对$Q'$的存在性部分和唯一性，得$m \geq r$。
:::

@fig:lqfm-decomposition展示了这样的分解。

::: figure fig:lqfm-decomposition {fig=t5-lqfm-decomposition width=0.95}
一个维特指数为$3$的形式。三个平面各有一组由零向量组成的基$e_i, f_i$，满足$B(e_i, f_i) = \frac12$。向量$e_1, e_2, e_3$张成一个子空间，形式在该子空间上恒等于$0$。最后一个框里是各向异性部分$Q_0$。
:::

::: example ex:lqfm-four-squares-index (三个域上的四个平方和)
把$Q = \langle 1, 1, 1, 1 \rangle$看作三个域上的形式。

在$\mathbb{R}$上它是各向异性的，所以$m = 0$。在$\mathbb{Q}_5$上存在一个$i$，满足$i^2 = -1$。所以$\langle 1, 1 \rangle$的判别式为$1 = -1$，并且它等价于$H$。因此$Q \cong H^2$，且$m = 2$。

在$\mathbb{Q}_3$上，数$-1$不是平方数，且$\langle 1, 1 \rangle$是各向异性的。但$1 + 1 = 2$，并且对某些$c \in \mathbb{Z}_3$有$2 = -c^2$，因为$-2 \equiv 1 \pmod 3$。所以$\langle 1, 1 \rangle$表示$-1$。由@eq:lqfm-split得$\langle 1, 1 \rangle \cong \langle -1, -1 \rangle$，且$Q \cong \langle 1, 1, -1, -1 \rangle \cong H^2$。所以同样有$m = 2$，尽管$Q$是两个各向异性平面的正交和。
:::

所以，只要知道各向异性型，就知道了$K$上的所有形式。在$\mathbb{R}$上，每个秩$n \geq 1$都有两种各向异性型：$n$个平方之和，以及它的相反数。在$\mathbb{Q}_p$上，各向异性型只有有限种，它们的秩至多为$4$（@sec:lqfm-classification）。

## 对角形式之间的链

一种形式可以有很多对角形式。它们之间是怎样联系起来的？在秩为$2$时有一条简单的规则。若$c = ax^2 + by^2 \neq 0$，则由@eq:lqfm-split，
$$ \langle a, b \rangle \cong \langle c, abc \rangle . $$ {#eq:lqfm-two-entries}
在更高的秩下，反复使用这条规则就足够了。

::: lemma lem:lqfm-chain (链引理) {lean="none: the proof is long and is left to a later pass"}
设$\langle a_1, \dots, a_n \rangle \cong \langle b_1, \dots, b_n \rangle$，其中域的的特征不等于$2$。那么存在一条对角形式的链，从第一个开始，到第二个结束，其中每一步至多把两个项$c_i, c_j$换成$c_i', c_j'$，且满足$\langle c_i, c_j \rangle \cong \langle c_i', c_j' \rangle$。只换一个项的步骤，就是把$c_i$乘以一个平方数。
:::

::: proof
我们对$n$作归纳。当$n = 1$时，有$b_1 = a_1c^2$，一步就够了。设$n \geq 2$。

*把$b_1$移到最前面。* 数$b_1$可以被第一个形式表示。考察所有能从$\langle a_1, \dots, a_n \rangle$出发经链到达的对角形式$\langle c_1, \dots, c_n \rangle$。它们每一个都表示$b_1$。从中选出一个，并在这个形式中选取一个下标互不相同的和$b_1 = c_{i_1}x_1^2 + \dots + c_{i_r}x_r^2$，使得$r$尽可能小。交换两项就是一步，所以可以设$i_j = j$。假设$r \geq 2$。那么$c = c_1x_1^2 + c_2x_2^2$不等于$0$。否则，我们可以去掉这两项，或者在$r = 2$时取$b_1 = 0$。由@eq:lqfm-two-entries，可以把$c_1, c_2$换成$c, c_1c_2c$。现在$b_1 = c \cdot 1^2 + c_3x_3^2 + \dots + c_rx_r^2$只剩下$r - 1$项。这与$r$的选取矛盾。所以$r = 1$，且$b_1 = c_1x_1^2$。再走一步，就把$c_1$换成$b_1$。

*处理其余部分。* 现在有$\langle b_1, c_2, \dots, c_n \rangle \cong \langle b_1, b_2, \dots, b_n \rangle$。由@thm:lqfm-cancellation得$\langle c_2, \dots, c_n \rangle \cong \langle b_2, \dots, b_n \rangle$。归纳假设给出这些形式之间的一条链，并且不涉及$b_1$。
:::

::: example ex:lqfm-chain ($\mathbb{Q}$上的一条链)
@fig:lqfm-chain从三个平方项开始。由于$1 + 1 = 2$，第一步是$\langle 1, 1 \rangle \cong \langle 2, 2 \rangle$。然后由$2 + 1 = 3$得$\langle 2, 1 \rangle \cong \langle 3, 6 \rangle$，由$2 + 3 = 5$得$\langle 2, 3 \rangle \cong \langle 5, 30 \rangle$。最后，$30 + 6 = 36$是平方数，所以$\langle 30, 6 \rangle \cong \langle 1, 180 \rangle \cong \langle 1, 5 \rangle$。我们发现$\langle 1, 1, 1 \rangle \cong \langle 5, 1, 5 \rangle$。这也可以直接看出，因为由$1 + 4 = 5$得$\langle 1, 1 \rangle \cong \langle 5, 5 \rangle$。
:::

::: figure fig:lqfm-chain {fig=t5-lqfm-chain width=0.95}
$\mathbb{Q}$上一条等价对角形式的链。标出的项是前一步改变的两个项。箭头下方是给出第一个新项的平方和，只相差一个平方因子。各项的乘积只相差一个平方因子。
:::

假设关于项$a_1, \dots, a_n$的某个表达式在这样的链的每一步中都不变。那么它只依赖于形式所属的等价类。在@sec:lqfm-hasse中，我们把它用于由符号构成的乘积。

::: check chk:lqfm-forms
1. 求$\langle 1, 1, -1 \rangle$和$\langle 1, 2, 3 \rangle$在$\mathbb{R}$上以及在$\mathbb{Q}_5$上的维特指数。
2. 设$Q$的秩为$n$，维特指数为$m$。证明$2m \leq n$，且$d(Q) = (-1)^m d(Q_0)$。
3. $\langle 2, 3 \rangle \cong \langle 5, 30 \rangle$在$\mathbb{Q}$上成立吗？$\langle 2, 3 \rangle \cong \langle 1, 6 \rangle$在$\mathbb{Q}$上成立吗？
:::
