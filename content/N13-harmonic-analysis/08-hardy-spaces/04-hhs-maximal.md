---
title: 极大函数作出判断
---

若没有给出原子，我们如何看出$f \in L^1(\mathbb{R}^n)$包含于$H^1$？@lem:hhs-dyadic用的是平均$|f_R|$，其中$f$可以消去。对所有的$\mathbb{R}^n$，我们在所有尺度上取带光滑权重的平均。

设$L = 3n + 2$。对$\varphi \in C^\infty(\mathbb{R}^n)$，令
$$ \lVert \varphi \rVert_{(L)} = \max_{|\gamma| \le L} \sup_x \, (1 + |x|)^L \, |\partial^\gamma \varphi(x)| . $$ {#eq:hhs-weight-size}
这个数值对每个施瓦茨函数都是有限的。

::: definition def:hhs-grand (极大函数) {lean="none: Mathlib has no maximal functions over families of kernels"}
对$f \in L^1(\mathbb{R}^n)$，**极大函数**为
$$ \mathcal{G} f(x) = \sup \{ |f * \varphi_t(x)| : t > 0, \; \varphi \in C^\infty(\mathbb{R}^n), \; \lVert \varphi \rVert_{(L)} \le 1 \} . $$ {#eq:hhs-grand}
设$\Phi \in C^\infty(\mathbb{R}^n)$在 L 范数下满足$\lVert \Phi \rVert_{(L)} < \infty$且$\int \Phi \, dx = 1$。对这样的函数，令$M_\Phi f(x) = \sup_{t > 0} |f * \Phi_t(x)|$。
:::

每个$f * \varphi_t$都连续，因为$f \in L^1$且$\varphi_t$有界、一致连续。所以$\{\mathcal{G} f > \alpha\}$是开集之并，$\mathcal{G} f$是 Borel 函数。$M_\Phi f$也一样。由@thm:hmx-majorant，两者都不超过$C Mf$。由于当$t \to 0$时，在$L^1$中$f * \Phi_t \to f$，所以有某个序列几乎处处收敛，并且
$$ |f| \le M_\Phi f \le \lVert \Phi \rVert_{(L)} \, \mathcal{G} f \qquad \text{almost everywhere.} $$ {#eq:hhs-below}

::: theorem thm:hhs-maximal (极大函数与$H^1$) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
设 $f \in L^1(\mathbb{R}^n)$，且设 $\Phi$ 如 @def:hhs-grand 所述。这些是等价的。

1. $f \in H^1(\mathbb{R}^n)$.
2. $M_\Phi f \in L^1(\mathbb{R}^n)$.
3. $\mathcal{G} f \in L^1(\mathbb{R}^n)$.

三个数$\lVert f \rVert_{H^1}$、$\lVert M_\Phi f \rVert_1$和$\lVert \mathcal{G} f \rVert_1$是等价的，其中常数只依赖于$n$和$\Phi$。
:::

所以一个核$\Phi$就够了，所有$\Phi$给出同一个空间。我们证明$1 \Rightarrow 3$、$2 \Rightarrow 3$和$3 \Rightarrow 1$，而$3 \Rightarrow 2$是@eq:hhs-below。本节中，$C$只依赖于$n$和$\Phi$。

::: proof
*$1 \Rightarrow 3$.* 设$a$是$Q$上的原子，中心为$z$。又设$\lVert \varphi \rVert_{(L)} \le 1$。由$\lVert \varphi \rVert_1 \le C$得$|a * \varphi_t| \le \frac{C}{|Q|}$。设$x \notin Q^*$。线段上从$x - z$到$x - y$的任一点$w$都满足$y \in Q$，且$|w| \ge \frac12 |x - z|$。又$|\nabla \varphi_t(w)| \le C t^{-n-1} (1 + |w| / t)^{-n-1} \le C |w|^{-n-1}$。由于$\int a = 0$，
$$ |a * \varphi_t(x)| = \Big| \int_Q a(y) \big( \varphi_t(x - y) - \varphi_t(x - z) \big) \, dy \Big| \le C \, \frac{\ell(Q)}{|x - z|^{n+1}} . $$ {#eq:hhs-atom-grand}
我们对第一个不等式在$Q^*$上积分，对第二个不等式在外侧积分，得到$\lVert \mathcal{G} a \rVert_1 \le C$。如果$f = \sum_j c_j a_j$在$L^1$中成立，则在每一点处有$f * \varphi_t = \sum_j c_j \, a_j * \varphi_t$。因此有$\mathcal{G} f \le \sum_j |c_j| \, \mathcal{G} a_j$和$\lVert \mathcal{G} f \rVert_1 \le C \sum_j |c_j|$。
:::

## 从一个核到所有核

::: lemma lem:hhs-one-kernel (一个核控制全部) {lean="none: new; Mathlib has no maximal functions over families of kernels"}
设 $f \in L^1(\mathbb{R}^n)$。对每个 $x \in \mathbb{R}^n$
$$ \mathcal{G} f(x) \le C \, \big( M \big( (M_\Phi f)^{1/2} \big)(x) \big)^2 . $$ {#eq:hhs-one-kernel}
:::

若$M_\Phi f \in L^1$，则$(M_\Phi f)^{1/2} \in L^2$，且$M$在$L^2$上有界。由@prop:ldiff-maximal-lp，引理给出$\lVert \mathcal{G} f \rVert_1 \le C \lVert M_\Phi f \rVert_1$，也就是$2 \Rightarrow 3$。

思路：把每个$\varphi$写成小尺度上与$\Phi$的卷积之和，权重衰减很快。

::: proof
设 $N = 2n + 1$。

*第一步：$\varphi$的分解。* 设$\lVert \varphi \rVert_{(L)} < \infty$。我们证明存在函数$\eta^k$，满足
$$ \varphi = \sum_{k=0}^\infty \eta^k * \Phi_{2^{-k}} , \qquad |\eta^k(x)| \le C \, \lVert \varphi \rVert_{(L)} \, 2^{-kN} (1 + |x|)^{-N} , $$ {#eq:hhs-kernel-sum}
级数一致收敛。由于$(1 + |x|)^N |\Phi|$可积，$\hat\Phi$直到$N$阶的导数有界且连续。又$\hat\Phi(0) = 1$，所以在某个球$|\xi| \le \rho$上$|\hat\Phi| \ge \frac12$。令$\psi_0 \in C_c^\infty$在$|\xi| \le \frac\rho2$时取$1$，在$|\xi| \ge \rho$时取$0$；当$k \ge 1$时，令$\psi_k(\xi) = \psi_0(2^{-k} \xi) - \psi_0(2^{1-k} \xi)$。则$\sum_k \psi_k = 1$。用$\widehat{\eta^k}(\xi) = \psi_k(\xi) \, \hat\varphi(\xi) / \hat\Phi(2^{-k} \xi)$定义$\eta^k$。

在$\psi_k$的支集上，分母至少为$\frac12$，且$\psi_k$与$\hat\Phi(2^{-k} \xi)$的导数对$k$一致有界。$|\gamma| \le N$和$|\beta| \le L$时，函数$\partial^\beta (x^\gamma \varphi)$不超过$C \lVert \varphi \rVert_{(L)} (1 + |x|)^{N - L}$。它可积，因为$L - N = n + 1$。所以$|\partial^\gamma \hat\varphi(\xi)| \le C \lVert \varphi \rVert_{(L)} (1 + |\xi|)^{-L}$。当$k \ge 1$时，在$\psi_k$的支集上$|\xi| \ge \frac14 \rho \, 2^k$，而支集的测度不超过$C 2^{kn}$。因此对所有$|\gamma| \le N$有$\int |\partial^\gamma \widehat{\eta^k}| \, d\xi \le C \lVert \varphi \rVert_{(L)} 2^{-k(L-n)} \le C \lVert \varphi \rVert_{(L)} 2^{-kN}$。由傅里叶反演，这给出了$|x^\gamma \eta^k(x)|$的界，于是得到@eq:hhs-kernel-sum中的界。所以级数一致收敛，也在$L^1$中收敛。其和的变换为$\sum_k \psi_k \hat\varphi = \hat\varphi$，所以这个和就是$\varphi$。

*第二步：一个有限量。* 固定$x$和$t > 0$，令
$$ \Lambda = \sup_{y \in \mathbb{R}^n, \, k \ge 0} |f * \Phi_{2^{-k} t}(x - y)| \, 2^{-kN} \, \Big( 1 + \frac{|y|}{t} \Big)^{-N} . $$
由$|f * \Phi_{2^{-k} t}| \le C (2^{-k} t)^{-n} \lVert f \rVert_1$和$N > n$，$\Lambda$有限。令$h = (M_\Phi f)^{1/2}$。由$M_\Phi f \le C Mf$，根据@thm:ldiff-maximal-inequality和@prop:hmx-kolmogorov，$h$局部可积。记$w_k = f * \Phi_{2^{-k} t}$。把指数分成两半，得到：对所有$y$和$k$，
$$ |w_k(x - y)| \, 2^{-kN} \Big( 1 + \frac{|y|}{t} \Big)^{-N} \le \Lambda^{1/2} \; h(x - y) \; 2^{-kN/2} \Big( 1 + \frac{|y|}{t} \Big)^{-N/2} . $$ {#eq:hhs-half}

*步骤3：用$\Lambda$本身对其加以估计。* 我们在尺度$2^{-j} t$和点$x - y$处，利用@eq:hhs-kernel-sum来估计$\varphi = \Phi$。在卷积中进行替换$u = y + v$。
$$ |w_j(x - y)| \le C \sum_{k=0}^\infty 2^{-kN} \int \frac{2^{jn}}{t^n} \Big( 1 + \frac{2^j |u - y|}{t} \Big)^{-N} |w_{j+k}(x - u)| \, du . $$
乘上$2^{-jN} (1 + |y| / t)^{-N}$。由$(1 + |y| / t)(1 + 2^j |u - y| / t) \ge 1 + |u| / t$，结合$j + k$和$u$，由@eq:hhs-half得到
$$ |w_j(x - y)| \, 2^{-jN} \Big( 1 + \frac{|y|}{t} \Big)^{-N} \le C \Lambda^{1/2} \sum_{k=0}^\infty 2^{jn - (j + k)N/2} \int t^{-n} \Big( 1 + \frac{|u|}{t} \Big)^{-N/2} h(x - u) \, du . $$
由于$\frac N2 > n$，$2$的幂之和不超过$C$，且对$j$一致。函数$(1 + |u|)^{-N/2}$是径向的、递减的、可积的。由@thm:hmx-majorant，积分不超过$C \, Mh(x)$。对$y$和$j$取上确界，得$\Lambda \le C \Lambda^{1/2} Mh(x)$。因为$\Lambda < \infty$，可以两边相除，得$\Lambda \le C (Mh(x))^2$。

*第四步：所有核。* 设$\lVert \varphi \rVert_{(L)} \le 1$。在尺度$t$和点$x$处，我们对$\varphi$使用@eq:hhs-kernel-sum。同样，取$j = 0$和$y = 0$，得$|f * \varphi_t(x)| \le C \Lambda^{1/2} Mh(x) \le C (Mh(x))^2$。
:::

## 把函数分解成原子

对于$3 \Rightarrow 1$，我们仿照@lem:hhs-dyadic的证明。开集$O_k = \{\mathcal{G} f > 2^k\}$没有附带立方体。所以我们把它们分成立方体，并用光滑函数代替立方体的指示函数。

::: lemma lem:hhs-whitney (Whitney 立方体) {lean="none: Mathlib has no decomposition into Whitney cubes"}
设$O \subset \mathbb{R}^n$是开集，非空，也不等于$\mathbb{R}^n$。存在两两不相交的二进立方体$Q_1, Q_2, \dots$，其并为$O$，且有以下性质。设$d_j$是$Q_j$的直径，$\ell_j$是它的边长。

1. 对$x \in \frac54 Q_j$，$x$到$\mathbb{R}^n \setminus O$的距离在$3 d_j$和$12 d_j$之间。每个$x \in O$至多落在$C_n$个立方体$\frac54 Q_j$中。
2. 存在函数$\eta_j \in C_c^\infty(\frac54 Q_j)$，满足$0 \le \eta_j \le 1$，在$O$上$\sum_j \eta_j = 1$，且$\int \eta_j \ge \frac{1}{C_n} |Q_j|$和$|\partial^\gamma \eta_j| \le C_{n, \gamma} \, \ell_j^{-|\gamma|}$。
:::

::: proof
*第一部分。* 设$E = \mathbb{R}^n \setminus O$。在$O$中取满足$\operatorname{dist}(Q, E) \ge 4 \operatorname{diam} Q$的极大二进立方体$Q$。每个$x \in O$都落在这样的一个小立方体中，且当$x$时，这类立方体的直径不超过$\frac14 \operatorname{dist}(x, E)$。所以极大立方体存在、两两不相交，其并为$O$。$Q_j$的父立方体$Q'$的直径为$2 d_j$，且$\operatorname{dist}(Q', E) < 8 d_j$。所以$Q'$中每一点到$E$的距离小于$10 d_j$。点$x \in \frac54 Q_j$到$Q_j$的距离不超过$\frac18 d_j$，它到$E$的距离$D$在$(4 - \frac18) d_j$和$(10 + \frac18) d_j$之间。

若$x \in \frac54 Q_j$，则$\frac{D}{12} \le d_j \le \frac D3$。所以$Q_j$在以$x$为中心、半径为$D$的球内，且$|Q_j| \ge c_n D^n$。$Q_j$两两不相交，所以至多有$C_n$个。

*第二部分。* 设$\theta \in C_c^\infty$满足$0 \le \theta \le 1$：在中心为$0$、边长为$1$的立方体$q$上等于$1$，在$\frac65 q$外等于$0$。用$Q_j$的中心$z_j$定义$\theta_j(x) = \theta((x - z_j) / \ell_j)$，在$O$上$\eta_j = \theta_j / \sum_i \theta_i$。由第一部分，在$O$上$1 \le \sum_i \theta_i \le C_n$。若$\frac54 Q_i$和$\frac54 Q_j$相交，则$d_i \le 4 d_j$且$d_j \le 4 d_i$。所以各项的导数在$\frac54 Q_j$上以$C \ell_j^{-|\gamma|}$为界，商也如此。在$Q_j$上，有$\eta_j \ge \frac{1}{C_n}$。
:::

::: proof (@thm:hhs-maximal的证明)
*$3 \Rightarrow 1$.* 设$\mathcal{G} f \in L^1$。对$k \in \mathbb{Z}$，集合$O_k = \{\mathcal{G} f > 2^k\}$是开集，且$|O_k| \le 2^{-k} \lVert \mathcal{G} f \rVert_1 < \infty$。若$O_k$非空，设$Q_{k,j}$是它的立方体，$\eta_{k,j}$是@lem:hhs-whitney给出的函数（见@fig:hhs-levels）。

*平均值。* 设$\eta = \eta_{k,j}$，并设$\zeta$为$1$或某个函数$\eta_{k-1,i}$。则
$$ \Big| \frac{\int f \eta \zeta \, dx}{\int \eta \, dx} \Big| \le C \, 2^k . $$ {#eq:hhs-means}
为看出这一点，取$x_0 \notin O_k$，它到$Q_{k,j}$的距离不超过$12 d$，其中$d$是$Q_{k,j}$的直径，$\ell$是它的边长。这个商等于$f * \varphi_\ell(x_0)$，其中$\varphi(v) = \ell^n \, (\eta \zeta)(x_0 - \ell v) / \int \eta$。这个$\varphi$在某个球外为$0$，球的半径只依赖于$n$。若$\frac54 Q_{k,j}$和$\frac54 Q_{k-1,i}$在$x$处相交，则由$O_k \subseteq O_{k-1}$得
$$ 3 d \le \operatorname{dist}(x, \mathbb{R}^n \setminus O_k) \le \operatorname{dist}(x, \mathbb{R}^n \setminus O_{k-1}) \le 12 \operatorname{diam} Q_{k-1,i} . $$ {#eq:hhs-sizes}
所以$\ell \le 4 \ell(Q_{k-1,i})$，$\zeta$的导数也不超过$C \ell^{-|\gamma|}$。因此$\lVert \varphi \rVert_{(L)} \le C$，商不超过$C \mathcal{G} f(x_0) \le C 2^k$。

*好的部分。* 设$c_{k,j} = \int f \eta_{k,j} / \int \eta_{k,j}$和$b_{k,j} = (f - c_{k,j}) \eta_{k,j}$，于是$\int b_{k,j} = 0$。设
$$ g_k = f - \sum_j b_{k,j} = f \, 1_{\mathbb{R}^n \setminus O_k} + \sum_j c_{k,j} \, \eta_{k,j} . $$ {#eq:hhs-good}
由@eq:hhs-below与@eq:hhs-means得$|g_k| \le C 2^k$几乎处处成立。若$O_k$为空集，则$g_k = f$成立。因此$g_k \to 0$在$k \to -\infty$上一致成立。$O_k$递减且$|O_k| \to 0$对$k \to \infty$成立，故$g_k \to f$几乎处处成立。因而$f = \sum_{k \in \mathbb{Z}} (g_{k+1} - g_k)$几乎处处成立。

*差值的划分。* 我们有$g_{k+1} - g_k = \sum_j b_{k,j} - \sum_i b_{k+1,i}$。一块$b_{k+1,i}$可以与第$k$层的多个立方体相交。由于$\sum_j \eta_{k,j} = 1$在$O_{k+1}$上成立，它是$\sum_j b_{k+1,i} \eta_{k,j}$。这些项不必具有积分$0$，因此我们用一些数来修正它们：
$$ c_{k,j,i} = \frac{\int b_{k+1,i} \, \eta_{k,j} \, dx}{\int \eta_{k+1,i} \, dx} , \qquad \sum_j c_{k,j,i} = \frac{\int b_{k+1,i} \, dx}{\int \eta_{k+1,i} \, dx} = 0 . $$
设
$$ A_{k,j} = b_{k,j} - \sum_i \big( b_{k+1,i} \, \eta_{k,j} - c_{k,j,i} \, \eta_{k+1,i} \big) . $$ {#eq:hhs-pieces}
由于$\sum_j |c_{k,j,i}| \int \eta_{k+1,i} \le \int |b_{k+1,i}|$和$\sum_i \int |b_{k+1,i}| \, dx \le \int_{O_{k+1}} |f| \, dx + C 2^k |O_{k+1}| < \infty$，关于$i$和$j$的双重级数在$L^1$中绝对收敛。因此$\int A_{k,j} = 0$；由$\sum_j c_{k,j,i} = 0$可知，$j$上的求和中校正项相互抵消；并且$\sum_j A_{k,j} = g_{k+1} - g_k$。

*支集与大小。* 若$\frac54 Q_{k,j}$与$\frac54 Q_{k+1,i}$不相交，则$c_{k,j,i}$为$0$。若它们相交，则由@eq:hhs-sizes可知$Q_{k+1,i}$的边长至多为$Q_{k,j}$边长的$4$倍。因此在$12 Q_{k,j}$之外，$A_{k,j} = 0$。在$A_{k,j}$中，所有满足$f$的项在$O_{k+1}$内抵消：
$$ A_{k,j} = f \, 1_{\mathbb{R}^n \setminus O_{k+1}} \, \eta_{k,j} - c_{k,j} \, \eta_{k,j} + \sum_i \big( c_{k+1,i} \, \eta_{k,j} + c_{k,j,i} \big) \, \eta_{k+1,i} . $$
在$O_{k+1}$之外我们有$|f| \le C 2^{k+1}$。由@eq:hhs-means对水平$k + 1$，得$|c_{k+1,i}| \le C 2^k$和$|c_{k,j,i}| \le C 2^k$。所以$|A_{k,j}| \le C 2^k$。

*求和。* 因此$A_{k,j}$是$12 Q_{k,j}$上原子的$C 2^k |Q_{k,j}|$倍。系数之和为
$$ C \sum_{k \in \mathbb{Z}} 2^k \sum_j |Q_{k,j}| = C \sum_{k \in \mathbb{Z}} 2^k |O_k| = C \int \sum_{k \, : \, 2^k < \mathcal{G} f(x)} 2^k \, dx \le 2C \, \lVert \mathcal{G} f \rVert_1 . $$
所以所有$A_{k,j}$的级数在$L^1$中收敛。其和为$f$，且$\lVert f \rVert_{H^1} \le C \lVert \mathcal{G} f \rVert_1$。
:::

::: figure fig:hhs-levels {fig=n13-hhs-levels width=0.95}
平面上的一个函数$f$，以及$f$的极大函数高于$2^k$和高于$2^{k+1}$的集合（$k = -3$）。一组有限的光滑核替代了@eq:hhs-grand中的所有$\varphi_t$。这些正方形是满足$\operatorname{dist}(Q, E) \ge \operatorname{diam} Q$的极大二进正方形，其中$E$是其补集，边长至少为$\frac{1}{16}$。若用证明中的因子$4$，它们会小到无法看见。
:::

::: check chk:hhs-maximal
1. 当$|x| \to \infty$时，$\mathcal{G} f(x)$对于$f = 1_{[0, 1]} - 1_{[1, 2]}$以多快的速度衰减？
2. @lem:hhs-one-kernel的证明在哪里用到了$f \in L^1$？
3. 为何需要@eq:hhs-pieces中的$c_{k,j,i}$这些数？
:::
