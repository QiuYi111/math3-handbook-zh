---
title: 豪斯多夫维数
---

对康托集，用$C_k$构成的覆盖得到$\mathcal{H}^s_\delta(C) \le (2 \cdot 3^{-s})^k$，其中$\delta = 3^{-k}$。@fig:haus-jump把这些界与$s$画在一起比较。当$k$增大时，它们在$\log 2/\log 3$左侧上升到$\infty$，在右侧下降到$0$。下一个定理表明，每个集合都是这样的行为。

::: figure fig:haus-jump {fig=n6-haus-jump width=0.8}
曲线$(2 \cdot 3^{-s})^k$表示$\mathcal{H}^s(C)$在$s \in [0, 1]$上的界，其中$k = 1, 2, 4, 8, 16$，并在高度$3$处截断。所有曲线都经过$(s_0, 1)$，其中$s_0 = \log 2/\log 3 \approx 0.6309$（虚线）。
:::

::: theorem thm:haus-jump (跳跃)
设$E \subseteq X$，且$0 \le s < t$。若$\mathcal{H}^s(E) < \infty$，则$\mathcal{H}^t(E) = 0$。所以若$\mathcal{H}^t(E) > 0$，则$\mathcal{H}^s(E) = \infty$。
:::

::: proof
对$E$的 δ-覆盖$\{U_j\}$，有$\sum_j (\operatorname{diam} U_j)^t \le \delta^{t - s} \sum_j (\operatorname{diam} U_j)^s$。所以$\mathcal{H}^t_\delta(E) \le \delta^{t - s} \mathcal{H}^s_\delta(E) \le \delta^{t - s} \mathcal{H}^s(E)$，当$\delta$趋于$0$时。
:::

所以$s \mapsto \mathcal{H}^s(E)$在某一点之前取$\infty$，在这一点之后取$0$。只有在该点，它才可能取$(0, \infty)$中的值。

::: definition def:haus-dimension (哈代-维塔维克维度)
$E \subseteq X$的**豪斯多夫维数**为
$$ \dim_H E = \sup\{ s \ge 0 : \mathcal{H}^s(E) = \infty \} = \inf\{ s \ge 0 : \mathcal{H}^s(E) = 0 \} , $$
利用$\sup \varnothing = 0$和$\inf \varnothing = \infty$。
:::

由@thm:haus-jump，两个公式一致。在$s = \dim_H E$本身处，$\mathcal{H}^s(E)$可以是$0$、$\infty$，或介于两者之间的数。若$0 < \mathcal{H}^s(E) < \infty$，则$\dim_H E = s$。

::: proposition prop:haus-countable-stability
设 $A, E, E_1, E_2, \dots \subseteq X$。

1. 如果 $A \subseteq E$，那么 $\dim_H A \le \dim_H E$。
2. $\dim_H \bigcup_i E_i = \sup_i \dim_H E_i$.
3. 可数集的豪斯多夫维数为$0$。
4. 如果$f : E \to Y$以常数$L$满足利普希茨条件，则$\dim_H f(E) \le \dim_H E$。
:::

::: proof
(1) $\mathcal{H}^s$ 是单调的。 (2) 不等式 $\ge$ 可由 (1) 推出。若 $s > \sup_i \dim_H E_i$，则对每个 $i$ 有 $\mathcal{H}^s(E_i) = 0$，所以 $\mathcal{H}^s(\bigcup_i E_i) \le \sum_i \mathcal{H}^s(E_i) = 0$。 (3) 一个点的 $\mathcal{H}^0 = 1$，因而维数为 $0$；利用 (2)。 (4) 若 $s > \dim_H E$，则由 @prop:haus-lipschitz 得 $\mathcal{H}^s(f(E)) \le L^s \mathcal{H}^s(E) = 0$。
:::

::: example ex:haus-dimension-examples
1. 在$\mathbb{R}^n$中，对每个$E$都有$\dim_H E \le n$。事实上，$\mathbb{R}^n$是可数个单位立方体的并，每个立方体都满足$\mathcal{H}^n = \kappa_n < \infty$（@prop:haus-lebesgue-line），因此对$t > n$有$\mathcal{H}^t(\mathbb{R}^n) = 0$。非空开集包含一个满足$\mathcal{H}^n(Q') = \kappa_n m_n(Q') > 0$的立方体$Q'$，所以它的维数为$n$。
2. 设$\gamma : [a, b] \to \mathbb{R}^n$具连续导数且非常数。由中值不等式，$\gamma$是利普希茨连续的，因此$\dim_H \gamma([a, b]) \le 1$。取一个单位向量$v$，使得$t \mapsto \gamma(t) \cdot v$非常数。映射$p(x) = x \cdot v$是利普希茨连续的，且满足$L = 1$，而$p(\gamma([a, b]))$是一个正长度的区间。所以$0 < m(p(\gamma([a,b]))) \le \mathcal{H}^1(\gamma([a, b]))$，该曲线的维数为$1$。
3. 集合$\mathbb{Q}$、$\mathbb{Q}^n$以及代数数是可数的，因此它们的维数为$0$。
:::

::: check chk:haus-dimension
1. 如果 $\mathcal{H}^1(E) = 5$，那么 $\mathcal{H}^{1/2}(E)$、$\mathcal{H}^2(E)$ 和 $\dim_H E$ 是什么？
2. 求$\mathbb{R}^2$中的$\dim_H \big( ([0, 1] \times \{0\}) \cup \mathbb{Q}^2 \big)$。
3. 给出一个将单位正方形维度降低的利普希茨映射。
:::
