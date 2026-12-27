---
title: 除数及其类
---

本章中$X$是一个紧致黎曼面，根据定义是连通的，除非我们特别说明。

## 除数与次数

::: definition def:divl-divisor (除子)
紧致黎曼面上的**除子**$X$是一个函数$D \colon X \to \mathbb{Z}$，它在除有限个点外都取$0$。我们将其表示为一个形式和。
$$ D = \sum_{p \in X} n_p \, p , \qquad n_p = D(p) . $$
除子逐点相加，它们构成一个阿贝尔群$\operatorname{Div}(X)$。若所有$n_p \geq 0$，则除子$D$是一个**有效除子**，记为$D \geq 0$。若$D - E \geq 0$，则记$D \geq E$。
:::

::: lean def:divl-divisor
:::

因此，除子是若干点以整数系数构成的有限组合；一个点$p$本身也是一个除子，其系数为$n_p = 1$。群$\operatorname{Div}(X)$是集合$X$上的自由阿贝尔群。与@def:fab-free-abelian的群不同，它的基是无限的，但每个元素只涉及有限个基元素。

::: definition def:divl-degree (除子的次数)
**除子的次数**$D = \sum_p n_p \, p$定义为$\deg D = \sum_p n_p$。
:::

::: lean def:divl-degree
:::

次数是一个同态$\operatorname{Div}(X) \to \mathbb{Z}$。次数为$d$的有效除子就是$d$个点的列表，允许重复，且不计顺序。

::: definition def:divl-principal (主除数)
对于$X$上的非零亚纯函数$f$，其除子$f$是
$$ \operatorname{div} f = \sum_{p \in X} (\operatorname{ord}_p f) \, p . $$ {#eq:divl-div}
形如这样的除子称为**主除子**。
:::

::: lean def:divl-principal
:::

这个和是有限的，因为由@prop:rsurf-identity，$f$的零点与极点没有极限点，而$X$是紧集。由$\operatorname{ord}_p(fg) = \operatorname{ord}_p f + \operatorname{ord}_p g$可得
$$ \operatorname{div}(fg) = \operatorname{div} f + \operatorname{div} g , \qquad \operatorname{div}(1/f) = - \operatorname{div} f . $$ {#eq:divl-div-product}
所以主除子构成$\operatorname{Div}(X)$的一个子群。

::: theorem thm:divl-principal-degree (主除子的度为 0) {lean="none: the proof uses the degree of a holomorphic map between compact surfaces, which Mathlib does not have"}
设$f$和$g$为紧黎曼曲面$X$上的非零亚纯函数。

1. $\deg(\operatorname{div} f) = 0$.
2. $\operatorname{div} f = 0$当且仅当$f$是常数。
3. $\operatorname{div} f = \operatorname{div} g$当且仅当存在非零常数$c \neq 0$使$f = c g$。
:::

::: proof
1. 如果$f$是常数，则$\operatorname{div} f = 0$。否则，$f$是到$\mathbb{P}^1$的非常值全纯映射。$f$在零点处的重数是零点的阶，在极点处的重数是极点的阶。因此，$\deg(\operatorname{div} f)$等于$0$上的点数（按重数计）减去$\infty$上的点数（按重数计）。由@thm:brc-degree，这两个数相等。
2. 若$\operatorname{div} f = 0$，则$f$没有极点，因此在$X$上全纯，并由@thm:rsurf-compact-constant知它是常数。
3. 由@eq:divl-div-product，$\operatorname{div} f = \operatorname{div} g$意味着$\operatorname{div}(f/g) = 0$。现在使用第2部分。
:::

## 线性等价

::: definition def:divl-linear-equivalence (线性等价)
$X$上的除子$D$与$E$称为**线性等价除子**；若$D - E$是主除子，则记为$D \sim E$。商群
$$ \operatorname{Cl}(X) = \operatorname{Div}(X) / \{ \operatorname{div} f \} $$ {#eq:divl-class-group}
（该商群）就是$X$的**除子类群**。
:::

::: lean def:divl-linear-equivalence
:::

由@thm:divl-principal-degree可知，等价的除子次数相同。因此，次数是满同态$\operatorname{Cl}(X) \to \mathbb{Z}$，因为一个点的次数为$1$。它的核是次数为$0$的除子类构成的群$\operatorname{Cl}^0(X)$。知道哪些除子是主除子，就等同于知道$\operatorname{Cl}^0(X)$。群$\operatorname{Cl}(X)$也称$X$的皮卡群，其原因在第5.4节说明。

::: definition def:divl-canonical (典范除子)
$X$上非零亚纯微分$\omega$的除子为$\operatorname{div} \omega = \sum_p (\operatorname{ord}_p \omega) \, p$。形如这样的除子称为**典范除子**。我们用$K$表示一个典范除子。
:::

::: lean def:divl-canonical
:::

由@thm:hodg-functions-exist，$X$上存在非常值亚纯函数$f$，于是$df$是非零亚纯微分。因此，典范除子确实存在。若$\omega$与$\eta$是非零亚纯微分，则$\omega = \varphi \eta$，其中$\varphi$是亚纯函数，且$\operatorname{div} \omega = \operatorname{div} \varphi + \operatorname{div} \eta$（@prop:sdf-quotient）。反之，$\operatorname{div} \varphi + \operatorname{div} \eta$是$\varphi \eta$的除子。所以典范除子在$\operatorname{Cl}(X)$中恰好构成一个类。由@thm:sdf-degree可知，它的次数为$2g - 2$，其中$g$是$X$的亏格。在$\mathbb{P}^1$上，微分$dz$由@eq:sdf-sphere-dz给出$K = - 2 \infty$。在$\mathbb{C}/\Lambda$上，$dz$给出$K = 0$。在$y^2 = x^5 - 1$上，由@eq:divl-dx可以取$K = 2 \infty$。

## 球面上的类

::: proposition prop:divl-sphere-classes (球面上的除子类) {lean="none: divisors on the Riemann sphere need the sphere as a complex manifold, which Mathlib does not have"}
$\mathbb{P}^1$上的两个除子线性等价，当且仅当它们的次数相同。因此，次数是同构$\operatorname{Cl}(\mathbb{P}^1) \to \mathbb{Z}$。
:::

::: proof
等价的除子次数相同。反之，设$D - E = \sum_a n_a \, [a] + n_\infty \, \infty$的次数为$0$，其中$a$取遍$\mathbb{C}$上的有限多个点。函数$f = \prod_a (z - a)^{n_a}$在每个这样的$a$处的阶为$n_a$，在$\infty$处的阶为$- \sum_a n_a = n_\infty$。因此$D - E = \operatorname{div} f$。
:::

因此，$\mathbb{P}^1$上每个次数为$d$的除子都等价于$d \, \infty$。这是球面特有的性质。假设紧致曲面$X$上两个不同的点$p$和$q$线性等价。除子为$q - p$的函数恰好只有一个$1$阶极点，因此由@cor:brc-simple-pole，$X$与$\mathbb{P}^1$双全纯。在其他任何紧致曲面上，两个不同的点都绝不等价。

## 环面上的类

在$X = \mathbb{C}/\Lambda$中，点可以相加。除子$D = \sum_a n_a \, [a]$的和是$\mathbb{C}/\Lambda$中的点$S(D) = \sum_a n_a a$。

::: proposition prop:divl-torus-classes (在环面上的除子类) {lean="none: the proof needs the sum of the zeros minus the poles of an elliptic function, which Mathlib does not have"}
$\mathbb{C}/\Lambda$上的除子$D$是主除子，当且仅当$\deg D = 0$且$S(D) = 0$在$\mathbb{C}/\Lambda$中成立。映射
$$ \mathbb{C}/\Lambda \to \operatorname{Cl}^0(\mathbb{C}/\Lambda) , \qquad a \mapsto \text{class of } [a] - [0] , $$ {#eq:divl-torus-classes}
是一个群同构。
:::

::: proof
*这些条件是必要的。* 设$D = \operatorname{div} f$。若$f$为常数，则$D = 0$。否则由@thm:divl-principal-degree得$\deg D = 0$。将$f$提升为椭圆函数，并选择平行四边形的一个顶点，使得其边界上没有零点或极点。这是可行的，因为零点和极点在有界集合中仅取有限个点。于是@thm:ell-abel表明$S(D) = 0$。

*和为$0$的三个点。* 我们证明
$$ [a] + [b] + [c] \sim 3 [0] \qquad \text{if } a + b + c = 0 . $$ {#eq:divl-three-points}
首先假设$a \neq 0$且$b \neq 0$。满足$\alpha, \beta, \gamma \in \mathbb{C}$的函数$f = \alpha + \beta \wp + \gamma \wp'$构成维数为$3$的空间，因为$1$、$\wp$和$\wp'$在$[0]$处的阶分别为$0$、$-2$和$-3$。条件$f(a) = 0$和$f(b) = 0$（若$a = b$，则为$f(a) = f'(a) = 0$）是两个线性方程。因此存在解$f \neq 0$。它唯一的极点可能是$[0]$，其阶至多为$3$，所以$\operatorname{div} f + 3 [0] \geq 0$。这个除子的次数为$3$，且不小于$[a] + [b]$，因此对某个点$c'$，它是$[a] + [b] + [c']$。由第一步$a + b + c' = 0$，得$c' = c$。

如果三个点中有一个是$0$，则可对点重新命名，使得$a = 0$且$c = - b$。对$b = 0$无需证明。对$b \neq 0$，@eq:divl-wp给出$[b] + [- b] \sim 2 [0]$，我们在等号两边加上$[0]$。

这个映射是同态。设$a, b \in \mathbb{C}/\Lambda$和$c = - a - b$。则@eq:divl-three-points对$a, b, c$和对$c, -c, 0$成立。
$$ [a] + [b] \sim 3 [0] - [c] \sim [a + b] + [0] . $$
所以 $([a] - [0]) + ([b] - [0]) \sim [a + b] - [0]$。

*条件是充分的。* 设$D = \sum_a n_a \, [a]$的次数为$0$。则$D = \sum_a n_a ([a] - [0])$，且由上一步得$D \sim [S(D)] - [0]$。若$S(D) = 0$，则$D \sim 0$，因此$D$是主理想的。同样的公式表明映射@eq:divl-torus-classes是满射的。它也是单射的，因为$[a] - [0]$是主理想当且仅当$a = S([a] - [0]) = 0$。
:::

在环面中，除了次数之外，唯一的障碍是环面上的一个点。@fig:divl-lattice-sum显示了三个点，其和为$0$，这些是某个函数的零点$\alpha + \beta \wp + \gamma \wp'$。对于$g \geq 2$，群$\operatorname{Cl}^0(X)$大于$X$。第七章表明，它是一个复维数为$g$的环面。

::: figure fig:divl-lattice-sum {fig=g6-divl-lattice-sum width=0.62}
一个面积为$\Lambda$、中心为$0$的平行四边形，以及三个点$a$、$b$、$c$，具有$a + b + c = 0$。箭头相加得到$a$和$b$，$c$是$a + b$的对径点。除数$[a] + [b] + [c] - 3 [0]$为主除数。
:::

::: check chk:divl-divisors
1. 设 $D = 2 [1] - 3 [0] + \infty$ 在 $\mathbb{P}^1$ 上。求 $\deg D$，并找出一个满足 $\operatorname{div} f = D$ 的函数 $f$。
2. 在$\mathbb{C}/\Lambda$上，对于哪些$a$是$4 [a] - 4 [0]$主点？这样的点$a$有多少个？
3. 在$y^2 = x^5 - 1$上，证明$2 Q_0 \sim 2 \infty$但$Q_0 \not\sim \infty$。
:::
