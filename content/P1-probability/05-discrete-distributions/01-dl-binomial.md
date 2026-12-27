---
title: 伯努利与二项式
---

一份测验有 10 道题，每题有四个选项，其中恰好有一个正确答案。一个完全不懂的学生会随机选择每道题的答案。及格分数是 5 分。学生及格的概率是多少？每道题是一次试验，结果只有两种：答对或答错，每次答对的概率是$\frac14$，与其他题目无关。答对题目的总数是 10 次这样的试验之和。本节介绍它的分布。

## 一次试验

最简单的随机变量取两个值。我们称值1为成功，值0为失败，无论实验是什么。

::: definition def:bernoulli (伯努利分布)
设$0 \le p \le 1$。随机变量$X$服从参数为$p$的**伯努利分布**，当且仅当$\mathbb{P}(X = 1) = p$且$\mathbb{P}(X = 0) = 1 - p$。记作$X \sim \operatorname{Ber}(p)$。
:::

::: lean def:bernoulli
:::

若事件$A$满足$\mathbb{P}(A) = p$，则它的指示量$\mathbf{1}_A$服从分布$\operatorname{Ber}(p)$；每个伯努利变量都是事件$\{X = 1\}$的指示量。第 4 章计算了$\mathbb{E}[\mathbf{1}_A] = p$和$\operatorname{Var}(\mathbf{1}_A) = p(1 - p)$（@ex:exp-variance-examples）。例如：投一枚硬币，正面出现的概率为$p$；新生儿是女孩；灯在第一年内失效。只要我们指定哪个结果是成功，每一种都是伯努利试验。

## 许多试验

现在独立地重复试验$n$次。第二章为这一情形构建了概率空间：在@thm:cp-coin-tossing的模型中，事件$H_1, H_2, \ldots$“第$i$次试验成功”相互独立，每次成功的概率为$p$。设$X$为前$n$次试验中的成功次数。

::: definition def:binomial (二项分布)
设$n \ge 1$为整数且$0 \le p \le 1$。随机变量$X$服从参数为$n$和$p$的**二项分布**，如果
$$ \mathbb{P}(X = k) = \binom{n}{k} p^k (1 - p)^{n - k}, \qquad k = 0, 1, \ldots, n . $$
我们写$X \sim \operatorname{Bin}(n, p)$。
:::

::: lean def:binomial
:::

在$n$次独立试验中，每次成功的概率为$p$，成功次数服从这个分布。恰好$k$次成功的结果是一个由$n$个字母组成的序列，其中有$k$个 1。由独立性，每个这样的序列的概率为$p^k (1 - p)^{n-k}$；这样的序列共有$\binom{n}{k}$个，每个对应成功位置的一种选择。二项式定理表明这些概率之和为$(p + 1 - p)^n = 1$，因此该定义给出一个概率质量函数。分布$\operatorname{Bin}(1, p)$就是$\operatorname{Ber}(p)$。

::: example ex:dl-quiz (例题：测验)
设$X \sim \operatorname{Bin}(10, \frac14)$为猜答案的学生答对的题目数。则
$$ \mathbb{P}(X = 2) = \binom{10}{2} \Big(\frac14\Big)^2 \Big(\frac34\Big)^8 = 45 \cdot \frac{3^8}{4^{10}} \approx 0.282 . $$
通过的概率是$\mathbb{P}(X \ge 5) = \sum_{k=5}^{10} \binom{10}{k} 4^{-k} (\frac34)^{10-k} \approx 0.078$。所以猜答案的学生大约每十三次中通过一次。最可能的得分是 2，平均得分是$10 \cdot \frac14 = 2.5$，由下面的@thm:binomial-mean-variance可得。
:::

反例：从一副 52 张牌中依次抽 10 张，不放回，统计其中红桃的张数。每张牌是红桃的概率为$\frac14$，但各次抽取不独立：抽到三张红桃后，下一张是红桃的概率为$\frac{10}{49}$，而不是$\frac{13}{49}$。因此红桃的张数不服从二项分布，它服从超几何分布，而@sec:dl-hypergeometric表明，当牌堆很大时它接近于$\operatorname{Bin}(10, \frac14)$。

## 均值与方差

二项计数是$n$个指示变量之和，每个试验对应一个。由线性性立即得到均值$np$，如第 4 章所示。这里我们从概率出发计算均值和方差。这个方法用到一个二项系数的恒等式，也适用于其他分布。

::: theorem thm:binomial-mean-variance (二项分布的均值和方差)
如果$X \sim \operatorname{Bin}(n, p)$，那么$\mathbb{E}[X] = np$和$\operatorname{Var}(X) = np(1 - p)$。
:::

::: proof
对$1 \le k \le n$，有$k \binom{n}{k} = n \binom{n-1}{k-1}$，因为两边都计算了从$n$人中选出$k$人组成团队并指定队长的选法数。因此，令$j = k - 1$，有
$$ \mathbb{E}[X] = \sum_{k=1}^{n} n \binom{n-1}{k-1} p^k (1-p)^{n-k} = np \sum_{j=0}^{n-1} \binom{n-1}{j} p^j (1-p)^{n-1-j} = np , $$
因为最后一个和是$\operatorname{Bin}(n - 1, p)$分布的概率之和。同理，对$2 \le k \le n$有$k(k-1) \binom{n}{k} = n(n-1) \binom{n-2}{k-2}$，同样的步骤给出$\mathbb{E}[X(X-1)] = n(n-1) p^2$。（当$n = 1$时两边都是 0。）所以由@prop:variance-formula，有
$$ \operatorname{Var}(X) = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] - \mathbb{E}[X]^2 = n(n-1)p^2 + np - n^2 p^2 = np(1 - p) . $$
:::

::: lean thm:binomial-mean-variance
:::

标准差$\sqrt{np(1-p)}$按$\sqrt{n}$的量级增长，而均值按$n$的量级增长。所以成功频率$X/n$的均值为$p$，标准差为$\sqrt{p(1-p)/n}$，它趋于 0。这是第 10 章大数定律的第一个迹象。

## 形状

@fig:dl-binomial-shapes展示了二项概率质量函数。当$p = \frac12$时，各条关于$\frac{n}{2}$对称，因为$\binom{n}{k} = \binom{n}{n-k}$。当$p$较小时，概率集中在 0 附近，右侧拖得很长。随着$n$增大，各条像$\sqrt{n}$那样展开，呈钟形。第 11 章会解释钟形。

::: figure fig:dl-binomial-shapes {fig=p1-binomial-shapes width=1}
二项概率质量函数。(a)$n = 10$，其中$p = 0.1$、$0.5$和$0.8$：随着$p$增大，概率向右移动，众数为$\lfloor (n+1)p \rfloor$。(b)$p = 0.3$，其中$n = 10$、$30$和$100$，以点连线表示：概率展开，并在$np$附近呈钟形。
:::

::: proposition prop:dl-binomial-mode (二项概率先上升，后下降)
设$X \sim \operatorname{Bin}(n, p)$，其中$0 < p < 1$，并设$b(k) = \mathbb{P}(X = k)$。则当$k < (n + 1)p - 1$时$b(k + 1) > b(k)$，当$k > (n + 1)p - 1$时$b(k+1) < b(k)$。所以$b$在$k = \lfloor (n + 1) p \rfloor$处最大；当$(n+1)p$为整数时，在$(n+1)p - 1$处也最大。
:::

::: proof
对于$0 \le k < n$，
$$ \frac{b(k + 1)}{b(k)} = \frac{\binom{n}{k+1}}{\binom{n}{k}} \cdot \frac{p}{1 - p} = \frac{(n - k) \, p}{(k + 1)(1 - p)} . $$
这个比值大于 1 当且仅当$(n - k) p > (k + 1)(1 - p)$，即$k < (n+1)p - 1$。所以当$k < (n+1)p - 1$时概率上升，之后下降。最大值在第一个满足$k \ge (n+1)p - 1$的$k$处，即$\lceil (n+1)p - 1 \rceil$。当$(n+1)p$不是整数时，它等于$\lfloor (n+1)p \rfloor$。当它是整数时，在$k = (n+1)p - 1$处比值为 1，$k$和$k + 1$都取最大值。
:::

::: lean prop:dl-binomial-mode
:::

对于测验，$(n + 1)p = \frac{11}{4}$，因此众数是2，正如@ex:dl-quiz所发现的。

::: pitfall pit:dl-binomial-conditions (检查两个条件)
一个计数服从二项分布，当且仅当各次试验相互独立，且每次试验的成功概率相同。一周中的雨天数量不满足第一个条件，因为降雨往往持续。抛掷10枚不同的硬币，正面出现的次数不满足第二个条件（如果这些硬币的偏向不同）。由线性性，指示变量之和的均值仍是均值之和，但概率和方差会改变。
:::

::: check chk:dl-binomial
1. 将一枚均匀的骰子掷6次。求恰好出现两次六点的概率，以及六点出现次数的均值。
2. 哪一种更可能：掷一枚骰子4次至少出现一次六点，还是掷两枚骰子24次至少出现一次双六点？
3. 设 $X \sim \operatorname{Bin}(n, p)$。证明 $n - X \sim \operatorname{Bin}(n, 1 - p)$。
:::
