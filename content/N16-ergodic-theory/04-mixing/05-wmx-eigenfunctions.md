---
title: 特征函数
---

旋转不是弱混合的，原因是它有波函数：$e_1 \circ R_\alpha = e^{2 \pi i \alpha} e_1$。这类函数是弱混合的唯一障碍。

::: definition def:wmx-eigenfunction (特征函数)
一个系统的**特征函数**是一个函数$f \in L^2(\mu)$，满足$\lVert f \rVert_2 > 0$，并且存在数$\lambda \in \mathbb{C}$，使得几乎处处有$f \circ T = \lambda f$。数$\lambda$是系统的一个特征值。
:::

常数是特征函数，对应$\lambda = 1$。每个特征值都满足$\lvert \lambda \rvert = 1$，因为$\lVert f \circ T \rVert = \lVert f \rVert$。属于不同特征值$\lambda, \kappa$的特征函数$f, g$互相正交：$\langle f, g \rangle = \langle Uf, Ug \rangle = \lambda \overline{\kappa} \langle f, g \rangle$，而$\lambda \overline{\kappa} \ne 1$。

::: proposition prop:wmx-eigenvalue-group (遍历系统的特征值)
设该系统是遍历的，无论它是否可逆。

1. 每个特征函数几乎处处具有常数模。
2. 每个特征值都是单的：属于$\lambda$的两个特征函数成比例。
3. 特征值构成圆群$\{ \lambda \in \mathbb{C} : \lvert \lambda \rvert = 1 \}$的一个子群。
:::

::: proof
第1部分和第2部分见@exr:wmx-simple。对于第3部分，设$f \circ T = \lambda f$和$g \circ T = \kappa g$。由第1部分可知，这两个函数几乎处处不为$0$，因此$f \overline{g}$是特征函数，其特征值为$\lambda \overline{\kappa} = \lambda \kappa^{-1}$。
:::

对于无理旋转，这些波函数构成一个正交归一的特征函数基，因此由正交性可知，它的特征值是$e^{2 \pi i n \alpha}$，其中$n \in \mathbb{Z}$。第7章表明，具有这种基的标准空间上的遍历系统由这个群决定。

::: theorem thm:wmx-eigenfunctions (弱混合与特征函数)
一个系统，无论是否可逆、是否为标准空间，是弱混合的，当且仅当它的每个特征函数都几乎处处为常数。
:::

::: proof
设$T$是弱混合的，且$f \circ T = \lambda f$，其中$f \ne 0$。函数$F(x, y) = f(x) \overline{f(y)}$属于$L^2(\mu \times \mu)$，并且$F \circ (T \times T) = \lvert \lambda \rvert^2 F = F$。由@thm:wmx-forms可知，$T \times T$是遍历的，因此$F$几乎处处是常数$c$。由@thm:fub-fubini可知，存在点$y$，满足$f(y) \ne 0$，使得对几乎每个$x$，都有$f(x) = c / \overline{f(y)}$。

现在设$T$不是弱混合的。我们分四步找出一个非常数的特征函数。

*不变核。* 由@thm:wmx-forms可知，存在集合$E \subseteq X \times X$，其测度严格介于$0$与$1$之间，且满足$(T \times T)^{-1}E = E$。设$F = 1_E$、$k_1(x, y) = F(x, y) + F(y, x)$和$k_2(x, y) = i ( F(x, y) - F(y, x) )$。由于$F = \frac12 (k_1 - i k_2)$不几乎处处等于常数，所以其中至少有一个也不几乎处处等于常数，不妨设$k_0$。它满足$k_0(y, x) = \overline{k_0(x, y)}$，因此它的积分是实数。令$k = k_0 - \int k_0 \, d(\mu \times \mu)$。则$k$有界，满足$\lVert k \rVert_2 > 0$，且对所有$x, y$，
$$ k(y, x) = \overline{k(x, y)} , \qquad k(Tx, Ty) = k(x, y) , \qquad \int k \, d(\mu \times \mu) = 0 . $$ {#eq:wmx-kernel}

*紧算子。* 对$f \in L^2(\mu)$设$Kf(x) = \int k(x, y) f(y) \, d\mu(y)$。Cauchy–Schwarz 不等式给出$\lVert Kf \rVert \le \lVert k \rVert \lVert f \rVert$，其中$k$的范数是在$L^2(\mu \times \mu)$中取的。由 Fubini 定理和@eq:wmx-kernel，$K$是自伴的。由@lem:wmx-pi-dense，存在由矩形示性函数组成的线性组合$k^{(j)}$，满足$\lVert k - k^{(j)} \rVert \to 0$。它们的算子是有限秩的，并在范数意义下趋于$K$，因此由@prop:fred-ideal，$K$是紧的。它不是$0$：否则对所有矩形都有$\int_{A \times B} k \, d(\mu \times \mu) = \langle K 1_B, 1_A \rangle = 0$，于是$k$几乎处处为$0$。

*它与$U$可交换。* 因为$T$保持$\mu$不变，且$k$不变，
$$ (UKf)(x) = \int k(Tx, y) f(y) \, d\mu(y) = \int k(Tx, Ty) f(Ty) \, d\mu(y) = \int k(x, y) f(Ty) \, d\mu(y) = (KUf)(x) . $$ {#eq:wmx-commute}

*特征函数。* 由@thm:cst-spectral，算子$K$有特征值$\kappa \ne 0$，其特征空间$V = \{ f : Kf = \kappa f \}$是有限维的。若$f \in V$，则$K(Uf) = U(Kf) = \kappa \, Uf$，因此$U$把$V$映入$V$。它在该空间上保持范数。有限维空间上的线性等距是满射，所以$U$在$V$上是酉算子，尽管它在$L^2$上未必是酉算子。因此$U$有特征向量$f \in V$，它是系统的一个特征函数。若$f$是常数，则$K1 = \kappa 1$，且$\int k \, d(\mu \times \mu) = \langle K1, 1 \rangle = \kappa \ne 0$，与@eq:wmx-kernel矛盾。
:::

对于$R_\alpha \times R_\alpha$，核$\cos(2 \pi (x - y))$是不变的。其算子具有特征值$\frac12$，对应的特征空间是由$e_1$和$e_{-1}$张成的。

::: check chk:wmx-eigenfunctions
1. 设$f \circ T = \lambda f$对应倍增映射$T$。用傅里叶系数证明$f$是常数。
2. 设$T$是弱混合的，设$f$是取值在圆上的可测函数，且$f \circ T = \lambda f$。$\lambda$是什么？
3. 求循环系统$x \mapsto x + 1$在$\{0, \dots, q - 1\}$上、等权$\frac1q$的所有特征值。
:::
