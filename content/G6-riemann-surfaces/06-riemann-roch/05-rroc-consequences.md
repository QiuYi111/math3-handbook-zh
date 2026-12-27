---
title: 推论
---

黎曼-罗赫定理有两个未知量。在许多情况下，其中一个量是已知的，此时它可求出另一个量。

## 典范除子与大次数

::: proposition prop:rroc-canonical (典范除子) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
设$K$是$X$上的典范除子。则$l(K) = g$且$\deg K = 2g - 2$。若$g \geq 1$，则$|K|$是无基点的。因此对每个$p \in X$，存在一个全纯微分，在$p$处不$0$。
:::

::: proof
第一条汇集了@thm:rroc-riemann-roch之后的两个检验。设$g \geq 1$和$p \in X$。$L(p)$中的非常值函数只会有一个极点，其阶为$1$，于是由@cor:brc-simple-pole知$X$是$\mathbb{P}^1$。因此$l(p) = 1$。对$D = p$用定理得$1 - l(K - p) = 2 - g$，所以$l(K - p) = g - 1 = l(K) - 1$。这就是@eq:divl-base-point-free。由@eq:rroc-omega-dimension它说明$\Omega(p) \neq \Omega(0)$。
:::

::: proposition prop:rroc-large-degree (大次数) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
设$D$是$X$上的一个除子。

1. 如果 $\deg D > 2g - 2$，那么 $l(D) = \deg D + 1 - g$。
2. 若$\deg D \geq 2g$，则$|D|$无基点。
3. 若$\deg D \geq 2g + 1$，则$l(D - p - q) = l(D) - 2$对所有$p, q \in X$成立，其中$p = q$被允许。
:::

::: proof
1. 这里$\deg(K - D) < 0$，所以由@thm:divl-dimension-bound得$l(K - D) = 0$。
2. 对$D$和$D - p$用第1部分，得$l(D) = \deg D + 1 - g \geq g + 1 \geq 1$和$l(D - p) = l(D) - 1$。这就是@eq:divl-base-point-free。
3. $D - p - q$的次数至少为$2g - 1$，因此第1部分适用于它以及$D$。
:::

所以第6.2节的序列$l(np) - (n + 1 - g)$对每个点$p$在$n \geq 2g - 1$时都等于$0$。第1部分中的界$2g - 2$对$g \geq 1$不能再降低：$D = K$的次数为$2g - 2$，而$l(K) = g$比$\deg K + 1 - g$大1。

## 亏格0

::: theorem thm:rroc-genus-zero (亏格为0的曲面) {lean="none: the proof uses the Riemann-Roch theorem and the Riemann sphere as a complex manifold, which Mathlib does not have"}
对于紧黎曼曲面$X$，这些陈述是等价的。

1. $X$的亏格是$0$。
2. 存在两个不同的点$p, q \in X$满足$p \sim q$。
3. 在$X$上存在亚纯函数，恰有一个二阶极点$1$。
4. $X$与$\mathbb{P}^1$是双全纯等价的。
:::

::: proof
*1 给出 2。设 $p \neq q$ 和 $D = p - q$。次数 $0$ 大于 $2g - 2 = -2$，所以 $l(p - q) = 1$。一个非零的 $f \in L(p - q)$ 有 $\operatorname{div} f + p - q \geq 0$。这个有效除子的次数是 $0$，因此它是 $0$，且 $p - q = \operatorname{div}(1/f)$。*2 给出 3。具有除子 $q - p$ 的函数，其唯一的极点在 $p$，阶为 $1$。*3 给出 4。这即是 @cor:brc-simple-pole。*4 给出 1。一个双全纯映射是一个连续同胚，且 $\mathbb{P}^1$ 是一个球面。
:::

球面在双全纯映射意义下仅有唯一一个复结构。这是第一章的承诺，第4.7节已从不等式中找到它。

## 亏格 1

在亏格为$1$的曲面上，@prop:rroc-large-degree的第 1 部分表明，$l(D) = \deg D$对所有满足$\deg D \geq 1$的成立，正如环面上的情形。这足以得到三次方程，而无需格点，也无需$\wp$函数。

::: proposition prop:rroc-genus-one-cubic (亏格 1 与平面三次曲线) {lean="none: the proof uses the Riemann-Roch theorem and the map of a linear system to projective space, which Mathlib does not have"}
设$X$是亏格为$1$的紧黎曼面，且$p \in X$。存在$x \in L(2p)$和$y \in L(3p)$，它们在$p$处有阶数为$2$和$3$的极点，并且存在数$A, B \in \mathbb{C}$，使得
$$ y^2 = x^3 + A x + B , $$ {#eq:rroc-cubic}
右边的多项式有互异的根。函数$x, y, 1$构成$L(3p)$的一个基，且$\varphi = (x : y : 1)$是$X$到$\mathbb{P}^2$的嵌入。其像为光滑射影平面曲线$C$，方程为$Y^2 Z = X^3 + A X Z^2 + B Z^3$，且$\varphi \colon X \to C$是双全纯的。
:::

::: proof
*第 1 步：方程。* 我们对$n \geq 1$有$l(np) = n$。因此$L(p) = \mathbb{C}$，存在$x \in L(2p)$，其极点阶数恰好为$2$，并且存在$y \in L(3p)$，其极点阶数恰好为$3$。这些函数
$$ 1, \ x, \ y, \ x^2, \ xy, \ x^3, \ y^2 $$ {#eq:rroc-seven}
有阶数为$0, 2, 3, 4, 5, 6, 6$的极点，位于$p$，且无其他极点。它们是$L(6p)$中的七个元素，其维数为$6$，因此存在非平凡的线性关系。前五个元素以及后两个元素中的一个具有不同的阶数，故它们是线性无关的。因此，$y^2$和$x^3$均出现在该关系中，设其系数分别为$a \neq 0$和$b \neq 0$。令$x = -ab \, x_1$和$y = a b^2 \, y_1$。则$a y^2 + b x^3 = a^3 b^4 (y_1^2 - x_1^3)$。将$a^3 b^4$除后，该关系变为
$$ y_1^2 + (c x_1 + e) \, y_1 = x_1^3 + (\text{a polynomial of degree at most } 2 \text{ in } x_1) . $$
函数$y_2 = y_1 + \frac{1}{2}(c x_1 + e)$消去左边第二项，再给$x_1$加一个常数，消去含$x_1^2$的项。新函数在极点处的阶仍分别为$2$和$3$。我们再次称它们为$x$和$y$，这正是@eq:rroc-cubic。这些阶表明$1, x, y$线性无关，因此它们构成$L(3p)$的一个基。

*第 2 步：根互异。* 假设右边是$(x - a)^2 (x - b)$，令$w = y/(x - a)$。则$w^2 = x - b$仅在$p$处有极点，阶为$2$。因此$w$仅在$p$处有极点，阶为$1$。这与$L(p) = \mathbb{C}$矛盾。

*第 3 步：曲线光滑。* 设$F = Y^2 Z - X^3 - A X Z^2 - B Z^3$。若$Z = 0$在$C$上，则$X = 0$，并且在$(0 : 1 : 0)$处有$F_Z = Y^2 \neq 0$。在满足$Z = 1$和$F_X = F_Y = 0$的点处，我们会得到$Y = 0$，从而$X$将是$X^3 + A X + B$的重根。所以$C$是光滑的。由@prop:brc-plane-curve-genus可知它连通。

*第 4 步：该映射是嵌入。* 因为$\deg 3p = 3 = 2g + 1$，$|3p|$无基点；并且对一切$q, r \in X$，有$l(3p - q) = 2$和$l(3p - q - r) = 1$。设$q \neq r$。选取$f = a_0 x + a_1 y + a_2$，使它在$L(3p - q)$中但不在$L(3p - q - r)$中。除子$\operatorname{div} f + 3p$包含$q$但不包含$r$。由@thm:divl-linear-system-map的第 3 部分，直线$a_0 X + a_1 Y + a_2 Z = 0$包含$\varphi(q)$但不包含$\varphi(r)$。因此$\varphi$是单射。对于$r = q$，选取$f$，使它在$L(3p - q)$中但不在$L(3p - 2q)$中。在$q$附近，按@thm:divl-linear-system-map将$\varphi = (F_0 : F_1 : F_2)$写成。则$a_0 F_0 + a_1 F_1 + a_2 F_2$在$q$处有单零点。设$F_k(q) \neq 0$。如果所有商$F_j/F_k$在$q$处的导数均为$0$，那么$\sum_j a_j F_j/F_k$的导数也会是$0$，这与单零点矛盾。因此$\varphi$是浸入。

*第 5 步：像是$C$。* 由@eq:rroc-cubic及连续性得$\varphi(X) \subseteq C$。在$C$的每一点附近，两个坐标的商是一个坐标图，所以$\varphi \colon X \to C$全纯。它不恒为常数，因此由@prop:rsurf-onto可知它是满射。双射全纯映射的逆映射也全纯，这由@thm:rsurf-local-normal-form可得。
:::

@fig:rroc-cubic展示了这一映射。第 7 章证明更强结论：每个亏格为$1$的紧曲面都是环面$\mathbb{C}/\Lambda$。对环面，该命题再次给出$\wp$和$\wp'$的方程，只相差常数因子。

::: figure fig:rroc-cubic {fig=g6-rroc-cubic width=0.95}
正方形环面上@prop:rroc-genus-one-cubic的映射$\varphi$，其中$p = 0$。（a）在基本正方形中，使$x$和$y$为实数的两条闭曲线。实线经过$p$，既是下边也是上边。虚线位于中间高度。（b）它们在$y^2 = x^3 - x$中的像。实线是无界分支，在无穷远处为$\varphi(p) = (0 : 1 : 0)$；虚线是椭圆。
:::

## 平面曲线

::: proposition prop:rroc-cubic-genus (平面三次曲线不是球面) {lean="none: the proof uses the description of the surfaces of genus 0, which rests on the Riemann-Roch theorem that Mathlib does not have"}
每个光滑射影平面三次曲线都有亏格$1$。设$C$是次数为$d \geq 3$的光滑射影平面曲线。则$C$不与$\mathbb{P}^1$双全纯等价，并且每个全纯映射$\mathbb{P}^1 \to C$都是常数。
:::

::: proof
由@prop:brc-plane-curve-genus，$C$的亏格为$g = (d - 1)(d - 2)/2$。当$d = 3$时，该亏格为$1$；而当$d \geq 3$时，该亏格至少为$1$。假设$f \colon \mathbb{P}^1 \to C$是全纯且非常数的，度为$n \geq 1$。黎曼–赫尔维茨公式@eq:brc-riemann-hurwitz表明$-2 = n(2g - 2) + b$，其中$b \geq 0$。右边至少为$0$，矛盾。双全纯映射将是这样一个$f$。
:::

::: proposition prop:rroc-plane-differentials (平面曲线上的全部微分) {lean="none: the proof uses the differentials on a smooth plane curve and the Riemann-Roch theorem, which Mathlib does not have"}
设$C$是次数为$d \geq 3$的光滑射影平面曲线，其仿射方程为$f(x, y) = 0$。$C$上的每个全纯微分都是$P \, dx/f_y$，且对应于唯一一个次数至多为$d - 3$的多项式$P(x, y)$。
:::

::: proof
由@thm:sdf-plane-curve-differentials，这些微分构成$\Omega(C)$中维数为$(d - 1)(d - 2)/2$的空间。由@prop:brc-plane-curve-genus，这个数是$C$的亏格；由@thm:hodg-dimension还可知，$\dim \Omega(C) = g$。
:::

## 克利福德定理

在范围$0 \leq \deg D \leq 2g - 2$内，两项$l(D)$和$l(K - D)$都可能为正。该定理只给出它们的差。通过函数的乘积，可以得到每一项的界。

::: lemma lem:rroc-products (乘积）{lean="none: 该证明需要 l(D) is finite, which rests on the degree of a holomorphic map that Mathlib does not have"}
设$A$和$B$是$X$上的除子，且$l(A) > 0$和$l(B) > 0$。则$l(A) + l(B) \leq l(A + B) + 1$。
:::

::: proof
设$p \in X$。一个维数为$a$的亚纯函数空间中，非零元素在$p$处恰有$a$个不同的阶。因为若两个元素阶相同，则它们的某个线性组合的阶更高，或为$0$。因此，阶至少为$m + 1$的元素在阶至少为$m$的元素中的余维至多为$1$。设$a_1 < \dots < a_s$是在$p$处取值于$L(A)$中的（可能的）阶，而$b_1 < \dots < b_t$是在$L(B)$中的（可能的）阶，其中$s = l(A)$，$t = l(B)$。$L(A)$与$L(B)$中元素的乘积属于$L(A + B)$。这些乘积的阶包括
$$ a_1 + b_1 < a_1 + b_2 < \dots < a_1 + b_t < a_2 + b_t < \dots < a_s + b_t , $$
这些是$s + t - 1$个不同的数。不同阶的函数是独立的，所以$l(A + B) \geq s + t - 1$。
:::

::: proposition prop:rroc-clifford (克利福德定理) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
设$D$是$X$上的除子，且$l(D) > 0$和$l(K - D) > 0$。则
$$ 2 (l(D) - 1) \leq \deg D . $$ {#eq:rroc-clifford}
:::

::: proof
由@lem:rroc-products，对$D$和$K - D$有$l(D) + l(K - D) \leq l(K) + 1 = g + 1$。由@thm:rroc-riemann-roch有$l(D) - l(K - D) = \deg D + 1 - g$。两者之和为$2 l(D) \leq \deg D + 2$。
:::

这就是**关于特殊除子的克利福德定理**。有效除子$D$称为*特殊的*，若$l(K - D) > 0$。两个假设都是必要的：当次数很大时，$l(D)$接近$\deg D$，而不是它的一半。对于$g = 0$，不存在同时满足两条件的$D$，因为$l(D) > 0$要求$\deg D \geq 0$，而$l(K - D) > 0$要求$\deg D \leq -2$。当$D = 0$时，以及当$D = K$且$g \geq 1$时，@eq:rroc-clifford两边相等。当$D = 2k \infty$且$0 \leq k \leq g - 1$时等式也成立，此时曲面为$y^2 = h(x)$，其中$h$有互异根且$\deg h = 2g + 1$，因为$1, x, \dots, x^k$是$L(2k \infty)$的一个基（@prop:divl-hyperelliptic-basis）。这是一个我们不证明、也不使用的事实：当$D \not\sim 0$且$D \not\sim K$时，等号仅在超椭圆曲面上成立。@fig:rroc-clifford展示了这些定理允许的取值。

::: figure fig:rroc-clifford {fig=g6-rroc-clifford width=0.8}
亏格为$4$时，这些定理允许的配对$(\deg D, l(D))$。实心点满足$l(D) \geq 1$、$l(K - D) \geq 1$和@eq:rroc-clifford，它们的界是上方实线。空心点是满足$l(K - D) = 0$且位于虚线$l = \deg D + 1 - g$上的配对，以及满足$l(D) = 0$的配对。
:::

::: check chk:rroc-consequences
1. 设$p \neq q$在$X$中。求$l(K + p + q)$和$l(K + p)$，并推知存在一个微分，它在$p$和$q$处有单极点，且无其他极点。
2. 在亏格为$2$时，对于哪些次数$d$，$l(D)$对所有次数为$d$的$D$都不相同？
3. 设$g \geq 2$且$l(D) \geq 2$，其中$\deg D = 2$。克利福德定理对$l(D)$说明了什么？
:::
