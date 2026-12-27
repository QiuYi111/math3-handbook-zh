---
title: 从乘积到方程
---

## 除法

设$P(z) = \sum_{|\alpha| \le m} a_\alpha z^\alpha$是关于$z \in \mathbb{C}^n$的复系数多项式，设$P(\partial) = \sum_{|\alpha| \le m} a_\alpha \partial^\alpha$是具有这些系数的算子。一个波$e^{2\pi i x \cdot \xi}$是每个导数的特征函数，且$P(\partial) e^{2\pi i x \cdot \xi} = P(2\pi i \xi) \, e^{2\pi i x \cdot \xi}$。由@prop:tdis-rules可知，变换将算子变为乘积：
$$ \widehat{P(\partial) u}(\xi) = P(2\pi i \xi) \, \hat u(\xi) \qquad \text{for } u \in \mathcal{S}'(\mathbb{R}^n) . $$ {#eq:pfs-symbol}
我们称函数$P(2\pi i \xi)$为$P(\partial)$的*符号*。因此$P(\partial)u = f$变为除法$\hat u = \hat f / P(2\pi i \xi)$。可能会出现两种情况。

首先，该符号可能有实零点。对于拉普拉斯算子，它是$-4\pi^2|\xi|^2$，有一个零点。对于波动算子$\partial_t^2 - \Delta$和对偶变量$(\xi, \tau)$，它是$4\pi^2(|\xi|^2 - \tau^2)$，它在锥面上为零。在零点附近，其倒数可能不可积。

其次，解可以增长。$u$的变换仅对缓增的$u$存在。直线上的方程$u' - u = 0$有解$ce^x$，但对于$c \ne 0$，变换看不到这些解。

对于热方程和波动方程，我们仅对$x$作变换，并在$t$中求解一个常微分方程。对于一般算子，我们保留@sec:pfs-malgrange中的实点。

## 基本解及其符号

$P(\partial)$的基本解是$E \in \mathcal{D}'(\mathbb{R}^n)$，满足$P(\partial)E = \delta$（@def:lcvx-fundamental）。对于$f \in C_c^\infty(\mathbb{R}^n)$，函数$E * f$是光滑的，并满足$P(\partial)(E * f) = f$（@prop:lcvx-solve）。如果$E$是缓增的，则$P(2\pi i \xi) \hat E = 1$。

符号取决于算子，拉普拉斯算子在两个空间中的基本解也不同：

| 卷册 | 算子 | $\mathbb{R}^3$中的基本解 | $\mathbb{R}^2$中的基本解 |
| --- | --- | --- | --- |
| N7 | $\Delta$ | $-\frac{1}{4\pi\lvert x\rvert}$ | $\frac{1}{2\pi} \log\lvert x\rvert$ |
| N8 和 N9 | $-\Delta$ | $\Phi(x) = \frac{1}{4\pi\lvert x\rvert}$ | $\Phi(x) = -\frac{1}{2\pi} \log\lvert x\rvert$ |

在本章中，$\Phi$始终属于$-\Delta$，因此$-\Delta\Phi = \delta$。对于演化方程，我们取算子$\partial_t - \Delta$和$\partial_t^2 - \Delta$，它们对应的解是非负的。

::: example ex:pfs-oscillator (有两个零的算子)
设$P(\partial) = \frac{d^2}{dx^2} + 1$在直线上。符号$1 - 4\pi^2\xi^2$在$\xi = \pm\frac{1}{2\pi}$处为零。一个常微分方程有助于理解。设$H$为$(0, \infty)$和$E = H(x) \sin x$的指示函数。则$E' = H(x) \cos x$，因为$\sin 0 = 0$；且$E'' = \delta - H(x) \sin x$，因为$\cos 0 = 1$。所以$E'' + E = \delta$。

$E$描述的是一个振子的运动：它在时刻$0$受到一次单位推动后才开始运动。它不是唯一的根本解。我们可以加上$a \cos x + b \sin x$，且$\frac12 \sin|x| = E - \frac12 \sin x$是偶函数。
:::

## 检验引理

算子$P(-\partial) = \sum a_\alpha (-1)^{|\alpha|} \partial^\alpha$是$P(\partial)$的转置：我们有$\langle P(\partial)u, \varphi \rangle = \langle u, P(-\partial)\varphi \rangle$。$u$的*支集*是使$u$不为$0$的最大开集的补集。

::: lemma lem:pfs-testing (用平移后的函数检验) {lean="none: Mathlib has distributions but no smoothness of a distribution tested against translates of a test function"}
设$F \in \mathcal{D}'(\mathbb{R}^n)$和$\varphi \in C_c^\infty(\mathbb{R}^n)$，并令$\psi(y) = \langle F, \varphi(y + \cdot) \rangle$对$y \in \mathbb{R}^n$成立。

1. 函数$\psi$是光滑的，且$P(-\partial)\psi(y) = \langle P(\partial)F, \varphi(y + \cdot) \rangle$。若$P(\partial)F = \delta$，则$P(-\partial)\psi = \varphi$。
2. $\psi$的支撑集位于闭集$\{ a - b : a \in \operatorname{supp} \varphi, \ b \in \operatorname{supp} F \}$中。
:::

::: proof
*第一部分。* 设$\check F$为反射分布，$\langle \check F, \chi \rangle = \langle F, \chi(-\cdot) \rangle$。则$\psi(y) = \langle \check F, \varphi(y - \cdot) \rangle = (\check F * \varphi)(y)$。由@prop:lcvx-solve可知它是光滑的，且每个导数都可以作用到$\varphi$上。因此$P(-\partial)\psi(y) = \langle F, (P(-\partial)\varphi)(y + \cdot) \rangle$，即$\langle P(\partial)F, \varphi(y + \cdot) \rangle$。对于$P(\partial)F = \delta$，它就是$\varphi(y)$。

*第二部分。* $\varphi(y + \cdot)$的支集是$\operatorname{supp} \varphi - y$。若它与$\operatorname{supp} F$不相交，则$\psi(y) = 0$。若相交，则$y = a - b$，其中$a \in \operatorname{supp} \varphi$且$b \in \operatorname{supp} F$。这些差构成的集合是闭集，因为$\operatorname{supp} \varphi$是紧集：由$a_j - b_j \to y$和$a_j \to a$对某个子序列成立，可推出$b_j \to a - y \in \operatorname{supp} F$。
:::

::: check chk:pfs-opening
1. 对于哪些实数$q$，$-\Delta + q$在$\mathbb{R}^n$上的符号没有实零点？
2. 设$E$是$\frac{d^2}{dx^2} + 1$在@ex:pfs-oscillator中的基本解。对于$f = \mathbf{1}_{[0, \pi]}$，在$x > \pi$处得到的是哪个$u = E * f$？
3. $E$是$P(\partial)$的一个基本解。给出$3P(\partial)$的一个基本解，以及$P(-\partial)$的一个基本解。
:::
