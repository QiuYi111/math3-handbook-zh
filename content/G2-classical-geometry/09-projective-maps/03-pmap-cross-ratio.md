---
title: 交叉比
---

一个射影映射可以将一条直线上的三个点移动到另一条直线上的任意三个点，如@sec:pmap-perspectivities所示。因此，三个点没有不变量，但四个点有一个不变量。

设 $L$ 是 $\mathbf{P}^2(F)$ 中的一条直线，即 $L = \mathbf{P}(W)$，其中 $W$ 是维数为 $2$ 的子空间。取定 $W$ 的一组基。若向量 $x = (x_1, x_2)$ 和 $y = (y_1, y_2)$ 是 $W$ 中的向量，在这组基下的坐标分别为，则记
$$|x\, y| = x_1 y_2 - x_2 y_1.$$
这是两个坐标列的行列式。它等于$0$当且仅当$[x] = [y]$。

::: definition def:pmap-cross-ratio (交叉比)
设$A = [a]$、$B = [b]$、$C = [c]$和$D = [d]$是直线上四点，其中$A$、$B$、$C$互不相同，且$D \ne A$。这四点的**交叉比**是
$$(A, B; C, D) = \frac{|c\, a|\, |d\, b|}{|c\, b|\, |d\, a|}.$$
:::

::: lean def:pmap-cross-ratio
:::

::: lemma lem:pmap-cross-ratio-coordinates (坐标系中的交叉比)
交叉比不依赖于向量$a, b, c, d$的选取，也不依赖于$W$的基。若$L$上的点$[t : 1]$，满足$t \in F$或$\infty = [1 : 0]$，则
$$(A, B; C, D) = \frac{(c - a)(d - b)}{(c - b)(d - a)},$$
其中省略了含$\infty$的因子。
:::

::: proof
$a$、$b$、$c$、$d$各在分子和分母中出现一次。因此，向量中的因子$\lambda \ne 0$会消去。用矩阵$M$换基时，每个$|x\, y|$都要乘以$\det M$，这些因子也消去。对于$x = (s, 1)$和$y = (t, 1)$，我们得到$|x\, y| = s - t$，由此得到公式。若$a = (1, 0)$，则$|c\, a| = |d\, a| = -1$，这两个因子消去。其他情况相同。
:::

::: lean lem:pmap-cross-ratio-coordinates
:::

由$A = \infty$、$B = 0$和$C = 1$，公式得出$(\infty, 0; 1, d) = d$。因此，交叉比是将$A$、$B$、$C$分别置于$\infty$、$0$、$1$的坐标系中$D$的坐标。特别地，$(A, B; C, B) = 0$和$(A, B; C, C) = 1$。

设线性双射$T \colon W \to W'$满足$\varphi([w]) = [Tw]$。若直线映射$\varphi \colon \mathbf{P}(W) \to \mathbf{P}(W')$可写成这种形式，则它是射影映射。平面上的射影变换限制到每条直线上，都是这样的映射。

::: theorem thm:pmap-cross-ratio-invariant (射影映射保持交叉比)
设$\varphi$为直线的射影映射。则$(\varphi A, \varphi B; \varphi C, \varphi D) = (A, B; C, D)$。
:::

::: proof
计算 $A$、$B$、$C$、$D$ 在 $W$ 的一组基 $u_1, u_2$ 下的交比，以及它们在不同基下的像在 $W'$ 的一组基 $Tu_1, Tu_2$ 下的交比。向量 $Tx$ 在第二组基下的坐标与向量 $x$ 在第一组基下的坐标相同。因此四个行列式相同。
:::

::: lean thm:pmap-cross-ratio-invariant
:::

由于$D \mapsto (A, B; C, D)$是$L$上的坐标，具有相同交叉比的两点$D$和$D'$相等。

## 六个值

有$24$种四点的顺序。它们最多给出六个值。

::: theorem thm:pmap-six-values (交叉比的排列) {lean="none: this library has not stated it yet"}
设$A$、$B$、$C$、$D$是直线上四个不同的点，且$(A, B; C, D) = \lambda$。则$\lambda \ne 0, 1$，并且
$$(B, A; C, D) = \frac{1}{\lambda}, \qquad (A, C; B, D) = 1 - \lambda, \qquad (B, A; D, C) = (C, D; A, B) = \lambda.$$
$24$给出了六个值$\lambda$、$1/\lambda$、$1 - \lambda$、$1/(1 - \lambda)$、$(\lambda - 1)/\lambda$和$\lambda/(\lambda - 1)$。
:::

::: proof
值$0$和$1$只分别出现在$D = B$和$D = C$时。交换$A$和$B$会使@def:pmap-cross-ratio中的分式取倒数。对于$(C, D; A, B)$，每个行列式都变号，两个符号相互抵消。对于第二个公式，我们使用恒等式
$$|a\, b|\,|c\, d| - |a\, c|\,|b\, d| + |a\, d|\,|b\, c| = 0.$$
其左边关于$d$是线性的。当$d = a$和当$d = b$时，它都是$0$。因此对所有$d$，它都是$0$。除以$|c\, b|\,|d\, a|$，并使用$|x\, y| = -|y\, x|$：得到$(A, C; B, D) = 1 - \lambda$。

交换$(A B)$和$(B C)$分别得到$\lambda \mapsto 1/\lambda$和$\lambda \mapsto 1 - \lambda$。它们生成$A$、$B$、$C$的所有排列。保持$\lambda$不变的排列包括双重交换，再加上这些交换，就得到全部$24$种排列。这两个映射生成一个含六个映射的群，这给出了六个值。
:::

## 调和四元组

值$-1$很特殊，因为它等于自身的倒数。

::: definition def:pmap-harmonic (调和四元组)
直线上的四个不同点$A$、$B$、$C$、$D$在$(A, B; C, D) = -1$时构成一个**调和四元组**。此时$D$是$C$关于$A$和$B$的调和共轭点。
:::

::: lean def:pmap-harmonic
:::

由@thm:pmap-six-values可知，$(B, A; C, D) = -1$也成立，所以关键的是点对$\{A, B\}$，而不是它的顺序。在特征$2$（@def:fld-characteristic）中，$-1 = 1$，而调和四元组需要$D = C$。因此，那里的定义是空的。

::: example ex:pmap-midpoint (中点与无穷远点)
设$\operatorname{char} F \ne 2$。在坐标图所在直线上，设$M$是$A$和$B$的中点，因此$m = (a + b)/2$。那么
$$(A, B; M, \infty) = \frac{m - a}{m - b} = \frac{(b - a)/2}{(a - b)/2} = -1.$$
所以中点是无穷远点的调和共轭点。射影变换即使移动了无穷远点，也保持调和四元组。
:::

**完全四边形**由四个点$P$、$Q$、$R$、$S$以及连接它们的两两直线组成，其中没有三点共线。连接它们得到六条直线，其对角点是$PQ \cap RS$、$PR \cap QS$和$PS \cap QR$。

::: proposition prop:pmap-complete-quadrilateral (完全四边形的调和性质) {lean="none: this library has not stated it yet"}
设$\operatorname{char} F \ne 2$，并设$PQRS$是完全四边形。设$A = PQ \cap RS$和$B = PS \cap QR$。直线$AB$与$PR$交于$C$，与$QS$交于$D$。则$(A, B; C, D) = -1$。
:::

::: proof
这四个点构成一个标架。由@thm:pmap-frame和@thm:pmap-cross-ratio-invariant，可取$P = [1 : 0 : 0]$、$Q = [0 : 1 : 0]$、$R = [0 : 0 : 1]$和$S = [1 : 1 : 1]$。@thm:rpp-join-meet给出$A = [1 : 1 : 0]$和$B = [0 : 1 : 1]$。直线$AB$是$x - y + z = 0$。它与$PR$（即直线$y = 0$）交于$C = [1 : 0 : -1]$，与$QS$（即直线$x = z$）交于$D = [1 : 2 : 1]$。以$a = (1, 1, 0)$和$b = (0, 1, 1)$为这条直线的基，$c = a - b$和$d = a + b$分别有坐标$(1, -1)$和$(1, 1)$。所以
$$(A, B; C, D) = \frac{|c\, a|\,|d\, b|}{|c\, b|\,|d\, a|} = \frac{1 \cdot 1}{1 \cdot (-1)} = -1.$$
:::

@fig:pmap-harmonic给出了只用直尺、不用圆规，由$A$、$B$、$C$构造$D$的方法。@exr:pmap-fourth-harmonic要求给出细节。在特征$2$中，证明给出$C = D$，所以三个对角点共线。这是@exr:rpp-fano-axiom的芬诺平面。

::: figure fig:pmap-harmonic {fig=g2-pmap-harmonic width=0.75}
完全四边形$PQRS$。它的边相交于$A = PQ \cap RS$和$B = PS \cap QR$。对角线$PR$和$QS$与直线$AB$分别交于$C$和$D$，并且$(A, B; C, D) = -1$。
:::

::: check chk:pmap-cross-ratio
1. 在实数轴上计算 $(0, \infty; 1, 3)$ 和 $(1, 2; 3, 4)$。
2. 若 $(A, B; C, D) = 3$，求 $(A, C; B, D)$ 和 $(B, A; C, D)$。
3. 求$0$关于$1$和$-1$的调和共轭。
:::
