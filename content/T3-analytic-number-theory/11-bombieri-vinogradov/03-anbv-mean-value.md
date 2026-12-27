---
title: 平均值
---

对于一个导体很大的特征，我们无法很好地估计 $\psi(y, \chi)$。对所有本原特征求平均，则是另一回事。

## 我们能期望得到什么？

设 $x = 10^6$。下表对 $\frac{r}{\varphi(r)} |\psi(x, \chi)|$ 在模 $r$ 的本原特征上求和，其中 $1 < r \le Q$。第二列只对权重 $\frac{r}{\varphi(r)}$ 求和，因此商是 $|\psi(x, \chi)|$ 的平均值。

| $Q$ | 权重之和 | 加上 $\lvert \psi(x, \chi) \rvert$ 的和 | 商 |
| --- | --- | --- | --- |
| 10 | 23.08 | 10078 | 437 |
| 30 | 217.24 | 170347 | 784 |
| 100 | 2389.24 | 2752864 | 1152 |
| 1000 | 239744.60 | 430173017 | 1794 |

平均值保持在 $\sqrt x = 1000$ 附近并缓慢增长，而每个 $|\psi(x, \chi)|$ 的平凡上界约为 $10^6$。因此我们期望总和约为 $\sqrt x \, Q^2$。定理中包含这一项，另外两项来自所用方法。

::: theorem thm:anbv-vaughan-mean (素数上的和式的平均值)
存在一个绝对常数，使得对所有实数 $x \ge 2$ 和所有整数 $Q \ge 1$
$$ \sum_{r \le Q} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x} |\psi(y, \chi)| = O\Big( \big( x + x^{5/6} Q + x^{1/2} Q^2 \big) \log^4 x \Big) . $$ {#eq:anbv-vaughan-mean}
这个常数可以计算出来。
:::

@fig:anbv-mean-terms 比较这三项。最大的一项在 $Q = x^{1/6}$ 和 $Q = x^{1/3}$ 处发生变化。

::: figure fig:anbv-mean-terms {fig=t3-anbv-mean-terms width=0.85}
定理中的三项，对 $x = 10^6$ 关于 $Q$ 作图，两坐标轴均为对数刻度，不包含因子 $\log^4 x$。实线：$x$。虚线：$x^{5/6} Q$。点线：$x^{1/2} Q^2$。这些点是上表中各项之和再加上 $r = 1$ 时的 $\psi(x)$ 项所得。
:::

证明沿用 @thm:anex-vinogradov 的模式。那里我们有一个加性特征 $e(n\alpha)$，$\frac aq$ 的分母 $q$ 带来了节省。这里节省来自特征的个数。

::: proof
设 $S(x, Q)$ 为左边，$L = \log 4x$，于是 $L = O(\log x)$。以下所有常数都是绝对的。我们对 $1 \le t \le 2x$ 使用三个界：
$$ \sum_{n \le t} \Lambda(n) \le 4t , \qquad \sum_{n \le t} \Lambda(n)^2 \le 4tL , \qquad \sum_{k \le t} \tau(k)^2 \le t (1 + \log t)^3 \le 8 t L^3 . $$ {#eq:anbv-three-bounds}
第一个是 @thm:cheb-bounds，第二个由它推出，因为 $\Lambda(n) \le L$。对于第三个，设 $\tau_4(k)$ 为把 $k$ 写成四个有序因子之积的方法数。那么在素数幂处 $\tau^2 \le \tau_4$，因而处处成立，且 $\sum_{k \le t} \tau_4(k) \le \sum_{a, b, c \le t} \frac{t}{abc}$。

*第一步：大的 $Q$。* 设 $Q > \sqrt x$。在 @thm:anls-bilinear 中取 $M = 1$，$a_1 = 1$，$N = \lfloor x \rfloor$ 和 $b_n = \Lambda(n)$。于是 $A = 1$，$B^2 \le 4xL$，所以 $S(x, Q) = O\big( \sqrt{1 + Q^2} \, \sqrt{x + Q^2} \, \sqrt{xL} \, L \big) = O\big( x^{1/2} Q^2 L^{3/2} \big)$。从现在起设 $Q \le \sqrt x$。含 $r = 1$ 的那一项是 $\max_{y \le x} \psi(y) \le 4x$，我们取 $1 < r \le Q$。

*第二步：四个和。* 设 $U$ 是满足 $1 \le U \le \sqrt x$ 的整数。我们在第 7 步中选取它。将带 $V = U$ 的 @thm:anex-vaughan 乘以 $\chi(n)$，再对 $n \le y$ 求和，得到 $\psi(y, \chi) = T_1 + T_2 - T_3 + T_4$，其中
$$ \begin{aligned} T_1 &= \sum_{n \le \min(U, y)} \Lambda(n) \chi(n) , & T_2 &= \sum_{d \le U} \mu(d) \chi(d) \sum_{m \le y/d} \chi(m) \log m , \\ T_3 &= \sum_{k \le U^2} c_k \, \chi(k) \sum_{h \le y/k} \chi(h) , & T_4 &= \sum_{\substack{mk \le y \\ m > U, \, k > U}} \Lambda(m) b_k \, \chi(mk) . \end{aligned} $$ {#eq:anbv-four-sums}
这里 $c_k = \sum \Lambda(m) \mu(d)$ 对满足 $md = k$、$m \le U$ 和 $d \le U$ 的对求和，$b_k = \sum \mu(d)$ 对满足 $d > U$ 的 $d \mid k$ 求和。于是 $|c_k| \le \sum_{m \mid k} \Lambda(m) = \log k$，$|b_k| \le \tau(k)$。

一个模 $r$ 的本原特征权重为 $\frac{r}{\varphi(r)}$，这样的特征至多有 $\varphi(r)$ 个。所以所有特征的权重总和至多为 $\sum_{r \le Q} r \le Q^2$。

*第三步：短和。* $|T_1| \le 4U$，所有这些项加起来至多为 $4UQ^2$。

*第四步：带对数的第一个和。* 对模 $r > 1$ 的本原特征 $\chi$，$\chi(m)$ 在 $m \le t$ 上的和的绝对值至多为 $\sqrt r \log r$（@thm:anch-polya-vinogradov）。对递增因子 $\log m$ 作部分求和，至多损失一个因子 $2 \log x$，所以 $|T_2| \le 2 U \sqrt r \, \log r \, \log x$。所有这些项加起来至多为 $2 U Q^{5/2} L^2$。

*第五步：带 $c_k$ 的和。* 对 $k \le U$，我们使用 Pólya 和 Vinogradov 的同一个界。这些 $k$ 对每个 $\chi$ 至多给出 $U L \sqrt r \log r$，总共至多给出 $U Q^{5/2} L^2$。如果对所有 $k \le U^2$ 都这样做，就会损失。所以把 $U < k \le U^2$ 切成块 $K < k \le 2K$，其中 $K = 2^i U < U^2$。一个块是以 $k \le 2K$、$h \le \frac xK$ 和 $kh \le y$ 为范围的双线性型。其系数 $c_k$ 和 1 的平方和分别至多为 $A^2 \le 2K L^2$ 和 $B^2 \le \frac xK$。由 @thm:anls-bilinear，一个块在所有特征上求和的总代价为
$$ O\Big( \sqrt{K + Q^2} \, \sqrt{\frac xK + Q^2} \, \sqrt x \, L \cdot L \Big) = O\Big( \sqrt x \, L^2 \Big( \sqrt x + Q \sqrt K + Q \sqrt{\frac xK} + Q^2 \Big) \Big) . $$
这里我们用到了 $\sqrt{u + v} \le \sqrt u + \sqrt v$。共有 $O(L)$ 个块。幂次 $\sqrt K$ 和 $\frac{1}{\sqrt K}$ 构成几何级数，它们的和分别为 $O(U)$ 和 $O(U^{-1/2})$。所以 $T_3$ 的总代价为
$$ O\big( U Q^{5/2} L^2 + x L^3 + x^{1/2} Q U L^2 + x Q U^{-1/2} L^2 + x^{1/2} Q^2 L^3 \big) . $$

*第六步：带两个未知因子的和。* 在 $T_4$ 中我们有 $U < m < \frac xU$。我们把它切成块 $M < m \le 2M$，其中 $M = 2^i U < \frac xU$。在一个块中 $k \le \frac xM$。由 @eq:anbv-three-bounds，$A^2 \le \sum_{m \le 2M} \Lambda(m)^2 = O(ML)$ 和 $B^2 \le \sum_{k \le x/M} \tau(k)^2 = O\big( \frac xM L^3 \big)$。所以 $AB = O(\sqrt x \, L^2)$，再由 @thm:anls-bilinear，一个块的代价为 $O\big( \sqrt x \, L^3 \big( \sqrt x + Q \sqrt M + Q \sqrt{x/M} + Q^2 \big) \big)$。现在 $\sqrt M$ 和 $\sqrt{x/M}$ 都至多为 $\sqrt{x/U}$，它们又构成几何级数。总共 $T_4$ 的代价为
$$ O\big( x L^4 + x Q U^{-1/2} L^3 + x^{1/2} Q^2 L^4 \big) . $$
指数 4 就是从这里来的：一个因子 $L^2$ 来自 $AB$，一个因子 $L$ 来自大筛法中的最大值，还有一个因子 $L$ 来自块的个数。

*第七步：选取 $U$。* 各步骤合起来给出
$$ S(x, Q) = O\Big( \big( x + x^{1/2} Q^2 + U Q^{5/2} + x^{1/2} Q U + x Q U^{-1/2} \big) L^4 \Big) . $$ {#eq:anbv-before-choice}

对 $Q \le x^{1/3}$，取 $U = \lfloor x^{1/3} \rfloor$。于是 $x^{1/2} Q U \le x^{5/6} Q$；又因 $U \ge \frac12 x^{1/3}$，有 $x Q U^{-1/2} \le \sqrt2 \, x^{5/6} Q$。此外 $U Q^{5/2} \le x^{1/3} Q^{3/2} \cdot Q \le x^{5/6} Q$。

对 $x^{1/3} < Q \le x^{1/2}$，取 $U = \lfloor x^{2/3} Q^{-1} \rfloor$。于是 $x^{1/6} \le x^{2/3} Q^{-1} < x^{1/3}$，所以 $U \ge 1$。我们与 $x^{1/2} Q^2 > x^{7/6}$ 比较。首先，$x^{1/2} Q U \le x^{7/6}$。其次，$x Q U^{-1/2} \le \sqrt2 \, x^{2/3} Q^{3/2}$；因为 $Q > x^{1/3}$，它小于 $\sqrt2 \, x^{1/2} Q^2$。最后一项是 $U Q^{5/2} \le x^{2/3} Q^{3/2}$，同样小于 $x^{1/2} Q^2$。

在两种情形下，每一项至多是定理三项之一的常数倍。
:::

$x^{5/6} Q$ 项是两种代价的平衡。增大 $U$ 使 $T_4$ 变便宜，但使 $T_3$ 变贵：取 $U = x^{1/3}$ 时，两者都是 $x^{1/2} Q U = x Q U^{-1/2}$。

## 四个部分的数值

对 $x = 10^6$，下表给出 $\sum \frac{r}{\varphi(r)} \sum^* |T_j(x)|$ 在 $1 < r \le Q$ 上的值。我们取 $U = V = 100$，但对 $Q = 1000$ 取 $U = V = 10$，如同第 7 步那样。

| $Q$ | $T_1$ | $T_2$ | $T_3$ | $T_4$ | 带 $\lvert \psi(x, \chi) \rvert$ 的和 |
| --- | --- | --- | --- | --- | --- |
| 10 | 117 | 849 | 1452 | 9914 | 10078 |
| 30 | 1715 | 12794 | 31551 | 177022 | 170347 |
| 100 | 28810 | 251798 | 690145 | 2750469 | 2752864 |
| 1000 | 628757 | 31590015 | 11065309 | 430670814 | 430173017 |

几乎全部都在 $T_4$ 中，即带两个未知因子的和。所以这个恒等式并没有把和变小，而是把和变成了一个我们能施加不等式的形式。文件夹 `examples` 中的命令 `go test -v ./T3/average -run TestParts -args -long` 在约 90 秒处理器时间内检验了这张表。

::: pitfall pit:anbv-max-inside
$y$ 上的最大值位于对特征求和之内，每个 $\chi$ 都有自己的最坏 $y$。对每个固定的 $y$ 给出界是不够的。在证明中，最大值只消耗一个对数，这个对数已经包含在 @thm:anls-bilinear 中。
:::

::: check chk:anbv-mean-value
1. 对 $x = 10^{12}$ 和 $Q = 10^3$，定理的三项中哪一项最大？
2. 证明在哪里用到了 $\chi$ 是本原特征？
3. 在 @eq:anbv-before-choice 中令 $U = 1$。对哪些 $Q$，这个界仍然比平凡界 $xQ^2$ 好一个 $x$ 的幂？
:::
