---
title: 练习
---

::: exercise exr:gmx-star-spectrum {level=1 compute=true}
手工求出星图$K_{1,3}$的谱和拉普拉斯谱。在`examples/D3/spectral`中用`Eigenvalues`检验两者。
:::

::: exercise exr:gmx-kite-trees {level=1 compute=true}
设$G$是$K_4$去掉一条边。用$\det L_v$求$\tau(G)$，再由拉普拉斯谱$0, 2, 4, 4$求一次。用`TreeCount`检验这个数。
:::

::: exercise exr:gmx-tutte-c4 {level=1}
写出圈$1, 2, 3, 4$的 Tutte 矩阵，并计算其行列式。哪些单项式对应两个完美匹配？
:::

::: exercise exr:gmx-complete-bipartite-trees {level=2}
证明$K_{p,q}$的拉普拉斯谱为$0$，$q$的重数为$p - 1$，$p$的重数为$q - 1$，且$p + q$。推导$\tau(K_{p,q}) = p^{q-1}q^{p-1}$。
:::

::: exercise exr:gmx-star-lambda {level=2}
证明$\lambda_1(K_{1,n-1}) = \sqrt{n - 1}$。然后证明：对每个图$G$，在@thm:rayleigh中取测试向量，可得$\lambda_1(G) \ge \sqrt{\Delta(G)}$。
:::

::: exercise exr:gmx-petersen-trees {level=2 compute=true}
由彼得森图的谱求其拉普拉斯谱，并证明它有 2000 棵生成树。用`TreeCount`检验这个数。
:::

::: exercise exr:gmx-cube-ratio {level=2}
用@thm:gmx-ratio-bound证明$\alpha(Q_d) \le 2^{d-1}$，并找出一个达到该大小的独立集。@thm:gmx-hoffman对$Q_d$给出什么结果？
:::

::: exercise exr:gmx-complement-laplacian {level=2}
证明$L(\bar G) = nI - J - L(G)$，并说明$\bar G$的拉普拉斯特征值为$0$和$n - \mu_i$对$i = 2, \dots, n$成立。利用这一点证明$\tau(K_n - e) = (n - 2)n^{n-3}$。
:::

::: exercise exr:gmx-lagrange {level=3}
将@thm:gmx-cauchy-binet应用于$2 \times m$矩阵$M$，其行为$(a_1, \dots, a_m)$和$(b_1, \dots, b_m)$，并取$N = M^{\mathsf T}$。推导拉格朗日恒等式
$$ \Big( \sum_i a_i^2 \Big) \Big( \sum_i b_i^2 \Big) - \Big( \sum_i a_ib_i \Big)^2 = \sum_{i < j} (a_ib_j - a_jb_i)^2 , $$
并推导出柯西-施瓦茨不等式。
:::

::: exercise exr:gmx-complete-digraph-circuits {level=3 compute=true}
设$K_n^{*}$为有$n$个顶点的有向图，其中每两个顶点之间均有两条弧。证明$\operatorname{ec}(K_n^{*}) = n^{n-2}\big((n-2)!\big)^n$。用`EulerCircuits`检验$n = 3$和$n = 4$的情况。
:::

::: exercise exr:gmx-find-matching {level=3}
用@alg:gmx-tutte-test找到一个完美匹配：每条边只考察一次，若去掉该边后图仍能通过测试，就删除这条边。证明：当所有测试都正确时，剩下的边构成一个完美匹配。用$mn/q$给出错误概率的上界。
:::

::: exercise exr:gmx-odd-cycle-bounds {level=3}
设$n$为奇数。计算$C_n$的霍夫曼界和比值界，并与$\chi(C_n) = 3$和$\alpha(C_n) = (n - 1)/2$比较。
:::

::: exercise exr:gmx-three-eigenvalues {level=3}
1. 证明：恰有两个不同特征值的连通图是完全图。
2. 设$G$是连通的且为$k$-正则图，恰好有三个不同的特征值$k$、$\theta$和$\eta$。证明$(A - \theta I)(A - \eta I) = \frac{(k - \theta)(k - \eta)}{n} J$，并推出$G$的直径为2。
:::

::: exercise exr:gmx-kirchhoff {level=4}
设$u$和$v$为连通图$G$的两个顶点，设$G_{uv}$是将$u$和$v$合并为一个顶点（合并过程中删除它们之间的边）所得到的多重图。

1. 证明：删去$G$中$u$和$v$所在的行和列后，所得矩阵$L$的行列式为$\tau(G_{uv})$。
2. 若每条边都是1欧姆的电阻，基尔霍夫定律@kirchhoff1847给出$u$与$v$之间的电阻$\tau(G_{uv})/\tau(G)$。用串联和并联电阻的规则检验$C_4$中两个相邻顶点的情况。
:::

::: exercise exr:gmx-kasteleyn-8 {level=4 compute=true}
用简短程序计算@thm:gmx-kasteleyn在$8 \times 8$棋盘上的乘积，并说明结果为 12,988,816。卡斯泰莱恩的论文@kasteleyn1961最先完成了这一计数。
:::

::: exercise exr:gmx-schwartz-degrees {level=4}
设$p$是关于变量$x_i$的次数不超过$d_i$的非零多项式，并独立地从有限集$S_i$中均匀选取每个$s_i$。改写@thm:gmx-schwartz-zippel的证明以证明$\Pr[p(s_1, \dots, s_m) = 0] \le \sum_i d_i/|S_i|$。施瓦茨证明了这类界 [@schwartz1980]。
:::

::: exercise exr:gmx-wilf-equality {level=4}
设$G$连通。证明$\chi(G) = 1 + \lambda_1(G)$当且仅当$G$是完全图或奇环 [@wilf1967]。先证明$G$的真诱导子图$H$具有$\lambda_1(H) < \lambda_1(G)$，且@prop:gmx-perron-graph成立。
:::

::: exercise exr:gmx-fiedler-paper {level=4}
这些事实见费德勒的论文@fiedler1973。

1. 证明向$G$添加一条边不会使$\mu_2$减小。
2. 证明$\mu_2 \le \frac{n}{n-1}\,\delta(G)$，所用的测试向量取在@eq:gmx-fiedler-min中。
3. 推出$\mu_2 \le n$，等号仅当$K_n$时成立。
:::
