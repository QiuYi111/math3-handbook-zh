---
title: 答案与解法
---

## 检查一下自己的理解

::: answer chk:dp-spaces
1. 这36种结果中有6种数值相同，因此它们不同的概率是$30/36 = 5/6$。和为2、3和4的情况来自$1 + 2 + 3 = 6$种结果，其概率为$1/6$。
2. $p(c) = 1 - 1/2 - 1/3 = 1/6$，以及$\mathbb{P}(\{a, c\}) = 1/2 + 1/6 = 2/3$。
3. 由@prop:dp-rules的第5部分可知，$\mathbb{P}(A \cap B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cup B) \ge 0.6 + 0.7 - 1 = 0.3$。
:::

::: answer chk:dp-conditional
1. 和为 8 来自这 5 种结果 $(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)$，所以答案是 $1/5$。
2. $\mathbb{P}(\text{red}_1 \mid \text{red}_2) = (6/20) / (3/5) = 1/2$.
3. $\mathbb{P}(I \mid T) = 0.095 / (0.095 + 0.045) \approx 0.679$.
:::

::: answer chk:dp-independence
1. 是的：$\mathbb{P}(\text{heart}) = 1/4$，$\mathbb{P}(\text{ace}) = 1/13$，而红桃A的概率是$1/52 = \frac{1}{4} \cdot \frac{1}{13}$。
2. $0 \le \mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0$，所以 $\mathbb{P}(A \cap B) = 0 = \mathbb{P}(A) \, \mathbb{P}(B)$。
3. 不是。$\mathbb{P}(A \cap B) = 0$，但$\mathbb{P}(A) \, \mathbb{P}(B) > 0$。
:::

::: answer chk:dp-expectation
1. $0 \cdot \frac14 + 1 \cdot \frac12 + 2 \cdot \frac14 = 1$.
2. 由线性性质，$10 \cdot \frac16 = \frac53$。
3. $\mathbb{E}[X^2] = (1 + 4 + 9 + 16 + 25 + 36)/6 = 91/6 \approx 15.17$，和$\mathbb{E}[X]^2 = 49/4 = 12.25$。它们不同；差异在于方差。
:::

::: answer chk:dp-variance
1. $100 \cdot \frac12 \cdot \frac12 = 25$.
2. $\mathbb{P}(X \ge 10) \le 2/10 = 1/5$.
3. 我们需要$1/(4T \cdot 0.005^2) \le 0.05$，所以$T \ge 200\,000$。
:::

::: answer chk:dp-trials
1. $\binom{6}{3}/2^6 = 20/64 = 5/16$，和 $1 - 2^{-6} = 63/64$。
2. 我们需要$\binom{n}{2} \ge 365$，所以$n(n - 1) \ge 730$。由于$27 \cdot 26 = 702$和$28 \cdot 27 = 756$，答案是$n = 28$。
3. $4 H_4 = 4 \cdot \frac{25}{12} = \frac{25}{3} \approx 8.33$.
:::

::: answer chk:dp-method
1. $K_4$有6条边，因此某个割至少包含3条边。由两个顶点构成的集合$S$形成一个包含4条边的割。
2. $\binom{4}{4} \, 2^{1 - 6} = 1/32$.
3. 如果所有数值都不超过 2，那么平均值也不超过 2（由@def:expectation-finite可知）。
:::

## 练习题

::: solution exr:dp-counting
1. 结果是$6^3 = 216$个三元组。有三个互不相同的数出现的结果占$6 \cdot 5 \cdot 4 = 120$个，因此概率是$5/9$。
2. 结果是$\binom{52}{5}$手牌。从4张A中选2张，从其余48张牌中选3张：$\binom{4}{2} \binom{48}{3} / \binom{52}{5} = 103\,776 / 2\,598\,960 \approx 0.040$。
3. 结果是$3^6 = 729$个单词。由@thm:multinomial-count可知，每个字母都恰好出现两次的单词有$6!/(2!\,2!\,2!) = 90$个，因此概率为$90/729 = 10/81$。
4. 交换数值1和2，给出了“1在2之前”的排列与“2在1之前”的排列之间的双射。因此概率为$1/2$。
:::

::: solution exr:dp-dice-events
1. $\mathbb{P}(A) = \mathbb{P}(B) = 1/2$。和为 10、11、12 的情况来自$3 + 2 + 1 = 6$种结果，所以$\mathbb{P}(C) = 1/6$。事件$A \cap C$是$\{(4, 6), (6, 4), (6, 5), (6, 6)\}$，所以$\mathbb{P}(C \mid A) = (4/36)/(1/2) = 2/9$和$\mathbb{P}(A \mid C) = 4/6 = 2/3$。
2. $A \cap B$是“两个骰子都是偶数”，有$9/36 = 1/4 = \mathbb{P}(A) \, \mathbb{P}(B)$：独立。$\mathbb{P}(A \cap C) = 4/36$，但乘积是$3/36$：不独立。$B \cap C$是“点数和为10或12”，概率为$4/36$，而乘积为$3/36$：不独立。
3. 每个$A \cap B$、$A \cap D$和$B \cap D$都是“两个骰子均为偶数”的事件，概率为$1/4$，因此这三个事件两两独立。$A \cap B \cap D$也是“两个骰子均为偶数”的事件，概率为$1/4 \ne 1/8$，所以它们不独立。
:::

::: solution exr:dp-expectation-small
1. 抛掷次数$N$具有$\mathbb{P}(N = 1) = 1/2$、$\mathbb{P}(N = 2) = 1/4$和$\mathbb{P}(N = 3) = 1/4$，因为无论第三次抛掷结果如何，它都发生在两个连续出现尾部之后。所以$\mathbb{E}[N] = 1/2 + 2/4 + 3/4 = 7/4$。
2. 当两个骰子都不超过$k$时，$M \le k$，所以$\mathbb{P}(M \le k) = k^2/36$。由@prop:dp-tail-sum得$\mathbb{E}[M] = \sum_{k=0}^{5} (1 - k^2/36) = 6 - 55/36 = 161/36 \approx 4.47$。
3. 两个骰子相互独立，每个骰子的方差为$35/12$，因此它们的和的方差为$35/6$，依据@prop:dp-variance-rules。
:::

::: solution exr:dp-binomial-small
1. 答对的题数$X$服从二项分布，参数为$n = 10$和$q = 1/4$。所以$\mathbb{P}(X \ge 8) = \bigl(\binom{10}{8} 3^2 + \binom{10}{9} 3 + 1\bigr)/4^{10} = 436/1\,048\,576 \approx 0.00042$。
2. 均值是$10/4 = 2.5$，方差是$10 \cdot \frac14 \cdot \frac34 = 1.875$。
3. $X \ge 8$蕴含$\lvert X - 2.5 \rvert \ge 5.5$，所以由切比雪夫不等式得$\mathbb{P}(X \ge 8) \le 1.875/5.5^2 \approx 0.062$。这个界成立，但大约大了150倍。
:::

::: solution exr:dp-bayes-tests
1. 在给定健康状况的条件下，两次结果相互独立，所以$\mathbb{P}(TT \mid I) = 0.95^2$和$\mathbb{P}(TT \mid I^c) = 0.05^2$。由@thm:bayes-finite得$\mathbb{P}(I \mid TT) = 0.009025/(0.009025 + 0.002475) \approx 0.785$。
2. 用先验概率$0.161$，贝叶斯法则再次给出$0.95 \cdot 0.161 / (0.95 \cdot 0.161 + 0.05 \cdot 0.839) \approx 0.785$。
3. 用$I$的贝叶斯法则除以$I^c$的贝叶斯法则。$\mathbb{P}(I \mid \cdot)/\mathbb{P}(I^c \mid \cdot)$的赔率从$1/99$开始，每得到一个阳性结果就乘以$0.95/0.05 = 19$。概率超过$0.99$时，赔率超过99，即当$19^k > 9801$时。由于$19^3 = 6859$和$19^4 = 130\,321$，需要四个阳性结果。
:::

::: solution exr:dp-monty-random
假设你选1号门。六个（汽车位置，主持人打开的门）对中，若主持人打开的是2号门或3号门，则每一对的概率为$\frac13 \cdot \frac12 = \frac16$。其中四种情形主持人会亮出一只山羊：汽车在1号门（两种情况）、汽车在2号门且打开3号门、汽车在3号门且打开2号门。在这后两种情形中，换门会获胜。所以答案是$(2/6)/(4/6) = 1/2$。在@fig:monty-hall中，主持人从不打开有汽车的门，所以他的选择带有信息。而在这里，他本可能亮出汽车。他门后的山羊排除了他本会亮出汽车的那两种情形，而在这两种情形中，汽车都不在你选的门后。
:::

::: solution exr:dp-fixed-points
1. 设$A_i$是事件$\sigma(i) = i$。有$(n - 1)!$个排列固定$i$，所以$\mathbb{P}(A_i) = 1/n$。由@eq:dp-count-mean，均值为$n \cdot \frac1n = 1$。
2. 设 $X = \sum_i \chi_{A_i}$。则 $X^2 = \sum_i \chi_{A_i} + \sum_{i \ne j} \chi_{A_i \cap A_j}$，因为 $\chi_{A_i}^2 = \chi_{A_i}$。对于 $i \ne j$，有 $(n - 2)!$个排列固定 $i$ 和 $j$，所以 $\mathbb{E}[X^2] = 1 + n(n - 1) \cdot \frac{(n-2)!}{n!} = 2$。由 @prop:dp-variance-rules得 $\operatorname{Var}(X) = 2 - 1 = 1$。
3. $X \ge 4$蕴含$\lvert X - 1 \rvert \ge 3$，其概率至多为$1/3^2 = 1/9$，依据@thm:chebyshev-finite。
4. 可以。一个均值为1、方差为1的随机变量，以接近$0.37$的概率取0；而$X$至少为2的那些值抵消了这些0。
:::

::: solution exr:dp-chebyshev-dice
1. 由线性性，$\mathbb{E}[S] = 100 \cdot \frac72 = 350$。骰子相互独立，所以$\operatorname{Var}(S) = 100 \cdot \frac{35}{12} \approx 291.7$。
2. $\mathbb{P}(\lvert S - 350 \rvert \ge 50) \le 291.7/2500 \approx 0.117$.
3. $S/n$的均值为$7/2$，方差为$\frac{1}{n^2} \cdot n \cdot \frac{35}{12} = \frac{35}{12 n}$，由@prop:dp-variance-rules得出。应用@thm:chebyshev-finite，取$t = \varepsilon$。
:::

::: solution exr:dp-simulate
以种子1运行，得到以下数值；你的结果会略有不同。

1. 当$n = 10, 20, 23, 30, 40, 50$时，估计值分别为$0.1168$、$0.4117$、$0.5078$、$0.7058$、$0.8909$和$0.9700$。由@eq:dp-birthday得到的精确值为$0.1169$、$0.4114$、$0.5073$、$0.7063$、$0.8912$和$0.9704$。
2. 各进行了10000次试验后，均值分别为$29.37$、$224.61$和$518.04$，而$n H_n = 29.29$、$224.96$和$518.74$则分别为相应的理论值。
3. 该估计的方差为$p(1 - p)/T \le 1/(4T)$，因此当$T = 100\,000$时，其标准差至多为$0.0016$。切比雪夫不等式说明，误差达到$0.007$或更大的概率至多为$0.052$。第1部分中的所有误差都小于$0.001$。
:::

::: solution exr:dp-lean-linearity
1. 展开定义，将乘积分配到和上，并将和拆开：

```lean
theorem expect_add {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (X Y : Ω → ℚ) :
    expect p (X + Y) = expect p X + expect p Y := by
  simp [expect, mul_add, Finset.sum_add_distrib]
```

2. 利用`Finset.mul_sum`将常数从求和式中提出，并比较各项：

```lean
theorem expect_smul {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (c : ℚ) (X : Ω → ℚ) :
    expect p (fun ω => c * X ω) = c * expect p X := by
  unfold expect
  rw [Finset.mul_sum]
  apply Finset.sum_congr rfl
  intro ω _
  ring
```

3. $p(\omega) \cdot 1$项在$A$上保留下来，$p(\omega) \cdot 0$项在$A$上消失：

```lean
theorem expect_indicator {Ω : Type} [Fintype Ω] [DecidableEq Ω] (p : Ω → ℚ) (A : Finset Ω) :
    expect p (fun ω => if ω ∈ A then 1 else 0) = ∑ ω ∈ A, p ω := by
  unfold expect
  simp only [mul_ite, mul_one, mul_zero]
  rw [Finset.sum_ite_mem, Finset.univ_inter]
```

4. 以上都不对。线性性是关于有限和的性质，对任意权重函数都成立。条件$p \ge 0$和$\sum p = 1$对$\mathbb{P}(\Omega) = 1$以及@prop:dp-markov这样的不等式很重要。
:::

::: hint exr:dp-coupon-tail
每个盒子以概率$1 - 1/n$错过类型$i$，且彼此独立，并且$1 - x \le e^{-x}$。第2部分，把$n$个界相加：$n e^{-t/n} \le n e^{-\ln n - c} = e^{-c}$。第3部分，取$c = \ln 100$，得到$t = \lceil 200 \ln 100 \rceil = 922$个盒子，几乎是均值的两倍。
:::

::: hint exr:dp-cut-greedy
每移动一次，割中至少增加一条边，而割最多有$m$条边，因此过程会停止。最后，每个顶点至少有一半的边在割中。对所有顶点求和：这个和把每条割边计算了两次，得到$2 \lvert \text{cut} \rvert \ge \sum_v d(v)/2 = m$。第3部分，取$K_{2k}$中由$S$个顶点组成的集合，其中$s$个顶点属于一侧，就得到一个有$s(2k - s) \le k^2$条边的割。
:::

::: hint exr:dp-independent-order
若$u$和$v$相邻且都属于$I$，则彼此都在对方之前。第2部分，在$v$和它的$d(v)$个邻居中，每个成为第一个的概率相同。然后利用@eq:dp-count-mean和@prop:dp-first-moment的第1部分。
:::

::: hint exr:dp-quicksort
在选中来自$\{z_i, \dots, z_j\}$的主元之前，这些数一直留在一个列表中。若第一个这样的主元严格位于$z_i$和$z_j$之间，就会把它们永久分开。这$j - i + 1$个数中的每一个成为第一个主元的概率相同。第3部分，按$d = j - i + 1$给这些数对分组：对给定的$d$，有$n - d + 1$个数对，并且$\sum_{d=2}^{n} (n + 1 - d) \cdot \frac{2}{d} = 2(n + 1)(H_n - 1) - 2(n - 1)$。对$n = 1000$运行`QuickCompares`共2000次试验，得到均值$10\,987.0$，而精确值为$2 \cdot 1001 \cdot H_{1000} - 4000 \approx 10\,985.9$。
:::
