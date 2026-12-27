---
title: 双曲集的性质
---

双曲不动点有局部稳定流形和局部不稳定流形（@thm:stm-unstable-manifold）。双曲集的每一点都有这样的流形。在马蹄中，这些流形像网格线一样彼此衔接。本节陈述一般结果，对马蹄具体推导，并证明马蹄中邻近的轨道会分开。

## 局部稳定与不稳定流形

对于$\varepsilon > 0$和点$p$，*局部稳定集*和*局部不稳定集*是
$$ \begin{gathered} W^s_\varepsilon(p) = \{ q : d(f^n(q), f^n(p)) \le \varepsilon \text{ for all } n \ge 0 \} , \\ W^u_\varepsilon(p) = \{ q : d(f^{-n}(q), f^{-n}(p)) \le \varepsilon \text{ for all } n \ge 0 \} . \end{gathered} $$ {#eq:hors-local-sets}

::: proposition prop:hors-local-manifolds (双曲集的局部流形)
设$\Lambda$是$C^1$微分同胚$f$的双曲集。存在$\varepsilon > 0$，使得对每个$p \in \Lambda$，集合$W^s_\varepsilon(p)$是一个过$p$、与$E^s_p$相切的$C^1$嵌入圆盘，且对其中的每个$q$，都有$d(f^n(q), f^n(p)) \to 0$以指数速度成立。对$W^u_\varepsilon(p)$也有同样的结论，只需把$E^u_p$换成$f^{-1}$。这些圆盘连续地依赖于$p$。
:::

此结论未加证明；参见@katok1995第6章。对双曲不动点，它就是@thm:stm-unstable-manifold；对集合的证明，则沿$p$的轨道运行第3章的图变换，且每一点处的分裂不同。关于$p$的连续性，来自分裂关于@thm:hors-hyperbolic的连续性。

## 局部乘积结构

::: definition def:hors-local-product (局部乘积结构)
如果存在$\delta, \varepsilon > 0$，使得对任意满足$d(p, q) < \delta$的$p, q \in \Lambda$，集合$W^s_\varepsilon(p) \cap W^u_\varepsilon(q)$都是单点，记作$[p, q]$，且该点属于$\Lambda$，那么双曲集$\Lambda$具有**局部乘积结构**。
:::

点$[p, q]$具有$p$的未来和$q$的过去：它的正向轨道沿$p$的轨道，反向轨道沿$q$的轨道。对马蹄，这一切都可以明确写出。使用最大范数。由于$f$只在$S$上有定义，集合@eq:hors-local-sets取这样的点：只要追踪其轨道，轨道就一直留在$S$中。

::: example ex:hors-local-product (马蹄形的乘积结构)
设$0 < \varepsilon < \frac13$和$p = (x_p, y_p) \in \Lambda$。若点$q = (x_q, y_q)$的正向轨道始终留在$S$中，则由@prop:hors-product-cantor得$x_q \in C$。若$x_q \ne x_p$，则当第一坐标$T^n(x_q)$和$T^n(x_p)$位于$[0, 1]$的同一三分之一时，二者按因子$3$拉开；之后它们位于不同的三分之一，距离至少为$\frac13$。所以$q \in W^s_\varepsilon(p)$推出$x_q = x_p$。反之，若$x_q = x_p$，则两点始终位于相同的条带中，且第二坐标的距离在每一步按因子$3$缩小。因此
$$ W^s_\varepsilon(p) = \{ x_p \} \times \big( [y_p - \varepsilon, y_p + \varepsilon] \cap [0, 1] \big) , \qquad W^u_\varepsilon(q) = \big( [x_q - \varepsilon, x_q + \varepsilon] \cap [0, 1] \big) \times \{ y_q \} , $$
第二个结论用$f^{-1}$作同样的论证可得。若$\lVert p - q \rVert \le \varepsilon$，则这两条线段只交于一点
$$ [p, q] = (x_p, y_q) \in C \times C = \Lambda . $$
所以$\Lambda$具有局部乘积结构，其中$\delta = \varepsilon$。在编码中，由@thm:hors-horseshoe-conjugacy可知，$[p, q]$的编码为$\ldots q_{-2} q_{-1} . p_0 p_1 \ldots$，即把$q$的过去与$p$的未来连接起来。
:::

在$\Sigma_2^{\mathbb{Z}}$中，总能将一个序列的过去与另一个序列的未来连接起来，这正是马蹄具有这种结构的原因。并非所有双曲集都具有这种结构。一个双曲不动点与一个横截同宿点的轨道合在一起，构成一个双曲集。但在不动点附近，轨道上两个适当点的括号是一个新的同宿点，不在这个集合中。具有局部乘积结构的双曲集，恰好是那些在自身某个邻域内为最大不变集的集合[@katok1995]。

## 扩张性

马蹄中的点不能永远互相跟踪：两个不同的轨道会在将来或过去分开一个固定的量。这就是扩张性（@def:sst-expansive），第四章已对猫映射证明了这一点，常数为$\frac14$（@prop:sst-expansive）。

::: proposition prop:hors-expansive (马蹄是扩张的)
1. 设$g$是紧度量空间$X$上的一个同胚，且与$\Sigma_N^{\mathbb{Z}}$上的双边移位共轭。则$g$是扩张的。
2. $\Lambda$上的马蹄$f$是扩张的，最大范数下任意常数$c < \frac13$都成立。
:::

::: proof
1. 若$s \ne t$在$\Sigma_N^{\mathbb{Z}}$中于位置$i$不同，则$\sigma^i(s)$与$\sigma^i(t)$在位置$0$不同，因此$d(\sigma^i(s), \sigma^i(t)) \ge 1$。设$h \colon X \to \Sigma_N^{\mathbb{Z}}$为一个共轭，满足$h \circ g = \sigma \circ h$。由于$X$是紧致的，$h$是均匀连续的，存在一个$c > 0$，使得当$d(x, y) \le c$成立时，有$d(h(x), h(y)) < 1$。若对所有$n \in \mathbb{Z}$都有$d(g^n(x), g^n(y)) \le c$，则对所有$n$都有$d(\sigma^n(h(x)), \sigma^n(h(y))) < 1$，因此$h(x) = h(y)$与$x = y$。
2. 设$p \ne q$和$\Lambda$。若$x_p \ne x_q$，则@ex:hors-local-product中的论证可找到$n \ge 0$，使得$\lVert f^n(p) - f^n(q) \rVert \ge \frac13$。若$y_p \ne y_q$，同样用$f^{-1}$论证，可找到$n \le 0$。
:::

第一部分给出某个常数，第二部分找出一个合适的常数。每个双曲集都是扩张的，论证类似，只需把坐标换成@prop:hors-local-manifolds的局部流形[@katok1995第6章]。这个常数接近局部流形的$\varepsilon$。若两个轨道在未来始终相距不超过$\varepsilon$，则它们位于同一个局部稳定流形上；若在过去也如此，则位于同一个局部不稳定流形上。这两个圆盘只交于一点。

双曲集的最后一个性质是其持久性。如果$g$接近$C^1$，那么$f$在$g$附近存在一个双曲集，且在该集上与$\Lambda$上的$f$共轭，共轭发生在$\Lambda$上[@katok1995, 第18章]。第9.5节证明了赫诺映射的马蹄的这一性质，其代价不超过马蹄的存在性。

::: check chk:hors-properties
1. 令$p = (0, 0)$和$q = (\frac{1}{27}, \frac{2}{27})$在$\Lambda$中。求$[p, q]$和$[q, p]$，并验证两者均在$\Lambda$中。
2. $\Lambda$的两个点$p$和$q$在$-5, \ldots, 5$处编码相同，在$6$处符号不同。估计$\lVert p - q \rVert$，并证明$\lVert f^6(p) - f^6(q) \rVert \ge \frac13$。
3. @prop:hors-expansive第1部分的证明在$h$为恒等映射时，对移位本身给出哪些常数？
:::
