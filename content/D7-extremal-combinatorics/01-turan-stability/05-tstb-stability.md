---
title: 稳定性
---

删去@sec:tstb-furedi后，图是$r$部图，且仍有接近$t_r(n)$条边。因此各部分的大小几乎相等，且几乎所有的部分间边都存在。本节把这一点转化为关于到$T_r(n)$的距离的陈述。

## 两图之间的距离

::: definition def:tstb-edit-distance (编辑距离)
设$G$和$H$是同一顶点集$V$上的图。图$G$和$H$的**图编辑距离**是
$$ \lvert E(G) \mathbin{\triangle} E(H) \rvert , $$
即在两个图中恰好有一个以这对顶点为边的顶点对的数量。对于有$n$个顶点的图$G$，从$G$到$T_r(n)$的距离是$G$与一个同构于$T_r(n)$且有$V$个顶点的图之间的最小编辑距离。
:::

因此，编辑距离数的是为了从一个图得到另一个图而必须添加或删除的边数。它满足三角不等式，因为若一对顶点在$G$与$H$之间不同，则它在$G$与$F$之间或$F$与$H$之间也不同。它的值至多为$\binom{n}{2}$，我们将它与$n^2$比较。

::: example ex:tstb-edit ($K_{4,6}$ 和 $K_{5,5}$)
两个图都有10个顶点。设$K_{4,6}$的两部为$A$和$B$，分别有4个和6个顶点。如果把一个顶点$b$从$B$移到$A$，就得到$K_{5,5}$的一个副本。为此，我们删除与$b$相连的4条边，并添加从$b$到$B$其余顶点的5条边。这两个图的编辑距离为9。没有更近的$K_{5,5}$的副本。设一个副本的一边有$a$个$A$的顶点和$5 - a$个$B$的顶点。它与$K_{4,6}$的公共边数为$a(a + 1) + (4 - a)(5 - a) = 2a^2 - 8a + 20 \le 20$，其中$0 \le a \le 4$。因此距离至少为$24 + 25 - 2 \cdot 20 = 9$。
:::

因此，一个仅比$T_2(n)$少一条边的图，其距离可以约为$n$。边数只是距离的一个粗略度量，下一定理说明了它有多粗略。

## 稳定性定理

::: theorem thm:tstb-stability (稳定性：Erdős 与 Simonovits)
设$r \ge 1$。对每个$\varepsilon > 0$，存在一个$\delta > 0$，它只依赖于$r$和$\varepsilon$，且具有如下性质：对所有$n \ge 1$，每个有$n$个顶点、不含$K_{r+1}$且至少有$t_r(n) - \delta n^2$条边的图，到$T_r(n)$的距离至多为$\varepsilon n^2$。可取$\delta = \min\left( \frac{\varepsilon}{6}, \frac{\varepsilon^2}{2r} \right)$。
:::

这是完全图的**稳定性定理**。@fig:tstb-stability展示了该定理在$r = 3$中的情形。

::: figure fig:tstb-stability {fig=d7-tstb-stability width=0.6}
靠近$T_3(12)$的图，有12个顶点、42条边且不含$K_4$；Turán图有48条边。三个部分被阴影标出，分别有5、4和3个顶点。两条粗线边位于同一部分内，七条虚线连接不同部分，表示这些点对并非边。其余边均以细线绘制。
:::

::: proof
计划：Füredi 的定理给出一个接近$G$的$r$部图。我们数出在相同的部分上$G$与完全$r$部图$H$不同的顶点对，这样的顶点对很少。然后我们证明各部分的大小几乎相等，于是只需把少数顶点移到其他部分，就能从$H$得到一个$T_r(n)$的副本。

设$G$有$n$个顶点、不含$K_{r+1}$，且有$t_r(n) - t$条边，其中$0 \le t \le \delta n^2$。取@eq:tstb-parts的各部，添加空部分直到共有$r$个部分，并令$H$为以这些部分构成的完全$r$部图。令$e(H) = t_r(n) - s$，令$i$为$G$在各部内部的边数。由@prop:tur-edge-count得$s \ge 0$，而@eq:tstb-inner表明$e(G) + i \le e(H)$。这等于
$$ i + s \le t . $$ {#eq:tstb-i-plus-s}

*步骤1：从$G$到$H$。*我们删除各部内部的$i$条边。剩下的图是$H$的一个子图，有$e(G) - i$条边，因此缺少$e(H) - e(G) + i = t - s + i$条边。所以$G$与$H$的编辑距离是$i + (t - s + i) \le t + 2i \le 3t$。

*步骤2：各部的大小。*设$a_1 \ge a_2 \ge \dots \ge a_r$为$H$各部的大小，$b_1 \ge \dots \ge b_r$为$T_r(n)$各部的大小。令$n = qr + p$且$0 \le p < r$，则当$j \le p$时$b_j = q + 1$，当$j > p$时$b_j = q$。令$d_j = a_j - b_j$，则$\sum_j d_j = 0$。各部大小为$a_j$的完全$r$部图有$\frac{1}{2}(n^2 - \sum_j a_j^2)$条边。因此
$$ 2s = \sum_j a_j^2 - \sum_j b_j^2 = \sum_j d_j^2 + 2 \sum_j b_j d_j = \sum_j d_j^2 + 2 \sum_{j \le p} d_j , $$
其中最后一步用了$\sum_j q\, d_j = 0$。最后的和不是负的。若$a_1 + \dots + a_p < p(q + 1)$，则$a_p \le q$，所以后面所有的大小至多为$q$，而所有大小之和小于$p(q + 1) + (r - p) q = n$，矛盾。因此$\sum_j d_j^2 \le 2s$。

*步骤3：从$H$到$T_r(n)$。*我们把顶点从$d_j > 0$的部分移到$d_j < 0$的部分，直到所有大小都正确。移动的顶点数是
$$ M = \frac{1}{2} \sum_j \lvert d_j \rvert \le \frac{1}{2} \sqrt{r \sum_j d_j^2} \le \sqrt{\frac{rs}{2}} , $$
这一步用了柯西-施瓦茨不等式。一对顶点只有在其中某个顶点被移动时，其状态才会改变。因此至多有$M(n - 1)$对变化，$H$与$T_r(n)$的新副本的编辑距离小于$Mn$，或者为0。

*证毕。*由于$s \le t \le \delta n^2$，从$G$到$T_r(n)$的距离至多为
$$ 3t + n \sqrt{\frac{rs}{2}} \le \left( 3 \delta + \sqrt{\frac{r \delta}{2}} \right) n^2 . $$ {#eq:tstb-explicit}
用$\delta \le \frac{\varepsilon}{6}$可知第一项至多为$\frac{\varepsilon}{2}$，用$\delta \le \frac{\varepsilon^2}{2r}$可知第二项至多为$\frac{\varepsilon}{2}$。
:::

$\varepsilon$在$\delta$中的平方对$r \geq 2$是必要的：在$K_{k + c,\, k - c}$中（且$n = 2k$），只缺少$c^2$条边，但到$K_{k,k}$的距离约为$cn$。@exr:tstb-stability-k4讨论了三部的情形。

Erdős 和 Simonovits 对每个禁图$F$证明了该定理，其中$r + 1$是其色数，并用$o(n^2)$代替$\varepsilon n^2$[@simonovits1968]。第5章由@thm:tstb-stability推出一般情形。

## 不含三角形且非二部图的图

对于三角形，我们可以得到精确结果。下面的界说明什么时候一个无三角形的图必为二部图。

::: proposition prop:tstb-nonbipartite (最好的非二部图)
设$G$是一个有$n$个顶点、无三角形且不是二部图的图。则$n \ge 5$，且$G$至多有$\left\lfloor \frac{(n-1)^2}{4} \right\rfloor + 1$条边。
:::

::: proof
计划：最短奇圈$C$与$C$外的每个顶点之间至多有两条边，图的其余部分满足 Mantel 定理的界。

由@thm:bipartite-odd-cycle知存在奇圈。设$C$为最短的一个，长度为$\ell$。由于$G$无三角形，$n \ge \ell \ge 5$。圈$C$没有弦，且$C$外的每个顶点在$C$上至多有两个邻点；这两点都在@thm:tur-andrasfai的证明中说明。令$p = n - \ell$。$C$外的$p$个顶点之间至多有$p^2/4$条边，这由@thm:tur-mantel得到。所以
$$ e(G) \le \ell + 2p + \frac{p^2}{4} = \frac{(p + 4)^2}{4} + \ell - 4 = \frac{(n - \ell + 4)^2}{4} + \ell - 4 . $$
设$f(\ell)$为右边。对于$5 \le \ell \le n - 1$
$$ f(\ell) - f(\ell + 1) = \frac{2(n - \ell + 4) - 1}{4} - 1 \ge \frac{9}{4} - 1 > 0 , $$
所以$f(\ell) \le f(5) = \frac{(n-1)^2}{4} + 1$。边数是整数，这就得到下取整。
:::

@sec:tstb-opening中那个有21条边的图表明，当$n = 10$时该界可以达到。@exr:tstb-best-nonbipartite对每个$n \ge 5$都证明了这一点。由于$\lfloor \frac{n^2}{4} \rfloor - \lfloor \frac{(n-1)^2}{4} \rfloor = \lfloor \frac{n}{2} \rfloor$，若无三角形图比最大值只少至多$\lfloor \frac{n}{2} \rfloor - 2$条边，它就是二部图。

Brouwer 发现了对所有$r$都相同的数。我们陈述他的定理而不证明[@brouwer1981；@kangpikhurko2005]。设$r \ge 2$且$n \ge 2r + 1$。一个有$n$个顶点、不含$K_{r+1}$且不是$r$部图的图，至多有$t_r(n) - \lfloor \frac{n}{r} \rfloor + 1$条边，且这个界可以达到。当$r = 2$时，它是@prop:tstb-nonbipartite。

## 远离二部图的图中的三角形

下一个引理是反方向的。如果一个图需要删除很多边才能成为二部图，那么它就有很多三角形，即使其边数略低于$n^2/4$。证明的方法与@sec:tstb-majorization的构造一样，在每个顶点处删除边。第12章用这个引理说明，几乎所有的无三角形图都接近二部图。

::: lemma lem:tstb-far (远离二部图会产生三角形)
设$G$是一个有$n \ge 1$个顶点和$m$条边的图，设$D \ge 0$是一个数，使得至少要删除$D$条边才能使$G$成为二部图。设$t(v)$为包含顶点$v$的三角形数。则对每个顶点$v$
$$ 2 t(v) \ge D - m + \sum_{u \in N(v)} d(u) , $$ {#eq:tstb-far-vertex}
且$G$至少有$\dfrac{n}{6} \left( m + D - \dfrac{n^2}{4} \right)$个三角形。
:::

::: proof
计划：对每个顶点$v$，我们把顶点集分成$N(v)$和其余部分。这两部分的内部边数至少为$D$，而且除非$v$在很多三角形中，否则这些边大多在其余部分内部。然后对所有$v$求和。

固定$v$，令$R = V \setminus N(v)$。若删除$N(v)$内部的所有边和$R$内部的所有边，剩下的图是二部图。所以$D \le e(N(v)) + e(R)$。$N(v)$内部的一条边与$v$构成三角形，所以$e(N(v)) = t(v)$。在和$\sum_{u \in N(v)} d(u)$中，$N(v)$与$R$之间的每条边被算一次，$N(v)$内部的每条边被算两次。所以一端在$N(v)$的边数是$\sum_{u \in N(v)} d(u) - t(v)$，并且
$$ e(R) = m - \sum_{u \in N(v)} d(u) + t(v) . $$ {#eq:tstb-rest}
这两个值给出$D \le 2t(v) + m - \sum_{u \in N(v)} d(u)$，即@eq:tstb-far-vertex。

今设$T$为三角形数，所以$\sum_v t(v) = 3T$。在二重和$\sum_v \sum_{u \in N(v)} d(u)$中，项$d(u)$对$u$的每个邻点$v$出现一次，所以这个和是$\sum_u d(u)^2$。由柯西-施瓦茨不等式和@thm:handshake，它至少为$(2m)^2/n$。对所有$v$把@eq:tstb-far-vertex加起来：
$$ 6T \ge n(D - m) + \frac{4m^2}{n} . $$
由$\left( \frac{2m}{n} - \frac{n}{2} \right)^2 \ge 0$得$\frac{4m^2}{n^2} \ge 2m - \frac{n^2}{4}$。所以$6T \ge n \left( D - m + 2m - \frac{n^2}{4} \right) = n \left( m + D - \frac{n^2}{4} \right)$。
:::

::: example ex:tstb-far (两个具有10个顶点的图)
对于$K_{5,5}$多一条边，$m = 26$和$D = 1$。引理给出至少$\frac{10}{6}(26 + 1 - 25) = 3.33\ldots$个三角形，因此至少有4个，实际是5个。五边形的扩张$m = 20$和$D = 4$。上界是$\frac{10}{6}(24 - 25) < 0$，因为一个不含三角形的图必须如此。
:::

在不含三角形的图中，该引理说明 $D \le \frac{n^2}{4} - m$。由于 $D$ 和 $m$ 是整数，因此 $D \le \lfloor \frac{n^2}{4} \rfloor - m$。这是 Füredi 关于 $r = 2$ 的定理。

::: check chk:tstb-stability
1. 求点$K_{1,3}$到点$T_2(4)$的距离。
2. 设 $r = 2$ 和 $\varepsilon = 0.02$。@thm:tstb-stability 给出哪一个 $\delta$？$n = 1000$ 最多可能缺少多少条边？
3. 一个图有 100 个顶点和 2450 条边，且进行 100 次删除操作后仍不变成二部图。证明该图至少含有 850 个三角形。
:::
