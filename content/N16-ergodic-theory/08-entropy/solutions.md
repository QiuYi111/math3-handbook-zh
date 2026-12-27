---
title: 答案与解法
---

## 自我检测

::: answer chk:kse-opening
1. 所有$6^n$个单词的出现概率相同，所以每个符号需要$\log_2 6 = 2.585$比特。
2. 单词$00 \dots 0$出现的概率是$0.9^n$。这并不典型：一个典型的单词大约有$\frac{n}{10}$个“1”。
:::

::: answer chk:kse-partitions
1. $\xi$单元的度量为$\frac12, \frac14, \frac14$，因此是$H(\xi) = 1.5$位。$\eta$单元的度量为$\frac12, \frac12$，因此是$H(\eta) = 1$位。连接的度量为$\frac5{16}, \frac3{16}, \frac3{16}, \frac1{16}, \frac14$，因此是$H(\xi \vee \eta) = \frac5{16} \log_2 \frac{16}5 + \frac38 \log_2 \frac{16}3 + \frac14 + \frac12 = 2.1800$位。这小于$2.5$，因此分区不独立。
2. 由链式法则 $H(\xi \vee \eta) = H(\eta) + H(\xi \mid \eta)$。对于有限熵，当 $H(\eta) = 0$ 时等号成立，因此当 $\eta$ 仅有一个单元（几乎处处）时成立。
3. 将 $[0, 1)$ 分成长度为 $p_n = \frac{c}{n (\log n)^2}$ 的区间，共分 $n \ge 2$ 段，其中 $c$ 使得总和为 $1$。这里 $-\log p_n = \log n + 2 \log \log n - \log c$。当 $n$ 足够大时，这至少为 $\frac12 \log n$，因此 $-p_n \log p_n \ge \frac{c}{2 n \log n}$，且该和发散。
:::

::: answer chk:kse-entropy
1. 它是$0$。所有连接$\xi_0^{n-1}$都是$\xi$，并且$\frac1n H(\xi) \to 0$。
2. $a_1 = 1$给出界$1$，$a_2 = 1.4$给出$\frac{a_2}{2} = 0.7$，而$b_1 = a_2 - a_1 = 0.4$是最优的。以上均以比特为单位。
3. 它是$H(\xi)$，因为$H(\xi_0^{n-1}) = n H(\xi)$。
:::

::: answer chk:kse-generators
1. 第一个有$\log_2 4 = 2$位。第二个有$\frac12 \cdot 1 + 4 \cdot \frac18 \cdot 3 = 2$位。
2. 不能。只有两个单元的分割作生成元时，熵至多为$\log 2$。
3. 平稳向量是$\pi = (\frac13, \frac23)$。第一行的熵是$0$，第二行是$1$比特。因此熵为$\frac23$比特，即$0.4621$。
:::

::: answer chk:kse-rules
1. 对于正方形 $2 \cdot 0.9624 = 1.9248$，对于逆运算 $0.9624$，以及与旋转的乘积 $0.9624$。
2. 绝对值最大的特征值是 $\frac{1 + \sqrt 5}{2}$，因此熵为 $0.4812$。矩阵的平方是猫映射的矩阵，所以猫映射的熵是该值的两倍。
3. 没有任何方向能让$A$以指数速率伸展。同一单元中两点的差只能线性增长。所以$\xi_0^{n-1}$的单元测度不会指数级减小。
:::

::: answer chk:kse-smb
1. 若0所占的比例为$s$，则熵为$-s \log 0.1 - (1 - s) \log 0.9$。强大数定律给出$s \to 0.1$。
2. 两枚硬币的系统本身就是遍历系统。极限为$\log 2$：以概率$\frac12$发生；或者是$0.3251$：以概率$\frac12$发生。$\mu$的熵是两者的平均值，即$0.5091$。
:::

::: answer chk:kse-interval-maps
1. 这些符号相互独立，概率分别为$\frac14$和$\frac34$，因此熵为$H(\frac14, \frac34) = 0.5623$。斜率在测度为$\frac14$的集合上是$4$，在测度为$\frac34$的集合上是$\frac43$，所以$\int \log T' \, dm = \frac14 \log 4 + \frac34 \log \frac43$。这个数值相同。
2. 单元为$[\frac1\beta, 1)$。它的像是$[0, \beta - 1)$，并且$\beta - 1 = 0.618$。
:::

::: answer chk:kse-returns
1. 每个长度为$10$的单词的测度是$2^{-10}$。Kac定理给出每个柱集上的平均值为$1024$，所以平均值是$1024$。
2. 这些短语是$1$、$11$、$111$、$1111$。长度为$N$时，大约有$\sqrt{2N}$个短语。因此估计值约为$\frac{\sqrt{2N} \log \sqrt{2N}}{N}$，并趋近于$0$，这是常数序列的熵。
3. $\frac{\log 10^4}{\log 27} = 2.79$，所以适用于$n \ge 3$。三个符号组成的单词有$19683$个，而序列只有$10^4$个位置。
:::

::: answer chk:kse-variational
1. 这里$\lambda = k$，且$r = l$是常数，所以$P_{ij} = \pi_i = \frac1k$。帕里测度是以相等概率出现$k$个符号的伯努利测度，其熵是$\log k$。
2. 每一个不变测度都有熵 $0$。这与 @ex:kse-rotation一致。
3. 我们用它来求极限 $\mu_{n_l}(C) \to \mu(C)$。弱收敛仅对边界是零测集的集合给出极限。
:::

## 解法

::: solution exr:kse-dyadic
$H = \frac12 \cdot 1 + \frac14 \cdot 2 + 2 \cdot \frac18 \cdot 3 = 1.75$位。先询问测度为$\frac12$的单元格，再询问测度为$\frac14$的单元格，然后询问最后两个单元格中的一个。问题的数量为$1, 2, 3, 3$，对应的概率为$\frac12, \frac14, \frac18, \frac18$。期望值为$1.75$。没有任何策略能更好，但本题不要求证明。
:::

::: solution exr:kse-permutation
每一个$X$的划分最多有$\lvert X \rvert$个单元格。所以$H(\xi_0^{n-1}) \le \log \lvert X \rvert$对每个$n$成立，且$\frac1n H(\xi_0^{n-1}) \to 0$。
:::

::: solution exr:kse-die
由@cor:kse-bernoulli可知，熵为$\log 6 = 1.7918$，即$2.585$比特。抛一次均匀硬币携带$1$比特信息。因此，$1000$次投掷所携带的信息约等于$2585$次投掷。
:::

::: solution exr:kse-largest
根据@thm:kse-entropy-rules的第1部分，这些是$k$个单元、每个测度为$\frac1k$的划分，其熵为$\log k$。在第二种情况下，设其余单元的测度分别为$\frac s2$和$\frac{1 - s}{2}$。令$\eta$为把测度为$\frac12$的单元与其余部分分开的划分。由链式法则，熵为$H(\eta) + H(\xi \mid \eta) = \log 2 + \frac12 H(s, 1 - s)$。当$s = \frac12$时该值最大。因此各测度为$\frac12, \frac14, \frac14$，熵为$1.5$比特。
:::

::: solution exr:kse-refines
@eq:kse-conditional-sum的每一项连同符号$-\mu(A \cap B) \log \frac{\mu(A \cap B)}{\mu(B)}$都至少为$0$。当且仅当每一项都是$0$时，和为$0$。因此，对所有满足$\mu(B) > 0$的$A$和$B$，都有$\mu(A \cap B) = 0$或$\mu(A \cap B) = \mu(B)$。把$\mu(A \cap B)$对$A$求和得$\mu(B)$。所以对每个这样的$B$，恰有一个$A$满足$B \subseteq A$且至多相差一个零测集。这说明每个$A$都是若干个$B$单元的并，至多相差一个零测集。
:::

::: solution exr:kse-metric
这个公式是对称的。由@exr:kse-refines，$d(\xi, \eta) = 0$成立当且仅当两个划分互相加细，也就是当且仅当它们至多相差零测集。为证三角不等式，对σ-代数$\sigma(\zeta)$使用@eq:kse-triangle：$H(\xi \mid \zeta) \le H(\eta \mid \zeta) + H(\xi \mid \eta)$。交换$\xi$和$\zeta$：$H(\zeta \mid \xi) \le H(\eta \mid \xi) + H(\zeta \mid \eta)$。两式相加得$d(\xi, \zeta) \le d(\xi, \eta) + d(\eta, \zeta)$。

@prop:kse-rate的第3部分给出$h_\mu(T, \xi) - h_\mu(T, \eta) \le H(\xi \mid \eta) \le d(\xi, \eta)$，且$\xi$与$\eta$互换后同样成立。
:::

::: solution exr:kse-small-generator
由@thm:kse-kolmogorov-sinai及@prop:kse-rate的第一部分得$h_\mu(T) = h_\mu(T, \xi) \le H(\xi) \le \log k$。

令$h_\mu(T) = \log k$。数$h_\mu(T, \xi)$是$\frac1n H(\xi_0^{n-1})$的下确界。所以对每个$n$都有$H(\xi_0^{n-1}) \ge n \log k = \log k^n$。划分$\xi_0^{n-1}$最多有$k^n$个单元，所以由@thm:kse-entropy-rules的第1部分，它有$k^n$个测度为$k^{-n}$的单元。反之，如果所有单元的测度都是$k^{-n}$，那么$H(\xi_0^{n-1}) = n \log k$，并且$h_\mu(T, \xi) = \log k$。
:::

::: solution exr:kse-diagonal
设整数$k \ge 2$。令$S x = kx$，其中变量在圆周上；令$\xi$为把圆周分成$k$个区间$[\frac ik, \frac{i+1}k)$的划分。$\xi_0^{n-1}$的单元是$k^n$个长度为$k^{-n}$的区间。所以$\xi$是生成元，并且$h_m(S) = \lim \frac1n \log k^n = \log k$。映射$T$是$k = 2$和$k = 3$两种情形下映射的乘积，$m$在$\mathbb{T}^2$上是乘积测度。由@prop:kse-rules的第3部分，$h_m(T) = \log 2 + \log 3 = \log 6 = 1.7918$。
:::

::: solution exr:kse-markov-zero
熵是$\sum_i \pi_i H(P_{i1}, P_{i2})$与$\pi_i > 0$的乘积。它等于$0$当且仅当两行的熵都是$0$，也就是两行都是$(1, 0)$或$(0, 1)$。各行向量$(1, 0), (1, 0)$的平稳向量$(1, 0)$不是正向量，$(0, 1), (0, 1)$也一样。还剩下两个矩阵。各行向量$(0, 1), (1, 0)$有$\pi = (\frac12, \frac12)$。系统包含两个序列$0101\dots$和$1010\dots$，移位将它们互换。各行向量$(1, 0), (0, 1)$对每个正向量$\pi$都成立。这个系统有两个常数序列，因此不是遍历的。
:::

::: solution exr:kse-affine
设$\zeta$为一个有限划分。由于$\phi$是凹函数，$\phi(\lambda(C)) \ge a \, \phi(\mu(C)) + (1 - a) \, \phi(\nu(C))$对每个小区间$C$成立。因此$H_\lambda(\zeta) \ge a H_\mu(\zeta) + (1 - a) H_\nu(\zeta)$。另一方面$\lambda(C) \ge a\mu(C)$和$\lambda(C) \ge (1 - a)\nu(C)$，且$-\log$递减。所以
$$ \phi(\lambda(C)) \le -a \mu(C) \log\big( a \mu(C) \big) - (1 - a) \nu(C) \log\big( (1 - a) \nu(C) \big) . $$
将$C$相加：$H_\lambda(\zeta) \le a H_\mu(\zeta) + (1 - a) H_\nu(\zeta) + H(a, 1 - a)$，最后一项至多为$\log 2$。对$\zeta = \xi_0^{n-1}$使用这两个不等式，除以$n$，然后令$n \to \infty$：
$$ h_\lambda(T, \xi) = a \, h_\mu(T, \xi) + (1 - a) \, h_\nu(T, \xi) . $$
所以 $h_\lambda(T) \le a \, h_\mu(T) + (1 - a) \, h_\nu(T)$。对于另一个不等式，令 $s < h_\mu(T)$ 和 $t < h_\nu(T)$。选取有限划分 $\xi_1$ 和 $\xi_2$，满足 $h_\mu(T, \xi_1) > s$ 和 $h_\nu(T, \xi_2) > t$。合并划分 $\xi = \xi_1 \vee \xi_2$ 同时细化两者，因此 $h_\lambda(T) \ge h_\lambda(T, \xi) \ge a s + (1 - a) t$。这对所有这样的 $s$ 和 $t$ 成立。
:::

::: solution exr:kse-zero
由@prop:kse-rate的第2部分可知，$h_\mu(T, \xi) = H(\xi \mid \xi_1^\infty)$成立。由@thm:kse-entropy-rules的第5部分可知，$\xi$的每个单元（除零测集外）都属于$\xi_1^\infty$时，这个量恰好为$0$。

设 $h_\mu(T) = 0$ 和 $B \in \mathcal{B}$。取 $\xi = \{ B, X \setminus B \}$。则 $B$ 属于 $\xi_1^\infty$，除了一个零测集。σ-代数 $T^{-1}\mathcal{B}$ 包含所有集合 $T^{-1}C$，包含所有满足 $j \ge 1$ 的集合 $T^{-j}B$，因此包含 $\xi_1^\infty$。故 $B = T^{-1}C$ 除了一个零测集。所以，一个在某一步丢失信息的系统（例如二倍映射），具有正熵。
:::

::: solution exr:kse-not-continuous
设$\mu$为$(\frac12, \frac12)$的伯努利测度。由@thm:uqe-periodic-dense可知，存在周期点，其测度$\mu_j$弱收敛于$\mu$。系统$\mu_j$是有限集上的循环置换，因此$h_{\mu_j}(\sigma) = 0$由@exr:kse-permutation。但$h_\mu(\sigma) = \log 2$。

对于不等式，设$\mu_j \to \mu$为任意收敛序列，设$\xi$为由$x_0$构成的划分。$\xi_0^{n-1}$的单元是圆柱体，其指示函数是连续的。因此，对每个单元有$\mu_j(C) \to \mu(C)$，对固定的$n$有$H_{\mu_j}(\xi_0^{n-1}) \to H_\mu(\xi_0^{n-1})$。由于$\xi$是生成元，故有$h_{\mu_j}(\sigma) \le \frac1n H_{\mu_j}(\xi_0^{n-1})$。因此，对每个$n$有$\limsup_j h_{\mu_j}(\sigma) \le \frac1n H_\mu(\xi_0^{n-1})$，右边趋于$h_\mu(\sigma)$。熵在极限下可能上升，但不会下降。
:::

::: solution exr:kse-skew
由归纳法得$T^j(x, y) = \big( x + j\alpha, \ y + jx + \tfrac{j(j-1)}{2}\alpha \big)$。设$\xi$是将$\mathbb{T}^2$分成$N^2$个小正方形的划分。点$T^j(x, y)$位于某个小正方形的边上，当且仅当$x + j\alpha$或$y + jx + \frac{j(j-1)}{2}\alpha$是$\frac1N$的倍数。在单位正方形中，第一个条件至多给出$N$条线段；第二个条件给出斜率为$-j$的线段。对$(x, y) \in [0, 1)^2$，数$y + jx$在$[0, j + 1)$中，所以这样的直线至多有$N(j + 1)$条。对所有$j < n$合计，这样的直线至多有
$$ L \le \sum_{j=0}^{n-1} N (j + 2) \le 2 N n^2 $$
条直线。现在，$L$条直线至多把平面分成$1 + L + \frac{L(L-1)}{2} \le 1 + L + L^2$个区域：每添一条直线，至多比已有的直线多增加一个区域。单位正方形是凸的，所以它与一个区域的交集仍是连通的。在单位正方形上，没有$T^j(x, y)$∩$j < n$会改变所在的小正方形。因此，$\xi_0^{n-1}$至多有$1 + L + L^2$个单元（除零测集外），并且
$$ \frac1n H(\xi_0^{n-1}) \le \frac1n \log(1 + 2Nn^2 + 4N^2n^4) \to 0 . $$
当$N = 1, 2, 4, 8, \dots$时，这些划分彼此细化，并生成博雷尔集。由@thm:kse-kolmogorov-sinai的第3部分可知，$h_m(T) = 0$。
:::

::: solution exr:kse-typical
*第1部分。* 由@thm:kse-smb可知，函数$-\frac1n \log \mu(\xi_0^{n-1}(x))$几乎处处收敛到$h$，从而依测度收敛。当$n$足够大时，这些函数与$h$相差超过$\varepsilon$的集合，其测度小于$\varepsilon$。典型单元合在一起，是其余全部。设$M$是典型单元的个数。每个典型单元的测度至少为$e^{-n(h + \varepsilon)}$，而典型单元的总测度至多为$1$，所以$M \le e^{n(h + \varepsilon)}$。每个典型单元的测度至多为$e^{-n(h - \varepsilon)}$，而典型单元的总测度大于$1 - \varepsilon$，所以$M \ge (1 - \varepsilon) \, e^{n(h - \varepsilon)}$。

*第2部分。* 取出至多$e^{n(h - 2\varepsilon)}$个单元。其中典型单元的总测度至多为$e^{n(h - 2\varepsilon)} e^{-n(h - \varepsilon)} = e^{-n\varepsilon}$。其余单元的总测度小于$\varepsilon$，这是由第1部分得到的。当$n$足够大时，总测度小于$2\varepsilon$。
:::

::: solution exr:kse-abramov
设$\tau$为返回$A$的时间，$\tau_n(x) = \tau(x) + \tau(T_A x) + \dots + \tau(T_A^{n-1}x)$为返回第$n$个数的时间。系统$T_A$和$\mu_A$是遍历的（@exr:prc-induced-ergodic）。

*一个能给出返回时间的划分。* 设$\alpha$是$A$的有限划分，设$\beta$是$A$的划分，其各个集合为$B \cap \{ \tau = k \}$，其中$B \in \alpha$且$k \ge 1$。我们来证$H_{\mu_A}(\beta) < \infty$。设$p_k = \mu_A \{ \tau = k \}$。因为$\log t \le t - 1$，
$$ -\sum_k p_k \log p_k = \sum_k p_k \log \frac{2^{-k}}{p_k} + \sum_k p_k \, k \log 2 \le \sum_k (2^{-k} - p_k) + \log 2 \int \tau \, d\mu_A \le \frac{\log 2}{\mu(A)} $$
由卡茨定理，其中求和遍历满足$p_k > 0$的$k$。再与$\alpha$合并，至多增加$\log \lvert \alpha \rvert$。设$\bar\beta$是$X$的划分，由$\beta$的各个单元和集合$X \setminus A$组成。它也具有有限熵。

*码字一致。* 设$x \in A$。我们断言
$$ \bar\beta_0^{\tau_n(x) - 1}(x) \ \text{for } T \quad \text{is the same set as} \quad \beta_0^{n-1}(x) \ \text{for } T_A . $$
$T$-词的$x$长度为$\tau_n(x)$时，在时间$0, \tau_1(x), \dots, \tau_{n-1}(x)$处处于$\beta$的格子，其余时间处于$X \setminus A$的格子。若$y$具有相同的$T$-词，则$y$在相同的时间访问$A$，且在这些时间处于$\beta$的相同格子。因此，$y$具有相同的$T_A$-词，长度为$n$。反之，若$y$具有相同的$T_A$-词，长度为$n$，则$\beta$的格子知晓返回时间，因此$y$在时间$\tau_n(x)$之前以与$x$相同的时间返回。所以两个$T$-词一致。

*单个划分的公式。* 分别对$T_A$和$\beta$，以及沿长度$\tau_n(x) \to \infty$对$T$和$\bar\beta$，应用@thm:kse-smb。对几乎每个$x \in A$，设其公共单元为上述断言中的$C_n$，则
$$ -\frac1n \log \mu_A(C_n) \to h_{\mu_A}(T_A, \beta) , \qquad -\frac{1}{\tau_n(x)} \log \mu(C_n) \to h_\mu(T, \bar\beta) . $$
测度$\mu$和$\mu_A$在$A$上相差因子$\mu(A)$。对$T_A$应用@thm:bkh-birkhoff，并应用卡茨定理$\frac{\tau_n(x)}{n} \to \frac{1}{\mu(A)}$。所以$h_{\mu_A}(T_A, \beta) = \frac{h_\mu(T, \bar\beta)}{\mu(A)}$。

*所有划分。* 这个空间是标准的，因此存在有限划分 $\alpha_1, \alpha_2, \dots$  of $A$，使得 $\alpha_{k+1}$ 细化 $\alpha_k$，且这些划分生成 $A$ 的博雷尔集。设 $\beta_k$ 和 $\bar\beta_k$ 属于 $\alpha_k$。由 @thm:kse-kolmogorov-sinai 的第3部分可知 $h_{\mu_A}(T_A, \beta_k) \to h_{\mu_A}(T_A)$。我们证明 $h_\mu(T, \bar\beta_k) \to h_\mu(T)$。令 $\zeta_k$ 为 $T^j \bar\beta_k$ 与 $\lvert j \rvert \le k$ 的并划分。则 $\zeta_{k+1}$ 细化 $\zeta_k$。这些划分共同生成一个σ-代数，包含所有集合 $T^j E$，其中 $E \subseteq A$ 是博雷尔集，且 $j \in \mathbb{Z}$。由于该系统是遍历的，所有集合 $T^j A$ 满足 $j \ge 0$ 覆盖 $X$，除了零测集。因此每个博雷尔集 $D$ 都是可数个集合 $D \cap T^j A = T^j(T^{-j}D \cap A)$ 的并，且 $\zeta_k$ 在零测集意义下生成 $\mathcal{B}$。如同 @thm:kse-kolmogorov-sinai 证明的第2部分，$h_\mu(T, \zeta_k) = h_\mu(T, \bar\beta_k)$。所以极限是 $h_\mu(T)$，而 $\beta_k$ 的公式在极限下给出 @eq:kse-abramov。
:::

::: solution exr:kse-krieger
记$h = h_\mu(T, \eta)$，并设$l$是$\eta$的单元个数。设$k$个符号为$0, 1, \dots, k - 1$。这里$k \ge 2$，因为$\log k > h \ge 0$。

*选择参数。* 选$\delta < \frac14$，使$H(2\delta, 1 - 2\delta) + 2\delta \log l < \varepsilon$成立。选$m \ge 2$和$\varepsilon' > 0$，使$h + \varepsilon' < (1 - \frac1m) \log k$成立。长度$n$最后决定，且取得很大。

*码字。* 码字的长度是$n$。它以标记开头，标记由$m$个零组成，然后是一个$1$。之后有$n - m - 1$个位置，从$1$开始编号。在位置$m, 2m, 3m, \dots$和最后一个位置上，都放一个$1$。其余位置是自由的。自由位置至少有$(1 - \frac1m)(n - m - 1) - 1$个，所以码字至少有$k^{(1 - \frac1m)(n - m - 1) - 1}$个。当$n$足够大时，这个数超过$e^{n(h + \varepsilon')}$；这来自$m$和$\varepsilon'$的选取：自由位置足以抵消标记的代价。

考虑一个符号序列，它由互不相交的码字组成，所有码字之外的位置都填符号$1$。于是连续$m$个零只出现在码字的开头。确实，这样的零块不含码字之外的位置，也不会从一个码字伸进下一个码字，因为每个码字以$1$结尾。在标记之后的部分，每连续$m$个位置中都有一个$1$。所以标记只出现在码字的开头。

*命名。* 取$n$足够大，使得由@cor:kse-typical并改用$\min(\varepsilon', \delta^2)$（替换$\varepsilon$）可知，$\eta_0^{n-1}$的典型单元至多有$e^{n(h + \varepsilon')}$个，且它们的并集$G$满足$\mu(X \setminus G) < \delta^2$。给每个典型单元规定一个码字。

*塔*. 由@thm:prc-rokhlin可知，存在一个集合$B$，使得$B, TB, \dots, T^{n-1}B$两两不相交且覆盖一个测度大于$1 - \delta$的集合。集合$T^iB \setminus G$满足$0 \le i < n$，它们两两不相交，因此其测度之和小于$\delta^2$。选取一个$i$满足$\mu(T^iB \setminus G) \le \frac{\delta^2}{n}$，令$F = T^iB$。集合$F, TF, \dots, T^{n-1}F$是前一组集合在$T^i$下的像。因此它们两两不相交，且覆盖的测度相同。

*划分*。$x \in F \cap G$和$0 \le j < n$赋予点$T^jx$以细胞$\eta_0^{n-1}(x)$的码字符号$j$，其中符号从$0$开始编号。给所有其他点赋予符号$1$。令$\xi$为按符号进行的划分。它有$k$个细胞，其中一些可能为空。

*阅读$\eta$从$\xi$。* 沿轨道的$\xi$符号构成一组互不相交的码字，其外有$1$。设$y = T^jx$满足$x \in F \cap G$和$0 \le j < n$。观察$y$在时间$-n$到$n$之间的符号。在$(-n, 0]$内最后一个标记的开始时间为$-j$。从此处读取码字，找到细胞$\eta_0^{n-1}(x)$，从而得到$T^jx = y$在$\eta$中的细胞。设$\eta'$为该规则所给出的划分，其第一个细胞即为规则失效之处，记为$\eta$。它仅依赖于时间$-n$到$n$的符号。因此，$T^{-j}\xi$与$\lvert j \rvert \le n$的并集细化了$\eta'$。答案恰好落在$T^j(F \cap G)$上，且具有$0 \le j < n$。所以，它最多在测度为$\delta + n \cdot \frac{\delta^2}{n} \le 2\delta$的集合$E$上出错。

*条件熵。* 设 $\gamma = \{ E, X \setminus E \}$。由 @thm:kse-entropy-rules
$$ H(\eta \mid \eta') \le H(\gamma) + H(\eta \mid \gamma \vee \eta') \le H(2\delta, 1 - 2\delta) + 2\delta \log l < \varepsilon . $$
在第二步中，$\eta$由$\eta'$在$E$之外得知，且根据$E$部分1的规则，至多为$\log l$。函数$H(t, 1 - t)$在$t \le \frac12$上递增。结合$N = n$，这就是第一个结论，因为更细的划分会使得条件熵更小。

*结论。* 设$\xi'$为$T^{-j}\xi$与$\lvert j \rvert \le N$的合。由@prop:kse-rate的第3部分及@eq:kse-same-rate
$$ h_\mu(T, \eta) \le h_\mu(T, \xi') + H(\eta \mid \xi') < h_\mu(T, \xi) + \varepsilon . $$
克里格定理还说明：通过一系列这样的步骤和修正，且这些修正逐渐变小，可以得到一个具有$k$个格子的划分，该划分是双边生成器[@krieger1970]。
:::

::: solution exr:kse-text
我们取《爱丽丝梦游仙境》的前三个章节，其中包含$N = 29718$个由$26$个字母及空格构成的符号。函数`BlockEntropy`和`ReturnRate`在`examples/N16/entropy/entropy.go`中以比特形式给出这些值。返回时间使用前$14859$个位置作为起点，最后一列是这些起点无返回的情况所占比例。

| $n$ | $\frac1n \widehat{H}_n$ | $\widehat{H}_n - \widehat{H}_{n-1}$ | $\frac1n \log_2 R_n$的平均值 | 无回报 |
| --- | --- | --- | --- | --- |
| $1$ | $4.0459$ | $4.0459$ | $3.5472$ | $0$ |
| $2$ | $3.6273$ | $3.2087$ | $3.2391$ | $0.002$ |
| $3$ | $3.2137$ | $2.3865$ | $2.8561$ | $0.026$ |
| $4$ | $2.8286$ | $1.6734$ | $2.4617$ | $0.113$ |
| $6$ | $2.2115$ | $0.7984$ | $1.8448$ | $0.415$ |
| $8$ | $1.7705$ | $0.3472$ | $1.4417$ | $0.681$ |

*为何两者不同。* 根据卡氏定理和詹森不等式，$\log R_n$在圆柱体$C$上的平均值至多为$-\log \mu(C)$。因此，返回时间趋向于一个低于$\frac1n H(\xi_0^{n-1})$的数值，而没有返回的起点被排除在外。这些是包含罕见词和长返回时间的起点，因此平均值进一步减小。

*$n = 8$的情况。* 我们不信任任何数值。在所有情况中，有$\widehat{H}_8 \le \log_2 29718 = 14.86$个比特，而$\widehat{H}_8 = 14.16$个比特接近于此。因此，$\frac18 \widehat{H}_8$衡量文本的长度。返回时间会丢失三分之二的起始值。对于此文本，只有$n \le 3$具有意义。它们是$\frac1n H(\xi_0^{n-1})$的取值，因此高于熵：字母依赖于其前两个以上的字母。
:::

::: solution exr:kse-lean
```lean
import Mathlib.Analysis.SpecialFunctions.Log.NegMulLog
import Mathlib.Analysis.Convex.Jensen

theorem entropy_le_log {k : ℕ} (hk : 0 < k) (p : Fin k → ℝ)
    (h0 : ∀ i, 0 ≤ p i) (h1 : ∑ i, p i = 1) :
    ∑ i, Real.negMulLog (p i) ≤ Real.log k := by
  have hk' : (0 : ℝ) < k := by exact_mod_cast hk
  have h := Real.concaveOn_negMulLog.le_map_sum (t := Finset.univ)
    (w := fun _ => (1 : ℝ) / k) (p := p) (fun _ _ => by positivity)
    (by simp [hk'.ne']) (fun i _ => h0 i)
  simp only [smul_eq_mul, ← Finset.mul_sum, h1, mul_one] at h
  have e : Real.negMulLog (1 / (k : ℝ)) = 1 / k * Real.log k := by
    simp [Real.negMulLog, Real.log_inv]
  rw [e] at h
  exact le_of_mul_le_mul_left h (by positivity)
```

证明是凹函数`Real.negMulLog`在权重$\frac1k$下的詹森不等式，如@thm:kse-entropy-rules的第一部分所述。代码已使用 Lean 4.36.0 和 Mathlib 验证。
:::
