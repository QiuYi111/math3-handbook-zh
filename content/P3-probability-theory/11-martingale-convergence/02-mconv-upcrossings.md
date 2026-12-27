---
title: 上穿
---

实数序列在$[-\infty, \infty]$中不收敛，当且仅当它的$\liminf$小于它的$\limsup$。此时它们之间存在有理数$a < b$，序列会无穷多次地从低于$a$变为高于$b$。杜布的想法是数出这些穿越，并证明鞅只会有限次穿越。

## 计算上穿次数

::: definition def:mconv-upcrossing (上穿)
设$a < b$和$x_0, x_1, \ldots$为实数。令$\tau_0 = -1$，并对$j \ge 1$，
$$ \sigma_j = \min\{k > \tau_{j-1} : x_k \le a\} , \qquad \tau_j = \min\{k > \sigma_j : x_k \ge b\} , $$
其中$\min \emptyset = \infty$。每一对$\sigma_j < \tau_j < \infty$都是对$[a, b]$的一个**上穿**。到时刻$n$为止的上穿次数为$U_n[a, b] = \max\{j : \tau_j \le n\}$，其中$\max \emptyset = 0$。
:::

序列$0, 1, 2, 1, 0, 2$在$[\frac12, 2]$上有两次上穿，而$3, 0, 1, 0, 1$没有上穿。对于适应过程$(X_n)$，$\sigma_j$和$\tau_j$都是停时，因为停时之后，$X$首次进入一个Borel集的时刻是停时。函数`Upcrossings`统计`examples/P3/mconv`中这些上穿的次数。

::: algorithm alg:mconv-upcrossings (统计上穿次数)
```go file=examples/P3/mconv/mconv.go region=upcrossings
// Upcrossings counts the completed upcrossings of [a, b] by the path x. An
// upcrossing starts at a time when the path is at most a, and it ends at the
// first later time when the path is at least b.
func Upcrossings(x []float64, a, b float64) int {
    count, below := 0, false
    for _, v := range x {
        if !below && v <= a {
            below = true
        } else if below && v >= b {
            count++
            below = false
        }
    }
    return count
}

```
:::

## 低价买入策略

设想$X_n$为一股股票的价格。一名交易员在价格不超过$a$时买入一股，当价格首次达到$b$时卖出。然后她等待价格回落至$a$。她在时间$k$的持仓是
$$ H_k = \sum_{j \ge 1} \mathbf{1}\{\sigma_j < k \le \tau_j\} . $$
事件$\{\sigma_j < k \le \tau_j\} = \{\sigma_j \le k - 1\} \setminus \{\tau_j \le k - 1\}$属于$\mathcal{F}_{k-1}$，所以$H$是可预测的，取值在$\{0, 1\}$中。每次完成的上穿至少获得$b - a$。若她在时刻$n$持有一股，未平仓的交易已获得$X_n - X_{\sigma_j} \ge X_n - a$。所以
$$ (H \cdot X)_n \ge (b - a) \, U_n[a, b] - (X_n - a)^- . $$ {#eq:mconv-strategy}
@fig:mconv-upcrossings展示了一条路径及其上穿点，以及交易者的收益。

::: figure fig:mconv-upcrossings {fig=p3-mconv-upcrossings width=1.0 panels=2}
用 numpy 种子$10$生成的、共$200$步的公平随机游走上的“低价买入”策略，参数为$a = -2$和$b = 2$。（a）路径，阴影为持股时段。每段以$b$结束的阴影区间是一次上穿。（b）交易者的收益$(H \cdot X)_n$（粗线），以及@eq:mconv-strategy给出的下界$(b - a) U_n - (X_n - a)^-$（细线）。
:::

## 多布上穿不等式

对于鞅，该策略的平均收益为$0$（@thm:mart-transform），因此@eq:mconv-strategy用未平仓交易的平均亏损来约束上穿的平均次数。

::: theorem thm:mconv-upcrossing (多布上穿不等式)
设$(X_n)$为子鞅且$a < b$。则对每个$n$，
$$ (b - a) \, \mathbb{E}\big[U_n[a, b]\big] \le \mathbb{E}\big[(X_n - a)^+\big] - \mathbb{E}\big[(X_0 - a)^+\big] . $$ {#eq:mconv-upcrossing}
:::

::: proof
设$Y_n = (X_n - a)^+$。函数$x \mapsto (x - a)^+$是凸且不减的，因此$(Y_n)$是鞅下过程（@prop:mart-convex）。过程$X$至多为$a$，当且仅当$Y = 0$；至少为$b$，当且仅当$Y \ge b - a$。所以$Y$在区间$[0, b - a]$上有相同的时刻$\sigma_j, \tau_j$，且持股过程相同，为$H$。对于$Y$，未平仓交易已获得$Y_n - Y_{\sigma_j} = Y_n \ge 0$，所以对$Y$有@eq:mconv-strategy，由此得到$(H \cdot Y)_n \ge (b - a) U_n[a, b]$。

过程$1 - H$是可预测的，取值在$\{0, 1\}$中，因此$((1 - H) \cdot Y)_n$是鞅下过程，从$0$开始（@thm:mart-transform），其期望为$\ge 0$。由于$(H \cdot Y)_n + ((1 - H) \cdot Y)_n = Y_n - Y_0$，
$$ (b - a) \, \mathbb{E}\big[U_n[a, b]\big] \le \mathbb{E}\big[(H \cdot Y)_n\big] \le \mathbb{E}[Y_n - Y_0] . \qquad \square $$
:::

这就是**上穿不等式**。界只依赖于终点$X_n$。对于$a = 0$和$b = 2$的公平随机游走，在$n = 100$处的界为$\frac12 \mathbb{E}[S_{100}^+] = \frac14 \mathbb{E}\lvert S_{100} \rvert = 1.9897$，取自第10章的值$7.9589$。Go 函数`WalkUpcrossings`用种子$4$运行$200\,000$条路径，求得均值$1.9875$。这里边界取等号。随机游走每步移动$1$，所以永远不会越过$a$或$b$；在偶数时刻，未平仓的交易会结束于$\le 0$。对于$[-2, 2]$，均值为$0.7445$，界为$\frac14 \big(\mathbb{E}[(S_{100} + 2)^+] - 2\big) = 0.7648$。@fig:mconv-strategy在$10\,000$条路径上展示了证明的两边：策略收益的平均为$0$，上穿的平均次数在每个$n$处都不超过界。

::: figure fig:mconv-strategy {fig=p3-mconv-strategy width=1.0 panels=2}
兰兰的@fig:mconv-upcrossings策略，在$10\,000$条$200$步的公平随机游走上运行，numpy 种子为$11$，参数为$a = -2$和$b = 2$。（a）最终收益$(H \cdot X)_{200}$，其均值$0.02$用虚线表示。每次上穿增加$4$，而一笔未平仓交易可能亏损更多。（b）每隔$10$步的$U_n[-2, 2]$均值（点）和界$\frac14 \big(\mathbb{E}[(S_n + 2)^+] - 2\big)$（曲线）。在$n = 200$处，它们分别为$1.1509$和$1.1728$。
:::

::: check chk:mconv-upcrossings
1. 计算$[0, 1]$被$0, 2, -1, 1, 1, 0, 3, 1$上穿的次数。
2. 设$(X_n)$为一个鞅，且满足$\lvert X_n \rvert \le 1$。对每个$n$，给出$\mathbb{E}\big[U_n[-\frac12, \frac12]\big]$的上界。
3. 为何证明中使用$Y_n = (X_n - a)^+$而非$X_n$？
:::
