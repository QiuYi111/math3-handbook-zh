---
title: 练习
---

::: exercise exr:gmr-2x2 {level=1}
设 $A = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$、$b = (0, 1)^{\mathsf T}$ 和 $x_0 = 0$。

1. 执行一步@alg:arn-arnoldi，求得$\tilde{H}_1$。
2. 求$c_1$、$s_1$、$\lVert r_1 \rVert$由@eq:gmr-sines和$x_1$得出。直接验证$\lVert r_1 \rVert$。
3. 求残差多项式$p_1$及其在特征值 1 处的值。为什么$\lVert r_1 \rVert$大于这个值？
:::

::: exercise exr:gmr-rotation-update {level=1}
在@alg:gmr-gmres的第$k$步中，$\tilde{H}_k$的新列有$k + 1$个条目。

1. 计算将$G_1, \dots, G_{k - 1}$应用于它所需的浮点运算次数，以及构成$G_k$所需的浮点运算次数。
2. 证明：当$\lVert r_k \rVert = \lVert r_{k - 1} \rVert$时，有$c_k = 0$。
3. 当$k = 1$时，证明$\lVert r_1 \rVert = \beta \, h_{21} / (h_{11}^2 + h_{21}^2)^{1/2}$。
:::

::: exercise exr:gmr-shift {level=1}
设$S$为阶为4的循环移位，$b = e_1$如@prop:gmr-stagnation所示。

1. 运行@alg:arn-arnoldi，对$k = 1, 2, 3$和$H_4$求出$\tilde{H}_k$。
2. 求@alg:gmr-gmres中的旋转，以及数$\gamma_k$。
3. 求$S$的特征值，以及第 4 步的残差多项式。
:::

::: exercise exr:gmr-disc {level=2}
1. 证明 @prop:gmr-disc。
2. 证明：每个$p \in \mathcal{P}_k^0$都有$\max_{\lvert z - c \rvert = \rho} \lvert p(z) \rvert \ge (\rho / \lvert c \rvert)^k$，因此$p(z) = (1 - z / c)^k$对整个圆盘来说是最优的。
:::

::: exercise exr:gmr-fom-singular {level=2}
1. 设$A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$b = e_1$。证明$H_1$是奇异的，并求前两个 GMRES 残差。
2. 一般地，设对$j < k$有$h_{j + 1, j} \ne 0$。证明：$c_k = 0$当且仅当$H_k$是奇异的，并把这一点与@eq:gmr-fom联系起来。
:::

::: exercise exr:gmr-minres-gmres {level=2}
设$A$是对称的。证明 Arnoldi 过程和 Lanczos 过程给出相同的$V_{k + 1}$和$\tilde{H}_k = \tilde{T}_k$。由此得出 MINRES 和 GMRES 的迭代点相同，并验证@eq:gmr-minres-d给出$x_k = x_0 + D_k g$。
:::

::: exercise exr:gmr-bicg-bump {level=2}
设 $A = \operatorname{diag}(1, -2)$, $b = (1, 1)^{\mathsf T}$, $x_0 = 0$ 和 $\tilde{r}_0 = r_0$。

1. 运行两步@alg:gmr-bicg。证明$\lVert r_1 \rVert = 3 \lVert r_0 \rVert$和$r_2 = 0$。
2. 求 GMRES 的 $\lVert r_1 \rVert$。
3. 证明 BiCG 的$x_1$是 FOM 迭代点。
:::

::: exercise exr:gmr-elman-restart {level=2}
1. 从$x$出发做一步 GMRES，残差为$r$，计算$x + \alpha r$。求最优的$\alpha$，并证明$\lVert r_{\mathrm{new}} \rVert^2 = \lVert r \rVert^2 - (r^{\mathsf T} A r)^2 / \lVert A r \rVert^2$。
2. 证明对每个$m \ge 1$，式@eq:gmr-elman对 GMRES($m$) 都成立。
:::

::: exercise exr:gmr-qmr-bound {level=2}
1. 设$V$有$k + 1$列，且每列的范数为1。证明$\lVert V \rVert \le \sqrt{k + 1}$。
2. 证明@sec:gmr-bicg中QMR残差的界。
3. 证明：当$V_{k + 1}$的各列标准正交时，这个界取等号，其中的因子 1 取代了$\sqrt{k + 1}$。
:::

::: exercise exr:gmr-chebyshev-interval {level=2}
设$A$可对角化，其实特征值为$[a, b]$、$0 < a$，且$\kappa = b / a$。

1. 证明 $\lVert r_k \rVert / \lVert r_0 \rVert \le 2 \kappa(X) \bigl( (\sqrt{\kappa} - 1) / (\sqrt{\kappa} + 1) \bigr)^k$。
2. 将此方法用于@fig:gmr-pseudospectra中的矩阵。这个界何时会低于 1？
:::

::: exercise exr:gmr-any-curve-2x2 {level=2}
按@thm:gmr-any-curve的证明，取$n = 2$、$W = I$、$f_0 = f_1 = 1$，特征值为 1 和 2。求出$g$、$b$和$A$，并验证 GMRES 在第 1 步没有进展。
:::

::: exercise exr:gmr-pseudo-disc {level=3}
设$\Gamma$为圆$\lvert z - 2 \rvert = \rho$。

1. 证明@eq:gmr-pseudo代入$p(z) = (1 - z / 2)^k$得$\lVert r_k \rVert / \lVert r_0 \rVert \le (\rho / \varepsilon) (\rho / 2)^k$。
2. 对@fig:gmr-pseudospectra中的矩阵，取$\varepsilon = 10^{-2}$和$\rho = 1.93$。求$k = 30$时的界，并求它首次低于 1 时的$k$。
3. 对这个矩阵，GMRES 给出$r_{40} = 0$。为什么这个界没有反映出这一点？
:::

::: exercise exr:gmr-two-sided {level=3}
设 Lanczos 双正交化连续进行$k$步而没有中断，并设$W_k$的各列是$w_j$。

1. 证明$\Delta_k = W_k^{\mathsf T} V_k$是对角阵且非奇异，证明$T_k = \Delta_k^{-1} W_k^{\mathsf T} A V_k$是三对角阵。
2. 证明$A^{\mathsf T} W_k = W_{k + 1} \tilde{S}_k$与$S_k = \Delta_k^{-1} T_k^{\mathsf T} \Delta_k$。
3. 证明：当$n = 2$时，中断$w_2^{\mathsf T} v_2 = 0$会迫使$v_2 = 0$或$w_2 = 0$成立。
:::

::: exercise exr:gmr-bicgstab-poly {level=3}
设$\varphi_k$和$\pi_k$是按@alg:gmr-bicg以$r_k = \varphi_k(A) r_0$和$p_k = \pi_k(A) r_0$定义的 BiCG 多项式。

1. 证明 $\varphi_{k + 1}(z) = \varphi_k(z) - \alpha_k z \pi_k(z)$ 和 $\pi_{k + 1} = \varphi_{k + 1} + \beta_k \pi_k$。
2. 用归纳法证明：@alg:gmr-bicgstab给出$r_k = \psi_k(A) \varphi_k(A) r_0$和$p_k = \psi_k(A) \pi_k(A) r_0$。
:::

::: exercise exr:gmr-faber-manteuffel {level=4 source=faber1984}
1. 设$A^{\dagger} = q(A)$，其中$\deg q \le s$。证明$\langle \cdot , \cdot \rangle$中的 Arnoldi 过程对$i < j - s$有$h_{ij} = 0$，因此基满足一个$s + 2$项的递推关系。
2. 证明@thm:gmr-faber-manteuffel的另一方向，参照@liesen2013。
:::

::: exercise exr:gmr-mgs-stable {level=4 source=paige2006}
证明@thm:gmr-mgs-stable。按照@paige2006的思路：首先证明，在浮点运算下，对$[r_0, A V_k]$应用改进的 Gram-Schmidt 法，相当于对这个矩阵做向后稳定的 Householder QR 分解，且其顶部有一个零块。然后，用缩放后的$[r_0, A V_k]$的条件数来界定$V_{k + 1}$的正交性损失，并证明只有当向后误差达到舍入误差的水平时，这种损失才会变大。
:::

::: exercise exr:gmr-compute {level=2 compute=true}
使用程序包`examples/C3/gmres`，或使用自己编写的程序。设$A$是`ConvDiff`在$30 \times 30$网格上的对流-扩散矩阵，其中$b$的每个元素都等于$1/30$。

1. 对$w = 0, 10, 50, 200$，分别统计完整 GMRES、GMRES(20) 和 GMRES(10) 把残差减小到$10^{-6}$所需的乘积次数。
2. 证明$A$的对称部分与$w$无关，并求出每个$w$对应的$\mu$和 Elman 的速率。
3. 当$w$取何值时，$w h / 2 > 1$成立？结果会有什么变化？
:::

::: exercise exr:gmr-lean {level=2 lean=true}
在 Lean 中用 Mathlib 证明：对每个满足$\lVert z - 2 \rVert \le 1$的复数$z$，以及每个$k \in \mathbb{N}$，都有$\lVert (1 - z / 2)^k \rVert \le (1/2)^k$。这是@prop:gmr-disc在$c = 2$、$\rho = 1$时的步骤。
:::

## 说一说

- 特征值决定共轭梯度法的速度，但不决定 GMRES 的速度。对于非正规矩阵，你会先计算哪方面的信息？它需要多大代价？
- GMRES 是最优的，但代价随$k$增长；BiCGSTAB 代价低，但不是极小化的。你什么时候愿意为最优性付出代价？
