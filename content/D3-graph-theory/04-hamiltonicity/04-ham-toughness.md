---
title: 韧性
---

D1 给出了哈密顿图必须通过的检验（@prop:conn-hamilton-components）：删去$k \ge 1$个顶点后，剩下的分量至多为$k$个。Chvátal 把这个检验变成了一个数 [@chvatal1973]。对图$H$，令$c(H)$表示它的分量个数。

::: definition def:ham-toughness (韧性)
设$G$是一个不完全的图。$G$的**紧致性**是
$$ t(G) = \min \frac{\lvert S \rvert}{c(G - S)} , $$
其中，最小值取遍满足$c(G - S) \ge 2$的顶点集合$S$。对于完全图，$t(K_n) = \infty$。若$t(G) \ge t$，则称该图是*$t$-坚韧*的。
:::

::: lean def:ham-toughness
:::

所以，若删除任意集合$S$后，剩下至多$\lvert S \rvert / t$个连通分量，或只剩一个连通分量，则图$G$是$t$-坚韧的。一个不连通的图有$t(G) = 0$，那里$S$是空集。若集合$S$满足$\lvert S \rvert = \kappa(G)$且使$G$不连通，则$t(G) \le \kappa(G)/2$。

::: theorem thm:ham-tough-necessary (哈密顿图是1-坚韧的)
每个哈密顿图都是1-坚韧的。每个可迹图对任意顶点集$S$都满足$c(G - S) \le \lvert S \rvert + 1$。
:::

::: proof
设$S$是满足$c(G - S) \ge 2$的顶点集。那么$S$非空，因为哈密顿图是连通的，而由@prop:conn-hamilton-components得$c(G - S) \le \lvert S \rvert$。所以$\lvert S \rvert / c(G - S) \ge 1$。对于可迹图，从一条哈密顿路径中去掉$S$中的顶点，路径至多分成$\lvert S \rvert + 1$段，而$G - S$的每个连通分量都包含其中一段。
:::

::: lean thm:ham-tough-necessary
:::

@fig:ham-toughness展示了一个未通过测试的图。它的两个彩色顶点$s$和$t$被删除后留下三个连通分量，所以$t(G) \le 2/3$，因此$G$没有哈密顿回路。但它确实有哈密顿路径，这与定理的第二部分一致。

::: figure fig:ham-toughness {fig=d3-ham-toughness width=0.6}
图中$t(G) \le 2/3$。若删去集合$S = \{s, t\}$，图剩下三个连通分量：三角形$abc$、边$de$和顶点$f$。所以$G$不是哈密顿图，但它有哈密顿路径。
:::

## 彼得森图

@thm:ham-tough-necessary的逆命题不成立，彼得森图就是一个例子。取一个由4个顶点组成的独立集$S$，这是可能的最大规模。$S$中每个顶点都有三个邻点，而$S$处的$12$条边互不相同。其余$6$个顶点保留$15 - 12 = 3$条边。这6个顶点每个至少保留一条边，因为若某个顶点的三个邻点都在$S$中，就会把$S$扩充成由5个顶点组成的独立集。因此这3条边构成完美匹配，且$c(G - S) = 3$。由此得到$t \le 4/3$。

函数`Toughness`接受`examples/D3/hamilton`作为输入，尝试所有$2^{10}$种集合，结果没有找到更小的比值，因此彼得森图的韧性恰好是$4/3$。它大于1-韧，而@sec:ham-obstructions证明它没有哈密顿回路。函数的运行时间与$2^n (n + m)$成正比，因此只适用于小图。

## 楚瓦塔尔猜想

楚瓦塔尔问，稍微多一点的韧性是否就足够了。

::: remark rem:ham-chvatal-tough (楚瓦塔尔猜想)
楚瓦塔尔猜想存在一个数$t_0$，使得每个至少有3个顶点的$t_0$-坚韧图都是哈密顿的。
:::

这个问题尚未解决。多年来，$t_0 = 2$曾是自然的猜测。这个值不成立。

::: theorem thm:ham-bauer (巴乌尔、布罗尔斯玛和维尔曼) {lean="none: needs toughness and an explicit family of graphs; the proof is long"}
对每个$\varepsilon > 0$，都存在一个没有哈密顿回路的图，其韧性至少为$9/4 - \varepsilon$。
:::

我们不证明这一点。@bauer2000的证明中的一个例子图由许多个小图的副本拼成。它们被拼接得使整个图的哈密顿回路必须以不可能的方式穿过某个副本。所以，如果$t_0$存在，它至少是$9/4$。

韧性也给出较弱结构的充分条件。例如，每个顶点数为偶数的1-坚韧图$G$都有完美匹配。我们检验图特定理（@thm:gmat-tutte）的条件。图是连通的，所以$\operatorname{odd}(G) = 0$。对非空集合$S$，要么图$G - S$至多有一个连通分量，要么$\operatorname{odd}(G - S) \le c(G - S) \le \lvert S \rvert$。

::: check chk:ham-toughness
1. 分别计算$t(C_n)$（其中$n \ge 4$）和$t(P_n)$（其中$n \ge 3$）。
2. 证明：对于一个不完全图，$t(G) \le \delta(G)/2$成立。
3. 在@fig:ham-toughness的图中找出一条哈密顿路径。
:::
