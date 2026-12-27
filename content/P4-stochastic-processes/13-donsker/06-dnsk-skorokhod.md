---
title: 布朗路径内部的一条游走
---

依分布收敛并不能说明单个随机游走的情况。对于几乎必然成立的命题，我们希望把随机游走和布朗运动放在同一个概率空间中，并让它们彼此接近。因此我们问：是否存在一个随机时间$\tau$，使得$B_\tau$服从给定的步长$\xi$的分布？

## 一步

在没有附加条件时，答案很简单。先画出$\xi$，它独立于$B$，然后等待$B$达到水平$\xi$。但由@prop:ctm-first-passage可知，若$\xi \ne 0$，这个时间的期望是无穷大，对随机游走没有用处。我们希望得到一个期望为$\mathbb{E}[\xi^2]$的时间。

若$\xi$只取两个值$u < 0 < v$，均值为$0$，则从$(u, v)$中退出的时间就解决了问题。由@prop:brown-exit可得
$$ \mathbb{P}(B_\tau = u) = \frac{v}{v - u} , \qquad \mathbb{P}(B_\tau = v) = \frac{-u}{v - u} , \qquad \mathbb{E}[\tau] = -uv . $$ {#eq:dnsk-two-levels}
对于一般的分布，我们随机选取两个水平。

::: theorem thm:dnsk-skorokhod-embedding (Skorokhod 嵌入) {lean="none: the proof rests on optional stopping and the strong Markov property for Brownian motion, which are not in Lean yet"}
设$\mu$是$\mathbb{R}$上的一个概率分布，均值为$0$，方差为$\sigma^2 \in (0, \infty)$。

1. 存在一对随机变量$(U, V)$满足$U < 0 < V$或$U = V = 0$，使得以下结论成立。设$B$为与$(U, V)$独立的布朗运动，并设$\tau = \inf\{t \ge 0 : B_t \notin (U, V)\}$。那么$B_\tau$服从分布$\mu$，且$\mathbb{E}[\tau] = \sigma^2$。
2. 在某个概率空间上，存在布朗运动$B$和几乎必然有限的随机时间$0 = \tau_0 \le \tau_1 \le \tau_2 \le \cdots$，它们具有以下性质。对$k \ge 1$，数对$(\tau_k - \tau_{k-1}, \, B_{\tau_k} - B_{\tau_{k-1}})$是独立同分布的，第一个分量的均值为$\sigma^2$，第二个分量服从分布$\mu$。

$\tau$的构造称为把$\mu$嵌入布朗运动的**Skorokhod 嵌入**。
:::

::: proof
1. 设$c = \int v^+ \, \mu(dv)$。由于$\mu$的均值为$0$，也有$c = \int u^- \, \mu(du)$，并且由$\sigma^2 > 0$可得$c > 0$。令$(U, V)$以概率$\mu(\{0\})$取$(0, 0)$，在$\{u < 0 < v\}$上具有该分布
$$ \pi(du, dv) = \frac{v - u}{c} \, \mu(du) \, \mu(dv) . $$ {#eq:dnsk-pair-law}
这个集合上的总质量为$\frac1c \big(c \, \mu(-\infty, 0) + c \, \mu(0, \infty)\big) = 1 - \mu(\{0\})$，所以这是一个概率分布。若$U = V = 0$，则$\tau = 0$。否则，对给定的水平使用@eq:dnsk-two-levels。对博雷尔函数$f \ge 0$，因子$v - u$会约去，于是
$$ \mathbb{E}[f(B_\tau)] = f(0) \mu(\{0\}) + \frac1c \int_{u < 0} \int_{v > 0} \big(v f(u) - u f(v)\big) \, \mu(dv) \, \mu(du) = \int f \, d\mu . $$
同样地
$$ \mathbb{E}[\tau] = \frac1c \int_{u < 0} \int_{v > 0} (v - u)(-uv) \, \mu(dv) \, \mu(du) = \int_{v > 0} v^2 \, \mu(dv) + \int_{u < 0} u^2 \, \mu(du) = \sigma^2 . $$
2. 取独立同分布的数对$(U_k, V_k)$，它们服从第1部分给出的分布；再取与所有这些数对独立的布朗运动$B$。设
$$ \tau_k = \inf\{t \ge \tau_{k-1} : B_t - B_{\tau_{k-1}} \notin (U_k, V_k)\} . $$
先设这些水平为固定的数$u_k, v_k$。我们用归纳法证明：$\tau_k$是关于$(\mathcal{F}_{t+})$的几乎必然有限的停时。假设对$\tau_{k-1}$成立。若$u_k = v_k = 0$，则$\tau_k = \tau_{k-1}$。若不然，过程$Y_t = B_t - B_{\tau_{k-1} \wedge t}$连续且关于$(\mathcal{F}_{t+})$适应，并且在$\tau_{k-1}$之前一直为$0$。因此$\tau_k$是$Y$首次进入闭集$\mathbb{R} \setminus (u_k, v_k)$的时刻，于是@prop:ctm-hitting-times的第1部分适用。由强马尔可夫性质（@thm:ctm-strong-markov），$B_{\tau_{k-1} + t} - B_{\tau_{k-1}}$是与$\mathcal{F}_{\tau_{k-1}+}$独立的布朗运动。第$k$个数对就是它从$(u_k, v_k)$的退出时间和退出点。所以$\tau_k$几乎必然有限，并且这个数对与之前的数对独立，而之前的数对是$\mathcal{F}_{\tau_{k-1}+}$-可测的。

   因此，对固定水平，这些数对相互独立，第$k$个数对服从$Q_{u_k, v_k}$，即$B$从$(u_k, v_k)$的退出时间与退出点的联合分布。这些水平与$B$独立，并且彼此独立同分布，所以由 Fubini 定理
$$ \mathbb{P}(\text{pair } j \text{ is in } A_j \text{ for } j \le k) = \prod_{j=1}^k \mathbb{E}\big[Q_{U_j, V_j}(A_j)\big] . $$
所以这些数对是独立同分布的，每个数对的分布与第1部分中的$(\tau, B_\tau)$相同。
:::

数值$S_k = B_{\tau_k}$构成一条游走，其步长服从分布$\mu$（@fig:dnsk-embedding）。时间$\tau$不是路径$B$的函数，因为还额外抽取了水平。还有其他只使用路径的构造方法[@morters2010]。

::: example ex:dnsk-three-values (取三个值的分布)
设$\mu$取值$-1, 0, 2$，概率分别为$0.4, 0.4, 0.2$。均值为$0$，方差为$0.4 + 0.8 = 1.2$。这里$c = 0.4$。这个数对以概率$0.4$取$(0, 0)$，以概率$\frac{3}{0.4} \cdot 0.4 \cdot 0.2 = 0.6$取$(-1, 2)$。从$(-1, 2)$退出时，以概率$\frac23$在$-1$退出，平均耗时为$2$。因此$\mathbb{P}(B_\tau = -1) = 0.6 \cdot \frac23 = 0.4$，$\mathbb{E}[\tau] = 0.6 \cdot 2 = 1.2$（@fig:dnsk-skorokhod）。
:::

::: figure fig:dnsk-skorokhod {fig=p4-dnsk-skorokhod width=1.0 panels=2}
随机水平的 Skorokhod 嵌入，由 numpy 种子$4$模拟。(a) @ex:dnsk-three-values的分布，水平为$-1$和$2$：三条路径直至各自的退出时间。(b) $[-1, 1]$上的均匀分布：三条路径，每条路径各有自己的一对水平，水平用路径的颜色画出。
:::

::: algorithm alg:dnsk-embed (嵌入取有限多个值的分布) {lean="none: this library has only one identity of the weights, not the embedding"}
`Pair`按@eq:dnsk-pair-law抽取水平。`Embed`沿路径走到退出为止，判断是否在两个网格时刻之间穿过，的方法来自@alg:ctm-exit。

```go file=examples/P4/donsker/donsker.go region=embed
// Pair draws the two levels for the law with the values x and the
// probabilities p, which must have the mean 0. It returns 0, 0 with the
// probability of the value 0.
func Pair(rng *rand.Rand, x, p []float64) (u, v float64) {
    c := 0.0
    for i := range x {
        c += p[i] * max(x[i], 0)
    }
    r := rng.Float64()
    for i := range x {
        for j := range x {
            if x[i] < 0 && x[j] > 0 {
                if r -= p[i] * p[j] * (x[j] - x[i]) / c; r < 0 {
                    return x[i], x[j]
                }
            }
        }
    }
    return 0, 0
}

// Embed runs a Brownian path from 0 in steps of length h until it reaches u
// or v. It returns the end of the last step and the level.
func Embed(rng *rand.Rand, u, v, h float64) (t, level float64) {
    if u == 0 {
        return 0, 0
    }
    for a := 0.0; ; {
        b := a + math.Sqrt(h)*rng.NormFloat64()
        t += h
        if b >= v || b > u && crosses(rng, v-a, v-b, h) {
            return t, v
        }
        if b <= u || crosses(rng, a-u, b-u, h) {
            return t, u
        }
        a = b
    }
}
```
:::

在$20000$次运行中，时间步长为$0.01$，种子为$3$，数值$-1, 0, 2$出现的比例分别为 0.4013、0.4009 和 0.1977，$\tau$的均值为 1.199。程序给出的时间步为$\tau$，略微偏晚。

## 嵌入的游走接近路径

::: proposition prop:dnsk-donsker-embedding (用嵌入证明 Donsker 定理) {lean="none: the proof rests on the Skorokhod embedding, which is not in Lean yet"}
设$\sigma^2 = 1$，并设$B$和$\tau_k$如@thm:dnsk-skorokhod-embedding的第2部分所述。设$\widetilde{W}_n$为$S_k = B_{\tau_k}$的缩放游走，并设$B^{(n)}_t = B_{nt} / \sqrt n$。则每个$B^{(n)}$都是布朗运动，并且
$$ \max_{0 \le t \le 1} \lvert \widetilde{W}_n(t) - B^{(n)}_t \rvert \to 0 \qquad \text{in probability.} $$
:::

::: proof
第一个结论是尺度变换规则（@thm:brown-invariance）。时间$\tau_k$是$k$个独立同分布变量之和，其均值为$1$。由强大数定律（@prop:slaw-iid-truncation），$\frac{\tau_k}{k} \to 1$几乎必然成立，所以
$$ \frac1n \max_{k \le n} \lvert \tau_k - k \rvert \to 0 \qquad \text{almost surely.} $$ {#eq:dnsk-times}
设$0 < \delta \le \frac12$且$n \ge \frac1\delta$，并假设@eq:dnsk-times中的最大值不超过$\delta n$。设$\frac{k-1}{n} \le t \le \frac kn$。在区间两端之间取值$\widetilde{W}_n(t)$，两端点的值分别为$B^{(n)}$，对应时间$\frac{\tau_{k-1}}{n}$和$\frac{\tau_k}{n}$。这两个时间都在$[0, 2]$中，它们到$t$的距离不超过$\delta + \frac1n \le 2 \delta$。因此$\lvert \widetilde{W}_n(t) - B^{(n)}_t \rvert$不超过$B^{(n)}$在$[0, 2]$上以$2 \delta$为模的连续模。这个连续模的分布对所有$n$都相同。因此
$$ \limsup_{n \to \infty} \mathbb{P}\big(\lVert \widetilde{W}_n - B^{(n)} \rVert_\infty > \varepsilon\big) \le \mathbb{P}\big(\max\{\lvert B_s - B_t \rvert : s, t \le 2, \ \lvert s - t \rvert \le 2 \delta\} > \varepsilon\big) , $$
当$\delta \to 0$时，右边趋于$0$，因为路径是连续的。
:::

这是@thm:dnsk-donsker的第二个证明。所有$B^{(n)}$都服从$B$的分布，所以由@lem:dnsk-close得$\widetilde{W}_n \Rightarrow B$。$\widetilde{W}_n$的分布对嵌入游走和任何步长服从$\mu$的游走都相同。该证明没有使用中心极限定理，因此它又证明了该定理。作为替代，它使用了时间$\tau_k$的强大数定律。

::: figure fig:dnsk-embedding {fig=p4-dnsk-embedding width=1.0}
一条步长为$\pm 1$的游走，位于由 numpy 种子$12$模拟出的一条布朗路径内部。每个点对应$k \le 24$时的$(\tau_k, B_{\tau_k})$：路径自上一个点以来移动了$1$。虚线是第$k$个点位于时间$k$时的游走。
:::

::: pitfall pit:dnsk-embedding (哪条游走接近路径？)
该命题并没有说某条给定的游走接近某个给定的布朗运动。它在同一个空间上构造了一对新对象，使游走具有正确的分布。对给定的游走，只能得出关于其分布的结论。这包括任何由该游走描述的事件的概率，也包括“极限存在”。
:::

::: check chk:dnsk-skorokhod
1. 求$(U, V)$在取值$-1$和$3$、均值为$0$的分布下的分布。
2. 设$\mu$以概率$\frac14, \frac12, \frac14$取值$-1, 0, 1$。$\mathbb{E}[\tau]$是多少？如何不借助定理就能看出它？
3. 为什么这条游走需要条件$\mathbb{E}[\tau] < \infty$？
:::
