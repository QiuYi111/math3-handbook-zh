---
title: 群与浸没
---

## 双不变度量

::: proposition prop:rcur-biinvariant (双不变度量的曲率)
设$G$为一个带有双不变度量的李群。在其李代数中取一组正交基$X, Y$。
$$ K(X, Y) = \tfrac{1}{4} \, |[X, Y]|^2 . $$ {#eq:rcur-biinvariant}
:::

::: proof
由@exr:lcc-lie-group可知$R(X, Y)Y = -\frac{1}{4} [[X, Y], Y] = \frac{1}{4} [Y, [X, Y]]$。该度量是双不变的，因此$\langle [Y, Z], X \rangle = -\langle Z, [Y, X] \rangle$，如同@prop:lcc-biinvariant的证明所示。结合$Z = [X, Y]$可得$\langle R(X, Y) Y, X \rangle = -\frac{1}{4} \langle [X, Y], [Y, X] \rangle = \frac{1}{4} |[X, Y]|^2$。
:::

所以$K \ge 0$，且$K(X, Y) = 0$当且仅当$X$和$Y$可交换。在$SU(2)$上带有@ex:rmet-su2的度量，即单位球面，$K = 1$。因此$|[X, Y]| = 2$对每一对正交基都成立。

## 奥尼尔公式

设$\pi \colon M \to N$为黎曼浸没，把$M$中向量写成水平部分与垂直部分之和，记作$v = v^H + v^V$。对$N$上的向量场$X$，记其水平提升为$\bar{X}$。

::: lemma lem:rcur-lifts (向量场的提升)
设$X, Y$为$N$上的向量场，$V$为垂直向量场。

1. 向量场$[\bar{X}, V]$是垂直的。
2. $\nabla_{\bar{X}} \bar{Y} = \overline{\nabla_X Y} + \frac{1}{2} [\bar{X}, \bar{Y}]^V$.
3. 在一点处$[\bar{X}, \bar{Y}]^V$的值仅取决于该点处$\bar{X}$和$\bar{Y}$的值。
:::

::: proof
场$\bar{X}$与$X$是$\pi$相关的，并且与$0$是$V$相关的（@def:vff-related）。所以$[\bar{X}, V]$与$[X, 0] = 0$是$\pi$相关的，并且与$[X, Y]$是$[\bar{X}, \bar{Y}]$相关的。这就是1，并且它表明$[\bar{X}, \bar{Y}]^H = \overline{[X, Y]}$。

对于 2，使用 Koszul 公式（@eq:lcc-koszul）。对于第三项提升 $\bar{Z}$，其所有项都是 $X, Y, Z$ 在 $N$ 上的项，因为 $\langle \bar{X}, \bar{Y} \rangle = \langle X, Y \rangle \circ \pi$。所以 $\langle \nabla_{\bar{X}} \bar{Y}, \bar{Z} \rangle = \langle \nabla_X Y, Z \rangle \circ \pi$。对于垂直的 $V$，函数 $\langle \bar{X}, \bar{Y} \rangle$ 沿纤维是常数，其与 $V$ 的括号是垂直的。只剩下 $2 \langle \nabla_{\bar{X}} \bar{Y}, V \rangle = \langle [\bar{X}, \bar{Y}], V \rangle$。

对 3，设$\varphi$为$M$上的函数。则$[\bar{X}, \varphi \bar{Y}]^V = \varphi [\bar{X}, \bar{Y}]^V + (\bar{X}\varphi) \bar{Y}^V$，且$\bar{Y}^V = 0$。所以对水平向量场而言，括号的垂直部分关于函数是线性的。
:::

我们可用 3 写出点处两个水平向量的$[u, v]^V$。

::: theorem thm:rcur-oneill (奥尼尔公式)
设$x, y$是在$N$上某一点的正交向量，其水平提升为$\bar{x}, \bar{y}$，到达$M$上的某一点。则
$$ K_N(x, y) = K_M(\bar{x}, \bar{y}) + \tfrac{3}{4} \, \big| [\bar{x}, \bar{y}]^V \big|^2 . $$ {#eq:rcur-oneill}
:::

::: proof
把$x, y$延拓为点附近的一对可交换向量场$X, Y$。则$A = [\bar{X}, \bar{Y}]$是垂直的。在
$$ \langle R(\bar{X}, \bar{Y}) \bar{Y}, \bar{X} \rangle = \langle \nabla_{\bar{X}} \nabla_{\bar{Y}} \bar{Y}, \bar{X} \rangle - \langle \nabla_{\bar{Y}} \nabla_{\bar{X}} \bar{Y}, \bar{X} \rangle - \langle \nabla_A \bar{Y}, \bar{X} \rangle $$
我们使用这个引理。第一项是 $\langle \nabla_X \nabla_Y Y, X \rangle$，因为 $[\bar{Y}, \bar{Y}] = 0$。在第二项中，$\nabla_{\bar{X}} \bar{Y} = \overline{\nabla_X Y} + \frac{1}{2} A$，且 $\langle \nabla_{\bar{Y}} A, \bar{X} \rangle = -\langle A, \nabla_{\bar{Y}} \bar{X} \rangle = \frac{1}{2} |A|^2$。所以第二项是 $-\langle \nabla_Y \nabla_X Y, X \rangle - \frac{1}{4} |A|^2$。在第三项中，$\nabla_A \bar{Y} = \nabla_{\bar{Y}} A + [A, \bar{Y}]$，括号是竖直的。因此这一项是 $-\frac{1}{2} |A|^2$。总和是 $K_M(\bar{x}, \bar{y}) = K_N(x, y) - \frac{3}{4} |A|^2$。
:::

这就是**奥尼尔公式**[@oneill1966]。黎曼浸没绝不会使水平平面的曲率变小。特别地，设$G$为带有双不变度量的紧致李群，$G \to N$为满射黎曼浸没。则由@prop:rcur-biinvariant可知，$N$满足$K \ge 0$。第 11 章有很多这样的商空间。

## 复射影空间

::: corollary cor:rcur-cpn ($\mathbb{C}P^n$的曲率)
给$\mathbb{C}P^n$赋予@def:rmet-fubini-study的度量。设$u, v$为点$z \in S^{2n+1}$处的正交水平向量，$\langle \cdot, \cdot \rangle$为实内积。它们的像张成的平面有
$$ K = 1 + 3 \langle iu, v \rangle^2 . $$ {#eq:rcur-cpn}
对$n = 1$，这个值是$4$。对$n \ge 2$，它取从$1$到$4$的所有值。该度量是爱因斯坦度量，满足$\operatorname{Ric} = 2(n+1) \, g$。
:::

::: proof
垂直方向由单位向量$iz$张成。将$u, v$扩展至水平场$U, V$。沿$U$对$z \mapsto iz$的导数为$iU$，且$\langle V, iz \rangle = 0$。所以
$$ \langle [U, V], iz \rangle = \langle \bar{\nabla}_U V - \bar{\nabla}_V U, iz \rangle = -\langle V, iU \rangle + \langle U, iV \rangle = -2 \langle iU, V \rangle , $$
其中$\bar{\nabla}$是$\mathbb{C}^{n+1}$中的导数。球面的$K = 1$，所以由@eq:rcur-oneill得$1 + \frac{3}{4} \cdot 4 \langle iu, v \rangle^2$。

向量$iu$是水平的，并且与$u$正交。对于$n = 1$，水平空间的维数为$2$，因此$v = \pm iu$。对于$n \ge 2$，存在一个单位水平向量$w$，它与$u$和$iu$正交，且$v = \cos t \, iu + \sin t \, w$给出$1 + 3 \cos^2 t$。对于里奇曲率，取一组正交归一基$u, iu, w_1, \dots, w_{2n-2}$。曲率之和为$4 + (2n - 2)$。
:::

一条复线有 $K = 4$。一个带 $\langle iu, v \rangle = 0$ 的实平面有 $K = 1$。

## 伯杰球面

::: example ex:rcur-berger (Berger 球面)
在$S^3 = SU(2)$上存在左不变的正交$1$-形式，包含$d\sigma^1 = -2 \sigma^2 \wedge \sigma^3$及其循环形式，而$\sigma^3$与沿霍普夫纤维的单位向量场对偶。对于$\varepsilon > 0$，设$\theta^1 = \sigma^1$、$\theta^2 = \sigma^2$、$\theta^3 = \varepsilon \sigma^3$。度量$g_\varepsilon = \sum_i (\theta^i)^2$将纤维的长度乘以$\varepsilon$。你可以验证第一结构方程。
$$ \omega^1_2 = \big( \varepsilon - \tfrac{2}{\varepsilon} \big) \theta^3 , \qquad \omega^2_3 = -\varepsilon \, \theta^1 , \qquad \omega^3_1 = -\varepsilon \, \theta^2 . $$
然后 $\Omega^1_2 = (4 - 3\varepsilon^2) \, \theta^1 \wedge \theta^2$、$\Omega^2_3 = \varepsilon^2 \, \theta^2 \wedge \theta^3$ 和 $\Omega^3_1 = \varepsilon^2 \, \theta^3 \wedge \theta^1$。因此，包含纤维方向的平面具有 $K = \varepsilon^2$，水平面具有 $K = 4 - 3\varepsilon^2$（@fig:rcur-berger）。对于 $\varepsilon < 1$，所有平面的值介于这两个值之间，因为法向量为 $\nu$ 的平面，其值是三个值的加权平均，权重为 $\nu_i^2$。底面始终为 $S^2(\frac{1}{2})$ 与 $K = 4$。这与 @eq:rcur-oneill 相符：$|[e_1, e_2]^V| = 2\varepsilon$，和 $4 - 3\varepsilon^2 + \frac{3}{4} (2\varepsilon)^2 = 4$。
:::

::: figure fig:rcur-berger {fig=g8-rcur-berger width=1.0}
Berger 球面。（a）包含纤维方向的平面的曲率$\varepsilon^2$，以及水平面的曲率$4 - 3\varepsilon^2$。阴影带包含所有截面曲率。（b）标量曲率$8 - 2\varepsilon^2$，其数值来自程序（圆点），以及体积$2\pi^2 \varepsilon$。
:::

对于$\varepsilon \to 0$，体积趋于$0$，但所有曲率保持在$0$与$4$之间。

::: check chk:rcur-groups
1. 在带双不变乘积度量的$SU(2) \times SU(2)$上，哪些左不变平面是平坦的？
2. 设$\pi \colon M \to N$为黎曼浸没，且$K_N \le 0$。关于$K_M$在水平面上的取值，你能得出什么结论？
3. 对于哪些$\varepsilon$，$\operatorname{Ric} > 0$成立于$g_\varepsilon$？
:::
