---
title: Slepian不等式
---

两个随机最大值最有力的比较是对其分布的比较。对于随机变量$U$和$V$，当$\infty$可作为取值时，我们说$U$在分布上低于$V$，如果
$$ \mathbb{P}(U > \tau) \le \mathbb{P}(V > \tau) \qquad \text{for all } \tau \in \mathbb{R} . $$ {#eq:gcp-below}
如果两个均值都存在，则$\mathbb{E} U \le \mathbb{E} V$。事实上$\mathbb{E} U^+ = \int_0^\infty \mathbb{P}(U > \tau) \, d\tau$（@prop:fub-layer-cake），而$\mathbb{E} U^- = \int_0^\infty \mathbb{P}(U < -\tau) \, d\tau$至少为$\mathbb{E} V^-$。

::: theorem thm:gcp-slepian (Slepian不等式) {lean="none: not in Mathlib"}
设$X$和$Y$是$\mathbb{R}^n$中的中心化高斯向量，对所有$i$都有$\mathbb{E} X_i^2 = \mathbb{E} Y_i^2$，且
$$ \lVert X_i - X_j \rVert_{L^2} \le \lVert Y_i - Y_j \rVert_{L^2} \qquad \text{for all } i, j . $$ {#eq:gcp-increments}
那么对所有实数 $\tau_1, \ldots, \tau_n$
$$ \mathbb{P}( X_i \le \tau_i \text{ for all } i ) \ge \mathbb{P}( Y_i \le \tau_i \text{ for all } i ) . $$ {#eq:gcp-slepian}
特别地，$\max_i X_i$在分布下低于$\max_i Y_i$，且$\mathbb{E} \max_i X_i \le \mathbb{E} \max_i Y_i$。
:::

这就是**斯莱皮安不等式**。该假设还有第二种形式。由$\lVert X_i - X_j \rVert_{L^2}^2 = \mathbb{E} X_i^2 + \mathbb{E} X_j^2 - 2 \, \mathbb{E} X_i X_j$，在方差相等时，@eq:gcp-increments说的是对所有$i$和$j$都有$\mathbb{E} X_i X_j \ge \mathbb{E} Y_i Y_j$。变量$X_i$比$Y_i$更紧密地聚在一起，因此它们的最大值更小。

::: proof
该结论只依赖于$X$和$Y$的分布，所以可以取$X$和$Y$相互独立。设$\chi : \mathbb{R} \to [0, 1]$二阶连续可微且非增，在$(-\infty, 0]$上$\chi = 1$，在$[1, \infty)$上$\chi = 0$。一个例子是$\chi(s) = 1 - 10 s^3 + 15 s^4 - 6 s^5$在$[0, 1]$上的情形。对$k \ge 1$，令$\chi_i(s) = \chi(k(s - \tau_i))$，且
$$ f(x) = \prod_{i=1}^n \chi_i(x_i) . $$
这个函数及其$1$阶和$2$阶导数有界。对$i \ne j$，
$$ \partial_i \partial_j f(x) = \chi_i'(x_i) \, \chi_j'(x_j) \prod_{l \ne i, j} \chi_l(x_l) \ge 0 , $$
作为两个至多为$0$的数与至少为$0$的数的乘积。在@eq:gcp-interpolation中，含有$i = j$的项是$0$，因为方差相等，其余项至少为$0$。所以$\phi' \ge 0$且$\mathbb{E} f(X) \ge \mathbb{E} f(Y)$。

设 $k \to \infty$。则 $\chi(k(s - \tau_i))$在 $s \le \tau_i$时趋于 $1$，在 $s > \tau_i$时趋于 $0$。因此 $f$趋于集合 $\{ x : x_i \le \tau_i \text{ for all } i \}$的指示函数，且由控制收敛定理得 @eq:gcp-slepian。对所有 $i$，有 $\tau_i = \tau$，于是对两个最大值有 @eq:gcp-below。它们的期望存在，因为 $\lvert \max_i X_i \rvert \le \sum_i \lvert X_i \rvert$。
:::

::: corollary cor:gcp-slepian-process (过程) {lean="none: it rests on Slepian's inequality"}
设$(X_t)_{t \in T}$和$(Y_t)_{t \in T}$为均值为零的高斯过程，其协方差函数满足$\mathbb{E} X_t^2 = \mathbb{E} Y_t^2$和$d_X \le d_Y$，且$T$有一个可数子集在度量$d_Y$下稠密。则在分布下，$\sup_T X_t$不超过$\sup_T Y_t$。
:::

::: proof
设$T_0$在$d_Y$中可数且稠密。则它在$d_X$中也稠密，且两个上确界都是对$T_0$取的上确界（@prop:gcp-suprema）。设$F_1 \subseteq F_2 \subseteq \cdots$为有限集合，其并集为$T_0$。事件$\{ \max_{F_k} X > \tau \}$递增趋于$\{ \sup_{T_0} X > \tau \}$，对$Y$也一样。对$F_k$应用@thm:gcp-slepian，再令$k \to \infty$。
:::

::: example ex:gcp-correlation (共同的相关性)
设$(X_1, \ldots, X_n)$为一个中心化的高斯向量，其坐标方差为$1$，每对坐标的相关性为$\rho$，且$0 \le \rho \le 1$。其分布为
$$ \sqrt\rho \, g_0 + \sqrt{1 - \rho} \; g_i , \qquad i = 1, \ldots, n , $$ {#eq:gcp-common}
其中$g_0, \ldots, g_n$是相互独立的标准高斯变量。公共项的均值为$0$，因此$\mathbb{E} \max_i X_i = \sqrt{1 - \rho} \; \mathbb{E} \max_i g_i$。对于$n = 10$和$\rho = 0$，$\frac12$，$\frac9{10}$，这分别就是$1.539$、$1.088$和$0.487$。由Slepian不等式，它们的分布也有同样的大小次序，如@fig:gcp-slepian所示。
:::

::: figure fig:gcp-slepian {fig=p8-gcp-slepian width=0.85}
十个带共同相关系数$\rho$的标准高斯变量的函数$\tau \mapsto \mathbb{P}(\max_i X_i \le \tau)$。实线对应$\rho = 0$，虚线对应$\rho = \frac12$，点线对应$\rho = \frac9{10}$。位于上方的曲线，其最大值在分布下较小。
:::

在证明中，只有因为方差相等，$i = j$项才会消失。函数$\partial_i^2 f$没有确定的符号，没有这个假设，定理就不成立（@exr:gcp-variances）。

::: pitfall pit:gcp-absolute (绝对值)
Slepian不等式并不比较$\max_i \lvert X_i \rvert$与$\max_i \lvert Y_i \rvert$。设$X_1 = g_1 = - X_2$，并设$Y_1 = g_1$和$Y_2 = g_2$。$X$的相关系数为$-1$，因此在分布下$\max(Y_1, Y_2)$不超过$\max(X_1, X_2) = \lvert g_1 \rvert$。但$\max(\lvert X_1 \rvert, \lvert X_2 \rvert) = \lvert g_1 \rvert$小于$\max(\lvert Y_1 \rvert, \lvert Y_2 \rvert)$。
:::

::: check chk:gcp-slepian
1. 设$Y_1, \ldots, Y_n$为相互独立的标准高斯变量，设$X$为均值为零的高斯向量，满足$\mathbb{E} X_i^2 = 1$，且对所有$i$和$j$都有$\mathbb{E} X_i X_j \ge 0$。用$\Phi(\tau) = \mathbb{P}(Y_1 \le \tau)$从下方给出$\mathbb{P}(\max_i X_i \le \tau)$的界。
2. 如果$X$和$Y$的所有距离都一致，那么@thm:gcp-slepian说明了什么？
:::
