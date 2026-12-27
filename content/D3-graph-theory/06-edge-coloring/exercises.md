---
title: 练习
---

::: exercise exr:ecol-small {level=1 compute=true}
求循环图$C_n$、星图$K_{1,n}$、$K_{2,3}$、棱柱图和轮图$W_n$（有$n \ge 4$个轮缘顶点）的色指数。棱柱图是两个三角形$abc$和$a'b'c'$加上边$aa'$$bb'$$cc'$构成的三正则图。对小$n$，用`examples/D3/edgecolor`中的`ChromaticIndex`检验你的结果。
:::

::: exercise exr:ecol-line-k4 {level=1}
1. 证明$L(K_4)$是八面体$K_{2,2,2}$。
2. 设$S$是图中一组边，其中任意两条边都有一个公共端点。证明：$S$中的所有边都包含同一个顶点，或者$S$是三角形的边集。
3. 推出：对每个满足$\Delta(G) \ge 3$的图$G$，都有$\omega(L(G)) = \Delta(G)$。
:::

::: exercise exr:ecol-k33 {level=1 compute=true}
设$K_{3,3}$的两部分为$\{a_1, a_2, a_3\}$和$\{b_1, b_2, b_3\}$。对用颜色$1, 2, 3$的边着色$c$，把颜色$c(a_i b_j)$填入$3 \times 3$表的第$i$行第$j$列。证明这给出了这些边着色与3阶拉丁方之间的一一对应，并数出个数。用一个使用`Proper`的短程序检验这个数。
:::

::: exercise exr:ecol-complete {level=2}
1. 证明：偶数$n$时$\chi'(K_n) = n - 1$，奇数$n$时$\chi'(K_n) = n$。使用@thm:fctr-complete-one-factorization和@thm:ecol-overfull。
2. 证明$K_n - e$在奇数$n \ge 5$时属于二类。当$n = 3$时会怎样？
:::

::: exercise exr:ecol-cut-vertex {level=2}
设$G$是$r$-正则图，且$r \ge 1$，并有一个割点$v$。证明$G$属于第二类。考虑$G - v$的一个包含$v$的邻点的分支$C$，并考察$|C|$的奇偶性。
:::

::: exercise exr:ecol-petersen-line {level=2 compute=true}
设$P$为彼得森图。求$L(P)$的顶点数和边数及其各顶点的度数。使用@exr:ecol-line-k4求$\omega(L(P))$，并求$\chi(L(P))$。用`LineGraph`和`Colorable`检验答案。
:::

::: exercise exr:ecol-hamiltonian-tait {level=2}
证明一个立方图若具有哈密顿环，则具有泰特着色。证明@exr:ecol-small的棱柱和立方体$Q_3$具有哈密顿环。
:::

::: exercise exr:ecol-greedy-bad {level=2}
贪心边着色按给定顺序处理边，给每条边取最小的颜色，使该边两端已有的边都没用过这个颜色。证明：对每个$\Delta \ge 2$，存在一棵最大度为$\Delta$的树和它的一种边顺序，使贪心算法用到$2\Delta - 1$种颜色。因此，@prop:ecol-greedy-bound的上界对贪心算法是最优的。
:::

::: exercise exr:ecol-shannon-sharp {level=2}
1. 证明：最大度为$\Delta$的香农三角形满足$\chi' = \lfloor 3\Delta/2 \rfloor$，且奇数$\Delta$时它的重数为$\mu = (\Delta + 1)/2$。
2. 证明当$\Delta$为奇数时，该多重图的@thm:ecol-vizing-multigraph界限比真实值大一。
3. 证明对于每一个具有$\mu \le \Delta/2$的多重图，@thm:ecol-vizing-multigraph可得@thm:ecol-shannon。
:::

::: exercise exr:ecol-konig-hall {level=3}
给出@thm:ecol-konig的第三个证明。设$G$是二部图，两部分分别为$X$和$Y$，且具有$\Delta = \Delta(G) \ge 1$。

1. 运用霍尔定理（@thm:hall）找出一个匹配$M_X$，使其覆盖图$X$中所有度数为$\Delta$的顶点，并以同样的方法找出图$Y$的一个匹配$M_Y$。
2. $M_X \cup M_Y$的每个分支都是一条路或一个偶环。从每个分支中选边，得到一个覆盖所有度数为$\Delta$的顶点的匹配。
3. 去掉这个匹配，并对$\Delta$进行归纳。
:::

::: exercise exr:ecol-rotation {level=3}
证明 @lem:ecol-fan-rotation。
:::

::: exercise exr:ecol-parity-lemma {level=3}
设$G$是有泰特着色的三正则图，$S$是一个顶点集。对每种颜色，证明这种颜色中一端在$S$、另一端在$S$外的边数，与$|S|$同奇偶。由此推出：有桥的三正则图没有泰特着色。
:::

::: exercise exr:ecol-petersen-parity {level=3}
按第4章给彼得森图编号：外圈$u_0 u_1 u_2 u_3 u_4$、内边$v_i v_{i+2}$、辐条$u_i v_i$，下标模5。假设它有泰特着色。

1. 用@exr:ecol-parity-lemma和$S = \{u_0, \dots, u_4\}$证明：一种颜色占三条辐条，另外两种颜色各占一条辐条。
2. 设颜色1占三条辐条，$u_j v_j$和$u_k v_k$是另外两条辐条。证明$u_j u_k$和$v_j v_k$都是颜色1的边。
3. 推导出矛盾。
:::

::: exercise exr:ecol-petersen-vertex {level=3}
设$P$为彼得森图，$v$为一个顶点。

1. 证明$P - v$属于二类。使用匹配覆盖的顶点个数的奇偶性。
2. 证明：$P - v$没有满足$\Delta(H) = 3$的过满子图$H$。所以@thm:ecol-overfull不能解释$P - v$的类。
:::

::: exercise exr:ecol-konig-paper {level=4}
D. 柯尼希在1916年证明了正则二部图有1-因子分解，并由这个事实推出了他的线着色定理[@konig1916]。他的构造用到一个正则超图，如@sec:ecol-konig所示，但不含重边。设$G$是最大度为$\Delta$、最小度为$\delta < \Delta$的二部图。取$G$的第二个副本$G'$，交换两部分，把每个度小于$\Delta$的顶点$x$连到它的副本$x'$。证明所得图是一个最小度为$\delta + 1$的简单二部图，且包含$G$。由此推出$G$是某个$\Delta$-正则简单二部图的子图。
:::

::: exercise exr:ecol-misra-paper {level=4}
J. 米斯拉和D. 格里斯给出了@alg:ecol-misra-gries，运行时间为$O(mn)$[@misra1992]。

1. 令扇形一旦某个颜色$d$在最后顶点处是自由的，并且在$u$处也自由，或是与扇形中$w$相连的边$uw$的颜色，就停止扩展。证明@thm:ecol-misra-gries的证明仍成立。
2. 维护一张表：对每个顶点$x$和每种颜色$\gamma$，记录满足$c(xy) = \gamma$的邻点$y$，没有则记为空。再记录每个顶点处的自由颜色。证明这样算法的每一步耗时$O(n)$。
:::

::: exercise exr:ecol-shannon-paper {level=4}
香农界[@shannon1949]在偶数$\Delta$时可借助2-因子给出简短证明。

1. 设$G$是没有环的多重图，最大度$\Delta$为偶数。证明$G$是某个无环的$\Delta$-正则多重图的子图。使用$G$的两个副本。
2. 使用@cor:fctr-two-factorable（其欧拉回路证明对无环多重图也成立），用$3\Delta/2$种颜色给$G$的边着色。
3. 为何此法对奇数$\Delta$给出较弱的界？
:::

::: exercise exr:ecol-holyer-paper {level=4}
霍利尔的论文[@holyer1981]还给出了一个关于顶点着色的结果。

1. 证明问题@thm:ecol-holyer属于NP。
2. 证明立方图的线图是4正则的。
3. 由@thm:ecol-holyer推出：判定一个4正则图能否用三种颜色进行顶点着色的问题是NP完全的。
:::
