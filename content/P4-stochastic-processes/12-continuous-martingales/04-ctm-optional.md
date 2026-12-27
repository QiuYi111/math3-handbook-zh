---
title: 可选停止
---

在离散时间中，在两个有界停时处停止的鞅仍是鞅（@thm:mart-optional-stopping）。用@lem:ctm-dyadic逼近，可以把这个结论推广过来。

::: theorem thm:ctm-optional-stopping (可选停止) {lean="none: the proof needs the limit of the dyadic stopping times and uniform integrability, a long argument that is not in Lean yet"}
设$M$为鞅，其所有路径右连续；设$\sigma \le \tau \le N$是$(\mathcal{F}_{t+})$的停时，且$N$为常数。则$M_\sigma$和$M_\tau$可积，且几乎必然有$\mathbb{E}[M_\tau \mid \mathcal{F}_{\sigma+}] = M_\sigma$。若$\sigma$也是$(\mathcal{F}_t)$的停时，则也几乎必然有$\mathbb{E}[M_\tau \mid \mathcal{F}_\sigma] = M_\sigma$。
:::

::: proof
设$N$为整数，从@lem:ctm-dyadic中取$\sigma_n \le \tau_n \le N + 1$。它们是离散鞅$(M_{k 2^{-n}})_{k \ge 0}$在$N + 1$之前的停时。由@thm:mart-optional-stopping，几乎必然有
$$ \mathbb{E}[M_{\tau_n} \mid \mathcal{F}_{\sigma_n}] = M_{\sigma_n} , \qquad M_{\tau_n} = \mathbb{E}[M_{N+1} \mid \mathcal{F}_{\tau_n}] , \qquad M_{\sigma_n} = \mathbb{E}[M_{N+1} \mid \mathcal{F}_{\sigma_n}] . $$ {#eq:ctm-dyadic-stopping}
所以由@prop:mconv-cexp-ui知，$(M_{\tau_n})$和$(M_{\sigma_n})$一致可积。由右连续性，它们分别收敛到$M_\tau$和$M_\sigma$，再由@thm:mct-vitali知，也在$L^1$中收敛。令$A \in \mathcal{F}_{\sigma+}$。则对所有$n$有$A \in \mathcal{F}_{\sigma_n}$，故$\mathbb{E}[M_{\tau_n} ; A] = \mathbb{E}[M_{\sigma_n} ; A]$，取极限得$\mathbb{E}[M_\tau ; A] = \mathbb{E}[M_\sigma ; A]$。由于$M_\sigma$是$\mathcal{F}_{\sigma+}$-可测的，这就证明了第一个结论。在第二种情形下，$M_\sigma$是$\mathcal{F}_\sigma$-可测的，且$\mathcal{F}_\sigma \subseteq \mathcal{F}_{\sigma+}$，所以由塔式法则可得结论。
:::

界$N$不能去掉。对$\tau = \inf\{t : B_t = 1\}$有$B_\tau = 1$，但$\mathbb{E}[B_0] = 0$。下一个推论是我们最常用的形式。

::: corollary cor:ctm-unbounded (没有界的停时) {lean="none: the proof rests on optional stopping in continuous time, which is not in Lean yet"}
设$M$为鞅，其所有路径右连续；设$\tau$是$(\mathcal{F}_{t+})$的停时。则对所有$t \ge 0$有$\mathbb{E}[M_{\tau \wedge t}] = \mathbb{E}[M_0]$。若几乎必然有$\tau < \infty$，且族$(M_{\tau \wedge t})_{t \ge 0}$一致可积（例如有界），则$\mathbb{E}[M_\tau] = \mathbb{E}[M_0]$。
:::

::: proof
对$0 \le \tau \wedge t \le t$用该定理。当$t \to \infty$时，几乎必然有$M_{\tau \wedge t} \to M_\tau$，因为当$t \ge \tau$时两者相等。由@thm:mct-vitali知，均值收敛。
:::

## 有漂移时的退出

对$\mu = 0$，鞅$B_t$给出退出概率，$B_t^2 - t$给出平均时间（@prop:brown-exit）。有漂移时，由指数鞅求第一个量，由$B_t$求第二个量。

::: proposition prop:ctm-wald (具有漂移的布朗运动的退出问题) {lean="none: the proof rests on optional stopping in continuous time, which is not in Lean yet"}
设$a, b > 0$和$\mu \ne 0$，且设$X$和$\tau$如@eq:ctm-opening。则$\mathbb{E}[\tau] < \infty$，且
$$ \mathbb{P}(X_\tau = a) = \frac{e^{2 \mu b} - 1}{e^{2 \mu b} - e^{-2 \mu a}} , \qquad \mathbb{E}[\tau] = \frac{(a + b) \, \mathbb{P}(X_\tau = a) - b}{\mu} . $$ {#eq:ctm-drift-exit}
对于$\mu \to 0$，两个值趋于$\frac{b}{a+b}$和$ab$。
:::

::: proof
*平均时间是有限的。* 若$\tau > n$，则对$k = 1, \ldots, n$有$\lvert X_k - X_{k-1} \rvert < a + b$。这些增量相互独立，服从分布$N(\mu, 1)$。因此存在数$p > 0$，使$\mathbb{P}(\tau > n) \le (1 - p)^n$成立，且$\mathbb{E}[\tau] \le \sum_{n \ge 0} \mathbb{P}(\tau > n) \le \frac1p$。

*概率。* 过程$M_t = e^{-2 \mu X_t} = e^{-2 \mu B_t - 2 \mu^2 t}$是参数为$\theta = -2\mu$的指数鞅。对$t \le \tau$有$-b \le X_t \le a$，因此$M_{\tau \wedge t}$有界。由@cor:ctm-unbounded得$\mathbb{E}[M_\tau] = 1$。由于$X_\tau \in \{-b, a\}$，数$q = \mathbb{P}(X_\tau = a)$满足
$$ q \, e^{-2 \mu a} + (1 - q) \, e^{2 \mu b} = 1 . $$

*平均时间。* 由$\mathbb{E}[B_{\tau \wedge t}] = 0$得$\mathbb{E}[X_{\tau \wedge t}] = \mu \, \mathbb{E}[\tau \wedge t]$。当$t \to \infty$时，由有界收敛，左边趋于$\mathbb{E}[X_\tau] = qa - (1 - q) b$；由单调收敛，右边趋于$\mu \, \mathbb{E}[\tau]$。

*小漂移。* 由展开式$e^x = 1 + x + \frac{x^2}{2} + O(x^3)$得$q = \frac{b}{a+b} \big(1 + \mu a + O(\mu^2)\big)$，因此$(a + b) q - b = \mu a b + O(\mu^2)$。
:::

第一个公式是对猜测@eq:ctm-walk-guess的分子和分母同乘$e^{2 \mu b}$得到的。

::: example ex:ctm-firm (该公司的答案)
对$\mu = -\frac12$、$a = 1$和$b = 2$，得$q = \frac{1 - e^{-2}}{e - e^{-2}} = 0.3348$和$\mathbb{E}[\tau] = 2(2 - 3q) = 1.9914$。平均时间与没有损失时几乎相同，没有损失时它是$ab = 2$（@fig:ctm-optional）。企业更快地到达下端，而这个下端更远。

对$\mu < 0$，令$b \to \infty$。事件“先到达$a$再到达$-b$”递增为“在某一时刻到达$a$”。所以
$$ \mathbb{P}\Big(\sup_{t \ge 0} (B_t + \mu t) \ge a\Big) = e^{-2 \lvert \mu \rvert a} , \qquad \mu < 0 , $$ {#eq:ctm-sup-drift}
而上确界服从速率为$2 \lvert \mu \rvert$的指数分布。对企业而言，这是$e^{-1} = 0.368$，在$a = 1$处。对$\mu > 0$，每个水平$a > 0$都几乎必然被到达。
:::

::: figure fig:ctm-optional {fig=p4-ctm-optional width=1.0 panels=2}
从$(-2, 1)$退出作为漂移$\mu$的函数。曲线是@prop:ctm-wald中的公式，每个实心点来自$4000$次模拟退出，桥步长为@alg:ctm-exit，网格为$\frac{1}{50}$，numpy随机种子为$12$。（a）在$1$处退出的概率。空心点是企业情形的公式值。（b）平均退出时间。它在$\mu \approx -0.23$处最大，这个漂移方向远离近端$1$。
:::

用同样的方法可以求出退出时间的整个分布。一个在两端取值相同的函数，把未知的退出位置变成了常数。

::: example ex:ctm-exit-transform (退出时间的分布)
设$\mu = 0$，$\lambda > 0$，$\theta = \sqrt{2 \lambda}$和$c = \frac{b - a}{2}$。过程
$$ Y_t = e^{-\lambda t} \cosh\big(\theta (B_t + c)\big) = \tfrac12 e^{\theta c} e^{\theta B_t - \theta^2 t/2} + \tfrac12 e^{-\theta c} e^{-\theta B_t - \theta^2 t/2} $$
是鞅，并且在$\tau$从$(-b, a)$退出之前有界。在$B_\tau = a$处和在$B_\tau = -b$处，有$\lvert B_\tau + c \rvert = \frac{a+b}{2}$。所以由@cor:ctm-unbounded得$\cosh(\theta c) = \mathbb{E}[e^{-\lambda \tau}] \cosh \frac{\theta (a+b)}{2}$，即
$$ \mathbb{E}[e^{-\lambda \tau}] = \frac{\cosh\big(\frac{a - b}{2} \sqrt{2 \lambda}\big)}{\cosh\big(\frac{a + b}{2} \sqrt{2 \lambda}\big)} . $$ {#eq:ctm-exit-transform}
当$\lambda$很小时，右边是$1 - \lambda \big(\frac{(a+b)^2}{4} - \frac{(a-b)^2}{4}\big) + O(\lambda^2) = 1 - \lambda ab + O(\lambda^2)$，由此再次得到平均时间$ab$。
:::

::: check chk:ctm-optional
1. 对$\mu = 0$，为何@prop:ctm-wald中的概率证明给不出任何结论？
2. 设$\tau = \inf\{t : B_t = 1\}$。$(B_{\tau \wedge t})_{t \ge 0}$是否一致可积？
3. 对$a = b$，求$\mathbb{P}(X_\tau = a)$，结果写成$\frac{1}{1 + e^{-2 \mu a}}$的形式。
:::
