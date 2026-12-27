---
title: 函数的谱测度
---

$\mathbb{T}$上的测度$\sigma$，其傅里叶系数为$\hat\sigma(n) = \int e^{2\pi i n x} \, d\sigma(x)$，其中$n \in \mathbb{Z}$。什么样的数列是某个测度的系数？只有一个条件。对复数$c_0, \dots, c_{N-1}$
$$ \sum_{j,k=0}^{N-1} c_j \overline{c_k} \, \hat\sigma(j - k) = \int_{\mathbb{T}} \Big\lvert \sum_{j=0}^{N-1} c_j e_j \Big\rvert^2 d\sigma \ge 0 . $$ {#eq:kpm-square}
称复数列表$(a(n))_{n \in \mathbb{Z}}$为*正定的*，如果对每个$N$和所有$c_0, \dots, c_{N-1}$，$\sum_{j,k<N} c_j \overline{c_k} \, a(j - k)$都是实数，且至少等于$0$。这个条件是充分的。

::: theorem thm:kpm-herglotz (赫尔格洛茨)
设$(a(n))_{n \in \mathbb{Z}}$正定。则在$\mathbb{T}$上恰有一个测度$\sigma$，对一切$n \in \mathbb{Z}$都有$\hat\sigma(n) = a(n)$。它的总质量是$a(0)$。
:::

::: proof
*密度。* 取$N \ge 1$，在条件中令$c_j = e^{-2\pi i j x}$，再除以$N$。满足$j - k = n$的数对$(j, k)$共有$N - \lvert n \rvert$个，所以
$$ g_N(x) = \sum_{\lvert n \rvert < N} \Big( 1 - \frac{\lvert n \rvert}{N} \Big) a(n) e^{-2\pi i n x} \ge 0 . $$ {#eq:kpm-fejer}
测度$g_N m$的系数为$( 1 - \frac{\lvert n \rvert}{N} ) a(n)$，其中$\lvert n \rvert < N$，所以它的质量是$a(0)$。

*极限。* 设对$\varphi \in C(\mathbb{T})$有$L_N(\varphi) = \int \varphi g_N \, dm$。则$\lvert L_N(\varphi) \rvert \le a(0) \lVert \varphi \rVert_\infty$，所以函数值泛函$L_N$在$C(\mathbb{T})$的对偶空间中有界。这个空间可分（@cor:sw-separable）。由@prop:wtop-sequential，存在$N_1 < N_2 < \cdots$和泛函$L$，对每个$\varphi$都有$L_{N_i}(\varphi) \to L(\varphi)$。若$\varphi \ge 0$，则$L(\varphi) \ge 0$。由@thm:rmk-riesz，存在测度$\sigma$，使$L(\varphi) = \int \varphi \, d\sigma$成立。取$\varphi = e_n$，得到$\hat\sigma(n) = a(n)$。

*唯一性*。具有相同系数的两个测度对每个三角多项式给出相同的积分。这些多项式在 $C(\mathbb{T})$（@cor:sw-trigonometric）中是等度稠密的，因此由 @thm:rmk-riesz 中的唯一性可知这两个测度相等。
:::

## 函数的测度

设$U$是希尔伯特空间$H$上的线性等距算子，例如系统的算子，不论它是否可逆。对$f \in H$和$n \ge 0$，令$a(n) = \langle U^n f, f \rangle$和$a(-n) = \overline{a(n)}$。由于$U$保持内积，对所有$j, k \ge 0$都有$\langle U^j f, U^k f \rangle = a(j - k)$。所以
$$ \sum_{j,k<N} c_j \overline{c_k} \, a(j - k) = \Big\lVert \sum_{j<N} c_j U^j f \Big\rVert^2 \ge 0 , $$ {#eq:kpm-positive}
且该数列是正定的。如果$U$是酉算子，那么$\langle U^n f, f \rangle = a(n)$对负的$n$也成立。

::: definition def:kpm-spectral-measure (函数的谱测度)
函数$f \in L^2(\mu)$的**谱测度**是$\mathbb{T}$上的测度$\sigma_f$，满足对一切$n \ge 0$都有$\hat\sigma_f(n) = \langle U^n f, f \rangle$。对希尔伯特空间中的向量$f$和等距算子$U$，用同样的方式定义$\sigma_f$。
:::

$\sigma_f$的总质量是$\lVert f \rVert^2$（@exr:kpm-mass）。如果$Uf = e^{2\pi i a}f$，那么$\sigma_f = \lVert f \rVert^2 \delta_a$。

::: example ex:kpm-first-measures (四个系统)
1. 设$T$为绕$\alpha$和$f = \sum_k c_k e_k$的旋转。则$\langle U^n f, f \rangle = \sum_k \lvert c_k \rvert^2 e^{2\pi i n k\alpha}$，且$\sigma_f = \sum_k \lvert c_k \rvert^2 \delta_{k\alpha}$。对于$\alpha = \frac14$，仅有四个点出现。点$\frac j4$的质量为$\sum_{k \equiv j \bmod 4} \lvert c_k \rvert^2$。
2. 设$T$为二倍映射，$f = e_k$与$k \ne 0$。则$U^n f = e_{2^n k}$与$f$在$n \ge 1$上正交，因此$\sigma_f = m$。
3. 设$T$为伯努利移位，$f(x) = u(x_0)$与$\int f \, d\mu = 0$。对于$n \ge 1$，函数$U^n f$和$f$相互独立，因此$\sigma_f = \lVert f \rVert^2 m$。
4. 设$T$为猫映射，其矩阵为$A$和$f = e_k$，且$k \ne 0$。由@thm:wmx-toral$(A^{\mathsf T})^n k \ne k$对$n \ge 1$的证明可知，因此再次得到$\sigma_f = m$。
:::

::: example ex:kpm-markov (马尔可夫移位)
取矩阵的第$(0.9, 0.1)$、$(0.5, 0.5)$、$\pi = (\frac56, \frac16)$行，来自@ex:mps-markov。令$f = 1_{[1]} - \frac16$。在@ex:wmx-markov中我们得到$P^n = \Pi + 0.4^n(1 - \Pi)$，因此$\hat\sigma_f(n) = \pi_1 (P^n)_{11} - \pi_1^2 = \frac{5}{36} \, 0.4^{\lvert n \rvert}$。这些数的和是有限的，所以$\sigma_f$具有连续密度。
$$ \sum_{n \in \mathbb{Z}} \tfrac{5}{36} \, 0.4^{\lvert n \rvert} e^{-2\pi i n x} = \tfrac{5}{36} \cdot \frac{0.84}{1.16 - 0.8 \cos 2\pi x} . $$ {#eq:kpm-markov-density}
这是两个几何级数之和。密度在$x = \frac12$处为$0.0595$，在$x = 0$处为$0.3241$，两者之间为其取值范围（@fig:kpm-spectral-measure）。低频权重更大，因为移位倾向于停留在当前状态。在权重为$(\frac56, \frac16)$的伯努利移位上，同一函数的密度恒为$\frac{5}{36}$。
:::

::: figure fig:kpm-spectral-measure {fig=n16-kpm-spectral-measure width=0.95}
在马尔可夫移位上的函数$1_{[1]} - \frac16$。左图：系数$\frac{5}{36} \, 0.4^n$。右图：其谱测度的密度。虚线为密度的均值$\frac{5}{36}$。
:::

::: check chk:kpm-herglotz
1. 哪个测度对所有$n$的系数为$a(n) = 1$？
2. 为何不存在具有$\hat\sigma(0) = 1$和$\hat\sigma(1) = 2$的测度？
3. 求二倍映射在$f = e_1 + e_2$处的$\sigma_f$。
:::
