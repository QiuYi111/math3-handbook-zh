---
title: 一条曲线及其函数
---

在本书中，$k$是一个代数闭域，特征可以是任意的，除非文本另有说明。在本节中
$$ C = V(y^2 - x^3 - x^2) \subseteq k^2 $$
这是@fig:avar-opening的曲线，称为节点三次曲线，将在大多数章节中再次出现。

## 曲线上的点

过原点的直线$y = tx$与$C$相交于$t^2x^2 = x^3 + x^2$，即$x = 0$或$x = t^2 - 1$。因此每条斜率$t$对应一个点。
$$ \varphi(t) = (t^2 - 1, \; t(t^2 - 1)) = (t^2 - 1, \; t^3 - t) . $$ {#eq:avar-node-map}
对于$t = 2$这是$(3, 6)$，且$36 = 27 + 9$。

::: proposition prop:avar-node-points (结点的三次曲线上的点)
映射$\varphi$将$k$映射到$C$。具有$a \neq 0$的点$(a, b) \in C$来自唯一值$t = b/a$。仅有$a = 0$的点是原点，它来自$t = 1$和$t = -1$。
:::

::: proof
点$\varphi(t)$在$C$上，因为在$x = t^2 - 1$处有$(t^3 - t)^2 = t^2(t^2 - 1)^2$和$x^3 + x^2 = x^2(x + 1) = (t^2 - 1)^2t^2$。设$(a, b) \in C$且$a \neq 0$，令$t = b/a$。用$b^2 = a^3 + a^2$除以$a^2$得$t^2 = a + 1$。因此$a = t^2 - 1$和$b = ta = t^3 - t$，即$\varphi(t) = (a, b)$。反之，设$\varphi(s) = (a, b)$且$a \neq 0$，得到$s = b/a$。若$a = 0$，则$b^2 = 0$，所以$b = 0$；而且$\varphi(t) = (0, 0)$当且仅当$t^2 = 1$。
:::

::: lean prop:avar-node-points
:::

若$k$的特征不是$2$，则$1 \neq -1$，曲线在原点处经过自身两次。特征为$2$时，有$1 = -1$，且$\varphi$是双射。于是方程变成$(y + x)^2 = x^3$，所以坐标$x$和$y + x$把$C$变成@sec:avar-maps的尖点三次曲线。关于“节点”的陈述要求特征不同于$2$。

在$\mathbb{C}$上，值$t = i$给出点$(-2, -2i)$，而实际图像并未显示该点。

## 曲线上的函数

一个多项式$f \in k[x, y]$给出一个函数$C \to k$。哪些多项式给出函数$0$？$F = y^2 - x^3 - x^2$的倍数就可以。我们证明没有别的，并找出所有这些函数组成的环。

::: proposition prop:avar-node-ring (节点三次曲线上的函数) {lean="none: the ideal of the nodal cubic and the image ring k[t^2 - 1, t^3 - t] need a computation with polynomial ideals and subrings that Mathlib does not give as a short proof"}
1. 所有在$C$上恒为零的多项式理想是$(F)$。
2. 映射$f \mapsto f(t^2 - 1, t^3 - t)$诱导出从$k[x, y]/(F)$到$k[t]$的子环$R = k[t^2 - 1, \, t^3 - t]$的同构。
3. $R$由具有$u, w \in k[z]$和$w(1) = 0$的$u(t^2) + t\,w(t^2)$构成。
:::

::: proof
设$\alpha : k[x, y] \to k[t]$为代换$f \mapsto f(t^2 - 1, t^3 - t)$。作为关于$y$的多项式，$F$是首一的、次数为$2$的多项式。带余除法得到$f = qF + r_0(x) + r_1(x)y$，所以
$$ \alpha(f) = r_0(t^2 - 1) + t\,(t^2 - 1)\,r_1(t^2 - 1) . $$ {#eq:avar-node-image}
第一项仅含$t$的偶次幂，第二项仅含奇次幂。因此$\alpha(f) = 0$仅在$r_0 = r_1 = 0$成立，即在$f \in (F)$下成立。故$\alpha$的核为$(F)$，这证明了第2部分。在@eq:avar-node-image中，$r_0(z - 1)$是任意多项式$u(z)$，$(z - 1)r_1(z - 1)$是任意多项式$w(z)$，且满足$w(1) = 0$。这是第3部分。

由@prop:avar-node-points，$f$在$C$上为零，当且仅当$t$中的多项式$\alpha(f)$在$k$的每个元素处都取值为$0$。代数闭域是无限的，所以这等价于$\alpha(f) = 0$（A4，@thm:pring-roots）。这就证明了第 1 部分。
:::

函数$t$在$R$中缺失，因为这里$w = 1$和$w(1) \neq 0$。

$R$对交叉点知道什么？对于$g = u(t^2) + t\,w(t^2)$我们有$g(1) - g(-1) = 2w(1)$。所以在特征不同于$2$的情况下
$$ R = \{ g \in k[t] : g(1) = g(-1) \} . $$ {#eq:avar-node-condition}
一个关于$t$的多项式在曲线上的函数，当且仅当它无法区分节点处的两个$t$值。在特征为$2$的情况下，这一条件为空。

::: example ex:avar-node-maximal (点作为极大理想)
设$p = (a, b)$是$C$上的一个点。在$p$处取值为$0$的函数$g \in R$构成一个理想$\mathfrak{m}_p$，它是满同态$R \to k$的核。因此$\mathfrak{m}_p$是一个极大理想。在更大的环$k[t]$中，当特征不是$2$时，极大理想$(t - 1)$与$(t + 1)$不同。但由@eq:avar-node-condition得$(t - 1) \cap R = (t + 1) \cap R = \mathfrak{m}_{(0, 0)}$。所以$k[t]$中的两个极大理想位于$R$的一个极大理想之上，这说明直线上的两个点被粘合在一起。环$k[t]$在$R$上整，因为$t$是$z^2 - t^2$的根，且$t^2 \in R$，所以这是“位于其上方”的一种情形（A7，@thm:intx-lying-over）。
:::

@sec:avar-dictionary证明了这种环的每个极大理想都是某个点$p$的$\mathfrak{m}_p$。

::: check chk:avar-opening
1. 设$k = \mathbb{C}$。求$C$上点$(8, -24)$和$(-1, 0)$处$t$的值。
2. $t^3$、$t^3 - t$、$t^4 + 5$和$t^5 - t^3$中哪些在$R$内？
3. 哪些过原点的直线仅在原点处与$C$相交？
:::
