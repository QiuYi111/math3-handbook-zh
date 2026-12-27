---
title: 逐步变换安全博弈
---

挑战者应当发送$q$个互不相同的$\lambda$比特随机字，但它很偷懒，只是独立地抽取这些字。敌手能察觉吗？只有某个字第二次出现时才会察觉。在那之前，两个挑战者的做法相同。下面的引理把这一说法变成一个界。

::: lemma lem:secd-difference (差异引理)
设$A$、$B$和$F$是同一概率空间中的事件，且$A \setminus F = B \setminus F$。那么$\lvert \Pr[A] - \Pr[B] \rvert \le \Pr[F]$。
:::

证明见@exr:secd-difference。使用时，$A$和$B$分别是$\mathcal{A}$在两个博弈中输出 1 的事件。两个博弈使用相同的随机选择，只要坏事件$F$不发生，两者的行为就相同。

::: example ex:secd-repeats (不同的字与独立的字)
在博弈 0 中，挑战者抽取$q$个独立的$\lambda$比特均匀随机字。在博弈 1 中也是同样抽取，但某个字与之前抽到的字重复时，就重新抽取，直到抽到新字。设$F$为前几次抽取中出现重复的事件。在$F$之外，两个博弈发送相同的字。对一次抽取得到的两个字，重复的概率为$2^{-\lambda}$，共有$q(q - 1)/2$对抽取。由并集界和@lem:secd-difference可得，对每个敌手，
$$ \lvert \Pr[A] - \Pr[B] \rvert \le \Pr[F] \le \frac{q(q - 1)}{2^{\lambda + 1}} . $$ {#eq:secd-repeats}
取$\lambda = 128$和$q = 2^{32}$时，该界约为$2^{-65}$。
:::

用博弈证明，就是列出一串博弈$\mathsf{G}_0, \ldots, \mathsf{G}_r$。第一个是定义中的博弈；到最后一个博弈时，优势可以直接读出，通常为 0。每一步属于以下三种之一：把同一个分布写成另一种形式；只在坏事件$F$内部改动，代价至多为$\Pr[F]$；或用一个不可区分的分布替换另一个分布，代价是某个区分器的优势。各步的代价用三角不等式相加。

本节的第二种方法把一个弱敌手变强。有一个回答“是”或“否”的算法，它以概率$0.6$答对。多次询问它，取多数答案。

::: theorem thm:secd-amplify (用多数投票放大)
设$x$是一个固定输入，正确答案为$a \in \{0, 1\}$。设$\mathcal{D}$是一个概率算法，满足$\Pr[\mathcal{D}(x) = a] \ge \frac12 + \varepsilon$，其中$0 < \varepsilon \le \frac12$。用独立的随机选择运行$\mathcal{D}(x)$共$n$次。那么，至多一半次运行返回$a$的概率至多为
$$ e^{-2\varepsilon^2 n} . $$ {#eq:secd-amplify}
取$0 < \delta < 1$和$n \ge \log(1/\delta) / (2\varepsilon^2)$时，这至多为$\delta$。
:::

::: proof
第$i$次运行出错时令$Z_i = 1$，正确时令$Z_i = 0$。这些$Z_i$相互独立，取值于$[0, 1]$，它们的和$S$的均值为$\mathbb{E}[S] \le n(\frac12 - \varepsilon)$。如果至多一半次运行正确，那么$S \ge n/2$，从而$S - \mathbb{E}[S] \ge \varepsilon n$。由 Hoeffding 不等式（@thm:hoeffding），这一概率至多为$e^{-2(\varepsilon n)^2/n} = e^{-2\varepsilon^2 n}$。最后一个论断由解$n$得到$e^{-2\varepsilon^2 n} \le \delta$。
:::

::: algorithm alg:secd-majority (多数投票)
1. 输入：一个返回比特的算法$\mathcal{D}$、输入$x$、数$\varepsilon > 0$，以及误差界$\delta$
2. $n := \lceil \log(1/\delta)/(2\varepsilon^2) \rceil$和$s := 0$
3. 重复$n$次：
4. $\quad$用新的随机选择，把$\mathcal{D}(x)$加到$s$上
5. 若$2s > n$，返回 1；否则返回 0
:::

```go file=examples/C9/games/games.go region=majority
// Majority runs a guess n times and returns the answer of more than
// half of the runs, or 0 when there is a tie.
func Majority(guess func() int, n int) int {
    ones := 0
    for i := 0; i < n; i++ {
        ones += guess()
    }
    if 2*ones > n {
        return 1
    }
    return 0
}

// Runs returns the number of runs that Hoeffding's bound needs for an
// error of at most 2^-bits, when a guess is right with 1/2 + eps.
func Runs(eps float64, bits int) int {
    return int(math.Ceil(float64(bits) * math.Ln2 / (2 * eps * eps)))
}
```

::: example ex:secd-majority (需要运行多少次)
令$\varepsilon = 0.1$，$\delta = 2^{-40}$。则$n \ge 40 \log 2 / 0.02 = 1386.3$，所以运行 1387 次就够了。此时，界@eq:secd-amplify为$8.97 \cdot 10^{-13}$，而$2^{-40} = 9.09 \cdot 10^{-13}$。运行 1387 次时的准确误差为$2.6 \cdot 10^{-14}$，而 1217 是够用的最少运行次数。@fig:secd-majority比较了准确误差与这个界。代价随$1/\varepsilon^2$增长，而随$1/\delta$只按对数增长。
:::

::: figure fig:secd-majority {fig=c9-secd-majority width=0.86}
多数投票的误差随运行次数$n$的变化，单次运行的正确概率为$0.6$。误差的规模是对数级的。直线是 Hoeffding 界$e^{-n/50}$，它在$n = 1387$处达到$2^{-40}$。准确误差位于直线下方。
:::

若对某个多项式$p$有$\varepsilon \ge 1/p(\lambda)$，则运行$\lambda\, p(\lambda)^2$次可将误差降到$e^{-2\lambda}$以下。这是多项式时间，这也是定义要求优势可忽略的原因之一。

::: pitfall pit:secd-average (对实例取平均)
@thm:secd-amplify讨论的是某一个固定输入$x$。博弈中的优势是对密钥及挑战者的其他选择取平均。一个对手若在一部分比例为$2\varepsilon$的密钥上总是正确，而在其余密钥上抛硬币，则其正确概率为$\frac12 + \varepsilon$。重复运行对其余密钥没有帮助。仍然成立的是：至少有比例为$\varepsilon$的实例，其成功概率至少为$\frac12 + \frac{\varepsilon}{2}$。在这些实例上，只要能够再次询问该实例，表决就会起作用。为此，令$g$为这一比例。则$\frac12 + \varepsilon \le g + (1 - g)(\frac12 + \frac{\varepsilon}{2})$，并且对于$\varepsilon < 1$，这给出$g \ge \varepsilon/(1 - \varepsilon) \ge \varepsilon$。
:::

::: check chk:secd-game-hopping
1. 在@ex:secd-repeats中，设$\lambda = 64$且$q = 2^{32}$。这个界给出什么，它有用吗？
2. 一个证明有五个博弈。四步的代价分别为$2^{-80}$、$0$、$2^{-80}$和$2^{-79}$。对第一个博弈与最后一个博弈之差给出界。
3. 当$\varepsilon$除以 10 时，@thm:secd-amplify中的运行次数如何变化？当$\delta$平方时又如何变化？
:::
