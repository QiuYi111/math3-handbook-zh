---
title: 线性系与到射影空间的映射
---

两个函数$f$和$1$给出到$\mathbb{P}^1$的映射$(f : 1)$。同样，$L(D)$的一组基给出到射影空间的映射。本节从除子直接读出这个映射。

## 同一个类中的除子

::: definition def:divl-linear-system (完全线性系)
设$D$是紧黎曼曲面$X$上的除子。$D$的**完全线性系**是集合
$$ |D| = \{ E \in \operatorname{Div}(X) : E \geq 0 , \ E \sim D \} . $$ {#eq:divl-linear-system}
若对每个$E \in |D|$都有$E \geq p$，则称点$p \in X$是线性系$|D|$的**基点**。若线性系非空且没有基点，则称它是无基点的。
:::

::: lean def:divl-linear-system
:::

若$f \in L(D)$不等于$0$，则$\operatorname{div} f + D$是有效除子且与$D$线性等价，并且$|D|$中的每个元素都是这种形式。由@thm:divl-principal-degree可知，两个函数给出相同的除子，当且仅当它们相差一个常数因子。所以
$$ (L(D) \setminus \{ 0 \})/(\mathbb{C} \setminus \{ 0 \}) \to |D| , \qquad f \mapsto \operatorname{div} f + D , $$ {#eq:divl-projective-system}
是一个双射。它使$|D|$成为维数为$l(D) - 1$的射影空间；当$l(D) = 0$时，$|D|$是空集。某个$|D|$的射影线性子空间称为**除子线性系**。我们只用完全线性系。

除子$\operatorname{div} f + D$至少为$p$，当且仅当$f \in L(D - p)$。所以$p$是$|D|$的基点，当且仅当$L(D - p) = L(D)$。由@thm:divl-dimension-bound的第3部分可知，$|D|$无基点，当且仅当
$$ l(D) \geq 1 \quad \text{and} \quad l(D - p) = l(D) - 1 \text{ for each } p \in X . $$ {#eq:divl-base-point-free}
例如，在$y^2 = x^5 - 1$上，由@eq:divl-genus-two-dimensions得$L(3 \infty) = L(2 \infty)$，所以$\infty$是$|3 \infty|$的基点。在环面$|[0]|$上，该系只有一个元素，即点$[0]$，它是基点。当$n \geq 2$时，线性系$|n [0]|$无基点，因为由@prop:divl-torus-spaces得$l(n [0] - p) = n - 1$。

## 线性系的映射

空间$\mathbb{P}^n$是$\mathbb{C}^{n + 1}$中过$0$的直线的集合，具有齐次坐标$(X_0 : \dots : X_n)$。它是 G5 的$\mathbb{C}P^n$。映射$\varphi \colon X \to \mathbb{P}^n$是全纯的，如果它在每一点附近可表示为$(F_0 : \dots : F_n)$，其中全纯函数$F_j$没有公共零点。它在$p$处是浸入，如果对于满足$F_k(p) \neq 0$的指标$k$，在某个坐标卡中商$F_j/F_k$之一在$p$处的导数非零。单射且处处为浸入的全纯映射称为嵌入。

::: theorem thm:divl-linear-system-map (线性系的映射) {lean="none: Mathlib has no complex manifold structure on projective space"}
设$D$是紧黎曼曲面$X$上的除子，满足$l(D) = n + 1 \geq 1$，并设$f_0, \dots, f_n$是$L(D)$的一组基。

1. 在每个点$p$处，存在唯一的全纯映射$\varphi_D \colon X \to \mathbb{P}^n$，该映射在$\varphi_D(p) = (f_0(p) : \dots : f_n(p))$处有定义，且不是$f_j$的极点，也不是$f_j$的公共零点。
2. $L(D)$的另一组基给出映射$A \circ \varphi_D$，其中$A$是$\mathbb{C}^{n + 1}$上的可逆线性变换，作用在$\mathbb{P}^n$上。
3. 像$\varphi_D(X)$不在任何超平面内。假设$|D|$无基点，取非零的$a \in \mathbb{C}^{n + 1}$，并设$H$为超平面$\sum_j a_j X_j = 0$。那么$\varphi_D^{-1}(H)$就是下列除子的点集
$$ \operatorname{div} \Big( \sum_j a_j f_j \Big) + D \in |D| . $$ {#eq:divl-hyperplane-divisor}
:::

::: proof
1. 设$p \in X$，取以$p$为中心的坐标卡$z$，并设$m$为各阶数$\operatorname{ord}_p f_j$中的最小值。函数$F_j = z^{-m} f_j$在$p$附近全纯，且其中至少有一个在$p$处不等于$0$。对$p$附近的$q \neq p$，数$F_j(q)$与$f_j(q)$相差公因子$z(q)^{-m}$。所以$(F_0 : \dots : F_n)$在$p$附近全纯，并取到所需的值。两个这样的映射在有限个点外相同，由连续性可知它们处处相同。
2. 另一组基为$f_j' = \sum_k A_{jk} f_k$，其中矩阵$A$可逆。所以两边在有限个点外相同，且都连续。
3. 设$f = \sum_j a_j f_j$，由于$f_j$线性无关，它不等于$0$。若像落在$H$中，则$f$在有限个点外为零。现设$|D|$无基点。对$p \in X$，没有$f_j$在$p$处的阶小于$- D(p)$，而某个$f_j$的阶恰为$- D(p)$，否则$L(D) = L(D - p)$。因此第1步中$m = - D(p)$。点$\varphi_D(p)$属于$H$，当且仅当$z^{D(p)} f$在$p$处为零。这说明$\operatorname{ord}_p f + D(p) > 0$。
:::

若$p$是$|D|$的基点，则$L(D - p) = L(D)$，且$\varphi_{D - p} = \varphi_D$。所以可以去掉$D$的基点而不改变映射。

## 例子

::: example ex:divl-rational-normal-curve (有理正规曲线)
在$\mathbb{P}^1$上，当$n \geq 1$时，$L(n \infty)$的基$1, z, \dots, z^n$给出
$$ \varphi(z) = (1 : z : z^2 : \dots : z^n) , \qquad \varphi(\infty) = (0 : \dots : 0 : 1) , $$ {#eq:divl-rational-normal-curve}
因为在$\infty$附近，映射可写为$(w^n : \dots : w : 1)$，其中$w = 1/z$。前两个坐标之比为$z$，在$\infty$处后两个坐标之比为$w$。所以$\varphi$是嵌入。其像是次数为$n$的*有理正规曲线*：超平面在一条次数至多为$n$的多项式的$n$个零点处与它相交，缺少的零点计在$\infty$处。当$n = 2$时，它是圆锥曲线$X_0 X_2 = X_1^2$；当$n = 3$时，它是$\mathbb{P}^3$中的*挠三次曲线*（@fig:divl-twisted-cubic）。
:::

::: figure fig:divl-twisted-cubic {fig=g6-divl-twisted-cubic width=0.62}
挠三次曲线的实点$(t, t^2, t^3)$，其中$-1 \leq t \leq 1$，连同它们到底平面的投影$(t, t^2)$，是一条抛物线段。过曲线上三个标记点的平面与该曲线没有其他交点。
:::

::: example ex:divl-genus-two-map (亏格为2)
设$X$是曲面$y^2 = x^5 - 1$。$L(2 \infty)$的基$1, x$给出$(1 : x)$，按照我们的记号$(t : 1)$，这就是函数$1/x$。所以不计坐标的顺序，$\varphi_{2 \infty}$是次数为$2$的函数$x \colon X \to \mathbb{P}^1$。它不是单射，因为$x(P) = x(\sigma(P))$。$|2 \infty|$中的除子是纤维$P + \sigma(P)$。由于$\infty$是$|3 \infty|$的基点，线性系$|3 \infty|$给出同一个映射。$L(4 \infty)$的基$1, x, x^2$给出从$X$到一条二次曲线的二对一映射。加入$|5 \infty|$后，就出现了函数$y$，于是$(1 : x : x^2 : y)$是$X$到$\mathbb{P}^3$的嵌入。在仿射部分，$x$和$y$是坐标，其中一个是坐标卡。在$\infty$处，映射为$(1/y : x/y : x^2/y : 1)$，其中$x^2/y$的次数为$-4 + 5 = 1$，所以该处是浸入。没有其他点映到$(0 : 0 : 0 : 1)$。
:::

## 环面作为三次曲线

::: proposition prop:divl-torus-cubic (环面是光滑的平面三次曲线) {lean="none: this library has not stated the embedding of the torus as a cubic curve yet"}
设$X = \mathbb{C}/\Lambda$，并设$g_2, g_3$是$\Lambda$的不变量。$L(3 [0])$的基$\wp, \wp', 1$给出映射
$$ \varphi(z) = (\wp(z) : \wp'(z) : 1) , \qquad \varphi(0) = (0 : 1 : 0) . $$ {#eq:divl-torus-cubic}
它是从$X$到$\mathbb{P}^2$的嵌入。其像是光滑的射影平面曲线
$$ E : \quad Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3 , $$ {#eq:divl-cubic}
且$\varphi \colon X \to E$是双全纯映射。
:::

::: proof
*映射。* 由@prop:divl-torus-spaces可知，这三个函数构成一组基；在$[0]$之外，映射为@eq:divl-torus-cubic。在$0$附近有$\wp = z^{-2} + \cdots$和$\wp' = - 2 z^{-3} + \cdots$。因此
$$ \varphi(z) = \Big( \frac{\wp}{\wp'} : 1 : \frac{1}{\wp'} \Big) , \qquad \frac{\wp}{\wp'} = - \frac{z}{2} + \cdots , \quad \frac{1}{\wp'} = - \frac{z^3}{2} + \cdots . $$ {#eq:divl-cubic-at-zero}
由此得到$\varphi(0) = (0 : 1 : 0)$。

*单射，像为$E$。* $E$中满足$Z = 1$的点正是仿射曲线$y^2 = 4x^3 - g_2 x - g_3$上的点。当$Z = 0$时，方程给出$X = 0$，所以$(0 : 1 : 0)$是$E$上唯一的另一个点。由@prop:ell-torus-curve可知，$\varphi$是从$X$到$E$的双射。

*浸入。* 在$[0]$处，由@eq:divl-cubic-at-zero可知商$\wp/\wp'$的导数为$- \frac{1}{2}$。当$z \notin \Lambda$时，我们需要$\wp'(z) \neq 0$或$\wp''(z) \neq 0$。由@prop:ell-distinct-roots可知，$\wp'$的零点（即半周期点）都是单零点。所以在$\wp'' \neq 0$处成立。

*光滑性。* 设$F = Y^2 Z - 4 X^3 + g_2 X Z^2 + g_3 Z^3$。在$(0 : 1 : 0)$处，$F_Z = Y^2 = 1$。若某点满足$Z = 1$和$F_X = F_Y = 0$，则会有$y = 0$和$12 x^2 = g_2$，于是$x$是$4x^3 - g_2 x - g_3$的重根。由@prop:ell-distinct-roots可知，该多项式没有重根。所以$E$是光滑的。作为$X$的像，它是连通的，因此由@thm:rsurf-projective-curve可知它是紧黎曼曲面。在$E$上，每个点附近都有一个坐标之比作为坐标卡。所以$\varphi \colon X \to E$是全纯的；由@thm:rsurf-local-normal-form可知，双射全纯映射的逆映射也是全纯的。
:::

这里的超平面就是直线。由@thm:divl-linear-system-map的第3部分可知，直线$\alpha X + \beta Y + \gamma Z = 0$与$E$交于有效除子$[a] + [b] + [c] \sim 3 [0]$的三个点，允许重复。由@prop:divl-torus-classes可知，这意味着$a + b + c = 0$。所以$E$上的三点共线，当且仅当它们在环面上的和为$0$（@fig:divl-cubic）。这是N5中群运算的弦构造，现在从线性系的角度来理解。过$(0 : 1 : 0)$且不同于$Z = 0$的直线是竖直线，对应情形$c = 0$，$b = -a$。直线$Z = 0$对应情形$a = b = c = 0$。

::: figure fig:divl-cubic {fig=g6-divl-cubic width=0.62}
三次曲线$y^2 = 4x^3 - 4x$在坐标卡$Z = 1$中的实点。实线在环面上三个点$a$、$b$、$c$的像处与曲线相交，且满足$a + b + c = 0$。竖虚线在$c$和$-c$的像以及与无穷远点$(0 : 1 : 0)$（即$0$的像）处与曲线相交。
:::

::: check chk:divl-linear-systems
1. 在$\mathbb{P}^1$上，把$|2 \infty|$描述成一个射影空间，并求多项式$z$在其中对应的除子。
2. 在环面上，设$p \neq q$。证明$|[p] - [q]|$是空集。
3. 求环面上的点，使得$E$的切线在该点与$E$的交点重数为$3$。
:::
