---
title: 标量
---

为什么在@sec:mnct-opening的每个例子中，单位元的自同态都互相交换？集合$\operatorname{End}(I)$上有两种乘法。一种是复合$s \circ t$，另一种来自$s \otimes t$。交换律@eq:mnct-interchange把两者联系起来，这就足够了。

## 一个集合上的两种乘法

::: theorem thm:mnct-eckmann-hilton (Eckmann-Hilton论证)
设$S$是一个集合，上有两种乘法$\cdot$和$\star$。设$e$是$\cdot$的双边单位元，$e'$是$\star$的双边单位元。假设
$$ (a \star b) \cdot (c \star d) = (a \cdot c) \star (b \cdot d) $$ {#eq:mnct-two-products}
对所有$a, b, c, d \in S$成立。那么$e = e'$，两种乘法相同，而且这种乘法既可交换又可结合。
:::

::: proof
首先我们比较单位：
$$ e = e \cdot e = (e \star e') \cdot (e' \star e) = (e \cdot e') \star (e' \cdot e) = e' \star e' = e' . $$
从现在起，$e$是两种运算的单位元。对$a, b \in S$，
$$ a \cdot b = (a \star e) \cdot (e \star b) = (a \cdot e) \star (e \cdot b) = a \star b , $$
$$ a \cdot b = (e \star a) \cdot (b \star e) = (e \cdot b) \star (a \cdot e) = b \star a . $$
所以对所有$a$和$b$都有$a \cdot b = a \star b = b \star a$，乘法可交换。对于结合律，我们把@eq:mnct-two-products用于两种运算（两种运算都取作乘法）：
$$ (a \cdot b) \cdot c = (a \cdot b) \cdot (e \cdot c) = (a \cdot e) \cdot (b \cdot c) = a \cdot (b \cdot c) . $$
:::

这是**Eckmann-Hilton论证**。@fig:mnct-eckmann-hilton将其表示为一种运动。请注意，我们并未假设结合律。

::: figure fig:mnct-eckmann-hilton {fig=f14-mnct-eckmann-hilton width=0.95}
Eckmann-Hilton 论证。并排的方块用$\cdot$相乘，上下叠放的方块用$\star$相乘。由交换律，四个方块组成的正方形，无论先乘列还是先乘行，值都相同。标有$e$的方块是空白。因此，$a$可以从$b$上方移到$b$下方，五个正方形的值不变。
:::

## 单位元的自同态

::: corollary cor:mnct-scalars (标量构成一个交换幺半群)
设$\mathcal{C}$是单子范畴。对$s, t \in \operatorname{End}(I)$，
$$ s \circ t = t \circ s = \lambda_I \circ (s \otimes t) \circ \lambda_I^{-1} . $$
所以$\operatorname{End}(I)$是以复合为乘法的交换幺半群。
:::

::: proof
设$s \cdot t = s \circ t$，$s \star t = \lambda_I \circ (s \otimes t) \circ \lambda_I^{-1}$。加法$\cdot$的单位元是$1_I$。它也是$\star$的单位元：$\lambda$的自然性给出$1_I \star t = t$。$\rho$的自然性给出$\rho_I \circ (s \otimes 1_I) \circ \rho_I^{-1} = s$，而它就是$s \star 1_I$，因为由@thm:mnct-kelly有$\rho_I = \lambda_I$。$\otimes$的交换律给出
$$ (a \star b) \circ (c \star d) = \lambda_I \circ ((a \circ c) \otimes (b \circ d)) \circ \lambda_I^{-1} = (a \circ c) \star (b \circ d) . $$
所以@thm:mnct-eckmann-hilton适用。
:::

@sec:mnct-opening的三个陈述就是这一推论分别对集合、向量空间和函子的情形。$\operatorname{End}(I)$的元素称为**单子范畴的标量**。对$K$-向量空间、表示和矩阵，标量就是$K$的元素。在$\mathsf{Rel}$中有两个标量：空关系和恒等关系，乘法是“且”。

## 两种作用

在单子范畴中，态射与标量相乘有两种方式。对$s \in \operatorname{End}(I)$和$f \colon A \to B$，设
$$ s \cdot f = \lambda_B \circ (s \otimes f) \circ \lambda_A^{-1} , \qquad f \cdot s = \rho_B \circ (f \otimes s) \circ \rho_A^{-1} . $$ {#eq:mnct-actions}
两者都是态射 $A \to B$。由交换律和 $\lambda$的自然性，第一个是
$$ s \cdot f = (s \cdot 1_B) \circ f = f \circ (s \cdot 1_A) . $$ {#eq:mnct-left-action}
所以$1_I \cdot f = f$，且$(s \circ t) \cdot f = (s \cdot 1_B) \circ (t \cdot 1_B) \circ f = s \cdot (t \cdot f)$。幺半群$\operatorname{End}(I)$从左边作用于$\operatorname{Hom}(A, B)$，也从右边以同样方式作用。对线性映射，两种作用一致。一般情况下也如此吗？

::: proposition prop:mnct-two-actions (两种作用不相同)
存在这样一个单子范畴，其中有对象$A$和标量$s$，使得$s \cdot 1_A \neq 1_A \cdot s$。在$(\mathbb{C}, \mathbb{C})$-双模范畴中，设$A = \overline{\mathbb{C}}$是群$\mathbb{C}$，作用为
$$ c \cdot z = cz , \qquad z \cdot c = z \bar{c} \qquad (c \in \mathbb{C}, \ z \in \overline{\mathbb{C}}) . $$
设$s$为作用于$I = \mathbb{C}$上的标量$z \mapsto iz$。则$s \cdot 1_A$是乘以$i$，$1_A \cdot s$是乘以$-i$。
:::

::: proof
$\overline{\mathbb{C}}$上的两种作用可交换，所以它是双模。映射$s$是双模态射，因为$i(czd) = c(iz)d$。现在跟踪元素$z \in \overline{\mathbb{C}}$。从左作用，
$$ z \mapsto 1 \otimes z \mapsto i \otimes z \mapsto iz , $$
由$\lambda^{-1}$、$s \otimes 1$和$\lambda$可知。在右边，
$$ z \mapsto z \otimes 1 \mapsto z \otimes i \mapsto z \cdot i = z \bar{\imath} = -iz . $$
当$z = 1$时，两者不同。
:::

所以标量并不总能从对象的一侧传到另一侧。在$K$上的线性单子范畴（@def:mnct-linear）中，这对$c 1_I$（$c \in K$）的标量不会发生：因为$\otimes$是双线性的，两种作用都把$f$映到$cf$。这与@prop:mnct-two-actions不矛盾。所有$(\mathbb{C}, \mathbb{C})$-双模构成的范畴是$\mathbb{Q}$上的线性单子范畴，其中标量$s$不具有$c 1_I$（$c \in \mathbb{Q}$）的形式。

## 环的中心

对于模上的函子，标量是已知的东西。

::: proposition prop:mnct-center (模上函子的标量)
设$R$是环，$\mathsf{Mod}_R$是左$R$-模的范畴。在函子$\mathsf{Mod}_R \to \mathsf{Mod}_R$构成的单子范畴中，幺半群$\operatorname{End}(I)$与$R$的中心同构。中心元$c$对应于分量为$M \to M$（$m \mapsto cm$）的自然变换。
:::

::: proof
设$c$为中心的（@def:rng-center）。映射$m \mapsto cm$是$R$-线性的，因为$c(rm) = r(cm)$，且它与每一个$R$-线性的映射$M \to N$相容。因此，它是自然变换$\theta^c \colon 1 \Rightarrow 1$，且$\theta^c \circ \theta^d = \theta^{cd}$。

反过来，设$\theta \colon 1 \Rightarrow 1$是自然的，并设$c = \theta_R(1) \in R$。对模$M$和$m \in M$，映射$f \colon R \to M$（$r \mapsto rm$）是$R$-线性的，所以
$$ \theta_M(m) = \theta_M(f(1)) = f(\theta_R(1)) = cm . $$
对于$M = R$这得到$\theta_R(r) = cr$。但$\theta_R$是$R$-线性的，所以$\theta_R(r) = r \theta_R(1) = rc$。因此$c$是中心元，且$\theta = \theta^c$。不同的中心元在$1 \in R$上取不同的值。
:::

因此，我们可以通过模的范畴读出$R$的中心，而无需$R$。等价$\mathsf{Mod}_R \simeq \mathsf{Mod}_{R'}$将一个恒等函子的自然自同态映射到另一个的自然自同态。在A6中，这证明了$R$和$R'$的中心作为环是同构的（@thm:mrt-center）。

::: check chk:mnct-scalars
1. @cor:mnct-scalars的证明在哪里用到了 Kelly 定理？
2. 在$\{0, 1\}$中找出两个不同的乘积，它们的单位都是$1$。找出使得@eq:mnct-two-products不成立的元素。
3. 求函子$\mathsf{Mod}_R \to \mathsf{Mod}_R$的$\operatorname{End}(I)$，其中$R$是$K$上的$2 \times 2$矩阵环。
:::
