---
title: 练习
---

::: exercise exr:fctr-small {level=1}
1. 找出$K_4$和$K_{3,3}$的一个1-因子分解。
2. 证明$K_5$的每个 2-因子都是哈密顿环，并找出$K_5$的一个哈密顿分解。
3. 证明$K_4$没有避开三角形三条边的完美匹配。因此，@thm:fctr-schonberger中的数 2 不能提高到 3。
:::

::: exercise exr:fctr-figures {level=1 compute=true}
用`examples/D3/factors`核对本章的图。

1. 打印`Walecki(3)`，并将其中的环与@fig:fctr-walecki比较。
2. 画出@fig:fctr-euler-split的正八面体，再用`TwoFactorization`将它分开。结果是不是@fig:fctr-two-factor的分解？
3. 在彼得森图上分别用$f(v) = 1$和$f(v) = 2$（对所有$v$成立）运行`FFactor`，并检查各因子的度数。
:::

::: exercise exr:fctr-claw-check {level=1}
下面哪些图是无爪图：圈$C_n$、完全图$K_n$、完全二部图$K_{2,2}$、立方体图$Q_3$、图$K_4$的线图？
:::

::: exercise exr:fctr-count-k6 {level=2}
证明$K_6$恰好有六种 1-因子分解。先数包含边$01$的完美匹配，再数$K_6$去掉其中一个完美匹配后的 1-因子分解。
:::

::: exercise exr:fctr-hamiltonian-cubic {level=2}
证明：每个含哈密顿环的三正则图都可 1-因子分解。
:::

::: exercise exr:fctr-gadget-count {level=2}
设$f(v) \le \deg_G(v)$对所有$v$成立。证明：$G$的每个$f$-因子在@thm:fctr-gadget的证明中恰好对应$G_f$的$\prod_v (\deg_G(v) - f(v))!$个完美匹配。一个有$n$个顶点的三正则图，其一个完美匹配对应$G_f$的多少个完美匹配？
:::

::: exercise exr:fctr-claw-critical {level=2}
证明：每个顶点数为奇数的 2-连通无爪图都是因子临界图（@def:gmat-factor-critical）。
:::

::: exercise exr:fctr-paths-two {level=2}
设$H$是边数为偶数的连通图。证明$H$的边可以划分成长度为 2 的路。对$H$的线图使用@thm:fctr-sumner。
:::

::: exercise exr:fctr-erdos-gallai-small {level=2 compute=true}
用@thm:fctr-erdos-gallai判断下列哪些序列是简单图的度序列：$3, 3, 2, 2, 2$；$\ 5, 5, 4, 3, 2, 1$；$\ 3, 3, 3, 3, 3, 3$。若存在这样的图，就画出来。然后用`FFactor`在$K_n$中检验答案。
:::

::: exercise exr:fctr-plesnik-sharp {level=3}
设$r \ge 3$为奇数。构造一个顶点数为偶数的$r$-正则$(r - 2)$-边连通图，使它没有完美匹配。因此，@thm:fctr-regular-edge-connected中的边连通性不能降低。从@fig:tutte-odd开始，这是$r = 3$的情形。
:::

::: exercise exr:fctr-bipartite-coloring {level=3}
1. 证明：一个最大度为 $\Delta$ 的二部多重图是某个 $\Delta$-正则二部多重图的子图。
2. 推出柯尼希边着色定理：每个二部多重图都可以用$\Delta$种颜色进行边着色。
:::

::: exercise exr:fctr-petersen-paper {level=4}
读一读[@petersen1891]的第一部分。彼得森研究图是为了回答一个关于多项式的问题。说明两者的联系，以及为什么生成子图叫因子。
:::

::: exercise exr:fctr-tutte-paper {level=4}
证明@thm:fctr-f-factor中的必要性：设$H$是$f$-因子，证明$G - S - T$的每个奇分量$C$，要么有$H$中的一条边连到$S$，要么有$G - H$中的一条边连到$T$。然后读一读[@tutte1954]如何借助这个构造证明充分性。
:::

::: exercise exr:fctr-sumner-square {level=4}
图$G$的平方$G^2$以$G$的顶点为顶点，若两个顶点在$G$中的距离为 1 或 2，则它们相邻。萨姆纳在[@sumner1974]中证明：顶点数为偶数的连通图的平方有完美匹配。

1. 证明连通图的平方不必是无爪图，因此不能由@thm:fctr-sumner推出。
2. 证明该定理。取一棵生成树，把深度最大的叶子与其兄弟或父节点配对。
:::
