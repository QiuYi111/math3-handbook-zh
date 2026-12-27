---
title: 长度恒定的形式
---

设$\omega$为在亏格为$2$的紧致曲面$\Sigma$上无零点的$1$型微分形式。场$\omega^\sharp$在$\langle \omega^\sharp, Y \rangle = \omega(Y)$中也无零点。但零点的索引之和为$\chi(\Sigma) = -2$，由@thm:ggb-poincare-hopf决定。因此，$\Sigma$上的每一个$1$型微分形式（无论是否闭合）都必有零点，且没有长度恒定的$1$形式。在平直环面$dx$上，$dy$的长度为$1$。哪种曲率允许这样的形式存在？@fig:boch-opening型形式满足$d\omega = 0$以及另一个方程$\delta\omega = 0$。本节定义$\delta$。

## 形式的长度

在$p \in M$处，设$e_1, \dots, e_n$是$T_pM$的一组标准正交基，$e^1, \dots, e^n$是其对偶基。在$k$-形式上定义内积，使得当$i_1 < \dots < i_k$时，形式$e^{i_1} \wedge \dots \wedge e^{i_k}$标准正交。这是@eq:wedge-inner在对偶空间上诱导的内积，因此不依赖于基的选取。求和只对递增的指标进行。于是$|e^1 \wedge e^2| = 1$，而不是$\sqrt2$。对于$1$-形式$|\omega| = |\omega^\sharp|$。

缩并$i_X\beta = \beta(X, \cdot, \dots, \cdot)$与一个楔积互为伴随：
$$ \langle e^i \wedge \alpha, \beta \rangle = \langle \alpha, i_{e_i} \beta \rangle . $$ {#eq:boch-contraction}
只需对$e^j$的乘积验证这一点。

由@prop:lcc-induced，联络作用在形式上的公式为
$$ (\nabla_X \omega)(Y_1, \dots, Y_k) = X\big( \omega(Y_1, \dots, Y_k) \big) - \sum_j \omega(Y_1, \dots, \nabla_X Y_j, \dots, Y_k) . $$ {#eq:boch-nabla-form}
它满足关于$\alpha \wedge \beta$的乘积法则，也满足关于$\langle \alpha, \beta \rangle$的乘积法则，因为$\nabla g = 0$。

我们常在$p$附近使用标准正交标架，使得在$p$处$\nabla e_i = 0$。要得到这样的标架，把$T_pM$的一组标准正交基沿从$p$出发的测地线进行平行移动。我们称它在$p$处*平行*。

::: lemma lem:boch-d (由联络定义的外导数)
对每个标准正交标架$d\omega = \sum_i e^i \wedge \nabla_{e_i} \omega$。
:::

::: proof
右边$D\omega$不依赖于标架。在函数上$Df = df$。乘积法则给出，对$k$-形式$\alpha$，有$D(\alpha \wedge \beta) = D\alpha \wedge \beta + (-1)^k \alpha \wedge D\beta$。对函数$f$，
$$ (D \, df)(X, Y) = (\nabla_X df)(Y) - (\nabla_Y df)(X) = \operatorname{Hess} f(X, Y) - \operatorname{Hess} f(Y, X) = 0 . $$
由@thm:dfm-exterior-derivative这些规则决定了$d$。
:::

## 余微分

::: definition def:boch-codifferential (余微分)
**余微分** $\delta \colon \Omega^k(M) \to \Omega^{k-1}(M)$是
$$ \delta\omega = -\sum_{i=1}^{n} i_{e_i} \nabla_{e_i} \omega $$ {#eq:boch-codifferential}
对任意标准正交标架成立。对函数$\delta f = 0$。
:::

它不需要定向。对$1$-形式$\delta\omega = -\operatorname{div} \omega^\sharp$，@exr:boch-divergence，所以在$\mathbb{R}^n$中它是$-\sum \partial_i \omega_i$。对$\omega = df$，我们得到$\delta \, df = -\Delta f$，其中$\Delta f = \operatorname{div} \operatorname{grad} f$是 G4 中的拉普拉斯算子。

对同次数的形式$\alpha, \beta$，若其中一个是紧支集的，令
$$ (\alpha, \beta) = \int_M \langle \alpha, \beta \rangle \, dV_g , \qquad \|\alpha\|^2 = (\alpha, \alpha) , $$ {#eq:boch-l2}
其中密度为$dV_g$的@eq:rmet-density。

::: proposition prop:boch-adjoint ($\delta$是$d$的伴随算子)
设$\alpha \in \Omega^{k}(M)$，$\beta \in \Omega^{k+1}(M)$，其中一个是紧支集的。则$(d\alpha, \beta) = (\alpha, \delta\beta)$。这里$M$不必可定向。
:::

::: proof
设$X$是满足$\langle X, Y \rangle = \langle \alpha, i_Y \beta \rangle$对所有$Y$成立的向量场。它有紧支集。取在$p$处平行的标架。在$p$处，乘积法则和@eq:boch-contraction给出
$$ \begin{aligned} \operatorname{div} X = \sum_i e_i \langle X, e_i \rangle &= \sum_i \langle \nabla_{e_i} \alpha, i_{e_i} \beta \rangle + \sum_i \langle \alpha, i_{e_i} \nabla_{e_i} \beta \rangle \\ &= \langle d\alpha, \beta \rangle - \langle \alpha, \delta\beta \rangle . \end{aligned} $$ {#eq:boch-field}
我们使用了@lem:boch-d。$\operatorname{div} X$的积分由@prop:lcc-divergence的第2部分得$0$。
:::

所以$\delta\delta = 0$，因为对具有紧支集的所有$\alpha$，$(\delta\delta\beta, \alpha) = (\beta, dd\alpha) = 0$。

若$M$可定向，则还有一个用@def:wedge-hodge-star的霍奇星号表示的公式。在$k$-形式上
$$ \delta = (-1)^{n(k+1)+1} \star d \, \star . $$ {#eq:boch-star}
由斯托克斯公式$\int d(\alpha \wedge \star\beta) = 0$，所以对于$\beta \in \Omega^k$我们得到$(d\alpha, \beta) = \int d\alpha \wedge \star\beta = (-1)^k \int \alpha \wedge d \star \beta$。形式$d \star \beta$的次数为$n - k + 1$，且在其中$\star\star = (-1)^{(n-k+1)(k-1)}$。两个符号给出@eq:boch-star。例如，设$\omega = x \, dx$在平面上。则$\star\omega = x \, dy$和$\star d \star \omega = 1$。符号为$(-1)^5$，且$\delta\omega = -1 = -\partial_x x$。

## 霍奇拉普拉斯算子

::: definition def:boch-hodge-laplacian (霍奇拉普拉斯算子)
**霍奇拉普拉斯算子**是 $\Delta_H = d\delta + \delta d \colon \Omega^k(M) \to \Omega^k(M)$。
:::

关于函数
$$ \Delta_H f = \delta \, df = -\Delta f . $$ {#eq:boch-sign}
所以$\Delta_H$与$\Delta$符号相反。由@prop:boch-adjoint，在紧致$M$上，
$$ (\Delta_H \omega, \omega) = \|d\omega\|^2 + \|\delta\omega\|^2 \ge 0 . $$ {#eq:boch-energy}

::: pitfall pit:boch-signs (哪一个拉普拉斯算子？)
许多书用$\Delta$表示我们的$\Delta_H$。本章中$\Delta$只作用于函数，且$\Delta = \operatorname{div} \operatorname{grad}$。特征值$\lambda \ge 0$总是属于$-\Delta$或$\Delta_H$。
:::

$d$和$\delta$都与$\Delta_H$可交换，因为$dd = 0$和$\delta\delta = 0$。例如，设$z$是单位球面$S^2$上的高度函数。由@ex:stk-cap，$\Delta z = -2z$。所以
$$ \Delta_H z = 2z , \qquad \Delta_H \, dz = d\Delta_H z = 2 \, dz . $$ {#eq:boch-dz}

::: check chk:boch-opening
1. 在平面中，对$\omega = x^2 \, dy$和$\omega = x^2 \, dx$计算$\delta\omega$和$\Delta_H\omega$。
2. $|dx \wedge dy + dy \wedge dz|$在$\mathbb{R}^3$中是什么？
3. 为什么@prop:boch-adjoint需要对支集加条件？
:::
