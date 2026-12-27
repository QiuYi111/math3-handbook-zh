---
title: 练习
---

::: exercise exr:dp-counting {level=1}
在均匀空间中用计数法求每个概率。说明各个结果是什么。

1. 三枚均匀的骰子显示出三个不同的点数。
2. 从一副52张牌中抽出的5张牌里，恰好有2张是A。
3. 一个长为6的随机单词由$\{a, b, c\}$中的字母组成，每个字母恰好出现两次。
4. 对$1, \dots, 10$做随机排列，使1排在2之前。
:::

::: exercise exr:dp-dice-events {level=1}
掷两枚均匀的骰子。设$A$为“红骰子的点数是偶数”，$B$为“点数和是偶数”，$C$为“点数和至少是10”。

1. 求$\mathbb{P}(A)$、$\mathbb{P}(B)$、$\mathbb{P}(C)$、$\mathbb{P}(C \mid A)$和$\mathbb{P}(A \mid C)$。
2. $A, B$、$A, C$、$B, C$这三对中，哪些是独立的？
3. 设$D$为“蓝骰子的点数是偶数”。$A$、$B$、$D$是否两两独立？它们是否相互独立？
:::

::: exercise exr:dp-expectation-small {level=1}
1. 掷一枚均匀的硬币，直到出现正面为止，或者最多掷3次。求掷币次数的分布和期望。
2. 设$M$为两枚均匀骰子点数中较大的那个。求$k = 1, \dots, 6$时的$\mathbb{P}(M \le k)$，然后用@prop:dp-tail-sum求$\mathbb{E}[M]$。
3. 求两枚均匀骰子点数之和的方差。
:::

::: exercise exr:dp-binomial-small {level=1}
一份选择题测验有10道题，每题有4个选项，其中1个正确。一名学生随机猜测每道题的答案。

1. 求至少答对8题的概率。
2. 求答对题数的期望和方差。
3. 用切比雪夫不等式给出至少答对8题的概率的上界，并与第1问比较。
:::

::: exercise exr:dp-bayes-tests {level=2}
在@ex:dp-test中，检测结果为阳性的人会再次进行检测，两次检测结果在健康状态给定的条件下相互独立。

1. 已知两次检测结果都是阳性，求此人患病的概率。
2. 证明：第一次检测结果呈阳性后患病的概率，就是第二次检测应使用的正确“先验概率”：在贝叶斯法则中用$\mathbb{P}(I \mid T) \approx 0.161$代替$0.01$，即可得到第1问的答案。
3. 连续多少次检测结果呈阳性，患病概率才会超过$0.99$？
:::

::: exercise exr:dp-monty-random {level=2}
改变蒙提霍尔游戏：主持人不知道汽车在哪里。他从未被你选中的两扇门中随机打开一扇，每扇门被打开的概率都是$1/2$。已知他打开的门后面是山羊，求换门能赢得汽车的概率。解释这与@fig:monty-hall有何不同。
:::

::: exercise exr:dp-fixed-points {level=2}
令$\sigma$是$\{1, \dots, n\}$的一个均匀随机排列。不动点是指满足$\sigma(i) = i$的$i$。

1. 证明：对每个$n \ge 1$，不动点个数的期望都是1。
2. 证明：对$n \ge 2$，其方差为1。（提示：把指示变量之和的平方写成双重求和。）
3. 用切比雪夫不等式证明：至少有4个不动点的概率至多为$1/9$。
4. 由@prop:ie-derangement-limit可知，没有不动点的概率趋于$1/e \approx 0.368$。这与第1问和第2问是否一致？
:::

::: exercise exr:dp-chebyshev-dice {level=2}
设$S$为100个公平骰子的点数之和。

1. 求 $\mathbb{E}[S]$ 和 $\operatorname{Var}(S)$。
2. 用切比雪夫不等式来界$\mathbb{P}(\lvert S - 350 \rvert \ge 50)$。
3. 证明对于$n$个骰子，其平均值$S/n$与$7/2$的偏差至少为$\varepsilon$的概率不超过$35/(12 n \varepsilon^2)$。
:::

::: exercise exr:dp-simulate {level=2 compute=true}
使用`examples/D1/simulate`，或自己编写一个带随机种子的程序。

1. 对$n = 10, 20, 23, 30, 40, 50$个人分别进行$T = 100\,000$次运行，估算有人生日相同的概率，并与@eq:dp-birthday比较。
2. 估算$\mathbb{E}[T]$对于收集所有优惠券的情况，其中$n = 10, 50, 100$为参数，并与$n H_n$进行比较。
3. 根据@eq:dp-simulation-error，你预计第1部分的误差有多大？你的估算是否一致？
:::

::: exercise exr:dp-lean-linearity {level=2 lean=true}
在Lean中把有限概率空间建模为类型`Ω`，带有`[Fintype Ω]`和权重函数`p : Ω → ℚ`，并定义

```lean
def expect {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (X : Ω → ℚ) : ℚ := ∑ ω, p ω * X ω
```

1. 证明 `expect p (X + Y) = expect p X + expect p Y`。（使用 `Finset.sum_add_distrib` 和 `mul_add`。）
2. 证明 `expect p (fun ω => c * X ω) = c * expect p X`。（使用 `Finset.mul_sum`。）
3. 对`A : Finset Ω`，证明指示函数`fun ω => if ω ∈ A then 1 else 0`的期望为`∑ ω ∈ A, p ω`。
4. 这三个证明中，哪一个用到了条件$p \ge 0$和$\sum p = 1$？
:::

::: lean exr:dp-lean-linearity
:::

::: exercise exr:dp-coupon-tail {level=3}
在有$n$种优惠券的优惠券收集问题中，设$t = \lceil n \ln n + c n \rceil$，其中$c > 0$。

1. 证明：抽取$t$个盒子后，第$i$种优惠券仍然缺失的概率至多为$(1 - 1/n)^t \le e^{-t/n}$。
2. 用并界证明：抽取$t$个盒子后，至少有一种优惠券缺失的概率至多为$e^{-c}$。
3. 对于$n = 100$，至少有一种优惠券缺失的概率至多为$0.01$时，至少需要多少个盒子？与$\mathbb{E}[T] = 100 H_{100} \approx 519$比较。
:::

::: exercise exr:dp-cut-greedy {level=3}
1. 从图$G$的任意一个顶点集合$S$开始。只要某个顶点在同侧（它所在的集合）的邻居数比在另一侧的多，就把它移到另一侧。证明这个过程会终止，并且最终得到的割至少包含一半的边。
2. 推导出每个图都包含一个二部子图，其边数至少为原图边数的一半。
3. 证明$K_{2k}$存在一个割，其包含$k^2$条边，且$k^2 / \binom{2k}{2} \to 1/2$。因此，@prop:large-cut中的常数$1/2$无法改进。
:::

::: exercise exr:dp-independent-order {level=3}
设$G$是有$n$个顶点、各顶点度数为$d(v)$的图。将顶点均匀随机排序，令$I$为排在所有邻居之前的顶点组成的集合。

1. 证明$I$是一个独立集。
2. 证明$\mathbb{P}(v \in I) = 1/(d(v) + 1)$，并推得$G$存在至少$\sum_v 1/(d(v) + 1)$个顶点的独立集。
3. 证明：有$n$个顶点、平均度为$d$的图，一定含有一个至少有$n/(d + 1)$个顶点的独立集。（使用$\sum_v 1/(d(v) + 1) \ge n^2 / \sum_v (d(v) + 1)$，这是柯西-施瓦茨不等式。）
:::

::: exercise exr:dp-quicksort {level=4}
随机快速排序对任意顺序给出的$n$个不同的数$z_1 < z_2 < \dots < z_n$进行排序。它从列表中均匀随机地选取一个基准值，将基准值与每个其他元素比较，然后对较小和较大的元素按同样方式分别排序，每次都使用新的随机基准值。设$C$为比较的次数。

1. 说明$z_i$和$z_j$（其中$i < j$）为什么至多比较一次，以及为什么当且仅当$\{z_i, z_{i+1}, \dots, z_j\}$中第一个作为基准值的数是$z_i$或$z_j$时，它们才会比较。
2. 证明$z_i$和$z_j$相比较的概率是$2/(j - i + 1)$。
3. 证明$\mathbb{E}[C] = 2(n + 1) H_n - 4n$，并对$n = 2$和$n = 3$进行验证。
4. 证明$\mathbb{E}[C] = 2n \ln n + O(n)$，其中$H_n$的界来自第16章，并与`examples/D1/simulate`中的模拟`QuickCompares`比较。
:::

## 讨论

- 一项准确率为95%的检测，在结果为阳性时，实际上只有六分之一的可能是真正患病（@ex:dp-test）。讨论医生应如何向患者解释这一结果，以及患者还需要哪些额外信息。
- 概率法证明了好的图存在，却没有给出一个具体的图。讨论一个只证明存在而不给出构造的证明是否令人满意，并以@prop:dp-random-graph为例。
- 模拟给出的是一个带有误差的数，而公式给出的是精确的数。以生日问题和优惠券收集问题为例，讨论在什么情况下哪一种方法更有用。
