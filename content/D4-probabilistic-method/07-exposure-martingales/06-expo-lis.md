---
title: 最长递增子序列
---

设$\sigma$是$[n]$的一个均匀随机排列，令$L_n$为$\sigma(1), \dots, \sigma(n)$的最长递增子序列的长度。本节证明$L_n$的规模为$\sqrt{n}$，且以高概率位于其中位数附近一个大小为$n^{1/4}$的区间内。@fig:expo-lis展示了一个样本。

::: figure fig:expo-lis {fig=d4-expo-lis width=1}
随机排列$\sigma$在$[50]$上的50个点$(i, \sigma(i))$（种子13）。一条上升路径连接其中12个点，这就是一个最长递增子序列。作为对比，$2\sqrt{50} \approx 14.14$。
:::

## 耐心排序

D1 用耐心排序计算$L_n$（@alg:patience-sorting，@prop:patience-sorting）：最后堆的数量就是最长递增子序列的长度。对每个值用二分查找找到所在的堆，因此运行时间是$O(n \log n)$。

::: algorithm alg:expo-patience (用二分查找的耐心排序)
**输入：** 实数列表$a_1, \dots, a_n$。**输出：** 最长严格递增子序列的长度。

1. 从一个空的堆顶列表$T$开始。
2. 对$i = 1, \dots, n$，用二分查找找出使$T_j \ge a_i$成立的第一个位置$j$。
3. 若不存在这样的$j$，把$a_i$追加到$T$末尾。否则令$T_j = a_i$。
4. 返回$T$的长度。
:::

```go file=examples/D4/lis/lis.go region=patience
// Length gives the length of a longest strictly increasing subsequence of a. It deals the values onto piles from
// left to right: a value goes onto the leftmost pile whose top is at least the value, or starts a new pile on the
// right. The tops increase from left to right, and the number of piles is the answer.
func Length(a []float64) int {
    var tops []float64
    for _, x := range a {
        i := sort.SearchFloat64s(tops, x) // the first pile whose top is >= x
        if i == len(tops) {
            tops = append(tops, x)
        } else {
            tops[i] = x
        }
    }
    return len(tops)
}
```

`TestKnown`检查恒等顺序、逆序、空列表和含相同元素的列表，`TestAgainstQuadratic`在200个随机列表（种子1）上比较`Length`与二次动态规划。`TestOneValue`在100个随机案例（种子2）中检查：改变500个值中的一个，长度最多变化1。

## 均值的大小

设$D_n$是序列$\sigma$的最长递减子序列的长度。由 Erdős–Szekeres 定理（D1，@thm:erdos-szekeres），一个含$n$个不同实数的序列，若$L_n \le r$且$D_n \le s$，则$n \le rs$。取$r = L_n$和$s = D_n$即得：对每个排列都有$L_n D_n \ge n$。

::: proposition prop:expo-lis-size ($L_n$的大小) {lean="none: random permutations and increasing subsequences; the proof is long"}
设 $n \ge 1$。

1. $\mathbb{E} L_n \ge \sqrt{n}$.
2. 对每个整数$k \ge 1$，$\mathbb{P}(L_n \ge k) \le n^k/(k!)^2 \le (e^2 n/k^2)^k$。
3. 若$m_n$是使$\mathbb{P}(L_n \le m_n) \ge 1/2$成立的最小整数，则$m_n$是$L_n$的中位数，且$m_n \le 3\sqrt{n}$。
:::

::: proof
1. 倒序排列$\sigma(n), \dots, \sigma(1)$也是均匀随机排列，它的最长递增子序列就是$\sigma$的最长递减子序列。所以$D_n$与$L_n$同分布。由算术–几何平均不等式得$\mathbb{E} L_n = \mathbb{E}[(L_n + D_n)/2] \ge \mathbb{E} \sqrt{L_n D_n} \ge \sqrt{n}$。
2. 对任意$k$个位置的集合$S \subseteq [n]$，$\sigma$在$S$上的取值是均匀随机顺序，所以它们递增的概率为$1/k!$。这样的集合有$\binom{n}{k} \le n^k/k!$个，由并集界（P1，@thm:union-bound）得到第一个不等式。第二个不等式由$k! \ge (k/e)^k$推出，而这成立是因为$e^k \ge k^k/k!$是$e^k$的级数中的一项。
3. 取整数值的变量有整数中位数$m_n$，如@sec:expo-talagrand所述。设$k = \lfloor 3\sqrt{n} \rfloor + 1$，于是$k > 3\sqrt{n}$且$k \ge 4$。由第2部分，$\mathbb{P}(L_n \ge k) \le (e^2/9)^k \le (e^2/9)^4 \approx 0.4545 < 1/2$。所以$\mathbb{P}(L_n \le k - 1) > 1/2$，且$m_n \le k - 1 \le 3\sqrt{n}$。
:::

Vershik 和 Kerov [@vershik1977] 以及 Logan 和 Shepp [@logan1977] 证明了$\mathbb{E} L_n/\sqrt{n} \to 2$。我们不证明这一点；下面的结果只用到@prop:expo-lis-size。

## 大小为$n^{1/4}$的窗口

有界差分不等式适用于$L_n$。设$U_1, \dots, U_n$相互独立，且在$[0, 1]$上均匀分布。它们的值以概率1互不相同，其秩构成一个均匀随机排列，所以$U_1, \dots, U_n$的最长递增子序列长度与$L_n$同分布。改变一个$U_i$最多使这个长度变化1。$U_i$的取值空间不是有限的，但一般形式[@mcdiarmid1989]，或@thm:expo-lis证明中的离散化，给出$\mathbb{P}(|L_n - \mathbb{E} L_n| \ge u) \le 2 e^{-2u^2/n}$。这只在$u$的量级为$\sqrt{n}$、即达$L_n$本身的量级时才小。Talagrand 不等式效果更好，因为$L_n$是可验证的。

::: theorem thm:expo-lis (最长递增子序列的集中性) {lean="none: rests on thm:expo-certifiable"}
设$n \ge 1$，设$m_n$是@prop:expo-lis-size的中位数，并设$0 < s \le n^{1/4}$。则
$$ \mathbb{P}\big( |L_n - m_n| \ge s n^{1/4} \big) \le 4 e^{-s^2/16} . $$ {#eq:expo-lis}
:::

::: proof
首先我们证明，对每个整数$b \ge 1$和每个$t > 0$，
$$ \mathbb{P}\big( L_n \le b - t\sqrt{b} \big) \, \mathbb{P}(L_n \ge b) \le e^{-t^2/4} . $$ {#eq:expo-lis-product}
$U_i$的取值空间不是有限的，所以我们用一个有限空间。设$K \ge 2$，设$\xi_i = \lceil K U_i \rceil$，并设$f_K(\xi)$是$\xi_1, \dots, \xi_n$的最长严格递增子序列的长度。$\xi_i$相互独立，且在$[K]$上均匀分布。函数$f_K$是可验证的：若$f_K(y) \ge s$，长度为$s$的严格递增子序列的那$s$个位置就验证了它。改变一个坐标最多使$f_K$变化1。所以由@thm:expo-certifiable可得@eq:expo-lis-product，其中用$f_K(\xi)$代替了$L_n$。若$\xi_i$互不相同，则它们的顺序与$U_i$相同，且$f_K(\xi)$等于$U_i$的长度。两个给定的$\xi_i$相等的概率为$1/K$，因此由并集界，两个长度不同的概率至多为$\binom{n}{2}/K$。于是@eq:expo-lis-product中对$f_K(\xi)$的每个概率与对$L_n$的概率相差至多$\binom{n}{2}/K$。令$K \to \infty$。

设$u = s n^{1/4}$，$m = m_n$，并注意$m \ge 1$，因为$L_n \ge 1$。对于下尾，在@eq:expo-lis-product中取$b = m$和$t = u/\sqrt{m}$，并除以$\mathbb{P}(L_n \ge m) \ge 1/2$。由于$m \le 3\sqrt{n}$，
$$ \mathbb{P}(L_n \le m - u) \le 2 e^{-u^2/(4m)} \le 2 e^{-u^2/(12\sqrt{n})} = 2 e^{-s^2/12} . $$
对于上尾，设$b = \lceil m + u \rceil$和$t = (b - m)/\sqrt{b}$，使$b - t\sqrt{b} = m$。则$\mathbb{P}(L_n \le b - t\sqrt{b}) = \mathbb{P}(L_n \le m) \ge 1/2$，且由@eq:expo-lis-product得$\mathbb{P}(L_n \ge b) \le 2 e^{-(b - m)^2/(4b)}$。映射$y \mapsto (y - m)^2/y$在$y \ge m$时递增，又是$b \ge m + u$，所以$(b - m)^2/b \ge u^2/(m + u)$。由于$s \le n^{1/4}$，我们有$u \le \sqrt{n}$和$m + u \le 4\sqrt{n}$。因为$L_n$是整数，所以$\mathbb{P}(L_n \ge m + u) = \mathbb{P}(L_n \ge b)$，因此
$$ \mathbb{P}(L_n \ge m + u) \le 2 e^{-u^2/(16\sqrt{n})} = 2 e^{-s^2/16} . $$
两条尾部之和至多为$4 e^{-s^2/16}$。
:::

当$n = 10^4$时，$n^{1/4} = 10$。取$s = 4\sqrt{\ln 40} \approx 7.683$使@eq:expo-lis中的界等于$4/40 = 0.1$，于是$L_n$以至少$0.9$的概率落在其中位数附近$76.83$之内。@fig:expo-lis-law展示了500个样本的样本中位数附近的这个窗口，@fig:expo-tails把两个尾部界与样本作了比较。

::: figure fig:expo-lis-law {fig=d4-expo-lis-law width=1}
500个随机列表（取$10^4$个值，种子12）的最长递增子序列长度。长度从181到205，样本中位数为192，样本均值为192.316，样本标准差为4.37。虚线标出$2\sqrt{n} = 200$。括号标出样本中位数附近的窗口，从115.17到268.83，在该窗口外@thm:expo-lis给出的概率至多为0.1。
:::

::: figure fig:expo-tails {fig=d4-expo-tails width=1}
$L_n$的尾部界，取$n = 10^4$。有界差分界$2\exp(-2u^2/10^4)$在$u = 100$处为$0.2707$，只从$u = 58.9$起才小于1。定理@thm:expo-lis的界$4\exp(-u^2/1600)$从$u = 47.1$起小于1，在$u = 100$处为$0.0077$。在500个样本（种子12）中，满足$|L_n - 192| \ge u$的@fig:expo-lis-law的观测比例为：在$u = 5$处为$0.31$，在$u = 10$处为$0.03$，从$u = 14$起为0。
:::

两个界限中心不同，一个是均值，一个是中位数，但在这里两者都接近192。样本显示，窗口$n^{1/4}$仍然过大：样本标准差为$4.37$，接近$n^{1/6} \approx 4.64$。Baik、Deift 和 Johansson [@baikdeiftjohansson1999] 证明了$(L_n - 2\sqrt{n})/n^{1/6}$在分布上收敛于随机矩阵理论中的Tracy-Widom分布。Talagrand不等式未能达到指数$1/6$。

::: check chk:expo-lis
1. 使用@prop:expo-lis-size的第2部分来估计$\mathbb{P}(L_{100} \ge 40)$。
2. 为什么@thm:expo-lis的证明需要$m_n \le 3\sqrt{n}$这个界限？
3. 对于$n = 10^4$，哪一个$s$使得@eq:expo-lis的界限等于$0.01$？这个窗口的半宽是多少？
:::
