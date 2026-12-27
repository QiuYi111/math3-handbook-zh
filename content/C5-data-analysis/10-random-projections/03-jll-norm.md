---
title: 投影向量的长度
---

固定$x \ne 0$∈$\mathbb{R}^d$，取高斯随机投影$f$。本节求出$\lVert f(x) \rVert^2 / \lVert x \rVert^2$的分布。它只依赖于$k$，并给出其尾部的界。

## 卡方分布

设$g_1, \dots, g_k$为$G$的各行。$Gx$的第$i$个分量是$g_i^{\mathsf T} x = \sum_j x_j g_{ij}$，它独立标准正态变量的线性函数。由@thm:normal-affine，它服从均值为0、方差为$\sum_j x_j^2 = \lVert x \rVert^2$的正态分布。各行相互独立，所以这$k$个分量相互独立。因此
$$ Q = \frac{\lVert Gx \rVert^2}{\lVert x \rVert^2} = \sum_{i=1}^k \Big( \frac{g_i^{\mathsf T} x}{\lVert x \rVert} \Big)^2 \sim \chi^2(k) , \qquad \frac{\lVert f(x) \rVert^2}{\lVert x \rVert^2} = \frac{Q}{k} . $$ {#eq:jll-chi}

由@prop:sdist-chi-squared-mgf，$Q$的均值为$k$，方差为$2k$，所以$Q/k$的标准差为$\sqrt{2/k}$。其中2000个比值共用同一个矩阵$G$，因此它们不独立，但每个都服从$Q/k$的分布。

## 卡方均值偏离1的尾部

::: theorem thm:jll-chi-squared (卡方均值偏离1的尾部) {lean="none: Mathlib has moment generating functions and Chernoff bounds, but not the chi-squared law or the moment generating function of the square of a normal variable"}
设$Q \sim \chi^2(k)$，$0 < \varepsilon < 1$。则
$$ P\big( Q \ge (1 + \varepsilon) k \big) \le e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} , \qquad P\big( Q \le (1 - \varepsilon) k \big) \le e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} , $$
于是
$$ P\Big( \Big\lvert \frac{Q}{k} - 1 \Big\rvert \ge \varepsilon \Big) \le 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} . $$ {#eq:jll-chi-tail}
:::

::: proof
由@prop:sdist-chi-squared-mgf，当$t < \frac12$时，$\operatorname{E} e^{tQ} = (1 - 2t)^{-k/2}$。

对于上尾，设$0 < \lambda < \frac12$。切尔诺夫界（@thm:chernoff-bound）给出
$$ P\big( Q \ge (1 + \varepsilon) k \big) \le e^{-\lambda (1 + \varepsilon) k} (1 - 2\lambda)^{-k/2} . $$
取$\lambda = \varepsilon / (2(1 + \varepsilon))$，则$1 - 2\lambda = 1/(1 + \varepsilon)$。该界变为
$$ \big( e^{-\varepsilon} (1 + \varepsilon) \big)^{k/2} = \exp\Big( -\frac{k}{2} \big( \varepsilon - \ln(1 + \varepsilon) \big) \Big) . $$ {#eq:jll-chi-upper}
设$h(\varepsilon) = \varepsilon - \varepsilon^2/2 + \varepsilon^3/3 - \ln(1 + \varepsilon)$。则$h(0) = 0$，且
$$ h'(\varepsilon) = 1 - \varepsilon + \varepsilon^2 - \frac{1}{1 + \varepsilon} = \frac{\varepsilon^3}{1 + \varepsilon} \ge 0 , $$
所以当$\varepsilon \ge 0$时，$h \ge 0$。即$\varepsilon - \ln(1 + \varepsilon) \ge \varepsilon^2/2 - \varepsilon^3/3$，这就给出了第一个界。

对于下尾，设$\lambda > 0$。事件$Q \le (1 - \varepsilon) k$就是事件$e^{-\lambda Q} \ge e^{-\lambda (1 - \varepsilon) k}$。由马尔可夫不等式（@thm:markov-inequality）和$t = -\lambda$处的矩母函数可得
$$ P\big( Q \le (1 - \varepsilon) k \big) \le e^{\lambda (1 - \varepsilon) k} (1 + 2\lambda)^{-k/2} . $$
取$\lambda = \varepsilon / (2(1 - \varepsilon))$，则$1 + 2\lambda = 1/(1 - \varepsilon)$。该界变为$\exp\big( \frac{k}{2} (\varepsilon + \ln(1 - \varepsilon)) \big)$。设$h_2(\varepsilon) = -\varepsilon - \varepsilon^2/2 - \ln(1 - \varepsilon)$。则$h_2(0) = 0$，并且在$[0, 1)$上有$h_2'(\varepsilon) = -1 - \varepsilon + 1/(1 - \varepsilon) = \varepsilon^2/(1 - \varepsilon) \ge 0$。所以$\varepsilon + \ln(1 - \varepsilon) \le -\varepsilon^2/2 \le -(\varepsilon^2/2 - \varepsilon^3/3)$，这就给出了第二个界。并集界（@thm:union-bound）把两个界相加。
:::

三次项来自上尾。$\varepsilon - \ln(1 + \varepsilon)$作为@eq:jll-chi-upper的指数，是本方法所能得到的最好结果（@exr:jll-chi-best），而形式$\varepsilon^2/2 - \varepsilon^3/3$更易于对$k$求解。

对@eq:jll-chi，定理给出了对任一固定向量失效情况的界：
$$ P\Big( \big\lvert \lVert f(x) \rVert^2 - \lVert x \rVert^2 \big\rvert \ge \varepsilon \lVert x \rVert^2 \Big) \le 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} . $$ {#eq:jll-one-vector}

## 界与精确尾部

当$k$为偶数时，$\chi^2(k)$的尾部是有限和：$P(Q > x) = e^{-x/2} \sum_{j < k/2} (x/2)^j / j!$。函数`ChiTail`用这种方法计算精确的双侧尾部，@fig:jll-chi将它和这个界作比较。

::: figure fig:jll-chi {fig=c5-jll-chi width=1}
对$Q \sim \chi^2(k)$和从2到400的偶数$k$，精确概率$P(\lvert Q/k - 1 \rvert \ge \varepsilon)$（实线）和界@eq:jll-chi-tail（虚线），取$\varepsilon = 0.25$和$\varepsilon = 0.5$，纵轴为对数刻度。每个界都在对应精确尾部之上。
:::

下表列出尾部$P(\lvert Q/k - 1 \rvert \ge 0.5)$，包括精确值和界。

| $k$ | 精确尾部 | 界@eq:jll-chi-tail |
| --- | --- | --- |
| 100 | $9.11 \cdot 10^{-4}$ | 0.0310 |
| 200 | $5.9 \cdot 10^{-6}$ | $4.8 \cdot 10^{-4}$ |

这个界偏大，偏大的倍数随$k$增大，但它的衰减速率与精确值接近。

## 符号矩阵

设$R$是$k \times d$的独立随机符号矩阵。对$R$的一行$r$，有$(r^{\mathsf T} x)^2 = \sum_j x_j^2 + \sum_{j \ne l} r_j r_l x_j x_l$，交叉项的期望为0，所以$\operatorname{E} \lVert Rx \rVert^2 = k \lVert x \rVert^2$。D. Achlioptas 证明了$(r^{\mathsf T} x)^2$的矩母函数不超过高斯的矩母函数，由此得到相同的上尾[@achlioptas2003]。下尾需要单独论证（@exr:jll-achlioptas，第3和第4部分）。

::: proposition prop:jll-signs (符号矩阵) {lean="none: Mathlib has sub-Gaussian sums, but not the bound on the moments of the squared norm of R x for sign entries by those of a chi-squared variable"}
设$x_1, \dots, x_n \in \mathbb{R}^d$，$0 < \varepsilon < 1$，$\beta > 0$，并设
$$ k \ge \frac{(4 + 2\beta) \ln n}{\varepsilon^2/2 - \varepsilon^3/3} . $$
设$R$是$k \times d$的矩阵，其元素相互独立。每个元素或者是随机符号，或者是$\sqrt{3}$乘以一个以概率$\frac16$、$\frac23$、$\frac16$分别取$1$、$0$、$-1$的变量。则至少有$1 - n^{-\beta}$的概率，映射$x \mapsto Rx/\sqrt{k}$对所有$i$和$j$都满足@eq:jll-keep。
:::

每个元素以概率$\frac23$为0，所以计算$Rx$的加法次数只有三分之一。

::: algorithm alg:jll-signs (符号投影)
1. 画一个$k \times d$的独立符号矩阵$R$，每个元素用一个随机比特
2. 对于$i = 1, \dots, n$：$z_i \leftarrow R x_i / \sqrt{k}$
3. 返回$z_1, \dots, z_n$
:::

函数`Signs`从生成器的每个数中取出64个符号，每个比特对应一个符号。

```go file=examples/C5/sketch/sketch.go region=jll-signs
// Signs returns a k by d matrix of independent signs +1 and -1, row by row. Each call to the generator gives 64
// signs, from the highest bit down, and a set bit gives +1.
func Signs(r *cluster.Rng, k, d int) [][]float64 {
    S := make([][]float64, k)
    var w uint64
    left := 0
    for i := range S {
        S[i] = make([]float64, d)
        for j := range S[i] {
            if left == 0 {
                w, left = r.Next(), 64
            }
            left--
            if w>>uint(left)&1 == 1 {
                S[i][j] = 1
            } else {
                S[i][j] = -1
            }
        }
    }
    return S
}
```

在@fig:jll-distortion中，符号矩阵略好于高斯矩阵。各抽一次不能说明哪种更好，@exr:jll-bitmaps-draws重复了多次抽取。

::: check chk:jll-norm
1. 当高斯随机投影有$k$行时，$\lVert f(x) \rVert^2$的均值和方差各是多少？
2. 为什么界@eq:jll-chi-tail对$k = 10$和$\varepsilon = 0.5$不起作用？
3. 设$R$是有$k$行的符号矩阵，$x = (1, 1, 0, \dots, 0)$。对一行$r$，$(r^{\mathsf T} x)^2$可以取哪些值？$\operatorname{E} \lVert Rx \rVert^2 / k$是多少？
:::
