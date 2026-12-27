---
title: 练习
---

::: exercise exr:hypg-cycle {level=1}
$\mathbb{Z}/6$关于生成元$1$的凯莱图是一个长度为$6$的圆。证明：当$\delta = \frac32$时，它是$\delta$-双曲的；而对任何更小的$\delta$，它都不是。
:::

::: exercise exr:hypg-three-words {level=1}
设$g = ab^2a^{-1}$、$h = aba$和$k = ba$属于$F(a, b)$。由约化词计算$(g \mid h)_1$、$(h \mid k)_1$、$(g \mid k)_1$和$(1 \mid h)_g$，并用定义验证第一个和最后一个。
:::

::: exercise exr:hypg-two-words {level=1}
在$\langle a, b, c, d \mid [a, b][c, d] \rangle$中用德恩算法判断，下列两个长度为$10$的词中哪一个是$1$：
$$ d\,b^{-1}c\,d\,c^{-1}d^{-1}a\,b\,a^{-1}d^{-1} , \qquad a\,b\,a^{-1}b^{-1}c\,d\,c^{-1}d\,c^{-1}d^{-1} . $$
:::

::: exercise exr:hypg-four-groups {level=1}
群$\mathbb{Z}$、$\mathbb{Z} \times \mathbb{Z}/2$、$\mathbb{Z}^2$和$F_2 \times \mathbb{Z}$中，哪些是双曲群？
:::

::: exercise exr:hypg-tree-morse {level=2}
设$\gamma \colon [a, b] \to T$是树$T$中常数为$(L, C)$的拟测地线，且设$p \in [\gamma(a), \gamma(b)]$。证明：对每个$\epsilon > 0$，存在某个$\gamma(t)$，它到$p$的距离不超过$\frac12(C + \epsilon)$。举例说明$\frac12 C$不能换成更小的数。
:::

::: exercise exr:hypg-finite-index {level=2}
设$G$是有限生成群。证明：有限指数子群是双曲的，当且仅当$G$是双曲的。对有限正规子群$N$的商群$G/N$，也证明同样的结论。
:::

::: exercise exr:hypg-bs {level=2}
设$m, n \geq 1$。证明$BS(m, n)$不同构于任何双曲群的子群。让$a$通过$u \mapsto u + 1$作用在$\mathbb{R}$上，让$t$通过$u \mapsto \frac nm u$作用，并考察$m \neq n$和$m = n$。
:::

::: exercise exr:hypg-index {level=2}
证明$a = \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}$和$b = \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix}$是自由群$F$的一组基。$F$在$SL(2, \mathbb{Z})$中的指数有限吗？考察向量$(n, n + 1)$：当$n \geq 3$时，它们既在$|x| > 1.4 |y|$之外，也在$|y| > 1.4 |x|$之外。
:::

::: exercise exr:hypg-fixed-points {level=3}
设$g$是双曲群$G$中的无限阶元素。证明$g$恰好固定$\partial G$中的两个点。对于从$1$出发的射线$r$上的第三个不动点，对点$r(s)$、$1$、$g^N$、$g^Nr(s)$使用@lem:hypg-broken。
:::

::: exercise exr:hypg-free-product {level=3}
设$A$和$B$是非平凡且不全为$2$阶的有限群。证明$A * B$是双曲的，且$\partial(A * B)$是康托集。
:::

::: exercise exr:hypg-conjugacy {level=3}
设$G$为$\delta$-超几何的，且设$u, v \in G$为共轭的。定义$c = 4\delta + 3\max(|u|, |v|)$。证明存在$u = x^{-1}vx$，其中$x$比$B(c)$的元素个数更短。推知存在一个算法，可判断任意两个词是否在$G$中共轭。
:::

::: exercise exr:hypg-cone-types {level=4 source=cannon1984}
设$G$关于$S$为$\delta$-双曲。元素$g \in G$的锥型是所有满足$|gh| = |g| + |h|$的$h \in G$组成的集合。

1. 设$k \geq 2\delta + 3$为整数。证明：元素$g$的锥型由所有满足$|gh| < |g|$的$h \in B(k)$组成的集合决定。因此$G$只有有限多种锥型。
2. 设$s_n$为长度为$n$的元素个数。证明$\sum_n s_nt^n$是一个有理函数。为每个元素选择一个测地词，按字典序取第一个词，并让一台具有有限状态的机器读取这些词。
:::

::: exercise exr:hypg-octagon-constant {level=2 compute=true}
计算八边形群（以八组对边粘合为生成元）中$B(1)$和$B(2)$的@alg:hypg-four-points常数。找出四个点使之达到该常数。然后对$B(3)$做同样的事，它有$457$个点。这些数说明了整个群的什么情况？
:::

::: exercise exr:hypg-lean-sinh {level=2 lean=true}
在Lean中证明$\sinh(\log(1 + \sqrt2)) = 1$，即@prop:hypg-plane的常数背后的方程。
:::

## 谈谈它

1. 不用公式解释：为什么在双曲平面中，一个走错方向出发的行者最终会离目标很远。把它与网格上的城镇加以比较。
2. 在树、网格和八边形铺砌中各画一个大三角形。一条边上哪个点离另外两条边最远？这个距离随三角形怎样变化？
