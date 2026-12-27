---
title: 最大的旋转部分
---

一个系统可能有一些特征函数，但它们不足以构成一组基。设$H_d$为$L^2(\mu)$中所有特征函数的闭线性张成，设$H_c$为其正交补。

::: lemma lem:kpm-algebra (特征函数的σ-代数)
对每个系统，族$\mathcal{K} = \{ A \in \mathcal{B} : 1_A \in H_d \}$是一个 σ-代数，且$T^{-1}\mathcal{K} \subseteq \mathcal{K}$，$H_d = L^2(X, \mathcal{K}, \mu)$。
:::

::: proof
*乘积。* 设$f$为特征函数。则$\lvert f \rvert \circ T = \lvert f \rvert$几乎处处成立，因此$f 1_{\{ \lvert f \rvert \le c \}}$是特征函数或$0$，并且当$c \to \infty$时，它在$L^2$中趋于$f$。所以有界特征函数的张成空间$E$在$H_d$中稠密。它对乘积和共轭封闭。设有界函数$u, v \in H_d$，且$u_j \to u$和$v_k \to v$属于$L^2$，其中$u_j, v_k \in E$。对固定的$k$，有$u_j v_k \to u v_k$，故$u v_k \in H_d$。于是$u v_k \to uv$，因此$uv \in H_d$。

一个σ-代数。由于$1 \in H_d$，家族$\mathcal{K}$包含$X$以及其中每个集合的补集。由第一步可知，它包含两个集合的交集。$\mathcal{K}$的递增并集在$L^2$中是极限，因此属于$\mathcal{K}$。且$1_{T^{-1}A} = U1_A \in H_d$对$A \in \mathcal{K}$成立。

*空间。* $\mathcal{K}$的简单函数属于$H_d$，因此属于$L^2(X, \mathcal{K}, \mu) \subseteq H_d$。反之，只需取一个有界实值函数$u \in H_d$，因为$E$是稠密的，并包含其函数的共轭。由第一步可知，$u$中的多项式属于$H_d$。由@thm:sw-weierstrass可知，$\varphi(u)$中也包含连续函数$\varphi$。函数$1_{\{u > c\}}$是这类函数的有界极限，因此对每个$c$属于$\{ u > c \} \in \mathcal{K}$。
:::

所以$(X, \mathcal{K}, \mu, T)$是一个系统，恒等映射是从$(X, \mathcal{B}, \mu, T)$到该系统的因子映射。

::: definition def:kpm-kronecker (克罗内克因子)
系统$(X, \mathcal{B}, \mu, T)$的**Kronecker 因子**是系统$(X, \mathcal{K}, \mu, T)$，其中$\mathcal{K}$是由满足$1_A \in H_d$的集合$A \in \mathcal{B}$构成的 σ-代数。
:::

::: theorem thm:kpm-kronecker (具有离散谱的最大因子)
设$(X, \mathcal{B}, \mu, T)$为一个系统，可逆或不可逆。

1. 克罗内克因子具有离散谱。若$\varphi$是从系统$X$到具有离散谱的系统$(Y, \mathcal{C}, \nu, S)$的因子映射，则$\varphi^{-1}(C) \in \mathcal{K}$对每个$C \in \mathcal{C}$成立。
2. 设$T$是遍历的，$L^2(\mu)$是可分的，且$\theta$是从@lem:kpm-map到$G_\Lambda$的旋转$R_a$的因子映射。则$H_d = \{ F \circ \theta : F \in L^2(\nu) \}$。因此，除去零测集外，$\mathcal{K}$由形如$\theta^{-1}(B)$的集合组成，其中$B$是$G_\Lambda$的博雷尔集。
3. $T$是弱混合的，当且仅当对每个$A \in \mathcal{K}$，$\mu(A)$是$0$或$1$。
:::

::: proof
1. 由@lem:kpm-algebra可知，特征函数是$L^2(X, \mathcal{K}, \mu)$中的函数，并且张成稠密子空间。若$g$是$S$的特征函数，则$g \circ \varphi$是$T$的一个特征函数。映射$g \mapsto g \circ \varphi$是等距映射，因此它把$L^2(\nu)$映到$H_d$。特别地，$1_{\varphi^{-1}(C)} = 1_C \circ \varphi \in H_d$。
2. 映射$F \mapsto F \circ \theta$是等距映射，并把$\chi_\lambda$映到$g_\lambda$。$\chi_\lambda$在$C(G_\Lambda)$中张成稠密子空间，因此在$L^2(\nu)$中也张成稠密子空间；$g_\lambda$在$H_d$中张成稠密子空间。若$1_A = F \circ \theta$几乎处处成立，则$A$与$\theta^{-1}(F^{-1}(1))$几乎处处相等。
3. 由@thm:wmx-eigenfunctions可知，$T$是弱混合的，当且仅当$H_d$仅包含常数。
:::

因此，遍历标准系统的克罗内克因子是紧群的一个旋转。

::: proposition prop:kpm-splitting ($L^2$的两部分)
对每个系统及每个$f \in L^2(\mu)$，下列条件等价。

1. $f \in H_c$.
2. 测度$\sigma_f$没有原子。
3. 对每个$g \in L^2(\mu)$，$\langle U^n f, g \rangle \to 0$。
:::

证明见@exr:kpm-splitting。

::: example ex:kpm-skew (斜积)
设$\alpha$为无理数，$F(x, y) = (x + \alpha, y + x)$在$\mathbb{T}^2$上。波函数$e_{(k,l)}(x, y) = e^{2\pi i(kx + ly)}$满足$U e_{(k,l)} = e^{2\pi i k\alpha} \, e_{(k + l, l)}$。对于$l = 0$，这些是特征函数。现在设$l \ne 0$。波数$(k + nl, l)$带有$n \in \mathbb{Z}$的均不相同，因此$\langle U^n e_{(k,l)}, e_{(k,l)} \rangle = 0$对$n \ne 0$成立。所以这些波函数具有谱测度$m$。具有$l \ne 0$的波函数的闭包是若干循环子空间$Z(e_{(k,l)})$的和，其中$0 \le k < \lvert l \rvert$成立。由@prop:kpm-cyclic和@lem:kpm-sums可知，其每个函数的谱测度均有密度。因此该空间是$H_c$由@prop:kpm-splitting给出，而$H_d$由$x$中的函数构成。克罗内克因子是旋转$\alpha$，具有$\theta(x, y) = x$（@fig:kpm-kronecker）。最大谱类型是$m + \sum_k 2^{-\lvert k \rvert} \delta_{k\alpha}$的类。
:::

::: figure fig:kpm-kronecker {fig=n16-kpm-kronecker width=0.95}
斜积映射 $F(x, y) = (x + \alpha, y + x)$ 与 $\alpha = \sqrt2 - 1$。左图：一条竖直条带及其前两个像。右图：$e^{2\pi i x}$（实部）和 $e^{2\pi i y}$ 的相关性。
:::

::: check chk:kpm-kronecker
1. 求猫映射的克罗内克因子。
2. 一个无理旋转与猫映射的乘积的克罗内克因子是什么？
3. 设$T$为恒等式。求$H_d$和$\mathcal{K}$。
:::
