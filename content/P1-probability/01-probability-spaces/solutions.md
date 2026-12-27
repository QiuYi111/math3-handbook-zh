---
title: 答案与解法
---

## 自测

::: answer chk:ps-outcomes-events
1. 一个结果是两张不同卡片的一个有序对 $(c_1, c_2)$。共有 $52 \cdot 51 = 2652$ 个结果。
2. 该事件是$\{(1, 5), (1, 6), (2, 6), (5, 1), (6, 1), (6, 2)\}$，有6个结果，因此其概率是$\frac{6}{36} = \frac16$。
3. $A$ 和 $B$ 中恰好一个成立：$(A \cap B^c) \cup (A^c \cap B)$。$A$、$B$、$C$ 中至少有两个成立：$(A \cap B) \cup (A \cap C) \cup (B \cap C)$。
:::

::: answer chk:ps-beyond-finite
1. 第一次出现正面是在第3次之后，即前三次都是反面，其概率为$\frac18$。写成求和式：$1 - \frac12 - \frac14 - \frac18 = \frac18$。
2. 每个点的概率都是0，因此对任意集合求和都会得到0，包括整个正方形，而整个正方形的概率必须是1。此外，对不可数集合上的正项求和在数值上是没有意义的。
3. 将 $[0, 1]$切成 $n$段，每段长度为 $\frac1n$。对角线位于 $n$个边长为 $\frac1n$的小正方形的并集中，总面积为 $n \cdot \frac{1}{n^2} = \frac1n$。因此，对于每一个 $n$，其概率至多为 $\frac1n$，且为 0。
:::

::: answer chk:ps-axioms
1. 原子是 $\{1\}$、$\{2\}$ 和 $\{3, 4\}$，因此σ-代数是 $\{\varnothing, \{1\}, \{2\}, \{3, 4\}, \{1, 2\}, \{1, 3, 4\}, \{2, 3, 4\}, \Omega\}$，共有 $2^3 = 8$ 个成员。
2. 不对。集合$\mathbb{N}$本身是无限的，因此规则1不成立。规则2也不成立：有限集的补集是无限的。
3. 不对。由和的扩展得到的是$\mathbb{P}(\Omega) = 0.5 + 0.3 + 0.3 = 1.1$，而不是1。
:::

::: answer chk:ps-rules
1. $\mathbb{P}(A \cap B) = 0.6 + 0.5 - 0.8 = 0.3$，以及$\mathbb{P}(A \setminus B) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = 0.3$。
2. 不对，容斥原理会得到$\mathbb{P}(A \cup B) = 0.7 + 0.6 - 0.2 = 1.1 > 1$。
3. 利用容斥原理和$\mathbb{P}(A \cup B) \le 1$：$\mathbb{P}(A \cap B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cup B) \ge \mathbb{P}(A) + \mathbb{P}(B) - 1$。
:::

::: answer chk:ps-continuity
1. 并集是 $(0, 1]$。从下方连续性给出 $\mathbb{P}((0, 1]) = \lim (1 - \frac1n) = 1$。
2. $\mathbb{P}(D_n) = 2^{-n}$。这些事件递减，它们的交是“整个序列为$HTHT\ldots$”这一事件，也就是一个结果。其概率是$\lim 2^{-n} = 0$。
3. 这些事件不是单调的：$A_1 = [0, \frac12]$不是$A_2 = [\frac12, 1]$的子集，且$A_2$不是$A_1$的子集。这里$\mathbb{P}(A_n) = \frac12$对所有$n$成立，但这些集合并不趋近于一个极限集合。
:::

::: answer chk:ps-discrete
1. $\sum_{k=1}^{\infty} 2^{-3k} = \frac{1/8}{1 - 1/8} = \frac17$.
2. $\sum_{n=0}^{\infty} 3^{-n} = \frac{1}{1 - 1/3} = \frac32$，所以 $c = \frac23$。
3. 样本空间$\{H, T\}^{\mathbb{N}}$是不可数的，每个结果的概率为0。等于0的权重相加得0，而不是1。
:::

::: answer chk:ps-uniform-interval
1. $\frac13 + \frac14 = \frac{7}{12}$. $[0.1, 0.2)$、$[0.3, 0.4)$、$[0.5, 0.6)$、$[0.7, 0.8)$ 和 $[0.9, 1)$ 中第一位是奇数，因此概率是 $5 \cdot 0.1 = 0.5$。
2. 区间$[3, 3.5]$的概率是$\frac{0.5}{4} = \frac18$，点5的概率为0。总概率是$\frac18$。
3. $\frac{2\ell}{\pi d} = \frac{2}{\pi} \approx 0.637$大于$\frac12$。
:::

::: answer chk:ps-vitali
1. 是的：$\frac56 - \frac13 = \frac12$是有理数。是的：$(\sqrt2 - 1) - (\sqrt2 - \frac54) = \frac14$是有理数。
2. “至多一个”在证明集合$V_r$两两不相交时给出$v = w$。“至少一个”在证明并集为$[0, 1)$时给出类$y$中的点$v$。
3. $[0.7, 0.75)$上的点映射到$[0.95, 1)$，$[0.75, 0.9)$上的点映射到$[0, 0.15)$。变换后的集合是$[0, 0.15) \cup [0.95, 1)$，其长度为$0.15 + 0.05 = 0.2$，与之前相同。
:::

## 练习题

::: solution exr:ps-axioms-compute
1. $\mathbb{P}(A \cup B) = 0.5 + 0.4 - 0.1 = 0.8$.
2. 根据德摩根定律，$A^c \cap B^c = (A \cup B)^c$，因此其概率为$1 - 0.8 = 0.2$。
3. $\mathbb{P}(A \setminus B) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = 0.4$，由差集法则结合$A \cap B \subseteq A$。
4. 恰好一个发生的情形是$(A \cup B) \setminus (A \cap B)$，所以概率是$0.8 - 0.1 = 0.7$。
:::

::: solution exr:ps-sigma-check
1. 是的，补集成对出现：$\{1, 2\}$与$\{3, 4\}$，以及$\varnothing$与$\Omega$。每个成员的并集仍是一个成员。
2. 不对。第2条规则不成立：缺少$\{1, 2\}$的补集$\{3, 4\}$。
3. 是的，这些成员都是三个原子$\{1\}$、$\{2\}$和$\{3, 4\}$的并集，共有$2^3 = 8$个。一个原子并集的补集是其余原子的并集。
4. 不对。第2条规则不成立：缺少$\varnothing = \Omega^c$。
:::

::: solution exr:ps-impossible-values
1. 容斥原理会得到$\mathbb{P}(A \cup B) = 0.6 + 0.7 - 0.2 = 1.1$，但概率最多为1。
2. $A \cap B \subseteq A$，因此单调性得出$\mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0.3$，而非$0.4$。
3. $A \subseteq A \cup B$，所以$\mathbb{P}(A \cup B) \ge \mathbb{P}(A) = 0.5$，不是$0.4$。
:::

::: solution exr:ps-dice-events
1. 较大的数至多为4，对应$4 \cdot 4 = 16$对；至多为3，对应$9$对。所以较大的数恰好为4，对应$16 - 9 = 7$对，概率为$\frac{7}{36}$。
2. 积为奇数仅当两个数都是奇数，共有$3 \cdot 3 = 9$组。根据补集法则，积为偶数的概率是$1 - \frac{9}{36} = \frac34$。
3. 3个组合的和为10，2个组合的和为11，1个组合的和为12。概率是$\frac{6}{36} = \frac16$。
4. $i = 1, \ldots, 5$时的点对$(i, i + 1)$及其反向对：共10对，概率为$\frac{10}{36} = \frac{5}{18}$。
:::

::: solution exr:ps-discrete-weights
1. $\sum_{n=1}^{\infty} 4^{-n} = \frac{1/4}{1 - 1/4} = \frac13$，所以 $c = 3$。
2. $\sum_{k=0}^{\infty} 3 \cdot 4^{-(2k+1)} = \frac34 \cdot \frac{1}{1 - 1/16} = \frac34 \cdot \frac{16}{15} = \frac45$.
3. $\sum_{n=3}^{\infty} 3 \cdot 4^{-n} = 3 \cdot \frac{4^{-3}}{1 - 1/4} = \frac{1}{16}$. 作为验证，$1 - \frac34 - \frac{3}{16} = \frac{1}{16}$.
:::

::: solution exr:ps-union-bound-use
1. 设$F_k$为“测试$k$会产生误报”。由@thm:union-bound得$\mathbb{P}(F_1 \cup \cdots \cup F_{20}) \le 20 \cdot 0.002 = 0.04$。
2. 根据德摩根定律，$(A_1 \cap \cdots \cap A_n)^c = A_1^c \cup \cdots \cup A_n^c$。补集法则和并集上界给出
$$ \mathbb{P}(A_1 \cap \cdots \cap A_n) = 1 - \mathbb{P}(A_1^c \cup \cdots \cup A_n^c) \ge 1 - \sum_{k=1}^{n} \mathbb{P}(A_k^c) . $$
3. 利用$A_k = F_k^c$，所有测试以至少$1 - 0.04 = 0.96$的概率通过。
:::

::: solution exr:ps-first-head-even
1. 该事件是事件$\{2k\}$与事件$k \ge 1$的不相交并。由可数可加性及等比级数可知，
$$ \sum_{k=1}^{\infty} (1 - p)^{2k - 1} p = \frac{p(1 - p)}{1 - (1 - p)^2} = \frac{p(1 - p)}{p(2 - p)} = \frac{1 - p}{2 - p} . $$
2. 当$p = \frac12$时：$\frac{1/2}{3/2} = \frac13$。另外，$\frac{1 - p}{2 - p} < \frac12$等价于$2 - 2p < 2 - p$，也就是$p > 0$，而这是成立的。换句话说，把抛掷结果两两分组：$(1, 2)$、$(3, 4)$，依此类推。在每一组中，第一次出现正面更可能落在奇数次抛掷上，而不是偶数次抛掷上，因为$(1 - p)^{2k-2} p > (1 - p)^{2k-1} p$。
3. $\sum_{k=1}^{\infty} (1 - p)^{3k - 1} p = \frac{p (1 - p)^2}{1 - (1 - p)^3}$. 对于 $p = \frac12$ 这是 $\frac{1/8}{7/8} = \frac17$，如同 @chk:ps-discrete。
:::

::: solution exr:ps-two-sided-bound
右边的不等式是三个事件的并集上界。对于左边的不等式，三个事件的公式给出
$$ \mathbb{P}(A \cup B \cup C) = S_1 - S_2 + \mathbb{P}(A \cap B \cap C) \ge S_1 - S_2 , $$
因为概率非负。两个界限相差$S_2$，所以当两两交集的概率很小时，二者很接近。此时和$S_1$是并集概率的良好估计。
:::

::: solution exr:ps-uniform-events
1. $x^2 < \frac12$表示$x < \frac{1}{\sqrt2}$对于$x \ge 0$。该事件是$[0, \frac{1}{\sqrt2})$，其概率为$\frac{1}{\sqrt2} \approx 0.707$。
2. 该事件是10个互不相交的区间$[0.00, 0.01)$、$[0.11, 0.12)$，依此类推直到$[0.99, 1)$的并集，每个区间的长度为$0.01$。概率为$0.1$。
3. 对于$x \in [0, 1]$，$\sin(\pi x) > \frac12$表示$\frac{\pi}{6} < \pi x < \frac{5\pi}{6}$，因此该事件是$(\frac16, \frac56)$，其概率为$\frac23$。
4. 区间$[\frac13, \frac12]$、$[\frac15, \frac14]$等等两两不相交。可数可加性给出
$$ \sum_{k=1}^{\infty} \left(\frac{1}{2k} - \frac{1}{2k + 1}\right) = \frac12 - \frac13 + \frac14 - \frac15 + \cdots = 1 - \ln 2 \approx 0.307 . $$
中项级数的部分和为$1 - (1 - \frac12 + \frac13 - \cdots + \frac{1}{2N + 1})$，趋近于$1 - \ln 2$。
:::

::: solution exr:ps-inclusion-exclusion-three
1. 将两个事件的规则应用于$A \cup B$和$C$：
$$ \mathbb{P}(A \cup B \cup C) = \mathbb{P}(A \cup B) + \mathbb{P}(C) - \mathbb{P}((A \cup B) \cap C) . $$
这里 $(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$，两个事件的概率法则给出其概率 $\mathbb{P}(A \cap C) + \mathbb{P}(B \cap C) - \mathbb{P}(A \cap B \cap C)$。展开 $\mathbb{P}(A \cup B)$，并合并项。
2. 设$D_k$表示“能被$k$整除”。那么$\mathbb{P}(D_k) = \lfloor 1000/k \rfloor / 1000$，$D_2 \cap D_3 = D_6$，依此类推。计数为
$$ 500 + 333 + 200 - 166 - 100 - 66 + 33 = 734 , $$
所以概率是 $0.734$。
:::

::: solution exr:ps-lean-union-bound
Mathlib 的定理可直接应用：

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (A : ℕ → Set Ω) : P (⋃ n, A n) ≤ ∑' n, P (A n) :=
  measure_iUnion_le A
```

Lean 的陈述并不要求集合`A n`可测，也就是不要求它们是事件。Mathlib 中的测度通过外测度给每个子集赋值，并且并集界限对所有子集成立。这些值属于$[0, \infty]$，因此总和总是存在。也不需要实例`IsProbabilityMeasure P`。
:::

::: solution exr:ps-buffon-simulation
1. 取$\pi \approx 3.14159$时，误差为$0.510$、$0.157$、$0.017$、$0.008$和$0.004$。它们并不是每一步都缩小10倍。经过四步后，误差大约缩小120倍，接近$\sqrt{10}^4 = 100$，因此误差的表现类似于$1/\sqrt{n}$，但带有随机的起伏。
2. 这些分数接近$\frac{2}{\pi} \approx 0.6366$；对于$n = 10^6$，不同的种子之间与它的差约为$0.0005$。
3. 将语句`s := Direction(rng)`替换为`s := rng.Float64()`。取$\ell = d = 1$时，分数趋近于$\frac{\ell}{2d} = 0.5$，而不是$\frac{2}{\pi}$。
:::

::: hint exr:ps-continuity-full
1. 给定互不相交的$A_1, A_2, \ldots$，设$B_n = A_1 \cup \cdots \cup A_n$。事件$B_n$增加到$\bigcup_k A_k$，有限可加性给出$\mathbb{P}(B_n) = \sum_{k \le n} \mathbb{P}(A_k)$。
2. 设$C_n = \bigcup_{k > n} A_k$。事件$C_n$递减趋于$\varnothing$，并且$\mathbb{P}(\bigcup_k A_k) = \sum_{k \le n} \mathbb{P}(A_k) + \mathbb{P}(C_n)$。
:::

::: hint exr:ps-generated-partition
1. 证明：所有原子的并集构成一个σ-代数，且每一个包含原子的σ-代数都包含这些并集。由于原子互不相交且非空，不同的原子选择会产生不同的并集。
2. 对于有限的 σ-代数 $\mathcal{F}$ 和 $\omega \in \Omega$，设 $C(\omega)$ 为包含 $\omega$ 的所有 $\mathcal{F}$ 的成员的交集。证明不同的集合 $C(\omega)$ 构成一个划分，并生成 $\mathcal{F}$。
:::

::: hint exr:ps-countable-null
1. 这些区间的总长度至多为$\sum_k \varepsilon 2^{-k} = \varepsilon$。
2. 经过$n$步后，剩下$2^n$个长度为$3^{-n}$的闭区间；记它们的并集为$K_n$。每个$K_n$是有限个区间的并，因此是博雷尔集，且$K = \bigcap_n K_n$。利用由上连续性。
3. 将这些点写成三进制。$K$中的点就是三进制展开只使用数字0和2的那些点。与@sec:ps-beyond-finite中的硬币序列作比较。
:::

::: hint exr:ps-atoms-countable
对于每一个$n \ge 1$，至多有$n$个结果具有$\mathbb{P}(\{\omega\}) > \frac1n$，否则$n + 1$个结果的总概率将超过1。具有正概率的结果集合是这些有限集合在$n$上的并集。
:::

::: hint exr:ps-buffon
1. 画一个直角三角形，以半根针长为斜边，以垂直于两条线的一条线段为一条直角边。长度为$\ell \le d$的针只有在满足$\theta = \frac{\pi}{2}$且$x = \frac{d}{2} = \frac{\ell}{2}$时才跨过两条线，而这一情形对应的集合面积为0。
2. 计算矩形中区域$x \le \frac{\ell}{2} \sin\theta$的面积，如图@sec:ps-uniform-interval所示，再除以$\frac{\pi d}{4}$。
3. 解$\frac{h}{n} \approx \frac{2\ell}{\pi d}$，求$\pi$。
4. 针在$x \le \min(\frac{\ell}{2} \sin\theta, \frac{d}{2})$时穿过。将积分在$\theta_0 = \arcsin(d/\ell)$处拆分。答案是
$$ \frac{2\ell}{\pi d}\left(1 - \sqrt{1 - d^2/\ell^2}\right) + 1 - \frac{2}{\pi} \arcsin\frac{d}{\ell} . $$
:::
