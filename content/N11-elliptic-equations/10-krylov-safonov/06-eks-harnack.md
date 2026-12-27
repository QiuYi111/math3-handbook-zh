---
title: Krylov 和 Safonov 的定理
---

## 哈纳克不等式

到目前为止，$u$是一个超解。如果$u$是一个解，那么衰减性对$u$成立，而且对每个满足$\ge 0$的函数$K - u$也都成立。把两者结合起来，就能得到每一点处的界。

::: theorem thm:eks-harnack (Krylov 与 Safonov 的哈纳克不等式)
存在一个通用常数$C$，具有如下性质：设$B_{2R}(x_0) \subset U$，再设$u \in W^{2,n}_{\mathrm{loc}}(U)$在$B_{2R}(x_0)$中满足$u \ge 0$，并且在$B_{2R}(x_0)$中几乎处处满足$-A : D^2 u = f$，且$f \in L^n(B_{2R}(x_0))$。则
$$ \sup_{B_R(x_0)} u \le C \Big( \inf_{B_R(x_0)} u + R \, \lVert f \rVert_{L^n(B_{2R}(x_0))} \Big) . $$ {#eq:eks-harnack}
:::

这个结果与@thm:eks-holder共同构成**Krylov-Safonov 定理**。对于调和函数，此类不等式可以由平均值公式推出；对于光滑系数，则可以由第 6 章的估计推出。新的事实是，$C$只知道$n$、$a_0$和$a_1$。

::: proof
*一个归一化的立方体。* 我们断言：存在一个通用常数$M_0$，使得当$Q_{4 \sqrt n} \subset U$、$u \ge 0$、$-A : D^2 u = f$在$Q_{4 \sqrt n}$中成立，且$\min_{Q_3} u \le 1$、$\lVert f \rVert_{L^n(Q_{4 \sqrt n})} \le \varepsilon_0$时，$\max_{Q_{1/2}} u \le M_0$成立。在这些条件下，@eq:eks-decay-one说明$|\{ u > s \} \cap Q_1| \le 2 s^{-\varepsilon}$对所有$s > 0$都成立。

*一个大的值会引出一个更大的值。* 设$\nu > 1$足够接近$1$，使得$(2(\nu - 1))^\varepsilon \le \frac16$。假设对某个$z \in Q_{3/4}$和一个很大的$h$，有$u(z) = h$。设$r$是满足下式的数
$$ r^n = 6 \, \Big( \frac h2 \Big)^{-\varepsilon} . $$ {#eq:eks-radius}
如果$h \ge M_0$且$M_0$足够大，那么$r \le \frac14$和$(\nu - 1) h \ge 1$都成立。我们来证明
$$ \max_{Q_{4 \sqrt n \, r}(z)} u > \nu h . $$ {#eq:eks-growth}
假设结论不成立。因为$\frac38 + \frac{\sqrt n}{2} \le 2 \sqrt n$，所以$Q_r(z) \subset Q_1$和$Q_{4 \sqrt n \, r}(z) \subset Q_{4 \sqrt n}$成立。由@eq:eks-decay-one
$$ \big| \{ u > \tfrac h2 \} \cap Q_r(z) \big| \le 2 \, \Big( \frac h2 \Big)^{-\varepsilon} = \frac{r^n}{3} . $$ {#eq:eks-large-part}
现在从上方来看$u$。函数
$$ v(y) = \frac{\nu h - u(z + ry)}{(\nu - 1) h} $$
在$Q_{4 \sqrt n}$上是$\ge 0$，并且$v(0) = 1$。它的右端项的范数是$\frac{r}{(\nu - 1) h} \lVert f \rVert_{L^n(Q_{4 \sqrt n \, r}(z))} \le \varepsilon_0$，如同@eq:eks-rescaled-norm中那样。所以@eq:eks-decay-one对$v$成立。如果$u(z + ry) \le \frac h2$，那么$v(y) \ge \frac{\nu - 1/2}{\nu - 1} > \frac{1}{2(\nu - 1)}$。所以
$$ \big| \{ u \le \tfrac h2 \} \cap Q_r(z) \big| \le r^n \cdot 2 \, \big( 2 (\nu - 1) \big)^\varepsilon \le \frac{r^n}{3} . $$ {#eq:eks-small-part}
两个集合覆盖了$Q_r(z)$，其测度为$r^n$。这是一矛盾，因此@eq:eks-growth成立。

*重复。* 假设对某个$z_0 \in Q_{1/2}$，有$u(z_0) = h_0 > M_0$。只要$z_j \in Q_{3/4}$，@eq:eks-growth就能给出一个点$z_{j+1}$，满足
$$ h_{j+1} = u(z_{j+1}) > \nu h_j , \qquad |z_{j+1} - z_j|_\infty \le 2 \sqrt n \, r_j , \qquad r_j^n \le 6 \, \Big( \frac{\nu^j M_0}{2} \Big)^{-\varepsilon} . $$
这些数$r_j$不超过某个等比数列的项，其公比$\nu^{-\varepsilon/n}$是通用常数。所以，如果$M_0$足够大，就有$2 \sqrt n \sum_j r_j \le \frac18$。这样，所有$z_j$都落在$Q_{3/4}$中，而且$u(z_j) \to \infty$。但$u$在紧集$Q_{3/4}$上是连续的。因此不存在这样的$z_0$，命题得证。

*任意大小的立方体。* 设在$Q_{4 \sqrt n \, r}(x) \subset U$中有$u \ge 0$。对$N = \min_{Q_{3r}(x)} u + r \lVert f \rVert_{L^n(Q_{4 \sqrt n \, r}(x))} > 0$，把对$\frac{1}{N'} u(x + ry)$的命题用于$N' = (1 + \frac{1}{\varepsilon_0}) N$，可得
$$ \max_{Q_{r/2}(x)} u \le C_H \, \Big( \min_{Q_{3r}(x)} u + r \, \lVert f \rVert_{L^n(Q_{4 \sqrt n \, r}(x))} \Big) . $$ {#eq:eks-harnack-cube}
对于$N = 0$，像上一个证明那样，使用小的数$N > 0$。

*从立方体到球。* 设$r = \frac{R}{4n}$，且$x \in B_R(x_0)$。$Q_{4 \sqrt n \, r}(x)$中的点到$x$的距离不超过$2 \sqrt n \, r \cdot \sqrt n = \frac R2$，所以这个立方体包含在$B_{2R}(x_0)$内。对于$y \in B_R(x_0)$，用点$x = z_0, z_1, \dots, z_{8n} = y$把从$x$到$y$的线段分成$8n$等份。每一段的长度不超过$\frac{2R}{8n} = r$，所以$z_{i+1} \in Q_{3r}(z_i)$；再由@eq:eks-harnack-cube得到$u(z_i) \le C_H (u(z_{i+1}) + r F)$，其中$F = \lVert f \rVert_{L^n(B_{2R}(x_0))}$。经过$8n$步后
$$ u(x) \le C_H^{8n} \, u(y) + 8n \, C_H^{8n} \, r F , $$
这里我们取$C_H \ge 1$。这就是@eq:eks-harnack。
:::

从$h$到$\nu h$这一步，是两个估计之间的角逐。$u$较大的那个集合很小，因为$u$在某处不超过$1$。$u$不大的那个集合也很小，因为$u$在$h$处为$z$，而在它附近至多为$\nu h$。一个立方体不可能是一个集合的并集，其中每个集合至多占它的三分之一。

## Hölder 连续性

::: theorem thm:eks-holder (Krylov 与 Safonov 的 Hölder 估计)
存在通用常数$\gamma \in (0, 1)$和$C$，具有如下性质：设$B_{2R}(x_0) \subset U$，再设$u \in W^{2,n}_{\mathrm{loc}}(U)$在$B_{2R}(x_0)$中几乎处处满足$-A : D^2 u = f$，且$f \in L^n(B_{2R}(x_0))$成立。那么对所有$x, y \in B_R(x_0)$都成立
$$ |u(x) - u(y)| \le C \, \Big( \frac{|x - y|}{R} \Big)^\gamma \Big( \sup_{B_{2R}(x_0)} |u| + R \, \lVert f \rVert_{L^n(B_{2R}(x_0))} \Big) . $$ {#eq:eks-holder}
:::

::: proof
设$\sup_{B_{2R}(x_0)} |u| < \infty$，且设$F = \lVert f \rVert_{L^n(B_{2R}(x_0))}$。对于$x \in B_R(x_0)$和$0 < s \le R$，设$\omega(s)$为$u$在$B_s(x)$上的振荡$\sup u - \inf u$，它是$B_{2R}(x_0)$的一个子集。

*两组刻度。* 设$0 < s \le \frac R2$，设$m$和$M$为$u$在$B_{2s}(x)$上的下确界和上确界。函数$u - m$和$M - u$在该处是$\ge 0$，且满足具有$f$和$-f$的方程。由@thm:eks-harnack得$C$。
$$ \sup_{B_s(x)} u - m \le C \big( \inf_{B_s(x)} u - m + sF \big) , \qquad M - \inf_{B_s(x)} u \le C \big( M - \sup_{B_s(x)} u + sF \big) . $$
上式的两边之和是$\omega(s) + \omega(2s) \le C (\omega(2s) - \omega(s)) + 2CsF$。所以
$$ \omega(s) \le \theta \, \omega(2s) + 2sF , \qquad \theta = \max \Big( \frac{C-1}{C+1} , \frac34 \Big) < 1 . $$ {#eq:eks-osc}

*所有尺度。* 从$s = 2^{-1} R$一直到$s = 2^{-k} R$，由此可得
$$ \omega(2^{-k} R) \le \theta^k \, \omega(R) + 2RF \sum_{j=1}^k \theta^{k-j} 2^{-j} \le \theta^k \big( \omega(R) + 4RF \big) , $$ {#eq:eks-osc-all}
因为$\frac{1}{2 \theta} \le \frac23$，并且对$\frac23$的幂求和得到$2$。

*两个点。* 设$\gamma = \log_2 \frac1\theta$，于是$0 < \gamma < 1$。如果$0 < |x - y| < R$，取$k \ge 0$使得$2^{-k-1} R \le |x - y| < 2^{-k} R$。那么
$$ |u(x) - u(y)| \le \omega(2^{-k} R) \le 2^{-k \gamma} \big( \omega(R) + 4RF \big) \le \Big( \frac{2 |x - y|}{R} \Big)^\gamma \big( 2 \sup_{B_{2R}(x_0)} |u| + 4RF \big) . $$
如果$|x - y| \ge R$，左端不超过$2 \sup |u|$，这就没什么可证的了。
:::

其想法是，半径每减半一次，就会失去振荡的一个固定部分。如果$\frac{a_1}{a_0}$很大，那么$C$也很大，$\theta$接近$1$，而$\gamma$很小。

第 9 章对散度形式也有同样的两个结论，即@thm:edg-harnack和@thm:edg-holder。这两个证明在结尾处结构相同，但在开头却毫无共同之处。在那里，能量方法给出水平集$\{ u > k \}$在$L^2$中的估计。这里，接触集给出$L^n$中的估计。这两个定理互不蕴含，因为一般而言，一种形式下具有可测系数的算子无法写成另一种形式。

::: example ex:eks-power-holder (开头的函数)
设$A$和$\gamma$如@prop:eks-nonuniqueness所述。函数$|x|^\gamma$不属于$W^{2,n}(B_1)$，因此@thm:eks-holder不适用于它。但它等于$u_\delta = (|x|^2 + \delta^2)^{\gamma/2}$的极限，而这些函数是光滑的。公式@ex:eks-decay成立，其中$-\gamma$、$1 + b$和$1$分别代替$q$、$a_0$和$a_1$。由于$(2 - \gamma)(1 + b) = n + b$，它给出
$$ A : D^2 u_\delta = \gamma \, (n + b) \, \delta^2 \, (|x|^2 + \delta^2)^{\frac\gamma2 - 2} . $$ {#eq:eks-power-delta}
当$\delta \to 0$时，它在每个$x \ne 0$处都趋于$0$。它在$L^n(B_1)$中的范数是$\delta^{\gamma - 1}$乘以一个具有正极限的数，并趋于$\infty$。所以，@cor:eks-uniqueness的唯一性与这个例子并不矛盾：从$L^n$的观点看，$u_\delta$与右端项为$0$的解相距甚远。
:::

该估计对光滑系数也同样有用。如果$A_k \to A$几乎处处成立，且$a_0$和$a_1$有共同的界，那么解$u_k$在$U$内部有一个共同的连续模。因此，存在一个子列在紧集上一致收敛。对于粗糙的$A$，可以把这样的极限当作广义解。这个极限可能依赖于子列：Nadirashvili 找到了一个处处有界的可测函数$A$，它有两个不同的极限[@nadirashvili1997]。

::: check chk:eks-harnack
1. 为什么@eq:eks-growth的证明需要$u$是解，而不仅仅是超解？
2. 假设对某一类矩阵，当$C = 9$时@thm:eks-harnack成立。那么@thm:eks-holder的证明能给出哪个指数$\gamma$？
3. 设$u \ge 0$在$\mathbb{R}^n$中满足$A : D^2 u = 0$，且$u(0) = 0$。证明$u = 0$。
:::
