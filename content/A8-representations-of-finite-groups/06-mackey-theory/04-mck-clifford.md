---
title: 克利福德理论
---

第6.3节是从正规子群出发做诱导。本节的方向相反：它把一个$G$的不可约表示限制到正规子群$N$上。结果具有很固定的形状，并把$G$的不可约特征标归结为$N$与$G$之间某个子群的特征标。

本节中，$N$是$G$的正规子群。根据第6.2节，$G$通过$N$作用于$({}^g\theta)(n) = \theta(g^{-1}ng)$的特征标，并置换$\operatorname{Irr}(N)$。

## 惯性群

::: definition def:mck-inertia (惯性群)
设$\theta \in \operatorname{Irr}(N)$。对$\theta$而言的**特征标惯性群**是它的稳定子
$$ I_G(\theta) = \{g \in G : {}^g\theta = \theta\}. $$
:::

::: lean def:mck-inertia
:::

惯性群是一个子群，它包含$N$，因为对每个${}^n\theta = \theta$都有$n \in N$。由轨道-稳定子定理，$\theta$恰有$[G : I_G(\theta)]$个不同的共轭。

对于$\chi \in \operatorname{Irr}(G)$和$\theta \in \operatorname{Irr}(N)$，当$\langle \operatorname{Res}_N\chi, \theta \rangle \ne 0$时，我们说$\chi$位于$\theta$上方，并记$\operatorname{Irr}(G \mid \theta)$为这些$\chi$的集合。

## 克利福德定理

::: theorem thm:mck-clifford (Clifford 定理) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
设$\chi \in \operatorname{Irr}(G)$，并设$\theta$是$\operatorname{Res}_N\chi$的一个不可约成分。设$\theta_1 = \theta, \theta_2, \dots, \theta_t$为$\theta$在$G$作用下的不同共轭。则
$$ \operatorname{Res}_N\chi = e\,(\theta_1 + \theta_2 + \dots + \theta_t), $$
其中$e = \langle \operatorname{Res}_N\chi, \theta \rangle$，且$t = [G : I_G(\theta)]$。特别地，$\chi(1) = et\,\theta(1)$。
:::

我们称这个定理为**Clifford 定理**。限制的不可约成分构成$G$的一个轨道，并且它们都有相同的重数。

::: proof
对于$g \in G$，函数$\operatorname{Res}_N\chi$满足$\chi(g^{-1}ng) = \chi(n)$，所以${}^g(\operatorname{Res}_N\chi) = \operatorname{Res}_N\chi$。代换$n \mapsto g^{-1}ng$是$N$上的双射，所以
$$ \langle \operatorname{Res}_N\chi, {}^g\theta \rangle = \frac{1}{|N|}\sum_{n \in N}\chi(n)\overline{\theta(g^{-1}ng)} = \frac{1}{|N|}\sum_{m \in N}\chi(m)\overline{\theta(m)} = e. $$
所以每个共轭$\theta_i$出现的次数为$e$。

还需证明：$\operatorname{Res}_N\chi$的每个不可约成分$\varphi$都是$\theta$的共轭。由@thm:indr-frobenius-reciprocity，$\chi$是$\operatorname{Ind}_N^G\theta$的成分，所以$\varphi$是$\operatorname{Res}_N\operatorname{Ind}_N^G\theta$的成分。将@thm:mck-formula应用于$H = K = N$。由于$N$是正规的，$NsN = sN$，所以双陪集就是$N$的陪集，且$N \cap sNs^{-1} = N$。所以
$$ \operatorname{Res}_N\operatorname{Ind}_N^G\theta = \sum_{sN \in G/N}{}^s\theta, $$
且对某个$s$有$\varphi = {}^s\theta$。最后，由轨道-稳定子定理得$t = [G : I_G(\theta)]$，并且次数给出$\chi(1) = et\,\theta(1)$。
:::

这里是一个例子。在$A_4$中，令$N = V_4$，它有四个一维特征$1, \mu_1, \mu_2, \mu_3$。用$(1\ 2\ 3)$共轭会循环置换三个双换位，所以它循环置换$\mu_1, \mu_2, \mu_3$。因此$I_{A_4}(\mu_1) = V_4$，$t = 3$。次数为$3$的特征$\psi$限制到$V_4$为$3, -1, -1, -1$，即$\mu_1 + \mu_2 + \mu_3$，其中$e = 1$。

在$S_4$中取同样的$N = V_4$，群$S_4/V_4 \cong S_3$以各种方式置换$\mu_1, \mu_2, \mu_3$（@fig:mck-clifford）。$\mu_1$的惯性群的阶为$8$，所以$t = 3$。两个特征$\chi_3$和$\chi_3'$都限制为$\mu_1 + \mu_2 + \mu_3$。特征$\chi_2 = 2, 0, 2, -1, 0$在$V_4$上取值为$2$，所以$\operatorname{Res}\chi_2 = 2 \cdot 1$，其中$t = 1$，$e = 2$。重数$e$可以大于$1$。

::: figure fig:mck-clifford {fig=a8-mck-clifford width=0.85}
$V_4$的四个线性特征及它们在三个双换位上的取值。群$S_3 \cong S_4/V_4$固定平凡特征，并以各种方式置换其余三个，所以有两个轨道。$\mu_1$的惯性群是$V_4 \rtimes \langle (1\ 2) \rangle$，这是阶为$8$的二面体群。
:::

## Clifford 对应

设$\theta \in \operatorname{Irr}(N)$，$I = I_G(\theta)$。$G$中位于$\theta$上方的特征来自较小子群$I$的特征。

::: proposition prop:mck-clifford-correspondence (Clifford 对应) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
映射$\eta \mapsto \operatorname{Ind}_I^G\eta$是从$\operatorname{Irr}(I \mid \theta)$到$\operatorname{Irr}(G \mid \theta)$的双射。
:::

::: proof
设$t = [G : I]$，并设$\theta_1, \dots, \theta_t$是$\theta$的共轭。设$\eta \in \operatorname{Irr}(I \mid \theta)$。由于$\theta$在$I$中不变，对$N \le I$应用@thm:mck-clifford得$\operatorname{Res}_N\eta = f\theta$，其中$f \ge 1$。将@thm:mck-formula应用于$\operatorname{Res}_N\operatorname{Ind}_I^G\eta$。由于$N \subseteq I$，且$N$是正规的，$NsI = sI$且$N \cap sIs^{-1} = N$。所以
$$ \operatorname{Res}_N\operatorname{Ind}_I^G\eta = \sum_{sI \in G/I}{}^s(f\theta) = f(\theta_1 + \dots + \theta_t), $$
因为陪集$sI$各给出$\theta$的一个共轭。

设$\chi$是$\operatorname{Ind}\eta$的一个不可约成分。由互反性，$\eta$是$\operatorname{Res}_I\chi$的成分，所以$\operatorname{Res}_N\chi$包含$f\theta$。由@thm:mck-clifford，$\operatorname{Res}_N\chi = e(\theta_1 + \dots + \theta_t)$，其中$e \ge f$。但$\chi$是$\operatorname{Ind}\eta$的一部分，所以$e \le f$。因此$\operatorname{Res}_N\chi = \operatorname{Res}_N\operatorname{Ind}\eta$，且$\chi(1) = \operatorname{Ind}\eta(1)$。所以$\operatorname{Ind}\eta = \chi$不可约，并且位于$\theta$上方。

为证明单射性，写$\operatorname{Res}_I\chi = \eta + \beta$，其中$\beta$是一个特征或$0$。则$\operatorname{Res}_N\beta = e(\theta_2 + \dots + \theta_t)$不包含$\theta$。所以$\eta$是$\operatorname{Res}_I\chi$中位于$\theta$上方的唯一成分。如果对某个$\eta' \in \operatorname{Irr}(I \mid \theta)$有$\operatorname{Ind}\eta' = \chi$，则由互反性，$\eta'$是这样的成分，且$\eta' = \eta$。

为证满射，设$\chi \in \operatorname{Irr}(G \mid \theta)$。则$\operatorname{Res}_I\chi$限制到$N$的某个不可约成分$\eta$包含$\theta$，故$\eta \in \operatorname{Irr}(I \mid \theta)$。由互反律，$\chi$是$\operatorname{Ind}\eta$的成分，而后者不可约。所以$\chi = \operatorname{Ind}\eta$。
:::

所以，关于$G$中位于$\theta$上方的特征的问题，变成了关于$I$中位于$\theta$上方的特征的问题，其中$\theta$不变。当$I = N$时，集合$\operatorname{Irr}(N \mid \theta)$就是$\{\theta\}$，且$\operatorname{Ind}\theta$不可约。这又是@prop:mck-normal-criterion。

## 指数为二的正规子群

::: corollary cor:mck-index-two (限制到指数为2的子群) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
设$N$在$G$中的指数为$2$，设$\varepsilon$是$G$的线性特征，其核为$N$，并设$\chi \in \operatorname{Irr}(G)$。则或者$\operatorname{Res}_N\chi$不可约，或者它是两个不同的共轭不可约特征之和，次数为$\chi(1)/2$。第二种情况成立当且仅当$\chi = 0$在$N$外取值为零，也就是$\chi\varepsilon = \chi$。
:::

::: proof
把$\langle \chi, \chi \rangle_G = 1$中的和分成$N$及其补集：
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_N = \frac{2}{|G|}\sum_{n \in N}|\chi(n)|^2 = 2 - \frac{2}{|G|}\sum_{g \notin N}|\chi(g)|^2. $$
由@thm:mck-clifford，左边等于$e^2t$。它至多为$2$，所以$e = 1$且$t \in \{1, 2\}$。若$t = 1$，则该限制不可约。若$t = 2$，它是$\theta_1 + \theta_2$，其中$\theta_1(1) = \theta_2(1)$，而范数$2$说明$\chi = 0$在$N$外取值为零。反之，若$\chi = 0$在$N$外取值为零，则范数为$2$，所以$t = 2$。由于$\varepsilon = -1$在$N$外取值为零，这等同于$\chi\varepsilon = \chi$。
:::

对于$S_4$和$A_4$，特征$\chi_2 = 2, 0, 2, -1, 0$在$(1\ 2)$和$(1\ 2\ 3\ 4)$的奇类上取值为$0$。所以它分裂为$\lambda + \bar\lambda$。特征$\chi_3$在$(1\ 2)$上取值为$1$，所以仍不可约，即$\psi$。这是第5章的图示。对于$S_5$和$A_5$，设$V$是次数为$4$、特征为$\pi - 1$的表示，并取$\Lambda^2 V$的特征，其次数为$6$。在$1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3)(4\ 5)$、$(1\ 2\ 3\ 4)$和$(1\ 2\ 3\ 4\ 5)$的类上，它取值$6, 0, -2, 0, 0, 0, 1$，其范数为$1$。它在三个奇类上取值为$0$，所以分裂为$A_5$的两个次数为$3$的特征（@thm:ctab-a5）。

::: check chk:mck-clifford
1. 设$N$是阿贝尔正规子群，并设$\chi \in \operatorname{Irr}(G)$。证明在 Clifford 定理中$\chi(1) = et$。
2. 求$I_{D_4}(\lambda_1)$在$D_4$中$N = C_4 = \langle r \rangle$的情形。
3. $S_3$的哪些不可约特征在限制到$A_3$时分裂？
:::
