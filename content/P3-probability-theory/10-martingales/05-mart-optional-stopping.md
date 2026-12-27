---
title: 停时定理
---

一个鞅在每个固定时刻都保持它的期望值。**停时定理**说，如果没有无界的情况，它在停时也保持期望值。需要某种条件：随机游走在首次到达$1$时停下，那里的值是$1$，尽管它从$0$开始。

## 定理

::: theorem thm:mart-optional-stopping (停时定理（可选停止）)
设$(X_n)$为下鞅，$\tau$为停时。

1. 有界停时：若停时$\sigma$满足$\tau \le \sigma \le N$，其中$N$为常数，则$\mathbb{E}[X_\sigma \mid \mathcal{F}_\tau] \ge X_\tau$，从而$\mathbb{E}[X_\sigma] \ge \mathbb{E}[X_\tau] \ge \mathbb{E}[X_0]$。
2. 无界停时：在以下每一种情形中，$X_\tau$都可积，且$\mathbb{E}[X_\tau] \ge \mathbb{E}[X_0]$。
   - (a) $\mathbb{E}[\tau] < \infty$，且对每个$n \ge 1$都有$\lvert X_n - X_{n-1} \rvert \le c$，其中$c$为常数。
   - (b) $\tau < \infty$几乎必然成立，且对每个$n$都有$\lvert X_{\tau \wedge n} \rvert \le K$，其中$K$为常数。

对于上鞅，不等号方向相反。对于鞅，它们是等式：第1部分为$\mathbb{E}[X_\sigma \mid \mathcal{F}_\tau] = X_\tau$，第2部分为$\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$。
:::

::: proof
1. 先看期望。设$\pi \le \sigma \le N$为停时，$H_k = \mathbf{1}\{\pi < k \le \sigma\} = \mathbf{1}\{\pi \le k - 1\} - \mathbf{1}\{\sigma \le k - 1\}$是可预测的且取值于$[0, 1]$。和式$\sum_{k=1}^N H_k (X_k - X_{k-1})$逐项抵消，等于$X_\sigma - X_\pi$。由@thm:mart-transform得$\mathbb{E}[X_\sigma - X_\pi] = \mathbb{E}[(H \cdot X)_N] \ge \mathbb{E}[(H \cdot X)_0] = 0$。变量$X_\pi$和$X_\sigma$可积，因为$\lvert X_\pi \rvert \le \sum_{k \le N} \lvert X_k \rvert$。

现在考虑条件形式。$X_\tau$是$\mathcal{F}_\tau$-可测的，依据@prop:mart-stopping-rules。设$A \in \mathcal{F}_\tau$，并在$A$上定义$\pi = \tau$，在$A^c$上定义$\pi = \sigma$。则
$$ \{\pi \le n\} = \big(A \cap \{\tau \le n\}\big) \cup \big(A^c \cap \{\sigma \le n\}\big) \in \mathcal{F}_n , $$
因为$A \in \mathcal{F}_\tau$和$A^c \in \mathcal{F}_\tau \subseteq \mathcal{F}_\sigma$。所以$\pi$是停时，满足$\pi \le \sigma \le N$，且$\mathbb{E}[X_\sigma - X_\pi] \ge 0$。但由$X_\sigma - X_\pi = (X_\sigma - X_\tau) \mathbf{1}_A$。所以对每个$A \in \mathcal{F}_\tau$都有$\mathbb{E}[X_\sigma \mathbf{1}_A] \ge \mathbb{E}[X_\tau \mathbf{1}_A]$。令$Y = \mathbb{E}[X_\sigma \mid \mathcal{F}_\tau]$，取$A = \{Y < X_\tau\}$。则$\mathbb{E}[(Y - X_\tau) \mathbf{1}_A] \ge 0$，期望里的变量在$A$上等于$< 0$。所以$\mathbb{P}(A) = 0$。对$0 \le \tau$应用第1部分，得到$\mathbb{E}[X_\tau] \ge \mathbb{E}[X_0]$。

2. 两种情况下都有$\tau < \infty$几乎必然成立，因此$X_{\tau \wedge n} \to X_\tau$几乎必然成立。对有界停时$0 \le \tau \wedge n$应用第1部分，得$\mathbb{E}[X_{\tau \wedge n}] \ge \mathbb{E}[X_0]$。在情形 (a) 中，
$$ \lvert X_{\tau \wedge n} \rvert \le \lvert X_0 \rvert + \sum_{k=1}^{\tau \wedge n} \lvert X_k - X_{k-1} \rvert \le \lvert X_0 \rvert + c \tau , $$
而右边是可积的。在情形 (b) 中，界为$K$。两种情况下，由控制收敛定理（N6，@thm:mct-dominated）得$\mathbb{E}[X_\tau] = \lim_n \mathbb{E}[X_{\tau \wedge n}] \ge \mathbb{E}[X_0]$，控制变量使$X_\tau$可积。对上鞅，把定理用于$-X$；对鞅，分别用于$X$和$-X$。
:::

对于首次到达$1$时停下的随机游走，(a) 不成立，因为$\mathbb{E}[\tau] = \infty$；(b) 不成立，因为停下的随机游走没有下界。这两个条件都使$(X_{\tau \wedge n})$一致可积（@prop:pexp-bounded-lp-ui），第11章将证明该条件充分。方法是：找一个包含未知量的鞅，检验一个条件，再解$\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$。

## 赌徒破产问题

随机游走从$i \in \{0, \ldots, N\}$出发，每步$\xi_k$相互独立，以概率$p$取$+1$，以概率$q = 1 - p$取$-1$。令$\tau$为随机游走$S_n = i + \xi_1 + \cdots + \xi_n$首次到达$0$或$N$的时刻。令$r_i = \mathbb{P}(S_\tau = 0)$和$k_i = \mathbb{E}[\tau]$。P1 的@prop:gamblers-ruin通过首步分析求出了这两者。四个鞅不用递推就能给出它们。

::: proposition prop:mart-gambler-ruin (用鞅求破产概率)
在赌徒破产问题中，设$0 < p < 1$、$\mathbb{E}[\tau] < \infty$，并令$\rho = q/p$：

1. 若$p = \frac12$，则$r_i = 1 - \frac{i}{N}$，且$k_i = i(N - i)$；
2. 若$p \ne \frac12$，则$r_i = \dfrac{\rho^i - \rho^N}{1 - \rho^N}$，且$k_i = \dfrac{N(1 - r_i) - i}{p - q}$。
:::

::: proof
从$(0, N)$中任一点出发，连续$N$次向上跳就结束游戏。所以$\mathbb{P}(\tau > mN) \le (1 - p^N)^m$，且$\mathbb{E}[\tau] = \sum_{n \ge 0} \mathbb{P}(\tau > n) \le N \sum_{m \ge 0} (1 - p^N)^m < \infty$。停下的随机游走始终留在$[0, N]$中，而$S_\tau$是$0$或$N$。

1. $S_n$是鞅（@prop:mart-examples第1部分），停下的随机游走有界。条件 (b) 给出$i = \mathbb{E}[S_\tau] = N(1 - r_i)$。其次，$S_n^2 - n$是鞅（第2部分，起点为常数$i$）。由@thm:mart-optional-stopping的第1部分，$\mathbb{E}[S_{\tau \wedge n}^2] = i^2 + \mathbb{E}[\tau \wedge n]$。由于$n \to \infty$，右边的序列单调收敛，左边的序列有界收敛，得到$\mathbb{E}[S_\tau^2] = i^2 + \mathbb{E}[\tau]$。所以$k_i = N^2(1 - r_i) - i^2 = Ni - i^2$。

2. $\mathbb{E}[\rho^{\xi_k}] = p \frac{q}{p} + q \frac{p}{q} = 1$，所以$\rho^{S_n} = \rho^i \prod_{k \le n} \rho^{\xi_k}$是鞅（@prop:mart-examples第3部分）。停下后，它介于$\min(1, \rho^N)$和$\max(1, \rho^N)$之间。条件 (b) 给出$\rho^i = r_i + (1 - r_i) \rho^N$，这正是$r_i$的公式。其次，$S_n - (p - q) n$是鞅，其增量绝对值不超过$2$，且$\mathbb{E}[\tau] < \infty$。条件 (a) 给出$i = \mathbb{E}[S_\tau] - (p - q)\mathbb{E}[\tau] = N(1 - r_i) - (p - q) k_i$。
:::

这些公式与 P1 的@prop:gamblers-ruin一致。Go 函数`RuinProb`和`MeanDuration`计算它们，测试则把结果与首步分析的线性方程对照。`SimulateRuin`进行$200\,000$局游戏，随机种子为$2$，起点为$i = 10$，$N = 20$。

| $p$ | $r_{10}$ | 模拟值 | $k_{10}$ | 模拟值 |
| --- | --- | --- | --- | --- |
| $0.50$ | $0.5000$ | $0.5016$ | $100.00$ | $99.84$ |
| $0.49$ | $0.5987$ | $0.6003$ | $98.70$ | $98.49$ |
| $0.45$ | $0.8815$ | $0.8823$ | $76.30$ | $76.24$ |

偏差为 $0.01$ 时，破产概率从$\frac12$升到$0.60$。@fig:mart-ruin显示了所有起点。

::: figure fig:mart-ruin {fig=p3-mart-ruin width=1.0 panels=2}
赌徒破产问题，$N = 20$，取$p = 0.5$、$0.49$和$0.45$。(a) 破产概率$r_i$随起点$i$的变化。(b) 平均持续时间$k_i$，单位为$100$。曲线是@prop:mart-gambler-ruin中的公式，圆点是从每个偶数起点出发模拟$2000$局游戏的结果，numpy 随机种子为$2$。
:::

## 等待一个单词

猴子独立地敲字母，每个字母在含$m$个字母的字母表中均匀选取。设$\tau$为最后$L$个字母首次构成给定单词$w = w_1 \cdots w_L$的时刻。一群赌徒算出$\mathbb{E}[\tau]$。若单词$w$的前$j$个字母等于它的后$j$个字母，即$w_1 \cdots w_j = w_{L-j+1} \cdots w_L$，就称$j \in \{1, \ldots, L\}$是$w$的一个重叠。长度$L$总是重叠。

::: proposition prop:mart-abracadabra (单词的等待时间)
$\mathbb{E}[\tau] = \sum_j m^j$，其中求和遍历$w$的所有重叠长度$j$。
:::

::: proof
在每个字母$n$出现之前，都有一位新赌徒带着$1$到来，以公平赔率押字母$n$是$w_1$：之后他有$m$或$0$。若赢了，他把全部钱押字母$n + 1$是$w_2$，如此继续，直到输光或押完所有$L$个字母。他的财富是若干独立因子的乘积，每个因子的均值为$1$，所以它是鞅。

设$M_n$为字母$n$敲完后的总财富减去赌徒们带来的$n$单位钱。它是鞅，且$M_0 = 0$。每一时刻最多有$L$位赌徒在场，每人最多有$m^L$，所以$\lvert M_n - M_{n-1} \rvert \le 1 + L m^L$。互不相交的块$\{kL + 1, \ldots, kL + L\}$中的字母各自独立地拼出$w$，每块概率为$m^{-L}$，所以$\mathbb{P}(\tau > kL) \le (1 - m^{-L})^k$，且$\mathbb{E}[\tau] < \infty$。@thm:mart-optional-stopping的条件 (a) 给出$\mathbb{E}[M_\tau] = 0$。

在时刻$\tau$，没有赌徒提前获胜，因为$\tau$是$w$的首次出现。在字母$\tau - j + 1$之前到来的赌徒看到了$w$的最后$j$个字母。如果它们恰为$w$的前$j$个字母，他持有$m^j$；否则持有$0$。所有更早到来的赌徒都持有$0$。所以$M_\tau = \sum_j m^j - \tau$，其中对重叠求和，从而$\mathbb{E}[\tau] = \sum_j m^j$。
:::

在$26$个字母的字母表上，ABRACADABRA 的重叠长度有$1$、$4$和$11$，如@fig:mart-abracadabra所示。因此平均等待时间为$26^{11} + 26^4 + 26 = 3\,670\,344\,487\,444\,778$，略大于$26^{11}$。对于公平硬币，@alg:mart-waiting-word的 Go 函数`WaitingTime`给出精确均值，`SimulateWaiting`则用随机种子$3$运行$200\,000$次来估计它们。

| 单词 | HT | HH | HTH | HHH | HTHT |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{E}[\tau]$ | $4$ | $6$ | $10$ | $14$ | $20$ |
| 模拟 | $3.994$ | $6.012$ | $9.994$ | $13.976$ | $19.977$ |

HH 和 HT 在每个位置出现的可能性相同，但 HH 等待得更久，因为它的出现会扎堆：出现 HH 后，下一个字母以概率$\frac12$又给出 HH。长期来看，两个单词出现得一样频繁，所以 HH 的扎堆留下更长的空档。

::: figure fig:mart-abracadabra {fig=p3-mart-abracadabra width=1.0}
单词 ABRACADABRA 首次出现的时刻$\tau$，各字母下方标出时刻$\tau - 10, \ldots, \tau$。括号标出仍持有钱的三位赌徒：在第一个字母之前到来的持有$26^{11}$，在第二个 ABRA 之前到来的持有$26^4$，在最后一个 A 之前到来的持有$26$。
:::

::: algorithm alg:mart-waiting-word (单词的等待时间)
```go file=examples/P3/martingale/martingale.go region=waiting-word
// Overlaps returns the lengths j = 1, ..., len(w) for which the first j letters
// of w equal its last j letters. The length len(w) is always one of them.
func Overlaps(w string) []int {
    var out []int
    for j := 1; j <= len(w); j++ {
        if w[:j] == w[len(w)-j:] {
            out = append(out, j)
        }
    }
    return out
}

// WaitingTime returns the mean number of letters until the word w first
// appears in a sequence of independent letters, uniform on an alphabet of m
// letters. By the casino of gamblers it is the sum of m^j over the overlaps j.
func WaitingTime(w string, m uint64) uint64 {
    var t uint64
    for _, j := range Overlaps(w) {
        p := uint64(1)
        for range j {
            p *= m
        }
        t += p
    }
    return t
}
```
:::

::: check chk:mart-optional-stopping
1. 对于从$0$到$\tau$的公平行走，首次到达$-a$或$b$时，求$a, b > 0$个整数对应的$\mathbb{P}(S_\tau = b)$和$\mathbb{E}[\tau]$。
2. 求公平硬币下 HTTH 和 HHTT 的平均等待时间。
3. 无上界加倍策略违反了@thm:mart-optional-stopping中的哪些条件？
:::
