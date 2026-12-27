---
title: 练习
---

::: exercise exr:gf-classic-pgfs {level=1}
求每个计数分布的生成函数，并由$G'(1)$求其期望。这里分别是$0 < p < 1$、$q = 1 - p$和$\lambda > 0$。

1. $X + 1$，其中 $X \sim \operatorname{Bin}(n, p)$。
2. $2Y$，其中 $Y \sim \operatorname{Poisson}(\lambda)$。
3. 独立重复试验中，每次试验成功的概率为$p$，求首次成功前的失败次数。
:::

::: exercise exr:gf-read-pmf {level=1}
由$X$的概率生成函数求它的分布和均值。

1. $G_X(s) = \frac14 (s + s^2)^2$.
2. $G_X(s) = \dfrac{1}{2 - s}$，其中$|s| < 2$。
:::

::: exercise exr:gf-classic-mgfs {level=1}
求矩生成函数，并给出其有限的区间。

1. $X \sim \operatorname{Bin}(n, p)$.
2. $X \sim \operatorname{Geom}(p)$.
3. 设$X$的密度为$\frac12 e^{-|x|}$，定义在$\mathbb{R}$上。再由矩生成函数求$\operatorname{Var}(X)$。
:::

::: exercise exr:gf-dice-three {level=1}
掷三个公平的骰子。用概率生成函数$\big( \frac16 (s + s^2 + \cdots + s^6) \big)^3$求点数和为9的概率，并与@ex:gf-three-dice中“点数和为10”的概率比较。17世纪时，赌徒曾问：既然两个和都各有六种写法，为什么10比9出现得更多？请解释原因。
:::

::: exercise exr:gf-normal-sum {level=2}
设$X \sim \mathcal{N}(\mu_1, \sigma_1^2)$与$Y \sim \mathcal{N}(\mu_2, \sigma_2^2)$相互独立。

1. 利用矩生成函数证明 $X + Y \sim \mathcal{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$。
2. 求$X - Y$的分布。
3. 人群中女性和男性的身高（单位：厘米）分别服从$\mathcal{N}(165, 7^2)$和$\mathcal{N}(178, 8^2)$。独立地选一名女性和一名男性。用标准正态分布函数$\Phi$（@def:standard-normal-cdf）表示女性比男性高的概率。
:::

::: exercise exr:gf-exponential-moments {level=2}
设 $X \sim \operatorname{Exp}(\lambda)$。

1. 由矩生成函数求$\mathbb{E}[X^n]$。
2. 再通过分部积分法和对 $n$ 的归纳法求出 $\mathbb{E}[X^n]$。
3. 求第三阶中心矩 $\mathbb{E}[(X - 1/\lambda)^3]$。
:::

::: exercise exr:gf-pgf-variance {level=2}
1. 使用@prop:gf-pgf-moments求$\operatorname{Geom}(p)$的方差。
2. 利用$\operatorname{NegBin}(r, p)$的概率生成函数和@sec:gf-sums中的表格，求它的均值和方差。
:::

::: exercise exr:gf-branching-compute {level=2 compute=true}
本题使用@alg:branching对应的程序包`examples/P1/branching`。

1. 对分布$(\frac14, \frac14, \frac12)$运行`Extinction`和`Frequency`，并核对@sec:gf-branching的数值。
2. 设后代分布为$\operatorname{Poisson}(1.5)$，并截断在20个孩子：把$\{20, 21, \ldots\}$上的概率全部放在20上。计算$q$，并与10000次模拟中灭绝的次数所占比例比较。
3. 设后代分布为$\operatorname{Poisson}(1)$。对$n = 10$、100和1000计算$1 - q_n$的取值，并与$2/n$比较。估计100代后仍存活的模拟所占的比例。
:::

::: exercise exr:gf-lean-mgf-normal {level=2 lean=true}
在 Mathlib 中，`ProbabilityTheory.mgf X P t`是测度`P`下的矩生成函数$\mathbb{E}[e^{tX}]$，而`HasLaw X (gaussianReal μ v) P`说明$X$的分布为$\mathcal{N}(\mu, v)$。用 Lean 表述命题@prop:mgf-normal，并利用定理`ProbabilityTheory.mgf_gaussianReal`证明它。方差$v$的类型是什么？
:::

::: lean exr:gf-lean-mgf-normal
:::

::: exercise exr:gf-binary-branching {level=2}
在分支过程中，每位成员以概率$p$产生两个孩子，以概率$q = 1 - p$没有孩子。

1. 求 $G$、$\mu$以及 $G$的不动点。
2. 证明灭绝概率为 $\min(1, q/p)$。
3. 设$p = 0.6$，求最终灭绝的概率，以及到第二代就已灭绝的概率。
:::

::: exercise exr:gf-random-sum-mean {level=2}
设 $S = X_1 + \cdots + X_N$，其中 $N, X_1, X_2, \ldots$为独立计数，$X_i$服从同一分布，且 $N$与 $X_1$具有有限方差。

1. 使用@prop:gf-random-sum证明$\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$。
2. 证明 $\operatorname{Var}(S) = \mathbb{E}[N] \operatorname{Var}(X_1) + \operatorname{Var}(N) \, \mathbb{E}[X_1]^2$。
3. 检查@ex:gf-eggs的第二部分。
:::

::: exercise exr:gf-extinction-markov {level=3}
设$(Z_n)$为一个分支过程，其期望值为$\mu$，且$p_1 < 1$。

1. 设 $\mu < 1$。利用 $\mathbb{E}[Z_n] = \mu^n$ 和 @thm:markov-inequality 证明 $\mathbb{P}(Z_n \ge 1) \le \mu^n$。推得 $q = 1$，且可知灭绝的平均时间是有限的。
2. 设 $\mu = 1$。证明当 $0 \le s < 1$ 时，有 $G(s) > s$，并由此推得 $q = 1$，无需 @thm:extinction-probability。
3. 设$\mu > 1$。证明：对接近1且满足$s < 1$的$s$，有$G(s) < s$，并由此推出$q < 1$。
:::

::: exercise exr:gf-mgf-sum {level=3}
设$X_1, \ldots, X_n$是独立同分布的，其矩生成函数$M$在0附近有限，并设$\bar X = (X_1 + \cdots + X_n)/n$。

1. 证明 $M_{\bar X}(t) = M(t/n)^n$。
2. 分别对$X_i \sim \mathcal{N}(\mu, \sigma^2)$和$X_i \sim \operatorname{Exp}(\lambda)$两种情形，求$\bar X$的分布。
3. 设$X_i$的均值为$m$。证明：对每个固定的、在0附近的$t$，当$n \to \infty$时$M(t/n)^n \to e^{mt}$。这提示$\bar X$有什么性质？
:::

::: exercise exr:gf-generation-variance {level=3}
设后代分布的均值为$\mu$，方差为$\sigma^2$，且$v_n = \operatorname{Var}(Z_n)$。

1. 对$G_{n+1} = G_n \circ G$求二阶导数，并证明$v_{n+1} = \mu^2 v_n + \mu^n \sigma^2$。
2. 推出：当$\mu \ne 1$时$v_n = \sigma^2 \mu^{n-1} (\mu^n - 1)/(\mu - 1)$，当$\mu = 1$时$v_n = n \sigma^2$。
3. 设 $p_1 < 1$。对于 $\mu = 1$，均值保持为 1，方差增大。这如何与 $q = 1$相吻合？
:::

::: exercise exr:gf-loaded-dice-impossible {level=3}
证明不可能通过给两个骰子配重，使它们点数之和在$\{2, 3, \ldots, 12\}$上均匀分布。提示：把两个概率生成函数分别写成$s \, a(s)$和$s \, b(s)$，其中是次数不超过5的多项式，并考察$a$、$b$和$1 + s + \cdots + s^{10}$的实根。
:::

::: exercise exr:gf-sicherman-dice {level=3}
一枚骰子的面为 1、2、2、3、3、4，另一枚骰子的面为 1、3、4、5、6、8。

1. 证明这两个骰子的点数之和与两个普通骰子的点数之和具有相同的分布。提示：$s + s^2 + \cdots + s^6 = s (1 + s)(1 + s + s^2)(1 - s + s^2)$。
2. 证明这是唯一另一对骰子，其点数都是正整数且点数和满足同一分布律。
:::

::: exercise exr:gf-family-names {level=4 source=watson1875}
1873年，弗朗西斯·高尔顿提出了一个问题：一个家族姓氏最终消亡的概率是多少@watson1875。每个男性把姓氏传给自己的儿子们。设儿子数服从分布$p_0 = \frac12$，其中$p_k = \frac15 (\frac35)^{k-1}$对$k \ge 1$成立。

1. 验证它是一个概率分布，并求它的概率生成函数和均值。
2. 求一名男性的姓氏最终消亡的概率$q$。
3. 若各家庭相互独立，求今天由$m$名男性持有的姓氏最终消亡的概率。
4. 亨利·威廉·沃森计算了$G_n$，并据此得出结论：每个姓氏最终都会消亡。请利用@thm:extinction-probability找出这个结论中的错误。戴维·肯德尔（1966）讲述了这个故事@kendall1966。
:::

## 讨论

- 向朋友解释：一个多项式如何能表示一个概率分布，以及为什么两个多项式相乘对应于两个独立的计数相加。
- 与同伴讨论：一个平均每个成员有恰好1个孩子的群体，每一代的平均规模都保持为1，但如果$p_1 < 1$，则以概率1灭绝。两者如何能同时成立？
- 分组讨论：你们国家的哪些姓氏常见、哪些罕见。@thm:extinction-probability能否解释为什么少数姓氏会变得常见？
- 小项目：自选一个后代分布，运行分支过程模拟，手绘曲线$G$和@fig:gf-extinction-fixed-point的蛛网图，并展示给其他同学。
