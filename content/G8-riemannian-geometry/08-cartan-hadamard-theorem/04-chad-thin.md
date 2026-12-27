---
title: 细三角形。
---

余弦不等式把一条边与平面中的边作比较。下一个定理比较三角形中的所有弦。对于Hadamard流形$H$中的三个点$x, y, z$，*比较三角形*是平面中一个三边分别相等的三角形$\bar{x}, \bar{y}, \bar{z}$。它在平面的等距变换下唯一。边$xy$上的点$a$，对应线段$\bar{x}\bar{y}$上满足$|\bar{x} - \bar{a}| = d(x, a)$的*比较点*$\bar{a}$。

::: theorem thm:chad-cat0 (三角形是细的。)
1. 设$p \in H$，并设$c \colon [0, 1] \to H$为长度是$L$的测地线。则对$t \in [0, 1]$，
$$ d(p, c(t))^2 \le (1 - t) \, d(p, c(0))^2 + t \, d(p, c(1))^2 - t(1 - t) L^2 . $$ {#eq:chad-cat0}
2. 设$a, b$为三角形$x, y, z$各边上的点，比较点为$\bar{a}, \bar{b}$。则$d(a, b) \le |\bar{a} - \bar{b}|$。
:::

::: proof
对于命题1，设$h(t) = d(p, c(t))^2 - L^2 t^2$。由@prop:chad-convex（命题1）得$h'' \ge 2L^2 - 2L^2 = 0$。所以$h(t) \le (1 - t)h(0) + t h(1)$，这就是结论。在平面中$h'' = 0$，且取到等号。

对于2，如果$a$和$b$位于同侧，则两距离相等。否则，令$a$在$xy$上，$b$在$xz$上，且在从$x$到$z$的$t$处。首先取$p = z$和边$xy$（见1）。在平面中，右边有相同的数值，因此$d(z, a) \le |\bar{z} - \bar{a}|$。再取$p = a$和边$xz$：
$$ d(a, b)^2 \le (1 - t) \, d(a, x)^2 + t \, d(a, z)^2 - t(1 - t) \, d(x, z)^2 . $$
这里$d(a, x) = |\bar{a} - \bar{x}|$，并且$d(a, z) \le |\bar{a} - \bar{z}|$。所以右端至多为$|\bar{a} - \bar{b}|^2$。
:::

图中的两条弦@fig:chad-triangle显示了这种差异有多大。

::: figure fig:chad-triangle {fig=g8-chad-triangle width=1.0}
(a) $\mathbb{H}^2$中的一个三角形，三边为$d(x, y) = 3$、$d(x, z) = 2.8$和$d(y, z) = 3.2$。点$a$是$xy$的中点，点$b$位于从$x$到$z$的$\frac{3}{5}$处。这条弦长$d(a, b) = 1.175$。(b) 比较三角形，其中弦的长为$1.759$。两个三角形的角和分别为$74.6°$和$180°$。
:::

命题2只涉及距离，而不涉及张量或导数。所以它也适用于非流形的空间，本章最后一节将回到这一点。在球面上，该不等式不成立。三个角都是直角的三角形，三边都是$\frac{\pi}{2}$。从一个顶点到对边中点的距离为$\frac{\pi}{2}$，而比较值为$\frac{\sqrt{3}}{2} \cdot \frac{\pi}{2}$。

## 凸集的最近点。

::: proposition prop:chad-projection (投影)
设$C \subseteq H$为非空闭凸集。对每个$x \in H$，在$C$中恰有一个最近点$\pi_C(x)$。对所有$y \in C$，
$$ d(x, y)^2 \ge d(x, \pi_C(x))^2 + d(\pi_C(x), y)^2 , $$ {#eq:chad-projection}
并且映射$\pi_C \colon H \to C$是连续的。
:::

::: proof
$H$的闭球是紧致的（@thm:hori-hopf-rinow），因此$x$在$C$中有一个最近点$q$。设$y \in C$，令$c$为从$q$到$y$的测地线。它位于$C$中，因此由@eq:chad-cat0
$$ d(x, q)^2 \le d(x, c(t))^2 \le (1 - t) \, d(x, q)^2 + t \, d(x, y)^2 - t(1 - t) \, d(q, y)^2 . $$
减去$(1 - t) d(x, q)^2$，除以$t$，再令$t \to 0$。这正是对$q$成立的@eq:chad-projection。如果$y$也是最近点，则由它可得$d(q, y) = 0$。

为证明连续性，设$x_i \to x$，$q_i = \pi_C(x_i)$。则$d(x_i, q_i) \le d(x_i, q)$，所以序列$q_i$有界。收敛子列的极限$q'$属于$C$，并满足$d(x, q') \le d(x, q)$，因此$q' = q$。故$q_i \to q$。
:::

在球面上，唯一性不成立：赤道上的每一个点都是北极点的最近点。@exr:chad-projection在$H$中给出了更多说明：映射$\pi_C$不会增大距离。

::: check chk:chad-thin
1. @thm:chad-cat0中命题2的证明在哪里两次使用了命题1？
2. $\mathbb{R}^n$中哪些三角形在@thm:chad-cat0的命题2中取等号？
3. 设$C$是$\mathbb{H}^2$中一条测地线的像。在点$\pi_C(x)$处，$C$与指向$x \notin C$的测地线之间的夹角是多少？
:::
