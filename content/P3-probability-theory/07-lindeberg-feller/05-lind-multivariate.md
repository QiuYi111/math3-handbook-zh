---
title: 高斯向量和 ℝ^d 中的中心极限定理
---

随机向量的中心极限定理需要在$\mathbb{R}^d$上具有正态分布。密度函数不适合用于此情形，因为极限可能存在于一个子空间上。特征函数是合适的工具，它们使整个理论简洁明了。

## 高斯向量

::: example ex:lind-correlated-pair (一对相关的随机变量)
设 $Z_1, Z_2$ 相互独立且服从标准正态分布，并设 $X = (Z_1, \ 0.8 Z_1 + 0.6 Z_2)$。每个坐标都是标准正态的，因为 $0.8^2 + 0.6^2 = 1$，并且 $\operatorname{Cov}(X_1, X_2) = 0.8$。对 $t = (t_1, t_2)$，由独立性和 @prop:chf-table 得到
$$ \varphi_X(t) = \mathbb{E} e^{i (t_1 + 0.8 t_2) Z_1 + i \, 0.6 t_2 Z_2} = e^{-(t_1 + 0.8 t_2)^2/2 - 0.36 t_2^2/2} = e^{-(t_1^2 + 1.6 t_1 t_2 + t_2^2)/2} . $$
指数中的项是 $-\frac12 \langle t, \Sigma t \rangle$，其中 $\Sigma = \begin{pmatrix} 1 & 0.8 \\ 0.8 & 1 \end{pmatrix}$ 是协方差矩阵。该向量服从 @def:bivariate-normal 给出的双变量正态分布，参数为 $\rho = 0.8$。每个投影 $\langle a, X \rangle$ 都是正态的：当 $a = (1, 1)$ 时，它是 $1.8 Z_1 + 0.6 Z_2$，方差为 $3.6 = \langle a, \Sigma a \rangle$。@fig:lind-gaussian-vector 抽取这一对随机变量的若干样本，以及一个投影的若干样本。
:::

::: figure fig:lind-gaussian-vector {fig=p3-lind-gaussian-vector width=1.0 panels=2}
(a) 画出的点是 $1000$ 个 $2000$ 对取值（来自 @ex:lind-correlated-pair），并叠加保持该分布 $50\%$ 和 $95\%$ 概率的椭圆 $\langle x, \Sigma^{-1} x \rangle = c$，以及方向 $a = (1, 1)/\sqrt{2}$。(b) $2000$ 个投影 $\langle a, X \rangle$ 的直方图，并与方差为 $\langle a, \Sigma a \rangle = 1.8$ 的正态密度比较。
:::

::: definition def:lind-gaussian-vector (高斯向量)
设 $\mu \in \mathbb{R}^d$，并设 $\Sigma$ 为对称半正定的 $d \times d$ 矩阵（@def:positive-semidefinite）。$\mathbb{R}^d$ 中的随机向量 $X$ 若以 $\mu$ 为均值、以 $\Sigma$ 为协方差，就称为**高斯向量**，此时
$$ \varphi_X(t) = \mathbb{E} e^{i \langle t, X \rangle} = \exp\Big( i \langle t, \mu \rangle - \frac12 \langle t, \Sigma t \rangle \Big) \qquad \text{for all } t \in \mathbb{R}^d . $$ {#eq:lind-gaussian-chf}
记 $X \sim N(\mu, \Sigma)$。由 @prop:chf-vector-uniqueness，该分布由 $\mu$ 和 $\Sigma$ 唯一确定。
:::

矩阵 $\Sigma$ 可能是奇异的。当 $d = 1$ 且 $\Sigma = 0$ 时，该分布是集中在 $\mu$ 处的点质量；对于向量 $(Z, Z)$，矩阵为 $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$，分布集中在一条对角线上。这样的分布在 $\mathbb{R}^d$ 上没有密度。

::: proposition prop:lind-gaussian-linear (高斯向量的性质)
1. 对每个 $\mu$ 和每个对称半正定矩阵 $\Sigma$，都存在一个高斯向量 $N(\mu, \Sigma)$：若 $\Sigma = A A^{\mathsf T}$，且 $Z$ 的坐标是相互独立的标准正态变量，则 $\mu + AZ \sim N(\mu, \Sigma)$。
2. 若$X \sim N(\mu, \Sigma)$在$\mathbb{R}^d$中，$B$是$m \times d$矩阵且$c \in \mathbb{R}^m$，则$BX + c \sim N(B \mu + c, B \Sigma B^{\mathsf T})$。
3. 随机向量 $X$ 是高斯向量，当且仅当对每个 $a \in \mathbb{R}^d$，$\langle a, X \rangle$ 都是正态的或为常数。
4. 若 $X \sim N(\mu, \Sigma)$，则 $\mathbb{E} X = \mu$，且 $\operatorname{Cov}(X_i, X_j) = \Sigma_{ij}$。
:::

::: proof
1. 由 @thm:spectral-real，得 $\Sigma = Q \Lambda Q^{\mathsf T}$，其中 $Q$ 是正交矩阵，$\Lambda$ 是对角矩阵。$\Lambda$ 中对应于 $Q$ 的各列 $q$ 的元素是 $\langle q, \Sigma q \rangle \ge 0$，因此 $A = Q \Lambda^{1/2}$ 是实数，且 $A A^{\mathsf T} = \Sigma$。由 @prop:chf-vector-uniqueness 和 @prop:chf-table，得 $\varphi_Z(s) = \prod_j e^{-s_j^2/2} = e^{-\lvert s \rvert^2/2}$。于是
$$ \varphi_{\mu + AZ}(t) = e^{i \langle t, \mu \rangle} \, \mathbb{E} e^{i \langle A^{\mathsf T} t, Z \rangle} = e^{i \langle t, \mu \rangle - \lvert A^{\mathsf T} t \rvert^2 / 2} , $$
和 $\lvert A^{\mathsf T} t \rvert^2 = \langle t, A A^{\mathsf T} t \rangle = \langle t, \Sigma t \rangle$。

2. 对 $s \in \mathbb{R}^m$，有 $\langle s, BX + c \rangle = \langle B^{\mathsf T} s, X \rangle + \langle s, c \rangle$。所以 $\varphi_{BX + c}(s) = e^{i \langle s, c \rangle} \varphi_X(B^{\mathsf T} s)$，即均值 @eq:lind-gaussian-chf、协方差 $B\mu + c$ 的正态分布，参数取 $B \Sigma B^{\mathsf T}$。该矩阵是对称半正定的，因为 $\langle s, B \Sigma B^{\mathsf T} s \rangle = \langle B^{\mathsf T} s, \Sigma B^{\mathsf T} s \rangle \ge 0$。

3. 若 $X \sim N(\mu, \Sigma)$，则由第2部分，取 $1 \times d$ 矩阵 $a^{\mathsf T}$，得 $\langle a, X \rangle \sim N(\langle a, \mu \rangle, \langle a, \Sigma a \rangle)$，当 $\langle a, \Sigma a \rangle = 0$ 时为常数。反过来，设每个 $\langle a, X \rangle$ 都是正态的或为常数。对单位向量 $a$，每个坐标都有有限方差，所以 $\mu = \mathbb{E} X$，协方差矩阵 $\Sigma$ 存在，且 $\Sigma$ 是半正定的。变量 $\langle a, X \rangle$ 的均值为 $\langle a, \mu \rangle$，方差为 $\langle a, \Sigma a \rangle$，因此 $\varphi_X(a) = \varphi_{\langle a, X \rangle}(1) = e^{i \langle a, \mu \rangle - \langle a, \Sigma a \rangle / 2}$。

4. 由第3部分，对每个 $a$ 有 $\langle a, X \rangle \sim N(\langle a, \mu \rangle, \langle a, \Sigma a \rangle)$。对单位向量 $a = e_i$，得到 $\mathbb{E} X_i = \mu_i$ 和 $\operatorname{Var} X_i = \Sigma_{ii}$。对向量 $a = e_i + e_j$，得到 $\operatorname{Var}(X_i + X_j) = \Sigma_{ii} + 2 \Sigma_{ij} + \Sigma_{jj}$，于是 $\operatorname{Cov}(X_i, X_j) = \Sigma_{ij}$。
:::

::: proposition prop:lind-uncorrelated-independent (不相关的高斯坐标是相互独立的)
设 $X \sim N(\mu, \Sigma)$。若 $\Sigma$ 是对角矩阵，则坐标 $X_1, \ldots, X_d$ 相互独立。更一般地，若坐标分成两组：第一组中 $i$ 对应 $\Sigma_{ij} = 0$，第二组中 $j$，那么这两组相互独立。
:::

::: proof
对于一条对角线$\Sigma$，@eq:lind-gaussian-chf中的指数为$\sum_j (i t_j \mu_j - \Sigma_{jj} t_j^2 / 2)$，因此$\varphi_X(t) = \prod_j \varphi_{X_j}(t_j)$成立，由@prop:lind-gaussian-linear的第3部分得$X_j \sim N(\mu_j, \Sigma_{jj})$。由@prop:chf-vector-uniqueness的第2部分可知，坐标是相互独立的。对于两个群，$\varphi_X$以相同方式分解为第一个群的函数乘以第二个群的函数$t_j$。@prop:chf-vector-uniqueness的证明对两个子向量同样适用。
:::

“$X$ 是高斯向量”这一条件不能减弱为“各坐标都是正态变量”。@pit:jd-normal-marginals 给出了两个标准正态变量，它们的协方差为 $0$，且彼此不独立。这一对向量不是高斯向量，因为 $X + Y$ 在 $0$ 处有原子。

## ℝ^d 中的中心极限定理

::: theorem thm:lind-multivariate (ℝ^d 中的中心极限定理)
设 $X_1, X_2, \ldots$ 是 $\mathbb{R}^d$ 中独立同分布的随机向量，均值为 $\mu$，二阶矩有限，协方差矩阵为 $\Sigma$。则
$$ \frac{X_1 + \cdots + X_n - n \mu}{\sqrt{n}} \Rightarrow N(0, \Sigma) . $$
:::

::: proof
设 $T_n$ 为左边的向量，设 $W \sim N(0, \Sigma)$。固定 $a \in \mathbb{R}^d$。变量 $\langle a, X_k \rangle$ 独立同分布，均值为 $\langle a, \mu \rangle$，方差为 $v = \langle a, \Sigma a \rangle$。若 $v > 0$，由 @thm:chf-clt 得 $\langle a, T_n \rangle \Rightarrow N(0, v)$。若 $v = 0$，则 $\langle a, X_k \rangle = \langle a, \mu \rangle$ 几乎必然成立，且 $\langle a, T_n \rangle = 0$。两种情形下都有 $\langle a, T_n \rangle \Rightarrow \langle a, W \rangle$，由 @prop:lind-gaussian-linear 的第3部分可得。由 @thm:chf-cramer-wold，$T_n \Rightarrow W$。
:::

林德伯格条件以同样的方式推广。如果三角形阵列中向量的每个方向上的投影都满足该条件，并且行和的协方差趋于 $\Sigma$，那么行和趋于 $N(0, \Sigma)$。@exr:lind-vector-lindeberg 要求给出这个证明。

## 皮尔逊卡方统计量

掷公平的骰子 $n = 600$ 次，设 $O_1, \ldots, O_6$ 为各面出现的次数。@def:sim-chi-squared 的皮尔逊统计量为 $X^2 = \sum_i (O_i - 100)^2 / 100$。以种子 $2$，Go 程序重复这个实验 $20\,000$ 次。$X^2$ 的均值为 $5.0134$，$X^2 > 11.0705$ 的发生比例为 $0.0505$。对卡方分布 $\chi^2(5)$，均值为 $5$，概率为 $0.05$。@fig:lind-multinomial 展示了整个分布。P1 陈述了这个极限但没有证明。下面给出证明。

::: figure fig:lind-multinomial {fig=p3-lind-multinomial width=0.8}
皮尔逊统计量的直方图（每个实验掷 $600$ 次公平骰子，共 $20\,000$ 次实验），并与 $\chi^2(5)$ 的密度比较。阴影尾部 $X^2 > 11.07$ 在 $\chi^2(5)$ 下的概率为 $0.05$。
:::

::: proposition prop:lind-pearson (皮尔逊统计量的极限分布)
设 $p_1, \ldots, p_k > 0$，且 $\sum_i p_i = 1$。设 $J_1, J_2, \ldots$ 相互独立，满足 $\mathbb{P}(J = i) = p_i$；设 $O_i$ 为满足 $J_m = i$ 的 $m \le n$ 的个数，并设 $X_n^2 = \sum_i (O_i - n p_i)^2 / (n p_i)$。则 $X_n^2 \Rightarrow \chi^2(k - 1)$。
:::

::: proof
设 $q = (\sqrt{p_1}, \ldots, \sqrt{p_k})$，它是一个单位向量。对一次试验 $J$，设 $V$ 为坐标为 $V_i = (\mathbf{1}\{J = i\} - p_i)/\sqrt{p_i}$ 的向量。则 $\mathbb{E} V = 0$，并且
$$ \operatorname{Cov}(V_i, V_j) = \frac{p_i \mathbf{1}\{i = j\} - p_i p_j}{\sqrt{p_i p_j}} = \mathbf{1}\{i = j\} - q_i q_j , $$
协方差矩阵是 $P = I - q q^{\mathsf T}$。坐标为 $(O_i - n p_i)/\sqrt{n p_i}$ 的向量 $Y_n$ 等于 $(V^{(1)} + \cdots + V^{(n)})/\sqrt{n}$，它是对 $n$ 次试验的求和。由 @thm:lind-multivariate 得 $Y_n \Rightarrow W \sim N(0, P)$。映射 $y \mapsto \lvert y \rvert^2$ 连续，因此由 @thm:wconv-mapping 得 $X_n^2 = \lvert Y_n \rvert^2 \Rightarrow \lvert W \rvert^2$。

还需求出 $\lvert W \rvert^2$ 的分布。矩阵 $P$ 是到超平面 $q^\perp$ 的正交投影（@def:orthogonal-projection）。它是对称的，并满足 $P^2 = P$。设 $Z$ 是 $\mathbb{R}^k$ 中的标准正态变量。由 @prop:lind-gaussian-linear 的第2部分，$PZ \sim N(0, P P^{\mathsf T}) = N(0, P)$，因此 $\lvert W \rvert^2$ 与 $\lvert PZ \rvert^2$ 同分布。将 $u_k = q$ 扩充为 $\mathbb{R}^k$ 的标准正交基 $u_1, \ldots, u_k$，并令 $U$ 为以 $u_i$ 为各行的正交矩阵。则 $UZ \sim N(0, U U^{\mathsf T}) = N(0, I)$，所以由 @prop:lind-uncorrelated-independent，数 $\langle u_i, Z \rangle$ 相互独立，且都服从标准正态分布。由于 $PZ = \sum_{i < k} \langle u_i, Z \rangle u_i$，
$$ \lvert PZ \rvert^2 = \sum_{i=1}^{k-1} \langle u_i, Z \rangle^2 \sim \chi^2(k - 1) , $$
由@def:cl-chi-squared中所述事实可知。@exr:lind-chi-squared再次利用矩生成函数证明了它。
:::

证明说明了 $k - 1$ 的来源。计数满足 $\sum_i O_i = n$，所以 $\langle q, Y_n \rangle = \sum_i (O_i - n p_i)/\sqrt{n} = 0$，且 $Y_n$ 位于 $q^\perp$ 中，该超平面是 $k - 1$ 维的。

::: check chk:lind-multivariate
1. 设 $X \sim N(0, \Sigma)$，其中 $\Sigma$ 是 @ex:lind-correlated-pair。求 $X_1 - X_2$ 的分布，并求一个数 $c$，使得 $X_1$ 与 $X_2 - cX_1$ 相互独立。
2. 对于骰子，$p_i = \frac16$。写出 @prop:lind-pearson 的证明中的矩阵 $P$，并验证 $P q = 0$。
3. 每个坐标都是独立正态变量的向量，一定是高斯向量吗？
:::
