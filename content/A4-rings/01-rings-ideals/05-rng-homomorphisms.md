---
title: 环同态
---

模$5$约化把每个整数映射到它的剩余类，并且它保持两种运算：和的剩余类是各剩余类之和，乘积也是如此。A3把保持一个运算的映射称为同态。环之间的映射应当保持两种运算，并且把单位元映射到单位元。

## 定义

::: definition def:rng-homomorphism (环同态)
设$R$和$S$是环。**环同态**是一个映射$\varphi : R \to S$，使得对一切$a, b \in R$都有
$$ \varphi(a + b) = \varphi(a) + \varphi(b), \qquad \varphi(ab) = \varphi(a)\varphi(b), \qquad \varphi(1) = 1 . $$
:::

::: lean def:rng-homomorphism
:::

第一条规则说明 $\varphi$是加法群的同态。因此 $\varphi(0) = 0$和 $\varphi(-a) = -\varphi(a)$由A3（@def:hom-homomorphism）得出。第三条规则不能由前两条规则推出。映射 $\mathbb{Z} \to \mathbb{Z} \times \mathbb{Z}$、$a \mapsto (a, 0)$保持和与积，但它将 $1$映射到 $(1, 0)$，而 $(1, 1)$不是单位元。我们不将其视为环同态。

一个环同态将单位映射为单位：如果 $ab = 1$，则 $\varphi(a)\varphi(b) = \varphi(1) = 1$。因此 $\varphi$限制为一个群同态 $R^{\times} \to S^{\times}$。

## 例

::: example ex:rng-homomorphisms (环同态)
1. 约化$\mathbb{Z} \to \mathbb{Z}/n$，$a \mapsto a \bmod n$，是环同态，由@prop:pc-congruence-arithmetic可知。@fig:rng-reduction把整数直线绕一个由五个点构成的圆缠绕，其中$n = 5$。
2. 设$R$为交换环，并设$c \in R$。在$c$处取值的映射是$R[x] \to R$，$f \mapsto f(c)$。它是环同态，因为$(f + g)(c) = f(c) + g(c)$且$(fg)(c) = f(c)g(c)$。第二条规则用到了$R$中的$ab = ba$。@fig:rng-evaluation展示了实数多项式在$2$处的取值。
3. 复共轭$\mathbb{C} \to \mathbb{C}$，$z \mapsto \bar z$，是环同态：$\overline{z + w} = \bar z + \bar w$和$\overline{zw} = \bar z \bar w$。它把$\mathbb{Z}[i]$映射到自身。
4. 子环的包含映射$S \to R$是环同态。
5. 映射$\mathbb{Z}[i] \to \mathbb{Z}/5$，$a + bi \mapsto a + 2b \bmod 5$，是环同态。它保持加法。对于乘积，$(a + bi)(c + di) = (ac - bd) + (ad + bc)i$映射到$ac - bd + 2(ad + bc)$，且$(a + 2b)(c + 2d) = ac + 2(ad + bc) + 4bd$。二者模$5$相等，因为$4bd \equiv -bd$。原因在于$2^2 = 4 = -1$在$\mathbb{Z}/5$中，所以$2$起到$i$的作用。
6. 行列式$M_n(\mathbb{R}) \to \mathbb{R}$保持乘积和单位元，但对$n \geq 2$它不保持和：$\det(I_2 + I_2) = 4$，然而$\det I_2 + \det I_2 = 2$。所以它不是环同态。
:::

::: figure fig:rng-reduction {fig=a4-rng-reduction width=0.55}
约化$\mathbb{Z} \to \mathbb{Z}/5$看作缠绕。整数$0, 1, \dots, 19$位于一条螺旋线上，每五个整数绕一圈。从中心出发的每条射线把一个剩余类带到外圆上的点$\bar 0, \bar 1, \dots, \bar 4$。向上射线上的整数$0, 5, 10, 15$都映到$\bar 0$，它们就是图中核里的整数。
:::

::: figure fig:rng-evaluation {fig=a4-rng-evaluation width=0.8}
实数多项式在$2$处的取值。粗曲线是$x - 2$、$x^2 - 4$和$(x - 2)(x^2 - 1)$的图像，它们都经过带圈的点$(2, 0)$：这些多项式属于核。细曲线$x^2 + 1$和$x$与虚线$x = 2$相交于高度$5$和$2$，这就是它们的像。
:::

## 从整数环出发的同态

整数在环中占有特殊地位。对于每一个环$R$，都恰好有一种方式将$\mathbb{Z}$映射到$R$。

::: proposition prop:rng-from-z (从Z出发的同态)
对每个环$R$，恰有一个环同态$\mathbb{Z} \to R$。它把$k$映射到$R$的单位元的倍数$k \cdot 1$。
:::

::: proof
设$\varphi : \mathbb{Z} \to R$是一个环同态。则$\varphi(1) = 1$，因此$\varphi(k) = \varphi(1 + \dots + 1) = k \cdot 1$对$k \geq 1$，$\varphi(0) = 0$和$\varphi(-k) = -(k \cdot 1)$成立。所以至多存在一个。反之，映射$k \mapsto k \cdot 1$在群$(R, +)$的倍数法则下保持加法。它保持乘法，因为$(j \cdot 1)(k \cdot 1) = jk \cdot (1 \cdot 1) = jk \cdot 1$由分配律得出，并且将$1$映射到$1$。
:::

::: lean prop:rng-from-z
:::

当$R = \mathbb{Z}/n$时，这个同态是模$n$的约化。当$R = M_2(\mathbb{R})$时，它把$k$映射到数量矩阵$kI_2$。第二章用它的核来定义环的特征。

## 核与像

::: definition def:rng-kernel (环同态的核)
**环同态的核** $\varphi : R \to S$是集合 $\ker \varphi = \{a \in R : \varphi(a) = 0\}$。它的像为 $\operatorname{im} \varphi = \{\varphi(a) : a \in R\}$。
:::

::: lean def:rng-kernel
:::

核就是$\varphi$作为加法群同态（@def:hom-kernel）的核。所以由@prop:hom-injective-kernel，$\varphi$是单射当且仅当$\ker \varphi = \{0\}$。像是$S$的子环：它包含$\varphi(1) = 1$，并且$\varphi(a) - \varphi(b) = \varphi(a - b)$和$\varphi(a)\varphi(b) = \varphi(ab)$都在其中。

核不是子环，除非$S$是零环。只有当$\varphi(1) = 0$时它才包含$1$，也就是当$1 = 0$在$S$中成立时。但核具有更强的封闭性质，下一节将把它作为定义。

::: example ex:rng-kernels (核)
1. 约化$\mathbb{Z} \to \mathbb{Z}/n$的核是$n\mathbb{Z}$，即$n$的所有倍数。像是整个$\mathbb{Z}/n$。
2. 在$\mathbb{R}[x]$上代入$2$的赋值同态，其核包含$x - 2$、$x^2 - 4 = (x - 2)(x + 2)$以及每个倍数$(x - 2)g$。反过来，如果$f(2) = 0$，那么由因式定理，$x - 2$整除$f$。所以核是$x - 2$的所有倍数组成的集合。像是$\mathbb{R}$，因为常数映到自身。
3. 复共轭的核是 $\{0\}$，其像为 $\mathbb{C}$。
4. 映射$\mathbb{Z}[i] \to \mathbb{Z}/5$的@ex:rng-homomorphisms的核包含$5$和$2 - i$，以及$(2 + i)(2 - i) = 5$。第二章表明，核是$2 - i$的倍数的集合。
:::

## 同构

::: definition def:rng-isomorphism (环同构)
**环同构**是既是环同态又是双射的映射。如果存在环同构$R \to S$，则称两个环$R$和$S$是**同构环**，并记作$R \cong S$。
:::

::: lean def:rng-isomorphism
:::

环同构$\varphi$的逆映射仍是环同构。事实上，对$x = \varphi(a)$和$y = \varphi(b)$，有$\varphi(ab) = xy$，所以$\varphi^{-1}(xy) = ab = \varphi^{-1}(x)\varphi^{-1}(y)$。加法也一样。同构的环结构相同：单位、零因子和幂零元的个数相同，按下一节的意义，理想也相同。

::: example ex:rng-isomorphisms (同构环)
1. 映射 $\mathcal{P}(S) \to (\mathbb{Z}/2)^S$、$A \mapsto \chi_A$、@sec:rng-examples是环同构。
2. 映射$a + bi \mapsto \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$是从$\mathbb{C}$到$M_2(\mathbb{R})$的一个子环上的环同构。两个这样的矩阵之积，等于相应复数之积的矩阵。
3. 映射$\mathbb{Z}/6 \to \mathbb{Z}/2 \times \mathbb{Z}/3$，$a \mapsto (a \bmod 2, a \bmod 3)$，是环同态。它是单射，因为能被$2$和$3$整除的数能被$6$整除。两个环都有六个元素，所以它是双射，且$\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$。
4. $\mathbb{Z}/4$和$\mathbb{Z}/2 \times \mathbb{Z}/2$不同构。两者都有四个元素，但$\mathbb{Z}/4$有非零幂零元$2$，而在$\mathbb{Z}/2 \times \mathbb{Z}/2$中每个元素都满足$a^2 = a$。
:::

::: check chk:rng-homomorphisms
1. $\mathbb{Z} \to \mathbb{Z}$、$a \mapsto 2a$是环同态吗？$\mathbb{Z}/6 \to \mathbb{Z}/3$、$a \mapsto a \bmod 3$呢？
2. 求在$0$处取值的映射在$\mathbb{Z}[x]$上的核与像。
3. 是否存在环同态 $\mathbb{Z}/6 \to \mathbb{Z}$？
4. 证明$\mathbb{Z}[i] \to \mathbb{Z}/5$、$a + bi \mapsto a + 3b \bmod 5$也是一个环同态。
:::
