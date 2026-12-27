---
title: 从滤子到函数
---

到目前为止，都是先有尺度函数，再得到滤波器。构造新小波时我们反过来做。给定一个滤波器$h$，我们寻找$\varphi$满足@eq:wvlt-refinement。反复使用@eq:wvlt-refinement-hat，就得到
$$ \hat\varphi(\xi) = m_0\Big( \frac{2\pi\xi}{2} \Big) \, m_0\Big( \frac{2\pi\xi}{4} \Big) \cdots m_0\Big( \frac{2\pi\xi}{2^n} \Big) \, \hat\varphi\Big( \frac{\xi}{2^n} \Big) . $$ {#eq:wvlt-iterate}
当$n \to \infty$时，最后一个因子趋于$\hat\varphi(0)$。因此，除这个常数外，∞乘积唯一确定了$\hat\varphi$。

::: theorem thm:wvlt-cohen (由滤波器得到尺度函数) {lean="none: Cohen's condition needs the infinite product of the filter response and its convergence in L^2 of the line, which Mathlib does not have"}
设$h[n]$除$N_1 \le n \le N_2$处外都取$0$，令$\sum_n h[n] = \sqrt2$，并设$h$是共轭镜像滤波器。假设对$|\omega| \le \frac\pi2$有$m_0(\omega) \ne 0$。那么这个乘积
$$ \Phi(\xi) = \prod_{j=1}^\infty m_0\Big( \frac{2\pi\xi}{2^j} \Big) $$ {#eq:wvlt-product}
对每个$\xi$都收敛，它是函数$\varphi \in L^2(\mathbb{R})$的变换，且该函数在$[N_1, N_2]$之外为$0$。这个$\varphi$是一个多分辨率分析的尺度函数，其滤波器为$h$。
:::

::: proof
*第1步：乘积收敛。* 函数$m_0$是三角多项式，且$m_0(0) = 1$，所以$|m_0(\omega) - 1| \le C|\omega|$。因此在有界集合$\xi$上，$\sum_j |m_0(2\pi\xi/2^j) - 1|$一致收敛。所以$\Phi$连续，并且$\Phi(\xi) = 0$当且仅当某个因子为$0$。由@eq:wvlt-cmf得$|m_0| \le 1$，所以$|\Phi| \le 1$。

*第2步：有限乘积。* 对$|\xi| \le 2^{n - 1}$令$\Phi_n(\xi) = \prod_{j=1}^n m_0(2\pi\xi/2^j)$，其他处令$\Phi_n(\xi) = 0$。我们用归纳法证明
$$ \int_{\mathbb{R}} |\Phi_n(\xi)|^2 \, e^{-2\pi i k\xi} \, d\xi = \begin{cases} 1 & k = 0 , \\ 0 & k \ne 0 , \end{cases} \qquad k \in \mathbb{Z} . $$ {#eq:wvlt-finite-products}
当$n = 0$时，$\Phi_0$是$[-\frac12, \frac12]$的指示函数，结论显然。设$n \ge 1$。满足$j < n$的那些因子和指数部分，作为$\xi$的函数，周期为$2^{n - 1}$。当$\xi$增加$2^{n - 1}$时，最后一个因子的自变量增加$\pi$。把长度为$2^n$的区间分成两个长度为$2^{n - 1}$的区间相加。由@eq:wvlt-cmf，最后这些因子的和等于$1$，而关于$n - 1$的积分保持不变。

*第3步：取极限。* 由第1步，对每个$\xi$有$\Phi_n(\xi) \to \Phi(\xi)$。Fatou引理和@eq:wvlt-finite-products结合$k = 0$，得到$\int |\Phi|^2 \le 1$。所以$\Phi$是某个函数$\varphi \in L^2(\mathbb{R})$的变换。现在用关于零点的假设。对$|\eta| \le \frac12$，所有点$2\pi\eta/2^j$都在$[-\frac\pi2, \frac\pi2]$内，所以$\Phi(\eta) \ne 0$。由连续性，存在$c > 0$，使得对$|\eta| \le \frac12$有$|\Phi(\eta)| \ge c$。对$|\xi| \le 2^{n - 1}$，有$\Phi(\xi) = \Phi_n(\xi) \, \Phi(2^{-n} \xi)$，因此
$$ |\Phi_n(\xi)| \le \frac1c \, |\Phi(\xi)| \qquad \text{for all } \xi \text{ and } n . $$ {#eq:wvlt-domination}
所以$\frac{1}{c^2} |\Phi|^2$是所有$|\Phi_n|^2$的可积上界。由控制收敛定理，@eq:wvlt-finite-products对$\Phi$也成立。由Parseval定理，$\langle \varphi, \varphi(\cdot - k) \rangle$在$k = 0$时为$1$，在$k \ne 0$时为$0$，所以$\varphi$的平移是正交归一的。

*第4步：支撑。* 乘积$\prod_{j=1}^n m_0(2\pi\xi/2^j)$去掉截断后，是有限和$\sum_q w_q \, e^{-2\pi i q\xi}$。这里$q$取遍形如$\sum_{j=1}^n n_j 2^{-j}$的和，其中$N_1 \le n_j \le N_2$为整数。所以$q$介于$(1 - 2^{-n}) N_1$和$(1 - 2^{-n}) N_2$之间。设$u$是紧支撑的光滑函数，在$[N_1, N_2]$的邻域内为$0$。这个乘积的大小至多为$1$，并趋于$\Phi$，而$\hat u$可积。由@thm:ftr-inversion和控制收敛定理，
$$ \int_{\mathbb{R}} \varphi(x) \, u(x) \, dx = \int_{\mathbb{R}} \Phi(\xi) \, \hat u(-\xi) \, d\xi = \lim_{n \to \infty} \sum_q w_q \, u(q) = 0 , $$ {#eq:wvlt-support}
因为当$n$很大时，所有点$q$都落在$u = 0$的邻域内。所以在$[N_1, N_2]$之外，几乎处处有$\varphi = 0$。

*第5步：收尾。* 由@eq:wvlt-product得$\Phi(\xi) = m_0(\pi\xi) \, \Phi(\frac\xi2)$。这就是$\varphi$的加细方程。在$L^2$中且支撑有界的函数属于$L^1$，并且$\hat\varphi(0) = \Phi(0) = 1$。所以@prop:wvlt-refinement的第3部分给出了多分辨率分析。
:::

于是，@eq:wvlt-psi的小波$\psi$是函数$\varphi(2x - n)$的有限和，因此它同样具有有界支撑。计算机中的若干数值构成$L^2(\mathbb{R})$的一个正交归一基。

不能去掉关于$m_0$的零点的假设。

::: example ex:wvlt-stretched (一个失效的滤波器)
设$h[0] = h[3] = \frac{1}{\sqrt2}$，其余所有抽头系数均为$0$。则$m_0(\omega) = \frac12 (1 + e^{-3i\omega})$，且
$$ |m_0(\omega)|^2 + |m_0(\omega + \pi)|^2 = \cos^2 \tfrac{3\omega}{2} + \sin^2 \tfrac{3\omega}{2} = 1 . $$
所以$h$是一个共轭镜像滤波器，其和为$\sqrt2$，作为滤波器组它工作完美。它的$m_0$在点$3\omega$处与哈尔滤波器相同。因此乘积为$\Phi(\xi) = \hat{\mathbf{1}}_{[0, 1)}(3\xi)$且
$$ \varphi = \tfrac13 \, \mathbf{1}_{[0, 3)} . $$ {#eq:wvlt-stretched}
这里$\lVert \varphi \rVert^2 = \frac13$，且各平移之间相互重叠：$\langle \varphi, \varphi(\cdot - 1) \rangle = \frac29$和$\langle \varphi, \varphi(\cdot - 2) \rangle = \frac19$。它们不正交。该定理不适用，因为$m_0(\frac\pi3) = 0$（@fig:wvlt-cohen）。
:::

::: figure fig:wvlt-cohen {fig=c6-wvlt-cohen width=0.95}
左图：滤波器 $\frac{1}{\sqrt2}(1, 0, 0, 1)$（实线）和 Haar 滤波器（虚线）在 $[-\pi, \pi]$ 上的 $|m_0|^2$。实线曲线在标记区间 $[-\frac\pi2, \frac\pi2]$ 内有零点 $\pm\frac\pi3$。右图：第一个滤波器的函数 $\varphi = \frac13 \mathbf{1}_{[0, 3)}$ 及其第一个平移函数。两者在长度为 $2$ 的区间上重叠。
:::

对$[-\frac\pi2, \frac\pi2]$的这一条件只是充分的，而科恩找到了一个同时也是必要的条件。取一个有限共轭镜像滤波器，其和为$\sqrt2$。当且仅当存在一个紧集$K$满足以下三个性质时，$\varphi$的平移才是正交归一的：它包含$0$的一个邻域；它经$2\pi\mathbb{Z}$平移后覆盖$\mathbb{R}$，并且这些平移两两只在零测集上重叠；以及对所有$\omega \in K$和$j \ge 1$都有$m_0(2^{-j} \omega) \ne 0$。此处不给出证明[@cohen1990；@daubechies1992，第6章]。该定理中$K = [-\pi, \pi]$。

## 绘制函数

本章的函数没有公式，但我们仍可计算它们在所有点$k 2^{-n}$处的值。细化方程由步长$2^{-s}$的网格上的值得到步长$2^{-s - 1}$的网格上的值。这就是**级联算法**。

::: algorithm alg:wvlt-cascade (级联)
1. 输入：一个实值滤波器$h[0], \dots, h[L - 1]$，其和为$\sqrt2$；一个由整数组成的列表$v$；一个步数$n$
2. 对于$s = 0, \dots, n - 1$，用列表$v'[k] = \sqrt2 \sum_{l=0}^{L-1} h[l] \, v[k - 2^s l]$替代$v$，其中$v$在$0$的范围之外。
3. $v[k]$，表示$k 2^{-n}$的值
:::

```go file=examples/C6/wavelet/wavelet.go region=cascade

// Cascade replaces the list v, which belongs to the integers, by the list
// that belongs to the points k/2^n.
func Cascade(h, v []float64, n int) []float64 {
    for s := range n {
        w := make([]float64, len(v)+(len(h)-1)<<s)
        for l, c := range h {
            for k, y := range v {
                w[k+l<<s] += math.Sqrt2 * c * y
            }
        }
        v = w
    }
    return v
}

```

有两种起始方式。若$v[k] = \varphi(k)$且$\varphi$连续，则所有值都是精确的，因为第2步在点$k 2^{-s-1}$处为@eq:wvlt-refinement。若$v = (1)$，则从盒函数$\mathbf{1}_{[0, 1)}$开始；经过$n$步后，得到一个每段长度为$2^{-n}$的分段常数函数。该列表的变换为$2^n \prod_{s=0}^{n-1} m_0(2^s \omega)$。由@eq:wvlt-synthesis-hat，从$a_0 = \delta$和$d_0 = d_1 = \dots = 0$反向构造@eq:wvlt-up，便得到一个变换为$2^{n/2} \prod_{s=0}^{n-1} m_0(2^s \omega)$的$a_n$，因此$v = 2^{n/2} a_n$。现在设$h$如@thm:wvlt-cohen所示，于是$\varphi$的平移是正交归一的。那么$\varphi$本身就具有这些系数$a_0$和$d_j$。因此经过$n$步
$$ v[k] = 2^{n/2} \langle \varphi_{n, k}, \varphi \rangle = \int_{\mathbb{R}} \varphi(y) \, \varphi\big( 2^{-n} (k + y) \big) \, dy . $$ {#eq:wvlt-cascade-value}
由于$\int \varphi = 1$，这是$k 2^{-n}$附近$\varphi$值的平均。若$\varphi$也连续，则这些步进函数一致收敛到它，因为$\varphi$具有有界支撑，因而一致连续。对于@ex:wvlt-stretched的拉伸滤波器，其平移并不正交，这些步进函数也不会以这种方式收敛到$\varphi$。

::: example ex:wvlt-cascade-four (四抽头滤波器的级联)
对于滤波器@eq:wvlt-four，$\varphi$的支撑集为$[0, 3]$。若它连续，则$\varphi(0) = \varphi(3) = 0$，而@eq:wvlt-refinement在$x = 1$和$x = 2$处给出
$$ \varphi(1) = \sqrt2 \, \big( h[0] \varphi(2) + h[1] \varphi(1) \big) , \qquad \varphi(2) = \sqrt2 \, \big( h[2] \varphi(2) + h[3] \varphi(1) \big) . $$
两个方程都表示 $\varphi(2) = (\sqrt3 - 2) \, \varphi(1)$。由 @eq:wvlt-orthonormal 和 $\hat\varphi(0) = 1$ 可得，对整数 $k \ne 0$ 有 $\hat\varphi(k) = 0$，因此由 @prop:psum-periodization-coefficients 知函数 $\sum_k \varphi(x - k)$ 为常数，其在一个周期上的积分是 $1$。所以 $\varphi(1) + \varphi(2) = 1$，且
$$ \varphi(1) = \frac{1 + \sqrt3}{2} = 1.3660 , \qquad \varphi(2) = \frac{1 - \sqrt3}{2} = -0.3660 . $$ {#eq:wvlt-integers}
一步得到$\varphi(\frac12) = 0.9330$、$\varphi(\frac32) = 0$和$\varphi(\frac52) = 0.0670$。有了这些值，级联就是精确的。由$v = (1)$可知，经过$6$步后的最大误差为$0.193$，经过$12$步后的最大误差为$0.0205$。@fig:wvlt-cascade给出了前六步。
:::

::: figure fig:wvlt-cascade {fig=c6-wvlt-cascade width=0.95}
滤波器@eq:wvlt-four的六步级联，从盒函数$\mathbf{1}_{[0, 1)}$开始。每一步都把每段长度减半，积分保持为$1$。细曲线是$\varphi$，由它在整数点上的值计算得到。
:::

::: check chk:wvlt-cascade
1. 由盒函数的细化方程计算哈尔函数的乘积@eq:wvlt-product。
2. 对于满足除$0 \le n \le 5$外均有$h[n] = 0$的滤波器，$\varphi$和$\psi$的支撑集是什么区间？
3. 对于@ex:wvlt-stretched的滤波器，由$v = (1)$开始的级联一步之后得到什么？
:::
