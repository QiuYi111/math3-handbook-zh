---
title: 具有特征函数基的系统
---

对于无理旋转，波函数构成一个特征函数基。现在我们来找出所有具有这样一组基的遍历系统。

::: definition def:kpm-discrete (离散谱)
若一个系统的特征函数张成的线性空间在$L^2(\mu)$中稠密，则称它具有**离散谱**。
:::

不同特征值的特征函数正交，所以$L^2(\mu)$这时有由特征函数构成的标准正交基。设系统是遍历的。由@prop:wmx-eigenvalue-group，特征值构成群$\Lambda$，每个特征子空间的维数为$1$，且每个特征函数的模长为常数。若$L^2(\mu)$是可分的，则$\Lambda$是可数的。

::: theorem thm:kpm-halmos-von-neumann (哈洛姆与冯·诺依曼)
设标准空间上的两个遍历系统具有离散谱。它们模零集同构，当且仅当它们有相同的特征值。每个这样的系统都模零集同构于紧阿贝尔度量群上的一个旋转$R_a$，并配以该群的Haar测度。
:::

这里并不假定系统可逆，但定理说明它们确实可逆。证明从$\Lambda$出发构造群。首先选取特征函数，使它们的乘积与特征值的乘积一致。

::: lemma lem:kpm-choice (相乘的特征函数)
设系统是遍历的，其特征值构成可数群$\Lambda$。对$\lambda \in \Lambda$有特征函数$g_\lambda$，它们取值模为$1$，且满足
$$ g_\lambda \circ T = \lambda g_\lambda , \qquad g_\lambda g_\kappa = g_{\lambda\kappa} \qquad \text{almost everywhere, for all } \lambda, \kappa \in \Lambda . $$ {#eq:kpm-choice}
:::

::: proof
为每个$\lambda$选取一个特征函数$f_\lambda$。在零测集上作修改并除以一个常数后，可以假设$\lvert f_\lambda \rvert = 1$处处成立。函数$f_\lambda f_\kappa$是$\lambda\kappa$的特征函数。这个特征值是单的，所以几乎处处有$f_\lambda f_\kappa = c(\lambda, \kappa) f_{\lambda\kappa}$，其中$c(\lambda, \kappa)$是一个常数。这样的对只有可数多个，所以存在点$x_0$同时满足所有这些等式。令$g_\lambda = f_\lambda / f_\lambda(x_0)$。把等式除以它在$x_0$处的值，就得到几乎处处成立的$g_\lambda g_\kappa = g_{\lambda\kappa}$。
:::

*群。* 设$\mathbb{S}^1 = \{ z \in \mathbb{C} : \lvert z \rvert = 1 \}$，并设$G_\Lambda$为所有同态$y : \Lambda \to \mathbb{S}^1$的集合。它是乘法为$(yz)(\lambda) = y(\lambda)z(\lambda)$的群。方程$y(\lambda\kappa) = y(\lambda)y(\kappa)$在可数多个圆的乘积$(\mathbb{S}^1)^\Lambda$中定义了一个闭子集，它是紧的（@thm:tych-tychonoff）且可度量的（@thm:metz-countable-product）。所以$G_\Lambda$是紧阿贝尔度量群。包含映射$\lambda \mapsto \lambda$是它的一个元素，我们称它为$a$。

::: lemma lem:kpm-map (映射到群)
在@lem:kpm-choice的情形下，映射$\theta(x) = (g_\lambda(x))_{\lambda \in \Lambda}$是到$G_\Lambda$上旋转$R_a$的因子映射，带有Haar测度$\nu$。旋转$R_a$是唯一遍历的。
:::

::: proof
设$X'$为所有满足以下条件的点$x$的集合：在$T^nx$处，对所有$n \ge 0$、所有$\lambda$和所有$\kappa$，方程@eq:kpm-choice都成立。该集合的测度为$1$，且$TX' \subseteq X'$。对$x \in X'$，列表$\theta(x)$是同态映射，且$\theta(Tx) = (\lambda g_\lambda(x))_\lambda = a \, \theta(x)$。映射$\theta$是可测的，因为它的各坐标都可测。令$\nu = \theta_*\mu$。则$\theta$是从$T$到$R_a$的因子映射，其测度为$\nu$。

对于$\lambda \in \Lambda$，设$\chi_\lambda(y) = y(\lambda)$，是定义在$G_\Lambda$上的连续函数。设$E$为这些函数的线性张成。它包含$\chi_1 = 1$，且在乘积和共轭下封闭，因为$\chi_\lambda \chi_\kappa = \chi_{\lambda\kappa}$和$\overline{\chi_\lambda} = \chi_{\lambda^{-1}}$。它能分离$G_\Lambda$中的点。由@thm:sw-complex可知，$E$在$C(G_\Lambda)$中稠密。

对$\lambda \ne 1$，有$\int \chi_\lambda \, d\nu = \int g_\lambda \, d\mu = 0$，因为$g_\lambda$与常数正交。对$b \in G_\Lambda$，同样有$\int \chi_\lambda(by) \, d\nu(y) = b(\lambda) \int \chi_\lambda \, d\nu = 0$。因此，平移$b$不改变$E$中函数的积分；再由稠密性和@thm:rmk-riesz可知，它保持$\nu$。旋转$R_a$是$\nu$的遍历因子，因为它是遍历系统的因子。因此@thm:uqe-group-rotation适用：$R_a$是唯一遍历的，且$\nu$是哈尔测度。
:::

::: proof (的 @thm:kpm-halmos-von-neumann)
空间$L^2(\mu)$是可分的，因此$\Lambda$是可数的，且$\theta$存在。

*一一对应。* 映射$F \mapsto F \circ \theta$是从$L^2(\nu)$到$L^2(\mu)$的等距映射。它的像集是闭集，并且包含每个$g_\lambda = \chi_\lambda \circ \theta$，因此它是$L^2(\mu)$。设$B_1, B_2, \dots$是分离$X$中各点的博雷尔集。对每个$n$，存在$G_\Lambda$上的博雷尔函数$F_n$，使得$F_n \circ \theta = 1_{B_n}$几乎处处成立。令$X_0 \subseteq X'$为所有这些等式成立的集合。若$\theta(x) = \theta(x')$对$x, x' \in X_0$成立，则$x$和$x'$属于相同的集合$B_n$，所以$x = x'$。

*逆映射。* 由@lem:mps-inverse可知，存在测度为$1$的博雷尔集$X_1 \subseteq X_0$，使得$\theta(X_1)$是博雷尔集，且$\theta^{-1}$在其上可测。令$X_2 = \bigcap_{n \ge 0} T^{-n}X_1$。集合$Y_2 = \theta(X_2)$是$\theta^{-1}$的原像，因此是博雷尔集，且$\nu(Y_2) = 1$，因为$\theta^{-1}(Y_2) \supseteq X_2$。同时有$aY_2 = \theta(TX_2) \subseteq Y_2$。所以$\theta : X_2 \to Y_2$在@eq:kpm-isomorphic意义下是模零集的同构。

*两个系统。* 同构的系统由@prop:kpm-spectral-properties具有相同的特征值。反之，设两者都有群$\Lambda$。$G_\Lambda$的旋转$R_a$只依赖于$\Lambda$，由@lem:kpm-map，$\nu$也如此，因为它是唯一的不变概率测度。设$\theta : X_2 \to Y_2$和$\theta' : X_2' \to Y_2'$为两个系统的映射。集合$Y = Y_2 \cap Y_2'$的测度为$1$，且$aY \subseteq Y$。所以$(\theta')^{-1} \circ \theta$是从$\theta^{-1}(Y)$到$(\theta')^{-1}(Y)$的同构。
:::

因此，对于具有离散谱的遍历标准系统，谱算子决定了一切。对于@pit:kpm-spectral的移位系统，则并非如此。

::: example ex:kpm-discrete (哪些系统具有离散谱)
1. 一个无理旋转具有 $\Lambda = \{ e^{2\pi i n\alpha} : n \in \mathbb{Z} \}$。一个同态 $y$ 作用于 $\Lambda$，由 $y(e^{2\pi i\alpha}) \in \mathbb{S}^1$ 给出，可以是任意数。因此 $G_\Lambda$ 是圆，而 $\theta$ 是波 $e_1$。
2. $\mathbb{T}^2$绕$(\alpha, \beta)$旋转，当$1, \alpha, \beta$在$\mathbb{Q}$上线性无关时，该旋转是遍历的（@ex:uqe-torus）。其特征值是形如$e^{2\pi i(k\alpha + l\beta)}$的数，其中$k, l \in \mathbb{Z}$。这些特征值在圆周上稠密（@fig:kpm-group）。“离散”一词指的是测度$\sigma_f$，它们是点质量之和。
3. 以$2$为底的里程表，以阶为$2^k$的单位根作为特征值（@exr:kpm-odometer）。
4. 二倍映射、伯努利移位和猫映射都是弱混乱的。它们的特征函数是常数，因此没有离散谱。
:::

::: figure fig:kpm-group {fig=n16-kpm-group width=0.95}
旋转$\mathbb{T}^2$的角度为$(\alpha, \beta) = (\sqrt2, \sqrt3)$时的特征值$e^{2\pi i(k\alpha + l\beta)}$。左图：数对$(k, l)$，其中$\lvert k \rvert, \lvert l \rvert \le 3$。右图：圆周上的$49$个特征值。其中一个标记点是另外两个点的乘积：$(2, 1) + (-1, 1) = (1, 2)$。
:::

::: check chk:kpm-discrete
1. 证明：若$T$在标准空间上具有离散谱且是遍历的，则$T$与$T^{-1}$在零测集意义下是同构的。
2. 具有相等权重的$q$点循环系统对应哪个群？
3. 证明中在哪里用到空间是标准的这一条件？
:::
