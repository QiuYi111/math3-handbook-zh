---
title: 分裂与收敛
---

假设我们用$x$猜测$Ax = b$的解，并取一个接近$A$但容易求逆的矩阵$M$，比如$A$的对角线。残差$r = b - Ax$衡量猜测值离方程的解有多远。误差$e = x^{*} - x$满足$Ae = r$。我们改解$M d = r$，把$x + d$作为新的猜测值。若$M = A$，一步就能得到答案。若$M$只是接近$A$，就重复这个过程。

## 分裂

::: definition def:itm-splitting (拆分)
一个平方矩阵$A$的**分裂**是将$A = M - N$表示为$M$可逆的形式。该分裂的迭代过程为
$$ M x_{k + 1} = N x_k + b , \qquad \text{that is,} \qquad x_{k + 1} = x_k + M^{-1}(b - A x_k) , $$ {#eq:itm-splitting}
且$G = M^{-1} N = I - M^{-1} A$是其[迭代矩阵]{.idx}。
:::

::: lean def:itm-splitting
:::

@eq:itm-splitting中的两种形式相同，因为$N = M - A$。若$Ax^{*} = b$，则$M x^{*} = N x^{*} + b$，所以解是不动点。把两个方程相减，得到误差$e_k = x^{*} - x_k$：
$$ e_{k + 1} = G e_k , \qquad e_k = G^{k} e_0 . $$ {#eq:itm-error}
每一步都把误差乘以同一个矩阵。两个要求相互矛盾：矩阵$M$构成的方程组必须容易求解，所以$M$应当是对角矩阵或三角矩阵；同时$G = I - M^{-1}A$必须很小，所以$M$应当接近$A$。

例：最简单的选择是$M = \tau^{-1} I$，其中$\tau > 0$是一个数。此时@eq:itm-splitting就是[Richardson迭代]{.idx}，即$x_{k + 1} = x_k + \tau (b - A x_k)$。理查森在1910年用这种方法计算大坝应力 [@richardson1911]。它的迭代矩阵是$G = I - \tau A$。

反例：$A = M - N$，其中$M = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$，无论$N$是什么，这都不是一个分裂，因为这里的$M$是奇异的，@eq:itm-splitting也无法定义$x_{k + 1}$。

## 当迭代收敛时

::: theorem thm:itm-splitting-converges (分裂的收敛性) {lean="none: Mathlib has Gelfand's formula in a Banach algebra, but not its form for the eigenvalues of a matrix and the bound with rho plus epsilon"}
设$A = M - N$是可逆矩阵的分裂，且$G = M^{-1} N$。迭代@eq:itm-splitting对任意$b$和任意初值$x_0$均收敛于$x^{*} = A^{-1} b$，当且仅当$\rho(G) < 1$。在此情况下，对任意$\varepsilon > 0$，存在常数$C$使得
$$ \lVert e_k \rVert \le C (\rho(G) + \varepsilon)^{k} \lVert e_0 \rVert \qquad \text{for all } k . $$
:::

::: proof
设$\rho(G) < 1$，取$\varepsilon > 0$使$\rho(G) + \varepsilon < 1$。由Gelfand公式（@thm:man-gelfand），$\lVert G^{k} \rVert^{1/k} \to \rho(G)$，所以当$k$大于某个$k_0$时，$\lVert G^{k} \rVert \le (\rho(G) + \varepsilon)^{k}$成立。令$C$为1与所有$\lVert G^{k} \rVert / (\rho(G) + \varepsilon)^{k}$（其中$k \le k_0$）中的最大值。则@eq:itm-error给出该界，且$e_k \to 0$。

反之，假设$\rho(G) \ge 1$。设$\lambda$是特征值，满足$\lvert \lambda \rvert \ge 1$，$v = a + \mathrm{i} c$是归一化的特征向量，其中$a, c$为实数。那么$G^{k} v = \lambda^{k} v$不趋于0。由于$G^{k} v = G^{k} a + \mathrm{i}\, G^{k} c$且$G$是实的，$G^{k} a$或$G^{k} c$不趋于0。取$x_0 = x^{*} - a$或$x_0 = x^{*} - c$，就得到一个实数初值，使$e_k$不趋于0。
:::

数$\rho(G)$是迭代的[渐近速率]{.idx}：长期来看，每一步使误差乘以约$\rho(G)$。每一步大约增加$-\log_{10} \rho(G)$个十进制数字，而$d$个数字大约需要
$$ k \approx \frac{d \ln 10}{-\ln \rho(G)} $$ {#eq:itm-steps}
步。若$\rho(G) = 1 - \delta$，其中$\delta$很小，则$-\ln \rho(G) \approx \delta$，所需步数约为$2.3 d / \delta$。这个差距$\delta = 1 - \rho(G)$就是我们在接下来几节要度量的量。

::: example ex:itm-richardson (最佳理查森步长)
设$A$为对称正定矩阵，其特征值为$\lambda_1 \le \dots \le \lambda_n$。矩阵$G = I - \tau A$的特征值为$1 - \tau\lambda_i$，所以
$$ \rho(G) = \max(\lvert 1 - \tau\lambda_1 \rvert, \lvert 1 - \tau\lambda_n \rvert) . $$
当$\tau$从0开始增大时，第一项减小而第二项增大。迭代在$0 < \tau < 2/\lambda_n$时收敛，且$\rho$在$1 - \tau\lambda_1 = \tau\lambda_n - 1$时取得最小值，即$\tau = 2/(\lambda_1 + \lambda_n)$。然后
$$ \rho(G) = \frac{\lambda_n - \lambda_1}{\lambda_n + \lambda_1} = \frac{\kappa - 1}{\kappa + 1} , \qquad \kappa = \frac{\lambda_n}{\lambda_1} . $$
所以$1 - \rho \approx 2/\kappa$。对于$m = 64$的模型问题，其中$\kappa \approx 1{,}712$，要得到十位数字大约需要$2.3 \cdot 10 \cdot 1{,}712 / 2 \approx 20{,}000$步。
:::

对于简单迭代，差距$1 - \rho$是$1/\kappa$的量级；对于模型问题，$\kappa \approx 0.4/h^{2}$。把$h$减半，未知数变为4倍，步数也变为4倍。

::: pitfall pit:itm-transient
谱半径只描述长期行为。即使$\rho(G) < 1$，矩阵也可能使误差先增长很多步，然后才缩小。例如
$$ G = \begin{pmatrix} 0.5 & 10 \\ 0 & 0.5 \end{pmatrix} , \qquad G^{k} = \begin{pmatrix} 0.5^{k} & 20 k \, 0.5^{k} \\ 0 & 0.5^{k} \end{pmatrix} , $$
$\rho(G) = 0.5$，但$\lVert G \rVert_\infty = 10.5$，且当$k \le 7$时$\lVert G^{k} \rVert_\infty$一直大于1。初值$e_0 = (0, 1)$给出$e_1 = (10, 0.5)$，误差大了十倍。当$G$远离规范矩阵时，就会出现这种情况。当$G$对称，或能通过条件数好的基变换与对称矩阵相似时，$\lVert G^{k} \rVert_2$对所有$k$都接近$\rho(G)^{k}$。
:::

::: check chk:itm-splitting
1. 理查森迭代中的$M$、$N$和$G$分别是什么？
2. 某个迭代满足$\rho(G) = 0.9$。大约要多少步才能多得到六位数字？
3. 找出一个$2 \times 2$矩阵$G$，满足$\rho(G) = 0$和$G \ne 0$。其迭代需要多少步？
:::
