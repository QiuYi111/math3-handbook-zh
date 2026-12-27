---
title: 冲激响应
---

对一个有限维空间上的线性映射，只要知道它在一组基上的作用，就完全知道了。对 LTI 系统，只要知道一个输出就够了。

## 敲一下

::: definition def:ltis-impulse-response (单位冲激，冲激响应)
**单位冲激**是信号$\delta$，满足$\delta[0] = 1$，且对$n \ne 0$有$\delta[n] = 0$。LTI 系统$T$定义在包含$\delta$的空间上，它的**冲激响应**是信号$h = T\delta$。
:::

::: lean def:ltis-impulse-response
:::

三个相邻点的平均：对$n = -1, 0, 1$有$h[n] = \frac13$，对其他的$n$有$h[n] = 0$。递推从静止出发，所以在$h[0] = 0.1$（$n < 0$）有$h[n] = 0$。时间$0$以后输入是$0$，所以对$n \ge 0$有$h[n] = 0.1 \cdot 0.9^n$。这些样本加起来等于$1$。

移位冲激$S^k\delta$在时间$k$处为$1$，其余时刻为$0$。因此，有限信号是有限个$x = \sum_k x[k]\, S^k\delta$的和。由于线性与时不变性，可得输出，因为$TS = ST$蕴含$TS^{-1} = S^{-1}T$：
$$ Tx = \sum_k x[k]\, T S^k \delta = \sum_k x[k]\, S^k h , \qquad (Tx)[n] = \sum_k x[k]\, h[n-k] . $$ {#eq:ltis-sum-of-responses}
每个输入样本$x[k]$都在时间$k$处启动一份$h$，高度为$x[k]$；输出就是这些副本的和。见图@fig:ltis-impulse。

::: figure fig:ltis-impulse {fig=c6-ltis-impulse width=1}
左栏是在时刻$0, 1, 2$的输入$x = (1, 2, -1)$，它被拆成三个移位后的冲激。右栏：每个冲激产生一个移位后的响应，它们是递推关系$y[n] = 0.7\, y[n-1] + x[n]$的响应乘以同一个因子得到的；顶部三个响应的和就是$x$的输出。
:::

## 所有在$\ell^p$上的有界系统都是卷积。

对于无限信号，对$k$的求和是无限的。我们还能把$T$与它交换吗？在$\ell^p$中取$p < \infty$时，只要$T$有界，也就是存在常数$C$使$\lVert Tx \rVert_p \le C \lVert x \rVert_p$成立，就可以交换。最小的这样的$C$就是范数$\lVert T \rVert$。

::: theorem thm:ltis-convolution (有界线性时不变系统都是卷积) {lean="none: Mathlib has lp spaces, but not the duality of l^p and l^q with the norm of the impulse response, nor the convergence of the convolution sum for a bounded system on l^p"}
设 $1 \le p < \infty$，并设 $T \colon \ell^p \to \ell^p$ 为线性、有界、时不变的，其脉冲响应为 $h = T\delta$。设 $q$ 为共轭指数，$\frac1p + \frac1q = 1$。则 $h \in \ell^p \cap \ell^q$，且 $\lVert h \rVert_q \le \lVert T \rVert$。对每个 $x \in \ell^p$ 和每个 $n$，级数
$$ (Tx)[n] = \sum_{k \in \mathbb{Z}} x[k]\, h[n-k] $$ {#eq:ltis-convolution-sum}
绝对收敛，并具有这个值。
:::

::: proof
当 $x$ 有限时，@eq:ltis-convolution-sum 就是 @eq:ltis-sum-of-responses。且 $h = T\delta \in \ell^p$。

$h$的上界。固定$n$，并设$g[k] = h[n-k]$。对每个有限的$x$，
$$ \Big\lvert \sum_k x[k]\, g[k] \Big\rvert = \lvert (Tx)[n] \rvert \le \lVert Tx \rVert_p \le \lVert T \rVert\, \lVert x \rVert_p . $$ {#eq:ltis-functional-bound}
对于$p = 1$和$q = \infty$，取$x = S^k\delta$可得$\lvert g[k] \rvert \le \lVert T \rVert$对每一个$k$成立。对于$p > 1$，令$N \ge 1$，并选择$x[k] = \overline{g[k]}\, \lvert g[k] \rvert^{q-2}$作为具有$\lvert k \rvert \le N$和$g[k] \ne 0$的$k$，其余情况选$x[k] = 0$。置$A = \sum_{\lvert k \rvert \le N} \lvert g[k] \rvert^q$。@eq:ltis-functional-bound中的和为$A$。由于$(q-1)p = q$，我们有$\lVert x \rVert_p = A^{1/p}$。因此$A \le \lVert T \rVert A^{1/p}$，这得到$A^{1/q} \le \lVert T \rVert$。令$N \to \infty$，可得$\lVert g \rVert_q \le \lVert T \rVert$。信号$g$是$h$的反向平移，所以$\lVert h \rVert_q = \lVert g \rVert_q$。

*对每个 $x \in \ell^p$。* 由霍尔德不等式，@eq:ltis-convolution-sum 中的和绝对收敛。令 $x_N[k] = x[k]$（当 $\lvert k \rvert \le N$ 时），否则令 $x_N[k] = 0$。由于 $p < \infty$，数 $\lVert x - x_N \rVert_p^p = \sum_{\lvert k \rvert > N} \lvert x[k] \rvert^p$ 趋于 $0$。所以 $\lvert (Tx)[n] - (Tx_N)[n] \rvert \le \lVert T \rVert\, \lVert x - x_N \rVert_p \to 0$。另一方面，$(Tx_N)[n] = \sum_{\lvert k \rvert \le N} x[k] h[n-k]$ 趋于整个和。
:::

证明的最后部分利用了有限信号在$\ell^p$中的稠密性。

## 一个无法用卷积描述的系统

有限信号在 $\ell^\infty$ 中不稠密，因为常数信号 $1$ 与每个有限信号的距离至少为 $1$。当 $p = \infty$ 时，该命题不成立。

巴拿赫极限 $L$ 给每个有界实数列赋予一个数 $L(u_1, u_2, \dots)$。它是线性的，对非负序列取非负值，在常数 $1$ 上取值 $1$，且去掉首项后值不变（@def:hahn-banach-limit）。这样的 $L$ 存在，并且等于每个收敛数列的极限（@thm:hahn-banach-limit-exists）。对复数列，我们对实部和虚部分别应用 $L$。

::: proposition prop:ltis-banach-limit (一个冲激响应为 0 的系统) {lean="none: Mathlib has no Banach limits, which need the Hahn-Banach theorem with a shift-invariant functional on l^infinity"}
设 $L$ 是一个巴拿赫极限。对 $x \in \ell^\infty$，令 $Tx$ 为取值 $L(x[1], x[2], x[3], \dots)$ 的常值信号。则 $T \colon \ell^\infty \to \ell^\infty$ 是线性的，有界且范数为 $1$，并且时不变。它的脉冲响应是 $0$，但 $T$ 将常值信号 $1$ 映到自身。
:::

巴拿赫极限只看 $x$ 的远未来。到那时，敲击已经结束，平移也不会改变远未来。@exr:ltis-banach-limit 要求给出证明。所以在 $\ell^\infty$ 上，脉冲响应不能确定系统。从这里开始，我们从响应 $h$ 出发，研究它所定义的系统。

::: check chk:ltis-impulse
1. 求$y[n] = x[n] - x[n-1]$和$y[n] = x[n-3]$的脉冲响应。
2. 一个作用在$\ell^2$上的系统是有界的且线性时不变的，其对$\delta$的响应在时间$0$和$1$处为$h = (1, 1)$。那么它对输入$(2, 0, 5)$在时间$0, 1, 2$处的响应是什么？
3. 设 $T$ 为@prop:ltis-banach-limit中的系统。对 $x[n] = 3 + 2^{-\lvert n \rvert}$，$Tx$ 是什么？当 $h = 0$ 时，@eq:ltis-convolution-sum 给出什么？
:::
