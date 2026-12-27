---
title: 圆盘与半平面
---

设$\mathbb{D} = \{ z : |z| < 1 \}$为单位圆盘，$\mathbb{H} = \{ z : \operatorname{Im} z > 0 \}$为上半平面。两者均以$\hat{\mathbb{C}}$中的圆为边界，一个莫比乌斯变换可将其中一个映射到另一个。本节描述该变换以及两个区域的自同构。

## 凯莱变换

::: definition def:conf-cayley (凯莱变换)
**凯莱变换**是莫比乌斯变换
$$ C(z) = \frac{z - i}{z + i} , \qquad C^{-1}(w) = i \, \frac{1 + w}{1 - w} . $$ {#eq:conf-cayley}
:::

::: lean def:conf-cayley
:::

::: proposition prop:conf-cayley (从半平面到圆盘) {lean="none: this library has only that the half plane goes into the disc, not that the map is onto"}
凯莱变换将$\mathbb{H}$映射到$\mathbb{D}$，将$\mathbb{R} \cup \{\infty\}$映射到单位圆，并且$C(i) = 0$、$C(0) = -1$、$C(1) = -i$、$C(\infty) = 1$。
:::

::: proof
数$|C(z)| = \frac{|z - i|}{|z + i|}$小于$1$当且仅当$z$比$-i$更接近$i$，即当$\operatorname{Im} z > 0$成立。它等于$1$当且仅当$z$是实数。由于$C$是$\hat{\mathbb{C}}$上的双射，而$C^{-1}$通过相同的计算将$\mathbb{D}$映射到$\mathbb{H}$，因此$C$将$\mathbb{H}$映射到$\mathbb{D}$。
:::

@fig:conf-cayley展示了$\mathbb{H}$中网格的像。水平直线$\operatorname{Im} z = t$映射到$\mathbb{D}$中的圆，这些圆在$1 = C(\infty)$处与单位圆相切。竖直直线映射到与单位圆正交的圆弧，因为它们是与$\mathbb{R}$正交的直线的一部分。

::: figure fig:conf-cayley {fig=n5-conf-cayley width=0.66 panels=2}
(a) $\mathbb{H}$中的直线$\operatorname{Re} z = k/2$、$-4 \le k \le 4$和$\operatorname{Im} z = 0.25, 0.5, 1, 2$。(b) 它们在凯莱变换下的像。直线$\operatorname{Im} z = t$映射到以$\frac{t}{1 + t}$为圆心、$\frac{1}{1 + t}$为半径的圆，该圆在$1$处与单位圆相切。点$i$映射到$0$。
:::

## 单位圆盘的自同构

对于$a \in \mathbb{D}$设
$$ \varphi_a(z) = \frac{z - a}{1 - \bar a z} . $$ {#eq:conf-phi}
它的极点$\frac{1}{\bar a}$位于闭圆盘之外，且$\varphi_a(a) = 0$。直接计算可得下面的恒等式
$$ 1 - |\varphi_a(z)|^2 = \frac{(1 - |a|^2)(1 - |z|^2)}{|1 - \bar a z|^2} , $$ {#eq:conf-phi-identity}
因为 $|1 - \bar a z|^2 - |z - a|^2 = 1 + |a|^2 |z|^2 - |z|^2 - |a|^2 = (1 - |a|^2)(1 - |z|^2)$。

::: proposition prop:conf-phi (映射$\varphi_a$) {lean="none: this library has only that the disc goes into itself, not that the map is conformal and onto"}
设 $a \in \mathbb{D}$。映射 $\varphi_a$是将 $\mathbb{D}$共形地映射到 $\mathbb{D}$，具有 $\varphi_a(a) = 0$，且 $\varphi_a^{-1} = \varphi_{-a}$。它将单位圆映射到自身，且
$$ \varphi_a'(0) = 1 - |a|^2 , \qquad \varphi_a'(a) = \frac{1}{1 - |a|^2} . $$ {#eq:conf-phi-derivative}
:::

::: proof
由@eq:conf-phi-identity，当$|z| < 1$时$|\varphi_a(z)| < 1$，当$|z| = 1$时$|\varphi_a(z)| = 1$。计算表明$\varphi_{-a}(\varphi_a(z)) = z$，所以$\varphi_{-a}$是$\varphi_a$的逆，并且同理把$\mathbb{D}$映射到$\mathbb{D}$。因此$\varphi_a$是$\mathbb{D}$上的双射。由@eq:conf-mobius-derivative可知$\varphi_a'(z) = \frac{1 - |a|^2}{(1 - \bar a z)^2}$，这给出@eq:conf-phi-derivative，且该值永不为$0$。
:::

::: definition def:conf-disc-automorphism (单位圆盘的自同构)
一个**单位圆盘的自同构**是将$\mathbb{D}$共形映射到$\mathbb{D}$的映射。转动$z \mapsto e^{i\theta} z$、映射$\varphi_a$及其复合都是圆盘的自同构。
:::

::: lean def:conf-disc-automorphism
:::

下一节将证明，圆盘的每个自同构都可写成$e^{i\theta} \varphi_a$的形式，其中$\theta$和$a$可取适当的值（@thm:conf-disc-automorphisms）。因此，自同构可以把任一点映到任一点：$\varphi_{-b} \circ \varphi_a$把$a$映射到$b$。@fig:conf-disc-automorphism展示了$\varphi_a$如何移动圆盘。靠近$a$的点被移到$0$并散开，另一侧的点则靠近圆周。

::: figure fig:conf-disc-automorphism {fig=n5-conf-disc-automorphism width=0.66 panels=2}
(a) 圆$|z| = 0.2, 0.4, 0.6, 0.8$以及$\mathbb{D}$的十二条半径。(b) 它们在$\varphi_a$下的像，其中$a = 0.5$。圆映射到圆，半径映射到经过$\varphi_a(0) = -0.5$和$\varphi_a(\infty) = -\frac{1}{\bar a} = -2$的圆弧。
:::

## 半平面的自同构

对于矩阵为实矩阵的莫比乌斯变换$T$，简单计算可得
$$ \operatorname{Im} T(z) = \frac{(ad - bc) \operatorname{Im} z}{|cz + d|^2} . $$ {#eq:conf-im}

::: proposition prop:conf-half-plane-automorphisms (半平面的自同构) {lean="none: this library has only that these maps are automorphisms, not that there are no others"}
设$a, b, c, d$为实数且满足$ad - bc = 1$。则$T(z) = \frac{az + b}{cz + d}$是$\mathbb{H}$的一个自同构。$\mathbb{H}$的每一个自同构都具有这种形式，矩阵$M$和$-M$给出相同的映射。
:::

::: proof
由@eq:conf-im可知，$T$将$\mathbb{H}$映射到$\mathbb{H}$，其逆映射同样如此，其实矩阵为$\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$，行列式为$1$。反之，设$F$是$\mathbb{H}$的一个自同构。则$C \circ F \circ C^{-1}$是$\mathbb{D}$的一个自同构，因此由@thm:conf-disc-automorphisms知它是莫比乌斯变换，且$F$也是莫比乌斯变换。它将$\mathbb{H}$映射到$\mathbb{H}$，由连续性可知，它将边界$\mathbb{R} \cup \{\infty\}$映射到自身。于是$F$将$0, 1, \infty$映射到$\mathbb{R} \cup \{\infty\}$上的三个点，且@alg:conf-three-points的矩阵是实矩阵。由@eq:conf-im知，其行列式$\delta$为正，因为$F(i) \in \mathbb{H}$，且将其除以$\sqrt\delta$后所得矩阵的行列式为$1$。最后一点是@thm:conf-mobius-group的第3部分。
:::

兰兰所研究的$\mathbb{H}$的自同构对应于行列式为$1$的实$2 \times 2$矩阵，其中$M$与$-M$互为等价。映射$S(z) = -\frac{1}{z}$对应的矩阵为$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，以及平移$z \mapsto z + 1$都具有整数矩阵。行列式为$1$且具有整数矩阵的映射，是数论中的模变换。

::: check chk:conf-disc
1. 找出一个将$\frac12$映射到$-\frac{i}{2}$的$\mathbb{D}$的自同构。
2. 找出一个将$i$映射到$2 + 3i$的$\mathbb{H}$的自同构。
3. 证明$z \mapsto \frac{2z + 1}{z + 1}$把$\mathbb{H}$映满$\mathbb{H}$。
:::
