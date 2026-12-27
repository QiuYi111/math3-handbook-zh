---
title: 答案与解法
---

## 自我检测

::: answer chk:uqe-opening
1. 取$F(x, y) = (x + \alpha, y + x + \alpha)$和点$(0, 0)$。若$F^n(0, 0) = (n\alpha, \frac{n(n+1)}{2}\alpha)$成立，则下一个第二坐标是$\frac{n(n+1)}{2}\alpha + (n + 1)\alpha = \frac{(n+1)(n+2)}{2} \alpha$。
2. 数$\alpha = \log_{10} 2$是无理数，但$\log_{10} 10 = 1$。对于$\alpha = 1$，$(0, 0)$的轨道是一个点，且$F$保持许多测度。
3. 例如$\frac12(\delta_0 + \delta_{1/2})$和$m$。
:::

::: answer chk:uqe-measures
1. 对于$Tx = \frac x2$，我们有$T^n x \to 0$对每个$x$成立，因此$\int f \, d\mu = \int f \circ T^n \, d\mu \to f(0)$。所以$M(X, T) = \{\delta_0\}$。该恒等式保持每一测度，因此$M(X, T)$包含所有满足$p_i \ge 0$且和为$1$的权重$(p_1, p_2, p_3)$，构成一个三角形。
2. 不，它不是一个极点。设$E$是由@thm:uqe-extreme组成的集合，即$1_B$的平均值趋于$\mu(B)$的点集。它是不变集，$T^{-1}E = E$，且它具有测度$\frac12$。
3. 在$2$进制下正规的数的集合，或$\mathbb{T} \setminus \{0\}$。
:::

::: answer chk:uqe-generic
1. $0$的占比趋于$0$，因为到$N$为止，$1, 2, 4, \dots$的位置至多有$1 + \log_2 N$个。长度为$l$且包含$0$的词，其占比也是$0$。所以$x$是$\delta_{111\ldots}$的典型序列。平移序列$\sigma^n x$没有一个是$111\ldots$，因此轨道始终位于$U$中，并且$\delta_{111\ldots}(U) = 0$。在$U$中，边界是点$111\ldots$，它对应的测度为$1$。因此引理的假设不成立。
2. 关于@cor:sw-separable：空间$C(X)$有可数稠密子集。函数的一致有界性也用到了这一点。
3. 取周期$0^n 1^n$，其中先有$n$个零，再有$n$个一。对于长度为$l$的词$w$，若它是$0^l$或$1^l$，则当$l \le n$时，$[w]$的测度为$\frac{n - l + 1}{2n}$，并趋于$\frac12$。长度为$l$的其他词在一个周期中至多出现$2(l - 1)$次，其测度趋于$0$。
:::

::: answer chk:uqe-groups
1. 这个群不是阿贝尔群。由@thm:uqe-group-rotation，遍历旋转会迫使这个群是阿贝尔群。或者直接看：一个元素的幂至多有三个。
2. $\tau(2201\ldots) = 0011\ldots$，因为两个数字$2$变成$0$，并向第三位进位。点$222\ldots$被映到$000\ldots$
3. 不对。对于$k = (-2, 2)$，我们得到$k \cdot \alpha = 1$。函数$e_k(x) = e^{2\pi i(2x_2 - 2x_1)}$是连续的、不变的，且不是常数。
:::

::: answer chk:uqe-skew
1. 于是$c$是一个常向量，而$F$是环面$\mathbb{T}^d$按该向量做的旋转。该定理表明，对$m$遍历的环面旋转是唯一遍历的。这是@thm:uqe-group-rotation的一部分。
2. 在第二步中：像 $\pi_*\rho$ 位于 $M(X, T)$ 内，这个集合只有一个元素 $\nu$。
3. 是的，取$T = R_{\sqrt2}$和常数$c = \sqrt3$。由@ex:uqe-torus可知它是唯一遍历的。
:::

::: answer chk:uqe-weyl
1. $\alpha = 3! \cdot \frac{\sqrt2}{6} = \sqrt2$.
2. 是的，$\sqrt5$在$n$上的系数是无理数。证明中取$j = 1$和$s = 3$。
3. 数$n! \, e$不是任何$n$次多项式的值。
:::

::: answer chk:uqe-substitutions
1. 不对。字母$0$不会出现在$\zeta^n(1) = 1$中。出现的词是$1^l$和$01^l$。在双侧序列中，一个$0$前面会有一个字母，而这些词中没有任何一个在第一个位置之后有$0$。因此，常数序列$\dots 111 \dots$是唯一的。
2. 每一个$b$后面跟着$a$，所以是$\mu([ba]) = \mu([b]) = 1 - \frac1r = \frac{1}{r^2}$，同样地，$\mu([ab]) = \frac{1}{r^2}$。其余部分是$\mu([aa]) = \mu([a]) - \mu([ab]) = \frac1r - \frac{1}{r^2} = \frac{1}{r^3} = 0.2360\ldots$。
3. $0111$这个字不出现，因此每个$011$后面都跟着$0$。所以$\mu([0110]) = \frac16$。
:::

::: answer chk:uqe-not-unique
1. 集合$T^{-1}K$是闭合的，且$\mu(T^{-1}K) = \mu(K) = 1$，因此$K \subseteq T^{-1}K$和$T(K) \subseteq K$。最小集合$Y$由@prop:uqe-set携带不变测度，且该测度为$\mu$。所以$\mu(Y) = 1$和$K \subseteq Y$。由于$Y$是最小的，且$K$是非空的、闭合且不变的，故$K = Y$。
2. $A_1 = 0001$拥有$\frac14$，$B_1 = 0111$拥有$\frac34$。$A_2$中的份额是$\frac14(3 \cdot \frac14 + \frac34) = \frac38$，在$B_2$中的份额是$\frac14(\frac14 + 3 \cdot \frac34) = \frac58$。
3. $g$的图形是一个闭集，具有$F(x, g(x)) = (x + \alpha, g(x + \alpha))$。因此它是不变的、非空且不是整个环面的。
:::

::: answer chk:uqe-computing
1. 由$ab$可得$\zeta(ab) = aba$，其中前两个位置是单词$ab, ba$，因此第一张表中包含$ab$和$ba$各一次。由$ba$可得$\zeta(ba) = aab$，其中第一个位置是单词$aa$，因此第二张表中包含$ab$、$ba$和$aa$各一次。这些均为长度为$2$的单词。
2. 有$6$个词，每个词有一行$2$个词，共$10$次重复。这些词最多为$120$个，对应$1024$个$\zeta^{10}(0)$符号。
3. 轨道是$F$在有理数$\alpha'$下的精确轨道，且满足$\lvert \alpha' - \alpha \rvert < 2^{-64}$。其上的点数量为$n \le 10^6$，与真实值的距离小于$10^{-7}$。周期只在远更大的时间才显现。
:::

## 解法

::: solution exr:uqe-permutation
一个测度由权重 $p_x \ge 0$ 组成，且权重之和为 $1$。它在每种情形下不变当且仅当 $p_{Tx} = p_x$ 对每个 $x$ 成立，即当 $p$ 在 $T$ 的每个环上为常数。设 $C_1, \dots, C_r$ 为这些环，$\nu_i$ 是在每个点 $C_i$ 上赋予质量 $\frac{1}{\lvert C_i \rvert}$ 的测度。则 $M(X, T)$ 是所有满足 $\sum s_i \nu_i$ 且 $s_i \ge 0$ 和 $\sum s_i = 1$ 的测度的集合。数值 $s_i = \mu(C_i)$ 由 $\mu$ 决定，因此这是一个具有 $r$ 个顶点的单纯形，即顶点为 $\nu_i$。这些是遍历测度。测度 $T$ 恰好是唯一遍历的当且仅当它只有一个环。
:::

::: solution exr:uqe-three-ergodic
例如 $\delta_0$、$\frac12(\delta_{1/3} + \delta_{2/3})$ 和 $m$。前两个各自位于一个循环上，因此不变集要么包含该循环，要么完全错过它，它们是遍历的。关于 $m$，参见 @prop:mps-doubling。根据 @thm:uqe-extreme，其中任意两个彼此奇异。直接地：集合 $\{0\}$、$\{\frac13, \frac23\}$ 以及圆上的其余部分互不相交，且每个测度在其中一个集合上具有质量 $1$。
:::

::: solution exr:uqe-fibonacci-word
$\zeta^5(a) = abaababaabaab$，较长的单词都以它开头。前十个字母是$abaababaab$。其中六个是$a$，因此占比为$0.6$。极限是$\frac1r = 0.6180\ldots$
:::

::: solution exr:uqe-torus-rotation
不对。对于$k = (2, -1)$我们有$k \cdot \alpha = 2\sqrt2 - 2\sqrt2 = 0$。函数$e_k(x) = e^{2\pi i (2x_1 - x_2)}$是连续的、不变的且非常数。由@ex:uqe-torus可知，对于$m$旋转不是遍历的，也不是唯一遍历的。每条轨道都停留在闭曲线$2x_1 - x_2 = \text{const}$上。
:::

::: solution exr:uqe-constant-limit
设$T$是唯一遍历的。由@thm:erg-unique-uniform可知，平均值收敛，甚至一致收敛到$c(f) = J(f)$。

反之，对每个$x$令$A_N f(x) \to c(f)$。令$\mu \in M(X, T)$。则对每个$N$有$\int A_N f \, d\mu = \int f \, d\mu$，并且$\lvert A_N f \rvert \le \lVert f \rVert_\infty$。由控制收敛定理，$\int f \, d\mu = c(f)$。于是所有$f \in C(X)$的积分都已确定，而$\mu$是$M(X, T)$中唯一的元素，后者由@prop:uqe-set可知非空。由第一部分，收敛是一致的。因此，如果所有连续函数的平均在每一点都收敛到常数，那么它们一致收敛。
:::

::: solution exr:uqe-no-limit
若$x_n = 1$，当且仅当$4^j \le n + 1 < 2 \cdot 4^j$对某个$j \ge 0$成立，否则为$x_n = 0$。函数$f = 1_{[1]}$在$\Sigma_2$上连续。由@ex:bkh-blocks可知，其在$x$处的平均值沿$N = 4^{j+1} - 1$趋于$\frac13$，沿$N = 2 \cdot 4^j - 1$趋于$\frac23$。因此$x$对几乎无测度而言是典型的。

在前$N$个符号中，$0$与$1$之间的变化次数最多为$2 + 2\log_4 N$。因此，一个非常数词的份额趋于$0$，且词$1^l$沿每一子列的份额极限与$1$相同。故这两个极限均为$\frac23 \delta_{000\ldots} + \frac13 \delta_{111\ldots}$和$\frac13 \delta_{000\ldots} + \frac23 \delta_{111\ldots}$。
:::

::: solution exr:uqe-odometer-mixing
里程表是最小的由@prop:uqe-odometer决定。设$f(x) = (-1)^{x_0}$。映射$\tau$始终改变第一位数字，因此$f \circ \tau = -f$。这个$f$是特征值为$-1$的特征函数，并且几乎处处不等于常数，因为两个圆柱$[0]$和$[1]$的测度均为$\frac12$。由@thm:wmx-eigenfunctions可知，$\tau$不是弱混乱的。

对于$e^{2\pi i/8}$取$f(x) = e^{2\pi i r_3(x) / 8}$与$r_3(x) = x_0 + 2x_1 + 4x_2$。它是有定义的，因为$r_3(x)$是模$8$的数，且$r_3(\tau(x)) = r_3(x) + 1$是模$8$的数。
:::

::: solution exr:uqe-powers-of-three
数字$3$不是$10$的幂。根据@cor:uqe-leading-digits，数字$1$的极限频数是$\log_{10} 2 = 0.3010\ldots$。对于$1000$个数字，该法则给出$301.0, 176.1, 124.9, 96.9, 79.2, 66.9, 58.0, 51.2, 45.8$。经四舍五入到一位小数，差异为$8.0, -3.1, 7.1, -8.9, -8.2, 7.1, 6.0, -0.2, -7.8$。其中最大的差异属于数字$4$。
:::

::: solution exr:uqe-thue-morse-matrix
1. 每个字母在$\zeta(0) = 01$中出现一次，在$\zeta(1) = 10$中也出现一次。因此，$Q$的四个项都是$1$。特征值是$2$和$0$，对应的佩龙向量其分量和为$1$，是$(\frac12, \frac12)$。两个字母的频率都是$\frac12$。
2. 我们取$\zeta(w)$中第$0$和第$1$处的词：
$$ 001 \to 010, 101 \qquad 010 \to 011, 110 \qquad 011 \to 011, 110 $$
$$ 100 \to 100, 001 \qquad 101 \to 100, 001 \qquad 110 \to 101, 010 . $$
每个六字词恰好在右边出现两次。因此，$Q_3$的每一行的和为$2$，且所有分量为$\frac16$的向量满足$Q_3 p = 2p$。该向量为正且其和为$1$，故它是Perron向量，由@thm:uqe-substitution的证明可知，其分量即为频率。
:::

::: solution exr:uqe-uncountable
对于$0 < p < 1$，设$\beta_p$是定义在$\Sigma_2$上的测度，使得各位数字相互独立，且每位数字出现的概率为$p$（对$1$）。平移在$\beta_p$上是遍历的（@prop:mps-bernoulli-ergodic）。设$\pi(x) = \sum_{i \ge 0} x_i 2^{-i-1} \bmod 1$。此映射$\Sigma_2 \to \mathbb{T}$是连续的，并且满足$\pi \sigma = T \pi$，对于二倍映射$T$。设$\mu_p = \pi_* \beta_p$。

映射 $T$ 保持 $\mu_p$，因为 $\mu_p(T^{-1}A) = \beta_p(\sigma^{-1}\pi^{-1}A) = \beta_p(\pi^{-1}A) = \mu_p(A)$。如果 $T^{-1}A = A$，则 $\sigma^{-1}(\pi^{-1}A) = \pi^{-1}A$，因此 $\mu_p(A) = \beta_p(\pi^{-1}A)$ 是 $0$ 或 $1$。所以 $\mu_p$ 是遍历的。集合 $\pi^{-1}[\frac12, 1)$ 在至多两个点上等于 $[1]$，且这些点的测度为 $0$ 对于 $\beta_p$。因此 $\mu_p([\frac12, 1)) = p$，不同的 $p$ 给出不同的测度。这样的测度有不可数多个。
:::

::: solution exr:uqe-circle-homeo
1. 设 $\mu(\{x\}) = s > 0$。由于 $f$是一对一映射且保持 $\mu$，每个点 $f^n(x)$都有质量 $s$。总质量为 $1$，因此 $x$的轨道是有限的，且 $f$存在周期点。由 @thm:rotn-rational可知其旋转数为有理数，矛盾。
2. 函数$x \mapsto \mu([0, x))$在$[0, 1)$上连续，因为点的测度为$0$。当$x \to 1$趋近于无穷时，它趋于$1$，所以$h$在圆上连续。由于$f$保持方向，它将弧$[0, x)$映射到弧$[f(0), f(x))$，该弧具有相同的测度。因此$h(f(x)) - h(f(0)) = \mu([f(0), f(x))) = h(x)$模$1$。故$h \circ f = R_\beta \circ h$与$\beta = h(f(0))$。我们证明了$\beta = \rho$。设$\tilde f$是$f$到$\mathbb{R}$的一个提升，$\tilde h$是$h$的提升，且满足$\tilde h(0) = 0$。它随$\tilde h(x + 1) = \tilde h(x) + 1$非减，因此$\lvert \tilde h(x) - x \rvert \le 1$。存在一个数$\tilde\beta$，使得对每个$x$，有$\tilde h(\tilde f(x)) = \tilde h(x) + \tilde\beta$，且$\tilde\beta \equiv \beta$模$1$。所以$\tilde f^n(0) = n\tilde\beta$的误差至多为$1$，且$\frac1n \tilde f^n(0) \to \tilde\beta$。此极限模$1$即为旋转数。
3. 如果$h$是同胚，则$f = h^{-1} R_\rho h$。$R_\rho$的轨道是稠密的，因此$f$的轨道也是稠密的，且$f$是最小的。如果$h$不是同胚，则它不是单射的，因为其在紧空间上是连续且满射的。由于$\tilde h$是非减函数，它在某个开弧$I$上为常数，且$\mu(I) = 0$。令$K$为包含$\mu(K) = 1$的最小闭集。它不与$I$相交。由于$\mu(f^{-1}K) = 1$，有$K \subseteq f^{-1}K$，所以$f(K) \subseteq K$。因此$f$不是最小的。
:::

::: solution exr:uqe-linear-term
若$\alpha$为有理数，则$n^2\alpha$对模$1$取有限个值，且不均匀分布。因此$\alpha$为无理数。由@ex:uqe-squares-again可知映射$F(x, y) = (x + \alpha, y + 2x + \alpha)$是唯一遍历的。依归纳法得$F^n(x, y) = (x + n\alpha, y + 2nx + n^2\alpha)$。我们从$(\frac\beta2, 0)$出发，得到第二个坐标$n^2\alpha + n\beta$。设$f(x, y) = e^{2\pi i l y}$满足$l \ne 0$。则
$$ \frac1N \sum_{n < N} e^{2\pi i l(n^2\alpha + n\beta)} = A_N f(\tfrac\beta2, 0) . $$
由@thm:erg-unique-uniform$A_N f \to \int f \, dm = 0$在环面上一致成立。因此，对$\beta$的上确界趋于$0$。根据韦伊准则（@thm:erg-weyl），对每个$\beta$，$n^2\alpha + n\beta$关于$1$等分布。
:::

::: solution exr:uqe-word-count
由@thm:uqe-substitution证明的第一步可知，对充分大的$i$和两个字母$a$，语言中每个长度为$l$的词都出现在$\zeta^i(a)$中。

1. 选择$n \ge 0$与$2^n \ge l$和$2^n < 2l$。一个$u$长度为$l$的词出现在$\zeta^i(a) = \zeta^n(\zeta^{i-n}(a))$是一行长度为$2^n$的块。该语言的每个词都可以在该语言中向右延续，因此我们可以假设$u$不是从最后一个块开始的。所以$u$从第一个块开始。至多有$\zeta^n(bc)$对应该语言的一个词$bc$，并且$4$个词$bc$和$2^n$个位置。因此$P(l) \le 4 \cdot 2^n < 8l$.
2. 设$l \ge 4$。在语言中，长度为$l$的词$u$出现在某个$\zeta(z)$中，且满足$z$，它起始于偶数位或奇数位。假设两者皆可。若它起始于偶数位，则$u_0 \ne u_1$且$u_2 \ne u_3$。若它起始于奇数位，则$u_1 \ne u_2$。所以$u$以$0101$或$1010$开头。这些词若从奇数位开始，就来自$\zeta(111)$或$\zeta(000)$，但$111$和$000$不属于该语言。所以每个$u$的起始位置只有一种奇偶性。
设$l = 2j$。以偶数位开头的词是满足$\lvert z \rvert = j$的$\zeta(z)$，共有$P(j)$个。以奇数位开头的词是满足$\lvert z \rvert = j + 1$的$\zeta(z)$去掉首尾符号。词$u$决定了$z$，因为一个块中的一个符号就决定了这个块。因此共有$P(j + 1)$个。设$l = 2j + 1$。以偶数位开头的词是满足$\lvert z \rvert = j + 1$的$\zeta(z)$去掉末尾符号，以奇数位开头的词是$\zeta(z)$去掉首符号。两者都是$P(j + 1)$个词。
3. $P(1) = 2$，且长度为$2$的四个词都出现在$01101001$中，所以$P(2) = 4$。词$000$和$111$不出现，其余六个词都出现，所以$P(3) = 6$。由第2部分可知，$P(4) = 4 + 6 = 10$，$P(5) = 2 \cdot 6 = 12$，$P(6) = 6 + 10 = 16$，$P(7) = 2 \cdot 10 = 20$，$P(8) = 10 + 12 = 22$。
:::

::: solution exr:uqe-skew-k
设$f \in L^2(m)$，满足$f \circ F = f$，其傅里叶系数为$c_{(a, b)}$。由于$e_{(a, b)} \circ F = e^{2\pi i a \alpha} e_{(a + kb, \, b)}$，得到$c_{(a + kb, b)} = e^{2\pi i a \alpha} c_{(a, b)}$。若$b \ne 0$，则满足$j \ge 0$的向量$(a + jkb, b)$互不相同，且它们的系数模相等。平方和有限，故$c_{(a, b)} = 0$。若$b = 0$且$a \ne 0$，则由$c_{(a, 0)} = e^{2\pi i a \alpha} c_{(a, 0)}$得$c_{(a, 0)} = 0$，因为$\alpha$是无理数。因此$f$是常数，且$m$是遍历的。旋转$R_\alpha$是唯一遍历的，所以由@thm:uqe-furstenberg知$F$是唯一遍历的，且$m$是它唯一的不变测度。
:::

::: solution exr:uqe-minimal-torus
设$\delta_i = 100^{-i}$。帐篷函数$g_i$的斜率为$\pm s_i$，满足$s_i = \frac{2q_i}{\delta_i}$，且在测度至多为$\delta_i$的集合上，$g_i \ne 0$不成立。由于$q_i$整除$q_{i+1}$，数$q_i \sum_{j \le i} \frac{1}{q_j}$是整数。余项$\alpha_i = \sum_{j > i} \frac{1}{q_j}$满足$0 < \alpha_i < \frac{2}{q_{i+1}}$。数$\alpha$是无理数：若$b\alpha$是整数且$b \ge 1$，则对每个$i$，$b q_i \alpha_i$都是整数，但它严格介于$0$和$2b \cdot 1000^{-i-1}$之间。

1. 我们有$\sum_i \delta_i < \infty$，所以几乎每一个$x$都有$g_i(x) \ne 0$在有限个$i$上成立（@prop:mct-borel-cantelli）。因此$G$几乎处处是有限的。函数$g_i$具有周期$\frac{1}{q_i}$，所以$g_i(x + \alpha) = g_i(x + \alpha_i)$，和
$$ \lVert g_i \circ R_\alpha - g_i \rVert_\infty \le s_i \alpha_i \le \frac{2 q_i}{\delta_i} \cdot \frac{2}{q_{i+1}} = \frac{4 \cdot 100^i}{1000^{i+1}} \le 10^{-i} . $$
所以该级数一致收敛到连续函数$c$，且$c(x) = G(x + \alpha) - G(x)$几乎处处成立。我们把$c$看作模$1$的函数。
2. 函数$y - G(x) \bmod 1$在环面上几乎处处有定义，并且几乎处处在$F$下不变。通过先对$y$积分可知，它取值落在$[0, \frac12)$中的集合测度为$\frac12$。所以$F$对$m$不是遍历的（@thm:mps-ergodic-forms）。若$F$是唯一遍历的，它唯一的测度就是$m$，而由@thm:uqe-extreme可知它应该遍历。所以$F$不是唯一遍历的。
3. 设$Y \ne \mathbb{T}^2$是$F$的极小集，由@prop:erg-minimal-exists知它存在。它在第一个坐标上的投影是闭集，且在$R_\alpha$下不变，所以就是$\mathbb{T}$。设$V_t(x, y) = (x, y + t)$和$H = \{ t : V_t Y = Y \}$。这是$\mathbb{T}$的闭子群。由于$V_t$与$F$可交换，集合$V_t Y$也是极小的，所以它等于$Y$或与$Y$不交。若$(x, y), (x, y') \in Y$，则$V_{y' - y}Y$与$Y$相交，所以$y' - y \in H$。因此$Y \cap (\{x\} \times \mathbb{T}) = \{x\} \times (y + H)$。若$H = \mathbb{T}$，则$Y = \mathbb{T}^2$，而这已被排除。所以$H$是有限群，设它含$l$个元素，即$H = \{0, \frac1l, \dots, \frac{l-1}{l}\}$。于是对$(x, y) \in Y$，$h(x) = l y$有定义。它的图像是紧集$Y$在映射$(x, y) \mapsto (x, ly)$下的像，所以是闭集，且$h$连续。由$F(Y) \subseteq Y$得$h(x + \alpha) = h(x) + l \, c(x)$。所以$h - lG \bmod 1$几乎处处在$R_\alpha$下不变，由@thm:mps-rotation知它几乎处处为常数。我们从$h$中减去这个常数。
4. 设$\lVert t \rVert_{\mathbb{Z}}$表示$t$到最近整数的距离。固定$i$，写$G = G_1 + g_i + G_2$，其中$G_1 = \sum_{j < i} g_j$，$G_2 = \sum_{j > i} g_j$。使$G_2 \ne 0$成立的集合$E$的测度至多为$\sum_{j > i} \delta_j = \frac{\delta_i}{99}$。圆是$q_i$段弧的并集，每段弧长为$\frac{1}{q_i}$，即$g_i$的周期。所以其中有一段，记为$J$，满足$m(E \cap J) \le \frac{\delta_i}{99 q_i}$。
在$J$中，设$P$为满足$\lVert l g_i(x) - \frac12 \rVert_{\mathbb{Z}} \le \frac18$的集合。在帐篷的每一边，$l g_i$从$0$线性地延伸到$l$或返回，因此$P$是帐篷的四分之一，且$m(P) = \frac{\delta_i}{4q_i}$。设$Z$为满足$g_i = 0$的集合，因此$m(Z) = \frac{1 - \delta_i}{q_i}$。两者均大于$m(E \cap J)$。所以存在$x \in P \setminus E$和$x' \in Z \setminus E$，使得$h(x) = l G(x)$与$h(x') = l G(x')$关于$1$同余。然后
$$ \lVert h(x) - h(x') \rVert_{\mathbb{Z}} \ge \lVert l g_i(x) \rVert_{\mathbb{Z}} - l \, \lvert G_1(x) - G_1(x') \rvert \ge \frac38 - \frac{l}{q_i} \sum_{j < i} s_j . $$
对于$j < i$我们有$s_j \le s_{i-1} = 2q_{i-1} 100^{i-1}$，因此最后一个和除以$q_i$至多为$(i - 1) \cdot 2 \cdot 100^{i-1} \cdot 1000^{-i}$，且它趋近于$0$。所以当$i$足够大时，存在点$x, x'$，其距离至多为$\frac{1}{q_i}$，且满足$\lVert h(x) - h(x') \rVert_{\mathbb{Z}} \ge \frac14$。但$h$是一致连续的，矛盾。所以$F$是最小的。
:::

::: solution exr:uqe-minimal-subshift
设$\ell_i$为$A_i$与$B_i$的公共长度，则$\ell_{i+1} = (n_i + 1)\ell_i$。当$j \ge i$时，词$A_j$和$B_j$都是块序列，每块等于$A_i$或$B_i$。该语言是出现在某个$A_i$或$B_i$中的词的集合。

*集合$X$。* 它是闭集且$\sigma(X) = X$。词$A_i, B_i$中的每一个都在$A_{i+2}$中出现在内部位置。因为$n_{i+1} \ge 2$，所以$A_{i+2}$以$A_{i+1}A_{i+1}$开头；又因为$A_{i+1}$包含$A_i$和$B_i$。第一个$A_{i+1}$以$B_i$结尾，第二个以$A_i$开头，所以这两个词出现时左右都有符号。反复应用与紧致性表明，语言中的每个词都出现在$X$中的某一点处，且可把它放在位置$0$。

*最简*。语言中的一个词$u$出现在$A_i$或$B_i$中，对某个$i$而言，因此它同时出现在$A_{i+1}$和$B_{i+1}$中。语言中的一个词$z$具有$\lvert z \rvert \ge 2\ell_{i+1}$，则它包含在某个词$A_j$或$B_j$中，该词具有$j \ge i + 1$，因为长度逐渐增长，每个$A_{j'}$和$B_{j'}$都出现在后续的词中。这是一个块序列$A_{i+1}, B_{i+1}$。所以$z$包含一个完整的块，因而$u$成立。如同@thm:uqe-substitution的证明一样，每个非空闭合$Y \subseteq X$具有$\sigma(Y) \subseteq Y$都是$X$。

*两份份额。* 设$a_i$和$b_i$分别是符号$1$在$A_i$和$B_i$中的份额。则$a_0 = 0$，$b_0 = 1$，并且
$$ a_{i+1} = \frac{n_i a_i + b_i}{n_i + 1} , \qquad b_{i+1} = \frac{a_i + n_i b_i}{n_i + 1} , \qquad b_{i+1} - a_{i+1} = \Big( 1 - \frac{2}{n_i + 1} \Big) (b_i - a_i) . $$
对于数 $t_i \in [0, 1]$，我们通过归纳法得到 $\prod (1 - t_i) \ge 1 - \sum t_i$。因此 $b_i - a_i \ge 1 - \sum_j \frac{2}{n_j + 1} \ge 1 - \sum_{j \ge 0} 2^{-j-2} = \frac12$ 对每个 $i$ 成立。

*不是唯一遍历的。* 设$x, x' \in X$在位置$0, \dots, \ell_i - 1$处有词$A_i$和$B_i$。连续函数$1_{[1]}$在$N = \ell_i$处的平均在$x$处为$a_i$，在$x'$处为$b_i$。对每个$i$，两者相差至少$\frac12$。所以这些平均值不能一致收敛到常数。由@thm:erg-unique-uniform知，$\sigma$在$X$上不是唯一遍历的；由@cor:uqe-one-ergodic知它至少有两个遍历测度。
:::

::: solution exr:uqe-discrepancies
对于$n^2\alpha$，在64位整数中 skew product 的轨道已足够。对于$n^3$，当出现$n \le 10^6$的误差为$2^{-64}$时，在$\alpha$中将变为$10^{18} \cdot 2^{-64} \approx 0.05$。因此，我们将$\alpha \bmod 1$存储为$2^{-128}$的整数倍，并乘以整数$n^3 < 2^{63}$，再对$2^{128}$取模。此时误差将小于$10^{-20}$。

| $N$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ | 斜率 |
| --- | --- | --- | --- | --- | --- | --- |
| $n^2\sqrt2$ | $0.0748$ | $0.0195$ | $0.0064$ | $0.0029$ | $0.0006$ | $-0.50$ |
| $n^2\pi$ | $0.0848$ | $0.0570$ | $0.0100$ | $0.0024$ | $0.0006$ | $-0.57$ |
| $n^3\sqrt2$ | $0.0770$ | $0.0383$ | $0.0076$ | $0.0053$ | $0.0025$ | $-0.38$ |

斜率是通过这五个点的最小二乘直线的斜率。随机点的斜率接近$-\frac12$。由于只有五个$N$值，斜率并不确定，因此该表不能说明三组序列的行为不同。
:::

::: solution exr:uqe-lean
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving
import Mathlib.MeasureTheory.Measure.Typeclasses.Probability

open MeasureTheory
open scoped ENNReal

variable {X : Type*} [MeasurableSpace X]

theorem mix_invariant {T : X → X} {μ ν : Measure X}
    (hμ : MeasurePreserving T μ μ) (hν : MeasurePreserving T ν ν)
    (a b : ℝ≥0∞) :
    MeasurePreserving T (a • μ + b • ν) (a • μ + b • ν) := by
  refine ⟨hμ.measurable, ?_⟩
  rw [Measure.map_add _ _ hμ.measurable, Measure.map_smul,
    Measure.map_smul, hμ.map_eq, hν.map_eq]
  all_goals exact hμ.measurable.aemeasurable

theorem mix_probability {μ ν : Measure X} [IsProbabilityMeasure μ]
    [IsProbabilityMeasure ν] {a b : ℝ≥0∞} (h : a + b = 1) :
    IsProbabilityMeasure (a • μ + b • ν) :=
  ⟨by simp [h]⟩
```

第一个定理对$a$和$b$无需任何条件，第二个定理仅需$a + b = 1$。在Mathlib中，`MeasurePreserving T μ μ`说明$T$是可测的，并且$\mu$的像测度是$\mu$。该代码经Lean 4.36.0和Mathlib验证。
:::
