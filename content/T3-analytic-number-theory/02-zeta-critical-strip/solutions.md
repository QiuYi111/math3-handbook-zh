---
title: 答案与解法
---

## 自我检测

::: answer chk:anzf-opening
1. 因数为$X(-3) = 2 (2\pi)^{-4} \sin(-\frac{3\pi}{2}) \, \Gamma(4) = \frac{12}{16\pi^4}$，因为$\sin(-\frac{3\pi}{2}) = 1$。所以$\zeta(-3) = \frac{3}{4\pi^4} \cdot \frac{\pi^4}{90} = \frac{1}{120}$。
2. 共轭为$0.7 - 100i$，反射为$0.3 - 100i$和$0.3 + 100i$。
3. 对于$s = \frac12 + it$，点$1 - s = \frac12 - it$在同一条直线上，且$\zeta(1 - s) = \overline{\zeta(s)}$。因此该方程只说明$|X(s)| = 1$。
:::

::: answer chk:anzf-poisson
1. $\theta(\frac19) = \sqrt9 \, \theta(9) = 3 (1 + 2e^{-9\pi} + \cdots) = 3.0000$，因为$e^{-9\pi} < 10^{-12}$。
2. 函数$g(x) = f(cx)$也满足这些假设，但常数不同，并且$\hat g(n) = \frac1c \hat f(\frac nc)$。所以$\sum_n f(cn) = \frac1c \sum_n \hat f(\frac nc)$。
3. 两边都是$0$。在每个和中，$n$与$-n$的项相互抵消，$n = 0$的项是$0$。
:::

::: answer chk:anzf-euler-maclaurin
1. 该值是$1 + \frac{2^{-2}}{2} + \frac{2^{-3}}{2} + \frac{3}{12} \cdot 2^{-4} = 1 + 0.125 + 0.0625 + 0.015625 = 1.203125$。误差界是$|T_2| = \frac{1}{720} \cdot 3 \cdot 4 \cdot 5 \cdot 2^{-6} = 0.0013$。真值是$1.2020569\ldots$，所以误差是$0.0011$。
2. $\gamma = \frac12 + \int_1^\infty \frac{\{x\} - \{x\}^2}{x^3} \, dx$.
3. $m = 4$，因为$f$的四阶导数是$0$。于是该公式精确成立。
:::

::: answer chk:anzf-stirling
1. 由@eq:anzf-gamma-size可知，其大小约为$\sqrt{2\pi} \cdot 100^{5/2} \, e^{-50\pi}$。它取以$10$为底的对数为$0.399 + 5 - 68.219 = -62.82$。所以该大小约为$1.5 \cdot 10^{-63}$，小数点后有$62$个零。
2. 该点在负实轴上，在那里$\arg z = \pi$，$\delta$会是$0$。该定理不包含这条射线。
3. 在所有满足$\sigma > \frac12$的直线上成立，因为那里的指数$\frac12 - \sigma$为负。
:::

::: answer chk:anzf-growth
1. $\zeta(\frac34 + it) = O_\varepsilon(|t|^{1/8 + \varepsilon})$.
2. 至多$5$。取$c = 1 < \pi$时增长假设成立，因为$|t| \le e^{|t|}$。
3. 这个带内$s = 1$处有极点，所以$\zeta$在该处不是全纯的。此外，$\zeta$在边界$\sigma = -1$上无界。
:::

::: answer chk:anzf-product
1. 由$\xi(s) = \xi(1 - s)$得$\frac{\xi'}{\xi}(\frac12) = -\frac{\xi'}{\xi}(\frac12)$，并且$\xi(\frac12) > 0$。所以值为$0$。
2. 在$s = -2m$处，左边有一个极点，留数为$1$。右边的这个极点来自$-\frac12 \frac{\Gamma'}{\Gamma}(\frac s2 + 1)$。对$\rho$的求和中没有对应的项。
3. 对于 $0 < t < \gamma_\rho$，每个缺失的因子 $\frac{\gamma_\rho^2 - t^2}{\gamma_\rho^2 + 1/4}$ 介于 $0$ 和 $1$ 之间。没有这些因子，乘积会过大。
:::

::: answer chk:anzf-mean-square
1. $\zeta(4) = \frac{\pi^4}{90} = 1.0823\ldots$
2. @lem:anzf-approximation需要$|t| \le 2x$，取$x = T$时这就是$|t| \le 2T$。
3. $a_n = \mu(n)$，因为在$\sigma > 1$时$\frac{1}{\zeta(s)} = \sum \mu(n) n^{-s}$。平均值为$\sum \mu(n)^2 n^{-4} = \frac{\zeta(4)}{\zeta(8)}$。
:::

::: answer chk:anzf-values
1. 这个零点在$14.2$以下，所以它与共轭零点这一对至少增加$\frac{1}{1/4 + 14.2^2} = 0.00494$。其余零点满足$0.0231 - 0.0049 = 0.0182$。所以$\frac{2}{1 + \gamma_\rho^2} < 0.0182$，从而$|\gamma_\rho| > 10.4$。
2. 我们只知道少数几个零点。如果未知项可以是负数，一个低处零点产生的较大项就能被它们抵消。
3. 在$(1, \infty)$上为正，在$(0, 1)$上为负，由@eq:anzf-negative可知，在$(-2, 0)$上为负。$(-2, 0]$中没有零点，且$\zeta(0) = -\frac12$。
:::

::: answer chk:anzf-computing
1. 例如$K = 15$和$N = 1100$，略大于$\frac{|t|}{2}$。第4步中的界随后说明这是否足够。
2. 不会。两个奇数阶零点，或一个偶数阶零点，都不会使网格点之间变号。函数$Z$也看不出临界线之外的零点。
3. $m = \lfloor \sqrt{1000/2\pi} \rfloor = \lfloor 12.6 \rfloor = 12$.
:::

## 练习题

::: solution exr:anzf-zeta-half
1. 设 $T = a_0 - a_1 + a_2 - \cdots$。$\Delta a_j$的级数为 $T - (a_1 - a_2 + a_3 - \cdots) = T - (a_0 - T) = 2T - a_0$。因此 $T = \frac12 a_0 + \frac12 (\Delta a_0 - \Delta a_1 + \cdots)$。
2. 有四种用法，给出
$$ T = \tfrac12 a_0 + \tfrac14 \Delta a_0 + \tfrac18 \Delta^2 a_0 + \tfrac1{16} \Delta^3 a_0 + \tfrac1{16} \big( \Delta^4 a_0 - \Delta^4 a_1 + \cdots \big) . $$
最后一个括号在$0$和$\Delta^4 a_0$之间，因为它的各项递减趋于$0$，且符号交替。由$a_0, \dots, a_4$，即$n = 10, \dots, 14$，得$a_0 = 0.31622777$、$\Delta a_0 = 0.01471642$、$\Delta^2 a_0 = 0.00188021$、$\Delta^3 a_0 = 0.00036904$和$\Delta^4 a_0 = 0.00009404$。所以$T$在$0.16205108$和$0.16205696$之间。满足$n \le 9$的项之和为$0.76695321$，$n = 10$的项的符号是$-$。所以$S = 0.76695321 - T$在$0.604896$和$0.604903$之间。
3. $\zeta(\frac12) = -\frac{S}{\sqrt2 - 1} = -(1 + \sqrt2) S$。它在$-1.460365$和$-1.460347$之间。所以$\zeta(\frac12) = -1.46036$，误差小于$2 \cdot 10^{-5}$。真值是$-1.4603545\ldots$。
:::

::: solution exr:anzf-factor-line
在$s = \frac12 + it$处，@eq:anzf-factor-symmetric中的两个自变量是$\frac{1 - s}{2} = \frac14 - \frac{it}{2}$和$\frac s2 = \frac14 + \frac{it}{2}$。它们共轭，所以它们的伽马值也共轭，绝对值相同。因子$\pi^{s - 1/2} = \pi^{it}$的绝对值是$1$。所以$|X(\frac12 + it)| = 1$。
:::

::: solution exr:anzf-minus-one-line
由@eq:anzf-factor得$|\zeta(-1 + it)| = |X(-1 + it)| \, |\zeta(2 - it)|$。由@prop:anzf-factor-size，第一个因子除以$t^{3/2}$趋于$(2\pi)^{-3/2} = 0.0635$。2.1节开头说明$\frac{\zeta(4)}{\zeta(2)} \le |\zeta(2 - it)| \le \zeta(2)$。所以可以取
$$ c = \frac{1}{(2\pi)^{3/2}} \cdot \frac{\zeta(4)}{\zeta(2)} = 0.0417\ldots , \qquad C = \frac{\zeta(2)}{(2\pi)^{3/2}} = 0.1044\ldots $$
:::

::: solution exr:anzf-negative-odd
@eq:anzf-em-remainder中的乘积$s (s + 1) \cdots (s + 2k + 1)$含因子$s + 2k - 1$，它在$s = 1 - 2k$处为$0$。积分收敛，因为$\sigma = 1 - 2k > -2k - 1$。所以$R_k = 0$。当$N = 1$时，第一个和为空。在$T_j$中，乘积$s (s + 1) \cdots (s + 2j - 2)$有$2j - 1$个因子，从$-(2k - 1)$到$-(2k - 2j + 1)$。所以对于$1 \le j \le k$，
$$ T_j = - \frac{B_{2j}}{(2j)!} \cdot \frac{(2k - 1)!}{(2k - 2j)!} = - \frac{1}{2k} \binom{2k}{2j} B_{2j} . $$
前两项是$\frac{1}{s - 1} = -\frac{1}{2k} B_0$和$\frac12 = -\frac{1}{2k} \binom{2k}{1} B_1$。其余奇数伯努利数都是$0$。所以
$$ \zeta(1 - 2k) = - \frac{1}{2k} \sum_{i = 0}^{2k} \binom{2k}{i} B_i = - \frac{B_{2k}}{2k} , $$
因为和是$B_{2k}(1) = B_{2k}$。对偶数$n = 2k$，这就是@prop:gz-zeta-bernoulli。
:::

::: solution exr:anzf-trivial-zeros
$\zeta$的$m$阶零点是$\frac{\zeta'}{\zeta}$的留数为$m$的单极点，而$\zeta$的$m$阶极点给出留数$-m$。所以我们寻找@eq:anzf-log-derivative右侧的极点。

- 项$-\frac{1}{s - 1}$在$s = 1$处的留数为$-1$。这是$\zeta$的极点。
- $\rho$的和在零点$\rho$之外处局部均匀收敛，因此其极点为$\rho$，这些点位于临界带内。
- 函数$\frac{\Gamma'}{\Gamma}(z)$在$z = 0, -1, -2, \dots$处有单极点，留数为$-1$，因为$\Gamma$在那里有单极点且没有零点。对$z = \frac s2 + 1 = 1 - m$（$m \ge 1$）得到$s = -2m$。在该点附近，$z + m - 1 = \frac{s + 2m}{2}$。所以$-\frac12 \frac{\Gamma'}{\Gamma}(\frac s2 + 1)$的行为像$\frac12 \cdot \frac{2}{s + 2m}$，留数为$1$。

strip 外的零点为 $-2, -4, -6, \dots$，每个零点的阶数为 $1$。在 $s = 0$处无极点，因为 $\Gamma$在 $1$处无极点。
:::

::: solution exr:anzf-theta-half
1. 用@eq:anzf-theta-shift和$a = \frac12$、$\frac1t$代替$t$。由于$e(\frac n2) = (-1)^n$，
$$ \theta_2\big( \tfrac1t \big) = \sqrt t \sum_{n \in \mathbb{Z}} (-1)^n e^{-\pi n^2 t} . $$
2. $\theta(\frac t4) = \sum_n e^{-\pi (n/2)^2 t}$。偶数$n = 2m$给出$\theta(t)$，奇数$n = 2m + 1$给出$\sum_m e^{-\pi (m + 1/2)^2 t} = \theta_2(t)$。
3. 由第一部分可知，$\sqrt t \, \theta_2(t) = \sum_n (-1)^n e^{-\pi n^2/t}$。对于$t \to 0$，所有含$n \neq 0$的项趋于$0$，而对于$t \le 1$，其和至多为$2 \sum_{n \ge 1} e^{-\pi n/t}$，且趋于$0$。因此极限为$1$。
:::

::: solution exr:anzf-pl-strip
1. $\exp(\pi i s) = e^{-\pi t} (\cos \pi\sigma + i \sin \pi\sigma)$。$-i$乘以这个数的实部是$e^{-\pi t} \sin \pi\sigma$。所以$|f(\sigma + it)| = \exp(e^{-\pi t} \sin \pi\sigma)$。
2. 在直线$\sigma = k$和$\sigma = k + 1$上，正弦值为$0$，所以对每个$k$，那里有$|f| = 1$。当$k$为偶数时，两条直线之间的正弦值为正，且当$t \to -\infty$时$|f| \to \infty$。当$k$为奇数时，正弦值为负，且在内部$|f| < 1$。所以结论是：恰好是偶数$k$。
3. 增长假设。在这样的条带的中线上，当$t < 0$时$\log|f| = e^{\pi|t|}$。所以@eq:anzf-pl-growth需要$c \ge \pi$，而定理需要$c < \frac{\pi}{b - a} = \pi$。
:::

::: solution exr:anzf-no-zero-six
由@eq:anzf-b-sum、$\sum_\rho \operatorname{Re} \frac1\rho = -B < 0.0231$，且所有项为正。设$\rho = \beta_\rho + i\gamma_\rho$为一个非平凡零点，满足$|\gamma_\rho| \le 6$。共有三种情况。

- 若$\gamma_\rho = 0$，则$\operatorname{Re} \frac1\rho = \frac{1}{\beta_\rho} > 1$。这太大了。
- 如果$\gamma_\rho \neq 0$和$\beta_\rho = \frac12$，则$\rho$和$\bar\rho$是两个零。它们相加$\frac{1}{1/4 + \gamma_\rho^2} \ge \frac{1}{36.25} > 0.027$。这太大了。
- 若$\gamma_\rho \neq 0$和$\beta_\rho \neq \frac12$，则@prop:anzf-zeros有四个不同的零点。如同@prop:anzf-no-low-zero所示，它们至少相加$\frac{2}{1 + \gamma_\rho^2} \ge \frac{2}{37} > 0.054$。这太大了。

所以不存在这样的零。
:::

::: solution exr:anzf-b-value
在$s = 0$处，@eq:anzf-log-derivative左边是$\frac{\zeta'(0)}{\zeta(0)} = \log 2\pi$。在右边，$-\frac{1}{s - 1} = 1$，对$\rho$的求和每一项是$-\frac1\rho + \frac1\rho = 0$，且$\frac{\Gamma'}{\Gamma}(1) = \Gamma'(1) = -\gamma$。所以
$$ \log 2\pi = B + 1 + \tfrac12 \log \pi + \tfrac\gamma2 . $$
由于$\log 2\pi - \frac12 \log \pi = \log 2 + \frac12 \log \pi = \frac12 \log 4\pi$，这就得到$B = \frac12 \log 4\pi - 1 - \frac\gamma2$。
:::

::: solution exr:anzf-divergent
假设 $\sum_\rho \frac{1}{|\rho|} = M < \infty$。那么 $b = \sum_\rho \frac1\rho$绝对收敛，且 @eq:anzf-product变为 $\xi(s) = \frac12 e^{(B + b) s} \prod_\rho (1 - \frac s\rho)$。由于 $|1 - \frac s\rho| \le 1 + \frac{|s|}{|\rho|} \le e^{|s|/|\rho|}$，该乘积的绝对值至多为 $e^{M|s|}$。所以 $\log \xi(\sigma) \le (|B + b| + M) \sigma$对 $\sigma \ge 2$成立。但 $\frac{\log \xi(\sigma)}{\sigma} \to \infty$由 @lem:anzf-xi-order得出。这一矛盾说明该级数发散。
:::

::: solution exr:anzf-unbounded
1. 该级数给出$S \le \zeta(\sigma)$。对于另一方向，写出$\zeta(s)^k = \sum_n d_k(n) n^{-s}$，其中$d_k(n) \ge 1$表示将$n$写成$k$个因子的有序乘积的方法数。该级数在$\sigma > 1$时绝对收敛。$|\zeta(\sigma + it)|^{2k}$的平均值至多为$S^{2k}$，所以由@prop:anzf-mean-dirichlet得到
$$ \sum_{n = 1}^\infty d_k(n)^2 n^{-2\sigma} \le S^{2k} . $$
固定 $N \ge 2$，并选择 $L$ 与 $2^L \ge N$。然后 $\big( \sum_{n \le N} n^{-\sigma} \big)^k = \sum_n c_n n^{-\sigma}$，其中 $c_n \le d_k(n)$ 计算所有因子均不超过 $N$ 的乘积。若 $c_n \neq 0$，则 $n$ 的素因子仅为 $p \le N$，每个指数不超过 $kL$，因为 $p^e \le N$ 推出 $e \le L$。因此至多有 $(kL + 1)^N$ 个数 $c_n$ 不是 $0$。由柯西-施瓦茨不等式
$$ \Big( \sum_{n \le N} n^{-\sigma} \Big)^{2k} \le (kL + 1)^N \sum_n d_k(n)^2 n^{-2\sigma} \le (kL + 1)^N S^{2k} . $$
取阶数为$2k$的根，并令$k \to \infty$。由于$(kL + 1)^{N/2k} \to 1$，得$\sum_{n \le N} n^{-\sigma} \le S$。现在令$N \to \infty$。因此$\zeta(\sigma) \le S$。
2. 假设对$t \ge 1$有$|\zeta(\frac12 + it)| \le M_1$。在半带形$\frac12 \le \sigma \le 2$、$t \ge 1$中，函数$\zeta$是全纯的，并且由@cor:anzf-polynomial-growth可知它具有多项式增长。在$\sigma = 2$上它的值至多为$\zeta(2)$，在$t = 1$处的线段上它有界。因此由@thm:anzf-phragmen-lindelof可得一个常数$M$，使得在半带形中有$|\zeta(s)| \le M$。由第一部分，对所有$\sigma$∈$(1, 2]$有$\zeta(\sigma) \le M$。但$\zeta(\sigma) \to \infty$当$\sigma \to 1^+$时成立。这是矛盾。
:::

::: solution exr:anzf-three-lines
设 $\eta > 0$，并令 $m_1 = M(a) + \eta$ 和 $m_2 = M(b) + \eta$。这些数为正数。设
$$ g(s) = f(s) \, m_1^{-\frac{b - s}{b - a}} \, m_2^{-\frac{s - a}{b - a}} . $$
这两个幂是$s$的指数函数，因此$g$在闭条带中连续，在内部全纯。一个幂的绝对值只依赖于$\sigma$，所以$|g(s)| = |f(s)| \, m_1^{-(b - \sigma)/(b - a)} m_2^{-(\sigma - a)/(b - a)}$。这在条带中有界，因为$f$有界。当$\sigma = a$时它等于$\frac{|f(s)|}{m_1} \le 1$，当$\sigma = b$时它等于$\frac{|f(s)|}{m_2} \le 1$。由@thm:anzf-phragmen-lindelof，在条带中有$|g| \le 1$。所以$|f(s)|^{b - a} \le m_1^{b - \sigma} m_2^{\sigma - a}$。令$\eta \to 0$，并对$t$取上确界。
:::

::: solution exr:anzf-xi-derivative
设 $\sigma \ge 1$。则 $\xi(s) \neq 0$，因为 $\xi$的所有零点都在开带域内。由 @eq:anzf-xi-log-derivative 和 @eq:anzf-b-sum，
$$ \operatorname{Re} \frac{\xi'}{\xi}(s) = B + \sum_\rho \operatorname{Re} \frac{1}{s - \rho} + \sum_\rho \operatorname{Re} \frac1\rho = \sum_\rho \frac{\sigma - \beta_\rho}{|s - \rho|^2} . $$
每一项均为正数，因为$\beta_\rho < 1 \le \sigma$，且至少有一个零。所以$\xi'(s) \neq 0$。对于$\sigma \le 0$，使用$\xi'(s) = -\xi'(1 - s)$，它由$\xi(s) = \xi(1 - s)$推出。点$1 - s$的实部至少为$1$，所以$\xi'(s) \neq 0$再次成立。
:::

::: solution exr:anzf-fourth-moment
对于$\sigma > 1$，级数$\zeta(s)^2 = \sum_n \tau(n) n^{-s}$绝对收敛，其中$\tau(n)$是$n$的因数个数。在@prop:anzf-mean-dirichlet中取$a_n = \tau(n)$，可知$|\zeta(\sigma + it)|^4$的平均值趋于$\sum_n \tau(n)^2 n^{-2\sigma}$。函数$\tau^2$是积性的，且$\tau(p^k)^2 = (k + 1)^2$，所以由@thm:ands-euler-product，该和是素数乘积，每个素数对应$\sum_k (k + 1)^2 x^k$，其中$x = p^{-2\sigma}$。由$\frac{x}{(1 - x)^2} = \sum_{k \ge 0} (k + 1) x^{k + 1}$，通过求导得到
$$ \sum_{k = 0}^\infty (k + 1)^2 x^k = \frac{1 + x}{(1 - x)^3} = \frac{1 - x^2}{(1 - x)^4} . $$
因子$(1 - p^{-2\sigma})^{-4}$的乘积是$\zeta(2\sigma)^4$，因子$1 - p^{-4\sigma}$的乘积是$\frac{1}{\zeta(4\sigma)}$。
:::

::: hint exr:anzf-riemann-memoir
先找这些陈述：续论部分，带有两个证明的函数方程，以及函数$\xi$及其幂级数。然后找关于高度不超过$T$的零点个数的陈述、关于零点实部的陈述，以及关于零点的乘积。最后是素数个数的公式，它是对零点求和，以及$\pi(x)$与对数积分的比较。把它们分成三类：在手稿中已证明的，给出简短理由的，以及称为可能的。对于手稿之外的证明，将函数方程与N5第12.7节比较，将乘积与@thm:anzf-product比较，将零点个数和素数公式与第7章比较。关于零点实部的陈述就是黎曼猜想，它至今仍未解决。
:::

::: hint exr:anzf-siegel
1. 一个是$\zeta(s)$在$t$很大时的展开，它的前几项是@eq:anzf-riemann-siegel。另一个把$\zeta(s)$写成平面中两条直线上的两个积分。
2. 先证明$X(\frac12 + it) = e^{-2i\vartheta(t)}$：把$Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$与其共轭比较，或使用@eq:anzf-factor-symmetric。然后把公式乘以$e^{i\vartheta(t)}$。两个和互为共轭数，且$2 \operatorname{Re} (n^{-1/2} e^{i\vartheta(t) - it \log n})$是@eq:anzf-riemann-siegel中和式的一项。
:::

::: solution exr:anzf-compute
对于固定的$K$，界限@eq:anzf-em-bound是$N^{-2K - 3/2}$倍于一个与$N$无关的数。因此它随$N$减小，通过不断折半的搜索可找到最小的$N$（程序中的`LeastN`）。

| $K$ | 最小 $N$ | 界限 | 步骤 $N + K$ |
|---|---|---|---|
| $5$ | $1341$ | $4.98 \cdot 10^{-11}$ | $1346$ |
| $10$ | $484$ | $4.84 \cdot 10^{-11}$ | $494$ |
| $20$ | $279$ | $4.70 \cdot 10^{-11}$ | $299$ |

所有三个选项都得到 $\zeta(\frac12 + 1000i) = 0.3563343672 + 0.9319978312i$ 和 $|\zeta(\frac12 + 1000i)| = 0.9977946375$。选项 $K = 20$ 所需的工作最少。
:::

::: solution exr:anzf-lean
第一个定理使用等价关系的一个方向及平凡零点处的值，第二个定理通过反证法使用两个书中的定理。

```lean
import Mathlib

theorem zeros_left :
    {s : ℂ | riemannZeta s = 0 ∧ s.re ≤ 0} =
      Set.range (fun n : ℕ => (-2 * (n + 1) : ℂ)) := by
  ext s
  constructor
  · rintro ⟨h0, hs⟩
    obtain ⟨n, hn⟩ := (riemannZeta_eq_zero_iff_of_re_nonpos hs).mp h0
    exact ⟨n, hn.symm⟩
  · rintro ⟨n, rfl⟩
    refine ⟨riemannZeta_neg_two_mul_nat_add_one n, ?_⟩
    have h : (-2 * ((n : ℂ) + 1)).re = -2 * ((n : ℝ) + 1) := by simp
    show (-2 * ((n : ℂ) + 1)).re ≤ 0
    rw [h]
    have : (0 : ℝ) ≤ n := Nat.cast_nonneg n
    linarith

theorem other_zeros {s : ℂ} (h0 : riemannZeta s = 0)
    (h : ∀ n : ℕ, s ≠ -2 * (n + 1)) : 0 < s.re ∧ s.re < 1 := by
  constructor
  · by_contra hs
    obtain ⟨n, hn⟩ := (riemannZeta_eq_zero_iff_of_re_nonpos (not_lt.mp hs)).mp h0
    exact h n hn
  · by_contra hs
    exact riemannZeta_ne_zero_of_one_le_re (not_lt.mp hs) h0
```
:::
