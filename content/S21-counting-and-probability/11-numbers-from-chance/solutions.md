---
title: 答案与解法
---

## 自我检测

::: answer chk:rvr-numbers
1. $D(2, 5) = 3$、$D(4, 4) = 0$和$D(6, 1) = 5$。事件$D = 4$是$\{(1, 5), (5, 1), (2, 6), (6, 2)\}$。
2. 有$h$个正面，就有$3 - h$个反面，所以$X = 2h - 3$取值为$-3$、$-1$、1和3。事件$X = 1$就是出现2个正面的事件，8种结果中有3种，所以$P(X = 1) = \frac{3}{8}$。
3. 把这些球记作$R_1$、$R_2$、$R_3$、$B_1$和$B_2$。不同的球组成的有序球对共有$5 \cdot 4 = 20$个。一个红球和一个蓝球的组合中，红球在前有$3 \cdot 2 = 6$对，蓝球在前有6对。所以$P(X = 1) = \frac{12}{20} = \frac{3}{5}$。
4. $G = 1 \cdot W - 3$，所以$a = 1$和$b = -3$。$G > 0$当且仅当$W = 10$，所以$P(G > 0) = \frac{6}{36} = \frac{1}{6}$。
:::

::: answer chk:rvr-distribution
1. 36种结果中，$5 \cdot 5 = 25$种没有六点，1种有两个六点，其余$36 - 25 - 1 = 10$种有一个六点。所以$P(N = 0) = \frac{25}{36}$、$P(N = 1) = \frac{10}{36}$和$P(N = 2) = \frac{1}{36}$，并且$25 + 10 + 1 = 36$。
2. $p = 1 - 0.1 - 0.3 - 0.4 = 0.2$，所以$P(X \ge 2) = 0.3 + 0.4 + 0.2 = 0.9$。
3. 从2到12的质数是2、3、5、7和11。所以概率是$\frac{1 + 2 + 4 + 6 + 2}{36} = \frac{15}{36} = \frac{5}{12}$。
4. $L \ge m$指出两个数都至少为$m$，所以$P(L \ge m) = \frac{(7 - m)^2}{36}$。然后$P(L = m) = \frac{(7 - m)^2 - (6 - m)^2}{36} = \frac{13 - 2m}{36}$：概率分别为$\frac{11}{36}, \frac{9}{36}, \frac{7}{36}, \frac{5}{36}, \frac{3}{36}$和$\frac{1}{36}$。
:::

::: answer chk:rvr-expected
1. $E(N) = 0 \cdot \frac{25}{36} + 1 \cdot \frac{10}{36} + 2 \cdot \frac{1}{36} = \frac{12}{36} = \frac{1}{3}$.
2. $E(X) = -2 \cdot 0.5 + 0 \cdot 0.3 + 5 \cdot 0.2 = 0$，所以$E(4X - 1) = 4 \cdot 0 - 1 = -1$。
3. 期望赢得的奖金是$100 \cdot 0.01 + 10 \cdot 0.05 = 1.5$，所以期望净得是$1.5 - 2 = -0.5$。
4. $E(A) = \frac{0 \cdot 1128 + 1 \cdot 192 + 2 \cdot 6}{1326} = \frac{204}{1326} = \frac{2}{13}$.
:::

::: answer chk:rvr-linearity
1. $4 \cdot 3.5 = 14$.
2. 每道题答对的概率是$\frac{1}{4}$，所以答对的题数期望值是$20 \cdot \frac{1}{4} = 5$。
3. 从第二次抛掷到第十次，共有9个位置。在每个位置上，这次抛掷与上一次不同的概率都是$\frac{1}{2}$。所以变化的期望次数是$9 \cdot \frac{1}{2} = 4.5$。
4. $\frac{265}{720} \approx 0.368$。期望次数是1，如@ex:rvr-own-cards所示。
:::

::: answer chk:rvr-spread
1. 平均数是3，每个数据点到3的距离始终是2。因此，方差是4，标准差是2。
2. $E(N) = \frac{1}{3}$，$E(N^2) = \frac{10 + 4}{36} = \frac{7}{18}$，所以$\operatorname{Var}(N) = \frac{7}{18} - \frac{1}{9} = \frac{5}{18}$。另外$N$是第一次和第二次投掷出现六点的指示变量之和。它们相互独立，每个的方差是$\frac{1}{6} \cdot \frac{5}{6} = \frac{5}{36}$。所以$\operatorname{Var}(N) = \frac{10}{36} = \frac{5}{18}$。
3. $E(Y) = 2 \cdot 10 - 5 = 15$，并且$Y$的标准差是$2 \cdot 3 = 6$。$E(Z) = 100 - 10 = 90$，并且$Z$的标准差是$|-1| \cdot 3 = 3$。
4. 没有唯一正确的答案。三个游戏的期望赢得的奖金相同，所以期望值无法帮你选择。不想冒险的玩家选游戏A。希望赢得大奖的玩家选游戏C，并接受十次中有九次一无所获。
:::

## 练习题

::: solution exr:rvr-diff
各种结果的数量分别为：$D = 0$有6种，$D = 1$有10种，$D = 2$有8种，$D = 3$有6种，$D = 4$有4种，$D = 5$有2种，共36种。例如，$D = 5$仅来自$(1, 6)$和$(6, 1)$。所以
$$ E(D) = \frac{0 \cdot 6 + 1 \cdot 10 + 2 \cdot 8 + 3 \cdot 6 + 4 \cdot 4 + 5 \cdot 2}{36} = \frac{70}{36} = \frac{35}{18} \approx 1.94. $$
:::

::: solution exr:rvr-missing
$p = 1 - 0.1 - 0.3 - 0.2 = 0.4$，$P(X \ge 2) = 0.4 + 0.2 = 0.6$。然后$E(X) = 0.3 + 0.8 + 0.6 = 1.7$和$E(X^2) = 0.3 + 1.6 + 1.8 = 3.7$。所以$\operatorname{Var}(X) = 3.7 - 1.7^2 = 3.7 - 2.89 = 0.81$，标准差是$0.9$。
:::

::: solution exr:rvr-spinner
期望赢得的奖金是$1 \cdot \frac{1}{2} + 3 \cdot \frac{1}{3} + 12 \cdot \frac{1}{6} = 0.5 + 1 + 2 = 3.5$。净得是赢得的奖金减去4，所以由@prop:rvr-linear得平均净得是$3.5 - 4 = -0.5$。玩家平均每场输0.5。
:::

::: solution exr:rvr-scale
$E(3X - 2) = 3 \cdot 4 - 2 = 10$和$\operatorname{Var}(3X - 2) = 9 \cdot 9 = 81$，所以标准差是9。由@thm:rvr-shortcut得，$E(X^2) = \operatorname{Var}(X) + E(X)^2 = 9 + 16 = 25$。
:::

::: solution exr:rvr-four-faces
平均数是 $\frac{1 + 2 + 3 + 4}{4} = 2.5$。$E(X^2) = \frac{1 + 4 + 9 + 16}{4} = 7.5$，因此方差是 $7.5 - 6.25 = 1.25$，标准差是 $\sqrt{1.25} \approx 1.12$。
:::

::: solution exr:rvr-red
有$5 \cdot 4 = 20$个有序球对。两个蓝球的球对$2 \cdot 1 = 2$对，两个红球的球对$3 \cdot 2 = 6$对，其余12对各有一个红球和一个蓝球。所以$P(X = 0) = \frac{1}{10}$、$P(X = 1) = \frac{3}{5}$和$P(X = 2) = \frac{3}{10}$，并且$E(X) = \frac{3}{5} + 2 \cdot \frac{3}{10} = \frac{6}{5}$。

用指示变量：设$A_1$和$A_2$分别为第一个球和第二个球是红球的事件。那么$P(A_1) = \frac{3}{5}$，$P(A_2) = \frac{3}{5}$也成立，因为每个球作为第二个球的次数与作为第一个球的次数相同。所以$E(X) = \frac{3}{5} + \frac{3}{5} = \frac{6}{5}$。
:::

::: solution exr:rvr-max-var
$E(M^2) = \frac{1 \cdot 1 + 4 \cdot 3 + 9 \cdot 5 + 16 \cdot 7 + 25 \cdot 9 + 36 \cdot 11}{36} = \frac{791}{36}$。所以
$$ \operatorname{Var}(M) = \frac{791}{36} - \left(\frac{161}{36}\right)^2 = \frac{28\,476 - 25\,921}{1296} = \frac{2555}{1296} \approx 1.97, $$
标准差约为1.40。
:::

::: solution exr:rvr-insurance
设$I$为表示是否付款的指示变量。利润为$50 - 2000 I$。它的均值为$50 - 2000 \cdot 0.02 = 10$。由@prop:rvr-var-linear可知，它的方差为$2000^2 \cdot 0.02 \cdot 0.98 = 78\,400$，因此标准差为280。对于1000份相互独立的保单，总利润的均值为$1000 \cdot 10 = 10\,000$。它的方差为$1000 \cdot 78\,400$，因此标准差为$280 \sqrt{1000} \approx 8854$。均值扩大为原来的1000倍，但标准差只扩大约32倍。
:::

::: solution exr:rvr-same-mean
对于游戏A，$E(A) = 10 \cdot \frac{1}{2} = 5$和$E(A^2) = 100 \cdot \frac{1}{2} = 50$，所以$\operatorname{Var}(A) = 25$，标准差是5。对于游戏B，$E(B) = 100 \cdot \frac{1}{20} = 5$和$E(B^2) = 10\,000 \cdot \frac{1}{20} = 500$，所以$\operatorname{Var}(B) = 475$，标准差约为21.8。游戏B的分布范围比游戏A宽四倍以上。
:::

::: solution exr:rvr-heads-pairs
对于$k = 2, \dots, 10$，设$A_k$为第$k - 1$次和第$k$次抛掷都是正面的事件。则$P(A_k) = \frac{1}{4}$。位置数为$I_{A_2} + \dots + I_{A_{10}}$，因此它的均值为$9 \cdot \frac{1}{4} = 2.25$。这些事件会重叠，例如在HHH中，但期望的线性性质不考虑这一点。
:::

::: solution exr:rvr-birthday
共有$\binom{23}{2} = 253$对学生。每一对生日相同的概率是$\frac{1}{365}$。因此同生日对数的均值为$\frac{253}{365} \approx 0.69$。由@thm:eql-birthday可知，至少有一对同生日的概率约为0.51。均值更大，因为有些班级有两对或更多对同生日的学生。
:::

::: solution exr:rvr-bridge
手中的13张牌中，每张牌是A的概率为$\frac{4}{52}$，是红心的概率为$\frac{13}{52}$，是人头牌的概率为$\frac{12}{52}$。因此期望数量为$13 \cdot \frac{4}{52} = 1$张A，$13 \cdot \frac{13}{52} = 3.25$张红心，$13 \cdot \frac{12}{52} = 3$张人头牌。
:::

::: solution exr:rvr-boxes
某个盒子为空，是指5个球都没有落进它，其概率为$\left(\frac{4}{5}\right)^5 = \frac{1024}{3125}$。因此空盒子的期望数量是$5 \cdot \frac{1024}{3125} = \frac{1024}{625} \approx 1.64$。
:::

::: hint exr:rvr-own-var
写出$X = I_1 + \dots + I_n$，并展开$X^2$。当$i \ne j$时，乘积$I_i I_j$表示学生$i$和学生$j$都拿到自己卡片这一事件的指示变量。
:::

::: solution exr:rvr-own-var
设$I_i$为学生$i$拿到自己卡片的指示变量。则
$$ X^2 = \sum_i I_i^2 + 2 \sum_{i < j} I_i I_j = X + 2 \sum_{i < j} I_i I_j, $$
因为$I_i^2 = I_i$。在$n!$种分法中，有$(n - 2)!$种分法让学生$i$和学生$j$都拿到自己的卡片，所以$E(I_i I_j) = \frac{1}{n(n - 1)}$。共有$\binom{n}{2} = \frac{n(n - 1)}{2}$对，所以$E(X^2) = 1 + 2 \cdot \frac{n(n - 1)}{2} \cdot \frac{1}{n(n - 1)} = 2$。由@thm:rvr-shortcut可知，$\operatorname{Var}(X) = 2 - 1^2 = 1$。当$n = 5$时：$E(X^2) = \frac{45 \cdot 1 + 20 \cdot 4 + 10 \cdot 9 + 0 \cdot 16 + 1 \cdot 25}{120} = \frac{240}{120} = 2$。
:::

::: hint exr:rvr-best-guess
用$m = E(X)$写出$X - c = (X - m) + (m - c)$，并展开平方。
:::

::: solution exr:rvr-best-guess
设$m = E(X)$。则$(X - c)^2 = (X - m)^2 + 2(m - c)(X - m) + (m - c)^2$。$X - m$的均值为0，因此中间项的均值也为0。所以$E\big((X - c)^2\big) = \operatorname{Var}(X) + (m - c)^2$。第一项不依赖于$c$，第二项在$c = m$时最小，为0。因此，均值$E(X)$是使到$X$的平方距离的均值最小的数。
:::

::: hint exr:rvr-two-indicators
在@thm:rvr-independent的证明中，直到最后一步才用到独立性。另见$I_A I_B = I_{A \cap B}$。
:::

::: solution exr:rvr-two-indicators
@thm:rvr-independent的证明表明，对所有随机变量$X$和$Y$，都有$\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\big(E(XY) - E(X)E(Y)\big)$。取$X = I_A$和$Y = I_B$。则$\operatorname{Var}(I_A) = p(1 - p)$和$\operatorname{Var}(I_B) = q(1 - q)$。乘积$I_A I_B$在两个事件都发生时恰好为1，所以$I_A I_B = I_{A \cap B}$和$E(I_A I_B) = P(A \cap B)$。这就给出了该规则。对于一枚硬币，$p = q = \frac{1}{2}$且$P(A \cap B) = 0$，因此该规则给出$\frac{1}{4} + \frac{1}{4} + 2\left(0 - \frac{1}{4}\right) = 0$。这是正确的，因为在每个结果上都有$I_A + I_B = 1$。
:::

::: hint exr:rvr-records
第$k$个数是记录点，当且仅当它是前$k$个数中的最大值。证明其概率为$\frac{1}{k}$。
:::

::: solution exr:rvr-records
设事件$A_k$表示第$k$个位置上的数是记录值，即前$k$个数中的最大值。将这些排列分为若干组。若两个排列在前$k$个位置上的数字集合相同，且从第$k$个位置开始的数字顺序也相同，则它们属于同一组。每组有$k!$个排列，对应前$k$个数字的所有可能排列顺序；其中$(k - 1)!$个排列中，前$k$个数的最大值出现在第$k$个位置。因此，$P(A_k) = \frac{(k - 1)!}{k!} = \frac{1}{k}$。记录值的个数为$I_{A_1} + \dots + I_{A_n}$，其期望值为$1 + \frac{1}{2} + \dots + \frac{1}{n}$。

当$n = 3$时，排列123、132、213、231、312和321的记录数分别为3、2、2、2、1和1。均值为$\frac{11}{6}$，且$1 + \frac{1}{2} + \frac{1}{3} = \frac{11}{6}$。
:::

::: hint exr:rvr-chebyshev
对于(a)，在每个结果处把$X$与$a I_A$比较，其中$A$是事件$X \ge a$。
:::

::: solution exr:rvr-chebyshev
（a）设事件$A$为$X \ge a$。在$A$中的一个结果上，$X \ge a = a I_A$；在不属于$A$的结果上，$X \ge 0 = a I_A$。因此在每个结果上都有$X \ge a I_A$，由@thm:rvr-outcomes可知，期望值满足$E(X) \ge a E(I_A) = a P(X \ge a)$。除以$a$。

（b）设$Y = \big(X - E(X)\big)^2$。它没有负值，且$E(Y) = \operatorname{Var}(X) = \sigma^2$。事件$|X - E(X)| \ge k\sigma$就是事件$Y \ge k^2 \sigma^2$。由（a）可知，它的概率至多为$\frac{\sigma^2}{k^2 \sigma^2} = \frac{1}{k^2}$。

（c）$E(S) = 7$且$\sigma = \sqrt{35/6} \approx 2.42$，所以$2\sigma \approx 4.83$。事件$|S - 7| \ge 4.83$是事件$S = 2$或$S = 12$，其概率为$\frac{2}{36} \approx 0.056$。（b）中的上界是$\frac{1}{4}$。这个上界正确，但在这里很不精确。
:::
