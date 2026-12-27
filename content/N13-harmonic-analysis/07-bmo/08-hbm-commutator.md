---
title: 交换子
---

乘以$b$并应用$T$时，顺序有多大影响？对$T = H$，差的核是$\frac1\pi \cdot \frac{b(x) - b(y)}{x - y}$。差有界的充要条件是$b \in \mathrm{BMO}$。

设$T$是 Calderón-Zygmund 算子，且$b \in \mathrm{BMO}(\mathbb{R}^n)$。设$L^\infty_c$是有界函数$f$的空间，这些函数在有界集外为$0$。**与函数$b$的交换子**是
$$ [b, T] f = b \, Tf - T(b f) \qquad (f \in L^\infty_c) . $$ {#eq:hbm-commutator}
由@cor:hbm-lp-norms，对每个立方体有$b f \in L^m$和$b \in L^m$，对所有$m < \infty$成立。所以$T(bf)$和$Tf$都在$L^2$中，且$[b, T] f$局部可积。对常数$c$，有$[b + c, T] = [b, T]$。

::: example ex:hbm-commutator-x (乘以$x$)
设 $n = 1$、$b(x) = x$ 和 $T = H$。积分 @eq:hht-pointwise 的 $x Hf(x)$ 与 $H(y f)(x)$ 之差为
$$ [b, H] f(x) = \lim_{\varepsilon \to 0} \frac1\pi \int_{|x - y| > \varepsilon} \frac{x - y}{x - y} \, f(y) \, dy = \frac1\pi \int f \, dy . $$ {#eq:hbm-commutator-x}
核是常数$\frac1\pi$，结果是常值函数。所以与$x$的交换子对任何满足$p < \infty$的$L^p$都无界。函数$x$不属于 BMO。
:::

::: lemma lem:hbm-commutator-sharp (逐点估计) {lean="none: new; Mathlib has no singular integrals and no sharp function"}
设$T$是 Calderón-Zygmund 算子，常数为$A$和$\delta$，并设$b \in \mathrm{BMO}(\mathbb{R}^n)$和$1 < s < \infty$。设$M_s g = (M |g|^s)^{1/s}$。存在只依赖于$n$、$\delta$和$s$的$C$，使得对所有$f \in L^\infty_c$和所有$x$，
$$ ([b, T] f)^\#(x) \le C \, \lVert b \rVert_{\mathrm{BMO}} \, \big( M_s(Tf)(x) + A \, M_s f(x) \big) . $$ {#eq:hbm-commutator-sharp}
:::

::: proof
设$Q$是立方体，满足$x \in Q$，中心为$z$。设$Q^* = 2 \sqrt n \, Q$如 7.4 节，并设$\beta = b_{Q^*}$。由于$[b, T] = [b - \beta, T]$，有$[b, T] f = g_1 - g_2 - g_3$，其中$g_1 = (b - \beta) \, Tf$、$g_2 = T((b - \beta) f 1_{Q^*})$、$g_3 = T((b - \beta) f 1_{\mathbb{R}^n \setminus Q^*})$。对常数$c$，我们估计$|g_1|$、$|g_2|$和$|g_3 - c|$在$Q$上的平均值。然后由@eq:hbm-any-constant得结论。由@cor:hbm-lp-norms，$|b - \beta|^m$在$Q$和$Q^*$上的平均值至多为$C_m \lVert b \rVert_{\mathrm{BMO}}^m$。立方体$Q$和$2^k Q^*$位于以$x$为心的、大小相当的球内。所以$|g|^s$在它们各自上的平均值至多为$C \, M_s g(x)^s$。

*项$g_1$。* 由 Hölder 不等式，取$s'$和$s$，$|g_1|$在$Q$上的平均值至多为$C \lVert b \rVert_{\mathrm{BMO}} \, M_s(Tf)(x)$。

*项$g_2$。* 设$q = \frac{1 + s}{2}$，则$1 < q < s$，并设$\frac1q = \frac1m + \frac1s$。由@eq:hcz-weak-lp，算子$T$在$L^q$上有界，常数为$CA$。所以$|g_2|$在$Q$上的平均值至多为
$$ |Q|^{-1/q} \lVert g_2 \rVert_q \le C A \, |Q|^{-1/q} \Big( \int_{Q^*} |b - \beta|^q |f|^q \, dy \Big)^{1/q} \le C' A \, \lVert b \rVert_{\mathrm{BMO}} \, M_s f(x) , $$
由指数为 $\frac mq$ 和 $\frac sq$ 的霍尔德不等式可得。

$g_3$项。设$c = \int_{\mathbb{R}^n \setminus Q^*} K(z, y) (b(y) - \beta) f(y) \, dy$。由于$f \in L^\infty_c$，此级数收敛。由@prop:hcz-kernel-formula及@def:hcz-kernel的条件3，几乎每一个$w \in Q$满足
$$ |g_3(w) - c| \le A \Big( \frac{\sqrt n \, \ell(Q)}{2} \Big)^\delta \int_{\mathbb{R}^n \setminus Q^*} \frac{|b(y) - \beta| \, |f(y)|}{|y - z|^{n+\delta}} \, dy . $$
在$2^{k+1} Q^* \setminus 2^k Q^*$上我们有$|y - z| \ge 2^k \sqrt n \, \ell(Q)$。因此右边至多为
$$ C A \sum_{k=0}^\infty 2^{-k \delta} \, \frac{1}{|2^{k+1} Q^*|} \int_{2^{k+1} Q^*} |b - \beta| \, |f| \, dy . $$
由@eq:hbm-drift，$b_{2^{k+1} Q^*}$和$\beta$至多相差$2^n (k + 1) \lVert b \rVert_{\mathrm{BMO}}$。由霍尔德不等式，$k$阶平均值至多为$C (k + 2) \, \lVert b \rVert_{\mathrm{BMO}} \, M_s f(x)$。对$k$求和收敛。
:::

::: theorem thm:hbm-commutator (与BMO函数的交换子) {lean="none: new; Mathlib has no singular integrals and no BMO"}
设$T$为具有常数$A$和$\delta$的Calderón-Zygmund算子，设$b \in \mathrm{BMO}(\mathbb{R}^n)$和$1 < p < \infty$。存在$C$，它仅依赖于$n$、$\delta$和$p$，使得
$$ \lVert [b, T] f \rVert_p \le C A \, \lVert b \rVert_{\mathrm{BMO}} \lVert f \rVert_p \qquad (f \in L^\infty_c) . $$ {#eq:hbm-commutator-bound}
所以$[b, T]$有且仅有一个有界延拓到$L^p(\mathbb{R}^n)$，且具有相同的上界。
:::

要使用@thm:hbm-fefferman-stein，我们必须首先知道$[b, T] f$属于某个$L^{p_0}$，且$p_0 \le p$。因此我们从有界$b$开始。

::: proof
*有界 $b$.* 设 $f \in L^\infty_c$ 和 $s = \frac{1 + p}{2}$，因此 $1 < s < p$。由于 $f$ 和 $bf$ 在 $L^p$ 中，@eq:hcz-weak-lp 表明 $[b, T] f \in L^p$。所以 @thm:hbm-fefferman-stein 结合 $p_0 = p$ 和 @lem:hbm-commutator-sharp 得到
$$ \lVert [b, T] f \rVert_p \le C \lVert ([b, T] f)^\# \rVert_p \le C' \lVert b \rVert_{\mathrm{BMO}} \big( \lVert M_s(Tf) \rVert_p + A \lVert M_s f \rVert_p \big) . $$
由于$\frac ps > 1$，极大函数定理给出$\lVert M_s g \rVert_p = \lVert M |g|^s \rVert_{p/s}^{1/s} \le C'' \lVert g \rVert_p$。由$\lVert Tf \rVert_p \le CA \lVert f \rVert_p$可得@eq:hbm-commutator-bound。常数对$b$的依赖只通过$\lVert b \rVert_{\mathrm{BMO}}$。

*实数 $b$.* 设 $b_N = \max(-N, \min(b, N))$。由 @eq:hbm-lipschitz $\lVert b_N \rVert_{\mathrm{BMO}} \le 2 \lVert b \rVert_{\mathrm{BMO}}$。当 $bf \in L^2$时，控制收敛定理给出 $b_N f \to b f$ 在 $L^2$中。因此 $T(b_N f) \to T(b f)$ 在 $L^2$中成立，且对某个子列几乎处处成立。此外，在每一点上 $b_N \, Tf \to b \, Tf$。所以 $[b_N, T] f \to [b, T] f$ 对该子列几乎处处成立，且 Fatou 引理给出 @eq:hbm-commutator-bound，其常数为原来的两倍。

*复数 $b$.* $\operatorname{Re} b$ 和 $\operatorname{Im} b$ 的半范数至多为 $\lVert b \rVert_{\mathrm{BMO}}$。将这两个上界相加。空间 $L^\infty_c$ 在 $L^p$ 中是稠密的，因此 @thm:cmpl-extension 给出了延拓。
:::

$b \in \mathrm{BMO}$的条件也是必要的。对于$H$，这可由@eq:hbm-commutator-x得出。

::: proposition prop:hbm-commutator-converse (希尔伯特变换的逆命题) {lean="none: new; Mathlib has no Hilbert transform"}
设$b \in L^1_{\mathrm{loc}}(\mathbb{R})$和$B_0 \ge 0$对所有$f \in L^\infty_c$成立$\lVert b \, Hf - H(bf) \rVert_2 \le B_0 \lVert f \rVert_2$。则$b \in \mathrm{BMO}(\mathbb{R})$和$\lVert b \rVert_{\mathrm{BMO}} \le \frac{\pi}{\sqrt 3} B_0$。
:::

这里$bf \in L^1$，而$H(bf)$是第三章中几乎处处定义的函数。证明是@exr:hbm-commutator-converse。在$\mathbb{R}^n$中，若$b$与所有里斯变换的交换子在$L^2$上有界，则同样成立@coifmanrochbergweiss1976。

## VMO 与紧致交换子

对于$b \in C_c^\infty$，交换子是紧的，对这些函数的闭包也是如此。

::: definition def:hbm-vmo (消失的平均振荡) {lean="none: Mathlib has no functions of bounded mean oscillation"}
空间 **VMO**，或 $\mathrm{VMO}(\mathbb{R}^n)$，是 $C_c^\infty(\mathbb{R}^n)$在 $\mathrm{BMO}(\mathbb{R}^n)$中的闭包。其元素具有 **消失的平均振荡**。
:::

设 $g$ 连续且具有紧支集，设 $\varphi_\varepsilon$ 为磨光函数。则 $g * \varphi_\varepsilon \in C_c^\infty$，且它一致收敛到 $g$，因为 $g$ 是一致连续的。所以 $g \in \mathrm{VMO}$。对于 $b \in \mathrm{VMO}$，其在 $Q$ 上的平均振荡在三种情形下趋于 $0$：当 $\ell(Q) \to 0$ 时，当 $\ell(Q) \to \infty$ 时，以及对于固定大小的立方体当它们移至无穷远时。每个极限对其余的 $Q$ 数据都是一致的。对于 $b \in C_c^\infty$，其平均振荡至多为 $\sqrt n \, \ell(Q) \sup |\nabla b|$，且至多为 $2 \lVert b \rVert_1 / |Q|$，而在支集外的立方体上为 $0$。在 BMO 中的逼近可推出对所有 $b \in \mathrm{VMO}$ 的结论。反之，在 BMO 中具有这三种极限的函数属于 VMO@uchiyama1978。

::: pitfall
在萨拉森的论文及其他书籍中，VMO 指的是具有第一个极限的较大空间@sarason1975。在$\mathbb{R}^n$处，这两个空间是不同的。函数$\sin x$是有界的且一致连续的，因此它在小区间上的平均振荡很小。但令$g \in C_c^\infty(\mathbb{R})$，并取一个长度为$2\pi$的区间，其中$g = 0$。在此区间上，函数$\sin x - g$的平均振荡为$\frac{1}{2\pi} \int_0^{2\pi} |\sin x| \, dx = \frac2\pi$。因此，函数$\sin x$到$C_c^\infty$在 BMO 中的距离至少为$\frac2\pi$。
:::

::: example ex:hbm-vmo (每个空格填一个函数)
*有界但不属于VMO。* 设 $f(x) = \sin(\log |x|)$。对于 $r = e^{-2\pi k}$，我们有 $f(rx) = f(x)$。因此在 $(0, r)$ 上的平均振荡对所有 $k$ 都是同一个数值，而这并非 $0$。由于 $r \to 0$，$f$ 不属于 VMO。

*在VMO中且无界。* 设$L(x) = \log \frac{1}{|x|}$，且设$f = \log L$在$|x| < \frac1e$处，其余区域为$f = 0$。对于$N > 0$，设$f_N = \min(f, N)$。这是一个具有紧支集的连续函数，因此$f_N \in \mathrm{VMO}$。由$\Lambda = e^N$可得$f - f_N = \kappa(L)$，其中$\kappa(s) = \max(\log \frac s\Lambda, 0)$在$s > 0$处成立，$\kappa(s) = 0$在$s \le 0$处成立。函数$\kappa$在$s > \Lambda$处的斜率为$\frac1s \le \frac1\Lambda$，在$s < \Lambda$处的斜率为$0$。因此@eq:hbm-lipschitz给出$\lVert f - f_N \rVert_{\mathrm{BMO}} \le \frac2\Lambda \lVert \log |x| \rVert_{\mathrm{BMO}} \to 0$，且$f \in \mathrm{VMO}$。
:::

@fig:hbm-spaces展示了这两个函数以及另外两个函数。

::: figure fig:hbm-spaces {fig=n13-hbm-spaces width=0.95}
立方体上的限制空间$(-1, 1)^n$，每个空格中有一个函数。$L^\infty$与VMO包含于BMO中，且彼此不包含。BMO包含于立方体的$L^p$中，对每个$p < \infty$而言。函数$\log \log \frac{1}{|x|}$被替换成$0$，用于$|x| \ge \frac1e$，如@ex:hbm-vmo所示。
:::

::: corollary cor:hbm-compact (紧交换子) {lean="none: new; Mathlib has no singular integrals and no VMO"}
设$T$为一个Calderón-Zygmund算子，设$b \in \mathrm{VMO}(\mathbb{R}^n)$和$1 < p < \infty$。则$[b, T]$是$L^p(\mathbb{R}^n)$上的紧算子。
:::

::: proof
*约化。* 设 $b_i \in C_c^\infty$ 且 $b_i \to b$ 属于 BMO。由 @thm:hbm-commutator，在 $L^p$ 的算子范数下 $[b_i, T] \to [b, T]$。由 @prop:fred-ideal，紧算子的极限是紧的。因此设 $b \in C_c^\infty$，并设 $G = \sup |\nabla b|$。

*核。* 我们证明对于 $f \in L^\infty_c$ 和几乎每一个 $x$
$$ [b, T] f(x) = \int k(x, y) f(y) \, dy , \qquad k(x, y) = (b(x) - b(y)) \, K(x, y) . $$ {#eq:hbm-commutator-kernel}
积分绝对收敛，因为 $|k(x, y)| \le G A \, |x - y|^{1 - n}$。设 $Df$ 为两边之差。将 $\mathbb{R}^n$ 分成边长为 $h$ 的立方体 $P$。我们对 $f 1_{\mathbb{R}^n \setminus 3P}$ 和 $b f 1_{\mathbb{R}^n \setminus 3P}$ 应用 @prop:hcz-kernel-formula。这在 $P$ 上几乎处处给出 $D(f 1_{\mathbb{R}^n \setminus 3P}) = 0$。因此 $Df = D(f 1_{3P})$ 在此处成立。从 $b$ 中减去它在 $P$ 中心处的值，并不改变 @eq:hbm-commutator-kernel 的两边。这样之后，$|b| \le C G h$ 在 $3P$ 上成立。因此，$T$ 在 $L^2$ 上的界，与 @prop:hip-schur 在 $P \times 3P$ 上关于 $k$ 的估计，共同给出 $\lVert Df \rVert_{L^2(P)} \le C G A h \, \lVert f 1_{3P} \rVert_2$。将所有 $P$ 的平方相加。除去零测集外，每个点至多属于 $3^n$ 个立方体 $3P$，所以 $\lVert Df \rVert_2 \le C' G A h \, \lVert f \rVert_2$。这对所有 $h > 0$ 成立，因此 $Df = 0$。

*核的三个部分。* 设 $0 < \varepsilon < 1 < R$，并记 $k = k_1 + k_2 + k_3$ 为分别满足 $|x - y| \le \varepsilon$、$|x - y| > R$ 和 $\varepsilon < |x - y| \le R$ 的各部分之和。函数 $|k_1|$ 在 $x$ 上或在 $y$ 上的积分至多为 $C G A \varepsilon$。由 @prop:hip-schur，核为 $k_1$ 的算子在 $L^p$ 上的范数至多为这个值。

对于$k_2$我们使用$|k_2| \le A |x - y|^{-n} (|b(x)| + |b(y)|)$。$|w|^{-n}$在$L^m(|w| > R)$中的范数是$C_m R^{-n/m'}$。因此，由霍尔德不等式和闵可夫斯基不等式可知，核为$k_2$的算子的范数至多为$C A \, (R^{-n/p} \lVert b \rVert_p + R^{-n/p'} \lVert b \rVert_{p'})$。

函数 $k_3$ 有界，且对于某个立方体 $E$，在 $E \times E$ 之外为 $0$。设 $m = \max(p, p')$。若一个核函数 $a$ 在 $E \times E$ 之外为 $0$，则由霍尔德不等式，其算子在 $L^p$ 上的范数至多为 $C_E \lVert a \rVert_{L^m(E \times E)}$。由 @thm:lsp-dense，在 $L^m(E \times E)$ 中存在阶梯函数 $a_i \to k_3$。阶梯函数是有限个乘积 $u(x) v(y)$ 之和，因此其算子具有有限秩，是紧的。故核为 $k_3$ 的算子是紧的。

所以 @eq:hbm-commutator-kernel 在 $L^p$ 上定义了一个有界算子，并且是 $[b, T]$ 的延拓。当 $\varepsilon \to 0$ 和 $R \to \infty$ 时，核为 $k_3$ 的算子在范数意义下收敛于它。因此它是紧的。
:::

对于更大的空间，这个推论不成立。设$b(x) = \sin x$。由于$b$具有周期$2\pi$，且$H$与平移可交换，因此$[b, H]$与平移$2 \pi$可交换。它不是$0$由@prop:hbm-commutator-converse引起的，因为$\lVert b \rVert_{\mathrm{BMO}} > 0$。设$f \in L^\infty_c$与$g = [b, H] f \ne 0$，并设$f_k(x) = f(x - 2 \pi k)$。序列$(f_k)$在$L^p$中有界，且$[b, H] f_k = g(\cdot - 2\pi k)$。对于$|k - l| \to \infty$，$g(\cdot - 2 \pi k) - g(\cdot - 2 \pi l)$在$L^p$中的范数趋于$2^{1/p} \lVert g \rVert_p$。因此没有子列收敛，故$[b, H]$不是紧的。

依照我们所使用的VMO定义，@cor:hbm-compact的逆命题成立：如果$[b, H]$在$L^2(\mathbb{R})$上是紧的，则$b \in \mathrm{VMO}(\mathbb{R})$[@uchiyama1978]。@exr:hbm-compact-converse证明了三个极限。

::: check chk:hbm-commutator
1. $[b, T]$对于$T = I$是什么？这与@lem:hbm-commutator-sharp一致吗？
2. 为何@thm:hbm-commutator的证明从有界$b$开始？
3. 证明$\log |x|$不在$\mathrm{VMO}(\mathbb{R})$中。
:::
