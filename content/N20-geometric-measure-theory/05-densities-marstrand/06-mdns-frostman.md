---
title: 能量与弗罗斯特曼引理
---

如果$\mu$集中在$A$上，且小球的质量很小，那么$A$的每个覆盖都需要许多集合。这就是质量分布原理（@thm:haus-mass-distribution）。对于紧集，Frostman引理说明这种方法总是可行。

## 二进立方体上的载重

$\mathbb{R}^n$中边长为$\ell = 2^{-k}$的二进立方体（$k \in \mathbb{Z}$）是区间$[i 2^{-k}, (i + 1) 2^{-k})$（$i \in \mathbb{Z}$）的乘积。任意两个这样的立方体要么不相交，要么一个包含另一个。我们用$\ell(Q)$表示$Q$的边长。数$\ell(Q)^s$是$Q$的容量，即$Q$能承载的最大载重。

::: lemma lem:mdns-greedy (满载)
设$0 < s \le n$，设$Q_0$是一个二进立方体，设$I_1, I_2, \dots$是$Q_0$中有限个或可数多个互不相交的二进立方体（至少一个）。那么存在数$t_i \ge 0$，使得测度$\mu(B) = \sum_i t_i \, |B \cap I_i|$满足

1. $\mu(Q) \le \ell(Q)^s$对每个二进立方体$Q \subset Q_0$成立；
2. $\mu(Q_0) = \sum_j \ell(Q_j)^s$成立，其中$Q_j \subset Q_0$是可数多个互不相交的二进立方体，且它们的并包含所有$I_i$。

所以$\mu(Q_0) \ge \dfrac{2^s}{\omega_s n^{s/2}} \, \mathcal{H}^s_\infty \Big( \bigcup_i I_i \Big)$。
:::

::: proof
依次选取这些数。设$\mu_i(B) = \sum_{j \le i} t_j |B \cap I_j|$，并设$t_i$是满足$t \ge 0$的最大数
$$ \mu_{i-1}(Q) + t \, |I_i| \le \ell(Q)^s \qquad \text{for all dyadic } Q \text{ with } I_i \subset Q \subset Q_0 . $$
这些都是有限个条件，而$t = 0$满足它们，因为此前的载重是允许的。因此$t_i$存在，并且在某个条件中取等号。这个立方体$Q$是*满的*，即$\mu_i(Q) = \ell(Q)^s$。

*第一部分.* 设 $Q \subset Q_0$ 为一个二进制立方体。如果 $Q$ 包含某些 $I_i$，或者与它们全部不相交，则由构造可知对所有 $i$ 都有 $\mu_i(Q) \le \ell(Q)^s$，且 $\mu(Q)$ 为极限。否则 $Q$ 是某个 $I_i$ 的真子部分。然后，因为 $s \le n$，
$$ \mu(Q) = \mu(I_i) \, \frac{\ell(Q)^n}{\ell(I_i)^n} \le \ell(I_i)^s \Big( \frac{\ell(Q)}{\ell(I_i)} \Big)^s = \ell(Q)^s . $$

*第二部分.* 每个$I_i$都包含在一个满立方体中，并且包含在一个极大的满立方体中，因为它们都在$Q_0$内。极大的满立方体$Q_j$互不相交，且包含所有$I_i$。因此$\mu(Q_0) = \sum_j \mu(Q_j) = \sum_j \ell(Q_j)^s$成立。$Q_j$的直径是$\sqrt{n} \, \ell(Q_j)$。所以这个并的容量至多为$\frac{\omega_s}{2^s} n^{s/2} \sum_j \ell(Q_j)^s$。
:::

由第1部分可知，任何载重都不会超过一个覆盖的代价，而这里两者相等。@fig:mdns-frostman展示了平面中$s = 1$的一个例子。按另一种顺序处理会改变某个正方形的载重，但不会改变总和。

::: figure fig:mdns-frostman {fig=n20-mdns-frostman width=0.95}
(a) 一组边长为$\frac18$的正方形，在每个正方形上标出以$\frac18$为单位的载重（$s = 1$）。粗线表示极大的满正方形。(b) 每一层的正方形及其载重和容量。总载重$\frac78$是极大满正方形的边长之和$\frac12 + \frac14 + \frac18$。
:::

## Frostman引理

::: theorem thm:mdns-frostman (Frostman引理)
设$A \subset \mathbb{R}^n$是紧集，且设$s > 0$。下列条件等价。

1. $\mathcal{H}^s(A) > 0$.
2. $\mathcal{H}^s_\infty(A) > 0$.
3. 存在一个$\mathbb{R}^n$上的Radon测度$\mu$，满足$\mu(\mathbb{R}^n \setminus A) = 0$、$\mu(A) > 0$以及
$$ \mu(\overline{B}(x, r)) \le r^s \qquad \text{for all } x \in \mathbb{R}^n \text{ and } r > 0 . $$ {#eq:mdns-frostman}

如果这些条件成立，可以选择这样的测度，使$\mu(A) \ge \dfrac{\mathcal{H}^s_\infty(A)}{2^{n+s} \, n^{s/2} \, \omega_s}$成立。
:::

从第2条到第3条的一步是**Frostman引理**。

::: proof
*从1到2.* 假设$\mathcal{H}^s_\infty(A) = 0$。对每个$\varepsilon > 0$，存在$A$的一个覆盖，其各集合满足$\frac{\omega_s}{2^s} \sum_j (\operatorname{diam} U_j)^s < \varepsilon$。每个直径都小于$2 (\varepsilon/\omega_s)^{1/s}$。所以对每个$\delta > 0$都有$\mathcal{H}^s_\delta(A) = 0$，从而$\mathcal{H}^s(A) = 0$。

*从3到1.* 设$U$是包含点$x$的闭有界集，并设$d = \operatorname{diam} U$。当$d > 0$时，有$\mu(U) \le \mu(\overline{B}(x, d)) \le d^s$。当$d = 0$时，令$r \to 0$在@eq:mdns-frostman中，于是$\mu(U) = 0$。现在用N20的常数对@thm:haus-mass-distribution应用此估计，得到$\mathcal{H}^s(A) \ge \omega_s 2^{-s} \mu(A) > 0$。

*从2到3.* 如果$s > n$，那么$\mathcal{H}^s(A) = 0$，无须证明。设$s \le n$。经过平移，可设$A \subset Q_0 = [0, L)^n$，其中$L$是$2$的幂。对于满足$2^{-k} \le L$的$k$，设$I_1, I_2, \dots$为边长为$2^{-k}$且与$A$相交的二进立方体。它们只有有限个，并且覆盖$A$。设$\mu_k$为@lem:mdns-greedy上的测度。那么
$$ \frac{2^s}{\omega_s n^{s/2}} \, \mathcal{H}^s_\infty(A) \le \mu_k(\mathbb{R}^n) \le L^s . $$ {#eq:mdns-frostman-mass}

我们估计球$\overline{B}(x, r)$的质量。设$\ell$是$2$的幂，且满足$2r < \ell \le 4r$。在每个坐标方向上，球的宽度为$2r < \ell$，所以它最多与$2$个长度为$\ell$的区间相交。因此它最多与$2^n$个边长为$\ell$的二进立方体相交。如果$\ell \le L$，每个这样的立方体至多含有质量$\ell^s \le (4r)^s$。如果$\ell > L$，总质量至多为$L^s \le (4r)^s$。两种情形下都有$\mu_k(\overline{B}(x, r)) \le 2^n (4r)^s$。

由@thm:hcov-weak-compactness可知，一个子列弱*收敛于Radon测度$\mu'$。所有$\mu_k$都位于有界集$Q_0$中。因此它们的总质量收敛于$\mu'$的总质量，这可通过取一个在$\overline{Q_0}$上等于$1$的函数看出。测度$\mu_k$集中在与$A$的距离至多为$\sqrt{n} \, 2^{-k}$的点集上。与$A$保持正距离的有界开集，其测度当$k$充分大时为$0$，由@prop:hcov-weak-limits可知对$\mu'$也成立。所以$\mu'(\mathbb{R}^n \setminus A) = 0$。同一命题对所有$r'$给出$\mu'(B(x, r')) \le 2^n (4r')^s$，而$r' \to r$从上方给出闭球的上界。

测度$\mu = 2^{-n-2s} \mu'$满足@eq:mdns-frostman，且@eq:mdns-frostman-mass中的下界成为$\mu(A)$的界。
:::

## 能量

::: definition def:mdns-energy (能量)
设$\mu$是$\mathbb{R}^n$上的Radon测度，满足$\mu(\mathbb{R}^n) < \infty$，并设$s > 0$。测度$\mu$的$s$-**能量**为
$$ I_s(\mu) = \int \int \frac{d\mu(x) \, d\mu(y)}{|x - y|^s} \in [0, \infty] , $$ {#eq:mdns-energy}
其中当$x = y$时，规定$|x - y|^{-s} = \infty$。
:::

若$\mu$有一个点$x$，满足$\mu(\{x\}) > 0$，则$I_s(\mu) = \infty$。

::: example ex:mdns-segment-energy (一段的能量)
设$\mu$为$[0, 1]$上的勒贝格测度。设$0 < s < 1$。
$$ I_s(\mu) = 2 \int_0^1 \int_0^x (x - y)^{-s} \, dy \, dx = 2 \int_0^1 \frac{x^{1-s}}{1 - s} \, dx = \frac{2}{(1 - s)(2 - s)} . $$
对于$s \ge 1$，内层积分对每一个$x > 0$都是$\infty$，所以$I_s(\mu) = \infty$。
:::

::: lemma lem:mdns-energy (能量、球与覆盖)
设$\mu$是定义在$\mathbb{R}^n$上的Radon测度，满足$0 < M = \mu(\mathbb{R}^n) < \infty$，并设$s > 0$。

1. 若对所有$x$和$r > 0$，都有$\mu(\overline{B}(x, r)) \le b \, r^t$，其中常数为$b$和$t > s$，则$I_s(\mu) \le M^2 + \frac{b s}{t - s} M$。
2. 若$I_s(\mu) < \infty$和$\mu(\mathbb{R}^n \setminus A) = 0$对一个博雷尔集$A$成立，则
$$ \mathcal{H}^s_\infty(A) \ge \frac{\omega_s}{2^s} \cdot \frac{M^2}{4 \, I_s(\mu)} . $$ {#eq:mdns-energy-content}
:::

::: proof
*第一部分.* 对固定的 $x$，分层公式（@prop:fub-layer-cake）给出
$$ \int \frac{d\mu(y)}{|x - y|^s} = \int_0^\infty \mu \{ y : |x - y|^{-s} > u \} \, du \le M + \int_1^\infty b \, u^{-t/s} \, du = M + \frac{b s}{t - s} , $$
这里我们对$u \le 1$用了总质量，对$u > 1$用了半径为$u^{-1/s}$的球。对$x$积分。

*第二部分.* 设$E = I_s(\mu)$和$p(x) = \int |x - y|^{-s} \, d\mu(y)$。集合$G = \{ x \in A : p(x) \le 2E/M \}$的质量至少为$M/2$。否则，在质量大于$M/2$的集合上有$p > 2E/M$，能量将超过$E$。设$A \subset \bigcup_j U_j$。我们可以取$U_j$为闭集，因为闭包有相同的直径。对每个满足$U_j \cap G \ne \emptyset$的$j$，在该集合中选取$x_j$，并令$d_j = \operatorname{diam} U_j$。若$d_j > 0$，则
$$ \frac{\mu(U_j)}{d_j^s} \le \int_{U_j} \frac{d\mu(y)}{|x_j - y|^s} \le \frac{2E}{M} . $$
若$d_j = 0$，则$\mu(U_j) = 0$，因为有限能量排除了点质量。把这些界相加：$\frac M2 \le \mu(G) \le \frac{2E}{M} \sum_j d_j^s$。因此对每个覆盖都有$\sum_j d_j^s \ge \frac{M^2}{4E}$。
:::

::: corollary cor:mdns-energy-dimension (以能量为基准的维度)
设$A \subset \mathbb{R}^n$为紧集。则$\dim_H A$是使下述条件成立的数$s > 0$的上确界：存在Radon测度$\mu$，满足$0 < \mu(A) < \infty$、$\mu(\mathbb{R}^n \setminus A) = 0$和$I_s(\mu) < \infty$。若不存在这样的$s$，则上确界为$0$。
:::

::: proof
若对这样的测度有$I_s(\mu) < \infty$，则由@lem:mdns-energy得$\mathcal{H}^s(A) \ge \mathcal{H}^s_\infty(A) > 0$，因此$\dim_H A \ge s$。反之，设$0 < s < \dim_H A$，并选取$t$满足$s < t < \dim_H A$。则$\mathcal{H}^t(A) > 0$，且@thm:mdns-frostman给出$A$上的非零测度，满足$\mu(\overline{B}(x, r)) \le r^t$。由@lem:mdns-energy的第一部分可知，它的$s$-能量有限。
:::

对于$s = \dim_H A$本身，只有当$\mathcal{H}^s(A) = \infty$（@exr:mdns-infinite-measure）时才可能具有有限的$s$-能量。

::: check chk:mdns-frostman
1. 对于哪些 $s$，康托集的自然测度满足一个界 $\nu(\overline{B}(x, r)) \le b \, r^s$？
2. 在@thm:mdns-frostman的证明中，测度$\mu_k$并不定义在$A$上。为何其极限却存在？
3. 计算$[0, L]$上勒贝格测度的$I_{1/2}$。
:::
