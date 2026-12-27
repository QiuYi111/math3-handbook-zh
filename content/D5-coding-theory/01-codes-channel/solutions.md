---
title: 答案与解法
---

## 自我检测

::: answer chk:chan-opening
1. 组 $110$、$000$、$101$ 和 $111$ 的多数分别为 1、0、1 和 1，因此接收端返回 $1011$。
2. $0000000$和$1110000$在三个位置不同，$0000000$和$1101001$在四个位置不同。
3. 将集合中的每个词都加上一个固定词$a$。两个词$u + a$和$v + a$相差的位置，正好是$u$和$v$相差的位置。取$a$为集合中的一个词时，该词变为$000000$，新集合的大小和距离都不变。
:::

::: answer chk:chan-distance
1. $1101001 + 0101010 = 1000011$的权重为3，两个词在第1、6和7个位置上不同。因此两个数都是3，正如@prop:chan-weight-distance所述。
2. 它们是$00$、$10$、$20$、$01$和$02$。该公式给出$1 + \binom{2}{1} \cdot 2 = 5$。
3. 取$n = 1$、$x = z = 0$和$y = 1$。则$D(x, z)$为空集，且$D(x, y) \cup D(y, z) = \{1\}$。
:::

::: answer chk:chan-codes
1. $R = (\log_2 8)/6 = 1/2$，$d = 3$和$\delta = 1/2$。
2. 我们需要$2t + e \le 6$：在$t = 1$时$e \le 4$，在$t = 2$时$e \le 2$，在$t = 3$时$e = 0$。
3. 设$c$和$c'$在四个位置不同。将$c$中的两个位置改成$c'$的对应字母。得到的词$y$到两者的距离都是2，因此从$c$出发出现两个错误，就会得到一个到$c'$和$c$距离相同的词。
:::

::: answer chk:chan-channel
1. $d(x, y) = 2$，所以$\mathbb{P}(y \mid x) = 0.2^2 \cdot 0.8^3 = 0.02048$。
2. 词$10110$中有三个1。当$p = 0.1$时，最近的码字是$11111$，因此解码器返回1。当$p = 0.9$时，最可能的码字是最远的那个，即$00000$，因此它返回0。
3. 有两个错误，$d(y, c) = 2$。以16个码字为中心、半径为1的球包含所有128个字，因此$y$距离某个码字不超过1，且该码字不是$c$。解码器返回它。
:::

::: answer chk:chan-entropy
1. $h(1/4) = 0.811$和$h_3(1/3) = \frac{1}{3} \log_3 2 + \frac{1}{3} \log_3 3 + \frac{2}{3} \log_3 \frac{3}{2} = 0.790$。
2. 这里$x = 1/2$且$h(1/2) = 1$，所以界限是$16/5 = 3.2$和$16$，而$V_2(4, 2) = 1 + 4 + 6 = 11$位于两者之间。
3. 它需要$x/((q - 1)(1 - x)) \le 1$，使得这个数的幂随着$i$的增长而减小。没有它，界限将失效：对于$q = 2$和$r = n$，球有$2^n$个词，但$2^{h(1) n} = 1$。
:::

::: answer chk:chan-shannon
1. $1 - h(0.05) = 0.714$。速率$0.8$高于这个值。由@prop:chan-shannon-converse可知，失败概率至少为$1 - 0.714/0.8 - 1/(0.8 n)$，它趋于$0.11$，所以不能。
2. 最后一步删去至多一半的词。从$2^{k+1}$个词开始，剩下$2^k$个，因此速率至少为$R$。
3. 需要$r/n \le 1/2$才能应用@thm:chan-ball-entropy（取$q = 2$），并利用$h$在$[0, 1/2]$上递增，从而得到$h(r/n) \le h(p + \gamma)$。
:::

::: answer chk:chan-limits
1. 奇偶校验码在点$(0.67, 0.67)$处，重复码在点$(1, 1/n)$处，都位于直线$R = 1 - \delta$的上方。$(6, 8, 3)$码和长度为7的汉明码位于直线上。长度为$2^r - 1$的汉明码有$R - (1 - \delta) = (3 - r)/n$个码字，因此当$r \ge 4$时，它位于直线下方。
2. $d \ge 2 \cdot 10 + 1 = 21$.
3. 它的综合征$Hr$是错误位置用二进制表示的结果。计算它需要21次比特乘积，而不需要与全部16个码字逐一比较。
:::

## 练习题

::: solution exr:chan-distances-five
写出$a = 10110$、$b = 01101$、$c = 11000$和$e = 00011$，然后写出$d(a, b) = 4$、$d(a, c) = 3$、$d(a, e) = 3$、$d(b, c) = 3$、$d(b, e) = 3$和$d(c, e) = 4$。权重分别为3、3、2和2。因此$d(C) = 3$、$R = (\log_2 4)/5 = 0.4$和$\delta = 0.6$，并且$C$能通过@thm:chan-correct-detect纠正一个错误。一个$(5, 5, 3)$码需要5个两两不相交的球，每个球包含$V_2(5, 1) = 6$个词，即占32个词中的30个，这在计数上是允许的。搜索表明，最大的这类码有4个词，所以这个计数不一定精确。
:::

::: solution exr:chan-ball-small
$B(0000000, 1)$包含$0000000$和7个只有一个1的词。$B(0000, 1)$包含$0000$和8个由一个字母1或2与三个字母0组成的词。该公式给出$1 + 7 = 8$、$1 + 4 \cdot 2 = 9$和$1 + 10 + 45 = 56$。然后得到$16 \cdot 8 = 128 = 2^7$和$9 \cdot 9 = 81 = 3^4$。第三章将证明这两种乘积都给出完美码。
:::

::: solution exr:chan-six
由@thm:chan-correct-detect可知，它能检测$s = 5$且能纠正$t = 2$，因为$6 \ge 5 + 1$和$6 \ge 2 \cdot 2 + 1$。若最多发生2个错误，则$d(y, c) \le 2$，而其他任意码字$c'$都满足$d(y, c') \ge 6 - 2 = 4$，因此解码器返回$c$。若恰好发生3个错误，则$d(y, c) = 3$，并且对每个$c' \ne c$都有$d(y, c') \ge 6 - 3 = 3$。因此没有码字与$y$的距离不超过2，解码器报告出错。
:::

::: solution exr:chan-entropy-values
$h(0.01) = 0.081$、$h(0.1) = 0.469$和$h(0.25) = 0.811$，所以$1 - h(0.01) = 0.919$和$1 - h(0.1) = 0.531$。$h(1 - x)$的两项是把$h(x)$的两项交换了顺序。由于$h$在$[0, 1/2]$上递增，二分法能找到满足$h(p) = 1/2$的那个$p$：$p = 0.11$，因为$h(0.11) = 0.4999$。
:::

::: solution exr:chan-metric-equality
假设对每个$i$都有$y_i \in \{x_i, z_i\}$。位于$D(x, y) \cap D(y, z)$中的位置会满足$y_i \ne x_i$和$y_i \ne z_i$，所以两个集合不相交。若$i \in D(x, y)$，则$y_i = z_i$，因此$x_i \ne z_i$和$i \in D(x, z)$。同理可得$D(y, z) \subseteq D(x, z)$。借助@prop:chan-metric的证明中的包含关系，$D(x, z)$是$D(x, y)$与$D(y, z)$的不交并，从而等式成立。反过来，若等式成立，则该证明中的两个不等式都取等号，所以$D(x, y)$和$D(y, z)$不相交，也没有$i$满足$y_i \notin \{x_i, z_i\}$。在计数时，在$x_i = z_i$成立的地方，$y_i = x_i$的取值被唯一确定，而$y_i$在其余$d(x, z)$个位置上各有2种选择。在$Q_n$中，这些$y$是从$x$到$z$的最短路径上的顶点：这样的路径按某种顺序把$D(x, z)$中的每个位置各翻转一次。
:::

::: solution exr:chan-ml-qary
当$y_i = x_i$时，该位置上的概率为$1 - p$；当$y_i \ne x_i$时，该位置上的概率为$p/(q - 1)$。所以
$$ \mathbb{P}(y \mid x) = (1 - p)^{n - d} \Bigl( \frac{p}{q - 1} \Bigr)^{d} = (1 - p)^n \lambda^d , \quad \lambda = \frac{p}{(q - 1)(1 - p)} , $$
以$d = d(x, y)$为准。对于$0 < p < 1$，我们有$\lambda > 0$，且$\lambda < 1$当且仅当$p < (q - 1)(1 - p)$，即$p < 1 - 1/q$。因此@prop:chan-ml-nearest的证明成立。对于$p = 1 - 1/q$，每个输出字母的概率为$1/q$，无论输入如何。输出是均匀的，且与输入无关。
:::

::: solution exr:chan-correct-sharp
将$c$在它与$c'$不同的$d$个位置上进行修改，得到$c'$。这些$d$个错误会产生一个码字，因此无法被检测到。对于第二个论断，设$y$为$c$，其中$\lceil d/2 \rceil$个位置被改为$c'$的字母。则$d(y, c) = \lceil d/2 \rceil \le t$，且$d(y, c') = \lfloor d/2 \rfloor \le d(y, c)$。所以$c'$至少和$c$一样接近$y$。
:::

::: solution exr:chan-hamming-fail
对于$p = 0.01$，概率是$0.002031$；对于$p = 0.001$，概率是$0.0000209$。失败是指至少出现2个错误，所以失败概率是$\sum_{i \ge 2} \binom{7}{i} p^i (1 - p)^{7 - i} = 21 p^2 (1 - p)^5 + O(p^3) = 21 p^2 + O(p^3)$。$21 = \binom{7}{2}$计数的是能够同时翻转的位置对的数量。不使用编码时，4位数据发生失败的概率分别为$0.0394$和$0.0040$。编码把失败概率降低到原来的约$4/(21 p)$，在$p = 0.01$时为19，在$p = 0.001$时为190。
:::

::: solution exr:chan-weight-parity
一个位置在$\operatorname{wt}(x + y)$中贡献1，当且仅当$x_i$和$y_i$中恰好有一个为1。这种情况下，它在$\operatorname{wt}(x) + \operatorname{wt}(y)$中贡献1；两个都为1时贡献2，这正是$2 \operatorname{wt}(x \wedge y)$减去的部分。因此$d(x, y) = \operatorname{wt}(x + y)$与$\operatorname{wt}(x) + \operatorname{wt}(y)$奇偶性相同；当两个权值都是偶数时，这个奇偶性为偶。在长度为8的新码中，所有权值都是偶数，所以所有距离都是偶数。添加一位比特不会使距离减小，所以所有距离都至少为3，从而至少为4。码字$0000000$和$1110000$分别变为$00000000$和$11100001$，它们的距离为4。所以这个码是$(8, 16, 4)$码。
:::

::: solution exr:chan-repetition-bound
$P_5 = 10 p^3 (1 - p)^2 + 5 p^4 (1 - p) + p^5 = 0.0081 + 0.00045 + 0.00001 = 0.00856$，而上界是$0.1 \cdot 0.36^2 = 0.01296$。计算机给出$P_{21} = 1.35 \cdot 10^{-6}$和$P_{23} = 4.7 \cdot 10^{-7}$，所以$n = 23$，码率为$1/23 = 0.043$。
:::

::: solution exr:chan-compute-bsc
以种子1开始时，各项计数如下，预测值及其标准差$\sqrt{10^5 P (1 - P)}$写在括号里。对于$p = 0.01$：重复 107（119.1，标准差 10.9），汉明 212（203.1，标准差 14.2）。对于$p = 0.05$：重复 2799（2868.6，标准差 52.8），汉明 4399（4438.1，标准差 65.1）。对于$p = 0.2$：重复 35471（35548.6，标准差 151.4），汉明 42402（42328.3，标准差 156.2）。所有计数都在1.4个标准差以内。

最后一个问题的答案是否定的。重复方案成功的概率是$(1 - 3p^2 + 2p^3)^4 = (1 - p)^8 (1 + 2p)^4$，汉明方案成功的概率是$(1 - p)^7 + 7p(1 - p)^6 = (1 - p)^6 (1 + 6p)$。将两者都除以$(1 - p)^6$后相减：
$$ (1 - p)^2 (1 + 2p)^4 - (1 + 6p) = p^2 (9 - 8p - 24p^2 + 16p^4) . $$
括号内的因子在$-8 - 48p + 64p^3 < 0$处的导数为$[0, 1/2]$，且在$p = 1/2$处等于0。因此它在$0 < p < 1/2$处为正，重复方案在那里失效的频率更少。在$p = 1/2$处，两种方案失效的概率均为$15/16$。重复方案以12位替代了7位。
:::

::: solution exr:chan-lean-triangle
```lean
import Mathlib.Data.ZMod.Defs
import Mathlib.InformationTheory.Hamming

/-- The Hamming distance is symmetric. -/
example {n : ℕ} (x y : Fin n → ZMod 2) : hammingDist x y = hammingDist y x :=
  hammingDist_comm x y

/-- The triangle inequality of the Hamming distance. -/
example {n : ℕ} (x y z : Fin n → ZMod 2) :
    hammingDist x z ≤ hammingDist x y + hammingDist y z :=
  hammingDist_triangle x y z

/-- The distance is the weight of the difference. -/
example {n : ℕ} (x y : Fin n → ZMod 2) : hammingDist x y = hammingNorm (x - y) := by
  rw [hammingDist_comm, hammingDist_eq_hammingNorm, neg_add_eq_sub]

/-- The distance is zero exactly for equal words. -/
example {n : ℕ} (x y : Fin n → ZMod 2) : hammingDist x y = 0 ↔ x = y :=
  hammingDist_eq_zero

/-- The words 10110 and 00101 differ in three places. -/
example : hammingDist (![1, 0, 1, 1, 0] : Fin 5 → ZMod 2) ![0, 0, 1, 0, 1] = 3 := by
  decide
```
:::

::: solution exr:chan-ball-entropy-limit
设 $r = \lfloor xn \rfloor$ 和 $x_n = r/n$。则 $x_n \le x \le 1 - 1/q$，所以 @thm:chan-ball-entropy 在 $x_n$ 下成立，并给出
$$ h_q(x_n) - \frac{\log_q (n + 1)}{n} \le \frac{1}{n} \log_q V_q(n, r) \le h_q(x_n) . $$
由于$x - 1/n < x_n \le x$，我们有$x_n \to x$；又因为$h_q$连续，所以有$h_q(x_n) \to h_q(x)$。此外$\log_q(n + 1)/n \to 0$。两边都趋近于$h_q(x)$。对于$x > 1 - 1/q$，半径为$\lfloor xn \rfloor$的球包含半径为$\lfloor (1 - 1/q) n \rfloor$的球，并且位于$A^n$内。因此这个量介于$1 - 1/q$的值（它趋近于$h_q(1 - 1/q) = 1$）与$\frac{1}{n} \log_q q^n = 1$之间。
:::

::: hint exr:chan-shannon-bec
按照@thm:chan-shannon-bsc的证明。取$\gamma > 0$满足$\eta = 1 - p - \gamma - R > 0$。由切比雪夫不等式，擦除位数超过$(p + \gamma) n$的概率至多为$p(1 - p)/(\gamma^2 n)$。否则至少有$(1 - p - \gamma) n$位到达，而一个均匀词$x_j$在这些位上与$x_i$相符的概率至多为$2^{-(1 - p - \gamma) n}$。在$2^{k+1}$个词中，这样的$j$的平均个数至多为$4 \cdot 2^{-\eta n}$。然后删去较差的一半。
:::

::: solution exr:chan-bec-linear
设$\bar{E}$是$E$的补集，设$H_E$和$H_{\bar{E}}$分别是$H$的列向量在$E$和$\bar{E}$中的矩阵。一个长度为$c_i = y_i$、以$i \in \bar{E}$为参数的词$c$属于$C$当且仅当$H c = H_E c_E + H_{\bar{E}} y_{\bar{E}} = 0$，即$H_E c_E = H_{\bar{E}} y_{\bar{E}}$在$\mathbb{F}_2$上成立。发送码字给出一个解，因此所有解都是该解加上$H_E$的零空间。当且仅当该零空间为$\{0\}$时，存在唯一解，即当$H_E$的列向量线性无关时成立。汉明矩阵的列是$\mathbb{F}_2^3$中7个非零向量。其中任意两个列向量线性无关，因为它们互不相同且非零，所以可以纠正任意两次错误。列1、2和3是相关的，因为$001 + 010 = 011$，所以$E = \{1, 2, 3\}$无法被纠正。列1、2和4是$001$、$010$和$100$，这三个向量线性无关，因此$E = \{1, 2, 4\}$可以被纠正。
:::

::: hint exr:chan-shannon-words
1. 香农的算法：从发送一个比特的总不确定性中，减去收到比特已知后仍剩下的关于该比特的不确定性。每100个比特中错1个时，发送每个比特贡献$h(0.01) = 0.081$比特，所以每秒为81比特，而$1000 - 81 = 919$。
2. 如同证明的最后一步，对均匀的索引使用马尔可夫不等式。反之，若一个码的每个码字以小于$\varepsilon$的概率出错，则它的平均出错概率小于$\varepsilon$。
3. 速率$0.9$低于$0.919$。取@thm:chan-shannon-bsc中的码，取$R = 0.9$、$\varepsilon = 10^{-9}$，并让码长$n$很大。收集源数据的$\lceil 0.9 n \rceil$个比特，把它们作为一个$n$比特的码字在$n/1000$秒内发送，然后解码。延迟约为$n/1000$秒。
:::
