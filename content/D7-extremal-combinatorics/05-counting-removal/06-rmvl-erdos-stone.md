---
title: 埃尔多斯与斯通定理再探
---

正则性引理将关于膨胀的问题转化为关于小图的问题。如果清理后的图的各个部分包含一个团，则该图包含这个团的一个大膨胀。这给出了埃尔多斯与斯通定理（@thm:esst-erdos-stone）的另一种证明。我们回顾该定理：对于$r \ge 1$、$t \ge 1$和$\varepsilon > 0$，任意具有$n \ge n_0$个顶点且至少有$\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$条边的图都包含$K_{r+1}(t)$。文献@sec:esst-blowup中的证明计数了众多团。而在这里，一个团就足够了。

::: proof (@thm:esst-erdos-stone的第二种证明)
不妨假设$\varepsilon \le 1$，因为没有图有$\frac{n^2}{2}$条边。图$H = K_{r+1}(t)$有$h = (r + 1)t$个顶点，每个顶点的度都是$\Delta = rt$。设
$$ \rho = \frac{\varepsilon}{2} , \qquad \eta = \frac{1}{2 \Delta} \left( \frac{\varepsilon}{4} \right)^{\Delta} \le \frac{\varepsilon}{8} . $$
于是$\rho - \eta \ge \frac{\varepsilon}{4}$，所以$(\rho - \eta)^{\Delta} \ge 2 \Delta \eta$。这就是@eq:rmvl-embedding-condition中的条件：当$d = \rho$且$\eta$时对$\varepsilon$成立。

设$M$为$\eta$中@lem:rmvl-cleaning的个数，并设$n \ge n_0 = \lceil 2 M h / (\Delta \eta) \rceil$。对$\eta$和$\rho$取本引理中的划分及图$G'$。至多删除$\left( \eta + \frac{\rho}{2} \right) n^2 \le \frac{3 \varepsilon}{8} n^2$条边，因此$G'$仍至少有$\left( 1 - \frac{1}{r} \right) \frac{n^2}{2} + \frac{\varepsilon}{8} n^2 > t_r(n)$条边。由Turán定理（@thm:tur-turan），$G'$包含一个$K_{r+1}$。它的顶点分布在$r + 1$个不同的部分$U_1, \dots, U_{r+1}$中，这些部分两两在$G$中是$\eta$-正则的，密度至少为$\rho$。每个部分至少有$\frac{n}{2M} \ge \frac{h}{\Delta \eta}$个顶点。

现在应用 @lem:rmvl-embedding。$K_{r+1}(t)$ 中类 $i$ 的 $t$ 顶点都获得集合 $U_i$。引理给出了在 $G$ 中形成 $K_{r+1}(t)$ 的不同顶点。
:::

两种证明以不同方式利用密度。第一种先找出所有可能团的一个正密度部分，再在其中找出规律。第二种找出团必须频繁出现的位置。第一种给出的数值$n_0$要好得多。

## 每个图的稳定性

由@thm:tstb-stability可知，不含$K_{r+1}$且边数接近$t_r(n)$的图接近于Turán图。对染色数为$r + 1$的每个禁止图也是如此。删除引理把这一结论从团推广到一般图。

::: theorem thm:rmvl-stability (禁止图的稳定性（Erdős 与 Simonovits）)
设$H$是一个满足$\chi(H) = r + 1 \ge 2$的图。对每个$\varepsilon > 0$，存在依赖于$H$和$\varepsilon$的$\delta > 0$和$n_0$，具有如下性质：任何有$n \ge n_0$个顶点、至少$t_r(n) - \delta n^2$条边且不含$H$的图，到$T_r(n)$的距离至多为$\varepsilon n^2$。
:::

@fig:rmvl-stability在一个小图上说明了这一思路。不含$H$的图只有很少的$K_{r+1}$。因此可以用少数删除把它们全部破坏，再用已知定理。

::: figure fig:rmvl-stability {fig=d7-rmvl-stability width=1}
$H = C_5$和$r = 2$在一个有10个顶点的图上的三个步骤。(a) 一个不含$C_5$的图，有19条边，含一个三角形（粗线）。(b) 删除一条边就破坏了三角形。新图是二部图，有18条边。(c) 加上7条虚线边得到$T_2(10) = K_{5,5}$。所以第一个图到$T_2(10)$的距离至多为8。
:::

::: proof
设$h = v(H)$，并设$\delta_1$为@thm:tstb-stability在$r$和$\frac{\varepsilon}{2}$中的个数。令$\delta = \frac{\delta_1}{2}$，$\varepsilon_1 = \min\left( \frac{\varepsilon}{2}, \frac{\delta_1}{2} \right)$。设$\gamma$为图删除引理（@thm:rmvl-graph-removal）对$K_{r+1}$和$\varepsilon_1$给出的数。设$G$是$n$个顶点上至少$t_r(n) - \delta n^2$条边且不含$H$的图。

*团很少。* 考虑$G$的顶点上的$(r+1)$-一致超图，它的边是$G$中各$K_{r+1}$的顶点集。假设它至少有$\gamma n^{r+1}$条边。当$n$足够大时，由@cor:esst-partite-zero可知，它包含每类$h$个顶点、共$(r+1)$部分的完全部超图。不同部分中的两个顶点在一条公共边上，所以在$G$中相邻。因此$G$包含$K_{r+1}(h)$。用$r + 1$种颜色给$H$染色会把$H$映入$K_{r+1}(h)$，矛盾。所以$G$中$K_{r+1}$的个数少于$\gamma n^{r+1}$。

*删除。* 由@thm:rmvl-graph-removal知，删除至多$\varepsilon_1 n^2$条边后，$G$成为不含$K_{r+1}$的图$G_1$，它至少有$t_r(n) - (\delta + \varepsilon_1) n^2 \ge t_r(n) - \delta_1 n^2$条边。

*团的稳定性。* 由@thm:tstb-stability知，图$G_1$到$T_r(n)$的距离至多为$\frac{\varepsilon}{2} n^2$。所以$G$到$T_r(n)$的距离至多为$\left( \varepsilon_1 + \frac{\varepsilon}{2} \right) n^2 \le \varepsilon n^2$。
:::

::: example ex:rmvl-octahedron (接近Turán图但仍在它之上)
设$H$为八面体$K_{2,2,2}$，具有$\chi(H) = 3$和$r = 2$。由@thm:esst-octahedron可知，存在不含$H$的图，其边数为$\frac{n^2}{4} + c n^{3/2}$，其中$c > 0$为常数。由@thm:rmvl-stability知，这些图中每条边到$T_2(n)$的距离均为$o(n^2)$。因此，八面体的极值图由两个几乎相等的部分构成，大部分边位于两部分之间。部分内部的额外边数为$o(n^2)$。该定理给出了图的大致结构，但未能看到项$n^{3/2}$。
:::

::: pitfall pit:rmvl-nearly (接近极值的并不等于极值)
该定理指出，$H$的极值图接近于$T_r(n)$。它并未说明$T_r(n)$是极值图。以八面体为例，它并非如此。下一节将说明在何种情况下$H$是极值图。
:::

::: check chk:rmvl-erdos-stone
1. Erdős–Stone 定理的第二个证明在哪里用到了$G'$的边数多于$t_r(n)$，而不只是多于$\frac{n^2}{4}$？
2. @thm:rmvl-stability对二部图$H$说明了什么？
3. 为什么@fig:rmvl-stability中的图 (a) 不含$C_5$？
:::
