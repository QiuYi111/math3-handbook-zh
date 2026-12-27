---
title: 练习
---

::: exercise exr:aepr-four-tosses {level=1}
一枚硬币以概率$\frac14$显示$1$，且$n = 4$。列出典型集$T_{0.1}^4$和$T_{0.4}^4$。它们各含多少个词？概率是多少？最可能的词是否在其中？
:::

::: exercise exr:aepr-count-types {level=1}
1. 两个字母且长度为$n$的类型有多少种？
2. 对$n = 10$，以及类型$(\frac12, \frac12)$和$(\frac15, \frac45)$，计算$\lvert T(P) \rvert$和$2^{nH(P)}$。
:::

::: exercise exr:aepr-triangle {level=1}
一个行走者在三角形的顶点间移动：以概率$a$走向顺时针方向的下一个顶点，以概率$1 - a$走向逆时针方向的下一个顶点，其中$0 \le a \le 1$。求这个平稳行走的熵率。当$a$取何值时，熵率最大？当$a$取何值时，熵率为$0$？
:::

::: exercise exr:aepr-uniform-variance {level=1}
计算在$k$个字母上均匀分布的方差熵，以及分布$(\frac12, \frac14, \frac14)$的方差熵。对于$n = 400$，第二个分布有一个修正项$\sqrt{nV} \, Q^{-1}(0.01)$。它起什么作用？
:::

::: exercise exr:aepr-graph-walk {level=2}
设$G$为一个有$m \ge 1$条边的有限连通图。行走过程从每个顶点均匀随机地走向一个相邻顶点，并从平稳分布（@ex:markov-graph-walk）开始。

1. 证明它的熵率是$\frac1{2m} \sum_v \deg(v) \log \deg(v)$。
2. 求星形图（有$m$片叶子）的熵率，以及路径图（有$m \ge 2$条边）的熵率。
:::

::: exercise exr:aepr-mean-falls {level=2}
设$X_1, X_2, \ldots$为一个平稳源。证明$\frac1{n+1} H(X^{n+1}) \le \frac1n H(X^n)$对所有$n \ge 1$成立。等号在什么情况下成立？
:::

::: exercise exr:aepr-hoeffding {level=2}
设$p$是$\mathcal{X}$上的一个分布，其最大值为$p_{\max}$，最小正值满足$p_{\min} < p_{\max}$。

1. 利用@thm:hoeffding证明：$T_\varepsilon^n$之外的概率至多为$2 \exp(-2 n \varepsilon^2/\Delta^2)$，其中$\Delta = \log \frac{p_{\max}}{p_{\min}}$。
2. 对于概率为$0.1$的硬币，参数取$\varepsilon = 0.05$。在$n = 1000$、 $5000$和$10{,}000$时，将上述结果与@eq:aepr-chebyshev比较。
:::

::: exercise exr:aepr-random-box {level=2}
一个$n$维的盒子，其各边长$X_1, \ldots, X_n$在$(0, 1)$上均匀分布。设$W_n = X_1 \cdots X_n$为其体积。一个体积相同的立方体的边长为$W_n^{1/n}$。证明该边长以概率一趋近于$\frac1e$。将其与体积为$\mathbb{E} W_n$的立方体的边长比较，并解释差异。
:::

::: exercise exr:aepr-function-rate {level=2}
设$X_1, X_2, \ldots$是一个平稳信源，且对某个函数$f$，有$Y_i = f(X_i)$。

1. 证明$Y$的熵率不超过$X$的熵率。
2. 举一个例子，使$H(Y_1) < H(X_1)$成立，且两个熵率相等且为正。
:::

::: exercise exr:aepr-golden {level=2}
在$\{0, 1\}$上的马尔可夫链以概率$a$从$0$转移到$1$，其中$0 < a \le 1$；从$1$总是转移到$0$。因此，单词$11$从不出现。求熵率，并证明其最大值为$\log \frac{1 + \sqrt5}2 = 0.694$。哪个$a$使它达到最大值？
:::

::: exercise exr:aepr-exact-type {level=2}
设$0 < a < 1$是有理数，让$n$遍历所有使$an$为整数的数。

1. 利用@thm:stirling证明$\log \binom n{an} = n h(a) - \frac12 \log(2 \pi n a (1 - a)) + r_n$，其中$r_n \to 0$。在$n = 1000$和$a = 0.1$时检验它。
2. 一个由$n$个比特组成的字分两部分存储：先是其中1的个数，然后是这个字在含相同个数1的字的列表中的序号。把存储长度与$n h(\frac kn)$比较，其中$k$是1的个数。
:::

::: exercise exr:aepr-rate-zero {level=2}
选取随机数$M \ge 1$，满足$\mathbb{P}(M = m) = 2^{-m}$；再选$U$，使其在$\{0, 1, \ldots, M - 1\}$上均匀分布。若$i - U$是$M$的倍数，令$X_i = 1$；否则令$X_i = 0$。证明这个信源是平稳的，熵率为$0$，但对所有$n$都有$H(X_n \mid X^{n-1}) > 0$。
:::

::: exercise exr:aepr-graph-rate {level=3}
设$S$是一个有限有向图的顶点集，图中每个顶点都能沿路径到达每个顶点。若存在从$x$到$y$的边，令$A(x, y) = 1$；否则令$A(x, y) = 0$。根据佩龙-弗罗贝尼乌斯定理（可以直接引用），若图中有边，则存在$\lambda > 0$和$v : S \to (0, \infty)$，使得对所有$x$，$\sum_y A(x, y) v(y) = \lambda v(x)$。求求

1. 证明$Q(x, y) = \frac{A(x, y) v(y)}{\lambda v(x)}$是不可约链的转移矩阵，且这个链的速率是$\log \lambda$。
2. 每个沿图的边移动的平稳链的速率至多为$\log \lambda$。
3. 证明$A$的每个特征值$\mu$都有$\lvert \mu \rvert \le \lambda$。用@exr:aepr-golden验证第2部分。
:::

::: exercise exr:aepr-universal-exponent {level=3}
设对所有$a \in \mathcal{X}$都有$p(a) > 0$，且$H(p) < R < \log \lvert \mathcal{X} \rvert$。证明@thm:aepr-universal中的指数$E$是精确的：$-\frac1n \log p^n(A_n^c) \to E$。
:::

::: exercise exr:aepr-zero-variance {level=3}
1. 设$p$在$k \ge 2$个字母构成的支撑集上服从均匀分布。证明对每个$\delta$∈$(0, 1)$，有$\log N_n(\delta) - nH(p) \to \log(1 - \delta)$。
2. 现在设$p$为任意分布，并假设对某个$\delta \ne \frac12$，$\log N_n(\delta) - nH(p)$有界。证明$p$在其支撑集上均匀分布。
3. 为什么第二部分排除了$\delta = \frac12$？
:::

::: exercise exr:aepr-exponential {level=4 source=birch1962}
在@prop:aepr-hidden中，设所有转移概率都为正，最小值为$m$，最大值为$M$。设$\theta = \frac mM$。证明两个界以指数速度重合：$H(Y_n \mid Y^{n-1}) - H(Y_n \mid Y^{n-1}, X_1) \le (1 - \theta)^{n-1} H(X_1)$。

1. 固定一个概率为正的词$y^{n-1}$。证明在给定$Y^{n-1} = y^{n-1}$的情况下，变量$X_1, \ldots, X_n$构成一个马尔可夫链，其转移概率$K_i(x, x')$依赖于$i$。
2. 找出一个分布$\nu_i$，使得对所有$x, x'$都有$K_i(x, x') \ge \theta \nu_i(x')$成立。因此，以概率$\theta$，下一个状态不依赖于它之前的状态。
3. 在这一条件下，由@exr:mutu-erasure和@thm:mutu-data-processing推导出$I(X_1; X_{i+1}) \le (1 - \theta) I(X_1; X_i)$，然后完成证明。
:::

::: exercise exr:aepr-least-table {level=2 compute=true}
对概率为$0.1$的硬币，在$n = 100, 200, 500, 1000, 2000, 5000$和$\delta = 0.01, 0.1, 0.5$时精确计算$\log N_n(\delta)$。把它与$nH$和$nH + \sqrt{nV} \, Q^{-1}(\delta)$比较。第二个近似的误差随$n$如何增长？猜出第三项。
:::

::: exercise exr:aepr-lean-choose {level=2 lean=true}
在Lean中证明，最多有$2^{n h(k/n)}$个$n$位的字具有$k$个1。Mathlib以nats为单位衡量二进制熵，因此该上界为$e^{n h(k/n)}$。利用二项式和$(p + (1 - p))^n$中的某一项不超过$1$。

```lean
import Mathlib.Analysis.SpecialFunctions.BinaryEntropy
import Mathlib.Data.Nat.Choose.Sum
import Mathlib.Tactic

theorem choose_le_exp_binEntropy {n k : ℕ} (hk : 0 < k) (hkn : k < n) :
    (n.choose k : ℝ) ≤ Real.exp (n * Real.binEntropy (k / n)) := by
  sorry
```
:::

## 谈谈它

- **教一位同学。** 解释为什么$1000$次有偏抛掷中最可能的词并不被期待出现。用一个表格列出词的数量和一个词的概率。
- **讨论。** 一位朋友说：“所有典型词的概率都相同。” 这句话在什么意义上是对的，又在什么意义上错了，差了$2^{95}$倍？
- **项目。** 重复香农的实验。隐藏一段文字，让别人逐个猜测符号，并统计猜测次数。当已知它前面的$0$、$5$或$50$个符号时，第一次就猜对的比例会怎样变化？
