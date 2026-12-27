---
title: 练习
---

::: exercise exr:ps-axioms-compute {level=1}
设$A$和$B$是事件，满足$\mathbb{P}(A) = 0.5$、$\mathbb{P}(B) = 0.4$和$\mathbb{P}(A \cap B) = 0.1$。利用@thm:probability-properties求：

1. $\mathbb{P}(A \cup B)$;
2. $\mathbb{P}(A^c \cap B^c)$，两个事件均不发生的概率；
3. $\mathbb{P}(A \setminus B)$;
4. $A$和$B$中恰好有一个发生的概率。
:::

::: exercise exr:ps-sigma-check {level=1}
设$\Omega = \{1, 2, 3, 4\}$。下列哪些族是$\Omega$上的 σ-代数？对不是 σ-代数的族，指出它违反了@def:sigma-algebra中的哪条规则。

1. $\{\varnothing, \{1, 2\}, \{3, 4\}, \Omega\}$.
2. $\{\varnothing, \{1\}, \{2, 3, 4\}, \{1, 2\}, \Omega\}$.
3. $\{\varnothing, \{1\}, \{2\}, \{1, 2\}, \{3, 4\}, \{1, 3, 4\}, \{2, 3, 4\}, \Omega\}$.
4. $\{\{1\}, \{2, 3, 4\}, \Omega\}$.
:::

::: exercise exr:ps-impossible-values {level=1}
证明不存在概率空间，其事件$A$和$B$具有给定的值。

1. $\mathbb{P}(A) = 0.6$，$\mathbb{P}(B) = 0.7$和$\mathbb{P}(A \cap B) = 0.2$。
2. $\mathbb{P}(A) = 0.3$ 和 $\mathbb{P}(A \cap B) = 0.4$。
3. $\mathbb{P}(A) = 0.5$，$\mathbb{P}(B) = 0.2$和$\mathbb{P}(A \cup B) = 0.4$。
:::

::: exercise exr:ps-dice-events {level=1}
掷一枚红骰子和一枚蓝骰子，@fig:ps-sample-space中的 36 个结果等可能。把每个事件写成集合，或数出它的结果数，并求它的概率。

1. 两个数中较大的一个是4。
2. 两个数的乘积是偶数。
3. 和至少为10。
4. 这两个数相差恰好为1。
:::

::: exercise exr:ps-discrete-weights {level=1}
在$\Omega = \{1, 2, 3, \ldots\}$上定义$p(n) = c \cdot 4^{-n}$。

1. 求常数$c$，使得$p$成为权重函数。
2. 求结果为奇数的概率。
3. 求结果至少为 3 的概率。
:::

::: exercise exr:ps-union-bound-use {level=2}
一套测试包含 20 项测试。每项测试误报的概率为$0.002$，各项测试之间可能以任意方式相关。

1. 给出至少一次误报的概率的上界。
2. 证明对所有事件$A_1, \ldots, A_n$，
$$ \mathbb{P}(A_1 \cap \cdots \cap A_n) \ge 1 - \sum_{k=1}^{n} \mathbb{P}(A_k^c) . $$
3. 使用第2部分给出所有20次测试均通过的概率的下界。
:::

::: exercise exr:ps-first-head-even {level=2}
一枚硬币每次投掷出现正面的概率为$p \in (0, 1)$，各次投掷相互独立，所以第一次出现正面发生在第$n$次投掷的概率为$(1 - p)^{n-1} p$。

1. 证明第一次出现正面发生在偶数次投掷的概率为$\frac{1 - p}{2 - p}$。
2. 验证这能给出$\frac13$作为一枚公平硬币的情况，并说明对于每一个$p$，其值都小于$\frac12$。用语言解释第二个事实。
3. 求第一次出现正面是在第3、第6、第9……次投掷时的概率。
:::

::: exercise exr:ps-two-sided-bound {level=2}
设事件$A$、$B$和$C$。定义$S_1 = \mathbb{P}(A) + \mathbb{P}(B) + \mathbb{P}(C)$和$S_2 = \mathbb{P}(A \cap B) + \mathbb{P}(A \cap C) + \mathbb{P}(B \cap C)$。证明
$$ S_1 - S_2 \le \mathbb{P}(A \cup B \cup C) \le S_1 . $$
你可以使用三个事件的公式@sec:ps-rules。两个界限什么时候接近？
:::

::: exercise exr:ps-uniform-events {level=2}
一个点$x$在$[0, 1]$中是均匀分布的。求每个事件的概率。

1. $x^2 < \frac12$.
2. $x$的小数点后前两位数字相等。
3. $\sin(\pi x) > \frac12$.
4. $x$落在区间$[\frac{1}{2k + 1}, \frac{1}{2k}]$中的一个内，其中$k = 1, 2, 3, \ldots$。利用$1 - \frac12 + \frac13 - \frac14 + \cdots = \ln 2$。
:::

::: exercise exr:ps-inclusion-exclusion-three {level=2}
1. 利用@thm:probability-properties的第4部分，证明@sec:ps-rules的公式$\mathbb{P}(A \cup B \cup C)$。
2. 从$\{1, 2, \ldots, 1000\}$中等概率地选取一个数。求它能被 2、3 或 5 整除的概率。
:::

::: exercise exr:ps-lean-union-bound {level=2 lean=true}
在 Mathlib 中，概率空间是一个类型`Ω`，带有`MeasurableSpace`和测度`P`，并满足`IsProbabilityMeasure P`。序列的并集上界是定理`MeasureTheory.measure_iUnion_le`。补全证明。

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (A : ℕ → Set Ω) : P (⋃ n, A n) ≤ ∑' n, P (A n) := by
  sorry
```

这里`⋃ n, A n`是序列的并集，`∑' n`是级数的和。把该命题与@thm:union-bound比较。Lean 的命题用不到定理的哪个假设？
:::

::: lean exr:ps-lean-union-bound
:::

::: exercise exr:ps-buffon-simulation {level=2 compute=true}
使用@sec:ps-uniform-interval中 Go 的`examples/P1/buffon`包，或者参照@alg:buffon自己写程序。

1. 根据@sec:ps-uniform-interval的表格，计算每个$\pi$的估计值的误差。当$n$增大为原来的10倍时，误差是否缩小为原来的1/10？
2. 用$\ell = d = 1$对$n = 10^6$根针和若干随机种子运行模拟。把相交的比例与$\frac{2}{\pi}$比较。
3. 修改程序，使$\sin\theta$在$[0, 1]$上均匀分布，如@pit:ps-uniform-which所示。检查相交的比例是否趋近于$\frac{\ell}{2d}$。
:::

::: exercise exr:ps-continuity-full {level=3}
设$\mathcal{F}$是$\Omega$上的σ-代数，$\mathbb{P} : \mathcal{F} \to [0, 1]$对不相交的$A$和$B$满足$\mathbb{P}(\Omega) = 1$和$\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$。

1. 假设对每个递增的事件序列，当它的并为$A$时，都有$\mathbb{P}(A_n) \to \mathbb{P}(A)$。证明$\mathbb{P}$是可数可加的。
2. 假设对每个递减的事件序列，都有$\mathbb{P}(A_n) \to 0$，且$\bigcap_n A_n = \varnothing$。证明$\mathbb{P}$是可数可加的。

与@thm:continuity-of-probability一起，这表明可数可加性等同于连续性。
:::

::: exercise exr:ps-generated-partition {level=3}
设$\Omega$是一个集合，$C_1, \ldots, C_k$把$\Omega$分成$k$个非空子集。

1. 证明$\sigma(\{C_1, \ldots, C_k\})$是由$C_i$中若干个集合的并集组成族的集合，并且它恰好有$2^k$个成员。
2. 证明$\Omega$上的每个有限σ-代数都以这种方式得到。因此，有限σ-代数的成员个数是2的幂。
:::

::: exercise exr:ps-countable-null {level=3}
设$\mathbb{P}$为$[0, 1]$上的均匀概率。

1. 设$C = \{x_1, x_2, \ldots\} \subseteq [0, 1]$是可数集，且$\varepsilon > 0$。用长度为$\varepsilon 2^{-k}$的区间覆盖$x_k$，再利用并集上界证明$\mathbb{P}(C) \le \varepsilon$。这证明了$\mathbb{P}(C) = 0$，而不需要$\mathbb{P}$在各点上的取值。
2. 从$[0, 1]$中移去开的中间三分之一$(\frac13, \frac23)$，再移去剩下两段各自开的中间三分之一，如此继续。设$K$是从未被移去的点组成的集合。证明$K$是博雷尔集，且$\mathbb{P}(K) = 0$。
3. 证明$K$是不可数的。因此，概率为0的集合不必是可数的。
:::

::: exercise exr:ps-atoms-countable {level=3}
设$(\Omega, \mathcal{F}, \mathbb{P})$是概率空间，其中每个集合$\{\omega\}$都是事件。证明满足$\mathbb{P}(\{\omega\}) > 0$的样本点$\omega$组成的集合是可数集。由此推出：无论怎样选取权重，@sec:ps-beyond-finite的飞镖模型都不可能是离散概率空间。
:::

::: exercise exr:ps-buffon {level=4 source=buffon1777}
这是布丰1777年提出的问题。平行线间距为$d$，一根长为$\ell \le d$的针随机落下，这是@sec:ps-uniform-interval中的模型。

1. 解释为什么针穿过一条线当且仅当$x \le \frac{\ell}{2} \sin\theta$，其中$x$是针的中点到最近一条线的距离，$\theta$是针与平行线所成的锐角。为什么$\ell \le d$能保证针至多穿过一条线（除概率为0的情形外）？
2. 证明交叉概率为$\frac{2\ell}{\pi d}$。
3. 在$n$次投掷中有$h$次相交。解释$h$如何给出$\pi$的一个估计值，以及$h = 0$时会出什么问题。
4. 现在设$\ell > d$。求相交的概率。验证当$\ell / d \to \infty$时，答案趋于1。
:::

## 谈谈它

- 向朋友解释为什么每个单个飞镖落点的概率为0，而飞镖总会落在某处。用@fig:ps-dart。
- 与同伴讨论：概率为 0 是否等于“不可能”？找出一个日常生活中的例子，说明这个问题的重要性。
- 柯尔莫哥洛夫的公理对概率的含义没有任何说明。概率是频率、信念程度，还是别的什么？收集支持每种观点的论据。
- 很多人说“随机选一个整数”。向小组解释为什么没有更多信息时这句话没有意义，论证见@sec:ps-discrete。
- 小项目：把一根棍子落在有平行线的地板上（如木地板），重复100次。数相交次数，算出$\pi$的估计值，向别人展示你的数据和公式。
