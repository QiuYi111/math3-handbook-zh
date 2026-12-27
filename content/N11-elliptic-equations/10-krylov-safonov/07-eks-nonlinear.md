---
title: 完全非线性方程
---

## 为何可测系数很重要

一个矩阵$A(x)$，如果我们只知道它的两个界，它会是怎样产生的？它常常来自一个具有光滑数据的非线性方程。这时，我们只能通过解来知道$A$，而对于这个解，我们还一无所知。

设$\mathcal{S}$是对称的$n \times n$矩阵所构成的空间，且$F \colon \mathcal{S} \to \mathbb{R}$。一个方程
$$ F(D^2 u) = 0 $$ {#eq:eks-nonlinear}
是**完全非线性椭圆方程**，如果$F$不是仿射函数，并且当给它的自变量加上一个正定矩阵时，函数值增加，至少在我们所承认的矩阵集合上如此。这里，二阶导数本身被放进了一个非线性函数之中。与此相反，$-\Delta u = f(u)$和极小曲面方程关于二阶导数是线性的。对$F \in C^1(\mathcal{S})$，我们记$F_{ij} = \frac{\partial F}{\partial N_{ij}}$，其中对对称的$H$和$F_{ij} = F_{ji}$，有$dF(N) H = \sum_{i,j} F_{ij}(N) H_{ij}$。如果$F$在界$a_0$和$a_1$之下满足
$$ a_0 |\xi|^2 \le \sum_{i,j} F_{ij}(N) \, \xi_i \xi_j \le a_1 |\xi|^2 \qquad \text{for all } N \in \mathcal{S}, \ \xi \in \mathbb{R}^n . $$ {#eq:eks-f-elliptic}

::: example ex:eks-operators (三位运算员)
1. *控制。* 玩家在每一点处选择一个对称矩阵$A_1, \dots, A_m$，其特征值介于$a_0$和$a_1$之间，以使结果尽可能大。这就产生了贝尔曼算子$F(N) = \max_k A_k : N$。它是凸的，是若干线性函数的最大值。
2. *极端情形。* Pucci 算子是$A : N$在所有特征值介于$a_0$和$a_1$之间的对称矩阵上的最大值。它等于$a_1$乘以$N$的正特征值之和，再加上$a_0$乘以负特征值之和。
3. *曲率。* 具有$f > 0$的 Monge–Ampère 方程$\det D^2 u = f$，规定了图像各点的曲率。这里$F_{ij}$是$N_{ij}$的余子式。在满足$\det N > 0$的$N$中，只有当$N > 0$时，它才是正定矩阵。因此该方程仅对凸函数是椭圆型的；如果没有对$D^2 u$的界，@eq:eks-f-elliptic就不成立。

前两个不属于 $C^1$ 类，因为两个矩阵可以给出相同的最大值。下面的估计对它们也成立。对于对称的 $H$，设其正部为 $H_+, H_- \ge 0$，其中 $H = H_+ - H_-$，$H_+ H_- = 0$，则数值 $F(N + H) - F(N)$ 介于 $a_0 \operatorname{tr} H_+ - a_1 \operatorname{tr} H_-$ 和 $a_1 \operatorname{tr} H_+ - a_0 \operatorname{tr} H_-$ 之间。因此对满足界 $a_0$ 和 $a_1$ 的矩阵 $A$，它是 $A : H$，而这正是我们所用的全部。
:::

*差分。* 设 $u$ 和 $v$ 属于 $C^2$ 类，且满足 $F(D^2 u) = F(D^2 v) = 0$。由微积分基本定理，$w = u - v$ 满足
$$ 0 = F(D^2 u) - F(D^2 v) = \sum_{i,j} a_{ij}(x) \, \partial_{ij} w , \qquad a_{ij}(x) = \int_0^1 F_{ij} \big( D^2 v + \tau (D^2 u - D^2 v) \big) \, d\tau . $$ {#eq:eks-difference}
矩阵 $(a_{ij}(x))$ 具有界 $a_0$ 和 $a_1$。它在这里连续，但其连续模依赖于 $D^2 u$ 和 $D^2 v$，而我们对此没有估计。因此 @thm:eks-solvability 和第6章不能给出统一界，但克雷洛夫–萨福诺夫定理可以。取 $v(x) = u(x + he)$ 即可得到一个解的信息。

::: proposition prop:eks-c1-estimate ($C^{1,\gamma}$ 中的估计)
设$F \in C^1(\mathcal{S})$满足@eq:eks-f-elliptic，且设$u \in C^2(B_1)$有界，且在$B_1$中满足$F(D^2 u) = 0$。则
$$ \sup_{B_{1/2}} |\nabla u| + \sup_{x \ne y \in B_{1/2}} \frac{|\nabla u(x) - \nabla u(y)|}{|x - y|^\gamma} \le C \, \sup_{B_1} |u| $$ {#eq:eks-c1-estimate}
其中普通常数 $\gamma \in (0, 1)$ 和 $C$。
:::

指数与 @thm:eks-holder 中的相同。证明把该定理应用于差商 $\frac1h (u(x + he) - u(x))$，它们满足 @eq:eks-difference。于是 $h \to 0$ 用大一点的球上 $|\nabla u|$ 的上确界来界住 $\nabla u$ 的赫尔德范数。插值以及 @lem:esc-absorb 去掉了这个上确界。各步骤见 @exr:eks-c1-proof。这个界不含 $D^2 u$ 的大小，尽管我们假设了 $D^2 u$ 连续。

## 二阶导数

能否对 $\nabla u$ 重复这个技巧，从而得到 $D^2 u$？如果 $F$ 光滑，且 $u$ 有三阶导数，那么 $w = \partial_k u$ 满足 $\sum F_{ij}(D^2 u) \, \partial_{ij} w = 0$。但这再次只给出 $\nabla u$ 的估计。对于 $\partial_{kk} u$，要求导两次：
$$ \sum_{i,j} F_{ij} \, \partial_{ij} (\partial_{kk} u) = - \sum_{i,j,r,s} F_{ij,rs} \, \partial_{ijk} u \, \partial_{rsk} u . $$ {#eq:eks-second}
右边含有三阶导数，而且没有任何控制。但如果 $F$ 是凹的，则 $\ge 0$；如果 $F$ 是凸的，则 $\le 0$。因此每个 $\partial_{kk} u$，以及每个方向上的二阶导数，都是界为 $a_0$ 和 $a_1$ 的方程的亚解或超解。@thm:eks-weak-harnack 正是为这类函数而设。

埃文斯和克雷洛夫在1982年使用了这一方法。他们的定理说：如果 $F$ 是凸的或凹的，且满足界 @eq:eks-f-elliptic，那么解 $u \in C^2(B_1)$ 满足
$$ \sup_{B_{1/2}} |D^2 u| + \sup_{x \ne y \in B_{1/2}} \frac{|D^2 u(x) - D^2 u(y)|}{|x - y|^\gamma} \le C \big( \sup_{B_1} |u| + |F(0)| \big) , $$ {#eq:eks-evans-krylov}
其中 $\gamma$ 和 $C$ 只依赖于 $n$、$a_0$ 和 $a_1$[@evans1982；@krylov1983]。结合此定理以及 $F$ 的光滑逼近，连续性方法给出贝尔曼方程在区域内部属于 $C^{2,\gamma}$ 类的解。N32证明了这一定理。本卷中我们没有用到它。

没有凸性时，答案依赖于维度。对于$n = 2$，$D^2 u$的估计对所有$F$成立，只要满足@eq:eks-f-elliptic，这由尼雷伯格1953年的研究[@nirenberg1953b]所示。对于$n = 5$，该结论不成立。纳迪拉什维利与弗拉杜特发现，对每一个$\delta \in [0, 1)$，存在一个均匀椭圆的$F$在$5 \times 5$上的矩阵以及一个$F(D^2 u) = 0$的解，该解是$2 - \delta$次齐次且在$0$之外解析[@nadirashvilivladut2013]。对于$\delta > 0$，其二阶导数在$0$附近无界。更多与$u$无关的变量可给出所有维度$n \ge 5$中的反例。对于$n = 4$，2026年12月的一篇预印本宣布了关于光滑$F$的解在$\mathbb{R}^4$中存在，但这些解在$0$处并非二阶可微[@kim2026]。该论文尚未经过同行评审。对于$n = 3$，该问题目前仍未知，据我们所知，在写作之时尚无定论。

这样的 $u$ 不属于 $C^2$ 类，那它作为解是什么意思呢？把 @eq:eks-nonlinear 与检验函数作积分没有帮助。人们用函数来检验：如果一个光滑函数在某点从上方接触 $u$，那么在那里其黑塞矩阵代入 $F$ 后必须 $\ge 0$；从下方接触时则必须 $\le 0$。这就是*粘性解*，N17研究这个概念。@sec:eks-abp 中的接触集已有这个思想，只是用平面代替了光滑函数。

::: check chk:eks-nonlinear
1. 下列哪些在整个 $\mathcal{S}$ 上是一致椭圆的：$F(N) = \operatorname{tr} N$、$F(N) = \operatorname{tr} N + \frac12 \sin(\operatorname{tr} N)$、$F(N) = \det N$？
2. 计算普奇算子作用于对角线元素为 $3$ 和 $-1$ 的对角矩阵，取 $a_0 = 1$ 和 $a_1 = 5$。
3. 设 $F$ 满足 @eq:eks-f-elliptic，并设 $u, v \in C^2(U) \cap C(\bar U)$ 在有界区域 $U$ 内解 $F(D^2 u) = F(D^2 v)$，且在 $\partial U$ 上 $u = v$。证明 $u = v$。
:::
