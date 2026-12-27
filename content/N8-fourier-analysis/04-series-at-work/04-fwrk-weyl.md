---
title: 韦伊等分布定理
---

本节将第4.1节的计数结果转化为一个定理。所用工具是费耶尔定理，它让我们将序列与波形 $e^{2\pi i k x}$ 进行检验，而不是与区间进行检验。在本节中，函数具有周期 $1$，而 $x - \lfloor x \rfloor$ 是 $x$ 的小数部分。

## 准则

::: definition def:fwrk-uniform-distribution (模 1 的均匀分布)
一个实数序列$x_1, x_2, \dots$对$1$是均匀分布的，当且仅当对所有$0 \le a < b \le 1$，
$$ \lim_{N \to \infty} \frac{1}{N} \, \# \{ 1 \le n \le N : x_n - \lfloor x_n \rfloor \in [a, b) \} = b - a . $$
:::

::: lean def:fwrk-uniform-distribution
:::

每个区间得到的项数占比，等于其长度所预期的占比。

::: theorem thm:fwrk-weyl-criterion (韦伊准则) {lean="none: Mathlib has no uniform distribution modulo 1 and no Weyl criterion"}
对于一个实数序列 $x_1, x_2, \dots$，下列条件等价。

1. 这个序列对$1$是均匀分布的。
2. 对于每一个周期为$1$的连续函数$f : \mathbb{R} \to \mathbb{C}$，都有$\frac{1}{N} \sum_{n=1}^{N} f(x_n) \to \int_0^1 f(x) \, dx$。
3. 对每一个整数 $k \ne 0$, $\frac{1}{N} \sum_{n=1}^{N} e^{2\pi i k x_n} \to 0$。
:::

::: proof
记$\operatorname{av}_N(f) = \frac{1}{N} \sum_{n \le N} f(x_n)$，$I(f) = \int_0^1 f$。二者对$f$都是线性的，对实值$f$都是单调的，且$|\operatorname{av}_N(f)| \le \sup |f|$、$|I(f)| \le \sup |f|$。

（1）推出（2）。只需考虑实数$f$。设$s$是周期为$1$的函数，且在区间$[\frac{j}{m}, \frac{j+1}{m})$上为常数。由条件（1）和线性性，有$\operatorname{av}_N(s) \to I(s)$，因为$s(x_n)$只依赖于$x_n - \lfloor x_n \rfloor$。取$\varepsilon > 0$。函数$f$在$[0, 1]$上一致连续，这是由@thm:heine-cantor得到的；由周期性，它在$\mathbb{R}$上也一致连续。取$m$，使得当$|x - y| \le \frac1m$时$|f(x) - f(y)| < \varepsilon$。令$s = f(\frac jm)$在$[\frac jm, \frac{j+1}{m})$上，其余处为0。则$|f - s| < \varepsilon$处处成立，所以
$$ |\operatorname{av}_N(f) - I(f)| \le |\operatorname{av}_N(f - s)| + |\operatorname{av}_N(s) - I(s)| + |I(s - f)| < 2\varepsilon + |\operatorname{av}_N(s) - I(s)| . $$
最后一项趋于$0$，而$\varepsilon$是任意的。

（2）推出（3）。取$f(x) = e^{2\pi i k x}$，它在$[0, 1]$上的积分是$0$，其中$k \ne 0$。

（3）推出（2）。对三角多项式$P(x) = \sum_{|k| \le K} a_k e^{2\pi i k x}$，条件（3）给出$\operatorname{av}_N(P) \to a_0 = I(P)$。设$f$是周期为$1$的连续函数，且$\varepsilon > 0$。函数$g(\theta) = f(\theta/2\pi)$在$\mathbb{T}$上连续，由@thm:fejr-fejer，它的费耶尔平均一致收敛到$g$。函数$g$的费耶尔平均是$\theta$中的三角多项式。代入$\theta = 2\pi x$，得到三角多项式$P$，它在$|f - P| < \varepsilon$处处成立。第一步的估计中，把$s$换成$P$，就完成证明。

（2）推出（1）。固定$0 \le a < b \le 1$和$\varepsilon > 0$。情形$a = 0$、$b = 1$是平凡的，所以考虑$b - a < 1$。令$E$为满足$x - \lfloor x \rfloor \in [a, b)$的点$x$的集合，$\chi$是它的示性函数。令$d_+(x)$为$x$到$E$的距离，$d_-(x)$为$x$到$E$内部之补集的距离。令
$$ g_+ = \max\Big(0, 1 - \frac{d_+}{\varepsilon}\Big) , \qquad g_- = \min\Big(1, \frac{d_-}{\varepsilon}\Big) . $$
距离函数连续，且周期为$1$。于是$g_- \le \chi \le g_+$，$g_+ = 0$在距$E$至少$\varepsilon$处成立，$g_- = 1$在$[a + \varepsilon, b - \varepsilon]$上成立。所以$I(g_+) \le b - a + 2\varepsilon$，且$I(g_-) \ge b - a - 2\varepsilon$。由单调性，$\operatorname{av}_N(g_-) \le \frac1N \# \{ n \le N : x_n \in E \} \le \operatorname{av}_N(g_+)$。令$N \to \infty$，并对$g_\pm$用（2），中间项的每个极限点都落在$[b - a - 2\varepsilon, b - a + 2\varepsilon]$中。由于$\varepsilon$是任意的，该比例趋于$b - a$。
:::

（1）与（3）的等价就是**韦尔准则**[@weyl1916]。它把无穷多个区间换成了可数多个和式，而每个和式都可以用代数方法估计。

## 一个数的倍数

::: theorem thm:fwrk-equidistribution (倍数的等分布) {lean="none: Mathlib has no uniform distribution modulo 1 of sequences"}
数列$x_n = n\alpha$对模$1$均匀分布，当且仅当$\alpha$是无理数。
:::

::: proof
设$\alpha$是无理数，且$k \ne 0$。则$k\alpha$不是整数，所以$r = e^{2\pi i k \alpha} \ne 1$。由几何级数得
$$ \Big| \frac1N \sum_{n=1}^{N} e^{2\pi i k n \alpha} \Big| = \frac{1}{N} \Big| r \, \frac{r^N - 1}{r - 1} \Big| \le \frac{2}{N |r - 1|} = \frac{1}{N |\sin \pi k \alpha|} , $$ {#eq:fwrk-geometric}
它趋近于$0$。由@thm:fwrk-weyl-criterion可知，该序列是均匀分布的。设$\alpha = p/q$，其中$p$和$q \ge 1$为整数。则每一个分数部分$n\alpha - \lfloor n\alpha \rfloor$都是$0, \frac1q, \dots, \frac{q-1}{q}$之一。长度为$\frac{1}{2q}$的区间$[\frac{1}{2q}, \frac1q)$不包含其中任何一个。
:::

对$\alpha = \sqrt2$、$N = 1000$、$k = 1$，式（3）中平均值的绝对值是$0.00064$，上界@eq:fwrk-geometric等于$0.00104$。当$k\sqrt2$接近整数时，上界增大：例如$k = 12$、$12\sqrt2 = 16.97$，平均值是$0.01062$，上界为$0.01083$。前$10^6$个分数部分中，恰好有$500002$个落在$[0, \frac12)$里。

魏尔在1916年证明了更多内容。以下结论未附证明。

::: proposition prop:fwrk-polynomial-sequences (多项式序列) {lean="none: Mathlib has no uniform distribution modulo 1 and no Weyl differencing"}
设$p(x) = a_d x^d + \dots + a_1 x + a_0$的系数为实数，且至少有一个$a_1, \dots, a_d$为无理数。则$p(1), p(2), \dots$对$1$是均匀分布的[@weyl1916]。
:::

对于$p(x) = \alpha x^2$，式（3）中的平均值不再是几何级数。现代证明用范德科普特差分定理［@kuipers1974，第1章］，该定理对@exr:fwrk-squares适用。

::: algorithm alg:fwrk-equidistribution (倍数的计数与韦伊和)
1. 输入：实数$\alpha$，区间$[a, b) \subset [0, 1)$，长度$N$，最大频率$K$
2. 令$c \leftarrow 0$，$S_k \leftarrow 0$，其中$1 \le k \le K$
3. 对$n = 1, \dots, N$：$x \leftarrow n\alpha - \lfloor n\alpha \rfloor$；如果$a \le x < b$，则$c \leftarrow c + 1$；对每个$k$，$S_k \leftarrow S_k + e^{2\pi i k x}$
4. 返回$c$，以及$1 \le k \le K$时的$|S_k|/N$
:::

```go file=examples/N8/heat/heat.go region=equidistribution
count := 0
sums := make([]complex128, k+1)
for n := 1; n <= length; n++ {
    x := float64(n) * alpha
    x -= math.Floor(x)
    if a <= x && x < b {
        count++
    }
    for j := 1; j <= k; j++ {
        sums[j] += cmplx.Exp(complex(0, 2*math.Pi*float64(j)*x))
    }
}
```

## 二的幂的首位数字

幂$2, 4, 8, 16, 32, 64, 128, 256, 512, 1024$以$1$开头的占十分之三。在前$1000$个幂中，有$301$个以$1$开头。

::: corollary cor:fwrk-benford (二的幂的首位数字) {lean="none: Mathlib has no uniform distribution modulo 1"}
对于每一位数字$d \in \{1, \dots, 9\}$，当$N \to \infty$增大时，$n \le N$中$2^n$以$d$开头的比例趋近于$\log_{10}(1 + \frac1d)$。
:::

::: proof
数$2^n$以$d$开头，当且仅当对某个整数$m \ge 0$有$d \cdot 10^m \le 2^n < (d + 1) 10^m$。取对数，即$\log_{10} d \le n \log_{10} 2 - m < \log_{10}(d + 1)$。两端都在$[0, 1]$中，所以$n \log_{10} 2 - m \in [0, 1)$，从而必有$m = \lfloor n \log_{10} 2 \rfloor$。因此条件是$n \log_{10} 2$的分数部分落在$[\log_{10} d, \log_{10}(d + 1))$中。数$\log_{10} 2$是无理数：若$\log_{10} 2 = p/q$，其中$p, q \ge 1$，则$2^q = 10^p$；但$5$整除$10^p$而不整除$2^q$。由@thm:fwrk-equidistribution，该比例趋于$\log_{10}(d + 1) - \log_{10} d$。
:::

当$d = 1$时极限为$\log_{10} 2 = 0.30103$，当$d = 9$时极限为$0.04576$。本在二十张数据表中发现了这些比例，这些表从河流面积到街道地址都有［@benford1938］。N10把这一规律称为贝弗德定律，并证明了同样的结果。@fig:fwrk-digits展示了其中的机制：$n \log_{10} 2$的分数部分均匀分布在$[0, 1)$上，数字$d$对应一个长度为$\log_{10}(1 + \frac1d)$的区间。

::: figure fig:fwrk-digits {fig=n8-fwrk-digits panels=2 width=1.0}
（a）~$n \log_{10} 2$的分数部分，$n = 1, \dots, 60$，取值范围在$[0, 1)$，按点$\log_{10} d$切开，分成数字$1$到$9$的区间。（b）~$2^n$以$1$开头的$n \le N$所占的比例，$10 \le N \le 1000$取对数刻度，与极限$0.30103$对照。在$N = 10$和$N = 100$时为$0.3$，在$N = 1000$时为$0.301$。
:::

::: check chk:fwrk-weyl
1. 数列$x_n = 0.1 n$为什么不满足@def:fwrk-uniform-distribution？找出一个不含任何项的区间。
2. 证明若 $x_n$ 模 $1$ 均匀分布，则对每个实数 $c$，$x_n + c$ 也如此。
3. 哪个数字引领$2^n$，作为$5 \log_{10} 2$的分数部分$0.50515$？用$2^5$检验。
:::
