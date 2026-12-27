---
title: 在划分的各个单元上取平均
---

在有限空间上，条件期望就是一张平均值表。本节计算这种表，提炼出定义它的性质，并回顾N6中的一般定义。

## 一枚骰子和两个划分

掷一枚公平的骰子，设$X$为出现的点数，于是$\Omega = \{1, \ldots, 6\}$，每个结果的概率为$\frac16$。一位朋友只告诉你$X$是奇数还是偶数。在单元$\{1, 3, 5\}$上，$X$的平均值是$3$；在单元$\{2, 4, 6\}$上，其平均值为$4$。令
$$ Y(\omega) = \begin{cases} 3 , & \omega \text{ odd} , \\ 4 , & \omega \text{ even} . \end{cases} $$
如果朋友改为说明是否$X \le 2$，则单元格为$\{1, 2\}$和$\{3, 4, 5, 6\}$，平均值为$1.5$和$4.5$。在两种情况下，猜测都是一个在每个单元格上取常数值的随机变量。它是每个单元格上在均方意义下的最佳常数，因为均值$c$使$\sum_i (x_i - c)^2$最小化。

设$\mathcal{G}$为单元格的并集构成的σ-代数。则$Y$是$\mathcal{G}$-可测的，且对每个$G \in \mathcal{G}$
$$ \mathbb{E}[X \mathbf{1}_G] = \mathbb{E}[Y \mathbf{1}_G] . $$ {#eq:cexp-defining}
对单元格$G = \{1, 3, 5\}$，两边都是$\frac16 (1 + 3 + 5) = \frac96$，而多个单元格的并集则是把各单元格的值相加。错误的猜测$Y$不满足另一个划分的@eq:cexp-defining：对于$G = \{1, 2\}$，左边是$\frac12$，右边是$\frac76$。

::: proposition prop:cexp-partition (对划分的条件期望)
设$B_1, B_2, \ldots$是$\Omega$的一个有限或可数划分，划分成满足$\mathbb{P}(B_i) > 0$的事件，令$\mathcal{G}$为所有$B_i$的并集构成的σ-代数。对可积的$X$，定义
$$ Y = \sum_i \frac{\mathbb{E}[X \mathbf{1}_{B_i}]}{\mathbb{P}(B_i)} \, \mathbf{1}_{B_i} . $$
则$Y$是$\mathcal{G}$-可测的、可积的，并满足@eq:cexp-defining。若一个$\mathcal{G}$-可测变量$Y'$满足@eq:cexp-defining，则它处处等于$Y$。
:::

::: proof
一个$\mathcal{G}$-可测变量在每个$B_i$上为常数，否则对合适的$c$，$\{Y' \le c\}$会把某个单元格分开。因此$Y'$在$B_i$上取值$y_i$，而@eq:cexp-defining在$G = B_i$上给出$y_i \mathbb{P}(B_i) = \mathbb{E}[X \mathbf{1}_{B_i}]$。这确定了$y_i$，所以$Y' = Y$。反之，$Y$对每个单元格满足@eq:cexp-defining，而对并集$G = \bigcup_{i \in I} B_i$，@eq:cexp-defining的两边都是对$i \in I$的求和。$X$的求和绝对收敛，因为由单调收敛定理有$\sum_i \mathbb{E}[\lvert X \rvert \mathbf{1}_{B_i}] = \mathbb{E}\lvert X \rvert$，从而$Y$的求和也绝对收敛。特别地，$\mathbb{E}\lvert Y \rvert \le \sum_i \lvert \mathbb{E}[X \mathbf{1}_{B_i}] \rvert \le \mathbb{E}\lvert X \rvert$。
:::

@alg:cexp-partition在有限空间上计算$Y$，并衡量候选值与@eq:cexp-defining相差多远。在划分$\{1, 2\}, \{3, 4\}, \{5, 6\}$下，平均值为$1.5$、$3.5$和$5.5$。较粗的划分$\{1, 2\}, \{3, 4, 5, 6\}$合并两个单元格，$3.5$和$5.5$的平均值是$4.5$，如上所述。分两步求平均，与一次性求平均结果相同。这就是塔法则，软件包的测试会检验它。

::: algorithm alg:cexp-partition (给定一个划分的条件期望)
```go file=examples/P3/condexp/condexp.go region=partition
// CondExp returns E[X | G] on a finite probability space. The outcome i has
// the probability p[i] and the value x[i], and lies in the cell cell[i] of the
// partition that generates G. The result has one value for each outcome: the
// average of X on its cell, weighted by p. Cells of probability 0 get 0.
func CondExp(p, x []float64, cell []int) []float64 {
    mass := map[int]float64{}
    sum := map[int]float64{}
    for i := range p {
        mass[cell[i]] += p[i]
        sum[cell[i]] += p[i] * x[i]
    }
    out := make([]float64, len(p))
    for i := range p {
        if m := mass[cell[i]]; m > 0 {
            out[i] = sum[cell[i]] / m
        }
    }
    return out
}

// Defect returns the largest value of |E[X 1_C] - E[Y 1_C]| over the cells C
// of the partition. It is 0 exactly when Y satisfies the defining property of
// E[X | G] on the generating sets of G.
func Defect(p, x, y []float64, cell []int) float64 {
    d := map[int]float64{}
    for i := range p {
        d[cell[i]] += p[i] * (x[i] - y[i])
    }
    worst := 0.0
    for _, v := range d {
        worst = math.Max(worst, math.Abs(v))
    }
    return worst
}

// Refines reports whether each cell of fine lies inside one cell of coarse,
// that is, whether the σ-algebra of coarse is contained in that of fine.
func Refines(fine, coarse []int) bool {
    of := map[int]int{}
    for i := range fine {
        if c, ok := of[fine[i]]; ok && c != coarse[i] {
            return false
        }
        of[fine[i]] = coarse[i]
    }
    return true
}
```
:::

在开头的例子中，单元格是长度为$2^{-k}$的二进区间，每个区间的概率为$2^{-k}$。若$F$是$X$的原函数，则在$[a, b)$上的平均值为$(F(b) - F(a))/(b - a)$。对于$k = 1$，正弦函数在每个半段上的均值为$0$，平均值分别为$\frac14$和$\frac34$。对于$k = 2$，它们分别为$0.4433$、$0.0567$、$0.9433$和$0.5567$，而@fig:cexp-opening画出了$k = 1, 3, 5$的情形。

## 一般定义

当$\mathcal{G}$没有单元格时，@eq:cexp-defining仍然有意义，N6 将其作为定义。

回顾（N6，@def:radn-conditional，@thm:radn-conditional-exists，@prop:radn-tower）。设$(\Omega, \mathcal{F}, \mathbb{P})$是概率空间，$\mathcal{G} \subseteq \mathcal{F}$是σ-代数，$X$可积。$X$关于$\mathcal{G}$的条件期望是一个$\mathcal{G}$-可测的可积变量$Y$，满足对所有$G \in \mathcal{G}$有@eq:cexp-defining。它存在，且任意两个这样的变量几乎必然相等。记作$Y = \mathbb{E}[X \mid \mathcal{G}]$。若$\mathcal{H} \subseteq \mathcal{G}$，则$\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}] \bigm| \mathcal{H}\big] = \mathbb{E}[X \mid \mathcal{H}]$；若$X$是$\mathcal{G}$-可测的，则$\mathbb{E}[X \mid \mathcal{G}] = X$。

概率是有限的，所以 N6 中的σ-有限条件在这里始终成立。每个满足这些性质的$Y$都是$\mathbb{E}[X \mid \mathcal{G}]$的一个版本。关于条件期望的陈述几乎必然成立，我们常省略“几乎必然”这几个字。

σ-代数$\mathcal{G}$就是信息。由这个信息能知道$G$是否发生，事件$G$就在$\mathcal{G}$中。变量$\mathbb{E}[X \mid \mathcal{G}]$是只利用这个信息的猜测，而@eq:cexp-defining表示它在每个可观察到的事件上平均而言是对的。

对于随机元素$Z$，置$\mathbb{E}[X \mid Z] = \mathbb{E}[X \mid \sigma(Z)]$，其中$\sigma(Z)$如@def:pspace-generated所定义。由 Doob–Dynkin 引理（@thm:pspace-doob-dynkin），一个$\sigma(Z)$-可测变量可写成$g(Z)$，其中$g$可测，且$\sigma(Z)$的事件就是$\{Z \in B\}$。因此对实值$Z$，这个定义就是 P1 的定义（@def:ce-general），而$g(z)$是$\mathbb{E}[X \mid Z = z]$的一个版本。P1 曾用求和与密度来计算它。只有信息起作用：$\mathbb{E}[X \mid Z] = \mathbb{E}[X \mid 2Z + 1]$，因为$Z$和$2Z + 1$生成相同的σ-代数。

::: check chk:cexp-partition
1. 对于骰子，求划分$\{1, 3, 5\}, \{2, 4, 6\}$下的$\mathbb{E}[X^2 \mid \mathcal{G}]$。
2. 在开头的例子中，求$\mathbb{E}[\omega \mid \mathcal{G}_k]$，其中$\mathcal{G}_k$是长度为$2^{-k}$的二进区间构成的σ-代数。
3. 设$Z$是抛一枚公平硬币两次出现的正面数，$X$是第一次抛掷的结果。求$\mathbb{E}[X \mid Z]$。
:::
