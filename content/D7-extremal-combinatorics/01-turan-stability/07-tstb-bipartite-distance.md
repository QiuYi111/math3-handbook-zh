---
title: 一个不含三角形的图最多可以远离二部图多远？
---

@thm:tstb-furedi的界$\frac{n^2}{4} - m$对于边数较多的图是好的。对于有$m = \frac{n^2}{8}$条边的图，它只说明可以删除所有边。本节寻找一个对每个$m$都好的界。它对哪个$m$最大？哪些不含三角形的图离二部图最远？第二个问题尚未解决。

## 删除边的两种方法

第一种方法适用于所有图。由@prop:large-cut可知，任何有$m$条边的图都有一个割，包含至少$\frac{m}{2}$条边。其余边至多有$\frac{m}{2}$条，去掉它们后，图变为二部图。

第二种方法利用图中不含三角形这一点。对一个顶点$v$，它的邻域$N(v)$是独立集。我们删除$V \setminus N(v)$内部的所有边。剩下的图是二部图，两边分别为$N(v)$和$V \setminus N(v)$。如果$v$的邻居度数较大，那么删除的边就少。Erdős、Faudree、Pach 和 Spencer 对所有$v$取平均[@erdosfaudree1988]。

::: theorem thm:tstb-efps (Erdős、Faudree、Pach 和 Spencer)
设$G$是一个有$n \ge 1$个顶点、$m$条边、不含三角形的图。那么$G$在删除至多
$$ \min \left( \frac{m}{2},\; m - \frac{4m^2}{n^2} \right) $$ {#eq:tstb-efps}
条边后变为二部图。特别地，最多删除$\frac{n^2}{16}$条边总是足够。
:::

::: proof
思路：第一个界来自大割。对于第二个界，我们计算$N(v)$的补集内部的平均边数，并取一个不比平均值差的顶点$v$。

界$\frac{m}{2}$就是@prop:large-cut。对于第二个界，设$R_v = V \setminus N(v)$。由于$N(v)$是独立集，没有一条边的两个端点都在$N(v)$中，所以恰有$\sum_{u \in N(v)} d(u)$条边有一个端点在$N(v)$中。因此
$$ e(R_v) = m - \sum_{u \in N(v)} d(u) . $$
在关于所有$v$的和中，项$d(u)$出现$d(u)$次。利用 Cauchy-Schwarz 不等式和@thm:handshake，
$$ \frac{1}{n} \sum_v e(R_v) = m - \frac{1}{n} \sum_u d(u)^2 \le m - \frac{1}{n} \cdot \frac{(2m)^2}{n} = m - \frac{4m^2}{n^2} . $$
某个顶点$v$的值$e(R_v)$不超过平均值。对这个$v$，我们删除$R_v$内部的边。

对于最后一个命题，设$c = m/n^2$。如果$c \le \frac{1}{8}$，那么$\frac{m}{2} \le \frac{n^2}{16}$。函数$c - 4c^2$的导数为$1 - 8c$，所以它在$c \ge \frac{1}{8}$上不增，因而在该处至多为$\frac{1}{8} - \frac{4}{64} = \frac{1}{16}$。
:::

@fig:tstb-efps画出了这两个界。它们在$m = \frac{n^2}{8}$处相交，此时两者都是$\frac{n^2}{16}$。

::: figure fig:tstb-efps {fig=d7-tstb-efps width=0.85}
@thm:tstb-efps的两个界除以$n^2$后，作为$c = m/n^2$的函数（其中$0 \le c \le \frac{1}{4}$）：直线$\frac{c}{2}$和曲线$c - 4c^2$。它们在$c = \frac{1}{8}$处相交，值为$\frac{1}{16}$。较小的界用粗线画出。虚线的高度是猜想的界$\frac{1}{25}$，在$c = \frac{1}{5}$处的点是五边形的放大图。
:::

::: example ex:tstb-efps-pentagon (五边形的放大图)
设$n = 10$，$m = 20$。两个界分别是$\frac{20}{2} = 10$和$20 - \frac{4 \cdot 400}{100} = 4$。由@ex:tstb-pentagon可知，这个图恰好需要删除 4 条边，所以第二个界可以达到。对每部分大小都为$a$的放大图也一样：此时$m = 5a^2$，$n = 5a$，且$5a^2 - \frac{4 \cdot 25a^4}{25a^2} = a^2$。
:::

## Erdős 的猜想

目前所有已知例子至多需要删除$\frac{n^2}{25}$条边。Erdős 猜想它是一个定理。

::: remark rem:tstb-conjecture (Erdős 的猜想)
每个有$n$个顶点的不含三角形的图，删除至多$\frac{n^2}{25}$条边后都变为二部图。这个问题尚未解决。如果它成立，那么对每个能被 5 整除的$n$它都是最好的，原因是五边形的放大图。
:::

这个猜想对边数较多的图成立。对于$m \ge \frac{n^2}{5}$，由@thm:tstb-efps和@exr:tstb-dense-conjecture可以推出。对于较小的$m$也成立：如果$m \le \frac{2n^2}{25}$，那么$\frac{m}{2} \le \frac{n^2}{25}$。在这两个范围之间，定理的界大于$\frac{n^2}{25}$，如@fig:tstb-efps所示。

Balogh、Clemen 和 Lidický 在这个方向上证明了两个结果[@balogh2021]。我们不给出证明。每个有$n$个顶点的不含三角形的图，删除至多$\frac{n^2}{23.5}$条边后变为二部图。当$n$足够大时，如果边数至多为$0.2486 \binom{n}{2}$或至少为$0.3197 \binom{n}{2}$，猜想成立。用$c = m/n^2$表示，这些范围约为$c \le 0.124$和$c \ge 0.160$。他们的证明使用旗代数，即第 10 章的方法。

::: pitfall pit:tstb-two-questions (两个不同的问题)
删除的数量在边数最大处并不最多。图$K_{n/2, n/2}$是二部图，不需要删除任何边。据我们所知，最远离二部图的图，其边数仅有$\frac{n^2}{5}$条。关于“边数低于最大值”的说法，涉及@fig:tstb-efps的右端部分，而猜想则关注其最高点。
:::

::: check chk:tstb-bipartite-distance
1. 一个不含三角形的图有 20 个顶点和 60 条边。@thm:tstb-efps给出什么？猜想怎么说？
2. 对五边形的每个顶点计算$e(R_v)$。这个图是在五边形上再加一个顶点，并与五边形的一个顶点相连。
3. 证明$m - \frac{4m^2}{n^2}$从不大于$\frac{n^2}{4} - m$。对于哪些$m$，这两个数相等？
:::
