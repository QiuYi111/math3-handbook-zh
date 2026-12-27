---
title: 一个积分对应三个和
---

取 $[0, t]$ 的一个划分 $0 = t_0 < \dots < t_n = t$，记为 $\Delta_k = B(t_{k+1}) - B(t_k)$，令 $m_k = (t_k + t_{k+1})/2$ 为第 $k$ 个区间的中点时间。$\int_0^t B \, dB$ 的三个自然和分别在左端点、中点和右端点处取值：$B$
$$ L_n = \sum_{k=0}^{n-1} B(t_k) \Delta_k , \qquad M_n = \sum_{k=0}^{n-1} B(m_k) \Delta_k , \qquad R_n = \sum_{k=0}^{n-1} B(t_{k+1}) \Delta_k . $$
对有限变差的连续函数$g$，这三个和都趋于斯蒂尔杰斯积分$\int_0^t g \, dg = g(t)^2/2 - g(0)^2/2$（@def:bv-rs-integral）。确实，任意两个这样的和之差，至多为$g$在划分某一区间上的最大变化乘以$g$的变差，而这个界趋于$0$。对布朗路径，它们有三个不同的极限。

由$B(t_{k+1})^2 - B(t_k)^2 = 2 B(t_k) \Delta_k + \Delta_k^2$和$R_n = L_n + \sum_k \Delta_k^2$可知，
$$ L_n = \frac{B_t^2 - \sum_k \Delta_k^2}{2} , \qquad R_n = \frac{B_t^2 + \sum_k \Delta_k^2}{2} . $$ {#eq:itoi-left-identity}
由@thm:brown-quadratic-variation，当网格趋于$0$时，$\sum_k \Delta_k^2 \to t$在$L^2$中成立。因此$L_n \to (B_t^2 - t)/2$与$R_n \to (B_t^2 + t)/2$在$L^2$中成立。它们的差是二次变差；对有限变差的函数，它是$0$，而在这里它是$t$。这给出了路径具有无限变差（@prop:bpth-infinite-variation）的另一个证明。

对于中点求和，在每个区间的$m_k$处将其分开：
$$ B(m_k) \Delta_k = B(t_k)(B(m_k) - B(t_k)) + B(m_k)(B(t_{k+1}) - B(m_k)) + (B(m_k) - B(t_k))^2 . $$
前两项构成在加入中点后的划分下的左和，其趋近于$(B_t^2 - t)/2$。平方的均值为$\sum_k (t_{k+1} - t_k)/2 = t/2$，方差为$\sum_k (t_{k+1} - t_k)^2/2$，其趋近于$0$。因此$M_n \to B_t^2/2$在$L^2$中成立。
$$ L_n \to \frac{B_t^2 - t}{2} , \qquad M_n \to \frac{B_t^2}{2} , \qquad R_n \to \frac{B_t^2 + t}{2} . $$ {#eq:itoi-three-limits}

哪个极限应该是积分？左端和是一个鞅（@prop:brown-martingales），均值为$0$。原因在求和式中看得很清楚：$B(t_k)$在时间$t_k$时已知，随后的增量$\Delta_k$与$\mathcal{F}_{t_k}$独立，均值为$0$。因此，$L_n$的每一项在给定$\mathcal{F}_{t_k}$下的条件均值为$0$，$L_n$是鞅变换。在游戏中，$B(t_k)$是在看到下一个增量之前下的注；右端和是在看到之后下的注。中点和的极限$B_t^2/2$均值为$t/2$，不是鞅，但满足普通微积分的法则。伊藤积分取左端点，第2.7节再次取中点，即斯特拉托诺维奇积分。

同样的选择也出现在交易中。设$B$表示股价，交易者在区间$(t_k, t_{k+1}]$内持有$\xi_k$股。该区间内的收益为$\xi_k \Delta_k$，总收益为$\sum_k \xi_k \Delta_k$。交易者在时间$t_k$利用当时的信息选择$\xi_k$，因此$\xi_k$是$\mathcal{F}_{t_k}$-可测的。若规则用到$B(t_{k+1})$，就是利用未来信息交易。因此收益是左和；交易越频繁，其极限就是伊藤积分。取$\xi_k = B(t_k)$时，交易者在价格高时持有更多股份，而@eq:itoi-left-identity把收益$L_n$分成两部分。第一部分是最终价格平方的一半；第二部分被减去，是平方增量之和的一半。第二部分不会随交易变频繁而消失，它趋于$t/2$。这是“涨后买入、跌后卖出”规则的代价。若能看见区间右端价格的交易者，可获得$R_n$的收益，其优势$R_n - L_n$趋于$t$。第11章用这种收益模型，以股票价格代替$B$。

::: example ex:itoi-three-sums (一条路径上的三个和)
该程序`examples/P6/itointegral`在$2000$等步长的$[0, 1]$上采样一条路径，并计算$n = 10$、$100$和$1000$等区间的三个和。在这条路径上，$B_1 = -0.0520$，极限@eq:itoi-three-limits分别为$-0.4986$、$0.0014$和$0.5014$。

| $n$ | $L_n$ | $M_n$ | $R_n$ |
| --- | --- | --- | --- |
| $10$ | $-0.2737$ | $-0.0719$ | $0.2764$ |
| $100$ | $-0.3900$ | $-0.0779$ | $0.3927$ |
| $1000$ | $-0.4802$ | $0.0216$ | $0.4829$ |

差距$R_n - L_n = \sum_k \Delta_k^2$趋于$1$，而$M_n$趋于$B_1^2/2$（@fig:itoi-three-sums）。在许多路径上，无论$n$取何值，这些和的均值都是$0$、$1/2$和$1$；@exr:itoi-three-sums-mc求出了它们的离散程度。
:::

计算三个和的循环在每个区间的左端、中点和右端读取路径：

```go file=examples/P6/itointegral/itointegral.go region=sums
for k := 0; k < n; k++ {
    lo, hi := b[k*m], b[(k+1)*m]
    d := hi - lo          // the increment B(t_{k+1}) - B(t_k)
    left += lo * d        // read at the left end t_k
    mid += b[k*m+m/2] * d // read at the time midpoint
    right += hi * d       // read at the right end t_{k+1}
}
```

::: check chk:itoi-opening
1. 求$[0, t]$的划分所对应的$\mathbb{E} R_n$。
2. 在一条有$B(0) = 0$、$B(1/2) = 1$和$B(1) = 2$的路径上，计算$n = 1$在$[0, 1]$上的三个和。
:::
