---
title: 答案与解法
---

## 自我检测

::: answer chk:szrl-opening
1. $20^3 \cdot 0.5^3 = 1000$.
2. 分两组时，两个对角元素是$\frac{20 \cdot 19}{400} = 0.95$，另外两个是0。只有一组时，唯一的元素是$\frac{40 \cdot 19}{1600} = 0.475$。这对整个矩阵是对的，但对四个块中的每一个都不对。
3. 不对。$(v, v)$处的格点是白色的，因为图中没有环。对于一组$s$个顶点，其值最多为$\frac{s(s-1)}{s^2} = 1 - \frac{1}{s}$。
:::

::: answer chk:szrl-regular-pairs
1. $d(A, B) = \frac{4}{16} = \frac{1}{4}$。取$X = \{a\}$和$Y = \{b\}$，其中$ab$是一条边。这两个集合各包含四分之一的顶点，且$d(X, Y) = 1$与$\frac{1}{4}$相差$\frac{3}{4} > \frac{1}{4}$。
2. 我们有 $\lvert A_i \rvert \, \lvert B_j \rvert \, d(A_i, B_j) = e(A_i, B_j)$。所有 $i$ 和 $j$ 的和是 $e(A, B)$，因为每一对 $(a, b)$ 恰好出现在一个乘积 $A_i \times B_j$ 中。除以 $\lvert A \rvert \, \lvert B \rvert$。
3. 这里$(d - \varepsilon) \lvert Y \rvert = 0.55 \cdot 200 = 110$且$\lvert Y \rvert \ge 0.05 \cdot 1000 = 50$。由@lem:szrl-degrees，在$Y$中邻居少于110个的顶点少于50个。40个顶点的集合太小了，该引理什么也没说。
:::

::: answer chk:szrl-energy
1. 四个权重都是 $\frac{1}{4}$，因此能量是 $\frac{1}{4} (0.04 + 0.36 + 0.36 + 0.04) = 0.2$。图的密度是 $0.4$，其中一部分的能量是 $0.16$。
2. 一个见证可以满足$X = V_i$或$Y = V_j$。那么集合$V_i \setminus X$和$V_j \setminus Y$中有一个是空的，于是只有两个块。两种情况不可能同时发生，因为$d(V_i, V_j)$与自身没有差别。
3. 由@eq:szrl-energy-pair，在$A = B = V$时，差$q(\mathcal{P}) - d(V, V)^2$是带因子$(d(V_i, V_j) - d(V, V))^2$的各项之和。它等于0，当且仅当所有密度$d(V_i, V_j)$（包括$i = j$）都等于$d(V, V)$。
:::

::: answer chk:szrl-regularity
1. 至多 $\varepsilon^{-5} = 10^5$ 步。
2. 每一个划分的能量至多等于密度的加权平均值，即$d(V, V) = \frac{1}{2}$。只有一个部分的划分其能量为$\frac{1}{4}$。所以$s \varepsilon^5 \le \frac{1}{2} - \frac{1}{4}$。
3. 所有部分都有$\frac{n}{200}$个顶点，因此$\beta = 0.005$。每对的权重为$\frac{1}{k^2}$，所以该划分是$0.01$-正则的。由@prop:szrl-cleaning可知份额最多为$0.005 + 0.01 + 0.05 = 0.065$，或$6.5$%。
:::

::: answer chk:szrl-bounds
1. $k_1 = 2 \cdot 2^3 = 16$ 和 $k_2 = 16 \cdot 2^{17} = 2^{21} = 2\,097\,152$。
2. 有$n + (n - 1) + \dots + 1 = \frac{n(n+1)}{2}$条边，因此密度为$\frac{n+1}{2n}$。极限是$\frac{1}{2}$。
3. 图有48个顶点，每部分有4个。一对部分的权重为$\left( \frac{4}{48} \right)^2 = \frac{1}{144}$，因此12个有序对的权重为$\frac{12}{144} = \frac{1}{12}$。
:::

::: answer chk:szrl-weak
1. $4^4 = 256$个部分和4个矩形。
2. 设$X_i = V_i \cap X$和$Y_j = V_j \cap Y$。对于一个$\varepsilon$-正则对$(V_i, V_j)$，数$e(X_i, Y_j)$和$d(V_i, V_j) \lvert X_i \rvert \lvert Y_j \rvert$至多相差$\varepsilon \lvert V_i \rvert \lvert V_j \rvert$。对于大集合，这就是定义。若$\lvert X_i \rvert < \varepsilon \lvert V_i \rvert$或$\lvert Y_j \rvert < \varepsilon \lvert V_j \rvert$，这两个数均介于0和$\lvert X_i \rvert \lvert Y_j \rvert \le \varepsilon \lvert V_i \rvert \lvert V_j \rvert$之间。这些误差的和至多为$\varepsilon n^2$。其他对的误差各至多为$\lvert V_i \rvert \lvert V_j \rvert$，合计至多为$\varepsilon n^2$。
3. 当$X = Y = V$时，该和为$\sum_{i,j} d(V_i, V_j) \lvert V_i \rvert \lvert V_j \rvert = \sum_{i, j} e(V_i, V_j) = e(V, V)$。
:::

::: answer chk:szrl-quasirandom
1. $\hom(K_2, G) = 2m$ 和 $\hom(K_3, G) = 6t$。
2. 三者均不成立。设$N = 2n$为顶点数。对于（a），令$X = Y$为一边：$e(X, Y) = 0$，且$\frac{1}{2} n^2 = \frac{N^2}{8}$。对于（c），同一边上的两个顶点有$n$个公共邻点，不同边的两个顶点没有公共邻点。因此$\hom(C_4, K_{n,n}) = 2n^2 \cdot n^2 = \frac{N^4}{8}$，但（c）要求的是$\frac{N^4}{16}$。对于（e），最小特征值是$-n = -\frac{N}{2}$。
3. 在所有次数之和中，$\sum_w d(w) = 2e(G_n) = pn^2 + o(n^2)$。没有这个方程，(d) 式仅给出次数的平方和。
:::

::: answer chk:szrl-computing
1. 这里$d = \frac{1}{k}$且$d^2 b = \frac{1}{k}$。含$u = v$的$k$项为$1 - \frac{1}{k}$，其余$k(k-1)$项为$\frac{1}{k}$。所以$\sigma(A, B) = (k - 1) + (k - 1) = 2(k-1)$。
2. 对于$\frac{\varepsilon^5}{4} \ge 0.02$，即$\varepsilon \ge 0.08^{1/5} \approx 0.603$。
3. 正则性与两个集合的次序无关，因为$d(X, Y) = d(Y, X)$。因此，通过检验的对儿在两种次序下都是正则的。若$(X, Y)$是$(V_i, V_j)$的见证，则$(Y, X)$是$(V_j, V_i)$的见证，且能量的增量相同。
:::

## 练习题

::: solution exr:szrl-three-densities
每个顶点有3个邻点，所以$d(V, V) = \frac{24}{64} = \frac{3}{8}$。$A$与$B$之间有边$15$、$26$、$37$、$48$（差为4）、$45$和$18$（差为$\pm 1$，模8）。所以$d(A, B) = \frac{6}{16} = \frac{3}{8}$。四对$15$、$18$、$45$、$48$都是边，所以$d(\{1, 4\}, \{5, 8\}) = 1$。

两个小集合各自包含$A$和$B$的顶点的一半，且密度相差$\frac{5}{8}$。因此，集合大小需要$\varepsilon \le \frac{1}{2}$，密度差需要$\varepsilon < \frac{5}{8}$。该数对对所有$\varepsilon \le \frac{1}{2}$都是见证。
:::

::: solution exr:szrl-complement
1. 对于不相交的$X$和$Y$，$\lvert X \rvert \lvert Y \rvert$个点对中的每一个都恰好是这两个图之一的边。因此补图中的密度为$\bar d(X, Y) = 1 - d(X, Y)$。于是对所有$X \subseteq A$和$Y \subseteq B$，$\lvert \bar d(X, Y) - \bar d(A, B) \rvert = \lvert d(X, Y) - d(A, B) \rvert$成立，并且必须检验同样的集合。
2. 设$V = \{1, 2\}$，并设$G$没有边。所有密度都是0，因此对每个$\varepsilon > 0$，$(V, V)$是$\varepsilon$-正则的。补图是$K_2$，且$d(V, V) = \frac{2}{4} = \frac{1}{2}$。对于$X = Y = \{1\}$，密度是0。因此对于任何$\varepsilon < \frac{1}{2}$，$(V, V)$在补图中都不是$\varepsilon$-正则的。原因是这些点对$(v, v)$在两个图中都不是边。
:::

::: solution exr:szrl-single-vertices
每个权重是$\frac{1}{n^2}$，每条边的密度为 1，非边为 0。有 $2m$ 个有序对是边，因此能量为 $\frac{2m}{n^2}$。单顶点划分细化每个划分，所以根据 @lem:szrl-energy-pair，没有划分的能量更大。

对于4元环，$\frac{2m}{n^2} = \frac{8}{16} = \frac{1}{2}$。一部分的密度为$\frac{1}{2}$，能量为$\frac{1}{4}$。两组对顶点的密度为$0, 1, 1, 0$，能量为$\frac{1}{4} \cdot 2 = \frac{1}{2}$。单顶点的能量也是$\frac{1}{2}$。
:::

::: solution exr:szrl-sparse-pair
设$X \subseteq A$和$Y \subseteq B$，其中$\lvert X \rvert \ge \varepsilon \lvert A \rvert$和$\lvert Y \rvert \ge \varepsilon \lvert B \rvert$。则
$$ 0 \le d(X, Y) \le \frac{e(A, B)}{\lvert X \rvert \, \lvert Y \rvert} \le \frac{d(A, B)}{\varepsilon^2} \le \varepsilon . $$
还有$0 \le d(A, B) \le \varepsilon^3 \le \varepsilon$。$[0, \varepsilon]$中任意两个数至多相差$\varepsilon$。

对于$d(A, B) \ge 1 - \varepsilon^3$，计算不是边的点对$(x, y)$。它们的比例在$(A, B)$中是$1 - d(A, B) \le \varepsilon^3$，在$(X, Y)$中是$1 - d(X, Y)$。同样的论证表明，这两个比例都落在$[0, \varepsilon]$中。
:::

::: solution exr:szrl-slicing-constants
1. $d(A, B) = \rho^2 = \frac{1}{64} = \varepsilon^3$。由@exr:szrl-sparse-pair，该数对是$\frac{1}{4}$-正则的。
2. $A_0$包含$A'$的顶点的$\frac{1}{8} \cdot 2 = \frac{1}{4}$，且$B_0$包含$B'$的四分之一。因此$d(A', B') = \frac{1}{16}$。数对$(A_0, B_0)$的密度为1，且大到足以满足$\varepsilon = \frac{1}{4}$。由于$1 - \frac{1}{16} > \frac{1}{4}$，它是见证。参数取$\alpha = \frac{1}{2}$的引理只保证$(A', B')$是$\frac{1}{2}$-正则的。因此参数必须变差。
3. 设$\rho = \varepsilon^{3/2} = s^{-3}$，并设$\lvert A \rvert = \lvert B \rvert$是一个数，使得$\rho \lvert A \rvert$和$\alpha \lvert A \rvert$都是整数。密度为$\rho^2 = \varepsilon^3$，所以$(A, B)$是$\varepsilon$-正则的。设$A' \supseteq A_0$和$B' \supseteq B_0$的份额都是$\alpha$。则$A_0$在$A'$中的份额为$t = \frac{\rho}{\alpha} = \frac{\varepsilon^{3/2}}{\alpha} \le \sqrt{\varepsilon} \le \frac{1}{2}$，$B_0$在$B'$中的份额也相同。密度分别是$d(A_0, B_0) = 1$和$d(A', B') = t^2$。它们相差$1 - t^2 \ge \frac{3}{4} > t$。所以$(A', B')$不是$t$-正则的。引理中的数$\varepsilon' = \frac{\varepsilon}{\alpha}$不能换成$\frac{\varepsilon^{3/2}}{\alpha}$。
:::

::: solution exr:szrl-random-pair
1. 设$X \subseteq A$和$Y \subseteq B$各有至少$\varepsilon k$个顶点。则$d(X, Y)$是$N = \lvert X \rvert \lvert Y \rvert \ge \varepsilon^2 k^2$个独立随机变量的平均值，这些变量取值为0和1，均值为$p$。由@thm:hoeffding
$$ P \Big( \lvert d(X, Y) - p \rvert > \frac{\varepsilon}{2} \Big) \le 2 \exp \Big( -2N \cdot \frac{\varepsilon^2}{4} \Big) \le 2 e^{-\varepsilon^4 k^2/2} . $$
至多有$2^k \cdot 2^k = 4^k$个点对$(X, Y)$，而$(A, B)$是其中之一。因此，概率至少为$1 - 2 \cdot 4^k e^{-\varepsilon^4 k^2/2}$时，所有这些密度都介于$p - \frac{\varepsilon}{2}$和$p + \frac{\varepsilon}{2}$之间。于是其中任意两个至多相差$\varepsilon$，且$(A, B)$是$\varepsilon$-正则的。
2. 这里$\frac{\varepsilon^4 k^2}{2} = \frac{10^{-4} \cdot 7.84 \cdot 10^8}{2} = 39\,200$，且$k \log 4 < 28\,000 \cdot 1.3863 < 38\,817$。失败的概率至多为$2 e^{-383}$，远小于$0.01$。
:::

::: solution exr:szrl-variance
1. 点对$(u, v)$落在$V_i \times V_j$中的概率是$w_{ij} = \lvert V_i \rvert \lvert V_j \rvert / n^2$。因此由@eq:szrl-density-mean，$\mathbb{E}[Z_{\mathcal{P}}] = \sum_{i,j} w_{ij} \, d(V_i, V_j) = d(V, V)$，且$\mathbb{E}[Z_{\mathcal{P}}^2] = q(\mathcal{P})$。方差为$\mathbb{E}[Z^2] - \mathbb{E}[Z]^2$。
2. 将@eq:szrl-energy-pair除以$n^2$，并对$\mathcal{P}$的所有部分对求和。结果是$q(\mathcal{Q}) = q(\mathcal{P}) + \mathbb{E}[(Z_{\mathcal{Q}} - Z_{\mathcal{P}})^2]$。两边减去$d(V, V)^2$，再用第1部分。
3. 我们有$\frac{2m}{n^2} = d(V, V) = \mathbb{E}[Z_{\mathcal{P}}]$，所以$\frac{2m}{n^2} - q(\mathcal{P}) = \mathbb{E}[Z_{\mathcal{P}} (1 - Z_{\mathcal{P}})]$。$Z_{\mathcal{P}}$的所有值都落在$[0, 1]$中，所以该式等于0当且仅当每个密度$d(V_i, V_j)$是0或1。密度$d(V_i, V_i)$小于1，因为这些点对$(v, v)$不是边。所以各部分内部没有边，而两个不同部分之间要么全是边，要么没有边。图$G$可由部分集合上的一个图得到：把每个顶点替换为一个独立集。
:::

::: solution exr:szrl-unequal-parts
1. 由两个单顶点组成的数对，对每个$\varepsilon > 0$都是$\varepsilon$-正则的。其他有序对都包含$W$。这样的数对有$1 + 2(k-1) = 2k - 1$个。对于$k \ge \frac{2}{\varepsilon}$，我们有$2k - 1 < 2k \le \varepsilon k^2$。
2. 设$w = \lvert W \rvert = n - (k - 1) \ge \frac{3n}{4}$，并设$W_1$和$W_2$为$W$在两个副本中的部分。每个副本有$\frac{n}{2}$个顶点，因此$\lvert W_1 \rvert \ge w - \frac{n}{2} \ge w - \frac{2}{3} w = \frac{w}{3}$，同样地$\lvert W_2 \rvert \ge \frac{w}{3}$。$W_1$与$W_2$之间没有边，所以$d(W_1, W_2) = 0$。另一方面
$$ d(W, W) = \frac{\lvert W_1 \rvert^2 + \lvert W_2 \rvert^2 - w}{w^2} \ge \frac{1}{2} - \frac{1}{w} \ge \frac{1}{2} - \frac{1}{30} = \frac{7}{15} > \frac{1}{3} . $$
所以$(W, W)$不是$\frac{1}{3}$-正则的。它的权值是$\frac{w^2}{n^2} \ge \frac{9}{16} > \frac{1}{3}$，因此$\mathcal{P}$也不是$\frac{1}{3}$-正则的。

只要$k$大，点对计数就会接受这个划分，尽管它没有说明大部的情况。对于大小不同的部分，权重是必要的。在均衡划分中，所有数对的权重几乎相同，计数就够了。
:::

::: solution exr:szrl-sparse-graphs
1. 若$2m \le \varepsilon^3 n^2$，则$d(V, V) \le \varepsilon^3$。由@exr:szrl-sparse-pair，数对$(V, V)$是$\varepsilon$-正则的，且它是划分$\{V\}$中唯一的数对。对于$m \le n^{1.9}$，我们有$\frac{2m}{n^2} \le 2 n^{-0.1}$；若$n^{0.1} \ge \frac{2}{\varepsilon^3}$，它至多为$\varepsilon^3$。
2. 对于$n \ge k$，每部分至少有$\lfloor \frac{n}{k} \rfloor \ge \frac{n}{2k}$个顶点。因此，任意两个不同部分的密度至多为
$$ \frac{m}{(n/2k)^2} \le 4k^2 \, n^{-0.1} . $$
对于固定的$k$和$\delta$，以及大的$n$，这小于$\delta$，所以约化图没有边。该引理只告诉我们图的边很少，这一点我们事先就知道。对于密度来说，有$o(n^2)$条边的图的结构是看不出来的。
:::

::: solution exr:szrl-four-cycles
1. 设$c(u, v)$为公共邻居的数量，$d(w)$为度数。由@eq:szrl-hom-c4及两次使用柯西-施瓦茨不等式得：
$$ \hom(C_4, G) = \sum_{u, v} c(u, v)^2 \ge \frac{1}{n^2} \Big( \sum_{u, v} c(u, v) \Big)^2 = \frac{1}{n^2} \Big( \sum_w d(w)^2 \Big)^2 \ge \frac{1}{n^2} \Big( \frac{(2m)^2}{n} \Big)^2 = \frac{(d n^2)^4}{n^4} = d^4 n^4 . $$
2. 一个由 $\hom(C_4, G)$ 计数且不是单射的映射 $u, x, v, y$ 有 $u = v$ 或 $x = y$，因为相邻顶点的像不同。对 $u = v$，$u$、$x$ 和 $y$ 每个至多有 $n$ 种选择，所以至多有 $n^3$ 个映射。$x = y$ 时也一样。因此至少有 $d^4 n^4 - 2n^3$ 个映射是单射的。
3. 这里 $d = \frac{5000}{10^4} = \frac{1}{2}$。至少有 $\frac{10^8}{16} - 2 \cdot 10^6 = 4\,250\,000$ 个带标号的 4-圈。每个 4-圈被计算了 8 次，因此至少有 $531\,250$ 个这样的 4-圈。在 $K_{50,50}$ 中，一个 4-圈由每一侧的两个顶点确定。这样的 4-圈共有 $\binom{50}{2}^2 = 1225^2 = 1\,500\,625$ 个。
:::

::: solution exr:szrl-paley-17
1. 非零平方数是 $1, 2, 4, 8, 9, 13, 15, 16$。每个顶点的度为 8。由 @thm:srg-paley，相邻顶点有 $\frac{17 - 5}{4} = 3$ 个公共邻居，其他顶点对有 $\frac{17 - 1}{4} = 4$ 个。对固定的 $u$，有一个顶点 $v = u$，还有 8 个邻居和 8 个其他顶点。因此 $\hom(C_4, P(17)) = 17 \cdot (8^2 + 8 \cdot 3^2 + 8 \cdot 4^2) = 17 \cdot 264 = 4488$。
2. 特征值为 $8$，出现一次；以及 $\frac{-1 \pm \sqrt{17}}{2}$，各出现八次。后两个特征值的平方是 $\frac{9 \mp \sqrt{17}}{2}$，它们的四次方之和为 $\frac{2(81 + 17)}{4} = 49$。所有特征值的四次方之和为 $8^4 + 8 \cdot 49 = 4096 + 392 = 4488$。
3. 特征值为 $\frac{n-1}{2}$，出现一次；以及 $\frac{-1 \pm \sqrt{n}}{2}$，各出现 $\frac{n-1}{2}$ 次。后两个特征值的平方是 $\frac{n + 1 \mp 2 \sqrt{n}}{4}$，它们的四次方之和为
$$ \frac{2 \big( (n+1)^2 + 4n \big)}{16} = \frac{n^2 + 6n + 1}{8} . $$
乘以 $\frac{n-1}{2}$，再加上 $\left( \frac{n-1}{2} \right)^4$。对于 $n = 17$，这等于 $4096 + \frac{16 \cdot 392}{16} = 4488$。
4. 有 $\frac{17 \cdot 8}{2} = 68$ 条边，每条边位于 3 个三角形中，每个三角形有 3 条边。因此共有 68 个三角形。第 (b) 问的结果是 $\frac{4913}{48} \approx 102$。对于这么小的 $n$，误差 $o(n^3)$ 仍然很大。$P(n)$ 的三角形准确个数是 $\frac{1}{3} \cdot \frac{n(n-1)}{4} \cdot \frac{n-5}{4} = \frac{n(n-1)(n-5)}{48}$，它与 $\frac{n^3}{48}$ 的比值趋于 1。
:::

::: solution exr:szrl-wrong-eigenvalues
1. 每个顶点的度都是 $\frac{n}{2} - 1$，所以 $2e(G_n) = \frac{n^2}{2} - n$。

(a) 不成立：设$X$和$Y$为两个副本的顶点集。则$e(X, Y) = 0$，且$p \lvert X \rvert \lvert Y \rvert = \frac{n^2}{8}$。

(d) 不成立：分别位于两个副本中的两个顶点没有公共邻居。这样的有序对有 $\frac{n^2}{2}$ 对，每对贡献 $\frac{n}{4}$。因此总和至少为 $\frac{n^3}{8}$。

(e) 不成立：$K_s$ 的特征值为 $s - 1$，出现一次，以及 $-1$。因此 $\lambda_1 = \lambda_2 = \frac{n}{2} - 1$。(e) 的第一个条件成立，但 $\lambda_2$ 不是 $o(n)$。

(c) 不成立：四次方之和为 $2 \left( \frac{n}{2} - 1 \right)^4 + (n - 2) = \frac{n^4}{8} + o(n^4)$，而 (c) 要求的是 $\frac{n^4}{16}$。

2. 设 $s = \frac{n}{3}$。我们寻找在每个部分上取常值的特征向量，其值为 $x_1, x_2, x_3$。在第 1 部分的一个顶点处，矩阵给出 $s (x_2 + x_3)$。对 $x = (1, 1, 1)$，特征值为 $2s = \frac{2n}{3}$。对每个满足 $x_1 + x_2 + x_3 = 0$ 的非零 $x$，特征值为 $-s = -\frac{n}{3}$，这些向量构成维数为 2 的空间。其余 $n - 3$ 个特征值为 0，对应的向量在每个部分上的和为 0。因此，当 $n > 3$ 时，$\lambda_2 = 0$。密度是正确的，因为 $2 e(T_n) = n \cdot \frac{2n}{3}$。但取一个部分 $X = Y$，我们有 $e(X, Y) = 0$ 和 $\frac{2}{3} \lvert X \rvert \lvert Y \rvert = \frac{2 n^2}{27}$。所以这些图不是拟随机的。在 (e) 中要看绝对值，而 $\lvert \lambda_n \rvert = \frac{n}{3}$ 不是 $o(n)$。四次方之和为 $\frac{16 + 1 + 1}{81} n^4$，大于 (c) 中的 $\frac{16}{81} n^4$。
:::

::: solution exr:szrl-compute-energy
从`Hidden`的第二个结果中列出隐藏组，并计算它的能量。然后从一个包含所有顶点的单一划分部分开始，在每次调用`Greedy`之前打印部分数和能量。

1. 密度是$0.4257$，隐藏组具有能量$0.2653$。步骤得出：

| 步骤 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 部分 | 1 | 4 | 5 | 7 | 9 | 11 | 13 |
| 能量 | 0.1812 | 0.2164 | 0.2360 | 0.2521 | 0.2551 | 0.2608 | 0.2641 |

三步之后，能量增长量已达到可能增长量的 $\frac{0.2521 - 0.1812}{0.2653 - 0.1812} \approx 84$%。此时四个最大的部分分别有 60、56、56 和 34 个顶点。

2. 对于概率为$0.5$的一个组，其密度为$0.5032$，能量为：

| 步骤 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 部分 | 1 | 4 | 6 | 8 | 10 | 12 | 14 |
| 能量 | 0.2532 | 0.2550 | 0.2559 | 0.2566 | 0.2575 | 0.2582 | 0.2589 |

从第一步起，每一步能量的增长都小于$0.002$。在第 1 部分，第一步得到$0.035$。程序仍能找到可切分之处，因为 $\eta = 0.02$ 对 240 个顶点的随机图来说略小。对有序对 $(V, V)$，商 $\sigma(V, V) / n^3$ 为 $0.0240$。取 $\eta = 0.03$ 时，该对通过检验，划分数保持为 1。
:::

::: solution exr:szrl-lean-energy
Mathlib 中将 `P.energy G` 定义为 $d(A, B)^2$ 在所有不同部分的有序对上的和，除以部分数量的平方。因此，$(V_i, V_i)$ 这类配对缺失，所有配对的权重相同。这符合等价划分的特性。该上界为 `Finpartition.energy_le_one`。

对于文中的能量，我们把每个平方项都按 1 估计，再加权求和。

```lean
import Mathlib

open Finset

variable {V : Type*} [DecidableEq V] [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
  (P : Finpartition (univ : Finset V))

/-- The energy of Mathlib is at most 1. -/
example : P.energy G ≤ 1 := P.energy_le_one G

/-- The energy of the text, with the weights `|A| |B| / n²`. -/
def textEnergy : ℚ :=
  ∑ A ∈ P.parts, ∑ B ∈ P.parts,
    (#A * #B / (Fintype.card V : ℚ) ^ 2) * G.edgeDensity A B ^ 2

theorem textEnergy_le_one [Nonempty V] : textEnergy G P ≤ 1 := by
  have hn : (Fintype.card V : ℚ) ≠ 0 := by
    exact_mod_cast Fintype.card_ne_zero
  have hsum : ∑ A ∈ P.parts, (#A : ℚ) = Fintype.card V := by
    rw [← Finset.card_univ]
    exact_mod_cast P.sum_card_parts
  calc textEnergy G P
      ≤ ∑ A ∈ P.parts, ∑ B ∈ P.parts, (#A * #B / (Fintype.card V : ℚ) ^ 2) := by
        refine sum_le_sum fun A _ => sum_le_sum fun B _ => ?_
        refine mul_le_of_le_one_right (by positivity) ?_
        exact pow_le_one₀ (G.edgeDensity_nonneg A B) (G.edgeDensity_le_one A B)
    _ = (∑ A ∈ P.parts, (#A : ℚ)) * (∑ B ∈ P.parts, (#B : ℚ)) /
          (Fintype.card V : ℚ) ^ 2 := by
        rw [sum_mul_sum, sum_div]
        exact sum_congr rfl fun A _ => (sum_div _ _ _).symm
    _ = 1 := by
        rw [hsum]
        field_simp
```
:::

::: solution exr:szrl-several-graphs
1. 设 $q_t$ 为图 $G_t$ 的能量，并设 $Q(\mathcal{P}) = q_1(\mathcal{P}) + \dots + q_r(\mathcal{P})$。则 $0 \le Q(\mathcal{P}) \le r$。从 $\{V\}$ 开始。如果划分 $\mathcal{P}$ 对某个 $G_t$ 不是 $\varepsilon$-正则的，就对图 @lem:szrl-energy-boost 取细化。能量 $q_t$ 增加超过 $\varepsilon^5$，而其他能量由 @lem:szrl-energy-pair 可知不下降。因此 $Q$ 增加超过 $\varepsilon^5$，步数至多为 $S = \lfloor r \varepsilon^{-5} \rfloor$。最后，划分对所有 $G_t$ 都是 $\varepsilon$-正则的。取 $k_0 = 1$ 和 $k_{s+1} = k_s 2^{k_s + 1}$ 时，部分数至多为 $M(\varepsilon, r) = k_S$。步数的上界是一个图的相应上界的 $r$ 倍。
2. 设$n = 2\ell$为偶数，将$V$分成$\ell$个固定的顶点对，以概率$\frac{1}{2}$连接每一对顶点，所有选择相互独立。

*单部分划分。* 由 @ex:szrl-random-graph，取 $\eta = \frac{1}{200}$，则以趋于 1 的概率，所有数 $e(X, Y)$ 与 $\frac{1}{2} \lvert X \rvert \lvert Y \rvert$ 的差至多为 $\left( \frac{1}{200} + \frac{1}{n} \right) n^2$。当 $\lvert X \rvert, \lvert Y \rvert \ge \frac{n}{4}$ 时，密度 $d(X, Y)$ 与 $\frac{1}{2}$ 的差至多为 $16 \left( \frac{1}{200} + \frac{1}{n} \right)$，与 $d(V, V)$ 的差至多为 $\frac{1}{200} + \frac{1}{n}$。当 $n$ 充分大时，和 $\frac{17}{200} + \frac{17}{n} < \frac{1}{4}$。所以 $\{V\}$ 是 $\frac{1}{4}$-正则的。

*划分为对。* 设 $A \ne B$ 是其中的两对顶点。取 $\varepsilon = \frac{1}{4}$ 时，单独的顶点集合 $X$ 和 $Y$ 都足够大。如果四条可能的边不全存在也不全缺失，那么存在 $X$、$Y$ 使得密度为 0，其余情形的密度为 1。两个密度中至少有一个与 $d(A, B)$ 相差至少 $\frac{1}{2}$。所以 $(A, B)$ 是 $\frac{1}{4}$-正则的概率只有 $\frac{2}{16} = \frac{1}{8}$。设 $N = \binom{\ell}{2}$ 为无序对 $\{A, B\}$ 的个数。正则对的期望个数为 $\frac{N}{8}$。由马尔可夫不等式，正则对的个数至少为 $\frac{N}{2}$ 的概率不超过 $\frac{1}{4}$。所以，以至少 $\frac{3}{4}$ 的概率，超过 $\frac{N}{2}$ 个对不是正则的。按两种顺序计算时，它们的权重都大于
$$ 2 \cdot \frac{N}{2} \cdot \frac{4}{n^2} = \frac{\ell (\ell - 1)}{2} \cdot \frac{1}{\ell^2} = \frac{1}{2} \Big( 1 - \frac{1}{\ell} \Big) \ge \frac{1}{4} $$
对于$\ell \ge 2$。当$n$较大时，两个事件均以正概率同时发生，因此存在一个图$G_1$，具有这两个性质。

设 $G_2$ 是在相同顶点集上没有边的图。对 $G_2$，所有划分都是正则的。因此，关于 $G_1$ 的划分 $\{V\}$ 和关于 $G_2$ 的顶点对划分都可用，但它们的公共细化对 $G_1$ 不是 $\frac{1}{4}$-正则的。
:::

::: solution exr:szrl-equitable-refinement
1. 设 $n \ge k_0$。把 $\mathcal{A}$ 的各部分依次排成一行，把顶点按这个顺序排开，再像 @lem:szrl-equalize 的证明中那样，把这一行切成 $k_0$ 个块。凡不落在 $\mathcal{A}$ 的某个部分内的块，都包含新部分开始处之一，而这样的位置至多 $m_0 - 1$ 个。所以这样的块少于 $m_0 \le \varepsilon k_0$ 个。
2. 设 $\mathcal{P}_s$ 是一个有 $k = k_s \le n$ 个部分的均衡划分，并假设有超过 $\varepsilon k^2$ 个有序对不是 $\varepsilon$-正则的。与 @thm:szrl-equitable 的证明一样，它们的权重大于 $\frac{\varepsilon}{4}$，而 @lem:szrl-energy-boost 给出部分数至多为 $k \, 2^{k+1}$、能量增大超过 $\frac{\varepsilon^5}{4}$ 的细化。设 $\mathcal{Q}$ 是它与 $\mathcal{A}$ 的公共细化。由 @lem:szrl-energy-pair，能量不下降。部分数至多为 $\ell = m_0 \, k \, 2^{k+1}$。
3. 设 $c = \lceil 32 \varepsilon^{-5} \rceil$、$k_{s+1} = c \, m_0 \, k_s \, 2^{k_s + 1}$、$S = \lfloor 8 \varepsilon^{-5} \rfloor$ 和 $M = k_S$。设 $n \ge M$。从第 1 部分的划分开始。如果 $\mathcal{P}_s$ 有超过 $\varepsilon k_s^2$ 个非正则有序对且 $s < S$，就对 $\mathcal{Q}$ 以常数 $K = k_{s+1} = c \ell \le M \le n$ 应用 @lem:szrl-equalize。新划分 $\mathcal{P}_{s+1}$ 是均衡的，且如文中所述
$$ q(\mathcal{P}_{s+1}) > q(\mathcal{P}_s) + \frac{\varepsilon^5}{4} - \frac{4}{c} \ge q(\mathcal{P}_s) + \frac{\varepsilon^5}{8} . $$
由引理的证明可知，少于$\ell$个$\mathcal{P}_{s+1}$的部分不包含在$\mathcal{Q}$的一个部分内。其余部分都包含在$\mathcal{A}$的各个部分内。且$\ell = \frac{K}{c} \le \frac{\varepsilon^5}{32} K \le \varepsilon K$成立。因此，每个划分$\mathcal{P}_s$都具有关于$\mathcal{A}$的性质。如果该过程没有在某个$s \le S$处停止，那么$\mathcal{P}_S$就会有一个能量大于$S \frac{\varepsilon^5}{8} + \frac{\varepsilon^5}{4} > 1$的细化划分，这是不可能的。所以过程会停止，且至多有$M$个部分。
:::

::: solution exr:szrl-half-graph-count
1. 设 $\varepsilon = \frac{1}{16}$。由 @prop:szrl-half-graph的证明可知
$$ \lvert I \rvert > n - 4 \varepsilon n - k = \frac{3n}{4} - k \ge \frac{3n}{4} - \frac{n}{8} = \frac{5n}{8} , $$
且对$J$同样成立。两者都是$\{1, \dots, n\}$的子集，因此$\lvert I \cap J \rvert > \frac{5n}{4} - n = \frac{n}{4}$。对每个$x \in I \cap J$，令$P$为$a_x$的一部分，$Q$为$b_x$的一部分。证明表明$(P, Q)$不是$\frac{1}{16}$-正则的。所有具有相同对$(P, Q)$的$x$都满足$a_x \in P$，因此它们至多有$\lvert P \rvert$个。该划分是均衡的，所以$\lvert P \rvert \le \frac{2n}{k} + 1 \le \frac{2n}{k} + \frac{n}{8k} = \frac{17n}{8k}$。因此不同对$(P, Q)$的数量超过
$$ \frac{n}{4} \cdot \frac{8k}{17n} = \frac{2k}{17} > \frac{k}{9} . $$
2. 设$r = \frac{k}{2}$，将$\{1, \dots, n\}$分成$r$个区间$T_1, \dots, T_r$，每段含$\frac{n}{r}$个数，按递增顺序排列。设$A_i = \{a_x : x \in T_i\}$和$B_i = \{b_x : x \in T_i\}$。这些是大小相同的$k$部分。两组$A_i, A_j$或两组$B_i, B_j$之间没有边。对于$i < j$，对$(A_i, B_j)$的所有边都存在，而对于$i > j$则没有边。所有这些配对在每个$\varepsilon > 0$上都是$\varepsilon$-正则的。剩余的$r$对$(A_i, B_i)$，以两种顺序计，这些是$k$个有序对。
3. 取长度相差至多为1的区间$T_i$。不规则有序对属于$k$中的$(A_i, B_i)$和$(B_i, A_i)$这对，当$n$较大时，它们的权重近似于$k \cdot \frac{1}{k^2} = \frac{1}{k}$。因此，若$k > \frac{1}{\varepsilon}$且$n$足够大，则该划分是$\varepsilon$-正则的。最小的偶数$k > \frac{1}{\varepsilon}$至多为$\frac{1}{\varepsilon} + 2$。这远小于@prop:szrl-tower的塔。半图表明不规则对是必要的，但并不说明需要很多部分。
:::

::: solution exr:szrl-bipartite
设 $d_n = d(A_n, B_n) = p + o(1)$。

(a) 推出 (b)。所有 $c(u, v)^2$ 的和等于满足 $u, v \in A_n$、$x, y \in B_n$ 的四元组 $(u, v, x, y)$ 的个数，其中 $ux$、$vx$、$uy$ 和 $vy$ 都是边。设 $\delta_n n^2$ 为 (a) 中的最大值。如同证明 @thm:szrl-quasirandom 一样，我们依次将四个条件替换为因子 $p$。对于另外两个顶点的固定取值，每次替换使和最多变化 $\delta_n n^2$，这样的两个顶点有 $n^2$ 种选择。因此，该和至多为 $p^4 n^4 + 4 \delta_n n^4$。

(b) 推出 (c)。对于 $y \in B_n$，设 $d(y)$为其次数。则
$$ \sum_{u, v} c(u, v) = \sum_{y \in B_n} d(y)^2 \ge \frac{1}{n} \, e(A_n, B_n)^2 = p^2 n^3 + o(n^3) . $$
由（b）可知
$$ \sum_{u, v} \big( c(u, v) - p^2 n \big)^2 \le p^4 n^4 - 2 p^2 n \cdot p^2 n^3 + p^4 n^4 + o(n^4) = o(n^4) . $$
有$n^2$对$(u, v)$，柯西-施瓦茨不等式给出（c）。

(c) 推出 (d)。我们有 $\sigma(A_n, B_n) \le \sum_{u, v} \lvert c(u, v) - p^2 n \rvert + n^2 \cdot \lvert p^2 - d_n^2 \rvert \, n = o(n^3)$。因此，对于固定的 $\varepsilon$，满足 $0 < \varepsilon \le 1$ 且足够大的 $n$，其值至多为 $\frac{\varepsilon^5}{4} n^3$。由 @prop:szrl-codegree-test 的第一部分可知，该配对是 $\varepsilon$-正则的。对于 $\varepsilon > 1$，每一对都是如此。

(d) 推出 (a)。设 $0 < \varepsilon \le 1$，并令 $n$ 足够大，使得该数对是 $\varepsilon$-正则的。设 $X \subseteq A_n$ 和 $Y \subseteq B_n$。若两个集合均至少有 $\varepsilon n$ 个顶点，则 $e(X, Y)$ 和 $d_n \lvert X \rvert \lvert Y \rvert$ 的差至多为 $\varepsilon \lvert X \rvert \lvert Y \rvert \le \varepsilon n^2$。若其中一个集合较小，则两个数值均在 0 到 $\varepsilon n^2$ 之间。因此，(a) 中的值对于足够大的 $n$ 至多为 $\varepsilon n^2 + \lvert d_n - p \rvert n^2 \le 2 \varepsilon n^2$。这适用于每一个 $\varepsilon$，故其成立为 $o(n^2)$。
:::

::: solution exr:szrl-common-neighbors
1. 一个顶点$y \in B$是$\lvert N(y) \cap A \rvert^2$个有序对$(u, v)$的公共邻居。根据柯西-施瓦茨不等式
$$ \sum_{u, v \in A} c(u, v) = \sum_{y \in B} \lvert N(y) \cap A \rvert^2 \ge \frac{1}{b} \, e(A, B)^2 = \frac{(dab)^2}{b} = d^2 a^2 b . $$
2. 设$S^+$为所有$c(u, v) - d^2 b$中正数的和，$S^-$为负数绝对值的和。具有$c(u, v) \le (d^2 + \theta) b$的配对对$S^+$的贡献至多为$\theta b$。至多$\theta a^2$个其他配对每个贡献至多$b$。因此$S^+ \le 2 \theta a^2 b$。由第1部分知$S^- \le S^+$。所以$\sigma(A, B) = S^+ + S^- \le 4 \theta a^2 b = \frac{\varepsilon^5}{4} a^2 b$，而@prop:szrl-codegree-test说明$(A, B)$是$\varepsilon$-正则的。
3. 对于 $u \in A$，令 $Y_u = N(u) \cap B$。由 @lem:szrl-degrees 及 $Y = B$ 的顶点数少于 $2 \gamma a$，可知 $u$ 不满足 $\big\lvert \lvert Y_u \rvert - db \big\rvert \le \gamma b$。它们属于少于 $2 \gamma a^2$ 个有序对 $(u, v)$。现在令 $u$ 满足这个不等式。

设$\lvert Y_u \rvert \ge \gamma b$。由@lem:szrl-degrees取$Y = Y_u$，除少于$2 \gamma a$个顶点$v$外，都有$c(u, v) = \lvert N(v) \cap Y_u \rvert$与$d \lvert Y_u \rvert$至多相差$\gamma \lvert Y_u \rvert \le \gamma b$。而$d \lvert Y_u \rvert$与$d^2 b$至多相差$d \gamma b \le \gamma b$。所以$\lvert c(u, v) - d^2 b \rvert \le 2 \gamma b$。

设 $\lvert Y_u \rvert < \gamma b$。则对所有 $v$，有 $0 \le c(u, v) \le \lvert Y_u \rvert < \gamma b$，且 $0 \le d^2 b \le db \le \lvert Y_u \rvert + \gamma b < 2 \gamma b$。因此，差值对所有 $v$至多为 $2 \gamma b$。

合计起来，例外情况少于$2 \gamma a^2 + a \cdot 2 \gamma a = 4 \gamma a^2$个。
4. 设$N$为具有$c(u, v) > (d^2 + \theta) b$的有序对的个数。若$N \le \theta a^2$，则$(A, B)$是$\varepsilon$-正则的（由第2部分）。设$N > \theta a^2$，并假设$(A, B)$是$\gamma$-正则的，且满足$\gamma = \frac{\varepsilon^5}{64} = \frac{\theta}{4}$。由第3部分，至多有$4 \gamma a^2 = \theta a^2$个对具有$c(u, v) > d^2 b + 2 \gamma b = \left( d^2 + \frac{\theta}{2} \right) b$。所以$N \le \theta a^2$，矛盾。
:::
