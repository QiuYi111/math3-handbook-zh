---
title: 答案与解法
---

## 自我检测

::: answer chk:bpth-opening
1. $\lvert Z \rvert$的分布和$Z \sim N(0, 1)$相同，因为$M(1) = \lvert B_1 - B_0 \rvert$。
2. 当$c = T$时，$[0, T]$上相对于$h$的最大增量与$\sqrt T \, M(h/T)$同分布。
3. 它覆盖了更大的时间集合。
:::

::: answer chk:bpth-blumenthal
1. $\{B_1 > 0\}$的概率为$\frac12$，所以由@thm:bpth-blumenthal，它不属于$\mathcal{F}_{0+}$。对连续路径，第二个事件属于$\mathcal{F}_{0+}$，因为路径到任意$\delta > 0$时的信息就决定了它。关于$-B$的事件与它互斥，概率也相同。所以该概率至多为$\frac12$，而由该定理，它等于$0$。
2. 当$t \downarrow 0$时，零点之间的值趋于$0$。靠近$0$的许多零点与一条很小的路径相配合。
3. 对于连续路径，事件 $B_1 = 0$ 成立，所以概率为 $0$。从 $B_1$ 看，$B$ 在时间 $1$ 之后的未来路径不包含它自身的 $B_1$。因此 $\mathcal{F}_{1+}$ 不独立于自身，例如 $\{B_1 > 0\} \in \mathcal{F}_{1+}$ 的概率为 $\frac12$。
:::

::: answer chk:bpth-modulus
1. $g(10^{-6}) = \sqrt{2 \cdot 10^{-6} \cdot 13.816} \approx 0.00526$，大约是 $10^{-3}$ 的 $5.3$ 倍。
2. 对这样的路径有 $M(h) / \sqrt h = (M(h)/g(h)) \sqrt{2 \log(1/h)} \to \infty$，因此对每个 $C$，$\lvert B_t - B_s \rvert \le C \lvert t - s \rvert^{1/2}$ 都不成立。
3. 第3步用了独立性。第1步把概率相加，只需知道每个增量的分布。第2步用连续性从网格时刻推广到所有时刻，第4步再用第2步。
:::

::: answer chk:bpth-lil
1. $\psi(10^6) \approx 2292$，标准差是$1000$。
2. 它利用 $-B$ 的上界，给出 $B_{q^{n-1}}$ 的一个下界。
3. 第一个是$0$，因为$\psi(t) / \sqrt{t \log t} \to 0$。第二个是$\infty$，因为$\psi(t) / \sqrt t \to \infty$。
:::

::: answer chk:bpth-nowhere
1. 是的，几乎必然成立。最大值不会在 $0$ 或 $1$ 处取到，这是 @prop:bpth-local-maxima 证明第一部分的结果。如果最大值在区间内部的 $s < t$ 处取到，就在 $[0, 1]$ 中取有理数 $a < s < b < c < t < d$。于是 $M_{a,b} = M_{c,d}$，而这是几乎必然不会发生的。
2. 设 $X \sim N(0, \sigma^2)$ 与 $Y$ 相互独立。则 $\mathbb{P}(X + Y = x)$ 是 $\mathbb{P}(X = x - y)$ 关于 $Y$ 的分布的期望，四项中的每一项都是 $0$。
3. 由对 $-B$ 的第一个回答，$B$ 的最小值只取到一次。$\lvert B \rvert$ 的最小值是 $0$，并且由 @cor:bpth-zeros-near-zero 可知它被取到无穷多次。
:::

::: answer chk:bpth-increase
1. 不对：在严格局部极小值之前，函数值更大。对 $f(t) = (t - 1)^3$，时刻 $1$ 是增点，因为 $f$ 在增大。
2. 也 $1$，因为 $-S$ 具有 $S$ 的规律。
3. 若 $S_1 > 0$，则 $k = 0$ 和 $k = 1$ 都是增点。若 $S_1 < 0$，则两个都不是。每种情况的概率都是 $\frac12$，所以期望是 $1$。
:::

::: answer chk:bpth-zeros
1. 是的。由 @thm:bpth-lil 可知，在任意大的时刻该路径都会取到高于和低于 $1$ 的值，并且对每个 $t$，$\mathbb{P}(B_t = 1) = 0$ 都成立。
2. $\frac1\pi \arctan 1 = \frac14$ 和 $\frac1\pi \arctan \sqrt 3 = \frac13$。
3. 对，条件是路径两端符号相同，且中间触及或穿过 $0$。所以每次计数至多等于含有零点的网格区间的个数。
:::

::: answer chk:bpth-variation
1. 它是$\sqrt{2/\pi} \cdot 2 \approx 1.596$。
2. 平方和至多等于最大绝对增量乘以绝对增量之和。由连续性，第一个因子趋于 $0$。若变差有限，平方和将趋于 $0$，而不是 $t$。
3. $\mathbb{E}[L_n] = 0$，因为$\Delta_k$的均值为$0$，且与$B_{t_{k-1}}$独立。$\mathbb{E}[R_n] = \mathbb{E}[L_n] + \sum_k \mathbb{E}[\Delta_k^2] = t$。
:::

## 练习题

::: solution exr:bpth-time-change
1. 对于$0 < s \le t$，协方差是$st \min(\frac1s, \frac1t) = s = \min(s, t)$。$W$在$[0, 1]$上的路径仅依赖于$B_u$的值与$u \ge 1$。
2. 设 $s \le t$。函数 $t / (1 - t)$ 递增，因此协方差为 $(1 - s)(1 - t) \frac{s}{1 - s} = s (1 - t) = \min(s, t) - st$。令 $u = t/(1 - t)$，则有 $1 - t = 1/(1 + u)$，所以 $X_t = B_u / (1 + u)$。当 $t \uparrow 1$ 时，由 @prop:brown-lln 可知 $u \to \infty$，且几乎必然 $B_u / u \to 0$。
3. 对于$s \le t$来说是$e^{-(s + t)/2} e^s = e^{-(t - s)/2}$。
:::

::: solution exr:bpth-level-sets
1. 与 @prop:bpth-zero-set 的证明一样，映射 $(t, \omega) \mapsto B_t(\omega)$ 是可测的。由托内利定理，期望测度为 $\int_0^\infty \mathbb{P}(B_t = a) \, dt = 0$，因为在 $t > 0$ 时被积函数为 $0$。
2. $B_t$的密度至多为$1/\sqrt{2 \pi t}$，因此$\mathbb{P}(\lvert B_t \rvert \le \varepsilon) \le 2\varepsilon / \sqrt{2 \pi t}$。由托内利定理可知，期望测度至多为$\frac{2 \varepsilon}{\sqrt{2\pi}} \int_0^1 t^{-1/2} \, dt = \frac{4 \varepsilon}{\sqrt{2\pi}}$。
:::

::: solution exr:bpth-absolute-increments
1. 增量是 $\sqrt{h_k} \, Z_k$，且各 $Z_k \sim N(0, 1)$ 相互独立。现在有 $\mathbb{E} \lvert Z_k \rvert = \sqrt{2/\pi}$ 和 $\operatorname{Var} \lvert Z_k \rvert = 1 - \frac2\pi$。所以均值相加得 $\sqrt{2/\pi} \sum_k \sqrt{h_k}$，方差相加得 $(1 - \frac2\pi) \sum_k h_k = (1 - \frac2\pi) t$。
2. 根据柯西-施瓦茨不等式 $\sum_k \sqrt{h_k} \le \sqrt{n \sum_k h_k} = \sqrt{nt}$，当且仅当长度相等时取等号。
3. 平均数是 $\sqrt{2/\pi} \cdot 2^{10} \approx 817.0$，标准差是 $\sqrt{1 - 2/\pi} \approx 0.603$。
:::

::: solution exr:bpth-germ-past
设 $W_t = B_{s+t} - B_s$，$D = \mathbf{1}_A - \mathbb{P}(A \mid \mathcal{F}_s)$。设 $C \in \mathcal{F}_s$，$C' \in \sigma(W)$。事件 $A \cap C$ 属于 $\mathcal{F}_{s+}$，由 @prop:bpth-markov 可知它与 $C'$ 独立。所以
$$ \mathbb{P}(A \cap C \cap C') = \mathbb{P}(A \cap C) \, \mathbb{P}(C') = \mathbb{E}\big[\mathbb{P}(A \mid \mathcal{F}_s) \mathbf{1}_C\big] \, \mathbb{P}(C') = \mathbb{E}\big[\mathbb{P}(A \mid \mathcal{F}_s) \mathbf{1}_C \mathbf{1}_{C'}\big] , $$
且 $\mathbb{E}[D \, \mathbf{1}_{C \cap C'}] = 0$。事件 $C \cap C'$构成一个 π-系统，包含 $\Omega$，并生成 $\sigma(B_t : t \ge 0)$。事件 $G$满足 $\mathbb{E}[D \, \mathbf{1}_G] = 0$，构成一个 λ-系统，因此包含所有 $\sigma(B_t : t \ge 0)$。变量 $D$对于这个 σ-代数是可测的，所以 $D = 0$几乎必然成立。设 $A' = \{\mathbb{P}(A \mid \mathcal{F}_s) = 1\} \in \mathcal{F}_s$。几乎必然有 $\mathbf{1}_A = \mathbb{P}(A \mid \mathcal{F}_s) = \mathbf{1}_{A'}$。

由 @cor:bpth-zeros-near-zero 适用于 $W$ 可知，事件 @ex:bpth-instant 的概率为 $1$。所以取 $A' = \Omega$ 即可。
:::

::: solution exr:bpth-sqrt-crossings
1. 由 @ex:bpth-sqrt 对 $B$ 和 $-B$ 成立，几乎必然地，当 $t \downarrow 0$ 时，$B_t / \sqrt t$ 的上极限是 $\infty$，下极限是 $-\infty$。固定这样一条连续路径。在 $(0, \varepsilon)$ 上，函数 $B_t / \sqrt t$ 连续，且既无上界也无下界。由介值定理，它取到每个实数值 $c$。
2. 若 $\alpha \ge \frac12$，则 $B_t / t^\alpha = t^{1/2 - \alpha} B_t / \sqrt t$，并且对 $t \le 1$ 因子至少为 $1$。所以极限仍是 $\pm \infty$，答案不变。若 $\alpha < \frac12$，则由 @cor:bpth-local-lil 可知几乎必然 $B_t / t^\alpha \to 0$。所以几乎必然地，方程对每个 $(0, \varepsilon)$ 都有解，但只有 $c = 0$ 时如此。
:::

::: solution exr:bpth-add-function
1. 设 $B + f$ 在区间 $I = [a, b]$ 上单调，其中 $a < b$。在 $I$ 上，路径是 $B = (B + f) - f$，即一个单调函数减去两个递增函数之差。这两个函数几乎处处可导（@thm:ldiff-monotone），所以路径在某些时刻可导。由 @thm:brown-nowhere-differentiable 可知，这件事的概率是 $0$。
2. 任何正长度的区间都包含一个端点为有理数的区间，所以只需考虑固定的 $I = [a, b]$。设 $A$ 为 $B_u + f(u)$ 在有理点 $u \in I$ 上递增的事件，设 $A'$ 为独立副本 $B'$ 的同样事件。在 $A \cap A'$ 上，差 $B - B'$ 是 $I$ 中有理时刻上的两个递增函数之差。所以它在有理时刻划分上的绝对增量和有界，由连续性，它在 $I$ 上的变差有限。但 $(B - B') / \sqrt 2$ 是布朗运动，几乎必然在 $I$ 上变差无穷。所以 $0 = \mathbb{P}(A \cap A') = \mathbb{P}(A)^2$。递减情形就是 $-B$ $-f$ 的递增情形。
:::

::: solution exr:bpth-exceptional-set
1. 设 $L_s(\omega)$ 为时刻 $s$ 处的上极限。由连续性，它是 $n$ 上被取有理数 $h \in (0, \frac1n)$ 上确界后再取的极限。由 @prop:bpth-zero-set 的证明，每个商关于 $(s, \omega)$ 可测，$L$ 也可测。由托内利定理，$E$ 的期望测度为 $\int_0^\infty \mathbb{P}(L_s \ne 1) \, ds = 0$。在每个局部最大值 $s$ 处有 $L_s \le 0$，因此 $E$ 包含局部最大值的时刻，而这些时刻几乎必然稠密，由 @prop:bpth-local-maxima 可得。
2. 它几乎必然是 $1$。令：$R_u = B_s - B_{s - u}$，当 $u \le s$；$R_u = B_u$，当 $u > s$。两部分在 $u = s$ 处一致，因为 $B_0 = 0$，所以 $R$ 连续。当 $u \le s < v$ 时协方差为 $s - (s - u) = u$；当 $u, v \le s$ 时协方差为 $\min(u, v)$，如 @prop:bpth-local-maxima 的证明中那样。所以 $R$ 是布朗运动，并且 @cor:bpth-local-lil 在时刻 $0$ 适用于它。
:::

::: solution exr:bpth-p-variation
当 $t$ 是 $2^{-m}$ 的倍数且 $n \ge m$ 时，归一化和有 $2^n t$ 个相互独立的项 $2^{-n} \lvert Z \rvert^p$。它的期望是 $t \, \mathbb{E} \lvert Z \rvert^p$，方差是 $2^{-n} t \operatorname{Var} \lvert Z \rvert^p$。由切比雪夫不等式和第一个博雷尔-坎特利引理，它几乎必然趋于其期望，同时对所有这些二进时间 $t$ 成立。由于 $V^p_n(t)$ 关于 $t$ 递增，所有 $t$ 的极限可像 @prop:bpth-infinite-variation 中那样得到。

所以$V^p_n(1)$的行为类似于$2^{n(1 - p/2)} \, \mathbb{E} \lvert Z \rvert^p$。几乎必然地，当$p < 2$时趋近于$\infty$，当$p = 2$时趋近于$1$，当$p > 2$时趋近于$0$。
:::

::: solution exr:bpth-tail
1. 设 $W_0 = 0$，且对所有 $t > 0$ 令 $W_t = t B_{1/t}$。这是布朗运动，且几乎必然当 $t \downarrow 0$ 时 $W_t \to 0$。从 $\Omega$ 中除去这一条件不成立的事件（它是零测集）。对 $t > 0$，变量 $B_u$、$u \ge t$ 与 $W_v$、$0 < v \le \frac1t$ 相互决定。所以 $\mathcal{T}$ 是 $W$ 的初值 σ-代数 $\mathcal{F}_{0+}$，从而 @thm:bpth-blumenthal 适用。
2. 设 $c > 0$。事件 $\{B_n > c \sqrt n \text{ for infinitely many } n\}$ 属于 $\mathcal{T}$。它的概率至少是 $\limsup_n \mathbb{P}(B_n > c \sqrt n) = \mathbb{P}(Z > c) > 0$，所以概率为 $1$。取 $c = 1, 2, \ldots$。对 $-B$ 做同样的事，就能在任意大的时刻得到负值，而不同符号之间必有零点。
3. 是的：对每个$t$，数字$n < t$无关紧要。按第2部分的论证，取$c = 0$，概率为$1$。
:::

::: solution exr:bpth-modulus-intervals
1. 设 $l = b - a$。过程 $W_u = l^{-1/2} (B_{a + lu} - B_a)$ 是布朗运动，且 $\omega_{a,b}(h) = \sqrt l \, \omega^W(h/l)$，其中 $\omega^W$ 属于 $W$ 在 $[0, 1]$ 上。由 @thm:bpth-levy-modulus，得 $\omega^W(h/l) / g(h/l) \to 1$ 几乎必然成立。且 $\sqrt l \, g(h/l) / g(h) = \sqrt{\log(l/h) / \log(1/h)} \to 1$。
2. 几乎必然地，第1部分对所有有理数$0 \le a < b$成立。设$0 \le a < b$为实数。在$[a, b]$中取有理数$a' < b'$，并取有理数$a'' < b''$，满足$0 \le a'' \le a$和$b'' \ge b$。则$\omega_{a',b'} \le \omega_{a,b} \le \omega_{a'',b''}$成立，且两个界除以$g$都趋于$1$。
3. 不对。对固定的$h$，在$[kh, (k+1)h]$（$k = 0, 1, \ldots$）上的增量相互独立，服从同一个正态分布，因此几乎必然无界。对每个$h = \frac1n$，上确界几乎必然为无穷大。
:::

::: solution exr:bpth-lil-plane
1. 对单位向量$v$，过程$\langle v, B \rangle$是高斯过程，协方差为$\min(s, t)$，路径连续，因此是布朗运动。取$v = (1, 0, \ldots, 0)$，由@thm:bpth-lil给出下界，因为$\lvert B_t \rvert \ge B^1_t$。对上界，令$0 < \eta < 1$。单位球是紧集，所以存在有限个单位向量集合$F$，使得每个单位向量$x$都能找到$v \in F$满足$\lvert x - v \rvert \le \eta$。于是$\langle v, x \rangle = 1 - \frac12 \lvert x - v \rvert^2 \ge 1 - \frac12 \eta^2$，所以$\lvert B_t \rvert \le (1 - \frac12 \eta^2)^{-1} \max_{v \in F} \langle v, B_t \rangle$。几乎必然地，该结论对这有限多个$v \in F$成立，因此上极限至多为$(1 - \frac12 \eta^2)^{-1}$。取$\eta = \frac1k$，$k = 2, 3, \ldots$
2. 几乎必然地，第1部分成立，且对单位向量的某个可数稠密子集中的所有$v$，该结论成立。设$u$为单位向量，$v$是该集合中的元素，满足$\lvert u - v \rvert \le \eta$。则$\lvert \langle u, B_t \rangle - \langle v, B_t \rangle \rvert \le \eta \lvert B_t \rvert$，所以两个上极限之差至多为$\eta$。令$\eta \to 0$。
:::

::: solution exr:bpth-distinct-maxima
1. 由@prop:bpth-local-maxima的证明，几乎必然地对所有有理数$a < b < c < d$，$M_{a,b} \ne M_{c,d}$成立。设$s < t$为局部极大值点。选取有理数$a < s < b < c < t < d$，使得在$[a, b]$上$B \le B_s$，在$[c, d]$上$B \le B_t$。则$B_s = M_{a,b} \ne M_{c,d} = B_t$。
2. 对有理数$0 < a < b$，有$M_{a,b} = B_a + (M_{a,b} - B_a)$，这是两个独立变量之和。第一个变量服从正态分布，所以$\mathbb{P}(M_{a,b} = 0) = 0$。几乎必然地，这对所有有理数$0 < a < b$成立，且每个局部极大值都是这样的$M_{a,b}$。对极小值，取$-B$。
3. 如果路径在零点$t > 0$的邻域内至少为$0$，那么$t$是局部极小值点，值为$0$。如果路径在该邻域内至多为$0$，那么$t$是局部极大值点，值为$0$。两者都与第2部分矛盾。
:::

::: solution exr:bpth-dvoretzky1961
1. 由对称性，$u_n$是$S_0, \ldots, S_n$的最大值为$0$的概率。由@thm:brown-walk-reflection，它为$\mathbb{P}(S_n = 0) + \mathbb{P}(S_n = 1)$。当$n = 2m$时，它为$\binom{2m}{m} 4^{-m}$；当$n = 2m - 1$时，它为$\binom{2m-1}{m} 2^{-(2m-1)} = \binom{2m}{m} 4^{-m}$，所以$u_{2m-1} = u_{2m}$。由@lem:markov-central-binomial，$\frac{1}{2 \sqrt m} \le u_{2m} \le \frac{1}{\sqrt{2m + 1}}$。两种情形都满足界，$u_0 = 1$也满足。
2. 当$n = 1$时，两边之差为$\frac14 (f(1) - f(-1)) (g(1) - g(-1)) \ge 0$。当$n > 1$时，固定最后一个符号。由归纳法，$\mathbb{E}[fg \mid x_n] \ge \mathbb{E}[f \mid x_n] \, \mathbb{E}[g \mid x_n]$。两个因子都是$x_n$的增函数，情形$n = 1$完成这一步。事件$\{S_j \ge 0 \text{ for } j \le l\}$与$\{S_l - S_j \ge 0 \text{ for } j \le l\}$都随步数递增。两者概率都是$u_l$，第二个由倒着读各步得到。它们的交集就是所求事件。
3. 设$K$为$S_0, \ldots, S_{2n}$的上升点个数。如同@lem:bpth-one-on-average，$k$是一个上升点，概率为$u_k u_{2n-k}$。所以
$$ \mathbb{E}[K] \le \sum_{k=0}^{2n} \frac{1}{\sqrt{(k+1)(2n-k+1)}} \le \frac{2}{\sqrt{n+1}} \sum_{k=0}^{n} \frac{1}{\sqrt{k+1}} \le 4 . $$
设$F$为第一个上升点，且$k \le n$。事件$\{F = k\}$表示：对每个$i \le k$，$S_i \le S_k$；没有$i < k$是$S_0, \ldots, S_k$的上升点；且对每个$j \ge k$，$S_j \ge S_k$。前两个条件定义了前$k$步上的事件$D_k$，最后一个条件的概率为$u_{2n-k}$。令$0 \le m \le n$。若$D_k$发生，该游走在从$k$到$k + m$期间保持在$S_k$与$S_{k+m}$之间，此后保持在$S_{k+m}$或以上，则$F = k$，且$k + m$是上升点。由第2部分，此概率至少为
$$ \mathbb{P}(D_k) \, u_m^2 \, u_{2n-k-m} \ge \mathbb{P}(D_k) \, u_m^2 \, u_{2n-k} = \mathbb{P}(F = k) \, u_m^2 . $$
对$k \le n$和$m \le n$求和。这给出$\mathbb{E}[K] \ge p_n \sum_{m=0}^{n} u_m^2 \ge \frac{p_n}{2} \sum_{m=0}^{n} \frac{1}{m+1} \ge \frac{p_n}{2} \log n$。所以$p_n \le 8 / \log n$。
4. 设事件$H$表示某个$t \in (0, \frac13]$对$B_u \le B_t$有$u \in [0, t]$，对$B_v \ge B_t$有$v \in [t, 1]$。我们证明$H$属于一个零概率事件。设$n \ge 2$和$r = \sqrt{5/(12 n)}$，并设$S_m = B_{T_m}/r$。由缩放性质，$T_m$的分布等于$r^2$乘以若干个$m$个独立的$(-1, 1)$外逃时间之和，而该外逃时间的期望为$1$（由@prop:brown-exit得出）。由大数定律，$T_n \to \frac{5}{12}$和$T_{2n} \to \frac56$在概率上趋于$n \to \infty$。因此，$T_n > \frac13$和$T_{2n} < 1$以趋于$1$的概率成立。

设这两个不等式和$H$都成立，令$x = B_t / r$。设$m$是满足$T_m \le t$的最大下标，则$m < n$。于是对$j \le m$有$S_j \le x$，对$m < j \le 2n$有$S_j \ge x$。特别地，$S_m \le x \le S_{m+1} = S_m + 1$。若$x < S_m + 1$，则当$j \le m$时，整数$S_j$不超过$S_m$，其后的整数至少为$x \ge S_m$。所以$m$是$S_0, \ldots, S_{2n}$的上升点。若$x = S_m + 1$，则$m + 1$是上升点。两种情形下，都有下标不超过$n$的上升点。所以$H$属于一个概率至多为$p_n + \mathbb{P}(T_n \le \frac13) + \mathbb{P}(T_{2n} \ge 1)$的事件，该概率趋于$0$。

对于有理数$0 \le q < q'$，平移和缩放将其推广到$[q, q']$：几乎必然地，没有任何$t \in (q, q + \frac13 (q' - q)]$在$[q, t]$上满足$B_u \le B_t$，且在$[t, q']$上满足$B_v \ge B_t$。若$t$是路径的一个增点，且具有$\varepsilon$，则选取有理数$q' \in (t, t + \varepsilon)$，再选取有理数$q \in (t - \varepsilon, t)$，使其足够接近$t$，使得$t - q \le \frac13 (q' - q)$。这是这样一个时间$t$。存在可数多个数对$(q, q')$，因此几乎必然地，路径没有增点。
:::

::: solution exr:bpth-levy1948
1. 设$x_n = \lambda \sqrt{2 n \log 2}$，$q_n = 2 \, \mathbb{P}(Z \ge x_n)$。当$n$很大时，$N_n$是$\lvert J \rvert 2^n$个独立指示变量之和，期望为$q_n$。由@lem:bpth-tails，$2^{-n \lambda^2} / (\sqrt{2\pi} \, x_n) \le q_n \le 2^{-n \lambda^2}$，所以$\frac1n \log_2 \mathbb{E}[N_n] \to 1 - \lambda^2 > 0$。$N_n$的方差至多为$\mathbb{E}[N_n]$，切比雪夫不等式给出$\mathbb{P}(\lvert N_n - \mathbb{E} N_n \rvert > \frac12 \mathbb{E} N_n) \le 4 / \mathbb{E}[N_n]$。这个和收敛。所以几乎必然地对所有足够大的$n$，$\frac12 \mathbb{E} N_n \le N_n \le \frac32 \mathbb{E} N_n$成立，从而得到极限。
2. 几乎必然地，对所有二进$J$和所有$\lambda = 1 - \frac1i$，$N_n \to \infty$，且$i = 2, 3, \ldots$成立。固定这样一条连续路径，使@thm:bpth-levy-modulus也成立，并取开区间$I \subseteq [0, 1]$。设$J_1 \subseteq I$是闭二进区间，在它上面$g(t'' - t')$随$t'' - t'$递增。给定$J_i$，存在层数至少为$i$的步$[a_i, b_i] \subseteq J_i$，满足$\lvert B_{b_i} - B_{a_i} \rvert \ge (1 - \frac{1}{i+1}) g(b_i - a_i)$。由连续性，存在闭二进区间$J_{i+1} \subseteq [a_i, b_i)$，使得对所有$s \in J_{i+1}$有$\lvert B_{b_i} - B_s \rvert \ge (1 - \frac2{i+1}) g(b_i - a_i)$。设$t$属于所有$J_i$，且$h_i = b_i - t$。则$0 < h_i \le b_i - a_i \to 0$，$\lvert B_{t + h_i} - B_t \rvert \ge (1 - \frac{2}{i+1}) g(h_i)$成立。所以在$t$处的上极限至少为$1$，由@thm:bpth-levy-modulus可知至多为$1$。每个开区间都包含这样的$t$，所以这些时刻是稠密的。
3. 这里$g(h) / \sqrt{2 h \log \log(1/h)} = \sqrt{\log(1/h) / \log \log (1/h)} \to \infty$。所以在这些时刻，$\lvert B_{t+h} - B_t \rvert / \sqrt{2 h \log \log(1/h)}$无界，@cor:bpth-local-lil的定律在那里失效。由@exr:bpth-exceptional-set对两个极限的论证，这些时刻的集合几乎必然是零测集。
:::

::: solution exr:bpth-compute
1. 对@fig:bpth-modulus的五条路径，numpy 种子从$1$到$5$，一些商为：

| 种子 | $k = 4$ | $k = 8$ | $k = 12$ | $k = 16$ | $k = 20$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $1.041$ | $1.166$ | $1.047$ | $1.064$ | $0.957$ |
| $2$ | $1.248$ | $1.048$ | $1.019$ | $0.981$ | $1.063$ |
| $3$ | $0.950$ | $1.144$ | $1.187$ | $0.994$ | $1.066$ |
| $4$ | $1.424$ | $1.138$ | $1.115$ | $1.010$ | $0.876$ |
| $5$ | $1.324$ | $1.021$ | $0.968$ | $1.016$ | $0.915$ |

2. 对$k = 20$，取$2^{20}$个独立步的最大值，且$g(h)/\sqrt h = \sqrt{40 \log 2} = 5.2655$。概率为$1 - (1 - \mathbb{P}(\lvert Z \rvert > 5.2655))^{2^{20}} = 0.136$。表中五条路径有两条超过$1$。
:::

::: solution exr:bpth-lean
第一个命题是 Mathlib 的引理。第二个是情形$c = \frac19$，其中$c^{-1/2} = 3$。

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) (c : ℝ≥0) (hc : c ≠ 0) :
    IsBrownianReal (fun t ω ↦ (√c)⁻¹ * B (c * t) ω) P :=
  hB.smul hc

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (fun t ω ↦ 3 * B (t / 9) ω) P := by
  have h := hB.smul (c := 1 / 9) (by norm_num)
  have h3 : √((1 / 9 : ℝ≥0) : ℝ) = 3⁻¹ := by
    rw [Real.sqrt_eq_iff_mul_self_eq] <;> norm_num
  convert h using 4 with t ω
  · rw [h3, inv_inv]
  · rw [one_div, div_eq_inv_mul]
```
:::

::: solution exr:bpth-median
1. 设 $q_n = \mathbb{P}(\lvert Z_1 \rvert > m_n)$。则 $(1 - q_n)^n = \frac12$，所以 $q_n = 1 - 2^{-1/n}$ 和 $n q_n \to \log 2$。
2. 我们有$m_n \to \infty$，由@lem:bpth-tails得$q_n = \sqrt{2/\pi} \; m_n^{-1} e^{-m_n^2/2} (1 + o(1))$。对第1部分取对数：$\frac12 m_n^2 + \log m_n = \log n + O(1)$。所以$m_n^2 \sim 2 \log n$和$\log m_n = \frac12 \log \log n + O(1)$。代入得$m_n^2 = 2 \log n - \log \log n + O(1)$。除以$2 \log n$并开方。
3. 对于$n = 2^{20}$我们有$\log n = 13.863$和$\log \log n = 2.629$，因此去掉最后一项的公式得到$0.953$。精确的商是$0.944$。差值$0.009$小于$1 / \log n = 0.072$。
:::

::: solution exr:bpth-sparse-lil
1. 设$\varepsilon > 0$。由@lem:bpth-tails知，对大的$n$有$\mathbb{P}(B_{t_n} > (1 + \varepsilon) \sqrt{2 t_n \log n}) \le n^{-(1 + \varepsilon)^2}$。第一Borel-Cantelli引理表明，上极限几乎必然不超过$1$；对$-B$也同样成立。为求下界，令$D_n = B_{t_n} - B_{t_{n-1}}$。这些量相互独立，方差为$t_n (1 - \theta_n)$，其中$\theta_n = t_{n-1}/t_n = 2^{-2^{n-1}} \to 0$。由@lem:bpth-tails知，存在常数$c > 0$，使得对大的$n$有$\mathbb{P}(D_n \ge \sqrt{2 (1 - \theta_n) t_n \log n}) \ge c / (n \sqrt{\log n})$。该级数发散，因此该事件几乎必然发生无穷多次。由$-B$的界可知，几乎必然地，对大的$n$有$B_{t_{n-1}} \ge -2 \sqrt{2 t_{n-1} \log n} = -2 \sqrt{\theta_n} \sqrt{2 t_n \log n}$。将两者相加。
2. 我们有 $\log \log t_n = n \log 2 + \log \log 2$，所以 $\sqrt{\log n / \log \log t_n} \to 0$。对 $B$ 和 $-B$ 应用第1部分可知，商几乎必然趋于 $0$。该定理涉及所有大的时间。路径在 $t_n$ 之间的随机时刻接近 $\psi(t)$，而稀疏序列从某个 $n$ 起几乎必然错过这些时刻。
:::
