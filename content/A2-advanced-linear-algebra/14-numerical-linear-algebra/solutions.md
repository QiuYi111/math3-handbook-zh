---
title: 答案与解法
---

## 自我检测

::: answer chk:nla-floating
1. $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.2 \cdot 10^{-7}$ 和 $u = 2^{-24} \approx 6.0 \cdot 10^{-8}$。
2. $\gamma_3 = 3u / (1 - 3u) \approx 3.3 \cdot 10^{-16}$.
3. 这里 $s = 2^{-52}$ 和 $\sum \lvert x_i y_i \rvert \approx 2$，因此误差界为 $\lvert \hat{s} - s \rvert \le 2 \gamma_2 \approx 2^{-51} = 2s$。它允许相对误差为 2，因此无法保证任何正确数字。在这种情况下，计算出的和实际上是精确的，但一般情况下，相消会破坏相对精度。
:::

::: answer chk:nla-stability
1. 由@eq:nla-rule可知，相对误差最多约为$10^{8} \cdot 10 \cdot 1.1 \cdot 10^{-16} \approx 10^{-7}$，因此大约有7位正确数字。
2. 第一步将第1行加到第2行和第3行，第二步将第2行加到第3行。所以 $U = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 4 \end{bmatrix}$ 和 $\rho_3 = 4$。
3. $Q(v + e) - Qv = Qe$，且$\lVert Qe \rVert_2^2 = e^{\mathsf T} Q^{\mathsf T} Q e = \lVert e \rVert_2^2$。
:::

::: answer chk:nla-qr-algorithm
1. 六个满足$i > j + 1$的元素$(i, j)$：$(3, 1)$、$(4, 1)$、$(5, 1)$、$(4, 2)$、$(5, 2)$和$(5, 3)$。
2. 由@eq:nla-qr-step可知，新矩阵为$Q^{\mathsf T} H Q$，其中$Q$是正交矩阵，这构成一个相似变换。
3. 元素$(2, 1)$每步缩小为原来的$9.9 / 10 = 0.99$倍。元素$(3, 2)$每步缩小为原来的$1 / 9.9$倍。
:::

::: answer chk:nla-krylov
1. $A e_1 = e_2$ 和 $A^2 e_1 = e_3$，所以 $\mathcal{K}_3(A, e_1) = \operatorname{span}\{e_1, e_2, e_3\}$。
2. $H_k = Q_k^{\mathsf T} A Q_k$是对称的。一个次对角线以下全为零的对称矩阵，其上对角线以上也全为零。
3. 因式是 $99/101 \approx 0.980$。我们需要 $2 \cdot 0.980^k \le 10^{-10}$，所以 $k \approx \ln(2 \cdot 10^{10}) / 0.0198 \approx 1200$。
:::

::: answer chk:nla-randomized
1. 30 个样本，概率为 1。
2. $QQ^{\mathsf T} A$的秩至多为$\ell$，且由@thm:eckart-young可知，任何秩至多为$\ell$的矩阵$B$都满足$\lVert A - B \rVert_2 \ge \sigma_{\ell + 1}$。
3. 五次方：$1$、$0.9^5 \approx 0.590$和$0.8^5 \approx 0.328$。
:::

## 练习题

::: solution exr:nla-epsilon
1. 对于`float32`，$\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.2 \cdot 10^{-7}$且$u = 2^{-24} \approx 6.0 \cdot 10^{-8}$，约有7位十进制数字。对于`bfloat16`，$\varepsilon_{\mathrm{mach}} = 2^{-7} \approx 7.8 \cdot 10^{-3}$且$u \approx 3.9 \cdot 10^{-3}$，有2到3位数字。
2. $1 + 2^{-53}$正好位于$1$和$1 + 2^{-52}$中间。平局时取末位为偶数的数，即$1$。所以$\operatorname{fl}(1 + u) = 1$。
3. 不对。对每个满足$u < x \le \varepsilon_{\mathrm{mach}}$的$x$，数$1 + x$都更接近$1 + \varepsilon_{\mathrm{mach}}$而不是$1$，所以$\operatorname{fl}(1 + x) > 1$。这样的$x$构成的集合没有最小元素；它的下确界是$u$。
:::

::: solution exr:nla-hessenberg-3
取$v = (3, 4) - (-5, 0) = (8, 4)$，或取其缩放后的$(2, 1)$。则$P = I - 2 vv^{\mathsf T} / v^{\mathsf T} v = \begin{bmatrix} -3/5 & -4/5 \\ -4/5 & 3/5 \end{bmatrix}$，且$P(3, 4) = (-5, 0)$。将$A$的第2行和第3行乘以$P$，得到第$(-5, -3/5, -11/5)$行和第$(0, -4/5, 2/5)$行。然后用$P$交换第2列和第3列：
$$ H = \begin{bmatrix} 1 & -2 & -1 \\ -5 & 53/25 & -21/25 \\ 0 & 4/25 & 22/25 \end{bmatrix} . $$
$(3, 1)$的值为0，因此$H$是上Hessenberg矩阵，其迹为$1 + 53/25 + 22/25 = 4$，也就是$A$的迹。
:::

::: solution exr:nla-wilkinson-matrix
所有候选主元的大小都是1，因此不交换行。第一步将第1行加到第2、3和4行，最后一列变为$(1, 2, 2, 2)$。第二步将第2行加到第3和第4行，最后一列变为$(1, 2, 4, 4)$。第三步将第3行加到第4行。因此
$$ U = \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 4 \\ 0 & 0 & 0 & 8 \end{bmatrix} , $$
$L$在对角线以下的每个位置都是$-1$，且$\rho_4 = 8 = 2^3$。
:::

::: solution exr:nla-krylov-dim
$\mathcal{K}_1 = \operatorname{span}\{(1, 1, 0)\}$。由于$Ab = (1, 2, 0)$，$\mathcal{K}_2$是平面$z = 0$。由于$A^2 b = (1, 4, 0)$在该平面内，$\mathcal{K}_3 = \mathcal{K}_2$。向量$b$仅是特征向量$e_1$和$e_2$的线性组合，它们的张成空间在$A$下不变。解$x = (1, \frac{1}{2}, 0)$属于$\mathcal{K}_2$，且由@thm:nla-cg-optimal可知$x_2$在$\mathcal{K}_2$上使误差最小，所以$x_2 = x$。
:::

::: solution exr:nla-qr-by-hand
1. $H = QR$与$Q = \frac{1}{\sqrt{5}} \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$和$R = \frac{1}{\sqrt{5}} \begin{bmatrix} 5 & 4 \\ 0 & -3 \end{bmatrix}$。然后$H' = RQ = \frac{1}{5} \begin{bmatrix} 13 & -6 \\ -6 & -3 \end{bmatrix}$。元素$(2, 1)$从$2$变为$-1.2$。长期来看，每一步约将其乘以$\lvert -1 / 3 \rvert$。
2. $H - I = \begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix} = QR$与$Q = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$和$R = 2I$。然后$RQ + I = H$。平移量$1$位于$3$和$-1$的中点，因此因子$\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$为1。
3. $H - 3I = \begin{bmatrix} -2 & 2 \\ 2 & -2 \end{bmatrix} = QR$与$Q = \frac{1}{\sqrt{2}} \begin{bmatrix} -1 & 1 \\ 1 & 1 \end{bmatrix}$和$R = \begin{bmatrix} 2\sqrt{2} & -2\sqrt{2} \\ 0 & 0 \end{bmatrix}$。然后$RQ = \begin{bmatrix} -4 & 0 \\ 0 & 0 \end{bmatrix}$和$H' = \begin{bmatrix} -1 & 0 \\ 0 & 3 \end{bmatrix}$。所以$h'_{21} = 0$且$h'_{22} = 3$：一步就求得特征值。
:::

::: solution exr:nla-cg-two-steps
从$r_0 = p_0 = (1, 2)$开始。然后是$A p_0 = (6, 7)$、$\alpha_0 = 5/20 = 1/4$、$x_1 = (1/4, 1/2)$和$r_1 = (-1/2, 1/4)$，配合$r_1^{\mathsf T} r_0 = 0$。接着是$\beta_0 = (5/16)/5 = 1/16$和$p_1 = (-7/16, 3/8)$，配合$p_1^{\mathsf T} A p_0 = -42/16 + 21/8 = 0$。然后是$A p_1 = (-11/8, 11/16)$、$\alpha_1 = (5/16)/(110/128) = 4/11$和
$$ x_2 = \left( \tfrac{1}{4}, \tfrac{1}{2} \right) + \tfrac{4}{11} \left( -\tfrac{7}{16}, \tfrac{3}{8} \right) = \left( \tfrac{1}{11}, \tfrac{7}{11} \right) . $$
确实 $A x_2 = (11/11, 22/11) = b$，且 $r_2 = 0$。
:::

::: solution exr:nla-outer-product
乘积$1 \cdot 1 = 1$和$1 \cdot (1 + \varepsilon) = 1 + \varepsilon$是精确的。乘积$(1 + \varepsilon)^2 = 1 + 2\varepsilon + \varepsilon^2$舍入为$1 + 2\varepsilon$，因为1附近的间距是$\varepsilon$，且$\varepsilon^2 < \varepsilon / 2$。所以
$$ \operatorname{fl}(x y^{\mathsf T}) = \begin{bmatrix} 1 & 1 + \varepsilon \\ 1 + \varepsilon & 1 + 2\varepsilon \end{bmatrix} , \qquad \det = 1 + 2\varepsilon - (1 + \varepsilon)^2 = -\varepsilon^2 \neq 0 . $$
由@eq:nla-model可知，每个元素的相对误差至多为$u$。但矩阵$\hat{x} \hat{y}^{\mathsf T}$的秩至多为1，因此计算得到的矩阵不是在$x$和$y$附近的任何两个向量的精确外积。
:::

::: solution exr:nla-ritz-bounds
在精确算术中，$T_k = Q_k^{\mathsf T} A Q_k$是$T_{k + 1}$的前导$k \times k$块。由@cor:man-interlacing可知，$T_k$的特征值与$T_{k + 1}$的特征值交错，所以$\theta^{(k)}_{\max} \le \theta^{(k + 1)}_{\max}$。对于第二个不等式，由@thm:rayleigh可知，$\theta^{(k)}_{\max}$是$y^{\mathsf T} T_k y / y^{\mathsf T} y$的最大值。取$x = Q_k y$，我们有$x^{\mathsf T} x = y^{\mathsf T} y$和$x^{\mathsf T} A x = y^{\mathsf T} T_k y$。所以$\theta^{(k)}_{\max}$是$A$的瑞利商的一个取值，而它至多为$\lambda_{\max}(A)$。
:::

::: solution exr:nla-qr-power
对于$k = 1$：$A = Q_1 R_1$，且$H_1 = R_1 Q_1 = Q_1^{\mathsf T} A Q_1$。假设对$k - 1$这两个结论都成立。则$H_k = R_k Q_k = Q_k^{\mathsf T} H_{k - 1} Q_k = Q_k^{\mathsf T} \bar{Q}_{k - 1}^{\mathsf T} A \bar{Q}_{k - 1} Q_k = \bar{Q}_k^{\mathsf T} A \bar{Q}_k$。至于幂，$A \bar{Q}_{k - 1} = \bar{Q}_{k - 1} H_{k - 1} = \bar{Q}_{k - 1} Q_k R_k$。因此
$$ A^k = A \bar{Q}_{k - 1} \bar{R}_{k - 1} = \bar{Q}_{k - 1} Q_k R_k \bar{R}_{k - 1} = \bar{Q}_k \bar{R}_k . $$
:::

::: solution exr:nla-rsvd-exact
一次运行打印出：$\ell = 4$对应$0.158$，$\ell = 5$对应$2.0 \cdot 10^{-15}$，$\ell = 8$对应$1.5 \cdot 10^{-15}$。对于$\ell = 4$，矩阵$QQ^{\mathsf T} A$的秩至多为4，因此由@thm:eckart-young可知误差至少为$\sigma_5 = 1/16$。四个随机样本找不到最优的4维子空间，所以误差更大。对于$\ell = 5$，@prop:nla-range-exact说明这些样本张成$A$的值域，误差来自舍入。对于$\ell = 8$，额外样本对值域没有贡献，误差保持在舍入水平。
:::

::: hint exr:nla-tridiagonal
若$A$是对称的，则$Q^{\mathsf T} A Q$也是对称的；并且对称的Hessenberg矩阵是三对角的。计算QR步时，将@eq:nla-qr-step和@thm:nla-qr-step结合使用。只存储对角线和次对角线元素，并统计每次旋转改动的元素个数。
:::

::: hint exr:nla-shift-exact
$H - sI$的前$n - 1$列线性无关，因为次对角线元素非零。于是这些旋转给出一个$R$，其前$n - 1$个对角元素非零，而$\det R = 0$迫使$r_{nn} = 0$。这样，$R$和$RQ$的最后一行都是0。
:::

::: hint exr:nla-lanczos-from-arnoldi
在Arnoldi方法中$h_{ij} = q_i^{\mathsf T} A q_j$。由于$H_k$是对称三对角矩阵，对$i < j - 1$有$h_{ij} = 0$，且$h_{j - 1, j} = h_{j, j - 1} = \beta_{j - 1}$。
:::

::: hint exr:nla-cg-chebyshev
映射$\lambda \mapsto (\lambda_{\max} + \lambda_{\min} - 2\lambda)/(\lambda_{\max} - \lambda_{\min})$把$[\lambda_{\min}, \lambda_{\max}]$映到$[-1, 1]$，其中$\lvert T_k \rvert \le 1$，并把0映到$z = (\kappa + 1)/(\kappa - 1)$。对于$z > 1$，$T_k(z) = \frac{1}{2}\bigl((z + \sqrt{z^2 - 1})^k + (z - \sqrt{z^2 - 1})^k\bigr)$，且$z + \sqrt{z^2 - 1} = (\sqrt{\kappa} + 1)/(\sqrt{\kappa} - 1)$。
:::
