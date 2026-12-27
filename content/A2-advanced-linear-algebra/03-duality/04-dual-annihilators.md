---
title: 消零子
---

$V$的子空间$W$可以从内部描述，即用张成它的向量来描述；也可以从外部描述，即用在它上面为零的线性泛函来描述。$\mathbb{R}^3$中的平面$x + y + z = 0$就是用外部方式给出的：它是某个线性泛函为零的点集。本节研究外部描述。

## 子空间的消零子

::: definition def:dual-annihilator (消零子)
设$W$是$V$的一个子空间。$W$的**消零子**是在$W$上恒为零的所有函数组成的集合：
$$ W^0 = \{ \varphi \in V^{*} : \varphi(w) = 0 \text{ for all } w \in W \} . $$
:::

::: lean def:dual-annihilator
:::

$W^0$ 是 $V^{*}$ 的子空间：若 $\varphi$ 和 $\psi$ 在 $W$ 上为零，则 $\varphi + \psi$ 和 $c\varphi$ 也为零。有两种情形是显然的：$\{0\}^0 = V^{*}$，以及 $V^0 = \{0\}$。子空间越大，泛函必须满足的条件就越多，所以零化子越小：若 $W_1 \subseteq W_2$，则 $W_2^0 \subseteq W_1^0$。

::: example ex:dual-annihilator-line (R^3 中直线的消零子)
设$L$是$\mathbb{R}^3$中由$w = (1, 1, 1)$张成的直线。函数$\varphi(x, y, z) = ax + by + cz$在$L$上恒为零，当且仅当$\varphi(w) = a + b + c = 0$。所以$L^0$是行向量空间$(a, b, c)$中的平面$a + b + c = 0$。它的维数是2，以$\varphi_1 = x - y$和$\varphi_2 = y - z$为基。$\varphi_1$和$\varphi_2$的核是过$L$的两个平面，而$L$是它们的交集。
:::

@fig:dual-annihilator画出了这个例子的两侧。左侧是这条直线以及包含它的两个平面。右侧是函数组成的平面$L^0$。$L^0$上的每个点都是一个函数，它的核是过$L$的平面。

::: figure fig:dual-annihilator {fig=a2-dual-annihilator width=1}
直线及其零化子。(a) 由$(1, 1, 1)$在$V = \mathbb{R}^3$中张成的直线$L$，以及$\varphi_1 = x - y$和$\varphi_2 = y - z$的核，即两个包含$L$的平面。(b) 满足$a + b + c = 0$的线性函数$ax + by + cz$构成的平面$L^0$，画在$V^{*}$的坐标$(a, b, c)$中，并标出点$\varphi_1$和点$\varphi_2$。
:::

## 消零子的维数

在例子中，$\dim L + \dim L^0 = 1 + 2 = 3$。这对有限维空间的每个子空间都成立。最简洁的证明通过商空间$V/W$。

::: theorem thm:dual-annihilator-dimension (消零子的维数)
设$W$是$V$的子空间，设$q \colon V \to V/W$是商映射。则$\psi \mapsto \psi \circ q$是同构。
$$ (V/W)^{*} \cong W^0 . $$
如果$V$是有限维的，则
$$ \dim W + \dim W^0 = \dim V . $$ {#eq:dual-annihilator-dimension}
:::

::: proof
对于$(V/W)^{*}$中的$\psi$，函数$\psi \circ q$在$W$上为零，因为$q$是零。所以映射$\psi \mapsto \psi \circ q$映入$W^0$，并且是线性的。它是单射：如果$\psi \circ q = 0$，则$\psi$在每个陪集$q(v)$上都是零，所以$\psi = 0$。它是满射：在$W$上为零的函数$\varphi$由@thm:quo-universal可分解为$\varphi = \bar{\varphi} \circ q$。在有限维时，@thm:dual-basis和@thm:quo-dimension给出$\dim W^0 = \dim (V/W)^{*} = \dim V/W = \dim V - \dim W$。
:::

::: lean thm:dual-annihilator-dimension
:::

$W^0$的基可以从$V$的一个适当基直接写出。由$b_1, \dots, b_n$，把$W$的基$b_1, \dots, b_k$扩充为$V$的基，并令$\varphi_1, \dots, \varphi_n$为对偶基。则$\varphi_{k+1}, \dots, \varphi_n$是$W^0$的一个基。一个 level 3 的练习要求证明这一点。在@ex:dual-annihilator-line中，$\mathbb{R}^3$的基$(1, 1, 1)$、$(0, 1, 1)$、$(0, 0, 1)$的对偶基是$x$、$y - x$、$z - y$，后两个张成$L^0$。

## V 的子空间和对偶空间的子空间

消零子把$V$的子空间变成$V^{*}$的子空间。反过来，一组函数$S$有一个公共零点集
$$ Z(S) = \{ v \in V : \varphi(v) = 0 \text{ for all } \varphi \in S \} , $$
，即$V$的一个子空间。对一组行向量，$Z(S)$是以这些行向量为系数的齐次方程组的解集。在有限维时，这两个操作互为逆操作。

::: proposition prop:dual-annihilator-match (V 的子空间和对偶空间的子空间相互对应)
设$V$的维数为$n$。则$W \mapsto W^0$把$V$的子空间与$V^{*}$的子空间一一对应。它的逆映射是$U \mapsto Z(U)$。它反转包含关系，把维数$k$映射为维数$n - k$，并且
$$ (W_1 + W_2)^0 = W_1^0 \cap W_2^0 , \qquad (W_1 \cap W_2)^0 = W_1^0 + W_2^0 . $$
:::

::: proof
首先，$Z(W^0) = W$。$W$中的每个向量都是$W^0$的公共零点，因此$W \subseteq Z(W^0)$。若$v \notin W$，则在$V/W$中$v + W \neq 0$。把@prop:dual-evaluation-injective应用于$V/W$，可知$(V/W)^{*}$中存在$\psi$，使得$\psi(v + W) \neq 0$。于是$\psi \circ q$属于$W^0$，且在$v$处不为零，故$v \notin Z(W^0)$。

接下来，对$V^{*}$的每个子空间$U$，有$Z(U)^0 = U$。$U$中的每个泛函在$Z(U)$上恒为零，因此$U \subseteq Z(U)^0$。关于维数，把@thm:dual-annihilator-dimension应用于$V^{*}$中的$U$：$\dim U^0 = n - \dim U$，其中$U^0$属于$V^{**}$。@thm:dual-double-dual的求值映射$E$是同构，且$E(v)$属于$U^0$当且仅当$v$属于$Z(U)$。所以$\dim Z(U) = n - \dim U$，再由@eq:dual-annihilator-dimension得$\dim Z(U)^0 = \dim U$。$Z(U)^0$中与它维数相同的子空间就是它本身。

所以这两个映射互为逆映射。一个泛函在$W_1 + W_2$上恒为零，当且仅当它在$W_1$和$W_2$上都恒为零，这就给出了第一个公式。第二个是三级练习题。
:::

::: lean prop:dual-annihilator-match
:::

这个命题就像一本词典。在$V$中，维数为$k$的子空间，等同于在$V^{*}$中维数为$n - k$的子空间：也就是把它刻画出来的方程组所构成的空间。在$\mathbb{R}^3$中，直线对应着泛函的超平面，平面则对应着泛函的直线。$V$中维数大的子空间只需要少数几个方程。

::: pitfall pit:dual-annihilator-not-complement (零化子不是正交补)
在$\mathbb{R}^n$中取点积时，$W^0$的行与矩阵A1的正交补空间$W^{\perp}$中的向量分量相同。但$W^0$位于$V^{*}$中，$W^{\perp}$位于$V$中。在$\mathbb{F}_2$上，由$(1, 1)$张成的直线$W$满足$W^{\perp} = W$，因为$(1, 1) \cdot (1, 1) = 0$，所以$W \cap W^{\perp} \neq 0$。零化子没有这样的问题。$W^0$是$V^{*}$中泛函$x + y$所在的直线，维数公式在任意域上都成立。$W \cap W^0$的问题不会出现，因为二者位于不同的空间。
:::

::: check chk:dual-annihilators
1. 求平面$W = \{(x, y, z) : x - 2y + z = 0\}$在$\mathbb{R}^3$中的零化子的一组基。
2. 设$W$是$(1, 0, 1, 0)$和$(0, 1, 0, 1)$在$\mathbb{R}^4$中的张成。$\dim W^0$是什么？
3. $\{0\}^0$和$V^0$是什么？它们的维数公式如何表示？
:::
