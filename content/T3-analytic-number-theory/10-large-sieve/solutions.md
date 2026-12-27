---
title: 答案与解法
---

## 自我检测

::: answer chk:anls-opening
1. 取 $M = 0$。然后取 $S(0) = a_1 + a_2$ 和 $S(\frac12) = -a_1 + a_2$。平方和为 $2|a_1|^2 + 2|a_2|^2$，所以 $\Delta = 2$。
2. 相乘展开。当$n = m$时，$e(\frac{(n - m)r}N)$对$1 \le r \le N$求和为$N$。当$n \ne m$时，有$0 < |n - m| < N$，因此它是对全部$N$次单位根求和的几何级数，或是对其中部分根带重复求和，结果为0。
:::

::: answer chk:anls-points
1. 这些距离是$0.25$、$0.45$和$0.2$。所以$\delta = 0.2$是最好的。
2. 一个区间$I_r$可以离开$[0, 1]$。通过周期，我们将区间外的部分移回$[0, 1]$，在那里它不会与其他区间相交。
:::

::: answer chk:anls-sharp
1. 和是 $\frac{u_1 \overline{u_2} - u_2 \overline{u_1}}{\lambda_1 - \lambda_2}$，其绝对值是 $\frac{2 |{\operatorname{Im} u_1 \overline{u_2}}|}{|\lambda_1 - \lambda_2|}$。这至多为 $\frac{2 |u_1 u_2|}\delta \le \frac1\delta (|u_1|^2 + |u_2|^2)$。当 $u_2 = \pm i u_1$ 和 $|\lambda_1 - \lambda_2| = \delta$ 时取等。因此最佳常数是 $\frac1\delta$。
2. 这个常数是 $200 + 400 = 600$。
:::

::: answer chk:anls-sieve
1. 这里 $h(1) = h(2) = 1$、$h(3) = h(6) = \frac12$、$h(4) = 0$ 和 $h(5) = \frac14$，所以 $L = \frac{13}4$。界限是 $\frac4{13}(N + 36)$。因子 $\frac4{13} = 0.308$ 比真实密度 $\frac12 \cdot \frac23 \cdot \frac45 = 0.267$ 略大。
2. 若$p \mid q$，则对所有$m$有$a + qm \equiv a \not\equiv 0 \pmod p$。因此模$m$的类没有一个被排除。
:::

::: answer chk:anls-characters
1. 它是$\big| \sum a_n \big|^2 + \frac32 \big| \sum a_n \chi_3(n) \big|^2 + 2 \big| \sum a_n \chi_4(n) \big|^2$。模2没有本原特征；模3有一个本原特征，模4有一个本原特征。
2. 第一个公式不成立。对于模$q > 1$的主特征，@eq:anch-chi-expansion的右边依赖$\gcd(n, q)$的方式不同，而且高斯和为$\mu(q)$，其大小不是$\sqrt q$。
:::

::: answer chk:anls-dirichlet-polynomials
1. 主项是$TN$，误差是$O(N^2)$。所以若$\frac NT \to 0$，该公式渐近成立。
2. 当$t$有界时，项$\frac{T^{1 - s}}{s - 1}$的量级为$\sqrt T$。其平方在$[0, T]$上的积分的量级为$T$，所以混合项只能用$O(T \sqrt{\log T})$来估计。这足以得到渐近公式，但不足以给出误差$O(T)$。
:::

::: answer chk:anls-nonresidues
1. $n_7 = 3$，因为$2 \equiv 3^2$。模23的剩余类是1, 2, 3, 4, 6, 8, 9, 12, 13, 16和18，所以$n_{23} = 5$。模71时，2、3和5是剩余类，而7不是。所以$n_{71} = 7$。
2. 我们需要$\big( \frac2p \big) = \big( \frac3p \big) = 1$，所以需要$p \equiv \pm1 \pmod 8$和$p \equiv \pm1 \pmod{12}$。这意味着$p \equiv \pm1 \pmod{24}$。
3. 在这一步中$L \ge B$。当$\nu(p) = 1$时，每个素数只给$L$贡献$\frac1{p - 1}$，而且即使素数很多，这些数之和也可以很小。
:::

::: answer chk:anls-bilinear
1. 该定理的形式更强。最大值之和至少等于和的最大值。
2. 当$b_1 = 1$时，它表明：对$q$和$\chi$求和时，$\frac q{\varphi(q)} \max_u \big| \sum_{m \le u} a_m \chi(m) \big|$的和至多为$C \sqrt{M + Q^2} \sqrt{1 + Q^2} \, A \log 2M$。因此，部分和的最大值平均而言也只多出一个对数因子。
:::

::: answer chk:anls-computing
1. 这里 $k_{12} = \frac{\sin(-2\pi)}{\sin(-\pi/2)} = 0$，所以 $K$是4倍单位矩阵，且 $\Delta = 4$。
2. 对角线上的每一个$R$项是$N$。对于$j = 1$，我们得到平凡界$\Delta \le RN$。
:::

## 习题

::: solution exr:anls-fractions
设$\frac aq \ne \frac{a'}{q'}$具有这一距离。由@cor:anls-farey的证明，若$q \ne q'$，则距离是$\frac1{qq'}$的倍数；并有$qq' \le Q(Q - 1)$，等号仅在$\{q, q'\} = \{Q, Q - 1\}$时成立。当$q = q'$时，距离至少为$\frac1Q > \frac1{Q(Q - 1)}$，因为$Q \ge 3$。故设$q = Q$和$q' = Q - 1$。我们需要$a(Q - 1) - a'Q \equiv \pm1 \pmod{Q(Q - 1)}$。模$Q$这表示$a \equiv \mp1$，模$Q - 1$它表示$a' \equiv \mp1$。所以这些对为$\frac1Q, \frac1{Q - 1}$和镜像$\frac{Q - 1}Q, \frac{Q - 2}{Q - 1}$。

一个不是整数的分数$\frac aq$到 0 的距离至少为$\frac1q \ge \frac1Q$。因此，0 的两个邻点是$\frac1Q$和$\frac{Q - 1}Q$，它们到 0 的距离为$\frac1Q$。这是最小距离的$Q - 1$倍。
:::

::: solution exr:anls-lower
1. 取$a_n = e(-n\alpha_1)$。于是$|S(\alpha_1)|^2 = N^2 = N \sum |a_n|^2$，因此$\Delta \ge N$。现在只取一个非零系数。那么对每个$r$都有$|S(\alpha_r)|^2 = \sum |a_n|^2$，因此$\Delta \ge R$。
2. 设$R = \lfloor \frac1\delta \rfloor \ge 2$和$\alpha_r = \frac rR$。距离至少为$\frac1R \ge \delta$。由第1部分可知，$\Delta \ge R > \frac1\delta - 1$。

那么，对所有距离至少为$\delta$的点都成立的常数至少为$\max(N, \frac1\delta - 1)$。它至少是常数$N + \frac1\delta - 1$的一半。
:::

::: solution exr:anls-two-rows
矩阵的行是$(1, 1, 0)$和$(0, 1, 1)$。对偶形式是
$$ |b_1|^2 + |b_1 + b_2|^2 + |b_2|^2 = 2|b_1|^2 + 2|b_2|^2 + 2 \operatorname{Re} b_1 \overline{b_2} \le 3 \big( |b_1|^2 + |b_2|^2 \big) , $$
因为 $2 |b_1 b_2| \le |b_1|^2 + |b_2|^2$。恰好在 $b_1 = b_2$时成立。所以 $\Delta = 3$是两种形式下的最小常数。

在第一种形式中，两边之差是若干平方和：
$$ 3 \sum_n |a_n|^2 - |a_1 + a_2|^2 - |a_2 + a_3|^2 = |a_1 - a_2 + a_3|^2 + |a_1 - a_3|^2 . $$
因此，等号恰好在$(1, 2, 1)$的倍数时成立。对偶性的证明给出同样的向量：当$b_1 = b_2 = 1$时，数$\sum_r c_{rn} b_r$为$1, 2, 1$。
:::

::: solution exr:anls-hilbert-classical
对非零整数$k \ne 0$，一次分部积分给出$\int_0^1 (x - \frac12) e(kx) \, dx = \frac1{2\pi i k}$。对$k = 0$，积分是 0。展开$|U|^2 = \sum_{r, s} u_r \overline{u_s} \, e((r - s)x)$，得到
$$ \int_0^1 \Big( x - \frac12 \Big) |U(x)|^2 \, dx = \frac1{2\pi i} \sum_{r \ne s} \frac{u_r \overline{u_s}}{r - s} . $$
在$[0, 1]$上，有$|x - \frac12| \le \frac12$，且由@eq:anls-parseval得$\int_0^1 |U|^2 = \sum |u_r|^2$。因此积分的绝对值至多为$\frac12 \sum |u_r|^2$。两边乘以$2\pi$。对$u \ne 0$，不等式是严格的，因为当$0 < x < 1$时$|x - \frac12| < \frac12$。
:::

::: solution exr:anls-gallagher-best
1. 假设$|f(u)| \le \frac A\delta \int_I |f| + B \int_I |f'|$对所有$f$成立。对于$f = 1$，这表示$1 \le A$。对于$0 < \eta < \frac\delta2$，令$f(x) = \big( 1 - \frac{(x - u)^2}{\eta^2} \big)^2$在$|x - u| \le \eta$时为$f(x) = 0$，在其他$x \in I$情况下为$\int_I |f'| = 2$。该函数具有连续导数。它从0增加到1，再减少到0，因此$\int_I |f| \le 2\eta$。此外$1 \le \frac{2A\eta}\delta + 2B$。所以$\eta \to 0$，而$B \ge \frac12$由此得出。
2. 设 $I = [u, u + \delta]$。在 $\int_x^u f'(t) \, dt$ 关于 $x \in I$ 的平均值中，点 $t$ 计为 $x \in [t, u + \delta]$，其长度至多为 $\delta$。因此常数为 $\frac1\delta$ 和 1。后者再次是最优的：取凸起的右半部分。
:::

::: solution exr:anls-minus-one
取 $0 < \delta \le 1$。设 $T(\beta) = \sum_n a_n e(Kn\beta)$。频率 $Kn$与 $M < n \le M + N$位于一个包含 $K(N - 1) + 1$个整数的区间内，该区间内的其他系数为 0。我们有 $T(\frac{\alpha_r + k}K) = S(\alpha_r)$，因为 $e(nk) = 1$。

这些点之间的距离是$\frac\delta K$。事实上，其中两点的差减去一个整数，等于$\frac1K (\alpha_r - \alpha_s + m)$，其中$m$是整数。对$r \ne s$，其绝对值至少为$\frac\delta K$。当$r = s$且$k$不同时，有$m \ne 0$，其绝对值至少为$\frac1K \ge \frac\delta K$。因此@thm:anls-additive给出
$$ K \sum_r |S(\alpha_r)|^2 \le \Big( K(N - 1) + 1 + \frac K\delta \Big) \sum_n |a_n|^2 . $$
除以$K$，令$K \to \infty$。点与系数不依赖于$K$，因此不等式在极限情况下仍成立，常数为$N - 1 + \frac1\delta$。
:::

::: solution exr:anls-square-plus-one
可以取$N \ge 4$。设$Q = \lfloor \sqrt N \rfloor$。若$n^2 + 1$是$Q$上的一个素理想，则对每个素理想$p \le Q$都有$n^2 \not\equiv -1 \pmod p$。因此$\nu(2) = 1$，对$p \equiv 1 \pmod 4$成立的有$\nu(p) = 2$，对$p \equiv 3 \pmod 4$成立的有$\nu(p) = 0$。$L$中的因子是$h(2) = 1$，并且对$p \equiv 1$还有$h(p) = \frac2{p - 2}$。

令$r(n) = \frac14 r_2(n)$。由@ex:ands-two-squares，$r = 1 * \chi_4$。所以$r$是可乘的，且$r(2^k) = 1$，且当$p \equiv 1$时$r(p^k) = k + 1$。对$p \equiv 3$，它在$k$为偶数时为1，在$k$为奇数时为0。如同@cor:anls-twin的证明，当$p \equiv 1$时$h(p) \ge \sum_{k \ge 1} \frac{k + 1}{p^k}$，并且$h(2) = \sum_{k \ge 1} 2^{-k}$。所以$L \ge \sum \frac{r(m)}m$对一切不含素因子$p \equiv 3$的$m \le Q$求和。若$r(n) \ne 0$，则$n = m\ell^2$，其中$m$是这样的数，$\ell$只含素因子$p \equiv 3$，且$r(n) = r(m)$。因此
$$ \sum_{n \le Q} \frac{r(n)}n \le \sum_\ell \frac1{\ell^2} \sum_m \frac{r(m)}m \le \frac{\pi^2}6 L . $$
由@prop:ands-circle及部分求和，左边是$\frac\pi4 \log Q + O(1)$。它至少为$r(1) = 1$。因此$L \ge c \log Q$，其中$c > 0$是一个绝对常数。

满足$n^2 + 1 \le Q$的$n$少于$\sqrt Q$个。由@thm:anls-sieve，总数至多为$\sqrt Q + \frac{2N}{c \log Q} = O\big( \frac N{\log N} \big)$。
:::

::: solution exr:anls-two-p-plus-one
设 $Q = \lfloor \sqrt x \rfloor$与 $x \ge 16$，且设 $n > Q$和 $2n + 1$为质数。对每个奇质数 $p \le Q$，数 $n$不包含同余类 0 和同余类 $b$（模 $2b \equiv -1$）。这两类不同。模 2 时，它也不包含同余类 0。因此 $\nu(p)$与孪生质数情形相同，$L$也相同。@cor:anls-twin的证明给出了该结论。

对$n + 6$，这两个类是 0 和$-6$。当$p = 2$或$p = 3$时，它们相等。因此$\nu(3) = 1$，而 3 的因子是$\frac12$，不是 2。设$L_0$为不被 3 整除的$q \le Q$之和。孪生质数对应的和至多为$3L_0$，新的和至少为$L_0$。因此大小相当。
:::

::: solution exr:anls-k-classes
可以取$N \ge 4$。设$Q = \lfloor \sqrt N \rfloor$，并令当$p > k$时$\nu(p) = k$，当$p \le k$时$\nu(p) = 0$。伯努利不等式给出$(1 - \frac1p)^k \ge 1 - \frac kp$。因此，当$p > k$时
$$ \frac k{p - k} = \Big( 1 - \frac kp \Big)^{-1} - 1 \ge \Big( 1 - \frac1p \Big)^{-k} - 1 = \sum_{j \ge 1} \frac{d_k(p^j)}{p^j} , $$
其中$d_k(n)$是把$n$写成$k$个正整数之积的方法数。如前，$L \ge \sum \frac{d_k(n)}n$对一切不含素因子$p \le k$的$n \le Q$求和。若我们也计入素数$p \le k$，和至多增大为原来的$C_k = \prod_{p \le k} (1 - \frac1p)^{-k}$倍。所以
$$ C_k L \ge \sum_{n \le Q} \frac{d_k(n)}n \ge \Big( \sum_{a \le Q^{1/k}} \frac1a \Big)^k \ge \Big( \frac{\log Q}k \Big)^k . $$
第二步中，不超过$Q^{1/k}$的$k$个数的乘积至多为$Q$。由于$Q \ge N^{1/4}$，得到$L \ge c_k \log^k N$，因此该集合至多有$\frac{2N}L$个元素。
:::

::: solution exr:anls-zeta-derivative
设$T$很大，$x = 2T$，$r = \frac1{\log x}$。对接近临界线的$s$，令$D(s) = \sum_{n \le x} n^{-s}$，$E(s) = \zeta(s) - D(s)$。函数$E$对所有$s \ne 1$全纯，因为$x$是固定的。

*误差。* 设 $s_0 = \frac12 + it$ 与 $T \le t \le 2T$，且 $|s - s_0| \le r$。则 $|x^{1/2 - s}| \le x^r = e$。由 @lem:anzf-approximation
$$ |E(s)| \le \frac{e \sqrt x}{|s - 1|} + O(e \, x^{-1/2}) = O(T^{-1/2}) . $$
由@thm:cif-estimates$E'(s_0) = O(T^{-1/2} \log T)$可知。所以$\int_T^{2T} |E'(\frac12 + it)|^2 \, dt = O(\log^2 T)$。

*主要部分。* 我们有$D'(\frac12 + it) = -\sum_{n \le x} \frac{\log n}{\sqrt n} n^{-it}$。由@thm:anls-mean-value及部分求和，
$$ \int_T^{2T} |D'(\tfrac12 + it)|^2 \, dt = \sum_{n \le 2T} \frac{\log^2 n}n (T + O(n)) = \frac T3 \log^3 T + O(T \log^2 T) . $$
由柯西-施瓦茨不等式，交叉项是$O((T \log^3 T \cdot \log^2 T)^{1/2}) = O(T)$。因此，对所有大于某个绝对常数$T_1$的$T$，$|\zeta'|^2$在$[T, 2T]$上的积分都是$\frac T3 \log^3 T + O(T \log^2 T)$。

*整个$[0, T]$。* 只要$2^{-j}T \ge T_1$成立，就对$2^{-j}T$使用这个估计。区间其余部分给出$O(1)$。由于对$1 \le j = O(\log T)$有$(\log T - j \log 2)^3 = \log^3 T + O(j^3 \log^2 T)$，且$\sum j^3 2^{-j}$收敛，总和是$\frac T3 \log^3 T + O(T \log^2 T)$。
:::

::: solution exr:anls-l-half
*有限和。* 设$\chi \ne \chi_0$。$L(\frac12, \chi)$的级数收敛，因此可以按长度$p$分块相加。对$1 \le a < p$，设
$$ w_a = \lim_{K \to \infty} \Big( \sum_{k = 0}^K \frac1{\sqrt{a + kp}} - 2 \sqrt{\frac Kp} \Big) = \frac1{\sqrt a} + c_a . $$
满足$k \ge 1$的项是$\frac1{\sqrt p} (k + \frac ap)^{-1/2}$。它们到$K$为止的和介于$\frac1{\sqrt p} (k + 1)^{-1/2}$和$\frac1{\sqrt p} k^{-1/2}$的和之间，而这两个和都与$2 \sqrt{K/p}$相差$O(p^{-1/2})$。因此$c_a = O(p^{-1/2})$，其中常数是绝对常数。极限存在，因为相邻项之差与$\frac2{\sqrt p} (\sqrt k - \sqrt{k - 1})$的相邻项之差都是$O(p^{-1/2} k^{-3/2})$。由于$\sum_a \chi(a) = 0$，减去的项不起作用，于是$L(\frac12, \chi) = \sum_{a = 1}^{p - 1} \chi(a) w_a$。

*正交性。* 由 @thm:anch-orthogonality
$$ \sum_{\chi \bmod p} \Big| \sum_a \chi(a) w_a \Big|^2 = (p - 1) \sum_{a = 1}^{p - 1} w_a^2 . $$
这里 $\sum_a w_a^2 = \sum_a \frac1a + O\big( p^{-1/2} \sum_a a^{-1/2} \big) + O(1) = \log p + O(1)$。主角给出 $\big( \sum_a w_a \big)^2 = O(\sqrt p)^2 = O(p)$。我们减去它，得到 $p \log p + O(p)$。

兰兰所计算的$|L(\frac12, \chi)|$在特征上的均方根约为$\sqrt{\log p}$，至于$\zeta$在线上的情况。
:::

::: solution exr:anls-one-modulus
展开并使用@thm:anch-orthogonality。左边是
$$ \varphi(q) {\sum_{b \bmod q}}^{\!\!*} \, \Big| \sum_{n \equiv b} a_n \Big|^2 , $$
其中$n$遍历$(M, M + N]$。每个同余类在该区间内至多有$\frac Nq + 1$个元素。由柯西-施瓦茨不等式，平方至多为$(\frac Nq + 1) \sum_{n \equiv b} |a_n|^2$。对$b$求和。

设$q \mid N$，当$\gcd(n, q) = 1$时$a_n = 1$，当其他$n$时$a_n = 0$。则左边是$\varphi(q)^2 \frac{N^2}{q^2}$，且$\sum |a_n|^2 = \varphi(q) \frac Nq$。所以左边是$\varphi(q) \frac Nq \sum |a_n|^2$。
:::

::: solution exr:anls-mean-nonresidue
设$p_1 = 2 < p_2 < \cdots$为质数，设$\Pi$为奇质数$p \le x$的个数。式$O$中的常数是绝对常数。

*一个值。* 设$k \ge 1$和$q_k = 8p_2 \cdots p_k$。$p > p_k$模 8 的剩余类决定了$\big( \frac2p \big)$；进而，由@thm:rcp-reciprocity，$\big( \frac{p_j}p \big)$模$p_j$的剩余类也随之确定。对于给定的模 8 的剩余类，模$p_j$的剩余类中有一半给出$+1$，另一半给出$-1$（@prop:qres-half）。因此，根据中国剩余定理，每种$k$个符号的选择对应于$2^{-k} \varphi(q_k)$个模$q_k$的剩余类。根据第五章的定理，满足$n_p = p_k$的素数所占比例趋于$2^{-k}$。

*值不超过$c \log x$。* 若$k \ge 2$、$n_p \ge p_k$且$p > p_k$，则前$k - 1$个符号都是$+1$。因此$p$属于模$q_{k - 1}$的$2^{1 - k} \varphi(q_{k - 1})$个剩余类之一。由$4^m \ge \prod_{p \le m} p$得$q_{k - 1} \le 4 \cdot 4^{p_k}$。设$p_k \le \frac14 \log x$。则当$x$充分大时，有$q_{k - 1} \le 4x^{0.35} \le \sqrt x$。由@thm:anls-brun-titchmarsh知，这类$p \le x$的个数至多为
$$ 2^{1 - k} \varphi(q_{k - 1}) \cdot O\Big( \frac x{\varphi(q_{k - 1}) \log x} \Big) + k = O(2^{-k} \Pi) . $$
我们用到了@thm:cheb-bounds。$k$表示不超过$p_k$的素数的个数，当$x$较大时，它小于$2^{-k} \Pi$。因此，满足$p_k = n_p > y$和$p_k \le \frac14 \log x$的素数对平均值的贡献至多为$O\big( \sum_{p_k > y} p_k 2^{-k} \big)$。当$y$较大时，这个贡献是小的，而且对$x$一致，因为$p_k = O(k^2)$。

*值不超过$\log^8 x$。* 设$K$为满足$p_K \le \frac14 \log x$的最大下标。由@thm:cheb-bounds，$K$至少是$\frac{\log x}{\log\log x}$的常数倍。由上述上界，至多有$O(2^{-K} \Pi)$个素数满足$n_p > \frac14 \log x$。其中满足$n_p \le \log^8 x$的那些对平均值的贡献至多为$O(2^{-K} \log^8 x)$，并且这一贡献趋于 0。

*其余部分。* 用@lem:anls-exceptions，取$N = x$和$y = \log^8 x$。设$m = \lfloor \frac{2 \log x}{\log y} \rfloor$。不超过$y$的$m$个素数的每个乘积至多为$x^2$，而每个数至多来自$m! \le m^m$个有序乘积。所以$\Psi \ge \big( \frac{\pi(y)}m \big)^m$。当$x$充分大时，有$\pi(y) \ge \frac y{4 \log y}$和$m \le \frac{2 \log x}{\log y}$，所以
$$ \frac{\pi(y)}m \ge \frac y{8 \log x} = \frac{\log^7 x}8 , \qquad m \ge \frac{\log x}{4 \log\log x} - 1 . $$
因此，对每个$\varepsilon > 0$和充分大的$x$，均有$\Psi \ge x^{7/4 - \varepsilon}$。所以至多有$2x^{1/4 + \varepsilon}$个素数$p \le x$满足$n_p > \log^8 x$。对这些素数，有$n_p < \sqrt p + 1 \le 2\sqrt x$（@prop:qres-least-nonresidue）。它们对所有$n_p$之和的贡献至多为$4x^{3/4 + \varepsilon}$，而此贡献除以$\Pi$趋于 0。

*极限。* 对固定的$y$，满足$n_p \le y$的素数对平均值贡献$\sum_{p_k \le y} p_k 2^{-k} + o(1)$。其余部分至多是一个在$y \to \infty$时趋于 0 的量加上$o(1)$。所以平均值趋于$\sum_k p_k 2^{-k}$。前几项是$1 + 0.75 + 0.625 + 0.4375 + 0.34375 + \cdots$，40 项给出 3.6746。在第10.7节的表中，到$10^5$为止的平均值是 3.6004。
:::

::: solution exr:anls-large-values
1. 设$b_n$是$a_{n_1} \cdots a_{n_k}$对所有满足$n_i \le N$的$n_1 \cdots n_k = n$求和。则$\sum a_n \chi(n)$的$k$次方等于$\sum_{n \le N^k} b_n \chi(n)$，并且$|b_n| \le d_k(n)$是把$n$写成$k$个正整数乘积的方法数。$\mathcal R$对中的每一对至少向@eq:anls-multiplicative的左边贡献$V^{2k}$。所以
$$ \mathcal R \, V^{2k} \le (N^k + Q^2) \sum_{n \le N^k} d_k(n)^2 . $$
首先，$d_k(n)^2 \le d_{k^2}(n)$。设$n = x_1 \cdots x_k = y_1 \cdots y_k$。存在一个正整数矩阵$z_{ij}$，其各行的乘积为$x_i$，各列的乘积为$y_j$。为求出它，逐个素数来处理。然后需要填充一个整数矩阵$\ge 0$，使行和与列和已经给定。我们逐个元素地填，每次取该行和该列剩余部分所允许的最大数。这个矩阵决定了$x_i$和$y_j$，它的$k^2$个元素的乘积是$n$。

其次，对$x \ge 1$，有$\sum_{n \le x} d_j(n) \le x(1 + \log x)^{j - 1}$。当$j = 1$时成立。从$j - 1$到$j$的一步是
$$ \sum_{n \le x} d_j(n) = \sum_{a \le x} \sum_{b \le x/a} d_{j - 1}(b) \le \sum_{a \le x} \frac xa (1 + \log x)^{j - 2} \le x (1 + \log x)^{j - 1} . $$
取$j = k^2$和$x = N^k$。
2. 这个上界是$2Q^4 Q^{-4\sigma} (1 + 2 \log Q)^{k^2 - 1}$，所以$\mathcal R = O_{k, \varepsilon}(Q^{4(1 - \sigma) + \varepsilon})$。当$\sigma$接近 1 时，几乎没有特征的和能达到这个大小。这类上界引出关于 L 函数零点密度的定理。
:::

::: solution exr:anls-twin-constant
1. 这里，对$p > 2$，有$h(2) = 1$和$h(p) = \frac2{p - 2}$。令$f(n) = n h(n)$当$n$无平方因子时，否则令$f(n) = 0$。则$f(2) = 2$和$f(p) = 2 + \frac4{p - 2}$。写成$f = \tau * g$。$\tau$在$p$处的幂级数是$(1 - z)^{-2}$，所以$\sum_k g(p^k) z^k = (1 + f(p) z)(1 - z)^2$，并且
$$ g(p) = f(p) - 2 , \quad g(p^2) = 1 - 2f(p) , \quad g(p^3) = f(p) , \quad g(p^k) = 0 \text{ for } k \ge 4 . $$
所以$g(2) = 0$、$g(p) = O(\frac1p)$，并且$g(p^2)$和$g(p^3)$有界。因此$\sum_d |g(d)| d^{-3/4}$收敛。

由@thm:ands-divisor和分部求和，对$y \ge 1$有$\sum_{m \le y} \frac{\tau(m)}m = \frac12 \log^2 y + O(1 + \log y)$。所以
$$ L = \sum_{n \le Q} \frac{f(n)}n = \sum_{d \le Q} \frac{g(d)}d \Big( \frac12 \log^2 \frac Qd + O(1 + \log Q) \Big) = \frac G2 \log^2 Q + O(1 + \log Q) , \quad G = \sum_{d \ge 1} \frac{g(d)}d . $$
在最后一步中，对$d \le Q$有$\log^2 \frac Qd = \log^2 Q + O(\log Q \cdot \log d)$；级数$\sum \frac{|g(d)| \log d}d$收敛；$d > Q$的那些$G$的项合起来是$O(Q^{-1/4})$。

$G$在 2 处的因子是$\frac14 (1 + 1) = \frac12$。对$p > 2$，它是
$$ \Big( 1 - \frac1p \Big)^2 \Big( 1 + \frac2{p - 2} \Big) = \frac{(p - 1)^2}{p(p - 2)} = \Big( 1 - \frac1{(p - 1)^2} \Big)^{-1} . $$
所以$G = \frac1{2C_2}$和$L \sim \frac{\log^2 Q}{4C_2}$。
2. 设$Q = \lfloor \frac{\sqrt x}{\log x} \rfloor$。则$Q^2 = o(x)$和$\log Q \sim \frac12 \log x$，所以$L \sim \frac{\log^2 x}{16 C_2}$。孪生素数的个数至多为
$$ Q + \frac{x + Q^2}L = (1 + o(1)) \frac{16 C_2 x}{\log^2 x} = (8 + o(1)) \, \frac{2C_2 x}{\log^2 x} . $$
第一项计数不超过$Q$的素数，所以可以用$\pi(Q)$代替$Q$。对于$x = 10^6$，最好的$Q$给出上界 41868.0，而猜想的值是 6917.5。商为 6.1。极限 8 仍很遥远，因为$L$有一个数量级为$\log Q$的第二项。
:::

::: solution exr:anls-linnik-note
1. 用@thm:anls-sieve，取$N = X$和$Q = \lfloor \sqrt X \rfloor$；对$Y$类素数用$\nu(p) = f(p)$，对其余素数用$\nu(p) = 0$。对$Y$类素数，$\frac{f(p)}{p - f(p)} \ge \frac{f(p)}p \ge \tau$。所以$L \ge Y\tau$，且$Z \le \frac{2X}{Y\tau}$。
2. 这一部分是阅读任务。注释中的常数$20\pi$和$\tau$的指数都不是最优的，但思想在那里：有许多和不可能在有理点上都很大。对于$\tau = \frac12$，两个界有相同的数量级。这正是林尼克求最小非剩余所需的情形。
:::

::: solution exr:anls-random-points
1. 设$\alpha_r = \frac rR$。由$e(\frac{br}R)$的正交性，有$\sum_r |S(\frac rR)|^2 = R \sum_{b \bmod R} \big| \sum_{n \equiv b} a_n \big|^2$。区间中模$R$的每个剩余类至多有$\lceil \frac NR \rceil$个元素，并且某个剩余类恰好有这么多元素。所以柯西-施瓦茨不等式给出常数$R \lceil \frac NR \rceil$，当该类上$a_n = 1$而其余为 0 时取等号。
2. 该程序对每个$R$抽取 50 组随机点，种子为 7，并取@alg:anls-best-constant的平均值。

| $R$ | 随机点，$\Delta$的平均值 | 等间距点 |
| --- | --- | --- |
| 10 | 46.25 | 20 |
| 20 | 67.29 | 20 |
| 40 | 102.51 | 40 |

两个随机点往往比$\frac1N$近得多，此时它们的和几乎相同。所以随机点的常数要大 2 到 4 倍。最小距离起关键作用，如@thm:anls-additive所示。程序在`examples/T3/largesieve/constant.go`中。
:::

::: solution exr:anls-lean
我们取$a_n = \overline{\sum_r c_{rn} b_r}$，并遵循@lem:anls-duality的证明。步骤`h1`、`h2`和`h3`分别是交换两个求和、三角不等式和柯西-施瓦茨不等式。假设$0 \le \Delta$在情形$E = 0$中需要用到。另一个方向是转置矩阵`fun n r => c r n`的同一个定理。

```lean
import Mathlib

open Finset ComplexConjugate

/-- One direction of the duality principle. -/
theorem duality {ι κ : Type*} [Fintype ι] [Fintype κ] (c : ι → κ → ℂ) (Δ : ℝ) (hΔ : 0 ≤ Δ)
    (h : ∀ a : κ → ℂ, ∑ r, ‖∑ n, c r n * a n‖ ^ 2 ≤ Δ * ∑ n, ‖a n‖ ^ 2) (b : ι → ℂ) :
    ∑ n, ‖∑ r, c r n * b r‖ ^ 2 ≤ Δ * ∑ r, ‖b r‖ ^ 2 := by
  set a : κ → ℂ := fun n => conj (∑ r, c r n * b r) with ha
  set E : ℝ := ∑ n, ‖∑ r, c r n * b r‖ ^ 2 with hE
  have hE0 : 0 ≤ E := sum_nonneg fun _ _ => sq_nonneg _
  have haE : ∑ n, ‖a n‖ ^ 2 = E :=
    sum_congr rfl fun n _ => by rw [show ‖a n‖ = ‖∑ r, c r n * b r‖ from RCLike.norm_conj _]
  -- exchange the two sums
  have h1 : (E : ℂ) = ∑ r, b r * ∑ n, c r n * a n := by
    have : (E : ℂ) = ∑ n, a n * ∑ r, c r n * b r := by
      rw [hE]
      push_cast
      exact sum_congr rfl fun n _ => (Complex.conj_mul' _).symm
    rw [this]
    simp_rw [mul_sum]
    rw [sum_comm]
    exact sum_congr rfl fun r _ => sum_congr rfl fun n _ => by ring
  -- the triangle inequality, then Cauchy and Schwarz
  have h2 : E ≤ ∑ r, ‖b r‖ * ‖∑ n, c r n * a n‖ := by
    calc E = ‖(E : ℂ)‖ := by rw [Complex.norm_real, Real.norm_of_nonneg hE0]
      _ ≤ ∑ r, ‖b r * ∑ n, c r n * a n‖ := by rw [h1]; exact norm_sum_le _ _
      _ = _ := by simp only [norm_mul]
  have h3 : E ^ 2 ≤ (∑ r, ‖b r‖ ^ 2) * (Δ * E) := by
    calc E ^ 2 ≤ (∑ r, ‖b r‖ * ‖∑ n, c r n * a n‖) ^ 2 := by gcongr
      _ ≤ (∑ r, ‖b r‖ ^ 2) * ∑ r, ‖∑ n, c r n * a n‖ ^ 2 := sum_mul_sq_le_sq_mul_sq _ _ _
      _ ≤ _ := by
        have := h a
        rw [haE] at this
        gcongr
  rcases hE0.eq_or_lt with h0 | h0
  · rw [← h0]
    exact mul_nonneg hΔ (sum_nonneg fun _ _ => sq_nonneg _)
  · nlinarith
```
:::
