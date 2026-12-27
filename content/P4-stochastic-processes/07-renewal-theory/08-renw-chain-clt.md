---
title: 马尔可夫链的中心极限定理
---

洛杉矶的一个冬天大约有18个雨天，共90天。如果每天是否下雨相互独立，雨天数的标准差约为$3.8$。但雨天往往成串出现，这使雨天数的波动更大。P1给出了有限链的中心极限定理，但未给出证明（@sec:markov-ergodic）。再生方法可以证明这一定理，而且同样适用于可数链。

## 定理

现在设$(X_k)$是可数集$S$上的不可约、正常返马尔可夫链，平稳分布为$\pi$。设$f : S \to \mathbb{R}$满足$\pi(|f|) < \infty$，并设$\bar f = f - \pi(f)$。由@thm:cmc-ergodic可知，$\bar f(X_k)$的平均值趋于$0$。误差有多大？

::: theorem thm:renw-chain-clt (马尔可夫链的中心极限定理) {lean="none: the proof rests on the fact that the excursions of a chain are independent and identically distributed, which is not in Lean yet"}
假设对某个状态$x$
$$ s^2 = \mathbb{E}_x\Big[ \Big( \sum_{k=0}^{\tau_x^+ - 1} \bar f(X_k) \Big)^2 \Big] < \infty . $$ {#eq:renw-block-variance}
那么对任意初始分布，当$n \to \infty$时，
$$ \frac{1}{\sqrt n} \sum_{k=0}^{n-1} \bar f(X_k) \to N(0, \sigma^2) \quad \text{in law, with} \quad \sigma^2 = \frac{s^2}{\mathbb{E}_x[\tau_x^+]} . $$ {#eq:renw-chain-clt}
这是**马尔可夫链的中心极限定理**。对于$\sigma = 0$，极限是常数$0$。
:::

::: proof
设$m = \mathbb{E}_x[\tau_x^+] < \infty$和$T_n = \sum_{k<n} \bar f(X_k)$。首先让链从$x$开始。设$Y_j$为在从$x$出发的游走$j$上的$\bar f$之和。由@prop:cmc-excursions-iid知，$Y_j$是独立同分布的，其长度也是独立同分布的。期望值由$\mathbb{E}_x[Y_1] = m \, \pi(\bar f) = 0$、@eq:cmc-excursion-measure和@eq:cmc-kac得出，方差为$s^2$。设$N_n$为到时间$n$为止返回$x$的次数。再生时刻即为返回时刻，且
$$ T_n = \sum_{j=1}^{N_n} Y_j + r_n , \qquad r_n = \sum_{k = n - A_n}^{n-1} \bar f(X_k) , $$ {#eq:renw-clt-split}
其中$A_n$是上次访问$x$以来的时间。

*第1步：最后一次游走。* 设$h_i = \sum_{k<i} \bar f(X_k)$，并设$\varepsilon > 0$。我们按最后一次访问的时刻$n - i$来分情况，并在该时刻使用马尔可夫性：
$$ \mathbb{P}_x\big(|r_n| > \varepsilon \sqrt n\big) = \sum_{i=0}^{n} \mathbb{P}_x(X_{n-i} = x) \, \mathbb{P}_x\big(\tau_x^+ > i, \ |h_i| > \varepsilon \sqrt n\big) \le \sum_{i=0}^{\infty} \mathbb{P}_x\big(\tau_x^+ > i, \ |h_i| > \varepsilon \sqrt n\big) . $$
对每个$i$，当$n \to \infty$时该项趋于$0$，且不超过$\mathbb{P}_x(\tau_x^+ > i)$。这些上界之和为$m < \infty$。由控制收敛定理可知，$r_n / \sqrt n \to 0$依概率成立。

*第2步：随机计数。* 设$\ell = \lfloor n / m \rfloor$和$\Sigma_j = Y_1 + \cdots + Y_j$。我们比较$\Sigma_{N_n}$与$\Sigma_\ell$。固定$\varepsilon, \delta > 0$。若$|N_n - \ell| \le \delta n$，则$|\Sigma_{N_n} - \Sigma_\ell|$不超过满足$|j - \ell| \le \delta n$的所有$|\Sigma_j - \Sigma_\ell|$中的最大者。在$\ell$两侧分别应用柯尔莫哥洛夫最大不等式（@thm:slaw-maximal），得到
$$ \mathbb{P}_x\big( |\Sigma_{N_n} - \Sigma_\ell| > \varepsilon \sqrt n \big) \le \mathbb{P}_x\big( |N_n - \ell| > \delta n \big) + 2 \, \frac{\delta n s^2}{\varepsilon^2 n} . $$
第一项趋于$0$，因为由@eq:renw-rate可知$N_n / n \to 1/m$几乎必然成立。第二项为$2 \delta s^2 / \varepsilon^2$，而$\delta$可以任意小。所以$(\Sigma_{N_n} - \Sigma_\ell)/\sqrt n \to 0$依概率成立。

*第3步：极限。* 当$s = 0$时，所有$Y_j$都几乎必然等于$0$，所以$\Sigma_\ell = 0$。当$s > 0$时，由中心极限定理（@thm:clt）得$\Sigma_\ell / \sqrt \ell \to N(0, s^2)$依分布成立。又有$\ell / n \to 1/m$。所以$\Sigma_\ell / \sqrt n \to N(0, s^2 / m)$。由第1步、第2步和Slutsky定理（@thm:wconv-slutsky），$T_n / \sqrt n$具有相同的极限。

*第4步：其他起点。* 设链从任意初始分布出发，记其概率为$\mathbb{P}$。击中时刻$\tau_x$几乎必然有限（@prop:cmc-recurrent-closed）。在$\tau_x = i$条件下，$i$之后的路径是从$x$出发的链；当$n > i$时，$T_n$等于有限和$h_i$，再加上从$x$出发的$T_{n-i}$。因此，在$\tau_x = i$条件下，由第1步至第3步，$T_n / \sqrt n$的极限为$N(0, \sigma^2)$。在每个使极限分布函数连续的点处，分布函数都收敛。由控制收敛定理，对$i$按权重$\mathbb{P}(\tau_x = i)$取平均。
:::

该证明未使用收敛定理，因此链可能是周期性的。条件@eq:renw-block-variance在有限集合上的每个$f$处成立，因为返回时间在那里具有几何尾部。在无限集合上，该条件可能不成立（@exr:renw-clt-infinite）。

## 冬天的雨天

现在让链有两个状态 0 和 1，其转移概率为 $P(0, 1) = a$ 和 $P(1, 0) = b$，并让 $f = \mathbf{1}_{\{1\}}$ 记录访问状态 1 的次数。设 $a, b \in (0, 1]$ 和 $\lambda = 1 - a - b$。

::: example ex:renw-two-state (两个状态的方差)
这里$\pi_0 = \pi(0) = \frac{b}{a + b}$和$\pi_1 = \pi(1) = \frac{a}{a + b}$。取$x = 0$。从$0$出发的一次游走：以概率$1 - a$只有单独一个干日；否则，干日之后有$H$个湿日，其中$H$服从参数为$b$的几何分布。因此，块和是$Y = I H - \pi_1 (1 + I H) = \pi_0 \, I H - \pi_1$，其中$\mathbb{P}(I = 1) = a$和$I$相互独立，且都与$H$独立。其方差为$s^2 = \pi_0^2 \operatorname{Var}(I H)$。由$\mathbb{E}[H] = \frac1b$和$\mathbb{E}[H^2] = \frac{2 - b}{b^2}$得$\operatorname{Var}(I H) = \frac{a (2 - b) - a^2}{b^2} = \frac{a (1 + \lambda)}{b^2}$。平均返回时间为$1/\pi_0$，所以$\sigma^2 = \pi_0^3 \, a (1 + \lambda) / b^2$。现在有$a \pi_0 = b \pi_1$和$b = \pi_0 (a + b) = \pi_0 (1 - \lambda)$，从而得到
$$ \sigma^2 = \pi_0 \pi_1 \, \frac{1 + \lambda}{1 - \lambda} . $$ {#eq:renw-two-state-variance}
对于独立的天数 $\lambda = 0$，而 $\sigma^2 = \pi_0 \pi_1$是单日的方差。
:::

对于雨链（@eq:cmc-rain-chain），$a = \frac{269}{2148}$和$b = \frac12$。所以$\pi_1 = 0.2003$和$\lambda = 0.3748$，以及$\sigma^2 \approx 0.1602 \cdot 2.199 \approx 0.3522$。在持续$90$天的冬天里，该链预测一个计数（@fig:renw-clt），其均值为$18.0$，标准差为$\sqrt{90 \cdot 0.3522} = 5.63$。

::: figure fig:renw-clt {fig=p4-renw-clt width=1.0 panels=2}
一个冬季的雨天日数。（a）雨链模拟的$20000$个冬季中，标准化计数$(\text{count} - 90 \pi_1)/\sqrt{90 \sigma^2}$的直方图，并画出正态密度。（b）记录中$30$个冬季的雨天日数以点表示，并画出链的两个带$18.0 \pm 5.63$和$18.0 \pm 2 \cdot 5.63$。
:::

记录中的$30$个冬季（@noaaghcnd2026）雨天日数在$5$到$32$之间。它们的平均值为$17.9$，但这说明不了什么，因为链正是用这些天拟合的。不过，拟合时没有用到各冬天的总天数。这$30$个总天数的标准差为$7.07$，而链预测为$5.63$。记录的方差是预测方差的$1.6$倍。在模拟$20000$份链的记录（种子5）中，只有$2.5$%的方差达到这么大。所以各冬天之间的差异，似乎比"同一条链适用于所有冬天"所允许的更大。

::: check chk:renw-chain-clt
1. 设 $a + b = 1$。证明这些日子是相互独立的，并验证 @eq:renw-two-state-variance。
2. 一条链有 $a = b = 0.01$。大约多少步能提供与100次独立抽样相同的精度，用于 $\pi_1$？
3. 设 $a = b = 1$，因此链在每一步都会切换。$\sigma^2$是多少？$T_n$有多大？
:::
