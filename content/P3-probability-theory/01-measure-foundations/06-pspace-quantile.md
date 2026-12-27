---
title: 定义随机变量
---

P1用分位数变换把均匀随机数变成了给定分布律的取值。本节把它用于一张表、一个公式和第1.5节的混合分布律，然后用一个均匀数构造出整个独立序列。

::: example ex:pspace-heads-table (三次抛掷硬币的正面结果来自表格)
三次抛硬币出现的头数取值为$0, 1, 2, 3$，对应概率为$1/8, 3/8, 3/8, 1/8$。累积和为$1/8, 1/2, 7/8, 1$。要生成一个值，从$(0, 1)$中取一个均匀分布的数$u$，并输出第一个使其累积和达到$u$的值。因此，$u = 0.3$产生$1$，$u = 0.9$产生$3$。进行$n = 100000$次抽样，使用种子$2$时，样本的均值为$1.4947$（精确值为$1.5$），方差为$0.7506$（精确值为$0.75$），至少为$2$的值所占比例为$0.4968$（精确值为$0.5$）。
:::

## 分位数变换

回顾P1（@def:quantile-function）中所述，分布函数$F$的分位数函数是
$$ F^{-1}(u) = \inf \{ x \in \mathbb{R} : F(x) \ge u \}, \qquad 0 < u < 1 . $$ {#eq:pspace-quantile}
它恰好满足切换规则 $F^{-1}(u) \le x$ 当且仅当 $u \le F(x)$(P1, @prop:rv-quantile-switch)。@fig:pspace-quantile 显示了 $F^{-1}$ 作为 $F$ 关于对角线翻转后的图形。$F$ 的跳跃变为 $F^{-1}$ 的一段平坦部分，而 $F$ 的一段平坦部分变为 $F^{-1}$ 的跳跃。

::: figure fig:pspace-quantile {fig=p3-pspace-quantile width=1.0 panels=2}
第1.5节混合分布的分位数变换。（a）四个水平线$u$延伸至$F$的图上，并向下延伸至$F^{-1}(u)$：$0.1 \mapsto 0.5$、$0.35 \mapsto 1$、$0.75 \mapsto 2 + 1/12$和$0.95 \mapsto 2 + 11/12$。水平线$0.35$位于$1$的跳跃内部，因此它映射到原子点。（b）$F^{-1}$的图形：在$(0.2, 0.5]$中，$u$部分处于高度$1$的平坦区域，而$u > 0.7$部分则表现为一系列跳跃。
:::

::: proposition prop:pspace-quantile-sample (具有给定分布的随机变量)
1. 设$F$为一个分布函数，$U$是定义在$(0, 1)$上的均匀随机变量。则$F^{-1}(U)$是一个具有分布函数$F$的随机变量。
2. 设$\mu_1, \mu_2, \ldots$为作用于$\mathbb{R}$的规律。在带有Borel集和勒贝格测度的空间$[0, 1)$上，存在相互独立的随机变量$X_1, X_2, \ldots$，使得对每个$n$，$X_n$服从规律$\mu_n$。
:::

第一部分是 P1，@thm:quantile-transform，N6 再次证明了它作为 @prop:omeas-quantile。函数 $F^{-1}$是非减函数，因此是博雷尔函数。根据交换规则，$\mathbb{P}(F^{-1}(U) \le x) = \mathbb{P}(U \le F(x)) = F(x)$。第二部分需要一个新的思路，我们将在算法之后证明它。

::: algorithm alg:pspace-quantile (通过分位数变换抽样一个分布律)
1. 画出$u$在$(0, 1)$中均匀分布。如果生成器给出$u = 0$，则重新绘制。
2. 如果法律是一组值的表格 $x_1 < \cdots < x_m$ 并带有累积和 $c_1 \le \cdots \le c_m = 1$，则输出 $x_i$ 中最小的 $i$，其满足 $c_i \ge u$。
3. 如果法则由$F$的公式给出，取$a < b$与$F(a) < u \le F(b)$。当$b - a$超过公差时，令$c$为$[a, b]$的中点。若$F(c) \ge u$，则置$b = c$，否则置$a = c$。
4. 输出 $b$。
:::

第三步保持$F(a) < u \le F(b)$。根据切换规则，这表示$a < F^{-1}(u) \le b$。因此，第4步的输出在$F^{-1}(u)$的容差范围内，即使在$F$的跳跃部分和平坦部分也是如此。这里列出了围棋中的三个步骤：表查找、二分法和落子。

```go file=examples/P3/laws/laws.go region=table
i := sort.Search(len(d.cum), func(i int) bool { return d.cum[i] >= u })
if i == len(d.cum) { // u above the last sum by rounding
    i--
}
return d.vals[i]
```

```go file=examples/P3/laws/laws.go region=bisect
for hi-lo > tol {
    mid := lo + (hi-lo)/2
    if F(mid) >= u {
        hi = mid
    } else {
        lo = mid
    }
}
return hi
```

```go file=examples/P3/laws/laws.go region=quantile
u := rng.Float64()
for u == 0 { // Float64 lies in [0, 1); the quantile function needs (0, 1)
    u = rng.Float64()
}
return q(u)
```

对于指数分布，$F(x) = 1 - e^{-x}$成立于$x \ge 0$。在$[-1, 50]$上以容差$10^{-12}$进行二分法，与公式$F^{-1}(u) = -\log(1 - u)$在$10^{-11}$处一致，于$u = 0.01, 0.02, \ldots, 0.99$。使用$n = 100000$次绘图及初始值$3$，样本均值为$1.0036$（精确值为$1$），大于$2$的数值比例为$0.1365$（精确值为$e^{-2} = 0.1353$）。混合分布@ex:pspace-mixed-simulation也采用相同方式绘制，容差为$10^{-10}$。其分布函数通过@alg:pspace-cantor计算得出。

## 一个统一号码就够了

写成以$2$为底的$U$，即为$U = 0.d_1 d_2 d_3 \ldots$。由@prop:pspace-three-models可知，其各位数字相当于独立的公平硬币抛掷。将这些数字像卡片一样分给两位玩家：$V$获得数字$d_1, d_3, d_5, \ldots$，$W$获得$d_2, d_4, d_6, \ldots$。在以$2$为底的$U = 11/16 = 0.1011$中，玩家$V$获得$0.11 = 3/4$，玩家$W$获得$0.01 = 1/4$。以下是围棋中的分配方式，供$m$名玩家，每人拥有$k$个数字。

```go file=examples/P3/laws/laws.go region=split
out := make([]float64, m)
w := make([]float64, m)
for j := range w {
    w[j] = 0.5
}
for i := range m * k {
    x *= 2
    d := math.Floor(x)
    x -= d
    j := i % m
    out[j] += d * w[j]
    w[j] /= 2
}
return out
```

::: example ex:pspace-split (两人来自同一队)
以$m = 2$、$k = 26$、$n = 100000$的抽样及种子$6$，$V$与$W$的均值为$0.5002$和$0.4999$。具有$V \le 1/2$和$W \le 1/2$的抽样比例为$0.2489$，而独立均匀分布的比值为$1/4$。$V$与$W$的样本相关系数为$0.0003$。数字的两半行为如同两个独立的均匀变量。
:::

::: proof (@prop:pspace-quantile-sample第2部分的证明)
设$U(\omega) = \omega$在$[0, 1)$上，其二进制数字为$d_1, d_2, \ldots$。每个$k \ge 1$恰好有一个形式为$k = 2^{n-1}(2j - 1)$的表达式，带有$n, j \ge 1$。将数字$d_k$给予玩家$n$作为其$j$位数字，并放入
$$ U_n = \sum_{j=1}^{\infty} d_{2^{n-1}(2j - 1)} \, 2^{-j} . $$ {#eq:pspace-deal}
每一个$U_n$都是有限个数字之和的极限，因此是一个随机变量。

修正$n$和$\ell$。取$[0, 1)$中长度为$2^{-\ell}$的二进制区间$I_1, \ldots, I_n$。事件$\{ U_1 \in I_1, \ldots, U_n \in I_n \}$固定了每个前$n$名玩家的$\ell$位数字。这些数字共有$n \ell$个，且各不相同，所以该事件的概率为$2^{-n \ell} = \lambda(I_1) \cdots \lambda(I_n)$。各盒子$I_1 \times \cdots \times I_n$与空集一起组成一个 π-系统，它生成$[0, 1)^n$的博雷尔集。因此，由@thm:pspace-law-unique可知，$(U_1, \ldots, U_n)$的分布是$n$个均匀分布的乘积。这说明$U_1, \ldots, U_n$相互独立且都服从均匀分布。由于$n$是任意的，整个序列相互独立（N6，@prop:fub-independent-sequences）。

现在设$F_n$为$\mu_n$的分布函数，并令$X_n = F_n^{-1}(U_n)$。由第1部分可知，$X_n$服从分布$\mu_n$。$X_n$是相互独立的$U_n$的函数，每个函数只依赖于一个$U_n$，因此它们相互独立（P1，@prop:jd-functions-independent）。
:::

所以，带有勒贝格测度的空间$[0, 1)$已经提供了第13章之前所需的各组独立分布序列；到第13章，布朗运动则需要整整一族连续个变量。

::: pitfall pit:pspace-split-precision (浮点数只有有限位数字。)
生成器返回一个有$53$个随机二进制位的浮点数。把这些位分给$m$名玩家，每人得到$\lfloor 53/m \rfloor$或$\lceil 53/m \rceil$位，所以每个玩家的数值约为$2^{-53/m}$的整数倍。对于$m = 2$，这是$2^{-26} \approx 1.5 \times 10^{-8}$，没有问题。对于$m = 20$，十三名玩家各得$3$位，七名玩家各得$2$位，所以这些“均匀”变量只能取八个或四个值。需要许多独立变量的程序会为每个变量重新抽取一个数。@eq:pspace-deal中的这种分配是一种证明，不是计算机实际使用的方法。
:::

::: check chk:pspace-quantile
1. 查@ex:pspace-heads-table的表格，找出对应$u = 0.5$和$u = 0.51$时抽到的数值。
2. 设$F(x) = x^2$定义在$[0, 1]$上。求$F^{-1}(u)$，并给出一个公式，把均匀分布的$U$变成分布函数为$F$的变量。
3. 在分给两名玩家的扑克牌中，$W$拿到$U$的哪些数字？对$U = 0.375$，求$V$和$W$。
:::
