---
title: 声音编码的出路
---

声音编码器希望系数个数与样本数相同，块之间平滑重叠，并能精确重构。巴利安–洛定理禁止了指数函数的情况。该定理对余弦函数没有限制，而用余弦函数是可以做到的。

我们在$\mathbb{Z}$上研究序列。设$N \ge 1$。块的长度为$2N$，步长为$N$，因此每个样本属于两个块。设实窗函数$w[0], \dots, w[2N - 1]$满足
$$ w[2N - 1 - n] = w[n] , \qquad w[n]^2 + w[n + N]^2 = 1 \quad (0 \le n < N) . $$ {#eq:tfrq-pb}
第一个条件是对称性。第二个是重叠相加条件，其中$v = w$。*正弦窗*$w[n] = \sin \frac{\pi (n + 1/2)}{2N}$满足这两个条件（@exr:tfrq-sine-window）。向量为
$$ \varphi_{m, k}[mN + n] = w[n] \, c_k[n] , \qquad c_k[n] = \sqrt{\frac2N} \, \cos \Big( \frac\pi N \Big( n + \frac12 + \frac N2 \Big) \Big( k + \frac12 \Big) \Big) , $$ {#eq:tfrq-mdct}
对于$0 \le n < 2N$，在其他所有位置为$0$。这里$m \in \mathbb{Z}$是块的编号，且$0 \le k < N$。每$2N$个样本的块只有$N$个频率。

::: theorem thm:tfrq-mdct (加窗余弦) {lean="none: the orthonormal basis of windowed cosines needs the Princen-Bradley condition and the time domain aliasing cancellation, which has no short proof from Mathlib"}
如果$w$满足@eq:tfrq-pb，则向量$\varphi_{m, k}$、$m \in \mathbb{Z}$、$0 \le k < N$构成$\ell^2(\mathbb{Z})$的一组正交归一基。
:::

::: proof
我们要证明：每个块返回其样本加上镜像，而相邻块的镜像相互抵消。

*第1步：核函数。*对不是$2N$的倍数的整数$r$，和$\sum_{k=0}^{N-1} \cos \frac{\pi r (k + 1/2)}{N}$等于$\frac{\sin \pi r}{2 \sin(\pi r/2N)} = 0$。当$r = 0$和$r = 4N$时，它为$N$；当$r = 2N$时，它为$-N$。两个余弦的乘积等于两个余弦之和的一半，因此取$r = n - n'$和$r = n + n' + 1 + N$可得
$$ \sum_{k=0}^{N-1} c_k[n] \, c_k[n'] = \delta_{n', n} - \delta_{n', N - 1 - n} + \delta_{n', 3N - 1 - n} , \qquad 0 \le n, n' < 2N . $$ {#eq:tfrq-mdct-kernel}
这里$\delta_{a, b}$在$a = b$时为$1$，否则为$0$。第二项需要$n < N$，第三项需要$n \ge N$，所以它们中至多一个不为$0$。当$N$为奇数时，它可以在$n' = n$处与第一项相遇，然后两个值相加。

*第二步：一个块。* 设$x$仅有有限个非零值，且设$z_m = \sum_k \langle \varphi_{m, k}, x \rangle \, \varphi_{m, k}$。对于$0 \le j < N$，@eq:tfrq-mdct-kernel在块$m$的前半部分给出，而在块$m - 1$的后半部分给出。
$$ \begin{aligned} z_m[mN + j] &= w[j]^2 \, x[mN + j] - w[j] \, w[N - 1 - j] \, x[mN + N - 1 - j] , \\ z_{m-1}[mN + j] &= w[N + j]^2 \, x[mN + j] + w[N + j] \, w[2N - 1 - j] \, x[mN + N - 1 - j] . \end{aligned} $$ {#eq:tfrq-mirror}

*第3步：相消。*由$w$的对称性，有$w[N + j] = w[N - 1 - j]$和$w[2N - 1 - j] = w[j]$。因此求和中的两个镜像项相互抵消。由@eq:tfrq-pb中的第二个条件，其余部分为$x[mN + j]$。其他块在该位置为$0$，所以
$$ x = \sum_{m, k} \langle \varphi_{m, k}, x \rangle \, \varphi_{m, k} , \qquad \lVert x \rVert^2 = \sum_{m, k} |\langle \varphi_{m, k}, x \rangle|^2 . $$ {#eq:tfrq-mdct-parseval}
第二个公式是第一个公式与$x$的内积。有限序列在$\ell^2(\mathbb{Z})$中是稠密的，因此对所有$x \in \ell^2(\mathbb{Z})$成立，且这些向量构成一个紧帧，其帧界为$A = 1$。

*第4步：范数。* 由$\cos^2 \alpha = \frac12 (1 + \cos 2\alpha)$，
$$ \lVert \varphi_{m, k} \rVert^2 = \frac1N \sum_{n=0}^{2N-1} w[n]^2 + \frac1N \sum_{n=0}^{2N-1} w[n]^2 \cos \Big( \frac{2\pi}{N} \Big( n + \frac12 + \frac N2 \Big) \Big( k + \frac12 \Big) \Big) . $$
由@eq:tfrq-pb，第一个和为$N$。在$n$处和在$2N - 1 - n$处的角之和为$6\pi (k + \frac12) = 6\pi k + 3\pi$，所以它们的余弦互为相反数，于是第二个和为$0$。因此所有范数都为$1$。现在，对于$x = \varphi_{m, k}$，@eq:tfrq-mdct-parseval写为$1 = 1 + \sum |\langle \varphi_{m', k'}, \varphi_{m, k} \rangle|^2$，其中求和遍及所有其他配对。所以这些向量是正交归一的；再由@eq:tfrq-mdct-parseval可知它们是完备的。
:::

从$x$到数$y_m[k] = \langle \varphi_{m, k}, x \rangle$的映射称为**改进离散余弦变换**。@fig:tfrq-mdct展示了其中三个向量。

::: figure fig:tfrq-mdct {fig=c6-tfrq-mdct width=0.9}
正弦窗在$N = 16$时的向量$\varphi_{0, 2}$、$\varphi_{1, 3}$和$\varphi_{2, 1}$，分别来自三个相邻的块（从上到下）。细线是窗函数。这些向量彼此重叠，但每一对都正交。
:::

::: algorithm alg:tfrq-mdct (带重叠的余弦变换)
1. 输入：一段长度为$MN$的记录$x$，其后补零，以及一个长度为$2N$的窗函数$w$，满足@eq:tfrq-pb
2. 对每个块$m = -1, \dots, M - 1$和每个$k = 0, \dots, N - 1$
3. 令$y_m[k] = \sum_{n=0}^{2N-1} w[n] \, c_k[n] \, x[mN + n]$
4. 逆过程：令$x = 0$，并对每个块，对$0 \le n < 2N$做：将$w[n] \sum_k y_m[k] \, c_k[n]$加到$x[mN + n]$上
:::

```go file=examples/C6/timefreq/timefreq.go region=mdct
M := len(x) / N
y := make([][]float64, M+1)
for m := range y {
    y[m] = make([]float64, N)
    for n := range 2 * N {
        p := (m-1)*N + n
        if p < 0 || p >= len(x) {
            continue
        }
        for k := range N {
            y[m][k] += w[n] * cosine(N, n, k) * x[p]
        }
    }
}
return y
```

按原样，该程序对每个块需要$2N^2$次乘积运算。快速余弦变换将其减少为$N \log_2 N$的倍数。

::: example ex:tfrq-mdct (用余弦表示的块信号)
设$x = (3, 5, 4, 8, 13, 11, 7, 5)$且$N = 4$，使用正弦窗。$w$的前半部分为$0.1951, 0.5556, 0.8315, 0.9808$。共有三个块，因为第一个和最后一个半块都需要一个搭档：

| $m$ | $y_m[0], \ y_m[1], \ y_m[2], \ y_m[3]$ | 能量 |
| --- | --- | --- |
| $-1$ | $-7.072, \ -3.130, \ 0.617, \ 0.889$ | $60.98$ |
| $0$ | $-20.038, \ -0.519, \ 3.074, \ -0.295$ | $411.33$ |
| $1$ | $-0.890, \ 1.528, \ -0.156, \ -1.594$ | $5.69$ |

这些能量之和为$478 = \lVert x \rVert^2$。最大的系数占其$84.0$%，前两个最大的系数占$94.5$%。由@eq:tfrq-mirror可知，块$0$返回样本$x[0], \dots, x[3]$与其镜像的混合，而块$-1$去除镜像。

矩形窗$w = \frac{1}{\sqrt2}$也满足@eq:tfrq-pb。用它时，两个最大的系数只占$81.7$%。矩形窗在每个块的端点处截断记录，而跳跃把能量分散到许多频率上。
:::

编码器保留大系数，对其进行舍入，并丢弃小系数。由帕塞瓦尔恒等式，误差的能量等于系数变化的能量。同样的构造在直线上也成立：光滑的窗函数和余弦给出$L^2(\mathbb{R})$的正交归一基，其窗函数在时间和频率上都很好[@mallat2009，第8章]。巴利安–洛定理并未被违反。余弦是两个指数函数之和，因此每个向量在平面上有两个框，分别位于$\xi$和$-\xi$。

::: check chk:tfrq-mdct
1. 当$N = 1$时，$w[n]$可以取哪些值？
2. 对一个由$M$个块、每块$N$个样本组成的记录，该变换给出多少个系数？
3. @ex:tfrq-mdct中除两个最大系数外的所有系数都被丢弃。记录误差的范数是多少？
:::
