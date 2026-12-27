---
title: 答案与解法
---

## 自我检验

::: answer chk:bdi-trials
1. (a) 是，取$n = 20$：城镇很大，所以抽到的每个人是左撇子的概率几乎相同。(b) 是，取$n = 5$和$p = \frac{6}{36} = \frac{1}{6}$。(c) 否。各次抽取不独立，而且红桃A恰好出现一次。
2. 6次抛掷的每个序列的概率是$\left(\frac{1}{2}\right)^6 = \frac{1}{64}$，即$HHHHHH$。
3. $\frac{1}{6} \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{5}{216}$.
4. $0.2^2 \cdot 0.8^3 = 0.02048$。每个恰好有2次成功的序列的概率都是这个值，这样的序列共有$\binom{5}{2} = 10$个。
:::

::: answer chk:bdi-formula
1. $P(X = 3) = \frac{\binom{5}{3}}{32} = \frac{10}{32} = \frac{5}{16}$，和 $P(X \ge 1) = 1 - \frac{1}{32} = \frac{31}{32}$。
2. $0.9^8 \approx 0.430$，和 $0.9^8 + 8 \cdot 0.1 \cdot 0.9^7 \approx 0.430 + 0.383 = 0.813$。
3. $P(X = 0) = 0.6^3 = 0.216$、$P(X = 1) = 3 \cdot 0.4 \cdot 0.36 = 0.432$、$P(X = 2) = 3 \cdot 0.16 \cdot 0.6 = 0.288$和$P(X = 3) = 0.064$。它们相加等于1。
4. $(q + p)^3 = q^3 + 3q^2 p + 3q p^2 + p^3$。各项为$\binom{3}{k} p^k q^{3-k}$，其中$k = 0, 1, 2, 3$。
:::

::: answer chk:bdi-shape
1. 对于$\operatorname{Bin}(15, 0.3)$，$m = 16 \cdot 0.3 = 4.8$，所以最可能的值是4。对于$\operatorname{Bin}(19, 0.25)$，$m = 20 \cdot 0.25 = 5$，所以4和5都最可能。
2. $\frac{P(X = 8)}{P(X = 7)} = \frac{3}{8} \cdot \frac{0.7}{0.3} = \frac{7}{8}$这个小于1，所以7对应的条形图更高。
3. 如果$Y$服从$\operatorname{Bin}(10, 0.3)$分布，那么$10 - Y$服从$\operatorname{Bin}(10, 0.7)$分布。所以$P(Y = 7) = \binom{10}{3} (0.7)^3 (0.3)^7 \approx 0.009$。
4. 这里$m = 5p$。当$5p < 1$时，最可能的值只有0，即$p < \frac{1}{5}$。当$p = \frac{1}{5}$时，0和1的可能性相等。
:::

::: answer chk:bdi-mean
1. $E(X) = 50 \cdot 0.2 = 10$，$\operatorname{Var}(X) = 10 \cdot 0.8 = 8$，和$\sigma = \sqrt{8} \approx 2.83$。
2. $np = 6$和$np(1 - p) = 4.2$，所以$1 - p = 0.7$。然后$p = 0.3$和$n = 20$。
3. 六个点的出现次数的均值为$180 \cdot \frac{1}{6} = 30$，方差为$30 \cdot \frac{5}{6} = 25$，标准差为$\sigma = 5$。其比例的均值为$\frac{1}{6}$，标准差为$\frac{5}{180} = \frac{1}{36} \approx 0.028$。
4. $p(1 - p) = \frac{1}{4} - \left(p - \frac{1}{2}\right)^2$在$p = \frac{1}{2}$时最大，此时$\operatorname{Var}(X) = \frac{n}{4}$。
:::

::: answer chk:bdi-decide
1. 由对称性可知，该概率约为$2 \cdot 0.021 = 0.041$。这个值小于0.05，所以有理由怀疑这枚硬币，但这种怀疑不如出现16次正面时强。
2. $P(X \ge 7) = \frac{120 + 45 + 10 + 1}{1024} = \frac{176}{1024} \approx 0.17$这并不小，因此没有理由怀疑硬币。
3. 每个单一数值的概率都很小，即使是平均值：在20次抛掷中，$P(X = 10) \approx 0.18$。一个很小的$P(X = 16)$意义不大。我们询问的是，结果距离平均值至少与我们观察到的结果一样远的可能性有多大。
4. $P(X \ge 4) = 1 - \sum_{k=0}^{3} \binom{20}{k} (0.05)^k (0.95)^{20-k} \approx 1 - 0.984 = 0.016$这个数值很小，因此有理由怀疑5%的说法。
:::

## 练习题

::: solution exr:bdi-which
(a) 是：$n = 10$，且$p = \frac{2}{6} = \frac{1}{3}$。(b) 不是：牌不放回，所以各次试验不独立。(c) 不是：投掷次数不固定。(d) 是：$n = 50$，且$p = 0.8$。
:::

::: solution exr:bdi-family
男生人数服从分布$\operatorname{Bin}(4, \frac{1}{2})$。所以$P(2 \text{ boys}) = \frac{6}{16} = \frac{3}{8}$。性别的分布为3人同性别、1人为另一性别，即3个男孩或1个男孩，概率为$\frac{4 + 4}{16} = \frac{1}{2}$。这种情况更有可能。
:::

::: solution exr:bdi-shooter
$P(X = 3) = \binom{8}{3} (0.4)^3 (0.6)^5 = 56 \cdot 0.064 \cdot 0.07776 \approx 0.279$，以及$P(X \ge 1) = 1 - 0.6^8 \approx 0.983$。平均数是$8 \cdot 0.4 = 3.2$，标准差是$\sqrt{8 \cdot 0.4 \cdot 0.6} = \sqrt{1.92} \approx 1.39$。
:::

::: solution exr:bdi-bulbs
坏灯泡的数量服从分布$\operatorname{Bin}(20, 0.03)$。$P(X = 0) = 0.97^{20} \approx 0.544$，且$P(X \le 1) = 0.97^{20} + 20 \cdot 0.03 \cdot 0.97^{19} \approx 0.544 + 0.336 = 0.880$。坏灯泡的期望数量是$20 \cdot 0.03 = 0.6$。
:::

::: solution exr:bdi-seven
概率为$\frac{1}{128}, \frac{7}{128}, \frac{21}{128}, \frac{35}{128}, \frac{35}{128}, \frac{21}{128}, \frac{7}{128}, \frac{1}{128}$，其中$k = 0, \dots, 7$。这里$m = 8 \cdot \frac{1}{2} = 4$是整数，因此3和4是最可能的值，每个值的概率为$\frac{35}{128}$。
:::

::: solution exr:bdi-np
$np = 12$和$np(1 - p) = 9$，所以$1 - p = \frac{3}{4}$。然后$p = \frac{1}{4}$和$n = 48$。
:::

::: solution exr:bdi-rolls
我们需要$1 - \left(\frac{5}{6}\right)^n > 0.9$，即$\left(\frac{5}{6}\right)^n < 0.1$。现在$\left(\frac{5}{6}\right)^{12} \approx 0.112$，且$\left(\frac{5}{6}\right)^{13} \approx 0.093$。所以需要投掷13次。
:::

::: solution exr:bdi-planes
前来的人数服从分布 $\operatorname{Bin}(52, 0.9)$。当有51或52人到来时，人数过多：
$$ P(X \ge 51) = 52 \cdot 0.9^{51} \cdot 0.1 + 0.9^{52} \approx 0.0241 + 0.0042 = 0.028. $$
期望值是 $52 \cdot 0.9 = 46.8$。
:::

::: solution exr:bdi-series
假设两队进行全部7场比赛，即使系列赛已决出胜负也继续比赛。若A队先赢4场，则B队至多赢3场，因此A队至少赢4场。若A队在7场比赛中至少赢4场，则B队至多赢3场，因此B队无法先赢4场。所以这两个事件是相同的。概率为$\sum_{k=4}^{7} \binom{7}{k} (0.6)^k (0.4)^{7-k} \approx 0.290 + 0.261 + 0.131 + 0.028 = 0.710$。
:::

::: solution exr:bdi-mirror
$P(Y = n - k) = \binom{n}{n-k} (1 - p)^{n-k} p^{k}$。由@thm:cmb-symmetry可知$\binom{n}{n-k} = \binom{n}{k}$，所以它等于$\binom{n}{k} p^k (1 - p)^{n-k} = P(X = k)$。
:::

::: solution exr:bdi-guess
正确答案的个数服从分布$\operatorname{Bin}(12, \frac{1}{3})$。均值是4，标准差是$\sqrt{12 \cdot \frac{1}{3} \cdot \frac{2}{3}} = \sqrt{\frac{8}{3}} \approx 1.63$。将$k = 6$的公式中的7项求和，得到$P(X \ge 6) \approx 0.178$。
:::

::: solution exr:bdi-which-p
这里$m = 21p$。由@prop:bdi-mode可知，当$5 < 21p < 6$时，最可能的值只有5。当$21p = 5$时，最可能的值是4和5；当$21p = 6$时，最可能的值是5和6。所以5是最可能的值，当且仅当$\frac{5}{21} \le p \le \frac{2}{7}$。
:::

::: solution exr:bdi-six-tosses
$P(X \ge 5) = \frac{6 + 1}{64} = \frac{7}{64}$，另一边为$\frac{14}{64} \approx 0.22$。这并不小，因此我们不怀疑硬币。对于6个正面，或0个正面，概率为$\frac{2}{64} \approx 0.031$，小于0.05。所以只有0个或6个正面会引发怀疑。
:::

::: hint exr:bdi-even
展开$(q + p)^n$和$(q - p)^n$，利用@thm:bnt-binomial，相加。
:::

::: solution exr:bdi-even
由@thm:bnt-binomial可知，$(q + p)^n = \sum_k \binom{n}{k} p^k q^{n-k}$和$(q - p)^n = \sum_k \binom{n}{k} (-1)^k p^k q^{n-k}$。将两式相加，含奇数$k$的项相互抵消，含偶数$k$的项出现两次。所以$1 + (q - p)^n = 2 P(X \text{ is even})$。对于$n = 2$：$P(X \text{ is even}) = q^2 + p^2$，且$\frac{1 + (q - p)^2}{2} = \frac{(q + p)^2 + (q - p)^2}{2} = q^2 + p^2$。
:::

::: hint exr:bdi-mean-direct
求均值时，从和中提出因子$np$，并令$j = k - 1$。
:::

::: solution exr:bdi-mean-direct
由@prop:cmb-chair和@thm:bnt-binomial可知，
$$ E(X) = \sum_{k=1}^{n} k \binom{n}{k} p^k q^{n-k} = np \sum_{k=1}^{n} \binom{n-1}{k-1} p^{k-1} q^{n-k} = np \sum_{j=0}^{n-1} \binom{n-1}{j} p^{j} q^{n-1-j} = np\,(p + q)^{n-1} = np. $$
:::

::: hint exr:bdi-sum
$X + Y$是全部$m + n$次试验中成功的总次数。第二种方法按$X$的取值$j$分类。
:::

::: solution exr:bdi-sum
$X + Y$是$m + n$次伯努利试验中的成功次数，因此$P(X + Y = r) = \binom{m+n}{r} p^r q^{m+n-r}$。另一方面，当$X = j$且$Y = r - j$（对某个$j$成立）时，$X + Y = r$。这两个计数来自不同的试验，所以这些事件相互独立，因此
$$ P(X + Y = r) = \sum_{j} \binom{m}{j} p^j q^{m-j} \binom{n}{r-j} p^{r-j} q^{n-r+j} = p^r q^{m+n-r} \sum_{j} \binom{m}{j} \binom{n}{r-j}. $$
比较$0 < p < 1$的两种形式，并除以$p^r q^{m+n-r}$。这得到$\sum_j \binom{m}{j} \binom{n}{r-j} = \binom{m+n}{r}$，即@exr:bnt-vandermonde。
:::

::: hint exr:bdi-points
再进行4轮比赛时，要么A至少赢2轮，要么B至少赢3轮。设想4轮比赛全部进行，如@exr:bdi-series所示。
:::

::: solution exr:bdi-points
(a) 在4轮比赛中，A至多赢1轮只发生在B至少赢3轮时。所以4轮后，两人中有一人已经获胜。(b) 如@exr:bdi-series所示，A赢得赌注，当且仅当A在4轮中至少赢2轮。其概率为$\frac{6 + 4 + 1}{16} = \frac{11}{16}$。所以A得到$\frac{11}{16} \cdot 32 = 22$枚硬币，B得到10枚。(c) 比赛最多在第$a + b - 1$轮结束，当A赢了其中至少$a$轮时，A获胜：
$$ P(\text{A wins}) = \frac{1}{2^{a+b-1}} \sum_{k=a}^{a+b-1} \binom{a + b - 1}{k}. $$
:::

::: hint exr:bdi-how-many
使用@exr:rvr-chebyshev的(b)，代入$\frac{X}{n}$，其中$k\sigma = 0.1$，并使用$p(1 - p) \le \frac{1}{4}$。
:::

::: solution exr:bdi-how-many
(a) $\frac{X}{n}$的均值为$p$，方差为$\sigma^2 = \frac{p(1 - p)}{n}$。如果$\sigma = 0$，概率为0。否则，在@exr:rvr-chebyshev的(b)中取$k = \frac{0.1}{\sigma}$，所得界为$\frac{1}{k^2} = \frac{\sigma^2}{0.01} = \frac{p(1 - p)}{0.01\, n}$。由于$p(1 - p) \le \frac{1}{4}$，它至多为$\frac{25}{n}$。(b) 当$n \ge 500$时，$\frac{25}{n} \le 0.05$。所以对每个$p$，500次投掷就够用了。(c) 把0.1换成$\varepsilon$，相同的步骤给出界$\frac{1}{4 \varepsilon^2 n}$，当$n$增大时，这个界趋于0。
:::
