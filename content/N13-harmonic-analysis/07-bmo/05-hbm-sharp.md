---
title: 锐函数
---

::: definition def:hbm-sharp (锐极大函数) {lean="none: Mathlib has no sharp maximal function"}
对于$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$，**锐极大函数**为
$$ f^\#(x) = \sup_{Q \ni x} \frac{1}{|Q|} \int_Q |f - f_Q| \, dy , $$ {#eq:hbm-sharp}
其中$Q$遍历包含$x$的所有立方体。
:::

振荡均值是立方体的连续函数，因此开立方体具有相同的上确界。故集合$\{f^\# > \alpha\}$是开集，且$f^\#$是可测的。由定义得$\lVert f^\# \rVert_\infty = \lVert f \rVert_{\mathrm{BMO}}$，以及$(f + g)^\# \le f^\# + g^\#$。$|f - f_Q|$的平均值至多是$|f|$平均值的两倍，且包含点$x$的立方体位于以$x$为中心、半径为$\sqrt n \, \ell(Q)$的球内。所以
$$ f^\#(x) \le C_n \, Mf(x) , \qquad \lVert f^\# \rVert_p \le C_{n, p} \lVert f \rVert_p \quad (1 < p \le \infty) $$ {#eq:hbm-sharp-upper}
由@prop:ldiff-maximal-lp。

对于$p = 1$，没有这样的上界。设$f = 1_{[0, 1]}$是直线上的函数。当$x > 2$时，在$[0, x]$上的平均振荡给出$f^\#(x) \ge \frac2x (1 - \frac1x)$，因此$f^\# \notin L^1$。

我们想要@eq:hbm-sharp-upper的逆命题：用$f^\#$来界住$f$。它对所有$f$都不能成立，因为当$f = 1$时，有$f^\# = 0$和$M_d f = 1$。因此，$f$在无穷远处必须在某种意义下很小；只要对某个有限的$p_0$有$f \in L^{p_0}$就够了。

## 好 λ 不等式

::: lemma lem:hbm-good-lambda (好 λ 不等式) {lean="none: new; Mathlib has neither function"}
设 $1 \le p_0 < \infty$ 和 $f \in L^{p_0}(\mathbb{R}^n)$。对所有 $\alpha > 0$ 和 $\gamma > 0$
$$ |\{ M_d f > 2 \alpha , \ f^\# \le \gamma \alpha \}| \le 2^n \gamma \, |\{ M_d f > \alpha \}| . $$ {#eq:hbm-good-lambda}
:::

这是一个**好 λ 不等式**；这里的名字来自字母$\lambda$，它常用来表示高度。它说的是：在$f^\#$很小的地方，$M_d f$很少会翻倍。

::: proof
由霍尔德不等式可知，$|f|$在$Q$上的平均值至多为$|Q|^{-1/p_0} \lVert f \rVert_{p_0}$，且当立方体足够大时，该值趋近于$0$。因此，每个$|f|$在$\alpha$以上的平均值所对应的dyadic立方体都包含在一个最大立方体中。设$Q_1, Q_2, \dots$为这些最大立方体。它们互不相交，其并集为$\{M_d f > \alpha\}$。未选择$Q_j$的父立方体$Q_j'$，所以$|f|$在其上的平均值至多为$\alpha$。故$|f_{Q_j'}| \le \alpha$。

设 $E_j$ 为 $Q_j$ 中满足 $M_d f > 2\alpha$ 且 $f^\# \le \gamma \alpha$ 的部分。若 $E_j$ 为空集，则 $Q_j$ 无需证明。设 $x \in E_j$。存在一个二进制立方体 $R$，满足 $x \in R$，且其上 $|f|$ 的平均值大于 $2 \alpha$。该立方体位于一个最大立方体中，因此 $R \subseteq Q_j$。因此，$|f - f_{Q_j'}|$ 在 $R$ 上的平均值大于 $\alpha$。所以 $M_d g_j > \alpha$ 在 $E_j$ 上成立，其中满足 $g_j = (f - f_{Q_j'}) 1_{Q_j}$。在 @eq:hmx-dyadic-weak 条件下。
$$ |E_j| \le \frac1\alpha \int_{Q_j} |f - f_{Q_j'}| \, dy \le \frac{2^n |Q_j|}{\alpha} \cdot \frac{1}{|Q_j'|} \int_{Q_j'} |f - f_{Q_j'}| \, dy \le \frac{2^n |Q_j|}{\alpha} \, f^\#(x) \le 2^n \gamma \, |Q_j| . $$
由于$\{M_d f > 2 \alpha\} \subseteq \bigcup_j Q_j$，对$j$求和即得结论。
:::

::: theorem thm:hbm-fefferman-stein (Fefferman-Stein 不等式) {lean="none: new; Mathlib has no sharp maximal function"}
设$1 < p < \infty$，并设$f \in L^{p_0}(\mathbb{R}^n)$，其中某个$p_0$满足$1 \le p_0 \le p$。则
$$ \lVert f \rVert_p \le \lVert M_d f \rVert_p \le 2^{p + n + 3} \, \lVert f^\# \rVert_p . $$ {#eq:hbm-fefferman-stein}
特别地，如果右边有限，则$f \in L^p$。
:::

::: proof
第一个不等式成立，因为$|f| \le M_d f$几乎处处成立（@prop:ldiff-nicely）。对于$N > 0$，令$I_N = \int_0^N p \alpha^{p-1} \, |\{ M_d f > \alpha \}| \, d\alpha$。它是有限的。当$p_0 = p$时，它至多为$\lVert M_d f \rVert_p^p$，并且@eq:hmx-dyadic-lp适用。当$p_0 < p$时，@thm:hmx-dyadic的两部分给出$|\{M_d f > \alpha\}| \le C \alpha^{-p_0} \lVert f \rVert_{p_0}^{p_0}$，且$\alpha^{p - 1 - p_0}$在$0$附近可积。

由@lem:hbm-good-lambda，$|\{ M_d f > 2\alpha \}| \le 2^n \gamma \, |\{ M_d f > \alpha \}| + |\{ f^\# > \gamma \alpha \}|$。两边乘以$p \alpha^{p-1}$，并在$(0, N)$上积分。左边令$\beta = 2 \alpha$。因此
$$ 2^{-p} I_{2N} \le 2^n \gamma \, I_N + \gamma^{-p} \lVert f^\# \rVert_p^p \le 2^n \gamma \, I_{2N} + \gamma^{-p} \lVert f^\# \rVert_p^p . $$
取$\gamma = 2^{-p-n-1}$。则右边的第一项为$\frac12 2^{-p} I_{2N}$。它是有限的，所以可以把它减掉，得到$I_{2N} \le 2 \cdot 2^p \gamma^{-p} \lVert f^\# \rVert_p^p$。令$N \to \infty$，得到$\lVert M_d f \rVert_p \le 2^{1/p} \cdot 2 \cdot 2^{p+n+1} \lVert f^\# \rVert_p$，且$2^{1/p} \le 2$。
:::

减法是唯一需要$I_{2N} < \infty$的地方。当$f = 1$时，所有$I_N$都是无穷大。两个证明都只用到二进立方体上的平均振荡。因此，@eq:hbm-fefferman-stein对更小的函数也成立，其中$Q$遍历包含$x$的二进立方体。

## $L^2$与 BMO 之间的插值

::: theorem thm:hbm-interpolation (与 BMO 的插值) {lean="none: new; Mathlib has no BMO"}
设$T$是作用于$L^2(\mathbb{R}^n)$上的线性算子，设$A_2$、$A_\infty > 0$满足
$$ \lVert Tf \rVert_2 \le A_2 \lVert f \rVert_2 \quad (f \in L^2) , \qquad \lVert Tf \rVert_{\mathrm{BMO}} \le A_\infty \lVert f \rVert_\infty \quad (f \in L^2 \cap L^\infty) . $$
设 $2 < p < \infty$。存在 $C$，其仅依赖于 $n$ 和 $p$，且
$$ \lVert Tf \rVert_p \le C A_2^{2/p} A_\infty^{1 - 2/p} \, \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) . $$ {#eq:hbm-interpolation}
因此，从$L^2 \cap L^p$到$L^p(\mathbb{R}^n)$，$T$有且仅有一个连续延拓，且界不变。
:::

映射$f \mapsto (Tf)^\#$不是线性的，而是次线性的。我们为它重复马尔钦斯基定理的证明，因为$T$并未在整个$L^\infty$上都有定义。

::: proof
设$f \in L^2 \cap L^p$和$\alpha > 0$。设$\beta = \frac{\alpha}{2 A_\infty}$，设$g = f$，其中当$|f| > \beta$时取这个值，在$g = 0$处取另一值，并设$h = f - g$。两者都属于$L^2$，且$|h| \le \beta$。因此$(Th)^\# \le \lVert Th \rVert_{\mathrm{BMO}} \le A_\infty \beta = \frac\alpha2$。由$(Tf)^\# \le (Tg)^\# + (Th)^\#$，对$p = 2$有@eq:hbm-sharp-upper，由此得
$$ |\{ (Tf)^\# > \alpha \}| \le |\{ (Tg)^\# > \tfrac\alpha2 \}| \le \frac{4}{\alpha^2} \, C_{n,2}^2 A_2^2 \int_{\{ 2 A_\infty |f| > \alpha \}} |f|^2 \, dx . $$
我们乘上$p \alpha^{p-1}$，再积分，并用托内利定理。由于$p > 2$，
$$ \lVert (Tf)^\# \rVert_p^p \le 4p \, C_{n,2}^2 A_2^2 \int |f|^2 \int_0^{2 A_\infty |f|} \alpha^{p-3} \, d\alpha \, dx = \frac{4p}{p - 2} \, C_{n,2}^2 A_2^2 (2 A_\infty)^{p-2} \lVert f \rVert_p^p . $$
函数$Tf$属于$L^2$，且$2 \le p$。因此，取$p_0 = 2$的@thm:hbm-fefferman-stein适用于$Tf$，得到@eq:hbm-interpolation。空间$L^2 \cap L^p$在$L^p$中稠密，而@thm:cmpl-extension给出了延拓。
:::

对卡拉德隆-齐格蒙德算子$T$，关于$L^2$的界是其定义的一部分，而@thm:hbm-singular给出了第二个界。由该定理的第2部分，这里说的是同一个函数$Tf$。因此，当$2 < p < \infty$时$T$在$L^p$上有界，由@eq:hcz-transpose可知当$1 < p < 2$时它也有界。此证明没有用到弱型$(1, 1)$。

::: check chk:hbm-sharp
1. 设$f = \log |x|$是直线上的函数。证明对$r \ne 0$有$f^\#(rx) = f^\#(x)$，并用$\lVert f \rVert_{\mathrm{BMO}}$表示，求出当$x \ne 0$时的$f^\#(x)$。为什么这不与@eq:hbm-fefferman-stein矛盾？
2. @lem:hbm-good-lambda的证明在哪里用到了母方块$Q_j'$而不是$Q_j$？
3. @thm:hbm-interpolation对恒等映射$T = I$给出什么界？
:::
