---
title: 答案与解法
---

## 自我检测

::: answer chk:sunf-opening
1. 边$12$、$15$、$13$共有顶点1，没有其他公共顶点。共有顶点3的边$13$、$23$、$34$是另一个答案。
2. 集合$\{1, 2\}$、$\{1, 3\}$和$\{1\}$的两两交集都是$\{1\}$。集合$\{1\}$就是核本身，带一片空花瓣。空集与每个集合都不交，所以允许有一片空花瓣。
3. 如果三个新集合的两两交集都等于$K$，那么旧成员的两两交集就是$K \cup \{x\}$。新集合互不相同，而且各有$w - 1$个点，所以这样的集合至多有$f_3(w - 1)$个。
:::

::: answer chk:sunf-lower
1. 把5写成$2 + 3$最好，共有$6 \cdot 20 = 120$个成员。其他写法至多给出$2 \cdot 2 \cdot 20 = 80$个成员。
2. 如果一个副本的两个成员不相交，那么核可以为空，而同一个太阳花的其他成员可能来自别的副本。取$r = 3$和$\mathcal{F} = \{12, 34\}$。它只有两个成员，所以不含三瓣太阳花。两个副本是四个两两不交的对，其中三个构成一朵太阳花。
3. 是的，因为第一个三角形的各部分已经相交。乘积有$9$个成员，它的两个副本有18个成员，小于@ex:sunf-thirty-six中的36个。
:::

::: answer chk:sunf-spread
1. 每个点在45个二元对中的9个里，占比为$\frac 15$。每个二元对只在一个成员里，占比为$\frac{1}{45} \le \frac{1}{25}$。更大的集合不在任何成员里。所以这个族恰好当$\tau \ge \frac 15$时是$\tau$-散布的。
2. 当$\kappa = 1$时，集合$S$必须属于全部9个成员。但没有任何点属于全部9个成员，所以$S = \emptyset$。链就是这个族本身，它和每个族一样是1-散布的。
3. 在步骤2中，要用@eq:sunf-fknp就需要$\emptyset \notin \mathcal{U}$。在步骤4中，位于不相交部分的成员互不相同，因为它们都非空。
:::

::: answer chk:sunf-history
1. $b_3(2047) = 96 \cdot 11 = 1056$且$b_3(2048) = 96 \cdot 12 = 1152$。上界从$1056^{2047}$变成$1152^{2048}$，即乘以因子$1152 \cdot (\frac{12}{11})^{2047}$，约为$10^{80}$。
2. $(w!)^{1/w}$是$1, \dots, w$的几何平均数。下一个数$w + 1$大于这个平均数，所以新的平均数更大。
3. 当$w = 100$时，有$b_3 = 672 > 2^9$，所以新的上界大于$2^{900}$，给出不了任何信息。但$a_3(100) = 75.99 < 2^7$，所以Erdős和Rado的上界小于$2^{700}$，从而给出一个太阳花。
:::

::: answer chk:sunf-delta-systems
1. $S = 3! \cdot 3^3 = 162$，所以 $n_0(3, 2) = 2 + 1 + 1 \cdot 162 = 165$。
2. 例如，二元对$\{1, 2\}$、$\{1, 3\}$、$\{1, 4\}$是一朵有$k + 1 = 3$片花瓣、核为$\{1\}$的太阳花。我们把它们替换为$\{1\}$。此后基中包含$\{1\}$，它是一个有$t = 1$个点的集合，所以证明到步骤2就结束了。（以后的太阳花可能把$\{1\}$作为带空花瓣的成员，此时$\{1\}$被放回作为核。）
3. 在步骤1中，@lem:sunf-kernel需要$\lvert C \rvert < k + 1$。在步骤3中，对$j$的求和到$k$为止。
:::

::: answer chk:sunf-cube
1. 族$\emptyset$、$\{1\}$、$\{1, 2\}$的两两交集为$\emptyset$、$\emptyset$和$\{1\}$。这四个子集都包含$\emptyset$、$\{1\}$、$\{2\}$，它们构成核为$\emptyset$的太阳花。
2. $c = \frac{1}{60}$，所以上界是$4 \cdot 2^{59n/60}$。当$\frac{n}{60} > 2$时它小于$2^n$，也就是当$n > 120$时。
3. 步骤1. 设集合$S$有$a - w$个点。集合$A \setminus S$有$w$个点，只是因为所有$A \in \mathcal{F}_a$都有$a$个点。
:::

::: answer chk:sunf-entropy
1. $H(X) = \log_2 6 = 2.585$且$H(Y) = 1$。给定$Y$时，三个值的概率相同，所以$H(X \mid Y) = \log_2 3 = 1.585$。$(X, Y)$的链式法则成立，因为$X$确定了$Y$和$H(X, Y) = H(X)$。
2. 所有熵$H(X \mid Y = y)$都必须为0。由法则1，这意味着对每个概率为正的$y$，给定$Y = y$时$X$是常数。所以$X$是$Y$的函数，概率为1。
3. 由@prop:sunf-entropy-count，$h(p_1) + \dots + h(p_n) \ge \frac n2$。所以存在某个$i$，使得$h(p_i) \ge \frac 12$。由于$h$在$[0, \frac 12]$上和$h(0.11) < 0.5$处递增，所以$p_i > 0.11$。
:::

::: answer chk:sunf-union-closed
1. 是的，两个不同成员的并只有一个，就是$\{1, 2, 3, 4\}$。每个点属于三个成员中的两个，所以所有频率都是$\frac 23$。
2. 它只在最后用到，用于$H(U) \le \log_2 \lvert \mathcal{F} \rvert$。$U = A \cup B$的所有值都必须是$\mathcal{F}$的成员。
3. 如果有非空成员，那么$p \ge \psi$，所以每个点的频率至少为$\psi$。当$\mathcal{F} = \{\emptyset\}$时，成员中没有点，且$p = 0$。
:::

::: answer chk:sunf-computing
1. 步骤2取$12$。其他的对$13$、$14$和$25$都与它相交。所以$U = \{1, 2\}$。点1属于三个成员，点2属于两个成员，所以$x = 1$。链$\{2\}$、$\{3\}$、$\{4\}$有三个不相交的成员，结果是$12$、$13$、$14$。
2. 它还统计了所有最大的族。如果数值相等，该分支可能还包含一个同样大小的族。
3. 从8个集合中选一个或多个，共有$2^8 - 1 = 255$种选法。当$p = 0.5$时，某点在$j$个集合的并中缺失的概率为$2^{-j}$。所以多数很多集合的并等于$[12]$，或者只缺一两个点，255个并中有很多是相同的。
:::

## 练习题

::: solution exr:sunf-eight-triples
点2属于成员$124$、$236$、$257$、$237$。它们的其他点分别是$14$、$36$、$57$、$37$，前三个互不相交。所以$124$、$236$、$257$是核为$\{2\}$的太阳花。

点3属于$135$、$236$、$346$、$237$，它们的其他点分别是$15$、$26$、$46$、$27$。这里$15$、$46$、$27$互不相交，所以$135$、$346$、$237$是核为$\{3\}$的太阳花。题目说只有两个，所以这就是全部。
:::

::: solution exr:sunf-two-petals
1. 上界是$w! \cdot 1^w = w!$，块族有$1^w = 1$个成员。真值是$f_2(w) = 1$，所以这里下界是精确的。
2. 一。任意两个不同集合虽然大小可能不同，但只有一个两两交集，所以它们构成两瓣太阳花。
3. 先选核，有$\binom nk$种选法；再选两个互不相交的花瓣，每个有$w - k$个点，不计顺序。总数是$\frac 12 \binom nk \binom{n-k}{w-k} \binom{n-w}{w-k}$。条件$n \ge 2w - k$保证两个花瓣都放得下。
:::

::: solution exr:sunf-four-values
四个值的概率相同，所以 $H(A) = \log_2 4 = 2$。

我们有$\mathbb{P}(A_1 = 1) = \frac 34$，所以$H(A_1) = h(\frac 34) = 0.811$。如果$A_1 = 0$，则$A_2 = 0$。如果$A_1 = 1$，则$A_2 = 1$以概率$\frac 23$发生。所以$H(A_2 \mid A_1) = \frac 34 h(\frac 23) = 0.689$。如果$A_2 = 1$，其概率为$\frac 12$，则$A_3$是一枚公平硬币。如果$A_2 = 0$，则$A_3 = 0$。所以$H(A_3 \mid A_1, A_2) = \frac 12$。总和是$0.811 + 0.689 + 0.5 = 2.000$。

$H(A_2) = h(\frac 12) = 1$大于$H(A_2 \mid A_1)$，正如规则3所述。
:::

::: solution exr:sunf-one-or-two
如果 $A$ 包含 1 或 2，那么 $A \cup B$ 也包含 1 或 2。因此该族是并闭的。$[n]$ 的子集不是成员的条件是它既不包含 1 也不包含 2。因此共有 $2^n - 2^{n-2} = 3 \cdot 2^{n-2}$ 个成员。点 1 出现在 $2^{n-1}$ 个子集中，且这些子集都是成员。它的频数是 $\frac{2^{n-1}}{3 \cdot 2^{n-2}} = \frac 23$，2 的情况也相同。点 $i \ge 3$ 出现在每类子集的一半中，因此出现在 $3 \cdot 2^{n-3}$ 个成员中，它的频数是 $\frac 12$。
:::

::: solution exr:sunf-pairs-four
一个没有四瓣向日葵的边对族是这样一个图：其中不存在四条边共用一个顶点，也不存在四条两两不相交的边。

1. 取一个顶点为$1, \dots, 7$的循环，顺序为该顶点，再加上三条边$15$、$26$、$37$。各顶点的度数为3，除了顶点4的度数为2。因此共有$\frac{6 \cdot 3 + 2}{2} = 10$条边。四个互不相交的边需要8个顶点。对于第二个族，取一个四个顶点的完全图，在其中一条边上添加一个新顶点位于该边中点处。此图有5个顶点、7条边，最大度数为3。再添加一个互不相交的三角形。最多有$2 + 1 = 3$条互不相交的边，总共有10条边。
2. 设$\nu \le 3$为最多不相交的边数，设$S$为使得@thm:gmat-tutte-berge中的最小值成立的集合。设$G - S$的连通分量为$C_1, \dots, C_q$，并定义$s_i = \lfloor \frac{\lvert C_i \rvert}{2} \rfloor$。顶点数为$\lvert S \rvert + \sum \lvert C_i \rvert$，且$\lvert C_i \rvert = 2s_i$或$2s_i + 1$，其中$2 s_i + 1$恰好对应奇数连通分量。因此该公式说明
$$ \nu = \lvert S \rvert + s_1 + \dots + s_q . $$
至多$3 \lvert S \rvert$条边相交于$S$。一个具有$s_i = 0$的连通分量没有边。具有$s_i = 1$时，最多有3个顶点和3条边。具有$s_i = 2$时，最多有5个顶点，因此至多$\lfloor \frac{15}{2} \rfloor = 7$条边。具有$s_i = 3$时，最多有7个顶点，至多$\lfloor \frac{21}{2} \rfloor = 10$条边。若某些$s_i = 3$，则$S$为空，其余所有$s_j$均为0，至多有10条边。若某些$s_i = 2$，则其余部分至多为1，因此至多有$7 + 3 = 10$条边。否则至多有$3 \nu \le 9$条边。
:::

::: solution exr:sunf-disjoint-spread
1. 一个非空集合$T$至多属于一个成员，且当且仅当它是某个成员的子集时，恰好属于一个成员。因此该条件是$\frac 1m \le \tau^j$对于$j = 1, \dots, w$。若$\tau \le 1$，则最强的条件是针对$j = w$的。所以最小的$\tau$是$m^{-1/w}$。
2. 依次选取$\mathcal{H}$中两两不相交的成员，尽可能多地进行选择，假设这一过程以$s \le r - 1$个成员结束。它们的并集$U$至多包含$(r-1)w$个点，且$\mathcal{H}$中的每一个成员都与$U$相交。但每个点最多属于$\frac 1\kappa$个成员。因此，至多有$\frac{(r-1)w}{\kappa} < 1$个成员与$U$相交，矛盾。
3. 假设一个$w$-均匀族包含超过$((r-1)w)^w$个成员。我们可以把它看作有限族。由于不等式是严格的，对某个$\kappa > (r-1)w$，它也包含超过$\kappa^w$个成员。根据@lem:sunf-spread-link，它有一个$\frac 1\kappa$-扩散链接$\mathcal{F}_S$，其中的集合大小为$w' = w - \lvert S \rvert \ge 1$。由于$\kappa > (r-1)w \ge (r-1)w'$，第2部分给出该链接中$r$个两两不相交的成员。加上$S$，它们就构成一个太阳花。界限$(r-1)^w w^w$比$(r-1)^w w!$大，二者之比小于$e^w$倍。原因是单个点的链接中的集合更小，而 Erdős 和 Rado 的证明正是利用了这一点。
:::

::: solution exr:sunf-threshold-two
1. 当$r = 2$时，根为$a_2(w) = (w!)^{1/w} > \frac we$和$b_2(w) = 64 (\lfloor \log_2 w \rfloor + 1)$。当$1024 \le w \le 2047$时，有$b_2(w) = 704$，并且对$w \ge 1914$有$\frac we > 704$，因为$704 e = 1913.6\ldots$。当$2048 \le w \le 4095$时，有$b_2(w) = 768$和$768 e = 2087.6\ldots$。因此在这个范围内，当$w \ge 2088$时，新的界更小。当$2^j \le w < 2^{j+1}$且$j \ge 12$时，
$$ \frac{a_2(w)}{b_2(w)} > \frac{2^j}{64 \, e \, (j + 1)} \ge \frac{4096}{64 \cdot 13 \, e} > 1.8 , $$
因为$\frac{2^j}{j+1}$随$j$增加。
2. 函数`Crossings(2, 4096)`给出 1909、2048 和 2083。因此新的界在$1909 \le w \le 2047$和$w \ge 2083$时更小。
3. $f_2(w) = 1$ 对所有 $w$ 成立。这两个界限都与事实相去甚远。如果一个上界比另一个上界更好，这并不能说明它离真实值有多近。
:::

::: solution exr:sunf-lower-twelve
1. 这些积木给出$2^{12} = 4096$个集合。6个含6对的因子给出$6^6 = 46656$，4个含20个三元组的因子给出$20^4 = 160000$。上界是$12! \cdot 2^{12} = 1.96 \cdot 10^{12}$。
2. 写成$w = 3q + s$，其中$s \in \{0, 1, 2\}$。由@eq:sunf-product可知，$f_3(w) \ge 20^q f_3(s) = 20^{w/3} \cdot \frac{f_3(s)}{20^{s/3}}$。最后一个因子在$s = 0$时为1，在$s = 1$时为$\frac{2}{2.7144\ldots} = 0.736\ldots$，在$s = 2$时为$\frac{6}{7.368\ldots} = 0.814\ldots$。
3. 当$w$为偶数时，我们得到$f_4(w) \ge 10^{w/2} = (\sqrt{10})^w$和$\sqrt{10} = 3.162\ldots > 3$。
:::

::: solution exr:sunf-small-member
1. 映射$A \mapsto A \cup \{a\}$将不含$a$的成员映射到含$a$的成员，且在此范围内是单射的。因此，至少有一半的成员包含$a$。
2. 设$N_0$、$N_a$、$N_b$、$N_{ab}$为满足$A \cap \{a, b\}$等于$\emptyset$、$\{a\}$、$\{b\}$、$\{a, b\}$的$A$类成员的数量。映射$A \mapsto A \cup \{a, b\}$将第一类成员单射地映射到最后一类成员，因此$N_0 \le N_{ab}$。具有$a$的成员数量加上具有$b$的成员数量是
$$ (N_a + N_{ab}) + (N_b + N_{ab}) \ge N_a + N_b + N_{ab} + N_0 = \lvert \mathcal{F} \rvert . $$
所以两个数中的一个至少是$\frac 12 \lvert \mathcal{F} \rvert$。
:::

::: solution exr:sunf-union-entropy
变量$A_1, \dots, A_n$相互独立。由链式法则和规则3中的等式，得$H(A) = n \, h(p)$。一个点不在$A \cup B$中的概率为$(1-p)^2$，不同点之间相互独立。因此$H(A \cup B) = n \, h((1-p)^2)$。

函数$h$关于$\frac 12$对称，且在$[0, \frac 12]$上递增。因此，$h(u) > h(p)$成立当且仅当$u$严格介于$p$和$1 - p$之间。令$u = (1-p)^2$，则$u < 1 - p$。若$p \ge \frac 12$，则$u < 1 - p \le p$，条件不成立。若$p < \frac 12$，条件为$(1-p)^2 > p$，即$p^2 - 3p + 1 > 0$。这个多项式的较小零点为$\frac{3 - \sqrt 5}{2} = \psi$，较大零点大于1。因此当$0 < p < 1$时，条件为$p < \psi$。由于$\psi < \frac 12$，结果在两种情形下都成立。
:::

::: solution exr:sunf-small-n
一个$(k-1)$-集$D$的星有$n - k + 1$个成员。一个固定$k + 1$点集合的所有$k$-子集构成的族有$k + 1$个成员，其中两个成员共享$k - 1$个点。因此这两个数都会出现。

设$\mathcal{F}$是一个$(k-1)$-相交族，且不包含在任何一个星中。那么它有两个不同的成员$A$和$B$。设$D = A \cap B$，这是一个有$k - 1$个点的集合，并设$A = D \cup \{a\}$，$B = D \cup \{b\}$。设$C$是一个不含$D$的成员。它遗漏一个点$z \in D$。由于$\lvert C \cap A \rvert \ge k - 1$，集合$C$包含$A$的所有其他点，也包含$B$的所有其他点。因此$C = (D \setminus \{z\}) \cup \{a, b\}$，而这是$(k+1)$-集$A \cup B$的子集。

至少存在一个这样的成员$C$。现在设$E$是一个包含$D$的成员，$E = D \cup \{e\}$。那么$E \cap C$至少有$k - 1$个点。集合$D \cap C$只有$k - 2$个点，所以$e \in C$，且$e \in \{a, b\}$。因此$E$是$A$或$B$。所以所有成员都包含在$A \cup B$中，且至多有$k + 1$个。

星不是最大的，当且仅当$n - k + 1 < k + 1$，也就是当$n < 2k$时。这与$t = k - 1$时$(t+1)(k-t+1) = 2k$的数值一致。
:::

::: solution exr:sunf-intersections
设$\mathcal{F} = \{[n] \setminus A : A \in \mathcal{G}\}$为补集族。$A \cap B$的补集是补集的并。因此$\mathcal{F}$是并封闭的，当且仅当$\mathcal{G}$对交运算封闭。这两个族大小相同，并且$\mathcal{F}$有非空成员，当且仅当$\mathcal{G}$有不同于$[n]$的成员。一个点在$\mathcal{F}$中的频率为$p$，它在$\mathcal{G}$中的频率为$1 - p$。

1. 由@thm:sunf-gilmer可知，某点在$\mathcal{F}$中的频率至少为$\psi$。它在$\mathcal{G}$中的频率至多为$1 - \psi = 0.61803\ldots < 0.6181$。
2. 猜想：在$[n]$的每一个对交封闭、且含有不同于$[n]$的成员的子集族中，$[n]$的某个点至多出现在一半的成员中。由第一段可知，这就是 Frankl 关于$[n]$的子集族的猜想。对于任意有限的并封闭族（其集合都是有限集），如果我们把其并集中的点命名为$1, \dots, n$，它就成为这样的族。
:::

::: solution exr:sunf-equality
若$x = 0$或$y = 0$，则两边都是0，因此等式成立。设$x, y > 0$，$x = e^{-s}$，$y = e^{-t}$，$u = \frac{s+t}{2}$。该引理的证明有两步：$f(2u) \ge \varphi f(u)$和$f(u) \ge \frac 12 (f(s) + f(t))$。引理中的等式成立当且仅当这两步都取等号。

第一个等式成立，当且仅当$e^{-u}$等于$\lambda$或1时，依据@lem:sunf-entropy-inequality。在第二个式子中，$f$是严格凹的，因为级数中的项$-\frac 12 e^{-t}$是严格凹的，其余各项均为凹函数。因此等式成立当且仅当$s = t$，即当$x = y$时。于是$x = y = e^{-u}$。所以所有配对都是$(x, y)$与$xy = 0$，以及$(\lambda, \lambda)$和$(1, 1)$这两组配对。
:::

::: solution exr:sunf-log-frequency
设$N$为非空成员的个数，因此$N \ge m - 1 \ge 1$。所有成员都是有限集，它们的并集是有限集，且每个非空成员都与该并集相交。因此存在一个具有这一性质的最小集合$T$。设$t \in T$。由于$T \setminus \{t\}$不与每个非空成员相交，所以存在一个成员$A_t$，使得$A_t \cap T = \{t\}$。对每个非空集合$R \subseteq T$，所有满足$t \in R$的集合$A_t$的并集是$\mathcal{F}$的一个成员，并且它与$T$的交集恰好是$R$。因此至少有$2^{\lvert T \rvert} - 1$个非空成员，且$\lvert T \rvert \le \log_2(N + 1)$。

每个非空成员都含有$T$中的一个点。因此，$T$中某个点属于至少$\frac{N}{\lvert T \rvert} \ge \frac{N}{\log_2(N+1)}$个成员。函数$\frac{z}{\log_2(z+1)}$在$z > 0$上递增，因为$\log_2(z + 1)$是凹函数且在$z = 0$处为0。结合$N \ge m - 1$可得界$\frac{m-1}{\log_2 m}$。
:::

::: solution exr:sunf-kernel-size
对于集合$S \subseteq [n]$，设$d(S)$为包含$S$的成员个数。设$\lvert S \rvert = i \le l$和$d(S) > 0$。链接$\mathcal{F}_S$中没有$r$个两两不相交的成员：否则，由$k - i \ge 1$可知它们互不相同，而与$S$一起将构成一个核为$S$的太阳花，其核至多有$l$个点。尽可能多地选取链接中两两不相交的成员，这样的成员至多有$r - 1$个，它们的并集$U$至多有$(r-1)(k-i)$个点。链接中的每个成员都与$U$相交。所以
$$ d(S) \le \sum_{x \in U} d(S \cup \{x\}) \le (r-1)(k-i) \, \max_{x \notin S} d(S \cup \{x\}) . $$
从$S = \emptyset$开始，并用它来得到$i = 0, 1, \dots, l$。然后
$$ \lvert \mathcal{F} \rvert = d(\emptyset) \le (r-1)^{l+1} \, k(k-1) \cdots (k-l) \, \max_{\lvert S \rvert = l+1} d(S) . $$
一个有$l + 1$个点的集合包含在$\binom{n-l-1}{k-l-1}$个$k$-集合中，且$k (k-1) \cdots (k-l) = \frac{k!}{(k-l-1)!}$。

在此例中，取所有包含一个固定的$l + 1$点集的$k$-集合。任意两个集合的交都至少有$l + 1$个点，因此不存在核更小的太阳花。这个集合族有$\binom{n-l-1}{k-l-1}$个成员，当$k$和$l$固定时，其数量级为$n^{k-l-1}$。
:::

::: solution exr:sunf-infinite
1. 我们对$w$进行归纳。如果该族中有无穷多个两两不相交的成员，那么它们构成一个核为空的无限太阳花。当$w = 1$时，这种情况总是成立。否则，逐个选取两两不相交的成员，这一过程在有限步后停止，得到一个有限的并集$U$，且每个成员都与$U$相交。（如果它永不停止，就会有无穷多个不相交的成员。）由于$U$是有限的，而该族是无限的，因此某个$x \in U$属于无穷多个成员。由所有包含$\{x\}$的成员构成的链接是一个由$(w-1)$元集组成的无限族。由归纳法，它包含一个无限太阳花，我们把$x$加到它的每个成员上。
2. 取集合$[k] = \{1, \dots, k\}$，其中$k \ge 1$。对$i < j < l$，有$[i] \cap [j] = [i]$和$[j] \cap [l] = [j]$，且二者不同。因此其中没有三个成员构成太阳花。
:::

::: solution exr:sunf-nearly-closed
我们写作 $\rho = \frac mn$。对于大的 $n$，有 $\psi + n^{-1/3} \le \rho \le \psi + 2n^{-1/3} < \frac 12$。

1. 设$Z$服从二项分布，参数为$n$和$\rho$。商$\frac{\mathbb{P}(Z = a+1)}{\mathbb{P}(Z = a)} = \frac{(n-a) \rho}{(a+1)(1-\rho)}$至少为1当且仅当$a + 1 \le (n+1) \rho = m + \rho$，即当$a \le m - 1$时成立。因此$m$是$n + 1$个取值中最可能的一个，并且
$$ \frac{1}{n+1} \le \mathbb{P}(Z = m) = \binom nm \rho^m (1-\rho)^{n-m} = \binom nm 2^{-h(\rho) n} . $$
2. $\mathcal{F}_2$的各个成员的补集至多有$\psi n$个点。由@ex:sunf-binomial-sum得$\lvert \mathcal{F}_2 \rvert \le 2^{h(\psi) n}$。设$\gamma$是一个具有$\psi < \gamma < \frac 12$的数。函数$h$在$[\psi, \gamma]$上是凹且递增的，因此对所有充分大的$n$有$h(\rho) - h(\psi) \ge h'(\gamma) (\rho - \psi) \ge h'(\gamma) \, n^{-1/3}$，且满足$h'(\gamma) > 0$。由第1部分
$$ \frac{\lvert \mathcal{F}_2 \rvert}{\lvert \mathcal{F}_1 \rvert} \le (n+1) \, 2^{-h'(\gamma) \, n^{2/3}} \to 0 . $$
3. 由第2部分，$A$和$B$都落在$\mathcal{F}_1$中的概率趋于1。因此，设$A$和$B$为相互独立的均匀随机$m$-集。那么$\lvert A \cap B \rvert$是$n$个指示变量之和，每个点对应一个，每个变量的均值都是$\rho^2$。对两个不同的点，它们的指示变量之积的均值为$\big( \frac{m(m-1)}{n(n-1)} \big)^2 \le \rho^4$，因此所有协方差都不大于0。所以$\lvert A \cap B \rvert$的方差以及$\lvert A \cup B \rvert = 2m - \lvert A \cap B \rvert$的方差都不超过$n \rho^2 (1 - \rho^2) \le \frac n4$。$\lvert A \cup B \rvert$的均值为$n (2\rho - \rho^2) = n \big( 1 - (1-\rho)^2 \big)$。令$\delta = \rho - \psi \ge n^{-1/3}$。由@eq:sunf-golden，$1 - \rho = \lambda - \delta$和$1 - \lambda^2 = 1 - \psi$，所以
$$ 1 - (1-\rho)^2 = 1 - \psi + 2 \lambda \delta - \delta^2 \ge 1 - \psi + \delta , $$
因为对较大的$n$有$2\lambda - 1 > 0.2 \ge \delta$。所以均值至少为$(1 - \psi) n + n^{2/3}$。由切比雪夫不等式，$\lvert A \cup B \rvert < (1 - \psi) n$的概率至多为$\frac{n/4}{n^{4/3}} \to 0$。否则$A \cup B \in \mathcal{F}_2$。
4. $[n]$的每个排列都把$\mathcal{F}$映射到自身，因此所有频率都相等。在$\mathcal{F}_1$中，一个点的频率为$\frac mn = \rho \to \psi$。$\mathcal{F} \setminus \mathcal{F}_1$中的成员至多占该族的比例$\frac{\lvert \mathcal{F}_2 \rvert}{\lvert \mathcal{F}_1 \rvert} \to 0$，因此$\mathcal{F}$中的频率有相同的极限。
:::

::: solution exr:sunf-six-points
1. 包含相同一对元素的三个成员构成一个以该对为核的向日葵。因此，每一对最多出现在两个成员中。每个成员包含三对。所以 $3 \lvert \mathcal{F} \rvert \le 2 \cdot 15$。
2. 调用`Largest(Subsets(6, 3), 3)`得到一个有10个成员的族以及所有这类族的个数12。其中一个是
$$ 123, \; 124, \; 135, \; 146, \; 156, \; 236, \; 245, \; 256, \; 345, \; 346 . $$
$[6]$中的两个三元组仅在彼此互为补集时才互不相交。十名成员的补集分别是$456$、$356$、$246$、$235$、$234$、$145$、$136$、$134$、$126$、$125$，其中没有一个是原成员。
3. 由第2部分，任意两个成员都相交，所以在不相交的底集上取两份副本，也不会有3个花瓣的太阳花。它们共有20个成员。
:::

::: solution exr:sunf-lean
在第2部分中，删除`a`的映射是从包含`a`的成员到不包含`a`的成员的双射。它的逆映射插入`a`。

```lean
/-- The family of all subsets of a finite set is closed under unions. -/
theorem union_mem_powerset {α : Type*} [DecidableEq α] (X : Finset α) :
    ∀ s ∈ X.powerset, ∀ t ∈ X.powerset, s ∪ t ∈ X.powerset := by
  intro s hs t ht
  exact Finset.mem_powerset.mpr
    (Finset.union_subset (Finset.mem_powerset.mp hs) (Finset.mem_powerset.mp ht))

/-- Each point lies in exactly half of the subsets. -/
theorem two_mul_card_containing {α : Type*} [DecidableEq α] (X : Finset α) (a : α)
    (ha : a ∈ X) : 2 * (X.powerset.filter (a ∈ ·)).card = X.powerset.card := by
  have h : (X.powerset.filter (a ∈ ·)).card = (X.powerset.filter (a ∉ ·)).card := by
    refine Finset.card_bij' (fun s _ => s.erase a) (fun s _ => insert a s) ?_ ?_ ?_ ?_
    · intro s hs
      rw [Finset.mem_filter, Finset.mem_powerset] at hs ⊢
      exact ⟨(Finset.erase_subset a s).trans hs.1, Finset.notMem_erase a s⟩
    · intro s hs
      rw [Finset.mem_filter, Finset.mem_powerset] at hs ⊢
      exact ⟨Finset.insert_subset ha hs.1, Finset.mem_insert_self a s⟩
    · intro s hs
      exact Finset.insert_erase (Finset.mem_filter.mp hs).2
    · intro s hs
      exact Finset.erase_insert (Finset.mem_filter.mp hs).2
  have := Finset.card_filter_add_card_filter_not (s := X.powerset) (a ∈ ·)
  omega
```
:::
