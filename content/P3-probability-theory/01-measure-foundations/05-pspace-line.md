---
title: 直线上的分布
---

下面是一个由三部分构成的分布。抛一枚三面硬币，三面的概率分别为 $0.3$、$0.4$ 和 $0.3$。第一面输出 $1$；第二面输出 $[0, 2]$ 上的均匀点；第三面输出 $2 + C$，其中 $C$ 服从本节的康托尔分布。一个程序按第1.6节的方法，用种子 $5$ 生成 $n = 20000$ 个值。

::: example ex:pspace-mixed-simulation (混合分布的一个样本)
精确均值是 $0.3 \cdot 1 + 0.4 \cdot 1 + 0.3 \cdot 2.5 = 1.45$，精确方差是 $0.64333\ldots$（@exr:pspace-mixture-cdf）。样本得到：

| 数量 | 样本 | 精确值 |
| --- | --- | --- |
| 均值 | $1.4504$ | $1.45$ |
| 方差 | $0.6454$ | $0.6433$ |
| 等于 $1$ 的值的比例 | $0.2972$ | $0.3$ |

大约$30$% 的取值恰好为$1$。除此之外没有其他取值重复出现。高于$2$的取值只占$[2, 3]$的一小部分：它们都不落在$(2 + 1/3, 2 + 2/3)$中，而该区间只占整个区间的三分之一。这三部分分属三类不同类型的定律，本节将说明$\mathbb{R}$上的每一条定律都由这三种类型构成。
:::

## 分布函数

分布函数 $F(x) = \mathbb{P}(X \le x)$ 决定随机变量的分布（P1，@thm:cdf-determines-distribution，以及 @thm:pspace-law-unique）。N6 给出逆命题，这让我们能从函数构造分布。

回顾（N6，@thm:omeas-stieltjes）。设 $F \colon \mathbb{R} \to [0, 1]$ 非减且右连续，且当 $x \to -\infty$ 时 $F(x) \to 0$，当 $x \to \infty$ 时 $F(x) \to 1$。则 $\mathbb{R}$ 的 Borel 集上恰有一个概率测度 $\mu$，使得对所有 $x$ 有 $\mu((-\infty, x]) = F(x)$。

所以 $\mathbb{R}$ 上的分布与分布函数是同一份数据。$F$ 的跳跃就是分布的原子：$\mu(\{x\}) = F(x) - F(x-)$，由概率的连续性（P1，@thm:continuity-of-probability）可得。质量大于 $1/n$ 的原子至多有 $n$ 个，所以原子构成可数集。

::: definition def:pspace-singular-law (三类分布)
设 $\mu$ 是 $\mathbb{R}$ 的 Borel 集上的有限测度，设 $\lambda$ 为勒贝格测度。

1. 如果存在可数集 $A$ 使 $\mu(\mathbb{R} \setminus A) = 0$，则称测度 $\mu$ 是*离散的*。
2. 如果对每个满足 $\lambda(B) = 0$ 的 Borel 集 $B$ 都有 $\mu(B) = 0$，则称测度 $\mu$ 是*绝对连续的*。
3. 如果对每个 $x$ 都有 $\mu(\{x\}) = 0$，且存在 Borel 集 $N$ 使 $\lambda(N) = 0$ 并满足 $\mu(\mathbb{R} \setminus N) = 0$，则称测度 $\mu$ 是*奇异连续的*。

第三类概率称为**奇异连续分布**。
:::

由 Radon-Nikodym 定理（N6，@thm:radn-radon-nikodym），$\mu$ 绝对连续当且仅当它有密度：存在 Borel 函数 $f \ge 0$，使对所有 Borel 集 $B$ 有 $\mu(B) = \int_B f \, d\lambda$。前两类就是 P1 中的离散分布和连续分布。第三类是新的：它的分布函数连续，但没有密度。

## 康托尔分布

反复抛一枚公平硬币，每次抛掷取值于 $\{0, 1\}$，记为 $b_1, b_2, \ldots$，并令
$$ C = \sum_{j=1}^{\infty} \frac{2 b_j}{3^j} . $$ {#eq:pspace-cantor-sum}
$C$ 的三进制数字是 $2 b_1, 2 b_2, \ldots$，所以它们都只能是 $0$ 或 $2$。$C$ 的分布称为*康托尔分布*。@fig:pspace-cantor 给出了它的分布函数和样本直方图。

::: figure fig:pspace-cantor {fig=p3-pspace-cantor width=1.0 panels=2}
康托尔分布。（a）它的分布函数是康托尔函数：连续，从 $0$ 上升到 $1$，在每个被去掉的中间三分之一区间上保持不变。（b）@alg:pspace-cantor 的 $10000$ 个值的直方图，种子为 $4$，$81$ 个区间，每个宽度为 $1/81$。所有值都落在与康托集第四阶段相交的 $16$ 个区间里，每个区间约 $625$ 个值。
:::

::: algorithm alg:pspace-cantor (抽样康托尔分布并计算其分布函数)
1. 为抽取一个值，抛 $k$ 枚公平硬币，结果为 $b_1, \ldots, b_k$，输出 $\sum_{j \le k} 2 b_j 3^{-j}$。
2. 为对 $[0, 1)$ 中的 $x$ 计算 $F(x)$，依次读取 $x$ 的三进制数字 $a_1, a_2, \ldots$，权重初始为 $w = 1/2$，和初始为 $f = 0$。
3. 数字为 $0$ 时不加。数字为 $2$ 时，把 $w$ 加到 $f$ 上。两种情况下都把 $w$ 减半，然后继续。
4. 遇到第一个数字 $1$ 时停止，输出 $f + w$。若 $n$ 位数字之后仍未遇到 $1$，则输出 $f$。
:::

第1步的输出与 @eq:pspace-cantor-sum 相差至多 $3^{-k}$。第4步在数字 $1$ 处停止，因为此时 $x$ 落在被去掉的中间三分之一区间内，那里 $F$ 不变。否则误差至多为 $2^{-n}$。以下是 Go 语言中的这两个步骤。

```go file=examples/P3/laws/laws.go region=cantor
x, w := 0.0, 1.0
for range k {
    w /= 3
    if rng.Uint64()>>63 == 1 {
        x += 2 * w
    }
}
return x
```

```go file=examples/P3/laws/laws.go region=cantorcdf
f, w := 0.0, 0.5
for range n {
    x *= 3
    d := math.Floor(x)
    x -= d
    switch d {
    case 1:
        return f + w
    case 2:
        f += w
    }
    w /= 2
}
return f
```

对于$x = 1/4 = 0.020202\ldots$以$3$为底，第3步加上$1/4 + 1/16 + 1/64 + \cdots = 1/3$，因此得到$F(1/4) = 1/3$。该程序给出$F(1/4) = 0.333333$、$F(3/4) = 0.666667$和$F(1/10) = 0.2$。一个具有$k = 30$和种子$4$的$n$值样本产生这些数值，其中$D_n$是样本中$(-\infty, x]$与$F(x)$之间分数的最大间隔：

| $n$ | 平均值 | 方差 | $D_n$ | $\sqrt{n} \, D_n$ |
| --- | --- | --- | --- | --- |
| $100$ | $0.4894$ | $0.1251$ | $0.0605$ | $0.605$ |
| $1000$ | $0.4889$ | $0.1234$ | $0.0228$ | $0.721$ |
| $10000$ | $0.5011$ | $0.1256$ | $0.0073$ | $0.728$ |
| $100000$ | $0.5018$ | $0.1252$ | $0.0034$ | $1.063$ |

均值接近 $1/2$，方差接近 $1/8$。差距 $D_n$ 按 $1/\sqrt{n}$ 的速度缩小，因为 $\sqrt{n} \, D_n$ 保持在 $1$ 附近。第四章证明对任意分布都有 $D_n \to 0$。

::: proposition prop:pspace-cantor-law (康托尔分布)
设$C$如@eq:pspace-cantor-sum所述，设$K$为康托尔集。

1. $\mathbb{P}(C \in K) = 1$，且 $\lambda(K) = 0$。
2. 对每个实数 $x$ 有 $\mathbb{P}(C = x) = 0$。
3. $C$ 的分布函数是康托尔函数 $G$。
4. $\mathbb{E}[C] = 1/2$ 和 $\operatorname{Var}(C) = 1/8$。

所以康托尔分布是奇异连续分布。
:::

::: proof
*第一部分。* $C$ 的每个值都有一个三进制展开，数字只取 $0$ 和 $2$，所以它属于 $K$。对每个 $k$，集合 $K$ 包含在 $2^k$ 个长度为 $3^{-k}$ 的区间的并中。所以对所有 $k$ 有 $\lambda(K) \le (2/3)^k$，且 $\lambda(K) = 0$。

*第二部分。* $K$ 中的点恰好有一个只含数字 $0$ 和 $2$ 的三进制展开。所以 $C = x$ 迫使前 $k$ 次抛掷取固定值，且对所有 $k$ 有 $\mathbb{P}(C = x) \le 2^{-k}$。由第一部分，落在 $K$ 之外的点的概率为 $0$。

*第三部分。* 写成 $C = (2 b_1 + C')/3$，其中 $C' = \sum_{j \ge 1} 2 b_{j+1} 3^{-j}$。$C'$ 与 $C$ 同分布，且与 $b_1$ 独立，由 P1，@prop:jd-functions-independent。设 $F$ 为 $C$ 的分布函数。若 $b_1 = 0$，则 $C \le 1/3$。若 $b_1 = 1$，则 $C \ge 2/3$。由第二部分和独立性，
$$ F(x) = \begin{cases} \tfrac12 F(3x) & \text{for } 0 \le x \le \tfrac13, \\ \tfrac12 & \text{for } \tfrac13 \le x \le \tfrac23, \\ \tfrac12 + \tfrac12 F(3x - 2) & \text{for } \tfrac23 \le x \le 1. \end{cases} $$ {#eq:pspace-cantor-self}
康托尔函数 $G$ 满足同样三个方程，它们正是 @alg:pspace-cantor 的规则。设 $D = \sup_{[0, 1]} |F - G|$。这些方程对 $[0, 1]$ 中的每个 $x$ 给出 $|F(x) - G(x)| \le D/2$，所以 $D \le D/2$，且 $D = 0$。两个函数在 $x < 0$ 时都等于 $0$，在 $x \ge 1$ 时都等于 $1$。

*第4部分.* 设 $C_k$ 为 @eq:pspace-cantor-sum 的前 $k$ 项之和，即 $|C - C_k| \le 3^{-k}$。这些项相互独立，均值为 $3^{-j}$，方差为 $4 \cdot \tfrac14 \cdot 9^{-j} = 9^{-j}$。因此，$\mathbb{E}[C_k] = \sum_{j \le k} 3^{-j}$ 和 $\operatorname{Var}(C_k) = \sum_{j \le k} 9^{-j}$，由 P1 得出 @thm:variance-of-sum。由于 $C_k \to C$ 均匀分布且所有值均落在 $[0, 1]$ 内，均值和方差收敛。极限值分别为 $\sum_j 3^{-j} = 1/2$ 和 $\sum_j 9^{-j} = 1/8$。

由第1和第2部分可知，康托律没有原子，且存在于零测集$K$上，因此它是奇异连续的。
:::

::: pitfall pit:pspace-continuous-not-density (连续分布函数不一定有密度。)
P1把有密度的分布律称为连续分布律。仅有连续的分布函数还不够。康托尔函数是连续的，并且在$K$之外每一点的导数都是$0$，因此几乎处处如此。如果康托尔分布律有密度$f$，那么$\mathbb{P}(C \in K) = \int_K f \, d\lambda = 0$，因为$\lambda(K) = 0$。由第1部分知这是错误的。所以在这里不能从$F$的导数还原分布律：$F'$的积分是$0$，而不是$F$。
:::

## 勒贝格分解

三种@def:pspace-singular-law是唯一的。@fig:pspace-three-laws展示了混合律的@ex:pspace-mixed-simulation各部分。

::: figure fig:pspace-three-laws {fig=p3-pspace-three-laws width=1.0 panels=4}
混合律及其三部分。（a）离散部分：在$x = 1$处有一个跳跃$0.3$。（b）绝对连续部分：在$[0, 2]$区间上斜率为$0.2$的斜坡。（c）奇异连续部分：$0.3$倍的科恩函数，平移至$[2, 3]$。（d）其和为$F$，其中包含$F(1-) = 0.2$、$F(1) = 0.5$、$F(2) = 0.7$和$F(2.25) = 0.8$。
:::

::: theorem thm:pspace-lebesgue-decomposition-law (测度的勒贝格分解)
每个在$\mathbb{R}$上的博雷尔集上的概率$\mu$都是一个和
$$ \mu = \mu_d + \mu_{ac} + \mu_{sc} $$ {#eq:pspace-decomposition}
有三种类型：$\mu_d$离散型，$\mu_{ac}$绝对连续型，和$\mu_{sc}$奇异连续型。这三种测度是唯一的。
:::

::: proof
我们证明了这些部分存在。@exr:pspace-decomposition-unique要求唯一性。

*离散部分。* 设$A$为$\mu$的可数原子点集。定义$\mu_d(B) = \mu(B \cap A)$和$\nu = \mu - \mu_d$，因此有$\nu(B) = \mu(B \setminus A)$。则$\mu_d$是离散的，且$\nu$是一个无原子的有限测度。

*相对于一个更大测度的密度。* 设$\gamma$为标准正态分布，其密度为$e^{-x^2/2} / \sqrt{2 \pi} > 0$。一个Borel集满足$\gamma(B) = 0$当且仅当$\lambda(B) = 0$。令$\rho = \nu + \gamma$，这是一个有限测度。若$\rho(B) = 0$，则$\nu(B) = 0$。因此Radon-Nikodym定理（N6，@thm:radn-radon-nikodym）给出一个Borel$h \ge 0$，使得对所有$B$有$\nu(B) = \int_B h \, d\rho$。由于对所有$B$有$\nu(B) \le \rho(B)$，我们可以取$0 \le h \le 1$。

*奇异部分。* 设 $S = \{ h = 1 \}$。则 $\nu(S) = \int_S h \, d\rho = \rho(S) = \nu(S) + \gamma(S)$，因此 $\gamma(S) = 0$，且 $\lambda(S) = 0$。令 $\mu_{sc}(B) = \nu(B \cap S)$。它没有原子，因为 $\nu$ 没有原子，且它在空集 $S$ 上存在。

*绝对连续部分。* 设 $\mu_{ac}(B) = \nu(B \setminus S)$。设 $\lambda(B) = 0$ 和 $B' = B \setminus S$。则 $\gamma(B') = 0$，且
$$ \nu(B') = \int_{B'} h \, d\nu + \int_{B'} h \, d\gamma = \int_{B'} h \, d\nu . $$
所以 $\int_{B'} (1 - h) \, d\nu = 0$。由于 $1 - h > 0$ 在 $B'$ 上成立，因此得到 $\nu(B') = 0$。所以 $\mu_{ac}$ 是绝对连续的，且 $\mu = \mu_d + \mu_{ac} + \mu_{sc}$。
:::

同样的证明适用于$\mathbb{R}^n$上的法则，以$\mathbb{R}^n$的标准正态分布法则作为$\gamma$。

::: example ex:pspace-mixed-parts (混合律的组成部分)
对于混合律，$\mu_d$是$0.3$在$1$处的质量。部分$\mu_{ac}$在$[0, 2]$处具有密度$0.2$。部分$\mu_{sc}$是将康托律乘以$0.3$后移至$[2, 3]$，它存在于空集$2 + K$上。你可以从$F$中读取各部分。跳跃$F(1) - F(1-) = 0.5 - 0.2 = 0.3$是原子。斜率$0.2$在$(0, 2)$上是密度。上升$F(3) - F(2) = 0.3$发生在$2 + K$上，其中$F$没有斜率。
:::

::: check chk:pspace-line
1. 对于混合定律，求 $\mathbb{P}(X < 1)$、$\mathbb{P}(X \le 1)$ 和 $\mathbb{P}(2 \le X \le 2.25)$。
2. 点 $3/4$ 在底数 $3$ 下是 $0.202020\ldots$。使用 @alg:pspace-cantor 求在 $3/4$ 处的康托函数值。
3. 设$C$满足康托尔定律。$C/2$属于哪一类定律？$1 - C$属于哪一类定律？
:::
