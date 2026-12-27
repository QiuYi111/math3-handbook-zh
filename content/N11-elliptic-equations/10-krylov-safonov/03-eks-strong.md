---
title: 强解
---

## 唯一性

设有界开集$U \subset \mathbb{R}^n$，并设$L$是算子@eq:ecz-operator，
$$ Lu = -A : D^2 u + b \cdot \nabla u + cu , $$ {#eq:eks-operator}
其中$A$可测且有上下界$a_0$和$a_1$，而$b$和$c$可测且有界。亚历山德罗夫最大值原理能像@cor:emx-comparison比较两个$C^2$类函数那样轻松地比较两个二阶导数很粗糙的函数。

::: corollary cor:eks-uniqueness (比较与唯一性)
设$c \ge 0$，并设$u, v \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$满足：在$U$中几乎处处有$Lu \le Lv$，在$\partial U$上有$u \le v$。则在$U$中$u \le v$。特别地，对每个$f$和每个$g$，至多有一个$u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$，满足在$U$中几乎处处有$Lu = f$，且在$\partial U$上有$u = g$。
:::

::: proof
函数$w = u - v$满足$Lw \le 0$，且在$\partial U$上$w \le 0$。对@prop:eks-abp-drift取$f = 0$和$m = 0$，得到$\max w \le 0$。对$b = 0$，用@thm:eks-abp就够了。Dirichlet 问题的两个解分别在两个方向上作了比较。
:::

不需要$A$的连续性。结合@prop:eks-nonuniqueness，这回答了问题@sec:eks-opening：在空间$W^{2,p}$中，空间$W^{2,n}$是使得所有有界可测函数$A$都具有唯一性的最大空间。

若$c$在某处为负，则唯一性可能失效，例如$-u'' - u = 0$在$(0, \pi)$上的情形。但如果定义域足够小，则仍成立。

::: proposition prop:eks-small-volume (小体积)
设$u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$在$U$上几乎处处满足$Lu \le 0$，且在$\partial U$上满足$u \le 0$。这里$c$可正可负。设$d$为$U$的直径，$C$为@prop:eks-abp-drift的常数。若
$$ C \, d \, |U|^{1/n} \, \sup_U c_- < 1 , $$ {#eq:eks-small-volume}
那么在$U$中有$u \le 0$。
:::

证明很简短（@exr:eks-small-volume）。第五章已对$-\Delta$及@prop:emx-small-volume中的弱解进行了证明，使用了泊松不等式。新之处在于$A$和$b$仅是可测的，且没有散度形式。

::: example ex:eks-small (多小？)
设$A = I$、$b = 0$和$c = -\kappa$成立，其中常数$\kappa > 0$。则可以从@eq:eks-abp中取$C = C_n$。在$1$维空间中，对长度为$l$的一个区间，我们有$C_1 = \frac12$，而@eq:eks-small-volume说明$\kappa \, l^2 < 2$。精确条件是$\kappa \, l^2 < \pi^2$。对于平面中半径为$R$的圆盘$C_2 = \frac{1}{2 \sqrt\pi}$，有$d = 2R$和$|U|^{1/2} = \sqrt\pi \, R$。因此@eq:eks-small-volume说明$\kappa R^2 < 1$，其精确条件是$\kappa R^2 < 5.783$，即单位圆盘的第一特征值。该界不紧，但若$b = 0$，对所有满足$a_0 = 1$的矩阵，同一个数都成立。
:::

## 狄利克雷问题

在@sec:ecz-solvability中我们解了$-\Delta u = f$在$W^{2,p}$的情况，而对于一般系数，缺少一步：@cor:ecz-uniqueness所需要的唯一性。现在我们已为$p \ge n$获得这一唯一性。

::: theorem thm:eks-solvability (强解的狄利克雷问题)
设$U$有界，其边界属于$C^\infty$类，且设$p \ge n$满足$1 < p < \infty$。设$A$在$\bar U$上对称且连续，并且满足界限$a_0$和$a_1$。设$b$与$c$可测且有界，满足$c \ge 0$。对每个$f \in L^p(U)$，恰有一个$u \in W^{2,p}(U) \cap W_0^{1,p}(U)$在$U$中几乎处处满足$Lu = f$。它满足
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \, \lVert f \rVert_{L^p(U)} , $$ {#eq:eks-solvability}
其中$C$仅依赖于$U$、$p$、$a_0$、$a_1$，以及$|b| + c$的界和$A$的连续性模。
:::

::: proof
思路是连续性方法。令$X = W^{2,p}(U) \cap W_0^{1,p}(U)$，赋予$W^{2,p}(U)$范数，令$Y = L^p(U)$，并对$t \in [0, 1]$令
$$ L_t = (1 - t)(-\Delta) + tL . $$ {#eq:eks-path}
$X$是$W^{2,p}(U)$的一个闭子空间，因此是一个巴拿赫空间，且$L_t$将$X$有界地映射到$Y$。

一个对所有$t$都成立的常数。$L_t$的矩阵是$A_t = (1 - t) I + tA$。其特征值位于$\min(1, a_0)$与$\max(1, a_1)$之间，且$A_t$的模连续性为$A$。低阶系数$tb$和$tc$的界分别为$b$和$c$。因此，@thm:ecz-global给出一个与$t$无关的常数$C'$，且
$$ \lVert u \rVert_{W^{2,p}(U)} \le C' \big( \lVert u \rVert_{L^p(U)} + \lVert L_t u \rVert_{L^p(U)} \big) \qquad \text{for all } u \in X . $$ {#eq:eks-uniform-global}

*含$u$的项.* 令$u \in X$。由于$2p > n$，$u$在$\bar U$上连续（@thm:esm-embedding），并且在$\partial U$上$u = 0$（@thm:esb-trace-kernel）。由于$p \ge n$，$u \in W^{2,n}(U)$。因此@prop:eks-abp-drift对$u$和$-u$成立，算子为$L_t$，并且
$$ \lVert u \rVert_{L^p(U)} \le |U|^{1/p} \max_{\bar U} |u| \le C'' \, \lVert L_t u \rVert_{L^n(U)} \le C''' \, \lVert L_t u \rVert_{L^p(U)} . $$ {#eq:eks-uniform-sup}
最后一步是使用$p \ge n$的霍尔德不等式。该命题的常数依赖于$\lVert tb \rVert_{L^n} \le \lVert b \rVert_{L^n}$和$\min(1, a_0)$，但与$t$无关。

*结尾。* 两种估算均表明 $\lVert u \rVert_X \le C \, \lVert L_t u \rVert_Y$ 对所有 $u \in X$ 和所有 $t$ 成立。算子 $L_0 = -\Delta$ 通过 @thm:ecz-solvability 将 $X$ 映射到 $Y$。因此 @thm:esc-continuity 表明 $L_1 = L$ 是从 $X$ 到 $Y$ 的双射，并给出 @eq:eks-solvability。
:::

两个估计的作用不同。@thm:ecz-global控制二阶导数，它需要$A$连续。最大值原理控制$u$的大小，它需要$p \ge n$。在$1$维时，该定理对$p > 1$成立。

*边界值。* 设 $G \in W^{2,p}(U)$。问题 $Lu = f$ 在 $U$ 中满足 $u - G \in W_0^{1,p}(U)$，有且仅有一个解 $u \in W^{2,p}(U)$：将定理应用于 $u - G$，其右边为 $f - LG$。

*较小的指数。*对连续的$A$，该定理对所有$1 < p < \infty$成立[@gilbargtrudinger2001，定理9.15]。先证明$Lu = 0$在$W^{2,p}(U) \cap W_0^{1,p}(U)$中的解属于所有$W^{2,q}(U)$，其中$q < \infty$，再对$q \ge n$使用唯一性。我们不用这个方法。与@prop:eks-nonuniqueness比较：那里$A$有一个跳跃，而对较小的$p$，定理不成立。

::: example ex:eks-three-classes (三种解类)
设$U$的边界光滑，且设$f \in C^\infty(\bar U)$。对$-A : D^2 u = f$，在$\partial U$上令$u = 0$成立，我们现在有三种答案。若$A$在$\bar U$上是赫尔德连续的，则由@thm:esc-solvability有$u \in C^{2,\gamma}(\bar U)$。若$A$连续，则由@thm:eks-solvability有$u \in W^{2,p}(U)$对所有$p < \infty$成立，因此对所有的$\gamma < 1$有$u \in C^{1,\gamma}(\bar U)$。若$A$仅是测度的，则在$W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$中至多有一个解，而本章没有任何定理能给出一个。平面是例外：在那里，@exr:eks-plane可在凸的$U$上导出一个$W^{2,2}(U)$中的解。
:::

::: check chk:eks-strong
1. 在维度$2$中，@thm:eks-solvability对哪些$p$成立？又在哪一步对$p = 1.5$失效？
2. 设$c \ge 0$，$Lu = 0$在$U$中，并设$u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$在$\partial U$上取值为$g$。证明$\max_{\bar U} |u| \le \max_{\partial U} |g|$。
3. 为什么不能在$L_0 = -\operatorname{div}(A \nabla u)$处开始路径@eq:eks-path？
:::
