---
title: 高斯空间中的庞加莱不等式
---

对单个随机符号，函数只有两个值，其方差是两值之差的平方的四分之一。在本节和 @sec:lsi-gross 中，设 $\varepsilon^{(i)}$ 是把 $\varepsilon$ 的第 $\varepsilon_i$ 个符号翻转得到的向量。于是 @thm:lsi-efron-stein 表明，对每个 $f : \{-1, 1\}^n \to \mathbb{R}$，
$$ \operatorname{Var} f(\varepsilon) \le \frac14 \sum_{i=1}^n \mathbb{E} \big( f(\varepsilon) - f(\varepsilon^{(i)}) \big)^2 . $$ {#eq:lsi-cube-poincare}
该常数是$\frac14$，而非$\frac12$，因为$\varepsilon_i$的一个独立副本以概率$\frac12$等于$\varepsilon_i$。

许多符号的归一化和近似服从高斯分布。翻转其中一个符号，只会使它移动一小步，于是 @eq:lsi-cube-poincare 中的差分就变成了导数。

::: theorem thm:lsi-poincare (高斯庞加莱不等式) {lean="none: not in Mathlib"}
1. 设$f : \mathbb{R}^n \to \mathbb{R}$连续可微，且$f(g)$与$\lvert \nabla f(g) \rvert$为平方可积函数。则
$$ \operatorname{Var} f(g) \le \mathbb{E} \lvert \nabla f(g) \rvert^2 . $$ {#eq:lsi-poincare}
2. 如果$f$是$L$-Lipschitz，则$\operatorname{Var} f(g) \le L^2$。
:::

这就是**高斯庞加莱不等式**。中心极限定理只给出有界连续函数均值的极限。因此我们先从球外满足 $0$ 的函数出发，最后再去掉这一条件。

::: proof
*第一步：设 $f$ 的各阶偏导数都连续，且在球外满足 $0$。* 设 $\varepsilon_{kj}$（$k \le n$）与 $j \le m$ 为独立的随机符号。坐标为 $m^{-1/2} \sum_j \varepsilon_{kj}$ 的向量 $S_m$ 依分布收敛到 $g$（@thm:lind-multivariate）。于是 $f(S_m)$ 是 $nm$ 个符号的函数。翻转 $\varepsilon_{kj}$ 会使 $S_m$ 沿第 $k$ 个坐标轴移动 $2/\sqrt m$。由泰勒公式，它使 $f(S_m)$ 改变 $\pm \frac{2}{\sqrt m} \partial_k f(S_m) + r$，其中 $\lvert r \rvert \le C/m$，且 $C$ 只依赖 $f$。这个改变量的平方与 $\frac4m \partial_k f(S_m)^2$ 相差至多 $C' m^{-3/2}$。对每个 $k$，有 $m$ 个符号，所以由 @eq:lsi-cube-poincare 得
$$ \operatorname{Var} f(S_m) \le \mathbb{E} \lvert \nabla f(S_m) \rvert^2 + \frac{n C'}{4 \sqrt m} . $$ {#eq:lsi-clt-step}
函数$f$、$f^2$和$\lvert \nabla f \rvert^2$有界且连续。由$m \to \infty$可得@eq:lsi-poincare。

*第2步：$f$的取法同第1部分。* 设$\chi : \mathbb{R}^n \to [0, 1]$具有任意阶导数，且在$\lvert x \rvert \le 1$处有$\chi = 1$，在$\lvert x \rvert \ge 2$处有$\chi = 0$。对$R \ge 1$，令$f_R(x) = \chi(x/R) f(x)$。则$\lvert f_R \rvert \le \lvert f \rvert$，且对某个只取决于$\chi$的数$C$，有$\lvert \nabla f_R \rvert \le \lvert \nabla f \rvert + C \lvert f \rvert$。当$R \to \infty$时，$f_R$和$\nabla f_R$在每个点分别收敛到$f$和$\nabla f$。由控制收敛定理，只需证明@eq:lsi-poincare对$f_R$成立。该函数连续可微，且在某个球外满足$0$。设$\rho \ge 0$具有任意阶导数，积分$1$存在，且在某个球外有$\rho = 0$。第1步中允许使用均值$\int f_R(x - \delta y) \rho(y) \, dy$。当$\delta \to 0$时，它们及其梯度一致收敛到$f_R$和$\nabla f_R$。

*第3步：$f$是$L$-Lipschitz 的。* @lem:cms-smoothing中的函数$f_\delta$满足$\lvert \nabla f_\delta \rvert \le L$和$\lvert f_\delta - f \rvert \le \delta L \sqrt n$。由第2步，$\operatorname{Var} f_\delta(g) \le L^2$。设$\delta \to 0$。
:::

对于线性函数$f(x) = \langle a, x \rangle$，@eq:lsi-poincare的两边都等于$\lvert a \rvert^2$，所以不可能有更小的常数。维度不起作用。

::: example ex:lsi-maximum (n 个高斯变量中的最大值)
函数$\max_i x_i$是$1$-Lipschitz（@ex:cms-maximum），因此对任意$n$都有$\operatorname{Var} \max_i g_i \le 1$。对于$n = 1$，这是等式。对于$n = 2$，方差为$1 - \frac1\pi = 0.68$。对于$n = 10$，$10^3$和$10^6$，方差分别为$0.344$、$0.123$和$0.062$（@fig:lsi-maximum）。这三个数与$\log n$的乘积分别为$0.79$、$0.85$和$0.85$。

不等式看到梯度的长度$1$，但未注意到其方向随$g$而变化：每个坐标仅以概率$\frac1n$达到最大值。@exr:lsi-superconcentration利用这一点，并证明了一个界$C / \log n$。
:::

::: check chk:lsi-poincare
1. 求直线$f(x) = x^2$上的$\operatorname{Var} f(g)$和$\mathbb{E} f'(g)^2$。
2. @thm:lsi-poincare的第2部分对$\operatorname{Var} \lvert g \rvert$在$\mathbb{R}^n$中的标准高斯向量说了什么？
:::
