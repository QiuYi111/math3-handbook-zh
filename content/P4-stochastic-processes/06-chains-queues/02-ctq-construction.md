---
title: 由跳跃和时钟构造的链
---

设$S$为可数集，$Q$是$S$上的Q矩阵（@def:mkv-q-matrix）。于是$q(x, y) \ge 0$是从$x$到$y \ne x$的跳跃速率，且$q(x) = -q(x, x) = \sum_{y \ne x} q(x, y)$有限。我们允许$\sup_x q(x) = \infty$。跳跃链$(Y_n)$的转移矩阵为$\Pi$，且在给定跳跃链的条件下，停留时间$S_1, S_2, \ldots$相互独立，服从$S_n \sim \operatorname{Exp}(q(Y_{n-1}))$（@def:mkv-jump-chain）。跳跃时刻为$J_0 = 0$和$J_n = S_1 + \cdots + S_n$。

满足$q(x) = 0$的状态$x$是吸收态。此时停留时间为$\infty$。跳跃链会不断重复$x$，但这些步骤永远不会被观察到。

## 爆炸时间 {#sec:ctq-explosion-time}

在有限集合上，$J_n \to \infty$。在无限集合上，各段停留时间的总和可以是有限的。

::: definition def:ctq-explosion-time (爆炸时间)
该链的**爆炸时间**是
$$ \zeta = \lim_{n \to \infty} J_n = \sum_{n=1}^{\infty} S_n \in (0, \infty] . $$
如果$\zeta < \infty$，路径就爆炸。若存在某个$x \in S$，使$\mathbb{P}_x(\zeta < \infty) > 0$成立，那么以$Q$为Q矩阵的链是爆炸型的；否则为非爆炸型。
:::

::: lean def:ctq-explosion-time
:::

在$\zeta$发生了无限多次跳跃之后，速率并未说明链应前往何处。我们在此处停止它（@fig:ctq-construction）。

::: definition def:ctq-minimal-chain (最小链)
设$\partial$是$S$之外的一个点。以$Q$为Q矩阵的**最小链**是如下过程
$$ X_t = Y_n \ \text{ for } J_n \le t < J_{n+1}, \qquad X_t = \partial \ \text{ for } t \ge \zeta . $$
它的转移矩阵为$P_t(x, y) = \mathbb{P}_x(X_t = y)$，其中$x, y \in S$、$t \ge 0$。
:::

::: lean def:ctq-minimal-chain
:::

点$\partial$不是一种状态，矩阵$P_t$中也没有提及它。因此，行和可以小于$1$：
$$ \sum_{y \in S} P_t(x, y) = \mathbb{P}_x(\zeta > t) \le 1 . $$ {#eq:ctq-row-sum}
对所有$t$，行和都等于$1$的充要条件是$Q$为非爆炸型。“最小”一词的含义见@thm:ctq-backward。

::: figure fig:ctq-construction {fig=p4-ctq-construction width=1.0}
最小链的一条路径。跳跃链$Y_0, Y_1, \ldots$给出各步的高度，停留时间$S_1, S_2, \ldots$给出各步的长度。实心点属于该路径，因为路径是右连续的。
:::

这个定义就是一个算法。@alg:mkv-gillespie运行一个具有有限矩阵的链。对于可数集合，由一个函数列出从某状态出发的跳跃。函数`visit`可以结束运行，例如在达到较高层次时。爆炸链需要这一机制，因为否则循环永远到不了时间上限。

::: algorithm alg:ctq-gillespie (在可数集上运行一个链)
```go file=examples/P4/queues/queues.go region=gillespie
// Rates lists the states that a chain can jump to from x, and the rate of each jump.
type Rates[S any] func(x S) (to []S, rate []float64)

// Run follows the minimal chain from x. It calls visit with each state, the time of entry and the time of the next
// jump. It stops at the horizon, in a state of rate 0, or when visit returns false.
func Run[S any](rates Rates[S], x S, horizon float64, rng *rand.Rand, visit func(x S, in, out float64) bool) {
    for t := 0.0; t < horizon; {
        to, rate := rates(x)
        q := 0.0
        for _, r := range rate {
            q += r
        }
        out := horizon
        if q > 0 {
            out = min(t+rng.ExpFloat64()/q, horizon)
        }
        if !visit(x, t, out) || out == horizon {
            return
        }
        u := rng.Float64() * q
        i := 0
        for ; i < len(rate)-1 && u >= rate[i]; i++ {
            u -= rate[i]
        }
        t, x = out, to[i]
    }
}
```
:::

::: lean alg:ctq-gillespie
:::

## 马尔可夫性质 {#sec:ctq-markov}

设$\mathcal{F}_t$是由$X_s$（$s \le t$）生成的$\sigma$-代数。

::: lemma lem:ctq-markov (最小链的马尔可夫性质) {lean="none: Mathlib has no continuous-time Markov chains and no Markov property for them"}
设$s \ge 0$和$x \in S$。在给定$\mathcal{F}_s$且$X_s = x$的条件下，过程$(X_{s+t})_{t \ge 0}$是从$x$出发、以Q矩阵$Q$为速率矩阵的最小链。所以$P_{s+t} = P_s P_t$。此外，对于$h \ge 0$和$x, y \in S$，
$$ P_h(x, x) \ge e^{-q(x) h}, \qquad |P_{t+h}(x, y) - P_t(x, y)| \le 1 - e^{-q(x) h} . $$ {#eq:ctq-continuity}
:::

::: proof
设事件$A$在有限次时刻$s$内固定了变量$X_{s_1}, \ldots, X_{s_k}$的取值。此类事件生成$\mathcal{F}_s$，且在交集下封闭。在$B_n = \{J_n \le s < J_{n+1}, Y_n = x\}$上，事件$A$仅依赖于$Y_0, \ldots, Y_n$和$S_1, \ldots, S_n$。给定这些变量，当$J_n \le s$和$Y_n = x$成立时，事件$B_n$表示$S_{n+1} > s - J_n$。持有时间$S_{n+1}$服从分布$\operatorname{Exp}(q(x))$。由无记忆性（@thm:exponential-memoryless），剩余部分$S_{n+1} - (s - J_n)$在$B_n$上再次服从分布$\operatorname{Exp}(q(x))$。若$q(x) = 0$成立，则二者均为$\infty$。后续的跳跃与持有时间与$S_{n+1}$无关，且遵循来自$Y_n = x$的构造规则。因此在$A \cap B_n$上，过程在$s$之后是一个从$x$出发的最小链。对$n$求和。

取$A$为整个空间且$X_0 = x$时，这给出$P_{s+t}(x, y) = \sum_z P_s(x, z) P_t(z, y)$。@eq:ctq-continuity中的第一个不等式成立，因为满足$S_1 > h$的链在时刻$h$仍处于状态$x$。对于第二个，写出
$$ P_{t+h}(x, y) - P_t(x, y) = \big(P_h(x, x) - 1\big) P_t(x, y) + \sum_{z \ne x} P_h(x, z) P_t(z, y) . $$
第一项在$[-(1 - P_h(x, x)), 0]$，第二项在$[0, 1 - P_h(x, x)]$。
:::

对于每一对$x, y$，函数$t \mapsto P_t(x, y)$是连续的，且$P_t(x, x) > 0$对所有$t$成立。我们还需要在随机时刻重启。设$H$为跳跃时刻$J_N$，其中$N$是序列$(Y_n, S_n)$中各对的停时。这些对构成一个离散时间的马尔可夫链。根据离散时间下的强马尔可夫性质（@thm:mkv-strong-markov），在$\{H < \infty\}$上，过程在$H$之后的演化，在给定$X_H$的条件下，是一个从$X_H$出发的最小链，且与过去到$H$的演化相互独立。

::: example ex:ctq-first-rates (需要记住的两条链)
在$\{1, 2, 3, \ldots\}$上的纯生链只从$n$跳到$n + 1$，速率是$b_n > 0$。当$b_n = n$时，它是速率为$1$的**Yule过程**，记为$(N_t)$：$n$个个体中的每一个都以速率$1$独立地一分为二。第二条链有$b_n = n^2$。两种情况下都有$Y_n = Y_0 + n$，所有随机性都来自时钟。
:::

::: check chk:ctq-construction
1. 状态$x$具有$q(x) = 0$。求$P_t(x, y)$对所有$y$和$t$的值。
2. 如果$Q$从$x$出发会爆炸，那么$P_t$的第$x$行在$t$取哪些值时，其和可以小于$1$？
3. 一条链满足$q(x) = 2$。在长度$0.1$的时间内，$P_t(x, y)$的最大可能变化是多少？
:::
