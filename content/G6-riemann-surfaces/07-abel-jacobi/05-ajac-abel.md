---
title: 阿贝尔定理
---

一个次数为$0$的除子是主除子当且仅当它在雅可比簇中的像为$0$。其中一个方向通过用$t$移动次数为$f - t$的除子来证明。另一个方向则从路径构造函数。

## 一个纤维上的求和

设$f$是$X$上的非常值亚纯函数，次数为$d$，即次数为$d$的全纯映射$f \colon X \to \mathbb{P}^1$（见@prop:rsurf-meromorphic-maps、@thm:brc-degree）。对$t \in \mathbb{P}^1$，设$f^*[t]$是$t$上方各点构成的除子，各点计重数。它是次数$d$的有效除子，且$\operatorname{div} f = f^*[0] - f^*[\infty]$成立。@fig:ajac-trace展示了这$d$个点如何随$t$移动。

::: figure fig:ajac-trace {fig=g6-ajac-trace width=0.95}
平方环面上次数为$3$的函数$f = \wp'$的除子$f^*[t]$。（a）$t$的值沿平面中的一条路径从圆点走到箭头。（b）$f^*[t]$中的三个点在环面上沿各自的曲线移动。虚线曲线从正方形右侧离开，又从左侧返回。无论何时，它们在环面的群中的和都是$0$。
:::

::: proposition prop:ajac-trace (纤维上的和为常数) {lean="none: the proof uses the Abel-Jacobi map and the degree of a holomorphic map, which Mathlib does not have"}
对$X$上的非常值亚纯函数$f$，点$A(f^*[t]) \in \operatorname{Jac} X$对所有$t \in \mathbb{P}^1$都相同。
:::

::: proof
设$\Phi(t) = A(f^*[t])$。

*连续性。* 设$t_0 \in \mathbb{P}^1$，并设$p_1, \dots, p_r$是$t_0$上方的点，重数为$m_1, \dots, m_r$。由@thm:rsurf-local-normal-form知，存在互不相交的小圆盘$U_i$，分别以$p_i$为中心，使得在$p_i$和$t_0$附近的坐标图中，$f$是$w \mapsto w^{m_i}$。对$t_0$附近的$t \neq t_0$，圆盘$U_i$中恰好有$m_i$个$t$上方的点，每个点的重数为$1$。这些点共$\sum_i m_i = d$个，所以没有别的点。当$t \to t_0$时，$U_i$中的这$m_i$个点趋于$p_i$。由于$A$连续，$\Phi(t) \to \sum_i m_i A(p_i) = \Phi(t_0)$。

*全纯性。* 若$t_0$不是分支点，则所有$m_i$都等于$1$，且在$t_0$附近，$t$上方的点是$g_1(t), \dots, g_d(t)$，其全纯逆为$g_i$是$f$的逆。因此$\Phi = \sum_i A \circ g_i$在$t_0$附近全纯。分支点只有有限个。在分支点$t_0$附近，连续映射$\Phi$的值落在一个小球内，该小球是$\operatorname{Jac} X$的一个坐标图。在这个坐标图中，$\Phi$是$g$个连续函数组成的向量，这些函数在$t \neq t_0$上全纯。由@thm:laur-riemann-removable知，它们在$t_0$处也全纯。

*提升。* $\mathbb{P}^1$是单连通的，且$\mathbb{C}^g \to \operatorname{Jac} X$是覆叠映射。由@cor:covr-simply-connected-lift知，映射$\Phi$可提升为连续映射$\tilde\Phi \colon \mathbb{P}^1 \to \mathbb{C}^g$；它全纯，因为覆叠映射局部双全纯。由@thm:rsurf-compact-constant知，它的$g$个分量都是常数。
:::

所以$A(\operatorname{div} f) = A(f^*[0]) - A(f^*[\infty]) = 0$。用积分的语言说：若$\gamma_1, \dots, \gamma_d$是从$f$的极点到零点的路径，则对每个$\omega \in \Omega(X)$，$\sum_k \int_{\gamma_k} \omega$是$\omega$的周期。

## 几乎全纯的函数

另一个方向，我们先构造一个零点和极点都正确的光滑函数，再修正它。这是 Forster@forster1981的方法。

::: lemma lem:ajac-weak-solution (一条路径的光滑函数) {lean="none: the proof builds a smooth function with given logarithmic jumps along a path from cutoff functions in charts, and Mathlib has no such construction"}
设$\gamma$是$X$上从$q$到$p$的一条路径。存在一个光滑函数$\psi \colon X \setminus \{p, q\} \to \mathbb{C} \setminus \{0\}$，具有这些性质。

1. 若$p \neq q$，且$z$是$p$或$q$处的坐标图，在那里取值为$0$，则$p$附近$\psi = z u$，$q$附近$\psi = z^{-1} u$，其中$u$光滑且不为$0$。若$p = q$，则$\psi$可延拓为$X$上的无零点光滑函数。
2. 形式$\bar\partial \psi / \psi$可延拓为$X$上类型为$(0, 1)$的光滑形式，且对每个$\omega \in \Omega(X)$，
$$ \int_X \frac{\bar\partial \psi}{\psi} \wedge \omega = 2 \pi i \int_\gamma \omega . $$ {#eq:ajac-weak-integral}
:::

::: proof
*圆盘中的路径。* 设$\gamma$位于一个坐标图圆盘$U$内，该坐标图将它映到$|z| < 1$上。记$p$和$q$也为$z$的值，并选$r < 1$满足$|p|, |q| < r$。对$|z| > r$，函数$\ell(z) = \operatorname{Log}(1 - p/z) - \operatorname{Log}(1 - q/z)$全纯，且$e^{\ell(z)} = (z - p)/(z - q)$。设$\chi$为$U$上的光滑函数，满足：对$|z| \leq r'$，$\chi = 1$；对$|z| \geq r''$，$\chi = 0$，其中$r < r' < r'' < 1$。令
$$ \psi = \frac{z - p}{z - q} \ \text{ for } |z| \leq r' , \qquad \psi = e^{\chi \ell} \ \text{ for } r < |z| < 1 , \qquad \psi = 1 \ \text{ outside } U . $$ {#eq:ajac-weak-psi}
各部分在重叠处一致。性质 1 由第一部分即可看出，其中$\psi$亚纯。因此$\bar\partial \psi = 0$在那里成立，且在$p$和$q$处按$0$延拓后，$\bar\partial\psi/\psi$光滑。

设$\omega = dF$在$U$上成立，且$F$全纯。形式$\partial\psi/\psi \wedge \omega$为$0$，因为两个因子都是类型$(1, 0)$。故因为$d\psi/\psi$闭，$\frac{\bar\partial \psi}{\psi} \wedge \omega = \frac{d\psi}{\psi} \wedge dF = - d\big( F \, \frac{d\psi}{\psi} \big)$在$U \setminus \{p, q\}$上成立。在$U$上积分，挖去$p$和$q$周围的两个小圆盘。该形式在$U$的边界附近为$0$；作为边界的一部分，$p$和$q$周围的圆周取顺时针方向。若$p \neq q$，结果是$F \, d\psi/\psi$在两个小逆时针圆周上积分的极限。由于那里有$d\psi/\psi = \frac{dz}{z - p} - \frac{dz}{z - q}$，极限为$2 \pi i (F(p) - F(q)) = 2 \pi i \int_\gamma \omega$。若$p = q$，则$\psi = 1$，两边都是$0$。

*一般路径。* 把$\gamma$分成路径$\gamma_1, \dots, \gamma_m$，每条都在一个坐标图圆盘内，并设$\psi$是它们对应的函数$\psi_1, \dots, \psi_m$的乘积。相邻两段之间的点给出一个因子$z u$和一个因子$z^{-1} u'$，其中$u, u'$光滑且不为$0$。在那里，$\psi$可延拓为不为$0$的光滑函数。若$\gamma$闭，在$p = q$处也一样。形式$\bar\partial\psi_k/\psi_k$和积分都相加，所以性质 2 成立。
:::

## 定理

::: theorem thm:ajac-abel (阿贝尔定理) {lean="none: the proof needs the Abel-Jacobi map and the Hodge decomposition, which Mathlib does not have"}
设$D$是紧黎曼曲面$X$上次数为$0$的除子。存在$X$上的亚纯函数$f$使$\operatorname{div} f = D$成立，当且仅当$A(D) = 0$在$\operatorname{Jac} X$中成立。
:::

这是**紧黎曼曲面的阿贝尔定理**。

::: proof
*必要性。* 如果$f$为常数，则$D = 0$和$A(D) = 0$成立。若不然，使用@prop:ajac-trace处理$t = 0$和$t = \infty$。

充分性。设 $A(D) = 0$。

*第 1 步：不含积分的路径。* 写$D = \sum_{k=1}^n (p_k - q_k)$，并选择从$q_k$到$p_k$的路径$\gamma_k$。由@eq:ajac-chain知$\sum_k \Pi(\gamma_k) \in \Lambda$。因此存在类$c \in H_1(X, \mathbb{Z})$使$\sum_k \Pi(\gamma_k) = \Pi(c)$成立。由于$X$连通，$- c$是闭路径$\gamma_0$的类。于是
$$ \sum_{k=0}^n \int_{\gamma_k} \omega = 0 \qquad \text{for all } \omega \in \Omega(X) , $$ {#eq:ajac-zero-integrals}
先对基$\omega_1, \dots, \omega_g$验证，再由线性性推广到所有$\omega$。

*第2步：光滑解。* 设$\psi$为函数@lem:ajac-weak-solution在$\gamma_0, \dots, \gamma_n$上的乘积。在具有坐标图$z$的点$p$附近，$z(p) = 0$是$z^{D(p)} u$，且具有$u$阶光滑性，并非$0$。形式$\eta = \bar\partial\psi/\psi$在$X$上是光滑的，由@eq:ajac-weak-integral和@eq:ajac-zero-integrals可知，$\int_X \eta \wedge \omega = 0$对所有$\omega \in \Omega(X)$成立。

*第 3 步：修正。* 由@cor:hodg-dbar知，存在$X$上的光滑函数$G$使$\bar\partial G = \eta$。令$f = e^{-G} \psi$。在$D$的支集外，这个函数光滑且不为$0$，并且$\bar\partial f = e^{-G} (\bar\partial\psi - \psi \, \bar\partial G) = 0$成立，所以在那里$f$全纯。在支集内一点$p$附近，$z^{-D(p)} f = e^{-G} u$有界，且当$z \neq 0$时全纯，所以由@thm:laur-riemann-removable知它在$p$处全纯。它在$p$处不为$0$。因此$f$在$p$处的阶为$D(p)$，且$\operatorname{div} f = D$。
:::

格在第 1 步中起作用：路径$\gamma_0$改变$\psi$，而除子不变。一个较早的充分性证明取一个第三类微分，其留数为$D(p)$（见@thm:hodg-singularities），再修正它的周期，使它成为$df/f$（见@eq:sdf-residue-log）。@exr:ajac-reciprocity给出了这个证明。

::: example ex:ajac-abel-torus (两种情形)
1. 在$\mathbb{P}^1$上，雅可比为一个点，且每个次数为$0$的除子是主除子。在$\mathbb{C}/\Lambda$上，该定理是@prop:divl-torus-classes。
2. 在$y^2 = x^5 - 1$上，以$w_k = (\zeta^k, 0)$为零点的函数$y$，其除子为$w_0 + \dots + w_4 - 5\infty$，得到$A(w_0) + \dots + A(w_4) = 0$。对于五个点的任何非空真子集$S$，均不成立$0$。若$\sum_{k \in S} A(w_k) = 0$且$m = |S|$，则存在函数$f$，其除子为$\sum_{k \in S} w_k - m \infty$。由$m \leq 2$可知，它属于$L(2\infty)$。微分$dx/y$的除子为$2\infty$，因此$l(2\infty) = l(K) = 2$，且$1, x$构成一组基。因此对某个$c$，$f$是$x - c$的倍数。其零点要么是一个分支点，计重数两次；要么是两个非分支点，因此不是$S$。对于$m = 3, 4$，取$S$的补集，因为五个点的总和为$0$。
:::

## 嵌入

::: theorem thm:ajac-embedding (阿贝尔-雅可比嵌入) {lean="none: the proof uses the theorem of Abel on compact surfaces, which Mathlib does not have"}
设$X$为一个亏格为$g \geq 1$的紧黎曼面。阿贝尔-雅可比映射$A \colon X \to \operatorname{Jac} X$是一个单射全纯浸入，并且它是其像集上的同胚。
:::

::: proof
假设$A(p) = A(q)$且$p \neq q$。则$A(p - q) = 0$，由@thm:ajac-abel知存在函数$f$，满足$\operatorname{div} f = p - q$。它只有一个极点，阶数为$1$，所以由@cor:brc-simple-pole知$X$与$\mathbb{P}^1$双全纯。这与$g \geq 1$矛盾。因此$A$是单射。由@eq:ajac-derivative知它是浸入。从紧空间到豪斯多夫空间的连续单射是其像上的同胚（@thm:tcpt-homeomorphism）。
:::

::: check chk:ajac-abel
1. 设$X = \mathbb{C}/\Lambda$和$f = \wp$。用直接方法验证@prop:ajac-trace对$f$成立。
2. 在证明@thm:ajac-abel的第2步中，如果省略路径$\gamma_0$，会使得$\psi$的哪个性质失效？
3. 在亏格为$g \geq 1$的曲面上，设$D = 2p - 2q$，且满足$p \neq q$与$A(D) = 0$。关于定理中函数$f$的次数，以及当$g \geq 2$成立时的$X$，你能说些什么？
:::
