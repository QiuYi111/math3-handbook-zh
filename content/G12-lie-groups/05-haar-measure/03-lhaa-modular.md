---
title: 模函数
---

设$g \in G$。$A \mapsto \mu_G(Ag)$是左不变的测度，因为$(hA)g = h(Ag)$。它是左哈尔测度。由@thm:lhaa-haar可知，它是$\mu_G$的正倍数，且这个倍数与$\mu_G$的选取无关。

::: definition def:lhaa-modular (模函数)
李群$G$的**模函数**是满足以下条件的函数 $\Delta_G \colon G \to (0, \infty)$
$$ \mu_G(Ag) = \Delta_G(g) \, \mu_G(A) $$ {#eq:lhaa-modular}
对所有博雷尔集$A$成立。如果$\Delta_G = 1$，即$\mu_G$也是右哈尔测度，那么群$G$是**单模群**。
:::

::: lean def:lhaa-modular
:::

对于$A$的指示函数，我们有$1_A(xg^{-1}) = 1_{Ag}(x)$。因此，对每个博雷尔函数$f \ge 0$
$$ \int_G f(xg) \, d\mu_G(x) = \Delta_G(g)^{-1} \int_G f(x) \, d\mu_G(x) . $$ {#eq:lhaa-right-translate}

::: proposition prop:lhaa-modular (模函数与伴随表示) {lean="none: the statement uses the adjoint representation of a Lie group, which Mathlib does not have"}
设$G$是一个李群。

1. $\Delta_G$是光滑同态，且$\Delta_G(g) = |\det\operatorname{Ad}(g^{-1})|$。
2. 对每个博雷尔函数$f \ge 0$，
$$ \int_G f(x^{-1}) \, d\mu_G(x) = \int_G f(x)\Delta_G(x)^{-1} \, d\mu_G(x) . $$ {#eq:lhaa-inversion}
这个积分是$G$上的右哈尔测度，每个右哈尔测度都是它的倍数。
3. 如果$K$是$G$的紧子群，则$\Delta_G = 1$在$K$上成立。
:::

::: proof
1\. 设$\omega$是左不变$n$-形式，$\omega \ne 0$，且$\mu_G = |\omega|$。形式$R_g^*\omega$也是左不变的，因为$R_g$与左平移可交换。所以它是$\omega$的倍数，我们在$e$处计算该因子。对于$X_1, \dots, X_n \in \mathfrak{g}$
$$ (R_g^*\omega)_e(X_1, \dots, X_n) = \omega_g(dR_gX_1, \dots, dR_gX_n) = \omega_e(\operatorname{Ad}(g^{-1})X_1, \dots, \operatorname{Ad}(g^{-1})X_n) , $$
因为$\omega_g = (L_{g^{-1}})^*\omega_e$和$dL_{g^{-1}}dR_g = \operatorname{Ad}(g^{-1})$在$\mathfrak{g}$上成立。所以$R_g^*\omega = \det\operatorname{Ad}(g^{-1}) \, \omega$。@lem:lhaa-density的第2部分给出该公式。由@thm:gliea-ad知，$\operatorname{Ad}$是光滑同态，且其行列式不为$0$。因此$\Delta_G$是光滑的，并且是到交换群$(0, \infty)$的同态。

2\. 设$\lambda(A) = \int_A \Delta_G^{-1} \, d\mu_G$。它是右不变的：
$$ \lambda(Ag) = \int_G 1_A(xg^{-1})\Delta_G(x)^{-1} \, d\mu_G(x) = \Delta_G(g)^{-1} \int_G (1_A\Delta_G^{-1})(xg^{-1}) \, d\mu_G(x) = \lambda(A) . $$
最后一步是@eq:lhaa-right-translate，取$g^{-1}$。测度$\mu'(A) = \mu_G(A^{-1})$也右不变，因为$(Ag)^{-1} = g^{-1}A^{-1}$。取逆映射交换左、右哈尔测度。所以由@thm:lhaa-haar知，右哈尔测度在差一个常数倍的意义下唯一，且$\mu' = c\lambda$。为求$c$，令$\varepsilon > 0$，选取$e$的紧邻域$A = A^{-1}$，使$|\Delta_G^{-1} - 1| \le \varepsilon$在$A$上成立。则$\mu'(A) = \mu_G(A) > 0$且$|\lambda(A) - \mu_G(A)| \le \varepsilon\mu_G(A)$，所以$|1/c - 1| \le \varepsilon$。由于$\varepsilon$是任意的，$c = 1$。

3．$\Delta_G(K)$是$(0, \infty)$的紧子群。如果它包含$t \ne 1$，就会包含$t$的所有幂；这些幂要么无界，要么不远离$0$。所以它是$\{1\}$。
:::

因此，取逆映射把$\mu_G$变为测度$\Delta_G^{-1}\mu_G$。在单模群中，变量替换$x \to gx$、$xg$和$x^{-1}$都使积分不变。

::: example ex:lhaa-axb-modular (一个盒子及其平移)
在映射$ax + b$构成的群中，$\operatorname{Ad}(a, b)$的矩阵行列式为$a$（@ex:gliea-ad-affine）。所以$\Delta_G(a, b) = 1/a$，且$\Delta_G^{-1} \cdot \frac{da \, db}{a^2} = \frac{da \, db}{a}$，与@ex:lhaa-axb一致。设$Q$为盒子$1 \le a \le 2$，$0 \le b \le 1$，$g = (2, 1)$。左平移$gQ$是盒子$2 \le a \le 4$，$1 \le b \le 3$，左测度仍为$\frac12$。右平移$Qg$由点$(2a, a + b)$组成，是顶点为$(2, 1)$、$(4, 2)$、$(4, 3)$、$(2, 2)$的平行四边形。它的左测度为$\int_2^4 a^{-2} \, da = \frac14$，即$\Delta_G(2, 1) \cdot \frac12$（@fig:lhaa-modular）。
:::

::: figure fig:lhaa-modular {fig=g12-lhaa-modular width=0.9}
位于映射$ax + b$的上半平面中的盒子$Q$、它的左平移$gQ$和右平移$Qg$，其中$g = (2, 1)$。左哈尔测度分别为$\frac12$、$\frac12$和$\frac14$。
:::

## 单模群

交换群是单模的，因为左平移和右平移一致。

::: proposition prop:lhaa-unimodular (四类单模群)
在以下情形中，李群$G$是单模群：

1. $G$是紧的。
2. 李代数$\mathfrak{g}$是半单的。$G$可以有任意数量的分量。
3. $G$是连通的，且$\mathfrak{g}$是幂零的。
4. $G$是离散的。
:::

::: proof
1．这是@prop:lhaa-modular的第3部分，取$K = G$。

2\. 设$g \in G$。映射$\operatorname{Ad}(g)$由@thm:gliea-ad是$\mathfrak{g}$的自同构，因此由@prop:kill-iso它保持 Killing 形式$\kappa$。在某基下，设$B$是$\kappa$的矩阵，$M$是$\operatorname{Ad}(g)$的矩阵。则$M^{\mathsf{T}}BM = B$，且由@thm:kill-cartan-semisimple有$\det B \ne 0$。所以$(\det M)^2 = 1$。

3\. 每个$\operatorname{ad} X$都是幂零映射，所以它的迹为$0$。由@eq:gliea-ad-exp得$\det\operatorname{Ad}(\exp X) = \det e^{\operatorname{ad} X} = e^{\operatorname{tr}\operatorname{ad} X} = 1$。元素$\exp X$生成连通群$G$（@lem:lgp-generated），而$\Delta_G$是同态。

一个集合的元素个数在左右两边保持不变。
:::

::: lean prop:lhaa-unimodular
:::

在第2部分中，$\operatorname{Ad}(g)$的行列式可以为$-1$，例如$O(4)$中的反射$g$。情形3去掉“连通”一词就不成立。设$G$为映射$x \mapsto 2^kx + b$构成的群，其中$k \in \mathbb{Z}$且$b \in \mathbb{R}$。它的李代数是$\mathbb{R}$，是可交换的。映射$\operatorname{Ad}(2^k, b)$就是乘以$2^k$，所以$\Delta_G(2^k, b) = 2^{-k}$。

::: pitfall pit:lhaa-subgroup
单模群的闭子群不必是单模的。满足$a > 0$的矩阵$\begin{pmatrix} a & b \\ 0 & 1/a \end{pmatrix}$构成单模群$SL(2, \mathbb{R})$的闭子群。它们按$x \mapsto a^2x + ab$作用，所以这个子群同构于映射$ax + b$构成的群。行列式为$\pm 1$的矩阵称为“单模”，这是另一个意思。
:::

::: check chk:lhaa-modular
1. 设 $\mu_G(A) = 3$ 和 $\Delta_G(g) = 2$。求 $\mu_G(gA)$、$\mu_G(Ag)$ 和 $\mu_G(Ag^{-1})$。
2. 设$G$连通。证明$G$是单模的当且仅当$\operatorname{tr}\operatorname{ad} X = 0$对所有$X \in \mathfrak{g}$成立。
3. 为什么$SL(n, \mathbb{R})$是单模的？为什么$GL(n, \mathbb{R})$是单模的？
:::
