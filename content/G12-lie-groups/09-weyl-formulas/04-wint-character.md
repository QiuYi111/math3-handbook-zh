---
title: 韦伊特征公式
---

$V_m$在$SU(2)$的环面上的特征标是$\frac{\sin(m+1)t}{\sin t}$。分子和分母都是$t$的奇函数：$W$中的元素$w \ne e$会改变它们的符号。这是所有群共同的情形。

## 交错和

对于$\nu \in \rho + X^*(T)$设
$$ A_\nu = \sum_{w \in W} \det(w)\, e^{w\nu} . $$ {#eq:wint-alternating}
如果$\rho$不在$X^*(T)$中，则$e^\nu$不是在$T$上的函数。我们将$e^\nu$和$A_\nu$视为在$\mathfrak{t}$$e^\nu(H) = e^{\nu(H)}$上的函数，但对$\nu = \mu + \rho$和$\nu' = \mu' + \rho$在$\mu, \mu' \in X^*(T)$上的函数
$$ e^{-\rho}A_\nu = \sum_{w \in W} \det(w)\, e^{w\mu + (w\rho - \rho)} , \qquad A_\nu\overline{A_{\nu'}} = \sum_{w, w' \in W} \det(ww')\, e^{w\nu - w'\nu'} $$ {#eq:wint-descend}
仅包含$X^*(T)$中的权重，因为$w\rho - \rho \in \mathbb{Z}\Phi$。所以它们是$T$上的函数。由@lem:wint-denominator
$$ e^{-\rho}A_\rho = \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) , \qquad |A_\rho|^2 = J . $$ {#eq:wint-a-rho}
所以$A_\rho$在正则元素上不是$0$。对于$H \in \mathfrak{t}$和$w \in W$，我们有$A_\nu(wH) = \det(w)A_\nu(H)$。我们称具有这种性质的函数为交错函数。

::: lemma lem:wint-alternating (正交交错和) {lean="none: the statement uses the alternating sums over the Weyl group, which this library has not defined yet"}
设$\nu, \nu' \in \rho + X^*(T)$在所有$\alpha_i^\vee$上取正值。

1. $A_\nu\overline{A_{\nu'}}$的平均值在$T$下为$|W|$，若$\nu = \nu'$；否则为$0$。
2. 设$f = \sum_\kappa c_\kappa e^\kappa$为关于$\kappa \in \rho + X^*(T)$的有限和，且假设$f$是交错的。则$f = \sum_\nu c_\nu A_\nu$，其中$\nu$遍历$\rho + X^*(T)$中在所有$\alpha_i^\vee$上取正值的元素。
:::

::: proof
*第一部分。* 在@eq:wint-descend中，$e^{w\nu - w'\nu'}$的平均值在$w\nu = w'\nu'$时为$1$，否则为$0$。由@lem:wint-dominant可知，$w\nu = w'\nu'$仅对$\nu = \nu'$和$w = w'$成立。（该处的证明也适用于$\rho + X^*(T)$中的点。）因此，当$\nu = \nu'$时，平均值为$\sum_w \det(w)^2 = |W|$。

*第二部分。* 系数$c_\kappa$由$f$确定：乘以$e^{-\rho}$，并利用不同权重在$T$上是正交函数这一事实。由$f(w^{-1}H) = \det(w)f(H)$可得$c_{w^{-1}\kappa} = \det(w)c_\kappa$。若对某个根$\alpha$有$\kappa(\alpha^\vee) = 0$，则$s_\alpha\kappa = \kappa$，所以$c_\kappa = -c_\kappa = 0$。每个其他$\kappa$按引理所述都是某个$w$和某个$\nu$对应的$w\nu$，于是$c_\kappa = \det(w)c_\nu$。这些项对$w$求和得$c_\nu A_\nu$。
:::

## 公式

::: theorem thm:wint-character-formula (Weyl特征公式) {lean="none: the proof needs the Weyl integration formula, which this library has not stated yet"}
设$V$是紧连通李群$G$的一个不可约表示。恰有一个权$\lambda$使$V$满足：对$V$的所有权$\mu$，都有$\mu \le \lambda$。它是优势权，重数为$1$。在$T$的正则元上，
$$ \chi_V = \frac{A_{\lambda + \rho}}{A_\rho} = \frac{\sum_{w \in W} \det(w)\, e^{w(\lambda + \rho)}}{\sum_{w \in W} \det(w)\, e^{w\rho}} . $$ {#eq:wint-character-formula}
:::

我们称$\lambda$为$V$的最高权重。

::: proof
*单项。* 令$f = \chi_VA_\rho$。由@eq:wint-character-sum可知，这是$e^\kappa$的有限和，其中$\kappa \in \rho + X^*(T)$，且系数都是整数。由于$W$保持$\chi_V$不变，函数$f$是反对称的。因此由@lem:wint-alternating可得$f = \sum_\nu c_\nu A_\nu$，其中$c_\nu$为整数。现在进行积分。$|\chi_V|^2$在$G$上的平均值为$1$（@cor:pewe-characters），于是由@eq:wint-class和@eq:wint-a-rho得
$$ 1 = \frac{1}{|W|}\int_T |\chi_V|^2|A_\rho|^2 \, dt = \frac{1}{|W|}\int_T |f|^2 \, dt = \sum_\nu c_\nu^2 . $$ {#eq:wint-one-term}
整数平方和等于$1$，仅当其中一个为$\pm1$、其余全为$0$。因此对某个$\lambda \in X^*(T)$有$f = \pm A_{\lambda + \rho}$，而由@lem:wint-dominant知$\lambda$是支配权重。

*最高项。* 设$\mu$是$V$的一个在该序下极大的权重。这样的权重是支配权重：若$\mu(\alpha_i^\vee)$为负，则$V$的权重$s_i\mu = \mu - \mu(\alpha_i^\vee)\alpha_i$会更大。我们寻找$f$中$e^{\mu + \rho}$的系数。当$\kappa = \mu + (\rho - w\rho)$时，乘积$e^\kappa e^{w\rho}$给出这一项。由@lem:wint-dominant的证明，把$\lambda$换成$\rho$，可得$\rho - w\rho \ge 0$。所以$\kappa \ge \mu$，从而$\kappa = \mu$且$w\rho = \rho$，这意味着$w = e$。该系数为$\dim V_\mu > 0$。在$\pm A_{\lambda + \rho}$中，唯一满足$\nu(\alpha_i^\vee)$的$e^\nu$是$\pm e^{\lambda + \rho}$。所以$\mu = \lambda$，符号为$+$，且$\dim V_\lambda = 1$。

所以$V$只有一个最大权重，即$\lambda$。$V$的每一个权重都位于某个最大权重之下，因此它是$\le \lambda$。
:::

当$A_\rho = 0$时，该商无意义。此时$\chi_V$是该商的极限，或有限和@eq:wint-character-sum的值。

::: example ex:wint-characters (三个特征)
*环面。* 这里$A_\nu = e^\nu$，所以$\chi_V = e^\lambda$。

*$SO(3)$。* 支配权重是满足$l \ge 0$的$\lambda = l\alpha$，且$\rho = \frac\alpha2$。令$e^\alpha = e^{i\theta}$，再乘以$e^{-\rho}$后
$$ \chi_V(R(\theta)) = \frac{e^{il\theta} - e^{-i(l+1)\theta}}{1 - e^{-i\theta}} = e^{il\theta} + e^{i(l-1)\theta} + \dots + e^{-il\theta} . $$
这是@eq:sutw-character-so3中维数为$2l + 1$的特征。

*$SU(3)$。* 设$V$为带有$\operatorname{Ad}$的复化李代数。它的维数为$8$。六个根的重数为$1$，而$0$的重数为$2$。最大权重是$\lambda = \alpha_1 + \alpha_2 = \rho$，所以分子是$A_{2\rho}$。八项和与$A_\rho$的六项相乘，得到$48$项，其中$42$项相互抵消。@fig:wint-alternating显示剩下的部分。
:::

::: figure fig:wint-alternating {fig=g12-wint-alternating width=0.95}
两个反对称和，分别对应$SU(3)$中维数为$8$的表示。左图：$A_\rho$的六个点$w\rho$，符号为$\det(w)$。右图：$A_{\lambda + \rho}$的六个点$w(\lambda + \rho)$，符号为$\lambda = \rho$。直线是镜面，小圆点是$P$中的权重。
:::

由@ex:mtor-su3-triangle可知，$SU(3)$的类对应于一个三角形中的点。@fig:wint-character显示了同一特征在该三角形上的值。

::: figure fig:wint-character {fig=g12-wint-character width=0.62}
$SU(3)$的三角形$T/W$上维数为$8$的表示的特征，曲线表示该特征取常值的点。【特征】为$|\operatorname{tr} g|^2 - 1$。所以它在三个角（中心元）处的值为$8$，在中间点处的值为$-1$，该处的迹为$0$。
:::

::: check chk:wint-character
1. 记$\chi_V$为$SU(2)$在$\lambda = m\frac\alpha2$时的商和形式的表达式。
2. 设$V$是$G$的任意表示，并按@lem:wint-alternating令$\chi_VA_\rho = \sum_\nu c_\nu A_\nu$。数$c_\nu$是多少？
3. $U(2)$的环面上的函数$e^{\theta_1} + e^{\theta_2} - 1$在$W$下不变。它是某个表示的特征吗？
:::
