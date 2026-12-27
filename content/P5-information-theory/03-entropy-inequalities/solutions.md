---
title: 答案与解法
---

## 自我检测

::: answer chk:shea-opening
1. $\sqrt{5 \cdot 5 \cdot 5} = 11.18$，所以这个集合最多有11个点。
2. 取$(0, 0, 0)$和$(\pm 1, 0, 0)$、$(0, \pm 1, 0)$、$(0, 0, \pm 1)$这六个点。每个影子都是含有5个点的平面十字形。
3. $A$中所有点的$x$和$y$都相同。因此，一个点由它的高度$z$唯一确定，另外两个影子都有$|A|$个点。这个界是$\sqrt{1 \cdot |A| \cdot |A|} = |A|$，而且是精确的。
:::

::: answer chk:shea-submodular
1. $H(X_\emptyset) = 0$，所以三个单元素集合的熵为1，所有的二元集合和三元集合的熵为2。两个不同的二元集合之差是$2 + 2 - 2 - 1 = 1$。对于$\{i\}$和其余两个元素组成的二元集合，差值是$1 + 2 - 2 - 0 = 1$。两个不同的单元素集合之差是$1 + 1 - 2 - 0 = 0$。在所有其余情形下，一个集合包含另一个集合，差值为0。
2. 用第2问解$S = \{1, 2\}$和$T = \{2, 3\}$。
3. 是的，只要下标在$T \setminus S$中的变量都是$X_S$的函数。例如$X_1 = X_2$，取$S = \{1\}$和$T = \{1, 2\}$。
:::

::: answer chk:shea-han
1. $3 H(X_1, \ldots, X_4) \le 4 \cdot 3$，所以熵最多为4。四个独立的公平比特的熵就是这个值。
2. 每个变量的熵都是1。对于三个二元组，熵分别是1、2、2；三元组的熵是2。所以$h_1 = 1$、$h_2 = \frac12 \cdot \frac53 = \frac56$、$h_3 = \frac23$。另一方面，$H(X_1 \mid X_2, X_3) = H(X_2 \mid X_1, X_3) = 0$、$H(X_3 \mid X_1, X_2) = 1$，所以$g_1 = \frac13$。在已知第三个变量的条件下，二元组的熵在三种情形下都是$2 - 1 = 1$，所以$g_2 = \frac12$。最后，$g_3 = \frac23$。
3. $h_1 = h_n$说明$\sum_i H(X_i) = H(X_1, \ldots, X_n)$。由@cor:entr-subadditivity可知，这些变量相互独立。
:::

::: answer chk:shea-shearer
1. 当一个索引出现在超过$t$个集合中时，就要用到它。对$\{1, 2\}$、$\{1\}$和$t = 1$，索引 1 出现了两次。这个界是$H(X_1, X_2) + H(X_1)$，比实际值大了$H(X_1)$。
2. 每个索引都恰好属于两个集合。所以$|A|^2 \le 4^5$，从而$|A| \le 32$。集合$\{0, 1\}^5$有32个点，它在任意两个坐标上的投影都有4个点。
3. 索引 3 的总权重为$w_{13} + w_{23} = 0 < 1$。二元组$(X_1, X_2)$对$X_3$没有任何约束。
:::

::: answer chk:shea-triangles
1. 设顶点 1 是三角形上连着那条附加边的顶点。附加边的另一端点不在其他边上，所以这条附加边需要权重 1。三角形的顶点 2 和 3 至少需要从三角形的边得到总权重 1，因为它们对应的约束条件相加得$2 w_{23} + w_{12} + w_{13} \ge 2$，所以$w_{12} + w_{13} + w_{23} \ge 1$。它们之间那条边上的权重 1 已经足够。因此$\rho = 2$，上界为$(2m)^2$。
2. 没有边的顶点可以映到$G$的任意顶点。这时同态的数目取决于$G$的顶点数，而$m$不能控制这个数。而且也不存在覆盖。
3. 有2个。第一个顶点的像有2种选法，之后其余顶点的像依次交替。上界为$(2 \cdot 1)^2 = 4$。
:::

::: answer chk:shea-kahn
1. 当$d = 1$时，图由$\frac N2$条彼此分离的边组成。每条边有3个独立集，所以$i(G) = 3^{N/2}$，这就是这个界。
2. $N(v) = A$ 对应每个 $v \in B$。集合 $I \cap A$ 在 $2^d$ 的 $2^{d+1} - 1$ 独立集合中为空，因此为 $q_v = \frac{2^d}{2^{d+1} - 1}$。这正是吉布斯不等式的信念。所有集合 $N(v)$ 都等于 $A$，因此谢勒不等式为等式。如果 $I \cap A$ 不为空，则在其他 $2^d - 1$ 子集中均匀分布；如果为空，则 $d$ 位在 $I \cap B$ 中是公平且独立的。
3. 这样会得到$H(I \cap A) \le \sum_{a \in A} H(\text{the bit } a \in I) \le \frac N2$。用$H(I \cap B \mid I \cap A) \le \frac N2$，我们只能得到$i(G) \le 2^N$，这并不新鲜。
:::

::: answer chk:shea-bregman
1. 这个界是$6^{1/3} \cdot 2^{1/2} \cdot 1 = 2.57$。第3行必须取第3列，第1行和第2行有2种方式分别取第1列和第2列。因此有2个完美匹配。
2. 第$\sigma(i)$列与第$i$行相邻，而且在第$i$行之前，没有其他行取过它。
3. 对固定的$\tau$，第一行总是取$N_i = r_i$。所以$N_i$一般不是均匀的。均匀性是随机顺序带来的，此时$\sigma$固定。
:::

::: answer chk:shea-sums
1. 集合$\{0, 4\}$是模8的子群，因此$d(X, X) = 0$。在全体整数中，差的取值为$-4, 0, 4$，对应的概率为$\frac14, \frac12, \frac14$。所以$d(X, X) = 1.5 - 1 = 0.5$。
2. $X - Y$的熵为$X$的熵，且$H(Y) = 0$。因此$d(X, Y) = \frac12 H(X)$。
3. 步骤$H(U, V) = H(X, Z) + H(Y)$成立。如果$Y$依赖于$(X, Z)$，则三元组的熵更小。
:::

::: answer chk:shea-beyond
1. $a = 1$，$b = 2$，$c = 2.5$。所以$H(U) = c - b = 0.5$，$H(V) = c - a = 1.5$和$H(W) = a + b - c = 0.5$。取一枚满足$h(p) = 0.5$的硬币用于$U$，再取另一枚硬币用于$W$，对于$V$则取一个公平比特与这样一枚硬币合在一起。
2. 是的。两边都是$f$的取值与固定因子的乘积之和，因此两边都除以2，所以$1 \le \frac12$是错误的。
3. 该不等式对$f$成立，因为$f$是次模函数。因此它不可能是张与杨的不等式，也不可能是任何被$f$违反的不等式。
:::

## 练习题

::: solution exr:shea-ball
*第一部分.* 对于$R^2 = 2$，这些点最多只有两个坐标非零，其值为$\pm 1$。共有$1 + 6 + 12 = 19$个点。一个影子由满足$x^2 + y^2 \le 2$的点$(x, y)$构成，共有9个。上界为$\sqrt{9^3} = 27$。对于$R^2 = 3$，会出现8个点$(\pm 1, \pm 1, \pm 1)$，且$A$有27个点。影子仍包含9个点。现在$A$是盒子$\{-1, 0, 1\}^3$，且上界恰好成立。

*第二部分.* 在$A$的每一个点处放一个边长为1的立方体，以该点为中心。立方体上的任意一点到中心的距离至多为$\frac{\sqrt3}2 < 1$。因此，这些立方体位于半径为$R + 1$的球体内，并覆盖了半径为$R - 1$的球体。它们的总体积为$|A|$。因此
$$ \tfrac43 \pi (R - 1)^3 \le |A| \le \tfrac43 \pi (R + 1)^3 , $$
且$|A| / R^3 \to \frac43 \pi$。同样地，每一个影子（平面上的一个圆盘）都有$|A_{12}| / R^2 \to \pi$。上界除以$R^3$趋于$\pi^{3/2}$。商趋于$\frac43 \pi / \pi^{3/2} = \frac4{3 \sqrt \pi} = 0.752$。
:::

::: solution exr:shea-equal-bits
*第一部分.* 所有非空列表的熵都是1。汉不等式左边是$2 \cdot 1 = 2$，右边是3。所以$h_k = \frac1k$，即$1, \frac12, \frac13$。如果已知至少一位，那么就不剩任何信息，所以$g_1 = g_2 = 0$，且$g_3 = \frac13$。

*第二部分.* 当变量相互独立时，等式成立。如果它们相互独立，则所有熵都是各个熵的和，两边都等于$2(H(X_1) + H(X_2) + H(X_3))$。现在假设等式成立。@thm:shea-han的证明为每个$i$添加一个不等式，因此每个不等式都取等号。对于$i = 1$，这正是$H(X_1, X_2, X_3) = H(X_1) + H(X_2, X_3)$，且$X_1$与$(X_2, X_3)$相互独立。汉不等式在变量重新编号后不变。因此$X_2$也与$(X_1, X_3)$相互独立。特别地，$H(X_2, X_3) = H(X_2) + H(X_3)$成立，三元组的熵等于三个单个熵之和。由@cor:entr-subadditivity可知，这些变量相互独立。
:::

::: solution exr:shea-family
*第一部分.* 集合是$\{1, 2, 3\}$、$\{3, 4, 5\}$、$\{1, 4\}$和$\{2, 5\}$。每个索引恰好属于其中两个集合。因此$2 H(X_1, \ldots, X_5) \le 3 + 3 + 2 + 2 = 10$，熵至多为5。五个独立的公平比特可以达到这个上限。

*第二部分.* 设$w_1, w_2, w_3$为$\{1, 2, 3\}$、$\{3, 4, 5\}$和$\{1, 4\}$的权重。索引2只出现在第一个集合中，因此$w_1 \ge 1$。索引5只出现在第二个集合中，因此$w_2 \ge 1$。取$w_1 = w_2 = 1$和$w_3 = 0$时，所有条件都成立。因此最优上界是$H \le 3 + 3 = 6$。为达到该上界，设$X_3$为常数，设$X_1$和$X_4$为公平比特，设$X_2$和$X_5$为公平比特对，且全部相互独立。则三个条件都取等号，总和为6。
:::

::: solution exr:shea-hundred-edges
上界是$\frac{\sqrt2}3 \cdot 1000 = 471.4$，因此三角形最多有471个。图$K_{14}$有$\binom{14}2 = 91$条边和$\binom{14}3 = 364$个三角形。添加一个顶点，并将其与$K_{14}$的9个顶点相连。现在共有100条边。这9个邻接顶点中的每一对都会形成一个新三角形，这些新三角形共有$\binom92 = 36$个。总共有400个三角形。
:::

::: solution exr:shea-loomis-whitney
*第一部分.* 设$\ell_i = |I_i|$。去掉坐标$i$的投影有$\prod_{j \ne i} \ell_j$个点。在所有$i$的乘积中，每个$\ell_j$出现$d - 1$次。因此右边为$(\ell_1 \cdots \ell_d)^{d-1} = |A|^{d-1}$。

*第二部分.* 设$A_i$是$A$去掉坐标$i$后的投影。$A_i$中的每个点都位于一条方向为$i$的直线上，且该直线与$A$相交。在这条直线上，$A$的最高层和最低层单元各自在方向$i$上有一个自由面。因此至少有$2 \sum_i |A_i|$个自由面。对数是凹函数，所以由@prop:jensen-finite可知，平均值的对数至少等于对数的平均值：
$$ \frac1d \sum_{i=1}^d |A_i| \ge \left( \prod_{i=1}^d |A_i| \right)^{1/d} \ge |A|^{(d-1)/d} . $$
第二步是洛米斯-惠特尼不等式。乘以$2d$。

*第三部分。* 上界是$6 \cdot 27^{2/3} = 54$。边长为 3 的立方体有$6 \cdot 9 = 54$个自由面。所以最小的数是 54。
:::

::: solution exr:shea-three-sums
*第一部分.* 设$T$为所选三元组的集合。不同的和对应不同的三元组，因此$|T| = |A + B + C|$。我们断言$|T_{12}| \le |A + B|$、$|T_{13}| \le |A + C|$和$|T_{23}| \le |B + C|$。则@cor:shea-projections得出$|T|^2 \le |T_{12}| \, |T_{13}| \, |T_{23}|$，从而得证。

先证明第一个命题：映射$(a, b) \mapsto a + b$在$T_{12}$上是单射。设$(a, b, c)$和$(a', b', c')$属于$T$，且$a + b = a' + b'$。三元组$(a', b', c)$与$(a, b, c)$的和相同，而$(a, b, c)$是具有这个和的第一个三元组。因此$(a, b)$不排在$(a', b')$之后。交换两个三元组的角色，可得$(a', b')$不排在$(a, b)$之后。所以这两个有序对相等。

另外两个命题的证明相同。若$a + c = a' + c'$，比较$(a, b, c)$与$(a', b, c')$。第一个三元组不排在第二个之后，因此$a$不排在$a'$之后。由对称性知$a = a'$，进而知$c = c'$。若$b + c = b' + c'$，比较$(a, b, c)$与$(a, b', c')$。

*第二部分。* 在$\mathbb{Z}^3$中考虑。设$A$、$B$和$C$分别有 2、3 和 4 个点，各自位于自己的坐标轴上。那么$A + B + C$是一个有 24 个点的长方体，其余三个和分别有 6、8 和 12 个点。这就是@ex:shea-box，并且$24^2 = 6 \cdot 8 \cdot 12$。
:::

::: solution exr:shea-dual
*第一部分.* 设 $a_i = H(X_i \mid X_1, \ldots, X_{i-1})$。用链式法则按下标顺序展开 $H(X_S \mid X_{[n] \setminus S})$。$i \in S$项的条件为 $X_{[n] \setminus S}$以及 $X_{S \cap [i-1]}$。该条件包含所有 $X_{[i-1]}$，因此该项至多为 $a_i$。因此
$$ \sum_{j=1}^m H(X_{S_j} \mid X_{[n] \setminus S_j}) \le \sum_{j=1}^m \sum_{i \in S_j} a_i \le t \sum_{i=1}^n a_i = t \, H(X_1, \ldots, X_n) . $$
第二步用到$a_i \ge 0$，以及$i$至多属于$t$个集合。

*第二部分。* 这个三元组的熵是 2，其中一个变量的熵是 1。因此，给定第三个变量时，每一对的熵都是 1，总和是 3。取$t = 2$时，右边是 4。

*第三部分.* 考虑所有含有 $k$ 个元素的集合。每个 $i$ 出现在 $t = \binom{n-1}{k-1}$ 个这样的集合中。左边是 $k \binom nk g_k$。由于 $k \binom nk = n \binom{n-1}{k-1}$，我们得到 $g_k \le \frac1n H(X_1, \ldots, X_n) = g_n$。
:::

::: solution exr:shea-cube-boundary
*第一部分。* 设$X$在$A$上均匀分布，因此$H(X) = \log |A|$。固定$i$。若已知$X_{\setminus i}$，则$A$中可能有一个或两个词。若有两个可能，$X_i$是一个等概率比特；若只有一个可能，$X_i$是确定的。因此，$H(X_i \mid X_{\setminus i})$是把词$X$的第$i$个比特翻转后仍在$A$中的概率。在$A$中，翻转后不在$A$中的词，对应$\partial A$中方向为$i$的边。设这样的边有$b_i$条。则
$$ H(X_i \mid X_{\setminus i}) = 1 - \frac{b_i}{|A|} , \qquad \sum_{i=1}^n H(X_i \mid X_{\setminus i}) = n - \frac{|\partial A|}{|A|} . $$
@thm:shea-han-averages中的第一个数满足$g_1 \le g_n$。这说明总和至多是$H(X) = \log |A|$。所以$|\partial A| \ge |A| (n - \log |A|)$。

*第二部分。* 若固定了$r$个比特，则$|A| = 2^{n - r}$。$A$中的一个词恰好落在$A$中，当且仅当这$r$个固定比特中的一个发生了改变。所以$|\partial A| = r |A|$，且$\log \frac{2^n}{|A|} = r$。
:::

::: solution exr:shea-triangle-families
*第一部分。* 三角形的三个顶点中有两个属于同一部分，所以每个三角形在$E_0$中都有一条边。因此对任意$G, G' \in \mathcal{F}$，$G \cap E_0$和$G' \cap E_0$都有公共元素。所以对任意集合$D \subseteq E_0$，集合$D$和$E_0 \setminus D$不会同时出现。$E_0$的$2^{|E_0|}$个子集构成$2^{|E_0| - 1}$个这样的配对，且每对中至多一个出现。

*第二部分。* 把$G$看作$N = \binom n2$位的向量，每一位对应一对顶点。所有划分的$s = |E_0|$都相同。设共有$M$个划分。由对称性，每一对顶点都出现在相同个数$t$个集合$E_0$中。双重计数得$t N = M s$。若$\mathcal{F}$非空，由@cor:shea-projections和第一部分可得
$$ |\mathcal{F}|^t \le \left( 2^{s-1} \right)^M , \qquad \log |\mathcal{F}| \le \frac{M (s - 1)}t = \frac{N (s - 1)}s = N - \frac Ns . $$
我们证明$\frac Ns \ge 2$。当$n = 2k$时，有$N = k (2k - 1)$和$s = 2 \binom k2 = k (k - 1)$，且$k \ge 2$，所以$\frac Ns = 2 + \frac1{k-1}$。当$n = 2k + 1$时，有$N = k (2k + 1)$和$s = \binom k2 + \binom{k+1}2 = k^2$，所以$\frac Ns = 2 + \frac1k$。

*第三部分。* 取所有包含顶点 1、2、3 所成三角形的图。其余$\binom n2 - 3$对顶点可以任意选择。Ellis、Filmus 和 Friedgut 证明了不存在更大的图族[@galvin2014]。因此第二部分的界至多大了 2 倍。
:::

::: solution exr:shea-derangements
*第一部分。* $K_{n,n}$的所有完美匹配都是$n!$个双射。所有度数都是$n$，界为$(n!)^{n/n} = n!$。

*第二部分。* 给顶点编号，使配对 $(i, i)$ 被移除。余下部分的完美匹配就是无不动点的排列。其数量是错排数 $D_n$（@thm:derangement-count）。所有度数均为 $n - 1$，因此上界为 $((n-1)!)^{n/(n-1)}$。当 $n = 4$ 时，有 $D_4 = 9$，上界为 $6^{4/3} = 10.90$。

*第三部分。* 由@prop:ie-derangement-limit，$\frac{D_n}{n!} \to \frac1e$。这个上界除以$n!$是
$$ \frac{(n-1)! \cdot ((n-1)!)^{1/(n-1)}}{n!} = \frac{((n-1)!)^{1/(n-1)}}n . $$
设 $k = n - 1$。将 $\ln k! = \sum_{j \le k} \ln j$ 与 $\ln x$ 的积分比较。由于 $\ln$ 递增，该和介于 $k \ln k - k$ 与 $k \ln k - k + \ln k + 1$ 之间。所以 $\frac1k \ln k! - \ln k \to -1$，且 $(k!)^{1/k} / k \to \frac1e$。另外 $\frac k{k+1} \to 1$。因此上界除以 $n!$ 也趋于 $\frac1e$，而比值趋于 1。
:::

::: solution exr:shea-four-cycles
*第一部分。* $C_4$ 有四个度为 2 的顶点，因此由 @ex:shea-covers 得 $\rho(C_4) = 2$。它到自身有 8 个同构：第一个顶点可以去 4 个位置，然后有 2 种方向。因此至多有 $\frac{(2m)^2}8 = \frac{m^2}2$ 个副本。

*第二部分。* 在 $K_n$ 中，每组 4 个顶点对应 3 个圈，因此共有 $3 \binom n4 = \frac18 n (n-1)(n-2)(n-3)$ 个这样的圈。取 $m = \frac12 n (n - 1)$ 时，上界为 $\frac18 n^2 (n-1)^2$。比值为 $\frac{(n-2)(n-3)}{n (n-1)}$，且它趋于 1。

*第三部分。* 一个 4-圈有两对对边。没有公共顶点的两条边 $\{a, b\}$ 和 $\{c, d\}$ 至多在两个 4-圈中互为对边：另两条边是 $bc$ 和 $da$，或 $bd$ 和 $ca$。因此 4-圈的数目的两倍至多为 $2 \binom m2$，所以 4-圈至多有 $\binom m2 = \frac{m (m - 1)}2$ 个。
:::

::: solution exr:shea-sum-entropy
*第一部分。* 和是两个变量的函数，所以 $H(X + Y) \le H(X, Y) \le H(X) + H(Y)$。第二步取等号当且仅当 $X$ 和 $Y$ 独立。第一步取等号当且仅当该对是和的函数（@prop:entr-functions）。因此等号成立当且仅当 $X$ 和 $Y$ 独立，且所有概率为正的和 $x + y$ 都不同。一个例子是 $X \in \{0, 1\}$ 和 $Y \in \{0, 2\}$。

*第二部分。* 设 $X$ 是整数上的均匀比特，且 $Y = -X$。则 $X + Y = 0$ 必然成立，且 $H(X + Y) = 0 < 1 = H(X)$。

*第三部分。* 给定 $Y = y$ 时，$X + Y$ 的熵等于 $X$ 的熵。因此 $H(X + Y \mid Y) = H(X)$，且由 @thm:entr-conditioning 的第 1 部分，$H(X + Y) = H(X)$ 成立当且仅当 $X + Y$ 与 $Y$ 独立。在条件 $Y = y$ 下，和取值 $s$ 的概率为 $p(s - y)$。独立性意味着对所有的 $s$ 以及 $Y$ 的所有取值 $y, y'$，都有 $p(s - y) = p(s - y')$。记 $x = s - y$。则 $s - y' = x + y - y'$，这正是本题中的条件。
:::

::: solution exr:shea-paths
*第一部分。* 相邻顶点的有序对共有 $2m$ 个。设 $(X_1, X_2)$ 在这些对上均匀分布。则 $X_1$ 取值 $v$ 的概率为 $\deg(v)/(2m)$，$X_2$ 也是如此。给定 $X_1$ 和 $X_2$，设 $X_0$ 是 $X_1$ 的一个均匀邻居，并设 $X_3$ 是 $X_2$ 的一个均匀邻居，使 $X_0$ 只依赖于 $X_1$，而 $X_3$ 只依赖于 $X_2$。有序对 $(X_1, X_0)$ 取值 $(v, u)$ 的概率为 $\frac{\deg(v)}{2m} \cdot \frac1{\deg(v)} = \frac1{2m}$。因此它在 $2m$ 个有序对上均匀分布，$(X_2, X_3)$ 也是如此。因此
$$ H(X_0 \mid X_1) = \log(2m) - H(X_1) , \qquad H(X_3 \mid X_2) = \log(2m) - H(X_2) . $$
链式法则给出
$$ H(X_0, X_1, X_2, X_3) = H(X_1, X_2) + H(X_0 \mid X_1) + H(X_3 \mid X_2) = 3 \log(2m) - H(X_1) - H(X_2) . $$
$H(X_1)$ 和 $H(X_2)$ 都不超过 $\log n$。序列 $(X_0, \ldots, X_3)$ 是一条游走，因此其熵不超过游走条数的对数。这个条数至少为 $\frac{(2m)^3}{n^2}$。

*第二部分。* 从均匀的相邻顶点对 $(X_0, X_1)$ 开始，让每个后续顶点 $X_{i+1}$ 为 $X_i$ 的均匀邻居，它只依赖于 $X_i$。由上可知，每个对 $(X_i, X_{i+1})$ 在 $2m$ 个对上均匀分布。因此游走的熵为 $k \log(2m) - H(X_1) - \cdots - H(X_{k-1})$，且至少有 $\frac{(2m)^k}{n^{k-1}}$ 条游走。若所有度数均为 $r$，则 $2m = n r$，上界为 $n r^k$。这正是游走的条数：$x_0$ 有 $n$ 种选择，每一步有 $r$ 种选择。

*第三部分。* 各顶点的度数为 $1, 2, 2, 1$。从每个顶点出发走一步的游走条数是 $1, 2, 2, 1$。走两步的条数是 $2, 3, 3, 2$，因为把邻居的数目相加；走三步的条数是 $3, 5, 5, 3$。因此共有 16 条三步游走。下界是 $\frac{8 \cdot 27}{16} = 13.5$。三步游走是含三条边的路径的同态，且由 @ex:shea-covers 得 $\rho = 2$。因此上界是 $6^2 = 36$。
:::

::: solution exr:shea-kahn-weights
我们使用如下形式的吉布斯不等式：若 $r$ 是一个分布，$w > 0$ 是权重，其和为 $W$，则 $\sum_x r(x) \log \frac{w(x)}{r(x)} \le \log W$。它由 @lem:entr-gibbs 取权重 $\frac wW$ 得到。等号成立当且仅当 $r = \frac wW$。

设 $Z = \sum_I \lambda^{|I|}$，并设 $I$ 服从分布 $\lambda^{|I|}/Z$。则 $H(I) = \log Z - \mathbb{E}|I| \log \lambda$。设 $A$、$B$、$N(v)$ 和 $q_v$ 如 @thm:shea-kahn 的证明中所述。因此
$$ \log Z = \left( H(I \cap A) + \mathbb{E}|I \cap A| \log \lambda \right) + \left( H(I \cap B \mid I \cap A) + \mathbb{E}|I \cap B| \log \lambda \right) . $$

*第二个括号。* 它至多是$v \in B$上的和，由带条件的次可加性得到。如果$v$的某个邻居属于$I$，则$v$项加 0。否则，设$p$为在给定条件下$v \in I$的概率。则$v$项加上$h(p) + p \log \lambda$，而由吉布斯不等式及权重$\lambda$和 1，这至多为$\log(1 + \lambda)$。因此第二个括号至多为$\sum_{v \in B} q_v \log(1 + \lambda)$。

*第一个括号。* 每个$a \in A$恰好位于$d$个集合$N(v)$中。因此$\mathbb{E}|I \cap A| = \frac1d \sum_v \mathbb{E}|I \cap N(v)|$，并且由Shearer不等式可知，第一个括号至多为
$$ \frac1d \sum_{v \in B} \left( H(I \cap N(v)) + \mathbb{E}|I \cap N(v)| \log \lambda \right) = \frac1d \sum_{v \in B} \sum_{T \subseteq N(v)} r_v(T) \log \frac{\lambda^{|T|}}{r_v(T)} , $$
其中 $r_v$ 是 $I \cap N(v)$ 的分布。略去满足 $r_v(T) = 0$ 的项。

*合并。* 我们有 $q_v = r_v(\emptyset)$。将项 $q_v \log(1 + \lambda) = \frac1d q_v \log(1 + \lambda)^d$ 移入对 $T$ 的求和中。于是空集在求和中$(1 + \lambda)^d$，不再取 $\lambda^0 = 1$；其余集合保持 $\lambda^{|T|}$。所有 $T \subseteq N(v)$ 合起来具有 $\sum_T \lambda^{|T|} = (1 + \lambda)^d$。因此新权重之和为 $2 (1 + \lambda)^d - 1$。吉布斯不等式给出
$$ \log Z \le \frac1d \cdot \frac N2 \log \left( 2 (1 + \lambda)^d - 1 \right) . $$

*等号情形。* 在 $K_{d,d}$ 中，独立集是其中一边的子集，因此 $Z = 2 (1 + \lambda)^d - 1$，这正是 $N = 2d$ 的上界。不交并会使两边相乘。因此 $K_{d,d}$ 的不交副本取到等号。对于 $\lambda = 1$，有不等式 @thm:shea-kahn。
:::

::: solution exr:shea-latin
*第一部分。* 设前 $k$ 行已填好，其中 $0 \le k < n$。对下一行，我们需要从 $n$ 列到 $n$ 个数的双射，且每列不能填它已有的数。在某一列中已有 $k$ 个不同的数，因此该列允许 $n - k$ 个数。这些双射是一个二部图的完美匹配，其中一侧的 $n$ 个顶点度数为 $r = n - k$。由 @thm:shea-bregman，无论前几行如何，这样的完美匹配至多有 $(r!)^{n/r}$ 个。对 $k = 0, \ldots, n - 1$ 求乘积。当 $n = 4$ 时，该上界为 $24 \cdot 6^{4/3} \cdot 2^2 \cdot 1 = 1047$，而实际为 576。

*第二部分。* 由 $\ln 1 + \cdots + \ln (r-1) \le \int_1^r \ln x \, dx = r \ln r - r + 1$，对 $\ln x$ 积分得 $\ln r! \le r \ln r - r + \ln r + 1$。因此
$$ \frac{\ln L_n}{n^2} \le \frac1n \sum_{r=1}^n \frac{\ln r!}r \le \frac1n \sum_{r=1}^n \left( \ln r - 1 + \frac{\ln r + 1}r \right) . $$
$\ln r$ 的和是 $\ln n! \le n \ln n - n + \ln n + 1$。这些分数之和至多为 $(1 + \ln n) \sum_r \frac1r \le (1 + \ln n)^2$。合起来，
$$ \frac{\ln L_n}{n^2} \le \ln n - 2 + \delta_n , \qquad \delta_n = \frac{\ln n + 1 + (1 + \ln n)^2}n , $$
且 $\delta_n \to 0$。换言之，$L_n \le \left( e^{\delta_n} \frac n{e^2} \right)^{n^2}$。
:::

::: solution exr:shea-zhao
*第一部分。* 每条边都连接一个 $u_1$ 副本和一个 $v_2$ 副本。因此该图是二部图，共有 $2N$ 个顶点。$u_1$ 的邻居是那些 $v_2$，其中 $uv$ 是 $G$ 的一条边，这样的邻居有 $d$ 个。$u_2$ 也如此。

*第二部分.* 取 $P$ 和 $Q \setminus P$。它们都是独立集的子集。

*第三部分。* 设 $u_1$ 和 $v_2$ 相邻，且 $u \in P'$、$v \in Q'$。则 $uv$ 是 $G$ 的边，且 $u, v \in W$。集合 $W_1$ 和 $W_2$ 独立，因此 $u$ 与 $v$ 属于不同的集合。若 $u \in W_1$ 且 $v \in W_2$，则定义给出 $u \in P$ 和 $v \in P$。若 $u \in W_2$ 且 $v \in W_1$，则给出 $u \in Q$ 和 $v \in Q$。两种情形都与 $P$ 或 $Q$ 的独立性矛盾。因此这些副本构成独立集。

现在给定这个集合。已知 $P'$ 和 $Q'$，以及 $P' \cup Q' = P \cup Q = W$。因此已知 $W$，从而已知固定的划分 $W_1, W_2$。于是由 $P \cap W_1 = P' \cap W_1$ 和 $P \cap W_2 = Q' \cap W_2$ 得 $P$。同理，由 $Q \cap W_1 = Q' \cap W_1$ 和 $Q \cap W_2 = P' \cap W_2$ 得 $Q$。

*第四部分。* 由第 3 部分，存在从 $i(G)^2$ 个对 $(P, Q)$ 到 $G \times K_2$ 的独立集的单射。对 $G \times K_2$ 的 $2N$ 个顶点用 @thm:shea-kahn，得
$$ i(G)^2 \le i(G \times K_2) \le \left( 2^{d+1} - 1 \right)^{2N/(2d)} . $$
开平方。例如，$G = K_4$ 有 5 个独立集，$K_4 \times K_2$ 是立方体，有 35 个，且 $25 \le 35$。
:::

::: solution exr:shea-cubic-list
这样的图每边有 $k$ 个顶点，其中 $k \le 6$，且 $k \ge 3$。它是一个由 $k \times k$ 个二进制位组成的表格，每行每列恰有三个 1。通过重排行和列，或者交换行与列，一个表格变成另一个，则两表对应同构的图。若图有多个连通分量，还可以对其中一个分量交换两侧。当 $k \le 6$ 时，只有 $K_{3,3}$ 的两个副本不连通，此时交换不改变任何东西。

函数`Cubic`在`examples/P5/shearer`中逐行构建表格，并为每一类保存一个表格。它发现

| 顶点 | 类 | 独立集的数量 | 上界 |
| --- | --- | --- | --- |
| 6 | 1 | 15 | 15 |
| 8 | 1 | 35 | 36.99 |
| 10 | 2 | 84, 83 | 91.23 |
| 12 | 6 | 225, 207, 200, 199, 197, 196 | 225 |

这个上界是$15^{N/6}$。它在6个顶点时由$K_{3,3}$达到，在12个顶点时由它的两个副本达到。对于8个和10个顶点，不存在由$K_{3,3}$的若干副本构成的图，因此最大的数值仍低于该上界。
:::

::: solution exr:shea-lean-projections
设`f`为投射到前两个坐标上的映射，设`T`为集合$(p, q)$中$A$的点对，满足`f p = f q`。步骤`h1`和`h2`通过`f`的纤维来计算$A$和`T`。`h3`中的映射将$((x, y, z), (x, y, z'))$映射到$((x, z), (y, z'))$，由此确定所有坐标。

```lean
import Mathlib.Algebra.Order.Chebyshev
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

open Finset

theorem card_sq_le_projections {α β γ : Type*} [DecidableEq α] [DecidableEq β]
    [DecidableEq γ] (A : Finset (α × β × γ)) :
    A.card ^ 2 ≤ (A.image fun p => (p.1, p.2.1)).card *
      (A.image fun p => (p.1, p.2.2)).card *
      (A.image fun p => (p.2.1, p.2.2)).card := by
  let f : α × β × γ → α × β := fun p => (p.1, p.2.1)
  let T := (A ×ˢ A).filter fun t => f t.1 = f t.2
  have h1 : A.card = ∑ b ∈ A.image f, (A.filter fun p => f p = b).card :=
    card_eq_sum_card_image f A
  have h2 : ∑ b ∈ A.image f, (A.filter fun p => f p = b).card ^ 2 = T.card := by
    rw [card_eq_sum_card_fiberwise (f := fun t => f t.1) (t := A.image f)]
    · refine sum_congr rfl fun b _ => ?_
      rw [sq, ← card_product]
      congr 1
      ext ⟨p, q⟩
      simp only [T, mem_product, mem_filter]
      constructor
      · rintro ⟨⟨hp, h⟩, hq, h'⟩
        exact ⟨⟨⟨hp, hq⟩, h.trans h'.symm⟩, h⟩
      · rintro ⟨⟨⟨hp, hq⟩, h⟩, h'⟩
        exact ⟨⟨hp, h'⟩, hq, h.symm.trans h'⟩
    · intro t ht
      have ht' := mem_filter.1 (mem_coe.1 ht)
      exact mem_coe.2 (mem_image_of_mem f (mem_product.1 ht'.1).1)
  have h3 : T.card ≤ ((A.image fun p => (p.1, p.2.2)) ×ˢ
      (A.image fun p => (p.2.1, p.2.2))).card := by
    refine card_le_card_of_injOn
      (fun t => ((t.1.1, t.1.2.2), (t.2.2.1, t.2.2.2))) ?_ ?_
    · intro t ht
      have ht' := mem_product.1 (mem_filter.1 (mem_coe.1 ht)).1
      exact mem_coe.2 (mem_product.2
        ⟨mem_image_of_mem _ ht'.1, mem_image_of_mem _ ht'.2⟩)
    · rintro ⟨⟨x, y, z⟩, ⟨x₁, y₁, z₁⟩⟩ ht ⟨⟨u, v, w⟩, ⟨u₁, v₁, w₁⟩⟩ hs h
      have ht' := (mem_filter.1 (mem_coe.1 ht)).2
      have hs' := (mem_filter.1 (mem_coe.1 hs)).2
      simp only [f, Prod.mk.injEq] at ht' hs' h ⊢
      obtain ⟨⟨h1, h2⟩, h3, h4⟩ := h
      obtain ⟨a1, a2⟩ := ht'
      obtain ⟨b1, b2⟩ := hs'
      subst a1 a2 b1 b2 h1 h2 h3 h4
      simp
  calc A.card ^ 2
      = (∑ b ∈ A.image f, (A.filter fun p => f p = b).card) ^ 2 := by rw [← h1]
    _ ≤ (A.image f).card * ∑ b ∈ A.image f, (A.filter fun p => f p = b).card ^ 2 :=
        sq_sum_le_card_mul_sum_sq
    _ = (A.image f).card * T.card := by rw [h2]
    _ ≤ (A.image f).card * ((A.image fun p => (p.1, p.2.2)) ×ˢ
          (A.image fun p => (p.2.1, p.2.2))).card := Nat.mul_le_mul_left _ h3
    _ = _ := by rw [card_product, mul_assoc]
```
:::
