---
title: 三角形少，删去的就少
---

在密度为 $p$ 的随机图中，其顶点分别位于三个给定集合 $X$、$Y$、$Z$ 中的三角形约有 $p^3 \lvert X \rvert \lvert Y \rvert \lvert Z \rvert$ 个。正则对的表现相同。这是关于三角形的第一个*计数引理*。

## 正则对中的三角形

::: lemma lem:rmvl-triangle-counting (计数三角形)
设 $\varepsilon > 0$，并设 $X$、$Y$、$Z$ 是图的非空顶点集。设点对 $(X, Y)$、$(X, Z)$ 和 $(Y, Z)$ 是 $\varepsilon$-正则的，其密度分别为 $d_{XY}$、$d_{XZ}$、$d_{YZ}$，且都不小于 $2\varepsilon$。那么至少有
$$ (1 - 2\varepsilon) (d_{XY} - \varepsilon) (d_{XZ} - \varepsilon) (d_{YZ} - \varepsilon) \, \lvert X \rvert \, \lvert Y \rvert \, \lvert Z \rvert $$
$(x, y, z) \in X \times Y \times Z$ 中至少有 … 的若干三元组构成三角形。
:::

思路：多数顶点 $x$ 在 $Y$ 中有许多邻居，在 $Z$ 中也有许多邻居。这两个邻居集合分别占正则对 $(Y, Z)$ 的很大一部分，因此它们之间有许多边。每条这样的边都与 $x$ 构成一个三角形。@fig:rmvl-counting 展示了对一个顶点的处理步骤。

::: figure fig:rmvl-counting {fig=d7-rmvl-counting width=0.8}
在 $X$ 的点 $x$ 处计数三角形。为 $Y$ 和 $Z$ 中涂阴影的部分，是 $x$ 的邻域。对 $X$ 中阴影之外的所有 $x$，它们分别至少有 $(d_{XY} - \varepsilon) \lvert Y \rvert$ 和 $(d_{XZ} - \varepsilon) \lvert Z \rvert$ 个顶点；阴影之外的部分至多有 $2 \varepsilon \lvert X \rvert$ 个顶点。两个阴影部分之间密度至少为 $d_{YZ} - \varepsilon$，其中每条边都与 $x$ 构成一个三角形。
:::

::: proof
密度至多为 1，所以 $2\varepsilon \le 1$。对点对 $(X, Y)$ 应用 @lem:szrl-degrees，以整个集合 $Y$ 作为邻居集，则少于 $\varepsilon \lvert X \rvert$ 个顶点 $x \in X$ 在 $Y$ 中少于 $(d_{XY} - \varepsilon) \lvert Y \rvert$ 个邻居。对 $Z$ 同样成立。因此至少有 $(1 - 2\varepsilon) \lvert X \rvert$ 个顶点 $x$ 满足
$$ \lvert N(x) \cap Y \rvert \ge (d_{XY} - \varepsilon) \lvert Y \rvert \quad \text{and} \quad \lvert N(x) \cap Z \rvert \ge (d_{XZ} - \varepsilon) \lvert Z \rvert . $$
设 $x$ 是这样的顶点。这两个集合分别至少有 $\varepsilon \lvert Y \rvert$ 和 $\varepsilon \lvert Z \rvert$ 个顶点，因为密度至少为 $2 \varepsilon$。点对 $(Y, Z)$ 是 $\varepsilon$-正则的，因此这两个集合之间的密度至少为 $d_{YZ} - \varepsilon$。所以至少有一个（此处按原文）… 共至少有 $(d_{YZ} - \varepsilon) \cdot (d_{XY} - \varepsilon) \lvert Y \rvert \cdot (d_{XZ} - \varepsilon) \lvert Z \rvert$ 个三角形包含这个点 $x$。对所有这样的 $x$ 求和，即得结论。
:::

对三个密度 $\frac{2}{5}$ 和 $\varepsilon = \frac{1}{20}$，该引理说明所有三元组中至少有 $0.9 \cdot 0.35^3 \ge 0.038$ 构成三角形。随机图中这样的三元组约有 $0.4^3 = 0.064$。当密度固定时，随着 $\varepsilon$ 趋于 0，该下界趋于随机图中的数量。

::: pitfall pit:rmvl-density-only (仅有密度还不够)
将$X$、$Y$、$Z$各分成两半，下标分别为1和2。将$X_1$的所有顶点与$Y_1$和$Z_2$相连，将$X_2$的所有顶点与$Y_2$和$Z_1$相连，将$Y_1$的所有顶点与$Z_1$相连，将$Y_2$的所有顶点与$Z_2$相连。三个密度都是$\frac{1}{2}$，但没有三角形：$X_1$的一个顶点的邻点在$Y_1$和$Z_2$中，而这两个集合之间没有边。这里没有一对是$\frac{1}{3}$-正则的。
:::

## 清理图

正则性引理给出一个划分，其中大多数对是正则对。我们删除所有不属于密度良好的正则对中的边。剩下每条边都位于计数引理适用的位置。下面的引理总结了这一步，因为我们需要多次用到它。

::: lemma lem:rmvl-cleaning (清理)
设$0 < \varepsilon \le 1$且$0 < \rho \le 1$。存在只依赖于$\varepsilon$的整数$M$，具有如下性质：设$G$是$n \ge M$个顶点的图，则存在其顶点集的划分$\{V_1, \dots, V_k\}$，其中$k \le M$，以及同一顶点集上的图$G'$，使得

1. 对每个$i$，有$\lvert V_i \rvert \ge \frac{n}{2M}$；
2. $G'$是从$G$中删除至多$\left( \varepsilon + \frac{\rho}{2} \right) n^2$条边得到的；
3. 若$xy$是$G'$中满足$x \in V_i$和$y \in V_j$的一条边，则$i \ne j$，且在$G$中，对$(V_i, V_j)$是$\varepsilon$-正则的，且$d(V_i, V_j) \ge \rho$。
:::

::: proof
设$m_0 = \left\lceil \frac{2}{\varepsilon} \right\rceil$，并设$M$为$\varepsilon$和$m_0$满足@cor:szrl-equitable-weights的对数。不妨设$M \ge m_0$。对$n \ge M$，此推论给出一个$\varepsilon$-正则划分，有$k \le M$个部分，且
$$ \frac{n}{2M} \le \lvert V_i \rvert \le \frac{2n}{m_0} \le \varepsilon n $$
对每个部分。设$G'$包含$G$中连接简化图中相邻部分的边，参数为$\varepsilon$和$\rho$。这就是条件3。由@prop:szrl-cleaning（取$\beta = \varepsilon$和$\delta = \rho$）知，$G'$中至多缺少$\frac{2 \varepsilon + \rho}{2} n^2$条$G$的边。
:::

@fig:rmvl-cleaning展示了被删除的三类边。

::: figure fig:rmvl-cleaning {fig=d7-rmvl-cleaning width=1}
五部分划分下图的清理。（a）各部分之间的带表示图的边。灰色带是密度良好的正则对，虚线的带是非正则对，细线是密度低于$\rho$的正则对。小环是部分内部的边。（b）删除后三类边之后剩下的图。新图中的三角形位于带三角形的上方。
:::

## 删除引理

::: theorem thm:rmvl-triangle-removal (三角形删除引理，Ruzsa 和 Szemerédi)
对每个$\varepsilon > 0$，存在只依赖于$\varepsilon$的$\delta > 0$，具有如下性质：对所有$n \ge 1$，每个$n$个顶点且至多有$\delta n^3$个三角形的图，都可以通过删除至多$\varepsilon n^2$条边变为无三角形图。
:::

这是**三角形删除引理**。证明思路：清理图。如果还有三角形留下，则它的三个顶点分别位于三个部分中，这三部分两两正则且稠密。于是计数引理给出的不是1个，而是$\delta n^3$个三角形。

::: proof
图的边数少于$\frac{n^2}{2}$，所以不妨设$\varepsilon \le \frac{1}{2}$。设$\eta = \frac{\varepsilon}{2} \le \frac{1}{4}$，设$M$为$\eta$满足@lem:rmvl-cleaning的对数，并设$\delta = \frac{\eta^3}{20 M^3}$。它只依赖于$\varepsilon$。设$G$是$n$个顶点且至多有$\delta n^3$个三角形的图。

若$n < M$，则$\delta n^3 < 1$，所以$G$没有三角形，不必删除任何边。

设$n \ge M$。取@lem:rmvl-cleaning（参数取$\eta$和$\rho = 2\eta$）给出的划分和图$G'$。至多删除$2 \eta n^2 = \varepsilon n^2$条边。假设$G'$有一个三角形$xyz$，其中$x \in V_i$、$y \in V_j$和$z \in V_l$。由条件3，下标$i, j, l$互不相同，且三对部分在$G$中是$\eta$-正则的，密度至少为$2 \eta$。由@lem:rmvl-triangle-counting，图$G$至少有
$$ (1 - 2\eta) \, \eta^3 \, \lvert V_i \rvert \, \lvert V_j \rvert \, \lvert V_l \rvert \ge \frac{\eta^3}{2} \left( \frac{n}{2M} \right)^3 = \frac{\eta^3}{16 M^3} \, n^3 > \delta n^3 $$
个三角形。矛盾，所以$G'$没有三角形。
:::

反过来很简单：每条边至多属于$n$个三角形。所以删除$\varepsilon n^2$条边后变为无三角形的图，至多有$\varepsilon n^3$个三角形。

::: example ex:rmvl-few (“少”是什么意思)
一个$n = 10^6$个顶点的图边数少于$5 \cdot 10^{11}$，却可能有超过$10^{17}$个三角形。设它有$10^{12}$个三角形。这只是$n^3$中的$10^{-6}$部分，但三角形仍比边多。所以从每个三角形删一条边并不能解释这个定理。删掉的边必须破坏很多三角形，而划分说明了哪些边能做到这一点。
:::

数字$M$来自正则性引理，所以$\frac{1}{\delta}$至多是一个2的塔，其高度是$\frac{1}{\varepsilon}$的幂（@thm:szrl-equitable的证明给出了这样的上界，见@prop:szrl-tower）。J. Fox 给出了一个不用正则性引理的证明，其中高度为$O\left( \log \frac{1}{\varepsilon} \right)$。@exr:rmvl-fox证明了三角形的情形。另一方面，$\delta$不能是$\varepsilon$的固定次幂（@ex:rmvl-power）。

::: check chk:rmvl-triangle-removal
1. @lem:rmvl-triangle-counting的证明在哪里用到$(Y, Z)$是正则的？在哪里用到密度至少为$2 \varepsilon$？
2. 三种被删除的边中，哪一种本身可能含有三角形？
3. 设$G$是$n$个顶点、含有$5n$个三角形的图。不用定理说明，适当删除就能使其无三角形。
:::
