---
title: 对称不定系统
---

共轭梯度法需要对称正定矩阵。对于同时有正、负特征值的对称矩阵，其迭代向量可能不存在，因为$T_k$可能奇异。GMRES 可行，而且对对称矩阵有短递推。

## MINRES（极小残差法）

设$A$为对称矩阵。则$H_k = V_k^{\mathsf T} A V_k$是对称且赫森伯格矩阵，因此它是兰茨过程中的三对角矩阵$T_k$（@def:arn-lanczos）。阿诺尔迪关系变为$A V_k = V_{k + 1} \tilde{T}_k$，其中$\tilde{T}_k$是$T_k$加上第$\beta_k e_k^{\mathsf T}$行得到的矩阵。矩阵$\tilde{T}_k$的每一列至多有三个非零元素，因此经过旋转后，三角矩阵$R_k$仅在其主对角线及上方两条对角线上有非零元素。

::: definition def:gmr-minres (MINRES（极小残差法）)
**MINRES** 是求解对称矩阵的 GMRES，用 Lanczos 过程代替 Arnoldi 过程，并使用下面的更新公式。
:::

设 $D_k = V_k R_k^{-1}$，其列向量为 $d_1, \dots, d_k$。则 $D_k R_k = V_k$。由于 $R_k$ 有三条对角线，该方程的第 $j$ 列给出
$$ d_j = \bigl( v_j - r_{j - 1, j} \, d_{j - 1} - r_{j - 2, j} \, d_{j - 2} \bigr) / r_{jj} . $$ {#eq:gmr-minres-d}
$g_1, \dots, g_{k - 1}$ 在第 $k$ 步（@prop:gmr-givens-residual）不变，因此 $x_k = x_0 + D_k g = x_{k - 1} + g_k d_k$。

::: algorithm alg:gmr-minres (MINRES（极小残差法）)
1. $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$, $d_0 = d_{-1} \leftarrow 0$
2. 对于$k = 1, 2, \dots$
3. | 一步 Lanczos 过程：$\alpha_k$，$\beta_k$，$v_{k + 1}$
4. | 用 $G_{k - 2}$、$G_{k - 1}$ 作用于第 $(\beta_{k - 1}, \alpha_k, \beta_k)$ 列；选择 $G_k$，使 $\beta_k$ 变为零
5. | 用 @eq:gmr-minres-d 计算 $d_k$；$\ x_k \leftarrow x_{k - 1} + c_k \gamma_k d_k$；$\ \gamma_{k + 1} \leftarrow -s_k \gamma_k$
6. | 若 $\lvert \gamma_{k + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert$，停止
:::

一步需要一次矩阵向量乘积和约 $15 n$ 次运算，MINRES 只需存储几个向量（约七个）。在精确算术中，它的迭代点与 GMRES 的迭代点相同，Go 测试 `TestMINRES` 发现两条残差曲线都等于 $10^{-12}$。MINRES 由 Paige 和 Saunders 提出 [@paige1975]。

## 两个区间

对于对称矩阵 $A$，当 $\kappa(X) = 1$ 时 @thm:gmr-diagonalizable 成立，因此问题转化为在特征值上的多项式逼近。设特征值位于 $[-b, -a] \cup [a, b]$ 中，其中 $0 < a < b$，并设 $\kappa = b / a$。记 $C_l$ 为次数为 $l$ 的切比雪夫多项式（@def:bap-chebyshev-t），因为 $T_k$ 是 Lanczos 矩阵。

::: proposition prop:gmr-minres-intervals (在两个区间上的MINRES方法)
若对称矩阵$A$的特征值位于$[-b, -a] \cup [a, b]$中，则
$$ \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} \le 2 \Bigl( \frac{\kappa - 1}{\kappa + 1} \Bigr)^{\lfloor k / 2 \rfloor} . $$ {#eq:gmr-two-intervals}
:::

::: proof
设 $l = \lfloor k / 2 \rfloor$，$t_0 = (b^2 + a^2) / (b^2 - a^2)$。这个多项式
$$ q(x) = \frac{C_l \bigl( (b^2 + a^2 - 2 x^2) / (b^2 - a^2) \bigr)}{C_l(t_0)} $$
的次数为 $2 l \le k$，且 $q(0) = 1$，所以 $q \in \mathcal{P}_k^0$。当 $a^2 \le x^2 \le b^2$ 时，$C_l$ 的自变量位于 $[-1, 1]$，所以 $\lvert q(x) \rvert \le 1 / C_l(t_0)$。由 @eq:bap-chebyshev-outside、$C_l(t_0) \ge \frac12 \bigl( t_0 + \sqrt{t_0^2 - 1} \bigr)^l$ 以及
$$ t_0 + \sqrt{t_0^2 - 1} = \frac{\kappa^2 + 1 + 2 \kappa}{\kappa^2 - 1} = \frac{\kappa + 1}{\kappa - 1} . $$
现在用@thm:gmr-diagonalizable和$\kappa(X) = 1$。
:::

代换 $x \mapsto x^2$ 把两个区间都映射到 $[a^2, b^2]$，其条件数为 $\kappa^2$。因此，在两个区间上走两步，相当于在条件数为 $\kappa^2$ 的一个区间上走一步。对于特征值位于 $[a, b]$ 的正定矩阵，每步的速率是 $(\sqrt{\kappa} - 1) / (\sqrt{\kappa} + 1)$；在两个区间上约为 $((\kappa - 1) / (\kappa + 1))^{1/2}$，慢得多。对于长度相同的两个区间，$[\alpha, \beta] \cup [\gamma, \delta]$，其中 $\alpha < \beta < 0 < \gamma < \delta$，同样的思路可得到界 [@greenbaum1997]
$$ 2 \Bigl( \frac{\sqrt{\lvert \alpha \delta \rvert} - \sqrt{\lvert \beta \gamma \rvert}}{\sqrt{\lvert \alpha \delta \rvert} + \sqrt{\lvert \beta \gamma \rvert}} \Bigr)^{\lfloor k / 2 \rfloor} . $$

@fig:gmr-minres-intervals 展示了 $a = 1$、$b = 2$ 的情形，其中界为 $2 (1/3)^{\lfloor k / 2 \rfloor}$。残差紧贴该界变化，并且在奇数步不动。谱关于 0 对称，且 $r_0$ 在 $\pm \lambda$ 上的权重相等，因此多项式的偶部 $(p(x) + p(-x))/2$ 与原多项式效果相同。MINRES 需要 26 步把残差降低 $10^{-6}$。在 $[1, 2]$ 上只需 8 步。

::: figure fig:gmr-minres-intervals {fig=c3-gmr-minres-intervals width=0.9}
MINRES 用于一个对角矩阵，该矩阵在 $[-2, -1]$ 和 $[1, 2]$ 中各均匀分布着 100 个特征值。(a) 证明中当 $k = 6$ 时的多项式 $q$。(b) 残差、界 $2 (1/3)^{\lfloor k / 2 \rfloor}$，以及在 $[1, 2]$ 中取 200 个特征值时 MINRES 的结果。
:::

::: check chk:gmr-minres
1. 当 $A$ 对称时，为什么 $H_k$ 是三对角矩阵？
2. 为什么 MINRES 只需要存储少数几个向量？
3. 为什么谱分布在 0 两侧时比只在一侧时更难处理？
:::
