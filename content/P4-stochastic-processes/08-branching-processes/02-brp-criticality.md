---
title: 临界状态
---

::: definition def:brp-offspring (后代分布)
分支过程的**后代分布**是单个个体子女数$\xi$的分布律$(p_k)_{k \ge 0}$。记作
$$ f(s) = \sum_{k=0}^{\infty} p_k s^k \quad (0 \le s \le 1) , \qquad m = f'(1) = \mathbb{E}[\xi] \in [0, \infty] , \qquad \sigma^2 = \operatorname{Var}(\xi) \text{ if } m < \infty . $$
:::

::: lean def:brp-offspring
:::

本章中，家族线总从一个人开始，$Z_0 = 1$，且$p_1 < 1$。若$p_1 = 1$，每一代都只有一个成员，无需研究。函数$f$的第$n$次迭代为$f_n$，其中$f_0(s) = s$，$f_{n+1} = f \circ f_n$。它是$Z_n$的生成函数，且$\mathbb{E}[Z_n] = m^n$（@prop:gf-generation-pgf）。因此$\mathbb{P}(Z_n = 0) = f_n(0)$，这些数递增并趋于灭绝概率$q$，即$f(s) = s$在$[0, 1]$中的最小根（@thm:extinction-probability）。[[3012 removed? no]]

大小构成一个在$\{0, 1, 2, \ldots\}$上的马尔可夫链，其中$0$是吸收态。我们始终使用一个性质：若第$j$代有$k$个成员，则后续各代来自$k$条独立的分支：
$$ \text{given } Z_j = k, \text{ the process } (Z_{j+n})_{n \ge 0} \text{ is the sum of } k \text{ independent copies of } (Z_n)_{n \ge 0} . $$ {#eq:brp-property}
因此，这样的第j代最终没有存活后代的概率为$q^k$。这就是@alg:brp-simulate中出现该极限的原因。

::: definition def:brp-criticality (三种情况)
如果 $m < 1$，则称这个分支过程为**次临界分支过程**；如果 $m = 1$，则称为**临界分支过程**；如果 $m > 1$，则称为**超临界分支过程**。
:::

::: lean def:brp-criticality
:::

::: theorem thm:brp-criticality (灭绝或无限增长) {lean="none: this library has only the smallest fixed point, not the process and its extinction"}
设 $p_1 < 1$。几乎必然地，要么 $Z_n = 0$对所有大的 $n$成立，要么 $Z_n \to \infty$成立。第一种情形的概率为 $q$。在亚临界情形及临界情形下 $q = 1$。在超临界情形下 $q < 1$。
:::

::: proof
我们证明链的每个状态$k \ge 1$都是非常返的。若$p_0 > 0$，链一步从$k$转移到$0$的概率为$p_0^k > 0$>0，之后就再也回不到$k$。若$p_0 = 0$，每个个体至少有一个子女，所以规模不会减小。链一步离开$k$的概率为$1 - p_1^k > 0$，之后就始终大于$k$。

非常返状态几乎必然只被访问有限次（@prop:markov-returns-geometric）。对所有$k = 1, 2, \ldots$取这些例外事件的并集。几乎必然地，对每个$K$，链处于$\{1, \ldots, K\}$中的次数有限。若它从不取$0$，则对每个$K$，当$n$足够大时都有$Z_n > K$，即$Z_n \to \infty$。其余结论是P1的@thm:extinction-probability。
:::

所以，无论平均值是多少，家族线都不会永远维持中等规模。在临界情形，每一代的平均规模都是1，家族线仍然会灭绝：少数几条大规模的家族线把平均值拉在了1。

对于$m < 1$，灭绝来得很快。由于$Z_n$是整数，$\mathbb{P}(Z_n > 0) \le \mathbb{E}[Z_n] = m^n$。

## 计算灭绝概率

$q$的定义也是一种方法：从$0$开始，反复应用$f$，直到没有任何变化（@fig:brp-fixed-point）。

::: algorithm alg:brp-extinction (迭代求灭绝概率)

```go file=examples/P4/branching/branching.go region=extinction
// Extinction iterates s = f(s) from 0 until a step is below tol.
// It returns the last value and the number of steps.
func Extinction(f func(float64) float64, tol float64) (float64, int) {
    s := 0.0
    for n := 1; ; n++ {
        t := f(s)
        if t-s < tol {
            return t, n
        }
        s = t
    }
}
```
:::

::: lean alg:brp-extinction
:::

对于$p_0 = \frac14$和$p_2 = \frac34$，它给出$0.3333$，精确根是$\frac13$（@exr:brp-one-quarter）。对于洛特卡定律，它给出$q = 0.8797$，即洛特卡论文中的数值。所以100个各由一位创始人开始的姓氏中，约有88个会灭绝，尽管平均值高于1。最初的步骤是

| $n$ | 1 | 2 | 3 | 5 | 10 | 20 | 50 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{P}(Z_n = 0)$ | 0.4981 | 0.6470 | 0.7187 | 0.7880 | 0.8465 | 0.8728 | 0.8796 |

::: figure fig:brp-fixed-point {fig=p4-brp-fixed-point width=1.0 panels=2}
(a) 洛特卡定律的生成函数$f$与对角线。迭代从$0$出发，在两条曲线之间逐步攀升，到达交点$q = 0.8797$。(b) 右上角放大：在$q$附近，两条曲线之间的间隙很窄，所以每一步都很短。
:::

一小步并不意味着终点已近。在容差$10^{-3}$下，程序在$0.8737$处停止，误差是容差的六倍。函数$f$是凸函数，因此它在$[0, q]$上的斜率不超过$c = f'(q)$。若一步从$s$到$t = f(s)$，【u]，则$q - t \le c (q - s) = c (q - t) + c (t - s)$。当$c < 1$时，由此可得
$$ 0 \le q - t \le \frac{c}{1 - c} \, (t - s) . $$ {#eq:brp-stop}
对于洛特卡定律，$c = 0.8712$，该因子为$6.76$。在临界均值$m = 1$处，$q = 1$且$c = 1$。此时上界不提供任何信息，迭代很慢。下一节将给出它的速度。

@fig:brp-regimes展示了泊松分布的$q$。曲线在均值1处呈拐角离开数值1。均值略高于1时，存活概率很小：均值为$1.1$时，它是$0.176$。

::: figure fig:brp-regimes {fig=p4-brp-regimes width=0.8}
泊松后代的灭绝概率随均值$m$的变化。到$m = 1$为止为1。之后下降，在$m = 1.5$处为$0.417$，在$m = 2$处为$0.203$。
:::

::: pitfall pit:brp-mean-growth (平均值不能决定灭绝概率)
设$p_0 = 0.9$，$p_{20} = 0.1$。则$m = 2$，每一代的平均规模翻倍。然而$q = 0.918$，家族线通常一开始就灭绝。对于均值相同的泊松分布，$q = 0.203$。当$p_1 < 1$时，均值$m$决定是否$q < 1$。$q$的值取决于整个分布律。
:::

::: check chk:brp-criticality
1. 设$p_0 = 0$和$p_1 < 1$。定理和$q$的定义分别说明了什么？
2. 一条超临界家族线今天有10个成员，且$q = 0.8797$。它灭绝的概率是多少？
3. @thm:brp-criticality的证明在哪里用到了$p_1 < 1$？
:::
