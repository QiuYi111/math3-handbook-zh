---
title: 再次讨论大圈长与大色数
---

D3 证明了埃尔多斯定理（@thm:vcol-erdos-girth）：对所有的$k$和$g$，存在一个圈长大于$g$、色数大于$k$的图。其证明用的是删除法。一个随机图$G(n, p)$，其中$p = n^{\theta - 1}$且$0 < \theta < 1/g$，以正概率有少于$n/2$个长度至多为$g$的圈，并且没有大小为$a = \lceil 3 \ln n / p \rceil$的独立集。从每个短圈中删去一个顶点。剩下的图有超过$n/2$个顶点，圈长大于$g$，并且$\alpha < a$，所以它的色数大于$n / (2a)$。

第一步需要短圈的平均个数。D3 对每种长度$i$，把它的均值界为$n^i p^i$。下面是它的精确值。

::: proposition prop:altr-short-cycles (随机图中的短圈）{lean="none: 计算 `G(n, p` 中的圈数)`, which needs a theory of copies in random graphs"}
设$3 \le \ell \le n$。图$G(n, p)$中长度为$\ell$的圈的平均个数是
$$ \frac{n^{\underline{\ell}} \, p^\ell}{2 \ell} , \qquad n^{\underline{\ell}} = n (n - 1) \cdots (n - \ell + 1) . $$ {#eq:altr-cycles-mean}
所以长度至多为$g$的圈的平均个数$X_g$满足
$$ \mathbb{E}[X_g] = \sum_{\ell = 3}^{g} \frac{n^{\underline{\ell}} \, p^\ell}{2 \ell} \le \sum_{\ell = 3}^{g} \frac{(np)^\ell}{2 \ell} . $$
:::

::: proof
一个由互不相同的顶点构成的序列$(v_1, \dots, v_\ell)$给出一个圈，其边$v_1 v_2, \dots, v_{\ell - 1} v_\ell, v_\ell v_1$都在$K_n$中。这样的序列有$n^{\underline{\ell}}$个。每个圈来自$2 \ell$个序列：圈上有$\ell$个顶点可以作为序列的起点，并且有两个方向。所以$K_n$有$n^{\underline{\ell}} / (2 \ell)$个长度为$\ell$的圈。一个固定的圈有$\ell$条边，所以由@lem:vcol-random-pairs，它在$G(n, p)$中的概率为$p^\ell$。期望的线性性给出@eq:altr-cycles-mean，再对$\ell$求和，就得到第二个结论，其中$n^{\underline{\ell}} \le n^\ell$。
:::

取$p = n^{\theta - 1}$，得到$np = n^\theta$，而这个界至多为$g \, n^{\theta g}$。由于$\theta g < 1$，当$n$很大时，这只是$n$的一小部分。@fig:altr-girth显示了平均值落后于$n$有多快。

::: figure fig:altr-girth {fig=d4-altr-girth width=1}
图$G(n, p)$中长度为 3 和 4 的圈的平均个数（取$p = n^{\theta - 1}$），除以$n/2$，其中$\theta = 1/8$、$1/6$和$1/5$。由马尔可夫不等式，这个比值界定了至少出现$n/2$个短圈的概率。它趋于 0 的速度如$n^{4\theta - 1}$。
:::

D3 中的删除是删去顶点，因为顶点承担着关于$\alpha$的界。当只关心边的数目时，删边更好。

::: example ex:altr-girth-edges (边多而无短圈)
设$g \ge 3$。我们要找一个有$n$个顶点、圈长大于$g$且边数很多的图。取$G(n, p)$，其中$np = t \ge 2$。边数的平均值为$p \binom{n}{2} = t (n - 1)/2$。由@prop:altr-short-cycles以及公比为$1/t \le 1/2$的几何级数的和，
$$ \mathbb{E}[X_g] \le \frac{1}{6} \sum_{\ell = 3}^{g} t^\ell \le \frac{1}{6} \cdot \frac{t^g}{1 - 1/t} \le \frac{t^g}{3} . $$
从每个短圈中删去一条边。剩下的边的数目平均至少为$t (n - 1)/2 - t^g / 3$。取$t = n^{1/(g - 1)}$，使得$t^g = t^{g - 1} t = n t$。此时平均值至少为$t (n - 1)/2 - tn/3 = t (n - 3)/6$。所以当$n \ge 2^{g - 1}$时，存在一个有$n$个顶点、圈长大于$g$的图，它至少有
$$ \frac{(n - 3) \, n^{1/(g - 1)}}{6} $$
条边。当$g = 4$时，这个图不含$C_3$，也不含$C_4$，并且约有$n^{4/3}/6$条边。有限射影平面的关联图圈长为 6，约有$n^{3/2} / (2 \sqrt{2})$条边。所以删除法给出了一个大于 1 的$n$次幂，但不是最好的幂。
:::

同样的证明也适用于集合系统。一个$k$-正则超图是一族取自顶点集的$k$元集合，称为它的边。它的色数是顶点着色所需的最少颜色数，使得没有一条边是单色的。长度为$\ell \ge 2$的圈是一个由互不相同的顶点$v_1, \dots, v_\ell$和互不相同的边$e_1, \dots, e_\ell$组成的序列，满足$v_i, v_{i+1} \in e_i$，其中$v_{\ell + 1} = v_1$。长度为 2 的圈是两条共用两个顶点的边。

::: proposition prop:altr-hypergraph-girth (埃尔多斯与哈伊纳尔) {lean="none: cycles in hypergraphs and a random construction; the proof is long"}
对所有整数$k \ge 2$、$g \ge 2$和$r \ge 2$，存在一个$k$-正则超图，它不含长度至多为$g$的圈，且色数大于$r$。
:::

P. 埃尔多斯和 A. 哈伊纳尔于 1966 年证明了这一点 [@erdoshajnal1966]。一个有约$n^{1 + \theta}$条边的随机$k$-正则超图，当$\theta > 0$很小时，只有很少的短圈，也没有大的独立集。从每个短圈中删去一个顶点就能完成证明，与图的情形相同。当$k = 2$时，这就是@thm:vcol-erdos-girth。

::: check chk:altr-girth
1. $K_5$中有多少个长度为 4 的圈？用@eq:altr-cycles-mean检验你的答案。
2. 为什么@ex:altr-girth-edges删去边，而@thm:vcol-erdos-girth的证明删去顶点？
3. 在@prop:altr-short-cycles中，哪一步用到了圈的$\ell$条边是互不相同的点对？
:::
