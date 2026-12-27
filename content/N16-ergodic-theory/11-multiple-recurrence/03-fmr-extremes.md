---
title: 两个简单情形
---

我们需要对每个系统证明@eq:fmr-positive。系统可以任意选择：只需处理标准空间上的遍历系统。对两类遍历系统，证明都很简短。

## 化为遍历系统

::: proposition prop:fmr-ergodic-reduction (化到遍历系统就够了)
设$k \ge 1$。假设@eq:fmr-positive对每个标准可逆遍历系统中的每个正测度集合都成立，那么它对每个系统中的每个正测度集合也都成立。
:::

::: proof
设$(X, \mathcal{B}, \mu, T)$为系统，且$\mu(A) > 0$。

*标准空间。* 设$\varphi(x) = \big( 1_A(T^n x) \big)_{n \ge 0}$。它是到$Y = \{0, 1\}^{\mathbb{N}}$的可测映射，并且对移位$\sigma$有$\varphi(Tx) = \sigma \varphi(x)$。因此$\sigma$保持测度$\nu = \varphi_* \mu$。设$C = \{ y : y_0 = 1 \}$。那么对每个$m \ge 0$有$T^{-m}A = \varphi^{-1}(\sigma^{-m}C)$。所以把$A$、$\mu$和$T$分别换成$C$、$\nu$和$\sigma$时，$\mu(A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A)$不变。新系统是标准的。

*逆映射。* 由@thm:mps-natural-extension可知，存在从标准可逆系统到$(Y, \nu)$上的移位系统的因子映射。和前面一样，$C$的原像给出相同的数值。因此可以假设$(X, \mathcal{B}, \mu, T)$本身就是标准的且可逆的。

*遍历部分。* 设$\mu_x$是$\mu$关于@thm:edc-ergodic-decomposition的遍历部分。对几乎每个$x$，系统$(X, \mathcal{B}, \mu_x, T)$是标准的、可逆的且遍历的。设$a_N(x)$是关于测度$\mu_x$在@eq:fmr-positive中的均值。由假设，对几乎每个$x$，当$\mu_x(A) > 0$成立时$\liminf_N a_N(x) > 0$成立。这些$x$构成一个正测度集合，因为$\int \mu_x(A) \, d\mu(x) = \mu(A) > 0$。由@eq:edc-decomposition，$\mu$的均值是$\int a_N \, d\mu$。法图引理（@thm:mct-fatou）给出
$$ \liminf_{N \to \infty} \int a_N \, d\mu \ge \int \liminf_{N \to \infty} a_N \, d\mu > 0 . $$
:::

## 弱混合情形

设$T$为弱混合。则@eq:wmx-szemeredi说明@eq:fmr-positive中的平均值趋近于$\mu(A)^k$。这是$k$个独立事件的取值。因此该定理在此成立，极限值已知。

## 紧致情形

另一类情形是那些轨道几乎回到起点的函数。此时，对所有集合$T^{-jn}A$，只要$n$是一个好的时刻，它们就都接近$A$。在这里以及@thm:fmr-weak-mixing-extension的证明中，我们都用以下界的来比较乘积。

::: lemma lem:fmr-telescope (近函数的乘积)
设$\rho$为一个概率测度，设$f_1, \dots, f_k, g_1, \dots, g_k$为可测函数，且满足$\lvert f_j \rvert \le 1$和$\lvert g_j \rvert \le 1$。则在$L^2(\rho)$的范数下
$$ \Big\lVert \prod_{j=1}^{k} f_j - \prod_{j=1}^{k} g_j \Big\rVert \le \sum_{j=1}^{k} \lVert f_j - g_j \rVert . $$ {#eq:fmr-telescope}
特别地，两个乘积的积分相差至多为右边的值。
:::

::: proof
乘积之差等于$g_1 \cdots g_{j-1} \, (f_j - g_j) \, f_{j+1} \cdots f_k$在$j$上的和，因为相邻项相互抵消。每一项中其他因子的绝对值都至多为$1$。计算积分时用$\lvert \int h \, d\rho \rvert \le \lVert h \rVert$。
:::

一个度量空间中的集合是*完全有界*的，如果对每个$\varepsilon > 0$，存在有限个半径为$\varepsilon$的球覆盖它。$f$的轨道是函数集合$U^n f = f \circ T^n$，满足$n \ge 0$。

::: theorem thm:fmr-compact (紧致情形)
设$(X, \mathcal{B}, \mu, T)$为任意系统，设$f : X \to [0, 1]$可测且满足$\int f \, d\mu > 0$。假设$f$的轨道在$L^2(\mu)$中完全有界。那么对每个$k \ge 1$，满足下述条件的$n \ge 1$组成的集合：
$$ \int f \cdot U^n f \cdot U^{2n} f \cdots U^{(k-1)n} f \, d\mu > \frac12 \int f^k \, d\mu $$ {#eq:fmr-compact}
是合成性的。因此，左边各项关于$0 \le n < N$的均值下极限为正。
:::

::: proof
*好时刻。* 设$\varepsilon > 0$。有限多个半径为$\frac\varepsilon2$的球覆盖轨道。在每个球中若有轨道点，就取一个这样的点。这样得到$n_1, \dots, n_r \ge 0$个点，使每个满足$m \ge 0$的$U^m f$都到某个$U^{n_i} f$的距离小于$\varepsilon$。设$L$为这些$n_i$中的最大者。令$M \ge 1$，并对$m = M + L$选取$i$。数$n = M + L - n_i$属于$[M, M + L]$。因为$U$是等距映射，所以$\lVert U^n f - f \rVert = \lVert U^{M + L} f - U^{n_i} f \rVert < \varepsilon$。因此，任意$L + 1$个连续正整数中都存在一个$n$满足$\lVert U^n f - f \rVert < \varepsilon$。

*乘积。* 对这样的$n$，有$\lVert U^{jn} f - f \rVert \le \sum_{i<j} \lVert U^{in}(U^n f - f) \rVert \le j \varepsilon$。由@lem:fmr-telescope，@eq:fmr-compact的左边与$\int f^k \, d\mu$相差至多为$\sum_{j<k} j \varepsilon = \frac{k(k-1)}{2} \varepsilon$。由赫尔德不等式，有$\int f^k \, d\mu \ge ( \int f \, d\mu )^k > 0$。因此，取$\varepsilon = \frac{1}{k^2} \int f^k \, d\mu$，由@eq:fmr-compact可得。

*均值。* @eq:fmr-compact的左侧永不为负。连续$L + 1$个正整数组成的一段中必有一个好时刻，所以均值的下极限至少为$\frac{1}{2(L+1)} \int f^k \, d\mu$。
:::

哪些函数的轨道完全有界？设$f$在特征函数的闭线性张成$H_d$中，并设$\varepsilon > 0$。存在特征函数的有限和$g = \sum_i c_i e_i$，使得$\lVert f - g \rVert < \varepsilon$。函数$g$的轨道位于由所有满足$\lvert z_i \rvert = 1$的$\sum_i c_i z_i e_i$所组成的集合中，而这个集合是紧的。所以有限多个半径为$\varepsilon$的球覆盖$g$的轨道。以这些球心为中心、半径为$2\varepsilon$的球覆盖$f$的轨道，因为$\lVert U^n f - U^n g \rVert < \varepsilon$。因此，对所有取值为$[0, 1]$中的函数的$f \in H_d$，都有@thm:fmr-compact成立。特别地，这证明了每个离散谱系统的@eq:fmr-positive。

::: example ex:fmr-two-cases (旋转与马尔可夫移位)
设 $T$ 是圆上由无理数 $\alpha$ 引起的旋转，设 $m$ 是长度，且 $A = [0, 0.1)$。用 $\lVert t \rVert$ 表示 $t$ 到最近整数的距离。点 $x$、$x + t$ 和 $x + 2t$ 都属于 $A$，其中集合 $x$ 的测度为
$$ c(t) = m\big( A \cap (A - t) \cap (A - 2t) \big) = \max(0, \; 0.1 - 2 \lVert t \rVert) . $$ {#eq:fmr-rotation}
倍数$n\alpha$是等分布的（@thm:erg-weyl）。因此，$c(n\alpha)$ 的均值趋于
$$ \int_0^1 c(t) \, dt = 2 \int_0^{0.05} (0.1 - 2t) \, dt = 0.005 . $$ {#eq:fmr-rotation-mean}
对于弱混合映射和测度为 $0.1$ 的集合，极限为 $0.1^3 = 0.001$。若用两个集合代替三个集合，两个极限都是 $0.01$。所以只有三重返回能看出区别。@fig:fmr-two-cases 列出了每个 $n$ 对应的数值。
:::

::: figure fig:fmr-two-cases {fig=n16-fmr-two-cases width=0.95 panels=2}
集合测度为 $0.1$ 时，$A \cap T^{-n}A \cap T^{-2n}A$ 的测度。左图：旋转 $\sqrt2 - 1$。右图：有两个状态的混合马尔可夫移位。虚线是均值的极限 $0.005$ 和 $0.001$。
:::

## 证明的思路

一般系统既不紧致，也不弱混合。在 @ex:kpm-skew 的斜积 $F(x, y) = (x + \alpha, y + x)$ 中，$x$ 的函数具有完全有界的轨道；对 $n \ne 0$ 的 $F^n$，波 $e^{2\pi i y}$ 与它的每个像都正交。但在每个固定的 $x$ 处，$e^{2\pi i y}$ 的像都是同一个函数的倍数。因此，$F$ 相对于第一坐标是紧致的。福斯滕伯格的想法是，分步构造系统，使每一步都是紧致扩张或弱混合扩张（@fig:fmr-tower）。

::: figure fig:fmr-tower {fig=n16-fmr-tower width=0.8}
塔。它从一个点因子开始。只要从$\mathcal{Y}$到$\mathcal{B}$的扩张不是弱混合的，就存在$\mathcal{Y}$的一个紧扩张$\mathcal{Z}$。在极限步骤中，我们取链生成的σ-代数。
:::

从现在起，设系统是标准、可逆且遍历的。我们用不变 σ-代数 $\mathcal{Y} \subseteq \mathcal{B}$ 代替因子映射（@thm:edc-factors）。暂时称 $\mathcal{Y}$ 为好，如果对每个正测度集合 $A \in \mathcal{Y}$ 和每个 $k$，@eq:fmr-positive 都成立。证明分六步。

1. 平凡的 σ-代数也是好的。
2. 一链好的 σ-代数的并生成一个好的 σ-代数（@lem:fmr-chain）。
3. 如果 $\mathcal{B}$ 是好的 $\mathcal{Y}$ 的弱混合扩张，那么 $\mathcal{B}$ 是好的（@thm:fmr-weak-mixing-extension）。
4. 一个良好的$\mathcal{Y}$的紧扩张是良好的（@thm:fmr-compact-extension）。
5. 如果 $\mathcal{B}$ 不是 $\mathcal{Y}$ 的弱混合扩张，那么存在一个更大的 $\mathcal{Z}$，它是 $\mathcal{Y}$ 的紧致扩张（@thm:fmr-dichotomy）。
6. 由佐恩引理，存在极大的好 σ-代数。由第 3、4、5 步，它就是 $\mathcal{B}$。

在开始前，我们先处理三个项的情形。这时只需要一个紧致因子。

::: check chk:fmr-extremes
1. 设 $T$ 为恒等映射。@eq:fmr-positive 中的均值是什么？
2. 在@ex:fmr-two-cases中将$0.1$替换为$\delta \le \frac13$。旋转的极限是多少？
3. 设 $T$ 是 $q$ 个等权点组成的循环，设 $A$ 为其中一个点。对所有 $k \ge 2$ 计算 @eq:fmr-positive 中的极限。
:::
