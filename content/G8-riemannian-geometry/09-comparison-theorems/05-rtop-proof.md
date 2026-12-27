---
title: 证明
---

*计划。* 设$\ell(t) = d(p, c(t))$，$y = \mathrm{md}_k \circ \ell$。在$\ell$光滑的地方，@eq:rtop-md-hessian给出$y'' + ky \le 1$。在模型中等号成立（@eq:rtop-model-ode）。于是两函数之差$w$满足$w'' + kw \le 0$，且$w(0) = 0$、$w'(0) \le 0$，由斯图姆的思想得$w \le 0$。问题在于$c$可能越过$p$的割迹。在割迹上$y$不光滑。但一个光滑函数从上方贴近它，这就够了。

## 对非光滑函数的不等式

设$y$是在一个开区间上的连续函数，且$k, m \in \mathbb{R}$。我们说$y'' + ky \le m$*以支撑函数的意义*成立，如果对每一个$t_0$和每一个$\varepsilon > 0$，都存在一个在$t_0$附近定义的$C^2$函数$z$，使得
$$ z \ge y , \qquad z(t_0) = y(t_0) , \qquad z''(t_0) + kz(t_0) \le m + \varepsilon . $$ {#eq:rtop-support}
对$C^2$函数$y$，这就是通常的不等式：此时$z - y$在$t_0$处取最小值，所以$y''(t_0) \le z''(t_0)$。若$h$是满足$h'' + kh = m_1$的$C^2$函数，则$y - h$满足该不等式，其中用$m - m_1$代替$m$。

::: lemma lem:rtop-minimum (极小值原理)
设$0 < t_1 < D_k$，设$u$在$[0, t_1]$上连续，且$u(0) \ge 0$、$u(t_1) \ge 0$，而$u'' + ku \le 0$在$(0, t_1)$上以支撑函数的意义成立。则$u \ge 0$。
:::

::: proof
选择$k_1 > k$靠近$k$，并取一个很小的$\tau > 0$，使得$t_1 + \tau < D_{k_1}$成立。那么$s(t) = \mathrm{sn}_{k_1}(t + \tau)$在$[0, t_1]$上为正，且$s'' = -k_1 s$。假设$u$在某处为负。则$\frac{u}{s}$在点$-\mu < 0$处取得最小值$t_0 \in (0, t_1)$。令$z$如@eq:rtop-support中对$u$、$t_0$和$\varepsilon$所述。在$t_0$附近有$z + \mu s \ge u + \mu s \ge 0$，且在$t_0$处取等号。所以
$$ 0 \le (z + \mu s)''(t_0) \le \varepsilon - kz(t_0) - \mu k_1 s(t_0) = \varepsilon - \mu (k_1 - k) s(t_0) . $$
对于小的$\varepsilon$，右边是负数。这是矛盾。
:::

## 沿测地线的距离

::: proposition prop:rtop-support (测地线上的距离函数)
设$M$完备且连通，$n \ge 2$，$K \ge k$，$p \in M$。设$c \colon [0, b] \to M$是一条单位速度的测地线，满足$\ell(t) = d(p, c(t))$，并假设$\ell < D_k$。则$y = \mathrm{md}_k \circ \ell$在$(0, b)$上满足$y'' + ky \le 1$（按支撑函数的含义）。
:::

::: proof
设 $0 < t_0 < b$ 和 $\ell_0 = \ell(t_0)$。

*$\ell_0 = 0$的情形。* 那么 $c(t_0) = p$，且 $\ell(t) = |t - t_0|$在 $t_0$附近。因此 $y(t) = \mathrm{md}_k(t - t_0)$，它在 $y'' + ky = 1$处光滑。

*取一个更近的点。* 设 $\ell_0 > 0$，取一条从 $p$ 到 $x_0 = c(t_0)$ 的单位速最短测地线 $\sigma \colon [0, \ell_0] \to M$。令 $0 < \delta < \ell_0$、$p_1 = \sigma(\delta)$、$r_1 = d(p_1, \cdot)$（@fig:rtop-support）。从 $p_1$ 到 $x_0$ 的这一段测地线 $\sigma$ 仍然最短。假如 $x_0$ 是从 $p_1$ 沿 $\sigma$ 出发的割点，那么反向走时，$p_1$ 就是从 $x_0$ 沿反向的 $\sigma$ 出发的割点（@exr:svar-cut-symmetric）。可是，沿 $\sigma$ 反向走，越过 $p_1$ 一直走到 $p$，路径仍然最短。所以，从 $p_1$ 沿 $\sigma$ 出发，到达 $x_0$ 时还没到割点。由 @thm:svar-cut-domain 得 $x_0 \notin \operatorname{Cut}(p_1)$，因此 $r_1$ 在 $x_0$ 附近光滑。

*支撑函数。* 由三角不等式，在$t_0$附近有$\ell(t) \le \delta + r_1(c(t))$，并在$t_0$处取等号。所以$z(t) = \mathrm{md}_k(\delta + r_1(c(t)))$在$t_0$附近光滑，$z \ge y$，$z(t_0) = y(t_0)$。

*它的二阶导数。* 设$\rho = \ell_0 - \delta = r_1(x_0)$，$\lambda = (r_1 \circ c)'(t_0) = \langle \operatorname{grad} r_1, c'(t_0) \rangle$。由@thm:rtop-hessian得$(r_1 \circ c)''(t_0) \le \frac{\mathrm{cs}_k(\rho)}{\mathrm{sn}_k(\rho)} (1 - \lambda^2)$。所以
$$ z''(t_0) \le \mathrm{cs}_k(\ell_0) \lambda^2 + \mathrm{sn}_k(\ell_0) \frac{\mathrm{cs}_k(\rho)}{\mathrm{sn}_k(\rho)} (1 - \lambda^2) , $$
并由加法公式得$\mathrm{sn}_k(\ell_0) \, \mathrm{cs}_k(\rho) = \mathrm{cs}_k(\ell_0) \, \mathrm{sn}_k(\rho) + \mathrm{sn}_k(\ell_0 - \rho)$。代入@eq:rtop-cs得到
$$ z''(t_0) + kz(t_0) \le \mathrm{cs}_k(\ell_0) + k \, \mathrm{md}_k(\ell_0) + \frac{\mathrm{sn}_k(\delta)}{\mathrm{sn}_k(\ell_0 - \delta)} = 1 + \frac{\mathrm{sn}_k(\delta)}{\mathrm{sn}_k(\ell_0 - \delta)} . $$ {#eq:rtop-error}
最后一项是取更近的点所付出的代价。当$\delta$时，它趋于$0$。
:::

::: figure fig:rtop-support {fig=g8-rtop-support width=1.0}
(a) 平直圆柱$\mathbb{R}^2/(\mathbb{Z} \times \{0\})$，点$p = (0, 0)$和测地线$c(t) = (t, 0.3)$。在$t_0 = \frac12$处，它与$p$的割迹（虚线）相交，且有两条最短测地线通向$c(t_0)$。点$p_1$在其中一条上。(b) 函数$y = \frac12 d(p, c(t))^2$（粗线）在$t_0$处有一个角。在$t_0$附近，函数$z$（对应$\delta = 0.1$和$\delta = 0.2$）是光滑的，在$t_0$处与$y$相切，并且从不更小。
:::

在割点处，$y$的折角朝上，如图所示。因此存在上支撑。对$K \le k$，则需要下支撑，而割点处不存在下支撑。

## 证明结束

::: proof (@thm:rtop-toponogov的证明)
如@sec:rtop-statement所示，第 1 部分就足够了。设$p$，$q$，$\gamma$，$c$，$a$，$b$，$\alpha$如前所设，且$\ell(t) = d(p, c(t))$。若$a = 0$，则$p = q$，且$\ell(b) \le b = \operatorname{side}_k(0, b, \alpha)$。所以设$a > 0$。

*第 1 步。先设$a$，$b$和$\ell$都小于$D_k$。* 设$y = \mathrm{md}_k \circ \ell$，再设$\hat{y}(t) = \mathrm{md}_k(\operatorname{side}_k(a, t, \alpha))$和$w = y - \hat{y}$。由@prop:rtop-support和@eq:rtop-model-ode，在支撑函数的含义下有$w'' + kw \le 0$在$(0, b)$上，且$w(0) = 0$。我们断言$w \le 0$。

*初始斜率。* 设$0 < s < \min(a, \operatorname{inj}(q))$。则$q \notin \operatorname{Cut}(\gamma(s))$（@exr:svar-cut-symmetric）。所以当$t$很小时，函数$\eta(t) = d(\gamma(s), c(t))$是光滑的，且$\eta'(0) = -\cos\alpha$，因为$d(\gamma(s), \cdot)$在$q$处的梯度是$-\gamma'(0)$。$\gamma$从$\gamma(s)$到$p$的其余部分长度为$a - s$。所以
$$ \ell(t) \le (a - s) + \eta(t) = a - t \cos\alpha + O(t^2) . $$ {#eq:rtop-initial}
因此$y(t) \le \mathrm{md}_k(a) - t \, \mathrm{sn}_k(a) \cos\alpha + O(t^2)$。由@eq:rtop-model-ode，存在常数$C$，使得当$t$很小时有$w(t) \le Ct^2$。

*比较。* 假设对某个$t_1 \in (0, b]$有$w(t_1) > 0$。在$[0, t_1]$上设$\mu = w(t_1)/\mathrm{sn}_k(t_1) > 0$和$u = w - \mu \, \mathrm{sn}_k$。那么在支撑函数的含义下有$u(0) = u(t_1) = 0$和$u'' + ku \le 0$。由@lem:rtop-minimum得$u \ge 0$。所以当$t$很小时$\mu \, \mathrm{sn}_k(t) \le w(t) \le Ct^2$成立。但这是错的，因为$\mathrm{sn}_k(t) = t + O(t^3)$。

所以$\mathrm{md}_k(\ell(b)) \le \mathrm{md}_k(\operatorname{side}_k(a, b, \alpha))$。由于$\mathrm{md}_k$在$[0, D_k]$上递增，这就是断言。

*第 2 步。一般情形。* 当$k \le 0$时，第 1 步就够了。设$k > 0$。由@thm:svar-bonnet-myers得$a \le D_k$和$\ell \le D_k$，而$b \le D_k$是假设。设$0 < k_1 < k$。则$K \ge k_1$，并且$a$，$b$和$\ell$都小于$D_{k_1}$。由第 1 步和@eq:rtop-cosines，
$$ \mathrm{md}_{k_1}(\ell(b)) \le \mathrm{md}_{k_1}(a - b) + \mathrm{sn}_{k_1}(a) \, \mathrm{sn}_{k_1}(b) \, (1 - \cos\alpha) . $$
两边关于$k_1$连续。令$k_1 \to k$，得到$\mathrm{md}_k(\ell(b)) \le \mathrm{md}_k(\operatorname{side}_k(a, b, \alpha))$，断言同前面一样成立。
:::

该证明利用了$\gamma$仅在@eq:rtop-initial中的$\ell(0) = a$时最短，且在$a \le D_k$中当$k > 0$成立时成立。

::: check chk:rtop-proof
1. 证明在哪里用到了$n \ge 2$？
2. 设$u$在$\mathbb{R}$上连续，且按支撑函数的含义有$u'' \le 0$。用@lem:rtop-minimum证明$u$是凹的。
3. 在@prop:rtop-support中，为什么在每个$t_0$处不直接取$z = \mathrm{md}_k(d(p, c(t)))$本身？
:::
