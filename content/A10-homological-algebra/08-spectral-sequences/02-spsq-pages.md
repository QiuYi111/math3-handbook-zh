---
title: 页
---

## 定义

设$\mathcal{A}$是阿贝尔范畴。$\mathcal{A}$中以$p, q \in \mathbb{Z}$为指标的一族对象$E^{p,q}$称为*双分级对象*，$p + q$是位置$(p, q)$的*总次数*。

::: definition def:spsq-spectral-sequence (谱序列)
$\mathcal{A}$中从$a \geq 0$开始的**谱序列**由下列数据组成，每个整数$r \geq a$对应一组数据：

1. 双分级对象$E_r$，即谱序列的**页**$r$；
2. 态射
$$ d_r\colon E_r^{p,q} \to E_r^{p+r,\,q-r+1} $$ {#eq:spsq-bidegree}
对所有$p$和$q$，满足$d_rd_r = 0$；
3. 从$E_r$的上同调到$E_{r+1}$的同构，即
$$ E_{r+1}^{p,q} \cong \ker\left( d_r\colon E_r^{p,q} \to E_r^{p+r,\,q-r+1} \right) \big/ \operatorname{im}\left( d_r\colon E_r^{p-r,\,q+r-1} \to E_r^{p,q} \right) . $$ {#eq:spsq-next-page}

一个谱序列的态射 $f\colon E \to E'$ 是一组态射 $f_r\colon E_r^{p,q} \to E_r'^{p,q}$，它们与 $d_r$ 相容，且 $f_{r+1}$ 是 $f_r$ 在上同调上诱导的态射。
:::

::: lean def:spsq-spectral-sequence
:::

所以$d_r$向右移动$r$步，向下移动$r - 1$步，并使总次数增加$1$。@fig:spsq-arrows画出前四页。一页连同它的微分决定下一页，但不决定下一页的微分。每一页的微分都是新的信息，也是难点所在。第3部分中的同构是数据的一部分，我们把它当作等式使用。

::: figure fig:spsq-arrows {fig=a10-spsq-arrows width=0.95}
离开同一位置的微分$d_1$、$d_2$、$d_3$和$d_4$。灰线连接总次数相同的位置。每条箭头的终点落在下一条线上。
:::

许多序列从$a = 1$或$a = 2$开始。对于同调，把各页写成$E^r_{p,q} = E_r^{-p,-q}$。这时微分是$d^r\colon E^r_{p,q} \to E^r_{p-r,\,q+r-1}$。它向左上方延伸，并使总次数减少$1$。下面的每条陈述都有同调版本。

## 长期存活的循环与边界

这个定义不断将$E_r$替换为一个子商。所有这些子商都可以在第一页中看到。

::: proposition prop:spsq-cycles-boundaries (第一页以内的所有页面) {lean="none: the proof is long and is left to a later pass"}
在每一个位置$(p, q)$都有子对象
$$ 0 = B_a \subseteq B_{a+1} \subseteq B_{a+2} \subseteq \cdots \subseteq Z_{a+2} \subseteq Z_{a+1} \subseteq Z_a = E_a^{p,q} $$ {#eq:spsq-chain}
满足对一切$r \geq a$，$E_r^{p,q} = Z_r^{p,q}/B_r^{p,q}$。微分 $d_r$ 诱导一个同构
$$ Z_r^{p,q}/Z_{r+1}^{p,q} \cong B_{r+1}^{p+r,\,q-r+1}/B_r^{p+r,\,q-r+1} . $$ {#eq:spsq-exchange}
:::

::: proof
令$Z_a = E_a$，$B_a = 0$。假设$E_r = Z_r/B_r$在所有位置成立。$Z_r/B_r$的子对象与包含$B_r$的$Z_r$的子对象一一对应。设$Z_{r+1}$对应$\ker d_r$，并设$B_{r+1}$对应到达该位置的$d_r$的像。由于$d_rd_r = 0$，有$B_r \subseteq B_{r+1} \subseteq Z_{r+1} \subseteq Z_r$。由@eq:spsq-next-page可得，$E_{r+1}$是$\ker d_r/\operatorname{im} d_r = Z_{r+1}/B_{r+1}$。$E_r^{p,q}$模$\ker d_r$的商是$Z_r/Z_{r+1}$，它同构于$d_r$在目标处的像，而后者是$B_{r+1}/B_r$。
:::

$Z_r$中的一个元素“存活到第$r$页”。对于$d_r$之前的所有微分，它都是余循环。由@eq:spsq-exchange，一个位置失去的上余循环对应另一个位置增加的上边缘，如@fig:spsq-shrinking所示。

::: figure fig:spsq-shrinking {fig=a10-spsq-shrinking width=0.95}
物体$E_a$位于同一处。从上方看，上闭链$Z_r$在缩小；从下方看，上边界$B_r$在增大。第$r$页就是介于二者之间的部分，而极限页永远不会被消去。
:::

## 极限页

假设在位置$(p, q)$处，所有离开或到达的微分$d_r$从某一页$r_0$开始都是$0$，这里$r_0$可能依赖于该位置。于是$E_{r_0}^{p,q} = E_{r_0+1}^{p,q} = \cdots$，我们称这个对象为$E_\infty^{p,q}$。如果这对每个位置都成立，那么$E_\infty^{p,q}$构成*极限页*$E_\infty$。在模范畴中，极限页在任何情形下都存在。它是$Z_\infty/B_\infty$，其中$Z_\infty = \bigcap_r Z_r$和$B_\infty = \bigcup_r B_r$，并且在两种定义都适用的地方，它与第一个定义一致。

一个*第一象限*谱序列对$p < 0$和$q < 0$有$E_a^{p,q} = 0$。那么这一点在所有页上都成立。

::: proposition prop:spsq-first-quadrant (第一象限的极限) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
在第一象限谱序列中，对$r \geq a$满足$r > \max(p, q + 1)$的所有项，有$E_\infty^{p,q} = E_r^{p,q}$。
:::

::: proof
从$(p, q)$出发的微分$d_r$落在$q - r + 1$行，当$r > q + 1$时这一行为负。到达$(p, q)$的微分从$p - r$列出发，当$r > p$时这一列为负。所以当$r > \max(p, q + 1)$时，两者都是$0$。
:::

对于$a = 2$，这得到$E_\infty^{1,0} = E_2^{1,0}$和$E_\infty^{0,1} = E_3^{0,1}$，例如。谱序列在第$s$页坍缩，如果$d_r = 0$对所有$r \geq s$成立。那么$E_\infty = E_s$。在许多情况下，某一页的形式迫使这一点成立。如果$E_s$的所有非零位置的总次数均为偶数，例如，则每个$d_r$满足$r \geq s$都从$0$开始或结束。

::: example ex:spsq-pages (开端复形的各页)
@sec:spsq-opening的各轮就是谱序列的$E_0$、$E_1$、$E_2$和$E_3$页。第$0$页由各层组成，$d_0$是层内的微分。其余各页具有如下维度。

| 位置$(p, q)$ | $(0, 0)$ | $(0, 1)$ | $(1, 0)$ | $(2, -2)$ | $(2, -1)$ |
| --- | --- | --- | --- | --- | --- |
| $E_1$中的类 | $x_0, x_0'$ | $y_0$ | $y_1'$ | $x_2$ | $y_2$ |
| $\dim E_1$ | $2$ | $1$ | $1$ | $1$ | $1$ |
| $\dim E_2$ | $1$ | $1$ | $0$ | $1$ | $1$ |
| $\dim E_3$ | $0$ | $1$ | $0$ | $1$ | $0$ |

这里$d_1\colon E_1^{0,0} \to E_1^{1,0}$把$x_0'$送到$y_1'$，把$x_0$送到$0$。微分$d_2\colon E_2^{0,0} \to E_2^{2,-1}$把$x_0$送到$y_2$。从第$3$页起，所有微分都是$0$，因为它们会使$p$至少增加$3$。所以$E_\infty = E_3$。在@eq:spsq-chain的$a = 1$情形中，位置$(0, 0)$处的上闭链有$\dim Z_1 = 2$、$\dim Z_2 = 1$和$Z_3 = 0$。在$(2, -1)$处，上边界有$B_1 = B_2 = 0$和$\dim B_3 = 1$。
:::

::: check chk:spsq-pages
1. 在一个从$a = 2$开始的第一象限谱序列中，列出能到达位置$(4, 0)$的微分及其出发位置。
2. 一个向量空间谱序列从$a = 2$开始，$E_2^{0,1}$和$E_2^{2,0}$的维数都是$1$。其余位置都是$0$。可能的极限页有哪些？
3. 为什么在有限维向量空间中，如果处处都有$E_{r+1} \cong E_r$，就能推出$d_r = 0$？
:::
