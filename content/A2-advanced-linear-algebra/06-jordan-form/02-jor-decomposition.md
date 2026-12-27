---
title: 广义特征子空间分解
---

当特征子空间填满整个空间时，算子可对角化。一般来说它们不会，但只要特征多项式分解为次数为$1$的因式，广义特征子空间就会填满整个空间。在$\mathbb{C}$上，由代数基本定理，它总能分解。

::: theorem thm:jor-decomposition (广义特征子空间分解) {lean="none: Mathlib has the direct sum of the generalized eigenspaces, but not their dimensions a_i or the characteristic polynomials of the restrictions"}
设特征多项式$T$在$F$上分解：
$$ \chi_T = (x - \lambda_1)^{a_1} \cdots (x - \lambda_k)^{a_k}, $$
其中$\lambda_1, \dots, \lambda_k$互不相同。那么
$$ V = G_{\lambda_1}(T) \oplus \cdots \oplus G_{\lambda_k}(T). $$
每个$G_{\lambda_i}$在$T$下不变，维数为$a_i$，且$T$在其上的限制的特征多项式为$(x - \lambda_i)^{a_i}$。
:::

::: proof
由凯莱-哈密顿定理（@thm:minp-cayley-hamilton），$m_T$整除$\chi_T$，且两者的根都是$T$的特征值（@thm:minp-minimal-polynomial）。因此$m_T = (x - \lambda_1)^{e_1} \cdots (x - \lambda_k)^{e_k}$，其中$1 \leq e_i \leq a_i$。主分解（@thm:minp-primary-decomposition）给出
$$ V = K_1 \oplus \cdots \oplus K_k, \qquad K_i = \ker (T - \lambda_i)^{e_i}, $$
每个$K_i$在$T$下不变。

我们证明$K_i = G_{\lambda_i}$。凡被$(T - \lambda_i)^{e_i}$化零的向量都在$G_{\lambda_i}$中，因此$K_i \subseteq G_{\lambda_i}$。设$v$在$G_{\lambda_i}$中，并将$v = v_1 + \dots + v_k$写成$v_j$在$K_j$中的形式。则$0 = (T - \lambda_i)^n v = \sum_j (T - \lambda_i)^n v_j$，其中第$j$项位于不变子空间$K_j$中。该和为直和，因此对每个$j$都有$(T - \lambda_i)^n v_j = 0$。当$j \neq i$时，$v_j$在$K_j \subseteq G_{\lambda_j}$中，且$T - \lambda_i$可逆（@prop:jor-generalized-invariant）。因此对所有$j \neq i$有$v_j = 0$，从而$v = v_i$在$K_i$中。

考虑维数，设$d_i = \dim G_{\lambda_i}$，取$V$的一组基，由$G_{\lambda_i}$的基组成。$T$的矩阵是块对角矩阵，第$i$块是$T|_{G_{\lambda_i}}$的矩阵$A_i$。因此$\chi_T = \chi_{A_1} \cdots \chi_{A_k}$。每个$\chi_{A_i}$都整除$\chi_T$，所以它分裂，其根是$T|_{G_{\lambda_i}}$的特征值。由@prop:jor-generalized-invariant第3部分，唯一的特征值是$\lambda_i$。所以$\chi_{A_i} = (x - \lambda_i)^{d_i}$，再由唯一分解（@prop:minp-unique-factorization）得$d_i = a_i$。
:::

因此$G_\lambda$的维数是$\lambda$的代数重数，$E_\lambda \subseteq G_\lambda$的维数是它的几何重数。对每个$\lambda$，两者相等当且仅当对每个$\lambda$都有$G_\lambda = E_\lambda$，也就是$T$可对角化。证明还表明：$x - \lambda_i$在$m_T$中的指数$e_i$是最小的$k$使$\ker (T - \lambda_i)^k = G_{\lambda_i}$成立，即@lem:jor-kernel-chain中核的链停止之处。

::: example ex:jor-decomposition (一个3×3矩阵的分解)
对于@ex:jor-three中的$B$，$\chi_B = (x - 3)^2 (x - 2)$。平面$G_3$（$z = x$）的维数为$2$，直线$G_2$中$e_3$的维数为$1$，正如定理所述。两者合起来构成$\mathbb{R}^3$：例如$(1, 0, 0) = (1, 0, 1) + (0, 0, -1)$，其中第一个向量在$G_3$中，第二个在$G_2$中。$m_B = (x - 3)^2 (x - 2)$中各项的指数是核停止的步数：$\ker (B - 3I)^2 = G_3$和$\ker (B - 2I) = G_2$。@fig:jor-generalized-spaces画出了这个平面和这条直线。
:::

::: figure fig:jor-generalized-spaces {fig=a2-jor-generalized-spaces width=0.7}
$B$ 在 @ex:jor-three 中的广义特征空间。平面 $G_3$（$z = x$）包含 $(1, 0, 1)$ 的特征直线和向量 $e_2$，而 $B - 3I$ 将其映射为 $(1, 0, 1)$。直线 $G_2$ 是 $e_3$ 的轴。向量 $(1, 0, 0)$ 分解为平面中的 $(1, 0, 1)$ 和直线上的 $(0, 0, -1)$。
:::

对$G_{\lambda_i}$沿其他方向的投影是$T$的多项式，如同第五章所述。它们再次给出雅可比-舍瓦利分解：$S = \sum_i \lambda_i E_i$是可对角化的，$N = T - S$是幂零的，且$S N = N S$（@thm:minp-jordan-chevalley）。在接下来的两个部分中，约当标准形将找到一组基，使得$N$具有简单形式。

::: pitfall pit:jor-split (特征多项式必须分裂)
在$\mathbb{R}$上，旋转$R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$满足$\chi_R = x^2 + 1$，且没有实特征值。对每个实数$\lambda$，$G_\lambda(R)$都是$\{0\}$，它们并不填满$\mathbb{R}^2$。在$\mathbb{C}$上定理适用，此时$G_i$和$G_{-i}$。第6.7节给出一种保持实数的实形式。
:::

::: check chk:jor-decomposition
设$A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 4 \end{bmatrix}$。求$G_1$和$G_4$，并把$(1, 1, 1)$分解为$G_1$和$G_4$中的分量。
:::
