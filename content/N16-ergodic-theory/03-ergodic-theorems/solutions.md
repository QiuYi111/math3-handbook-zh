---
title: 答案与解法
---

## 自我检测

::: answer chk:bkh-opening
1. $\frac15 = \frac{3}{15}$的数字是$0011$不断重复，因此比例趋于$\frac12$。
2. 每个集合都是不变的，因此$\mathcal{I} = \mathcal{B}$，且$\mathbb{E}[f \mid \mathcal{I}] = f$。事实上，对每个$N$都有$A_N f = f$。
3. 不变集是关于$\frac12$对称的可测集。所以$\mathbb{E}[f \mid \mathcal{I}](x) = \frac{f(x) + f(1 - x)}{2} = \frac{x^2 + (1 - x)^2}{2}$。这个函数是对称的，并且在每个对称集上与$f$的积分相同。
:::

::: answer chk:bkh-mean
1. 如果$Uf = f$，那么$f_0 = 0$和$f_{n+1} = f_n$，所以$f = 0$。因此$H^U = \{0\}$，且对每个$f \in \ell^2$都有$A_N f \to 0$。
2. 它用到$\lVert U^*f \rVert \le \lVert f \rVert$：对任意向量成立，参见证明。该矩阵把$(1, 0)$映到自身。它的伴随矩阵的两行为$(1, 0)$和$(1, 1)$，并把$(1, 0)$映到$(1, 1)$。该矩阵不是压缩，因为它把$(0, 1)$映到$(1, 1)$。
3. 是的。$e_k(x + \alpha) = e^{2 \pi i k \alpha} e_k(x)$，且因$\alpha$是无理数，$e^{2 \pi i k \alpha} \ne 1$。所以$h = \frac{1}{e^{2 \pi i k \alpha} - 1} e_k$满足$h \circ R_\alpha - h = e_k$。
:::

::: answer chk:bkh-khinchin
1. $\mu(A) = \frac12$，而$\mu(A \cap T^{-n}A)$对偶数$n$为$\frac12$，对奇数$n$为$0$。界为$\frac14 - \frac18 = \frac18$，因此条件对偶数$n$成立。均值为$\frac14$。这里它等于$\mu(A)^2$，而$T$在$[0, 1)$上不是遍历的，但它把$A$和它的补集互换。
2. 这给出了前$N$个整数中的一个好的$n$。要有有界间隔，我们需要在每个区间$[M, M + N)$中各有一个好的$n$，且$N$对所有$M$都相同。
:::

::: answer chk:bkh-maximal
1. 这是可能的。取无理数$\alpha \in (0, 1)$∈(0,1)对应的旋转$R_\alpha$，并取$f = \alpha - 1_{[1 - \alpha, 1)}$，则$\int f \, d\mu = 0$。由@ex:bkh-interval，对$x \in [0, 1)$有$S_N f(x) = R_\alpha^N x - x$。$x$的轨道是稠密的，所以其中有一个点大于$x$。因此对某个$N$有$S_N f(x) > 0$，于是$E = X$。函数$f = 0$不是例子，因为此时$E$为空。
2. 函数$M_N \circ T$非负，所以它在$E_N$上的积分不超过它在$X$上的积分，后者等于$\int_X M_N \, d\mu$，因为$T$保持$\mu$。
3. 对于$\lambda \le \lVert f \rVert_1$，因为此时右边至少是$1$。
:::

::: answer chk:bkh-pointwise
1. 沿一个循环的平均值收敛到该循环上$f$的平均值。$\mathcal{I}$中的集合是循环的并集。
2. 不对。它用的是极大遍历定理，给出的是$L^1$中的极限，而没有给出$L^2$中的极限。
3. 根据条件期望关于集合$X \in \mathcal{I}$的定义，我们有$\int f \, d\mu = \int \mathbb{E}[f \mid \mathcal{I}] \, d\mu = 0$。假设$f \ge 0$未被使用。
:::

::: answer chk:bkh-ergodic
1. 单词$11$的频率是$\frac14$。在偶数位置上，我们使用映射$\sigma^2$。它是符号对上的伯努利移位，因此是遍历的。在偶数位置上的频率是$\frac14$，在整个位置上的频率是$\frac18$。
2. 占比是$\int_0^{1/4} \rho \, dm = \frac2\pi \arcsin \sqrt{\tfrac14} = \frac13$。
3. 不对。在$4$进制中，数字是$1, 1, 1, \dots$。该数为$\frac13$，有理数在任何进制下都不正常。
:::

::: answer chk:bkh-kingman
1. 是的，因为$\sqrt{m + n} \le \sqrt m + \sqrt n$。极限是$0$，且它是下确界，但没有$n$具有$\frac{a_n}{n} = 0$。
2. 任取一个系统及其常数 $g_n = n - n^2$。则 $g_1 = 0$ 和 $g_{m+n} = g_m + g_n - 2mn \le g_m + g_n$。又 $\frac{g_n}{n} = 1 - n \to -\infty$。
3. $\lambda = \lim_n \frac1n \log \lVert A^n \rVert$ 是 $\log r$ 对 $r$ 的 $A$，由 @thm:man-gelfand 得出。如果 $A$ 是幂零的，则 $r = 0$ 和 $\lambda = -\infty$。
:::

::: answer chk:bkh-speed
1. 至多为 $\frac1N$。两个波在 $L^2$（@chk:bkh-mean）中都是余边，所以 $\lVert A_N f \rVert_2 \le \frac CN$。由 @prop:bkh-best-rate 可知，$N \lVert A_N f \rVert_2$ 不趋于 $0$。
2. 这里 $f = e_1 \circ T - e_1$，以及 $S_N f = e_{2^N} - e_1$。这两个波是正交的，所以 $\lVert A_N f \rVert_2 = \frac{\sqrt2}{N}$。
3. 很小。由$\lvert S_N f \rvert \le 10^3$对于$N = 10^6$和$\lvert f \rvert \le 1$可得仅$\lvert A_{10^7} f \rvert \le \frac{10^3 + 9 \cdot 10^6}{10^7} = 0.9001$。
:::

::: answer chk:bkh-computing
1. 全部部分和都是绝对值不超过$10^{15} < 2^{53}$的整数，且$64$位浮点数能精确表示它们。
2. 每一个 $W$ 与 $\lVert W \rVert = 1$ 正交，所以每个 $r = 1$，输出为 $0$（不计舍入误差）。
3. 若 $c \lVert W \rVert \le \lVert W \rVert' \le C \lVert W \rVert$ 且 $c > 0$，则两个输出至多相差 $\frac1N \max(\lvert \log c \rvert, \lvert \log C \rvert)$。矩阵空间上的所有范数都是等价的。
:::

## 解答

::: solution exr:bkh-permutation
设 $p$ 为主要包含 $x$ 的循环的长度，设 $c = \sum_{n=0}^{p-1} f(T^n x)$ 为该循环上的和。对满足 $0 \le r < p$ 的 $N = qp + r$，有 $\lvert S_N f(x) - qc \rvert \le p \max \lvert f \rvert$。两边除以 $N$。由于 $\frac qN \to \frac1p$，极限为 $\frac cp$，即 $f$ 在循环上的平均值。
:::

::: solution exr:bkh-axis
绕 $\varphi \in (0, 2\pi)$ 旋转只固定轴上的点。因此 $H^U = \mathbb{R}u$ 和 $Pf = \langle u, f \rangle u$。向量 $h = f - Pf$ 位于垂直于 $u$ 的平面内。将此平面等同于 $\mathbb{C}$，使得 $U$ 是乘以 $e^{i\varphi}$。那么
$$ \lVert A_N f - Pf \rVert = \lVert A_N h \rVert = \frac{\lVert h \rVert}{N} \Big\lvert \frac{e^{iN\varphi} - 1}{e^{i\varphi} - 1} \Big\rvert = \frac{\lvert \sin (N\varphi/2) \rvert}{N \lvert \sin (\varphi/2) \rvert} \, \lVert f - Pf \rVert . $$
若 $N\varphi$ 是 $2\pi$ 的倍数，则误差为 $0$。其他情况下，误差至多为 $\frac{\lVert f - Pf \rVert}{N \lvert \sin (\varphi/2) \rvert}$。
:::

::: solution exr:bkh-no-limit
设数字$n$为$1$，若$(2j)! \le n < (2j + 1)!$对某个$j \ge 1$成立，否则为$0$。该数列不会仅以1结尾，因此这些是某数的各位数字。

在前 $N = (2j + 1)! - 1$ 位数字中，至少有 $(2j + 1)! - (2j)!$ 个是1。所以比例至少是 $1 - \frac{1}{2j + 1}$，它趋于 $1$。在前 $N = (2j)! - 1$ 位数字中，所有的1都出现在 $(2j - 1)!$ 之前。所以比例至多为 $\frac{(2j - 1)!}{(2j)! - 1}$，它趋于 $0$。
:::

::: solution exr:bkh-third
集合 $A$ 是不变的，当且仅当在圆周上 $A + \frac13 = A$：$R_{1/3}^{-1}A = A - \frac13$。所以 $\mathcal{I}$ 由周期为 $\frac13$ 的博雷尔集组成。我们断言
$$ \mathbb{E}[f \mid \mathcal{I}](x) = \frac{f(x) + f(x + \frac13) + f(x + \frac23)}{3} . $$
由 @lem:bkh-invariant 知，右边是不变的，因此它是 $\mathcal{I}$-可测的。对 $A \in \mathcal{I}$，这三项在 $A$ 上的积分都是 $\int_A f \, dm$，因为旋转保持 $m$ 和 $A$。

对 $f = e_k$，和是 $\frac13 (1 + \omega^k + \omega^{2k}) e_k$，其中 $\omega = e^{2 \pi i / 3}$。若 $3$ 整除 $k$，则这是 $e_k$；若不能整除，则为 $0$。
:::

::: solution exr:bkh-lp
对 $K > 0$，令 $f_K = f$，其中 $\lvert f \rvert \le K$；其余情形令 $f_K = 0$。由控制收敛定理，$\lVert f - f_K \rVert_p \to 0$ 对 $K \to \infty$ 成立。由闵可夫斯基不等式，并注意到 $T$ 保持积分，得 $\lVert A_N(f - f_K) \rVert_p \le \lVert f - f_K \rVert_p$。条件期望也是 $L^p$ 上的压缩映射：对实函数，由 @prop:cexp-contraction 可得；对复函数，分别对实部和虚部应用，至多得到因子 $2$。所以
$$ \lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_p \le 3 \lVert f - f_K \rVert_p + \lVert D_N \rVert_p , \qquad D_N = A_N f_K - \mathbb{E}[f_K \mid \mathcal{I}] . $$
固定 $K$。函数 $f_K$ 有界，所以由 @thm:bkh-von-neumann 得 $\lVert D_N \rVert_2 \to 0$。若 $p \le 2$，则在概率空间上 $\lVert D_N \rVert_p \le \lVert D_N \rVert_2$。若 $p > 2$，我们利用 $\lvert D_N \rvert \le 4K$ 得到 $\int \lvert D_N \rvert^p \, d\mu \le (4K)^{p-2} \int \lvert D_N \rvert^2 \, d\mu \to 0$。所以对每个 $K$，左边上极限至多为 $3 \lVert f - f_K \rVert_p$，因此等于 $0$。在遍历系统中，由 @lem:bkh-invariant 的第4部分得极限为 $\int f \, d\mu$。
:::

::: solution exr:bkh-zero
由 @thm:bkh-birkhoff，$\mathbb{E}[f \mid \mathcal{I}] = 0$ 几乎处处成立。所以 $\int f \, d\mu = 0$，而 $f \ge 0$ 给出 $f = 0$ 几乎处处成立。

$f$不一定可积。设$f \ge 0$是可测函数且$f_1 = \min(f, 1)$。该函数是可积的，且$0 \le A_N f_1 \le A_N f \to 0$。所以$f_1 = 0$几乎处处成立，进而$f = 0$几乎处处成立。
:::

::: solution exr:bkh-next-term
我们有 $f(T^n x) = S_{n+1} f(x) - S_n f(x)$。所以
$$ \frac{f(T^n x)}{n} = \frac{n + 1}{n} A_{n+1} f(x) - A_n f(x) . $$
由@thm:bkh-birkhoff可知，对几乎每一个$x$，两项都有相同的有限极限，且它们的差趋于$0$。
:::

::: solution exr:bkh-infinite
设$K \ge 1$为整数且$f_K = \min(f, K)$。该函数有界，且系统是遍历的。因此$A_N f \ge A_N f_K \to \int f_K \, d\mu$在某个零测集$Z_K$外成立。在零测集$\bigcup_K Z_K$之外，对所有$K$都有$\liminf_N A_N f \ge \int f_K \, d\mu$。由单调收敛定理，右边趋近于$\int f \, d\mu = \infty$。
:::

::: solution exr:bkh-every-base
对每个 $b \ge 2$，由 @cor:bkh-normal 知，在 $b$ 进制下不正规的数构成零测集 $Z_b$。进制有可数多个，所以 $\bigcup_{b \ge 2} Z_b$ 是零测集。该集合之外的每个数在所有进制下都是正规的。
:::

::: solution exr:bkh-past
映射 $T^{-1}$ 保持 $\mu$，因为 $\mu(TA) = \mu(T^{-1}(TA)) = \mu(A)$。它的不变σ-代数是 $\{ A : TA = A \}$。若 $TA = A$，则 $A = T^{-1}(TA) = T^{-1}A$；若 $T^{-1}A = A$，则 $TA = A$。所以两个映射有相同的不变σ-代数 $\mathcal{I}$。由 @thm:bkh-birkhoff，对 $T$ 和对 $T^{-1}$，两个极限几乎处处都是 $\mathbb{E}[f \mid \mathcal{I}]$。
:::

::: solution exr:bkh-transfer
设 $f^* = \mathbb{E}[f \mid \mathcal{I}]$。该和相消，所以 $A_N f = \frac1N (g \circ T^N - g)$ 几乎处处成立，由 @thm:bkh-birkhoff 它几乎处处趋于 $f^*$。设 $\varepsilon > 0$。由于 $T^N$ 保持 $\mu$，
$$ \mu \{ \lvert g \circ T^N \rvert > \varepsilon N \} = \mu \{ \lvert g \rvert > \varepsilon N \} \to 0 , $$
因为 $\lvert g \rvert$ 处处有限。所以 $\mu \{ \lvert A_N f \rvert > 2 \varepsilon \} \to 0$。由 @prop:lsp-modes 知，几乎处处的极限也是依测度的极限，所以 $\mu \{ \lvert f^* \rvert > 3 \varepsilon \} \le \mu \{ \lvert f^* - A_N f \rvert > \varepsilon \} + \mu \{ \lvert A_N f \rvert > 2 \varepsilon \} \to 0$。因此 $f^* = 0$ 几乎处处成立，且 $\int f \, d\mu = \int f^* \, d\mu = 0$。
:::

::: solution exr:bkh-differences
设 $h_k = \frac1k \sum_{i=1}^{k} 1_{T^{-n_i}A}$。则 $\int h_k \, d\mu = \mu(A)$，由柯西—施瓦茨不等式 $\int h_k^2 \, d\mu \ge \mu(A)^2$。对 $i < j$，有
$$ \mu(T^{-n_i}A \cap T^{-n_j}A) = \mu \big( T^{-n_i}(A \cap T^{-(n_j - n_i)}A) \big) = \mu(A \cap T^{-(n_j - n_i)}A) . $$
假设所有这些数都至多为 $c = \mu(A)^2 - \varepsilon$。则 $c \ge 0$。在 $k^2 \int h_k^2 \, d\mu$ 的双重求和中，满足 $i = j$ 的 $k$ 项至多为 $1$，所以
$$ \mu(A)^2 \le \int h_k^2 \, d\mu \le \frac1k + c = \frac1k + \mu(A)^2 - \varepsilon . $$
对 $k > \frac1\varepsilon$，这是不成立的。

现在设 $R$ 为满足 @eq:bkh-khinchin 的 $n \ge 1$ 的集合，并假设 $R$ 不是 syndetic 的。那么对每个 $L$，$R$ 之外都有一段由 $L$ 个连续正整数构成的区间。令 $n_1 = 1$。若已选定 $n_1 < \dots < n_j$，取 $M \ge 1$ 使 $M, M + 1, \dots, M + n_j$ 都在 $R$ 之外，并令 $n_{j+1} = M + n_j$。当 $i \le j$ 时，差 $n_{j+1} - n_i$ 落在这个区间内。因此，当 $i < j$ 时，没有差 $n_j - n_i$ 属于 $R$。这与第一部分矛盾。
:::

::: solution exr:bkh-return-to-zero
设$A = \{ x : S_n f(x) \ne 0 \text{ for all } n \ge 1 \}$。设$x \in X$，且设$i < j$为两个时刻，对应$T^i x \in A$和$T^j x \in A$。由@eq:bkh-cocycle得$S_j f(x) - S_i f(x) = S_{j-i} f(T^i x) \ne 0$。因此，对应时刻$i < N$的整数$S_i f(x)$以$T^i x \in A$为模的所有值均互不相同。它们位于$-m_N$与$m_N$之间，且满足$m_N = \max_{n \le N} \lvert S_n f(x) \rvert$。所以
$$ S_N 1_A(x) \le 2 m_N + 1 . $$
由@thm:bkh-birkhoff和遍历性，对几乎每个$x$都有$\frac{S_n f(x)}{n} \to 0$。对这样的$x$，也有$\frac{m_N}{N} \to 0$：给定$\varepsilon > 0$，对所有$n \ge n_0$有$\lvert S_n f(x) \rvert \le \varepsilon n$，所以$m_N \le \varepsilon N + m_{n_0}$。因此$A_N 1_A \to 0$几乎处处成立。极限是$\mu(A)$，所以$\mu(A) = 0$。

于是 $\bigcup_{k \ge 0} T^{-k}A$ 是零测集。取 $x$ 在它之外。存在 $n_1 \ge 1$ 使 $S_{n_1} f(x) = 0$。由于 $T^{n_1}x \notin A$，存在 $m \ge 1$ 使 $S_m f(T^{n_1}x) = 0$，且 $S_{n_1 + m} f(x) = S_{n_1} f(x) + S_m f(T^{n_1}x) = 0$。这样我们得到无穷多个零点。遍历性只用于 $\frac{S_n f}{n} \to 0$。
:::

::: solution exr:bkh-zero-exponent
把第一个矩阵记为 $D$，第二个记为 $J$。那么 $J^2$ 是单位矩阵，且 $D J = J D^{-1}$。若因子 $J$ 在 $M_1, \dots, M_{k-1}$ 中的个数为偶数，令 $\eta_k = 1$；若为奇数，令 $\eta_k = -1$。令 $B_k$ 为事件 $M_k = D$。对 $n$ 作归纳，
$$ M_n \cdots M_1 = J^{s_n} D^{W_n} , \qquad W_n = \sum_{k=1}^{n} \eta_k 1_{B_k} , $$
其中 $s_n$ 是因子 $J$ 的个数：新增一个因子 $D$ 会给出 $D J^{s_n} D^{W_n} = J^{s_n} D^{W_n \pm 1}$，符号为 $\eta_{n+1}$。矩阵 $J$ 保持范数，$D^w$ 的对角元为 $2^w$ 和 $2^{-w}$。所以 $\log \lVert M_n \cdots M_1 \rVert = \lvert W_n \rvert \log 2$。

我们计算 $\mathbb{E}[W_n^2]$。满足 $k = l$ 的项之和为 $\frac n2$。设 $k < l$，若 $M_i = J$ 则令 $\tau_i = -1$，若 $M_i = D$ 则令 $\tau_i = 1$。则 $\eta_l = \eta_k \tau_k \tau_{k+1} \cdots \tau_{l-1}$，且在 $B_k$ 上 $\tau_k = 1$。所以
$$ \mathbb{E}[\eta_k 1_{B_k} \eta_l 1_{B_l}] = \mathbb{E}[1_{B_k} \tau_{k+1} \cdots \tau_{l-1} 1_{B_l}] = \tfrac12 \cdot \mathbb{E}[\tau_{k+1}] \cdots \mathbb{E}[\tau_{l-1}] \cdot \tfrac12 . $$
由于$\mathbb{E}[\tau_i] = 0$，对$l = k + 1$，这是$\frac14$；对$l > k + 1$，这是$0$。所以$\mathbb{E}[W_n^2] = \frac n2 + 2 (n - 1) \frac14 = n - \frac12$。

由@eq:bkh-exponent-inf及柯西-施瓦茨不等式
$$ \lambda \le \frac1n \, \mathbb{E}\big[ \log \lVert M_n \cdots M_1 \rVert \big] = \frac{\log 2}{n} \, \mathbb{E}[\lvert W_n \rvert] \le \frac{\log 2}{\sqrt n} $$
对每个$n$都如此。所以$\lambda \le 0$。所有范数至少为$1$，所以$\lambda \ge 0$。矩阵$D$本身的指数为$\log 2$。
:::

::: solution exr:bkh-no-rate
设$c_j = 20^{-j}$。选取整数$k_1, k_2, \dots \ge 1$和时间点$N_1 < N_2 < \dots$，并令
$$ f = \sum_{j=1}^{\infty} c_j e_{k_j} . $$
该级数对每种选择都一致收敛。因此，$f$连续，且$\int f \, dm = 0$，并且$A_N f = \sum_j c_j A_N e_{k_j}$。

假设$k_i$和$N_i$是对$i < j$选定的。对$k \ne 0$，由几何级数得，对所有$x$有$\lvert A_N e_k(x) \rvert \le \frac{1}{N \lvert \sin \pi k \alpha \rvert}$。因此可选$N_j > N_{j-1}$，使得
$$ a_{N_j} \le \frac{c_j}{j} , \qquad \sum_{i < j} c_i \, \lvert A_{N_j} e_{k_i}(x) \rvert \le \frac{c_j}{10} \quad \text{for all } x . $$
由@thm:dirichlet-approximation可知，存在一个$k_j \ge 1$，使得$k_j \alpha$到最近整数的距离$\delta$满足$2 \pi N_j \delta \le \frac{1}{10}$。对于$0 \le n < N_j$，有$\lvert e_{k_j}(x + n\alpha) - e_{k_j}(x) \rvert \le 2 \pi n \delta \le \frac{1}{10}$。因此，对所有$x$都有$\lvert A_{N_j} e_{k_j}(x) \rvert \ge \frac{9}{10}$。

后面各项都很小：$\sum_{i > j} c_i = \frac{c_j}{19}$。合起来，对每个$x$和每个$j$，
$$ \lvert A_{N_j} f(x) \rvert \ge \Big( \frac{9}{10} - \frac{1}{10} - \frac{1}{19} \Big) c_j \ge \frac{c_j}{2} \ge \frac j2 \, a_{N_j} . $$
所以在每个$x$处，上极限为$\infty$。对每个$x$，对$f$的实部或虚部也有同样的结论。@thm:bkh-krengel给出一个实函数，它对几乎所有的$x$成立，并且对每个保持$m$的可逆遍历区间映射都成立。
:::

::: solution exr:bkh-wiener-wintner
*不等式。* 对$n < 0$和$n \ge N$令$u_n = 0$，并令$s = \sum_n u_n$。每个$u_n$在$\sum_m \sum_{h=0}^{H-1} u_{m-h}$中出现$H$次，且除$0 \le m \le N + H - 2$外，内层和均为$0$。由柯西-施瓦茨不等式
$$ H^2 \lvert s \rvert^2 \le (N + H) \sum_m \Big\lvert \sum_{h=0}^{H-1} u_{m-h} \Big\rvert^2 \le (N + H) \bigg( H \sum_n \lvert u_n \rvert^2 + 2 \sum_{h=1}^{H-1} (H - h) \Big\lvert \sum_n u_{n+h} \overline{u_n} \Big\rvert \bigg) , $$
因为下标之差为$h$的一对下标出现在$H - h$个内层和中。使用$\sum_n \lvert u_n \rvert^2 \le N$和$H - h \le H$，并除以$N^2 H^2$。

*波。* 设$T$为二倍映射，$k \ne 0$，且$u_n = e^{2 \pi i n \theta} e_k(T^n x)$。则$u_{n+h} \overline{u_n} = e^{2 \pi i h \theta} \, e_{k(2^h - 1)}(T^n x)$。$\sum_n u_{n+h} \overline{u_n}$的绝对值与$\theta$无关。由@thm:bkh-birkhoff，对每个$h \ge 1$，在零测集$Z_{k,h}$之外，$e_{k(2^h - 1)}$的平均值趋于$0$。对$\bigcup_h Z_{k,h}$之外的$x$，该不等式给出
$$ \limsup_{N \to \infty} \ \sup_{\theta \in \mathbb{R}} \Big\lvert \frac1N \sum_{n=0}^{N-1} e^{2 \pi i n \theta} e_k(T^n x) \Big\rvert^2 \le \frac1H \quad \text{for each } H , $$
所以，对所有$\theta$，平均值趋于$0$。对$k = 0$，$e^{2 \pi i n \theta}$的平均值在整数$\theta$处趋于$1$，而对其他$\theta$趋于$0$。因此，存在零测集$Z$，使得对所有$x \notin Z$、所有$\theta$和所有三角多项式，平均值都收敛。

*所有可积函数。* 三角多项式在$L^2(\mathbb{T})$中稠密（@thm:hilb-trig-complete），有界函数在$L^1(\mathbb{T})$中稠密。由于$\lVert \cdot \rVert_1 \le \lVert \cdot \rVert_2$，存在三角多项式$p_j$，满足$\lVert f - p_j \rVert_1 \le 4^{-j}$。由@cor:bkh-weak-bound对$\lvert f - p_j \rvert$，
$$ m \Big\{ \sup_{N \ge 1} A_N \lvert f - p_j \rvert > 2^{-j} \Big\} \le 2^{-j} . $$
由@prop:mct-borel-cantelli，几乎每个$x$只属于这些集合中的有限个。设$x \notin Z$是这样的点，并设$\theta \in \mathbb{R}$。对所有充分大的$j$和所有$N$，$e^{2 \pi i n \theta} f(T^n x)$与$e^{2 \pi i n \theta} p_j(T^n x)$的平均值之差至多为$2^{-j}$。后者在$N \to \infty$时收敛。因此前者是柯西序列，从而收敛。例外的$x$的集合不依赖于$\theta$。
:::

::: solution exr:bkh-fibonacci-run
将包的`TopExponent``averages`称为：用一个随机数生成器（种子为$(4, 16)$的PCG）生成$100$组，每组$10^5$步。设$l_1, \dots, l_{100}$为所得结果。它们的平均值为$0.12395$。$l_i$的标准差除以$\sqrt{100}$就是标准误差，即$0.000116$。所以$\lambda$应位于$0.12372$与$0.12418$之间，这正是两个标准误差的范围。

已知值$0.12398$在此范围内，位于均值上方$0.2$个标准误差处。我们不能指望这一点。两个标准误差的范围大约每二十次运行出错一次，种子$1$的@sec:bkh-computing就是出错的。还有一个误差，因为每个块都从单位矩阵开始。由@eq:bkh-exponent-inf，就算子范数而言，一个块的期望值至少为$\lambda$。经过$n$步后，@ex:bkh-fibonacci的界大约比$\lambda$高$\frac{0.7}{n}$。所以这一偏差约为$10^{-5}$。程序用最大项代替算子范数，这至多使每个块降低$\frac{\log 2}{10^5} < 10^{-5}$。与标准误差相比，这两个误差都很小。
:::

::: solution exr:bkh-lean
```lean
import Mathlib.Analysis.Subadditive

open Filter Topology

theorem fekete (a : ℕ → ℝ) (h0 : ∀ n, 0 ≤ a n)
    (h : ∀ m n, a (m + n) ≤ a m + a n) :
    ∃ l, Tendsto (fun n => a n / n) atTop (𝓝 l) := by
  have hs : Subadditive a := h
  have hb : BddBelow (Set.range fun n => a n / n) := by
    refine ⟨0, ?_⟩
    rintro _ ⟨n, rfl⟩
    exact div_nonneg (h0 n) n.cast_nonneg
  exact ⟨hs.lim, hs.tendsto_lim hb⟩
```

`Subadditive a`就是对所有$m, n$成立的不等式。Mathlib中的定理`Subadditive.tendsto_lim`要求数$\frac{a_n}{n}$有下界，这里$0$就是一个下界。该代码已用Lean 4.36.0和Mathlib进行了检验。
:::
