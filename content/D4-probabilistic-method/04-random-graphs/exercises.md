---
title: 练习
---

::: exercise exr:gnp-isolated-mean {level=1}
设 $p = \ln n / n$。证明 $G(n, p)$中孤立顶点的期望个数趋于 1。计算 $n = 100$和 $n = 1000$中的值。
:::

::: exercise exr:gnp-pendant-triangle {level=1}
设$H$为一个三角形，从三角形的一个顶点引一条边到一个新的顶点。计算$d(H)$和$m(H)$。$H$是否平衡？是否严格平衡？$H$出现的阈值是多少？
:::

::: exercise exr:gnp-beta-two {level=1}
由$1 - \beta = e^{-2\beta}$求$\beta(2)$，保留三位有效数字，可用@alg:gnp-giant-fraction或二分法。在$G(10^5, 2/10^5)$的大连通分量中大约有多少个顶点？
:::

::: exercise exr:gnp-union-coupling {level=2}
设$0 \le p \le p' \le 1$，且$r$满足$1 - p' = (1 - p)(1 - r)$。证明$G(n, p)$与在相同顶点上的独立$G(n, r)$的并集服从$G(n, p')$的分布。由此推导出@prop:gnp-monotone-coupling的第2部分。
:::

::: exercise exr:gnp-bt-decreasing {level=2}
设$Q$为一个非平凡的递减性质，设$Q^c$为不属于$Q$的图的性质。证明$Q^c$是递增且非平凡的，并由@thm:gnp-bollobas-thomason推知$Q$存在阈值函数。$\mathbb{P}_p(Q)$在该阈值函数两侧的行为如何？
:::

::: exercise exr:gnp-edges-poisson {level=2}
设 $p = 2a/n^2$ 且具有常数 $a > 0$。使用 @prop:gnp-factorial-moments 可证 $G(n, p)$ 的边数依分布趋近于均值为 $a$ 的泊松分布。
:::

::: exercise exr:gnp-degree-one {level=2}
设 $p = (\ln n + \ln \ln n + c)/n$。证明度为 1 的顶点的平均数量趋于 $e^{-c}$，且孤立顶点的平均数量趋于 0。
:::

::: exercise exr:gnp-gilbert-small {level=2}
设$C_n$为$G(n, p)$连通的概率，且$q = 1 - p$。利用@rem:gnp-gilbert-recursion的递推关系，将$C_4$写成关于$p$和$q$的多项式，并求$C_4$在$p = 1/2$处的值。再数一数4个有标号顶点上的连通图来核对：树有16棵，其余的是有4、5或6条边的图。
:::

::: exercise exr:gnp-cycles-mean {level=2}
设$0 < c < 1$和$p = c/n$。证明：$G(n, p)$中所有长度的圈的平均个数不超过$\frac{1}{2} \ln \frac{1}{1 - c}$。计算$c = 1/2$时的这个上界，并解释它为什么不随$n$趋于无穷。
:::

::: exercise exr:gnp-star-threshold {level=3}
设$X$为$G(n, p)$中度数至少为3的顶点个数。不用@thm:gnp-subgraph-threshold，仅用$X$的一阶矩和二阶矩，证明$n^{-4/3}$是性质$X \ge 1$的阈值函数。与$m(K_{1,3})$比较。
:::

::: exercise exr:gnp-components-count {level=2}
设$p = (\ln n + c)/n$，设$K$为$G(n, p)$的连通分量个数。证明$K - 1$依分布收敛于均值为$e^{-c}$的泊松分布。
:::

::: exercise exr:gnp-unicyclic {level=3}
设 $0 < c < 1$ 和 $p = c/n$。证明：当 $n \to \infty$ 趋于无穷时，$G(n, p)$ 中属于恰好含一个环且顶点数不超过 $\ln^2 n$ 的连通分量的顶点个数的平均值保持有界。提示：具有 $k$ 个顶点和 $k$ 条边的连通图是生成树加上一条边，且 $c e^{1 - c} < 1$。
:::

::: exercise exr:gnp-rado-universal {level=3}
设$R$为一个拉多图。

1. 证明每一个有限图都是$R$的一个诱导子图。
2. 证明：$R$去掉有限个顶点后仍是拉多图。
3. 证明$R$的补图是拉多图，因而与$R$同构。
:::

::: exercise exr:gnp-sprinkling {level=3}
设$c > 1$、$p_2 = 1/(n \ln n)$和$p_1$满足$1 - c/n = (1 - p_1)(1 - p_2)$，使得$G(n, c/n)$是$G(n, p_1)$与一个独立的$G(n, p_2)$的并。假设以高概率，$G(n, p_1)$的每个连通分量至多有$K \ln n$个或至少有$n^{2/3}$个顶点。证明以高概率，$G(n, p_2)$的边把所有至少有$n^{2/3}$个顶点的连通分量连成一个。提示：把大的连通分量分成两组，每组至少有$n^{2/3}$个顶点，并数一数这样的分法。
:::

::: exercise exr:gnp-evolution {level=4 source=erdosrenyi1960}
阅读论文中关于巨型连通分量的部分。埃尔德什和雷尼用的是$G(n, m)$和$m \sim cn$，所以他们的临界值是$c = 1/2$。把他们关于最大连通分量的结论从$c > 1$翻译成$G(n, p)$，其中@prop:gnp-models，并比较他们的方法与@sec:gnp-giant中的探索。
:::

::: exercise exr:gnp-bt-paper {level=4 source=bollobasthomason1987}
阅读“每个单调性质都有阈值”的证明。陈述论文所证明的关于有限集合子集的结论，并说明@thm:gnp-bollobas-thomason就是$n$个顶点的点对的情形。
:::

::: exercise exr:gnp-connected-compute {level=2 compute=true}
用@alg:gnp-sample和@alg:gnp-components估计$G(n, (\ln n + c)/n)$连通的概率，$n = 1000$，$c = -1, 0, 1$，每种情况各取1000个样本。写出所用的生成器和种子，并与$e^{-e^{-c}}$比较。
:::

::: exercise exr:gnp-lean-apply {level=2 lean=true}
在 Mathlib 中，`G(V, p)`是有限类型`V`上的二项随机图的分布。用`SimpleGraph.binomialRandom_apply`把图的集合`S`的概率写成边指示变量的分布。
:::
