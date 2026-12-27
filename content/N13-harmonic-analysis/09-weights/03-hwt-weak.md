---
title: 弱界
---

由@eq:hwt-necessary可知，条件$A_p$是界@eq:hwt-question成立的必要条件。我们证明该条件等价于弱型界。所有后续证明均以如下形式使用该条件。

::: proposition prop:hwt-means (均值与加权均值) {lean="none: it is Hölder's inequality for the pair of a weight and its dual"}
设 $1 \le p < \infty$ 和 $w \in A_p$。对每个立方体 $Q$ 和每个可测集 $f \ge 0$
$$ (f_Q)^p \le \frac{[w]_{A_p}}{w(Q)} \int_Q f^p \, w \, dx . $$ {#eq:hwt-mean}
特别是对每个可测集 $E \subseteq Q$
$$ \Big( \frac{|E|}{|Q|} \Big)^p \le [w]_{A_p} \, \frac{w(E)}{w(Q)} . $$ {#eq:hwt-share}
:::

::: proof
设$p > 1$。对$f = f w^{1/p} \cdot w^{-1/p}$用霍尔德不等式，并取$w^{-p'/p} = v$，得到
$$ (f_Q)^p \le \frac{1}{|Q|^p} \int_Q f^p \, w \, dx \cdot \Big( \int_Q v \, dx \Big)^{p - 1} = \frac{(v_Q)^{p-1}}{|Q|} \int_Q f^p \, w \, dx . $$
由$(v_Q)^{p-1} \le \frac{[w]_{A_p}}{w_Q}$和$w_Q |Q| = w(Q)$，此式等于@eq:hwt-mean。对$p = 1$，由@eq:hwt-a1可得$1 \le \frac{[w]_{A_1}}{w_Q} w$在$Q$上几乎处处成立。乘以$f$并积分。取$f = 1_E$得@eq:hwt-share。
:::

所以，若$w \in A_p$，则$L^p(w)$中的函数是局部可积的。在@eq:hwt-share中，如果一个集合在立方体中所占的份额不很小，它的权就不会很小。

::: theorem thm:hwt-weak (带权重的弱界) {lean="none: new; Mathlib has no weighted bound of a maximal function"}
设$w$为一个权重且$1 \le p < \infty$。下列条件等价。

1. $w \in A_p$.
2. 存在一个常数 $C$，使得对所有可测函数 $f$ 和所有 $\alpha > 0$
$$ w(\{Mf > \alpha\}) \le \frac{C}{\alpha^p} \int |f|^p \, w \, dx . $$ {#eq:hwt-weak}

如果1成立，我们可以取$C = N_n \, (2^n / \omega_n)^p \, [w]_{A_p}$与@thm:hmx-radon的$N_n$。如果2成立，则$[w]_{A_p} \le (\omega_n n^{n/2})^p \, C$。
:::

从1到2的方向，我们在每一点将$M$与测度$d\mu = w \, dx$的最大函数$M_\mu$进行比较。这个最大函数对每个Radon测度都有一个弱的界，且仅用一个常数。

::: proof
*从1到2。* 我们可以假设右边的积分有限。令$\mu = w \, dx$。设$B$是以$x$为中心的球，$Q$是以$x$为中心、边长为$B$的直径的立方体。则$B \subset Q$且$|Q| = \frac{2^n}{\omega_n} |B|$。对函数$|f| 1_B$用@eq:hwt-mean，并用$\mu(B) \le \mu(Q)$：
$$ \Big( \frac{1}{|B|} \int_B |f| \, dy \Big)^p = \Big( \frac{2^n}{\omega_n} \Big)^p \big( (|f| 1_B)_Q \big)^p \le \Big( \frac{2^n}{\omega_n} \Big)^p \frac{[w]_{A_p}}{\mu(B)} \int_B |f|^p \, d\mu . $$
对所有以 $x$ 为中心的 $B$ 的上确界在每一点处给出
$$ (Mf)^p \le \Big( \frac{2^n}{\omega_n} \Big)^p [w]_{A_p} \, M_\mu(|f|^p) . $$ {#eq:hwt-pointwise}
这里$M_\mu$是Radon测度$\mu$的中心极大函数，且$|f|^p \in L^1(\mu)$。所以@thm:hmx-radon的第2部分用$N_n (2^n/\omega_n)^p [w]_{A_p} \, \alpha^{-p} \int |f|^p \, d\mu$界定$\mu\{Mf > \alpha\}$。

*从2到1，$p > 1$。* 设$Q$为立方体，$\varepsilon > 0$。取$f = (w + \varepsilon)^{1 - p'} 1_Q$。这是第9.1节中的函数，但此处有界，所以$0 < f_Q < \infty$。由于$p(1 - p') = -p'$，$f^p w \le (w + \varepsilon)^{1 - p'} = f$在$Q$上成立。令$c = (\omega_n n^{n/2})^{-1}$，$0 < \alpha < c f_Q$。由@eq:hwt-lower，$Mf > \alpha$在$Q$上成立。于是@eq:hwt-weak给出$\alpha^p \, w(Q) \le C \, |Q| \, f_Q$。令$\alpha \to c f_Q$，除以$|Q| f_Q$，得$w_Q (f_Q)^{p-1} \le c^{-p} C$。当$\varepsilon \to 0$时，函数$f$递增到$v 1_Q$。由单调收敛得$w_Q (v_Q)^{p-1} \le c^{-p} C$。

从 2 到 1，$p = 1$。设 $m$为 $w$在 $Q$上的本质下确界，设 $\varepsilon > 0$，且设 $E = \{x \in Q : w(x) < m + \varepsilon\}$。则 $|E| > 0$。对于 $f = 1_E$和 $\alpha < c \frac{|E|}{|Q|}$，同样可得 $c \, \frac{|E|}{|Q|} \, w(Q) \le C \, w(E) \le C (m + \varepsilon) |E|$。所以 $w_Q \le \frac Cc (m + \varepsilon)$，而 $\varepsilon \to 0$给出 @eq:hwt-a1，其中 $\frac Cc$。
:::

对$p = 1$，另有一个证明。由@thm:hmx-weighted，对每个权都有$w(\{Mf > \alpha\}) \le \frac C\alpha \int |f| \, Mw \, dx$，且对$w \in A_1$有$Mw \le C w$。

对$w \in A_p$，弱界与$\lVert Mf \rVert_\infty \le \lVert f \rVert_\infty$由@thm:hip-marcinkiewicz推出$M$在每个$q > p$下的$L^q(w)$上有界，但在$q = p$下无界。为此还需要$w$对某个$q < p$属于$A_q$。

::: check chk:hwt-weak
1. 设$w \in A_2$且$[w]_{A_2} = 4$，设$E$为立方体$Q$的一半。$E$至少占$w(Q)$的多大份额？
2. 为何证明中使用$M_\mu$中的中心球，而不使用$\mu$中包含$x$的所有球的极大函数？
3. 设$w = |x|$在直线上。对于哪些$p$，弱界@eq:hwt-weak成立？
:::
