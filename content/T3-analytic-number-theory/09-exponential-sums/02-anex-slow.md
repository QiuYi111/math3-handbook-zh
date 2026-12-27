---
title: 相位变化缓慢的和
---

## 线性相位

对于$f(n) = n\alpha$，该和是等比级数。

::: lemma lem:anex-geometric (等比级数)
设$\alpha$为实数，设$I$为最多包含$N$个整数的区间。则
$$ \Big|\sum_{n \in I} e(n\alpha) \Big| \le \min\Big( N, \frac{1}{2 \lVert \alpha \rVert} \Big) . $$ {#eq:anex-geometric}
如果$\alpha$是整数，则最小值为$N$。
:::

::: proof
界$N$是平凡界。设$\alpha$不是整数，并设$a, a + 1, \dots, a + M - 1$为$I$中的整数。该和为$e(a\alpha) \frac{e(M\alpha) - 1}{e(\alpha) - 1}$。我们有$|e(\alpha) - 1| = 2 |\sin \pi\alpha| = 2 \sin(\pi \lVert \alpha \rVert)$和$|e(M\alpha) - 1| \le 2$。所以该和的绝对值至多为$\frac{1}{\sin \pi \lVert \alpha \rVert}$。当$0 \le y \le \frac12$时，正弦函数为凹函数，所以$\sin \pi y \ge 2y$。
:::

本章大多数证明都会导出许多相位为$m\alpha$的线性相加。$m\alpha$何时接近整数？如果$\alpha$接近分数$\frac aq$，那么$q$个连续点会接近分母为$q$的$q$个不同分数。@fig:anex-minima展示了这一点。

::: figure fig:anex-minima {fig=t3-anex-minima width=0.9}
点$n\alpha$模 1 的点，其中$n = 1, \dots, 13$且$\alpha = \frac{\sqrt 5 - 1}{2}$，每个点上方标有数字$n$。刻度是$\frac{1}{13}$的倍数。分数$\frac{8}{13}$是$\alpha$的一个连分数逼近项，每个点距离其对应刻度不超过$\frac{1}{13}$。因此，只有少数点能接近整数 0 和 1。
:::

::: lemma lem:anex-sum-minima (最小值的和)
设$\alpha$为实数，设$a$和$q \ge 1$为整数，且$\gcd(a, q) = 1$和$|\alpha - \frac aq| \le \frac{1}{q^2}$。

（a）对每个实数$\beta$，每个实数$X > 0$以及最多包含$M \ge 1$个连续整数的块$m$
$$ \sum_m \min\Big( X, \frac{1}{2 \lVert m\alpha + \beta \rVert} \Big) \le \Big( \frac Mq + 1 \Big) (3X + q \log 8q) . $$ {#eq:anex-minima-block}

（b）对每个实数$X \ge 1$和每个整数$M \ge 1$
$$ \sum_{m = 1}^M \min\Big( \frac Xm, \frac{1}{2 \lVert m\alpha \rVert} \Big) \le 6 \Big( \frac Xq + M + q \Big) \log 8qM . $$ {#eq:anex-minima-weighted}
:::

::: proof
*第一步：一个$q$整数块。* 设$m = m_0 + r$，其中$0 \le r < q$。将$\alpha = \frac aq + \delta$写成$|\delta| \le \frac{1}{q^2}$，并将$m_0 \alpha + \beta = \frac{b + \eta}{q}$写成一个整数$b$和$|\eta| \le \frac12$。然后$m\alpha + \beta = \frac{ar + b + \eta'}{q}$等于$\eta' = \eta + qr\delta$和$|\eta'| \le \frac12 + 1 = \frac32$。由于$\gcd(a, q) = 1$，数字$ar + b$遍历所有模$q$的同余类。设$k$为具有$k \equiv ar + b$和$-\frac q2 < k \le \frac q2$的数。每个$k$出现一次，且$\lVert m\alpha + \beta \rVert \ge \frac1q (|k| - \frac32)$。对于$k = -1, 0, 1$，我们使用界$X$。其他项最多给出
$$ 2 \sum_{2 \le k \le q/2} \frac{q}{2 (k - \frac32)} \le q \Big( 2 + \int_2^{q/2} \frac{du}{u - \frac32} \Big) \le q (2 + \log q) \le q \log 8q , $$
其中积分仅用于$q \ge 4$。所以一个块（或其中一部分）至多给出$3X + q \log 8q$。（a）中的$M$个整数位于至多$\frac Mq + 1$个块中。这就证明了（a）。

*第二步：前$\frac q2$个整数。* 当$1 \le m \le \frac q2$时，数$\frac{ma}{q}$不是整数，因此$\lVert \frac{ma}{q} \rVert \ge \frac1q$。误差$m |\delta| \le \frac{1}{2q}$至多为它的一半。所以$\lVert m\alpha \rVert \ge \frac12 \lVert \frac{ma}{q} \rVert$，而这些$m$至多给出$2 \sum_{1 \le k \le q/2} \frac qk \le 2q (1 + \log q) \le 2q \log 8q$。

*第三步：其余整数。* 把它们分成块$\frac q2 + (h - 1) q < m \le \frac q2 + hq$，其中$h = 1, 2, \dots$。在第$h$块中，有$\frac Xm \le \frac{2X}{hq}$。由第一步，该块至多给出$\frac{6X}{hq} + q \log 8q$。这样的块至多有$\frac Mq + 1 \le M + 1$个，所以它们合计至多给出$\frac{6X}{q} (1 + \log(M + 1)) + (M + q) \log 8q$。这里$1 + \log(M + 1) \le \log 8qM$。再加上第二步的界。
:::

该引理在中间部分对 $q$ 有用。由 @thm:cfr-error 知，每个 $\alpha$ 的收敛项 $\frac aq$ 都满足假设条件。

## 近似线性的相位

从$n$到$n + 1$的步骤使相位大约改变$f'(n)$。如果$f'(n)$远离所有整数且单调，我们可以将该和与一个裂项和进行比较。

::: theorem thm:anex-kusmin-landau (库斯明，兰道)
设$0 < \lambda \le \frac12$，$a \le b$为整数，且设$f$在$[a, b]$上可导。假设$f'$单调，且对所有$x$∈$[a, b]$都有$\lVert f'(x) \rVert \ge \lambda$。则
$$ \Big|\sum_{n = a}^b e(f(n)) \Big| \le \cot \frac{\pi\lambda}{2} \le \frac{2}{\pi\lambda} . $$ {#eq:anex-kusmin-landau}
:::

::: proof
若$a = b$，则和的大小为1，且$\cot \frac{\pi\lambda}{2} \ge \cot \frac\pi4 = 1$。设$a < b$。

*第一步：化为标准形式。* 导数取其两个值之间的一切值。因此$f'$保持在一个区间$[k + \lambda, k + 1 - \lambda]$内，其中$k$为整数。把$f(x)$换成$f(x) - kx$。这不会改变任何项，现在有$\lambda \le f' \le 1 - \lambda$。如果$f'$递减，就把$f(x)$换成$x - f(x)$。新和是原和的复共轭，且新的导数$1 - f'$在同样两个界之间递增。因此可设$f'$递增。

*第二步：裂项求和。* 记$e_n = e(f(n))$，$g_n = f(n + 1) - f(n)$，其中$a \le n < b$。由中值定理，$g_n$是$f'$在$(n, n + 1)$中某一点的值。所以$\lambda \le g_a \le g_{a + 1} \le \dots \le g_{b - 1} \le 1 - \lambda$。由于$e_n - e_{n + 1} = e_n (1 - e(g_n))$，我们有$e_n = (e_n - e_{n + 1}) \, C_n$，其中$C_n = \frac{1}{1 - e(g_n)} = \frac12 (1 + i \cot \pi g_n)$。对$a \le n < b$把这些等式相加，再加上$e_b$，并合并每个$e_n$的系数：
$$ \sum_{n = a}^b e_n = e_a C_a + \sum_{n = a + 1}^{b - 1} e_n (C_n - C_{n - 1}) + e_b (1 - C_{b - 1}) . $$ {#eq:anex-telescoping}

*第三步：大小估计。* 余切在$(0, \pi)$上递减，所以数$\cot \pi g_n$递减。中间的和的绝对值至多为$\frac12 (\cot \pi g_a - \cot \pi g_{b - 1})$。此外，$|C_a| = \frac{1}{2 \sin \pi g_a}$和$|1 - C_{b - 1}| = \frac{1}{2 \sin \pi g_{b - 1}}$。由公式$\frac{1 + \cos y}{\sin y} = \cot \frac y2$和$\frac{1 - \cos y}{\sin y} = \tan \frac y2$合计得到
$$ \Big|\sum_{n = a}^b e_n \Big| \le \frac12 \cot \frac{\pi g_a}{2} + \frac12 \tan \frac{\pi g_{b - 1}}{2} \le \frac12 \cot \frac{\pi\lambda}{2} + \frac12 \tan\Big( \frac\pi2 - \frac{\pi\lambda}{2} \Big) = \cot \frac{\pi\lambda}{2} . $$
当$0 \le y < \frac\pi2$时，定理的最后一项不等式$\tan y \ge y$。
:::

这是**库斯明-兰达乌不等式**。该界不包含项数。

::: example ex:anex-log-phase (zeta 和的第一部分)
设$f(u) = -\frac{t}{2\pi} \log u$，其中$t > 0$。则$f'(u) = -\frac{t}{2\pi u}$递减。当$u \ge \frac t\pi$时，有$|f'(u)| \le \frac12$，因此$\lVert f'(u) \rVert = \frac{t}{2\pi u}$。在$N \le n \le 2N$上，当$N \ge \frac t\pi$时，可取$\lambda = \frac{t}{4\pi N}$，且$|\sum_{n = N}^{2N} n^{-it} | \le \frac{8N}{t}$。当$t = N = 1000$时，界为 8，而和的大小为 3.01。
:::

::: pitfall pit:anex-monotone
整区间上需要考虑到整数的距离。若$f'(x) = k$对整数$k$成立，则靠近$x$的项方向相同，它们相加。因此对于$f(x) = \frac{x^2}{2M}$和$|x| \le \frac M2$，该和大约为$\sqrt M$，尽管$f'$是单调的。
:::

::: check chk:anex-slow
1. 设$\lVert \alpha \rVert = 0.01$和$N = 1000$。@lem:anex-geometric给出的界是多少？
2. 当$\lVert \alpha \rVert = \lambda$时，@thm:anex-kusmin-landau对$f(n) = n\alpha$给出的界是多少？当$\lambda$较小时，把它与@lem:anex-geometric比较。
:::
