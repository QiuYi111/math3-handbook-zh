---
title: 光滑函数类
---

我们用来自 $[0, 1]$ 上分布 $P$ 的样本 $\xi_1, \ldots, \xi_N$ 的均值 $P_N f$ 来估计积分 $Pf$。对取值在 $[0, 1]$ 中的单个函数，均值误差至多为 $\frac{1}{2\sqrt N}$。同一个样本能同时处理所有光滑函数吗？由 @ex:chn-processes 可知，缩放后的误差 $\sqrt N (P_N f - Pf)$ 在距离 $\lVert f - h \rVert_\infty$ 下满足 @eq:chn-exponential。

如果对所有的 $x$ 和 $y$ 都有 $\lvert f(x) - f(y) \rvert \le L \lvert x - y \rvert$，就称这个函数是 $L$-Lipschitz 的。

::: proposition prop:chn-lipschitz-entropy (利普希茨函数的熵) {lean="none: Mathlib has no metric entropy of a class of functions"}
设$\mathcal{F}$为$1$-Lipschitz函数类$f : [0, 1] \to [0, 1]$。则
$$ \log N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \le \frac6\varepsilon \quad (\varepsilon > 0) , \qquad \log N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \ge \frac{\log 2}{8 \varepsilon} \quad \big( 0 < \varepsilon \le \tfrac14 \big) . $$ {#eq:chn-lipschitz-entropy}
:::

思路：在步长为$h$的网格上，将数值四舍五入到$h$的倍数。此时仅有三种可能的步长（@fig:chn-lipschitz）。

::: figure fig:chn-lipschitz {fig=p8-chn-lipschitz width=0.9 panels=2}
(a) 一个 $1$-Lipschitz 函数（细线），以及它在步长为 $\frac18$ 的网格上的舍入路径（粗线）。(b) 每个网格值出发的三种可能的一步。在该网格上这样的路径有 $40{,}503$ 条。
:::

::: proof
*上界。* 对 $\varepsilon > 1$，一个球就够了。设 $\varepsilon \le 1$，$m = \lceil 2/\varepsilon \rceil$，$h = 1/m$，$x_i = ih$。对 $f \in \mathcal{F}$，令 $v_i = h \lfloor f(x_i)/h \rfloor$。则 $0 \le f(x_i) - v_i < h$，且 $v_{i+1} - v_i$ 是 $h$ 的倍数，绝对值小于 $2h$。所以它是 $-h$、$0$ 或 $h$。设 $\tilde f$ 是满足 $\tilde f(x_i) = v_i$、且在网格点之间线性的函数。它属于 $\mathcal{F}$。任一点 $x$ 到某个网格点 $x_i$ 的距离至多为 $h/2$，因此
$$ \lvert f(x) - \tilde f(x) \rvert \le \lvert f(x) - f(x_i) \rvert + \lvert f(x_i) - v_i \rvert + \lvert v_i - \tilde f(x) \rvert < \tfrac h2 + h + \tfrac h2 = 2h \le \varepsilon . $$
对于$v_0$有$m + 1$个值，每一步最多有三个值。因此$N(\mathcal{F}, \lVert \cdot \rVert_\infty, \varepsilon) \le (m + 1) 3^m \le 6^m$。由于$m \le 2/\varepsilon + 1 \le 3/\varepsilon$，对数至多为$3 \log 6/\varepsilon < 6/\varepsilon$。

*下界。* 在大约 $\frac{1}{4\varepsilon}$ 个区间上放一个小型帐篷或不放帐篷。这便是 @exr:chn-lipschitz-lower。
:::

::: theorem thm:chn-lipschitz-law (利普希茨函数的均匀定律) {lean="none: it rests on thm:chn-dudley"}
设 $P$ 是 $[0, 1]$ 上的一个概率分布，$P_N$ 是 $N$ 个独立且服从分布 $P$ 的点的经验测度。对 $L > 0$ 和 $N \ge 1$
$$ \mathbb{E} \sup \big\{ \lvert P_N f - Pf \rvert : f : [0, 1] \to \mathbb{R} \text{ is } L\text{-Lipschitz} \big\} \le \frac{20 L}{\sqrt N} . $$ {#eq:chn-lipschitz-law}
:::

::: proof
在 $f$ 上加一个常数，误差 $P_N f - Pf$ 不变；$f$ 放大多少倍，它就放大多少倍，即乘以 $L$。所以设 $L = 1$，$\min f = 0$。则 $f \le 1$，且 $f$ 属于 @prop:chn-lipschitz-entropy 的类 $\mathcal{F}$。对 $f$，$1 - f$ 也属于 $\mathcal{F}$，其误差为 $-(P_N f - Pf)$。因此绝对值的上确界就是 $P_N f - Pf$ 的上确界。

过程 $X_f = \sqrt N (P_N f - Pf)$ 是中心化的，且在距离 $d(f, h) = \lVert f - h \rVert_\infty$ 下满足 @eq:chn-exponential。对每个样本，它关于 $f$ 连续，因此其上确界是随机变量。$\mathcal{F}$ 的直径为 $1$。由 @thm:chn-dudley 取因子 $4 \sqrt2$，得
$$ \mathbb{E} \sup_{f \in \mathcal{F}} X_f \le 4 \sqrt 2 \int_0^{1/2} \sqrt{\frac6\varepsilon} \, d\varepsilon = 4 \sqrt 2 \cdot \sqrt 6 \cdot \sqrt 2 = 8 \sqrt 6 < 20 . $$
:::

在维度$1$中，我们可以将界限与精确公式进行比较。对于$f(x) = f(0) + \int_0^1 f'(t) \mathbf{1}\{t < x\} \, dt$以及$F$分布函数$P$和$F_N$的$P_N$，我们得到$P_N f - Pf = -\int_0^1 f'(t) ( F_N(t) - F(t) ) \, dt$。通过最优选择$f' = \pm 1$
$$ \sup_f \lvert P_N f - Pf \rvert = \int_0^1 \lvert F_N(t) - F(t) \rvert \, dt \qquad (L = 1) . $$ {#eq:chn-kantorovich}
它的期望至多为 $\frac{1}{2\sqrt N}$，因为 $F_N(t)$ 是 $N$ 个指示变量的平均。所以定理的阶是正确的，但其常数大了 40 倍。@fig:chn-rates 显示均匀分布下的误差。

::: figure fig:chn-rates {fig=p8-chn-rates width=0.7}
对来自 $[0, 1]$ 上均匀分布的样本，所有 $1$-Lipschitz 函数的最大误差随 $N$ 的变化。每个 $N$ 对应四个样本（用点表示）。实线为 $0.313/\sqrt N$，即极限均值；虚线为界 $\frac{1}{2\sqrt N}$。两个坐标轴均为对数坐标。
:::

::: example ex:chn-thousand (一个样本算一千个积分)
我们抽一次样，得到 $N = 10{,}000$ 个均匀点，并用它们处理 $1{,}000$ 个斜率为 $\pm 1$ 的随机折线函数。并集界（@prop:sgv-maximum）表明，最大误差的均值至多为 $\sqrt{\log(2{,}000)/(2N)} = 0.0195$。由 @eq:chn-kantorovich 可知，对所有 $1$-Lipschitz 函数一起看，这个均值至多为 $0.005$，无论用了多少个函数。在一次运行中，$1{,}000$ 个函数上的最大误差为 $0.0013$，该样本的 @eq:chn-kantorovich 值为 $0.0025$。
:::

## 高维空间

在立方体 $[0, 1]^n$ 上，用约 $\varepsilon^{-n}$ 个小格做类似的舍入，得到
$$ \log N(\mathcal{F}_n, \lVert \cdot \rVert_\infty, \varepsilon) \le C_n \varepsilon^{-n} \qquad (0 < \varepsilon \le \sqrt n) $$ {#eq:chn-cube-entropy}
其中 $\mathcal{F}_n$ 是满足 $f(0) = 0$ 的 $1$-Lipschitz 函数 $f$ 的类。对 $n \ge 2$，向量 $\varepsilon^{-n/2}$ 在 $0$ 处的积分是无穷的。但链不必一直走到底。如果停在半径为 $a$ 的网处，那么最后一步在误差 $P_N f - Pf$ 中的代价至多为 $2a$，因为 $\lvert P_N f - P_N h \rvert \le \lVert f - h \rVert_\infty$。所以对 $0 < a \le \sqrt n$
$$ \mathbb{E} \sup_{f \in \mathcal{F}_n} ( P_N f - Pf ) \le 2a + \frac{4 \sqrt 2}{\sqrt N} \int_{a/4}^{\sqrt n} \sqrt{C_n \varepsilon^{-n}} \, d\varepsilon . $$ {#eq:chn-truncated}

::: proposition prop:chn-higher-dimension (在立方体上的利普希茨函数) {lean="none: it rests on thm:chn-dudley"}
设$P$是$[0, 1]^n$上的一个律，设$E_N$是$\lvert P_N f - Pf \rvert$在所有$1$-Lipschitz函数上的最大值的平均值。

1. 如果 $n = 2$，则对 $N \ge 2$ 有 $E_N \le C (\log N)/\sqrt N$。
2. 如果 $n \ge 3$，则对 $N \ge 1$ 有 $E_N \le C_n N^{-1/n}$。对均匀分布还有 $E_N \ge c_n N^{-1/n}$。
:::

第一部分是@eq:chn-truncated与$a = 1/\sqrt N$，第二部分是$a = N^{-1/n}$。@exr:chn-cube给出了$n = 3$的详细内容。对于下界，取函数$f(x) = \min_i \lvert x - \xi_i \rvert$。该函数在样本上的平均值为$0$，但立方体中的大多数点距离样本约有$N^{-1/n}$。在维度$2$时，均匀分布的精确阶为$\sqrt{(\log N)/N}$，由Miklós Ajtai、János Komlós和Gábor Tusnády的定理[@ajtai1984]得出。他们将两个样本的点进行匹配，我们不证明到达$E_N$的步骤。

::: check chk:chn-smooth
1. 设 $P$ 是满足 $P(\{0\}) = P(\{1\}) = \frac12$ 的概率分布。用 $0$ 处的点数来计算 @eq:chn-kantorovich。
2. 一个函数类满足 $\log N(\varepsilon) \le C \varepsilon^{-a}$。对哪些 $a > 0$，@thm:chn-dudley 能给出速率 $1/\sqrt N$？
3. 在 $10$ 维中，需要多少个点才能使 $N^{-1/n}$ 等于 $0.1$？
:::
