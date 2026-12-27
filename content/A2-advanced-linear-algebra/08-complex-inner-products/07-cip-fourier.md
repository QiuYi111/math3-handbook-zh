---
title: 傅里叶级数与离散傅里叶变换
---

由@ex:cip-functions知，函数$e_k(x) = e^{ikx}$在@eq:cip-integral上正交归一。函数沿这些函数的坐标就是它的傅里叶系数。我们在$N$个点采样时，$e_k$变成$\mathbb{C}^N$的傅里叶基，见@fig:cip-opening，坐标便成为离散傅里叶变换。

## 傅里叶系数与傅里叶和

设$f$是定义在$[0, 2\pi]$上的函数，且积分@eq:cip-integral有意义。其傅里叶系数是内积
$$ c_k = \langle e_k, f \rangle = \frac{1}{2\pi}\int_0^{2\pi} e^{-ikx}f(x)\,dx \qquad (k \in \mathbb{Z}) . $$ {#eq:cip-fourier-coefficient}
$e_k$的共轭是$e^{-ikx}$，所以指数中的负号来自第一个位置。$N$阶的[傅里叶和]{.idx}是
$$ S_Nf = \sum_{k=-N}^{N} c_k\,e_k . $$
由@eq:cip-projection，$S_Nf$是$f$在$e_{-N}, \dots, e_N$张成空间上的正交投影。所以，在所有次数不超过$N$的三角多项式中，按@eq:cip-integral的长度衡量，$S_Nf$离$f$最近。

::: example ex:cip-sawtooth (锯齿波)
设$f(x) = (\pi - x)/2$，其中$0 < x < 2\pi$。把$f$看作周期函数，它是一个锯齿波，在每个$2\pi$的整数倍处跳跃$\pi$。则$c_0 = 0$，且对$k \neq 0$，分部积分给出
$$ c_k = -\frac{1}{4\pi}\int_0^{2\pi} x\,e^{-ikx}\,dx = -\frac{i}{2k} . $$
$k$与$-k$的项合并成一个正弦：$c_ke^{ikx} + c_{-k}e^{-ikx} = -\frac{i}{2k}(e^{ikx} - e^{-ikx}) = \frac{\sin kx}{k}$。所以
$$ S_Nf(x) = \sin x + \frac{\sin 2x}{2} + \dots + \frac{\sin Nx}{N} . $$
:::

@fig:cip-fourier-sums画出$S_1f$、$S_3f$和$S_{10}f$。当$N$增大时，这些和逐渐接近$f$，而在跳跃之间它们收敛于$f$。在每次跳跃附近，每个和都超出约跳跃量的 9%；这种情况对每个$N$都会发生。这就是[吉布斯现象]{.idx}。过冲所在区域越来越窄，所以它在$|f - S_Nf|^2$的积分中所占比例趋于 0。

::: figure fig:cip-fourier-sums {fig=a2-cip-fourier-sums width=0.95}
傅里叶级数$S_1f$、$S_3f$和$S_{10}f$（彩色）表示锯齿波$f(x) = (\pi - x)/2$（灰色）在$[0, 2\pi]$上的表现。每个级数是$f$在其次数的三角多项式上的正交投影。在$0$和$2\pi$处的跃变附近，级数出现过冲。
:::

锯齿波不连续，但@eq:cip-integral对它仍然有意义。@eq:cip-projection和@prop:cip-bessel的证明没有用到规则 3，所以它们适用。

## 傅里叶系数的贝塞尔不等式

对每个$N$，$e_{-N}, \dots, e_N$是正交归一的，所以由@prop:cip-bessel得
$$ \sum_{k=-N}^{N} |c_k|^2 \le \lVert f \rVert^2 = \frac{1}{2\pi}\int_0^{2\pi} |f(x)|^2\,dx . $$
这个界与$N$无关，所以级数$\sum_k |c_k|^2$收敛，且当$|k| \to \infty$时$c_k \to 0$。

对锯齿波，$|c_k|^2 = 1/(4k^2)$，且$\lVert f \rVert^2 = \frac{1}{2\pi}\int_0^{2\pi} \frac{(\pi - x)^2}{4}\,dx = \frac{\pi^2}{12}$。在@fig:cip-bessel-bars中，$|c_k|^2$的和始终低于$\pi^2/12$并趋近于它。对每个这样的$f$，这些和收敛于$\lVert f \rVert^2$。这就是[帕塞瓦尔定理]{.idx}，其证明属于分析学。对锯齿波，它给出$2\sum_{k=1}^{\infty} \frac{1}{4k^2} = \frac{\pi^2}{12}$，即
$$ \sum_{k=1}^{\infty} \frac{1}{k^2} = \frac{\pi^2}{6} . $$

::: figure fig:cip-bessel-bars {fig=a2-cip-bessel-bars width=0.95}
锯齿波的贝塞尔不等式。左图：画出$-8 \le k \le 8$的$|c_k|^2 = 1/(4k^2)$条形，高度放大 10 倍。右图：对$N = 1, \dots, 20$，在$|k| \le N$上的条形之和（彩色点，同一比例）始终低于位于$\lVert f \rVert^2 = \pi^2/12$处的虚线，并趋近于它。
:::

## $\mathbb{C}^N$的傅里叶基

电脑把信号存为$\mathbb{C}^N$中的$N$个样本$x = (x_0, \dots, x_{N-1})$，编号从 0 开始。设$\omega = e^{2\pi i/N}$，它是原始的$N$次单位根。在$N$个点$2\pi j/N$处对$e_k$采样，再除以$\sqrt N$。这样得到的向量$f_k$的分量为
$$ f_k(j) = \frac{\omega^{jk}}{\sqrt N} = \frac{e^{2\pi ijk/N}}{\sqrt N}, \qquad j = 0, \dots, N - 1 . $$
由于$\omega^N = 1$，向量$f_k$和$f_{k+N}$相等，因此有$N$个不同的向量$f_0, \dots, f_{N-1}$。@fig:cip-opening为$N = 8$画出了这些向量。

::: proposition prop:cip-dft-unitary (傅里叶基是正交归一的) {lean="none: Mathlib has the discrete Fourier transform on ZMod N, but not the unitary matrix of the Fourier basis of C to the N"}
对每个$N \ge 1$，向量$f_0, \dots, f_{N-1}$构成$\mathbb{C}^N$的正交归一基。所以$N \times N$矩阵$U$是酉矩阵，其元素为$U_{jk} = \omega^{jk}/\sqrt N$，各列是$f_k$。
:::

::: proof
由@eq:cip-standard，
$$ \langle f_j, f_k \rangle = \frac1N\sum_{m=0}^{N-1} \overline{\omega^{mj}}\,\omega^{mk} = \frac1N\sum_{m=0}^{N-1} q^m, \qquad q = \omega^{k - j} , $$
因为 $\overline{\omega} = \omega^{-1}$。若 $j = k$，则 $q = 1$且和为 $N$，所以 $\langle f_k, f_k \rangle = 1$。若 $j \neq k$，则 $0 < |k - j| < N$，所以 $q \neq 1$，而 $q^N = 1$。几何级数和为 $(q^N - 1)/(q - 1) = 0$。因此该向量列是正交归一的。一个包含 $N$个向量的正交归一向量列在 $\mathbb{C}^N$维空间中构成一组基，其列向量组成的矩阵是酉矩阵，依据 @thm:cip-unitary-equivalent中的测试6。
:::

## 离散傅里叶变换

::: definition def:cip-dft (离散傅里叶变换)
$\mathbb{C}^N$中 $x$ 的**离散傅里叶变换**是它在傅里叶基下的坐标向量 $X = U^*x$：
$$ X_k = \langle f_k, x \rangle = \frac{1}{\sqrt N}\sum_{j=0}^{N-1} e^{-2\pi ijk/N}\,x_j, \qquad k = 0, \dots, N - 1 . $$
:::

::: lean def:cip-dft
:::

坐标 $X_k$ 表示信号中波 $f_k$ 的含量。由于 $U$ 是酉矩阵，逆变换为 $x = UX = \sum_k X_kf_k$，指数中取正号。由 @eq:cip-parseval，变换保持长度和内积：$\lVert X \rVert = \lVert x \rVert$ 和 $\langle X, Y \rangle = \langle x, y \rangle$。

::: example ex:cip-dft-four (四阶变换)
对于$N = 4$、$\omega = i$和$\sqrt N = 2$。取$x = (1, 2, 3, 4)$。幂$e^{-2\pi ijk/4} = (-i)^{jk}$给出
$$ X_0 = \tfrac12(1 + 2 + 3 + 4) = 5, \qquad X_1 = \tfrac12(1 - 2i - 3 + 4i) = -1 + i , $$
$$ X_2 = \tfrac12(1 - 2 + 3 - 4) = -1, \qquad X_3 = \tfrac12(1 + 2i - 3 - 4i) = -1 - i . $$
作为验证，$\lVert X \rVert^2 = 25 + 2 + 1 + 2 = 30 = 1 + 4 + 9 + 16 = \lVert x \rVert^2$。
:::

::: check chk:cip-dft-constant
求 $\mathbb{C}^N$ 中常数向量 $x = (1, 1, \dots, 1)$ 的离散傅里叶变换。
:::

许多程序（如 numpy）在变换中不加因子，而在逆变换中加入 $1/N$。它们的变换是 $\sqrt N\,X$，其矩阵不是酉矩阵。我们的形式在两边都加入 $1/\sqrt N$，是唯一能使变换成为酉矩阵的缩放方式。

## 计算变换

公式 @def:cip-dft 把每个 $X_k$ 都算作一个长度为 $N$ 的内积。

::: algorithm alg:cip-dft (离散傅里叶变换)
1. 一个向量 $x = (x_0, \dots, x_{N-1})$ 的 $\mathbb{C}^N$
2. 对于$m = 0, \dots, N - 1$：
3. | $w_m \leftarrow e^{-2\pi im/N}/\sqrt N$
4. 对于$k = 0, \dots, N - 1$：
5. | $X_k \leftarrow \sum_{j=0}^{N-1} w_{jk \bmod N}\,x_j$
6. 返回 $X$
:::

第 5 步使用了 $\omega^{-jk} = \omega^{-(jk \bmod N)}$，所以第 3 步的 $N$ 个根都是求和所需的幂。Go 函数 `DFT` 按这些步骤计算。

```go file=examples/A2/fourier/fourier.go region=dft
n := len(x)
w := make([]complex128, n) // w[m] = exp(-2 pi i m/N)/sqrt N
for m := range w {
    w[m] = cmplx.Rect(1/math.Sqrt(float64(n)), -2*math.Pi*float64(m)/float64(n))
}
X := make([]complex128, n)
for k := 0; k < n; k++ {
    var sum complex128
    for j := 0; j < n; j++ {
        sum += w[j*k%n] * x[j] // conj(f_k(j)) x_j
    }
    X[k] = sum
}
return X
```

该测试对 $N \le 32$ 和 @ex:cip-dft-four 检验 $U^*U = I$。该函数需要 $N^2$ 次复数乘法，在每秒 44100 个样本时，一秒声音大约需要 $2 \times 10^9$ 次乘法。当 $N$ 是 2 的幂时，Cooley–Tukey[@cooley1965] 的快速傅里叶变换大约需要 $N\log_2 N$ 次乘法。@exr:cip-fft 给出了它的推导。

