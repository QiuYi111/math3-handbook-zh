---
title: 答案与解法
---

## 自我检测

::: answer chk:gmx-matrices
1. $\sum \lambda_i^2 = 8 = 2m$，所以 $m = 4$。$\sum \lambda_i^3 = 8 - 8 = 0$，因此没有三角形。
2. $L = nI - J$. 它把$\mathbf{1}$映射到$\mathbf{0}$，并把每个与$\mathbf{1}$正交的向量映射为自身的$n$倍。所以谱为$0$一次，$n$重数为$n - 1$。
3. 每条边及其两个端点是$K_2$，其特征值为$1$和$-1$。邻接矩阵是块对角矩阵，因此谱为$1, 1, -1, -1$。
:::

::: answer chk:gmx-matrix-tree
1. $\tau = (1 \cdot 1 \cdot 4)/4 = 1$.
2. 若$G$不连通，由@thm:laplacian-components知0是$L$至少二重的特征值。所以$\mu_2 = 0$，且乘积为0。
3. $L_5$是$4 \times 4$矩阵，对角线上为$2$，对角线上下的相邻位置为$-1$。沿第一行展开得到大小$1, 2, 3, 4$的行列式$2, 3, 4, 5$。所以$\tau(C_5) = 5$：可以删除五条边中的任意一条。
:::

::: answer chk:gmx-best
1. 从顶点$v \ne r$引出的弧构成唯一的有向生成树，所以$\tau_r = 1$；由@eq:gmx-best得$1 \cdot (0!)^n = 1$。该有向圈是唯一的欧拉回路。
2. 唯一的树状图是空集，且$\operatorname{ec} = 1 \cdot 1! = 1$：两个环的顺序互为循环移位。
3. 设$a, b$从1到2，$c, d$从2到1。收敛到1的树状图是$\{c\}$或$\{d\}$，所以$\tau_1 = 2$。每个出度都是2，所以$\operatorname{ec} = 2$。欧拉回路是$a, c, b, d$和$a, d, b, c$。
:::

::: answer chk:gmx-tutte-matrix
1. $\det T = \det T^{\mathsf T} = \det(-T) = (-1)^n \det T$. 对于奇数 $n$ 这给出 $\det T = -\det T$，因此 $\det T = 0$。
2. $P_4$的唯一完美匹配是$\{12, 34\}$。由@thm:gmx-tutte-matrix的证明可知，$\det T = (x_{12}x_{34})^2$。
3. $f(3) = f(2) + f(1) = 3$. 在带有$m = 2$和$n = 3$的@thm:gmx-kasteleyn中，因子是$1 + 4\cos^2(\pi/4) = 3$和$1 + 4\cos^2(\pi/2) = 1$，乘积为3。
:::

::: answer chk:gmx-eigenvalues
1. 恰好是没有任何边的图：如果 $m > 0$，那么 $\lambda_1 \ge 2m/n > 0$ 由 @thm:gmx-degree-bounds得出。
2. 由@thm:gmx-diameter可知，直径至多为2。彼得森图以及满足$p + q \ge 3$的$K_{p,q}$达到了这一上界。
3. 谱关于0不对称：它包含$2$但不包含$-2$。由@thm:gmx-bipartite-symmetric可知，$C_5$不是二部图。
:::

::: answer chk:gmx-bounds
1. 这个上界是$8 \cdot 3/(3 + 3) = 4$。$\{0, 1\}^3$中具有偶数个1的四个字是独立的，因此这个上界是精确的。
2. 威尔夫界给出$\chi \le 1 + \sqrt{pq}$，当$p$和$q$都很大时，该值远高于2。
3. 对于$K_n$，$\lambda_1 = n - 1$，且$\lambda_n = -1$。威尔夫界给出$1 + (n - 1) = n$，霍夫曼界给出$1 + (n - 1) = n$。所以两者都是精确的。
:::

::: answer chk:gmx-algebraic-connectivity
1. 谱是$0, 1, 1, 4$，所以$\mu_2 = 1$。去除中心可将星形图分开，所以$\kappa = 1$，且@thm:gmx-fiedler取等号。
2. 设$X$为前$n/2$个顶点。只有一条边离开$X$，所以$h(P_n) \le 1/(n/2) = 2/n$。@thm:gmx-cheeger的前半部分给出$\mu_2 \le 4/n$，而$\mu_2(P_n)$约为$\pi^2/n^2$，要小得多。
3. $K_n$没有分离集，而证明需要一个分离集。事实上$\mu_2(K_n) = n > n - 1 = \kappa(K_n)$。
:::

## 练习题

::: solution exr:gmx-star-spectrum
由@prop:gmx-spectra-examples以及$p = 1$和$q = 3$可知，谱为$\sqrt3, 0, 0, -\sqrt3$。对于拉普拉斯矩阵，在中心处为0、在叶节点上和为0的向量满足$L\mathbf{x} = \mathbf{x}$，因为每个叶节点的度为1，而中心处对应的和为0。这给出重数为2的特征值1。$L$的迹为6，所以最后一个特征值是$6 - 0 - 1 - 1 = 4$。
:::

::: solution exr:gmx-kite-trees
设缺失的边为$34$。度数为$3, 3, 2, 2$，且$L_4$的各行是$(3, -1, -1)$、$(-1, 3, -1)$和$(-1, -1, 2)$。其行列式为$3 \cdot 5 - 1 \cdot 3 - 1 \cdot 4 = 8$。由谱可知，$\tau = (2 \cdot 4 \cdot 4)/4 = 8$。
:::

::: solution exr:gmx-tutte-c4
矩阵的各行是$(0, x_{12}, 0, x_{14})$、$(-x_{12}, 0, x_{23}, 0)$、$(0, -x_{23}, 0, x_{34})$和$(-x_{14}, 0, -x_{34}, 0)$。它的行列式为
$$ (x_{12}x_{34} + x_{14}x_{23})^2 = x_{12}^2x_{34}^2 + 2x_{12}x_{23}x_{34}x_{14} + x_{14}^2x_{23}^2 . $$
匹配$\{12, 34\}$和$\{14, 23\}$给出第一项和最后一项。中间的项来自沿圈的两个排列，每个方向一个。
:::

::: solution exr:gmx-complete-bipartite-trees
设一侧$P$上有$p$个度数为$q$的顶点。设$\mathbf{x}$在另一侧$Q$上取0，且在$P$上的和为0。$P$中的顶点在$P$中没有邻点，而$Q$中的顶点看到的和为0。因此$L\mathbf{x} = q\mathbf{x}$，它位于维数为$p - 1$的空间中。同理，$p$的重数为$q - 1$。由$\mu_1 = 0$和迹$2pq$可知，最后一个特征值是$2pq - q(p - 1) - p(q - 1) = p + q$。由@thm:gmx-laplacian-eigenvalues-trees可知，$\tau = q^{p-1}p^{q-1}(p + q)/(p + q)$。
:::

::: solution exr:gmx-star-lambda
星形图是$K_{1,n-1}$，所以由@prop:gmx-spectra-examples得$\lambda_1 = \sqrt{n - 1}$。对于图$G$，设$v$的度数为$\Delta$，并设$\mathbf{x}$在$v$处取$\sqrt\Delta$，在$v$的邻点处取1，其余处为0。与$v$相连的边给出$\mathbf{x}^{\mathsf T}A\mathbf{x} \ge 2\Delta\sqrt\Delta$，其他边增加非负项。由于$\mathbf{x}^{\mathsf T}\mathbf{x} = 2\Delta$，@thm:rayleigh给出$\lambda_1 \ge R(\mathbf{x}) \ge \sqrt\Delta$。
:::

::: solution exr:gmx-petersen-trees
图是3-正则的，所以$\mu_i = 3 - \lambda_i$：$0$一次，$2$五次，$5$四次。然后$\tau = 2^5 \cdot 5^4/10 = 2000$。
:::

::: solution exr:gmx-cube-ratio
$Q_d$有$n = 2^d$、$k = d$和$\lambda_n = -d$，所以上界为$2^d d/(2d) = 2^{d-1}$。具有偶数个1的字构成这个大小的独立集，因为相邻字只在一处不同。霍夫曼界给出$1 - d/(-d) = 2$，是精确的。
:::

::: solution exr:gmx-complement-laplacian
补图有$A(\bar G) = J - I - A$和$D(\bar G) = (n - 1)I - D$，所以$L(\bar G) = nI - J - L$。取$L$的一组正交归一的特征向量基，满足$\mathbf{q}_1 = \mathbf{1}/\sqrt n$。对于$i \ge 2$，有$J\mathbf{q}_i = \mathbf{0}$和$L(\bar G)\mathbf{q}_i = (n - \mu_i)\mathbf{q}_i$，且$L(\bar G)\mathbf{1} = \mathbf{0}$。现在$K_n - e$是去掉一条边并含有$n - 2$个孤立顶点的图。该图的拉普拉斯谱是$0$，其重数为$n - 1$，且$2$。所以$K_n - e$有$0$，$n$的重数为$n - 2$，以及$n - 2$，且$\tau = n^{n-2}(n - 2)/n$。
:::

::: solution exr:gmx-lagrange
$MM^{\mathsf T}$的各行是$(\sum a_i^2, \sum a_ib_i)$和$(\sum a_ib_i, \sum b_i^2)$，所以它的行列式等于左边。对于$S = \{i, j\}$，有$i < j$，且$\det M_S = a_ib_j - a_jb_i$和$N^S = M_S^{\mathsf T}$。所以@eq:gmx-cauchy-binet的每一项都是$(a_ib_j - a_jb_i)^2$。右边至少为0，这就是柯西-施瓦茨不等式$(\sum a_ib_i)^2 \le \sum a_i^2 \sum b_i^2$。
:::

::: solution exr:gmx-complete-digraph-circuits
每个顶点的出度为$n - 1$，这给出因子$((n - 2)!)^n$。$K_n$的每个生成树都恰好有一个把边指向$r$的方向，所以收敛到$r$的有向树对应于$K_n$的生成树，且由凯莱公式有$\tau_r = n^{n-2}$。因此$\operatorname{ec}(K_3^{*}) = 3$和$\operatorname{ec}(K_4^{*}) = 16 \cdot 2^4 = 256$。
:::

::: solution exr:gmx-find-matching
“是”的回答总是正确的，所以当前图始终有完美匹配。设$e$是最终仍保留的边。当测试$e$时，去掉$e$的图没有完美匹配，而最终图去掉$e$后更小，所以它也没有完美匹配。因此，最终图的每条边都属于它的每个完美匹配，最终图本身就是一个完美匹配。从测试$G$开始，共有$m + 1$次测试，每次出错概率至多为$n/q$，所以并集界给出约$mn/q$。
:::

::: solution exr:gmx-odd-cycle-bounds
由@prop:gmx-spectra-examples可知，$\lambda_1 = 2$和$\lambda_n = 2\cos(\pi(n - 1)/n) = -2\cos(\pi/n)$。霍夫曼界是$1 + 1/\cos(\pi/n)$，大于2，所以$\chi \ge 3$，这是精确的。比值界是$n\cos(\pi/n)/(1 + \cos(\pi/n))$，小于$n/2$。因为$n$是奇数且$\alpha$是整数，所以$\alpha \le (n - 1)/2$，这也是精确的。
:::

::: solution exr:gmx-three-eigenvalues
1. 由@thm:gmx-diameter可知直径至多为1，因此任意两个顶点都相邻。
2. 设$p(x) = (x - \theta)(x - \eta)$。这里$\lambda_1 = k$，特征向量为$\mathbf{1}$，且由@prop:gmx-perron-graph可知它是单重特征值。所以与$\mathbf{1}$正交的特征向量有特征值$\theta$或$\eta$，而$p(A)$把它们映到$\mathbf{0}$。还有$p(A)\mathbf{1} = p(k)\mathbf{1}$。矩阵$\frac{p(k)}{n}J$在这个基上做同样的事，所以两个矩阵相等。对于不相邻的两个顶点$u \ne v$，条目$(u, v)$给出$(A^2)_{uv} = p(k)/n > 0$，所以$u$和$v$有公共邻点。该图不是完全图，因为$K_n$有两个不同的特征值。所以它的直径是2。
:::

::: solution exr:gmx-kirchhoff
1. 设$z$为合并后的顶点。其他顶点保持原来的度数，因为它们到$u$和$v$的边变成了到$z$的边，而它们之间的边不变。所以，去掉$z$的行和列后$G_{uv}$的拉普拉斯矩阵，等于去掉$u$和$v$的行和列后$G$的拉普拉斯矩阵。由多重图的@thm:gmx-matrix-tree可知，它的行列式是$\tau(G_{uv})$。
2. $\tau(C_4) = 4$，而合并两个相邻顶点得到一个三角形，其中$\tau = 3$。该电路是一个电阻与三个串联电阻并联，且$1 \cdot 3/(1 + 3) = 3/4$。
:::

::: solution exr:gmx-kasteleyn-8
对$j, k = 1, \dots, 4$做双重循环，把`float64`中的因式相乘，得到一个与$12988816$相差不超过$10^{-6}$的数。
:::

::: solution exr:gmx-schwartz-degrees
对$m$作归纳。把$p = \sum_{i=0}^{t} x_1^i q_i$写成$q_t \ne 0$和$t \le d_1$。多项式$q_t$在$x_i$中的次数至多为$d_i$，对$i \ge 2$成立，所以它为零的概率至多为$\sum_{i \ge 2} d_i/|S_i|$。否则$p(x_1, s_2, \dots, s_m)$在$x_1$中的次数为$t \le d_1$，它为零的概率至多为$d_1/|S_1|$。
:::

::: solution exr:gmx-wilf-equality
完全图和奇圈达到这个界。反过来，先设$H$是真诱导子图。取$H$对应于$\lambda_1(H)$的单位特征向量，其分量非负，这由@eq:gmx-perron-chain保证，并用零把它扩充到$\mathbf{z}$。于是$R_A(\mathbf{z}) = \lambda_1(H)$。如果$\lambda_1(H) = \lambda_1(G)$，那么$\mathbf{z}$是$G$对应于$\lambda_1$的特征向量，且有一个零分量，这与@prop:gmx-perron-graph矛盾。因此$\lambda_1(H) < \lambda_1(G)$。

现在设$\chi(G) = 1 + \lambda_1(G)$。由@thm:vcol-szekeres-wilf可知，存在一个诱导子图$H$，满足$\chi(G) \le 1 + \delta(H)$。所以$\delta(H) \ge \lambda_1(G) \ge \lambda_1(H) \ge \bar d(H) \ge \delta(H)$，且所有不等式都取等号。于是$H = G$，且$G$是度数为$\lambda_1$的正则图，具有$\chi = \Delta + 1$。由 Brooks 定理（@thm:vcol-brooks）可知，$G$是完全图或奇圈。
:::

::: solution exr:gmx-fiedler-paper
1. 加入边$ij$会使@eq:gmx-fiedler-min的分子对每个$\mathbf{x}$都增加$(x_i - x_j)^2 \ge 0$。所以最小值不会减小。
2. 设$v$的度数为$\delta$，并设$\mathbf{x} = \mathbf{e}_v - \frac1n\mathbf{1}$。则$\sum_i x_i = 0$，且由于$L\mathbf{1} = \mathbf{0}$，有$\mathbf{x}^{\mathsf T}L\mathbf{x} = \mathbf{e}_v^{\mathsf T}L\mathbf{e}_v = \delta$。还有$\mathbf{x}^{\mathsf T}\mathbf{x} = 1 - \frac1n$。所以$\mu_2 \le \delta n/(n - 1)$。
3. $\delta \le n - 1$，所以$\mu_2 \le n$。取等号需要$\delta = n - 1$，所以$G = K_n$，且$\mu_2(K_n) = n$。
:::
