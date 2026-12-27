---
title: Glivenko-Cantelli 定理
---

经验分布函数与真实分布函数之间的距离是
$$ D_n = \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert . $$
P1 第 13 章用$D_n$检验了一个随机数生成器，@fig:desc-ecdf-converge展示了它逐渐缩小。本节证明对每个$F$，$D_n \to 0$几乎必然成立。然后说明收敛有多快，并给出一个对每个$n$都成立的界。

## 定理

上确界涉及不可数多个点，因此我们首先验证$D_n$是随机变量。$F_n$和$F$均从右连续。因此，对每个$x$，$F_n(x) - F(x)$是$F_n(q) - F(q)$在$q$趋近于$x$时通过有理数序列的极限。故对所有$x$的上确界等于对有理数$q$的上确界，而可数多个随机变量的上确界仍是随机变量。

::: theorem thm:desc-glivenko-cantelli (格利文科-坎特利利定理)
设$X_1, X_2, \ldots$是独立同分布的，其分布函数为$F$，设$F_n$是$X_1, \ldots, X_n$的经验分布函数。则
$$ \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert \to 0 \quad \text{almost surely.} $$
:::

::: lean thm:desc-glivenko-cantelli
:::

该命题是**Glivenko-Cantelli定理**。证明需要一个想法：分布函数在垂直轴上的细网格点之间不会发生太大变化。因此，只需控制$F_n$在有限个点上的值，而@thm:desc-ecdf-pointwise正是如此做的。@fig:desc-glivenko-grid展示了这个网格。

::: figure fig:desc-glivenko-grid {fig=p2-desc-glivenko-grid width=1}
$k = 5$的证明网格。垂直轴上的水平$\frac{j}{5}$对应水平轴上的点$t_j = F^{-1}(\frac{j}{5})$。在$t_{j-1}$与$t_j$之间，曲线$F$的上升幅度最多为$\frac15$。一个接近$F$的阶梯函数$F_n$被压入阴影方框内，因此它在各处都接近$F$。这里$F_n$来自40个模拟值，每区间8个，因此它始终位于方框内部。
:::

::: proof
固定一个整数 $k \ge 2$。设 $t_0 = -\infty$、$t_k = +\infty$ 和 $t_j = F^{-1}(\frac{j}{k})$ 为 $1 \le j \le k - 1$，以 P1 的分位函数定义。我们采用约定 $F(-\infty) = F_n(-\infty) = 0$ 和 $F(+\infty^-) = F_n(+\infty^-) = 1$。

第一步：网格。对于$1 \le j \le k$，我们证明了$F(t_{j-1}) \ge \frac{j-1}{k}$和$F(t_j^-) \le \frac{j}{k}$。第一个成立是因为$F$从右连续，所以$F(F^{-1}(u)) \ge u$。第二个成立是因为每一个$x < t_j$都有$F(x) < \frac{j}{k}$，由$t_j$作为下确界定义可知。所以$F(t_j^-) - F(t_{j-1}) \le \frac1k$。

第2步：三明治。设
$$ \varepsilon_n = \max_{0 \le j \le k} \max \Bigl( \lvert F_n(t_j) - F(t_j) \rvert , \; \lvert F_n(t_j^-) - F(t_j^-) \rvert \Bigr) . $$
取任意实数$x$，并令$j$为指数，且$t_{j-1} \le x < t_j$。 both $F$和$F_n$均不减少，所以
$$ F_n(x) \le F_n(t_j^-) \le F(t_j^-) + \varepsilon_n \le F(t_{j-1}) + \tfrac1k + \varepsilon_n \le F(x) + \tfrac1k + \varepsilon_n , $$
$$ F_n(x) \ge F_n(t_{j-1}) \ge F(t_{j-1}) - \varepsilon_n \ge F(t_j^-) - \tfrac1k - \varepsilon_n \ge F(x) - \tfrac1k - \varepsilon_n . $$
所以对每一个 $n$ 和每一个结果，都有 $D_n \le \frac1k + \varepsilon_n$。

第三步：极限。数$\varepsilon_n$是至多$2k + 2$个距离的最大值，每个距离都在一个固定点处取值。由@thm:desc-ecdf-pointwise知，每个距离在概率为1的事件上趋于0。在这些有限多个事件的交集$A_k$上，$\varepsilon_n \to 0$，因此$\limsup_n D_n \le \frac1k$。事件$A = \bigcap_{k \ge 2} A_k$是可数个概率为1的事件的交集，所以$\mathbb{P}(A) = 1$。在$A$上，对每一个$k$都有$\limsup_n D_n \le \frac1k$，因此$D_n \to 0$。
:::

证明未使用$F$的任何性质，仅使用了所有分布函数的性质。当$F$连续时，网格点恰好满足$F(t_j) = \frac{j}{k}$，无需考虑左极限；习题要求给出这个更简短的证明。离散分布的跃变是步骤1的原因。

## 速度：DKW 不等式

证明并未给出具体速率。@prop:desc-ecdf-moments指出，在某一点上误差量级为$\frac{1}{\sqrt n}$。1956年，Aryeh Dvoretzky、Jack Kiefer 和 Jacob Wolfowitz 给出了上确界的一个界限，但常数未知[@dvoretzky1956]。Pascal Massart 于1990年找到了最优常数[@massart1990]。

::: theorem thm:desc-dkw (Dvoretzky、Kiefer 和 Wolfowitz 的不等式) {lean="none: Mathlib has no inequality of Dvoretzky, Kiefer and Wolfowitz and no empirical process; the proof is long"}
设$X_1, \ldots, X_n$是来自任意分布函数$F$的独立同分布样本。对每一个$\varepsilon > 0$，
$$ \mathbb{P}\Bigl( \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert > \varepsilon \Bigr) \le 2 e^{-2 n \varepsilon^2} . $$
:::

该界限在$F_n$周围形成一个区间，以指定概率包含整个$F$。设$0 < \alpha < 1$，并求解$2e^{-2n\varepsilon^2} = \alpha$：
$$ \varepsilon_{n, \alpha} = \sqrt{ \frac{\ln(2 / \alpha)}{2n} } . $$
则事件$F_n(x) - \varepsilon_{n,\alpha} \le F(x) \le F_n(x) + \varepsilon_{n,\alpha}$对所有$x$同时成立的概率至少为$1 - \alpha$。该区间称为$F$的置信区间，依照第五章的说法。它不需要对$F$作任何假设。

::: example ex:desc-dkw-band (一个由100个数值组成的乐队)
对于$n = 100$和$\alpha = 0.05$，$\varepsilon = \sqrt{\ln 40 / 200} = 0.136$。@fig:desc-dkw-band绘制了一个包含100个等待时间的模拟样本的带状图，使用了$F(x) = 1 - e^{-x}$。真正的$F$位于其内部。该软件包抽取了20000个这样的样本，在其中4.8%的样本中，$F$在某处离开了带状区域，接近5%的边界。
:::

::: figure fig:desc-dkw-band {fig=p2-desc-dkw-band width=1}
100个模拟的等待时间（速率1）的经验分布函数，以及在0和1处截断的带状区域$F_n \pm 0.136$。真实的分布函数$1 - e^{-x}$，虚线，位于该带状区域内。
:::

该包中的函数`BandMisses`完成计数。它的循环使用采样器`Quantile`和 P1 包`ecdf`中的距离`Distance`，其中`eps`是半宽$\varepsilon_{n,\alpha}$：

```go file=examples/P2/describe/describe.go region=dkw
for range trials {
    xs := ecdf.Quantile(rng, n, ecdf.ExpQuantile) // a fresh sample
    if ecdf.Distance(xs, ecdf.ExpCDF) > eps {     // F leaves the band
        miss++
    }
}
```

::: check chk:desc-glivenko
1. 求在$\alpha = 0.1$处DKW带的半宽度，对于$n = 50$和对于$n = 5000$。
2. $n$必须多大才能在$\alpha = 0.01$处形成半宽为0.05的带？
3. 在证明中，为什么需要网格点处的值$F_n(t_j^-)$，而不仅仅需要$F_n(t_j)$？
:::
