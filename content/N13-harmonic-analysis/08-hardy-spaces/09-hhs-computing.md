---
title: 计算
---

## 变换的范数

设$f$为一条直线上的分段常数函数，断点为$x_0 < \dots < x_m$，在$x_j$处的跳跃为$s_j$。如同@eq:hhs-antiderivative，其中$L(t) = t \log |t|$，
$$ Hf(x) = \frac1\pi \sum_{j=0}^m s_j \log |x - x_j| = F'(x) , \qquad F(x) = \frac1\pi \sum_{j=0}^m s_j \, L(x - x_j) . $$ {#eq:hhs-step-transform}
若$\int f = 0$，则当$x \to \pm\infty$时，$F(x) \to 0$。因此，只需考虑$Hf$变号的点。

::: algorithm alg:hhs-hilbert-l1 ($Hf$在$L^1$中的范数)
输入：满足$\int f = 0$的分段函数$f$的间断点$x_j$和跳跃$s_j$，以及一个数$K$。

1. 在每个区间$(x_{j-1}, x_j)$内，计算$Hf$在$K$个点处的符号，在$[x_0, x_m]$两侧的每侧分别取$K$个点，且距离逐渐增大。
2. 如果相邻两点的符号不同，就用二分法在它们之间求出$Hf$的一个零点$z$。
3. 设$z_1 < \dots < z_r$为这些零点。结果为$|F(z_1)| + \sum_{i=2}^r |F(z_i) - F(z_{i-1})| + |F(z_r)|$。
:::

```go file=examples/N13/hardy/hardy.go region=hilbert-l1
sum, before := 0.0, 0.0
for _, z := range f.Zeros(cells) {
    value := f.Primitive(z)
    sum += math.Abs(value - before)
    before = value
}
return sum + math.Abs(before)
```

首项和末项是两个尾部的精确积分。如果相邻两点之间有两次变号，结果就会出错，因此我们比较$K$和$2K$的结果。当$f_N$时，程序给出的数值与第8.1节一致；当$N \ge 100$时，结果与$\frac4\pi (\log N + 1 + \log 2)$相差不超过$10^{-4}$。

## 表的原子

对于表格，@lem:hhs-dyadic的证明是一个有限算法。

::: algorithm alg:hhs-atoms (表格的二进制原子)
输入：$f$在$Q = [0, 1)$的$2^m$个等长单元格上的值，其均值为$0$。

1. 如@alg:hbm-seminorm中那样，计算所有二进制区间$R$上的均值$f_R$。设$2^K \ge \max |f|$，$g_K = f$。
2. 对$k = K - 1, K - 2, \dots$，求极大的$R$，使得$|f_R| > 2^k$，或$|f_{R'}| > 2^k$对$R$的某一半$R'$成立。在每个这样的$R$上取$g_k = f_R$，在其他地方取$g_k = f$。
3. 在步骤2的每个$R$上，片段$(g_{k+1} - g_k) 1_R$是一个原子的$c$倍，其中$c$等于该片段的最大模的$|R|$倍。
4. 当$g_k = 0$时停止。
:::

最迟当$2^k$小于所有$|f_R| \ne 0$时，算法停止。在随机表格的测试中，系数之和小于$4$倍的$\int_Q M_Q f \, dx$。@lem:hhs-dyadic的界为$12$。

::: example ex:hhs-table (一个高细胞)
设$f = 2^m - 1$在$2^m$个单元中的第一个上成立，$f = -1$在其余单元上成立。那么对所有的$m$，都有$\lVert f \rVert_1 = 2 - 2^{1-m} < 2$。程序找到$m$个原子，每个系数都是$1$，定义在区间$[0, 2^{-i})$上，其中$0 \le i < m$。这就是@eq:hhs-telescoping在另一尺度上的和。
:::

::: check chk:hhs-computing
1. 手动计算表$3, -1, -1, -1$中@alg:hhs-atoms的各项。
2. 在@alg:hhs-atoms中，如果表格的平均值不是$0$会怎样？
3. $F$在@eq:hhs-step-transform中若$\int f \ne 0$，其在无穷远处的行为如何？
:::
