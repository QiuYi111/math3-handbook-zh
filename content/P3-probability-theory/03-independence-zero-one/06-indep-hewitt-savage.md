---
title: 可交换事件与赫维茨-萨瓦格定律
---

有些事件不是尾事件，其概率仍为$0$或$1$。随机游走$S_n = X_1 + \cdots + X_n$是否无限次回到$0$，取决于每一步，但不取决于前几步的顺序。

::: example ex:indep-walk-returns (随机游走的返回)
设各步$X_n$独立，以概率$p$取$+1$，以概率$1 - p$取$-1$。程序运行$10000$条随机游走，每条走$10^4$步。它记录每条游走是否在某个时刻回到$0$，以及是否在$1000$步或之后的某个时刻回到那里。

对于$p = 0.6$、种子$6$，至少返回$0$一次的路径比例为$0.7955$，接近无限路径的精确值$1 - |2p - 1| = 0.8$。在$1000$步或之后返回的比例为$0$，平均返回次数为$3.91$，接近精确值$1/|2p - 1| - 1 = 4$。对于$p = \frac12$、种子$7$，至少返回一次的比例为$0.9918$，在$1000$步或之后返回的比例为$0.7978$，平均返回次数为$77.96$。$10^4$步的精确平均值为$\sum_{k \le 5000} \mathbb{P}(S_{2k} = 0) = 78.79$，其增长速度为$\sqrt{n}$。

事件“随机游走无限次返回$0$”看起来对$p = 0.6$是概率为$0$的事件，对$p = \frac12$是概率为$1$的事件。它不是步长的尾事件：把$X_1$从$+1$改为$-1$，之后所有的和都移动$2$。如果随机游走无限次访问$0$，新游走就无限次访问$-2$，但可能根本不访问$0$。所以柯尔莫哥洛夫律不适用。
:::

```go file=examples/P3/zeroone/zeroone.go region=walk
var e, l, r int
for range m {
    s, first, last := 0, 0, 0
    for t := 1; t <= n; t++ {
        if rng.Float64() < p {
            s++
        } else {
            s--
        }
        if s == 0 {
            r++
            last = t
            if first == 0 {
                first = t
            }
        }
    }
    if first > 0 {
        e++
    }
    if last >= k {
        l++
    }
}
return float64(e) / float64(m), float64(l) / float64(m), float64(r) / float64(m)
```

排列前$n$步不改变$m \ge n$时的$S_m$，因此不改变事件$\{S_m = 0 \text{ for infinitely many } m\}$。合适的事件类，是在这种排列下不变的事件类。

@fig:indep-exchange展示了这样的排列及排列后的和。

::: figure fig:indep-exchange {fig=p3-indep-exchange width=1.0}
一个序列的有限排列。上方是种子为$2$的游走的步长$X_1, \ldots, X_{12}$及其下方的和$S_n$。下方是同一组步长把位置$1$到$5$倒序排列后的结果。对$n \ge 5$，和$S_n$不变，因此像$\{S_n = 0 \text{ infinitely often}\}$这样的事件也不变。
:::

## 可交换事件

$\mathbb{N} = \{1, 2, \ldots\}$的一个有限排列是一个双射$\pi$：$\mathbb{N}$，且对有限集外的所有$i$都有$\pi(i) = i$。它通过$(x \circ \pi)_i = x_{\pi(i)}$作用于序列。

::: definition def:indep-exchangeable (可交换的σ-代数)
设$X = (X_1, X_2, \ldots)$是实值随机变量的序列，是$\mathbb{R}^{\mathbb{N}}$中带有积σ-代数的随机元素。集合$B$属于积σ-代数时，若$x \circ \pi \in B$当且仅当$x \in B$，对每个有限排列$\pi$及每个$x \in \mathbb{R}^{\mathbb{N}}$，则称该集合为对称集合。具有对称集合$B$的事件$\{X \in B\}$称为可交换事件。这些事件构成$X$的**可交换σ-代数**。
:::

对称集合构成一个 σ-代数，因为这些条件在取补集和可数并下保持。所以可交换事件构成一个 σ-代数。每个尾事件都是可交换的。事实上，对每个$n$，尾事件$A$具有形式$\{X \in B_n\}$，其中$B_n$属于$\sigma(x_{n+1}, x_{n+2}, \ldots)$，即$n$之后各坐标的 σ-代数。集合$B_n$可能随$n$变化，所以令$B = \limsup_n B_n$。则$A = \limsup_n \{X \in B_n\} = \{X \in B\}$，且对每个$m$，$B = \limsup_{n \ge m} B_n$属于$\sigma(x_{m+1}, x_{m+2}, \ldots)$。有限排列$\pi$固定某个$m$之后的所有位置，而$B$只依赖于这些位置。因此，$x \circ \pi \in B$当且仅当$x \in B$。

可交换 σ-代数更大。下面这些可交换事件不是尾事件：

1. $\{S_n = 0 \text{ for infinitely many } n\}$，以及$\{S_n > 0 \text{ for infinitely many } n\}$；
2. $\{\limsup_n S_n > 0\}$，以及变量 $\limsup_n S_n$；
3. 对某个有界 Borel 集$C$，如$[-1, 1]$，考虑$\{S_n \in C \text{ for infinitely many } n\}$。

## Hewitt-Savage 0-1 律

该证明通过前$n$步的事件来近似一个可交换事件。

::: lemma lem:indep-approximation (用有限部分近似)
设$\mathcal{F}_1 \subseteq \mathcal{F}_2 \subseteq \cdots$为 σ-代数，并设$A \in \sigma\big(\bigcup_n \mathcal{F}_n\big)$。对每个$\varepsilon > 0$，存在$n$和$A_n \in \mathcal{F}_n$，使得$\mathbb{P}(A \mathbin{\triangle} A_n) < \varepsilon$。
:::

::: proof
设$\mathcal{G}$是具有这一性质的事件$A$的类。它包含每个$\mathcal{F}_n$，取$A_n = A$即可。我们证明$\mathcal{G}$是 σ-代数，然后$\mathcal{G}$包含$\sigma\big(\bigcup_n \mathcal{F}_n\big)$。

它包含$\Omega$。它对补集封闭，因为$A^c \mathbin{\triangle} A_n^c = A \mathbin{\triangle} A_n$。设$A^{(1)}, A^{(2)}, \ldots$在$\mathcal{G}$中，其并集为$A$。由连续性可知，存在$K$使得$\mathbb{P}\big(A \setminus \bigcup_{k \le K} A^{(k)}\big) < \varepsilon / 2$。对每个$k \le K$，取$n_k$和$B_k \in \mathcal{F}_{n_k}$，满足$\mathbb{P}(A^{(k)} \mathbin{\triangle} B_k) < \varepsilon / (2K)$。令$n = \max_k n_k$和$B = \bigcup_{k \le K} B_k \in \mathcal{F}_n$。$A \mathbin{\triangle} B$中的一个点要么在$A \setminus \bigcup_{k \le K} A^{(k)}$中，要么在某个$A^{(k)} \mathbin{\triangle} B_k$中，因此$\mathbb{P}(A \mathbin{\triangle} B) < \varepsilon / 2 + K \cdot \varepsilon / (2K) = \varepsilon$。
:::

现在我们可以证明**Hewitt-Savage 0-1 律**，即可交换事件的 0-1 律。

::: theorem thm:indep-hewitt-savage (Hewitt-Savage 0-1 定律)
设$X_1, X_2, \ldots$相互独立且同分布。则每个可交换事件的概率为$0$或$1$。
:::

::: proof
设$A = \{X \in B\}$，其中$B$是对称集合。我们证明$A$与自身独立，误差趋于$0$。

1. 由@lem:indep-approximation，取$\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$，存在 Borel 集$C_n \subseteq \mathbb{R}^n$，使得事件$A_n = \{(X_1, \ldots, X_n) \in C_n\}$满足$\varepsilon_n = \mathbb{P}(A \mathbin{\triangle} A_n) \to 0$。
2. 设$\pi_n$为有限排列，它交换位置$1, \ldots, n$与位置$n + 1, \ldots, 2n$：对$i \le n$，$\pi_n(i) = i + n$且$\pi_n(i + n) = i$。令$A'_n = \{(X_{n+1}, \ldots, X_{2n}) \in C_n\}$。序列$X$和$X \circ \pi_n$具有相同的分布，因为两者都是独立同分布序列，且每一项的分布相同（@thm:pspace-law-unique）。集合$B$是对称的，所以$\{X \circ \pi_n \in B\} = A$。因此
$$ \mathbb{P}(A \mathbin{\triangle} A'_n) = \mathbb{P}\big( \{X \circ \pi_n \in B\} \mathbin{\triangle} \{(X \circ \pi_n)_{1..n} \in C_n\} \big) = \mathbb{P}\big( \{X \in B\} \mathbin{\triangle} \{X_{1..n} \in C_n\} \big) = \varepsilon_n , $$
中间的等号用到：该事件作为$X \circ \pi_n$的函数，与右边作为$X$的函数是同一个。
3. 事件 $A_n$ 和 $A'_n$ 使用不相交的块 $\{1, \ldots, n\}$ 和 $\{n + 1, \ldots, 2n\}$，因此根据 @thm:indep-grouping 它们是独立的，且概率相同。所以 $\mathbb{P}(A_n \cap A'_n) = \mathbb{P}(A_n)^2$。
4. 现在 $|\mathbb{P}(A) - \mathbb{P}(A_n)| \le \varepsilon_n$ 和 $|\mathbb{P}(A) - \mathbb{P}(A_n \cap A'_n)| \le \mathbb{P}(A \mathbin{\triangle} A_n) + \mathbb{P}(A \mathbin{\triangle} A'_n) = 2 \varepsilon_n$。在第3步中代入 $n \to \infty$：$\mathbb{P}(A) = \mathbb{P}(A)^2$。
:::

这一定律需要有对所有项都相同的分布。在第二步中，排列不能改变序列的分布。@exr:indep-hewitt-savage-iid给出了分布不同的独立项，以及一个概率为$\frac12$的可交换事件。

## 随机游走

::: proposition prop:indep-walk-return-01 (随机游走的 0-1 律)
设 $S_n = X_1 + \cdots + X_n$，其包含独立同分布的实值步长 $X_n$。

1. $\mathbb{P}(S_n = 0 \text{ for infinitely many } n)$等于$0$或$1$。
2. $\limsup_n S_n$几乎必然是一个常数$c \in [-\infty, \infty]$。如果$X_1$不几乎必然为$0$，那么$c = +\infty$或$c = -\infty$。
3. 若$X_1$的分布对称，$X_1$与$-X_1$同分布，且$X_1$并非几乎必然为$0$，则几乎必然有$\limsup_n S_n = +\infty$与$\liminf_n S_n = -\infty$。
:::

::: proof
第一部分及第二部分的第一个命题是@thm:indep-hewitt-savage，其中用可交换σ-代数代替尾σ-代数，即@prop:indep-tail-constant。其证明只用到：每个事件$\{Y \le y\}$的概率为$0$或$1$。

对于第二部分的第二个命题，把$S_n = X_1 + S'_n$写成$S'_n = X_2 + \cdots + X_n$。序列$(X_2, X_3, \ldots)$与$(X_1, X_2, \ldots)$同分布，所以也几乎必然有$\limsup_n S'_n = c$。若$c$有限，则$c = \limsup_n S_n = X_1 + c$，且几乎必然有$X_1 = 0$。所以$c$不有限。

对于第三部分，游走$-S_n$的步长同分布，所以$\limsup_n (-S_n) = -\liminf_n S_n$有同一个常数值$c$。若$c = -\infty$，则$\liminf_n S_n = +\infty$，它大于$\limsup_n S_n = -\infty$。这不可能，所以$c = +\infty$，且$\liminf_n S_n = -c = -\infty$。
:::

对于步长为$\pm 1$的简单随机游走，第3部分说明游走会无限多次高于每个水平，也会无限多次低于每个水平。步长为$\pm 1$的游走不能越过$0$，所以它以概率$1$无限多次访问$0$。这就是P1第12章中游走的常返性，这里给出的证明不数路径。对于$p = 0.6$，强大数定律给出$S_n / n \to 0.2$，所以$S_n \to \infty$，游走只有限多次访问$0$。

::: pitfall pit:indep-ever-returns (并非每个关于游走的问题答案都是0或1)
当$p = 0.6$时，事件“游走至少一次回到$0$”的概率为$0.8$，见@ex:indep-walk-returns。它不是可交换的。步长$+1, -1, +1, +1, +1, \ldots$（从位置$3$起均为$+1$）给出的游走在时刻$2$回到$0$。交换位置$2$与$3$：步长$+1, +1, -1, +1, +1, \ldots$给出和$1, 2, 1, 2, 3, \ldots$，游走永不返回。0-1律对此事件没有任何说明。
:::

::: check chk:indep-hewitt-savage
1. $\{S_n = 0 \text{ for some } n \ge 100\}$是可交换事件吗？$\{S_n = 0 \text{ for infinitely many } n\}$呢？
2. 步长在$\{-1, 0, 1\}$上均匀分布。@prop:indep-walk-return-01对$\limsup_n S_n$说了什么？
3. 在证明@thm:indep-hewitt-savage的第2步中，为何排列必须交换整个块，而不能仅仅将位置$1$移到位置$n + 1$？
:::
