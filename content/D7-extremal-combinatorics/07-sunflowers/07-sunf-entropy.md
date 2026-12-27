---
title: 熵的四条规则
---

## 熵

熵衡量的是在看到一个随机集合之前，我们对它有多少不知道。它把关于一个族的大小的问题转化为关于单个点的问题。本节和下一节中，所有随机变量都只有有限多个取值。

::: definition def:sunf-entropy (熵与条件熵)
设$X$和$Y$是同一个概率空间上的随机变量。$X$的*香农熵*是
$$ H(X) = \sum_x \mathbb{P}(X = x) \, \log_2 \frac{1}{\mathbb{P}(X = x)} , $$
其中$x$遍历满足$\mathbb{P}(X = x) > 0$的值。对满足$\mathbb{P}(Y = y) > 0$的值$y$，令$H(X \mid Y = y)$为给定$Y = y$时$X$的条件分布的熵。$X$在给定$Y$时的*条件熵*是平均值
$$ H(X \mid Y) = \sum_y \mathbb{P}(Y = y) \, H(X \mid Y = y) . $$
:::

熵只取决于概率，与取值的名称无关。如果$X$只取两个值，概率为$x$和$1 - x$，则$H(X) = h(x)$，其中函数
$$ h(x) = - x \log_2 x - (1 - x) \log_2 (1 - x) \quad (0 < x < 1) , \qquad h(0) = h(1) = 0 . $$ {#eq:sunf-binary}
它在$[0, 1]$上连续，关于$\frac 12$对称，且在$[0, \frac 12]$上递增，因为$h'(x) = \log_2 \frac{1-x}{x}$。最大值为$h(\frac 12) = 1$。@fig:sunf-entropy说明了这一点。

::: figure fig:sunf-entropy {fig=d7-sunf-entropy width=1}
函数$h$。若一个点在随机集合中缺失的概率为$x$，则它在两个独立的该集合的并集中缺失的概率为$x^2$。(a) 当$x = 0.8$时，值从$h(0.8) = 0.722$增至$h(0.64) = 0.943$。(b) 当$x = 0.4$时，值从$h(0.4) = 0.971$降至$h(0.16) = 0.634$。
:::

对多个变量，$H(X, Y)$是配对$(X, Y)$的熵，而$H(X \mid Y, Z)$表示条件是配对$(Y, Z)$。

::: proposition prop:sunf-entropy-rules (四条规则)
设$X$、$Y$、$X_1, \dots, X_n$为取有限多个值的随机变量。

1. 若$X$取$m$个概率为正的值，则$0 \le H(X) \le \log_2 m$。等号$H(X) = 0$仅当$m = 1$，而等号$H(X) = \log_2 m$仅当所有$m$个值概率相同。
2. $H(X, Y) = H(Y) + H(X \mid Y)$，因此
$$ H(X_1, \dots, X_n) = \sum_{i=1}^n H(X_i \mid X_1, \dots, X_{i-1}) . $$ {#eq:sunf-chain}
3. $H(X \mid Y) \le H(X)$，当$X$和$Y$相互独立时取等号。
4. 对$Y$的取值上的每个函数$g$，都有$H(X \mid Y) \le H(X \mid g(Y))$。
:::

@eq:sunf-chain中$i = 1$那一项没有条件，表示$H(X_1)$。规则2是*链式法则*。规则3和规则4说明，平均而言，知道信息更多不会使熵增大。

::: proof
我们对$t > 0$使用$\log_2 t \le \frac{t - 1}{\ln 2}$，仅当$t = 1$时取等号。这里$\ln$是自然对数。记$p(x) = \mathbb{P}(X = x)$、$p(y) = \mathbb{P}(Y = y)$和$p(x, y) = \mathbb{P}(X = x, Y = y)$。所有求和都遍历概率为正的值。

*规则1.* $H(X)$的所有项都不小于0，且一项为0仅当$p(x) = 1$。关于上界，
$$ H(X) - \log_2 m = \sum_x p(x) \log_2 \frac{1}{m \, p(x)} \le \frac{1}{\ln 2} \sum_x \Big( \frac 1m - p(x) \Big) = 0 , $$
仅当$m \, p(x) = 1$对所有$x$成立时取等号。

*规则2.* 有$p(x, y) = p(y) \, \mathbb{P}(X = x \mid Y = y)$。对两边取$\log_2$的倒数，乘以$p(x, y)$，并对所有对求和。第一部分给出$\sum_y p(y) \log_2 \frac{1}{p(y)} = H(Y)$，第二部分给出$H(X \mid Y)$。$n$个变量的公式由归纳法得到，用到$X = X_n$和$Y = (X_1, \dots, X_{n-1})$。

*规则3.* 根据规则2，$H(X \mid Y) = \sum p(x, y) \log_2 \frac{p(y)}{p(x, y)}$，以及$H(X) = \sum p(x, y) \log_2 \frac{1}{p(x)}$。所以
$$ H(X \mid Y) - H(X) = \sum_{x, y} p(x, y) \log_2 \frac{p(x) \, p(y)}{p(x, y)} \le \frac{1}{\ln 2} \sum_{x, y} \big( p(x) \, p(y) - p(x, y) \big) \le 0 . $$
最后一个和遍历满足$p(x, y) > 0$的对。在这些对上，乘积$p(x) p(y)$之和至多为1，而数$p(x, y)$之和为1。$X$和$Y$独立时，所有对数都为0。

*规则4.* 设$z$是$g(Y)$的一个具有正概率的取值，且在给定$g(Y) = z$的条件下应用规则3。对于$g(y) = z$，条件$Y = y$包含条件$g(Y) = z$。所以
$$ \sum_{y : \, g(y) = z} \mathbb{P}(Y = y \mid g(Y) = z) \, H(X \mid Y = y) \le H(X \mid g(Y) = z) . $$
乘以$\mathbb{P}(g(Y) = z)$，并对所有$z$求和。
:::

::: example ex:sunf-entropy (三个集合)
设$A$是集合族$\emptyset$、$\{1\}$、$\{1, 2\}$中的随机成员，每个成员的概率均为$\frac 13$。则$H(A) = \log_2 3 = 1.585$。现在我们先问点1，再问点2。若$i \in A$，令$A_i = 1$；否则令$A_i = 0$。我们有$\mathbb{P}(A_1 = 1) = \frac 23$，所以$H(A_1) = h(\frac 23) = 0.918$。若$A_1 = 0$，则$A_2 = 0$，且没有任何点是开着的。若$A_1 = 1$，则$A_2$以相同的概率取0或1，其熵为1。所以$H(A_2 \mid A_1) = \frac 13 \cdot 0 + \frac 23 \cdot 1 = 0.667$。总和为$1.585$，正如链式法则所述。
:::

::: pitfall pit:sunf-entropy-value (一个条件值可以增大熵)
规则3是关于所有取值$Y$的平均值。对单个取值，它可能不成立。抛一枚均匀硬币$Y$。若正面朝上，令$X$为第二次抛均匀硬币的结果，0或1。若反面朝上，令$X = 0$。则$\mathbb{P}(X = 1) = \frac 14$，且$H(X) = h(\frac 14) = 0.811$。但$H(X \mid Y = \text{heads}) = 1$更大。平均值是$H(X \mid Y) = \frac 12$。
:::

## 家庭与熵

集合族$\mathcal{F}$中的均匀随机成员具有熵$\log_2 \lvert \mathcal{F} \rvert$。这就是熵的计数方式。

::: proposition prop:sunf-entropy-count (频率限制集合族的大小)
设$\mathcal{F}$是$[n]$的非空子集族，且$p_i$是其中包含$i$的成员所占的比例。则$\log_2 \lvert \mathcal{F} \rvert \le h(p_1) + \dots + h(p_n)$。
:::

::: proof
设$A$是$\mathcal{F}$中的均匀随机成员，且$A_i$如@ex:sunf-entropy所述。集合$A$与列表$(A_1, \dots, A_n)$互相决定。根据规则1、2和3，
$$ \log_2 \lvert \mathcal{F} \rvert = H(A_1, \dots, A_n) = \sum_{i=1}^n H(A_i \mid A_1, \dots, A_{i-1}) \le \sum_{i=1}^n H(A_i) = \sum_{i=1}^n h(p_i) . $$
:::

::: example ex:sunf-binomial-sum (二项式系数的和)
设$0 \le \alpha \le \frac 12$，并设$\mathcal{F}$为$[n]$的所有至多含$\alpha n$个点的子集构成的集合族。由对称性，所有$p_i$都相等。它们的和是成员大小的平均值，不超过$\alpha n$。所以$p_i \le \alpha$，且$h(p_i) \le h(\alpha)$。我们得到
$$ \sum_{0 \le a \le \alpha n} \binom na \le 2^{h(\alpha) n} . $$
对于$\alpha = \frac 13$我们有$h(\frac 13) = \log_2 3 - \frac 23 = 0.918\ldots$。这是证明@prop:sunf-cube中第二步的界。
:::

::: check chk:sunf-entropy
1. 一个公平的骰子显示$X$。设$Y$为0，当$X$为偶数时；为1，当$X$为奇数时。求$H(X)$、$H(Y)$和$H(X \mid Y)$。
2. 什么情况下$H(X \mid Y) = 0$？
3. 设$\mathcal{F}$是$[n]$的子集族，满足$n \ge 1$和$\lvert \mathcal{F} \rvert \ge 2^{n/2}$。证明存在一点，它属于至少11%的成员。（我们有$h(0.11) < 0.5$。）
:::
