---
title: 快速方法与傅里叶数据
---

实际中$N$可能达到数百万。这时我们无法存储一个以普通方式存储元素的矩阵，单纯形法也会太慢。我们考察乘法运算快的矩阵，考察只用与$A$和$A^*$相乘的两种方法，并考察本章开头提到的扫描仪。

## 傅里叶矩阵的行

扫描仪选择频率，所以它的矩阵由傅里叶矩阵的若干行组成。与它相乘只需一次快速傅里叶变换。

::: proposition prop:cpsr-fourier (随机频率（定理）) {lean="none: the book states this result without a proof, and its proof needs chaining bounds for random processes that Mathlib does not have"}
存在常数$C$，具有如下性质。设$0 < \delta < 1$且$m \ge C \delta^{-2} k (\log N)^4$。从$\{0, \dots, N - 1\}$中独立、等概率地选取$m$个频率$j_1, \dots, j_m$，并令$A$在$\frac{1}{\sqrt m} e^{-2\pi i j_l n/N}$处（$1 \le l \le m$）的元素为$0 \le n < N$。则$\delta_k \le \delta$以至少$1 - N^{-(\log N)^3}$的概率成立。
:::

证明见[@foucartrauhut2013, 第12章]，@exr:cpsr-fourier中也有论述。各行彼此独立，但同一行内的元素并不独立。所以对单个向量的尾部界弱于@lem:cpsr-concentration，而对一个网取并集界会损失太多。该证明需要更精细地选择网[@rudelsonvershynin2008]。对固定的$\delta$和接近$1$的概率，Haviv和Regev把幂次从$4$降到$3$[@havivregev2016]。最小的可能幂次目前还不知道。

## 分裂法

基追踪要求 1-范数小，并且要求$Ax = y$。ADMM（@def:prox-admm）轮流处理这两个要求。我们用未知量的两个副本$x$和$z$写出这个问题：
$$ \text{minimize } \lVert z \rVert_1 \quad \text{subject to} \quad Ax = y , \ \ x - z = 0 . $$
取参数$\rho > 0$，一步中先投影到$Ax = y$的解集上，再做软阈值处理，并修正乘子$u$：
$$ \begin{aligned} x_{n+1} &= v + A^{\mathsf T} (A A^{\mathsf T})^{-1} (y - Av) , \qquad v = z_n - u_n , \\ z_{n+1} &= S_{1/\rho} (x_{n+1} + u_n) , \\ u_{n+1} &= u_n + x_{n+1} - z_{n+1} . \end{aligned} $$ {#eq:cpsr-splitting}

::: algorithm alg:cpsr-basis-pursuit (用分裂法求解基追踪问题)
矩阵的各列排成一个列表，并且它的各行必须线性无关。程序只计算一次$AA^{\mathsf T}$的三角因子，然后在每一步中重复使用。

```go file=examples/C6/sensing/splitting.go region=splitting

// Splitting runs n steps of the method of multipliers for basis pursuit. The
// rows of A must be independent.
func Splitting(a [][]float64, y []float64, rho float64, n int) []float64 {
    l := factor(a) // A A^T = L L^T
    z, u := make([]float64, len(a)), make([]float64, len(a))
    for range n {
        v := make([]float64, len(a))
        for j := range v {
            v[j] = z[j] - u[j]
        }
        r := Image(a, v)
        for i := range r {
            r[i] = y[i] - r[i]
        }
        w := solve(l, r)
        for j := range v {
            x := v[j] + Dot(a[j], w) // the point of Ax = y next to v
            z[j] = sparse.Soft(x+u[j], 1/rho)
            u[j] += x - z[j]
        }
    }
    return z
}

```
:::

由@thm:prox-admm-convergence，$x_n - z_n \to 0$，且$\lVert z_n \rVert_1$趋于最小的 1-范数。所以如果基追踪只有唯一解，则$z_n$趋于该解。计算该因子约需$m^2 N$次运算，每一步约需$4mN$次运算。在前$20$组@ex:cpsr-rows与$m = 64$及与$\rho = 1$的试验中，$200$步就能找出$13$个向量，每个元素误差不超过$10^{-6}$；$1000$步能找到全部$20$个。用于计数对比的单纯形法在有限步后精确，但每走一步都要改动一个$m$行$N$列的整张表。

## 迭代硬阈值法

如果我们已知$k$，则有一种更简便的方法。**迭代硬阈值法**对$\frac12 \lVert Ax - y \rVert^2$进行梯度步长，并仅保留$k$个最大的分量。设$H_k(u)$为在$k$个最大分量处与$u$一致、其余部分为$0$的向量。若存在多种选择，我们任取其一。该方法从$x_0 = 0$开始，并设置
$$ x_{n+1} = H_k \big( x_n + A^* (y - A x_n) \big) . $$ {#eq:cpsr-hard}

::: algorithm alg:cpsr-hard-thresholding (迭代硬阈值法（程序）)
函数`Hard`计算$H_k$，而`Dot(a[j], r)`是$A^{\mathsf T} r$的第$j$个元素。

```go file=examples/C6/sensing/sensing.go region=threshold

// Threshold runs n steps of iterative hard thresholding for y = Ax, where x
// has at most k entries that are not 0.
func Threshold(a [][]float64, y []float64, k, n int) []float64 {
    x := make([]float64, len(a))
    for range n {
        r := Image(a, x)
        for i := range r {
            r[i] = y[i] - r[i]
        }
        u := make([]float64, len(a))
        for j := range a {
            u[j] = x[j] + Dot(a[j], r)
        }
        x = Hard(u, k)
    }
    return x
}

```
:::

::: theorem thm:cpsr-hard-thresholding (迭代硬阈值法的误差估计) {lean="none: the error of iterative hard thresholding needs the best k-term approximation as an operator and the bound for products of sparse vectors, which the Lean files do not state"}
设$3k \le N$，设$x \in \mathbb{K}^N$是$k$-稀疏向量，并设$y = Ax + e$。则@eq:cpsr-hard中的向量满足
$$ \lVert x_{n+1} - x \rVert \le 2 \delta_{3k} \lVert x_n - x \rVert + 2 \sqrt{1 + \delta_{2k}} \, \lVert e \rVert . $$ {#eq:cpsr-hard-error}
若$\delta_{3k} < \frac12$且$e = 0$，则$x_n \to x$。
:::

::: proof
设$u = x_n + A^* (y - A x_n)$，于是$x_{n+1} = H_k(u)$。在所有$k$-稀疏向量中，$x_{n+1}$是$u$的一个最近点，且$x$是$k$-稀疏的。所以$\lVert x_{n+1} - u \rVert^2 \le \lVert x - u \rVert^2$。把$x_{n+1} - u = v - (u - x)$写成$v = x_{n+1} - x$，并展开平方：
$$ \lVert v \rVert^2 \le 2 \operatorname{Re} \langle v, u - x \rangle . $$ {#eq:cpsr-hard-step}
取$w = x_n - x$，则$y - A x_n = e - Aw$且$u - x = w - A^* A w + A^* e$。因此
$$ \langle v, u - x \rangle = \langle v, w \rangle - \langle Av, Aw \rangle + \langle Av, e \rangle . $$
$x$、$x_n$和$x_{n+1}$的支撑集总共至多包含$3k$个元素，并且包含$v$和$w$的支撑集。由@lem:cpsr-disjoint知，前两项之差至多为$\delta_{3k} \lVert v \rVert \lVert w \rVert$。由于$v$是$2k$-稀疏的，最后一项至多为$\sqrt{1 + \delta_{2k}} \, \lVert v \rVert \lVert e \rVert$。我们将此结果代入@eq:cpsr-hard-step，并除以$\lVert v \rVert$。若$v = 0$，则无需证明。
:::

对于$\delta_{3k} \le \frac14$，每一步都将误差减半，而$20$步可使误差缩小到百万分之一。当数据中存在误差$e$时，经过$n$步后误差至多为$2^{-n} \lVert x - x_0 \rVert + 4 \sqrt{1 + \delta_{2k}} \, \lVert e \rVert$。

::: example ex:cpsr-hard (阈值化与基追踪)
我们对$k = 8$和$N = 256$各进行$300$步，每种情况都使用$200$组随机对，并重复$m$次。

| $m$ | 64 | 96 | 128 | 160 | 192 |
| --- | --- | --- | --- | --- | --- |
| 找到的向量数（共$200$个） | 5 | 118 | 197 | 199 | 200 |

基追踪用$64$行就能找出全部$200$个向量。简单方法大约需要三倍的行数。它的定理也无法解释这么好的结果。对于$m = 160$，像@fig:cpsr-isometry中那样的随机搜索能找到$\delta_8 \ge 0.70$，所以$2\delta_{24} > 1$。
:::

## 实验中的边界

@fig:cpsr-transition展示了基追踪在$N = 128$和许多组$(m, k)$上的实验。曲线下方几乎所有随机向量都能被恢复，曲线上方则几乎都不能。两者之间的区域很窄。这就是**稀疏恢复的相变**。对于$m = 64$，所有$20$个向量在测试的$k \le 16$下都能被恢复；对于$k = 32$，$20$中只有$1$个被恢复。若$m$、$N$和$k$按固定比例增长，该区域会变窄；对于正规矩阵，可以计算出极限曲线[@donohotanner2009]。在我们的实验中，简单公式$m = k \log \frac{eN}{k}$接近边界。这是从随机向量实验中得出的经验规则，远优于我们对所有向量所证的界。

::: figure fig:cpsr-transition {fig=c6-cpsr-transition width=0.7}
曲线上的阴影色块表示$20$个随机向量在$\mathbb{R}^{128}$中、具有$k$个非零分量时，基追踪从$m$次随机测量中恢复出的比例。深色格表示全部都被恢复。曲线为$m = k \log \frac{eN}{k}$。
:::

## 幽灵又出现了

我们回到@fig:cpsr-scan。未知量是一个具有$f$个值的图像$128 \times 128 = 16\,384$。这些值本身并不稀疏，但图像在大片区域内是常数：只有$1004$个点与右边或下方的点不同。因此差分向量是稀疏的；把每个点处的两个差分合成平面中的一个向量后，这个差分向量的 1-范数就是@sec:imgp-total-variation的总变差。该方法是
$$ \text{minimize } \operatorname{TV}(g) \quad \text{subject to} \quad \hat g(\kappa) = \hat f(\kappa) \ \text{ for the measured frequencies } \kappa . $$ {#eq:cpsr-tv}
ADMM 求解这个问题。在频率下，约束上的投影和差分的最小二乘问题都很简单，而阈值化作用于每个点处的差分。我们运行了$1500$步。

| 直线 | 测得的频率占比 | 其他项用$0$时的误差 | @eq:cpsr-tv的误差 |
| --- | --- | --- | --- |
| 16 | 12.5 百分比 | 37.6 百分比 | 1.8 百分比 |
| 17 | 14.0 百分比 | 35.6 百分比 | 低于 $10^{-9}$ 百分比 |

我们的定理对这幅图能说明什么？没有直接说明。频率位于直线上，不是随机的。稀疏向量由差分组成，而这些差分必须拼成一张图。而且，用$m = 2049$次测量去求大约$1000$个跳跃，这和证明中的数值相差太远。理论解释了这类方法为什么可能有效，以及它对哪些矩阵一定有效。它对这次扫描有效，只是一个观察到的现象。Candès、Romberg 和 Tao 的论文[@candesrombergtao2006]开头就有用$22$条线做的同类实验，医院的扫描仪也用其他频率集合实现了这一思想[@lustig2007]。

::: check chk:cpsr-algorithms
1. 若$A$是正交矩阵，迭代硬阈值法在一步后返回哪个向量？
2. 假设$\delta_{3k} = 0.1$且$e = 0$。经过多少步后，误差至多为$10^{-6} \lVert x \rVert$？
3. 为什么测得的频率集合必须包含频率$0$，才能使@eq:cpsr-tv只有唯一解？
:::
