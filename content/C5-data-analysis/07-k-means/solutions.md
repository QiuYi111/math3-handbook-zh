---
title: 答案与解法
---

## 自我检测

::: answer chk:kmc-opening
1. $S(4, 2) = 7$. 划分为$\{a\}, \{b, c, d\}$；$\{b\}, \{a, c, d\}$；$\{c\}, \{a, b, d\}$；$\{d\}, \{a, b, c\}$；$\{a, b\}, \{c, d\}$；$\{a, c\}, \{b, d\}$；以及$\{a, d\}, \{b, c\}$。
2. 是的。两者都将前两个点归为一组，接下来的两个点归为一组，最后一个点单独成组。只是群组的名称不同。
3. 最佳匹配把大簇分给阿德利企鹅，把另一个簇分给帝企鹅。68只帽带企鹅没有自己的簇，所以有68只企鹅被分错了。
:::

::: answer chk:kmc-problem
1. $\{0, 1\}$的均值是$\frac12$，所以$W = \frac14 + \frac14 = \frac12$，且$\{5\}$再加上0。由@eq:kmc-pairs可知，$\{0, 1\}$中每一对有序点的平方距离分别为1和1，所以$W = \frac{1}{2 \cdot 2} \cdot 2 = \frac12$。
2. 平移$v$使每个均值平移$v$，所以每个差$x_i - \bar x_C$不变。乘以因子$a$使每个均值乘以$a$，所以每个差乘以$a$，每个平方范数乘以$a^2$。
3. $m_1$与$m_2$的垂直平分线是直线$x = 1$。所以$V_1$是半平面$x \le 1$，$V_2$是半平面$x \ge 1$。点$(1, 5)$位于两个胞腔内，Voronoi 划分把它归入$C_1$，即指数最小的簇。
:::

::: answer chk:kmc-lloyd
1. 分配步骤得到$\{0\}$和$\{1, 4, 6\}$，因为4和6离1比离0更近。更新步骤把中心移到0和$\frac{11}{3}$。然后$W = 0 + \frac{64 + 1 + 49}{9} = \frac{114}{9}$。
2. 没有这条规则，到两个中心距离相等的点可以不带来任何改善就改变标签。这样$W$保持不变而标签改变，某个划分可能再次出现，于是"没有划分出现两次"的证明就会失效。
3. 不会。空簇的中心对$\varphi$没有贡献，所以它在$M$附近朝每个方向稍微移动，$\varphi$都不变。因此对某些接近$M$的$M' \ne M$，有$\varphi(M') = \varphi(M)$。
:::

::: answer chk:kmc-plusplus
1. 到最近中心的平方距离分别是：点1为1，点4为16，点9为1，和为18。所以概率依次为$\frac{1}{18}$、$\frac{16}{18}$和$\frac{1}{18}$。中心0和10的概率为0。
2. 这些种子给出 Lloyd 算法的第一个划分，成本就是种子的成本$\varphi$。由@thm:kmc-lloyd-terminates的第1部分可知，此后成本不会再升高，所以最终成本的期望也至多为$8 (\ln k + 2) W_k$。
3. 划分$\{0, \dots, 0, 1, \dots, 1\}, \{L\}$有$W = 2m \cdot \frac14 = \frac{m}{2}$。只要把点$L$和其他点放在一起，当$L$很大时，任何这样的划分成本都大于$\frac{m}{2}$。所以$W_2 = \frac{m}{2}$。从$2m + 1$个点中均匀地取两个种子，两个都避开$L$的概率是$\frac{2m}{2m + 1} \cdot \frac{2m - 1}{2m} = \frac{2m - 1}{2m + 1}$。这时两个种子都在$[0, 1]$内，而单独成簇的点$L$至少要花$(L - 1)^2$。所以与$W_2$的比值至少为$2 (L - 1)^2 / m$，并且会无限增大。
:::

::: answer chk:kmc-hierarchical
1. 单链接在高度1处连接0和1，然后在高度2处连接$\{0, 1\}$和3，再在高度4处连接点7。完全链接在高度1处连接0和1。然后$d(\{0, 1\}, 3) = 3$，且$d(3, 7) = 4$，所以它在高度3处连接$\{0, 1\}$和3，再在高度$\max(7, 6, 4) = 7$处连接点7。
2. 由@prop:kmc-ward可知，差异为$\frac{2 \cdot 3}{5} \cdot 25 = 30$。
3. 最后一次合并的高度最大，并且由@thm:kmc-single-mst可知，它等于最小生成树中最长边的长度。
:::

::: answer chk:kmc-validity
1. $s = \frac{3 - 2}{3} = \frac13$.
2. 一个划分的每个簇与另一个划分的每个簇都恰好交于一点，所以$I = 0$。两个划分各有两个含两点的簇，所以$R = K = 2$。由于$\binom{4}{2} = 6$，期望值为$E = \frac{4}{6} = \frac23$。所以$\operatorname{ARI} = \frac{0 - 2/3}{2 - 2/3} = -\frac12$。
3. $W_k$取决于点的个数$n$、数据的范围和维数，而对于没有簇结构的数据，没有简单的公式能给出它的值。由均匀分布的点组成的参考集，具有相同的$n$和相同的边界盒，因而也有同样的这些性质，所以它的$\log W_k$是比较的合适取值。
:::

::: answer chk:kmc-limits
1. 把所有距离乘以$\alpha > 0$，不改变它们的大小顺序。单链接法只看边的顺序，所以它按相同的顺序做同样的合并，停在$k$个簇时得到相同的划分。
2. 不会。对于最优划分，@prop:kmc-voronoi的第2部分指出，每个簇都位于它自己均值的 Voronoi 胞腔内（允许边界上的并列）。这些胞腔是凸的，所以簇的凸包也在其胞腔内。两个胞腔只在平分线上相交，所以两个凸包最多在那里接触，不会重叠。Lloyd 算法每一步停止时也一样。
3. 由于$n \ge 2$，对每个从1到$n$的$j$，都存在含$j$个簇的划分。函数若固定$k$，就只能给出簇数不超过$k$的划分，或恰好含$k$个簇的划分。所以当$k < n$时，它漏掉了分成$n$个单点的划分；当$k > 1$时，它漏掉了只有一个簇的划分。
:::

## 练习题

::: solution exr:kmc-lloyd-hand
第一步分配把$C$和$A$放在一起，因为$\lVert C - A \rVert = 2 < \sqrt 8$，而把$D$、$E$和$F$与$B$放在一起。更新步骤得到簇$\{A, C\}$和$\{B, D, E, F\}$，均值分别为$(0, 1)$和$(5.5, 1)$，以及$W = 2 + 23 = 25$。

下一步分配移动$B$，它到$(0, 1)$的平方距离是5，到$(5.5, 1)$的平方距离是13.25。更新步骤得到$\{A, B, C\}$和$\{D, E, F\}$，均值分别为$(\frac23, \frac23)$和$(\frac{20}{3}, \frac43)$，以及$W = \frac{16}{3} + \frac{16}{3} = \frac{32}{3}$。第三次分配没有改变任何标签，所以算法在两步更新后停止。
:::

::: solution exr:kmc-wcss-hand
簇$\{1, 2, 3\}$的均值是2，且$W = 2$。簇$\{7, 8\}$有$W = \frac12$，簇$\{12\}$有$W = 0$。所以第一个划分有$W = 2.5$。簇$\{7, 8, 12\}$的均值是9，且$W = 4 + 1 + 9 = 14$，所以第二个划分有$W = 16$。由@eq:kmc-pairs可知，$\{7, 8, 12\}$中各对点的平方距离1、25和16给出$W = \frac{2 \cdot 42}{2 \cdot 3} = 14$。
:::

::: solution exr:kmc-silhouette-hand
对点3，$a = \frac{2 + 1}{2} = 1.5$且$b = \frac{4 + 5}{2} = 4.5$，所以$s = \frac{3}{4.5} = \frac23$。对点7，$a = 1$且$b = \frac{6 + 5 + 4}{3} = 5$，所以$s = \frac45$。
:::

::: solution exr:kmc-mean-gradient
每一项$\lVert y_i - c \rVert^2 = (y_i - c)^{\mathsf T} (y_i - c)$关于$c$的梯度是$2 (c - y_i)$。所以$\nabla f(c) = 2 \sum_i (c - y_i) = 2 m (c - \bar y)$，Hessian 矩阵是$2 m I$。Hessian 矩阵正定，所以$f$是严格凸的，它唯一的临界点$c = \bar y$就是它唯一的极小点。由于$f$是二次多项式，在$\bar y$处的泰勒展开是精确的：$f(c) = f(\bar y) + 0 + \frac12 (c - \bar y)^{\mathsf T} (2 m I) (c - \bar y) = f(\bar y) + m \lVert c - \bar y \rVert^2$。这正是@eq:kmc-mean。
:::

::: solution exr:kmc-move-point
1. 设$A' = A \setminus \{x\}$，均值为$\bar a'$。则$\bar a' - x = \frac{a \bar a - x}{a - 1} - x = \frac{a}{a - 1} (\bar a - x)$。由@prop:kmc-ward，取$A'$和$\{x\}$，有
$$ W(A) - W(A') = \frac{a - 1}{a} \lVert \bar a' - x \rVert^2 = \frac{a}{a - 1} \lVert x - \bar a \rVert^2 . $$
由@prop:kmc-ward，取$B$和$\{x\}$，得$W(B \cup \{x\}) - W(B) = \frac{b}{b + 1} \lVert x - \bar b \rVert^2$。$W$的变化量等于第二个值减去第一个值。
2. 这一移动使$A'$保持非空，所以新划分的簇数不变。在最优划分中，变化量至少为0，所以
$$ \lVert x - \bar b \rVert^2 \ge \frac{b}{b + 1} \lVert x - \bar b \rVert^2 \ge \frac{a}{a - 1} \lVert x - \bar a \rVert^2 > \lVert x - \bar a \rVert^2 $$
当$x \ne \bar a$时。因此该点到自己的均值严格比到任何其他均值更近。
:::

::: solution exr:kmc-ward-pairs
由@eq:kmc-pairs，$2 (a + b) W(A \cup B)$是$A \cup B$中所有有序点对的平方距离之和。在$A$内的点对贡献$2 a W(A)$，在$B$内的点对贡献$2 b W(B)$，不同簇之间的点对贡献$P = \sum_{i \in A} \sum_{l \in B} \lVert x_i - x_l \rVert^2$的两倍。固定$l \in B$，取$c = x_l$，由@eq:kmc-mean得$\sum_{i \in A} \lVert x_i - x_l \rVert^2 = W(A) + a \lVert \bar a - x_l \rVert^2$。对$l$求和，再对$B$中的点用$c = \bar a$的@eq:kmc-mean：
$$ P = b W(A) + a \bigl( W(B) + b \lVert \bar b - \bar a \rVert^2 \bigr) . $$
所以 $(a + b) W(A \cup B) = a W(A) + b W(B) + P = (a + b) \bigl( W(A) + W(B) \bigr) + a b \lVert \bar a - \bar b \rVert^2$。除以 $a + b$。
:::

::: solution exr:kmc-ari-self
当$\mathcal{V} = \mathcal{U}$时，列联表是对角阵，所以$I = R = K$。这时分子$R - E$等于分母$\frac12 (R + R) - E$，于是$\operatorname{ARI} = 1$；分母为0时按约定也成立。

反向推导时，写出$N = \binom{n}{2}$。由于$R, K \le N$，我们有$\frac12 (R + K) \ge \sqrt{R K} \ge R K / N = E$。等号成立需要$R = K$和$R \in \{0, N\}$，因此分母为0仅当两个划分都是单点或都是单一簇。在这些情况下$\mathcal{U} = \mathcal{V}$。否则$\operatorname{ARI} = 1$意味着$I = \frac12 (R + K)$。结合$I \le R$和$I \le K$，得到$I = R = K$。现在$\binom{x + y}{2} = \binom{x}{2} + \binom{y}{2} + x y$，所以$\sum_b \binom{n_{ab}}{2} \le \binom{u_a}{2}$，且等号成立仅当其中一个$n_{ab}$是$u_a$。因此$I = R$意味着每个$U_a$位于一个$V_b$内部，而$I = K$意味着每个$V_b$位于一个$U_a$内部。故得$\mathcal{U} = \mathcal{V}$。
:::

::: solution exr:kmc-lloyd-ties
1. 成本$W(\mathcal{C}^t)$仅取决于划分，且随着标签改变而严格下降。因此，没有任何划分会重复出现，步骤数最多等于将元素划分为至多$k$个非空簇的划分数，即$\sum_{j=1}^{k} S(n, j)$。
2. 点 0 更靠近点 1，点 3 是中心点 3，点 2 到两个中心点的距离都是 1。因此它保持标签不变，分区 $\{0, 2\}, \{3\}$的均值仍然是 1 和 3。现在处理 $\varphi(1, 3) = 1 + 1 + 0 = 2$，接着处理 $0 < \varepsilon < 1$
$$ \varphi(1, 3 - \varepsilon) = 1 + (1 - \varepsilon)^2 + \varepsilon^2 = 2 - 2 \varepsilon + 2 \varepsilon^2 < 2 . $$
点2有两个最近的中心，因此第3部分的假设不成立。
3. 由1和$3 - \varepsilon$可知，点2归入第二个中心。均值变为0和2.5，下一个赋值步骤不改变任何标签。算法在$\{0\}, \{2, 3\}$处停止，得到$W = \frac12$，即最优解$W_2$。
:::

::: solution exr:kmc-first-centre-median
1. 由三角不等式 $\lVert x_i - x_a \rVert \le \lVert x_i - c^* \rVert + \lVert c^* - x_a \rVert$。对 $a \in A$ 平均，对 $i \in A$ 求和：
$$ \frac{1}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert \le \sum_{i \in A} \lVert x_i - c^* \rVert + \sum_{a \in A} \lVert c^* - x_a \rVert = 2 \sum_{i \in A} \lVert x_i - c^* \rVert . $$
2. 当$k = 1$时，种子等概率地选出一个点。对所有点的集合应用@lem:kmc-first-centre，得$E \, \varphi(M) = 2 W(\{1, \dots, n\}) = 2 W_1$。首次分配步骤将所有点放入同一个簇中，更新步骤将中心移到均值处，此时成本为$W_1$。
:::

::: solution exr:kmc-single-spacing
设$e_1, \dots, e_{n-1}$为最小生成树$F_{n-1}$的边，按@thm:kmc-single-mst的证明中那样按升序排列。设$\Gamma$为$F_{n-k} = \{e_1, \dots, e_{n-k}\}$的连通分量，即单链接的$k$个簇。该证明表明，$e_{n-k+1}$是两个$F_{n-k}$连通分量之间的最短边。因此，$\Gamma$的间距等于$e_{n-k+1}$的长度，即$F_{n-1}$中第$(k - 1)$长的边。

设$\Gamma' \ne \Gamma$是另一个划分为$k$个非空簇的划分。若$\Gamma$的每个簇都包含在$\Gamma'$的某个簇中，则$\Gamma$会细化$\Gamma'$，且簇数相同时$\Gamma = \Gamma'$。因此，$\Gamma$的某个簇与$\Gamma'$的两个簇相交。该簇是一棵树，其边来自$F_{n-k}$，其中一条边连接$\Gamma'$的两个簇。这条边比$e_{n-k+1}$短，因此$\Gamma'$的间距小于$\Gamma$的间距。Kleinberg 和 Tardos 使用了这一论证[@kleinberg2006]。
:::

::: solution exr:kmc-lance-williams
1. 写出$s = d(A, C)$和$t = d(B, C)$。完全连接法：$A \cup B$与$C$之间的配对，就是$A$与$C$之间的配对加上$B$与$C$之间的配对，因此$d(A \cup B, C) = \max(s, t) = \frac12 s + \frac12 t + \frac12 \lvert s - t \rvert$。平均连接法：$A \cup B$与$C$之间各对的距离之和是$a c \, s + b c \, t$，共有$(a + b) c$对，所以$d(A \cup B, C) = \frac{a s + b t}{a + b}$。
2. 设$m$为$A \cup B$的平均值。@thm:kmc-lance-williams的证明给出
$$ \lVert m - \bar c \rVert^2 = \frac{a}{a + b} \lVert \bar a - \bar c \rVert^2 + \frac{b}{a + b} \lVert \bar b - \bar c \rVert^2 - \frac{ab}{(a + b)^2} \lVert \bar a - \bar b \rVert^2 , $$
这就是取给定系数时的@eq:kmc-lance-williams。
3. 三对的距离都是$d = 1$，因此第一次合并发生在高度1，比如合并$A$和$B$。根据第2部分，$A \cup B$与$C$的不相似度为$\frac12 + \frac12 - \frac14 = \frac34$，即该三角形的高（平方后）。因此第二次合并低于第一次，这些高度无法画成高度递增的树。
:::

::: solution exr:kmc-plusplus
记$W(U) = \sum_{A \subseteq U} W(A)$为未覆盖簇上的和，记$\varphi = \varphi_C(M) + \varphi_U(M)$，并记$\varphi_A = \varphi_A(M)$。由于增加中心从不使成本上升，以下所有成本都不超过它们在$M$时的值。

当$t = 0$时，结论为$\varphi \le \varphi_C + 8 W(U) + \varphi_U$，它成立。当$t = u = 1$时，新中心落在未覆盖簇中的概率为$\varphi_U / \varphi$，此时由@lem:kmc-uncovered-cluster可得期望成本至多为$\varphi_C + 8 W(U)$。否则成本至多为$\varphi$。因此期望成本至多为$\varphi_C + 8 W(U) + \frac{\varphi_C}{\varphi} \varphi \le 2 \bigl( \varphi_C + 8 W(U) \bigr)$，且$1 + H_1 = 2$。

对于这一步，假设结论对$(t - 1, u)$和$(t - 1, u - 1)$成立。第一个新中心落在$C$中的概率为$\varphi_C / \varphi$。此时$u$不变，由对$(t - 1, u)$的结论可得成本至多为$\bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t + 1}{u} \varphi_U$。第一个新中心落在未覆盖簇$A$中的概率为$\varphi_A / \varphi$。此时$A$被覆盖，由@lem:kmc-uncovered-cluster可知其期望新成本至多为$8 W(A)$，且未覆盖点的成本至多为$\varphi_U - \varphi_A$。由对$(t - 1, u - 1)$的结论可得成本至多为$\bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t}{u - 1} (\varphi_U - \varphi_A)$。由幂平均不等式，$\sum_A \varphi_A^2 \ge \varphi_U^2 / u$，所以
$$ \sum_{A} \frac{\varphi_A}{\varphi} (\varphi_U - \varphi_A) \le \frac{\varphi_U^2}{\varphi} \cdot \frac{u - 1}{u} . $$
将两种情况相加。由$\varphi_C + \varphi_U = \varphi$，结果至多为
$$ \bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t}{u} \varphi_U + \frac{\varphi_C \, \varphi_U}{u \, \varphi} . $$
最后一项至多为$\varphi_C / u \le \varphi_C / t$，且$H_{t-1} + \frac1t = H_t$。这就证明了结论。

对于该定理，设第一个中心落在最优簇$A$中。由@lem:kmc-first-centre可知其期望成本为$2 W(A)$。取$t = u = k - 1$和$C = A$应用该结论：
$$ E \, \varphi(M) \le \bigl( 2 W(A) + 8 W_k - 8 W(A) \bigr) (1 + H_{k-1}) \le 8 W_k (1 + H_{k-1}) . $$
最后 $H_{k-1} \le 1 + \ln k$ 给出 $8 (\ln k + 2) W_k$。
:::

::: solution exr:kmc-kleinberg
设$f$满足尺度不变性和一致性。假设$\Gamma_0 = f(d_0)$是$\Gamma_1 = f(d_1)$的真细化。对所有$i \ne j$，选取满足$0 < \varepsilon \le \min d_0 / \max d_0$和$L \ge \max d_1 / \min d_1$的$\varepsilon$。对$\Gamma_0$同一簇中的$i$和$j$，定义$d(i, j) = \varepsilon$。对$\Gamma_1$同一簇中、但在$\Gamma_0$不同簇中的$i$和$j$，定义$d(i, j) = 1$。对$\Gamma_1$不同簇中的$i$和$j$，定义$d(i, j) = L$。

由尺度不变性，$f(\beta d_0) = \Gamma_0$，其中$\beta = 1 / \max d_0$，且$\beta d_0$的所有值都落在$[\varepsilon, 1]$内。在$\Gamma_0$的簇内，$d = \varepsilon \le \beta d_0$；在簇之间，$d \ge 1 \ge \beta d_0$。因此一致性给出$f(d) = \Gamma_0$。

同理，$f(\alpha d_1) = \Gamma_1$，其中$\alpha = 1 / \min d_1$，且$\alpha d_1$的所有值都落在$[1, L]$内。在$\Gamma_1$的簇内，$d \le 1 \le \alpha d_1$；在簇之间，$d = L \ge \alpha d_1$。因此一致性给出$f(d) = \Gamma_1 \ne \Gamma_0$，矛盾。

当$n \ge 2$时，单点划分是单簇划分的真细化。若函数是丰富的，它的值域应同时包含两者，而第一部分排除了这种情况。
:::

::: solution exr:kmc-seeding-compute
该程序求出$W^* = 130.36$和$\Delta = 18.13$，因此$\Delta^2 = 328.82 > 2 W^* = 260.72$。使用均匀种子时，平均比值为63.56，最差比值为176.34，其中有4次运行得到$W^*$。使用k-means++种子时，平均比值为2.160，最差比值为22.57，其中有94次运行得到$W^*$。在运行Lloyd算法之前，均匀种子的平均比值为243.65，k-means++种子的平均比值为4.286。测试`TestKnownOptimum`检验这些数值。
:::

::: solution exr:kmc-iris-kmeans
表格中的三行$(50, 0, 0)$、$(0, 48, 14)$、$(0, 2, 36)$分别对应山鸢尾、杂色鸢尾和维吉尼亚鸢尾，因此有16朵花被分错。调整兰德指数为0.7302，且$W = 78.85$，低于$W = 79.30$时Ward方法的划分。测试`TestIris`检验这些数值。
:::

::: solution exr:kmc-raw-penguins
表格中的三行$(112, 52, 1)$、$(39, 16, 52)$、$(0, 0, 70)$分别对应阿德利企鹅、帽带企鹅和金图企鹅，数量分别为165、107和70。因此有144只鸟被分错，调整兰德指数为0.3191。平均体重分别为3518克、4449克和5435克。体重的方差为$6.43 \cdot 10^5$，而其他列的方差不超过198，因此体重几乎贡献了全部平方距离。聚类形成三个体重带，它们横跨了不同物种。测试`TestPenguinExercises`检验这些数值。
:::

::: solution exr:kmc-penguins-two
表格中的两行$(151, 68, 0)$和$(0, 0, 123)$分别对应阿德利企鹅、帽带企鹅和金图企鹅。阿德利企鹅和帽带企鹅被分在同一个簇中，因此有68只鸟被分错。调整兰德指数为0.6551，$W = 564.05$，轮廓系数为0.5315，是$k = 2, \dots, 8$中最大的。测试`TestPenguinExercises`检验了前三个数值。
:::

::: solution exr:kmc-lean-midpoint
```lean
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

theorem kmc_midpoint (a b c : ℝ) :
    (a - c) ^ 2 + (b - c) ^ 2 = (a - (a + b) / 2) ^ 2 + (b - (a + b) / 2) ^ 2 + 2 * ((a + b) / 2 - c) ^ 2 := by
  ring
```
两边都是关于$a$、$b$和$c$的多项式，系数为有理数，展开后化为相同的标准形式。策略`ring`在域$\mathbb{R}$中计算这些标准形式，其中除以2就是乘以2的逆元。由于$2 (m - c)^2 \ge 0$，且等号仅在$c = m$处成立，该恒等式表明$m$给出最小的和，即@prop:kmc-mean中两个点的情形。
:::
