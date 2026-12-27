---
title: 对称与提升
---

@thm:wvlt-daubechies的滤波器对$p \ge 2$不对称，@fig:wvlt-daubechies中的函数偏向一侧。对于图像来说，这是个缺点。对称滤波器以相同方式对待左右两侧，且能在末端通过反射延续记录。但对称性与正交平移并不共存。

::: proposition prop:wvlt-symmetric (对称滤波器) {lean="none: the case of the symmetric real conjugate mirror filter needs a computation with the Fourier series of the filter and its polynomial factors, which has no short proof from Mathlib"}
设$h$为一个实数共轭镜像滤波器，具有有限个抽头，且抽头和为$\sqrt2$。若$h[M - n] = h[n]$对某个整数$M$及所有$n$成立，则$h$恰好有两个非零抽头，且这两个抽头均为$\frac{1}{\sqrt2}$。
:::

这样的滤波器是哈亚（Haar）滤波器，可能被拉伸和移动，如@ex:wvlt-stretched所示。证明的思想是：对于奇数$M$，奇数位置上的抽头等于偶数位置上抽头的逆序。然后@eq:wvlt-cmf在每一个频率上固定了一个三角多项式的大小。@exr:wvlt-symmetric给出了具体步骤。

## 两个滤波器组

出路在于分析时使用一组滤波器，合成时使用另一组滤波器。@prop:wvlt-perfect-reconstruction支持这一做法。设$h$和$\tilde h$为有限滤波器，且
$$ m_0(\omega) \, \overline{\tilde m_0(\omega)} + m_0(\omega + \pi) \, \overline{\tilde m_0(\omega + \pi)} = 1 , $$ {#eq:wvlt-two-filters}
并将$g[n] = (-1)^n \overline{\tilde h[1 - n]}$和$\tilde g[n] = (-1)^n \overline{h[1 - n]}$代入。则@eq:wvlt-m1对$\tilde m_0$在$m_1$成立，对$m_0$在$\tilde m_1$成立，且@eq:wvlt-perfect中的两个方程均成立。对于$\tilde h = h$，我们又回到了共轭镜像滤波器的情形。

::: definition def:wvlt-biorthogonal (双正交小波) {lean="none: Mathlib has no dilation and translation operators on L^2 of the line, so biorthogonal wavelets have no short definition there"}
两个函数$\psi, \tilde\psi \in L^2(\mathbb{R})$构成一对**双正交小波**，如果
$$ \langle \tilde\psi_{j, k}, \psi_{j', k'} \rangle = \begin{cases} 1 & (j, k) = (j', k') , \\ 0 & \text{otherwise} , \end{cases} \qquad f = \sum_{j, k} \langle \tilde\psi_{j, k}, f \rangle \, \psi_{j, k} \quad \text{for all } f \in L^2(\mathbb{R}) . $$ {#eq:wvlt-biorthogonal}
此处级数在$L^2(\mathbb{R})$中按各项顺序收敛。
:::

小波$\tilde\psi$测量信号，而$\psi$重构它。系数的能量不再恰好等于$f$的能量。

::: example ex:wvlt-five-three (有5个和3个按钮的组合)
@eq:wvlt-bezout式用于$p = 2$，为$(1 - y)^2 (1 + 2y) + y^2 (3 - 2y) = 1$。我们用了一个因子及其共轭。现在给出$1 - y$到$m_0$，以及$(1 - y)(1 + 2y)$到$\tilde m_0$。两者均为实数且为偶函数。对于$2 \cos \omega = e^{i\omega} + e^{-i\omega}$，滤波器的抽头是
$$ h = \tfrac{\sqrt2}{4} \, (1, 2, 1) , \qquad \tilde h = \tfrac{\sqrt2}{8} \, (-1, 2, 6, 2, -1) , $$ {#eq:wvlt-five-three}
两者中点都在$n = 0$，且@eq:wvlt-two-filters成立。合成函数$\varphi$是@ex:wvlt-hat的帽子函数，移至中点。两个小波关于$\frac12$对称，每个都有两个消失矩。
:::

科恩、达布奇埃斯和费乌瓦发现，当滤波器产生双正交小波时，他们构建了具有任意数量消失矩的对称滤波器对。滤波器对@eq:wvlt-five-three是他们提出的一个例子[@cohendaubechiesfeauveau1992]。

## 提升

有一个简单的方法可以构建滤波器组，且不会出错。将一个序列$x$拆分为其偶数采样和奇数采样，$e[k] = x[2k]$和$o[k] = x[2k + 1]$。在平滑信号中，偶数邻近点能很好地预测每个奇数采样点。因此，我们保留预测的误差，并用它来修正偶数采样点：
$$ d = o - P(e) , \qquad s = e + U(d) . $$ {#eq:wvlt-lifting}

::: proposition prop:wvlt-lifting (提升)
设$P$和$U$为从所有序列集合到自身的任意映射。则$x \mapsto (s, d)$在@eq:wvlt-lifting中是一一对应且满射的，其逆为
$$ e = s - U(d) , \qquad o = d + P(e) . $$ {#eq:wvlt-lifting-back}
如果$P$和$U$将整数序列映射到整数序列，那么这个映射也是整数序列之间的双射。
:::

::: lean prop:wvlt-lifting
:::

证明是，每一步都可以被另一个带有相反符号的相同步骤所抵消，因为该步骤仅通过另一个半部分的数据的函数来改变其中一个半部分（@exr:wvlt-lifting）。这便是 Sweldens 的**提升方案**。映射 $P$ 和 $U$ 不必是线性的，因此可能包含舍入操作。

如果$P$是两个相邻偶数的平均值，而$U$是两个相邻项和的四分之一，我们得到
$$ d[k] = x[2k + 1] - \frac{x[2k] + x[2k + 2]}{2} , \qquad s[k] = x[2k] + \frac{d[k - 1] + d[k]}{4} . $$ {#eq:wvlt-lifting-five-three}
将$d$代入第二个公式。则$s$的抽头为$\frac18 (-1, 2, 6, 2, -1)$，即@eq:wvlt-five-three中的滤波器$\tilde h$乘以因子$\sqrt2$。$d$的抽头为$(-\frac12, 1, -\frac12)$，即滤波器$\tilde g$乘以因子$-\sqrt2$。因此，除去这些因子，这就是5抽头与3抽头滤波器对的变换。它比用两个滤波器运算更少，也不需要额外的内存。

::: algorithm alg:wvlt-lifting (五点与三点整数变换)
1. 输入：整数$x[0], \dots, x[N - 1]$，其中$N$为偶数
2. 设 $x[N] = x[N - 2]$；对于 $0 \le k < \frac N2$ 设 $d[k] = x[2k + 1] - \lfloor (x[2k] + x[2k + 2])/2 \rfloor$
3. 设 $d[-1] = d[0]$；对于 $0 \le k < \frac N2$ 设 $s[k] = x[2k] + \lfloor (d[k - 1] + d[k] + 2)/4 \rfloor$
4. 输出：$s$和$d$
5. 还原：先对所有的$k$处理$x[2k] = s[k] - \lfloor (d[k - 1] + d[k] + 2)/4 \rfloor$，再处理$x[2k + 1] = d[k] + \lfloor (x[2k] + x[2k + 2])/2 \rfloor$
:::

```go file=examples/C6/wavelet/wavelet.go region=lift

// Lift computes the integer transform with 5 and 3 taps. A shift to the
// right by one bit is a division by 2, rounded down.
func Lift(x []int) (s, d []int) {
    N := len(x)
    s, d = make([]int, N/2), make([]int, N/2)
    for k := range d {
        d[k] = x[2*k+1] - predict(x, k)
    }
    for k := range s {
        s[k] = x[2*k] + correct(d, k)
    }
    return s, d
}

// Unlift undoes Lift.
func Unlift(s, d []int) []int {
    x := make([]int, 2*len(s))
    for k := range s {
        x[2*k] = s[k] - correct(d, k)
    }
    for k := range d {
        x[2*k+1] = d[k] + predict(x, k)
    }
    return x
}

func predict(x []int, k int) int {
    right := min(2*k+2, len(x)-2)
    return (x[2*k] + x[right]) >> 1
}

func correct(d []int, k int) int {
    return (d[max(k-1, 0)] + d[k] + 2) >> 2
}

```

::: example ex:wvlt-lifting (整数中的块信号)
对于$x = (3, 5, 4, 8, 13, 11, 7, 5)$和$x[8] = x[6] = 7$，细节是
$$ d = \big( 5 - 3 , \ 8 - \lfloor \tfrac{17}{2} \rfloor , \ 11 - 10 , \ 5 - 7 \big) = (2, 0, 1, -2) . $$
修正项$\lfloor (d[k - 1] + d[k] + 2)/4 \rfloor$为$1$、$1$、$0$、$0$。因此$s = (4, 5, 13, 7)$。第五步减去相同的修正项，得到偶数采样点$3$、$4$、$13$、$7$。然后加上相同的预测值$3$、$8$、$10$、$7$，得到奇数采样点。由于四舍五入，没有任何信息丢失。
:::

JPEG 2000 图像格式用这一变换进行无损压缩。这个方法具有一般性：每一个具有完美重构的有限滤波器组都可以写成若干提升步骤的乘积，至多相差常数因子和位置移动。达布奇埃斯与斯韦尔森于1998年证明了这一结论，他们使用了多项式上的欧几里得算法，见$e^{i\omega}$和$e^{-i\omega}$的讨论[@mallat2009，第7.8节]。

::: check chk:wvlt-lifting
1. 对于哪个$M$，哈亚滤波器$h[0] = h[1] = \frac{1}{\sqrt2}$是轴对称的？$M$能否在@prop:wvlt-symmetric中的另一个滤波器中为偶函数？
2. 在@eq:wvlt-lifting中设$P(e) = e$和$U(d) = \frac d2$。这是什么变换？
3. 撤销 @alg:wvlt-lifting 以求得 $s = (4, 5)$ 和 $d = (2, 0)$。
:::
