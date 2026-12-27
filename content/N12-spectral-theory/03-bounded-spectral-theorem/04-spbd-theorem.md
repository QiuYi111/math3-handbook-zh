---
title: 谱定理
---

对示性函数应用@sec:spbd-borel的 Borel 演算，得到$A$的投影值测度。其中$A \in B(\mathcal{H})$自伴，且$K = \sigma(A)$。

::: theorem thm:spbd-spectral (有界自伴算子的谱定理)
在$\mathbb{R}$上恰有一个支集有界的投影值测度$E$，使得
$$ A = \int \lambda \, dE(\lambda) . $$ {#eq:spbd-spectral}
有$E(\Omega) = \chi_{\Omega \cap K}(A)$；有$E(\mathbb{R} \setminus K) = 0$；对每个$x$有$\mu^E_x = \mu_x$；且对每个$f \in B_b(K)$有$f(A) = \int f \, dE$。
:::

::: proof
*存在性。* 设$E(\Omega) = \chi_{\Omega \cap K}(A)$。因$\chi^2 = \chi = \overline{\chi}$，由@thm:spbd-borel-calculus的第 1 部分，$E(\Omega)$是自伴幂等元，即正交投影。$E(\emptyset) = 0$，$E(\mathbb{R}) = 1(A) = I$，$E(\mathbb{R} \setminus K) = 0$。若$\Omega_n$两两不交，则$\Omega_1 \cup \dots \cup \Omega_N$的示性函数逐点趋于其并的示性函数，且被$1$控制，故第 3 部分给出@eq:spbd-pvm。由@eq:spbd-borel得$\langle x, E(\Omega) y \rangle = \mu_{x, y}(\Omega \cap K)$，故$\mu^E_{x, y} = \mu_{x, y}$；且$\int f \, dE$在@prop:spbd-pvm-integral中的定义公式与$f(A)$在@eq:spbd-borel中的定义公式一致。取$f(\lambda) = \lambda$，即得@eq:spbd-spectral。

*唯一性。* 设$F$是支集含于紧集$L$的投影值测度，且$A = \int \lambda \, dF$，其中被积函数为有界函数$\lambda \chi_L$。由@prop:spbd-pvm-integral中的乘法性，对×有界函数$\lambda^k \chi_L$，有$\int p \, dF = p(A)$，对每个多项式$p$成立。故$\int p \, d\mu^F_x = \langle x, p(A) x \rangle = \int p \, d\mu_x$。两个测度都支于$K \cup L$，而多项式在$C(K \cup L)$中稠密（@thm:sw-stone-weierstrass），故$\mu^F_x = \mu_x$。于是对每个$x$有$\langle x, F(\Omega) x \rangle = \langle x, E(\Omega) x \rangle$，再由极化法得$F(\Omega) = E(\Omega)$。
:::

这就是 N7 第 11.6 节末尾所预告的**有界自伴算子的谱定理**。它包含矩阵情形：此时由唯一性，$E(\Omega)$是特征投影$P_j$之和，且$\lambda_j \in \Omega$。积分@eq:spbd-spectral是和的范数极限。用长度不超过$\delta$的两两不交区间$\Delta_1, \dots, \Delta_m$覆盖$K$，并选取$\lambda_j \in \Delta_j$。阶梯函数$s = \sum_j \lambda_j \chi_{\Delta_j}$在$K$上满足$|\lambda - s(\lambda)| \le \delta$，故由@eq:spbd-pvm-norm
$$ \Big\lVert A - \sum_{j=1}^{m} \lambda_j E(\Delta_j) \Big\rVert \le \delta . $$ {#eq:spbd-riemann}
故$A$是可交换投影的实线性组合的范数极限，这些投影之和为$I$：它在$\delta$意义下是对角的。

::: proposition prop:spbd-support (支撑与特征值)
设$E$为$A$的投影值测度。

1. $E$的支撑是$\sigma(A)$。
2. $\lambda$是$A$的特征值当且仅当$E(\{\lambda\}) \ne 0$，且$E(\{\lambda\})$是投射到$\ker(A - \lambda)$上的正交投影。
:::

证明见@exr:spbd-support。对于第 1 部分，若$E$在含$\lambda$的某区间上为零，则 ($(\lambda - t)^{-1}$) 在该区间外有界，并给出$\lambda - A$的逆。

::: example ex:spbd-position
对于$L^2[0, 1]$上的$M_x$，@ex:spbd-pvm-multiplication的投影值测度有有界支集，且$\int \lambda \, dE = M_x$。由唯一性，它是$M_x$的谱测度：$E(\Omega)$是乘以$\chi_\Omega$；对$g \in B_b([0, 1])$有$g(M_x) = M_g$；$u \in L^2[0, 1]$的谱测度是$d\mu_u = |u|^2 \, dx$。它没有原子，这与第 2 部分一致：$M_x$没有特征值。
:::

::: example ex:spbd-diagonal
设$A e_n = \frac1n e_n$作用在$\ell^2$上，标准基为$(e_n)_{n \ge 1}$。则$\sigma(A) = \{0\} \cup \{\frac1n : n \ge 1\}$。设$P_n$是到$\mathbb{C} e_n$上的投影，且$E(\Omega) = \sum_{1/n \in \Omega} P_n$，为强和。这是一个投影值测度，满足$\int \lambda \, dE = \sum_n \frac1n P_n = A$，故它就是定理中的那个，且$\mu_x = \sum_n |x_n|^2 \delta_{1/n}$。这又是@thm:cst-spectral。点$0$在支集中，但$E(\{0\}) = 0$：它在谱中，却不是特征值。
:::

::: example ex:spbd-projection
设$P$为正交投影，$P \ne 0, I$。则$\sigma(P) = \{0, 1\}$，且在该集合上$\chi_{\{1\}}(t) = t$，$\chi_{\{0\}}(t) = 1 - t$。故$E(\{1\}) = P$，$E(\{0\}) = I - P$，且$\mu_x = \lVert (I - P) x \rVert^2 \delta_0 + \lVert P x \rVert^2 \delta_1$有两个原子。
:::

::: pitfall
$E(\{\lambda\}) = 0$并不意味着$\lambda \notin \sigma(A)$，如@ex:spbd-diagonal中的$0$以及每个$\lambda \in [0, 1]$在@ex:spbd-position中所显示的那样。谱是$E$的支集，是闭集，但它可以完全不含原子。
:::

::: check chk:spbd-theorem
1. 对于$A$中的@ex:spbd-diagonal，求$E((\frac13, 1])$和$E([0, \frac1{10}))$。
2. 对于$M_x$中的$L^2[0, 1]$，求$E(\mathbb{Q})$。
:::
