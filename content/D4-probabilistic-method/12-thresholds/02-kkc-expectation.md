---
title: 期望阈值
---

阈值最容易得到的下界是第四章的第一矩法。如果$X_p$中极小元的个数均值至多为$1/2$，则由 Markov 不等式得$\mu_p(\mathcal{F}) \le 1/2$，从而$p \le p_c(\mathcal{F})$。开头的例子说明这个界可能很弱。若某个点不被任何选中的三元组包含，它会使完美匹配无法形成，而这远在匹配数的均值达到$1$之前。解决办法是计数其他集合，而不是计数极小元。

## 覆盖

::: definition def:kkc-cover (覆盖、$p$-小、期望阈值)
设$\mathcal{F}$是有限集$X$上的非平凡上集，其极小元族为$\mathcal{H}$。$\mathcal{F}$的一个*覆盖*是$X$的一个子集族$\mathcal{G}$，使得每个$S \in \mathcal{H}$都包含$\mathcal{G}$的一个成员。它关于$p$的*成本*是$\sum_{T \in \mathcal{G}} p^{|T|}$。若在$p$处存在成本至多为$1/2$的覆盖，则称该上集是*$p$-小*的。**期望阈值**$q(\mathcal{F})$是使$\mathcal{F}$为$p$-小的最大$p \in [0, 1]$。
:::

::: lean def:kkc-cover
:::

成本是一个平均值：由于$\mathbb{P}(T \subseteq X_p) = p^{|T|}$，$\mathcal{G}$在$p$处的成本就是位于$X_p$中的$\mathcal{G}$的成员数的均值。因此，$\mathcal{F}$是$p$-小的，当且仅有这样一个族，使得$\mathcal{F}$的每个成员都包含它的一个成员，且该数量的均值至多为$1/2$。族$\mathcal{H}$就是一个覆盖，其成本是开头处第一矩法给出的界。$X$的$N$个点作为大小为$1$的集合也构成覆盖，因为每个极小元都非空。

我们来验证最大的$p$存在。覆盖中不属于任何极小元的成员什么也覆盖不了，可以删去。因此可以只考虑成员都包含于某个极小元中的覆盖。这样的覆盖只有有限多个，每个覆盖的成本都是$p$的多项式，并且在$[0, 1]$上不递减。所以$p$处的最小成本$c(p)$是连续且不递减的。在$p = 0$处，覆盖$\mathcal{H}$的成本为$0$，因为每个$S \in \mathcal{H}$都非空。在$p = 1$处，每个覆盖的成本至少为$1$。所以$\mathcal{F}$是$p$-小的，恰好对闭区间$[0, q]$中的$p$成立，其中$0 < q < 1$；且这个$q$就是$q(\mathcal{F})$。

::: theorem thm:kkc-q-le-pc (期望阈值是一个下界)
设$\mathcal{F}$是一个非平凡的上集。若$\mathcal{F}$是$p$-小的，则$\mu_p(\mathcal{F}) \le 1/2$。特别地，$q(\mathcal{F}) \le p_c(\mathcal{F})$。
:::

::: proof
设$\mathcal{G}$是成本至多为$1/2$的$p$的覆盖。若$X_p \in \mathcal{F}$，则$X_p$包含一个极小元$S$，且$S$包含$\mathcal{G}$中的一个元素$T$。因此事件$X_p \in \mathcal{F}$包含在事件$T \subseteq X_p$的并集中，对$T \in \mathcal{G}$取并。由并集界限（@thm:union-bound），
$$ \mu_p(\mathcal{F}) \le \sum_{T \in \mathcal{G}} \mathbb{P}(T \subseteq X_p) = \sum_{T \in \mathcal{G}} p^{|T|} \le \frac{1}{2} . $$
该上集在$q = q(\mathcal{F})$处是$q$-小的，因此$\mu_q(\mathcal{F}) \le 1/2 = \mu_{p_c}(\mathcal{F})$。由于$\mu_p(\mathcal{F})$关于$p$严格递增，便得$q(\mathcal{F}) \le p_c(\mathcal{F})$。
:::

::: lean thm:kkc-q-le-pc
:::

::: example ex:kkc-q-small (三个上集的期望阈值)
取@ex:kkc-three-families中的上集。对$\mathcal{F}_1$，极小元是$\{1, 2\}$，可尝试的覆盖有$\{\{1, 2\}\}$、$\{\{1\}\}$、$\{\{2\}\}$和$\{\emptyset\}$。最小成本为$p^2$，所以$q(\mathcal{F}_1) = 1/\sqrt{2} = p_c(\mathcal{F}_1)$。对$\mathcal{F}_2$，极小元是$\{1\}$、$\{2\}$和$\{3\}$，成本低于$1$的覆盖必须同时包含这三个。其成本为$3p$，所以$q(\mathcal{F}_2) = 1/6$，低于$p_c(\mathcal{F}_2) \approx 0.2063$。对$\mathcal{F}_3$，$K_4$的三个完美匹配互不相交。便宜的覆盖可以取每个匹配本身，成本为$p^2$；也可以取每个匹配中的一条边，成本为$p$。对$p < 1$，用匹配更便宜，所以最小成本是$3 p^2$，而$3 p^2 \le 1$，且$q(\mathcal{F}_3) = 1/\sqrt{6} \approx 0.4082$。
:::

在例子中，$p_c/q$至多为$1.24$。这个差距随极小元大小的增大而增大。表格最后两行用的是网格中与每一行都相交的子集构成的上集，我们将在本节末尾研究它。下一部分的程序求出了$q$的值，但最后一行除外，那里有$27$个极小元。在那时，@prop:kkc-log-gap的证明表明每个覆盖满足$\sum_T 3^{-|T|} \ge 1$。可以取$|T| \le 3$，所以当$p \le 1/3$时成本至少为$(3p)^3$，从而$q = 54^{-1/3}$。@fig:kkc-cover画出了这个上集的两个覆盖。

| 上集 | $\ell$ | $q$ | $p_c$ |
|---|---|---|---|
| 包含 $\{1, 2\}$ | $2$ | $0.7071$ | $0.7071$ |
| 与$\{1, 2, 3\}$相交 | $1$ | $0.1667$ | $0.2063$ |
| $K_4$的完美匹配 | $2$ | $0.4082$ | $0.4542$ |
| $K_6$的完美匹配 | $3$ | $0.3218$ | $0.3857$ |
| 满足一个$2 \times 2$网格的两行 | $2$ | $0.3536$ | $0.4588$ |
| 满足一个$3 \times 3$网格的所有行 | $3$ | $0.2646$ | $0.4092$ |

::: figure fig:kkc-cover {fig=d4-kkc-cover width=1}
两个$3 \times 3$网格，行用方框表示，用于表示与每一行都相交的集合构成的上集。左侧是一个极小元：每行一个点。这样的极小元共有$27$个，由所有极小元构成的覆盖成本为$27 p^3$，对于$p \le 54^{-1/3} \approx 0.2646$而言，至多为$1/2$。右侧由顶行中的三个点构成覆盖：每个极小元都包含其中一点，成本为$3p$，对于$p \le 1/6$而言，至多为$1/2$。
:::

## 计算 $q$

一个程序通过动态规划，在极小元集合上求出最低成本的$c(p)$。设$\mathcal{H} = \{h_0, \dots, h_{m-1}\}$。根据@thm:kkc-q-le-pc之前的说明，我们可以把覆盖中的每个成员$T$都取在某个$h_j$内。对于这样的$T$，令$\mathrm{cov}(T)$为满足$T \subseteq h_i$的下标$i$的集合。

::: algorithm alg:kkc-expectation-threshold (覆盖的最小成本)
1. 对每个$j < m$和每个$T \subseteq h_j$，把数对$\big( \mathrm{cov}(T), p^{|T|} \big)$存入$j$的列表中
2. 设$[m] = \{0, \dots, m - 1\}$，令$best[\emptyset] = 0$，并对其他每个$c \subseteq [m]$令$best[c] = \infty$
3. 对每个$c \ne [m]$，按二进制数递增的顺序处理：令$j$为不在$c$中的最小下标；对$j$的列表中每一对$(d, w)$，令$best[c \cup d] = \min(best[c \cup d], best[c] + w)$
4. 返回$best[[m]]$
:::

因为$j \in d$且$j \notin c$，所以集合$c \cup d$作为二进制数大于$c$。因此，当第 3 步到达$c$时，每个$best[c]$都是最终结果。每个有限值$best[c]$都是某个族的最小费用，这个族用$i \in c$中的$h_i$覆盖了这些集合，所以结果至少是$c(p)$。反过来，设$\mathcal{G}$是一个费用最小的覆盖，且它的成员都是极小元。从$c = \emptyset$出发，每一步取$c$中未出现的最小下标$j$。某个$T \in \mathcal{G}$落在$h_j$中，而$T$尚未被使用，因为$j \notin c$。第 3 步以费用$p^{|T|}$从$c$走到$c \cup \mathrm{cov}(T)$。这次游走用完$\mathcal{G}$中互不相同的成员后在$[m]$结束，所以$best[[m]] \le c(p)$。

```go file=examples/D4/thresholds/thresholds.go region=cover-dp
type piece struct {
    cov  int     // the minimal elements that contain T
    cost float64 // p^|T|
}
pieces := make([][]piece, m) // pieces[j]: the sets T inside h[j]; one of them covers h[j]
for j, s := range h {
    for t := s; ; t = (t - 1) & s {
        cov := 0
        for i, u := range h {
            if t&^u == 0 {
                cov |= 1 << i
            }
        }
        pieces[j] = append(pieces[j], piece{cov, math.Pow(p, float64(size(t)))})
        if t == 0 {
            break
        }
    }
}
full := 1<<m - 1
best := make([]float64, full+1) // best[c]: the least cost of a family that covers the members in c
for c := 1; c <= full; c++ {
    best[c] = math.Inf(1)
}
for c := 0; c < full; c++ {
    j := bits.TrailingZeros(uint(^c)) // the first member that c does not cover
    for _, pc := range pieces[j] {
        d := c | pc.cov
        best[d] = min(best[d], best[c]+pc.cost)
    }
}
```

该程序最多需要$2^m \sum_j 2^{|h_j|}$步，因此适合处理小型集合族。$q(\mathcal{F})$是$c(p) = 1/2$的根，由@alg:kkc-critical的二分法可以找到它，因为$c$连续且不递减。测试将结果与对$40$个随机集合族中全部覆盖的搜索进行比较。

## $K_n$的完美匹配

设$n$为偶数，设$\mathcal{F}$为含有完美匹配的$K_n$的边集构成的上集。两个覆盖给出$q(\mathcal{F})$的下界。每个完美匹配在顶点$1$处都有一条边，因此$1$处的$n - 1$条边构成一个成本为$(n - 1) p$的覆盖。$(n - 1)!! = (n - 1)(n - 3) \cdots 1$个完美匹配构成一个成本为$(n - 1)!! \, p^{n/2}$的覆盖。所以
$$ q(\mathcal{F}) \ge \max \Big\{ \frac{1}{2(n - 1)} , \big( 2 (n - 1)!! \big)^{-2/n} \Big\} . $$ {#eq:kkc-pm-q-low}
由斯特林公式可知，当$n$较大时，$\big( (n - 1)!! \big)^{2/n}$接近$n/e$，因此第二个下界接近$e/n$。在@sec:kkc-conjecture中，我们证明$q(\mathcal{F}) < \big( (n - 1)!! \big)^{-2/n}$。斯特林公式给出的界给出$(n - 1)!! > (n/e)^{n/2}$，所以$n \, q(\mathcal{F})$始终低于$e$。

临界概率要大一个$\ln n$数量级的因子。含有孤立顶点的图没有完美匹配。在$p = \ln n / n$时，$G(n, p)$中没有孤立顶点的概率趋近于$e^{-1}$（@thm:gnp-isolated-poisson中取$c = 0$）。由于$e^{-1} < 1/2$，当$p = \ln n / n$时，对所有足够大的$n$都有$\mu_p(\mathcal{F}) < 1/2$，因此$p_c(\mathcal{F}) > \ln n / n$。由@prop:gnp-hamilton知，$n \, p_c(\mathcal{F}) - \ln n$趋近于$-\ln \ln 2 \approx 0.367$。@fig:kkc-gap比较了这两个阈值。

::: figure fig:kkc-gap {fig=d4-kkc-gap width=1}
$K_n$的完美匹配的两个阈值乘以$n$，随$n$的变化。带状区域表示$n \, q$：其下边缘是@eq:kkc-pm-q-low中的$n \big( 2(n - 1)!! \big)^{-2/n}$给出的，上边缘是@sec:kkc-conjecture中的$n \big( (n - 1)!! \big)^{-2/n}$给出的。两者都保持在$e$（点线）以下。圆点表示$n \, p_c$：在$n = 4$（$1.82$）和$n = 6$（$2.31$）处为精确值，而对$n = 8, \dots, 20$，为$4000$个样本（种子2026）的中位数，该中位数在$n = 20$处达到$3.56$。虚线是极限曲线$\ln n - \ln \ln 2$。
:::

## $\log \ell$阶的间隙

下一个例子表明，比值$p_c / q$可以按$\ln \ell$的速度增长。因此，@sec:kkc-park-pham中定理的对数因子无法去掉。

::: proposition prop:kkc-log-gap (网格的行) {lean="none: real estimates of `q` and `p_c` for the grid; the proof is long"}
设$n \ge 2$，设$X = [n] \times [n]$，设$\mathcal{F}_n$为$X$的与每一行$\{i\} \times [n]$都相交的子集构成的上集。则$\ell(\mathcal{F}_n) = n$，
$$ \frac{1}{2n} \le q(\mathcal{F}_n) < \frac{1}{n} , \qquad \frac{L}{n + L} \le p_c(\mathcal{F}_n) \le \frac{\ln (2n / \ln 2)}{n} , \qquad L = \ln \frac{n}{\ln 2} . $$
特别地，$p_c(\mathcal{F}_n) / q(\mathcal{F}_n) > n L / (n + L)$，其增长如$\ln n$。
:::

::: proof
极小元是*横截集*，即每行恰含一个点的、共有$n^n$个的集合。所以$\ell(\mathcal{F}_n) = n$。

第一行的$n$个点构成一个成本为$np$的覆盖，所以$q(\mathcal{F}_n) \ge 1/(2n)$。对于上界，设$S$是均匀随机横截：在每一行中，均匀且独立地选取$n$个点中的一个。设$T \subseteq X$。若$T$在某一行中有两个点，则$\mathbb{P}(T \subseteq S) = 0$。否则，$T$的点位于$|T|$个不同的行中，且$\mathbb{P}(T \subseteq S) = n^{-|T|}$。现在设$\mathcal{G}$为任意一个覆盖。每个横截都包含$\mathcal{G}$中的一个成员，所以
$$ 1 \le \mathbb{E}\big[ \#\{ T \in \mathcal{G} : T \subseteq S \} \big] = \sum_{T \in \mathcal{G}} \mathbb{P}(T \subseteq S) \le \sum_{T \in \mathcal{G}} n^{-|T|} . $$
因此每个覆盖在$p = 1/n$处的成本至少为$1$。最小成本关于$p$不递减，所以$\mathcal{F}_n$在$p \ge 1/n$时不是$p$-小的，因此$q(\mathcal{F}_n) < 1/n$。

各行互不相交，所以$\mu_p(\mathcal{F}_n) = \big( 1 - (1 - p)^n \big)^n$。因此$p = p_c$满足$(1 - p)^n = a$，其中$a = 1 - 2^{-1/n} = 1 - e^{-x}$，$x = (\ln 2)/n$。由$x/(1 + x) \le 1 - e^{-x} \le x$得
$$ \frac{\ln 2}{2n} \le \frac{\ln 2}{n + \ln 2} \le a \le \frac{\ln 2}{n} , $$
其中第一步用了$\ln 2 < n$。由$(1 - p)^n \le e^{-np}$得$a \le e^{-n p_c}$，所以$p_c \le \ln(1/a)/n \le \ln(2n/\ln 2)/n$。由$\ln(1 - p) \ge -p/(1 - p)$得$a \ge e^{-n p_c / (1 - p_c)}$。所以$n p_c / (1 - p_c) \ge \ln(1/a) \ge L$，由此得$p_c \ge L/(n + L)$。比值界的证明来自$q < 1/n$。
:::

$q$的上界用了@sec:kkc-conjecture的思想：一个不偏向于任何小集合的随机极小元，使每个覆盖都很昂贵。$p_c$的下界就是收集优惠券问题（@prop:coupon-collector），其中各行就是优惠券。同样的证明也给出$p_c(\mathcal{F}_n) \le 2 q(\mathcal{F}_n) \ln(2n/\ln 2)$，因为$q \ge 1/(2n)$。因此对这个上集，$p_c$和$q \ln \ell$同阶。

::: check chk:kkc-expectation
1. 设$\mathcal{F}$是$\{1, 2, 3\}$的子集族，其中每个子集至少包含$2$个点。求$q(\mathcal{F})$和$p_c(\mathcal{F})$。
2. 为什么一个包含空集的覆盖永远不能说明$\mathcal{F}$是$p$-小的？
3. 证明：对$N$个点上的每个非平凡上集，都有$q(\mathcal{F}) \ge 1/(2N)$。
:::
