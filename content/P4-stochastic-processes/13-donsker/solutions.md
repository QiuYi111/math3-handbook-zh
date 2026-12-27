---
title: 答案与解法
---

## 自我检测

::: answer chk:dnsk-opening
1. 斜率是$\sqrt n \, \xi_k / \sigma$。典型的斜率像$\sqrt n$这样增长。
2. 由@thm:brown-walk-reflection，它等于$\mathbb{P}(S_4 \ge 2) + \mathbb{P}(S_4 > 2) = \frac{5}{16} + \frac{1}{16} = 0.375$。这比极限大。
3. 由强大数律，当$m > 0$时它几乎必然趋于$+\infty$，当$m < 0$时趋于$-\infty$，就像$m t \sqrt n$一样。
:::

::: answer chk:dnsk-space
1. 是的，它是闭集$\{x(t) \le 1\}$的交。所以对这个集合$F$有$\limsup_n \mathbb{P}(X_n \in F) \le \mathbb{P}(X \in F)$。
2. 是的，根据@ex:dnsk-functionals的第一部分。
3. 例如$x(t) = \sin(2 \pi t)$。它有三个零点，与它接近的路径在远离这些零点的地方符号相同。
:::

::: answer chk:dnsk-tightness
1. 对帐篷路径，第二个条件不成立，因为当$n \ge \frac1\delta$时$\omega_{x_n}(\delta) = 1$。对常值路径，第一个条件不成立。
2. 不是。当$n \ge 5$且$n \delta \ge \pi$时，区间$[0, 1]$内含有$\sin(nt)$的一个最大值和一个最小值，两者距离至多$\delta$。所以$\omega_{X_n}(\delta) = 2 \lvert Z \rvert$，而$\mathbb{P}(2 \lvert Z \rvert \ge \varepsilon)$与$\delta$无关。
3. 是的。路径的紧集$K$是有界的，所以对某个$a$有$\max_t \lvert x(t) \rvert \le a$在$K$上成立。
:::

::: answer chk:dnsk-donsker
1. 最后一步。把可忽略的界$o(L^{-2})$换成界$L^{-2}$，右边只能得到$\frac{36}{\varepsilon^2}$，而它不趋于$0$。
2. 极限是$B_1 - 2 B_{1/2} = (B_1 - B_{1/2}) - B_{1/2}$。这是服从$N(0, \frac12)$规律的两个独立变量之和，因此其分布规律为$N(0, 1)$。
3. 对于布朗运动，由于步长$\xi_k - m$的均值为$0$、方差为$1$。
:::

::: answer chk:dnsk-uses
1. 极限是$\mathbb{P}(\max_{t \le 1} \lvert B_t \rvert \ge 1)$。函数$\max_t \lvert x(t) \rvert$是连续的。它在$B$下的分布于$1$处无原子，因为$\max B$和$\min B$具有密度。
2. $u_0 = 1$、$u_2 = \frac12$和$u_4 = \frac38$。概率是$\frac38, \frac14, \frac38$。
3. 由反正弦定律的对称性可知，该极限等于$\frac1{10}$处的值，即$0.2048$。
:::

::: answer chk:dnsk-skorokhod
1. $(U, V) = (-1, 3)$ 以概率 $1$。
2. $\mathbb{E}[\tau] = \frac12$的方差。以概率$\frac12$，水平为$(0, 0)$和$\tau = 0$。否则，水平为$(-1, 1)$，且退出时间的均值为$1$。
3. $\tau_k$ 的强定律需要它。如果 $\mathbb{E}[\tau] = \infty$，则几乎必然有 $\frac{\tau_k}{k} \to \infty$，且该随机游走不会接近 $B_k$。
:::

::: answer chk:dnsk-lil
1. 它们是$1$和$\infty$，因为$\psi(n) / \sqrt n \to \infty$。
2. 该命题说的是对所有足够大的$n$同时成立。依概率收敛允许的是：对无穷多个$n$，$\tau_n$都远离$n$，这一点几乎必然成立。
3. 不。这是关于每个$\widetilde{W}_n$各自所服从的分布规律的陈述。该定理中的事件同时依赖于所有$n$。
:::

## 练习题

::: solution exr:dnsk-separable
设$x \in C[0, 1]$，$\varepsilon > 0$。选取$n$使$\omega_x(\frac1n) \le \varepsilon$，并取有理数$q_k$使$\lvert q_k - x(\frac kn) \rvert \le \varepsilon$。设$p$为以$p(\frac kn) = q_k$为顶点的折线多边形。对$t \in [\frac{k-1}{n}, \frac kn]$，$q_{k-1}$和$q_k$与$x(t)$之差都不超过$2 \varepsilon$，且$p(t)$介于二者之间。于是$\lVert p - x \rVert_\infty \le 2 \varepsilon$。这样的多边形只有可数多个。
:::

::: solution exr:dnsk-continuous
1. 在每条路径上，由@ex:dnsk-functionals。所以$B$就是这样一条路径。
2. 在$x$处连续，当且仅当$\max x \ne 1$。若$\max x = 1$，则$x - \frac1n$给出$0$，$x$给出$1$。由于$\max B$服从$\lvert B_1 \rvert$的分布规律，$\mathbb{P}(\max B = 1) = 0$。
3. 假设$x$在$[\frac12, 1]$处没有零点，或者它在此处取正值和负值。那么所有接近$x$的路径都表现相同，且$h$在$x$处连续。在另一种情况下，$x$有一个零点且符号不变，而其中一个$x \pm \frac1n$没有零点。这种情况需要$\min x = 0$或$\max x = 0$在$[\frac12, 1]$上成立。对于$B$，其概率为$0$，如同@prop:dnsk-arcsine的证明所示。
:::

::: solution exr:dnsk-minimum
均值是$0$，方差是$\frac{(2 \sqrt 3)^2}{12} = 1$。现在$-S$是同类的随机游走，且$\min S_k = -\max(-S_k)$。由@prop:dnsk-maximum可知，极限是$2 \Phi(1) - 1 = 0.6827$和$2 (1 - \Phi(2)) = 0.0455$。
:::

::: solution exr:dnsk-converse
1. $X_n(0) \Rightarrow X(0)$在$\mathbb{R}$上成立，所以初始值是紧的。对固定的$\delta$，映射$x \mapsto \omega_x(\delta)$连续，因此$\omega_{X_n}(\delta) \Rightarrow \omega_X(\delta)$，且
$$ \limsup_{n \to \infty} \mathbb{P}(\omega_{X_n}(\delta) \ge \varepsilon) \le \mathbb{P}(\omega_X(\delta) \ge \varepsilon) . $$
右边在$\delta \to 0$时趋于$0$，因为$X$具有连续路径。使用@thm:dnsk-tightness。
2. 对固定的时间$\mathbb{P}(X_n(t_i) \ne 0 \text{ for some } i \le m) \le \frac{2m}{n} \to 0$成立，所以有限维分布收敛到路径$0$的分布。对$n \ge 2$，时间$T \pm \frac1n$之一落在$[0, 1]$中，此时$X_n$等于$0$，而$X_n(T) = 1$。因此对$n \ge \max(2, \frac1\delta)$有$\omega_{X_n}(\delta) = 1$，所以该序列不是紧的。
:::

::: solution exr:dnsk-half
1. 该事件是$\{\widetilde{W}_{2n}(\frac12) > 0, \, \widetilde{W}_{2n}(1) > 0\}$。极限定律具有密度，因此概率趋近于$\mathbb{P}(X > 0, \, X + Y > 0)$，其中$X = B_{1/2}$和$Y = B_1 - B_{1/2}$相互独立，服从$N(0, \frac12)$的分布。$(X, Y)$的分布在旋转下不变。这两个条件描述了一个角度为$135$度的扇形，因此概率为$\frac{135}{360} = \frac38$。
2. 左边是$\frac1n \sum_{k=1}^n \widetilde{W}_n(\frac kn)^2$。借助$\eta_n = \max_{k \le n} \lvert \xi_k \rvert / (\sigma \sqrt n)$，它与$\int_0^1 \widetilde{W}_n(t)^2 \, dt$之差至多为$2 \eta_n \max_t \lvert \widetilde{W}_n(t) \rvert$。这在概率上趋于$0$，因为$\eta_n$成立，且最大值依分布收敛。泛函$\int_0^1 x(t)^2 \, dt$连续，所以@cor:dnsk-functionals与Slutsky引理合起来给出结论。极限的均值为$\int_0^1 t \, dt = \frac12$。
:::

::: solution exr:dnsk-etemadi
1. 设$A_k$为“$k$是使$\lvert S_k \rvert \ge 3 \lambda$成立的第一个指标”这一事件。在$A_k \cap \{\lvert S_n \rvert < \lambda\}$上，有$\lvert S_n - S_k \rvert > 2 \lambda$，且该事件与$A_k$独立。所以
$$ \begin{aligned} \mathbb{P}\big(\max_{k \le n} \lvert S_k \rvert \ge 3 \lambda\big) &\le \mathbb{P}(\lvert S_n \rvert \ge \lambda) + \sum_{k=1}^n \mathbb{P}(A_k) \, \mathbb{P}(\lvert S_n - S_k \rvert > 2 \lambda) \\ &\le \mathbb{P}(\lvert S_n \rvert \ge \lambda) + \max_{k \le n} \mathbb{P}(\lvert S_n - S_k \rvert > 2 \lambda) . \end{aligned} $$
若$\lvert S_n - S_k \rvert > 2 \lambda$，则$\lvert S_n \rvert \ge \lambda$或$\lvert S_k \rvert \ge \lambda$。因此最后一项至多为$2 \max_k \mathbb{P}(\lvert S_k \rvert \ge \lambda)$。
2. 设 $\lambda = \frac13 L \sqrt n$。由中心极限定理可知，存在一个依赖于 $L$ 的 $k_0$，其满足 $\mathbb{P}(\lvert S_k \rvert \ge \frac L3 \sqrt k) \le \mathbb{P}(\lvert Z \rvert \ge \frac L3) + L^{-3}$ 对于 $k \ge k_0$ 成立。对于 $k_0 \le k \le n$，相同的界限也适用于 $\mathbb{P}(\lvert S_k \rvert \ge \lambda)$。对于 $k < k_0$，切比雪夫不等式给出 $\frac{9 k_0}{L^2 n}$，当 $n \to \infty$ 趋于无穷时，它趋近于 $0$。因此，$\mathbb{P}(\max_k \lvert S_k \rvert \ge L \sqrt n)$ 的上界至多为 $3 \, \mathbb{P}(\lvert Z \rvert \ge \frac L3) + 3 L^{-3}$。乘以 $L^2$ 并令 $L \to \infty$。
:::

::: solution exr:dnsk-joint
从$C[0, 1]$到$\mathbb{R}^2$的映射$x \mapsto (\max x, x(1))$是连续的。因此$(M_n, S_n) / \sqrt n \Rightarrow (\max_{t \le 1} B_t, B_1)$。由@cor:ctm-maximum可知极限具有密度，所以集合$\{m \ge 1, \, x \le 0\}$的边界概率为$0$。推论的第一部分结合$a = 1$和$x = 0$，给出极限$\mathbb{P}(B_1 \ge 2) = 0.0228$。
:::

::: solution exr:dnsk-uniform-embedding
1. 这里$c = \int_0^1 \frac v2 \, dv = \frac14$。密度在$[-1, 0] \times [0, 1]$上是$4 (v - u) \cdot \frac12 \cdot \frac12 = v - u$。它的积分是$\int_0^1 v \, dv + \int_0^1 r \, dr = 1$。
2. $V$的密度是$v + \frac12$。因此$\mathbb{P}(V > \frac12) = \frac14 + \frac38 = \frac58$。路径到达远水平比到达近水平更少，所以远水平必须被赋予更多的机会。
3. $(U, V) \subseteq (-1, 1)$，因此路径不会晚于$(-1, 1)$离开。$\mathbb{E}[\tau]$是方差$\frac13$。
:::

::: solution exr:dnsk-last-zero
1. $S_j \ge 0$对所有$j \le 2m$成立，当且仅当这$2m$条边都在横轴上方。由@eq:dnsk-discrete-arcsine取$k = n = m$，该事件的概率为$u_{2m} u_0 = u_{2m}$。$S_1, \ldots, S_{2m}$全为正，当且仅当$S_1 = 1$，并且第一步之后的游走在$2m - 1$步内不降到起点以下。在$2m - 1$步之后，它与起点的距离是奇数。因此，若它不为负，就至少为$1$，而第$2m$步不可能使它变负。所以概率为$\frac12 u_{2m}$。由对称性，没有零点的概率为$u_{2m}$。
2. 最后一个零点出现在$2k$，当且仅当$S_{2k} = 0$且$2k$之后的游走在$2n - 2k$步内没有零点。这两个事件相互独立。
:::

::: solution exr:dnsk-bounded-steps
1. 取$\delta = \frac1r$，其中$r$为正整数。这已足够，因为$\omega_x(\delta)$随$\delta$递增。使用@eq:dnsk-block-bound，取长度为$\frac1r$的$r$个块：
$$ \mathbb{P}(\omega_{X_n}(\delta) \ge \varepsilon) \le \frac1\delta \sup_s \mathbb{P}\big(\max_{s \le t \le s + \delta} \lvert X_n(t) - X_n(s) \rvert \ge \tfrac\varepsilon3\big) . $$
所以这些分布规律具有一致小的连续模，且@thm:dnsk-tightness适用。
2. *紧性。* 设$n \ge \frac1\delta$，$i = \lfloor ns \rfloor$。块$[s, s + \delta]$位于$i$之后的$m = \lceil n \delta \rceil + 1 \le 3 n \delta$步所对应的时间之内。所以该块上的最大值至多为$\frac{2}{\sqrt n} \max_{j \le m} \lvert S_{i+j} - S_i \rvert$。@lem:dnsk-maximal第1部分的证明只用到独立性和方差。由于$\mathbb{E}[\xi_k^4] \le c^2$，我们有$\mathbb{E}[(S_{i+m} - S_i)^4] \le c^2 m + 3 m^2$。对$\lambda = \frac14 \varepsilon \sqrt n$和$96 \delta \le \varepsilon^2$，有$\lambda^2 \ge 2m$，所以第1部分中的概率至多为
$$ 2 \, \mathbb{P}(\lvert S_{i+m} - S_i \rvert \ge \lambda) \le \frac{2 \cdot 256 \, (3 c^2 n \delta + 27 n^2 \delta^2)}{\varepsilon^4 n^2} $$
对所有$s$成立。它在$n$中的上极限是$\delta^2 / \varepsilon^4$的常数倍，这个量与$\delta$相比很小。

   *有限个时刻。* 在@lem:dnsk-fdd的证明中，用林德伯格–费勒定理（@thm:lind-lindeberg-feller）代替中心极限定理。它的条件成立，因为步长有界，且块的方差趋于无穷大。$\sqrt n$上的最大步长至多为$c / \sqrt n$。现在使用@prop:dnsk-fdd-tight。
:::

::: solution exr:dnsk-exponential-ks
1. 当$0 < t_1 < \cdots < t_{n+1}$时，$(T_1, \ldots, T_{n+1})$的密度为$e^{-t_{n+1}}$。给定$T_{n+1} = s$时，它关于其余变量为常数。所以在给定$T_{n+1} = s$的条件下，向量$(T_1, \ldots, T_n) / s$在$0 < u_1 < \cdots < u_n < 1$上均匀分布，这正是顺序统计量的分布规律。这个分布规律不依赖于$s$。
2. 我们有$D_n = \max_i \max\big(\frac in - U_{(i)}, \, U_{(i)} - \frac{i-1}{n}\big)$。又有$0 \le \frac in - \frac{i}{n+1} = \frac{i}{n(n+1)} \le \frac{1}{n+1}$和$0 \le \frac{i}{n+1} - \frac{i-1}{n} = \frac{n+1-i}{n(n+1)} \le \frac{1}{n+1}$。所以每个内部最大值与$\lvert U_{(i)} - \frac{i}{n+1} \rvert$之差至多为$\frac{1}{n+1}$。
3. 设$S_i = T_i - i$。这是一条步长为$E_i - 1$的游走。设$\widetilde{W}_{n+1}$为它的折线多边形。则
$$ \sqrt{n+1} \, \Big(\frac{T_i}{T_{n+1}} - \frac{i}{n+1}\Big) = \frac{n+1}{T_{n+1}} \Big( \widetilde{W}_{n+1}\big(\tfrac{i}{n+1}\big) - \tfrac{i}{n+1} \widetilde{W}_{n+1}(1) \Big) . $$
泛函$x \mapsto \max_t \lvert x(t) - t x(1) \rvert$是连续的，而对折线多边形来说，最大值在顶点处取到。该因子几乎必然趋于$1$。由@thm:dnsk-donsker和Slutsky引理，$i$上最大绝对值的最大值依分布收敛到$\max_t \lvert B_t - t B_1 \rvert$。由第2部分，对$\sqrt n \, D_n$也同样成立。
:::

::: solution exr:dnsk-embedding-rate
1. 设水平$u < 0 < v$固定。过程$B_t^4 - 6 t B_t^2 + 3 t^2$是鞅（@exr:ctm-second-moment）。在$\rho = \tau \wedge T$处停止它。由$a = \mathbb{E}[\rho^2]$和$b = \mathbb{E}[B_\rho^4]$可得$3a \le b + 3a = 6 \, \mathbb{E}[\rho B_\rho^2] \le 6 \sqrt{ab}$，因此$a \le 4b$。令$T \to \infty$：$a$趋于$\mathbb{E}[\tau^2]$，且$b \to \mathbb{E}[B_\tau^4]$因为$B_\rho$有界。对于$u = v = 0$，两边均为$0$。对水平取平均即可得到结论。
2. 设$D = 4 \, \mathbb{E}[\xi_1^4]$，因此有$\operatorname{Var}(\tau_n) \le nD$和$\mathbb{E}[\tau_n] = n$。选取$K$，使$\frac{D}{K^2} \le \frac\eta2$成立。则在概率至少为 1−$\frac\eta2$时，$\lvert \tau_n - n \rvert \le K \sqrt n$成立。此时，$\lvert B_{\tau_n} - B_n \rvert$至多是$\lvert B_r - B_n \rvert$在满足$\lvert r - n \rvert \le K \sqrt n$的那些时间$r \ge 0$上的最大值。从$n$向前和向后看，增量分别构成布朗运动。因此，最大值超过$C n^{1/4}$的概率至多为$8 \, \mathbb{P}(B_1 \ge C / \sqrt K)$，当$C$很大时该值至多为$\frac\eta2$。
:::

::: solution exr:dnsk-limit-points
设$a_n = S_n / (\sigma \psi(n))$。由@thm:dnsk-hartman-wintner可知，几乎必然所有极限点都位于$[-1, 1]$中，并且$\pm 1$都是极限点。对于$\varepsilon > 0$，有$\sum_n \mathbb{P}(\lvert \xi_n \rvert > \varepsilon \sqrt n) \le \mathbb{E}[\xi_1^2] / \varepsilon^2 < \infty$。由博雷尔-坎特利引理，几乎必然有$\xi_n / \sqrt n \to 0$。因此
$$ \lvert a_{n+1} - a_n \rvert \le \frac{\lvert \xi_{n+1} \rvert}{\sigma \psi(n+1)} + \lvert a_n \rvert \Big(1 - \frac{\psi(n)}{\psi(n+1)}\Big) \to 0 . $$
设$-1 < c < 1$。该序列无限次低于$c$，也无限次高于$c$。因此它无限次跨过$c$，且步长趋于$0$。故$c$是一个极限点。
:::

::: solution exr:dnsk-donsker-paper
这是一个阅读任务。请注意他所考虑的函数泛函类别、他假设的矩，以及从有限个时间点过渡到整条路径的方法。在我们的证明中，有限个时间点上的中心极限定理和块最大值的界是分开处理的。试着找出这两部分在论文中的位置。
:::

::: solution exr:dnsk-strassen
1. 设$a_k = \lvert S_k - B_k \rvert$。由@eq:dnsk-strong-approximation可知，几乎必然有$a_k / \psi(k) \to 0$。函数$\psi$递增趋于$\infty$。对于$3 \le k_0 < n$，
$$ \frac{1}{\psi(n)} \max_{k \le n} a_k \le \frac{1}{\psi(n)} \max_{k \le k_0} a_k + \sup_{k > k_0} \frac{a_k}{\psi(k)} . $$
设 $n \to \infty$，然后 $k_0 \to \infty$。
2. 这是一个阅读任务。第1部分说明，只需对布朗运动回答这个问题即可。通常引用的答案是满足$x(0) = 0$和$\int_0^1 x'(t)^2 \, dt \le 1$的绝对连续路径$x$的集合。为验证这一点，看时间$1$。由柯西-施瓦茨不等式，这些路径满足$\lvert x(1) \rvert \le 1$，而满足$\lvert c \rvert \le 1$的路径$x(t) = ct$会取到$[-1, 1]$中的每个值。
:::

::: solution exr:dnsk-distance
Go 测试对步长$\pm 1$使用最大值的精确分布（@thm:brown-walk-reflection），并对步长$E - 1$运行$20000$次，种子为$4$。

| | $n = 10$ | $n = 100$ | $n = 1000$ |
| --- | --- | --- | --- |
| 步骤 $\pm 1$ | 0.2461 | 0.0796 | 0.0252 |
| 步骤 $E - 1$ | 0.247 | 0.081 | 0.024 |

距离接近$0.8 / \sqrt n$，在$a = 0$处或其附近取到。该游走的最大值为$0$的概率为正，且极限分布没有原子。对于步长$\pm 1$，该概率为$\mathbb{P}(S_n = 0) + \mathbb{P}(S_n = 1)$，由斯特林公式，它渐近于$\sqrt{2 / (\pi n)}$。
:::

::: solution exr:dnsk-lean
Mathlib 将两个方向证明为`isCompact_closure_of_isTightMeasureSet`和`isTightMeasureSet_of_isCompact_closure`。第二个方向需要一个完备可分的度量空间。Lean 通过导入内容得知$C[0, 1]$具有这些性质。

```lean
import Mathlib.MeasureTheory.Measure.Prokhorov
import Mathlib.MeasureTheory.Constructions.BorelSpace.ContinuousMap
import Mathlib.Topology.ContinuousMap.Compact
open MeasureTheory

example [MeasurableSpace C(unitInterval, ℝ)] [BorelSpace C(unitInterval, ℝ)]
    (S : Set (ProbabilityMeasure C(unitInterval, ℝ))) :
    IsTightMeasureSet {((μ : ProbabilityMeasure C(unitInterval, ℝ)) :
      Measure C(unitInterval, ℝ)) | μ ∈ S} ↔ IsCompact (closure S) :=
  ⟨isCompact_closure_of_isTightMeasureSet, isTightMeasureSet_of_isCompact_closure⟩
```
:::

::: solution exr:dnsk-change-point
1. 如果从每个$x_i$中减去均值，$S_k - \frac kn S_n$不变。因此设均值为$0$。用真实的$\sigma$代替$\hat\sigma$后，统计量成为连续泛函$h(x) = \max_t \lvert x(t) - t x(1) \rvert$的取值$h(\widetilde{W}_n)$，因为折线的最大值在顶点处取得。@cor:dnsk-functionals给出极限。由强大数定律，几乎必然有$\hat\sigma \to \sigma$，再由 Slutsky 引理得到结论。
2. 平均间隔为$213.4$天，标准差为$312.7$天。该统计量在$k = 124$处为$R_{190} = 2.836$。这个间隔以$10$年$1890$月的灾难结束，那天是@ex:ppp-coal发生改变的日子。极限分布就是@exr:dnsk-exponential-ks的分布，其分布函数为$K(a) = 1 - 2 \sum_{k \ge 1} (-1)^{k-1} e^{-2 k^2 a^2}$。由此得到 p 值$2.1 \cdot 10^{-7}$。所以这些间隔并不服从同一个分布；$1890$之后，间隔变长。
:::
