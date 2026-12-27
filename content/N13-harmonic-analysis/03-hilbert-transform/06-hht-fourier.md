---
title: 傅里叶积分与傅里叶级数
---

傅里叶积分的部分积分$S_R f$保留了$(-R, R)$中的频率。它的符号是$1_{(-R, R)}(\xi) = \frac12 ( \operatorname{sgn}(\xi + R) - \operatorname{sgn}(\xi - R) )$。符号平移$a$，相当于函数乘以$e^{2 \pi i a x}$。因此，$S_R$由两个$H$组成，并且对所有$R$同时具有$H$中的界。

## 周期共轭函数

设$\mathbb{T} = \mathbb{R} / \mathbb{Z}$，取$[0, 1)$上的勒贝格测度，设$e_k(x) = e^{2 \pi i k x}$，并设$c_k(f) = \int_0^1 f \overline{e_k} \, dx$。代换$\theta = 2 \pi x$把N8的结果搬过来。

::: definition def:hht-conjugate (周期共轭函数)
**周期共轭函数**$f \in L^2(\mathbb{T})$是函数$\tilde f \in L^2(\mathbb{T})$，其
$$ c_k(\tilde f) = -i \operatorname{sgn}(k) \, c_k(f) \qquad (k \in \mathbb{Z}) . $$ {#eq:hht-conjugate}
:::

::: lean def:hht-conjugate
:::

所以$\cos 2 \pi k x$的共轭是$\sin 2 \pi k x$，其中$k \ge 1$；常数的共轭是$0$。若$f$是三角多项式，满足$c_0(f) = 0$，并按周期$1$延拓，则$\tilde f$在@exr:hht-sine的意义下就是$Hf$。@exr:hht-cotangent给出了核$\cot \pi x$。

::: proposition prop:hht-conjugate (共轭函数的界) {lean="none: Mathlib has no conjugate function"}
当$1 < p < \infty$时，存在常数$B_p$，使$\lVert \tilde f \rVert_p \le B_p \lVert f \rVert_p$对所有$f \in L^2(\mathbb{T}) \cap L^p(\mathbb{T})$成立。因此$f \mapsto \tilde f$可延拓为$L^p(\mathbb{T})$上的有界算子。
:::

::: proof
*满足$c_0 = 0$的多项式。* 设$f = f_+ + f_-$是三角多项式，其中$f_+$只有频率$k > 0$，$f_-$只有频率$k < 0$。则$\tilde f = -i f_+ + i f_-$。所以$f \tilde f = -i f_+^2 + i f_-^2$，它的共轭是$-f_+^2 - f_-^2$，并且
$$ \tilde f^{\,2} = -f_+^2 + 2 f_+ f_- - f_-^2 = f^2 + 2 (f \tilde f)^{\sim} . $$ {#eq:hht-square-circle}
乘积$f \tilde f$仍然是满足$c_0 = 0$的多项式。因此@eq:hht-doubling成立，而且和@thm:hht-riesz的第1步一样，对$p = 2, 4, 8, \dots$有$\lVert \tilde f \rVert_p \le \cot \frac{\pi}{2p} \lVert f \rVert_p$

*对$p = 2^k$时的所有$f$。* 对多项式$f$，把它应用到$f - c_0(f)$上，后者的范数至多为$2 \lVert f \rVert_p$，且共轭相同。当$f \in L^p$时，费耶尔平均$\sigma_N f$在$L^p$和$L^2$中收敛到$f$（@thm:fejr-fejer）。它们共轭的一个子列几乎处处收敛到$\tilde f$，由法图引理得$B_p = 2 \cot \frac{\pi}{2p}$。

*其他$p$。* 当$p > 2$时，在$2$的两个幂之间用@thm:hip-riesz-thorin。由帕塞瓦尔公式，对$f, g \in L^2$有$\int \tilde f g = - \int f \tilde g$。所以和前面一样，@lem:hip-converse给出$p < 2$的情形，其中$B_p = B_{p'}$。
:::

## 在$L^p$中的收敛性

对$1 \le p < \infty$且$R > 0$的$f \in L^p(\mathbb{R})$，设
$$ S_R f(x) = \int_{\mathbb{R}} f(x - y) \, \frac{\sin 2 \pi R y}{\pi y} \, dy . $$ {#eq:hht-partial-integral}
核属于$L^{p'}$。当$f \in L^1 \cap L^2$时，它就是$\int_{-R}^R \hat f(\xi) e^{2 \pi i x \xi} \, d\xi$。在圆周上，设$S_N f = \sum_{|k| \le N} c_k(f) e_k$（@def:fser-partial-sum）。

::: theorem thm:hht-partial-sums (在$L^p$中的收敛性) {lean="none: Mathlib has convergence of Fourier series in L2 only"}
设 $1 < p < \infty$。

1. 当$f \in L^p(\mathbb{R})$且$R > 0$时，$\lVert S_R f \rVert_p \le N_p \lVert f \rVert_p$，并且当$R \to \infty$时$\lVert S_R f - f \rVert_p \to 0$。
2. 当$f \in L^p(\mathbb{T})$且$N \ge 0$时，$\lVert S_N f \rVert_p \le (B_p + 1) \lVert f \rVert_p$，并且当$N \to \infty$时$\lVert S_N f - f \rVert_p \to 0$。
3. 当$p = 1$时，两者都不成立。若$f \in L^1(\mathbb{R})$且$\hat f(R) \ne 0$，则$S_R f \notin L^1(\mathbb{R})$。存在$f \in L^1(\mathbb{T})$，使$S_N f$在$L^1(\mathbb{T})$中不收敛。
:::

::: proof
*第1部分。* 设$M_a f(x) = e^{2 \pi i a x} f(x)$。$M_a f$的变换是$\hat f(\xi - a)$。所以$M_{-R} H M_R$的符号是$-i \operatorname{sgn}(\xi + R)$，且
$$ S_R = \frac{i}{2} \big( M_{-R} H M_R - M_R H M_{-R} \big) $$ {#eq:hht-modulation}
在$L^1 \cap L^2$上。因子$M_a$不改变范数，所以对$f \in L^1 \cap L^2 \cap L^p$有$\lVert S_R f \rVert_p \le N_p \lVert f \rVert_p$。当$f \in L^p$时，取合适的$f_n$，使$f_n \to f$在$L^p$中成立。那么由赫尔德不等式，对每个$x$有$S_R f_n(x) \to S_R f(x)$，再由法图引理得到这个界。

对于收敛性，设$F_\lambda(x) = \lambda \big( \frac{\sin \pi \lambda x}{\pi \lambda x} \big)^2$，为直线上的费耶核。其变换为$\max(0, 1 - \frac{|\xi|}{\lambda})$。对于$g \in L^1 \cap L^2 \cap L^p$，函数$g_\lambda = g * F_\lambda$在$[-\lambda, \lambda]$之外没有频率，因此$S_R g_\lambda = g_\lambda$对$R > \lambda$成立。由于$\int F_1 = 1$且$F_\lambda(x) = \lambda F_1(\lambda x)$，@prop:lsp-translation及控制收敛定理给出$\lVert g_\lambda - g \rVert_p \le \int F_1(y) \lVert g(\cdot - \tfrac{y}{\lambda}) - g \rVert_p \, dy \to 0$对$\lambda \to \infty$成立。所以具有$S_R h = h$的函数$h$在所有足够大的$R$下是稠密的，且对这样的$h$
$$ \limsup_{R \to \infty} \lVert S_R f - f \rVert_p \le \limsup_{R \to \infty} \lVert S_R (f - h) \rVert_p + \lVert h - f \rVert_p \le (N_p + 1) \lVert f - h \rVert_p . $$

*第2部分。* 当$N = 0$时，有$S_0 f = c_0(f)$。当$f \in L^2(\mathbb{T})$且$N \ge 1$时，比较系数可得
$$ S_N f = \frac{i}{2} \big( e_{-N} \, (e_N f)^{\sim} - e_N \, (e_{-N} f)^{\sim} \big) + \frac12 \big( c_{-N}(f) e_{-N} + c_N(f) e_N \big) . $$ {#eq:hht-modulation-circle}
第一部分保留频率$\pm N$，系数为$\frac12$；第二部分修正这一点。由$|c_k(f)| \le \lVert f \rVert_p$，这个界对$f \in L^2 \cap L^p$成立，进而对所有$f \in L^p$成立。由@thm:fejr-fejer，三角多项式是稠密的；对三角多项式，当$N$充分大时$S_N h = h$。

*第3部分。* 当$f \in L^1(\mathbb{R})$时，函数$S_R f$属于$L^2$，因为核属于$L^2$，且它的变换是$1_{(-R, R)} \hat f$。如果$S_R f$属于$L^1$，它的变换将几乎处处等于一个连续函数。但它在$R$处有跳跃。在圆周上则是@exr:hht-l1-divergence。
:::

@fig:hht-partial-sums展示了一个有奇点的函数的部分和。

::: figure fig:hht-partial-sums {fig=n13-hht-partial-sums width=0.95}
左图：函数$|x|^{-1/2}$定义在$(-\frac12, \frac12)$上，按周期$1$延拓，并画出它在$N = 4$和$N = 16$时的部分和。右图：当$N = 1, 2, 4, \dots, 64$时距离$\lVert S_N f - f \rVert_{3/2}$。虚线曲线是$N^{-1/6}$的倍数。当$p < 2$时，该函数属于$L^p$；它不属于$L^2$。
:::

::: example ex:hht-cos-log (一个属于$L^1$的函数，其共轭级数不属于$L^1$)
设$a_k = \frac{1}{\log k}$，其中$k \ge 2$。选取$a_1$和$a_0$，使$a_k - 2 a_{k+1} + a_{k+2} \ge 0$对所有$k \ge 0$成立。这是可行的，因为$\frac{1}{\log x}$在$x > 1$上是凸的。设$F_n$为周期费耶尔核，其系数为$\max(0, 1 - \frac{|k|}{n})$。它非负，积分等于$1$。两次分部求和得
$$ f = \sum_{n \ge 1} n (a_{n-1} - 2 a_n + a_{n+1}) F_n , \qquad \sum_{n \ge 1} n (a_{n-1} - 2 a_n + a_{n+1}) = a_0 , \qquad c_k(f) = a_{|k|} . $$
所以$f \in L^1(\mathbb{T})$，而$\sum_{k \ge 2} \frac{\cos 2 \pi k x}{\log k}$属于$L^1$，它是函数$\frac12 (f - a_0) - a_1 \cos 2 \pi x$的傅里叶级数。

现在假设$\sum_{k \ge 2} \frac{\sin 2 \pi k x}{\log k}$是$g \in L^1(\mathbb{T})$的傅里叶级数。设$G(x) = \int_0^x g \, dy$。由$c_0(g) = 0$，$G$在$\mathbb{T}$上连续，且对$|k| \ge 2$有$c_k(G) = \frac{c_k(g)}{2 \pi i k} = - \frac{1}{4 \pi |k| \log |k|}$。由@thm:fejr-fejer，$G$在$0$处的费耶尔平均收敛。所有这些系数同号，所以$\sum \frac{1}{k \log k}$会收敛。但它发散，所以不存在这样的$g$。

若@prop:hht-conjugate对$p = 1$成立，则$f$的费耶平均的共轭在$L^1(\mathbb{T})$中构成一个柯西序列。其极限具有系数$-i \operatorname{sgn}(k) \, a_{|k|}$。这些正是$2 g + 2 a_1 \sin 2 \pi x$的系数，而我们已知不存在这样的$g$。因此，该界在$p = 1$处失效。
:::

## 正交级数

我们能对某一点上的收敛性说些什么？我们首先仅利用函数的正交性。设$\mu$为一个测度，设$u_1, u_2, \dots$在$L^2(\mu)$中正交。部分和$u_1 + \dots + u_j$依赖于$j$，且存在许多$j$。但每一个都只是从小的列表中若干块的和构成。

::: lemma lem:hht-dyadic-max (部分和的最大值) {lean="none: new; Mathlib has no maximal inequality for orthogonal functions"}
设$u_1, \dots, u_n$在$L^2(\mu)$中正交，且$n \le 2^m$。则
$$ \Big\lVert \max_{1 \le j \le n} |u_1 + \dots + u_j| \Big\rVert_2 \le (m + 1) \Big( \sum_{k=1}^n \lVert u_k \rVert_2^2 \Big)^{1/2} . $$ {#eq:hht-dyadic-max}
:::

::: proof
我们可以补上零函数，所以设$n = 2^m$。对$0 \le i \le m$，把$\{1, \dots, 2^m\}$分成$2^{m-i}$个长度为$2^i$的块，并设$v_{i,1}, v_{i,2}, \dots$是$u_k$在这些块上的和（@fig:hht-dyadic-sums）。按$j$的二进制表示，集合$\{1, \dots, j\}$是若干两两不交的块的并，每种长度至多出现一个块。所以
$$ \max_j |u_1 + \dots + u_j| \le \sum_{i=0}^m \max_l |v_{i,l}| \le \sum_{i=0}^m \Big( \sum_l |v_{i,l}|^2 \Big)^{1/2} . $$
对每个$i$，由正交性，$L^2(\mu)$中最后一个平方根的范数为$\big( \sum_l \lVert v_{i,l} \rVert_2^2 \big)^{1/2} = \big( \sum_k \lVert u_k \rVert_2^2 \big)^{1/2}$。共有$m + 1$个$i$值。
:::

::: figure fig:hht-dyadic-sums {fig=n13-hht-dyadic-sums width=0.85}
从$1$到$16$的指标块。集合$\{1, \dots, 13\}$是三个深色块的并，因为$13 = 8 + 4 + 1$。每一行至多贡献一个块。
:::

::: theorem thm:hht-rademacher-menshov (拉德马赫-门申霍夫) {lean="none: new; Mathlib has no theorem on almost everywhere convergence of orthogonal series"}
设$\varphi_1, \varphi_2, \dots$在$L^2(\mu)$中标准正交，设$a_k$是复数，且满足
$$ A^2 = \sum_{k \ge 1} |a_k|^2 (1 + \log_2 k)^2 < \infty . $$
则$\sum_k a_k \varphi_k$几乎处处收敛，且$\big\lVert \sup_n \big| \sum_{k \le n} a_k \varphi_k \big| \big\rVert_2 \le 3 A$。
:::

这是**拉德马赫-门肖夫定理**。部分和的个数，要用对数作为代价。

::: proof
对于$m \ge 0$，设$P_m$为$a_k \varphi_k$在$2^m \le k < 2^{m+1}$上的和，设$Q_m$为该块中部分和模长的最大值。在块上，$1 + \log_2 k \ge m + 1$。因此，对块求和时取$A_m^2 = \sum |a_k|^2 (1 + \log_2 k)^2$，由@lem:hht-dyadic-max得到
$$ \lVert P_m \rVert_2 \le \frac{A_m}{m + 1} , \qquad \lVert Q_m \rVert_2 \le (m + 1) \cdot \frac{A_m}{m + 1} = A_m , \qquad \sum_m A_m^2 = A^2 . $$
由柯西-施瓦茨不等式，$\sum_m \lVert P_m \rVert_2 \le \big( \sum_m \frac{1}{(m+1)^2} \big)^{1/2} A = \frac{\pi}{\sqrt6} A$。所以$\sum_m |P_m|$属于$L^2$，且几乎处处有限。因此，到$k = 2^m - 1$为止的部分和几乎处处收敛。又有$\int \sum_m Q_m^2 \, d\mu \le A^2$，所以几乎处处成立$Q_m \to 0$。在$2^m$与$2^{m+1}$之间，部分和的变化至多为$Q_m$，所以整个序列收敛。最后$\sup_n | \cdot | \le \sum_m |P_m| + \big( \sum_m Q_m^2 \big)^{1/2}$，且$\frac{\pi}{\sqrt6} + 1 < 3$。
:::

门肖夫证明了：对于一般的正交函数系，因子$\log^2 k$不能换成更小的因子[@menshov1923]。对于指数函数，该定理远不能反映真实情形。

## 卡尔松定理

对于$f \in L^1(\mathbb{T})$，**卡尔松算子**是部分和的最大值
$$ \mathcal{C} f(x) = \sup_{N \ge 0} |S_N f(x)| . $$ {#eq:hht-carleson-operator}

::: proposition prop:hht-maximal-principle (最大界推出收敛性) {lean="none: Mathlib has no general form of this principle"}
设 $1 \le p < \infty$，设 $T_1, T_2, \dots$为从 $L^p(\mu)$到取值于 $\mathbb{C}$的可测函数的线性算子。假设存在 $C$使得
$$ \mu\Big\{ \sup_N |T_N f| > \alpha \Big\} \le \frac{C}{\alpha^p} \lVert f \rVert_p^p \qquad (f \in L^p(\mu), \ \alpha > 0) , $$
并且对$L^p(\mu)$的某个稠密子集里的每个$h$，$T_N h \to h$几乎处处成立。那么对每个$f \in L^p(\mu)$，$T_N f \to f$几乎处处成立。
:::

::: proof
设 $\Lambda f = \limsup_N |T_N f - f|$。对稠密集中的$h$，$\Lambda f \le \sup_N |T_N(f - h)| + |f - h|$几乎处处成立。所以$\mu\{ \Lambda f > 2 \alpha \} \le \frac{C + 1}{\alpha^p} \lVert f - h \rVert_p^p$，而右边可以任意小。所以$\Lambda f = 0$几乎处处成立。
:::

对于傅里叶级数，稠密集是三角多项式集合。因此，所有$f \in L^p(\mathbb{T})$几乎处处收敛可由$\mathcal{C}$的弱界得出。

::: remark rem:hht-carleson (卡尔松与亨特定理)
**卡尔松定理**指出，每个$f \in L^2(\mathbb{T})$的傅里叶级数都几乎处处收敛于$f$[@carleson1966]。亨特证明了$\lVert \mathcal{C} f \rVert_p \le C_p \lVert f \rVert_p$对$1 < p < \infty$成立，因此每个满足$p > 1$的$f \in L^p(\mathbb{T})$，其傅里叶级数都几乎处处收敛[@hunt1968]。对$p = 1$，这不对：柯尔莫哥洛夫构造了一个属于$L^1(\mathbb{T})$的函数，其傅里叶级数几乎处处发散[@kolmogorov1923]。这里只陈述这些定理，不加以证明。由@eq:hht-modulation-circle，$\mathcal{C}$的界就是所有$N$上调制共轭函数的上确界的界。@thm:hht-cotlar控制的是截断的上确界，控制不了这个上确界。
:::

## 卡尔松定理的证明 {#sec:hht-n37-link}

分卷N37用时间-频率分析方法证明了$\mathcal{C}$的界。证明把算子拆成若干部分，每一部分都落在位置-频率平面上的一个矩形里。@lem:hht-dyadic-max是“把块逐一列出、再求得增益”的第一个例子。

::: check chk:hht-fourier
1. $L^2(\mathbb{T})$上的哪个算子是$f \mapsto \frac12 (f + i \tilde f) + \frac12 c_0(f)$？当$1 < p < \infty$时，它在$L^p(\mathbb{T})$上有界吗？
2. 设 $f \in L^1(\mathbb{R})$，并设 $\hat f \ge 0$ 和 $\hat f(0) = 1$。对于每个 $R > 0$，$S_R f$ 可积吗？
3. @thm:hht-rademacher-menshov适用于$\sum_{k \ge 2} \frac{1}{\sqrt k \log^2 k} \varphi_k$吗？
:::
