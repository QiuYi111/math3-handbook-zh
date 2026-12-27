---
title: 罗思引理
---

计划的第三步必须表明，一个系数不太大的整数多项式，在分母较大的有理点处具有较小的索引。在一元情况下，这是高斯引理；在二元情况下，第七章使用了导数的行列式（@lem:dsie-nonvanishing）。对于$m$元情况，罗特使用了混合导数的行列式，以及对$m$的归纳。

## 广义韦朗斯基行列式

设$K$是一个特征为$0$的域，并设$\varphi_1, \dots, \varphi_l \in K[x_1, \dots, x_k]$。

::: definition def:drot-wronskian (广义 Wronskian)
设$J_1, \dots, J_l$是$\mathbb{Z}_{\geq0}^k$中的多重指标，且对每个$i$都有$\lvert J_i\rvert \leq i - 1$。$\varphi_1, \dots, \varphi_l$关于$J_1, \dots, J_l$的**广义 Wronskian**是下列行列式
$$ \det\bigl(\partial_{J_i}\varphi_\nu\bigr)_{1\leq i,\nu\leq l} . $$ {#eq:drot-wronskian}
:::

对于$k = 1$和$J_i = i - 1$，这就是单变量的 Wronskian，只差由个数导数带来的一个非零常数因子。对于多个变量，存在许多广义 Wronskian。

::: example ex:drot-wronskian-xy (多项式 1、x 和 y)
设 $k = 2$ 和 $(\varphi_1, \varphi_2, \varphi_3) = (1, x, y)$。对于 $J_1 = (0, 0)$、$J_2 = (1, 0)$ 和 $J_3 = (0, 1)$，各行是 $(1, x, y)$、$(0, 1, 0)$ 和 $(0, 0, 1)$，其行列式为 $1 \neq 0$。以 $J_2 = (1, 0)$ 和 $J_3 = (2, 0)$，最后一行是 $0$，行列式亦如此。
:::

::: lemma lem:drot-wronskian (用 Wronskian 检验线性无关性) {lean="none: Mathlib has only Polynomial.wronskian for two polynomials"}
设$K$的特征为$0$，并设$\varphi_1, \dots, \varphi_l \in K[x_1, \dots, x_k]$。那么$\varphi_1, \dots, \varphi_l$在$K$上线性无关，当且仅当它们的广义 Wronskian 中至少有一个不为$0$。
:::

罗思引理用到的是“线性无关推出某个 Wronskian 非零”这一方向。我们证明两个方向。

::: proof
*线性相关则行列式为零。* 设$\sum_\nu c_\nu\varphi_\nu = 0$，其中$c_\nu \in K$为常数，且不全为$0$。应用$\partial_J$可得：对每个$J$，都有$\sum_\nu c_\nu\partial_J\varphi_\nu = 0$。所以@eq:drot-wronskian中的各列满足这一关系，每个行列式都为$0$。

*线性无关则行列式非零。* 设$F = K(x_1, \dots, x_k)$和$\Phi = (\varphi_1, \dots, \varphi_l) \in F^l$。记$\partial_J\Phi$为各$\partial_J\varphi_\nu$构成的向量，并记$D_h = \partial/\partial x_h$，它是$F$上的导子。对每个$s \geq 0$，设$W_s \subseteq F^l$为满足$\lvert J\rvert \leq s$的向量$\partial_J\Phi$所张成的$F$-子空间。

*第一步：链式结构。* 我们有$D_h\partial_J = (j_h + 1)\partial_{J+e_h}$，其中$e_h$是第$h$个单位向量。假设$W_{s+1} = W_s$。取$\lvert J\rvert = s + 2$，并写成$J = J' + e_h$，其中$\lvert J'\rvert = s + 1$。则$\partial_{J'}\Phi = \sum_Ig_I\partial_I\Phi$，其中$g_I \in F$，且$\lvert I\rvert \leq s$，并且
$$ (j'_h + 1)\,\partial_J\Phi = D_h\partial_{J'}\Phi = \sum_I(D_hg_I)\,\partial_I\Phi + \sum_Ig_I\,(i_h + 1)\,\partial_{I+e_h}\Phi . $$
第一项属于$W_s$，第二项属于$W_{s+1} = W_s$。因为$j'_h + 1 \neq 0$在$K$中成立，所以$\partial_J\Phi \in W_s$。于是$W_{s+2} = W_{s+1}$：链$W_0 \subseteq W_1 \subseteq \dots$从第一个不再增长的$s$起保持不变。由于$\dim W_0 = 1$，在链停止前一直有$\dim W_s \geq s + 1$。设$W$为最终空间，它由所有$\partial_J\Phi$张成。

*第二步：$W = F^l$.* 假设不成立。那么所有满足$g \in F^l$且对任意$J$都有$\sum_\nu g_\nu\partial_J\varphi_\nu = 0$的向量构成的空间$V$不是$0$。该空间对每个$D_h$封闭：将$D_h$应用于$J$的关系，并利用$J + e_h$的关系得到$\sum_\nu(D_hg_\nu)\,\partial_J\varphi_\nu = -\sum_\nu g_\nu\,(j_h + 1)\,\partial_{J+e_h}\varphi_\nu = 0$。选取$g \in V$、$g \neq 0$，其非零坐标个数最少，将其除以其中一个分量，使得$g_\mu = 1$成立。则$D_hg \in V$在$\mu$处有坐标$D_h1 = 0$，且在$g$无非零坐标的位置上也无非零坐标。由$g$的选择可知，对所有$h$都有$D_hg = 0$。

*第三步：常数。* 一个有理函数 $g_\nu \in F$，在所有 $D_hg_\nu = 0$ 上满足 $h$，属于 $K$。写出 $L = K(x_2, \dots, x_k)$，所以 $F = L(x_1)$，并将 $g_\nu = u/v$ 表示为互素的 $u, v \in L[x_1]$，其中 $v$ 是首一多项式。则 $D_1u\cdot v = u\cdot D_1v$，所以 $v$ 整除 $u\,D_1v$，因而 $D_1v$。由于 $D_1v$ 的次数更小，故 $D_1v = 0$，在特征 $0$ 下这得到 $v = 1$。然后 $D_1u = 0$ 和 $u \in L$ 也类似处理。因此 $g_\nu \in K(x_2, \dots, x_k)$，我们继续在该域中处理 $x_2$。经过 $k$ 步后得到 $g_\nu \in K$。

所以 $g \in K^l$ 不等于 $0$，且它与 $J = 0$ 的关系是 $\sum_\nu g_\nu\varphi_\nu = 0$。这与独立性相矛盾。因此 $W = F^l$。

*第四步：行的选取。* 取$J_1 = 0$。对$s = 1, 2, \dots$，扩充列表：依次加入满足$\lvert J\rvert = s$的多重指标$J$，使列表中这些向量$\partial_J\Phi$构成$W_s$的一组基。这是可行的，因为$W_s$由$W_{s-1}$以及满足$\lvert J\rvert = s$的$\partial_J\Phi$张成。由于$W = F^l$，列表最终有$l$项。若$J_i$的阶为$s \geq 1$，那么它是在$W_{s-1}$的一组基之后加入的，所以$i > \dim W_{s-1} \geq s$。因此$\lvert J_i\rvert \leq i - 1$。向量$\partial_{J_1}\Phi, \dots, \partial_{J_l}\Phi$构成$F^l$的一组基，所以它们的行列式不为$0$。
:::

在一元情况下，证明选取了$J_i = i - 1$，因此独立多项式的普通韦朗斯基行列式不是$0$。步骤1和步骤3使用了特征$0$，而在特征$p$下，该引理失效（@exr:drot-char-p）。

## 定理的陈述

我们沿用施密特著作@schmidt1980第五章中的证明，但使用自己的常数。

::: theorem thm:drot-roth-lemma (罗思引理) {lean="none: Mathlib has no generalized Wronskians"}
设$m \geq 1$，设$\omega$是实数，设$d_1, \dots, d_m$是正整数，设$p_1/q_1, \dots, p_m/q_m$为最简分数，且$q_h \geq 1$。设$P \in \mathbb{Z}[x_1, \dots, x_m]$和$P \neq 0$关于$x_h$的次数不超过$d_h$。假设

1. $0 < \omega \leq 10^{-2^{m-1}}$;
2. 对$1 \leq h < m$有$d_{h+1} \leq \omega d_h$；
3. 对$1 \leq h \leq m$都有$q_h^{d_h} \geq q_1^{d_1}$，并且$q_1^\omega \geq 64$；
4. $H(P) \leq q_1^{\omega d_1}$.

则$P$在$r = (p_1/q_1, \dots, p_m/q_m)$处、以权重$1/d_1, \dots, 1/d_m$计的指数满足
$$ \operatorname{ind}P \leq 10\,\omega^{2^{1-m}} . $$ {#eq:drot-roth-lemma}
:::

这是**罗思引理**。由假设1，@eq:drot-roth-lemma的右边至多为$1$。假设2（次数迅速下降）不可省略：$(x_1 - x_2)^d$在$d_1 = d_2 = d$时，在$(\frac pq, \frac pq)$处的指数为$1$，且系数很小（@exr:drot-decreasing-degrees）。

## 证明

证明对$m$用归纳法，@fig:drot-induction展示了其中一步。

::: figure fig:drot-induction {fig=t8-drot-induction width=0.95}
罗思引理中归纳的一步。将$P$分解后，其韦朗斯基行列式$W$等于乘积$U(x_1, \dots, x_{m-1})V(x_m)$（相差一个常数）。对$m - 1$个变量的引理给出$U$的指数上界，高斯引理给出$V$的指数上界。$P$的指数从下方给出$W$的指数下界。
:::

::: proof
*$m = 1$的情形。* 设$k$为$P$在$p_1/q_1$处零点的阶数，于是$\operatorname{ind}P = k/d_1$。多项式$(q_1x - p_1)^k$在$\mathbb{Q}[x]$中整除$P$。它是本原的，因为$\gcd(p_1, q_1) = 1$，而本原多项式的幂仍是本原的（@thm:pring-gauss-lemma）。所以它在$\mathbb{Z}[x]$中整除$P$（@lem:pring-divides-primitive），并且$q_1^k$整除$P$的首项系数。因此$q_1^k \leq H(P) \leq q_1^{\omega d_1}$。由$q_1 \geq 64^{1/\omega} > 1$得$k \leq \omega d_1$，于是$\operatorname{ind}P \leq \omega \leq 10\omega$。

*归纳步骤。* 设$m \geq 2$，并假设引理对$m - 1$个变量成立。设$\theta = \operatorname{ind}P$在$r$处成立。记$x' = (x_1, \dots, x_{m-1})$，$D = d_1 + \dots + d_m$，$\partial_m^{(k)}$为关于$x_m$的$k$阶除法导数。

第一步：分解。写出$P = \sum_{k=0}^{d_m}P_k(x')x_m^k$。设$l$为$\mathbb{Q}$-span的$P_0, \dots, P_{d_m}$的维数，并选取$P_k$中的一个基$\varphi_1, \dots, \varphi_l$。每个$P_k$都是$\sum_\nu b_{k\nu}\varphi_\nu$的有理组合，且
$$ P = \sum_{\nu=1}^l\varphi_\nu(x')\,\psi_\nu(x_m), \qquad \psi_\nu = \sum_{k=0}^{d_m}b_{k\nu}x_m^k . $$ {#eq:drot-split}
这里$1 \leq l \leq d_m + 1$，$\varphi_\nu$的系数是整数，在$x_h$中的次数至多为$d_h$，且在$\mathbb{Q}$上线性无关。矩阵$(b_{k\nu})$的秩为$l$，因为$P_k$张成一个$l$维空间，所以$\psi_\nu$也线性无关。

*第二步：韦朗斯基行列式。* 由@lem:drot-wronskian，存在$m - 1$个变量中的多重指标$J_1, \dots, J_l$，满足$\lvert J_i\rvert \leq i - 1$和$U_0 = \det\bigl(\partial_{J_i}\varphi_\nu\bigr)_{i,\nu} \neq 0$；在单个变量中，存在$V_0 = \det\bigl(\partial_m^{(k-1)}\psi_\nu\bigr)_{\nu,k} \neq 0$。令
$$ W = \det\bigl(\partial_{J_i}\partial_m^{(k-1)}P\bigr)_{1\leq i,k\leq l} . $$ {#eq:drot-w}
由@eq:drot-split，该矩阵是两个矩阵的乘积，且$W = U_0V_0 \neq 0$。

*第三步：整因子。* 有$W \in \mathbb{Z}[x]$。把$U_0 = uU$和$V_0 = vV$写成$u, v$乘以本原多项式$U \in \mathbb{Z}[x']$、$V \in \mathbb{Z}[x_m]$，即系数为互素的整数。由于变量互不相交，$UV$的系数是$U$的一个系数与$V$的一个系数之积。若一个素数整除所有这些乘积，则它整除$U$的所有系数，或整除$V$的所有系数。所以$UV$是本原的。又因$W = uv\,UV$的系数是整数，$uv$是非零整数。因此$H(U)\,H(V) = H(UV) \leq H(W)$。

*第四步：$W$的大小。* @eq:drot-w的每个元素在$x_h$中的次数至多为$d_h$，所以至多含$2^D$个单项式。由@eq:drot-divided-monomial的第二个结论，其系数至多为$2^DH(P)$。对多项式$A$和$B$，若$A$有$a$个单项式，则$H(AB) \leq aH(A)H(B)$。因此，行列式中的$l!$个乘积各自$2^{D(l-1)}(2^DH(P))^l$的系数至多为该值。结合$l! \leq l^l \leq (d_m + 1)^l \leq 2^{Dl}$，
$$ H(W) \leq l!\,2^{D(l-1)}\,2^{Dl}H(P)^l \leq \bigl(8^DH(P)\bigr)^l . $$
由假设2，$D \leq d_1(1 + \omega + \omega^2 + \dots) \leq 2d_1$，所以由假设3得$8^D \leq 64^{d_1} \leq q_1^{\omega d_1}$。再由假设4，$H(W) \leq q_1^{2\omega ld_1}$。

*第五步：用归纳法求$U$的指数。* 多项式$U \neq 0$的系数为整数，对$h < m$中的每个变量$x_h$，其次数至多为$ld_h$，因为$U_0$的每个元素的次数至多为$d_h$。对$m - 1$个变量应用引理，取次数为$d'_h = ld_h$、项数为$\omega' = 2\omega$、分数为$p_1/q_1, \dots, p_{m-1}/q_{m-1}$。其假设均成立：

1. $\omega' \leq 2\cdot10^{-2^{m-1}} \leq 10^{-2^{m-2}}$，因为$2 \leq 10^{2^{m-2}}$；
2. $d'_{h+1} \leq \omega ld_h \leq \omega'd'_h$;
3. $q_h^{d'_h} = (q_h^{d_h})^l \geq (q_1^{d_1})^l = q_1^{d'_1}$，且$q_1^{\omega'} \geq q_1^\omega \geq 64$；
4. $H(U) \leq H(W) \leq q_1^{2\omega ld_1} = q_1^{\omega'd'_1}$，由第三步和第四步。

所以$U$以权重$1/(ld_h)$计的指数至多为$10(2\omega)^{2^{2-m}}$。以权重$1/d_h$计时，每个权重都增大为原来的$l$倍，且$\operatorname{ind}U \leq 10\,l\,(2\omega)^{2^{2-m}}$。

*第六步：$V$的指数。* 多项式$V \in \mathbb{Z}[x_m]$不是$0$。设$k$为它在$p_m/q_m$处零点的阶数。与$m = 1$的情形一样，由第三步、第四步和假设3得$q_m^k \leq H(V) \leq q_1^{2\omega ld_1} \leq q_m^{2\omega ld_m}$。所以$k \leq 2\omega ld_m$，再取权重$1/d_m$得$\operatorname{ind}V \leq 2\omega l$。

*第七步：求$W$的指数下界。* 次数递减，所以对$h < m$有$d_h \geq d_{m-1}$，且$J_i$的权重至多为$\lvert J_i\rvert/d_{m-1} \leq (i - 1)/d_{m-1}$。由@prop:drot-index-rules的规则3，@eq:drot-w中$(i, k)$位置的元素指数至少为$\max(0, \theta - \frac{k-1}{d_m}) - \frac{i-1}{d_{m-1}}$。行列式的每一项从每行、每列各取一个元素。由规则1和规则2，
$$ \operatorname{ind}W \geq \sum_{k=0}^{l-1}\max\Bigl(0, \theta - \frac k{d_m}\Bigr) - \frac{l(l-1)}{2d_{m-1}} . $$
最后一项至多为$\frac{l\,d_m}{2d_{m-1}} \leq \frac{l\omega}2$，因为$l - 1 \leq d_m \leq \omega d_{m-1}$。可以假设$\theta > 0$，因为$\theta = 0$时无需证明。对和$s$，记$d = d_m$，分两种情况。若$\theta d \geq l - 1$，则所有项均为$\theta - k/d$，且$s = l\theta - \frac{l(l-1)}{2d} \geq \frac{l\theta}2$。若$\theta d < l - 1$，令$K = \lfloor\theta d\rfloor$。非零项满足$k \leq K$，且$s = (K + 1)(\theta - \frac K{2d}) \geq (K + 1)\frac\theta2 > \frac{\theta^2d}2 \geq \frac{l\theta^2}4$，因为$K \leq \theta d < K + 1$和$l \leq d + 1 \leq 2d$。两种情况下都有$s \geq \frac l4\min(\theta, \theta^2)$，且
$$ \operatorname{ind}W \geq \frac l4\min(\theta, \theta^2) - \frac{l\omega}2 . $$ {#eq:drot-ind-w}

*第八步：收尾。* 由规则2，$\operatorname{ind}W = \operatorname{ind}U + \operatorname{ind}V$，因为$uv$是非零常数。由第五步、第六步和@eq:drot-ind-w，除以$\frac l4$后，
$$ \min(\theta, \theta^2) \leq 40\,(2\omega)^{2^{2-m}} + 8\omega + 2\omega \leq 80\,\omega^{2^{2-m}} + 10\,\omega^{2^{2-m}} = 90\,\omega^{2^{2-m}} . $$
这里$2^{2^{2-m}} \leq 2$，且$\omega \leq \omega^{2^{2-m}}$，因为$\omega < 1$和$2^{2-m} \leq 1$。由假设1，$\omega^{2^{2-m}} = (\omega^{2^{1-m}})^2 \leq \frac1{100}$，所以右边至多为$0.9$。若$\theta \geq 1$，左边将为$\theta \geq 1$。所以$\theta < 1$，左边是$\theta^2$，且$\theta \leq \sqrt{90}\,\omega^{2^{1-m}} < 10\,\omega^{2^{1-m}}$。这正是$m$个变量时的@eq:drot-roth-lemma。
:::

每一步最后都要开平方，这迫使假设1中的$\omega$只能取一定的大小。对于$m = 139$，即二次无理数的计数引理的成立值，取$\varepsilon = \frac1{10}$，这个大小是$10^{-2^{138}}$。第8.7节中对该引理取$\frac\varepsilon{12}$，因此其$m$大得多。所以该证明需要的分母远超任何实际计算所能达到的大小。

::: check chk:drot-lemma
1. 求$1$、$x$和$x^2 + y$在$\mathbb{Q}[x, y]$中的非零广义韦朗斯基行列式。
2. 在第一步中，令$P = x_1x_2 + x_1 + 2x_2 + 2$。求$l$，以及$\varphi_\nu$和$\psi_\nu$。
3. 对于$m = 2$，假设1允许的最大$\omega$是多少？@eq:drot-roth-lemma对此给出了什么结果？
:::
