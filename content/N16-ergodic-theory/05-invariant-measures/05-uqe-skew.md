---
title: 从遍历到唯一遍历
---

下一个定理使几乎每个点与每个点之间的差距得以弥合。该映射就是@ex:uqe-squares，如果$c(x) = 2x + \alpha$。

::: theorem thm:uqe-furstenberg (Furstenberg 关于斜积的定理)
设$X$是紧致度量空间，设$T : X \to X$连续且是唯一遍历的，不变测度为$\nu$，并设$c : X \to \mathbb{T}^d$连续。如果$X \times \mathbb{T}^d$的斜积$F(x, y) = (Tx, y + c(x))$关于$\nu \times m$是遍历的，那么$F$是唯一遍历的。
:::

::: proof
设$\lambda = \nu \times m$，设$E$是$F$关于$\lambda$的通用点集。它是博雷尔集，因为可数个函数就够了。由@thm:uqe-generic得$\lambda(E) = 1$。

*集合$E$是若干整条纤维的并。* 对$t \in \mathbb{T}^d$，令$V_t(x, y) = (x, y + t)$。那么$V_t F = F V_t$，且$V_t$保持$\lambda$不变。如果$q \in E$且$f$连续，那么$A_N f(V_t q) = A_N (f \circ V_t)(q)$趋于$\int f \circ V_t \, d\lambda = \int f \, d\lambda$。所以$V_t q \in E$。因此$E = E_0 \times \mathbb{T}^d$，其中$E_0 = \{ x : (x, 0) \in E \}$。这是博雷尔集，且$\nu(E_0) = 1$。

*每个不变测度都看得到$E$。* 设$\rho \in M(X \times \mathbb{T}^d, F)$，并设$\pi(x, y) = x$。由于$\pi F = T \pi$，像$\pi_*\rho$落在$M(X, T)$中。所以$\pi_*\rho = \nu$，且$\rho(E) = \rho(\pi^{-1}E_0) = \nu(E_0) = 1$。

*结论。* 对连续的$f$，平均$A_N f$在$E$上收敛到$\int f \, d\lambda$，因此关于$\rho$几乎处处收敛。它们有界，且对每个$N$有$\int A_N f \, d\rho = \int f \, d\rho$。由控制收敛定理$\int f \, d\rho = \int f \, d\lambda$。所以$\rho = \lambda$。
:::

对映射$(x, y) \mapsto (Tx, y \, c(x))$也有同样的证明，其中$y$属于另一个紧致度量群，并使用它的哈尔测度。在那里$V_t(x, y) = (x, ty)$，且$F$保持$\lambda$不变，因为哈尔测度在右平移下也不变。

两个假设都需要。如果$T$保持两个不同的测度$\nu, \nu'$，那么$F$保持$\nu \times m$和$\nu' \times m$。而$F(x, y) = (x + \alpha, y)$对每个$t$都保持$m \times \delta_t$。

## 旋转的塔

下一个映射是为次数为$d$的多项式构造的。

::: proposition prop:uqe-tower (对每个次数构造一个斜积)
设$d \ge 1$，设$\alpha$是无理数。$\mathbb{T}^d$上的映射$F_d(x_1, \dots, x_d) = (x_1 + \alpha, x_2 + x_1, \dots, x_d + x_{d-1})$是唯一遍历的，其不变测度是勒贝格测度$m$。
:::

::: proof
*遍历性。* 设$f \in L^2(\mathbb{T}^d, m)$，满足$f \circ F_d = f$，傅里叶系数为$c_k$。我们有$e_k \circ F_d = e^{2\pi i k_1 \alpha} e_{Bk}$，其中$Bk = (k_1 + k_2, \dots, k_{d-1} + k_d, k_d)$。这个矩阵的行列式为$1$，所以$B$在$\mathbb{Z}^d$上是一一映射。比较系数得到$c_{Bk} = e^{2\pi i k_1 \alpha} c_k$。所以$\lvert c_{Bk} \rvert = \lvert c_k \rvert$。如果向量$k, Bk, B^2k, \dots$全都不同，那么$c_k = 0$，因为$\sum_k \lvert c_k \rvert^2$有限。如果其中两个相等，那么对某个$q \ge 1$有$B^q k = k$。记$B = I + D$，则$D^d = 0$。假设$Dk \ne 0$，并令$r \ge 1$为满足$D^r k \ne 0$的最大数。把$D^{r-1}$作用于$0 = B^q k - k = q \, Dk + \binom q2 D^2 k + \dots$，得到$q \, D^r k = 0$，矛盾。所以$Dk = 0$，即$k = (k_1, 0, \dots, 0)$。于是$Bk = k$且$c_k = e^{2\pi i k_1 \alpha} c_k$。由于$\alpha$是无理数，除非$k = 0$，否则$c_k = 0$。因此$f$几乎处处为常数，由@thm:mps-ergodic-forms知$F_d$对于$m$是遍历的。

*唯一遍历性。* 对$d$用归纳法。当$d = 1$时，映射是旋转$R_\alpha$，我们应用@thm:erg-rotation。当$d \ge 2$时，映射$F_d$是$F_{d-1}$与$c(x_1, \dots, x_{d-1}) = x_{d-1}$的斜积。由归纳法，映射$F_{d-1}$是唯一遍历的，且$F_d$是遍历的。所以@thm:uqe-furstenberg适用。
:::

::: example ex:uqe-squares-again (平方数情形下的映射)
设$F(x, y) = (x + \alpha, y + 2x + \alpha)$，其中$\alpha$是无理数。现在$e_{(k, l)} \circ F = e^{2\pi i (k + l)\alpha} e_{(k + 2l, \, l)}$。当$l \ne 0$时，满足$j \ge 0$的向量$(k + 2jl, l)$都互不相同。所以上面的论证再次适用，且$F$是唯一遍历的。每条轨道在环面上都均匀分布，包括$(0, 0)$的轨道（@fig:uqe-skew）。
:::

::: figure fig:uqe-skew {fig=n16-uqe-skew width=0.95}
在$F(x, y) = (x + \alpha, y + 2x + \alpha)$作用下$(0, 0)$的轨道的前$1500$个点。左：$\alpha = \sqrt2$。右：$\alpha = \frac{7}{20}$，其轨道仅有$20$个点。
:::

::: check chk:uqe-skew
1. 设$T$是一个单点映射。@thm:uqe-furstenberg说了什么？
2. 在证明中，我们何时使用$T$的唯一遍历性？
3. $(x, y) \mapsto (x + \sqrt2, y + \sqrt3)$是这种类型的吗？它是唯一遍历的吗？
:::
