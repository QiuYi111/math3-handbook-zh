---
title: 重排
---

对一个集合进行对称化会将其变为一个球体。对于一个函数，我们对其每一个超水平集都进行这种操作。得到一个具有相同值分布的新函数，其图像是一个圆润的山丘。函数$|\nabla u|^p$的积分不会变大，这证明了关于鼓的旧结论。

::: definition def:isop-rearrangement (对称递减重排)
设$u \colon \mathbb{R}^n \to \mathbb{R}$可测，且对所有$t > 0$有$|\{|u| > t\}| < \infty$。$u$的**对称递减重排**是
$$ u^*(x) = \sup \big\{ t > 0 : |\{|u| > t\}| > \omega_n |x|^n \big\} , $$ {#eq:isop-rearrangement}
空集的上确界是 $0$。值 $u^*(0) = \infty$是可能的。
:::

对于$t \ge 0$，设$\mu(t) = |\{|u| > t\}|$，设$r(t)$为半径，具有$\omega_n r(t)^n = \mu(t)$。若$\mu(0) = \infty$，则$r(0) = \infty$且$B(0, \infty) = \mathbb{R}^n$。函数$\mu$从右端单调递减且连续。因此$u^*(x) > t$成立当且仅当$\mu(t) > \omega_n |x|^n$。换句话说
$$ \{u^* > t\} = B(0, r(t)) \quad \text{for } t \ge 0 , \qquad |\{u^* > t\}| = |\{|u| > t\}| . $$ {#eq:isop-balls}
由分层公式$\int u^{*p} = \int |u|^p$对于$1 \le p < \infty$，我们有$\lVert u^* - w^* \rVert_p \le \lVert u - w \rVert_p$，由@exr:isop-lp得之。@fig:isop-rearrangement给出了一个例子。

::: figure fig:isop-rearrangement {fig=n20-isop-rearrangement width=0.95}
具有两个峰的函数及其重排。 (a) $u$的三个超水平集。 (b) $u^*$的超水平集是面积相同的圆盘。 (c) 沿水平轴的轮廓图。
:::

## 波利亚-西格尔不等式

::: theorem thm:isop-polya-szego (波利亚与西格尔)

1. 如果$u \in BV(\mathbb{R}^n)$，那么$u^* \in BV(\mathbb{R}^n)$和$|Du^*|(\mathbb{R}^n) \le |Du|(\mathbb{R}^n)$。
2. 设 $1 < p < \infty$。若 $u \in W^{1,p}(\mathbb{R}^n)$，则 $u^* \in W^{1,p}(\mathbb{R}^n)$ 和
$$ \int_{\mathbb{R}^n} |\nabla u^*|^p \, dx \le \int_{\mathbb{R}^n} |\nabla u|^p \, dx . $$ {#eq:isop-polya-szego}
:::

这是**Pólya-Szegő不等式**。第一部分由每层集合的不等式得出。由@thm:isop-inequality$P(\{u^* > t\}) \le P(\{|u| > t\})$对所有$t > 0$成立。在$t$上积分，并使用@thm:fper-coarea和@eq:isop-absolute-value。

第二部分我们首先研究利普希茨函数。

::: lemma lem:isop-lipschitz (利普希茨常数)
设$u$在常数$L$下满足利普希茨条件，并具有紧支集。则$u^*$在常数$L$下满足利普希茨条件，且在以$0$为中心、体积为$|\{u \ne 0\}|$的球域之外为$0$。
:::

::: proof
设 $0 \le t < s < \max |u|$。距离 $\{|u| > s\}$ 小于 $\frac{s - t}{L}$ 的点在 $\{|u| > t\}$ 内。因此由 @thm:isop-brunn-minkowski
$$ r(t) \ge r(s) + \frac{s - t}{L} . $$ {#eq:isop-radii}
设 $u^*(x) > s > t > u^*(y)$ 或 $u^*(x) > s > t = 0 = u^*(y)$。则 $|x| < r(s)$ 和 $|y| \ge r(t)$，所以 $|x - y| \ge \frac{s - t}{L}$。设 $s \to u^*(x)$ 和 $t \to u^*(y)$。最后的结论是 @eq:isop-balls 对于 $t = 0$。
:::

::: proof {of=thm:isop-polya-szego}
*步骤1：具有紧支撑的利普希茨函数。* 我们可以取 $u \ge 0$，因为 $|\nabla |u|| = |\nabla u|$几乎处处成立。令 $m = \max u > 0$。对于 $0 < t < m$，令
$$ \Phi(t) = \int_{\{u = t\}} |\nabla u|^{p-1} \, d\mathcal{H}^{n-1} , \qquad G(t) = \int_{\{u = t\}} |\nabla u|^{-1} \, d\mathcal{H}^{n-1} . $$
由@prop:arco-level-sets，对几乎所有$t$，在$\{u = t\}$的$\mathcal{H}^{n-1}$-几乎每一点处梯度存在且不为$0$。由余面积公式（@cor:arco-coarea-change）
$$ \int |\nabla u|^p \, dx = \int_0^m \Phi(t) \, dt , \qquad \int_t^s G(\tau) \, d\tau = |\{ t < u \le s, \ \nabla u \ne 0 \}| \le \mu(t) - \mu(s) . $$ {#eq:isop-two-integrals}
所以 $G(t) \le -\mu'(t)$ 几乎对每一个 $t$ 成立。我们用水平集与周长进行比较。对于 $0 < a < b < m$，使用 @eq:fper-coarea-borel 与开集 $\{a < u < b\}$。对于 $a < t < b$，测度 $|D1_{\{u > t\}}|$ 存在于 $\{u = t\}$ 上，而对于 $t < a$ 和 $t > b$，它不与开集相交。对于 @eq:arco-level-sets 我们得到
$$ \int_a^b P(\{u > t\}) \, dt = \int_{\{a < u < b\}} |\nabla u| \, dx = \int_a^b \mathcal{H}^{n-1}(\{u = t\}) \, dt . $$ {#eq:isop-level-perimeter}
所以 $P(\{u > t\}) = \mathcal{H}^{n-1}(\{u = t\})$ 对几乎每一个 $t$ 成立。在 $\{u = t\}$ 上的霍尔德不等式给出
$$ P(\{u > t\}) \le \Phi(t)^{1/p} \, G(t)^{(p-1)/p} \le \Phi(t)^{1/p} \, |\mu'(t)|^{(p-1)/p} . $$ {#eq:isop-holder-level}
设$\sigma(t) = n \omega_n r(t)^{n-1}$为$B(0, r(t))$的周长。它在$t < m$时为正，且不超过$P(\{u > t\})$。因此$\mu'(t) < 0$和
$$ \Phi(t) \ge \sigma(t)^p \, |\mu'(t)|^{1-p} \qquad \text{for almost every } t \in (0, m) . $$ {#eq:isop-level-bound}

*第二步：对于$u^*$这是一个等式。* 由@lem:isop-lipschitz$u^*(x) = \psi(|x|)$可知，存在一个 Lipschitz 函数$\psi$且该函数递减。集合$\{u^* \ge t\}$是球体$B(0, r(s))$与$s < t$的交集。因此，在$t$处，只要$r$连续，即除了可数多个点之外，$\{u^* = t\}$就是半径为$r(t)$的球面。我们将步骤1中的结论应用于$u^*$。对于几乎每一个$t$，函数$u^*$在该球面上的点处可导，且$|\nabla u^*| = |\psi'(r(t))| = c(t) > 0$成立。单调函数$r$在几乎每一个$t$处可导。函数$\psi(r(t)) = t$的导数是$c(t) |r'(t)| = 1$。现在$\mu = \omega_n r^n$给出$|\mu'(t)| = \sigma(t) |r'(t)| = \frac{\sigma(t)}{c(t)}$。因此
$$ \int |\nabla u^*|^p \, dx = \int_0^m c(t)^{p-1} \sigma(t) \, dt = \int_0^m \sigma(t)^p \, |\mu'(t)|^{1-p} \, dt \le \int_0^m \Phi(t) \, dt = \int |\nabla u|^p \, dx . $$

*步骤3：任意 $u \in W^{1,p}(\mathbb{R}^n)$.* 取 $u_j \in C_c^\infty(\mathbb{R}^n)$ 与 $u_j \to u$ 在 $W^{1,p}(\mathbb{R}^n)$ 中（@prop:esb-local-approximation）。然后在 $L^p$ 中由 @exr:isop-lp 消去 $u_j^* \to u^*$。由步骤2可知序列 $u_j^*$ 在 $W^{1,p}(\mathbb{R}^n)$ 中有界。该空间是反射的，因此存在一个子列在其中弱收敛，且极限为 $u^*$。梯度范数是弱下半连续的（@cor:wtop-lower-semicontinuous）。所以
$$ \lVert \nabla u^* \rVert_p \le \liminf_{j \to \infty} \lVert \nabla u_j^* \rVert_p \le \lim_{j \to \infty} \lVert \nabla u_j \rVert_p = \lVert \nabla u \rVert_p . $$
:::

$p = 1$的不等式只需集合即可。对于$p > 1$，函数$\mu'$参与其中。$u$的平坦部分使$\mu$跳跃。这无妨，因为不等式$G \le -\mu'$方向正确。

## 最好的鼓

设$U \subset \mathbb{R}^n$有界、开且非空。$-\Delta$在零边界条件下的第一个特征值由@eq:eei-minmax给出。
$$ \lambda_1(U) = \min \Big\{ \frac{\int_U |\nabla u|^2}{\int_U u^2} : u \in H_0^1(U), \ u \ne 0 \Big\} . $$ {#eq:isop-rayleigh}
对于$n = 2$，它是形状为$U$的膜的最低频率的平方，单位适当。N11指出圆盘是最好的，见@eq:eei-faber-krahn。现在我们可以证明它。

::: theorem thm:isop-faber-krahn (法伯与克兰)
设$U \subset \mathbb{R}^n$有界、开且非空，设$B$为以$|B| = |U|$为中心的球。则$\lambda_1(U) \ge \lambda_1(B)$。
:::

::: proof
设$B$的中心为$0$，且设$u \in C_c^\infty(U)$具有$u \ne 0$。$u$的支撑是紧致的，因此$|\{u \ne 0\}| < |U|$。由@lem:isop-lipschitz可知，$u^*$是利普希茨连续的，并且在$0$周围一个更小的球外满足$0$。因此$u^* \in H_0^1(B)$由@prop:esb-local-approximation得出。对于$p = 2$，有@thm:isop-polya-szego。
$$ \lambda_1(B) \le \frac{\int |\nabla u^*|^2}{\int u^{*2}} \le \frac{\int |\nabla u|^2}{\int u^2} . $$
依定义，$C_c^\infty(U)$在$H_0^1(U)$中是稠密的。因此，该不等式对所有$u \in H_0^1(U)$成立，且满足$u \ne 0$。
:::

::: example ex:isop-eigenvalues (三个面积为$1$的膜)
- 单位正方形的特征函数是$\sin \pi x \sin \pi y$和$\lambda_1 = 2 \pi^2 = 19.74$。
- 面积为$1$的圆盘具有$\lambda_1 = \pi j_{0,1}^2 = 18.17$，其中$j_{0,1} = 2.4048$是贝塞尔函数$J_0$的第一个零点。
- 设$T$为面积为$1$的等边三角形，其高为$H$，故有$H^2 = \sqrt3$。设$d_1, d_2, d_3$为点到三边的距离，它们的和为$H$。函数$u = \sin \frac{2\pi d_1}{H} + \sin \frac{2\pi d_2}{H} + \sin \frac{2\pi d_3}{H}$满足$-\Delta u = \frac{4\pi^2}{H^2} u$。对于角度$\alpha_i$，若其和为$\pi$，则有$\sum \sin 2\alpha_i = 4 \prod \sin \alpha_i$。因此得$u = 4 \prod_i \sin \frac{\pi d_i}{H}$，它在$T$和$0$上于$\partial T$为正。

一个正特征函数属于$\lambda_1$。设$\varphi$是$\lambda_1$的特征函数。则$|\varphi|$也给出了@eq:isop-rayleigh中的最小值，因此它是$\lambda_1$的特征函数。不同特征值的特征函数正交，且$\int u |\varphi| > 0$成立。所以三角形具有$\lambda_1 = \frac{4\pi^2}{\sqrt3} = 22.79$。顺序$18.17 < 19.74 < 22.79$与@thm:isop-faber-krahn一致。
:::

::: check chk:isop-rearrangement
1. 设 $u = 1_A + 1_B$，并给出 $A \subset B$ 和 $|B| < \infty$。描述 $u^*$。
2. 设$u$为一个锥体函数，移至中心$a$。在证明的第一步中，哪些不等式是等式？
3. @thm:isop-faber-krahn对平面内面积为$4$的集合$U$说了什么？
:::
