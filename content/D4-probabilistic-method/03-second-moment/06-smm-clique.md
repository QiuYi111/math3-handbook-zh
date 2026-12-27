---
title: 随机图的团数
---

图$G$的团数$\omega(G)$是图$G$中最大团的大小（@def:col-clique-independent）。Erdős 对拉姆齐数的下界（@thm:erdos-lower-bound）指出，$G(n, 1/2)$中没有大小为$2 \log_2 n$的团，且这一情形的概率为正。二阶矩表明，图$G(n, 1/2)$的团数几乎必然取两个值之一。

## 平均团的数量

设$G = G(n, 1/2)$，并设$X_k$为图$G$中大小为$k$的团的数量。一个$k$元集成为团的概率为$2^{-\binom{k}{2}}$，所以
$$ f(k) = \mathbb{E} X_k = \binom{n}{k} \, 2^{-\binom{k}{2}} . $$ {#eq:smm-clique-f}
设$k_0 = k_0(n)$为最大的$k$，具有$f(k) \ge 1$。@fig:smm-clique-f显示了$\log_2 f(k)$在$n = 1000$中的情况。在$k_0 = 15$处的值是$f(15) = 16.96$，下一个值是$f(16) = 0.032$。

::: figure fig:smm-clique-f {fig=d4-smm-clique-f width=1}
平均的团数量$f(k)$，大小为$k$，在$G(1000, 1/2)$中，按尺度$\log_2$计算，针对$k = 1, \dots, 21$。最大值出现在$k = 7$。最后一个具有$f(k) \ge 1$的$k$是$k_0 = 15$。虚线表示$2 \log_2 1000 = 19.93$。
:::

::: proposition prop:smm-clique-k0 (均值降到1以下的地方）{lean="none: `f(k)` 的实际估计值)` near `2 log_2 n`; the proof is long"}
1. 对于$1 \le k < n$，
$$ \frac{f(k + 1)}{f(k)} = \frac{n - k}{(k + 1) \, 2^k} . $$ {#eq:smm-clique-ratio}
如果$k \ge \frac32 \log_2 n$，这个比值最多为$n^{-1/2}$。
2. 对于$n \ge 16$，
$$ 2 \log_2 n - 2 \log_2 \log_2 n - 2 < k_0 < 2 \log_2 n + 1 . $$
:::

::: proof
1. 我们有$\binom{n}{k + 1} / \binom{n}{k} = (n - k)/(k + 1)$和$\binom{k + 1}{2} - \binom{k}{2} = k$。如果$2^k \ge n^{3/2}$，则比值最多为$n / n^{3/2} = n^{-1/2}$。

2. 对于上界，$\binom{n}{k} \le n^k / k!$给出$f(k) \le (n \, 2^{-(k - 1)/2})^k / k!$。如果$k \ge 2 \log_2 n + 1$，则$n \, 2^{-(k - 1)/2} \le 1$和$f(k) \le 1/k! < 1$。所以$k_0 < 2 \log_2 n + 1$。

对于下界，设$k = \lfloor 2 \log_2 n - 2 \log_2 \log_2 n - 1 \rfloor$，它至少为3，因为$n \ge 16$。然后$\binom{n}{k} \ge (n/k)^k$得出$f(k) \ge (n / (k \, 2^{(k - 1)/2}))^k$。这里$\log_2 k \le 1 + \log_2 \log_2 n$，因为$k \le 2 \log_2 n$，且$(k - 1)/2 \le \log_2 n - \log_2 \log_2 n - 1$。所以$\log_2 (k \, 2^{(k - 1)/2}) \le \log_2 n$，且$f(k) \ge 1$。因此$k_0 \ge k > 2 \log_2 n - 2 \log_2 \log_2 n - 2$。
:::

更精确的计算得 $k_0 = 2 \log_2 n - 2 \log_2 \log_2 n + O(1)$（@exr:smm-clique-k0）。对于 $n = 100$，200 和 1000，我们得到 $k_0 = 9$、11 和 15，而 $2 \log_2 n$是 $13.3$、$15.3$和 $19.9$。

在第一阶时刻，$\mathbb{P}(\omega(G) \ge k) = \mathbb{P}(X_k > 0) \le f(k)$。第一部分说明$f$在接近$k_0$的每一步至少以$\sqrt{n}$的因子递减。因此$f(k_0 + 2) \le n^{-1/2}$，且$\omega(G) \le k_0 + 1$以高概率成立。下界需要二阶矩。

## 团计数的二阶矩

::: lemma lem:smm-clique-variance (团计数的方差）{lean="none: 图 `G(n, 1/2` 中团计数的方差)`; the proof is long"}
对所有足够大的 $n$ 和每个 $k$ 满足 $\frac32 \log_2 n \le k \le 2 \log_2 n + 1$，
$$ \mathbb{P}(\omega(G) < k) = \mathbb{P}(X_k = 0) \le \frac{2}{f(k)} + \frac{4 k^4}{n} . $$ {#eq:smm-clique-lemma}
:::

::: proof
我们使用@prop:smm-variance-indicators。当$S \ne T$且$\lvert S \cap T \rvert \ge 2$时，设$S \sim T$。两个有$i$个公共顶点的$k$元集张成$2 \binom{k}{2} - \binom{i}{2}$条边。满足$\lvert S \cap T \rvert = i$的有序对有$\binom{n}{k} \binom{k}{i} \binom{n - k}{k - i}$个。代入$\mu = f(k)$和$\mu^2 = \binom{n}{k}^2 2^{-2\binom{k}{2}}$，得
$$ \frac{\Delta}{\mu^2} = \sum_{i = 2}^{k - 1} h(i) , \qquad h(i) = \frac{\binom{k}{i} \binom{n - k}{k - i}}{\binom{n}{k}} \, 2^{\binom{i}{2}} . $$
取$n$足够大，使得$n - k \ge n/2$、$2 k^2 n^{-1/2} \le 1/2$和$\sqrt{2} \, k \, n^{-1/8} \le 1/2$对所有$k \le 2 \log_2 n + 1$成立。

小重叠，$2 \le i \le k/2$。有$\binom{k}{i} \le k^i / i!$，且$\binom{n - k}{k - i} / \binom{n}{k} \le \binom{n}{k - i} / \binom{n}{k} \le (k/(n - k))^i$。由于$i \le k/2 \le \log_2 n + \frac12$，有$2^{(i - 1)/2} \le n^{1/2}$。所以
$$ h(i) \le \frac{1}{i!} \Bigl( \frac{k^2 \, 2^{(i - 1)/2}}{n - k} \Bigr)^i \le \frac{b^i}{i!} , \qquad b = 2 k^2 n^{-1/2} \le \frac12 . $$
$i \ge 2$的和至多为$b^2 e^b / 2 \le b^2 = 4k^4 / n$。

大重叠，$k/2 < i \le k - 1$。令$j = k - i$，于是$1 \le j < k/2$。这里$\binom{k}{i} = \binom{k}{j}$，且$\binom{k}{2} - \binom{k - j}{2} = j (2k - j - 1)/2$。由于$\binom{n}{k} 2^{-\binom{k}{2}} = f(k)$，
$$ h(i) = \frac{\binom{k}{j} \binom{n - k}{j}}{f(k)} \, 2^{-j (2k - j - 1)/2} \le \frac{1}{j! \, f(k)} \bigl( k n \, 2^{-(2k - j - 1)/2} \bigr)^j . $$
由$j < k/2$得$2k - j - 1 > \frac32 k - 1$，由$k \ge \frac32 \log_2 n$得$2^{-3k/4} \le n^{-9/8}$。所以底数至多为$\sqrt{2} \, k \, n \cdot n^{-9/8} = \sqrt{2} \, k \, n^{-1/8} = c \le \frac12$。对$j \ge 1$求和，至多为$(e^c - 1)/f(k) \le 1/f(k)$。

综合起来，$\Delta / \mu^2 \le 1/f(k) + 4k^4/n$。由$1/\mu = 1/f(k)$，@prop:smm-variance-indicators给出@eq:smm-clique-lemma。
:::

重叠较小的配对几乎独立，且它们的成本为$O(k^4/n)$。重叠较大的配对具有强依赖性，但这样的配对较少。

## 两个值

::: theorem thm:smm-clique-two-point (团数的两极集中) {lean="none: rests on lem:smm-clique-variance"}
对所有足够大的$n$，存在一个整数$k \in \{k_0 - 1, k_0\}$使得
$$ \mathbb{P}\bigl( \omega(G(n, 1/2)) \in \{k, k + 1\} \bigr) \ge 1 - 3 n^{-1/4} - \frac{4 (2 \log_2 n + 1)^4}{n} . $$
特别地，$\omega(G(n, 1/2)) / (2 \log_2 n) \to 1$以概率成立。
:::

::: proof
由@prop:smm-clique-k0、$k_0 - 1 \ge \frac32 \log_2 n$及$k_0 \le 2 \log_2 n + 1$可知，对大的$n$成立。因此@lem:smm-clique-variance适用于$k_0 - 1$和$k_0$，且@prop:smm-clique-k0的第一部分在$k_0 - 1$、$k_0$和$k_0 + 1$处成立。我们对每个$m$使用$\mathbb{P}(\omega \ge m) \le f(m)$。分两种情况。

若$f(k_0 + 1) \le n^{-1/4}$，则取$k = k_0 - 1$。然后$\mathbb{P}(\omega \ge k_0 + 1) \le n^{-1/4}$。又$f(k_0 - 1) \ge n^{1/2} f(k_0) \ge n^{1/2}$，所以引理得$\mathbb{P}(\omega < k_0 - 1) \le 2 n^{-1/2} + 4 (k_0 - 1)^4 / n$。

若$f(k_0 + 1) > n^{-1/4}$，则取$k = k_0$。然后$f(k_0) \ge n^{1/2} f(k_0 + 1) > n^{1/4}$，所以引理给出$\mathbb{P}(\omega < k_0) \le 2 n^{-1/4} + 4 k_0^4 / n$。也$f(k_0 + 2) \le n^{-1/2} f(k_0 + 1) < n^{-1/2}$，因为$f(k_0 + 1) < 1$。因此$\mathbb{P}(\omega \ge k_0 + 2) < n^{-1/2}$。

在两种情况下，两个误差之和最多为 $3 n^{-1/4} + 4 (2 \log_2 n + 1)^4 / n$。最后的结论来自 $k_0 = 2 \log_2 n - O(\log \log n)$。
:::

几乎必然只取两个值的随机变量具有**两点集中**。团数具有这一性质，尽管其均值按$2 \log_2 n$增长。

对大多数$n$，这两个值归结为一个。若$f(k_0) \ge \ln n$且$f(k_0 + 1) \le 1 / \ln n$，则称$n$是好的。

::: corollary cor:smm-clique-one-value (对大多数$n$，这个值只有一个) {lean="none: rests on thm:smm-clique-two-point"}
对所有足够大的好$n$，
$$ \mathbb{P}\bigl( \omega(G(n, 1/2)) = k_0 \bigr) \ge 1 - \frac{3}{\ln n} - \frac{4 (2 \log_2 n + 1)^4}{n} . $$
不是好的$n \le N$的个数是$O(N \ln \ln N / \ln N)$。
:::

::: proof
对于好的$n$，一阶矩给出$\mathbb{P}(\omega \ge k_0 + 1) \le f(k_0 + 1) \le 1/\ln n$，而@lem:smm-clique-variance给出$\mathbb{P}(\omega < k_0) \le 2/\ln n + 4 k_0^4 / n$。

为进行计数，记$f_n$为$f$和$L = \ln N$，并考虑$\sqrt{N} \le n \le N$。由@prop:smm-clique-k0知，当$N$很大时，$k_0(n) \ge \frac12 \log_2 N$对这些$n$成立，所以以下所有$k$都满足$k \ge 2 \ln L$和$k \ge \log_2 L$。若$n$不是好的，则$1/L \le f_n(k) \le L$对$k = k_0(n)$或$k = k_0(n) + 1$成立。固定$k$，令$I_k$为满足$1/L \le f_n(k) \le L$的$n$的集合。由$f_{n+1}(k)/f_n(k) = (n + 1)/(n + 1 - k)$知，值$f_n(k)$随$n$增大而增大，因此$I_k$是区间$\{a, \dots, a + m\}$。它的对数每步增长$-\ln(1 - k/(n + 1)) \ge k/(n + 1)$，总共至多增长$2 \ln L$。所以$k \ln((a + m + 1)/(a + 1)) \le 2 \ln L$，且$m \le (a + 1)(e^{2 \ln L / k} - 1) \le 4 (a + 1) \ln L / k$，因为$e^x - 1 \le 2x$对$0 \le x \le 1$成立。

接下来我们估计$a$。由$f_a(k) \le L$和$\binom{a}{k} \ge (a/k)^k$得到$a \le k \, 2^{(k - 1)/2} L^{1/k} \le 2 k \, 2^{(k - 1)/2}$。因此$\lvert I_k \rvert = m + 1 \le 12 \cdot 2^{(k - 1)/2} \ln L + 1 \le 12 \cdot 2^{k/2} \ln L$。相关的$k$至多为$k_1 = k_0(N) + 1$，因为对$k \ge k_0(N) + 2$，由@prop:smm-clique-k0的第一部分可知$f_N(k) < N^{-1/2} < 1/L$。另外，$f_N(k_0(N)) \ge 1$和$\binom{N}{k} \le (eN/k)^k$给出$2^{(k_0(N) - 1)/2} \le e N / k_0(N)$。对$k \le k_1$中的$12 \cdot 2^{k/2} \ln L$求和是一个几何级数，至多为$4 \cdot 12 \cdot 2^{k_1/2} \ln L \le 96 e N \ln L / k_0(N)$。由于对大的$N$有$k_0(N) \ge \log_2 N$，且$n < \sqrt{N}$至多贡献$\sqrt{N}$，计数结果是$O(N \ln \ln N / \ln N)$。
:::

@fig:smm-clique-f中的数值展示了该推论的实际应用。当$n = 1000$时，$f(15) = 16.96 \ge \ln 1000$且$f(16) = 0.032 \le 1/\ln 1000$，所以$n = 1000$是好的。该证明中的界在这一规模下较弱，但精确的二阶矩给出$\mathbb{P}(X_{15} = 0) \le \operatorname{Var} X_{15} / f(15)^2 = 0.178$。由$\mathbb{P}(\omega \ge 16) \le 0.032$，我们得到$\mathbb{P}(\omega(G(1000, 1/2)) = 15) \ge 0.79$。

## 计算团数

分支定界搜索能求出只有几百个顶点的图的精确团数。

::: algorithm alg:smm-clique-number (团数的分支定界法)
1. 设$R$为空，设$P$为所有顶点，并设最优大小为0
2. 对$P$贪心着色，使每个颜色类都是独立集，并按颜色排列$P$
3. 从最后一个颜色开始，依次取$P$中顶点$v$；若$\lvert R \rvert$加上$v$的颜色数不超过最优大小，则停止这一分支
4. 否则用$R \cup \{v\}$和$v$在$P$中的邻居继续搜索，然后从$P$中移除$v$
5. 当$P$为空时，将$\lvert R \rvert$与最优大小比较
:::

一个团与每个颜色类至多相交一次，所以颜色数给出了分支所能达到的团的大小的上界。程序`CliqueNumber`用位集实现这些步骤。

```go file=examples/D4/secondmoment/secondmoment.go region=clique-number
order, colors := colorSort(g, p)
for i := len(order) - 1; i >= 0; i-- {
    if size+colors[i] <= best {
        return
    }
    v := order[i]
    q := and(p, g.adj[v])
    if count(q) == 0 {
        best = max(best, size+1)
    } else {
        grow(size+1, q)
    }
    p[v/64] &^= 1 << (v % 64)
}
```

该测试在30个小型随机图上，将程序的结果与穷举所有子集的搜索结果进行对比。它还检查了帕莱图（@def:srg-paley-graph）：在13个和17个顶点上，它们的团数都是3。@fig:smm-clique显示了100个$G(200, 1/2)$样本的团数，这些样本由一个随机种子为6的Python程序生成。这里$k_0 = 11$，且$f(11) = 10.76$、$f(12) = 0.083$，所以$n = 200$是好的，且100个图中有94个满足$\omega = 11$。

::: figure fig:smm-clique {fig=d4-smm-clique width=0.6}
100个采样图的团数$G(200, 1/2)$：4个满足$\omega = 10$，94个满足$\omega = 11$，2个满足$\omega = 12$（随机种子为6）。
:::

::: check chk:smm-clique
1. 用@eq:smm-clique-ratio由$f(9) = 27.68$算出$f(10)$，其中$n = 100$。
2. 在@lem:smm-clique-variance的证明中，为何具有$\lvert S \cap T \rvert \le 1$的数对被排除在$\Delta$之外？
3. 为什么@thm:smm-clique-two-point会给出$\alpha(G(n, 1/2))$的两个值？
:::
