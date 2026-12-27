---
title: 答案与解法
---

## 自我检测

::: answer chk:ctm-opening
1. 它是$\frac{1 - e^{-2}}{1 - e^{-4}} = \frac{1}{1 + e^{-2}} = 0.8808$。
2. 极限为$b \to \infty$。取$\mu = -\frac12$和$a = 1$，它等于$e^{2 \mu a} = e^{-1} = 0.368$。
3. 太大：它漏掉了那些路径回到同一步内之后再退出的情形。
:::

::: answer chk:ctm-filtrations
1. $\tau + c$是停时，因为$\{\tau + c \le t\} = \{\tau \le t - c\}$。一般地，$\max(\tau - c, 0)$不是停时：它能提前宣布$\tau$。
2. 几乎必然有$T_A = 0$，因为路径在每个区间$(0, \varepsilon)$内取正值。但$B_{T_A} = 0 \notin A$。
3. 一般不成立。在这样的网格时刻，我们必须知道$\tau$会在下一个网格时刻之前出现。
:::

::: answer chk:ctm-regularity
1. 第一步不成立。对二进时刻取上确界，几乎必然为$0$，而对$[0, 1]$取上确界为$1$。
2. 事件$\Lambda$依赖于所有时刻，而$N_t$是在$\Lambda$上分情况定义的。所以$\Lambda$必须在每个$\mathcal{F}_t$中。
3. 是，两者都成立。有界族一致可积，所以@prop:ctm-convergence适用。
:::

::: answer chk:ctm-optional
1. 对于$\mu = 0$，鞅是常数$1$。
2. 否则@cor:ctm-unbounded将得出$1 = \mathbb{E}[B_\tau] = 0$。
3. 由$w = e^{2 \mu a}$可得$\frac{w - 1}{w - 1/w} = \frac{w}{w + 1} = \frac{1}{1 + e^{-2 \mu a}}$。
:::

::: answer chk:ctm-strong-markov
1. 是的，由@prop:ctm-hitting-times的证明可知。由于$B_\tau = 0$，$B_{\tau + 1}$定律为$N(0, 1)$。
2. 取极限，$n \to \infty$。在时刻$\tau + t_i$处右连续，这对上述结论就够了。
3. 不对。几乎必然有$\tau < 1$，因为从时刻$1$起将路径倒过来看，它立刻取正值。在$\tau$之后，路径直至时刻$1$都不超过$B_\tau$，但布朗运动会立刻取正值。
:::

::: answer chk:ctm-reflection
1. 它是$\mathbb{P}(B_1 \ge 2) = 0.0228$。
2. 不对。$M$的路径递增，$\lvert B \rvert$的路径不递增。
3. $\frac2\pi \arcsin \frac12 = \frac13$。由$\frac2\pi \arcsin \frac{\sqrt3}{2} = \frac23$，第二个值也是$\frac13$。
:::

::: answer chk:ctm-dynkin
1. 函数$h$在$C^2$中于$0$处不属于这个空间，其中$d = 1$，并且在$0$处未定义，其中$d \ge 2$。对于$r > 0$，它可以在$0$附近被截断。
2. 它是$(1/2)^{3 - 2} = \frac12$。
3. 不对：左边是$1$，右边是$0$。该函数没有紧支集，且$\mathbb{E}[T_1] = \infty$。
:::

## 练习题

::: solution exr:ctm-max-numbers
由@cor:ctm-maximum可得，它们的值分别为$2(1 - \Phi(1)) = 0.3173$和$2(1 - \Phi(\frac12)) = 0.6171$。由@eq:ctm-bridge可得，最后一个的值是$e^{-2} = 0.1353$。
:::

::: solution exr:ctm-exit-numbers
这里 $\mu = 1$、$a = 2$ 和 $b = 1$。所以 $q = \frac{e^2 - 1}{e^2 - e^{-4}} = 0.8668$ 和 $\mathbb{E}[\tau] = 3q - 1 = 1.6004$。无漂移时是 $ab = 2$。
:::

::: solution exr:ctm-one-martingale
像@prop:ctm-wald中那样使用$e^{-2 \mu X_t}$。当$\mu = 0$时，方程$q e^{-2 \mu a} + (1 - q) e^{2 \mu b} = 1$变为$0 = 0$。先减去$1$，再除以$2 \mu$。然后由$\mu \to 0$得到$-qa + (1 - q) b = 0$，这是鞅$B_t$的方程。对于$b \to \infty$，当$\mu > 0$时$q \to 1$，当$\mu < 0$时$q \to e^{2 \mu a}$。
:::

::: solution exr:ctm-hitting
1. 集合$F_n$是闭集，且递增到$G$，所以$T_{F_n}$递减，且都不小于$T_G$。若$t > T_G$，则存在$s < t$使$X_s \in G$。那么对充分大的$n$有$X_s \in F_n$，故$T_{F_n} < t$。因此$\{T_G < t\} = \bigcup_n \{T_{F_n} < t\} \in \mathcal{F}_t$。
2. 考虑满足以下条件的集合$A \subseteq \Omega$所构成的类：在$[0, 1]$上取值相同的两条路径，要么都属于$A$，要么都不属于。它是一个σ代数，且对$u \le 1$包含$\{X_u \in C\}$，所以它包含$\mathcal{F}_1$。路径$w(s) = s$和$w'(s) = 1 - \lvert s - 1 \rvert$在$[0, 1]$上取值相同。但$T_{(1, \infty)}(w) = 1$而$T_{(1, \infty)}(w') = \infty$。所以$\{T_{(1, \infty)} \le 1\} \notin \mathcal{F}_1$。
:::

::: solution exr:ctm-drift-passage
1. 设$\tau_b$为离开$(-b, a)$的时间。当$b \to \infty$时，$\tau_b$递增到$T$，因为路径在有界区间上有界。把@eq:ctm-drift-exit中的$q$用于$\mu \, \mathbb{E}[\tau_b] = a - (a + b)(1 - q)$和$1 - q = \frac{1 - e^{-2 \mu a}}{e^{2 \mu b} - e^{-2 \mu a}}$。所以$(a + b)(1 - q) \to 0$，由单调收敛可得$\mathbb{E}[T] = a / \mu$。
2. 设$\theta = \sqrt{\mu^2 + 2 \lambda} - \mu \ge 0$。则$\theta \mu + \frac{\theta^2}{2} = \lambda$，所以$e^{\theta X_t - \lambda t} = e^{\theta B_t - \theta^2 t/2}$是鞅。当$t \le T$时，它不超过$e^{\theta a}$，且$T < \infty$几乎必然成立。由@cor:ctm-unbounded得$1 = \mathbb{E}[e^{\theta a - \lambda T}]$。
3. 设$\psi(\lambda) = -a(\sqrt{\mu^2 + 2 \lambda} - \mu)$。由前两阶矩的单调收敛，当$\lambda \downarrow 0$时，$\psi''(\lambda) = a (\mu^2 + 2 \lambda)^{-3/2}$趋于方差。所以$\operatorname{Var}(T) = a/\mu^3$。
:::

::: solution exr:ctm-maximum-process
1. $M_t$与$\lvert B_t \rvert$同分布，所以$\mathbb{E}[M_t] = \sqrt{2t/\pi}$和$\operatorname{Var}(M_t) = t (1 - \frac2\pi)$。
2. 对$s \le t$设$\hat B_s = B_{t-s} - B_t$。它是均值为$0$、协方差为$\min(s, s')$的高斯过程，路径连续。所以它是$[0, t]$上的布朗运动，且$M_t - B_t = \max_{s \le t} \hat B_s$与$\lvert B_t \rvert$同分布。
3. 由第2部分，$t = \mathbb{E}[(M_t - B_t)^2] = t - 2 \, \mathbb{E}[M_t B_t] + t$，所以$\mathbb{E}[M_t B_t] = \frac t2$和$\mathbb{E}[M_t (M_t - B_t)] = \frac t2$。两个均值的乘积是$\frac{2t}{\pi} \ne \frac t2$。它们不独立。
:::

::: solution exr:ctm-cauchy
1. 由@prop:ctm-first-passage，$T + T'$与$T_2$同分布，即与$4 T_1$同分布。同理，$n$个副本的平均值与$\frac1n T_n$同分布，即与$n T_1$同分布。它依概率趋于$\infty$。
2. $T_a$是$X$的函数，所以与$Y$独立。由Fubini定理，取$u = \frac1t$，$y$处的密度为
$$ \int_0^\infty \frac{e^{-y^2/(2t)}}{\sqrt{2 \pi t}} \cdot \frac{a \, e^{-a^2/(2t)}}{\sqrt{2 \pi t^3}} \, dt = \frac{a}{2 \pi} \int_0^\infty e^{-(a^2 + y^2) u/2} \, du = \frac{a}{\pi (a^2 + y^2)} . $$
:::

::: solution exr:ctm-next-zero
1. 过程$t^{-1/2} B_{tu}$（$u \ge 0$）是布朗运动。$B$在$[s, t]$中没有零点，当且仅当该过程在$1$之前的最后一个零点小于$\frac st$。使用@prop:ctm-arcsine-last-zero。
2. 对于$t > 1$，$\{d_1 > t\}$说明$[1, t]$中没有零点。所以取$s = \frac1t$时$\mathbb{P}(1/d_1 < s) = \frac2\pi \arcsin \sqrt s$成立，且$1/d_1$服从反正弦律。由于$\arcsin x \ge x$，所以$\mathbb{E}[d_1] \ge \int_1^\infty \frac2\pi t^{-1/2} \, dt = \infty$。由@prop:ctm-hitting-times在$[1, t]$上的证明，它是停时。
:::

::: solution exr:ctm-optional-ui
1. 由@prop:ctm-convergence得$M_t = \mathbb{E}[M_\infty \mid \mathcal{F}_t]$。由@thm:ctm-optional-stopping得$M_{\tau \wedge n} = \mathbb{E}[M_n \mid \mathcal{F}_{(\tau \wedge n)+}]$，所以$\mathbb{E} \lvert M_{\tau \wedge n} \rvert \le \mathbb{E} \lvert M_\infty \rvert$，且由Fatou引理，$M_\tau$可积。设$A \in \mathcal{F}_{\tau+}$和$A_n = A \cap \{\tau < n\}$。此事件属于$\mathcal{F}_n$，也属于$\mathcal{F}_{(\tau \wedge n)+}$，所以
$$ \mathbb{E}[M_\tau ; A_n] = \mathbb{E}[M_{\tau \wedge n} ; A_n] = \mathbb{E}[M_n ; A_n] = \mathbb{E}[M_\infty ; A_n] . $$
令$n \to \infty$，并在两边加上$\mathbb{E}[M_\infty ; A \cap \{\tau = \infty\}]$：$\mathbb{E}[M_\tau ; A] = \mathbb{E}[M_\infty ; A]$。所以$M_\tau = \mathbb{E}[M_\infty \mid \mathcal{F}_{\tau+}]$，对$\sigma$也同样成立。由塔式法则得到结论。
2. 设$s < t$且$A \in \mathcal{F}_s$。令时间$\tau$在$A$上等于$s$，在其余处等于$t$。它是停时，常数$t$也是停时。所以$\mathbb{E}[X_s ; A] + \mathbb{E}[X_t ; A^c] = \mathbb{E}[X_0] = \mathbb{E}[X_t]$。因此$\mathbb{E}[X_s ; A] = \mathbb{E}[X_t ; A]$。
:::

::: solution exr:ctm-not-strong
1. 在$\{X_s > 0\}$上，有$X_t = X_s + t - s$。在$\{X_s = 0\} = \{\xi \ge s\}$上，所有满足$u \le s$的$X_u$都等于$0$，所以$\mathcal{F}_s$只给出这一事件。指数分布无记忆性，所以在那里$X_t$与$\max(t - s - \xi, 0)$同分布。
2. $\{\xi < t\} = \{X_t > 0\} \in \mathcal{F}_t$。对所有$u \ge 0$，有$X_\xi = 0$和$X_{\xi + u} = u$。从$0$重新开始，要等待一个指数分布的时间。
3. 极限。对$\tau_n > \xi$，状态$X_{\tau_n}$为正，未来是直线$X_{\tau_n} + u$。当$n \to \infty$时，状态趋于$0$，但未来的分布不趋于从$0$开始时的分布。在$B$的证明中，$W^n$的分布与状态无关，所以不会出现这个问题。
:::

::: solution exr:ctm-two-levels
1. $T - T_a$是$W$首次等于$-(a + b)$的时刻。它与$T_a$独立，且与$T_{a+b}$同分布，所以由@prop:ctm-first-passage，$T$与$T_{2a+b}$同分布。在$T_a$处反射的路径首次到达$2a + b$的时刻是$T$，这给出同样的结果。
2. 设$E$和$E'$分别为事件：$B$在时刻$t$前到达$a$、到达$-a$。两者的概率都是$\mathbb{P}(M_t \ge a)$，且两者中间的事件是$E \cup E'$。这给出上界。在$E \cap E'$上，路径在时刻$t$前从一个水平到另一个水平。由第1部分取$b = a$，对两种顺序都有$\mathbb{P}(E \cap E') \le 2 \, \mathbb{P}(M_t \ge 3a)$。
3. $4 (1 - \Phi(1)) = 0.6346$ 和 $4 (1 - \Phi(1)) - 4 (1 - \Phi(3)) = 0.6292$。
:::

::: solution exr:ctm-closest
1. 几乎必然有$\lvert B_t \rvert \to \infty$，所以下确界能达到。对$0 < r < \lvert x \rvert$，下确界不超过$r$，当且仅当$S_r < \infty$，其概率为$r / \lvert x \rvert$。
2. 设$\tau = S_r \wedge S_R$和$q = \mathbb{P}_x(S_r < S_R)$。对$\lvert y \rvert^2$应用Dynkin公式，并在半径为$R$的圆盘外截断，得$2 \, \mathbb{E}_x[\tau] = \mathbb{E}_x \lvert B_\tau \rvert^2 - \lvert x \rvert^2 \ge (1 - q) R^2 - \lvert x \rvert^2$。由于$1 - q = \frac{\ln \lvert x \rvert - \ln r}{\ln R - \ln r}$，当$R$时它趋于$\infty$，且$S_r \ge \tau$。
3. 对开集$\{\lvert y \rvert < \frac1n\}$和$\{\lvert y \rvert > n\}$使用@prop:ctm-recurrence的第2部分。
:::

::: solution exr:ctm-hunt
1. 这是一道阅读题。与@thm:ctm-strong-markov中的时刻和σ代数$\mathcal{F}_{\tau+}$作比较。
2. 对固定的$r$，过程$(X_{r+t} - X_r)_t$有独立增量，且其增量的分布与$X$相同，所以它与$X$同分布。它与$\mathcal{F}_r$独立：由独立增量，它对所有$u_i \le r$与$X_{u_1}, \ldots, X_{u_k}$独立，而这类事件构成一个π系。所以@eq:ctm-strong-grid成立，其中用$X$代替$B$。取极限时$\tau_n > \tau$且$\tau_n \to \tau$，所以由右连续得$X_{\tau_n + t} - X_{\tau_n} \to X_{\tau + t} - X_\tau$。其余证明不变。
3. $\{J \le t\} = \{N_t \ge 1\}$，所以$J$是停时。在$J$之后，新的泊松过程开始，且与$J$独立。在$1$之前的最后一个跳变（若没有跳变则取$1$）不是停时：它之后到时刻$1$前都没有跳变。
:::

::: solution exr:ctm-kakutani
1. 设$\sigma$为从闭盘$U$中以中心$z$出发的退出时间。在$\sigma$之后的路径是起点为$B_\sigma$的布朗运动，并且在相同点离开$U$。因此，由强马尔可夫性质和福比尼定理得$\omega(z) = \mathbb{E}_z[\omega(B_\sigma)]$。由@prop:bmc-rotation可知，$B_\sigma$在圆周上服从均匀分布。对半径取平均可得，$\omega(z)$是$\omega$在盘内的平均值。半径相同的盘，其中心分别为$z$和$z'$，两者之间的差异集合面积随$z' \to z$趋于$0$，且$0 \le \omega \le 1$。所以$\omega$是连续的。
2. 若$\omega(z) = 0$，则连续函数$\omega \ge 0$在以$z$为中心的圆盘上的平均值为$0$，因此$\omega = 0$在此圆盘上成立。故$\{\omega = 0\}$是开集。由连续性可知其在$U$中闭合。由于$U$连通，故其为空集或$U$。
3. 由@prop:ctm-recurrence，$\omega(z) = \frac{\ln R - \ln \lvert z \rvert}{\ln R - \ln r}$。对于$r \to 0$，它趋近于$0$：路径看不到任何一个点。
4. 这是一个阅读任务。我们假设$U$有界，因此$\mathbb{E}_z[\tau] < \infty$由@ex:ctm-ball得出。
:::

::: solution exr:ctm-compute
以种子$6$为例，十类中的分数是

| 年级 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 模拟 | 0.2061 | 0.0912 | 0.0738 | 0.0665 | 0.0635 | 0.0642 | 0.0666 | 0.0741 | 0.0914 | 0.2028 |
| 精确值 | 0.2048 | 0.0903 | 0.0738 | 0.0669 | 0.0641 | 0.0641 | 0.0669 | 0.0738 | 0.0903 | 0.2048 |

仅改变符号时，第一类得到$0.2511$，最后一类得到$0.1636$。两格时间之间若有零对，不会产生符号变化。因此最后的符号变化发生得太早，左侧的类别获得优势。
:::

::: solution exr:ctm-lean
Mathlib 中的引理`IsBrownianReal.neg`陈述如下。其证明利用了有限维分布是具有相同协方差的高斯分布这一事实，以及$-B$在$B$具有连续路径时也具有连续路径这一性质。

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (-B) P :=
  hB.neg
```
:::

::: solution exr:ctm-enlarge
设 $s < s_n < t$与 $s_n \downarrow s$，且设 $A \in \mathcal{F}_{s+}$。则 $A \in \mathcal{F}_{s_n}$，因此 $\mathbb{E}[M_t ; A] = \mathbb{E}[M_{s_n} ; A]$。变量 $M_{s_n} = \mathbb{E}[M_t \mid \mathcal{F}_{s_n}]$是统一可积的（@prop:mconv-cexp-ui），且趋于 $M_s$，所以它们在 $L^1$中收敛。故 $\mathbb{E}[M_t ; A] = \mathbb{E}[M_s ; A]$，且 $M_s$是 $\mathcal{F}_{s+}$-可测的。一个 $\bar{\mathcal{F}}_s$与这样的 $A$相差一个零测集，而零测集不会改变均值。
:::

::: solution exr:ctm-second-moment
1. 设 $D = B_t - B_s$ 对于 $s < t$。它与 $\mathcal{F}_s$ 相互独立，具有 $\mathbb{E}[D^2] = t - s$ 和 $\mathbb{E}[D^4] = 3 (t - s)^2$。因此，$B_t^4 - 6 t B_t^2 + 3 t^2$ 的条件期望为
$$ B_s^4 + 6 (t - s) B_s^2 + 3 (t - s)^2 - 6t (B_s^2 + t - s) + 3 t^2 = B_s^4 - 6 s B_s^2 + 3 s^2 . $$
2. 如同@prop:ctm-wald，$\mathbb{P}(\tau > n)$至少以几何速度递减，因此$\mathbb{E}[\tau^2] < \infty$。在$\tau$处停止的鞅的绝对值最多为$a^4 + 6 a^2 \tau + 3 \tau^2$。由控制收敛定理得$a^4 - 6 a^2 \, \mathbb{E}[\tau] + 3 \, \mathbb{E}[\tau^2] = 0$。结合$\mathbb{E}[\tau] = a^2$，可得$\mathbb{E}[\tau^2] = \frac53 a^4$和$\operatorname{Var}(\tau) = \frac23 a^4$。
:::
