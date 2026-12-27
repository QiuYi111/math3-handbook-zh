---
title: 答案与解法
---

## 自我检查

::: answer chk:gmr-opening
1. $A_\beta$是上三角矩阵，其对角线元素为$d_1, \dots, d_{100}$，而三角矩阵的特征值就是其对角线元素。
2. 在$x \in \mathcal{K}_k(A, b)$上的范数$\lVert b - A x \rVert$，由$x_0 = 0$给出。
3. 对称性，或更一般地正规性：特征向量是标准正交的，所以$\kappa(X) = 1$。
:::

::: answer chk:gmr-algorithm
1. 由@eq:gmr-residual，得$b - A x = V_{k + 1} (\beta e_1 - \tilde{H}_k y)$；再由$V_{k + 1}$可知，其列向量是标准正交的。
2. 于是$c_k = 0$，且$\lVert r_k \rVert = \lvert s_k \rvert \lVert r_{k - 1} \rVert = \lVert r_{k - 1} \rVert$：这一步没有进展。
3. 于是$\mathcal{K}_k$是不变的，当$H_k$非奇异时$A V_k = V_k H_k$成立，且$s_k = 0$（@prop:gmr-breakdown）。
:::

::: answer chk:gmr-polynomial
1. 由$x - x_0 = q(A) r_0$且$\deg q < k$，得到$b - A x = r_0 - A q(A) r_0 = p(A) r_0$，其中$p(z) = 1 - z q(z)$。
2. 包含0的圆盘上，由最大值原理，$\max \lvert p \rvert$至少为$\lvert p(0) \rvert = 1$。
3. 常数$L / (2 \pi \varepsilon)$无限增大，而$\Gamma$则缩小为围绕特征值的小曲线。
:::

::: answer chk:gmr-any-curve
1. 当$A x$取遍$w_1, \dots, w_k$的张成空间时，最好的$r_k$是$b$减去它在该张成空间上的投影，即$\sum_{j > k} g_j w_j$，其范数为$f_k$。
2. 由$b = \sum_j g_j w_j$且$g_n = f_{n - 1} \ne 0$，所以$w_n$位于$b, w_1, \dots, w_{n - 1}$的张成空间中。
3. 只凭特征值得到的界不可能对所有矩阵都成立。界还须用到特征向量或非正规性。
:::

::: answer chk:gmr-restart
1. 每一轮循环都以$x_m = 0$结束（@prop:gmr-stagnation），所以下一轮循环从同一点开始。
2. 若$c_k = 0$，则$H_k$是奇异的，FOM没有迭代值。
3. 在欧几里得内积下，$A^{\mathsf T} = q(A)$迫使$A$为正规矩阵。因此，对于非正规矩阵，任何使误差的欧几里得范数最小的方法，其递推关系都不能只有$s + 2$项，除非$d(A) \le s + 2$。
:::

::: answer chk:gmr-minres
1. $H_k = V_k^{\mathsf T} A V_k$是对称的上Hessenberg矩阵。
2. Lanczos向量和向量$d_j$满足三项递推关系，且$x_k = x_{k - 1} + g_k d_k$。
3. 该多项式在0处必须等于1，并且在0的两侧都要小。由$x \mapsto x^2$可知，这需要付出与条件数$\kappa^2$相当的代价。
:::

::: answer chk:gmr-bicg
1. 由$w_i^{\mathsf T} A v_j = (A^{\mathsf T} w_i)^{\mathsf T} v_j$，且$A^{\mathsf T} w_i$位于$w_1, \dots, w_{i + 1}$的张成空间中；在$i + 1 < j$时，该张成空间与$v_j$双正交。
2. $\tilde{r}_k^{\mathsf T} r_k = 0$，即双正交化发生中断；以及$\tilde{p}_k^{\mathsf T} A p_k = 0$，其中$T_{k + 1}$奇异，Galerkin迭代值$x_{k + 1}$不存在。
3. 它的残差$\psi_k(A) \varphi_k(A) r_0$只用到$A$。系数由与固定向量$\hat{r}$作内积得到。
:::

## 习题

::: solution exr:gmr-2x2
1. $v_1 = b$, $A v_1 = (2, 1)^{\mathsf T}$, $h_{11} = 1$, $A v_1 - v_1 = (2, 0)^{\mathsf T}$, $h_{21} = 2$, $v_2 = e_1$。所以 $\tilde{H}_1 = (1, 2)^{\mathsf T}$。
2. $c_1 = 1 / \sqrt{5}$，$s_1 = 2 / \sqrt{5}$，$\lVert r_1 \rVert = 2 / \sqrt{5} \approx 0.894$。$R_1 = \sqrt{5}$和$g_1 = 1 / \sqrt{5}$，所以$y = 1/5$和$x_1 = (0, 1/5)^{\mathsf T}$。然后$r_1 = (-2/5, 4/5)^{\mathsf T}$，其范数为$2 / \sqrt{5}$。
3. $p_1(z) = 1 - z / 5$和$p_1(1) = 0.8$。但$b$不是特征向量：$p_1(A) = \begin{pmatrix} 0.8 & -0.4 \\ 0 & 0.8 \end{pmatrix}$，其中元素$-0.4$来自非正规部分。
:::

::: solution exr:gmr-rotation-update
1. 对两个元素作一次旋转需要4次乘法和2次加法，所以$G_1, \dots, G_{k - 1}$共花$6 (k - 1)$次浮点运算。$G_k$需要$\rho^2 + h_{k + 1, k}^2$、一个平方根和两次除法，而$g_k$和$\gamma_{k + 1}$又各需2次运算。
2. 由$\lVert r_k \rVert = \lvert s_k \rvert \lVert r_{k - 1} \rVert$和$c_k^2 + s_k^2 = 1$，得$c_k = 0$当且仅当$\lvert s_k \rvert = 1$。
3. 当$k = 1$时，前面没有旋转，所以$\rho = h_{11}$和$s_1 = h_{21} / (h_{11}^2 + h_{21}^2)^{1/2}$。使用@eq:gmr-sines。
:::

::: solution exr:gmr-shift
1. $v_j = e_j$，且对于$k \le 3$，$\tilde{H}_k$在位置$(j + 1, j)$处为1，其余位置为0。当$k = 4$时，$S e_4 = e_1$给出$h_{14} = 1$和$h_{54} = 0$，因此$H_4 = S$。
2. 当$k \le 3$时，元素$\rho$为0，所以$c_k = 0$、$s_k = 1$和$\gamma_k = (-1)^{k - 1}$。当$k = 4$时，旋转后的列第4行为$\rho = -1$，第5行为0，所以$c_4 = -1$、$s_4 = 0$和$\gamma_5 = 0$。
3. 特征值是 $1, i, -1, -i$。由于 $S^4 = I$，第4步的残差多项式是 $1 - z^4$。
:::

::: solution exr:gmr-disc
1. 用$p(z) = (1 - z / c)^k$，得$\lvert p(\lambda_i) \rvert = (\lvert c - \lambda_i \rvert / \lvert c \rvert)^k \le (\rho / \lvert c \rvert)^k$。使用@eq:gmr-eigbound。若$c$不是实数，就取$\operatorname{Re} p$，即把$p$的系数取实部所得的多项式。它属于$\mathcal{P}_k^0$，并且由于$A$和$r_0$是实数，$(\operatorname{Re} p)(A) r_0 = \operatorname{Re} \bigl( p(A) r_0 \bigr)$，其范数至多为$\lVert p(A) r_0 \rVert$。
2. 令$u(z) = p(z) \bigl( \rho / (z - c) \bigr)^k$。由于$\deg p \le k$，$u$在$\lvert z - c \rvert > \rho$上解析且在无穷远处有界，并且在圆周上有$\lvert u \rvert = \lvert p \rvert$。点0在圆盘外，所以由最大值原理，$(\rho / \lvert c \rvert)^k = \lvert u(0) \rvert \le \max_{\lvert z - c \rvert = \rho} \lvert p(z) \rvert$。
:::

::: solution exr:gmr-fom-singular
1. $v_1 = e_1$ 和 $A e_1 = e_2$，因此 $h_{11} = 0$ 和 $H_1 = (0)$。$A \mathcal{K}_1$ 由 $e_2$ 张成，它与 $b$ 正交，因此 $\lVert r_1 \rVert = 1$。于是 $r_2 = 0$，因为 $A$ 是 2 阶非奇异的。
2. $G_1, \dots, G_{k - 1}$只作用于第1行到第$k$行，所以它们把$H_k$化为对角线元素为$r_{11}, \dots, r_{k - 1, k - 1}, \rho$的上三角矩阵。这里对$j < k$有$r_{jj} = (\rho_j^2 + h_{j + 1, j}^2)^{1/2} \ne 0$。因此$H_k$奇异当且仅当$\rho = 0$，也就是当$c_k = 0$时。在@eq:gmr-fom中，这种情况是$\lVert r_k^{\mathrm{G}} \rVert = \lVert r_{k - 1}^{\mathrm{G}} \rVert$，此时FOM没有迭代值。
:::

::: solution exr:gmr-minres-gmres
$H_k = V_k^{\mathsf T} A V_k$是对称的Hessenberg矩阵，所以对$i < k - 1$有$h_{ik} = 0$；Arnoldi步骤$h_{k + 1, k} v_{k + 1} = A v_k - h_{kk} v_k - h_{k - 1, k} v_{k - 1}$就是取$\alpha_k = h_{kk}$和$\beta_{k - 1} = h_{k - 1, k}$的Lanczos步骤。由归纳法，两者给出相同的$V_{k + 1}$，所以$\tilde{H}_k = \tilde{T}_k$。最小二乘问题相同，因此迭代值也相同。$D_k R_k = V_k$的第$j$列是@eq:gmr-minres-d，因为$R_k$的第$j$列只在第$j - 2$、$j - 1$、$j$行非零。于是$x_k = x_0 + V_k R_k^{-1} g = x_0 + D_k g$。
:::

::: solution exr:gmr-bicg-bump
1. $r_0 = p_0 = (1, 1)^{\mathsf T}$，$A p_0 = (1, -2)^{\mathsf T}$，$\alpha_0 = 2 / (-1) = -2$。所以$x_1 = (-2, -2)^{\mathsf T}$和$r_1 = (3, -3)^{\mathsf T}$，且$\lVert r_1 \rVert = 3 \sqrt{2} = 3 \lVert r_0 \rVert$。由于$A$是对称的，$\tilde{r}_1 = r_1$，所以$\beta_0 = 18 / 2 = 9$、$p_1 = (12, 6)^{\mathsf T}$、$A p_1 = (12, -12)^{\mathsf T}$、$\alpha_1 = 18 / 72 = 1/4$和$r_2 = 0$，$x_2 = (1, -1/2)^{\mathsf T}$。
2. 在$b - \alpha A b$范围内，使误差最小的$\alpha$是$b^{\mathsf T} A b / \lVert A b \rVert^2 = -1/5$，它给出范数为$3 / \sqrt{5} \approx 1.34$的$r_1 = (6/5, 3/5)^{\mathsf T}$。
3. $H_1 = r_0^{\mathsf T} A r_0 / \lVert r_0 \rVert^2 = -1/2$，因此FOM采用$x_1 = (\lVert r_0 \rVert^2 / r_0^{\mathsf T} A r_0) \, r_0 = -2 r_0$，即BiCG迭代。
:::

::: solution exr:gmr-elman-restart
1. $\lVert r - \alpha A r \rVert^2 = \lVert r \rVert^2 - 2 \alpha \, r^{\mathsf T} A r + \alpha^2 \lVert A r \rVert^2$在$\alpha = r^{\mathsf T} A r / \lVert A r \rVert^2$处取得最小值，其值如上所述。
2. 在一个从$x_s$开始的循环中，设$x$是经过$j - 1$步后的迭代值。则有$x \in x_s + \mathcal{K}_{j - 1}$和$r \in \mathcal{K}_j(A, r_s)$，因此得到$x + \alpha r \in x_s + \mathcal{K}_j$。循环的第一步是情形$j = 1$。所以每个乘积至少减少$\lVert r \rVert^2$倍，缩减因子为$1 - (r^{\mathsf T} A r)^2 / (\lVert r \rVert^2 \lVert A r \rVert^2) \le 1 - \mu^2 / \lVert A \rVert^2$。
:::

::: solution exr:gmr-qmr-bound
1. $\lVert V \rVert \le \lVert V \rVert_F = \sqrt{k + 1}$.
2. 由$r_0 = \beta v_1$和@eq:gmr-two-sided可得$r_k = V_{k + 1} (\beta e_1 - \tilde{T}_k y_k)$，因此$\lVert r_k \rVert \le \lVert V_{k + 1} \rVert \lVert \beta e_1 - \tilde{T}_k y_k \rVert$。
3. 如果列向量是正交归一的，则对每一个$z$都有$\lVert V_{k + 1} z \rVert = \lVert z \rVert$。
:::

::: solution exr:gmr-chebyshev-interval
1. 取$p(z) = C_k \bigl( (b + a - 2 z) / (b - a) \bigr) / C_k(t_0)$，其中$t_0 = (\kappa + 1) / (\kappa - 1)$。在$[a, b]$上，有$\lvert p \rvert \le 1 / C_k(t_0)$和$t_0 + \sqrt{t_0^2 - 1} = (\sqrt{\kappa} + 1) / (\sqrt{\kappa} - 1)$，因此由@eq:bap-chebyshev-outside得到取@eq:gmr-eigbound时的界。
2. 特征值位于$[0.4, 3.6]$，因此$\kappa = 9$，收敛速率为$1/2$。当系数满足$\kappa(X) \approx 6 \cdot 10^{11}$时，界$2 \kappa(X) \, 2^{-k}$要到$k = 41$才低于1，而这时 GMRES 已在第$k = 40$步结束。
:::

::: solution exr:gmr-any-curve-2x2
$g = (0, 1)^{\mathsf T}$，$b = e_2$，$w_1 = e_1$。$\chi(z) = z^2 - 3 z + 2$，所以$a_0 = 2$和$a_1 = -3$。于是$A e_2 = e_1$，$A e_1 = -2 e_2 + 3 e_1$，因而$A = \begin{pmatrix} 3 & 1 \\ -2 & 0 \end{pmatrix}$，其迹为 3，行列式为 2。$A b = e_1$与$b$正交，所以$r_1 = b$。
:::

::: solution exr:gmr-pseudo-disc
1. $L = 2 \pi \rho$ 和 $\max_\Gamma \lvert 1 - z / 2 \rvert^k = (\rho / 2)^k$。
2. 这个界限是$193 \cdot 0.965^k$：在$k = 30$处约为66，而在$k = 148$处首次低于1。
3. 该界使用一族多项式，以及轮廓上的$p(A)$的范数。最小多项式给出$p(A) = 0$，但它在$\Gamma$上很大，因此该界看不出算法在第$n$步结束。
:::

::: hint exr:gmr-two-sided
1. 对$i > j + 1$，因$A v_j$属于$v_1, \dots, v_{j + 1}$的张成空间，故$w_i^{\mathsf T} A v_j = 0$；对$j > i + 1$，由转置的论证同样成立。将@eq:gmr-two-sided左乘$W_k^{\mathsf T}$。
2. 使用 $V_k^{\mathsf T} A^{\mathsf T} W_k = (W_k^{\mathsf T} A V_k)^{\mathsf T} = T_k^{\mathsf T} \Delta_k$。
3. $w_2$与$v_1$正交，若$w_2^{\mathsf T} v_2 = 0$，则也与$v_2$正交。若$v_2 \ne 0$，则$v_1$和$v_2$张成$\mathbb{R}^2$，因为$v_2 \perp w_1$而$w_1^{\mathsf T} v_1 \ne 0$。
:::

::: hint exr:gmr-bicgstab-poly
第2部分要证明$\hat{r}^{\mathsf T} \psi_k(A) \varphi_k(A) r_0$等于$(\omega_1 \cdots \omega_k / \alpha_0 \cdots \alpha_{k - 1}) \, \tilde{r}_k^{\mathsf T} r_k$：由双正交性，只有$\psi_k$和$\tilde{r}_k$的多项式的首项起作用。因此@alg:gmr-bicgstab中的$\alpha$和$\beta$与 BiCG 的相同。于是有$s = \psi_k(A) \varphi_{k + 1}(A) r_0$、$r_{k + 1} = (I - \omega A) s$和$p_{k + 1} = \psi_{k + 1}(A) (\varphi_{k + 1} + \beta_k \pi_k)(A) r_0$。
:::

::: hint exr:gmr-faber-manteuffel
1. $h_{ij} = \langle A v_j, v_i \rangle = \langle v_j, q(A) v_i \rangle$，且$q(A) v_i \in \mathcal{K}_{i + s}$，它对$j > i + s$中的$v_j$正交。
2. Liesen 和 Strakoš [@liesen2013] 给出了这一方向的完整证明。
:::

::: hint exr:gmr-mgs-stable
该证明@paige2006用到了 Björck 和 Paige 的一个结果：对$B$做 MGS 在数值上等价于对$\begin{pmatrix} 0 \\ B \end{pmatrix}$做 Householder QR。Paige、Rozložník 和 Strakoš 将此结果与一个界结合起来：该界用缩放后的$[r_0, A V_k]$的最小奇异值来估计正交性的丧失；只有最小二乘残差很小时，这个值才小。
:::

::: solution exr:gmr-compute
1. 要达到$10^{-6}$，完整 GMRES、GMRES(20) 和 GMRES(10) 所需的乘积次数分别为 47、136、291，对应$w = 0$；75、129、104，对应$w = 10$；61、119、101，对应$w = 50$；以及 76、145、130，对应$w = 200$。较小的$m$有时反而更快。
2. 对流部分是反对称的，因此$M$是五点矩阵，$\mu = 8 \sin^2 (\pi h / 2) = 0.0205$。$\lVert A \rVert$在$w \le 50$时为 7.98，在$w = 200$时为 13.5，所以 Elman 的速率在各种情形下都高于$0.99999$，说明不了什么。
3. 当$w = 200$时$w h / 2 > 1$，其中$w h / 2 = 3.2$。非对角元$-1 + w h / 2$变号，$A$不再是 M-矩阵，离散解出现振荡。
:::

::: solution exr:gmr-lean
```lean
example (z : ℂ) (hz : ‖z - 2‖ ≤ 1) (k : ℕ) : ‖(1 - z / 2) ^ k‖ ≤ (1 / 2 : ℝ) ^ k := by
  have h1 : (1 : ℂ) - z / 2 = (z - 2) / (-2) := by ring
  have h2 : ‖(1 : ℂ) - z / 2‖ ≤ 1 / 2 := by
    rw [h1, Complex.norm_div]
    have h3 : ‖(-2 : ℂ)‖ = 2 := by simp
    rw [h3]
    linarith
  rw [norm_pow]
  exact pow_le_pow_left₀ (norm_nonneg _) h2 k
```
:::
