---
title: 分支过程
---

回到开头的家庭姓氏。一个男人有$\xi$个儿子，其中$\mathbb{P}(\xi = 0) = \frac14$、$\mathbb{P}(\xi = 1) = \frac14$和$\mathbb{P}(\xi = 2) = \frac12$。每个儿子也按同样的分布生育儿子，且与其他所有人都独立。平均而言，一个男人有$\frac14 + 2 \cdot \frac12 = 1.25$个儿子，因此每一代的平均规模增长如$1.25^n$。然而，@fig:gf-branching-tree中的家庭也可能在开始时就终止：第一个男人没有儿子的概率为$\frac14$。这个姓氏最终灭绝的概率是多少？同一模型还描述分裂或死亡的细胞、链式反应中的中子，以及每个读者随机转发给若干朋友的讯息。

## 模型

::: definition def:branching-process (分支过程)
设$(p_k)_{k \ge 0}$是$\{0, 1, 2, \ldots\}$上的概率质量函数，即后代分布，其概率生成函数为$G$。设$\xi_{n,i}$对$n \ge 0$和$i \ge 1$是服从该分布的相互独立随机变量。令$Z_0 = 1$，并
$$ Z_{n+1} = \xi_{n,1} + \xi_{n,2} + \cdots + \xi_{n, Z_n} , \qquad n \ge 0 , $$
当$Z_n = 0$时$Z_{n+1} = 0$。序列$Z_0, Z_1, Z_2, \ldots$是一个**分支过程**，也称为 Galton-Watson 过程。**灭绝概率**是
$$ q = \mathbb{P}(Z_n = 0 \text{ for some } n) . $$
:::

::: lean def:branching-process
:::

这里$Z_n$是第$n$代的规模，$\xi_{n,i}$是第$n$代第$i$个成员的子女数。我们用$\mu = \sum_k k p_k$表示平均子女数，它可以是$+\infty$。

$Z_{n+1}$是一个随机和。它的项数$Z_n$只依赖于$m < n$的变量$\xi_{m,i}$，因此与各项$\xi_{n,1}, \xi_{n,2}, \ldots$独立。因此，@prop:gf-random-sum可应用于$N = Z_n$的情形，并给出$G_{Z_{n+1}}(s) = G_{Z_n}(G(s))$。由于$G_{Z_0}(s) = s$，由归纳法可得下一条命题。

::: proposition prop:gf-generation-pgf (世代的生成函数)
设$G_n$为$G$的$n$次迭代：$G_0(s) = s$和$G_{n+1}(s) = G_n(G(s))$。则对每个$n$，有$G_{Z_n} = G_n$，且$G_{n+1} = G(G_n)$也成立。若$\mu < \infty$，则$\mathbb{E}[Z_n] = \mu^n$。
:::

::: proof
第一个断言就是上面的归纳结论。函数的复合满足结合律，因此由$n + 1$个因子组成的迭代$G \circ G \circ \cdots \circ G$既等于$G_n \circ G$，又等于$G \circ G_n$。对于均值，@prop:gf-random-sum和瓦尔德恒等式（@thm:wald-identity）给出$\mathbb{E}[Z_{n+1}] = \mathbb{E}[Z_n] \, \mu$，并且$\mathbb{E}[Z_0] = 1$。
:::

::: lean prop:gf-generation-pgf
:::

## 灭绝的概率

一旦$Z_n = 0$，之后各代都为空。因此事件$\{Z_n = 0\}$随$n$增加，它们的并集就是灭绝事件。由概率的连续性（@thm:continuity-of-probability），
$$ q = \lim_{n \to \infty} \mathbb{P}(Z_n = 0) = \lim_{n \to \infty} G_n(0) . $$
记$q_n = G_n(0)$，即到第$n$代时家族已经灭绝的概率。于是$q_0 = 0$且$q_{n+1} = G(G_n(0)) = G(q_n)$。因此，数列$q_n$是对$G$从0开始迭代得到的。

::: example ex:gf-extinction-example (例：一个最多有两个儿子的家族)
由本文开头的法则，$G(s) = \frac14 + \frac14 s + \frac12 s^2$。迭代给出
$$ q_1 = 0.25, \quad q_2 = 0.3438, \quad q_3 = 0.3950, \quad q_4 = 0.4268, \quad q_5 = 0.4478, \quad \ldots $$
这些数递增，似乎趋近于$\frac12$。$G$的不动点满足$\frac14 + \frac14 s + \frac12 s^2 = s$，即$2s^2 - 3s + 1 = 0$，所以$s = \frac12$或$s = 1$。下一个定理说明$q$是其中较小的那个：这个姓氏以概率$\frac12$消失。
:::

@fig:gf-extinction-fixed-point画出了迭代过程。每一步先向上走到$G$的图象，再水平走到对角线。当图象与对角线首次相交时，迭代停止。

::: figure fig:gf-extinction-fixed-point {fig=p1-extinction-fixed-point width=1}
灭绝概率作为不动点。（a）概率生成函数$G(s) = \frac14 + \frac14 s + \frac12 s^2$与对角线。从$s = 0$出发的阶梯依次得到$q_1 = G(0)$、$q_2 = G(q_1)$，等等，一直上升到最小的不动点$q = \frac12$。（b）三种泊松后代分布下的数列$q_n = \mathbb{P}(Z_n = 0)$。均值为0.8和1时，它们趋于1，其中均值为1时收敛较慢。均值为1.5时，它们趋于$q \approx 0.417$。
:::

::: theorem thm:extinction-probability (灭绝概率)
设$Z_0, Z_1, \ldots$为分支过程，其后代概率生成函数为$G$，均值为$\mu \in [0, \infty]$，并设$p_1 < 1$。

1. 灭绝概率$q$是方程$G(s) = s$在$[0, 1]$中的最小解。
2. 若$\mu \le 1$，则$q = 1$；若$\mu > 1$，则$q < 1$。
:::

::: proof
第一部分：数列$q_n$递增到$q$，且$G$在$[0, 1]$上连续（@prop:gf-pgf-properties）。因此$q = \lim q_{n+1} = \lim G(q_n) = G(q)$，且$q$是不动点。设$r \in [0, 1]$为任意不动点，则$q_0 = 0 \le r$。若$q_n \le r$，则$q_{n+1} = G(q_n) \le G(r) = r$，因为$G$递增。由归纳法，对所有$n$都有$q_n \le r$，所以$q \le r$。

第二部分：在$[0, 1]$上令$h(s) = G(s) - s$，于是$h(1) = 0$且$h(0) = p_0 \ge 0$。$G$的不动点就是$h$的零点。

首先设$p_0 + p_1 = 1$。这时$G(s) = p_0 + p_1 s$，$\mu = p_1 < 1$。由于$p_0 = 1 - p_1 > 0$，方程$p_0 + p_1 s = s$只有唯一解$s = 1$。所以$q = 1$。

现在设对某个$k \ge 2$有$p_k > 0$。则对$0 < s < 1$有$G''(s) > 0$，所以$G'$在$[0, 1)$上严格递增，且当$s \to 1$时$G'(s)$递增到$\mu$（@prop:gf-pgf-moments）。函数$h$在$[0, 1]$上连续，在$(0, 1)$上可导，且$h' = G' - 1$。

设$\mu \le 1$，并设$0 \le s < 1$。由中值定理（@thm:mean-value），存在$c \in (s, 1)$使得$h(1) - h(s) = h'(c)(1 - s)$。这里$G'(c) < \mu \le 1$，所以$h'(c) < 0$且$h(s) > h(1) = 0$。因此$h$在$[0, 1)$中没有零点，从而$q = 1$。

设$\mu > 1$。选取$G'(s_0) > 1$的$s_0 < 1$，并设$s_0 < s < 1$。由中值定理，存在$c \in (s, 1)$使得$h(1) - h(s) = h'(c)(1 - s)$，且$h'(c) > G'(s_0) - 1 > 0$。因此$h(s) < 0$。因为$h(0) \ge 0$，由介值定理（@thm:intermediate-value）可知$h$在$[0, s]$中有零点。所以$G$有一个小于1的不动点，由第一部分得$q < 1$。
:::

::: lean thm:extinction-probability
:::

$p_1 = 1$的情形略去，因为它很简单：每个人恰好有一个儿子，对所有$n$都有$Z_n = 1$，并且$q = 0$，尽管$\mu = 1$。对于本文开头的法则，$\mu = 1.25 > 1$，而该定理证实了$q = \frac12$。

## 模拟

可以用模拟来检验这个定理。我们多次运行这个过程，统计灭绝的次数。一次运行不会无限延续，所以运行$n$代后就停止；如果某代的规模达到$M$，就提前停止。规模很大的那一代不太可能灭绝：它的$M$个个体各自独立地灭绝，因此灭绝概率为$q^M$。

::: algorithm alg:branching (分支过程的灭绝频率)
1. 给定后代分布$p_0, \ldots, p_m$、代数$n$、上限$M$和运行次数$N$
2. 设 $e = 0$
3. 重复 $N$ 次
4. | 令$z = 1$
5. | 对$g = 1, \ldots, n$，当$0 < z < M$时重复
6. | | 从后代分布中抽取$z$个值，令$z$为它们的和
7. | 若$z = 0$，则给$e$加1
8. 返回$e / N$，即灭绝的运行所占的比例
:::

::: lean alg:branching
:::

Go 版本用反函数法抽取每个值：把一个均匀随机数与分布的部分和$p_0, p_0 + p_1, \ldots$比较。

```go file=examples/P1/branching/branching.go region=simulate
z := 1
for g := 1; g <= gens && z > 0 && z < maxSize; g++ {
    next := 0
    for i := 0; i < z; i++ {
        next += p.Draw(rng) // the children of member i
    }
    z = next
}
if z == 0 {
    extinct++
}
```

该程序还把$q$算作$q_{k+1} = G(q_k)$从$q_0 = 0$出发的极限。对于本文开头的法则，取$n = 100$、$M = 1000$、$N = 10000$次运行，灭绝运行的比例为0.5026，而理论值为$q = \frac12$。@exr:gf-branching-compute要求你用它运行其他分布。

::: pitfall pit:gf-critical (均值为1时种群并不稳定)
如果每个成员平均有一个孩子，那么对每个$n$都有$\mathbb{E}[Z_n] = 1$。人们容易以为种群会一直保持在初始规模附近。但由@thm:extinction-probability可知，当$p_1 < 1$时，它以概率1灭绝。均值保持为1，是因为少数幸存下来的家族变得很大。
:::

::: check chk:gf-branching
1. 每个细胞以概率 $\frac12$分裂为两个细胞，以概率 $\frac12$死亡。求 $\mu$及灭绝概率。
2. 后代分布为$\operatorname{Bin}(2, \frac34)$。求灭绝概率。
3. 一个过程从三个成员开始，而不是一个。每个成员都以相同的后代分布开始各自独立的家族。为什么灭绝概率是$q^3$？
:::
