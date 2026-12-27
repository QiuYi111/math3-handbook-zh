---
title: 重新审视彼得森定理
---

D1证明了彼得森定理：没有桥的三次图有完美匹配（@thm:match-petersen）。证明中统计了集合$S$与$G - S$的奇数分量之间的边数。同样的统计适用于所有正则图，并且它能给出一个避开某些给定边的完美匹配。

## 具有高边连通性的正则图

如同第一章所述，对于一个顶点集合$X$，$[X, \overline{X}]$是恰好有一个端点在$X$中的边的集合。

::: theorem thm:fctr-regular-edge-connected (普莱斯尼克) {lean="none: needs Tutte's theorem with a count of the edges from odd components; the proof is long"}
设 $r \ge 2$，设 $G$为一个$r$-正则、$(r - 1)$-边连通的图，且顶点数为偶数。对于任意一个至多包含$r - 1$条边的边集$F$，图$G - F$都存在一个完美匹配。
:::

::: proof
我们检验 Tutte 定理的条件（@thm:gmat-tutte）以适用于 $G - F$。设 $S$ 为一个顶点集，$q$ 为 $G - F - S$ 的奇数连通分支数。设 $K$ 为其中一个连通分支的顶点集。$K$ 中各顶点在 $G$ 中的度数之和为 $r \lvert K \rvert = 2 e(K) + \lvert [K, \overline{K}] \rvert$，其中 $e(K)$ 计数 $G$ 中位于 $K$ 内部的边数。由于 $\lvert K \rvert$ 为奇数，故 $\lvert [K, \overline{K}] \rvert \equiv r \pmod 2$。

由于$n$是偶数而$\lvert K \rvert$是奇数，因此$K \ne V(G)$。所以$[K, \overline{K}]$将$K$与其他顶点分开，并且由边连通性可知$\lvert [K, \overline{K}] \rvert \ge r - 1$。结合奇偶性，得$\lvert [K, \overline{K}] \rvert \ge r$。

一条边$[K, \overline{K}]$要么以$S$为端点，要么完全位于$F$内，否则其另一端点将在$K$中。一条边$F$最多属于$[K, \overline{K}]$中的两个集合。因此，至少有$rq - 2 \lvert F \rvert$条边连接$S$到奇数分量。$S$中的顶点恰好是$r \lvert S \rvert$条边的端点，所以
$$ rq - 2(r - 1) \le rq - 2 \lvert F \rvert \le r \lvert S \rvert . $$
这得到$q \le \lvert S \rvert + 2 - 2/r < \lvert S \rvert + 2$。$G - F$的顶点数是偶数，所以$q \equiv \lvert S \rvert \pmod 2$，如@prop:gmat-deficiency-parity所示。因此$q \le \lvert S \rvert$，而图论定理 Tutte 给出$G - F$的一个完美匹配。
:::

两个条件都是必需的。由一个顶点处的$r$条边组成的集合$F$会使该顶点孤立。D1中@fig:tutte-odd所示的图是三次图，且连通，但它有桥，并且没有完美匹配。@exr:fctr-plesnik-sharp把这个例子推广到所有奇数$r$。

## 三次图

对于$r = 3$，该定理指出：一个无桥的立方图在移除任意两条边后仍保持完美匹配。这是 Schönberger 的结果。

::: theorem thm:fctr-schonberger (施诺伯格) {lean="none: a long proof on cubic graphs without bridges"}
设$G$为无桥的三次图，设$e$和$f$是$G$的两条边。则$G$有完美匹配，既不包含$e$，也不包含$f$。
:::

::: proof
三次图满足$3n = 2m$，所以$n$是偶数，每个连通分量也是如此。没有桥的连通分量是2-边连通的。对每个连通分量$C$应用@thm:fctr-regular-edge-connected，取$r = 3$，其中$F$是$C$中端点为$e$和$f$的边组成的集合。这些完美匹配的并集是$G$的一个完美匹配。
:::

两条边是我们能要求的最多：因为$K_4$的每个完美匹配都与每个三角形相交（@exr:fctr-small）。该定理还保证每个给定的边都在某个完美匹配中。这回答了@exr:gmat-edge-through。

::: theorem thm:fctr-every-edge (完美匹配中的每条边) {lean="none: rests on thm:fctr-schonberger"}
在无桥的立方图中，每条边都属于某个完美匹配。
:::

::: proof
设$xy$为一条边，设$e$和$f$为经过$x$的另外两条边。由@thm:fctr-schonberger可知，存在一个完美匹配$M$避开$e$和$f$。它覆盖了$x$，所以$xy \in M$。
:::

@fig:fctr-every-edge展示了彼得森图的证明。

::: figure fig:fctr-every-edge {fig=d3-fctr-every-edge width=0.38}
彼得森图。要将标记边$xy$纳入一个完美匹配，需避开$x$处的两条虚线边。粗线边构成的完美匹配实现了这一点。
:::

若$M$是立方图$G$的一个完美匹配，则$G - M$是2-正则的，因此是一个2-因子。所以，没有桥的立方图可分解为一个1-因子和一个2-因子。当2-因子仅包含偶数环时，它可进一步分解为两个1-因子，于是$G$是1-可分解的。这在例如$G$存在哈密顿环（@exr:fctr-hamiltonian-cubic）时成立。

## 桥

一座桥会产生相反的效果：它会强制出现在每一个完美匹配中。

::: proposition prop:fctr-bridge-no-matching (立方图中的桥) {lean="none: needs the parity of the two sides of a bridge in a cubic graph; the proof is long"}
设$G$是有桥$e$的三次图。则$G$的每个完美匹配都包含$e$。所以$G$没有1-因子分解。
:::

::: proof
设$X$为包含$e$的一个端点的$G - e$的连通分支的顶点集。则$[X, \overline{X}] = \{e\}$，且$3 \lvert X \rvert = 2 e(X) + 1$。所以$\lvert X \rvert$是奇数。一个完美匹配$M$将$X$的顶点配对，因此$X$中的某个顶点与$X$外的顶点配对，且$e \in M$。一个1-因子分解的三个因子是互不相交的完美匹配，它们不可能都包含$e$。
:::

@fig:fctr-bridged-cubic展示了一个只有一个桥的三次图。它有完美匹配，正如@cor:gmat-petersen-again所保证的，但没有1-因子分解。若一个顶点上有三个桥，如@fig:tutte-odd所示，则该图根本没有完美匹配。

::: figure fig:fctr-bridged-cubic {fig=d3-fctr-bridged-cubic width=0.55}
一个带有一条桥的立方图 $z z'$。每一边有五个顶点，是奇数，因此每一个完美匹配都必须包含这条桥。粗线边构成其中一个完美匹配。
:::

::: check chk:fctr-petersen
1. @thm:fctr-regular-edge-connected 的证明中在哪里使用了 $\lvert F \rvert \le r - 1$？它在哪里使用了边连通性？
2. 在@fig:fctr-bridged-cubic中，顶点$z$可以与哪些顶点配对？
3. 求@fig:fctr-every-edge中彼得森图的一个完美匹配，使其包含边$0\,1$。
:::
