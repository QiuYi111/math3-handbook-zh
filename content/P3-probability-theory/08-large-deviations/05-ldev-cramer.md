---
title: Cramér's 定理
---

@thm:ldev-upper的上界有与之匹配的下界，两者合起来说明：对于恰当集合$A$，$\frac1n \log \mathbb{P}(S_n/n \in A)$趋于$-\inf_A I$。本节用倾斜法证明这一点：先对硬币证明，再对一切具有有限矩生成函数的分布证明。

## 一枚硬币的下界

回到@eq:ldev-coin-tilt，其中$\theta = \log 1.5$，$I = I(0.6)$。固定$\delta > 0$，只看窗口$0.6n \le S_n < (0.6 + \delta) n$。在这里
$$ W = e^{-\theta S_n + n\Lambda(\theta)} = e^{-nI} \, e^{-\theta (S_n - 0.6n)} \ge e^{-nI} \, e^{-\theta\delta n} , $$
于是
$$ \mathbb{P}(S_n \ge 0.6n) \ge e^{-n(I + \theta\delta)} \, \mathbb{P}_\theta\big(0.6n \le S_n < (0.6 + \delta) n\big) . $$ {#eq:ldev-window}
在$\mathbb{P}_\theta$下，各次抛掷的均值为$0.6$，方差为$0.24$。由中心极限定理（@thm:chf-clt），窗口概率趋于$\frac12$：它就是$(S_n - 0.6n)/\sqrt{0.24 n}$落在$[0, \delta\sqrt{n/0.24})$内的概率。当$\delta = 0.05$时，Go 程序算出$n = 100$时为$0.36383$，$n = 1000$时为$0.51308$。取@eq:ldev-window的$\frac1n \log$：
$$ \liminf_{n \to \infty} \frac1n \log \mathbb{P}(S_n \ge 0.6n) \ge -I - \theta\delta . $$
这对每个$\delta > 0$都成立，因此左边至少为$-I$，于是无需任何计数又得到@eq:ldev-coin-limit。

@fig:ldev-proof展示了这一思路。在点$k$处，公平律等于$k$处的倾斜律乘以权重$W(k)$。在$k = 60$附近倾斜律较大，而权重为$e^{-nI}$，只差一个因子$e^{-\theta(k - 60)}$，在窄窗口内该因子接近$1$。

::: figure fig:ldev-proof {fig=p3-ldev-proof width=1.0 panels=2}
用倾斜法求下界，$n = 100$次抛掷，$x = 0.6$。(a) 公平硬币下（点）和正面概率为$0.6$的倾斜硬币下（圈）$S_n$的分布；阴影窗口$60 \le k < 65$包含倾斜律的质量$0.364$。(b) 在$\log_{10}$标尺上，公平律（点）是倾斜律（圈）与权重$\log_{10} W(k)$（线）之和，该权重在$k = 60$处为$-nI(0.6)/\log 10 = -0.874$。
:::

## 大偏差原理

单个点太小，撑不起一般性的陈述：如果$X$有密度，那么对每个$x$都有$\mathbb{P}(S_n/n = x) = 0$。因此，上界用闭集，下界用开集。

::: definition def:ldev-ldp (大偏差原理)
设$I : \mathbb{R} \to [0, \infty]$下半连续。若$\mathbb{R}$上的概率$\nu_1, \nu_2, \ldots$满足以下条件，则称它们以速率函数$I$满足**大偏差原理**：
$$ \limsup_{n \to \infty} \frac1n \log \nu_n(F) \le -\inf_{x \in F} I(x) \quad \text{for each closed } F , \qquad \liminf_{n \to \infty} \frac1n \log \nu_n(G) \ge -\inf_{x \in G} I(x) \quad \text{for each open } G . $$
同一定义也适用于度量空间上的概率，例如@sec:ldev-sanov中有限集上的分布。
:::

若集合$A$满足$\inf_{\bar A} I = \inf_{A^\circ} I$，其中$\bar A$是闭包，$A^\circ$是内部，则上下两个界相等，且$\frac1n \log \nu_n(A) \to -\inf_A I$。区间$[x, \infty)$若满足$x$高于均值，且$I$在$x$处连续，就是这样的集合。

## 定理及其证明

::: theorem thm:ldev-cramer (Cramér's 定理)
设$X_1, X_2, \ldots$为独立同分布的实随机变量，其累积生成函数为$\Lambda$，在$\mathbb{R}$上有限，均值为$m$，速率函数为$I$。设$S_n = X_1 + \cdots + X_n$。

1. $S_n / n$的分布满足大偏差原理，速率函数为$I$。
2. 对每个满足$\mathbb{P}(X_1 \ge x) > 0$的$x \ge m$，有$\frac1n \log \mathbb{P}(S_n \ge nx) \to -I(x)$。
:::

这就是**Cramér 定理**。证明分五步。记$r$和$s$为$X_1$的最小值和最大值（即本质下确界和本质上确界）：$\mathbb{P}(r \le X_1 \le s) = 1$，且对每个$a < s$有$\mathbb{P}(X_1 \ge a) > 0$；对每个$b > r$有$\mathbb{P}(X_1 \le b) > 0$。它们可以是无穷。若$X_1$是常数，则$S_n/n = m$，且$I$在$m$处为$0$，其余处为$\infty$，两部分都直接可得。所以设$r < s$。

::: proof
第一步，上界。@thm:ldev-upper的第3部分给出$\frac1n \log \mathbb{P}(S_n/n \in F) \le \frac1n \log 2 - I(F)$和$\frac1n \log 2 \to 0$。

第2步，化简。设$G$为开集。对每个$x \in G$，存在$\delta > 0$使$(x - \delta, x + \delta) \subseteq G$。因此只需对每个满足$I(x) < \infty$的$x$和每个$\delta > 0$证明
$$ \liminf_{n \to \infty} \frac1n \log \mathbb{P}\big(\lvert S_n/n - x \rvert < \delta\big) \ge -I(x) , $$ {#eq:ldev-local-lower}
然后对$x \in G$中的$-I(x)$取上确界。

第3步，满足$I(x) < \infty$的点都在$[r, s]$中。设$x > s$。由于$X_1 \le s$，对所有$\theta \ge 0$有$\Lambda(\theta) \le \theta s$，所以当$\theta \to \infty$时$\theta x - \Lambda(\theta) \ge \theta (x - s) \to \infty$，从而$I(x) = \infty$。$x < r$的情形相同。

第4步，$r < x < s$的点$x$。设$g(\theta) = \theta x - \Lambda(\theta)$，由@prop:ldev-convex知它在$\mathbb{R}$上凹且可微。取$a$使$x < a < s$。则对$\theta \ge 0$有$\mathbb{E}[e^{\theta X_1}] \ge e^{\theta a} \mathbb{P}(X_1 \ge a)$，所以
$$ g(\theta) \le \theta (x - a) - \log \mathbb{P}(X_1 \ge a) \to -\infty \qquad (\theta \to \infty) . $$
同理，当$\theta \to -\infty$时$g(\theta) \to -\infty$。所以连续函数$g$在某点$\theta$处取到最大值，那里$g'(\theta) = 0$，即$\Lambda'(\theta) = x$，且$I(x) = g(\theta)$。用这个$\theta$做倾斜。由@prop:ldev-tilted-mean的第3部分，取$A = \{\lvert S_n - nx \rvert < n\delta\}$，
$$ \mathbb{P}(A) = \mathbb{E}_\theta\big[ e^{-\theta S_n + n\Lambda(\theta)} \mathbf{1}_A \big] \ge e^{-n(\theta x - \Lambda(\theta)) - n\lvert\theta\rvert\delta} \, \mathbb{P}_\theta(A) = e^{-n I(x) - n\lvert\theta\rvert\delta} \, \mathbb{P}_\theta(A) , $$
这是因为在$A$上$-\theta S_n \ge -\theta n x - \lvert\theta\rvert n\delta$。由@prop:ldev-tilted-mean的第2部分，在$\mathbb{P}_\theta$下$X_i$独立同分布，均值为$x$，方差$\Lambda''(\theta)$有限。由弱大数定律（@thm:weak-law），$\mathbb{P}_\theta(A) \to 1$。所以@eq:ldev-local-lower左边至少为$-I(x) - \lvert\theta\rvert\delta$。窗口概率随$\delta$减小而减小，所以把右端的$\delta$换成任何更小的$\delta' > 0$，同样的界仍成立。令$\delta' \to 0$。

第5步，端点。设$s$有限。对$\theta \ge 0$，有$\theta s - \Lambda(\theta) = -\log \mathbb{E}[e^{\theta(X_1 - s)}]$，且当$\theta \to \infty$时$e^{\theta(X_1 - s)}$递减到$\mathbf{1}\{X_1 = s\}$，并有界$1$。由控制收敛定理和@prop:ldev-rate-properties的第3部分（这里$s \ge m$），得$I(s) = -\log \mathbb{P}(X_1 = s)$。若该值有限，则
$$ \mathbb{P}\big(\lvert S_n/n - s \rvert < \delta\big) \ge \mathbb{P}(X_1 = \cdots = X_n = s) = e^{-n I(s)} , $$
它在$x = s$处给出@eq:ldev-local-lower。点$r$的情形相同。这就证明了第1部分。

对第2部分，上界就是@thm:ldev-upper的第1部分。若$x < s$，则由第4步$I$在$[m, s)$上有限，而凸函数在有限的区间内部连续。对开集$G = (x, \infty)$用第1部分得$\liminf \frac1n \log \mathbb{P}(S_n \ge nx) \ge -\inf_{y > x} I(y) = -I(x)$。若$x = s$，则$\mathbb{P}(S_n \ge ns) = \mathbb{P}(X_1 = s)^n = e^{-nI(s)}$恰好成立。
:::

所以切尔诺夫界在指数部分是紧的：不可能有更优的指数衰减率。证明也暗示了一幅图像。已知$S_n/n$接近$x$时，各项的行为类似于来自倾斜分布$\mu_\theta$的样本，即具有均值$x$的最便宜分布。@sec:ldev-sanov对此在有限分布情形下给出了精确描述。

该定理对$\Lambda$不加任何条件 [@dembozeitouni1998，定理2.2.3]。当$D_\Lambda \ne \mathbb{R}$时，$\Lambda'$的值域可能小于支撑集的内部。例如，密度正比于$e^{-x}/(1 + x)^3$的分布，定义在$[0, \infty)$上，但$\Lambda'$在$D_\Lambda$的边缘$\theta = 1$处仍有界。这时第4步在位于$\Lambda'$值域之外的$x$处失效，一般证明在那里对$X_1$做截断。当$D_\Lambda = \{0\}$时，如柯西分布，速率函数处处为$0$，定理只说明概率不会指数衰减。

::: check chk:ldev-cramer
1. 对公平硬币，@thm:ldev-cramer的第2部分在$x = 1$处给出什么？用$\mathbb{P}(S_n = n)$检验它。
2. 设$X$为标准正态。用$\Phi$精确计算$\mathbb{P}(S_n \ge nx)$，并对$x > 0$直接检验第2部分。
3. 第4步为何需要$x < s$，而不是仅需$x \le s$？
:::
