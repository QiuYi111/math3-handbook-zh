---
title: 变系数
---

## 强解

设$U \subseteq \mathbb{R}^n$为开集，并设
$$ Lu = -\sum_{i,j} a_{ij} \, \partial_{ij} u + b \cdot \nabla u + cu $$ {#eq:ecz-operator}
设算子为非散度形式。本节中，矩阵$A = (a_{ij})$是对称的，满足@eq:ewk-elliptic，且一致连续。令$\omega$为其连续模：$|A(x) - A(y)| \le \omega(|x - y|)$当$s \to 0$时$\omega(s) \to 0$成立，其中$|A|$为矩阵各元素平方和的平方根。函数$b$和$c$仅可测，且$|b| + |c| \le \Lambda$。

$Lu = f$的**强解**是一个函数$u$，它在每一个开集$V \Subset U$上属于$W^{2,p}(V)$，且在$U$上几乎处处满足$Lu = f$。它介于经典的解（属于$C^2$）和第三章中的弱解（需要采用散度形式）之间。

本节的估计说明，$\lVert D^2 u \rVert_p$被$f$和$u$的范数控制。如同第6章一样，我们在一点处冻结$A$。有一个区别：对于 Schauder 估计，系数必须 Hölder 连续，因为其误差必须小于半径的某个幂。这里误差只需很小即可。因此，连续性就足够了。

::: lemma lem:ecz-small-support (支撑集较小的函数)
设$1 < p < \infty$。存在半径$r_0 > 0$，它只依赖于$n$、$p$、$a_0$、$a_1$和$\omega$，具有如下性质。设$Q$是边长不超过$2 r_0$的立方体。设$v \in W^{2,p}(\mathbb{R}^n)$在$Q$外为$0$，且$Q \subset U$。或者设$v \in W^{2,p}(\mathbb{R}^n_+)$在$Q$外为$0$，且在$\{ x_n = 0 \}$上的迹为$0$，且$Q \cap \mathbb{R}^n_+ \subset U$。则
$$ \lVert D^2 v \rVert_p \le 2 C_0 \, \lVert A : D^2 v \rVert_p , $$ {#eq:ecz-small-support}
其中常数$C_0$来自@eq:ecz-constant和@eq:ecz-half-space。
:::

::: proof
设$x_0$是$Q$中属于$U$的一点，且$A_0 = A(x_0)$。在$Q \cap U$上，有$|A - A_0| \le \omega(2 r_0 \sqrt n)$。由$A_0 : D^2 v = A : D^2 v + (A_0 - A) : D^2 v$以及@eq:ecz-constant或@eq:ecz-half-space
$$ \lVert D^2 v \rVert_p \le C_0 \lVert A : D^2 v \rVert_p + C_0 \, \omega(2 r_0 \sqrt n) \, \lVert D^2 v \rVert_p . $$
选择$r_0$，使$C_0 \, \omega(2 r_0 \sqrt n) \le \frac12$。右边的范数有限，因此可以吸收掉。
:::

我们还需要带有显式常数的@lem:esm-interpolation。可以用铺砌得到它：把正方体或长方体切成小立方体，并在每个小立方体上使用该引理。

::: lemma lem:ecz-tiling (立方体上的插值)
设$1 \le p < \infty$。设$E$为边长为$2r$的立方体；若其中心在$\{ x_n = 0 \}$上，则取其满足$x_n > 0$的那一半。对$0 < \varepsilon \le r$和$u \in W^{2,p}(E)$
$$ \lVert \nabla u \rVert_{L^p(E)} \le \varepsilon \, \lVert D^2 u \rVert_{L^p(E)} + \frac C\varepsilon \, \lVert u \rVert_{L^p(E)} , $$ {#eq:ecz-tiling}
其中$C$仅依赖于$n$和$p$。
:::

::: proof
取整数$m$，使$\frac\varepsilon2 \le \frac rm \le \varepsilon$。则$E$是边长为$\delta = \frac rm$的立方体$E_k$的并，且这些立方体没有公共的内部点。对单位立方体用@lem:esm-interpolation（其中$\varepsilon = 1$），再做尺度变换。
$$ \lVert \nabla u \rVert_{L^p(E_k)} \le \delta \lVert D^2 u \rVert_{L^p(E_k)} + \frac C\delta \lVert u \rVert_{L^p(E_k)} . $$
取$p$次幂，对$k$求和，并使用求和的闵可夫斯基不等式。
:::

## 内部

::: theorem thm:ecz-interior (内侧估计)
设$1 < p < \infty$，设$V$和$U$为开集，且$V$到$U$的补集的距离为$d > 0$，并设$u \in L^p(U)$是$Lu = f$在$U$中的强解，且$f \in L^p(U)$。则
$$ \lVert u \rVert_{W^{2,p}(V)} \le C \big( \lVert u \rVert_{L^p(U)} + \lVert f \rVert_{L^p(U)} \big) , $$ {#eq:ecz-interior}
其中$C$仅依赖于$n$、$p$、$a_0$、$a_1$、$\Lambda$、$\omega$和$d$。
:::

::: proof
*一个立方体。* 对一点$x_0$和$s > 0$，设$Q_s$为以$x_0$为中心、边长为$2s$的立方体。设$r \le \min(r_0, 1)$，其中$\bar Q_r \subset U$，并设$\frac12 \le s < t \le \frac34$。取$\zeta \in C_c^\infty(Q_{tr})$，使$\zeta = 1$在$Q_{sr}$上，且$|\nabla \zeta| \le \frac{C}{(t - s) r}$，$|D^2 \zeta| \le \frac{C}{(t - s)^2 r^2}$。则
$$ A : D^2 (\zeta u) = \zeta \, A : D^2 u + 2 A \nabla \zeta \cdot \nabla u + u \, A : D^2 \zeta , \qquad A : D^2 u = b \cdot \nabla u + cu - f . $$ {#eq:ecz-cutoff}
对$v = \zeta u$和$(t - s) r \le 1$用@lem:ecz-small-support
$$ \lVert D^2 u \rVert_{L^p(Q_{sr})} \le C \lVert f \rVert_{L^p(Q_r)} + \frac{C_1}{(t - s) r} \lVert \nabla u \rVert_{L^p(Q_{tr})} + \frac{C}{(t - s)^2 r^2} \lVert u \rVert_{L^p(Q_r)} . $$
对$Q_{tr}$用@lem:ecz-tiling，取$\varepsilon = \frac{(t - s) r}{2 C_1}$，这里可以假设$C_1 \ge 1$。函数$h(s) = \lVert D^2 u \rVert_{L^p(Q_{sr})}$满足
$$ h(s) \le \tfrac12 h(t) + C (t - s)^{-2} \big( \lVert f \rVert_{L^p(Q_r)} + r^{-2} \lVert u \rVert_{L^p(Q_r)} \big) \qquad \text{for } \tfrac12 \le s < t \le \tfrac34 . $$
由@lem:esc-absorb，$h(\frac12)$被括号内的式子乘以一个常数所控制。在$Q_{r/2}$上用@lem:ecz-tiling时，梯度也被控制：
$$ \lVert u \rVert_{W^{2,p}(Q_{r/2})} \le C r^{-2} \big( \lVert u \rVert_{L^p(Q_r)} + \lVert f \rVert_{L^p(Q_r)} \big) . $$ {#eq:ecz-one-cube}

*所有立方体。* 设$r = \min \big( r_0, 1, \frac{d}{2\sqrt n} \big)$。用边长为$r$的闭立方体网格覆盖$\mathbb{R}^n$，并让$x_0$取遍与$V$相交的那些立方体的中心。则$\bar Q_r(x_0) \subset U$，且每个点至多属于$3^n$个较大的立方体。取@eq:ecz-one-cube的$p$次幂并求和。
:::

## 到边界

若@def:esb-lipschitz-domain中的函数$\psi$可以选为$C^2$类，则称该边界是$C^2$类的。

::: theorem thm:ecz-global (全局估计)
设$U$有界，其边界为$C^2$类，且$1 < p < \infty$。设$A$在$\bar U$上连续。对所有$u \in W^{2,p}(U) \cap W_0^{1,p}(U)$
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \big( \lVert u \rVert_{L^p(U)} + \lVert Lu \rVert_{L^p(U)} \big) , $$ {#eq:ecz-global}
其中$C$仅依赖于$U$、$p$、$a_0$、$a_1$、$\Lambda$和$\omega$。
:::

::: proof
设$f = Lu$。如同@thm:esc-global那样，我们需要半球、平直化映射和一个覆盖。

*一个半立方体。* 设$Q_r$的中心$x_0$在$\{ x_n = 0 \}$上，设$Q_s^+ = \{ x \in Q_s : x_n > 0 \}$，且设$u \in W^{2,p}(Q_r^+)$在平直边上的迹为$0$。上一证明中的函数$\zeta u$在$\{ x_n = 0 \}$上的迹为$0$。现在@lem:ecz-small-support、@lem:ecz-tiling和@lem:esc-absorb用同样的证明给出：对$Q_{r/2}^+$和$Q_r^+$，有@eq:ecz-one-cube。

*拉平。* 设$x_0 \in \partial U$，并令$\Phi$为@eq:edq-flatten的映射。它属于$C^2$类，$\Psi = \Phi^{-1}$也属于该类。令$w = u \circ \Phi$。由关于$u$及其导数的@prop:esb-change，$w \in W^{2,p}$，且公式@eq:esc-chain几乎处处成立。所以$\tilde L w = f \circ \Phi$，其中系数为@eq:esc-flat-operator。各$\tilde a_{kl}$是连续的，因为其中只含$\Psi$的一阶导数。$\Psi$的二阶导数属于$\tilde b$，并且有界。这就是我们所需要的全部。由@thm:esb-trace-kernel，$w$在平坦一侧的迹为$0$。

*覆盖。* 由紧性可知，有限多个集合$\Phi(Q_{r/2}^+)$覆盖了$U$中与$\partial U$距离小于某个$d > 0$的部分。在每个这样的集合上，$u$在$W^{2,p}$中的范数被@eq:ecz-global的右端所控制。$U$的其余部分是一个如@thm:ecz-interior所述的集合$V$。
:::

这两个定理都是先验估计。它们并未说明$u$的存在性。如同第六章一样，如果齐次问题有非零解，则需要引入$\lVert u \rVert_p$这一项；若没有非零解，则可以省略该项。

::: corollary cor:ecz-uniqueness (没有含有$u$的项)
在@thm:ecz-global中，设$u = 0$是$W^{2,p}(U) \cap W_0^{1,p}(U)$中唯一满足$Lu = 0$的函数。则存在常数$C$，使得
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \, \lVert Lu \rVert_{L^p(U)} \qquad \text{for all } u \in W^{2,p}(U) \cap W_0^{1,p}(U) . $$ {#eq:ecz-uniqueness}
:::

::: proof
若不然，该空间中存在$u_k$，满足$\lVert u_k \rVert_{W^{2,p}} = 1$和$\lVert L u_k \rVert_p \to 0$。由@thm:esm-rellich-kondrachov，$u_k$的一个子列在$L^p(U)$中收敛。由@eq:ecz-global应用于差$u_k - u_l$，该子列是$W^{2,p}(U)$中的柯西列。其极限$u$属于该空间，且$Lu = 0$，$\lVert u \rVert_{W^{2,p}} = 1$。这与假设矛盾。
:::

这个证明没有给出$C$的值。对于$c \ge 0$，假设成立。一般系数和$p \ge n$的证明见第十章，其中包含强解的最大原理。

::: pitfall pit:ecz-discontinuous (系数中的跳跃)
$A$的连续性不能省略。设$A(x) = I + \beta \, \frac{x \otimes x}{|x|^2}$，其中$\beta > -1$，它在$0$处仅有一个跳跃。对$u = |x|^\alpha$，有$A : D^2 u = \alpha \, |x|^{\alpha - 2} \big( (1 + \beta)(\alpha - 1) + n - 1 \big)$。当$\alpha = 1 - \frac{n-1}{1+\beta}$时，这是$0$。若$\beta$较大，则$\alpha$属于$(0, 1)$，且接近$1$。因此$u$和常数函数$1$是$A : D^2 u = 0$在$B_1$中的两个解，具有相同的边界值，且二者都属于$W^{2,p}(B_1)$，其中$p < \frac{n}{2-\alpha}$。对这些$p$，唯一性不成立，@eq:ecz-uniqueness也不成立。
:::

::: check chk:ecz-variable
1. @thm:ecz-interior 需要哪些关于 $A$、$b$ 和 $c$ 的假设，@thm:esc-interior 又需要哪些？
2. 验证公式$A : D^2 u$在@pit:ecz-discontinuous中的正确性。
3. 设$n = 3$，$\beta = 7$属于@pit:ecz-discontinuous。对哪些$p$有$u \in W^{2,p}(B_1)$？
4. @thm:ecz-global的证明在何处用到了$u$的迹为$0$？
:::
