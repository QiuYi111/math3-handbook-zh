---
title: 悲观估计量
---

该方法需要每一步中坏事件的条件概率，而这往往难以计算。证明中也很少直接计算它：通常用上界代替，例如用并集界和指数矩。1988年，P. 拉加万发现，这样的上界可以替代精确值[@raghavan1988]。

## 定义

设$a_1, \dots, a_n$是取有限个值的独立随机选择，设$B$是坏事件。如@sec:drnd-conditional中所做，$A(a_1, \dots, a_j)$表示前$j$次选择取给定值的事件。如果这个事件的概率为正，就称前缀$(a_1, \dots, a_j)$是可能的。

::: definition def:drnd-pessimistic (悲观估计量) {lean="none: conditional probabilities of prefixes in the method of conditional expectations, which is not modeled"}
$B$的一个**悲观估计量**是一族定义在可能前缀上的函数$U_j(a_1, \dots, a_j)$，其中$0 \le j \le n$，并满足以下两条性质。

1. 上界：$\mathbb{P}(B \mid A(a_1, \dots, a_j)) \le U_j(a_1, \dots, a_j)$对每一个可能的前缀成立。
2. 不增加：对每个满足$j < n$的可能前缀，下一个选择总存在某个值$a$，使得所得前缀仍可能，且满足$U_{j+1}(a_1, \dots, a_j, a) \le U_j(a_1, \dots, a_j)$。
:::

条件概率$\mathbb{P}(B \mid A(a_1, \dots, a_j))$是一个悲观估计量，因为如@eq:drnd-average所示，它是下一步各取值的加权平均。如果一个估计量的取值容易计算，它就有用。

::: proposition prop:drnd-estimator (使用一个估计量) {lean="none: rests on def:drnd-pessimistic"}
设$U$是$B$的一个悲观估计量，且$U_0 < 1$。依次选取$a_1, \dots, a_n$，每次选一个能使前缀保持可能且不增大$U$的值。那么最终结果$(a_1, \dots, a_n)$不在$B$中。
:::

::: proof
性质2在每一步都给出一个值，因此选择最终会终止。$U$的值不会增加，所以$U_n(a_1, \dots, a_n) \le U_0 < 1$。事件$A(a_1, \dots, a_n)$固定了所有选择，因此它恰好在结果发生时成立。因此$\mathbb{P}(B \mid A(a_1, \dots, a_n))$在结果属于$B$时为1，否则为0。由性质1可知它小于1，所以它为0。
:::

本章的估计量都是随机变量$Z \ge 0$在$B$上的条件均值$\mathbb{E}[Z \mid A(a_1, \dots, a_j)]$，且$Z \ge 1$。这样的均值在条件下利用@thm:markov-inequality给出$\mathbb{P}(B \mid A(a_1, \dots, a_j))$的上界，并且是下一步各取值的加权平均。势函数@eq:drnd-potential就属于这一类。

## 平衡一个集合系统

第10章随机地对集合系统着色，并利用霍夫丁不等式和并集界得到较小的偏差（@thm:dsc-random）。这两步给出了一个悲观估计量。

::: theorem thm:drnd-set-balancing (确定性集合平衡) {lean="none: the statement is about an algorithm and its operation count, which are not modeled"}
设$S_1, \dots, S_m$是$[n]$的子集，其中$n, m \ge 1$，并设$t = \sqrt{2 n \ln(2m)}$。存在一个确定性算法，可以找到一种着色$\chi \colon [n] \to \{-1, 1\}$，使得对每个$i$都有$\lvert \chi(S_i) \rvert < t$。该算法使用$O(nm)$次实数运算。
:::

::: proof
设$\chi(1), \dots, \chi(n)$为独立的均匀符号，设$B$是存在某个$i$使$\lvert \chi(S_i) \rvert \ge t$成立的事件。设$\lambda = t/n > 0$，并且
$$ Z = \sum_{i=1}^{m} e^{-\lambda t} \left( e^{\lambda \chi(S_i)} + e^{-\lambda \chi(S_i)} \right) . $$
各项都为正。若$\lvert \chi(S_i) \rvert \ge t$，则$i$这一项至少为1。因此$Z \ge 1$在$B$上成立，而$U_j = \mathbb{E}[Z \mid A(\chi(1), \dots, \chi(j))]$是$B$的一个悲观估计量。

固定前$j$个符号。设$a_i$为$S_i$中已固定符号的和，$r_i$为$S_i$在$\{j+1, \dots, n\}$中的点数。那么$e^{\lambda \chi(S_i)}$等于$e^{\lambda a_i}$乘以$r_i$个独立因子$e^{\pm \lambda}$，每个因子的均值为$\cosh \lambda$。由@prop:jd-functions-independent和@thm:expectation-product-independent，
$$ U_j = \sum_{i=1}^{m} 2 e^{-\lambda t} \cosh(\lambda a_i) \, (\cosh \lambda)^{r_i} . $$ {#eq:drnd-balance-estimator}
一开始$a_i = 0$和$r_i \le n$。$\cosh x$和$e^{x^2/2}$的级数具有项$x^{2k}/(2k)!$和$x^{2k}/(2^k k!)$，以及$(2k)! > 2^k k!$对应于$k \ge 2$，所以$\cosh x < e^{x^2/2}$对应于$x \ne 0$。因此
$$ U_0 \le 2m \, e^{-\lambda t} (\cosh \lambda)^n < 2m \, e^{-\lambda t + \lambda^2 n/2} = 2m \, e^{-t^2/(2n)} = 1 . $$
由@prop:drnd-estimator可知，任何都不使$U$增大的着色，对每个$i$都有$\lvert \chi(S_i) \rvert < t$。

选定下一个符号时，只有包含$j+1$的集合会发生变化：因子$\cosh(\lambda a_i) \cosh \lambda$变为$\cosh(\lambda (a_i \pm 1))$。由$\cosh(u + v) - \cosh(u - v) = 2 \sinh u \sinh v$可得，
$$ U_{j+1}(+1) - U_{j+1}(-1) = 4 e^{-\lambda t} \sinh \lambda \sum_{i \colon j+1 \in S_i} (\cosh \lambda)^{r_i - 1} \sinh(\lambda a_i) . $$
所以，若和为正，则$\chi(j+1) = -1$；若不然，则$+1$。列出幂次$(\cosh \lambda)^r$的表格，每一步使用$O(m)$次运算。
:::

::: algorithm alg:drnd-balance (平衡集合)
1. 设$\lambda = t/n$，并对每个$i$设$a_i = 0$和$r_i = \lvert S_i \rvert$。
2. 对于$j = 1, \dots, n$，计算$s = \sum_{i \colon j \in S_i} (\cosh \lambda)^{r_i - 1} \sinh(\lambda a_i)$
3. 当$s > 0$时设$\chi(j) = -1$，否则设$\chi(j) = 1$。
4. 对于每一个$i$与$j \in S_i$，将$\chi(j)$加到$a_i$上，并从$r_i$中减去1。
:::

也就是说，点$j$得到的符号会把它的各个集合的部分和推向0，而部分和$a_i$较大的集合权重最大。界$t$与随机着色相同。斯宾塞的更小界（@thm:dsc-spencer）需要其他工具（@sec:drnd-limits）。@fig:drnd-pessimistic展示了一次运行。

::: figure fig:drnd-pessimistic {fig=d4-drnd-pessimistic width=1}
在8个随机子集上运行@alg:drnd-balance，每个子集含16个点，每个点属于每个子集的概率为0.8（随机种子2026），所以$t = \sqrt{32 \ln 16} \approx 9.42$。(a) 估计量$U_j$在固定$j$个符号后的取值，从$U_0 \approx 0.53$降到$U_{16} \approx 0.086$；而在相同符号下，坏事件的精确概率从约0.023降到$j = 8$时的0。(b) 最终各和$\chi(S_i)$全都落在$[-2, 2]$内，远在$(-t, t)$之内。
:::

在@fig:drnd-pessimistic中，估计量始终远高于精确概率，这是并集界和指数矩带来的代价。该算法只需要$U_0 < 1$。

## 随机取整

拉加万把同一个估计量用于更一般的问题[@raghavan1988]。许多优化问题中，若每个变量$x_j \in \{0, 1\}$可取$[0, 1]$中的任意值，就可写成线性规划。随机取整把分数解$p$变成$q \in \{0, 1\}^n$，其中每个元素以概率$p_j$独立地取$q_j = 1$。每个线性约束都保持原来的均值，而霍夫丁不等式给出偏差的界。悲观估计量使取整变为确定性算法（@exr:drnd-lattice）；集合平衡就是$p_j = 1/2$的情形。

::: check chk:drnd-pessimistic
1. 为什么$B$本身的条件概率是一个悲观估计量？为什么本章没有把它用于集合平衡？
2. 在@alg:drnd-balance中，点$j$属于两个集合：一个含$a_1 = 2$个点，部分和为$r_1 = 3$；另一个含$a_2 = -1$个点，部分和为$r_2 = 1$。它得到什么符号？
3. 对$n = 16$和$m = 8$，计算$t$和$\lambda$。
:::
