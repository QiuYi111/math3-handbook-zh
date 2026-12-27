---
title: 应用
---

## 循环矩阵

群的平移彼此可交换，而特征同时是所有平移的特征向量：$\chi(x - a) = \overline{\chi(a)} \chi(x)$。因此，与每个平移都可交换的线性映射，应当以特征为基时是对角的。

::: proposition prop:fagr-circulant (与平移可交换的映射) {lean="none: Mathlib has no circulant operators diagonalized by characters"}
设$T$是$G$上函数空间的线性映射。映射$T$与所有平移$(\tau_a f)(x) = f(x - a)$可交换，当且仅当$G$上存在函数$c$，使得
$$ (Tf)(x) = \sum_{y \in G} c(x - y) f(y) . $$ {#eq:fagr-circulant}
那么每个特征$\chi$都是$T$的特征向量，对应的特征值为
$$ \lambda_\chi = \sum_{y \in G} c(y) \, \overline{\chi(y)} = |G| \, \hat c(\chi) . $$ {#eq:fagr-eigenvalue}
:::

::: proof
设$T$与平移可交换，并设$c = T\delta_0$。由$\delta_y = \tau_y \delta_0$得$(T\delta_y)(x) = c(x - y)$，由$f = \sum_y f(y) \delta_y$得@eq:fagr-circulant。反之，设$T$如@eq:fagr-circulant，在$(T\tau_a f)(x) = \sum_z c(x - z) f(z - a)$的和中代入$y = z - a$，它变成$\sum_y c(x - a - y) f(y) = (Tf)(x - a)$。

对于$f = \chi$，代入$y = x - z$：$(T\chi)(x) = \sum_z c(z) \chi(x - z) = \chi(x) \sum_z c(z) \overline{\chi(z)}$。
:::

对于$G = \mathbb{Z}/N\mathbb{Z}$，$T$的矩阵在第$x$行第$y$列的元素是$c(x - y)$。每一行都是上一行向右移动一位，最后一个元素回到最前面：这个矩阵是循环矩阵。它的第一列是$c$。在A2的@exr:spec-circulant中，数列$c_0, \dots, c_{N-1}$是第一行，所以那里有$c(-j) = c_j$，在$\chi_k$处的特征值为$\sum_j c_j e^{2\pi i jk/N}$，取正号。

## 只有正负号

在$G = (\mathbb{Z}/2\mathbb{Z})^n$中，元素是由比特组成的列表$x = (x_1, \dots, x_n)$。由@prop:fagr-product，特征是
$$ \chi_a(x) = (-1)^{a \cdot x} , \qquad a \cdot x = a_1 x_1 + \dots + a_n x_n , \qquad a \in (\mathbb{Z}/2\mathbb{Z})^n . $$ {#eq:fagr-walsh-character}
$2^n \times 2^n$矩阵$W_n$的元素是$(-1)^{a \cdot x}$，只取$1$和$-1$两个值。映射$f \mapsto W_n f$是**沃尔什-哈达玛变换**：
$$ (W_n f)(a) = \sum_{x} (-1)^{a \cdot x} f(x) = 2^n \hat f(\chi_a) . $$ {#eq:fagr-walsh}
@fig:fagr-walsh展示了$n = 3$的矩阵。

::: figure fig:fagr-walsh {fig=n8-fagr-walsh width=0.8}
矩阵$W_3$，其行和列由三个比特编号。含有$-1$的格被涂色。粗线把它分成块$W_2$、$W_2$、$W_2$和$-W_2$。
:::

::: proposition prop:fagr-walsh (沃尔什-哈达玛变换) {lean="none: Mathlib has no Walsh-Hadamard transform"}
1. $W_n$是对称的，且$W_n^2 = 2^n I$。因此$f = 2^{-n} W_n (W_n f)$。
2. 把这些列表按二进制数排序，以$x_1$为首位。于是$W_0 = (1)$，且
$$ W_n = \begin{pmatrix} W_{n-1} & W_{n-1} \\ W_{n-1} & -W_{n-1} \end{pmatrix} . $$ {#eq:fagr-walsh-blocks}
3. $W_n f$可以用$n 2^n$次加减法算出，不需要乘法。
:::

::: proof
1. 矩阵是对称的，因为$a \cdot x = x \cdot a$。$W_n^2$在$(a, b)$处的元素是$\sum_x \chi_a(x) \chi_b(x) = 2^n \langle \chi_a, \chi_b \rangle$，当$a = b$时它等于$2^n$，否则等于$0$。
2. 拆出第一位：$(-1)^{a \cdot x} = (-1)^{a_1 x_1} (-1)^{a_2 x_2 + \dots + a_n x_n}$。因子$(-1)^{a_1 x_1}$只在$a_1 = x_1 = 1$的块中等于$-1$。
3. 设$u$和$v$分别是$f$的前半和后半部分。由@eq:fagr-walsh-blocks，$W_n f$的两半是$W_{n-1} u + W_{n-1} v$和$W_{n-1} u - W_{n-1} v$。因此运算次数满足$c_n = 2c_{n-1} + 2^n$，其中$c_0 = 0$，由归纳法可得$c_n = n 2^n$：$2(n - 1)2^{n-1} + 2^n = n 2^n$。
:::

::: algorithm alg:fagr-walsh (快速沃尔什-哈达玛变换)
1. 输入：一个由$N = 2^n$个数组成的列表$f$。
2. 对$m = 1, 2, 4, \dots, \frac N2$：把$f$切成每块长度$2m$的块。在每个块中，对$k = 0, \dots, m - 1$，把位置$k$和$k + m$处的元素$u, v$分别换成$u + v$和$u - v$。
3. $f$现在成立$W_n f$。
:::

```go file=examples/N8/fft/fft.go region=walsh
for m := 1; m < N; m *= 2 {
    for s := 0; s < N; s += 2 * m {
        for k := s; k < s+m; k++ {
            f[k], f[k+m] = f[k]+f[k+m], f[k]-f[k+m]
            count += 2
        }
    }
}
return count
```

对于$f = (1, 0, 1, 0, 0, 1, 1, 0)$，三次传递得到$(1, 1, 1, 1, 1, -1, 1, 1)$，然后得到$(2, 2, 0, 0, 2, 0, 0, -2)$，然后得到$W_3 f = (4, 2, 0, -2, 0, 2, 0, 2)$。

## 随机游走

$\mathbb{Z}/N\mathbb{Z}$上的一个随机游走从$0$出发。每一步它都以概率$\frac12$留在原处，并以各为$\frac14$的概率移动$1$或$-1$。设$p_n(x)$表示经过$n$步后它位于$x$的概率。要经过多长时间，各个位置才都大致等可能？

一步是$p_{n+1}(x) = \sum_y \mu(x - y) p_n(y)$与$\mu(0) = \frac12$和$\mu(1) = \mu(-1) = \frac14$对$N \ge 3$进行运算。通过@prop:fagr-circulant这一步，使$\chi_k$的系数乘以
$$ \lambda_k = \frac12 + \frac14 \Big( e^{2\pi i k/N} + e^{-2\pi i k/N} \Big) = \frac{1 + \cos(2\pi k/N)}{2} = \cos^2 \frac{\pi k}{N} . $$ {#eq:fagr-walk-eigenvalue}
由于$\hat p_0(k) = \frac1N$，反演得到
$$ p_n(x) = \frac1N \sum_{k=0}^{N-1} \Big( \cos \frac{\pi k}{N} \Big)^{2n} e^{2\pi i kx/N} . $$ {#eq:fagr-walk}
含有$k = 0$的项是$\frac1N$，其余各项趋于$0$。与均匀分布的距离由$d_n = \frac12 \sum_x \big| p_n(x) - \frac1N \big|$衡量，它是所有位置集合$S$上$\big| p_n(S) - \frac{|S|}{N} \big|$的最大值。这里$p_n(S)$是随机游走经过$n$步后处于$S$的概率。@fig:fagr-random-walk展示了三种分布。

::: figure fig:fagr-random-walk {fig=n8-fagr-random-walk width=1.0}
在$\mathbb{Z}/12\mathbb{Z}$上的行走，以概率$\frac12$保持不动：第$1$、$5$和$25$步之后的分布$p_n$。虚线的高度为$\frac{1}{12}$。距离$d_n$分别为$0.7500$、$0.4740$和$0.1100$。
:::

由柯西-施瓦茨不等式和普朗歇尔恒等式
$$ d_n^2 \le \frac N4 \sum_x \Big| p_n(x) - \frac1N \Big|^2 = \frac14 \sum_{k=1}^{N-1} \Big( \cos \frac{\pi k}{N} \Big)^{4n} . $$ {#eq:fagr-walk-upper}
对于$0 \le u < \frac{\pi}{2}$我们有$\cos u \le e^{-u^2/2}$：函数$\frac{u^2}{2} + \log \cos u$在$0$处为零，且其导数$u - \tan u$非正。$k$与$N - k$的项相等，因此$d_n^2 \le \frac12 \sum_{k \ge 1} e^{-2\pi^2 k^2 n/N^2}$。当$n$是$N^2$的较大倍数时，此式很小。另一方面，$\sum_x p_n(x) \overline{\chi_1(x)} = \lambda_1^n$与$\sum_x \overline{\chi_1(x)} = 0$给出
$$ \Big( \cos \frac{\pi}{N} \Big)^{2n} = \Big| \sum_x \Big( p_n(x) - \frac1N \Big) \overline{\chi_1(x)} \Big| \le 2 d_n , $$ {#eq:fagr-walk-lower}
所以$d_n$在$n$与$N^2$可比之前并不小。混合时间，即第一个$n$与$d_n \le \frac14$，对$N = 12$是$14$，对$N = 24$是$55$，对$N = 48$是$219$。当$N$加倍时，所需时间大约增长四倍。@levin2017研究了多种链的此类时间。

兰兰可以停留的规则对于偶数$N$是必需的。始终以$1$或$-1$移动的行走具有特征值$\cos \frac{2\pi k}{N}$，在$k = \frac N2$处它是$-1$。其在总和中的项不会趋于$0$：经过奇数步后，步行者始终位于奇数位置。

## JPEG格式的余弦

A1在13.7节提到，JPEG格式用一组余弦基来写一块$8 \times 8$像素。这个基来自一个点数加倍的群的字符。设$x_0, \dots, x_{n-1}$是一行中的数值。$\mathbb{Z}/n\mathbb{Z}$上的变换把这一行看作周期的，而从$x_{n-1}$跳回$x_0$需要许多波。所以先反射这一行：令$y_j = x_j$和$y_{2n-1-j} = x_j$，其中$0 \le j < n$。对$\mathbb{Z}/2n\mathbb{Z}$的普通求和把项$j$与$2n - 1 - j$以及$e^{-2\pi i(2n - 1 - j)k/2n} = e^{\pi i(j + 1)k/n}$合在一起。所以
$$ Y_k = \sum_{j=0}^{n-1} x_j \Big( e^{-\pi i jk/n} + e^{\pi i(j + 1)k/n} \Big) = 2 e^{\pi i k/2n} \sum_{j=0}^{n-1} x_j \cos \frac{\pi k (j + \frac12)}{n} . $$ {#eq:fagr-cosine}
最后一项，即$k = 0, \dots, n - 1$，是行的离散余弦变换。JPEG 对块的行和列分别应用$n = 8$，直到乘上常数因子为止。反射行在其两端没有跳跃。对于平滑的图像，大多数具有较大$k$的系数则较小，该格式用较少的数字来存储它们。

::: check chk:fagr-uses
1. 具有第一列$(0, 1, 0)$的循环矩阵作用于$\mathbb{Z}/3\mathbb{Z}$上的函数。它的特征值是什么？
2. $W_n f$是多少，如果$f$处处是$1$？
3. 哪一个$k \ne 0$在@eq:fagr-walk中衰减最慢？
:::
