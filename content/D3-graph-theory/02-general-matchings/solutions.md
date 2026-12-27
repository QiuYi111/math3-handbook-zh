---
title: 答案与解法
---

## 自我检测

::: answer chk:gmat-odd-components
1. 对于$K_{1,3}$、$\nu = 1$和$S$，中心给出$3 - 1 = 2$，所以$\operatorname{def} = 2$。对于$P_5$、$\nu = 2$和$\operatorname{def} = 1$，由$S = \emptyset$可得。
2. 开关移除$ab$和$cd$，添加$rd$、$cb$和$af$。新的匹配$\{rd, bc, af\}$覆盖所有六个顶点。
3. $G - S$中剩下的$n - \lvert S \rvert$个顶点分成各连通分量。偶分量的顶点总数是偶数，所以$\operatorname{odd}(G - S) \equiv n - \lvert S \rvert \equiv \lvert S \rvert \pmod 2$。
:::

::: answer chk:gmat-tutte
1. 两个奇分量合并成一个偶分量，其他分量不变。
2. 顶点$d$既不是$a$也不是$c$，因为这两个顶点都与$b$相邻。所以$d$在$M_1$中的那条边不是$ac$，而是$G^*$中一条不同于$ac$的边。
3. 取两个$K_4$的副本，每个副本去掉一条边$uv$。在每个副本中，添加一个顶点$z$，使其与$u$和$v$相邻，并用一条边连接两个副本中的顶点$z$，形成桥边。一个完美匹配包含这条桥边，并在每个副本中选取两条边，将$u$和$v$分别连接到其余两个顶点。
:::

::: answer chk:gmat-tutte-berge
1. 该值为$\nu = 1$。中心$S$产生$\operatorname{def}_G(S) = k - 1 = (k + 1) - 2$，因此它是一个障碍。
2. 匹配$\{s_1 u_3, s_2 u_2, s_3 a, bc, de, gh\}$有6条边，没有覆盖$u_1$。
3. 这是@cor:gmat-barrier-maximum的第2部分：$S$的每个顶点都匹配到一个奇分量中。
:::

::: answer chk:gmat-factor-critical
1. 对于$C_5$：$P_0 = v_1$和闭耳$P_1 = C_5$。对于$K_5$：$P_0 = 1$，两个闭耳$1\,2\,3\,1$和$1\,4\,5\,1$，以及另外六条长度为1的耳。
2. 图$G - w$有完美匹配$\{xp, qy, st\}$，图$G - t$有$\{ws, xp, qy\}$。
3. 设$v$只有一个邻点$u$，再设$w$为第三个顶点。在$G - u$中，顶点$v$是孤立点，所以$G - u$没有完美匹配。
:::

::: answer chk:gmat-gallai-edmonds
1. 对于$K_{1,3}$：$D$是叶子集，$A$是中心，$C = \emptyset$。对于$P_4$：$D = A = \emptyset$，且$C$是$P_4$的全部，因为$P_4$有完美匹配。
2. 这里 $n = 9$、$c(D) = 2$ 和 $\lvert A \rvert = 1$，所以 $\nu = (9 - 2 + 1)/2 = 4$。
3. 匹配$\{a_1 d_4, a_2 d_5, d_1 d_3, c_1 c_2, c_3 c_4\}$有5条边，没有覆盖$d_2$。
:::

::: answer chk:gmat-blossom
1. 这个圈是$r\,a_1\,b_1\,b_3\,a_3\,b_2\,a_2\,r$，它的奇顶点是$a_1$、$a_2$和$a_3$。收缩后，它们都变成偶顶点。
2. 一朵花是收缩图中的一个奇圈。由归纳法，它的每个顶点代表$G$中奇数个顶点，而奇数个奇数之和仍是奇数。
3. 路径在$B$处进入$c_4$。从$b$到$c_4$的偶数长度边是$b\,c_1\,c_2\,c_3\,c_4$，因此提升后的路径是$r\,u\,b\,c_1\,c_2\,c_3\,c_4\,h\,g\,f$。
:::

::: answer chk:gmat-gallai-identities
1. 对于$P_5$：$\alpha = 3$，$\beta = 2$，$\nu = 2$和$\beta' = 3$。两个和都是5。
2. 三角形任意一条边的两个端点都被其他两条边覆盖，因此可以去掉这条边。
3. 每片叶子都需要自己的边缘，所以$\beta' = k$。也$\nu = 1$，和$1 + k = n$。
:::

## 练习题

::: solution exr:gmat-tutte-small
1. $\nu = 1$，中心是一个有$\operatorname{def} = 4 - 1 = 3$的障碍物。
2. $\nu = 3$，以及$\emptyset$是一道具有$\operatorname{def} = 1$的障碍。
3. $\nu = 3$：连接边和每个三角形的一条边。该图有一个完美匹配，因此 $\operatorname{def} = 0$ 和 $\emptyset$ 是一个障碍。
4. $\nu = 5$，以及$\{s, t\}$是一个障碍：$G - \{s, t\}$具有四个奇数成分$abc$、$def$、$hij$和$g$，所以$\operatorname{def} = 4 - 2 = 2$。
5. $\nu = 2$，且有两个顶点的边是一个屏障，具有$\operatorname{def} = 5 - 2 = 3$。

`Max`返回各屏障的尺寸，`Odd`给出$\nu = (n - \operatorname{odd} + \lvert S \rvert)/2$。`GallaiEdmonds`返回每种情况下的屏障$A$。
:::

::: solution exr:gmat-find-barrier
每条边$T$的端点是$b$或$d$，因此匹配至多包含两条边，而$\{ab, de\}$恰好有两条。所以$\nu(T) = 2$。集合$\{b, d\}$使五个孤立顶点$a$、$f$、$c$、$e$和$g$保持未配对，所以$\operatorname{def}_T(\{b, d\}) = 3 = 7 - 2 \cdot 2$。这是一个屏障。

在@fig:gmat-gallai-edmonds、$n = 11$和$\nu = 5$中，所以$\operatorname{def} = 1$。图是连通且奇数的，所以$\operatorname{def}(\emptyset) = 1$。去掉$a_1$后，图有奇数分量$d_1 d_2 d_3$和其他七个顶点，所以值为$2 - 1 = 1$。去掉$a_1$和$a_2$后，图有奇数分量$d_1 d_2 d_3$、$d_4$和$d_5$以及偶数分量$C$，所以值为$3 - 2 = 1$。
:::

::: solution exr:gmat-ge-path-star
对于$n$为偶数的情况，$P_n$存在完美匹配，因此$C$等于$P_n$。对于$n$为奇数的情况，对顶点$1, \dots, n$进行编号。图$P_n - v$存在完美匹配当且仅当$v$为奇数，因为此时两部分的顶点数均为偶数。所以$D$是奇数位置的集合，$A$是偶数位置的集合，而$C = \emptyset$。对于$K_{1,k}$中带有$k \ge 2$的情况，每一个最大匹配都包含一条边，并且遗漏除一个之外的所有叶节点。中心点始终被覆盖。因此$D$是叶节点的集合，$A$是中心点。
:::

::: solution exr:gmat-tree-unique
设$M$和$M'$是树的一个完美匹配。在$M \mathbin{\triangle} M'$中，每个顶点的度数为0或2，因此其边构成不相交的环。树中没有环，所以$M \mathbin{\triangle} M' = \emptyset$和$M = M'$。
:::

::: solution exr:gmat-petersen-minus
外环编号为$0, \dots, 4$，辐条编号为$i \,(i + 5)$，内环编号为$5\,7\,9\,6\,8\,5$。由@thm:match-petersen可知，$P$存在完美匹配，因此$\nu(P - v) \ge 4$；而$P - v$有9个顶点，所以$\nu(P - v) = 4$。

彼得森图的直径为2。它的自同构将每条边映射到另一条边，也将每一对距离为2的顶点映射到另一对距离为2的顶点。若$u$和$v$相邻，则取$P$的一个完美匹配，并取一个将其中一条边映射到$uv$的自同构。去掉$uv$后，剩余部分是$P - u - v$的一个完美匹配。对于$u = 0$和$v = 2$，匹配$\{1\,6, 3\,4, 5\,8, 7\,9\}$在$P - u - v$中是完美的。
:::

::: solution exr:gmat-edge-through
设 $G' = G - x - y$，且设 $S' \subseteq V(G')$。定义 $S = S' \cup \{x, y\}$。如同证明 @cor:gmat-petersen-again，$G - S$的每个奇数分量至少向 $S$发送3条边。$S$的顶点至多有 $3\lvert S \rvert$个边端点，而边 $xy$在 $S$内部使用了其中两个。因此 $3 \operatorname{odd}(G - S) \le 3\lvert S \rvert - 2$，且 $\operatorname{odd}(G - S) \le \lvert S \rvert - 1$。图 $G$的顶点数为偶数，所以 $\operatorname{odd}(G - S)$与 $\lvert S \rvert$具有相同的奇偶性，且 $\operatorname{odd}(G - S) \le \lvert S \rvert - 2$。由于 $G' - S' = G - S$，这即是 $\operatorname{odd}(G' - S') \le \lvert S' \rvert$。由 @thm:gmat-tutte知，$G'$有一个完美匹配，加上 $xy$后，它构成 $G$的一个完美匹配。
:::

::: solution exr:gmat-blossom-run
第一轮：根为1、2和3。顶点1扫描到2，另一棵树中2是偶数。切换得到$M = \{12, 45, 67, 89\}$。

第二轮：根是3，唯一自由顶点。它扫描2、4和7，它们变为奇数，而1、5和6变为偶数。顶点1仅扫描其配对顶点。顶点5扫描6，而6在自身树中为偶数。从5和6向上延伸的路径在3处相遇，因此以3为基点的花$3\,4\,5\,6\,7$被收缩，4和7变为偶数。顶点6仅扫描花内的顶点。顶点4扫描8，8变为奇数，9变为偶数。顶点7和9无新增内容，队列为空。

奇点给出$A = \{2, 8\}$和$\nu = 4$。图$G - A$有奇数连通分量$\{1\}$、$\{3, 4, 5, 6, 7\}$和$\{9\}$。因此$\operatorname{def}(A) = 3 - 2 = 1 = 9 - 2 \cdot 4$和@eq:gmat-tutte-berge成立。
:::

::: solution exr:gmat-cube-gallai
立方体$Q_3$是二部图，有两组各含4个顶点的部，且具有完美匹配。因此$\nu = 4$、$\beta = 4$由柯尼格定理可知，$\alpha = 8 - 4 = 4$和$\beta' = 8 - 4 = 4$。

彼得森图有一个完美匹配，所以$\nu = 5$和$\beta' = 5$。一个独立集在外部5圈上最多有2个顶点，在内部5圈上最多有2个顶点，且$\{0, 2, 8, 9\}$是独立集。所以$\alpha = 4$和$\beta = 10 - 4 = 6$。
:::

::: solution exr:gmat-factor-critical-condition
设$G$是因子临界图，$S$非空且$v \in S$。由@thm:gmat-tutte对$G - v$，得$\operatorname{odd}(G - S) = \operatorname{odd}((G - v) - (S - v)) \le \lvert S \rvert - 1$。反之，若该条件成立，设$v$为一个顶点。对于$S' \subseteq V(G - v)$，令$S = S' \cup \{v\}$。则$\operatorname{odd}((G - v) - S') = \operatorname{odd}(G - S) \le \lvert S' \rvert$，所以$G - v$存在完美匹配由@thm:gmat-tutte得出。
:::

::: solution exr:gmat-tutte-berge-from-tutte
由@prop:gmat-deficiency-parity，$d \equiv n \pmod 2$，可知$G'$的顶点数为偶数$n + d$。设$S' \subseteq V(G')$。若$S'$遗漏一个新顶点，则该顶点与其余所有顶点相邻，因此$G' - S'$是连通的或为空图。其顶点数的奇偶性为$n + d - \lvert S' \rvert$，即为$\lvert S' \rvert$的奇偶性。若为奇数，则$\lvert S' \rvert \ge 1$，且$\operatorname{odd}(G' - S') \le 1 \le \lvert S' \rvert$。否则$\operatorname{odd}(G' - S') = 0$。若$S'$包含所有新顶点，设$S = S' \cap V(G)$。则$G' - S' = G - S$，且由$d$的定义得$\operatorname{odd}(G - S) \le \lvert S \rvert + d = \lvert S' \rvert$。
:::

::: solution exr:gmat-factor-critical-ears
设$P$的端点为$x$和$y$，位于$H$中，其中$x = y$为闭耳，内顶点$p_1, \dots, p_{2k}$依$x$顺序排列。设$v$为$H \cup P$的一个顶点。若$v \in H$，则$H - v$的完美匹配由边$p_1 p_2, \dots, p_{2k-1} p_{2k}$构成。若$v = p_i$与$i$奇数，则取$p_1 p_2, \dots, p_{i-2} p_{i-1}$和$p_{i+1} p_{i+2}, \dots, p_{2k-2} p_{2k-1}$，边$p_{2k} y$，以及$H - y$的完美匹配。若$i$为偶数，则取$x p_1$、$p_2 p_3, \dots, p_{i-2} p_{i-1}$和$p_{i+1} p_{i+2}, \dots, p_{2k-1} p_{2k}$，以及$H - x$的完美匹配。
:::

::: solution exr:gmat-stability
如$a \notin D(G)$所示，$G$的每个最大匹配$M$都覆盖$a$。去掉它在$a$处的边后，$M$是$G - a$中具有$\nu(G) - 1$条边的匹配。若$G - a$中有具$\nu(G)$条边的匹配，它就会是$G$的一个遗漏$a$的最大匹配。所以$\nu(G - a) = \nu(G) - 1$。把这一论证用于一个遗漏$v \in D(G)$的匹配$M$，即得$v \in D(G - a)$。

现在设 $v \in D(G - a)$，取 $M'$、$b$ 和 $N$ 如提示所示。若 $b = v$，则结论成立。若 $M'$ 缺失 $b$，则 $M' + ab$ 是 $G$ 的一个最大匹配，且缺失 $v$。否则，$b$ 是路径 $Q$ 的终点，该路径在 $M' \mathbin{\triangle} N$ 中，起始于 $M'$ 的一条边。若 $Q$ 的边数为奇数，则 $N \mathbin{\triangle} Q$ 将是比 $N$ 更大的匹配。因此 $Q$ 为偶数，其另一端点 $z$ 被 $M'$ 所遗漏。若 $z = a$，则 $N \mathbin{\triangle} Q$ 将是 $G$ 的一个最大匹配，且缺失 $a$。所以 $Q$ 避开 $a$。若 $z \ne v$，则 $(M' \mathbin{\triangle} Q) + ab$ 是 $G$ 的一个最大匹配，且缺失 $v$。若 $z = v$，则 $N \mathbin{\triangle} Q$ 是一个。在所有情况下，$v \in D(G)$ 成立。

所以 $D(G - a) = D(G)$。$G - a$的一个顶点在 $A(G - a)$当且仅当它在 $D$外部且有一个邻接点在 $D$，因此 $A(G - a) = A(G) - a$，其余部分是 $C(G)$。
:::

::: solution exr:gmat-dulmage-mendelsohn
1. 由@thm:gmat-gallai-edmonds可知，$G[D]$的每个成分都是因子关键的。一个二部因子关键图是一个孤立顶点，因此$D$是独立的。
2. 内部$D$中不存在边，且没有边连接$D$与$C$。内部$C$中有一条边的一个端点在$C \cap X$。其余所有边的一个端点都在$A$。因此$A \cup (C \cap X)$是一个顶点覆盖。图$G[C]$有一个完美匹配，且每条边有一个端点在$X$，所以$\lvert C \cap X \rvert = \lvert C \rvert / 2$。由于$c(D) = \lvert D \rvert$，@thm:gmat-gallai-edmonds的第3部分给出$\nu = (\lvert A \rvert + \lvert C \rvert + \lvert A \rvert)/2 = \lvert A \rvert + \lvert C \cap X \rvert$。因此$\beta \le \nu$，且$\nu \le \beta$恒成立。
:::

::: solution exr:gmat-nested-blossoms
对收缩进行归纳。新的花是收缩图中的一个奇环$X_1, \dots, X_{2k+1}$，而每个$X_j$是$G$的一个顶点，或者由归纳假设，是诱导出一个因子临界子图的集合。设$x \in X_i$。沿环从$X_{i+1}$出发，将$X_{i+1}$与$X_{i+2}$配对，将$X_{i+3}$与$X_{i+4}$配对，依此类推（轮流配对）。对每一对，取一条$G$中的边，它对应环中的那条边（即给出这条环边的边）。每个满足$X_j$与$j \ne i$的项，都恰好与一条所选边相交于一个顶点$w_j$。对每个$X_j - w_j$添加一个完美匹配，对每个$j \ne i$也添加一个完美匹配，再对$X_i - x$添加一个完美匹配。所得结果是$x$删去后剩余并集的一个完美匹配。这与@thm:gmat-gallai-edmonds的第1部分一致，因为最终的花正是$G[D]$的连通分量。
:::

::: solution exr:gmat-tutte-matrix
写 $\det T = \sum_\sigma \operatorname{sgn}(\sigma) \prod_i T_{i \sigma(i)}$。一项只有当对每个$i$，$i\,\sigma(i)$都是边时才非零。设$\sigma$给出一个非零项，并且它有一个奇环。它没有不动点，因为$T_{ii} = 0$，所以它的奇环长度至少为3。设$\sigma'$反向绕行“包含奇环上最小顶点的那个奇环”。那么$\sigma'$具有相同的循环类型和符号，并且$\sigma'' = \sigma$。两者的乘积具有相同的变元，且环上的奇数个项都改变符号，因此这两项相互抵消。剩余的项来自$\sigma$中只含偶环的排列。每个偶数环的隔一条边给出一个完美匹配。因此，若$G$没有完美匹配，则$\det T = 0$。

反过来，设$M$是一个完美匹配，设$\sigma_M$交换$M$中每条边的两个端点。它的项是$\pm \prod_{e \in M} x_e^2$。具有这个单项式的排列会把$M$中的每条边$ij$用两次，分别对应$\sigma(i) = j$和$\sigma(j) = i$。所以$\sigma_M$是唯一的，且该单项式在$\det T$中的系数为$\pm 1$。
:::

::: solution exr:gmat-anderson
对$n$归纳。取$S = \emptyset$时，Tutte 条件使$n$为偶数，因此$\operatorname{odd}(G) = 0$，所以最大的$S$存在。若$G$有一个顶点，则$S \ne \emptyset$，因为$S = \emptyset$不含偶分量，不会留下任何顶点。由@prop:gmat-deficiency-parity的奇偶性可知，对一切$S'$都有$\operatorname{odd}(G - S') \equiv \lvert S' \rvert$。

如果$G - S$有一个偶分量$K$，取$v \in K$和$S' = S \cup \{v\}$。那么$K - v$是奇分量，且它有一个奇分量，所以$\operatorname{odd}(G - S') \ge \lvert S \rvert + 1 = \lvert S' \rvert$。由 Tutte 条件，这说明等号成立，于是$S$并不最大。

设$K$是一个奇分量，$v \in K$。如果$K - v$对某个$T$不满足 Tutte 条件，那么由奇偶性可知$\operatorname{odd}(K - v - T) \ge \lvert T \rvert + 2$。对于$S' = S \cup \{v\} \cup T$，有$\operatorname{odd}(G - S') \ge \lvert S \rvert - 1 + \lvert T \rvert + 2 = \lvert S' \rvert$，所以$S$又不最大。于是$K - v$满足 Tutte 条件，由归纳假设它有完美匹配。所以$K$是因子临界的。

设$H$是奇数分量与$S$之间的二分图：当$s$在$K$中有邻点时，$s$与$K$相邻。由有邻点$N \subseteq S$的分量组成的集合$\mathcal{K}$是$G - N$的奇数分量。所以$\lvert \mathcal{K} \rvert \le \operatorname{odd}(G - N) \le \lvert N \rvert$，由 Hall 定理可把全部分量匹配到$S$。两边各有$\lvert S \rvert$个元素，所以这是一个完美匹配。用一条端点$v_K \in K$在相应分量中的边，把每个$K$匹配到其在$S$中的顶点，并在每个$K - v_K$上加上一个完美匹配。
:::

::: solution exr:gmat-blocks
设$G$是因子临界图，设$B$是一个块，设$v \in B$。对于$G$的割点$c \ne v$（位于$B$中），设$G_c$由$c$连同被$c$从$B - c$分离出去的顶点组成。设$M_v$和$M_c$分别是$G - v$和$G - c$的完美匹配。$G_c - c$的顶点在$G_c$之外没有邻点。在$M_c$中，它们彼此匹配，所以$\lvert G_c \rvert$是奇数。若$M_v$把$c$匹配到$G_c$，则$G_c$会在自身内部匹配，且$\lvert G_c \rvert$是偶数。所以$M_v$把$B - v$的每个顶点匹配到$B$的一个顶点，并且它在$B$中的边构成$B - v$的一个完美匹配。因子临界图是连通的，如@sec:gmat-factor-critical所示。

反过来，设$G$连通，且每个块都是因子临界的。逐个添加块，每个新块$B$与之前各块的并集相交于唯一的一个割点$c$。由@thm:gmat-factor-critical-ears，$B$有一个以$P_0 = c$为起点的奇耳分解。它的耳是当前并集的耳或闭耳，所以$G$也有奇耳分解，因而是因子临界的。
:::
