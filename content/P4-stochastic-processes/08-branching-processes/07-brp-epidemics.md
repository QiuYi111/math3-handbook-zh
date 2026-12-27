---
title: 把传染病看作分支过程
---

一个感染者来到一个城镇。疾病要么很快消失，要么传遍整个城镇。现在我们把分支过程作如下理解：一个个体的后代就是它所传染的人。但城镇是有限的，并且没有人会被感染两次。

::: definition def:brp-reed-frost (Reed-Frost 模型)
设$n \ge 1$和$0 \le p \le 1$。在**里德–弗罗斯特模型**（Reed-Frost model）中，第0代由一名感染者组成，另有$n$名易感者。每个感染者以概率$p$传染每个易感者，各对之间相互独立。新被感染的人成为下一代的感染者，上一代的感染者则获得免疫。当某一代中没有感染者时，疫情结束。最终规模$T$是总共被感染的人数，包括最初的那一个。
:::

::: lean def:brp-reed-frost
:::

若有$i$名感染者，一个易感者被传染的概率为$(1 - p)^i$。程序利用这一点。

::: algorithm alg:brp-reed-frost (流行病的最终规模)

```go file=examples/P4/branching/branching.go region=reedfrost
// ReedFrost simulates an epidemic from one infective and n susceptibles.
// It returns the final size, which counts the first infective.
func ReedFrost(n int, p float64, rng *rand.Rand) int {
    susceptible, infective := n, 1
    for infective > 0 {
        hit := 1 - math.Pow(1-p, float64(infective))
        infective = 0
        for range susceptible {
            if rng.Float64() < hit {
                infective++
            }
        }
        susceptible -= infective
    }
    return n + 1 - susceptible
}
```
:::

::: lean alg:brp-reed-frost
:::

::: definition def:brp-reproduction (基本传染数) {lean="none: this library has only the formula, not the mean number of infected people"}
**基本传染数**$R_0$是当其他所有人都易感时，一名感染者平均传染的人数。在里德–弗罗斯特模型中，$R_0 = np$。
:::

@fig:brp-epidemic展示了10 000次模拟疫情的最终规模，其中$n = 1000$。当$R_0 = 0.8$时，约97%的疫情最多有25例，最大的一次有167例。当$R_0 = 2$时，一场疫情要么不超过25例，要么感染约800人。两者之间没有别的结果。

::: figure fig:brp-epidemic {fig=p4-brp-epidemic width=1.0 panels=2}
10000个模拟疫情在$n = 1000$名易感人群中最终规模的分布情况。每根柱子包含25个规模数据，柱子的高度表示这类疫情所占的比例。（a）对于$R_0 = 0.8$，柱子迅速下降。（b）对于$R_0 = 2$，分为两组：约0.2的疫情规模低于25例，其余疫情则感染人数介于691至862人之间。
:::

## 为何起点是一个分支过程

当$p = R_0/n$时，第一位感染者传染的人数服从规律$\operatorname{Bin}(n, R_0/n)$，它近似于均值为$R_0$的泊松分布（@thm:poisson-limit）。只要感染人数很少，每位后续感染者也同样如此。设$N$为分支过程的总后代数，该过程的后代服从均值为$R_0$的泊松分布，并设$q$为其灭绝概率。

::: theorem thm:brp-epidemic (一场流行病的开始) {lean="none: the coupling of the epidemic with a branching process is long and is not in Lean yet"}
固定 $R_0 > 0$，并令 $p = R_0/n$，其中 $n \ge R_0$。对于 $1 \le k \le n$，
$$ \lvert \mathbb{P}(T > k) - \mathbb{P}(N > k) \rvert \le (R_0 + R_0^2) \, \frac{k^2}{n} . $$
所以如果$k_n \to \infty$且$k_n^2 / n \to 0$，那么$\mathbb{P}(T > k_n) \to 1 - q$。
:::

::: proof
*顺序无关。* 为每一对人抛一枚硬币，出现“接触”的概率为$p$。只要其中一人已感染、另一人易感，这次接触就会传播疾病。最终被感染的人，是通过一系列接触与最初感染者相连的人。因此，我们可以像在@sec:brp-progeny中那样，按列表逐个处理被感染者。每一步从列表中取出一个人，向所有尚未感染的人抛硬币，并把新感染的人加入列表。最终被放入列表的人数是$T$。

一步。假设到目前为止最多有 $k$ 人被感染，因此仍有 $n - a$ 人易感，其中还有 $a \le k - 1$ 人。从名单中取出的一人，根据过去的情况，会传染 $X$ 人，即感染 $X \sim \operatorname{Bin}(n - a, p)$ 人。三个分布的总变差距离接近。变量 $\operatorname{Bin}(n, p)$ 是 $\operatorname{Bin}(n - a, p)$ 和 $a$ 个硬币之和，因此其取值不同的概率至多为 $ap$。对于一个硬币，其与均值为 $p$ 的泊松分布的距离为 $p - p e^{-p} \le p^2$：仅当取值为 1 时更可能。均值为 $np$ 的泊松分布是 $n$ 个此类变量之和的分布，因此它与 $\operatorname{Bin}(n, p)$ 的距离至多为 $n p^2$。总之，
$$ d_{TV}\big( \operatorname{Bin}(n - a, p), \operatorname{Poisson}(R_0) \big) \le (k - 1) p + n p^2 = \frac{(k - 1) R_0 + R_0^2}{n} . $$
若两条分布$\mu$和$\nu$定义在$\{0, 1, 2, \ldots\}$上，距离为$d = d_{TV}(\mu, \nu) > 0$，则存在一个耦合（@def:coupling），使两个变量以至多$d$的概率不同。以概率$\min(\mu(j), \nu(j))$，两个变量都等于$j$。这两个概率之和为$1 - d$。在剩下的概率$d$下，分别按分布$(\mu - \nu)^+/d$和$(\nu - \mu)^+/d$选取两个值。在已知过去的情况下，用这个耦合来确定$X$的分布，并按$\operatorname{Poisson}(R_0)$抽样。第二个变量$\xi$的分布与过去无关，因此$\xi$与之独立，从而$X \ne \xi$的概率至多等于上面的概率。

*所有步骤。* 用这些耦合把疫情和分支过程一起运行，只要 $X = \xi$ 且感染人数不超过 $k$ 人。只要这一条件成立，两个列表就相同。在这段时间内，从列表中取出的人至多 $k$ 人。如果没有任何一步失败，那么两个总数都大于 $k$，或者两个过程以相同的总人数结束，且该人数至多为 $k$。因此，$\{T > k\}$和$\{N > k\}$只有在某一步失败时才不同，其概率至多为
$$ k \cdot \frac{(k - 1) R_0 + R_0^2}{n} \le (R_0 + R_0^2) \frac{k^2}{n} . $$
最后，当$k_n \to \infty$时，$\mathbb{P}(N > k_n) \to \mathbb{P}(N = \infty) = 1 - q$。
:::

该定理可以解释这幅图。如果$R_0 \le 1$，那么$q = 1$，在大城镇中，疫情以高概率保持较小规模。如果$R_0 > 1$，则出现感染人数超过$k_n$的大爆发的概率约为$1 - q$。对于$R_0 = 2$，这个概率是$1 - 0.2032 = 0.7968$。在$n = 1000$的 20 000 次模拟疫情中，有比例$0.794$出现超过100例病例。

::: example ex:brp-city (一座城市中的疫情爆发)
设 $n = 10^6$ 和 $R_0 = 2$。对于 $k = 20$，这个界是 $6 \cdot 400 / 10^6 = 0.0024$。博雷尔定律给出 $\mathbb{P}(N > 20) = 0.7968$，精确到四位小数为 $1 - q$。因此，感染人数超过20人的概率介于 $0.794$ 与 $0.800$ 之间。如果分支过程中的一条谱系累计达到21人，那么它几乎肯定不会终止。因此，分支过程在前20个个体中就作出了决定。到这一步为止，疫情的表现与分支过程不同的概率至多为 $0.0024$。
:::

该定理没有说明疫情爆发的规模，因为当$k$的量级是$\sqrt n$时，耦合就会失效。模拟的疫情平均规模为798，约占全镇的$0.797$。当$R_0 > 1$时，一次疫情中感染人数的比例趋于 $z$ 的正根。
$$ 1 - z = e^{-R_0 z} . $$ {#eq:brp-final-size}
我们不证明这一点。Andersson 和 Britton 讨论了这类极限 [@anderssonbritton2000, 第4章]。对于$s = 1 - z$，方程是$f(s) = s$，所以$z = 1 - q$：在这个模型中，一次疫情中感染的比例等于疫情发生的概率。

::: check chk:brp-epidemics
1. 对于$R_0 = 0.8$和$n = 1000$，定理在$k = 5$处的界是$0.036$。模拟 100 000 次疫情得到$\mathbb{P}(T > 5) = 0.2081$，而博雷尔定律给出$\mathbb{P}(N > 5) = 0.2073$。这与定理一致吗？
2. 三名感染者来到一座大城镇，且$R_0 = 2$。发生大规模爆发的可能性有多大？
3. 为什么$k_n = \sqrt n$对于这个定理来说太大了？
:::
