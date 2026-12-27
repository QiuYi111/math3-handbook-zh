---
title: 周期数据的插值
---

气象站每3小时记录一次温度，因此一天有$N = 8$个数据点。数据从一天到下一天大致重复。为了估计10:00时的温度，或日最高温发生的时间，我们希望构造一个通过这8个数据点的光滑周期函数。将一天的周期缩放为$[0, 2\pi)$，并放置
$$ x_j = \frac{2\pi j}{N}, \qquad f_j = f(x_j), \qquad j = 0, \dots, N - 1 . $$ {#eq:tgi-points}
我们将在波的组合中寻找插值函数$e^{ikx} = \cos kx + i \sin kx$。

## 选用哪些波

设$\omega = \omega_N = e^{2\pi i/N}$，如同A2中一样。在这些点上，$e^{ikx_j} = \omega^{jk}$。由于$\omega^{N} = 1$，波$e^{ikx}$和$e^{i(k + N)x}$在所有$N$个点上的取值相同。所以这些点只能区分$N$种不同的波，需要$N$个系数。我们取频率最低的$N$种波，即满足$\lvert k \rvert \le N/2$的波。当$N$为奇数时，这些恰好是$N$种波。当$N$为偶数时，多出一种波：$e^{iNx/2}$和$e^{-iNx/2}$在这些点上取值相同，因为二者都等于$(-1)^{j}$。我们只保留它们的平均值$\cos(Nx/2)$。

系数来自样本。精确的傅里叶系数@eq:cip-fourier-coefficient是$c_k = \frac{1}{2\pi} \int_0^{2\pi} f(x) e^{-ikx} \, dx$。使用$N$个点的梯形法则，对于周期函数，给每个点相同的权重$2\pi/N$，将其替代为
$$ \tilde{c}_k = \frac{1}{N} \sum_{j = 0}^{N - 1} f_j \, \omega^{-jk} = \frac{F_k}{N}, \qquad F_k = \sum_{j = 0}^{N - 1} f_j \, \omega^{-jk} . $$ {#eq:tgi-coefficients}
向量$(F_0, \dots, F_{N - 1})$是$f$的离散傅里叶变换，不包含因子$1/\sqrt{N}$的@def:cip-dft：$F_k = \sqrt{N} X_k$。大多数程序，包括我们的Go包，都采用这种未缩放的形式。我们称$\tilde{c}_k$为离散傅里叶系数。它们在$k$、$\tilde{c}_{k + N} = \tilde{c}_k$上是周期性的，因此$\tilde{c}_{-k} = \tilde{c}_{N - k}$。

::: proposition prop:tgi-inverse (反变换)
对于每一个向量 $f \in \mathbb{C}^{N}$，
$$ f_j = \sum_{k = 0}^{N - 1} \tilde{c}_k \, \omega^{jk} = \frac{1}{N} \sum_{k = 0}^{N - 1} F_k \, \omega^{jk}, \qquad j = 0, \dots, N - 1 . $$ {#eq:tgi-inverse}
逆变换也是一种前向变换：$f = \frac{1}{N} \overline{G}$，其中$G$是向量$\overline{F}$的变换。
:::

::: proof
由@prop:cip-dft-unitary可知，元素为$\omega^{jk}/\sqrt{N}$的矩阵$U$是酉矩阵，且$F = \sqrt{N} \, U^{*} f$。因此$f = U U^{*} f = \frac{1}{\sqrt{N}} U F$，即@eq:tgi-inverse。对于第二个结论，$G_j = \sum_k \overline{F_k} \, \omega^{-jk}$，所以$\overline{G_j} = \sum_k F_k \, \omega^{jk} = N f_j$。
:::

::: lean prop:tgi-inverse
:::

一个用于正变换的程序也计算逆变换，需进行两次共轭和除以$N$。

## 插值函数

::: definition def:tgi-interpolant (三角插值函数)
设$f_0, \dots, f_{N - 1}$为在点@eq:tgi-points处的样本。当$N = 2n + 1$为奇数时，**三角插值函数**是
$$ p(x) = \sum_{k = -n}^{n} \tilde{c}_k \, e^{ikx} . $$
对于偶数 $N = 2n$ 它是
$$ p(x) = \sum_{k = -n + 1}^{n - 1} \tilde{c}_k \, e^{ikx} + \tilde{c}_n \cos nx . $$ {#eq:tgi-interpolant}
在两种情况下，$\tilde{c}_k$由@eq:tgi-coefficients给出。
:::

::: lean def:tgi-interpolant
:::

我们用 $\mathcal{T}_N$ 表示由定义中的波函数张成的空间：当 $N$ 为奇数时，为 $e^{ikx}$ 与 $\lvert k \rvert \le n$；当 $N$ 为偶数时，为 $e^{ikx}$ 与 $\lvert k \rvert < n$，再加上 $\cos nx$。在两种情况下，该空间的维数均为 $N$。

::: theorem thm:tgi-interpolant (三角插值)
三角插值函数$p$满足$p(x_j) = f_j$对于$j = 0, \dots, N - 1$，且它是$\mathcal{T}_N$中具有这些值的唯一函数。如果所有$f_j$都是实数，则对于每一个实数$x$，$p(x)$也是实数。
:::

::: proof
在$x_j$处有$e^{ikx_j} = \omega^{jk}$；当$N$为偶数时，也有$\cos nx_j = (-1)^{j} = \omega^{jn}$。求和定义中的每个下标$k$模$N$恰好与$\{0, \dots, N - 1\}$中的一个下标同余，且$\omega^{jk}$与$\tilde{c}_k$都只依赖于$k$模$N$的余数。因此由@prop:tgi-inverse得$p(x_j) = \sum_{k = 0}^{N - 1} \tilde{c}_k \, \omega^{jk} = f_j$。

把$\mathcal{T}_N$中的函数映到它在各点处的$N$个值的映射，是从$N$维空间到$\mathbb{C}^{N}$的线性映射。我们已经证明它是满射，所以它也是单射，因此$\mathcal{T}_N$中的插值函数是唯一的。

若数据$f_j$是实数，则$\overline{\tilde{c}_k} = \frac{1}{N} \sum_j f_j \, \omega^{jk} = \tilde{c}_{-k}$。所以$k$与$-k$两项互为共轭，其和为实数；$k = 0$项是实数；当$N$为偶数时，系数$\tilde{c}_n = \frac{1}{N} \sum_j (-1)^{j} f_j$也是实数。
:::

::: lean thm:tgi-interpolant
:::

对于实数据，$k$与$-k$两项合起来是$2 \operatorname{Re}(\tilde{c}_k e^{ikx}) = a_k \cos kx + b_k \sin kx$，其中$a_k = 2 \operatorname{Re} \tilde{c}_k$和$b_k = -2 \operatorname{Im} \tilde{c}_k$。因此$p$是余弦与正弦之和，其中最高次余弦的系数为$\tilde{c}_n$而非$2\tilde{c}_n$，即其系数减半。

::: example ex:tgi-four (四个样本)
取$N = 4$和$f = (1, 2, 3, 4)$。这里$\omega = i$，而@eq:tgi-coefficients得出$F = (10, -2 + 2i, -2, -2 - 2i)$，所以$\tilde{c}_0 = \frac{5}{2}$，$\tilde{c}_1 = -\frac{1}{2} + \frac{1}{2} i$，$\tilde{c}_2 = -\frac{1}{2}$和$\tilde{c}_{-1} = \tilde{c}_3 = -\frac{1}{2} - \frac{1}{2} i$。然后
$$ p(x) = \frac{5}{2} - \cos x - \sin x - \frac{1}{2} \cos 2x . $$
在$x = 0, \frac{\pi}{2}, \pi, \frac{3\pi}{2}$处取值为$1, 2, 3, 4$。
:::

兰兰的 Go 函数`DFT`用直接求和计算@eq:tgi-coefficients，并用一张$N$次幂$\omega^{-m}$的表：

```go file=examples/C1/fourier/fourier.go region=dft
n := len(f)
w := make([]complex128, n) // w[m] = exp(-2 pi i m/N)
for m := range w {
    w[m] = cmplx.Rect(1, -2*math.Pi*float64(m)/float64(n))
}
F := make([]complex128, n)
for k := 0; k < n; k++ {
    var s complex128
    for j := 0; j < n; j++ {
        s += f[j] * w[j*k%n]
    }
    F[k] = s
}
return F
```

在@fig:tgi-opening中，按这种方式对$e^{\sin 2x}$的样本进行变换，然后在细网格上计算$p$。与第3章的多项式插值函数相比，它在相同点上有如下不同：它是周期函数，且随着$N$增大，误差下降很快。@sec:tgi-aliasing解释了原因。

一个反例说明为何最高次项必须是余弦函数。对于偶数$N = 2n$，将$\cos nx$替换为$\sin nx$。在点$\sin nx_j = \sin \pi j = 0$处，因此新空间中的函数在所有点上都为零，插值不再唯一。若将$\cos nx$替换为$e^{inx}$，插值又变得唯一，但实数据的插值结果不是实数：对于$f = (1, -1, 1, -1)$，它为$e^{2ix}$而非$\cos 2x$。

::: pitfall pit:tgi-index-order
一个 FFT 程序返回$F_0, \dots, F_{N - 1}$，其中下标为$k > N/2$的项对应频率$k - N$。若按存储的下标直接对$\sum_{k = 0}^{N - 1} \tilde{c}_k e^{ikx}$求和，结果在各点仍取$f_j$，但在点与点之间会剧烈振荡，频率最高可达$N - 1$。把下标$k$映射为$k - N$，用于$k > N/2$的情况，并把$k = N/2$处的余弦项减半。
:::

::: check chk:tgi-interpolation
1. 求样本 $(3, 0, 0)$ 对应 $N = 3$ 的插值函数。
2. 对于偶数$N$，证明$\tilde{c}_{N/2}$等于交错平均$\frac{1}{N} \sum_j (-1)^{j} f_j$。
3. $\mathcal{T}_6$的维数是多少？哪些波张成它？
:::
