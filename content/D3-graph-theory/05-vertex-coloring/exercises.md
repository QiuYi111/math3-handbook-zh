---
title: 练习
---

::: exercise exr:vcol-degeneracy-small {level=1}
求正八面体$K_{2,2,2}$、$3 \times 3$网格和$K_{3,5}$的退化数、染色数和色数。
:::

::: exercise exr:vcol-mycielski-path {level=1}
设$P_3$为路径$v_1 v_2 v_3$。画出$M(P_3)$，数出它的顶点数和边数，并求出$\chi(M(P_3))$和$\omega(M(P_3))$。在$M(P_3)$中找出一个长度为5的圈。
:::

::: exercise exr:vcol-poly-small {level=1 compute=true}
用删除与收缩法计算$K_4 - e$和[领结图]{.idx}（两个共用一个顶点的三角形）的色多项式。用`ChromaticPolynomial`在`examples/D3/coloring`中验证这两个结果。
:::

::: exercise exr:vcol-petersen-girth {level=2}
1. 用$\{1, \dots, 5\}$的2元子集表示彼得森图的顶点，两个子集不相交时对应的顶点相邻。证明该图没有长度为3或4的圈，因此它的围长为5。
2. 证明：一个3-正则图，若其圈长至少为5，则其顶点数至少为10。
:::

::: exercise exr:vcol-edges-bound {level=2}
使用@thm:vcol-szekeres-wilf证明每条边数为$m$的图都有
$$ \chi(G) \le \frac{1}{2} + \sqrt{2m + \frac{1}{4}} . $$
对哪些图，等号成立？
:::

::: exercise exr:vcol-critical-connected {level=2}
设$G$为$k$-关键的。

1. 证明$G$是连通的。
2. 证明对每个顶点 $v$ 和每条边 $e$ 都有 $\chi(G - v) = \chi(G - e) = k - 1$。
3. 设$k \ge 4$。利用布鲁克斯定理证明：一个$(k - 1)$-正则的$k$-临界图必为$K_k$。
:::

::: exercise exr:vcol-wheel-polynomial {level=2 compute=true}
设$W_n$为一个具有$n$个顶点的轮图。证明
$$ P(W_n, k) = k \bigl( (k - 2)^n + (-1)^n (k - 2) \bigr) . $$
推导 $\chi(W_n)$ 的偶数和奇数情况下的 $n$。用 $3 \le n \le 8$ 与 `ChromaticPolynomial` 及 `examples/D1/coloring` 的图形 `Wheel(n)` 验证公式。
:::

::: exercise exr:vcol-components {level=2}
1. 证明图的不相交并的色多项式是各部分色多项式的乘积。
2. 设$G$是连通的，有$n$个顶点。证明$P(G, k)$中$k$的系数$c_1$满足$(-1)^{n-1} c_1 > 0$。
3. 推得$G$的连通分支数是最小的$i$，且满足$c_i \ne 0$。
:::

::: exercise exr:vcol-critical-small {level=2 compute=true}
使用`ChromaticNumber`中的`examples/D1/coloring`。

1. 验证$W_5$以及@fig:vcol-hajos中的莫瑟拼图（Moser spindle）具有$\chi = 4$，且移除任意一条边后得到$\chi = 3$。
2. 说明：为什么这一关于边的检验表明这两个图都是4-临界的？
3. 为什么边框顶点数为偶数的轮图不是4-临界的？
:::

::: exercise exr:vcol-zykov {level=3}
证明@thm:vcol-zykov。为得到下界，取一个用$k$种颜色的着色，并依次选取$x_1, x_2, \dots$，使得$x_i$具有$x_1, \dots, x_{i-1}$所不具有的颜色。
:::

::: exercise exr:vcol-hajos-critical {level=3}
设$G_1$和$G_2$都是$k$-临界图，且满足$k \ge 3$。证明它们的哈约斯连接是$k$-临界的。
:::

::: exercise exr:vcol-chordal-polynomial {level=3 compute=true}
设$v_1, \dots, v_n$是$G$的一个完美消除序，设$d_i$是$v_i$排在其后的邻点数。

1. 证明：$P(G, k) = \prod_{i=1}^{n} (k - d_i)$。因此，弦图的色多项式仅有整数根。
2. 计算$P(G, k)$的图@fig:vcol-chordal，并用`ChromaticPolynomial`验证之。
3. 利用色多项式证明$C_4$不是弦图。
:::

::: exercise exr:vcol-interval-chordal {level=3}
1. 证明：在区间图中，右端点最靠左的区间所对应的顶点是单形顶点。由此推出区间图是弦图。
2. 设$S$是由星图$K_{1,3}$经如下操作得到的树：每条边的中间都插入一个新顶点。证明$S$是弦图，但不是区间图。
:::

::: exercise exr:vcol-brooks-paper {level=4}
R. L. Brooks 以下列形式给出了他的定理 [@brooks1941]。设$G$是一个满足$\Delta(G) = \Delta \ge 3$且不含$K_{\Delta + 1}$的图。证明$\chi(G) \le \Delta$。举例说明条件$\Delta \ge 3$是必要的。
:::

::: exercise exr:vcol-lovasz-paper {level=4}
Lovász 的证明 [@lovasz1975] 不需要按距离排序。设$x, y, z$如@lem:vcol-lovasz-triple所述，设$T$是$G - y - z$的任意一棵以$x$为根的生成树。

1. 证明：按顺序$y$、$z$，再按$G - y - z$中使每个顶点都排在其$T$中的父节点之前的任意顺序进行贪心着色，所用颜色数不超过$\Delta$。
2. 证明：不是完全图的3-连通图可以用这种方法在时间$O(n + m)$内着色。
:::

::: exercise exr:vcol-mycielski-critical {level=4 compute=true}
证明 Mycielski 构造 [@mycielski1955] 保持临界性：若$G$是$k$-临界图且满足$k \ge 2$，则$M(G)$是$(k + 1)$-临界的。对三类边$v_i v_j$、$u_i v_j$和$u_i w$逐一分析。用程序检验 Grötzsch 图是4-临界的。
:::

::: exercise exr:vcol-erdos-independence {level=4}
使用@thm:vcol-erdos-girth的证明，取$g = 3$，如 Erdős 的论文 [@erdos1959] 中那样。证明：对每个$\varepsilon > 0$和每个足够大的$N$，都存在一个无三角形图，它有$N$个顶点，且满足$\alpha(G) < N^{2/3 + \varepsilon}$。
:::

::: exercise exr:vcol-dirac-small {level=4}
仿照 Dirac [@dirac1952b] 的思路，证明不存在恰有$k + 1$个顶点的$k$-临界图。先证明：若$\chi(G) = n - 1$，则$\overline{G}$是一个星图再加若干孤立点。给出一个6个顶点的4-临界图。
:::
