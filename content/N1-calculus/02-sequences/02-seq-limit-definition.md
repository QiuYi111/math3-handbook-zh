---
title: 极限的定义
---

取$a_n = (2n + 1)/(n + 1)$。它的各项$\tfrac32, \tfrac53, \tfrac74, \dots, \tfrac{21}{11}, \dots$接近 2，我们可以说明有多接近：
$$ \left\lvert a_n - 2 \right\rvert = \left\lvert \frac{2n + 1 - 2n - 2}{n + 1} \right\rvert = \frac{1}{n + 1} . $$ {#eq:seq-error}
因此，当$n + 1 > 4$时，也就是对所有$n \ge 4$，到 2 的距离小于$0.25$。对所有$n \ge 10$，这个距离小于$0.1$；对所有$n \ge 1000$，小于$0.001$。无论你给出的容差多小，从某个下标起，各项都落在这个容差之内。这就是定义的内容。

::: definition def:sequence-limit (数列的极限)
设$(a_n)$为一个实数序列，且设$L \in \mathbb{R}$。若该序列趋于$L$，且$L$是$(a_n)$的**极限**，则对任意$\varepsilon > 0$，都存在一个索引$N$，使得
$$ \lvert a_n - L \rvert < \varepsilon \quad \text{for all } n \ge N . $$
我们写$a_n \to L$或$\lim_{n \to \infty} a_n = L$。
:::

::: lean def:sequence-limit
:::

用符号表示，$a_n \to L$表示
$$ \forall \varepsilon > 0 \;\; \exists N \;\; \forall n \ge N : \;\; \lvert a_n - L \rvert < \varepsilon . $$ {#eq:seq-limit-quantifiers}
由@eq:reals-abs-interval，不等式$\lvert a_n - L \rvert < \varepsilon$表示$L - \varepsilon < a_n < L + \varepsilon$：该项位于以$L$为中心、半宽为$\varepsilon$的开带内。@fig:seq-epsilon-band为$\varepsilon$的两个值画出了这个带。$\varepsilon$越小，各项保持在该带内的下标$N$就越靠后。

::: figure fig:seq-epsilon-band {fig=n1-epsilon-band width=1}
数列$a_n = (2n + 1)/(n + 1)$和以它的极限 2 为中心、半宽为$\varepsilon$的带。(a) 当$\varepsilon = 0.25$时，从$N = 4$起的每一项都在带内。(b) 当$\varepsilon = 0.1$时，带更窄，$N = 10$。在$N$之前的灰色项无关紧要。
:::

::: definition def:convergent-sequence (收敛序列与发散序列)
如果数列有极限$L \in \mathbb{R}$，就称它**收敛**（**收敛数列**）。没有极限的数列**发散**（**发散数列**）。
:::

## 把定义看成游戏

把@eq:seq-limit-quantifiers看成两人之间的游戏。挑战者给出容差$\varepsilon > 0$。证明者用一个下标$N$作答。然后挑战者任选$n \ge N$；若$\lvert a_n - L \rvert < \varepsilon$，证明者就赢这一回合。陈述$a_n \to L$表示证明者能赢每一回合：无论给出什么$\varepsilon$，总能找到答案$N$，对之后的所有$n$都有效。证明$a_n \to L$相当于给出一个规则，由$\varepsilon$算出获胜的$N$。@fig:seq-epsilon-game展示了两位玩家各赢一回合的情形。

::: figure fig:seq-epsilon-game {fig=n1-epsilon-game width=1}
双方各赢一回合的游戏。(a) 对$a_n = 1/\sqrt{n}$和$L = 0$，挑战者给出$\varepsilon = 0.2$。证明者回答$N = 26$：因为$1/\sqrt{n} < 0.2$当且仅当$n > 25$，所以从$n = 26$起的每一项都在带内。(b) 对$a_n = (-1)^n$和断言$L = 1$，挑战者给出$\varepsilon = \tfrac12$。无论证明者回答什么$N$，下一个奇数$n$都使$a_n = -1$，落在带外。
:::

::: example ex:seq-limit-proofs (由定义求极限)
1. $1/n \to 0$。给定$\varepsilon > 0$，由@cor:reals-one-over-n得到$N$，满足$1/N < \varepsilon$。当$n \ge N$时，有$\lvert 1/n - 0 \rvert = 1/n \le 1/N < \varepsilon$。
2. $(3n + 1)/(n + 2) \to 3$. 这里 $\lvert a_n - 3 \rvert = 5/(n + 2) < 5/n$. 已知 $\varepsilon > 0$，取一个整数 $N > 5/\varepsilon$. 对 $n \ge N$，有 $\lvert a_n - 3 \rvert < 5/n \le 5/N < \varepsilon$. 对 $\varepsilon = 0.01$，此证明给出了 $N = 501$. 最小的可行答案是 $N = 499$，因为 $5/(n + 2) < 0.01$ 当且仅当 $n \ge 499$. 证明不必找出最小的 $N$；任何可行的 $N$ 都可以。
3. 常数序列 $a_n = c$ 趋于 $c$：每一个 $N$ 都成立，因为 $\lvert a_n - c \rvert = 0$。
4. $1/\sqrt{n} \to 0$。给定$\varepsilon > 0$，取整数$N > 1/\varepsilon^2$。当$n \ge N$时，$\sqrt{n} \ge \sqrt{N} > 1/\varepsilon$，所以$1/\sqrt{n} < \varepsilon$。
:::

这些证明有共同的模式。先化简$\lvert a_n - L \rvert$，再找一个只含$n$的简单表达式作为它的上界，例如$5/n$。然后选择$N$，使得当$n \ge N$时，这个简单表达式小于$\varepsilon$。上界可以放宽：它只需趋于 0。

## 如何证明一个数列发散

要否定@eq:seq-limit-quantifiers，可按第二章 F1 的做法，交换每个量词并否定不等式。也就是说，在以下情形中，$(a_n)$不趋于$L$：
$$ \exists \varepsilon > 0 \;\; \forall N \;\; \exists n \ge N : \;\; \lvert a_n - L \rvert \ge \varepsilon . $$ {#eq:seq-not-limit}
用文字说：无论从多晚开始，$L$附近总有某个小区间被反复跳出，无法一直待在里面。图@fig:seq-epsilon-game的 (b) 面板画出了这种情况。

::: example ex:seq-alternating-diverges (数列 $(-1)^n$ 发散)
设$L$为任意实数，取$\varepsilon = 1$。由三角不等式，
$$ 2 = \lvert 1 - (-1) \rvert \le \lvert 1 - L \rvert + \lvert L - (-1) \rvert , $$
所以至少有一个数$1$和$-1$到$L$的距离不小于1。每一个$(-1)^n$的尾部都包含这两个值，因此对于每一个$N$，都存在一个$n \ge N$满足$\lvert (-1)^n - L \rvert \ge 1$。由@eq:seq-not-limit可知，没有一个$L$是极限点，且该序列发散。
:::

::: pitfall pit:seq-quantifier-order
量词的顺序很重要。在@eq:seq-limit-quantifiers中，下标$N$在$\varepsilon$之后出现，可以依赖于它。如果交换二者的顺序，即“$\exists N \; \forall \varepsilon > 0 \; \forall n \ge N$”，那么同一个$N$必须对每个$\varepsilon$都成立。这时$\lvert a_n - L \rvert$小于任何正数，所以对一切$n \ge N$都有$a_n = L$。这是一个强得多的结论，而$1/n \to 0$不满足它。
:::

## 定义的微小变化

定义的两个修改不会改变其含义，且证明中常使用它们。

::: remark rem:seq-c-epsilon (任何epsilon的倍数都可以)
假设存在常数$C > 0$，使得对每个$\varepsilon > 0$，都有某个$N$，对所有$n \ge N$成立$\lvert a_n - L \rvert \le C \varepsilon$。那么$a_n \to L$。给定$\varepsilon > 0$，把条件用于$\varepsilon' = \varepsilon/(2C)$：从某个下标起，有$\lvert a_n - L \rvert \le \varepsilon/2 < \varepsilon$。所以在证明中，你可以用$3\varepsilon$或$\le \varepsilon$代替$< \varepsilon$来结束。
:::

::: remark rem:seq-tails (极限仅取决于尾部。)
如果$(a_n)$和$(b_n)$从某个下标$K$起相同，那么$a_n \to L$当且仅当$b_n \to L$：给定$\varepsilon$，对一个数列成立的$N$取$\max(N, K)$后，对另一个也成立。特别地，平移不改变极限：$a_n \to L$当且仅当$a_{n+1} \to L$。
:::

## 计算索引

对极限已知的有理数列，程序可以搜索下标$N$。它无法检查无穷多项，所以只检查到某个上界为止，并返回从该处起这些项都落在区间内的最小$N$。这个结果只是证据，不是证明：对$(-1)^n$、$L = 1$取上界 50 时，最后一项是$1$，程序给出$N = 50$，这是错的。

::: algorithm alg:seq-index (给定容差的下标)
1. 给定一个数列$(a_n)$，一个数$L$，一个容差$\varepsilon > 0$，以及一个界限$m$
2. 设 $N = m + 1$
3. 对于$n = m, m - 1, \dots, 1$
4. | 若 $\lvert a_n - L \rvert \ge \varepsilon$ 则停止
5. | 设 $N = n$
6. 返回 $N$
:::

下面的 Go 函数用精确有理数运算，配合`math/big`完成上述工作。对$a_n = (3n + 1)/(n + 2)$、$L = 3$和上界$10^5$，它分别返回$49$、$499$、$4999$，对应$\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$。这些结果与由$5/(n + 2) < \varepsilon$得到的精确答案一致。

```go file=examples/N1/limits/index.go region=index
// Index returns the smallest N <= max such that |a_n - L| < eps for every n with N <= n <= max,
// or max+1 if even a_max fails. It looks only at the terms up to max: a proof must cover the rest.
func Index(a Seq, L, eps *big.Rat, max int64) int64 {
    d := new(big.Rat)
    N := max + 1
    for n := max; n >= 1; n-- {
        d.Sub(a(n), L)
        d.Abs(d)
        if d.Cmp(eps) >= 0 {
            break // a_n is outside the band, so N cannot be n or smaller
        }
        N = n
    }
    return N
}
```

::: check chk:seq-limit-definition
1. 对于$a_n = (2n + 1)/(n + 1)$，找出适用于$\varepsilon = 0.02$的最小$N$。
2. 从定义出发证明$(n - 1)/(2n) \to \tfrac12$。
3. 否定“$a_n \to 0$”并使用量词表示，且证明$a_n = 1 + 1/n$满足该否定。
:::
