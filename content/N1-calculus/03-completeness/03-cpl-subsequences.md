---
title: 子列与波尔zano-魏尔斯特拉斯定理
---

数列$a_n = (-1)^n (1 + 1/n)$发散，但由两个收敛的部分组成。偶数项为$\tfrac32, \tfrac54, \tfrac76, \dots$，趋近于1。奇数项为$-2, -\tfrac43, -\tfrac65, \dots$，趋近于$-1$。保持原数列项顺序的子集称为子数列。

::: definition def:subsequence (子序列)
设$(a_n)$为一个序列，设$n_1 < n_2 < n_3 < \dots$为一个严格递增的正整数序列。序列$(b_k)$带有$b_k = a_{n_k}$是$(a_n)$的一个**子序列**。
:::

子序列的索引是$k$，不是$n$。项$b_k$是我们在保留中的第$k$项，而$n_k$说明它在原序列中的位置。对于上面的偶数项，有$n_k = 2k$和$b_k = a_{2k} = 1 + 1/(2k)$。由于$n_k$是按递增顺序排列的不同正整数，归纳法可得
$$ n_k \ge k \quad \text{for every } k . $$ {#eq:cpl-nk-ge-k}
序列$a_1, a_1, a_2, a_2, \dots$不是序列$(a_n)$的子序列，因为它重复使用了一个项。序列$a_2, a_1, a_3, a_4, \dots$也不是子序列，因为它改变了顺序。

## 收敛序列的子列

::: proposition prop:cpl-subsequence-limit (子列保持极限)
若$a_n \to L$，则$(a_n)$的每一个子列都趋于$L$。
:::

::: proof
设 $\varepsilon > 0$，对所有 $n \ge N$，取 $N$ 与 $\lvert a_n - L \rvert < \varepsilon$。对于 $k \ge N$，@eq:cpl-nk-ge-k 得到 $n_k \ge k \ge N$，因此 $\lvert a_{n_k} - L \rvert < \varepsilon$。
:::

::: lean prop:cpl-subsequence-limit
:::

该命题是判别发散的一个快速测试。如果两个子列有不同的极限，则原序列没有极限，否则两者都将趋于同一极限。@fig:cpl-subsequence以开头的例子说明了这一点。

::: figure fig:cpl-subsequence {fig=n1-subsequence width=1}
数列 $a_n = (-1)^n (1 + 1/n)$。偶数项 $b_k = a_{2k}$（实心点）构成一个子数列，其极限为 1；奇数项（空心点）构成另一个子数列，其极限为 $-1$。两个具有不同极限的子数列表明 $(a_n)$发散。
:::

::: example ex:cpl-two-subsequences (从两个子列中分离出来)
1. $a_n = \cos(n \pi / 3)$。子列$a_{6k} = 1$趋于1，$a_{6k+3} = -1$趋于$-1$。所以$(a_n)$发散。
2. $a_n = n^{(-1)^n}$，即 $1, 2, \tfrac13, 4, \tfrac15, \dots$。奇数项趋于 0，偶数项无界。所以 $(a_n)$发散。
:::

## 波尔查诺-魏尔斯特拉斯定理

有界数列不一定收敛。下一个定理说，它总是存在一个子列是收敛的。这是完备性的一个重要结果，后续章节会利用它来证明：连续函数在闭区间上必有最大值。

::: theorem thm:bolzano-weierstrass (波尔查诺-魏尔斯特拉斯定理)
每一个有界的实数序列都有一个收敛的子序列。
:::

第一个证明不断将区间一分为二，然后应用第一章的嵌套区间性质（@prop:reals-nested-intervals）。@fig:cpl-bisection-bw展示了某一个序列的步骤。

::: proof
设对所有$n$，$\lvert a_n \rvert \le M$成立，并令$I_0 = [-M, M]$。那么$I_0$对无穷多个$n$成立$a_n$；事实上对所有$n$都成立。

假设$I_k = [c_k, d_k]$成立$a_n$对无穷多个$n$成立。将其在中点处切成两个闭合半段。至少有一个半段对无穷多个$n$成立$a_n$，否则$I_k$仅对有限多个成立。设$I_{k+1}$为这样的一个半段，若两个都满足则取左半段。这得到一系列闭区间
$$ I_0 \supseteq I_1 \supseteq I_2 \supseteq \dots , \qquad d_k - c_k = \frac{2M}{2^k} . $$
由@prop:reals-nested-intervals可知，它们之中都存在一个数$x$。

现在选取下标。令$n_1$是一个满足$a_{n_1} \in I_1$的下标。选定$n_k$后，$I_{k+1}$对无穷多个$n$成立$a_n$，所以存在一个满足$n > n_k$的指标；取$n_{k+1}$为这样的下标。于是$n_1 < n_2 < \dots$，而$a_{n_k}$和$x$都落在$I_k$中，因此
$$ \lvert a_{n_k} - x \rvert \le d_k - c_k = \frac{2M}{2^k} \le \frac{2M}{k} . $$
右边趋于0，所以$a_{n_k} \to x$可由@thm:squeeze得到。
:::

::: figure fig:cpl-bisection-bw {fig=n1-bisection-bw width=1}
@thm:bolzano-weierstrass的证明（针对$a_n = (-1)^n (\tfrac12 + \tfrac1n)$）。图中每一行都是数轴的一份复制。各项以灰色刻度标出。粗线是$I_k$：先是$[-2, 2]$，然后是$[-2, 0]$、$[-1, 0]$、$[-1, -\tfrac12]$、$[-\tfrac34, -\tfrac12]$和$[-\tfrac58, -\tfrac12]$。实心点是选出的项$a_{n_k}$，对应$n_k = 1, 3, 5, 7, 9$。这些区间逐渐逼近$-\tfrac12$。
:::

在图中，$[-2, 2]$的两半都含有无穷多项，奇数项靠近$-\tfrac12$，偶数项靠近$\tfrac12$。规则是选取左半部分，此后区间跟随奇数项。证明没有说明如何判断一半区间是否含有无穷多项。对于由公式给出的序列，通常可以判断；但一般情形下，任何有限计算都不能判断。所以该定理证明了极限点存在，却没有给出找到它的方法。

## 第二种证明：峰值法

第二种证明先找出一个单调子列，再应用@thm:monotone-convergence。它对任何序列都适用，无论其是否有界。

::: definition def:cpl-peak (峰)
一个项$a_m$称为$(a_n)$的**峰**，如果对每个$n > m$都有$a_m \ge a_n$。
:::

把各项想象成一排塔，一个人站在第$m$座塔上向右看。如果右边没有更高的塔，这一项就是峰。@fig:cpl-peak-points展示了有无穷多个峰的序列和没有峰的序列。

::: figure fig:cpl-peak-points {fig=n1-peak-points width=1}
峰。（a）对于$a_n = (2 + (-1)^n)/n$，峰是偶数项$3/n$。从每个峰向右看（细线），视线会越过后面所有项，这些峰构成递减子列。（b）对于$b_n = -a_n$，没有峰。每一项后面都有更大的项，依次选取$n_1 = 1$、$n_2 = 3$、$n_3 = 5$等，就得到递增子列（实心点）。
:::

::: proposition prop:cpl-monotone-subsequence (每个序列都有单调子列)
每个实数序列都有单调子列。
:::

::: proof
先假设$(a_n)$有无穷多个峰，下标为$m_1 < m_2 < \dots$。每个$a_{m_k}$都是峰，且$m_{k+1} > m_k$，因此$a_{m_k} \ge a_{m_{k+1}}$。这些峰构成递减子列。

再假设只有有限多个峰。设$n_1$是最后一个峰之后的下标；若没有峰，就取$n_1 = 1$。项$a_{n_1}$不是峰，因此存在$n_2 > n_1$使$a_{n_2} > a_{n_1}$。项$a_{n_2}$也不是峰，因此存在$n_3 > n_2$使$a_{n_3} > a_{n_2}$。由此归纳得到严格递增子列。
:::

若$(a_n)$有界，则@prop:cpl-monotone-subsequence给出的单调子列也有界，并由@thm:monotone-convergence收敛。这再次证明了@thm:bolzano-weierstrass。第一种证明用了嵌套区间性质，第二种证明用了单调收敛定理，二者都依赖于完备性。

::: check chk:cpl-subsequences
1. $a_3, a_5, a_7, \dots$是$(a_n)$的子列吗？$a_1, a_4, a_9, a_{16}, \dots$呢？$a_2, a_2, a_3, a_3, \dots$呢？
2. 用两个子列证明$a_n = \sin(n \pi / 2)$发散。
3. 求$a_n = 1/n$和$a_n = n$的峰。
:::
