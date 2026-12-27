---
title: 记录的变换
---

一台计算机保存着一组数字的记录$x[n]$，并以固定步长切出片段。本节中所有序列均为复序列，其索引由$n \in \mathbb{Z}$表示。一个包含$L$个数字的记录，后续以零延续，或在我们特别说明时，以周期$L$延续。

::: definition def:tfrq-discrete-stft (记录的短时变换)
设$w[0], \dots, w[N-1]$为一个窗口，设$1 \le H \le N$。$x$以步长$H$的短时变换是下面的表
$$ X_m[k] = \sum_{n = 0}^{N - 1} x[n + mH] \, w[n] \, e^{-2\pi i k n / N} , \qquad m \in \mathbb{Z}, \quad 0 \le k < N . $$ {#eq:tfrq-discrete-stft}
:::

::: lean def:tfrq-discrete-stft
:::

这些数$x[n + mH] \, w[n]$，$0 \le n < N$，构成第$m$段。第$X_m$行是它的离散变换。每段各做一次快速变换，每次跳步计算整张表需要$N \log_2 N$的整数倍次运算。

::: example ex:tfrq-block-frames (块信号的片段)
取$x = (3, 5, 4, 8, 13, 11, 7, 5)$，周期为$8$，$N = 4$，$H = 2$，以及汉窗$w = (0, \frac12, 1, \frac12)$。这四部分及其变换是

| $m$ | $x[n + 2m] \, w[n]$ | $X_m[0], \ X_m[1], \ X_m[2], \ X_m[3]$ |
| --- | --- | --- |
| $0$ | $0, \ 2.5, \ 4, \ 4$ | $10.5, \ -4 + 1.5i, \ -2.5, \ -4 - 1.5i$ |
| $1$ | $0, \ 4, \ 13, \ 5.5$ | $22.5, \ -13 + 1.5i, \ 3.5, \ -13 - 1.5i$ |
| $2$ | $0, \ 5.5, \ 7, \ 2.5$ | $15, \ -7 - 3i, \ -1, \ -7 + 3i$ |
| $3$ | $0, \ 2.5, \ 3, \ 2.5$ | $8, \ -3, \ -2, \ -3$ |

每行的逆变换都能还原出这一段。现在把各段放回原处相加。在$n = 3$处，第$0$段和第$1$段相加得$4 + 4 = 8 = x[3]$。在$n = 4$处，第$1$段和第$2$段相加得$13 + 0 = x[4]$。整个记录能还原，因为移动后的窗口在每个位置加起来都是$1$。
:::

## 各段相加

往回变换时，我们允许再使用一个窗口$v$，如@thm:tfrq-orthogonality所示。

::: proposition prop:tfrq-overlap-add (重叠相加) {lean="none: the overlap-add reconstruction is a bookkeeping of finite sums of windowed records with no short proof from Mathlib"}
设$w$和$v$为长度为$N$的窗口，用零延续；设$x_m[n] = \frac1N \sum_{k=0}^{N-1} X_m[k] \, e^{2\pi i k n/N}$，其中$0 \le n < N$，用零延续。若存在常数$C \ne 0$使得
$$ \sum_{m \in \mathbb{Z}} w[n - mH] \, v[n - mH] = C \quad \text{for all } n \in \mathbb{Z} , $$ {#eq:tfrq-cola}
则对所有$x[n] = \frac1C \sum_{m \in \mathbb{Z}} v[n - mH] \, x_m[n - mH]$成立$n$。
:::

@exr:tfrq-overlap-add要求证明这一点。逆离散变换给出$x_m[j] = x[j + mH] \, w[j]$，然后和式@eq:tfrq-cola作为$x[n]$的因子出现。条件@eq:tfrq-cola称为**恒定重叠相加**条件。它的左边以$H$为周期，所以只需对$H$个$n$值检验。如果和式$c[n]$不是常数，但永不为$0$，就用$c[n]$代替$C$做除法。

::: example ex:tfrq-hann (汉宁窗)
设 $4 \mid N$ 和 $H = \frac N4$。当 $\theta = \frac{2\pi n}{N}$ 时，位于该处的四个窗口 $n$ 的值分别为 $\frac12 - \frac12 \cos(\theta + \frac{j\pi}{2})$、$j = 0, 1, 2, 3$。四个余弦成对抵消，因此和为 $2$。对于平方项，
$$ \Big( \frac12 - \frac12 \cos\alpha \Big)^2 = \frac38 - \frac12 \cos\alpha + \frac18 \cos 2\alpha . $$ {#eq:tfrq-hann-square}
对于$\alpha = \theta + \frac{j\pi}{2}$，余弦项成对抵消，和为$4 \cdot \frac38 = \frac32$。因此我们可以用$v = 1$和$C = 2$重建，或用$v = w$和$C = \frac32$（@fig:tfrq-overlap）重建。
:::

::: figure fig:tfrq-overlap {fig=c6-tfrq-overlap width=0.95}
长度为$N = 64$的汉宁窗，步长为$16$。粗线是它们的和，在四个窗重叠处为$2$。虚线是平方和，即$\frac32$。
:::

当程序在往回变换前修改表格时，选择$v = w$有好处。修改后的表格不必是任何记录的表格。

## 最近的记录

设记录以$L$为周期，且$H \mid L$、$N \le L$，因此共有$M = \frac LH$段。把$x$的表记作$\Phi x$。映射$\Phi \colon \mathbb{C}^L \to \mathbb{C}^{M \times N}$是线性的，两个空间都带有标准内积。当$H < N$时，表有$MN > L$个条目，所以大多数表不具有$\Phi x$的形式。

设$c[n] = \sum_m |w[n - mH]|^2$，其中下标按模$L$理解，并假设对所有$n$有$c[n] > 0$。对每一段用帕塞瓦尔恒等式，得$\lVert \Phi x \rVert^2 = N \sum_n c[n] \, |x[n]|^2$。所以$\Phi^* \Phi$是乘以$N c[n]$。对表格$Z$，使$\lVert \Phi x - Z \rVert$最小的记录$x$满足正规方程$\Phi^* \Phi x = \Phi^* Z$，于是
$$ x[n] = \frac{1}{N c[n]} \, (\Phi^* Z)[n] = \frac{1}{c[n]} \sum_{m} \overline{w[n - mH]} \, z_m[n - mH] , $$ {#eq:tfrq-nearest}
其中$z_m$是第$Z_m$行的逆离散变换。这就是用$v = \overline w$的重叠相加。记$x = \Phi^+ Z$。那么$\Phi \Phi^+$是到记录表空间的正交投影。

现在假设只知道表格的模$A_m[k] \ge 0$。画频谱图或修改频谱图的程序，得到的结果没有相位。我们寻找一个误差小的记录$x$
$$ d(x) = \Big( \sum_{m, k} \big( A_m[k] - |(\Phi x)_m[k]| \big)^2 \Big)^{1/2} . $$ {#eq:tfrq-gl-error}

::: algorithm alg:tfrq-griffin-lim (格里芬和林)
1. 输入：模$A_m[k]$，窗口$w$和步长$H$，满足$c[n] > 0$，初始记录$x$和次数$K$
2. 重复 $K$ 次：
3. 计算表格 $Y = \Phi x$
4. 设$Z_m[k] = A_m[k] \, \frac{Y_m[k]}{|Y_m[k]|}$，若$Y_m[k] = 0$则设$Z_m[k] = A_m[k]$
5. 按@eq:tfrq-nearest设$x = \Phi^+ Z$
6. 返回 $x$
:::

**格里芬-利姆算法**保持给定的模，并取上一次表格的相位。在程序中，`Analyze`计算$\Phi$，`Synthesize`计算$\Phi^+$。若初始记录是实的，窗口是实的，且模满足$A_m[N - k] = A_m[k]$（例如实记录的模），则每一步都保持为实数。所以程序舍去舍入留下的小虚部。

```go file=examples/C6/timefreq/timefreq.go region=griffinlim
for i := 0; ; i++ {
    Y, s := Analyze(x, w, H), 0.0
    for m := range Y {
        for k, y := range Y[m] {
            r := cmplx.Abs(y)
            s += (A[m][k] - r) * (A[m][k] - r)
            if r == 0 {
                y, r = 1, 1
            }
            Y[m][k] = y * complex(A[m][k]/r, 0)
        }
    }
    d = append(d, math.Sqrt(s))
    if i == K {
        return x, d
    }
    x = realPart(Synthesize(Y, w, w, H))
}
```

::: proposition prop:tfrq-griffin-lim (误差永远不会增大) {lean="none: the monotone error of the Griffin-Lim algorithm needs the projections onto the consistent spectrograms and the set of given magnitudes, which is not a convex set, and has no short proof from Mathlib"}
设$x_0, x_1, x_2, \dots$为@alg:tfrq-griffin-lim的记录，且设$Y_i = \Phi x_i$。则对所有$i$，有$d(x_{i+1}) \le d(x_i)$，且$\sum_{i \ge 0} \lVert Y_{i+1} - Y_i \rVert^2 \le d(x_0)^2$。
:::

::: proof
设$Z_i$为$Y_i$在第4步得到的表。对复数$y$和$A \ge 0$，从$y$到半径为$A$的圆的距离是$|A - |y||$，第4步取圆上距它这么远的一点。所以$\lVert Z_i - Y_i \rVert = d(x_i)$，且对每个模为$A$的表$Z$，有$\lVert Z - Y_i \rVert \ge d(x_i)$。

接下来，$Y_{i+1} = \Phi \Phi^+ Z_i$是$Z_i$在$\Phi$像空间上的正交投影，且$Y_i$位于该像空间中。由勾股定理，
$$ d(x_i)^2 = \lVert Z_i - Y_i \rVert^2 = \lVert Z_i - Y_{i+1} \rVert^2 + \lVert Y_{i+1} - Y_i \rVert^2 \ge d(x_{i+1})^2 + \lVert Y_{i+1} - Y_i \rVert^2 , $$ {#eq:tfrq-gl-step}
因为$Z_i$的模为$A$。两个结论都成立；第二个结论是把@eq:tfrq-gl-step对$i$求和得到的。
:::

各步趋向$0$，但误差不一定如此。@fig:tfrq-griffin-lim展示了周期$64$的记录$x[n] = \cos \frac{\pi n^2}{64}$的四次运行，使用长度为$16$的汉宁窗和步长$4$。两次运行的误差持续下降，分别趋向$x$和$-x$。另外两次停在错误的记录上，尽管误差为零是可能的。记录$x$和$-x$有相同的模，所以符号永远无法确定。从线性测量的模求向量，就是相位恢复问题；C4 在第12.6节末尾提到了这个名称。

::: figure fig:tfrq-griffin-lim {fig=c6-tfrq-griffin-lim width=0.85}
格里芬-利姆算法经$100$步的相对误差$d(x_i)/\lVert A \rVert$，用对数刻度表示，对应四个随机的初始记录。没有一条曲线上升。其中两条停在$0.14$和$0.25$附近。
:::

::: check chk:tfrq-discrete
1. 一个含$8$个样本的记录以$8$为周期。当$N = 4$和$H = 1$时，它的表有多少个数？
2. 盒子窗$w[n] = 1$，$0 \le n < N$在$v = w$和$H = N$时是否满足@eq:tfrq-cola？表格被修改时，为什么它仍是不好的选择？
3. 为什么当$d(x) = 0$时，误差对$-x$为零？
:::
