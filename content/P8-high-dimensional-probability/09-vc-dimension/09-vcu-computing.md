---
title: 计算
---

对$\{1, \ldots, n\}$的有限子集类，增长函数和VC维就是有限的计数。

::: algorithm alg:vcu-dimension (有限类的增长函数与VC维)
1. 给定$\{1, \ldots, n\}$的一个非空子集类$\mathcal{A}$
2. 令$\Pi(k) = 0$对$k = 0, \ldots, n$成立，并令$d = 0$，$s = 0$
3. 对$\{1, \ldots, n\}$的每个子集$F$
4. | 设 $k = \lvert F \rvert$，并计算包含 $A \in \mathcal{A}$ 的不同集合 $A \cap F$；设 $t$ 为这个数
5. | 若 $t > \Pi(k)$，则设 $\Pi(k) = t$
6. | 若$t = 2^k$，将$1$加到$s$上，并设$d = k$若$k > d$
7. 返回$\Pi$、$d$和被破碎（打散）的集合的个数$s$
:::

第4步对每个类运行$2^n$次，因此代价的阶为$2^n \lvert \mathcal{A} \rvert$。对于维数，只需考察满足$2^{\lvert F \rvert} \le \lvert \mathcal{A} \rvert$的集合$F$，因为更小的类无法破碎$F$。对于平面上一般位置的十个点，以及半平面切出的$92$个子集，程序求得$d = 3$、$\Pi(4) = 14$和$s = 176$。这里，每个至多含三个点的集合都被破碎，因此$s$是@eq:vcu-sauer中的完整总和。@lem:vcu-pajor只要求$s \ge 92$。

## 最大误差

对于半直线以及在$[0, 1]$上的均匀分布，函数$F_N(t) - t$在样本点处向上跳跃，在样本点之间下降。因此它的最大值在样本点处取得，下确界是某个样本点处（或$0$）的左极限。

```go file=examples/P8/vc/vc.go region=halfline
// HalfLineError returns the supremum over t of |F_n(t) - t|, where F_n(t) is
// the share of the points xs of [0, 1] in (-infinity, t]. It sorts xs.
func HalfLineError(xs []float64) float64 {
    slices.Sort(xs)
    n, worst := float64(len(xs)), 0.0
    for i, x := range xs {
        worst = max(worst, float64(i+1)/n-x, x-float64(i)/n)
    }
    return worst
}
```

对于半平面以及$\mathbb{R}^2$上的标准高斯分布，当$\lvert u \rvert = 1$时，事件$\{x : \langle u, x \rangle > t\}$的概率只取决于$t$。考察所有切出一个固定样本子集的半平面，寻找最大或最小的$t$。对于固定的$u$，最优直线经过一个样本点$p$，因此$t = \langle u, p \rangle$。现在让直线绕$p$旋转。在最优方向上，$u$平行于$p$，或者直线经过第二个样本点。因此只需考察经过两个样本点的直线，以及经过一个点$p$且垂直于$p$的直线。函数`HalfPlaneError`以$N^2 \log N$阶的代价完成这一任务。@exr:vcu-table要求给出一张表。

## 样本上的拉德马赫平均

$r(\mathcal{F}(X))$的值@def:vcu-rademacher只用到样本和符号。因此，程序可以把许多次符号抽取上的平均作为它的估计。在$\lvert f \rvert \le 1$的条件下，改变一个符号至多使上确界变化$\frac2N$，所以由@prop:mart-azuma，当$N$很大时，一次抽取就已经接近平均值。对于平面上服从标准高斯分布的$100$个点和所有半平面，$1{,}000$次符号抽取的平均为$0.130$。由@eq:vcu-one-sided并取$c(100) = 9{,}902$，得到的界为$0.429$。

所以用户可以从数据中计算误差的上界。这一思想源于 Vladimir Koltchinskii [@koltchinskii2001] 以及 Peter Bartlett 和 Shahar Mendelson [@bartlettmendelson2002]。

::: proposition prop:vcu-data (来自数据的界) {lean="none: Mathlib has no Rademacher complexity"}
设$\mathcal{F}$服从上确界法则，其中$0 \le f \le 1$对$f \in \mathcal{F}$成立，并设$0 < \delta < 1$。则在不小于$1 - \delta$的概率下
$$ \sup_{f \in \mathcal{F}} (P_N f - Pf) \le 2 \, r(\mathcal{F}(X)) + 3 \sqrt{\frac{2 \log(2/\delta)}{N}} . $$ {#eq:vcu-data}
:::

::: proof
取$t = \sqrt{2 \log(2/\delta)/N}$，使得$e^{-Nt^2/2} = \frac\delta2$。由@prop:vcu-tail和@thm:vcu-symmetrization，左边小于$2R_N(\mathcal{F}) + t$，除非发生概率至多为$\frac\delta2$的事件。改变一个点$X_i$至多使$r(\mathcal{F}(X))$改变$\frac1N$。因此由@prop:mart-azuma得到$r(\mathcal{F}(X)) > R_N(\mathcal{F}) - t$，除非发生概率至多为$\frac\delta2$的事件。在这两个事件都不发生时，左边至多为$2r(\mathcal{F}(X)) + 3t$。
:::

这个界不需要VC维，并且能适应分布$P$。

::: check chk:vcu-computing
1. 对于$\{1, 2, 3\}$的所有子集构成的类，@alg:vcu-dimension返回什么？
2. 对点$0.2$、$0.5$和$0.9$，计算`HalfLineError`的结果。
3. 当$N = 10{,}000$和$\delta = 0.05$时，@eq:vcu-data的最后一项有多大？
:::
