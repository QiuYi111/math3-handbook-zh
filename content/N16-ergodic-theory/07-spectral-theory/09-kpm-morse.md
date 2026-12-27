---
title: Thue-Morse 序列，通过证明和计算
---

设$X_\zeta$为带有移位$T$（@ex:uqe-thue-morse）的图灵-莫尔代换系统，设$f(x) = (-1)^{x_0}$。由@eq:uqe-any-place可知，每个词在奇偶序列$s_0, s_1, \dots$中的频率等于其在$X_\zeta$中的测度。因此极限@eq:kpm-correlation存在，且$\gamma(n) = \hat\sigma(n)$满足$\sigma = \sigma_f$。

我们从$s_{2k+2n}s_{2k} = s_{k+n}s_k = s_{2k+1+2n}s_{2k+1}$计算出$\gamma(2n)$。对于$\gamma(2n+1)$，在位置$2k$和$2k + 1$处的乘积分别是$-s_{k+n}s_k$和$-s_{k+n+1}s_k$。所以
$$ \gamma(2n) = \gamma(n) , \qquad \gamma(2n + 1) = -\tfrac12 \big( \gamma(n) + \gamma(n + 1) \big) \qquad (n \ge 0) . $$ {#eq:kpm-morse-rules}
对于$n = 0$，第二条规则说$3\gamma(1) = -1$。

::: algorithm alg:kpm-morse (Thue-Morse 序列的相关性)
输入一个数 $N \ge 1$。输出这些分数 $\gamma(0), \dots, \gamma(N)$。

1. 集合 $\gamma(0) = 1$ 和 $\gamma(1) = -\frac13$。
2. 对于$i = 2, \dots, N$设$k = \lfloor \frac i2 \rfloor$。若$i$为偶数，则设$\gamma(i) = \gamma(k)$。若$i$为奇数，则设$\gamma(i) = -\frac12(\gamma(k) + \gamma(k + 1))$。
:::

对于奇数 $i \ge 3$，我们有 $k + 1 < i$，因此第2步使用已知值。对于 $n = 9, \dots, 17$，其值为 $\frac16, 0, -\frac16, \frac13, -\frac16, 0, \frac16, -\frac13, \frac1{12}$。对于 $N = 16, 64, 256, 1024, 4096$，$\gamma(n)^2$在 $0 \le n < N$上的平均值分别为 $0.11806$、$0.04384$、$0.01685$、$0.00663$和 $0.00265$。它们似乎趋向于 $0$。这些数值无法证明这一点，但规则可以。

::: theorem thm:kpm-morse (图雷-莫尔序列的谱测度)
测度$\sigma$没有原子，且与勒贝格测度奇异。
:::

::: proof
*没有原子。* 设 $S(N) = \sum_{n<N} \gamma(n)^2$ 和 $C(N) = \sum_{n<N} \gamma(n)\gamma(n + 1)$。由 @eq:kpm-morse-rules
$$ S(2N) = S(N) + \tfrac14 \sum_{n<N} \big( \gamma(n) + \gamma(n + 1) \big)^2 = \tfrac32 S(N) + \tfrac12 C(N) + \tfrac14 \big( \gamma(N)^2 - 1 \big) $$ {#eq:kpm-morse-sum}
并且 $C(2N) = \sum_{n<N} \gamma(2n + 1) (\gamma(n) + \gamma(n + 1)) = -\frac12 \sum_{n<N} (\gamma(n) + \gamma(n + 1))^2 \le 0$。由于 $\lvert \gamma(N) \rvert \le 1$，我们得到 $S(2N) \le \frac32 S(N)$对每个偶数 $N$成立。因此，平均值 $\frac1N S(N)$从 $N$ 到 $2N$被最多乘以 $\frac34$，并沿 $2$的幂次趋于 $0$。由 @thm:kpm-wiener可知没有原子。

*测度的两条规则。* 设 $D(x) = 2x$ 在 $\mathbb{T}$ 上。$D_*\sigma$ 的系数为 $\hat\sigma(2n) = \hat\sigma(n)$，因此 $D_*\sigma = \sigma$ 由 @thm:kpm-herglotz 得出。设 $\tau_i(x) = \frac{x + i}{2}$ 对于 $x \in [0, 1)$ 和 $i = 0, 1$，且设 $\rho = \frac12 \big( (\tau_0)_*\sigma + (\tau_1)_*\sigma \big)$。则 $\hat\rho(2n) = \hat\sigma(n)$ 且 $\hat\rho(2n + 1) = 0$。测度 $(1 - \cos 2\pi x)\rho$ 的系数为 $\hat\rho(k) - \frac12 ( \hat\rho(k - 1) + \hat\rho(k + 1) )$。由 @eq:kpm-morse-rules 知，这些数是 $\hat\sigma(k)$，所以
$$ \sigma = (1 - \cos 2\pi x) \cdot \tfrac12 \big( (\tau_0)_*\sigma + (\tau_1)_*\sigma \big) . $$ {#eq:kpm-morse-measure}

奇异的。设 $\sigma = \sigma_a + \sigma_s$，其中 $\sigma_a \ll m$ 且 $\sigma_s \perp m$（@thm:radn-lebesgue-decomposition）。映射 $D$ 将 $m$ 的零测集映为零测集，因此 $D_*\sigma_s \perp m$。它保持 $m$，所以 $D_*\sigma_a \ll m$，且由唯一性得 $D_*\sigma_a = \sigma_a$。勒贝格测度对 $D$（@prop:mps-doubling）是遍历的，因此 $\sigma_a = cm$ 为某个数 $c \ge 0$，由 @lem:uqe-continuous。等式 @eq:kpm-morse-measure 的右边也将测度 $\ll m$ 映为这样的测度，将测度 $\perp m$ 映为这样的测度。因此 $\sigma_a$ 满足相同的方程。对于 $\sigma_a = cm$，它表示 $cm = (1 - \cos 2\pi x)cm$。故得 $c = 0$。
:::

所以$\sigma$既不是点质量的和，也不是密度。它是某个函数的测度，我们并不声称它是最优谱型。数值$\gamma(n)$不趋于$0$（@exr:kpm-morse-limit）。

## 从数据得到的测度

我们如何看出给定序列的测度？对于数字$s_0, \dots, s_{N-1}$，*周期图*是
$$ I_N(x) = \frac1N \Big\lvert \sum_{k<N} s_k e^{-2\pi i k x} \Big\rvert^2 . $$ {#eq:kpm-periodogram}

::: proposition prop:kpm-periodogram (周期图收敛)
设$(s_k)$是有界实数序列，其相关@eq:kpm-correlation对所有$n \ge 0$都存在。在$\mathbb{T}$上存在一个测度$\sigma$，满足$\hat\sigma(n) = \gamma(n)$，且对每个$\varphi \in C(\mathbb{T})$有$\int \varphi I_N \, dm \to \int \varphi \, d\sigma$。
:::

::: proof
对于$n \ge 0$，$e_n I_N$和$e_{-n}I_N$的积分是$\frac1N \sum_{k<N-n} s_{k+n}s_k$，它趋于$\gamma(n)$。由@eq:kpm-square可知，$I_N m$的系数是正定的，因此数列$\gamma(\lvert n \rvert)$也是正定的，且@thm:kpm-herglotz给出$\sigma$。收敛对三角多项式成立，并由@cor:sw-trigonometric推广到每个$\varphi$，因为质量是有界的。
:::

对于图埃-莫尔斯序列以及$N = 2^n$，@eq:kpm-periodogram中的和是$n$个因子的乘积，因为$s_{k + 2^j} = -s_k$在$k < 2^j$时成立：
$$ \sum_{k<2^n} s_k e^{-2\pi i k x} = \prod_{j=0}^{n-1} \Big( 1 - e^{-2\pi i 2^j x} \Big) , \qquad I_{2^n}(x) = \prod_{j=0}^{n-1} 2 \sin^2(\pi 2^j x) . $$ {#eq:kpm-morse-product}
在$x = \frac13$处和$x = \frac23$处，密度为$(\frac32)^n$，而它的质量保持为$1$（@fig:kpm-morse-density）。

::: figure fig:kpm-morse-density {fig=n16-kpm-morse-density width=0.95}
图埃-莫尔斯序列在$n = 3$、$6$和$9$时的密度$I_{2^n}$。高度刻度不同。
:::

::: algorithm alg:kpm-periodogram (周期图)
输入：数字$s_0, \dots, s_{N-1}$和一个 2 的幂$K \ge N$。输出：对$0 \le j < K$的$I_N(\frac jK)$。

1. 令$s_k = 0$，对$N \le k < K$。
2. 逐半计算$A_j = \sum_{k<K} s_k e^{-2\pi i jk/K}$：设偶数位和奇数位的和$E_j$和$O_j$的长度为$\frac K2$，则$A_j = E_j + e^{-2\pi i j/K}O_j$和$A_{j + K/2} = E_j - e^{-2\pi i j/K}O_j$。
3. 返回 $\frac1N \lvert A_j \rvert^2$。
:::

这就是快速傅里叶变换。它有$\log_2 K$层，每层有$K$次加法。函数`Transform`是第 2 步。

```go file=examples/N16/spectral/spectral.go region=transform
// Transform returns the sums of a[k] e^(-2 pi i j k / n) over k, for
// 0 <= j < n. The length n of a must be a power of 2.
func Transform(a []complex128) []complex128 {
    n := len(a)
    if n == 1 {
        return []complex128{a[0]}
    }
    even := make([]complex128, n/2)
    odd := make([]complex128, n/2)
    for k := range n / 2 {
        even[k], odd[k] = a[2*k], a[2*k+1]
    }
    e, o := Transform(even), Transform(odd)
    out := make([]complex128, n)
    for j := range n / 2 {
        w := cmplx.Rect(1, -2*math.Pi*float64(j)/float64(n)) * o[j]
        out[j], out[j+n/2] = e[j]+w, e[j]-w
    }
    return out
}
```

$K$个值的平均是$\frac1N \sum s_k^2$。表格显示了三个序列，对应@fig:kpm-opening的$K = 2N$。第一个数是最大值。第二个数是总和里最大百分之一所占的份额，并向下取整为整数个值。@fig:kpm-periodogram展示了$N = 2^{10}$的周期图。

| $N$ | 旋转 | 硬币 | 奇偶性 |
| --- | --- | --- | --- |
| $2^6$ | $25.9$, $0.203$ | $4.77$, $0.037$ | $10.8$, $0.084$ |
| $2^{10}$ | $391$, $0.860$ | $5.78$, $0.052$ | $55.0$, $0.255$ |
| $2^{14}$ | $6273$, $0.980$ | $9.91$, $0.056$ | $279$, $0.451$ |

::: figure fig:kpm-periodogram {fig=n16-kpm-periodogram width=0.95}
三个序列的周期图，条��为$N = 1024$，点为$\frac{j}{2048}$，显示在$[0, \frac12]$中。高度刻度不同。
:::

对于旋转，最大值像$N$那样增长，如同点质量的情况。对于硬币，它增长缓慢，份额保持很小。这里周期图在@prop:kpm-periodogram的积分中收敛于密度$1$。在一点处这可能失效：对独立的等概率符号，$I_N(0)$的均值为$1$，二阶矩为$3 - \frac2N$，所以它在均方意义下不趋于$1$。对于奇偶序列，最大值比$N$增长得慢，份额则增大。这与@thm:kpm-morse一致。但有限项的表格无法排除一个小的原子或一个小的密度。

## 本章的系统

表格汇总了我们的发现。这里$\alpha$是无理数。

| 系统 | $U$ 幺正 | 特征值 | 在$L^2_0(\mu)$上的测度$\sigma_f$ | 克罗内克因子 |
| --- | --- | --- | --- | --- |
| 绕$\alpha$旋转 | 是 | $e^{2\pi i k\alpha}$ | 点质量的和 | 系统 |
| 二倍映射 | 否 | $1$ | 密度 | 单点 |
| 双边伯努利移位 | 是 | $1$ | 密度、可数勒贝格谱 | 单点 |
| 猫映射 | 是 | $1$ | 密度、可数勒贝格谱 | 单点 |
| @ex:kpm-skew的斜积 | 是 | $e^{2\pi i k\alpha}$ | 点质量加密度 | 绕$\alpha$的旋转 |

::: check chk:kpm-morse
1. 计算 $\gamma(18)$ 和 $\gamma(19)$。
2. 计算奇偶序列在$x = \frac12$和$x = \frac13$处的$I_4(x)$。
3. 含有$N$项、每项为$\pm 1$的周期图，其最大值至多为$N$。为什么？什么时候等于$N$？
:::
