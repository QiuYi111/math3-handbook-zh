---
title: 博雷尔和坎泰利引理
---

P1中博雷尔和坎泰利的两个引理决定了一个事件序列中是否发生无限多个事件。第一个引理不需要独立性。第二个引理在P1中需要相互独立，而本节说明两两独立就足够，甚至更弱。例子就是开篇提到的情形：连续出现正面。

::: example ex:indep-run-events (从$n$开始的连续段)
永远抛一枚均匀硬币。对$c > 0$和$n \ge 2$，令$r_n = \lceil c \log_2 n \rceil$，并令$A_n$为这样的试验结果所组成的事件：$n, n + 1, \ldots, n + r_n - 1$次抛掷全是正面。也就是说，从$n$开始出现至少$r_n$个连续正面。令$A_1 = \varnothing$。那么$\mathbb{P}(A_n) = 2^{-r_n}$，并且
$$ n^{-c} / 2 \le 2^{-r_n} \le n^{-c} . $$
所以$\sum_n \mathbb{P}(A_n)$在$c > 1$时是有限的，在$c \le 1$时是无限的。

在以$5$为种子的一系列抛掷实验中，该程序统计$[2, N]$中满足$A_n$发生的$n$，并将该统计值与它的期望值$\sum_{n \le N} 2^{-r_n}$进行比较。

| $N$ | 计数，$c = 0.8$ | 均值，$c = 0.8$ | 计数，$c = 1.2$ | 均值，$c = 1.2$ |
| --- | --- | --- | --- | --- |
| $10^2$ | $5$ | $5.19$ | $2$ | $1.88$ |
| $10^3$ | $18$ | $10.62$ | $6$ | $2.40$ |
| $10^4$ | $30$ | $18.81$ | $6$ | $2.74$ |
| $10^5$ | $34$ | $32.15$ | $6$ | $2.95$ |
| $10^6$ | $43$ | $53.69$ | $6$ | $3.08$ |
| $10^7$ | $82$ | $86.33$ | $6$ | $3.16$ |

对于$c = 1.2$，计数在$N = 1000$之后停在$6$，均值收敛。对于$c = 0.8$，计数持续增长，接近其均值，该均值按$N^{0.2}$增长。
:::

@fig:indep-runs画出了这两个计数随$\log_2 N$的变化，以及它们的均值。

::: figure fig:indep-runs {fig=p3-indep-runs width=0.8}
从$n$开始连续出现$r_n = \lceil c \log_2 n \rceil$次正面的$n \le N$的个数，随$\log_2 N$的变化，分别在$c = 0.8$和$c = 1.2$下。抛掷结果来自 Python 的随机数生成器，种子为$5$，因此与表格中的结果不同。虚线是均值$\sum_{n \le N} 2^{-r_n}$。对于$c = 0.8$，计数跟着均值一起上升。对于$c = 1.2$，计数在几个事件后就停止了。
:::

对于$c > 1$，第一个引理解释了该表。P1证明了它，@thm:borel-cantelli-first，且N6对每种测度都有此结论（@prop:mct-borel-cantelli）：若$\sum_n \mathbb{P}(A_n) < \infty$，则$\mathbb{P}(\limsup_n A_n) = 0$。证明仅有一行。发生的事件个数是$N_\infty = \sum_n \mathbf{1}_{A_n}$，由单调收敛性得$\mathbb{E}[N_\infty] = \sum_n \mathbb{P}(A_n) < \infty$，因此$N_\infty < \infty$几乎必然成立。

对于$c \le 1$，级数发散，但P1的第二个引理不适用：事件$A_n$和$A_{n+1}$使用了重叠的抛掷，因此它们不独立。@pit:indep-overlap中的两个事件以同样的方式重叠。

## 独立性更弱的第二个引理

P1中第二个引理的证明使用了无穷多个事件的乘积法则。下一个证明只用均值和方差，通过切比雪夫不等式完成。设$N_n = \sum_{k \le n} \mathbf{1}_{A_k}$为事件$A_1, \ldots, A_n$中发生的个数，并设$m_n = \mathbb{E}[N_n] = \sum_{k \le n} \mathbb{P}(A_k)$。

::: theorem thm:indep-borel-cantelli-pairwise (成对独立事件的第二个引理)
1. 假设$m_n \to \infty$和$\operatorname{Var}(N_n) / m_n^2 \to 0$。则$N_n / m_n \to 1$依概率成立，且$\mathbb{P}(\limsup_n A_n) = 1$。
2. 如果事件$A_n$两两独立且$\sum_n \mathbb{P}(A_n) = \infty$，则$\operatorname{Var}(N_n) \le m_n$，因此$\mathbb{P}(\limsup_n A_n) = 1$。
:::

::: proof
第一部分中，切比雪夫不等式（@thm:chebyshev-inequality）对每个 $\varepsilon > 0$给出
$$ \mathbb{P}\big( |N_n - m_n| \ge \varepsilon m_n \big) \le \frac{\operatorname{Var}(N_n)}{\varepsilon^2 m_n^2} \to 0 , $$
并且这在概率意义下就是$N_n / m_n \to 1$。设$N_\infty = \lim_n N_n$为发生的所有事件的总数，因此$\limsup_n A_n = \{N_\infty = \infty\}$。固定$K$。对于每一个满足$m_n \ge 2K$的$n$，事件$\{N_n \ge m_n / 2\}$包含于$\{N_\infty \ge K\}$。所以
$$ \mathbb{P}(N_\infty \ge K) \ge \mathbb{P}(N_n \ge m_n / 2) \ge 1 - \frac{4 \operatorname{Var}(N_n)}{m_n^2} \to 1 , $$
并且对每个$K$，$\mathbb{P}(N_\infty \ge K) = 1$都成立。当$K \to \infty$时，事件$\{N_\infty \ge K\}$递减到$\{N_\infty = \infty\}$，因此该事件的概率为$1$。

第二部分中，指标$\mathbf{1}_{A_k}$两两独立，因此由@prop:indep-variance-pairwise
$$ \operatorname{Var}(N_n) = \sum_{k \le n} \mathbb{P}(A_k) \big(1 - \mathbb{P}(A_k)\big) \le m_n . $$
所以 $\operatorname{Var}(N_n) / m_n^2 \le 1 / m_n \to 0$，且第一部分适用。
:::

第一部分不需要任何独立性；它只需要计数$N_n$接近其均值。在@ex:indep-run-events中，程序计算了$c = 0.8$下计数的精确方差。比值$\operatorname{Var}(N_n) / m_n^2$在$n = 10^3$时为$0.228$，在$n = 10^4$时为$0.141$，在$n = 10^5$时为$0.087$，并降到$0$。下一个命题证明了这一点。

::: proposition prop:indep-runs-io (长度为$c \log_2 n$的连续段)
设$A_n$为@ex:indep-run-events中的事件。以概率$1$，当$c < 1$时$A_n$发生无穷多次，而当$c > 1$时只发生有限次。
:::

::: proof
对于$c > 1$，$\sum_n \mathbb{P}(A_n) \le \sum_n n^{-c} < \infty$，因此@thm:borel-cantelli-first适用。

设$c < 1$。事件$A_k$只依赖于窗口$[k, k + r_k - 1]$内的抛掷。对于$j, k \le n$，长度至多为$r_n$，因此，如果两个窗口满足$|j - k| \ge r_n$，它们就不相交。那么，由@thm:indep-grouping可知，$A_j$与$A_k$相互独立，并且$\operatorname{Cov}(\mathbf{1}_{A_j}, \mathbf{1}_{A_k}) = 0$。对于其他成对的情况，$\operatorname{Cov}(\mathbf{1}_{A_j}, \mathbf{1}_{A_k}) \le \mathbb{P}(A_j \cap A_k) \le \mathbb{P}(A_k)$。对每个$k$，满足$|j - k| < r_n$的指标$j$至多有$2 r_n - 1$个，所以
$$ \operatorname{Var}(N_n) = \sum_{j, k \le n} \operatorname{Cov}(\mathbf{1}_{A_j}, \mathbf{1}_{A_k}) \le (2 r_n - 1) \, m_n . $$
平均值的增长如同$n$的幂：$m_n \ge \frac12 \sum_{k=2}^{n} k^{-c} \ge \frac12 \int_2^{n} t^{-c} \, dt$，对于大的$n$，它至少是常数乘以$n^{1-c}$。并且$r_n \le c \log_2 n + 1$。因此$\operatorname{Var}(N_n) / m_n^2 \le (2 r_n - 1) / m_n \to 0$，且@thm:indep-borel-cantelli-pairwise的第一部分适用。
:::

## 最长连续段

设$L_n$为前$n$次抛掷中连续出现正面的最大长度。图示表明$L_n$接近$\log_2 n$。两个引理证明了这一点。

::: proposition prop:indep-longest-run (最长的连续正面)
对于公平抛掷，$L_n / \log_2 n \to 1$几乎必然成立。
:::

::: proof
固定$\varepsilon \in (0, 1)$。

上界。假设$L_n \ge (1 + \varepsilon) \log_2 n$对无穷多个$n$成立。对于每一个这样的$n$，从某个位置$k_n \le n$开始至少有$\lceil (1 + \varepsilon) \log_2 n \rceil$个正面的连续出现。由于$\log_2 k_n \le \log_2 n$，事件$A_{k_n}$在@ex:indep-run-events与$c = 1 + \varepsilon$中发生。随着$n$增大，这些连续段变长，从固定位置开始的连续段以概率$1$是有限的。因此，出现无穷多个不同的位置$k_n$，并且发生无穷多个$A_k$。由@prop:indep-runs-io可知，这发生的概率为$0$。所以$\limsup_n L_n / \log_2 n \le 1 + \varepsilon$几乎必然成立。

下界。设$\ell = \lceil (1 - \varepsilon) \log_2 n \rceil$，并将前$n$次抛掷分成$\lfloor n / \ell \rfloor$个互不相交、长度为$\ell$的块。若$L_n < \ell$，则没有一块全为正面。由@thm:indep-grouping，这些块相互独立，所以
$$ \mathbb{P}(L_n < \ell) \le (1 - 2^{-\ell})^{\lfloor n/\ell \rfloor} \le \exp\big( - 2^{-\ell} \lfloor n/\ell \rfloor \big) . $$
现在，对于大的$n$，有$2^{-\ell} \ge n^{-(1 - \varepsilon)} / 2$和$\lfloor n/\ell \rfloor \ge n / (2\ell)$，因此指数至多为$-n^{\varepsilon} / (4\ell)$。由于$\ell \le \log_2 n + 1$，这些界在$n$上求和是有限的。由@thm:borel-cantelli-first可知，几乎必然对所有大的$n$都有$L_n \ge (1 - \varepsilon) \log_2 n$。

取$j = 2, 3, \ldots$时的$\varepsilon = 1/j$；可数个概率为$1$的事件的交集，其概率为$1$。
:::

::: algorithm alg:indep-longest-run (最长的连续正面)
输入：抛掷结果$x_1, \ldots, x_n$，每个是正面或反面。

1. 令$\mathit{best} = 0$，$\mathit{cur} = 0$。
2. 对于$i$从$1$到$n$：如果$x_i$是正面，就把$1$加到$\mathit{cur}$上，并令$\mathit{best} = \max(\mathit{best}, \mathit{cur})$；否则令$\mathit{cur} = 0$。
3. 返回 $\mathit{best}$。

$L_n$的精确分布来自第一个反面的位置。设$q_n = \mathbb{P}(L_n < m)$。则当$n < m$时$q_n = 1$，当$n \ge m$时$q_n = \sum_{j=1}^{m} 2^{-j} q_{n-j}$：第一个反面在第$j \le m$个位置，前面有$j - 1$个正面，其概率为$2^{-j}$。
:::

```go file=examples/P3/zeroone/zeroone.go region=longest
best, cur := 0, 0
for _, h := range xs {
    if h {
        cur++ // the run that ends here grows by one
        best = max(best, cur)
    } else {
        cur = 0 // a tail ends the run
    }
}
return best
```

```go file=examples/P3/zeroone/zeroone.go region=norun
if m <= 0 {
    return 0
}
q := make([]float64, n+1)
for i := 0; i <= n; i++ {
    if i < m {
        q[i] = 1 // too short for a run of m heads
        continue
    }
    s, w := 0.0, 0.5
    for j := 1; j <= m; j++ {
        s += w * q[i-j] // j-1 heads, then the first tail at place j
        w /= 2
    }
    q[i] = s
}
return q[n]
```

::: example ex:indep-longest-run-numbers (数字中的最长连续序列)
该程序把递归计算结果与所有 $2^n$ 序列的个数进行核对，其中 $n \le 16$。对于 $n = 100$，精确均值为 $\mathbb{E}[L_{100}] = 5.9918$；用种子 $1$ 生成的 $20000$ 条模拟序列，平均值为 $5.9989$。$n = 10, 100, 1000$ 的精确均值分别为 $2.80$、$5.99$ 和 $9.30$；而 $\log_2 n$ 的相应数值分别为 $3.32$、$6.64$ 和 $9.97$。当 $n = 2^{20}$ 时，均值分别为 $19.33$、$\mathbb{P}(L_n \ge 23) = 0.061$ 和 $\mathbb{P}(L_n \le 17) = 0.135$。均值接近 $\log_2 n - \frac23$，且这种波动不随 $n$ 的增大而增大。

在三个长序列上，程序找到这些$L_n$的值：

| $n$ | 种子 $2$ | 种子 $3$ | 种子 $4$ | $\log_2 n$ |
| --- | --- | --- | --- | --- |
| $10^3$ | $10$ | $8$ | $9$ | $9.97$ |
| $10^4$ | $11$ | $12$ | $10$ | $13.29$ |
| $10^5$ | $17$ | $18$ | $18$ | $16.61$ |
| $10^6$ | $20$ | $18$ | $19$ | $19.93$ |
| $10^7$ | $32$ | $23$ | $22$ | $23.25$ |

种子为$2$的序列在第$4506908$次抛掷时结束了一段长度为$32$的正面连串。由并集界，$\mathbb{P}(L_{10^7} \ge 32) \le 10^7 \cdot 2^{-32} \approx 0.002$，因此这是罕见事件，并不与命题矛盾。比值$L_n / \log_2 n$趋近于$1$，而$L_n - \log_2 n$对每个$n$都保持几个单位的波动幅度。
:::

::: check chk:indep-borel-cantelli
1. 设$A_n$相互独立，且对$n \ge 2$有$\mathbb{P}(A_n) = 1/(n \log n)$。这些事件会发生无穷多次吗？
2. 在@thm:indep-borel-cantelli-pairwise的第1部分中，对所有$n$取$A_n = A$，且$\mathbb{P}(A) = \frac12$。计算$m_n$和$\operatorname{Var}(N_n) / m_n^2$。哪个假设不成立？
3. 在$10^9$次公平的抛硬币中，正面最长连串大约有多长？
:::
