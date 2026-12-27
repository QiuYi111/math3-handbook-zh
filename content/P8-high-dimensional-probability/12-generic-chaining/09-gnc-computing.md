---
title: 计算
---

$\gamma_2$的上界只需要一个好的序列。下面的方法像@alg:chn-dudley一样是贪心的，但下一个中心是当前总和最大的那个点。

::: algorithm alg:gnc-partition (贪心划分序列)
1. 给定点$t_1, \ldots, t_V$和距离$d$
2. 令$c_1$为到其余各点最大距离最小的点，并令$T_0 = \{c_1\}$
3. 对每个点$t$，设$c(t) = c_1$和$s(t) = d(t, c_1)$
4. 对$m = 1, 2, \ldots$，当存在某个$d(t, c(t)) > 0$时做
5. | 集合 $T_m = T_{m-1}$
6. | 虽然$\lvert T_m \rvert < 2^{2^m}$且某些$d(t, c(t)) > 0$做
7. | | 设点$q$的坐标为$d(q, c(q)) > 0$，且其$s(q) + 2^{m/2} d(q, c(q))$值最大
8. | | 设 $c' = c(q)$；对每个 $t$ 满足 $c(t) = c'$ 且 $d(t, q) < d(t, c(t))$，定义 $c(t) = q$
9. | | 将 $q$ 加到 $T_m$ 上
10. | 将每个 $t$ 的 $2^{m/2} d(t, c(t))$ 加到 $s(t)$ 上
11. 返回 $Q = \max_t s(t)$
:::

中心同为$c(t)$的点组成一部分，第8步把一部分分成两部分。因此下一层的划分细分上一层的每一部分。集合$T_m$构成容许序列，且$d(t, T_m) \le d(t, c(t))$。于是
$$ \gamma_2(T, d) \le Q , \qquad w(T) \le 5 \, Q $$ {#eq:gnc-computing}
对于有$V$个点的$T \subset \mathbb{R}^n$，没有任何保证使$Q$至多是$\gamma_2(T, d)$的常数倍。第12.4节的方法有这样的保证，但需要对许多子集$H$计算$F(H)$。每个新中心耗费$V$次距离计算，所以代价约为$V^2$。程序把第6到第10步放在一个函数里。

```go file=examples/P8/generic/generic.go region=level

// Level cuts parts until the partition has size parts or all distances from
// the centres are 0. Then it adds weight times the distance to each sum.
func (p *Cut) Level(size int, weight float64) {
    for len(p.centres) < size {
        c, most := -1, 0.0
        for t, d := range p.away {
            if v := p.sum[t] + weight*d; d > 0 && v > most {
                c, most = t, v
            }
        }
        if c < 0 {
            break
        }
        old := p.part[c]
        for t := range p.part {
            if d := p.dist(t, c); p.part[t] == old && d < p.away[t] {
                p.part[t], p.away[t] = c, d
            }
        }
        p.centres = append(p.centres, c)
    }
    for t, d := range p.away {
        p.sum[t] += weight * d
    }
}
```

对第12.1节中的点，该方法恰好找到@ex:gnc-first-points中的集合$T_m$。第一个中心是$t_n$，之后按$k$的顺序取点。表中的第一个和对所有$n$都保持在$5.8$以下。第二个和没有上界，但只按$\log \log n$增长。

| $n$ | $\sup_t \sum_m 2^{m/2} d(t, T_m)$ | $\sum_m \sup_t 2^{m/2} d(t, T_m)$ |
|---|---|---|
| $10$ | $2.05$ | $2.34$ |
| $1{,}000$ | $3.83$ | $4.85$ |
| $100{,}000$ | $4.53$ | $6.19$ |

第二个表列出了第10.9节中$\mathbb{R}^n$里的$200$个高斯点，以及第12.1节的前$200$个点。均值来自$10{,}000$个样本，最后一行的均值则由积分得到。

| 集合 | @alg:chn-dudley的熵和 | @alg:gnc-partition的$Q$ | $w(T)$ |
|---|---|---|---|
| 高斯点，$n = 2$ | $5.58$ | $6.91$ | $3.38$ |
| 高斯点，$n = 5$ | $8.53$ | $13.21$ | $5.64$ |
| 高斯点，$n = 20$ | $18.15$ | $28.37$ | $12.46$ |
| 第12章第1节，$200$点 | $2.20$ | $2.87$ | $1.32$ |

对这些小集合，带常数$4 \sqrt2$的熵和给出的界与$5Q$一样好，甚至更好。对于@exr:gnc-computing中的$50$个随机集合，比值$Q/w(T)$在$1.2$和$2.3$之间。

::: check chk:gnc-computing
1. 对直线上的点$0, 1, 3$，手工运行@alg:gnc-partition。
2. 其中两个点的距离可以为$0$。为什么这种情况下方法也会停止？
:::
