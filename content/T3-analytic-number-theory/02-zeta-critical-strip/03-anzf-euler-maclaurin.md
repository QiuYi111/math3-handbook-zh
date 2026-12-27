---
title: 欧拉与麦克劳林求和法
---

我们用铅笔找出$\zeta(2)$。第一项是$1$。其余项接近积分$\int_2^\infty x^{-2} \, dx = 0.5$。现在加上位于$n = 2$处的项的一半，即$0.125$，然后$\frac{2}{12} \cdot 2^{-3} = 0.0208333$：
$$ 1 + 0.5 + 0.125 + 0.0208333 = 1.6458333 . $$ {#eq:anzf-by-hand}
真值是$\frac{\pi^2}{6} = 1.6449341$。误差为$0.0009$，要达到这个精度需要超过一千项。这两个修正从哪里来？不用真值又怎么知道误差？该方法也适用于复数$s$。

## 周期性伯努利函数

这些修正来自分部积分。为此，我们需要均值为$0$的函数，其中每个函数都是下一个函数导数的倍数。对于$k \ge 0$，令$B_k(x) = \sum_{j = 0}^{k} \binom kj B_j \, x^{k - j}$。前几个是$B_1(x) = x - \frac12$、$B_2(x) = x^2 - x + \frac16$和$B_3(x) = x^3 - \frac32 x^2 + \frac12 x$。下面用三个事实。

1. $B_k'(x) = k B_{k - 1}(x)$，因为 $(k - j) \binom kj = k \binom{k - 1}{j}$。
2. $B_k(0) = B_k(1) = B_k$对于$k \ge 2$。在$1$处的值为$\sum_{j \le k} \binom kj B_j$，在$j \le k - 1$上的和为$0$，依据@prop:laur-bernoulli。
3. 由前两个事实，$\int_0^1 B_k(x) \, dx = 0$对$k \ge 1$成立，其中$k + 1$。

::: definition def:anzf-periodic-bernoulli (周期伯努利函数)
对于$k \ge 1$，指数为$k$的**周期伯努利函数**在实数$x$上等于$\tilde B_k(x) = B_k(\{x\})$。
:::

所以$\tilde B_1(x) = \{x\} - \frac12$，在整数处跃变。对于$k \ge 2$，第二个事实使$\tilde B_k$连续，如@fig:anzf-bernoulli所示。

::: figure fig:anzf-bernoulli {fig=t3-anzf-bernoulli width=0.95}
前四个周期性伯努利函数$[-1, 2]$。第一个在整数处跃变。其余的连续。每幅图有其各自的纵轴刻度。
:::

::: lemma lem:anzf-bernoulli-fourier (伯努利函数中的波形)
对于$k \ge 2$及所有实数$x$，我们有$\tilde B_k(x) = - \frac{k!}{(2\pi i)^k} \sum_{n \neq 0} \frac{e(nx)}{n^k}$。因此对于$m \ge 1$
$$ \tilde B_{2m}(x) = (-1)^{m + 1} \, \frac{2 \, (2m)!}{(2\pi)^{2m}} \sum_{n = 1}^\infty \frac{\cos 2\pi n x}{n^{2m}} . $$ {#eq:anzf-bernoulli-cos}
特别地，$B_{2m}$的符号为$(-1)^{m + 1}$，而$|\tilde B_{2m}(x)| \le |B_{2m}|$对所有$x$成立。
:::

::: proof
$\tilde B_k$ 的系数 $c_0$ 由第三条性质得 $0$。设 $n \neq 0$ 和 $k \ge 2$，分部积分。由第二条性质，边界项相互抵消，因此得 $\int_0^1 B_k(x) e(-nx) \, dx = \frac{k}{2\pi i n} \int_0^1 B_{k - 1}(x) e(-nx) \, dx$。对于 $k = 1$，边界项给出 $\int_0^1 (x - \frac12) e(-nx) \, dx = -\frac{1}{2\pi i n}$。由归纳法可知，$\tilde B_k$ 的系数为 $-\frac{k!}{(2\pi i n)^k}$。对于 $k \ge 2$，这些数的和绝对收敛，且 @lem:anzf-fourier-sum 给出第一个公式。对于 $k = 2m$，$n$ 和 $-n$ 项之和构成一个余弦，且 $(2\pi i)^{2m} = (-1)^m (2\pi)^{2m}$。@eq:anzf-bernoulli-cos 中的和在 $x = 0$ 处绝对值最大，此时所有余弦均为 $1$。
:::

## 公式

::: theorem thm:anzf-euler-maclaurin (欧拉-麦克劳林公式)
设$M < N$为整数，设$m \ge 1$，且设$f$在$[M, N]$上属于类$C^m$。则
$$ \sum_{n = M + 1}^{N} f(n) = \int_M^N f(x) \, dx + \sum_{k = 1}^{m} \frac{(-1)^k B_k}{k!} \big( f^{(k - 1)}(N) - f^{(k - 1)}(M) \big) + \frac{(-1)^{m + 1}}{m!} \int_M^N \tilde B_m(x) \, f^{(m)}(x) \, dx . $$ {#eq:anzf-euler-maclaurin}
:::

::: proof
首先令 $m = 1$。在 $[n - 1, n]$上分部积分，使用 $\tilde B_1(x) = x - n + \frac12$。$\tilde B_1 f'$的积分是 $\frac12 (f(n) + f(n - 1)) - \int_{n - 1}^n f(x) \, dx$。将此结果加总到 $n = M + 1, \dots, N$上。前几项的和为 $\sum_{n = M + 1}^N f(n) - \frac12 (f(N) - f(M))$，且 $-B_1 = \frac12$。这是 $m = 1$的公式。

假设公式对$m$成立，且$f$属于类$C^{m + 1}$。在每两个整数之间的区间上，$\frac{1}{m + 1} \tilde B_{m + 1}$的导数为$\tilde B_m$。它连续，且在每个整数处的值为$\frac{B_{m + 1}}{m + 1}$。因此，分部积分得到
$$ \int_M^N \tilde B_m \, f^{(m)} = \frac{B_{m + 1}}{m + 1} \big( f^{(m)}(N) - f^{(m)}(M) \big) - \frac{1}{m + 1} \int_M^N \tilde B_{m + 1} \, f^{(m + 1)} . $$
乘以$\frac{(-1)^{m + 1}}{m!}$，代入$m$的公式中。结果是$m + 1$的公式。
:::

$m = 1$的情形就是部分求和（@thm:ands-partial-summation），系数取$1$。对大多数函数，当$m \to \infty$时，关于$k$的和不收敛，因为$|B_{2k}|$按$(2k)!/(2\pi)^{2k}$的量级增长。对每个固定的$m$，最后一个积分可以估计出界。

## 用有限和表示ζ函数

对于$f(x) = x^{-s}$所有导数均已知：$f^{(j)}(x) = (-1)^j s (s + 1) \cdots (s + j - 1) \, x^{-s - j}$。对于$k \ge 1$代入
$$ T_k = T_k(s, N) = \frac{B_{2k}}{(2k)!} \, s (s + 1) \cdots (s + 2k - 2) \, N^{1 - s - 2k} . $$ {#eq:anzf-em-term}

::: theorem thm:anzf-zeta-em (用欧拉-麦克劳林公式求ζ函数)
设$K \ge 0$和$N \ge 1$为整数，且设$\sigma > -2K - 1$、$s \neq 1$。则
$$ \zeta(s) = \sum_{n = 1}^{N - 1} \frac{1}{n^s} + \frac{N^{1 - s}}{s - 1} + \frac{N^{-s}}{2} + \sum_{k = 1}^{K} T_k(s, N) + R_K , $$ {#eq:anzf-zeta-em}
$$ R_K = \frac{s (s + 1) \cdots (s + 2K + 1)}{(2K + 2)!} \int_N^\infty \big( B_{2K + 2} - \tilde B_{2K + 2}(x) \big) \, x^{-s - 2K - 2} \, dx , $$ {#eq:anzf-em-remainder}
$$ |R_K| \le \frac{|s + 2K + 1|}{\sigma + 2K + 1} \, |T_{K + 1}(s, N)| . $$ {#eq:anzf-em-bound}
@eq:anzf-zeta-em的右边在$\sigma > -2K - 1$上亚纯，唯一的极点是$1$。所以这个公式把$\zeta$延拓到整个平面，不需要函数方程。
:::

对于实数$s > -2K - 1$，分数在@eq:anzf-em-bound中是$1$：误差最多等于被省略的第一项。在@eq:anzf-by-hand中，这是$T_2 = -\frac{1}{720} \cdot 2 \cdot 3 \cdot 4 \cdot 2^{-5} = -0.00104$，与真实误差$-0.0009$相比。

::: proof
我们证明$\sigma > 1$的公式，利用恒等定理进行推广，然后对积分进行估计。

*步骤1：$\sigma > 1$。* 使用 @eq:anzf-euler-maclaurin 对 $f(x) = x^{-s}$ 在 $[N, M]$ 上以 $m = 2K + 2$ 为基准，令 $M \to \infty$。在 $M$ 处的所有值趋于 $0$，且最后一个积分收敛。两边加上 $N^{-s}$。$f$ 的积分等于 $\frac{N^{1 - s}}{s - 1}$，含 $k = 1$ 的项与新出现的 $N^{-s}$ 相加得 $\frac12 N^{-s}$。其他奇数项 $k$ 给出 $0$，因为 $B_k = 0$。当 $k = 2j$ 时，该项为 $-\frac{B_{2j}}{(2j)!} f^{(2j - 1)}(N) = T_j$。因此 @eq:anzf-zeta-em 成立。
$$ R_K = T_{K + 1} - \frac{s (s + 1) \cdots (s + 2K + 1)}{(2K + 2)!} \int_N^\infty \tilde B_{2K + 2}(x) \, x^{-s - 2K - 2} \, dx . $$
由于$\int_N^\infty x^{-s - 2K - 2} \, dx = \frac{N^{-s - 2K - 1}}{s + 2K + 1}$，项$T_{K + 1}$并入积分，得到@eq:anzf-em-remainder。

*第2步：延拓。* 依据@prop:cif-integral-holomorphic，@eq:anzf-em-remainder在$[N, M]$上的积分在$s$处是全纯的。对于$\sigma \ge -2K - 1 + \delta$，被积函数至多为$2|B_{2K + 2}| \, x^{-1 - \delta}$，因此当$M \to \infty$时积分一致收敛。由@thm:cif-weierstrass可知，$R_K$在$\sigma > -2K - 1$上是全纯的。由@thm:cif-identity知，该公式在此半平面内成立，且$K$是任意的。

*第3步：符号。* 设 $g(x) = x^{-\sigma - 2K - 2}$。我们断言，$\int_N^\infty \tilde B_{2K + 2}(x) \, g(x) \, dx$ 等于 $0$，或与 $B_{2K + 2}$ 同号。级数 @eq:anzf-bernoulli-cos 一致收敛，且 $g$ 可积，所以可以逐项积分。只需对 $n \ge 1$ 有 $\int_N^\infty \cos(2\pi n x) \, g(x) \, dx \ge 0$。经分部积分，该积分为 $\frac{1}{2\pi n} \int_N^\infty \sin(2\pi nx) \, (-g'(x)) \, dx$。其中 $-g'$ 为正且递减。在每个周期内，正弦的正半部分先出现，此时 $-g'$ 较大。每个周期给出的数值 $\ge 0$。

*第4步：估计。* 由@lem:anzf-bernoulli-fourier，差值$B_{2K + 2} - \tilde B_{2K + 2}(x)$总是与$B_{2K + 2}$同号或等于$0$。因此，由第3步
$$ \int_N^\infty \big| B_{2K + 2} - \tilde B_{2K + 2}(x) \big| \, g(x) \, dx \le |B_{2K + 2}| \int_N^\infty g(x) \, dx = |B_{2K + 2}| \, \frac{N^{-\sigma - 2K - 1}}{\sigma + 2K + 1} . $$
乘以$\frac{|s (s + 1) \cdots (s + 2K + 1)|}{(2K + 2)!}$，并与$|T_{K + 1}|$比较，后者的一个因子少一个$|s + 2K + 1|$。
:::

::: example ex:anzf-zero-value (无误差的值)
设$K = 0$和$N = 1$。则$T_1 = \frac{s}{12}$和
$$ \zeta(s) = \frac{1}{s - 1} + \frac12 + \frac{s (s + 1)}{2} \int_1^\infty \big( \{x\} - \{x\}^2 \big) \, x^{-s - 2} \, dx \qquad (\sigma > -1) , $$ {#eq:anzf-zeta-first}
因为 $B_2 - B_2(x) = x - x^2$。在 $s = 0$ 处，最后一项是 $0$，且 $\zeta(0) = -1 + \frac12 = -\frac12$。同样，$R_1 = 0$在$s = -1$处，且$\zeta(-1) = -\frac12 + \frac12 - \frac{1}{12}$。
:::

::: example ex:anzf-zeta-hundred (高度 100 处的 ζ 值)
表格列出了有限和的真误差$s = \frac12 + 100i$以及误差界@eq:anzf-em-bound。

| $N$ | $K = 5$：误差 | 误差界 | $K = 10$：误差 | 误差界 |
|---|---|---|---|---|
| $20$ | $0.0135$ | $0.0516$ | $0.00133$ | $0.00325$ |
| $40$ | $2.4 \cdot 10^{-6}$ | $1.8 \cdot 10^{-5}$ | $2.7 \cdot 10^{-10}$ | $1.1 \cdot 10^{-9}$ |

取$N = 40$和$K = 10$，得$\zeta(\frac12 + 100i) = 2.6926199 - 0.0203860i$，以及$|\zeta(\frac12 + 100i)| = 2.692697$，精确到小数点后六位。该误差界证明了这些数字。
:::

对于小的$N$，较大的$K$会使结果变差（@fig:anzf-em-error）。从$T_k$到$T_{k + 1}$的因子约为$\big( \frac{|s| + 2k}{2\pi N} \big)^2$，因此只有当$2\pi N$大于$|s| + 2K$时，各项才减小。第2.9节用这一点来选择$N$和$K$。

::: figure fig:anzf-em-error {fig=t3-anzf-em-error width=0.85}
有限和在$\zeta(\frac12 + 100i)$处的误差随$N$的变化，对应$K = 1$（实线）、$K = 5$（虚线）和$K = 10$（点线）。在细竖线$N = 100/2\pi = 15.9$右侧，$K$越大，误差越小。
:::

同一公式给出了$\zeta$的增长的第一个上界。

::: corollary cor:anzf-polynomial-growth (多项式增长)
对每个实数$a$，都存在只依赖于$a$的常数$A$和$C$，使得当$\sigma \ge a$且$|t| \ge 1$时$|\zeta(s)| \le C |t|^A$成立。
:::

::: proof
对于$\sigma \ge 2$我们有$|\zeta(s)| \le \zeta(2)$。设$a \le \sigma \le 2$。选取$K \ge 0$满足$a > -2K - 1$，并将$N = 1$代入@eq:anzf-zeta-em。各项为$\frac{1}{s - 1}$，是关于$s$的多项式，以及$R_K$。由@eq:anzf-em-bound可知，它们都是$O(|t|^{2K + 2})$。
:::

## 长度为 |t| 的和

下一个引理去掉了所有修正项，需要一个约有 $|t|$ 项的和。下面给出 $s = \frac12 + 100i$ 处的数值，其中 $A(x)$ 是 $n^{-s}$ 对 $n \le x$ 求和再加上 $\frac{x^{1 - s}}{s - 1}$。

| $x$ | $50$ | $100$ | $400$ | $1600$ |
|---|---|---|---|---|
| $\lvert \zeta(s) - A(x) \rvert$ | $0.0749$ | $0.0507$ | $0.0250$ | $0.0125$ |
| 上述和乘以 $\sqrt x$ | $0.530$ | $0.507$ | $0.500$ | $0.500$ |

::: lemma lem:anzf-approximation (长度为 |t| 的和表示的 ζ)
设 $\sigma_1 > 0$。对于 $0 < \sigma \le \sigma_1$、$s \neq 1$、$x \ge 1$ 和 $|t| \le 2x$，
$$ \zeta(s) = \sum_{n \le x} \frac{1}{n^s} + \frac{x^{1 - s}}{s - 1} + O(x^{-\sigma}) , $$ {#eq:anzf-approximation}
有一个仅依赖于$\sigma_1$的常数。
:::

::: proof
*第一种情形。* 设 $x = N$ 为整数，且仅假设 $|t| \le 4N$。在@eq:anzf-zeta-em中取 $K = 0$，误差为 $-\frac12 N^{-s} + R_0$；又由上一个证明的第1步
$$ R_0 = \frac{s}{12} \, N^{-s - 1} - \frac{s (s + 1)}{2} \int_N^\infty \tilde B_2(u) \, u^{-s - 2} \, du . $$
由于$|s| \le \sigma_1 + 4N$，第一项是$O(N^{-\sigma})$。在第二项中，由@eq:anzf-bernoulli-cos得$\tilde B_2(u) = \sum_{n \ge 1} \frac{\cos 2\pi nu}{\pi^2 n^2}$。级数一致收敛，所以我们只需对$I = \int_N^\infty u^{-\sigma - 2} \, e^{i\phi(u)} \, du$在$\phi(u) = \pm 2\pi n u - t \log u$时给出一个界。导数$\phi'(u) = \pm 2\pi n - \frac tu$不为零，因为$2\pi n > 4 \ge \frac{|t|}{u}$。令$h(u) = \frac{u^{-\sigma - 2}}{\phi'(u)} = \frac{u^{-\sigma - 1}}{\pm 2\pi nu - t}$。该函数保持符号不变，且$|h|$递减到$0$。对$h \cdot \phi' e^{i\phi}$分部积分：
$$ |I| = \Big| \int_N^\infty h(u) \, \phi'(u) \, e^{i\phi(u)} \, du \Big| \le |h(N)| + \int_N^\infty |h'(u)| \, du = 2 |h(N)| \le \frac{2 N^{-\sigma - 1}}{2\pi nN - 4N} \le \frac{N^{-\sigma - 2}}{n} , $$
因为$2\pi n - 4 \ge 2n$。对$n$和两种符号求和，权重为$\frac{1}{2\pi^2 n^2}$，结果是$O(N^{-\sigma - 2})$。因子$\frac{|s (s + 1)|}{2}$是$O(N^2)$。所以$R_0 = O(N^{-\sigma})$。

*一般情形。* 设 $N = \lfloor x \rfloor \ge \frac x2$。则 $|t| \le 4N$，第一种情形在 $N$ 处适用。对 $n \le x$ 和 $n \le N$ 的求和相同。两项 $\frac{N^{1 - s}}{s - 1}$ 与 $\frac{x^{1 - s}}{s - 1}$ 之差为 $\int_N^x u^{-s} \, du$，其大小至多为 $N^{-\sigma} \le 2^{\sigma_1} x^{-\sigma}$。
:::

::: check chk:anzf-euler-maclaurin
1. 取$N = 2$和$K = 1$，由@eq:anzf-zeta-em求$\zeta(3)$，并求出误差的界。
2. 令 $s \to 1$代入 @eq:anzf-zeta-first。若 $\zeta(s) - \frac{1}{s - 1} \to \gamma$，你会得到欧拉常数的哪个公式？
3. 设$f$为次数为$3$的多项式。哪一个$m$使得@eq:anzf-euler-maclaurin中的最后一个积分等于$0$？
:::
