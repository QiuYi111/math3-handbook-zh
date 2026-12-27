---
title: 分位数与模拟
---

计算机给出的数，表现就像$(0, 1)$中的均匀随机点。在@ex:rv-exponential-from-uniform中，映射$u \mapsto -\ln u$把这样的数变成了指数等待时间。能否把均匀分布的数变成具有任意分布函数$F$的随机变量？如果$F$连续且严格递增，答案就是应用反函数$F^{-1}$。一般的$F$可能有跳跃和平坦段，这时它没有反函数。本节构造一个总是有效的替代办法，从而证明@thm:cdf-properties的逆命题。

## 分位数函数

::: definition def:quantile-function (分位数函数)
设$F$为一个分布函数。其**分位数函数**是函数$F^{-1} : (0, 1) \to \mathbb{R}$，满足
$$ F^{-1}(u) = \inf \{ x \in \mathbb{R} : F(x) \ge u \} . $$
对于随机变量$X$，我们记作$F_X^{-1}$。一个数$m$满足$\mathbb{P}(X \le m) \ge \frac12$且$\mathbb{P}(X \ge m) \ge \frac12$是$X$的**中位数**，而$F_X^{-1}(\frac12)$是最小的中位数。
:::

::: lean def:quantile-function
:::

下确界是一个实数。集合$\{x : F(x) \ge u\}$非空，因为当$x \to \infty$时$F(x) \to 1 > u$。它有下界，因为当$x \to -\infty$时$F(x) \to 0 < u$。这里用到了$0 < u < 1$，这就是排除$u = 0$和$u = 1$的原因。

若$F$连续且严格递增，则$F^{-1}(u)$是满足$F(x) = u$的唯一一点$x$，因此分位数函数就是反函数，记号也一致。对于$F(t) = 1 - e^{-t}$的等待时间，它是$F^{-1}(u) = -\ln(1 - u)$。@fig:rv-quantile展示了另外两种情形。$F$的跳跃变成$F^{-1}$的平坦段，$F$的平坦段变成$F^{-1}$的跳跃。

::: figure fig:rv-quantile {fig=p1-quantile width=1.0}
一个在1处有跳跃、在$[2, 3]$上平坦的分布函数及其分位数函数。所有$(0.3, 0.6]$中的$u$都给出$F^{-1}(u) = 1$，即跳跃所在之处。在$u = 0.8$处，分位数函数从2跳到3，跨过平坦段。分位数函数左连续。
:::

取$\ge u$而不取$> u$、并取infimum（下确界）的原因，是下面这个结果。它说明，在不等式中，$F^{-1}$和$F$的行为就像互为反函数，即使它们并不是反函数。

::: proposition prop:rv-quantile-switch (切换规则)
设$F$为分布函数，$u \in (0, 1)$和$x \in \mathbb{R}$。则
$$ F^{-1}(u) \le x \iff u \le F(x) . $$
:::

::: proof
设$S_u = \{y : F(y) \ge u\}$，于是$F^{-1}(u) = \inf S_u$。由于$F$非减，$y \in S_u$和$y' > y$给出$y' \in S_u$。所以$S_u$是一个延伸到$\infty$的区间。

集合$S_u$包含它的下确界$q = F^{-1}(u)$。取$y_n \in S_u$，其中$y_n \downarrow q$。则对每个$n$，$F(y_n) \ge u$；并且因为$F$右连续，$F(y_n) \to F(q)$。所以$F(q) \ge u$。这说明$S_u = [q, \infty)$。

现在$u \le F(x)$说明$x \in S_u$，而这等价于$x \ge q$。
:::

::: lean prop:rv-quantile-switch
:::

有两个事实我们稍后会用到。由$x = F^{-1}(u)$可得$F(F^{-1}(u)) \ge u$。而$F^{-1}$是非减的，因为$u \le v$推出$S_v \subseteq S_u$。@exr:rv-quantile-properties则要求更多。

## 每一个分布函数都来自一个随机变量。

::: theorem thm:quantile-transform (分位数变换)
设$F$为具有@thm:cdf-properties中第1至第3部分所述性质的函数：非减、从右连续，在$-\infty$处极限为0，在$\infty$处极限为1。设$U$在$(0, 1)$上服从均匀分布。则$X = F^{-1}(U)$是具有分布函数$F$的随机变量。
:::

::: proof
取概率空间$(0, 1)$，配备Borel集与均匀概率@def:uniform-interval，以及$U(\omega) = \omega$。命题@prop:rv-quantile-switch的证明仅使用了假设中$F$的性质，因此在此情形下成立。它对每一个$x$给出，
$$ \{X \le x\} = \{ \omega \in (0, 1) : F^{-1}(\omega) \le x \} = \{ \omega \in (0, 1) : \omega \le F(x) \} = (0, F(x)] \cap (0, 1) . $$
这是一个区间，因此是一个事件；由@prop:rv-halflines$X$可知它是一个随机变量。它的概率是该区间的长度$F(x)$，因此$F_X(x) = \mathbb{P}(X \le x) = F(x)$。
:::

::: lean thm:quantile-transform
:::

结合@thm:cdf-properties，这回答了问题@sec:rv-distribution-functions。函数$F : \mathbb{R} \to \mathbb{R}$是某个随机变量的分布函数，当且仅当它是非减的、从右连续，并且从0趋于1。因此，只要给出这样的函数，就可以定义一个分布，而无需每次都构建概率空间。该证明是基于均匀分布@thm:uniform-interval-exists来构造概率空间的。

反向情形同样有用。若$F$连续，且$X$的分布函数为$F$，则$F(X)$在$(0, 1)$上服从均匀分布。@exr:rv-probability-integral要求证明，并给出当$F$存在跳跃时的反例。

::: example ex:rv-quantile-traffic (一个实例：交通灯)
@ex:rv-traffic-light中的交通灯处的等待时间$W$满足：当$0 \le w < 2$时$F(w) = \frac{1 + w}{3}$，当$w < 0$时$F = 0$，当$w \ge 2$时$F = 1$。求分位数函数和中位数，并说明如何模拟$W$。

对于$0 < u \le \frac13$，已有$F(0) = \frac13 \ge u$；而当$x < 0$时$F(x) = 0 < u$，所以$F^{-1}(u) = 0$。对于$\frac13 < u < 1$，解$\frac{1 + x}{3} = u$，得$F^{-1}(u) = 3u - 1$。所以$F^{-1}(\frac12) = \frac12$，且$\frac12$是唯一的中位数，因为$F$在$\frac12$附近严格递增。要模拟$W$，先抽取$U$：若$U \le \frac13$，输出0；否则输出$3U - 1$。这正是我们不用任何理论也会做的：有三分之一的情况灯是绿的，我们不必等；其余情况等待时间在$[0, 2]$上均匀分布。
:::

中位数不必唯一。对于一个公平的骰子，每个$m \in [3, 4]$都有$\mathbb{P}(X \le m) \ge \frac12$和$\mathbb{P}(X \ge m) \ge \frac12$。分位函数选取最小的那个，即$F^{-1}(\frac12) = 3$，许多书籍则采用中点$3.5$。

## 模拟与经验分布函数

分位数变换是第13章模拟方法中的第一种方法。下面的程序绘制了$n$个等待时间，服从$F(x) = 1 - e^{-x}$，由$X_i = F^{-1}(U_i) = -\ln(1 - U_i)$得出。

```go file=examples/P1/ecdf/ecdf.go region=quantile
for i := range out {
    u := rng.Float64()
    for u == 0 { // Float64 lies in [0, 1); the quantile function needs (0, 1)
        u = rng.Float64()
    }
    out[i] = Finv(u)
}
```

我们如何知道这些点的分布是正确的？将$F$与样本的经验分布函数$x_1, \ldots, x_n$进行比较，
$$ F_n(x) = \frac{1}{n} \cdot \#\{ i : x_i \le x \} , $$
即不超过$x$的点的比例。它是从样本中均匀选取一个点时该点的分布函数，是一个在每个点处跳跃$\frac1n$的阶梯函数。@fig:rv-ecdf展示了20个点的情况。距离
$$ D_n = \sup_{x} \lvert F_n(x) - F(x) \rvert $$
衡量样本离$F$有多远。上确界取遍所有实数$x$，但当$F$连续时，它在样本点旁边取到。在排序后的点$x_{(i)}$处，$F_n$从$\frac{i - 1}{n}$跳到$\frac{i}{n}$，而$F$不动。因此只需检查这$2n$个数。若索引$i$从0开始（如同Go语言），代码写作：

```go file=examples/P1/ecdf/ecdf.go region=distance
for i, x := range xs {
    fx := F(x)
    above := float64(i+1)/n - fx // F_n jumps up to (i+1)/n at x
    below := fx - float64(i)/n   // just left of x, F_n is i/n
    d = max(d, above, below)
}
```

::: figure fig:rv-ecdf {fig=p1-ecdf width=0.8}
经分位数变换得到的20个等待时间的经验分布函数$F_{20}$，以及真实的分布函数$F(x) = 1 - e^{-x}$。加粗线段标出最大间隙$D_{20} \approx 0.17$。
:::

该软件包的测试用固定种子运行程序。它们把距离与细网格对比，并检查约有半数的点落在中位数$\ln 2$以下。当$n$增大时，结果为：

| $n$ | $D_n$ | $\sqrt{n} \, D_n$ |
|---:|---:|---:|
| 10 | 0.2549 | 0.806 |
| 100 | 0.0665 | 0.665 |
| 1000 | 0.0216 | 0.683 |
| 10000 | 0.0052 | 0.518 |
| 100000 | 0.0033 | 1.033 |

距离趋近于 0，且其变化速度约为 $\frac{1}{\sqrt n}$：最后一列既不增长也不趋近于 0，其数值始终在 0.5 到 1.1 之间。距离以概率 1 趋近于 0 是一个定理，而 $\sqrt{n} \, D_n$具有已知的极限分布。这类结果的工具见第 10 章和第 11 章，第 13 章使用 $D_n$来检验采样器。目前，该表格是程序的测试：如果我们使用了错误的分位数函数，$D_n$将会停留在一个正数附近。

::: pitfall pit:rv-quantile-inverse (对没有反函数的函数求反)
要模拟交通灯，可以试着解方程$F(x) = u$，求出$x$。当$u = 0.2$时无解，因为$F$在0处直接跳过了$0.2$。对于骰子和$u = \frac12$，解有很多个，都在$[3, 4)$中。带“$\inf$”和“$\ge$”的分位数函数能同时解决这两个问题。如果在编程时用“$>$”代替“$\ge$”，平坦的部分会把答案推到右端，切换规则就会失效。
:::

::: check chk:rv-quantiles
1. 求$[a, b]$上均匀分布的分位数函数。
2. 设$X$以概率$\frac12, \frac13, \frac16$取1、2、4。求$F_X^{-1}(u)$（对所有$u \in (0, 1)$），以及$X$的中位数。
3. 有一个容量为4的样本$0.1, 0.5, 0.6, 0.9$。计算它对$[0, 1]$上均匀分布的$D_4$。
:::
