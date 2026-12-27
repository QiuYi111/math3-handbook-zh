---
title: Helly 选择定理
---

有界实数序列有收敛子列。法则是否有类似结论？定义在$\mathbb{R}$上的法则由其分布函数给出，这是一个取值于$[0, 1]$的非减函数。本节证明：这样的函数序列总有一个子列，在除可数多个点以外的所有点都收敛。极限是非减的，但未必是分布函数：有些质量可能逃逸到$\pm\infty$。

## 逃逸的质量

::: example ex:wconv-escape (失去质量的两种方式)
设$\mu_n = \delta_n$，即位于$n$处的点质量。其分布函数$F_n$在$n$前为$0$，从$n$起为$1$。对每个固定的$x$，只要$n > x$，就有$F_n(x) = 0$，所以$F_n(x) \to 0$。全部质量移动到$+\infty$。

设$\mu_n$为正态分布$N(0, n)$，满足$F_n(x) = \Phi(x / \sqrt{n})$。对每个固定的$x$，有$F_n(x) \to \Phi(0) = \frac12$。在$x = 1$处，其值已经达到$\Phi(0.1) = 0.5398$（取$n = 100$）。一半质量移向$+\infty$，另一半移向$-\infty$。
:::

@fig:wconv-escape绘制了两个序列的分布函数。

::: figure fig:wconv-escape {fig=p3-wconv-escape width=1.0 panels=2}
(a) $\delta_n$在$n = 1$、$2$和$4$时的分布函数：向右移动的阶梯，在每个$x$处极限为$0$。(b) $N(0, n)$在$n = 1$、$10$和$100$时的分布函数：它们趋于高度为$\frac12$的直线（虚线）。
:::

::: proposition prop:wconv-escape (一个没有收敛子列的序列)
法则$\delta_n$和法则$N(0, n)$都没有弱收敛的子列。
:::

::: proof
假设$\delta_n$的一个子列弱收敛到法则$\mu$，其分布函数为$F$。由@prop:wconv-cdf，在$F$的每个连续点$x$处有$F(x) = \lim_k F_{n_k}(x) = 0$。连续点稠密，且$F$右连续、非减，因此处处有$F = 0$。这与$F(x) \to 1$矛盾，因为$x \to \infty$。对$N(0, n)$，同样的论证给出在每个连续点处$F = \frac12$，从而处处成立，这又与$F(x) \to 1$矛盾。
:::

## 选择定理

@ex:wconv-escape中的极限在每一点都存在，但它不是分布函数。若函数$G : \mathbb{R} \to [0, 1]$非减且右连续，就称它为*缺陷分布函数*。它可写成$G(x) = G(-\infty) + \nu((-\infty, x])$的形式，其中$\nu$是一个测度，即$\nu((a, b]) = G(b) - G(a)$，总质量为$\nu(\mathbb{R}) = G(\infty) - G(-\infty) \le 1$，其中$G(\pm\infty)$是$\pm\infty$处的极限。质量$1 - \nu(\mathbb{R})$就是逃逸的质量。

**Helly 选择定理**说：每个分布函数序列都有一个子列，收敛到这样的函数。

::: theorem thm:wconv-helly (Helly 的选择定理)
设$F_1, F_2, \ldots$是$\mathbb{R}$上的分布函数。存在子列$F_{n_k}$和缺陷分布函数$G$，使得在每个$G$的连续点$x$处有$F_{n_k}(x) \to G(x)$。
:::

::: proof
第一步：有理数。将有理数列成 $q_1, q_2, \ldots$。数列 $F_n(q_1)$位于 $[0, 1]$之中，因此根据波尔zano-魏尔斯特拉斯定理，存在一个子列 $F_{n}$，$n \in N_1$，收敛于 $q_1$。在 $N_1$内部选取一个无限子集 $N_2$，使得 $F_n(q_2)$在此子集上收敛，依此类推。令 $n_k$为 $N_k$中的第 $k$项。对于每一个 $j$，序列 $(n_k)_{k \ge j}$位于 $N_j$中，因此 $F_{n_k}(q_j)$收敛。称其极限为 $H(q_j)$。由于每个 $F_n$都是非减的，$H$在有理数上是非减的，且取值于 $[0, 1]$。

第2步：极限函数。设
$$ G(x) = \inf \{ H(q) : q \text{ rational}, \; q > x \} . $$
则$G$非减，取值于$[0, 1]$。它右连续：给定$x$和$\varepsilon > 0$，选取有理数$q > x$使$H(q) < G(x) + \varepsilon$。对$x \le y < q$，我们得到$G(x) \le G(y) \le H(q) < G(x) + \varepsilon$。

第3步：在连续点上的收敛性。设$G$在$x$处连续，且设$\varepsilon > 0$。选取一个有理数$q > x$，满足$H(q) < G(x) + \varepsilon$。然后
$$ \limsup_k F_{n_k}(x) \le \lim_k F_{n_k}(q) = H(q) < G(x) + \varepsilon . $$
由连续性，选取$y < x$与$G(y) > G(x) - \varepsilon$，以及有理数$r$与$y < r < x$。然后由$G(y)$的定义得$H(r) \ge G(y)$，所以
$$ \liminf_k F_{n_k}(x) \ge \lim_k F_{n_k}(r) = H(r) \ge G(y) > G(x) - \varepsilon . $$
由于$\varepsilon$是任意的，故$F_{n_k}(x) \to G(x)$。
:::

步骤1中选取$n_k$用的是对角线论证。这与N3（@thm:asc-arzela-ascoli）中阿泽拉-阿斯科利定理证明里的论证相同。这里，每个$F_n$的单调性替代了等度连续性，并把收敛从有理数推广到所有连续点。

::: example ex:wconv-helly-sine (游荡的中心)
设$\mu_n = N(m_n, 1)$，其中$m_n = 2 \sin n$。中心$m_n$在区间$[-2, 2]$内稠密分布，因此$F_n(x) = \Phi(x - m_n)$没有极限。作图的程序先选取$n_1 = 1$，此后每一步选取一个$n$，使得$2 - m_n$到$2$的距离小于前一个距离的一半。程序找到了前五个项的$n_k = 1, 8, 33, 366, 15609$，其中$m_8 = 1.97872$，$m_{33} = 1.99982$。在这一完整子列上，对每个$x$都有$F_{n_k}(x) \to \Phi(x - 2)$。这里的极限是一个分布函数，因为中心保持有界。
:::

@fig:wconv-helly画出了该序列的前十个分布函数，以及一个收敛的子序列。

::: figure fig:wconv-helly {fig=p3-wconv-helly width=1.0 panels=2}
(a) $n = 1, \ldots, 10$ 对 $N(2 \sin n, 1)$ 的分布函数：序列没有极限。 (b) 中心趋于 $2$ 的一个子序列，其极限为 $\Phi(x - 2)$（虚线）。
:::

子序列的极限$G$何时保留全部质量？在@ex:wconv-helly-sine中，分布保持在有界区域内；在@ex:wconv-escape中则不是这样。下一节把这一点提炼为一个条件——紧性，并证明它正是我们所需要的。

::: check chk:wconv-helly
1. 设$\mu_n$是区间$[-n, n]$上的均匀分布。求分布函数的极限$G(x)$。有多少质量逃逸？
2. 设$\mu_n = \delta_{(-1)^n n}$。找出两个具有不同的次概率极限的子列。
3. @thm:wconv-helly的证明在哪里用到了$G$在$x$处连续？
:::
