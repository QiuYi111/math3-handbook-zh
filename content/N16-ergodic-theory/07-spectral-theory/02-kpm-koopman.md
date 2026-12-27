---
title: 算子记住了什么
---

系统的算子$U f = f \circ T$是$L^2(\mu)$上的等距算子；若$T$可逆（@prop:mps-koopman），它还是酉算子。从希尔伯特空间和这个算子，你能发现系统的哪些性质？

::: definition def:kpm-spectral-isomorphism (谱同构)
系统$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$之间的**谱同构**，是一个酉映射$W : L^2(\nu) \to L^2(\mu)$，满足$W U_S = U_T W$。如果存在这样的映射，就说这两个系统*谱同构*。
:::

这比是同一个系统要弱。如果存在测度为$1$的可测集$X' \subseteq X$和$Y' \subseteq Y$，满足$TX' \subseteq X'$和$SY' \subseteq Y'$，并且有一个双向可测的双射$\varphi : X' \to Y'$，满足……，就称两个系统*模零集同构*。
$$ \varphi_*\mu = \nu , \qquad \varphi(Tx) = S\varphi(x) \quad \text{for } x \in X' . $$ {#eq:kpm-isomorphic}
第九章研究这种关系。它通过$Wg = g \circ \varphi$给出一个谱同构。这个$W$是酉的，因为$\varphi_*\mu = \nu$和$f = (f \circ \varphi^{-1}) \circ \varphi$，以及$W U_S g = g \circ S \circ \varphi = g \circ \varphi \circ T = U_T W g$。

绕$\alpha$和绕$-\alpha$的旋转通过$\varphi(x) = -x$同构。倍增映射与权重为$(\frac12, \frac12)$的单边伯努利移位通过二进制数字同构（@prop:mps-digits）。

::: proposition prop:kpm-spectral-properties (谱性质)
设两个系统谱同构，无论它们是否可逆、是否标准。如果其中一个是遍历、弱混合或混合的，另一个也是。它们有相同的特征值，特征函数所在的空间维数也相同。
:::

::: proof
设$W$如@def:kpm-spectral-isomorphism所述。若$U_S g = \lambda g$，则$U_T W g = W U_S g = \lambda W g$，对$W^{-1}$也成立。所以$W$把$S$的特征值为$\lambda$的特征函数，映到$T$的相应特征函数上。这就是最后一条结论。

由@thm:mps-ergodic-forms，一个系统遍历，当且仅当它在$L^2$中的不变函数空间维数为$1$。由@thm:wmx-eigenfunctions，一个系统弱混合，当且仅当它的特征函数只有常数函数；也就是它遍历，且除$1$外没有别的特征值。

设$S$是混合的。则两个系统都是遍历的，所以$W$把常数映到常数，并把常数的正交补映到$L^2(\mu)$中常数的正交补上。由@prop:wmx-dense-family，一个系统混合，当且仅当对这个补空间中的任意$f, h$，都有$\langle U^n f, h \rangle \to 0$。映射$W$保持这个条件。
:::

在谱同构下保持不变的性质，叫做谱性质。无理旋转有特征值$e^{2\pi i\alpha}$，而猫映射只有特征值$1$，所以它们不谱同构。倍增映射也不与猫映射谱同构：只有猫映射的$U$是酉算子。

::: pitfall pit:kpm-spectral
谱同构是函数之间的映射，它不一定来自点之间的映射。算子$U_T$满足$U_T(fg) = U_T f \cdot U_T g$，但$W$不一定保持乘积。@sec:kpm-lebesgue表明，权重为$(\frac12, \frac12)$和$(\frac13, \frac13, \frac13)$的双边伯努利移位是谱同构的。它们不是模零集同构的，因为它们的熵不同（第八章）。
:::

如果$W$保持有界函数的乘积，且这些空间是标准空间，则$W$来自一个同构（@exr:kpm-multiplicative）。

::: check chk:kpm-koopman
1. 为什么绕$\frac14$和绕$\frac34$的旋转同构？
2. 圆的旋转$\frac14$与$\{0, 1, 2, 3\}$上等权重的循环系统$x \mapsto x + 1$是否谱同构？
3. $U_T$是酉算子，这是谱性质吗？$T$可逆，这是谱性质吗？
:::
