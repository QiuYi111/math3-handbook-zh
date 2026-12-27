---
title: 证明的结束
---

经过$J_1$步后，函数$\varphi_m$的零点比系数多。这是否推出所有系数都为零？对于指数和，行列式给出了答案。

::: lemma lem:dbak-exponential (具有许多零点的指数多项式) {lean="none: not in the pinned Mathlib in this form"}
设$a_1, \dots, a_s$为互不相同的非零复数，设$D_1, \dots, D_s \geq 1$为整数，并设$P_i$为次数不超过$D_i - 1$的复系数多项式。假设
$$ u(l) = \sum_{i=1}^sP_i(l)a_i^l = 0 \qquad\text{for } l = 1, 2, \dots, D_1 + \dots + D_s . $$ {#eq:dbak-exponential}
则所有$P_i$都为零。
:::

把@eq:dbak-exponential看作关于$P_i$的系数的线性方程组。方程的个数等于未知数的个数，引理说明其行列式不为零。当$D_1 = \dots = D_s = 1$时，该行列式的行为$(a_1^l, \dots, a_s^l)$，且它等于
$$ \det(a_i^l) = a_1\cdots a_s\prod_{i<j}(a_j - a_i) . $$ {#eq:dbak-vandermonde}

::: proof
假设并非所有$P_i$都为零。去掉零的项，并对其余项设$D_i = \deg P_i + 1$。和$E = D_1 + \dots + D_s$变小或不变，因此@eq:dbak-exponential对$1 \leq l \leq E$仍成立。对$E$用归纳法得到矛盾。若$E = 1$，则$u(1) = P_1a_1$，其中$P_1 \neq 0$为非零常数，这不等于$0$。

设$E \geq 2$和$v(l) = u(l + 1) - a_1u(l)$。则对$1 \leq l \leq E - 1$有$v(l) = 0$，且$v(l) = \sum_iQ_i(l)a_i^l$，其中$Q_i(x) = a_iP_i(x + 1) - a_1P_i(x)$。当$i \geq 2$时，多项式$Q_i$的首项系数是$P_i$的$a_i - a_1 \neq 0$倍，所以$Q_i \neq 0$与$P_i$次数相同。若$P_1$为常数，则多项式$Q_1 = a_1(P_1(x + 1) - P_1(x))$为零；否则其次数为$\deg P_1 - 1$。由$E \geq 2$，并非所有$Q_i$都为零。对所有非零的$Q_i$，数$\deg Q_i + 1$之和为$E - 1$。这与对$E - 1$的归纳假设矛盾。
:::

## 不含数 1 的定理

::: proof (@thm:dbak-homogeneous的证明)
*第1部分：只含对数。* 假设@eq:dbak-relation成立。令$J_1 = 16n^2 + 8n$，并设$N$足够大。由@prop:dbak-extrapolation，对$1 \leq l \leq S_{J_1} = N^{2n+2}$和$\lvert m\rvert \leq T_{J_1} = N^2/2^{J_1}$有$\varphi_m(l) = 0$。当$N$足够大时，也有
$$ L + 1 \leq N^2, \qquad (L + 1)^{n+1} \leq S_{J_1}, \qquad L \leq T_{J_1} . $$ {#eq:dbak-end-sizes}
最后一个不等式需要$N^{1/(4n)} \geq 2^{J_1}$。

*等价类。* 若两个向量$\lambda, \lambda'$满足$\alpha_1^{\lambda_1}\cdots\alpha_n^{\lambda_n} = \alpha_1^{\lambda'_1}\cdots\alpha_n^{\lambda'_n}$，就把它们归为同一类。对类$C$，令$a_C$为这个数。对$\lambda \in C$，有$e^{\ell(\lambda)l} = a_C^l$，所以
$$ \varphi_m(l) = \sum_C\Bigl(\sum_{\lambda \in C}p(\lambda)\gamma(\lambda)^m\Bigr)a_C^l . $$
这些数$a_C$互不相同，也都不是$0$，而类的个数至多为$(L + 1)^n$。@lem:dbak-exponential取常数多项式时给出
$$ \sum_{\lambda \in C}p(\lambda)\gamma(\lambda)^m = 0 \qquad\text{for each class } C \text{ and all } \lvert m\rvert \leq T_{J_1} . $$ {#eq:dbak-class}

*一个类。* 两个向量$\lambda \neq \lambda'$怎么可能在同一类？那么$\ell(\lambda - \lambda')$是$2\pi i$的倍数。映射$\ell \colon \mathbb{Z}^n \to \mathbb{C}$是单射，因为对数线性无关。所以满足$\ell(\mu) \in 2\pi i\mathbb{Z}$的向量$\mu \in \mathbb{Z}^n$构成一个群，同构于$\mathbb{Z}$的一个子群。若这个群是$0$，则$C$只有一个元素，而@eq:dbak-class对$m = 0$给出$p(\lambda) = 0$。

否则令$\tau \neq 0$生成该群。则$C$由形如$\lambda^0 + t\tau$的向量组成，其中$t$为整数。$\tau$的某个坐标不为$0$，而这些向量的坐标在$0$到$L$之间，所以$t$至多有$L + 1$个取值。由@lem:dbak-exponents，存在下标$r$使$\gamma_r(\tau) \neq 0$。这些数
$$ x_t = \gamma_r(\lambda^0 + t\tau) = \gamma_r(\lambda^0) + t\,\gamma_r(\tau) $$
互不相同。取$m = ke_r$与$k = 0, 1, \dots, L$代入@eq:dbak-class。这些顺序是被允许的，因为$L \leq T_{J_1}$。我们得到$\sum_tp(\lambda^0 + t\tau)x_t^k = 0$对于$0 \leq k \leq L$。这说明$\sum_tp(\lambda^0 + t\tau)G(x_t) = 0$对每个次数不超过$L$的多项式$G$成立。对一个$t_0$，选择$G$在$x_{t_0}$处取值$1$，在其他$x_t$处取值$0$，这些点至多有$L$个。所以$p(\lambda^0 + t_0\tau) = 0$。

因此，所有$p(\lambda)$都等于$0$。这与@prop:dbak-auxiliary矛盾。所以$\log\alpha_1, \dots, \log\alpha_n$在$\overline{\mathbb{Q}}$上线性无关。

*第2部分：与数 1 一起。* 假设$1, \log\alpha_1, \dots, \log\alpha_n$在$\overline{\mathbb{Q}}$上线性相关。由第1部分，这样的关系中$1$的系数不为$0$。其余系数不全为$0$。我们重新给$\alpha_i$编号并做除法：
$$ \beta_0 + \beta_1\log\alpha_1 + \dots + \beta_{n-1}\log\alpha_{n-1} = \log\alpha_n, \qquad \beta_0 \neq 0 . $$ {#eq:dbak-relation-one}
现在允许$n = 1$。域$K$和整数$D$也兼顾了$\beta_0$。我们重新走一遍证明，并说明哪些地方有变化。参数$L$不变，但多了一个下标和一个变量：$\lambda = (\lambda_0, \lambda_1, \dots, \lambda_n)$，其中$0 \leq \lambda_i \leq L$和$m = (m_0, m_1, \dots, m_{n-1})$。数$\ell(\lambda)$和$\gamma_r(\lambda)$与@eq:dbak-gamma中的相同，只是不含$\lambda_0$，并且
$$ \Phi(z_0, \dots, z_{n-1}) = \sum_\lambda p(\lambda)z_0^{\lambda_0}\exp\Bigl(\lambda_n\beta_0z_0 + \sum_{r=1}^{n-1}\gamma_r(\lambda)z_r\log\alpha_r\Bigr) . $$ {#eq:dbak-phi-one}
由@eq:dbak-relation-one，有$\ell(\lambda) = \lambda_n\beta_0 + \sum_r\gamma_r(\lambda)\log\alpha_r$。因此在对角线上，该项为$p(\lambda)z^{\lambda_0}e^{\ell(\lambda)z}$。

*这些函数。* $z^{\lambda_0}e^{\lambda_n\beta_0z}$的$k$阶导数是$q_k(\lambda, z)e^{\lambda_n\beta_0z}$，其中多项式
$$ q_k(\lambda, z) = \sum_{j=0}^{\min(k, \lambda_0)}\binom kj\frac{\lambda_0!}{(\lambda_0 - j)!}z^{\lambda_0 - j}(\lambda_n\beta_0)^{k-j} . $$
对角线上的$\Phi$的$m$阶导数是$(\log\alpha_1)^{m_1}\cdots(\log\alpha_{n-1})^{m_{n-1}}\varphi_m(z)$，其中
$$ \varphi_m(z) = \sum_\lambda p(\lambda)q_{m_0}(\lambda, z)\gamma_1(\lambda)^{m_1}\cdots\gamma_{n-1}(\lambda)^{m_{n-1}}e^{\ell(\lambda)z} , $$ {#eq:dbak-phi-m-one}
链式法则给出 $\varphi_m' = \varphi_{m+e_0} + \sum_{r=1}^{n-1}\log\alpha_r \cdot \varphi_{m+e_r}$。

*估计值。* 我们有 $\lvert q_k(\lambda, z)\rvert \leq (cL)^k\max(1, \lvert z\rvert)^L$，以及 $\max(1, \lvert z\rvert)^L \leq e^{L\lvert z\rvert}$。对于整数 $l \geq 0$，数 $D^kq_k(\lambda, l)$是域 $K$中的代数整数，其共轭元素具有相同的界。因此 @lem:dbak-values在不变的情况下成立。在 @prop:dbak-auxiliary中，现在至多有 $(N^2 + 1)^nN \leq 2^nN^{2n+1}$个方程。未知数的个数是 $(L + 1)^{n+1} > N^{2n + 2 - (n+1)/(4n)} \geq N^{2n + 3/2}$，因为 $n + 1 \leq 2n$。这个数量足以应用西格尔引理，指数至多为 $1$。系数还带有额外因子 $N^L$和 $N^L \leq e^{LN}$。因此命题给出整数 $p(\lambda)$，并非全为零，如前所述。@prop:dbak-extrapolation仅使用了这两个结果以及 $\varphi_m'$的公式，因此它仍保持相同的 $S_J$和 $T_J$。

*结束。* 在 @eq:dbak-phi-m-one 中取 $m_0 = 0$，于是 $q_0(\lambda, z) = z^{\lambda_0}$。像之前一样用 $\lambda_1, \dots, \lambda_n$ 划分类。于是 $\varphi_m(l)$ 是在各类上求和，被加项是 $l$ 的次数至多为 $L$ 的多项式乘以 $a_C^l$。这是 $\sum D_i \leq (L + 1)^{n+1} \leq S_{J_1}$ 的指数多项式。由 @lem:dbak-exponential，每个幂 $l^{\lambda_0}$ 的系数为 $0$。所以对每个类和每个固定的 $\lambda_0$，@eq:dbak-class 成立，其中 $\gamma^m$ 对应于 $m_0 = 0$ 和 $\lvert m\rvert \leq T_{J_1}$。其余部分与第一部分相同，只有一个例外。令 $\tau \in \mathbb{Z}^n$ 生成满足 $\ell \in 2\pi i\mathbb{Z}$ 的向量构成的群。若 $\tau = 0$，则每一类恰有一个元素，并且所有 $p(\lambda)$ 都是 $0$。故令 $\tau \neq 0$。我们需要对某个 $r \geq 1$ 有 $\gamma_r(\tau) \neq 0$。假设所有 $\gamma_r(\tau)$ 都是 $0$，或者 $n = 1$。则 $\ell(\tau) = \tau_n\beta_0 + \sum_r\gamma_r(\tau)\log\alpha_r = \tau_n\beta_0$。但 $\ell(\tau) = 2\pi ik$，其中 $k$ 为整数，且 $k \neq 0$，因为 $\ell$ 是单射。所以 $\pi = \tau_n\beta_0/(2ik)$ 是代数数。这与林德曼定理（@thm:dliu-pi）矛盾。因此这样的 $r$ 存在，所有 $p(\lambda)$ 都是 $0$，这就得到矛盾。
:::

::: corollary cor:dbak-products (代数系数式) {lean="none: rests on Baker's theorem"}
设$\alpha_1, \dots, \alpha_n$为非零代数数，且其对数固定，设$\beta_1, \dots, \beta_n$为代数数，则$\beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n$为$0$或超越数。
:::

::: proof
设这个数为$\Lambda \neq 0$。从$\log\alpha_i$中选取一组，作为它们张成的$\mathbb{Q}$-向量空间的一组基，并将$\Lambda$写成这组基的代数系数线性组合。这些系数不全为$0$。由@thm:dbak-homogeneous知，$\Lambda$不等于代数数$\beta \cdot 1$。
:::

所以$\pi + \sqrt2\log2$是超越数：取$\log1 = 2\pi i$和$\log2$。

## 从非零到下界

::: remark rem:dbak-first-bound (巴克的第一界)
现在考虑$\Lambda = \beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n$，其中$\alpha_i$固定，$\beta_i$变化，且假设$\Lambda$不是$0$，而是非常小。在证明中，我们将一个$\log\alpha_n$替换为其他项之和。于是$l$处的值不是代数数，但接近一个代数数。每一步中“零”变为“极小”，最大模原理因此多出一个误差项。现在$N$是$\log B$的幂，其中$B \geq 2$界定了$\beta_i$。为了最后的矛盾，$\lvert\Lambda\rvert$必须小于$e^{-N^k}$，其指数$k$只依赖于$n$。因此该证明给出了一个显式的下界。

1966年巴克的表述如下[@baker1966]。设$\log\alpha_1, \dots, \log\alpha_n$和$2\pi i$在$\mathbb{Q}$上线性无关，且设$\kappa > n + 1$。设$\beta_i$为代数数，不全为$0$，次数至多为$d$，且它们的原始最小多项式的系数绝对值至多为$B$。则
$$ \lvert\beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n\rvert > C\,e^{-(\log B)^\kappa} , $$ {#eq:dbak-first-bound}
其中$C > 0$可由$n$、$\kappa$、$d$及$\log\alpha_i$计算得出。在第二篇论文中，对$2\pi i$的条件不再需要，但有$\kappa > 2n + 1$[@baker1967]。马瑟的专题论文也给出了精确的条件[@masser2021，第4节]。@exr:dbak-two-logs处理两个对数、且$\kappa$较大时的情形。
:::

这弱于每一个$B^{-C}$，因为$\kappa > 1$。但含有未知指数$B$的方程的解，常常给出$\lvert\Lambda\rvert < e^{-\delta B}$，其中$\delta > 0$。于是$\delta B < (\log B)^\kappa + \log\frac1C$，且$B$有界。

::: check chk:dbak-proof
1. 设$n = 1$和$\alpha = -1$满足$\log\alpha = i\pi$。求具有$\ell \in 2\pi i\mathbb{Z}$的向量群及其生成元$\tau$。
2. 写出 $a_1 = 2$ 和 $a_2 = 3$ 的行列式@eq:dbak-vandermonde，并验证该公式。
3. 在证明的第一部分，我们在哪里用到许多点的零值，又在哪里用到许多阶导数？
:::
