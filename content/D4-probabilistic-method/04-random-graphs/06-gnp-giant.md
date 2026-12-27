---
title: 巨型连通分量
---

在$p = c/n$与$c > 1$的情形下，一个连通分量拥有固定比例的顶点，其余连通分量都很小。考察顶点$v$所在的连通分量：它的邻点数近似服从均值为$c$的泊松分布，每个邻点又有近似服从泊松($c$)个新邻点。在只找到少量顶点时，这近似于一个分支过程。它以灭绝概率$q$灭亡，此时该连通分量很小；否则它会持续增长，直到遇到图的其余部分。

## 比例 β(c)

::: lemma lem:gnp-beta (巨无霸连通分量的方程) {lean="none: branching processes are not in Mathlib"}
设 $c > 1$。方程 $1 - \beta = e^{-c\beta}$在 $(0, 1)$内有且仅有一个根 $\beta = \beta(c)$。数 $q = 1 - \beta$是具有均值为 $c$的泊松子代分布的分支过程的灭绝概率，且 $c q < 1$。
:::

::: proof
设$f(x) = 1 - x - e^{-cx}$。则$f(0) = 0$，$f'(0) = c - 1 > 0$，$f(1) = -e^{-c} < 0$，且$f'' < 0$，因此$f$是凹函数。一个凹函数若$f(0) = 0$，在0处上升且在1处为负，则在$(0, 1)$中恰有一个零点。子代分布的生成函数是$G(s) = e^{c(s - 1)}$。由@thm:extinction-probability，灭绝概率是方程$s = G(s)$在$[0, 1]$中的最小根；由于均值$c$大于1，所以它小于1。令$s = 1 - x$，方程$s = G(s)$化为$f(x) = 0$，它在$[0, 1)$中的根是$0$和$\beta$。所以$q = 1 - \beta$。最后，由凹性$f'(\beta) < 0$，又$f'(\beta) = -1 + c e^{-c\beta} = -1 + cq$，所以$cq < 1$。
:::


::: algorithm alg:gnp-giant-fraction (巨型分数的固定点迭代法)
1. 如果$c \le 1$，返回0
2. 从$\beta_0 = 1$开始，令$\beta_{j + 1} = 1 - e^{-c \beta_j}$
3. 当两步的差值小于 $10^{-13}$ 时停止，并返回最后的值
:::

```go file=examples/D4/gnp/gnp.go region=giant
b := 1.0
for {
    next := 1 - math.Exp(-c*b)
    if b-next < 1e-13 {
        return next
    }
    b = next
}
```

映射$h(x) = 1 - e^{-cx}$递增，且$h(x) < x$在$x > \beta$时成立，因为此时$f < 0$。所以数列递减到$\beta$；又因$h'(\beta) = cq < 1$，每步误差约缩小为$cq$倍。程序给出$\beta(1.5) = 0.5828$、$\beta(2) = 0.7968$和$\beta(3) = 0.9405$。

## 探索过程

可以逐个顶点找出顶点$v$所在的连通分量。每个顶点都会被探索，处于活跃或中性状态。开始时$v$是活跃的，其他顶点都是中性的。

1. 取一个活跃顶点$u$，例如最先变为活跃的那个。
2. 揭示从$u$到各中性顶点的顶点对。这些边另一端的中性顶点变为活跃。
3. 将$u$标记为已探索。当没有活跃顶点时停止。

每一步探索一个顶点。设$\xi_t$为第$t$步时变为活跃的顶点数，$A_t$为经过$t$步后的活跃顶点数。则
$$ A_0 = 1 , \qquad A_t = A_{t - 1} - 1 + \xi_t . $$ {#eq:gnp-walk}
过程在第一次出现$t$满足$A_t = 0$时停止；此时$t$就是$\lvert C(v) \rvert$，即$v$所在连通分量的顶点数。第$t$步揭示的顶点对此前从未揭示过，所以在给定过去信息的条件下，$\xi_t$服从二项分布，试验次数为当前中性顶点数，成功概率为$p$。到第$t$步为止，已找到$1 + \xi_1 + \dots + \xi_t$个顶点，因此第$t$步时有$n - 1 - (\xi_1 + \dots + \xi_{t-1})$个中性顶点。

所以$A_t$是一个步长为$\xi_t - 1$的随机游走，其试验次数缓慢减少。在只找到少量顶点时，它近似于子代分布为$\operatorname{Bin}(n, c/n)$的分支过程的游走。当$c > 1$时，游走一开始就有漂移$c - 1$，它要么很快灭亡，要么一路上升。它只有在中性顶点快用完时，约经过$\beta n$步才回到0，如@fig:gnp-exploration所示。

::: figure fig:gnp-exploration {fig=d4-gnp-exploration width=1}
(a) 小图经过四步的探索：已探索的顶点填实，活跃顶点空心，中性顶点较小。已揭示的边为实线。(b) 取种子2026、在$G(400, 2/400)$中的游走$A_t$，每次到达0就从新顶点重新开始。短暂的游程是小连通分量。顶点0是孤立的，接下来的游程有296步，就是巨无霸的大小，对照$\beta(2) \cdot 400 \approx 319$。
:::

## 定理

我们需要二项分布计数的两个尾部。这两个尾部都来自切尔诺夫界。

::: lemma lem:gnp-lower-tail (二项分布的尾部) {lean="none: Chernoff bounds for the binomial law are not in Mathlib in this form"}
设$X$服从二项分布，试验次数为$N$，成功概率为$r$；设$\mu = N r$，且$0 < \delta < 1$。则
$$ \mathbb{P}\big( X \le (1 - \delta) \mu \big) \le e^{-\delta^2 \mu / 2} , \qquad \mathbb{P}(X \ge 2\mu) \le (e/4)^{\mu} . $$
:::

::: proof
将@thm:chernoff-bound用于$-X$和数$-(1 - \delta)\mu$。当$s \ge 0$时，
$$ \mathbb{P}\big( X \le (1 - \delta)\mu \big) \le e^{s(1 - \delta)\mu} \, \mathbb{E}[e^{-sX}] = e^{s(1 - \delta)\mu} (1 - r + r e^{-s})^N \le e^{s(1 - \delta)\mu} e^{\mu(e^{-s} - 1)} , $$
由$1 + x \le e^x$。取$e^{-s} = 1 - \delta$。指数成为$-\mu \big( \delta + (1 - \delta) \ln(1 - \delta) \big)$。函数$g(\delta) = \delta + (1 - \delta)\ln(1 - \delta)$满足$g(0) = 0$和$g'(\delta) = -\ln(1 - \delta) \ge \delta$，所以$g(\delta) \ge \delta^2 / 2$。对于上尾，利用@thm:chernoff-bound并取$s = \ln 2$，对$\mathbb{E}[e^{sX}]$用同样的界，得到$\mathbb{P}(X \ge 2\mu) \le e^{-2\mu \ln 2} e^{\mu(2 - 1)} = (e/4)^\mu$。
:::

::: theorem thm:gnp-giant (巨型连通分量) {lean="none: the giant component theorem is a long proof"}
设$c > 1$，$p = c/n$，并设$\beta = \beta(c)$是方程$1 - \beta = e^{-c\beta}$在$(0, 1)$中的根。存在常数$K = K(c)$，使得对任意$\varepsilon > 0$，以高概率$G(n, p)$有一个连通分量含有的顶点数在$(\beta - \varepsilon) n$与$(\beta + \varepsilon) n$之间，其余每个连通分量的顶点数都不超过$K \ln n$。
:::

这个连通分量就是**巨无霸连通分量**。证明分三步。令$\delta = (c - 1)/(4c)$，$K = 16/(\delta^2 c)$，$k_- = K \ln n$，$k_+ = n^{2/3}$。

第一步说明，一个持续$k_-$步的探索会增长到$k_+$。我们考虑同时要避开至多$3c k_+$个顶点的集合$D$的探索。这样的探索把$D$中的顶点既不当作中性也不当作活跃，一旦出现指向$D$的边就停止。

::: lemma lem:gnp-exploration (持续存活的探索会不断增长) {lean="none: the exploration process is not modeled"}
设$D$是至多含$3c k_+$个顶点的随机集合，满足：给定$D$后，两端都不在$D$中的顶点对仍是独立边，概率为$p$；并设$v \notin D$。从$v$出发，在$G(n, p)$中避开$D$进行探索。当$n$足够大，且对每个$t$都有$k_- \le t \le k_+$时，探索持续$t$步且之后活跃顶点少于$(c - 1)t/2$的概率不超过$n^{-4}$。
:::

::: proof
在这一事件$\xi_1 + \dots + \xi_t = A_t - 1 + t < (c + 1)t/2$发生时，发现的顶点少于$c k_+$个。因此，在每一步中，中性顶点的数量至少为$n' = n - \lceil 5c k_+ \rceil$。在第$i$步，让$\eta_i$统计从已探索的顶点到前$n'$个中性顶点（按固定顺序）的边数，用新的独立硬币代替缺失的顶点。$\eta_i$使用互不相交的配对集合，因此它们与分布$\operatorname{Bin}(n', p)$相互独立，并在事件$\xi_i \ge \eta_i$下对$i \le t$成立。因此概率至多为$\mathbb{P}(X < (c + 1)t/2)$，其中$X = \eta_1 + \dots + \eta_t$是均值为$\mu = t n' c / n = ct(1 - o(1))$的二项分布。由于$(1 - \delta) c = (3c + 1)/4 > (c + 1)/2$，当$n$足够大时，有$(c + 1)t/2 \le (1 - \delta)\mu$，而@lem:gnp-lower-tail给出了界$e^{-\delta^2 \mu / 2} \le e^{-\delta^2 c t / 4} \le n^{-\delta^2 c K / 4} = n^{-4}$。
:::

::: proof
@thm:gnp-giant的证明。

第一步，不存在中等大小的分量。对全部$n$个顶点和全部$t$中$k_- \le t \le k_+$的取值，将@lem:gnp-exploration用于空集$D$。以至少$1 - n^{-2}$的概率，在这个范围内持续$t$步的每次探索都在结束时至少有$(c - 1)t/2 > 0$个活跃顶点。若某个连通分量有$s$个顶点且$k_- \le s \le k_+$，则会给出持续到$A_s = 0$的探索。所以以高概率，每个连通分量的顶点数少于$k_-$或多于$k_+$，且每次持续$k_+$步的探索在该时刻至少有$(c - 1)k_+/2$个活跃顶点。

第二步，小部分。设$S$是满足$\lvert C(v) \rvert < k_-$的顶点$v$的个数。我们证明$\mathbb{P}(\lvert C(v) \rvert < k_-) \to q = 1 - \beta$。在已找到的顶点少于$k_-$个时，每个$\xi_t$都介于分布$\operatorname{Bin}(n - k_-, p)$与$\operatorname{Bin}(n, p)$之间，可用@lem:gnp-exploration证明中的方式耦合。所以只要它们不超过$k_-$，$\lvert C(v) \rvert$就介于这两种子代分布的总规模$T'$与$T''$之间：
$$ \mathbb{P}(T'' < k_-) \le \mathbb{P}(\lvert C(v) \rvert < k_-) \le \mathbb{P}(T' < k_-) \le \mathbb{P}(T' < \infty) . $$
右边是$\operatorname{Bin}(n - k_-, c/n)$的灭绝概率，它趋于$q$。事实上，生成函数$(1 - c(1 - s)/n)^{n - k_-}$在$[0, 1]$上一致收敛到$e^{-c(1 - s)}$，且极限的根$q$是单根，因为该处斜率$cq$小于1。同理$\mathbb{P}(T'' < \infty) \to q$。最后，事件$T'' = t$需要$t$个独立的$\operatorname{Bin}(n, p)$变量之和等于$t - 1$。由@lem:gnp-lower-tail取$1 - \delta' = 1/c$，其概率不超过$e^{-\delta'^2 c t/2}$，所以$\mathbb{P}(k_- \le T'' < \infty) \to 0$。因此$\mathbb{E} S = (q + o(1)) n$。

为求方差，把$\mathbb{E}[S^2]$写成所有顶点对$(v, w)$上$\mathbb{P}(\lvert C(v) \rvert < k_-, \lvert C(w) \rvert < k_-)$之和。满足$w \in C(v)$的顶点对至多贡献$n k_-$。若$C(v)$是$j < k_-$个顶点的集合$J$且$w \notin J$，则只揭示了与$J$相交的顶点对，而$[n] \setminus J$上的图是$G(n - j, p)$。上述界对它以$\operatorname{Bin}(n - 2k_-, p)$代替$\operatorname{Bin}(n - k_-, p)$仍成立，其灭绝概率也趋于$q$，所以$\mathbb{P}(\lvert C(w) \rvert < k_- \mid C(v) = J) = q + o(1)$对所有$J$一致成立。因此$\mathbb{E}[S^2] \le n k_- + (q + o(1))^2 n^2$，且$\operatorname{Var} S = o(n^2)$。由切比雪夫不等式，以高概率$S = (q + o(1)) n$。

第三步，一个巨大结构。设$v, w$为两个顶点。从$v$出发进行探索，共运行$k_+$步，设$D_v$为找到的顶点，$A_v$为活跃的顶点。该过程仅揭示具有已探索终点的配对，而该终点位于$D_v$。除$v$外，找到的顶点数量至多服从参数为$n k_+$次试验、期望值为$c k_+$的二项分布。由@lem:gnp-lower-tail$\lvert D_v \rvert \le 3c k_+$可知，除概率至多为$(e/4)^{c k_+}$的事件外均成立。接着从$w$出发，再运行$k_+$步，避开$D_v$。假设$C(v)$和$C(w)$均包含超过$k_+$个顶点且彼此不同。则第二次运行不会遇到$D_v$，且两次运行均持续$k_+$步。由步骤1及@lem:gnp-exploration可知，除概率至多为$2n^{-4} + (e/4)^{c k_+}$的事件外，每次运行结束时至少有$(c - 1)k_+/2$个活跃顶点。$A_v$与$A_w$之间的配对尚未被揭示，因为两端均未被探索。这些配对均不是边，其概率至多为
$$ (1 - p)^{(c - 1)^2 k_+^2 / 4} \le \exp\Big( -\frac{c (c - 1)^2}{4} \, n^{1/3} \Big) . $$
对$n^2$个$(v, w)$的并集表明，以概率接近1，所有在规模超过$k_+$的组件中的顶点都位于同一个组件中。

综合来看，以概率接近1，顶点数少于$k_-$的各个连通分量之外的顶点构成一个含$n - S = (\beta + o(1)) n$个顶点的连通分量，而其余每个连通分量的顶点数都少于$k_- = K \ln n$。
:::

@fig:gnp-giant将@thm:gnp-giant与样本进行比较。

::: figure fig:gnp-giant {fig=d4-gnp-giant width=1}
$G(n, c/n)$的最大连通分支中顶点所占比例随$c$的变化，对应$n = 1000$和$n = 10\,000$，在每个$c$处取一个样本，种子为2026，曲线$\beta(c)$用墨色绘制。在$c = 1$以下，该比例接近0；在其以上，样本遵循$\beta(c)$，且$n$越大越接近。
:::

步骤3的另一个证明用到“随机撒播”：把$G(n, p)$看作$G(n, p_1)$与一个独立的$G(n, p_2)$的并集，其中$p_2$很小。$G(n, p_2)$中多出的少量边会连接$G(n, p_1)$中任意两个大的连通分量。@exr:gnp-sprinkling对此做了详细推导。

::: remark rem:gnp-critical (接近 c = 1)
在$c = 1$处，两个定理都不适用。此时最大连通分量有$n^{2/3}$个顶点。Erdős和Rényi把$c = 1$处的这一变化称为“双重跃迁”，因为最大连通分量从$\ln n$量级，经$n^{2/3}$，增长到$n$量级[@erdosrenyi1960]。D18《随机图》讨论了窗口$p = (1 + \lambda n^{-1/3})/n$。
:::

::: check chk:gnp-giant
1. 从$\beta_0 = 1$开始，对$c = 2$运行@alg:gnp-giant-fraction的三步。
2. 为什么@lem:gnp-beta需要$c > 1$？当$c = 1/2$时，$1 - \beta = e^{-c\beta}$在$[0, 1]$中的根是什么？
3. 在$G(10^6, 3/10^6)$中，有多少个顶点位于巨型连通分量之外？其中有多少个是孤立顶点？
:::
