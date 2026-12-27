---
title: 快速算法
---

设$\varphi$和$\psi$如@thm:wvlt-mallat-meyer所示，滤波器为$h$和$g$。对于$f \in L^2(\mathbb{R})$令
$$ a_j[k] = \langle \varphi_{j, k}, f \rangle , \qquad d_j[k] = \langle \psi_{j, k}, f \rangle . $$ {#eq:wvlt-coefficients}
$a_j$描述$f$在尺度$j$上的情况，而$d_j$是通向尺度$j + 1$的细节。计算它们只需要第一尺度上的积分，而且我们始终不需要函数$\varphi$和$\psi$本身。

::: theorem thm:wvlt-fast (快速小波变换) {lean="none: the fast wavelet transform needs the scaling functions and wavelets of a multiresolution analysis, which Mathlib does not have"}
对所有 $j$, $k$, $n \in \mathbb{Z}$,
$$ a_j[k] = \sum_n \overline{h[n]} \, a_{j + 1}[2k + n] , \qquad d_j[k] = \sum_n \overline{g[n]} \, a_{j + 1}[2k + n] , $$ {#eq:wvlt-down}
$$ a_{j + 1}[n] = \sum_k h[n - 2k] \, a_j[k] + \sum_k g[n - 2k] \, d_j[k] . $$ {#eq:wvlt-up}
:::

::: proof
@eq:wvlt-two-scale 的第一个公式在 $j$ 尺度下变为 $\varphi_{j, k} = \sum_n h[n] \, \varphi_{j + 1, 2k + n}$。与 $f$ 的内积得到 @eq:wvlt-down 中的第一个和，$\psi_{j, k}$ 以类似方式得到第二个和。由 @lem:wvlt-unitary 可知，从 $(a_j, d_j)$ 到 @eq:wvlt-up 右侧的映射是幺正的。其逆映射是它的伴随，即 @eq:wvlt-down。因此，它将 $(a_j, d_j)$ 映射回 $a_{j + 1}$。
:::

对于哈尔变换，这些就是@eq:wvlt-haar-step和@eq:wvlt-haar-back。把@eq:wvlt-down反复用于平均值的过程就是**快速小波变换**。用@def:smpl-resampling的话说，@eq:wvlt-down是一个滤波器，脉冲为$\overline{h[-n]}$，随后进行下采样，也就是每两个值丢掉一个。往回走是先上采样，即插入零值，再依次通过滤波器$h$和$g$（@fig:wvlt-tree）。

::: figure fig:wvlt-tree {fig=c6-wvlt-tree width=0.95}
变换的三个步骤。每个方框是一个滤波器，这里是$\bar h[n] = \overline{h[-n]}$或$\bar g[n] = \overline{g[-n]}$；每个标有$\downarrow 2$的圆圈保留每隔一个的值。细节立刻从树中输出，平均值继续传下去。记录有$N$个样本时，得到$\frac N2 + \frac N4 + \frac N8$个细节和$\frac N8$个平均值。
:::

*运算量。* 设滤波器有$L$个抽头，记录有$N$个样本。一步要计算$N$个数：$\frac N2$个平均值和$\frac N2$个细节，每个数的运算少于$2L$次。下一步从$\frac N2$个数开始。整个过程的运算次数少于
$$ 2LN \Big( 1 + \frac12 + \frac14 + \dots \Big) = 4LN $$ {#eq:wvlt-cost}
多少次。快速傅里叶变换大约需要$5 N \log_2 N$次。当$L = 4$和$N = 2^{20}$时，前者是$100N$次，后者是$16N$次。

*记录的末端。* 记录$x[0], \dots, x[N - 1]$的样本个数为偶数$N$，末端右侧没有值。最简单的做法是用周期$N$把它延续下去。这样@eq:wvlt-down得到周期为$\frac N2$的序列，对点$\omega = \frac{2\pi k}{N}$处的离散变换，@eq:wvlt-pair成立。所以一次变换是一个大小为$N$的正交矩阵，并保持能量。代价是：若$x[0]$和$x[N - 1]$不同，末端会出现虚假跳变。用反射来延续就没有这种跳变，但需要@sec:wvlt-lifting中的对称滤波器。

::: algorithm alg:wvlt-fast (一段记录的快速小波变换)
1. 输入：长度为$N$的实数记录$x$，实数滤波器$h[0], \dots, h[L - 1]$，以及步数$s$，满足$2^s$整除$N$
2. 设$a = x$，对$2 - L \le n \le 1$取$g[n] = (-1)^n h[1 - n]$
3. 对$i = 1, \dots, s$：设$M$为$a$的长度；对$0 \le k < \frac M2$，令$a'[k] = \sum_n h[n] \, a[(2k + n) \bmod M]$和$d_i[k] = \sum_n g[n] \, a[(2k + n) \bmod M]$；用$a'$替换$a$
4. 输出：$a, d_s, \dots, d_1$
5. 回溯方法：对于 $i = s, \dots, 1$，从长度为 $M$（即 $a$ 长度的两倍）的零记录开始，在所有 $k$、$n$ 的位置上添加 $h[n] \, a[k] + g[n] \, d_i[k]$，位于 $(2k + n) \bmod M$ 处，得到结果 $a$
:::

```go file=examples/C6/wavelet/wavelet.go region=step

// Step sends a record of even length M to its averages and its details.
func Step(x, h []float64) (a, d []float64) {
    M, L := len(x), len(h)
    a, d = make([]float64, M/2), make([]float64, M/2)
    for k := range a {
        for n, c := range h {
            a[k] += c * x[(2*k+n)%M]
            // g[1-n] = -(-1)^n h[n], read at the place 2k + 1 - n
            d[k] += sign(n+1) * c * x[(2*k+1-n+L*M)%M]
        }
    }
    return a, d
}

// Back undoes Step.
func Back(a, d, h []float64) []float64 {
    M, L := 2*len(a), len(h)
    x := make([]float64, M)
    for k := range a {
        for n, c := range h {
            x[(2*k+n)%M] += c * a[k]
            x[(2*k+1-n+L*M)%M] += sign(n+1) * c * d[k]
        }
    }
    return x
}

```

::: example ex:wvlt-four-taps (一步四次出水再返回)
取Daubechies的四抽头滤波器，它由@sec:wvlt-daubechies构造：
$$ h = \tfrac{1}{4\sqrt2} \big( 1 + \sqrt3, \ 3 + \sqrt3, \ 3 - \sqrt3, \ 1 - \sqrt3 \big) = (0.482963, \ 0.836516, \ 0.224144, \ -0.129410) . $$ {#eq:wvlt-four}
然后 $(g[-2], g[-1], g[0], g[1]) = (h[3], -h[2], h[1], -h[0])$。对于周期为 $8$的块信号 $x = (3, 5, 4, 8, 13, 11, 7, 5)$，
$$ a[0] = 3 h[0] + 5 h[1] + 4 h[2] + 8 h[3] = 5.4928 . $$
一步得到
$$ a = (5.4928, \ 10.1143, \ 16.4022, \ 7.5887) , \qquad d = (-1.9319, \ -2.0266, \ 3.2513, \ -0.7071) . $$
能量为$459.09$和$18.91$，总和为$478$。返回路径得到$x[2] = h[2] a[0] + h[0] a[1] + g[0] d[1] + g[-2] d[2] = 1.2312 + 4.8849 - 1.6953 - 0.4208 = 4.0000$。在斜坡上$(0, 1, \dots, 7)$的细节是$(-2.83, 0, 0, 0)$。滤波器只看到末端的虚假跳跃，因为$g$与直线正交。对于哈尔变换，斜坡的四个细节都是$-0.71$。
:::

*起点。* 算法在最细尺度上需要$a_J$。实际中我们只有样本$f(2^{-J} k)$。如果$\int \varphi = 1$且$f$连续，那么$\varphi_{J, k}$很短，并且
$$ a_J[k] = 2^{-J/2} \int_{\mathbb{R}} \overline{\varphi(y)} \, f\big( 2^{-J} (y + k) \big) \, dy \approx 2^{-J/2} f(2^{-J} k) . $$ {#eq:wvlt-start}
所以，样本在至多一个因子上取代$a_J$。

## 滤波器组

这个算法只涉及序列，不需要函数。一对滤波器加上下采样，再配上返回用的一对滤波器，就构成一个**滤波器组**。它在什么条件下能精确还原每一个信号？设分析滤波器为$\tilde h$、$\tilde g$，综合分析滤波器为$h$、$g$，都只有有限长，并令
$$ a[k] = \sum_n \overline{\tilde h[n - 2k]} \, x[n] , \quad d[k] = \sum_n \overline{\tilde g[n - 2k]} \, x[n] , \quad y[n] = \sum_k h[n - 2k] \, a[k] + \sum_k g[n - 2k] \, d[k] . $$ {#eq:wvlt-bank}
设$m_0$、$m_1$、$\tilde m_0$、$\tilde m_1$分别为$h$、$g$、$\tilde h$、$\tilde g$的变换，除以$\sqrt2$。

::: proposition prop:wvlt-perfect-reconstruction (完美重建) {lean="none: the conditions for perfect reconstruction need the filter bank with up and down sampling as maps of l^2 and their responses on the circle, which the Lean files do not develop"}
银行 @eq:wvlt-bank 在所有 $x \in \ell^2(\mathbb{Z})$ 上给予 $y = x$ 的条件是，对于所有 $\omega$，
$$ \begin{aligned} m_0(\omega) \, \overline{\tilde m_0(\omega)} + m_1(\omega) \, \overline{\tilde m_1(\omega)} &= 1 , \\ m_0(\omega) \, \overline{\tilde m_0(\omega + \pi)} + m_1(\omega) \, \overline{\tilde m_1(\omega + \pi)} &= 0 . \end{aligned} $$ {#eq:wvlt-perfect}
:::

::: proof
下采样前，第一个分支的变换为$u(\omega) = \sqrt2 \, \overline{\tilde m_0(\omega)} \, \hat x(\omega)$。保留偶数位置的值得到$\hat a(2\omega) = \frac12 \big( u(\omega) + u(\omega + \pi) \big)$，对$d$也同样成立。返回过程给出$\hat y(\omega) = \sqrt2 \, m_0(\omega) \hat a(2\omega) + \sqrt2 \, m_1(\omega) \hat d(2\omega)$。合起来，
$$ \hat y(\omega) = A(\omega) \, \hat x(\omega) + B(\omega) \, \hat x(\omega + \pi) , $$ {#eq:wvlt-alias}
其中$A$和$B$是两个方程@eq:wvlt-perfect的左边。若$A = 1$且$B = 0$，则$y = x$。反过来，设对所有$x$有$y = x$。在$0$处的单位脉冲给出$A + B = 1$。在$1$处的脉冲有$\hat x(\omega + \pi) = -\hat x(\omega)$，所以给出$A - B = 1$。因此$A = 1$，$B = 0$。
:::

第一个条件说明没有频率发生改变。第二个条件中，$\hat x(\omega + \pi)$是信号中因降采样而折叠到错误频率的部分。每个分支都有这样的误差，且两个分支的误差必须相互抵消。借助$\tilde h = h$和$\tilde g = g$，这两个条件表明$M(\omega)$的每一列都是正交归一的。因此，共轭镜像滤波器总是能实现完美重构，无论是否包含尺度函数。

::: check chk:wvlt-fast
1. 一条记录有$1024$个样本，滤波器有$8$个抽头。对一次完整变换的操作次数进行限定。
2. 一步使 $x = \delta$ 变为 $(a, d)$。求滤波器 @eq:wvlt-four 的 $a$ 和 $d$，不包含周期。
3. 分析：保留偶数样本作为 $a$，奇数样本作为 $d$。这些是哪些滤波器？如何还原？
:::
