---
title: 从一种尺度到所有尺度
---

## 一个覆盖引理

测度估算考察一个立方体和一个高度。我们想把它用在各个小立方体上，高度分别取$M$、$M^2$、$M^3$等。有一个关于集合的引理把这些小立方体合在一起。

把$Q_1$切成$2^n$个相等的小立方体，再把每个小立方体切成$2^n$个相等的小立方体，依此类推。出现的所有立方体合称$Q_1$的*二进立方体*，$Q_1$本身也是其中之一。每个二进立方体$Q \ne Q_1$都由一个边长是它的两倍的立方体切出，后者是它的*前驱*。

::: lemma lem:eks-covering (前驱覆盖)
设$E \subset G \subset Q_1$可测，$0 < \delta < 1$且$|E| \le \delta$。假设对每个二进立方体$Q \ne Q_1$，只要满足$|E \cap Q| > \delta \, |Q|$，$Q$的前驱就在$G$中。则$|E| \le \delta \, |G|$。
:::

::: proof
取函数$\mathbf{1}_E$在$Q_1$上、高度为$\delta \ge |E|$的停止立方体@lem:ecz-stopping-cubes。按照其证明中的构造，它们是二进立方体$Q_1', Q_2', \dots$，彼此没有公共的内部点，且每个都从一个平均值为$\delta$或更小的立方体切出。在每个这样立方体中有$|E \cap Q_k'| > \delta \, |Q_k'|$，而在它们之外几乎处处有$\mathbf{1}_E \le \delta < 1$。所以$E$的几乎每个点都在某个这样的立方体中。其中没有一个等于$Q_1$，因为$|E| \le \delta$。所以每个都有一个前驱$P_k$。由假设$P_k \subset G$。由于$P_k$是被切出的，$\mathbf{1}_E$在它上面的平均值不超过$\delta$：$|E \cap P_k| \le \delta \, |P_k|$。

两个$P_k$可以相等，也可以一个包含另一个。只保留不被任何更大的立方体包含的那些，每个只保留一次。它们没有公共的内部点，而且仍然覆盖了$E$的几乎全部。所以
$$ |E| \le \sum_P |E \cap P| \le \delta \sum_P |P| \le \delta \, |G| . $$
:::

@fig:eks-covering展示了有三个部分的集合$E$的立方体及其前驱。

::: figure fig:eks-covering {fig=n11-eks-covering width=0.9}
取$\delta = \frac12$时的覆盖引理。（a）单位正方形中的集合$E$。（b）使$E$占一半以上的最大的二进立方体，画出其轮廓；其前驱的并集$G$用浅色表示。引理说明$|E| \le \frac12 |G|$。
:::

这个引理把关于几乎满的立方体的信息转化为增益。如果集合$E$在$Q$中稠密，那么整个前驱在更大的集合$G$中。所以$G$比$E$大一个固定倍数。

## 大值的衰减

::: theorem thm:eks-weak-harnack (弱哈纳克不等式)
存在通用常数$\varepsilon \in (0, 1)$和$C$，具有如下性质。设$R > 0$和$Q_{4 \sqrt n R}(x_0) \subset U$。设$u \in W^{2,n}_{\mathrm{loc}}(U)$，满足$u \ge 0$，且在$Q_{4 \sqrt n R}(x_0)$中几乎处处有$-A : D^2 u \ge f$，其中$f_- \in L^n(Q_{4 \sqrt n R}(x_0))$。设
$$ N = \min_{Q_{3R}(x_0)} u + R \, \lVert f_- \rVert_{L^n(Q_{4 \sqrt n R}(x_0))} . $$ {#eq:eks-n}
则对所有$t > 0$
$$ |\{ x \in Q_R(x_0) : u(x) > t \}| \le C \, |Q_R| \, \Big( \frac Nt \Big)^\varepsilon . $$ {#eq:eks-decay}
:::

::: proof
*归一化情形。* 先设$x_0 = 0$、$R = 1$、$\min_{Q_3} u \le 1$和$\lVert f_- \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0$，如@lem:eks-measure中那样。我们用归纳法证明
$$ |\{ x \in Q_1 : u(x) > M^k \}| \le (1 - \mu)^k \qquad (k = 1, 2, \dots) . $$ {#eq:eks-induction}
对$k = 1$，这由@eq:eks-measure得到。设$k \ge 2$，并假设它对$k - 1$成立。我们对以下情形使用@lem:eks-covering：
$$ E = \{ x \in Q_1 : u > M^k \} , \qquad G = \{ x \in Q_1 : u > M^{k-1} \} , \qquad \delta = 1 - \mu . $$
我们有$E \subset G$和$|E| \le |\{ x \in Q_1 : u > M \}| \le \delta$。

设$Q = Q_{2^{-i}}(y_0)$，其中$i \ge 1$，是满足$|E \cap Q| > \delta |Q|$的二进立方体，并设$P$是它的前驱。假设$P$不在$G$中，于是对某个$z \in P$有$u(z) \le M^{k-1}$。我们仔细观察$Q$。设
$$ v(y) = M^{-(k-1)} \, u(y_0 + 2^{-i} y) . $$ {#eq:eks-rescaled}
映射$y \mapsto y_0 + 2^{-i} y$把$Q_1$映到$Q$上。它把$Q_3$映到一个包含$P$的立方体，所以$\min_{Q_3} v \le 1$。它把$Q_{4 \sqrt n}$映到$Q_{4 \sqrt n}$中，因为$\frac12 + 2^{-i} \cdot 2 \sqrt n \le \frac12 + \sqrt n \le 2 \sqrt n$。所以$v$有定义，且在该处$\ge 0$。它的矩阵是$A(y_0 + 2^{-i} y)$，仍满足同样的界，右端项是$\tilde f(y) = 2^{-2i} M^{-(k-1)} f(y_0 + 2^{-i} y)$。作变量替换得
$$ \lVert \tilde f_- \rVert_{L^n(Q_{4 \sqrt n})} \le 2^{-2i} \, 2^i \, M^{-(k-1)} \lVert f_- \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0 . $$ {#eq:eks-rescaled-norm}
所以@lem:eks-measure对$v$成立，且$|\{ y \in Q_1 : v \ge M \}| \le 1 - \mu$。换回原变量，$|\{ x \in Q : u > M^k \}| \le \delta |Q|$。这与$Q$的选取矛盾，所以$P \subset G$。该引理给出$|E| \le \delta |G| \le (1 - \mu)^k$。

*一个幂。* 设$\varepsilon = - \frac{\log(1 - \mu)}{\log M}$，于是$M^{-\varepsilon} = 1 - \mu$。我们有$0 < \varepsilon \le 1$，因为$\mu \le \frac12$且$M \ge 2$。对$s \ge 1$，取满足$M^k \le s < M^{k+1}$的$k \ge 0$。则
$$ |\{ x \in Q_1 : u > s \}| \le (1 - \mu)^k = \frac{M^{-\varepsilon (k+1)}}{1 - \mu} \le 2 s^{-\varepsilon} . $$ {#eq:eks-decay-one}
对$s < 1$，右边大于$1 = |Q_1|$，所以@eq:eks-decay-one对所有$s > 0$成立。

*一般情形。* 设$N > 0$和$N' = (1 + \frac{1}{\varepsilon_0}) N$。函数$v(y) = \frac{1}{N'} u(x_0 + Ry)$满足$\min_{Q_3} v \le 1$。它的右端是$\frac{R^2}{N'} f(x_0 + Ry)$，其负部的范数是$\frac{R}{N'} \lVert f_- \rVert_{L^n(Q_{4 \sqrt n R}(x_0))} \le \varepsilon_0$。所以@eq:eks-decay-one对$v$成立。取$t = N' s$，这就是@eq:eks-decay，其中$C = 2 (1 + \frac{1}{\varepsilon_0})^\varepsilon$。如果$N = 0$，就对任意$N > 0$用同样的论证，并让它趋于$0$。
:::

在定理中，我们可以把$\varepsilon$取得更小，因为当$N > t$时，该界是平凡的。所以$\varepsilon < 1$不构成限制。证明还说明了为什么指数$n$对$f$在这里也是对的：由@eq:eks-rescaled-norm，$f$在$L^n$中的范数在小立方体上会缩小，因子是$2^{-i}$。改变尺度不会造成损失。

这个名字来自下面的形式。哈纳克不等式用$\inf u$控制$\sup u$。对超解，我们只能得到一个小幂次的平均值。由层饼公式（@prop:fub-layer-cake），对$u^q$取$q = \frac\varepsilon2$，并在$t \le N$时取$|\{ u > t \}| \le |Q_R|$，
$$ \frac{1}{|Q_R|} \int_{Q_R(x_0)} u^q \, dx \le N^q + C \int_N^\infty q \, t^{q-1} \Big( \frac Nt \Big)^{2q} dt = (1 + C) \, N^q . $$ {#eq:eks-mean}

::: example ex:eks-tiny (常数的大小)
设$n = 2$和$a_0 = a_1 = 1$。则$\alpha = 2$、$K = 20.57$和$M = 985$。在$0$处有$-\Delta \varphi = 63195$，这就是$C_\varphi$。取$C_* = \frac{4 \sqrt2}{2 \sqrt\pi} = 1.596$时，证明给出$\mu = (2 \cdot 1.596 \cdot 63195)^{-2} = 2.46 \cdot 10^{-11}$和$\varepsilon = 3.6 \cdot 10^{-12}$。对$-\Delta$和$f = 0$，一列平均值给出$\varepsilon = 1$。所以证明只说明$\varepsilon$为正，没有更多。
:::

::: example ex:eks-decay (指数必须很小)
小的$\varepsilon$不只是证明的弱点。设$n \ge 2$，设$A(x)$在$x$方向上的特征值为$a_0$，在与之正交的方向上的特征值为$a_1$。设$q = (n - 1) \frac{a_1}{a_0} - 1 > 0$和$u(x) = (|x|^2 + \delta^2)^{-q/2}$满足$\delta > 0$。$u$的二阶导数给出
$$ A : D^2 u = q \, (|x|^2 + \delta^2)^{-\frac q2 - 2} \big( (q + 2) a_0 |x|^2 - (a_0 + (n - 1) a_1) (|x|^2 + \delta^2) \big) . $$
由$(q + 2) a_0 = a_0 + (n-1) a_1$，这是负的。所以$u$是正超解，且$\min_{Q_3} u \le (\frac{9n}{4})^{-q/2}$对所有$\delta$成立。但对$\delta \to 0$和大的$t$，集合$\{ u > t \}$趋近于半径为$t^{-1/q}$的球，其测度为$\omega_n \, t^{-n/q}$。所以@eq:eks-decay只能在$\varepsilon \le \frac nq$时成立，而这个界当$\frac{a_1}{a_0} \to \infty$时趋于$0$。@fig:eks-decay展示了三种情形。
:::

::: figure fig:eks-decay {fig=n11-eks-decay width=0.8}
平面中@ex:eks-decay的函数取$a_0 = 1$、$a_1 = k$和$\delta = 0.001$时，$\{ u > t \} \cap Q_1$相对于$t$的测度。在对数尺度下斜率为$-\frac{2}{k-1}$：$k = 2$时是$-2$，$k = 3$时是$-1$，$k = 5$时是$-\frac12$。
:::

::: check chk:eks-covering
1. 在@lem:eks-covering中，设$\delta = \frac12$和$E = [0, \frac14]$，维数为$1$，用$[0, 1]$代替$Q_1$。允许的最小集合$G$是哪一个？
2. 为什么@thm:eks-weak-harnack的证明需要对所有满足相同界的矩阵使用@lem:eks-measure，而不只是对给定的$A$使用？
3. 设 $u \ge 0$ 与 $-A : D^2 u \ge 0$ 在 $Q_{4 \sqrt n}$ 和 $u(x) = 0$ 中，对于某个 $x \in Q_3$。@thm:eks-weak-harnack 对 $u$ 在 $Q_1$ 中说了什么？
:::
