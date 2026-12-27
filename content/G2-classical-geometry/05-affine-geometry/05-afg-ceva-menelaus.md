---
title: 塞瓦定理与梅涅劳斯定理
---

塞瓦定理与梅涅劳斯定理仅使用直线及其上的比值。本节中$ABC$是定义在域$F$上的仿射平面中的一个三角形，点由相对于$A$、$B$、$C$的重心坐标给出。

## 边上的有向比

对于直线$BC$上的点$P \ne C$，@def:afg-ratio的有向比$\overline{BP} / \overline{PC}$是满足$P - B = \lambda (C - P)$的$\lambda$。在$\mathbb{R}$上，当$P$在线段外时，该比值为负。

当$x + y + z \ne 0$时，我们用$(x : y : z)$表示重心坐标为$(x, y, z)/(x + y + z)$的点。直线$BC$上的点$P = (0 : p_2 : p_3)$是$(p_2 B + p_3 C)/(p_2 + p_3)$。于是$P - B$和$C - P$分别是$p_3$倍和$p_2$倍的向量$(C - B)/(p_2 + p_3)$，所以
$$ \frac{\overline{BP}}{\overline{PC}} = \frac{p_3}{p_2} . $$ {#eq:afg-side-ratio}
每个值$\lambda \ne -1$在$P = (0 : 1 : \lambda)$处出现。

::: lemma lem:afg-collinear-det (共线点) {lean="none: this library has not stated it yet"}
重心坐标为$(x_i : y_i : z_i)$（$i = 1, 2, 3$）的三个点共线，当且仅当
$$ \det \begin{bmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{bmatrix} = 0 . $$
:::

::: proof
将一行乘以一个数，不会改变行列式是否为$0$。因此，让矩阵$M$的每一行$(x_i, y_i, z_i)$的元素之和都为$1$。若行向量$c$满足$cM = 0$，则各列之和给出$\sum_i c_i = 0$。对满足$\sum_i c_i = 0$的权重，向量$\sum_i c_i X_i$等于$(\sum_i c_i y_i)(B - A) + (\sum_i c_i z_i)(C - A)$，并且$\sum_i c_i x_i = -\sum_i c_i y_i - \sum_i c_i z_i$。因此，当$c \ne 0$时，$cM = 0$是这三个点的一个仿射相关关系，这说明三点共线。
:::

## 两个定理

设$P$、$Q$、$R$分别是直线$BC$、$CA$、$AB$上的点，且都不是三角形的顶点。记
$$ P = (0 : p_2 : p_3) , \qquad Q = (q_1 : 0 : q_3) , \qquad R = (r_1 : r_2 : 0) , $$
六个数均非零。由@eq:afg-side-ratio，
$$ \frac{\overline{BP}}{\overline{PC}} \cdot \frac{\overline{CQ}}{\overline{QA}} \cdot \frac{\overline{AR}}{\overline{RB}} = \frac{p_3}{p_2} \cdot \frac{q_1}{q_3} \cdot \frac{r_2}{r_1} . $$ {#eq:afg-ratio-product}
经过一个顶点和对边上的一个点的直线，例如@fig:afg-ceva中的$AP$，称为一条[塞瓦线]{.idx}。

::: theorem thm:afg-ceva (塞瓦定理) {lean="none: the proof is long and is left to a later pass"}
塞瓦线$AP$、$BQ$、$CR$共点或互相平行，当且仅当乘积@eq:afg-ratio-product等于$1$。
:::

::: proof
直线$AP$上的点$(1 - t) A + t P$（$t \ne 0$）就是满足$y : z = p_2 : p_3$的点$(x : y : z)$。同样，$BQ$由满足$x : z = q_1 : q_3$的点组成，$CR$由满足$x : y = r_1 : r_2$的点组成。满足$x + y + z = 0$的向量$xA + yB + zC$与$AP$同向，当且仅当$y : z = p_2 : p_3$。

假设乘积为$1$，令$(x, y, z) = (q_1 / q_3, \ p_2 / p_3, \ 1)$。则$y : z = p_2 : p_3$，$x : z = q_1 : q_3$，且$x : y = q_1 p_3 : q_3 p_2 = r_1 : r_2$。若$x + y + z \ne 0$，则点$(x : y : z)$在三条塞瓦线上。否则，$xA + yB + zC$是它们的公共方向。

反过来，设三条塞瓦线交于$X = (x : y : z)$，或平行于方向$xA + yB + zC$。若$X = A$，则$A$在$BQ$上，所以$Q$在直线$AB$和$CA$上，从而$Q = A$，这与题设矛盾。因此$y : z = p_2 : p_3$、$x : z = q_1 : q_3$且$x : y = r_1 : r_2$，乘积为$(z/y)(x/z)(y/x) = 1$。
:::

::: figure fig:afg-ceva {fig=g2-afg-ceva width=0.55}
点$X = (0.25 : 0.35 : 0.4)$的塞瓦定理。三个比值分别为$0.4/0.35$、$0.25/0.4$和$0.35/0.25$，其乘积为$1$。
:::

第二个定理是关于一条与三条边线相交的直线，如@fig:afg-menelaus所示。

::: theorem thm:afg-menelaus (梅涅劳斯定理) {lean="none: the proof is long and is left to a later pass"}
点$P$、$Q$、$R$共线当且仅当乘积@eq:afg-ratio-product等于$-1$。
:::

::: proof
由@lem:afg-collinear-det可知，这些点共线当且仅当
$$ \det \begin{bmatrix} 0 & p_2 & p_3 \\ q_1 & 0 & q_3 \\ r_1 & r_2 & 0 \end{bmatrix} = p_2 q_3 r_1 + p_3 q_1 r_2 = 0 , $$
也就是说，当$p_3 q_1 r_2 / (p_2 q_3 r_1) = -1$时成立。
:::

::: figure fig:afg-menelaus {fig=g2-afg-menelaus width=0.55}
梅涅劳斯定理：该直线与$CA$和$AB$分别交于边的内部，与直线$BC$交于边的外部，所以一个比值为负，乘积为$-1$。
:::

## 重心与瓦里尼翁定理

::: proposition prop:afg-centroid (重心)
设$F$的特征既不等于$2$，也不等于$3$。三角形$ABC$的三条中线交于重心$G = \tfrac13 (A + B + C)$。若$M$是$BC$的中点，则$\overline{AG} / \overline{GM} = 2$。
:::

::: proof
$G = \tfrac13 A + \tfrac23 M$位于中线$AM$上，且$G - A = \tfrac23 (M - A) = 2 (M - G)$。另外两条中线同理。
:::

::: lean prop:afg-centroid
:::

::: proposition prop:afg-varignon (瓦里尼翁定理)
设$A$、$B$、$C$、$D$为仿射空间中的四个点，$K$、$L$、$M$、$N$分别为$AB$、$BC$、$CD$、$DA$的中点。则$L - K = M - N = \tfrac12 (C - A)$。所以$KLMN$是平行四边形，或者它的四个点共线。
:::

::: proof
$L - K = \tfrac12 (B + C) - \tfrac12 (A + B) = \tfrac12 (C - A)$，且$M - N = \tfrac12 (C + D) - \tfrac12 (D + A) = \tfrac12 (C - A)$。
:::

::: lean prop:afg-varignon
:::

## 欧几里得定理的仿射证明

本节命题只用到直线、中点和平行线段的比，仿射双射保持这些对象（@prop:afg-ratio-kept）。由@thm:afg-maps-basis，$\mathbb{R}^2$中的每个三角形都是某个等边三角形在仿射双射下的像。因此，只要命题对等边三角形成立（如@exr:afg-medians），它就对该三角形成立。这个方法不能用于高线，因为高线涉及角度。

亚历山大的梅涅劳斯大约在公元$100$年证明了他的定理 [@heath1921]，乔瓦尼·塞瓦于1678年证明了塞瓦定理 [@ceva1678]，皮埃尔·瓦里尼翁于1731年证明了瓦里尼翁定理 [@varignon1731]。

::: check chk:afg-ceva-menelaus
1. 设$P$为$BC$的中点，$Q$为$CA$上满足$\overline{CQ}/\overline{QA} = 2$的点。直线$AB$上哪个点$R$使$AP$、$BQ$、$CR$共点？
2. 直线$AB$上哪个点$R$使问题1中的$P$、$Q$、$R$共线？
3. 点$(1 : 1 : -2)$有定义吗？$(1 : 1 : -1)$呢？
:::
