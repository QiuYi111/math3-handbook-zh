---
title: 练习
---

::: exercise exr:brp-one-quarter {level=1}
设$p_0 = \frac14$，$p_2 = \frac34$。求灭绝概率$q$，并求$\mathbb{P}(Z_n = 0)$，其中$n = 1, 2, 3$。
:::

::: exercise exr:brp-moments {level=1}
设$\sigma^2 < \infty$。以$Z_n$为条件，证明$\operatorname{Var}(Z_{n+1}) = \sigma^2 m^n + m^2 \operatorname{Var}(Z_n)$，并解这个递推关系。对于洛特卡分布（$m = 1.1451$，$\sigma^2 = 2.5445$），计算$Z_{10}$的均值和标准差。把它们与$\mathbb{P}(Z_{10} = 0) = 0.8465$比较。
:::

::: exercise exr:brp-lotka-mean {level=1}
根据@sec:brp-opening中的表，计算洛特卡分布的平均值。如果从许多家庭的某一代的所有儿子中随机选一个男孩，他平均有多少个兄弟？
:::

::: exercise exr:brp-gf-criticality {level=2}
设$p_1 < 1$，并设$K \ge 1$。

1. 证明对每个$s \in [0, 1)$成立$f_n(s) \to q$。
2. 由生成函数推导出$\mathbb{P}(1 \le Z_n \le K) \to 0$。
3. 这证明了@thm:brp-criticality的哪一部分，哪一部分还没有证明？
:::

::: exercise exr:brp-lotka-digits {level=2}
求洛特卡分布的灭绝概率，精确到三位有效数字，并证明结果正确。你可以用计算器，但只能对有限多个$f$值使用。
:::

::: exercise exr:brp-dwass-founders {level=2}
一个过程始于$k$个祖先。把循环引理推广到和为$-k$的整数$x_i \ge -1$，并证明总后代数$N$满足$\mathbb{P}(N = n) = \frac kn \, \mathbb{P}(S_n = n - k)$，其中$n \ge k$。
:::

::: exercise exr:brp-borel-dual {level=2}
设后代服从均值为$m > 1$的泊松分布，且$m' = mq$。证明$m' < 1$，并且在给定$N < \infty$的条件下，$N$服从参数为$m'$的博雷尔分布。当$m = 2$时，如果一条谱系灭绝，它平均有多少个成员？
:::

::: exercise exr:brp-vaccination {level=2}
一种疾病在 Reed–Frost（里德–弗罗斯特）模型中的$R_0 = 2$，且该城镇很大。

1. 求一个病例和三个病例引发大规模疫情的概率。
2. 镇上随机选取$v$比例的人在首例病例出现前已具有免疫力。对于哪些$v$，不可能发生大规模疫情？求一般情况下（$R_0 > 1$）的该$v$。
3. 对于$v = 0.3$，一个病例引发大规模爆发的可能性有多大？
:::

::: exercise exr:brp-two-schools {level=2}
在@ex:brp-two-types中，所有接触都按因子$c \in (0, 1)$减少，因此平均矩阵为$cM$。对于哪些$c$，该谱系必然灭绝？假设你只能减少第1组内部的接触，即元素$0.9$。它必须减小到什么值？
:::

::: exercise exr:brp-infinite-variance {level=3}
设 $m = 1$，$p_1 < 1$ 和 $\sigma^2 = \infty$。证明 $n \, \mathbb{P}(Z_n > 0) \to 0$，且证明 $\mathbb{E}[Z_n \mid Z_n > 0] / n \to \infty$。
:::

::: exercise exr:brp-kolmogorov-rate {level=3}
设 $m = 1$、$\sigma^2 > 0$ 和 $\mathbb{E}[\xi^3] < \infty$。将 @thm:brp-kolmogorov-critical 加强为
$$ \frac{1}{\mathbb{P}(Z_n > 0)} = \frac{\sigma^2}{2} \, n + O(\log n) . $$
:::

::: exercise exr:brp-growth-rate {level=3}
设 $1 < m < \infty$，对 $\mathbb{E}[\xi \log^+ \xi]$无任何条件。证明在生存情况下，$\frac1n \log Z_n \to \log m$几乎必然成立。对于下界，将 $\xi$替换为 $\min(\xi, K)$，并利用在生存情况下的 $Z_j \to \infty$。
:::

::: exercise exr:brp-general-epidemic {level=3}
在另一种流行病中，每个人的传染时长$L$是均值为1的指数分布随机变量。给定$L$，该人在初始时刻传染的人数为泊松分布，均值为$R_0 L$。求后代分布，以及该分支过程存活的概率。与$R_0 = 2$时的Reed-Frost模型比较。为什么相同的$R_0$会带来不同的风险？
:::

::: exercise exr:brp-progeny-gf {level=3}
设 $G(s) = \sum_{n \ge 1} \mathbb{P}(N = n) s^n$，其中 $0 \le s \le 1$。

1. 证明 $G(s) = s f(G(s))$，且 $G(s)$ 是方程 $x = s f(x)$ 在 $x \in [0, 1]$ 上的最小根。
2. 设 $m < 1$ 和 $\sigma^2 < \infty$。证明 $\operatorname{Var}(N) = \frac{\sigma^2}{(1 - m)^3}$。
:::

::: exercise exr:brp-watson {level=4 source=watson1875}
沃森将高尔顿的问题化为方程 $f(s) = s$，并取了根 1 [@watson1875]。本题衡量均值仅略大于1时，这种做法会造成多大损失。

1. 设 $m > 1$ 和 $\sigma^2 < \infty$。证明 $1 - q \ge \frac{2(m - 1)}{\mathbb{E}[\xi(\xi - 1)]}$。
2. 设后代服从均值为 $1 + \varepsilon$ 的泊松分布。证明当 $\varepsilon \downarrow 0$ 时，$\frac{1 - q}{\varepsilon} \to 2$。
3. 将第1部分的估计值与洛特卡定律的真值$1 - q$进行比较。
:::

::: exercise exr:brp-dying-lines {level=4 source=kendall1966}
肯德尔撰写了该主题自1873年以来的历史[@kendall1966]。高尔顿的问题是关于消失的姓氏。因此，只考察那些灭绝的谱系。设$m > 1$，$p_0 > 0$，并设$q$为灭绝概率。

1. 证明：已知会灭绝的谱系构成一个分支过程，其后代生成函数为$\hat f(s) = f(qs)/q$。
2. 证明此过程是亚临界的，并求洛特卡定律下的均值。
3. 如果有人只研究已灭绝的名称，这些记录中的家庭会是什么样子？
:::

::: exercise exr:brp-compute {level=2 compute=true}
用@alg:brp-extinction迭代计算洛特卡定律的灭绝概率。然后模拟$10^5$条线，使用@alg:brp-simulate，找出在50代后灭绝的比例。这个比例应接近哪个数值？接近程度如何？代际规模的上限限制是否无害？
:::

::: exercise exr:brp-lean-chord {level=2 lean=true}
生成函数$f$在$[0, 1]$上是凸的，因此$f(s) \le p_0 + (1 - p_0) s$。用Lean结合`ConvexOn`证明：在$[0, 1]$上的凸函数位于其弦的下方：

```lean
import Mathlib

theorem below_chord (f : ℝ → ℝ) (hf : ConvexOn ℝ (Set.Icc 0 1) f)
    {s : ℝ} (hs : s ∈ Set.Icc (0 : ℝ) 1) :
    f s ≤ (1 - s) * f 0 + s * f 1 := by
  sorry
```
:::
