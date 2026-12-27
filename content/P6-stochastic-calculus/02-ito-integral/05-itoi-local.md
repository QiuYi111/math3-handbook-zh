---
title: 局部鞅与半鞅
---

布朗运动不在 $\mathbb{H}^2$ 中；对任意停时 $M = B^T$，只要 $T > 1/4$，$\int_0^t e^{B_s^2} \, dB_s$ 就不在 $L^2(M)$ 中，因为对 $s \ge 1/4$，$\mathbb{E} e^{2 B_s^2} = \infty$。停止去掉了这两个极限。本节把积分推广到连续局部鞅和连续半鞅，并证明左端和收敛到该积分。

设 $M$ 是连续局部鞅，$M_0 = 0$，并设 $H$ 为循序可测过程，满足
$$ \int_0^t H_s^2 \, d\langle M \rangle_s < \infty \quad \text{for all } t, \text{ almost surely}. $$ {#eq:itoi-local-condition}
设 $T_n = \inf \{ t : |M_t| \ge n \text{ or } \int_0^t H_s^2 \, d\langle M \rangle_s \ge n \}$。这些都是停时；由 @eq:itoi-local-condition，它们递增到 $\infty$。$M^{T_n}$ 是有界鞅（@prop:qvs-supermartingale），因而属于 $\mathbb{H}^2$，且 $\lVert H \rVert_{L^2(M^{T_n})}^2 \le n$。对 $m > n$，由 @prop:itoi-stopping (3) 得 $(H \cdot M^{T_m})^{T_n} = H \cdot M^{T_n}$。所以存在唯一的连续过程 $H \cdot M$，满足
$$ (H \cdot M)^{T_n} = H \cdot M^{T_n} \quad \text{for all } n . $$ {#eq:itoi-localization}
由 @eq:itoi-characterization，对 $N - N_0$ 取停时后仍有：它是连续局部鞅，且对每个连续局部鞅 $N$，$\langle H \cdot M, N \rangle = \int H \, d\langle M, N \rangle$ 成立（协变差不理会 $N_0$）。以 $0$ 为起点的这种过程唯一，且 @prop:itoi-stopping 中的规则对它成立，这可以通过取停时得到。当 $M \in \mathbb{H}^2$、$H \in L^2(M)$ 时，它与 @thm:itoi-integral 一致。鞅部分 $M_0 \neq 0$ 不改变积分：$H \cdot M = H \cdot (M - M_0)$。

循序可测过程 $H$ 称为局部有界的，如果对每个 $t$，几乎必然有 $\sup_{s \le t} |H_s| < \infty$。连续适应过程是局部有界的；对它们，对每个 $M$，@eq:itoi-local-condition 成立，因为 $\int_0^t H^2 \, d\langle M \rangle \le \sup_{s \le t} H_s^2 \, \langle M \rangle_t$。许多书改为要求停时 $T_n \uparrow \infty$ 使 $H \mathbf{1}_{(0, T_n]}$ 有界。这个条件蕴含上述条件，而下面的证明只用 @eq:itoi-local-condition，它在两种条件下都成立。

::: definition def:itoi-semimartingale-integral (对半鞅的积分)
设 $X = X_0 + M + A$ 是连续半鞅（@def:qvs-semimartingale），并设 $H$ 局部有界且循序可测。$H$ 关于 $X$ 的积分为
$$ (H \cdot X)_t = \int_0^t H_s \, dX_s = (H \cdot M)_t + \int_0^t H_s \, dA_s , $$ {#eq:itoi-semimartingale-integral}
其中最后一个积分是逐路径的 Stieltjes 积分（@prop:qvs-stieltjes-pathwise），由 @prop:qvs-continuous-progressive 的第 2 部分，它是一个适应且有限变差的过程。
:::

由 @prop:qvs-unique-decomposition，部分 $M$ 和 $A$ 是唯一的，所以 $H \cdot X$ 有定义。它是连续半鞅，鞅部分为 $H \cdot M$，有限变差部分为 $\int H \, dA$。结合律 @eq:itoi-associativity 在这种形式下成立：对局部有界的 $H$ 和 $K$，$K \cdot (H \cdot X) = (KH) \cdot X$ 成立；这由局部情形和 Stieltjes 积分的同一规则得到。

::: theorem thm:itoi-dominated (随机积分的控制收敛定理)
设 $X$ 是连续半鞅，$H^n$ 和 $H$ 是循序可测过程，且对所有 $s$ 和 $\omega$ 有 $H^n_s(\omega) \to H_s(\omega)$。如果对所有 $n$ 有 $|H^n| \le K$，其中 $K$ 局部有界且循序可测，那么对每个 $t$
$$ \sup_{s \le t} |(H^n \cdot X)_s - (H \cdot X)_s| \to 0 \quad \text{in probability}. $$
:::

::: proof
设$X = X_0 + M + A$和$D^n = H^n - H$，所以$|D^n| \le 2K$和$D^n \to 0$。对$A$这一部分，由控制收敛定理（@thm:mct-dominated），$\sup_{s \le t} |\int_0^s D^n \, dA| \le \int_0^t |D^n| \, d|A|$对几乎每个$\omega$都趋于$0$；这里，$d|A|$是$[0, t]$上的有限测度，且有界$2 \sup_{s \le t} K_s$。

对于$M$这一部分，设$T_p = \inf \{ s : |M_s| \ge p \text{ or } \int_0^s K_r^2 \, d\langle M \rangle_r \ge p \}$。则$M^{T_p} \in \mathbb{H}^2$，由@eq:itoi-localization、Doob不等式（@prop:ctm-doob）以及等距性质，
$$ \mathbb{E} \sup_{s \le t} |(D^n \cdot M)_{s \wedge T_p}|^2 \le 4 \, \mathbb{E} \int_0^{t \wedge T_p} (D^n_s)^2 \, d\langle M \rangle_s . $$
右边的被积函数趋于$0$，并且至多为$4 K^2$；又$\mathbb{E} \int_0^{T_p} 4 K^2 \, d\langle M \rangle \le 4p$，所以由测度$\mu_M$的控制收敛定理，右边趋于$0$。故对$\varepsilon > 0$
$$ \limsup_n \mathbb{P}\Bigl( \sup_{s \le t} |(D^n \cdot M)_s| > \varepsilon \Bigr) \le \mathbb{P}(T_p < t) , $$
且当$p \to \infty$时，$\mathbb{P}(T_p < t) \to 0$。
:::

::: proposition prop:itoi-riemann (左黎曼和收敛)
设$X$为连续半鞅，$H$为连续适应过程。对于$[0, t]$的划分$0 = t_0 < \dots < t_n = t$，当网格趋于$0$时，
$$ \sup_{s \le t} \Bigl| \sum_{k=0}^{n-1} H_{t_k} (X_{t_{k+1} \wedge s} - X_{t_k \wedge s}) - \int_0^s H_r \, dX_r \Bigr| \to 0 \quad \text{in probability}. $$
:::

::: proof
设$H^n = \sum_k H_{t_k} \mathbf{1}_{(t_k, t_{k+1}]}$在$(0, t]$上成立，在别处$H^n = H$。由$H$的连续性，每一点处都有$H^n \to H$；又$|H^n_s| \le K_s = \sup_{r \le s} |H_r|$，所以它是连续适应过程。于是由@thm:itoi-dominated得，$H^n \cdot X \to H \cdot X$在$[0, t]$上一致依概率成立；只需再证明：对$s \le t$，$(H^n \cdot X)_s$就是陈述中的和。对$A$这一部分，这是阶梯函数的Stieltjes积分。对$M$这一部分，设$\rho_p = \inf \{ r : |H_r| \ge p \}$，并设$E = \sum_k \xi_k \mathbf{1}_{(t_k, t_{k+1}]}$，其中$\xi_k = H_{t_k} \mathbf{1}_{\{\rho_p > t_k\}}$。这是初等过程，因为$|\xi_k| \le p$，且$\xi_k$是$\mathcal{F}_{t_k}$-可测的。在$(0, t]$上，$H^n \mathbf{1}_{[0, \rho_p]} = E \mathbf{1}_{[0, \rho_p]}$，因为$s \in (t_k, t_{k+1}]$且$s \le \rho_p$，给出$\rho_p > t_k$。两边至多在$s = 0$处不同，而它的$\mu_M$测度为$0$。所以，把@prop:itoi-stopping中的(3)取$\tau = t \wedge \rho_p$，结合@eq:itoi-localization的局部形式，得到
$$ (H^n \cdot M)^\tau = (H^n \mathbf{1}_{[0, \tau]}) \cdot M = (E \mathbf{1}_{[0, \tau]}) \cdot M = (E \cdot M)^\tau . $$
由@cor:itoi-isometry可知，$E \cdot M$是@eq:itoi-elementary-integral中的和。在事件$\{\rho_p > t\}$上，对所有$k$都有$\tau = t$和$\xi_k = H_{t_k}$，所以$H^n \cdot M$等于陈述中$[0, t]$上的和。当$p \to \infty$时，这些事件递增到$\Omega$。
:::

收敛是依概率的。沿$[0, 1]$的二进划分，$\int B \, dB$的左和几乎必然收敛（@ex:bpth-stieltjes和@exr:itoi-dyadic-as）；但对网格趋于$0$的一般划分，未必如此。@fig:itoi-riemann-error给出均方误差的收敛速率。

::: figure fig:itoi-riemann-error {fig=p6-itoi-riemann-error width=0.62}
左和对$\int_0^1 B \, dB$的均方误差，取$n$个等步长，每种$n$用$20000$条路径（点），并与精确值$1/(2n)$（线）比较，均为对数坐标。
:::

::: example ex:itoi-bdb ($B$关于$B$的积分)
由@prop:itoi-riemann用左和，以及第2.1节的恒等式@eq:itoi-left-identity，
$$ \int_0^t B_s \, dB_s = \frac{B_t^2 - t}{2} . $$ {#eq:itoi-bdb}
左和在$n$个等步长下的误差为$(t - \sum_k \Delta_k^2)/2$，其均方为$\frac14 \cdot n \cdot 2 (t/n)^2 = t^2/(2n)$，因为各$\Delta_k^2$相互独立，方差为$2 (t/n)^2$。
:::

同样的计算对每个连续半鞅$X = X_0 + M + A$都成立。把$X$换成$B$、把$X_t^2 - X_0^2$换成$B_t^2$，恒等式@eq:itoi-left-identity仍成立。由@prop:itoi-riemann，左和趋于$\int_0^t X \, dX$；由@thm:qvs-semimartingale-bracket，增量平方和依概率趋于$\langle X \rangle_t = \langle M \rangle_t$。所以
$$ X_t^2 = X_0^2 + 2 \int_0^t X_s \, dX_s + \langle X \rangle_t . $$ {#eq:itoi-square}
对带漂移的布朗运动$X_t = B_t + \mu t$，这给出$\int_0^t X \, dX = (X_t^2 - t)/2$，与$B$的修正相同。对有限变差过程$X$，有$\langle X \rangle = 0$，且@eq:itoi-square是普通微积分的法则$d(X^2) = 2 X \, dX$。对满足$M_0 = 0$的连续局部鞅$M$，它表明$M^2 - \langle M \rangle = 2 \int M \, dM$是局部鞅，正如@thm:qvs-bracket所要求的。第三章把@eq:itoi-square从$x^2$推广到$C^2$中的每个函数，结果就是伊藤公式。

::: check chk:itoi-local
1. 对所有$t$，$\int_0^t e^{B_s^2} \, dB_s$都定义为局部鞅吗？
2. 设$\int_0^t s \, dX_s$，把$X_t = B_t + 3t$写成鞅加上有限变差过程。
:::
