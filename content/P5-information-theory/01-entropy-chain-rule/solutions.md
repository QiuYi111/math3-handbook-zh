---
title: 答案与解法
---

## 自我检测

::: answer chk:entr-opening
1. 按概率$\frac12$、$\frac14$、$\frac18$的顺序依次询问三匹马。问题数分别是 1、2、3，平均为$\frac12 + \frac24 + \frac38 + \frac38 = 1.75$。总和中的各项相同，所以也是 1.75。

2. 每个获胜者恰好需要 3 个问题，所以平均是 3 个。第一个答案是“是”的概率为$\frac{15}{16}$。这个答案很容易猜到，所以这个问题提供的信息很少。

3. 答案是“否”的概率为$\frac{15}{16}$。它几乎总是留下四匹马 1 到 4。
:::

::: answer chk:entr-variables
1. 将第一行除以 0.5：1、2 和 3 的概率分别为 0.6、0.2 和 0.2。

2. 分布只有一个，字母$x_0$的概率为 1。该变量与每个其他变量$Y$相互独立，因为$\mathbb{P}(X = x_0, Y = y) = \mathbb{P}(Y = y)$。

3. 若$p(x^n) = 0$，则单词以$x^{i-1}$开头时概率可以为 0。此时$p(x_i \mid x^{i-1})$没有定义。
:::

::: answer chk:entr-entropy
1. $\frac12 \cdot 1 + \frac14 \cdot 2 + \frac18 \cdot 3 + \frac18 \cdot 3 = 1.75$位。

2. 左边是$\log 2 = 1$。右边是$\frac12 \log 4 + \frac12 \log 4 = 2$。支持集外的两个字母不参与求和，但它们占了$q$总和的一半。

3. 其中一个取值的概率为 1。

4. 是的。公平抛一次硬币有 1 比特熵。设一个变量有 1000 个取值。其中一个取值的概率为 0.999，其余每个取值的概率为$0.001/999$。其熵为$0.999 \log \frac1{0.999} + 0.001 \log 999000 = 0.0014 + 0.0199 = 0.021$。
:::

::: answer chk:entr-chain-rule
1. $Y$是$X$的函数，所以$H(Y \mid X) = 0$且$H(X, Y) = H(X) = \log 6 = 2.585$。由于$H(Y) = 1$，第 1 部分给出$H(X \mid Y) = 1.585 = \log 3$：给定$Y$时，三个结果等可能。

2. 是的，由第 1 部分可知，因为$H(Y \mid X)$是熵的平均值，所以至少为 0。

3. 那么对每个$i$，$X_i$是$X_1$的函数；对每个$n \ge 1$，$H(X^n) = 1$成立。例题的公式与此一致，因为$h(1) = 0$。
:::

::: answer chk:entr-conditioning
1. 左边是$H(X \mid Y) = 0$，右边是$H(X) = 1$。

2. 不。那么平均值$H(X \mid Y)$会大于$H(X)$，这与@thm:entr-conditioning矛盾。

3. 平方函数在支撑集上是一对一的，当且仅当$-1$和$1$不同时在支撑集中。所以条件是$p(-1) = 0$或$p(1) = 0$。

4. 独立抛掷的熵为 $1 + 1 = 2$（@cor:entr-subadditivity）。
:::

::: answer chk:entr-axioms
1. 将一个字母和另外八个字母分为两组：$H = 1 + \frac12 \cdot 0 + \frac12 \log 8 = 2.5$。

2. 各组的分布是确定在一个字母上的分布，组内的分布也是如此。所以对这个值$F$，有$F = F + 1 \cdot F$，且$F = 0$。

3. 连续性。分布$(1 - t, t)$对每个满足$0 < t < 1$的$t$取值为$\log 2 = 1$，但在$t = 0$处取值为 0。分组规则也失效：对$(\frac12, \frac14, \frac14)$，其值为$\log 3$，但两步计算得到$1 + \frac12$。
:::

::: answer chk:entr-concavity
1. 两者熵均为 0，因此下界是 0，上界是 $h(\frac14) = 0.811$。支持集互不相交，所以混合分布的熵等于上界。

2. 含有$\lambda = \frac12$的混合物是$(\frac12, \frac12)$，熵为1。由@thm:entr-concave得，$1 \ge \frac12 h(p) + \frac12 h(1 - p) = h(p)$。

3. 两个字母交换各自的概率，熵保持不变。
:::

::: answer chk:entr-coins
1. 根节点有一个对应第一个字母的叶子，还有一个第二节点。这个节点有一个对应第二个字母的叶子，还有一个第三节点；第三节点有两个叶子，分别对应最后两个字母。平均深度为$\frac12 + \frac24 + \frac38 + \frac38 = 1.75$，等于这个分布的熵。

2. $\frac38$的各位数字给出$\frac24 + \frac38 = \frac78$，$\frac58$的各位数字给出$\frac12 + \frac38 = \frac78$。平均需要 1.75 次翻转，而熵为 0.954。

3. 带严格符号的$p < 2^{-(m-1)}$对无限形式不成立。对于$p = \frac12 = 0.0111\ldots$，第一个数字 1 在第$m = 2$位，且$p = 2^{-(m-1)}$。无限形式还会给出更大的树：对于分布$(\frac12, \frac12)$，它平均需要 3 次翻转，而不是 1 次。
:::

## 练习题

::: solution exr:entr-loaded-die
由定义可知，$H = \frac12 \log 2 + 5 \cdot \frac1{10} \log 10 = \frac12 + \frac12 \cdot 3.322 = 2.161$位。

用分组规则，取两组$\{6\}$和$\{1, 2, 3, 4, 5\}$。每组的概率总和都是$\frac12$，第二组在五个字母上均匀分布。所以$H = 1 + \frac12 \log 5 = 1 + 1.161 = 2.161$。由于$\log 6 = 2.585$，损失为 0.424 比特。
:::

::: solution exr:entr-heads
两次抛掷时，分布为$(\frac14, \frac12, \frac14)$，且$H(K) = \frac14 \cdot 2 + \frac12 \cdot 1 + \frac14 \cdot 2 = 1.5$。

三次抛掷时，分布为$(\frac18, \frac38, \frac38, \frac18)$，且$H(K) = \frac28 \cdot 3 + \frac68 \log \frac83 = 0.75 + 0.75 \cdot 1.415 = 1.811$。

正面朝上的次数是抛掷结果的函数，而这个函数不是一对一的：$HT$和$TH$的正面次数相同。所以由@prop:entr-functions，$H(K)$小于抛掷结果的熵，后者为 2 或 3。
:::

::: solution exr:entr-function-equality
立方函数是一对一的，所以$H(X^3) = H(X) = \log 5 = 2.322$。

平方函数的取值为 0、1 和 4，概率分别为$\frac15$、$\frac25$、$\frac25$。所以$H(X^2) = \frac15 \log 5 + \frac45 \log \frac52 = 1.522$。由@prop:entr-functions得$H(X \mid X^2) = 2.322 - 1.522 = 0.8$。按定义也可得到：以概率$\frac45$，平方值是 1 或 4，此时符号是一个公平的比特。

等号成立当且仅当平方函数在支撑集上是一对一的。因此，$1$和$-1$中至多有一个有正概率，$2$和$-2$中也至多有一个有正概率。
:::

::: solution exr:entr-sum-pair
映射$(x, y) \mapsto (x, x + y)$是一对一的，因为$y = (x + y) - x$。所以由@prop:entr-functions，$H(X, X + Y) = H(X, Y)$，而由独立性，它等于$H(X) + H(Y)$。

对于两个骰子，$H(X, X + Y) = 2 \log 6 = 5.170$。链式法则给出$H(X \mid X + Y) = H(X, X + Y) - H(X + Y) = 5.170 - 3.274 = 1.896$比特。
:::

::: solution exr:entr-submodular
由链式法则可知，$H(X, Y, Z) - H(Y, Z) = H(X \mid Y, Z)$和$H(X, Y) - H(Y) = H(X \mid Y)$。因此该结论为$H(X \mid Y, Z) \le H(X \mid Y)$，这是@thm:entr-conditioning的第2部分。

当且仅当对于每个$y$满足$p(y) > 0$的情况，变量$X$和$Z$在给定$Y = y$的条件分布下相互独立时，等式成立。
:::

::: solution exr:entr-twelve-coins
1. 设$X$为情况，在 24 个值上均匀分布。两次称重的结果$R_1$和$R_2$各有三个取值，即使第二次称重依赖于第一次的结果也是如此。所以由@thm:entr-bounds，$H(R_1, R_2) \le \log 9$。如果它们能确定$X$，那么$X$是$(R_1, R_2)$的函数，于是$\log 24 = H(X) \le \log 9$，这是错的。

2. 第一次称重后还剩两次称重。两次称重最多有 9 种结果组合，所以每个结果后最多剩下 9 种情况。假设第一次称重比较的两组大小不同，且重量差小于一枚真币的重量，那么在全部 24 种情况下，硬币较多的一侧都会下沉。于是剩下 24 种情况，超过了 9 种。因此两组大小相同$k$。结果“左边较重”留下$2k$种情况：左边有一枚重币，或右边有一枚轻币。结果“平衡”留下剩下的硬币对应的$2(12 - 2k)$种情况。所以$2k \le 9$且$24 - 4k \le 9$。前者给出$k \le 4$，后者给出$k \ge 3.75$。因此$k = 4$。

3. 将硬币编号为1到12，并进行比较

- 首先：1，2，3，4 与 5，6，7，8；
- 第二次：1、9、10、11 与 3、4、7、8；
- 第三次：4、7、11、12 与 2、6、8、9。

如果左边较重，写$+$；如果右边较重，写$-$；相等写 0。如果硬币 1 到 12 依次为重币，则三次结果为
$$ {+}{+}0, \; {+}0{-}, \; {+}{-}0, \; {+}{-}{+}, \; {-}00, \; {-}0{-}, \; {-}{-}{+}, \; {-}{-}{-}, \; 0{+}{-}, \; 0{+}0, \; 0{+}{+}, \; 00{+} . $$
如果是轻币，所有符号都反过来。这 12 个词和它们各自的 12 个反写词都不相同，所以结果能确定是哪个硬币，以及它是重还是轻。程序会检查这个列表。熵为$\log 24 = 4.585$比特，三次称重最多能给出$3 \log 3 = 4.755$。所以几乎没有浪费的空间。
:::

::: solution exr:entr-given-mean
设$a = \frac{\mu}{1 + \mu}$，所以$0 < a < 1$；又设对$k = 0, 1, 2, \ldots$，有$q(k) = (1 - a) a^k$。由几何级数可知这是一个分布。由@lem:entr-gibbs，
$$ H(X) \le \sum_k p(k) \Big( \log \frac1{1 - a} + k \log \frac1a \Big) = \log \frac1{1 - a} + \mu \log \frac1a . $$
这里 $\frac1{1 - a} = 1 + \mu$ 和 $\frac1a = \frac{1 + \mu}\mu$。因此右边是 $\log(1 + \mu) + \mu \log(1 + \mu) - \mu \log \mu$，正如所声称的那样。它是有限的，所以 $H(X)$ 是有限的，并且等式恰好对 $p = q$ 成立。$q$ 的均值是 $\frac{a}{1 - a} = \mu$，所以 $q$ 是允许的规律之一。

当$\mu = 1$时，这个界是2比特，且$q(k) = 2^{-k-1}$是一枚公平硬币在出现正面之前出现反面的次数的规律。
:::

::: solution exr:entr-sum
给定$Y = y$，变量$X + Y$是$X + y$。由独立性，给定$Y = y$时$X$的条件规律是$X$的规律，而加上$y$只是重新命名了字母。所以对每个满足$p(y) > 0$的$y$，都有$H(X + Y \mid Y = y) = H(X)$，且$H(X + Y \mid Y) = H(X)$。由@thm:entr-conditioning可得$H(X + Y) \ge H(X + Y \mid Y) = H(X)$。交换$X$与$Y$，得到$H(X + Y) \ge H(Y)$。

设$X$是从$\{0, 1\}$中等可能选取的，并设$Y = -X$。则$H(X) = H(Y) = 1$，但$X + Y = 0$是必然的，所以$H(X + Y) = 0$。
:::

::: solution exr:entr-determined
1. $H(Y \mid X)$是若干非负项$p(x) H(Y \mid X = x)$之和。它恰好为0当且仅当对每个满足$p(x) > 0$的$x$，都有$H(Y \mid X = x) = 0$。由@thm:entr-bounds可知，这意味着给定$X = x$时，$Y$的某个取值$f(x)$具有条件概率1。取这些值，并对其他$x$取$f$的任意值。则$\mathbb{P}(Y = f(X)) = \sum_x p(x) \cdot 1 = 1$。反之，若$\mathbb{P}(Y = f(X)) = 1$，则对每个满足$p(x) > 0$的$x$，都有$\mathbb{P}(Y = f(x) \mid X = x) = 1$，因为否则总和$\sum_x p(x) \, \mathbb{P}(Y = f(x) \mid X = x)$就会小于1。所以每个条件规律都是必然规律，且$H(Y \mid X) = 0$。

2. 这对至少和它的第一部分一样不确定，也在某个条件下成立。因此，根据链式法则的第3部分和@thm:entr-conditioning的第2部分，
$$ H(X \mid Z) \le H(X, Y \mid Z) = H(Y \mid Z) + H(X \mid Y, Z) \le H(Y \mid Z) + H(X \mid Y) . $$

3. 则$H(X \mid Z) = 0$。用语言表述：如果$X$是$Y$的函数，且$Y$是$Z$的函数，两者概率均为1，则$X$是$Z$的函数，概率为1。
:::

::: solution exr:entr-transpositions
1. 顺序$\Pi_t$是$t$个选择的函数，这些选择相互独立且在$\binom n2$对组合上均匀分布。因此$H(\Pi_t) \le t \log \binom n2$由@prop:entr-functions得出。每次交换会改变排列的符号。所以$\Pi_t$始终属于相对于第一个顺序的偶排列或奇排列两类之一，每类有$n!/2$个元素，对应$n \ge 2$。由@thm:entr-bounds得$H(\Pi_t) \le \log(n!/2)$。

2. 这里$\binom{52}2 = 1326$与$\log 1326 = 10.373$，以及$\log(52!/2) - 1 = 225.58 - 2 = 223.58$。由第一部分可知需要$t \cdot 10.373 > 223.58$，所以$t > 21.55$和$t \ge 22$。经过21步后，熵最多为$21 \cdot 10.373 = 217.83$比特。这仅是一个下界，洗牌过程还需要许多更多步骤才能接近均匀分布。

3. 设$J_i$为步骤$i$中选定的位置。共有$n (n - 1) \cdots 2 = n!$个列表$(J_1, \ldots, J_{n-1})$，且每个列表等可能。两个不同的列表对应不同的排列顺序。为此，考虑它们首次不同的步骤$i$。在此之前，两副牌完全相同；在该步骤之后，不同卡片位于位置$i$，而后续步骤不会影响该位置。因此，每个$n!$种排列恰好由一个列表生成，且排列是均匀分布的。这些选择的熵为$\sum_{i=1}^{n-1} \log(n - i + 1) = \log n!$，与排列的熵相同。没有任何选择被浪费。
:::

::: solution exr:entr-doubly-stochastic
1. 设 $r = pM$ 和 $\varphi(t) = t \log(1/t)$。由 @prop:entr-transfer 的第1部分可知，$-\varphi$ 在 $[0, 1]$ 上是凸函数。对于固定的 $y$，数值 $M(x, y)$ 是一组权重，其和为1，因为各列之和为1。因此，有限和的詹森不等式（@prop:jensen-finite）给出
$$ \varphi(r(y)) = \varphi\Big( \sum_x M(x, y) p(x) \Big) \ge \sum_x M(x, y) \varphi(p(x)) . $$
对 $y$ 求和。由于各行之和为 1，故有 $H(r) \ge \sum_x \varphi(p(x)) = H(p)$。

2. 设$p$是字母$x$上的确定律。则$pM$是第$M(x, \cdot)$行，其熵为$H(p) = 0$。因此由@thm:entr-bounds可知，该行有一个元素为1，其余元素为0。这对每一行都成立。每列的和为1，且其元素均为0或1，因此每列恰好有一个元素为1。
:::

::: solution exr:entr-largest-atom
1. 对于支持集中的每一个$x$，都有$\log(1/p(x)) \ge \log(1/P)$。左边的均值是$H(X)$，因此$H(X) \ge \log(1/P)$。当且仅当对支持集中的每一个$x$有$p(x) = P$时，等式成立，即$X$在其支持集上服从均匀分布。

2. 给其中一个字母分配概率$\frac12$，把剩下的$\frac12$平均分给$2^m$个字母。分组规则给出$H(X) = 1 + \frac12 m$，且对$m \ge 1$有$P = \frac12$。取$m \ge 2B$。猜对的概率是一半，但$2^{-H(X)}$可以任意小。
:::

::: solution exr:entr-log-moment
1. 设 $q(k) = \frac1{k(k + 1)} = \frac1k - \frac1{k + 1}$。部分和为 $1 - \frac1{k + 1}$，因此 $q$ 是 $\{1, 2, \ldots\}$ 上的概率分布律。由于 $k (k + 1) \le 2 k^2$，我们有 $\log(1/q(k)) \le 1 + 2 \log k$。由 @lem:entr-gibbs 得，
$$ H(X) \le \sum_k p(k) \log \frac1{q(k)} \le 1 + 2 \sum_k p(k) \log k = 1 + 2 \, \mathbb{E}[\log X] . $$

2. 采用公式$p(k) = \frac{c}{k (\log k)^2}$作为$k \ge 2$处的@ex:entr-infinite，其中$H(X) = \infty$。则
$$ \mathbb{E}[(\log X)^s] = \sum_{k \ge 2} \frac{c}{k (\log k)^{2 - s}} . $$
各项递减，因此由@prop:ser-condensation可知级数收敛，且由$\sum_j c \, j^{-(2 - s)}$可知。由于$2 - s > 1$，存在有理数$r$满足$1 < r < 2 - s$。各项至多为$c \, j^{-r}$，该级数由@prop:p-series收敛。

3. 如果$p$不增加，则$1 \ge p(1) + \cdots + p(k) \ge k \, p(k)$，因此每当$p(k) > 0$成立时，就有$\log(1/p(k)) \ge \log k$。取平均值：$H(X) \ge \mathbb{E}[\log X]$。

没有这个条件，这可能不成立。设$X = 2^{2^j}$，对$j = 1, 2, \ldots$其概率为$2^{-j}$。则$H(X) = \sum j \, 2^{-j} = 2$，但$\mathbb{E}[\log X] = \sum 2^{-j} \cdot 2^j = \infty$。
:::

::: solution exr:entr-two-letters
1. 取列表 $(\frac12, \frac12, 0)$。将前两个数相加得到 $F(1, 0) + 1 \cdot F(\frac12, \frac12)$。顺序无关，因此我们也可以将 $\frac12$ 和 0 相加。这得到 $F(\frac12, \frac12) + \frac12 F(1, 0)$。所以 $F(1, 0) = \frac12 F(1, 0)$，以及 $F(1, 0) = 0$。

设一个至少包含三个数的列表中出现 0。把它与一个正数 $p_1$ 合并：则得到 $F(p_1, 0, p_3, \ldots) = F(p_1, p_3, \ldots) + p_1 F(1, 0) = F(p_1, p_3, \ldots)$。因此，只要还剩下两个数，就可以省略 0，而 $F(1, 0) = 0$ 允许我们设定 $F(1) = 0$。

接下来我们对一组中字母的个数$r$做归纳，证明对总和为$s > 0$的情形有
$$ F(p_1, \ldots, p_r, p_{r+1}, \ldots, p_m) = F(s, p_{r+1}, \ldots, p_m) + s \, F\Big( \frac{p_1}s, \ldots, \frac{p_r}s \Big) . $$
这里 $m > r$。情形 $r = 1$由 $F(1) = 0$得出，而当$m \ge 3$时，$r = 2$就是假设。设 $r \ge 3$。将这些数按顺序排列，使得$u = p_1 + p_2 > 0$。由假设，再结合对含 $r - 1$ 个字母的组 $u, p_3, \ldots, p_r$ 的归纳假设，得到
$$ F(p_1, \ldots, p_m) = F(s, p_{r+1}, \ldots, p_m) + s \, F\Big( \frac us, \frac{p_3}s, \ldots, \frac{p_r}s \Big) + u \, F\Big( \frac{p_1}u, \frac{p_2}u \Big) . $$
列表$(\frac{p_1}s, \ldots, \frac{p_r}s)$的假设说明，最后两项之和为$s \, F(\frac{p_1}s, \ldots, \frac{p_r}s)$。这就是公式。若$m = r$，则只有一组，即$s = 1$，公式为$F(p) = F(1) + F(p)$。依次对每一组使用该公式：这就是对每个切分的分组规则，其中总和为0的组被舍去。对于$mn$个字母均匀分布在$m$组中的均匀分布，它给出$A(mn) = A(m) + A(n)$，正如@thm:entr-uniqueness的证明所示。

2. 将$n \ge 2$个字母上的均匀分布中的一个字母放在一组，其余放在另一组：$A(n) = \delta_n + \frac{n - 1}n A(n - 1)$。所以$n A(n) - (n - 1) A(n - 1) = n \delta_n$。把这些等式相加：$n A(n) = \sum_{k=2}^n k \delta_k$。

由在 $t = 0$ 处的连续性，$\delta_n = F(\frac1n, 1 - \frac1n) \to F(0, 1) = F(1, 0) = 0$。设 $\varepsilon > 0$，并对$k > k_0$设 $|\delta_k| < \varepsilon$。则 $\frac1{n^2} \sum_{k \le n} k |\delta_k| \le \frac{C}{n^2} + \varepsilon$，其中 $C$ 是对 $k \le k_0$ 求和。所以 $\frac1n A(n) = \frac1{n^2} \sum_{k=2}^n k \delta_k \to 0$。最后，
$$ A(n) - A(n - 1) = \delta_n - \frac1n A(n - 1) \to 0 . $$

3. 函数$g$满足$g(mn) = g(m) + g(n)$，且$g(2) = 0$，因为$A(2) = 1$。对$n \ge 2$令$\varepsilon_n = g(n) - g(n - 1)$。则$\varepsilon_n \to 0$，因为$\log n - \log(n - 1) \to 0$。

设$n \ge 2$和$n' = \lfloor n/2 \rfloor$。若$n$为偶数，则$g(n) = g(2) + g(n') = g(n')$。若$n$为奇数，则$g(n) = \varepsilon_n + g(2n') = \varepsilon_n + g(n')$。重复此过程直到数值变为1，此时$g(1) = 0$。这最多需要$\log n$步，过程中出现的数值为$n > n' > n'' > \cdots$。因此$|g(n)|$至多是这些不同数值$j \ge 2$各自的$|\varepsilon_j|$之和。设$\varepsilon > 0$，并对$j > j_0$令$|\varepsilon_j| < \varepsilon$。数值$j \le j_0$的总和至多为$C' = \sum_{2 \le j \le j_0} |\varepsilon_j|$，其余数值的总和至多为$\varepsilon \log n$。所以$|g(n)| \le C' + \varepsilon \log n$，且$g(n)/\log n \to 0$。

4. 设 $n \ge 2$。对每个 $a \ge 1$，都有 $g(n^a) = a \, g(n)$ 和 $\log n^a = a \log n$。因此 $\frac{g(n)}{\log n} = \frac{g(n^a)}{\log n^a}$，且当 $a \to \infty$ 时，它趋于 0。左边与 $a$ 无关，所以 $g(n) = 0$。

5. 现在 $A(n) = \log n$。证明@thm:entr-uniqueness中的第2步仅使用了分组规则和这个公式，因此对所有大于0的有理概率都有$F(p) = H(p)$。对于两个字母，$F(t, 1 - t) = h(t)$对$(0, 1)$中的每个有理数$t$成立，且两边在$[0, 1]$上连续。因此对每个$t$它们都一致。对于更多字母，对$m$使用归纳法。设$m \ge 3$，并将列表排序使得$s = p_1 + p_2 > 0$。假设可写成$F(p_1, \ldots, p_m)$，这由$F$在$m - 1$个字母时的取值以及两字母情形得出，而@prop:entr-grouping给出$H$的同一公式。因此$F = H$。
:::

::: solution exr:entr-optimal-tree
1. 字母$x$加上$\sum_k k \, c_k(x) 2^{-k}$，即其叶子上的和。把$k$写成满足$j < k$的$j \ge 0$的个数，并交换非负项的顺序：
$$ \sum_{k} k \, c_k(x) 2^{-k} = \sum_{j \ge 0} \sum_{k > j} c_k(x) 2^{-k} = \sum_{j \ge 0} t_j(x) . $$

2. 我们有 $t_j(x) = p(x) - \sum_{k \le j} c_k(x) 2^{-k}$。最后一个和是 $2^{-j}$ 的倍数，且至多为 $p(x)$。这样的最大倍数是 $2^{-j} \lfloor 2^j p(x) \rfloor$。所以 $t_j(x) \ge p(x) - 2^{-j} \lfloor 2^j p(x) \rfloor$。

对于各位数字，$2^j \sum_{k \le j} b_k(x) 2^{-k}$是一个整数，其余部分$2^j \sum_{k > j} b_k(x) 2^{-k}$小于 1，因为有限形式就是这样用的。因此整数部分是$\lfloor 2^j p(x) \rfloor$，且等式对每个$j$都成立。

3. 对$j$和$x$求和。每棵树的平均翻转次数至少为$\sum_x \sum_j \big( p(x) - 2^{-j} \lfloor 2^j p(x) \rfloor \big)$，而数字树恰好达到这个平均值。

设均值为有限值。若$\sum_{k \le j} c_k(x) 2^{-k} = \sum_{k \le j} b_k(x) 2^{-k}$对所有$j$和$x$都成立，则树恰好达到该均值。对$j$和$j - 1$取差：这意味着$c_k(x) = b_k(x)$对所有$k$和$x$都成立。所以最优的树是每个数字 1 对应一个叶子的树。它们只在每层节点的顺序上不同。
:::

::: solution exr:entr-unknown-bias
1. 一轮中，正反和反正的概率都是$p(1 - p)$。各轮相互独立。第一轮结束该方法是在第$i$轮，得到字母 0 的概率是$(1 - 2p(1-p))^{i-1} p(1-p)$，字母 1 也一样。所以对每个$p$，两个字母等可能。轮数服从几何分布，成功概率为$2p(1 - p) > 0$，均值为$\frac1{2p(1-p)}$（@prop:dl-geometric-mean-variance）。每轮抛两次，所以平均抛掷次数是$\frac1{p(1-p)}$。

2. 抛$n$次。若恰好出现一个正面，就输出该正面所在位置的字母。否则重新开始。恰有一个正面的词，无论其位置如何，概率都是$p (1 - p)^{n-1}$。所以字母是均匀分布的。一轮成功的概率为$n p (1-p)^{n-1} > 0$，所以轮数服从几何分布，该方法以概率 1 结束。

更好的形式用到了所有词。给定$K = k$，所有$\binom Nk$个长度为$N$的词都等可能。将$\binom Nk = a n + r$写成$0 \le r < n$，把每个字母分给这些词中的$a$个，剩下的$r$个词重新开始。对$N \ge n$和$k = 1$，有$a \ge 1$，所以一轮成功的概率为正。

3. 给定$K = k$，并且已知该词位于大小为$2^j$的区块中，则该词在区块内均匀分布。用$2^j$个$j$位的词给区块中的词编号。于是输出在所有$j$位的词上均匀分布。这对每个$k$和每个大小为$2^j$的区块都成立，所以只给定$J = j$时也成立。均匀分布的$j$位词，由$j$个独立的公平比特组成。对$j = 0$，不写入任何内容。

4. *上界。* 设$W$为输出。它决定了其长度$J$，且在给定$J = j$时，它在$2^j$个词上均匀分布。因此$H(W \mid J) = \sum_j \mathbb{P}(J = j) \, j = \mathbb{E}[J]$。输出是$N$次抛掷的函数，所以$\mathbb{E}[J] = H(W \mid J) \le H(W) \le H(X^N) = N h(p)$。

*下界。* 设$K = k$，并设$B = \binom Nk = \sum_i 2^{j_i}$中$j_i$互不相同。则$J = j_i$的概率为$2^{j_i}/B$。该概率的倒数的对数为$\log B - j_i$，所以给定$K = k$时$J$的熵为$H_k = \log B - \mathbb{E}[J \mid K = k]$。

我们证明$H_k \le 2$。设$m$是$j_i$中最大的，并设$I = m - J \ge 0$。由$q(i) = 2^{-(i + 1)}$的吉布斯不等式，$H_k \le \mathbb{E}[I \mid K = k] + 1$。若$2^{m - i}$是和中某个 2 的幂，令$b_i = 1$；否则令$b_i = 0$，于是$b_0 = 1$。那么
$$ \mathbb{E}[I - 1 \mid K = k] = \frac{2^m}B \sum_{i \ge 0} (i - 1) \, b_i 2^{-i} \le \frac{2^m}B \Big( -1 + \sum_{i \ge 2} (i - 1) 2^{-i} \Big) = 0 , $$
因为最后一个和等于 1，如同@thm:entr-coins的证明中那样。所以$\mathbb{E}[I \mid K = k] \le 1$，$H_k \le 2$。

因此$\mathbb{E}[J \mid K = k] \ge \log \binom Nk - 2$。给定$K = k$时，词$X^N$在$\binom Nk$个词上均匀分布，所以$\log \binom NK$的均值为$H(X^N \mid K)$。数$K$是$X^N$的函数，至多有$N + 1$个取值。由@prop:entr-functions和@thm:entr-bounds，
$$ \mathbb{E}[J] \ge H(X^N \mid K) - 2 = N h(p) - H(K) - 2 \ge N h(p) - \log(N + 1) - 2 . $$

对$p = 0.3$，程序给出每次抛掷 0.210 比特：当$N = 2$时为 0.210，当$N = 10$时为 0.492，当$N = 50$时为 0.789，都低于$h(0.3) = 0.881$。
:::

::: solution exr:entr-text
1. 这段文本有 1149 个字母，26 个字母中有 23 个出现过。熵为$H(p) = 4.038$比特，低于$\log 26 = 4.700$。前 25、100 和 400 个字母分别给出 3.483、3.936 和 3.980。

2. 函数`Letters`和`Sampled`完成计算，测试`TestText`打印 4000 次重复的结果。对$n = 100$，其平均误差为$-0.164$。表格给出了精确的平均误差和该测试的标准差：

| $n$ | 25 | 100 | 400 | 1600 |
| --- | --- | --- | --- | --- |
| 平均误差 | $-0.63$ | $-0.17$ | $-0.04$ | $-0.01$ |
| 标准差 | 0.22 | 0.11 | 0.05 | 0.03 |

估计值的平均值偏小，字母数增加到四倍时，误差大约缩小到四分之一。单个估计值也会波动，波动幅度即最后一行的标准差。

3. 设$\hat p$是$n$个独立字母的分布律律。它可能的值是从有限多条分布律$r$中选出的，概率分别为$\lambda_r$。对每个字母$x$，$\hat p(x)$的均值都是$p(x)$，因为$n$个字母中，每个字母以概率$p(x)$取值为$x$。所以$\sum_r \lambda_r r = p$。多个分布律下@thm:entr-concave的形式给出
$$ \mathbb{E}[H(\hat p)] = \sum_r \lambda_r H(r) \le H\Big( \sum_r \lambda_r r \Big) = H(p) . $$
现实文本中的字母并不相互独立，所以在把第 2、3 部分用于第 1 部分时需要小心。
:::

::: solution exr:entr-lean-bound
证明对每个字母将$t = \frac1{n p_i}$代入$\ln t \le t - 1$（其中$p_i > 0$），并把各项相加。对$p_i = 0$，单项的上界为$0 \le \frac1n$。

```lean
example (n : ℕ) (p : Fin n → ℝ) (h0 : ∀ i, 0 ≤ p i) (h1 : ∑ i, p i = 1) :
    ∑ i, Real.negMulLog (p i) ≤ Real.log n := by
  have hn : 0 < n := by
    rcases Nat.eq_zero_or_pos n with rfl | h
    · simp at h1
    · exact h
  have hn' : (0 : ℝ) < n := by exact_mod_cast hn
  have key : ∀ i, Real.negMulLog (p i) ≤ p i * Real.log n + ((n : ℝ)⁻¹ - p i) := by
    intro i
    rcases (h0 i).eq_or_lt with h | h
    · rw [← h]
      simp
    · have h2 := Real.log_le_sub_one_of_pos (inv_pos.mpr (mul_pos hn' h))
      rw [Real.log_inv, Real.log_mul hn'.ne' h.ne'] at h2
      have h3 := mul_le_mul_of_nonneg_left h2 h.le
      have h4 : p i * ((↑n * p i)⁻¹ - 1) = (n : ℝ)⁻¹ - p i := by
        field_simp
      rw [h4] at h3
      unfold Real.negMulLog
      linarith
  calc ∑ i, Real.negMulLog (p i)
      ≤ ∑ i, (p i * Real.log n + ((n : ℝ)⁻¹ - p i)) :=
        Finset.sum_le_sum fun i _ => key i
    _ = Real.log n := by
        have hc : ∑ _i : Fin n, (n : ℝ)⁻¹ = 1 := by
          simp [hn'.ne']
        rw [Finset.sum_add_distrib, ← Finset.sum_mul, Finset.sum_sub_distrib, h1, hc]
        ring
```
:::
