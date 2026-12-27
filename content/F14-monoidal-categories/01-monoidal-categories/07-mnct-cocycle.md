---
title: 非平凡的结合子
---

在我们所有的例子中，结合子仅移动括号。对于向量空间，五边形在$-\alpha$处失效。带有分级时，标量可以依赖于次数。设$G$是一个具有单位元$1$的群，设$\omega \colon G^3 \to K^\times$是映射到$K$非零元素的映射。在$G$-分级空间上我们定义
$$ \alpha^\omega \colon (U \otimes V) \otimes W \to U \otimes (V \otimes W) , \qquad (u \otimes v) \otimes w \mapsto \omega(a, b, c) \, u \otimes (v \otimes w) $$ {#eq:mnct-alpha-omega}
其中$u \in U_a$、$v \in V_b$、$w \in W_c$。对哪些$\omega$来说，这是一个单子范畴？

## $\omega$的方程

::: definition def:mnct-cocycle (上合因子，上边界)
设$G$是一个群，$K$是一个域。映射$\omega \colon G^3 \to K^\times$称为群$G$的、取值于$K^\times$的**3-上循环**，如果
$$ \omega(b, c, d) \, \omega(a, bc, d) \, \omega(a, b, c) = \omega(a, b, cd) \, \omega(ab, c, d) $$ {#eq:mnct-cocycle}
对所有$a, b, c, d \in G$成立。如果对所有$a, b \in G$都有$\omega(a, 1, b) = 1$，则称它是归一化的。映射$\beta \colon G^2 \to K^\times$的上边界是映射
$$ \partial \beta (a, b, c) = \frac{\beta(b, c) \, \beta(a, bc)}{\beta(ab, c) \, \beta(a, b)} . $$ {#eq:mnct-coboundary}
:::

上循环的乘积和逆仍是上循环。对于归一化的上循环，只要三个参数中有一个是$1$，其值就是$1$。要看出这一点，把$b = 1$代入@eq:mnct-cocycle，得到$\omega(1, c, d) = 1$；再代入$c = 1$，得到$\omega(a, b, 1) = 1$。

::: theorem thm:mnct-vec-omega (带有一个上循环的分级空间)
设$\omega \colon G^3 \to K^\times$是一个映射。则$\alpha^\omega$是$G$-分级空间的自然同构。

1. 五边形对$\alpha^\omega$成立，当且仅当$\omega$是 3-上循环。
2. 三角形对$\alpha^\omega$成立，并且通常的单位映射$\lambda$和$\rho$也成立，当且仅当对所有$a, b \in G$都有$\omega(a, 1, b) = 1$。

因此，对每个归一化的 3-上循环$\omega$，带$\alpha^\omega$、$\lambda$和$\rho$的分级空间构成一个线性单子范畴。我们称它为$\mathsf{Vect}_K(G, \omega)$。
:::

::: proof
空间$(U \otimes V) \otimes W$是空间$(U_a \otimes V_b) \otimes W_c$的直和。在每个空间上，$\alpha^\omega$是$\alpha$乘以一个非零标量。所以它是同构，并且保持次数。分级空间之间的态射也保持次数，所以它们与这些标量相容，$\alpha^\omega$是自然的。

1. 设$u$、$v$、$w$和$x$的次数分别为$a$、$b$、$c$和$d$。两条路径都把$((u \otimes v) \otimes w) \otimes x$映到$u \otimes (v \otimes (w \otimes x))$的倍数。在长路径上，三条边依次给出标量$\omega(a, b, c)$，然后是$\omega(a, bc, d)$（因为$v \otimes w$的次数是$bc$），接着是$\omega(b, c, d)$。在短路径上，它们依次是$\omega(ab, c, d)$（因为$u \otimes v$的次数是$ab$），然后是$\omega(a, b, cd)$。若@eq:mnct-cocycle成立，两条路径在这些向量上一致，而这些向量张成整个空间。反过来，取$K_a$、$K_b$、$K_c$和$K_d$，其向量取$1$。若两条路径一致，则这些标量相等。
2. 设$u$的次数为$a$，$v$的次数为$b$。元素$z \in K$的次数为$1$。则$(1 \otimes \lambda) \circ \alpha^\omega$把$(u \otimes z) \otimes v$映到$\omega(a, 1, b) \, u \otimes z v$，而$\rho \otimes 1$把它映到$zu \otimes v$。对所有$u$、$z$和$v$，这两者一致，当且仅当$\omega(a, 1, b) = 1$。

映射$\alpha^\omega$、$\lambda$和$\rho$是同构，而$\otimes$在态射上是双线性的，如同向量空间的情形。
:::

只保留归一化的上循环不会让我们失去什么，因为每个上循环乘以一个上边界后就变成归一化的（@exr:mnct-normalize）。

## 什么时候上循环起重要作用？

能否通过巧妙选择乘积映射去掉$\omega$？我们寻找一个在空间和映射上为恒等映射的单子函子。

::: proposition prop:mnct-coboundary (上同调边界可以被消除)
设$\omega$和$\omega'$是$G$的、取值于$K^\times$的归一化 3-上循环。分级空间上的恒等函子扩展成强单子函子$\mathsf{Vect}_K(G, \omega) \to \mathsf{Vect}_K(G, \omega')$，当且仅当$\omega'/\omega$是上边界。
:::

::: proof
设$\varphi_{V, W} \colon V \otimes W \to V \otimes W$为一个自然同构。在$K_a \otimes K_b$上，其维数为$1$，它是一个标量$\beta(a, b) \in K^\times$。对于$v \in V_a$和$w \in W_b$，存在态射$K_a \to V$、$1 \mapsto v$以及$K_b \to W$、$1 \mapsto w$。$\varphi$对它们的自然性给出$\varphi(v \otimes w) = \beta(a, b) \, v \otimes w$。反之，每一个映射$\beta \colon G^2 \to K^\times$都通过此公式给出一个自然同构。映射$\varphi_0 \colon K \to K$是一个标量$c \neq 0$。

在次数为$a$、$b$和$c'$的向量上，方程@eq:mnct-lax-assoc表示
$$ \omega(a, b, c') \, \beta(ab, c') \, \beta(a, b) = \beta(a, bc') \, \beta(b, c') \, \omega'(a, b, c') . $$ {#eq:mnct-omega-beta}
左边的$F(\alpha)$是$\alpha^\omega$，右边的$\alpha^{\omega'}$属于目标。因此，当且仅当$\omega'/\omega = \partial(\beta^{-1})$时，该方程成立。如果这样的函子存在，则$\omega'/\omega$是一个上同调边界。

反过来，设$\omega'/\omega$是上边界，并把它写成$\partial(\beta^{-1})$。我们还需要单位方程@eq:mnct-lax-unit，它们表示对所有$a$都有$\beta(1, a) c = 1 = \beta(a, 1) c$。把$b = 1$代入@eq:mnct-omega-beta。两个上循环都是归一化的，所以$\beta(a, c') \beta(a, 1) = \beta(a, c') \beta(1, c')$。因此对所有$a$和$c'$都有$\beta(a, 1) = \beta(1, c')$。这些值都是同一个数$b_0$，而$c = b_0^{-1}$满足单位方程。
:::

3-上循环模去上边界的商群就是群上同调$H^3(G, K^\times)$。我们不用这个事实，但这正是这些名字的由来。

## 二元群的符号

我们用加法表示$\mathbb{Z}/2 = \{0, 1\}$。现在的单位元是$0$。

::: proposition prop:mnct-z2 (一个无法去掉的符号)
设$\omega \colon (\mathbb{Z}/2)^3 \to K^\times$是满足$\omega(1, 1, 1) = -1$的映射，其余七个三元组处的值都是$1$。它是归一化的 3-上循环。若$K$的特征不是$2$，则$\omega$不是上边界。
:::

::: proof
我们有$\omega(a, b, c) = (-1)^{abc}$。对@eq:mnct-cocycle，我们比较指数模$2$。模$2$时，可以把$b + c$当作整数和来计算。左边的指数是
$$ bcd + a(b + c)d + abc = bcd + abd + acd + abc , $$
右边等于$ab(c + d) + (a + b)cd = abc + abd + acd + bcd$。它们相等。在$(a, 0, c)$处的值为$1$，所以$\omega$是归一化的。

设$\beta \colon (\mathbb{Z}/2)^2 \to K^\times$为任意映射。由@eq:mnct-coboundary，
$$ \partial \beta(1, 1, 1) = \frac{\beta(1, 1) \, \beta(1, 0)}{\beta(0, 1) \, \beta(1, 1)} = \frac{\beta(1, 0)}{\beta(0, 1)} , \qquad \partial \beta(1, 0, 1) = \frac{\beta(0, 1) \, \beta(1, 1)}{\beta(1, 1) \, \beta(1, 0)} = \frac{\beta(0, 1)}{\beta(1, 0)} . $$
所以对每个上边界都有$\partial \beta(1, 1, 1) \cdot \partial \beta(1, 0, 1) = 1$。但是$\omega(1, 1, 1) \, \omega(1, 0, 1) = -1$，而在$K$中$-1 \neq 1$。
:::

@fig:mnct-pentagon-z2说明了这一点为何成立，而$-\alpha$则不然。在长路径中，中间边含有因子$\omega(1, 1 + 1, 1) = \omega(1, 0, 1) = 1$，因此仅剩两个符号，它们相互抵消。

::: figure fig:mnct-pentagon-z2 {fig=f14-mnct-pentagon-z2 width=0.95}
在$\mathbb{Z}/2$中取四个次数为$1$的向量，使用@prop:mnct-z2中的上循环，所得的五边形。每个角显示各因子的次数，每条边标有$\omega$在该处的值。两条路径上的值的乘积都是$1$。
:::

::: example ex:mnct-sixteen (十六个方程)
对于 $\mathbb{Z}/2$，条件 @eq:mnct-cocycle 是一组 $2^4 = 16$ 方程。对于 @prop:mnct-z2 的 $\omega$，其中十一项写成 $1 = 1$ 而没有符号，五项包含符号。对于 $(a, b, c, d) = (0, 1, 1, 1)$、$(1, 0, 1, 1)$、$(1, 1, 0, 1)$ 和 $(1, 1, 1, 0)$，每边都有一个因子 $-1$。例如，$(1, 1, 0, 1)$ 写道
$$ \omega(1, 0, 1) \, \omega(1, 1, 1) \, \omega(1, 1, 0) = \omega(1, 1, 1) \, \omega(0, 0, 1) , \qquad 1 \cdot (-1) \cdot 1 = (-1) \cdot 1 . $$
$(1, 1, 1, 1)$的方程如图所示，其表达式为$(-1) \cdot 1 \cdot (-1) = 1 \cdot 1$。

有$2^8 = 256$个函数$(\mathbb{Z}/2)^3 \to \{1, -1\}$。程序逐一尝试它们。其中恰好$8$个是上循环，有$2$个是归一化的：常数$1$和$\omega$。
:::

## 一个五边形的程序

对于一个有限群，若其元素个数为 $n$，计算机可以检验 $n^4$ 方程 @eq:mnct-cocycle。设 $\omega$ 的值为单位根 $\zeta$ 的幂，其阶为 $m$。我们存储 $\omega(a, b, c) = \zeta^{w(a, b, c)}$ 的指数 $w(a, b, c)$ 模 $m$，因此乘法变为加法。利用群的乘法表 `g`，软件包 `cocycle` 可对每个四元组进行计算。

```go file=examples/F14/cocycle/cocycle.go region=pentagon
ab, bc, cd := g[a][b], g[b][c], g[c][d]
long = w(a, b, c) + w(a, bc, d) + w(b, c, d)
short = w(ab, c, d) + w(a, b, cd)
```

并按模$m$比较`long`和`short`。对$\mathbb{Z}/n$，加法的进位给出的上循环推广了符号（@exr:mnct-z3）。

范畴$\mathsf{Vect}_K(G, \omega)$的对象、态射和乘积都与分级空间相同，只有结合子不同。第 2 章利用这个符号说明：单子范畴在骨架上不一定能变成严格的。第 5 章回到这个问题：其中哪些范畴有自然的方式来交换$V \otimes W$的两个因子。

::: check chk:mnct-cocycle
1. 对$\mathbb{Z}/2$和$(a, b, c, d) = (0, 1, 1, 1)$，用@prop:mnct-z2中的$\omega$写出@eq:mnct-cocycle。
2. 若$K$的特征为$2$，为什么$\omega$是上边界？
3. 常值映射$\omega = -1$在$G^3$上是否是上循环？与@sec:mnct-opening比较。
:::
