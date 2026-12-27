---
title: 布朗桥与分数布朗运动
---

我们现在固定布朗运动的终点，然后为其增量赋予记忆。

## 已知终点的布朗运动

::: definition def:gpr-bridge (布朗桥)
一个**布朗桥**是均值为零的高斯过程 $(X_t)_{0 \le t \le 1}$，其协方差为 $\min(s, t) - st$，其路径几乎必然连续。
:::

::: lean def:gpr-bridge
:::

其方差$t(1 - t)$在两端为$0$，在$t = \frac12$处最大。在条件$B_1 = 0$下，布朗桥应当是$[0, 1]$上的布朗运动。但该事件的概率为$0$，而给定零概率事件的条件概率本身没有意义（@prop:cexp-borel-kolmogorov）。下一个结果从两个方面精确表述这一说法。路径是$\mathbb{R}^{[0, 1]}$中的元素，带有乘积σ-代数。

::: proposition prop:gpr-bridge (桥作为条件布朗运动) {lean="none: this library has only the covariance in part 1"}
设$B$为布朗运动，设$X_t = B_t - t B_1$，其中$0 \le t \le 1$。

1. $X$是一个布朗桥，且它与$B_1$相互独立。
2. 对于$y \in \mathbb{R}$，设$Q_y$为路径$(X_t + ty)_{0 \le t \le 1}$的分布。则$y \mapsto Q_y$是$(B_t)_{0 \le t \le 1}$在$B_1$条件下的正则条件分布。特别地，$Q_0$是桥的分布。
3. 对$t_1, \ldots, t_n \in [0, 1]$，当$\varepsilon \to 0$时，给定事件$|B_1| \le \varepsilon$时$(B_{t_1}, \ldots, B_{t_n})$的条件分布弱收敛于$(X_{t_1}, \ldots, X_{t_n})$的分布。
:::

::: proof
1. 向量$(X_{t_1}, \ldots, X_{t_n}, B_1)$是高斯向量的线性变换，因此是高斯向量。$X$的路径在$B$的路径连续处也连续。又
$$ \operatorname{Cov}(X_s, X_t) = \min(s, t) - ts - st + st = \min(s, t) - st , \qquad \operatorname{Cov}(X_t, B_1) = t - t = 0 . $$
因此$B_1$与每个向量$(X_{t_1}, \ldots, X_{t_n})$独立，再由@thm:indep-pi-system可知它与路径$X$独立。

2. 设$C \subseteq \mathbb{R}^{[0, 1]}$和$D \subseteq \mathbb{R}$为可测集，设$\nu$为$B_1$的分布。映射$(x, y) \mapsto (x_t + ty)_t$是可测的，因为它的每个坐标分量都可测。由于$B_t = X_t + t B_1$，对$X$和$B_1$的分布之积应用富比尼定理，得
$$ \mathbb{P}(B \in C, B_1 \in D) = \int_D \mathbb{P}\big( (X_t + ty)_t \in C \big) \, \nu(dy) = \int_D Q_y(C) \, \nu(dy) . $$
它还表明$y \mapsto Q_y(C)$是可测的。这是@def:cexp-regular。

3. 设$f$在$\mathbb{R}^n$上有利普希茨常数$L$。由独立性可知，$f(X_{t_1}, \ldots, X_{t_n})$在给定$|B_1| \le \varepsilon$条件下的条件期望等于其期望。在此事件$|B_{t_i} - X_{t_i}| = t_i |B_1| \le \varepsilon$上成立。因此，$f(B_{t_1}, \ldots, B_{t_n})$的条件期望与$\mathbb{E}[f(X_{t_1}, \ldots, X_{t_n})]$的差至多为$L \varepsilon \sqrt{n}$。现在使用@thm:wconv-portmanteau。
:::

正则条件分布可在单个$y$处改变，而不影响其定义。族$Q_y$是随$y$连续变化的版本；第3部分表明，在$y = 0$处它与正概率条件下的极限一致（@fig:gpr-bridge）。

::: figure fig:gpr-bridge {fig=p4-gpr-bridge width=1.0 panels=2}
从 numpy 随机种子$2$模拟出的四条路径。(a)$[0, 1]$上的布朗运动。(b)由同四条路径构造的桥$B_t - t B_1$。阴影带为$\pm 1.96$倍标准差，(a)中乘$\sqrt{t}$，(b)中乘$\sqrt{t(1-t)}$。
:::

## 分数布朗运动

布朗运动在不相交区间上的增量是相互独立的。对于河流水位或价格这类记录，人们还希望增量保持方向性，或具有回头的趋势。一个参数$H$可以同时满足这两个条件。

::: definition def:gpr-fbm (分数布朗运动)
设$0 < H < 1$。**分数布朗运动**（赫斯特指数为$H$）是均值为零的高斯过程$(X_t)_{t \ge 0}$，其协方差为
$$ K_H(s, t) = \tfrac12 \big( s^{2H} + t^{2H} - |s - t|^{2H} \big) . $$ {#eq:gpr-fbm}
:::

::: lean def:gpr-fbm
:::

::: proposition prop:gpr-fbm (分数布朗运动) {lean="none: this library has only part 3"}
设$0 < H < 1$。

1. $K_H$是$[0, \infty)$上的协方差函数，因此分数布朗运动$X$存在。
2. $X_0 = 0$ 几乎必然成立，且 $X_t - X_s \sim \mathcal{N}(0, |t - s|^{2H})$。对于每个 $s \ge 0$，过程 $(X_{s+t} - X_s)_{t \ge 0}$ 与 $X$ 具有相同的有限维分布。对于每个 $c > 0$，$(c^{-H} X_{ct})_{t \ge 0}$ 也具有相同的有限维分布。
3. 当$H = \frac12$时，$K_H(s, t) = \min(s, t)$。对$n \ge 1$，增量$X_1 - X_0$和$X_{n+1} - X_n$的协方差为
$$ \tfrac12 \big( (n+1)^{2H} - 2 n^{2H} + (n-1)^{2H} \big) , $$ {#eq:gpr-fbm-increments}
对于$H > \frac12$为正，对于$H = \frac12$为零，对于$H < \frac12$为负。
:::

::: proof
1. 对实数$u$作变量替换，得
$$ \int_{\mathbb{R}} (1 - \cos(ux)) \, |x|^{-1-2H} \, dx = C_H |u|^{2H} , \qquad C_H = \int_{\mathbb{R}} (1 - \cos x) \, |x|^{-1-2H} \, dx . $$
常数$C_H$是正的。它是有限的，因为$1 - \cos x \le \min(x^2/2, 2)$；当$H < 1$时，$|x|^{1-2H}$在$0$附近可积；当$H > 0$时，$|x|^{-1-2H}$在远离$0$处可积。$(e^{isx} - 1)(e^{-itx} - 1)$的实部为
$$ \cos((s - t)x) - \cos(sx) - \cos(tx) + 1 = (1 - \cos(sx)) + (1 - \cos(tx)) - (1 - \cos((s - t)x)) . $$
它关于$|x|^{-1-2H}$的积分为$2 C_H K_H(s, t)$。该乘积的绝对值至多为$\min(st \, x^2, 4)$，因此关于$|x|^{-1-2H}$可积。它的虚部关于$x$是奇函数，积分为$0$。所以对实数$a_j$，
$$ \sum_{j, k} a_j a_k K_H(t_j, t_k) = \frac{1}{2 C_H} \int_{\mathbb{R}} \Big| \sum_j a_j (e^{i t_j x} - 1) \Big|^2 |x|^{-1-2H} \, dx \ge 0 . $$
现在使用@thm:gpr-existence。

2. 我们有$K_H(0, 0) = 0$，且$\mathbb{E}[(X_t - X_s)^2] = s^{2H} + t^{2H} - 2 K_H(s, t) = |t - s|^{2H}$。这两个新过程都是均值为零的高斯过程，因此只需比较协方差。对第二个过程，$c^{-2H} K_H(cs, ct) = K_H(s, t)$。对第一个过程，令$D_t = X_{s+t} - X_s$。则$D_t - D_u = X_{s+t} - X_{s+u}$，且
$$ \mathbb{E}[D_t D_u] = \tfrac12 \big( \mathbb{E}[D_t^2] + \mathbb{E}[D_u^2] - \mathbb{E}[(D_t - D_u)^2] \big) = \tfrac12 \big( t^{2H} + u^{2H} - |t - u|^{2H} \big) . $$

3. 第一个结论是$\frac12(s + t - |s - t|) = \min(s, t)$。对第二个，协方差为$K_H(1, n+1) - K_H(1, n)$，即@eq:gpr-fbm-increments。函数$x \mapsto x^{2H}$在$[0, \infty)$上，当$2H > 1$时严格凸，当$2H = 1$时是线性的，当$2H < 1$时严格凹。
:::

当$H = 0.8$时，前两个单位增量的协方差为$\frac12(2^{1.6} - 2) \approx 0.516$；当$H = 0.3$时，它为$-0.242$。当$H = \frac12$时，有限维分布就是布朗运动的分布（@fig:gpr-fbm）。

::: figure fig:gpr-fbm {fig=p4-gpr-fbm width=1.0 panels=3}
$[0, 1]$上的分数布朗运动模拟路径：(a)$H = 0.3$，(b)$H = 0.5$，(c)$H = 0.8$，共$512$步，使用相同的正态随机数，numpy 种子为$11$。较小的$H$得到粗糙且常转向的路径，较大的$H$得到更平滑、方向保持更久的路径。
:::

定义没有说明路径。对每个$H$，都存在一个路径连续的版本，这里不予证明。它可由$\mathbb{E}[(X_t - X_s)^2] = |t - s|^{2H}$和第10章的判据得出。

::: check chk:gpr-bridge
1. 求在$B_1 = 3$条件下$B_{1/2}$的分布。
2. 反转的桥$(X_{1-t})_{0 \le t \le 1}$仍是桥吗？
3. 当$H \ne \frac12$时，分数布朗运动是平稳过程吗？
:::
