---
title: Azuma–Hoeffding 不等式
---

Hoeffding 不等式（P1, @thm:hoeffding）给出了独立有界项之和的高斯尾界。相同的界限，即 **Azuma-Hoeffding 不等式**，适用于具有有界增量的鞅，因而也适用于许多非和形式的独立变量的函数。

## 具有有界增量的鞅

::: proposition prop:mart-azuma (Azuma–Hoeffding 不等式)
1. 设 $(M_n)$ 为鞅，对每个 $k \ge 1$ 有 $\lvert M_k - M_{k-1} \rvert \le c_k$，其中 $c_k$ 为常数。则对每个 $s > 0$，
$$ \mathbb{P}(M_n - M_0 \ge s) \le \exp\Big(-\frac{s^2}{2 \sum_{k=1}^n c_k^2}\Big) , $$ {#eq:mart-azuma}
同样的上界也适用于$\mathbb{P}(M_n - M_0 \le -s)$。
2. 差分有界：设$\xi_1, \ldots, \xi_n$为定义在可测空间$E_1, \ldots, E_n$上的独立随机变量。设$f \colon E_1 \times \cdots \times E_n \to \mathbb{R}$为可测函数，且当$x$与$x'$仅在坐标$k$上不同时，有$\lvert f(x) - f(x') \rvert \le c_k$。则$Z = f(\xi_1, \ldots, \xi_n)$满足@eq:mart-azuma，其中$Z - \mathbb{E}[Z]$代替$M_n - M_0$。
:::

::: proof
1. 设 $D_k = M_k - M_{k-1}$。先估计一步。对于 $\lvert x \rvert \le c$，把 $x$ 写成凸组合 $\frac{c - x}{2c}(-c) + \frac{c + x}{2c} c$。$e^{\theta x}$ 的凸性给出
$$ e^{\theta x} \le \frac{c - x}{2c} e^{-\theta c} + \frac{c + x}{2c} e^{\theta c} . $$
令 $x = D_k$、$c = c_k$，再取 $\mathbb{E}[\,\cdot \mid \mathcal{F}_{k-1}]$。由于 $\mathbb{E}[D_k \mid \mathcal{F}_{k-1}] = 0$，得 $\mathbb{E}[e^{\theta D_k} \mid \mathcal{F}_{k-1}] \le \cosh(\theta c_k)$。逐项比较级数：$(2j)! \ge 2^j j!$，所以 $\cosh y \le e^{y^2/2}$。

现在 $M_n - M_0$ 被 $\sum_k c_k$ 所界，所以下面所有指数项都有界。提取已知部分，
$$ \mathbb{E}\big[e^{\theta(M_n - M_0)}\big] = \mathbb{E}\big[e^{\theta(M_{n-1} - M_0)} \, \mathbb{E}[e^{\theta D_n} \mid \mathcal{F}_{n-1}]\big] \le e^{\theta^2 c_n^2 / 2} \, \mathbb{E}\big[e^{\theta(M_{n-1} - M_0)}\big] , $$
由归纳法得 $\mathbb{E}[e^{\theta(M_n - M_0)}] \le e^{\theta^2 v / 2}$，其中 $v = \sum_k c_k^2$。由马尔可夫不等式，对每个 $\theta > 0$ 有 $\mathbb{P}(M_n - M_0 \ge s) \le e^{-\theta s + \theta^2 v/2}$；取 $\theta = s/v$ 得 @eq:mart-azuma。对下尾，将其用于 $-M$。

2. 固定一点 $y$。逐个把 $x$ 的坐标换成 $y$ 的坐标，得对每个 $x$ 有 $\lvert f(x) - f(y) \rvert \le \sum_k c_k$，因此 $Z$ 有界。令 $\mathcal{F}_k = \sigma(\xi_1, \ldots, \xi_k)$，$M_k = \mathbb{E}[Z \mid \mathcal{F}_k]$，由 @prop:mart-examples 的第4部分，它是一个鞅，且 $M_0 = \mathbb{E}[Z]$，$M_n = Z$。$(\xi_1, \ldots, \xi_n)$ 的联合分布是各 $\xi_j$ 的分布 $\mu_j$ 的乘积（@prop:indep-product-law）。因此由富比尼定理（N6，@thm:fub-fubini），$M_k = g_k(\xi_1, \ldots, \xi_k)$，其中
$$ g_k(x_1, \ldots, x_k) = \int f(x_1, \ldots, x_k, y_{k+1}, \ldots, y_n) \, \mu_{k+1}(dy_{k+1}) \cdots \mu_n(dy_n) . $$
同理 $M_{k-1} = \int g_k(\xi_1, \ldots, \xi_{k-1}, y) \, \mu_k(dy)$。$g_k$ 在仅第 $k$ 个坐标不同的两点处的值之差至多为 $c_k$，所以 $\lvert M_k - M_{k-1} \rvert \le c_k$。第1部分完成证明。
:::

对于独立和，第1部分就是 P1，@thm:hoeffding，其中区间长度为 $2c_k$。若每个 $D_k$ 位于长度为 $c_k$ 的区间内，且区间端点 $\mathcal{F}_{k-1}$ 可测，则 Hoeffding 引理（P1，@lem:lln-hoeffding-lemma）把界改进为 $\exp(-2s^2 / \sum_k c_k^2)$（@exr:mart-mcdiarmid）。

## 空桶

把 $m$ 个球独立地投入 $n$ 个箱子，每个球等概率落入各箱，设 $Z$ 为空箱数。则 $\mathbb{E}[Z] = n(1 - \frac1n)^m$。各箱是否为空相互依赖，但 $Z$ 是各球落点箱号 $\xi_1, \ldots, \xi_m$ 的函数，移动一个球使 $Z$ 至多改变 $1$。第2部分取 $c_k = 1$ 得
$$ \mathbb{P}(Z - \mathbb{E}[Z] \ge s) \le e^{-s^2/(2m)} . $$
Go 函数 `EmptyBins` 以种子 $6$ 把 $100$ 个球投入 $100$ 个箱子，重复 $100\,000$ 次。这里 $\mathbb{E}[Z] = 36.6032$，样本均值为 $36.6002$，样本标准差为 $3.1221$。

| $s$ | $2$ | $4$ | $6$ | $8$ | $10$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}(Z - \mathbb{E}[Z] \ge s)$，模拟 | $0.26987$ | $0.10633$ | $0.02899$ | $0.00560$ | $0.00080$ |
| $e^{-s^2/200}$ | $0.9802$ | $0.9231$ | $0.8353$ | $0.7261$ | $0.6065$ |

这个界具有高斯形式，但尺度不对：大多数球移动时并不改变 $Z$，标准差是 $3.1$ 而不是 $10$。@fig:mart-azuma 将这个界与公平随机游走（其在指数尺度上是紧的）及空箱问题进行比较。

::: figure fig:mart-azuma {fig=p3-mart-azuma width=1.0 panels=2}
Azuma–Hoeffding 界 $e^{-s^2/200}$ 适用于有 $n = 100$ 个增量、每个增量绝对值不超过 $1$ 的情形，按对数尺度画出。(a) 公平随机游走的精确尾概率 $\mathbb{P}(S_{100} \ge s)$（点）：其下降速率与该界一致。(b) $100$ 个球投入 $100$ 个箱子，由 numpy 种子 $12$ 做 $20\,000$ 次试验得到的空箱数 $Z$ 的尾概率（点）。该界成立，但远离实际，因为 $Z$ 的标准差为 $3.1$。
:::

## 组合学中的应用

::: example ex:mart-chromatic (随机图的色数)
设 $G$ 为顶点集 $1, \ldots, n$ 上的随机图 $G(n, p)$，$\chi(G)$ 为它的色数。色数是用尽可能少的颜色给顶点染色、使同色顶点之间没有边所需的最少颜色数。对 $k = 2, \ldots, n$，设 $\xi_k$ 为顶点 $k$ 与顶点 $1, \ldots, k - 1$ 之间连边情况组成的向量。这些向量相互独立，并决定 $G$。改变一个顶点 $k$ 处的边，$\chi$ 至多改变 $1$：给 $k$ 单独分配一种新颜色。对 @prop:mart-azuma 的第2部分取 $n - 1$ 个坐标和 $c_k = 1$，得
$$ \mathbb{P}\big(\lvert \chi(G) - \mathbb{E}[\chi(G)] \rvert \ge \lambda \sqrt{n - 1}\big) \le 2 e^{-\lambda^2/2} . $$
没有人知道$\mathbb{E}[\chi(G)]$的确切值，但$\chi(G)$以高概率在$\sqrt{n}$的几个倍数之内@shamirspencer1987。对于$p = \frac12$，均值的增长趋势类似于$n / (2 \log_2 n)$@alon2016，第7章。
:::

同样，两个长度为 $n$ 的随机词的最长公共子序列长度 $L_n$ 以高概率在其均值的 $O(\sqrt n)$ 范围内（@exr:mart-azuma-lcs）。$\mathbb{E}[L_n]/n$ 的极限存在[@chvatalsankoff1975]，但其值未知。

::: check chk:mart-azuma
1. 公平随机游走满足 $\lvert S_k - S_{k-1} \rvert = 1$。@eq:mart-azuma 对 $\mathbb{P}(S_{100} \ge 30)$ 给出什么？
2. 在空桶中，为什么移动一个球会使$Z$最多改变$1$？
3. 图的独立数是不含边的顶点集的最大大小。证明当一个顶点处的边改变时，独立数也至多改变 $1$。
:::
