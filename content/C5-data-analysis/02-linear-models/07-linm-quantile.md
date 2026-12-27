---
title: 分位数回归
---

最小二乘法在每个$x$处拟合$y$的均值。担心买到劣质汽车的买家想要在某一重量下90%的汽车能达到的燃油经济性，也就是每个$x$处$y$的分位数。本节用最小化点为分位数的损失来拟合它，并使用C4第5章的线性规划。

## 查验损失

中位数最小化$\sum_i \lvert y_i - q \rvert$（@prop:desc-median-minimizes）。为了得到其他分位数，我们把绝对值倾斜。

::: definition def:linm-check-loss (检查损失)
设$0 < \tau < 1$。水平$\tau$处的**检查损失**为
$$ \rho_\tau(u) = u \bigl( \tau - \mathbf{1}[u < 0] \bigr) = \begin{cases} \tau u , & u \ge 0 , \\ (\tau - 1) u , & u < 0 . \end{cases} $$ {#eq:linm-check}
它也称为弹球损失。
:::

::: lean def:linm-check-loss
:::

对于$\tau = 1/2$，它是$\lvert u \rvert / 2$。记$u^+ = \max(u, 0)$和$u^- = \max(-u, 0)$，则$\rho_\tau(u) = \tau u^+ + (1 - \tau) u^-$：位于拟合线上方的点每单位代价为$\tau$；位于拟合线下方的点每单位代价为$1 - \tau$。

::: theorem thm:linm-quantile-minimizer (分位数最小化检查损失)
设$y_1, \ldots, y_n$为实数，其顺序统计量为$y_{(1)} \le \cdots \le y_{(n)}$，设$0 < \tau < 1$，且设$f(q) = \sum_i \rho_\tau(y_i - q)$。
1. 数$q$最小化$f$当且仅当$\#\{i : y_i < q\} \le n\tau \le \#\{i : y_i \le q\}$。
2. 样本分位数$y_{(\lceil n\tau \rceil)}$（@def:desc-sample-quantile）最小化$f$。若$n\tau$不是整数，则它是唯一的最小值点。若$n\tau = k$是整数，则最小值点为区间$[y_{(k)}, y_{(k+1)}]$。
:::

::: proof
1. 每一项$q \mapsto \rho_\tau(y_i - q)$都是凸的、分段线性的：当$q < y_i$时斜率为$-\tau$，当$q > y_i$时斜率为$1 - \tau$。所以$f$是凸的，且处处有单侧导数。当$q$向右移动时，满足$y_i \le q$的项以速率$1 - \tau$增长，满足$y_i > q$的项以速率$\tau$减小。所以
$$ f'_+(q) = (1 - \tau)\, \#\{y_i \le q\} - \tau\, \#\{y_i > q\} = \#\{y_i \le q\} - n\tau , $$
同样地，$f'_-(q) = \#\{y_i < q\} - n\tau$。一元凸函数在$q$处取得最小值当且仅当$f'_-(q) \le 0 \le f'_+(q)$，这正是第1项的条件。按照C4第二章的说法，$0$是$f$在$q$处的次梯度。
2. 设$k = \lceil n\tau \rceil$，$q = y_{(k)}$。低于$q$的值至多有个数$k - 1 < n\tau$，不超过$q$的值至少有$k \ge n\tau$个，所以第 1 条成立。如果两点$q < q'$都使函数取到最小值，那么$f$在$[q, q']$上为常数，所以$f'_+(r) = 0$，其中$r$介于两点之间，且$n\tau = \#\{y_i \le r\}$是整数。如果$n\tau = k$，那么第 1 条恰好对$q$成立：低于它的值至多有$k$个，不超过它的值至少有$k$个，也就是$q$，即$[y_{(k)}, y_{(k+1)}]$。
:::

::: lean thm:linm-quantile-minimizer
:::

对于392辆汽车，燃油经济性在水平0.1、0.5和0.9处的样本分位数分别为14.0、22.5和34.2英里/加仑。对于$\tau = 1/2$，$n\tau = 196$，因此从$y_{(196)} = 22.5$到$y_{(197)} = 23.0$的每个$q$都是最小值点。

## 回归分位数

把常数$q$换成线性函数$x_i^{\mathsf T} \beta$。以下式子的最小值点
$$ F_\tau(\beta) = \sum_{i=1}^{n} \rho_\tau(y_i - x_i^{\mathsf T} \beta) $$ {#eq:linm-quantile-objective}
就是水平$\tau$处的回归分位数；拟合它即**分位数回归** [@koenker1978]。当$\tau = 1/2$时，它就是最小绝对偏差。目标函数是凸的、分段线性的，因此它是一个线性规划。

::: theorem thm:linm-quantile-lp (分位数回归是一个线性规划问题。)
设$X$是秩为$p$的$n \times p$，设$y \in \mathbb{R}^n$，再设$0 < \tau < 1$。
1. $F_\tau$的最小值等于线性规划的最小值
$$ \min_{\beta, u, v}\ \tau\, \mathbf{1}^{\mathsf T} u + (1 - \tau)\, \mathbf{1}^{\mathsf T} v \quad \text{subject to} \quad X\beta + u - v = y ,\ u \ge 0 ,\ v \ge 0 , $$ {#eq:linm-quantile-lp}
$\beta$自由。向量 $\beta$在 $F_\tau$最小时，当且仅当 $(\beta, r^+, r^-)$解 @eq:linm-quantile-lp，其中 $r = y - X\beta$及各部分按分量取值。
2. $F_\tau$存在一个最小化点$\beta$，使得$y_i = x_i^{\mathsf T} \beta$对$p$个索引$i$成立，这些索引的行$x_i$线性无关。
:::

::: proof
1. 设 $(\beta, u, v)$ 可行且 $r = y - X\beta$。则 $u = r + v \ge r$ 且 $u \ge 0$，因此 $u \ge r^+$。同样地，$v \ge r^-$。因此目标值至少为 $\tau \mathbf{1}^{\mathsf T} r^+ + (1 - \tau) \mathbf{1}^{\mathsf T} r^- = F_\tau(\beta)$，当且仅当 $u = r^+$ 和 $v = r^-$ 可行时取等。因此该规划的最优值为 $\min_\beta F_\tau(\beta)$，其解为三元组 $(\beta, r^+, r^-)$，其中 $\beta$ 是 $F_\tau$ 的极小化点。
2. 存在极小化点：由$m = \min(\tau, 1 - \tau)$得$F_\tau(\beta) \ge m (\lVert X\beta \rVert_1 - \lVert y \rVert_1)$，当$\lVert \beta \rVert$趋于$\infty$时，因为$X$的秩为$p$。

设$\beta$为一个极小值点，$r = y - X\beta$和$Z = \{i : r_i = 0\}$。假设行$x_i$与$i \in Z$不能张成$\mathbb{R}^p$。取$\delta \ne 0$垂直于所有这些行。由于$X\delta \ne 0$，存在某个$i \notin Z$满足$x_i^{\mathsf T} \delta \ne 0$。沿$\beta + t\delta$，残差为$r_i - t\, x_i^{\mathsf T} \delta$。在$Z$中的残差保持为0，其余残差保持其符号，直到其中一个变为0，发生在最小的$t^*$处。在一小负倍数的$t^*$与$t^*$之间，$F_\tau(\beta + t\delta)$关于$t$是仿射的，且在内部点0处取得最小值，因此为常数。所以$\beta + t^*\delta$是一个极小值点，多了一个零残差，出现在原来行张成空间之外的一行上。经过至多$p$步后，行$Z$张成$\mathbb{R}^p$。
:::

::: lean thm:linm-quantile-lp
:::

对于一条直线，通过两个点的$\binom{n}{2}$条直线中有一条是最优的，这是一种缓慢但精确的检验方法。在@def:lpsx-standard-form的标准形式中，基本可行解就是这些拟合，最多相差退化情形，而@thm:lpsx-fundamental指出其中必有一个是最优的。

如果$X$有一列全为一，可将最优$\beta$的截距上下移动。如同@thm:linm-quantile-minimizer的证明，单侧导数$\#\{r_i \le 0\} - n\tau \ge 0$和$\#\{r_i < 0\} - n\tau \le 0$给出
$$ \#\{i : y_i < x_i^{\mathsf T} \beta\} \ \le\ n\tau\ \le\ \#\{i : y_i \le x_i^{\mathsf T} \beta\} . $$ {#eq:linm-quantile-count}

根据对偶定理（@thm:lpsx-duality），@eq:linm-quantile-lp的对偶问题具有相同的最优值，该最优值由@exr:linm-quantile-dual从@def:lpsx-dual导出：
$$ \max_{d}\ y^{\mathsf T} d \quad \text{subject to} \quad X^{\mathsf T} d = 0 ,\quad \tau - 1 \le d_i \le \tau . $$ {#eq:linm-quantile-dual}
由$a = d + (1 - \tau) \mathbf{1}$可知，约束条件为$X^{\mathsf T} a = (1 - \tau) X^{\mathsf T} \mathbf{1}$和$0 \le a_i \le 1$。根据对偶松弛性（@prop:lpsx-complementary-slackness），当点位于拟合线之上时，$a_i$的值为1，当点位于拟合线之下时，其值为0。作为$\tau$的函数，这些是回归秩分数，而对于$X = \mathbf{1}$，它们携带了$y_i$的秩。

::: algorithm alg:linm-quantile (用单纯形法进行分位数回归)
**输入：** 秩为$p$的$X$，$y$，以及水平$\tau$∈$(0, 1)$。

1. 令$\beta = \beta^+ - \beta^-$，其中$\beta^\pm \ge 0$。则@eq:linm-quantile-lp是标准形式，变量为$(\beta^+, \beta^-, u, v) \ge 0$，矩阵$n \times (2p + 2n)$为$A = [X, -X, I, -I]$，右端项为$y$，成本为$(0, 0, \tau \mathbf{1}, (1 - \tau) \mathbf{1})$。
2. 做最小二乘拟合，把残差平移其$\tau$分位数。按平移后残差从小到大的顺序排列各行。如果某行与已保留各行正交的部分超过自身长度的$0.1$，就保留该行，直到保留$p$行为止。
3. 设$\beta$为通过保留行得到的拟合。第一个基中，对每个$j$，按$\beta_j$的符号取$\beta_j^+$或$\beta_j^-$列；对其他各行，按$y_i - x_i^{\mathsf T} \beta$的符号取$u_i$或$v_i$列。这个基可行，其矩阵可逆，因为保留的行线性无关。
4. 用Dantzig规则从该基出发运行修正单纯形法（@alg:lpsx-revised）。

**输出：**$\beta = \beta^+ - \beta^-$，位于拟合直线上的行，对偶$a = d + (1 - \tau) \mathbf{1}$以及主元个数。
:::

Go 代码构建第 1 步的程序，然后调用`examples/C4/simplex`中的`simplex.Revised`。

```go file=examples/C5/linmodel/linmodel.go region=quantile-lp
A := make([][]float64, n) // [X  -X  I  -I]
for i := range A {
    A[i] = make([]float64, 2*p+2*n)
    for j := 0; j < p; j++ {
        A[i][j], A[i][p+j] = X.At(i, j), -X.At(i, j)
    }
    A[i][2*p+i], A[i][2*p+n+i] = 1, -1
}
cost := make([]float64, 2*p+2*n)
for i := 0; i < n; i++ {
    cost[2*p+i], cost[2*p+n+i] = tau, 1-tau
}
```

## 汽车

对于以千磅为单位的重量对应的燃油经济性，三个水平给出如下拟合结果，绘制于@fig:linm-quantile中。

| $\tau$ | 直线 | $F_\tau$ | 主元步数 | 直线上的汽车 | 下方 |
| --- | --- | --- | --- | --- | --- |
| 0.1 | $35.951 - 5.825\, x$ | 244.273 | 26 | 兰兰 Pinto（后驱），普利茅斯 Volare Premier V8 | 38 |
| 0.5 | $44.103 - 7.105\, x$ | 636.552 | 23 | 兰兰 Fury 豪华轿车，斯巴鲁 DL | 195 |
| 0.9 | $55.456 - 8.858\, x$ | 328.227 | 19 | 兰兰的福特乡村车，标致504 | 352 |

在所有76,636对汽车中搜索，找到同样三条直线，每条都是唯一的最优对。计数满足@eq:linm-quantile-count：$38 \le 39.2 \le 40$，$195 \le 196 \le 197$和$352 \le 352.8 \le 354$。

::: figure fig:linm-quantile {fig=c5-linm-quantile width=0.85}
燃油经济性相对于重量的回归分位数线，分别在$\tau = 0.1$、$0.5$和$0.9$处，392辆汽车中分别有38、195和352辆位于其下方。这些线在左侧分开，在右侧靠拢。在2000磅处最上方的线比最低的高13.4英里/加仑，在5000磅处比最低的高4.3英里/加仑。
:::

这些线条不平行。这是@sec:linm-diagnostics的逐渐扩大，而在没有方差模型的情况下可以观察到：轻型汽车的燃油经济性差异远大于重型汽车。

中位数回归线比最小二乘线$46.217 - 7.647\, x$更平缓：在 2000 磅处，它给出每加仑 29.89 英里，而最小二乘线给出 30.92。残差为正且较大的轻型车把均值拉高了，而有 209 辆车位于最小二乘线下方。

本章未涉及广义线性模型，例如第5章的logistic模型，以及平滑样条。

::: check chk:linm-quantile
1. 计算 $\rho_{0.9}(2)$ 和 $\rho_{0.9}(-2)$。
2. 对于数据 1, 2, 3, 4, 5 和 $\tau = 0.3$，求 $\sum_i \rho_\tau(y_i - q)$ 的所有最小化点。
3. 一条经过100个点的分位数线，在$\tau = 0.25$时有3个点在其上。最多有多少个点可以在其下方？
:::
