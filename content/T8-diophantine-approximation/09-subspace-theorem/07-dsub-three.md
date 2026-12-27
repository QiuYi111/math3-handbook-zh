---
title: 三个变量的证明
---

首先证明：第一个$n - 1$最小值对应的超平面$S(Q)$只取有限多个值。接着用两个工具处理只有$\lambda_1(Q)$较小的情况。

## 倒数第二个最小值

::: theorem thm:dsub-penultimate (施密特关于倒数第二个最小值的定理) {lean="none: rests on Roth's lemma, which is not in Mathlib"}
设$n \geq 2$。$L_1, \dots, L_n$是实代数系数的线性无关形式，满足$c \in \mathbb{R}^n$、$\sum c_i = 0$以及$\delta > 0$。存在有限多个超平面以及$Q_0$，使得对每个满足$\lambda_{n-1}(Q) \leq Q^{-\delta}$的$Q \geq Q_0$，都有$\lambda_{n-1}(Q) < \lambda_n(Q)$，并且$S(Q)$是这些超平面之一。
:::

若$\lambda_{n-1} < \lambda_n$，则$S(Q)$不依赖于$v_j$的选取：由@prop:dgeo-minima-attained，它是所有满足$\lvert x\rvert_{\Pi_c(Q)} < \lambda_n(Q)$的整数点$x$的张成空间。

::: proof
通过@sec:dsub-parametric末尾的缩放，我们可以假设$\lvert c_i\rvert \leq 1$和$\delta \leq 1$。由于$\lambda_1 \cdots \lambda_{n-1} \leq Q^{-(n-1)\delta}$，@eq:dsub-product在大$Q$时给出$\lambda_n(Q) \geq (\lvert D\rvert/n!)\,Q^{(n-1)\delta} > 1 > \lambda_{n-1}(Q)$。

若$V(I) \neq 0$，则@prop:dsub-dichotomy的第1部分对所有大的$Q$给出一个超平面。设$V(I) = 0$，并假设由所有满足$\lambda_{n-1}(Q) \leq Q^{-\delta}$的$Q$组成的集合$\mathcal{Q}$无界。我们导出矛盾，因此$\mathcal{Q}$有界，定理以$Q_0$为上界成立。设$C$和$C'$分别为@prop:dsub-polynomial和@lem:dsub-vanishing中的常数，它们只依赖于这些形式和$\delta$。记$H_h = \lvert N(Q_h)\rvert$。由@prop:dsub-dichotomy，对大的$Q \in \mathcal{Q}$有$Q^{\gamma/2} \leq \lvert N(Q)\rvert \leq Q^n$，其中$\gamma = (n - 1)\delta/(2d)$。

这些数字是按此顺序选取的。每一次选择仅依赖于前面的选择。

1. $\varepsilon = \delta/(4n)$ 和 $\rho = 2n^2/\gamma$。
2. 一个整数 $m \geq nd\rho/(2\varepsilon^2)$。
3. $\theta = \delta m/(8\rho)$和$\omega = \min(10^{-2^{m-1}}, (\theta/20)^{2^{m-1}})$。然后$10\,\omega^{2^{1-m}} \leq \theta/2$。
4. 取$Q_1 \in \mathcal{Q}$充分大，使得对所有满足$Q \geq Q_1$的$Q \in \mathcal{Q}$，都有$Q_1 > C'$、$H_1^{\omega/(n-1)} \geq \max(64, C^2)$和$Q^{\gamma/2} \leq \lvert N(Q)\rvert \leq Q^n$。
5. 对于$h = 1, \dots, m - 1$，是一个具有$Q_{h+1} \geq Q_h$和$H_{h+1} \geq H_h^{2(n-1)/\omega}$的数$Q_{h+1} \in \mathcal{Q}$。它存在，因为$H(S(Q)) \geq Q^\gamma$在$\mathcal{Q}$上无界。
6. 取整数$r_1$，满足$\omega r_1\log H_1 \geq 2\log H_m$，且对$h \geq 2$有$r_h = \lceil(n - 1)r_1\log H_1/\log H_h\rceil$。
7. 由@prop:dsub-polynomial得到的这些$m$、$r$、$\varepsilon$、$\rho$和$Q_1, \dots, Q_m$的多项式$P$。

我们按编号步骤检验假设。

*步骤1：次数。* 由步骤6得$\log H_h \leq \log H_m \leq \frac\omega2r_1\log H_1$。所以$r_h\log H_h$介于$(n - 1)r_1\log H_1$和$nr_1\log H_1$之间。又$r_h \geq (n - 1)r_1\log H_1/\log H_m \geq 2/\omega$。结合步骤5，
$$ r_{h+1} \leq \frac{(n-1)r_1\log H_1}{\log H_{h+1}} + 1 \leq \frac\omega{2(n-1)}\cdot\frac{(n-1)r_1\log H_1}{\log H_h} + 1 \leq \frac\omega2r_h + 1 \leq \omega r_h . $$
对于$h \geq 2$，中间的分数至多为$r_h$，而对于$h = 1$，它等于$(n - 1)r_1$。最后一步使用了$r_h \geq 2/\omega$，且$r_1 \geq 2/\omega$在第6步成立。这是@thm:dsub-roth-lemma的假设2，且$\sum r_h \leq 2r_1$。

*步骤2：比值$\rho$。* 由于$\frac\gamma2\log Q_h \leq \log H_h \leq n\log Q_h$，步骤1（对$h = 1$则是定义）给出$E_h = r_h\log Q_h$介于$r_1\log H_1/n$和$(2n/\gamma)r_1\log H_1$之间，对所有$h$成立。所以$\beta_h \leq 2n^2/\gamma = \rho$，正如@sec:dsub-index所假设的，而由列表中步骤2的条件，@prop:dsub-polynomial适用。

*步骤3：消失。* 所有$Q_h$都属于$\mathcal{Q}$，且满足$Q_h \geq Q_1 > C'$和$\varepsilon = \delta/(4n)$。因此由@lem:dsub-vanishing，$P$沿$S(Q_1) \times \dots \times S(Q_m)$的指标至少为$\theta$。

*步骤4：罗特定理引理。* @thm:dsub-roth-lemma的假设1由列表中的步骤3成立，假设2由步骤1成立。假设3由步骤6和列表中的步骤4成立。假设4成立，因为$H(P) \leq C^{\sum r_h} \leq C^{2r_1} \leq H_1^{\omega r_1/(n-1)}$。因此指标至多为$10\,\omega^{2^{1-m}} \leq \theta/2$。

第3步和第4步互相矛盾。
:::

该定理对每个$n$成立。它不给出@thm:dsub-parametric对$n \geq 3$的结论，因为一个解只使$\lambda_1(Q)$变小。

## 达文波特引理

下一个引理通过在某个方向上压缩区域来增大小而不是初始最小值。@fig:dsub-davenport展示了两个型的情形。

::: figure fig:dsub-davenport {fig=t8-dsub-davenport width=0.95}
坐标为$u_1 = L_1$和$u_2 = L_2$的格$\{(q, q\sqrt2 - p)\}$，框$\lvert u_1\rvert \leq A_1$、$\lvert u_2\rvert \leq A_2$（左），以及将$R = 3$除以$A_2$后的框（右）。$v_1$的范数增大$R$倍，而第二最小值只增大大约一个有界因子。
:::

::: lemma lem:dsub-davenport (达文波特引理) {lean="none: Mathlib has no successive minima of a lattice"}
设$K$为$k = 1, \dots, n$上的区域$\lvert L_k(x)\rvert \leq A_k$，其最小值为$\lambda_1, \dots, \lambda_n$（对应$\mathbb{Z}^n$），并设$v_1$达到$\lambda_1$。选取$k$满足$\lvert L_k(v_1)\rvert = \lambda_1A_k$。设$R \geq 1$满足$R\lambda_1 \leq \lambda_2$，令$K'$为把$A_k$换成$A_k/R$后的区域，其最小值为$\nu_j$。则
$$ \nu_1 = R\lambda_1 , \qquad \lambda_j \leq \nu_j \leq \frac{C_n\,n!}{2^n}\,\lambda_j \quad (j = 2, \dots, n) . $$
对于$n = 3$，常数是$\frac34C_3 = 59.54\ldots$。
:::

::: proof
$K'$的范数是$\lvert x\rvert_{K'} = \max(R\lvert L_k(x)\rvert/A_k, \max_{l\neq k}\lvert L_l(x)\rvert/A_l)$。所以$\lvert x\rvert_K \leq \lvert x\rvert_{K'} \leq R\lvert x\rvert_K$，且$\lambda_j \leq \nu_j$对所有$j$成立。

*第一最小值。* 有$\lvert v_1\rvert_{K'} = \max(R\lambda_1, \text{terms} \leq \lambda_1) = R\lambda_1$。向量$v_1$是本原的，否则存在整数$t \geq 2$使$v_1/t$更短。因此，直线$v_1$上的整数点$x \neq 0$是$tv_1$（即$\lvert t\rvert \geq 1$倍）且满足$\lvert x\rvert_{K'} \geq R\lambda_1$。不在该直线上的点$x$由@prop:dgeo-minima-attained有$\lvert x\rvert_{K'} \geq \lvert x\rvert_K \geq \lambda_2 \geq R\lambda_1$。所以$\nu_1 = R\lambda_1$。

*其余最小值。* $\operatorname{vol}K' = \operatorname{vol}K/R$。对$K'$有@cor:dgeo-second-general，再由@thm:dgeo-second-theorem的第1部分对$K$得到
$$ \nu_1\cdots\nu_n \leq \frac{C_nR}{\operatorname{vol}K} \leq \frac{C_n\,n!}{2^n}\,R\,\lambda_1\cdots\lambda_n . $$
除以$\nu_1 = R\lambda_1$。满足$j \geq 2$的每个因子$\nu_j/\lambda_j$都至少为$1$，所以每个因子至多是乘积$\prod_{j\geq2}\nu_j/\lambda_j \leq C_nn!/2^n$。
:::

一个程序在$1000$个随机格上检验了该引理（$n = 3$），每个格取$R$的三个值，介于$1$和$\lambda_2/\lambda_1$之间。最大的比值$\nu_j/\lambda_j$为$1.68\ldots$，且$\nu_1 = R\lambda_1$每次都成立。

## 三个变量

::: theorem thm:dsub-three (三变量的参数定理) {lean="none: rests on Roth's lemma, which is not in Mathlib"}
@thm:dsub-parametric对$n = 3$成立。因此@thm:dsub-subspace对$n = 3$成立。
:::

::: proof
第二句话由第一句话通过@prop:dsub-reduction得出。设$\lvert c_i\rvert \leq 1$和$\delta \leq 1$，并设$x \neq 0$为一个整数点，满足$\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$，因此$\lambda_1(Q) \leq Q^{-\delta}$。对于$\lambda_2(Q)$有三种情况。每种情况都使用@thm:dsub-penultimate处理有限多个系统，而$Q_0$是它们上界中的最大值。

*情况1：$\lambda_2 \leq Q^{-\delta/2}$.* @thm:dsub-penultimate与$\frac\delta2$使$S(Q)$落入一个有限集合中。由于$\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta} < \lambda_3(Q)$，点$x$位于$S(Q)$内。

*情况2：$Q^{-\delta/2} < \lambda_2 \leq Q^{\delta/12}$。* 这里只有$\lambda_1$很小，Davenport引理也使$\lambda_2$很小。取$R = Q^{\delta/2}$，于是$R\lambda_1 \leq Q^{-\delta/2} < \lambda_2$。设$k$如@lem:dsub-davenport中所述，并设$c'' = c + \frac\delta6(1, 1, 1) - \frac\delta2e_k$。则$\sum c''_i = 0$，且$\Pi_{c''}(Q) = Q^{\delta/6}K'$。它的极小值为$\nu''_j = Q^{-\delta/6}\nu_j$，因此当$Q$很大时，有$\nu''_1 \leq Q^{-2\delta/3}$和$\nu''_2 \leq 59.6\,Q^{-\delta/12} \leq Q^{-\delta/24}$。于是对于$c''$有@thm:dsub-penultimate，并且$\frac\delta{24}$把$\Pi_{c''}(Q)$的平面$S''(Q)$放在一个有限集合中。对每个$k$各有一个向量，共有三个向量$c''$。最后，由@eq:dsub-product得$\lvert x\rvert_{\Pi_{c''}(Q)} \leq Q^{-2\delta/3}$，而它小于$\nu''_3$。所以$x \in S''(Q)$。

*情况3：$\lambda_2 > Q^{\delta/12}$。* 这里用到对偶性，而且只在这里用到。由@eq:dsub-dual-minima（取$i = 2$），当$Q$很大时，指数为$-c$的对偶形式$L^*_i$所定义的体$\Pi^\dagger$的第二极小值为$\mu_2 \leq c(3)/\lambda_2 \leq Q^{-\delta/24}$。形式$L^*_i$的系数是实数代数数，即$M^{-\mathsf T}$的各元素。因此它们满足@thm:dsub-penultimate，并且$\frac\delta{24}$把$w_1, w_2$的平面$T(Q)$放在一个有限集合中，其中$w_j$达到$\mu_1$和$\mu_2$。现在
$$ \lvert w_j \cdot x\rvert = \Bigl\lvert\sum_iL^*_i(w_j)L_i(x)\Bigr\rvert \leq \sum_i\mu_jQ^{-c_i}\,Q^{c_i-\delta} \leq 3\mu_jQ^{-\delta} < 1 , $$
所以$w_j \cdot x = 0$对$j = 1, 2$成立。因此$x$位于直线$T(Q)^\perp$上。双体的一个平面对应于原体的一个平面，有限多个平面对应于有限多个平面，从而对应于有限多条直线。

*小 $Q$.* 对于 $Q < Q_0$我们有 $\lvert L_i(x)\rvert \leq Q_0$，所以 $x$位于有界集合中，且这些点是有限个。
:::

::: check chk:dsub-three
1. 在情况2中，检查$\sum c''_i = 0$和$\Pi_{c''}(Q) = Q^{\delta/6}K'$。
2. 为什么情况3得到的是一条渐近线，而不是一个平面？
3. 在列表的第5步中，为什么$Q_{h+1}$必须大于等于$Q_h$？
:::
