---
title: 离散希尔伯特变换
---

把直线换成整数后，$H$还剩什么？核$\frac{1}{x - y}$变成无穷矩阵$\frac{1}{i - j}$，对角线上的元素是$0$。

::: definition def:hht-discrete (离散希尔伯特变换)
设 $1 \le p < \infty$。$a \in \ell^p(\mathbb{Z})$的**离散希尔伯特变换**是如下序列：
$$ (H_d a)_n = \sum_{m \ne n} \frac{a_m}{n - m} \qquad (n \in \mathbb{Z}) . $$ {#eq:hht-discrete}
:::

::: lean def:hht-discrete
:::

该级数由霍尔德不等式绝对收敛，因为 $\sum_{k \ge 1} k^{-p'} < \infty$ 对于 $p' > 1$。这里没有因子 $\frac1\pi$，因此我们期望在 $\ell^2$ 上的范数为 $\pi$。

::: theorem thm:hht-discrete (序列的范数) {lean="none: new; Mathlib has no discrete Hilbert transform"}
$H_d$是$\ell^2(\mathbb{Z})$上的有界算子，范数是$\pi$，并且对每个$a \ne 0$都有$\lVert H_d a \rVert_2 < \pi \lVert a \rVert_2$。所以对所有$a, b \in \ell^2(\mathbb{Z})$都有
$$ \Big| \sum_{n} \sum_{m \ne n} \frac{a_m \overline{b_n}}{n - m} \Big| \le \pi \lVert a \rVert_2 \lVert b \rVert_2 , $$ {#eq:hht-hilbert-inequality}
其中先对内层求和。截断矩阵$\big( \frac{1}{i - j} \big)_{1 \le i, j \le N}$的范数小于$\pi$，且随$N$增大不会减小，并趋于$\pi$。
:::

::: proof
设$h$是定义在$\mathbb{T}$上的函数，满足$h(x) = i \pi (1 - 2x)$对$0 < x < 1$成立。则$c_0(h) = 0$，且对$k \ne 0$，分部积分得
$$ c_k(h) = i \pi \int_0^1 (1 - 2x) e^{-2 \pi i k x} \, dx = i \pi \cdot \frac{2}{2 \pi i k} = \frac1k . $$
对于有限序列 $a$，设 $f = \sum_m a_m e_m$。则 $c_n(hf) = \sum_m a_m c_{n - m}(h) = (H_d a)_n$。因此帕塞瓦尔公式给出
$$ \lVert H_d a \rVert_2^2 = \int_0^1 \pi^2 (1 - 2x)^2 |f(x)|^2 \, dx . $$ {#eq:hht-discrete-symbol}
$c_n(hf) = (H_d a)_n$两边在$a \in \ell^2$对每个$n$都是连续的，因此该公式对所有$a \in \ell^2(\mathbb{Z})$成立。当$|1 - 2x| < 1$在$(0, 1)$上时，右边小于$\pi^2 \lVert a \rVert_2^2$对$a \ne 0$成立。若$f$在$\delta^{-1/2}$上且在$(0, \delta)$之外为$0$，则$\lVert a \rVert_2 = 1$和$\lVert H_d a \rVert_2 \ge \pi (1 - 2 \delta)$。所以范数是$\pi$。柯西-施瓦茨不等式给出@eq:hht-hilbert-inequality。

大小为$N$的截断，是在$\{1, \dots, N\}$外为零的序列上作用$H_d$，再投影到这些序列上。所以它的范数$s_N$能取到，$s_N < \pi$，且$s_N \le s_{N+1}$。对$\varepsilon > 0$，存在范数为$1$的有限序列$a$和$b$，满足$| \langle H_d a, b \rangle | > \pi - \varepsilon$，因为有限序列是稠密的。把两者都平移到$\{1, \dots, N\}$，对应某个$N$。$H_d$与平移可交换，所以$s_N > \pi - \varepsilon$。
:::

::: example ex:hht-sections (有限截断)
对于$N = 2$，矩阵是$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，其范数为$1$。对于$N = 4, 10, 40$，范数分别为$1.803$、$2.484$和$2.939$。极限是$3.1416$，而@fig:hht-discrete表明收敛速度很慢。矩阵$\frac{1}{i + j - 1}$、$i, j \ge 1$属于@thm:bop-hilbert-inequality，具有相同的上界$\pi$。其元素为正，上界由元素大小得出。此处符号是必要的。矩阵$\frac{1}{|i - j|}$、$i \ne j$无界：当$a_i = N^{-1/2}$、$1 \le i \le N$时，其形式$\sum a_i a_j / |i - j|$为$2 \sum_{k=1}^{N-1} \frac{N - k}{N k}$，趋向于$\infty$，其趋势类似于$2 \log N$。
:::

::: figure fig:hht-discrete {fig=n13-hht-discrete width=0.75}
$\frac{1}{i - j}$ 的截断矩阵在 $N = 2, 4, 8, \dots, 256$ 时的范数。横轴 $N$ 取对数刻度。虚线表示极限 $\pi$。
:::

## 其他空间中的序列

为了把@thm:hht-riesz的界推广到序列上，我们把序列变成阶梯函数，再比较这两个变换。

::: corollary cor:hht-discrete-lp ($\ell^p$上的界) {lean="none: Mathlib has no discrete Hilbert transform"}
设 $1 < p < \infty$ 和 $a \in \ell^p(\mathbb{Z})$。则 $\lVert H_d a \rVert_p \le \big( \pi N_p + 2 (1 - \gamma) \big) \lVert a \rVert_p$，其中 $\gamma = 0.5772\ldots$ 是欧拉常数。
:::

::: proof
由稠密性，可取有限序列$a$。对每个$m \in \mathbb{Z}$，令$f = a_m$在$[m, m + 1)$上成立，于是$\lVert f \rVert_p = \lVert a \rVert_p$。再令$\kappa_n = \pi \int_n^{n+1} Hf \, dx$。由赫尔德不等式有$|\kappa_n| \le \pi \big( \int_n^{n+1} |Hf|^p \, dx \big)^{1/p}$，所以$\lVert \kappa \rVert_p \le \pi N_p \lVert a \rVert_p$。由块上变换的公式，得$\kappa_n = \sum_m a_m k(n - m)$，其中
$$ k(n) = \int_n^{n+1} \log \Big| \frac{x}{x - 1} \Big| \, dx = \int_0^1 \int_0^1 \frac{dx \, dy}{n + x - y} \quad (n \ge 1) , \qquad k(0) = 0 , \quad k(-n) = -k(n) . $$
$n + x - y$的平均值是$n$，而$\frac1t$是凸函数，所以当$n \ge 1$时，$k(n) \ge \frac1n$。取$G(t) = t \log t$和$G(0) = 0$，可得$k(n) = G(n+1) - 2 G(n) + G(n-1)$。因此
$$ \sum_{n=1}^N \Big( k(n) - \frac1n \Big) = G(N+1) - G(N) - \sum_{n=1}^N \frac1n \longrightarrow 1 - \gamma , $$
因为 $G(N+1) - G(N) - \log N \to 1$。所以 $d(n) = k(n) - \frac1n$，在满足 $d(0) = 0$ 和 $d(-n) = -d(n)$ 的情况下，满足 $\sum_n |d(n)| = 2 (1 - \gamma) = 0.8456$。由于 $H_d a = \kappa - d * a$，且 $\lVert d * a \rVert_p \le \lVert d \rVert_1 \lVert a \rVert_p$，结论成立。
:::

第二项不需要。Bañuelos 和 Kwaśnicki 证明了$H_d$在$\ell^p(\mathbb{Z})$上的范数恰好是$\pi N_p$[@banueloskwasnicki2019]。

::: check chk:hht-discrete
1. 设 $a_0 = 1$，且对 $n \ne 0$，$a_n = 0$。求 $H_d a$ 及其在 $\ell^2$ 中的范数，并与 @eq:hht-discrete-symbol 比较。
2. $H_d^2 = -\pi^2 I$？
3. $H_d$在$\ell^1(\mathbb{Z})$上是否有界？
:::
