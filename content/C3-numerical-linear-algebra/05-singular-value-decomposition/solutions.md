---
title: 答案与解法
---

## 自我检测

::: answer chk:svdc-opening
1. 它是对称的，且$x^{\mathsf T} A x$是$\lvert \sum_j x_j e^{\mathrm i j \omega} \rvert^{2}$与高斯函数傅里叶变换的积分，而该傅里叶变换为正。因此$A$是正定的。
2. 在误差大小为$10^{-8}$的情况下，该矩阵无法与秩为44的矩阵区分开来。
3. $64 \varepsilon_{\mathrm{mach}} = 128 u$.
:::

::: answer chk:svdc-perturbation
1. 绝对误差最多为$10^{-15}$，相对误差为$10^{-5}$，因此约为5位数字。
2. $J(A)$的特征值为$\pm 3 \sqrt 5$和$\pm \sqrt 5$，由@prop:svdc-jordan-wielandt和@exr:svdc-running得出。
3. 数值的变化最多为$\lVert E \rVert_2$。向量的变化大约是$\lVert E \rVert_2$除以它与最近的另一个奇异值之间的距离；这个距离可能很小。
:::

::: answer chk:svdc-bidiagonal
1. 从左边取四个，从右边取两个，如@fig:svdc-bidiagonal-steps。
2. $B^{\mathsf T} B = \begin{pmatrix} 1 & 3 \\ 3 & 13 \end{pmatrix}$.
3. 不对。这里花$4 n^{3}$，而另一种方法花$\tfrac83 n^{3}$。
:::

::: answer chk:svdc-golub-reinsch
1. 在$d_{lo}$、$f_{lo}$以及依赖于块的最后两列的平移上。
2. 相对于$\lVert B \rVert_2$做检验，会把与小奇异值相比偏大的元素置零，从而破坏掉这个小奇异值。相对于相邻元素做检验更安全，但把$f_i$置为0不是缩放，所以@thm:svdc-demmel-kahan不涵盖这种情况。Demmel与Kahan使用更严格的检验，以获得完全的相对精度。
3. 每个新元素都是旧元素的乘积或商，各带一个小的相对误差，所以@thm:svdc-demmel-kahan适用。带移位的步骤要减去$\mu$，可能发生抵消。
:::

::: answer chk:svdc-rank
1. 是3。因为$10^{-3} > 10^{-6} + 10^{-7}$且$10^{-9} < 10^{-6} - 10^{-7}$，所以@eq:svdc-rank-gap成立，秩不变。
2. $10 (1000 + 800 + 1) = 18010$，而$8 \cdot 10^{5}$。
3. $\sigma_6$，由@prop:svdc-truncated-error得出。
:::

::: answer chk:svdc-regularization
1. 它们是$u_i^{\mathsf T} b_{\mathrm{ex}} + u_i^{\mathsf T} e$。第一部分随$\sigma_i$减小，而第二部分对每个$i$的大小都是$\lVert e \rVert / 8$。
2. $9 / 10$.
3. 一次SVD花费$O(n^{3})$，之后每次$\lambda$花费$O(n)$，而每次QR花费$O(n^{3})$。
:::

::: answer chk:svdc-tls
1. 如果$A$具有满列秩，则$\sigma_{n + 1}(C) = 0 < \sigma_n(A)$，且$x_{\mathrm{TLS}}$是$A x = b$的精确解，也是$x_{\mathrm{LS}}$。
2. $t$中的误差使数据点沿水平方向散开；最小二乘只修正$y$，于是把直线压平。总最小二乘两个方向的误差都修正。
3. 然后 $\sigma_n(A) = 0 \le \sigma_{n + 1}(C)$，并在第3行停止。
:::

::: solution exr:svdc-running
1. $A^{\mathsf T} A = \begin{pmatrix} 25 & 20 \\ 20 & 25 \end{pmatrix}$，其特征值为$45$和$5$，对应于$(1, 1)$和$(1, -1)$。因此$\sigma_1 = 3 \sqrt 5$和$\sigma_2 = \sqrt 5$。
2. $\sigma_1 \sigma_2 = 15 = \lvert \det A \rvert$，和 $45 + 5 = 9 + 16 + 25$。
3. 若$A + E$是奇异的，则$\sigma_2(A + E) = 0$，且该定理给出$\lVert E \rVert_2 \ge \sqrt 5$。矩阵$E = -\sqrt 5 \, u_2 v_2^{\mathsf T}$实现了这一结果。
:::

::: solution exr:svdc-rank-diag
秩为 2，最接近的秩为 2 的矩阵是 $\operatorname{diag}(1, 10^{-3}, 0)$，距离为 $10^{-12}$。条件 $10^{-3} > 10^{-8} + \eta$ 和 $10^{-12} < 10^{-8} - \eta$ 对 $\eta < 10^{-8} - 10^{-12}$ 成立。
:::

::: solution exr:svdc-tik-half
在$\sigma = \lambda$处，因子为$\lambda^{2} / (2 \lambda^{2})$。在$\sigma = \sqrt{99} \, \lambda \approx 9.95 \lambda$处为$0.99$，在$\sigma = \lambda / \sqrt{99} \approx 0.1005 \lambda$处为$0.01$，靠近图中$10 \lambda$和$\lambda / 10$这两个数量级。
:::

::: solution exr:svdc-jordan-wielandt
$J(A) (u_i, \pm v_i) = (\pm A v_i, A^{\mathsf T} u_i) = (\pm \sigma_i u_i, \sigma_i v_i) = \pm \sigma_i (u_i, \pm v_i)$. 对于 $j > n$，$u_j$与$A$的像空间正交，因此 $A^{\mathsf T} u_j = 0$且$J(A)(u_j, 0) = 0$。经过由$1/\sqrt 2$缩放第一个$2n$后，$2n + (m - n) = m + n$向量成为正交归一的，因此它们构成一组完整的特征向量。在$3 \times 2$的例子中，特征值为$\pm 2$、$\pm 1$和$0$。
:::

::: solution exr:svdc-bidiag-cost
$P_k$的长度为$m - k + 1$，作用于列$k + 1, \dots, n$，耗时$4(m - k + 1)(n - k)$次浮点运算。$Q_k$的长度为$n - k$，作用于行$k + 1, \dots, m$，耗时$4(m - k)(n - k)$次浮点运算。主导项的和为$8 \sum_{j = 0}^{n - 1} (m - j)(n - j) \approx 8 (\tfrac12 m n^{2} - \tfrac16 n^{3})$，如同@prop:qrl-householder-cost的证明所示。
:::

::: solution exr:svdc-distance
若$A + E$是奇异的，则$\sigma_n(A + E) = 0$，且@thm:svdc-perturbation得出$\lVert E \rVert_2 \ge \sigma_n$。矩阵$E = -\sigma_n u_n v_n^{\mathsf T}$的范数为$\sigma_n$，且$(A + E) v_n = 0$。最后$\lVert A^{-1} \rVert_2 = 1/\sigma_n$。
:::

::: solution exr:svdc-stacked
Gram矩阵$A^{\mathsf T} A + \lambda^{2} I = V (\Sigma^{\mathsf T} \Sigma + \lambda^{2} I) V^{\mathsf T}$的特征值为$\sigma_i^{2} + \lambda^{2}$。因此，条件数为$((\sigma_1^{2} + \lambda^{2}) / (\sigma_n^{2} + \lambda^{2}))^{1/2}$。堆叠矩阵的Householder QR分解是向后稳定的（@thm:qrl-householder-stable）。构造$A^{\mathsf T} A$会使得条件数平方，对于较小的$\lambda$，它会引入大小为$u \sigma_1^{2}$的舍入误差，这些误差可能超过$\lambda^{2}$。
:::

::: solution exr:svdc-tsvd-min
给定$y = V^{\mathsf T} x$和$c = U^{\mathsf T} b$，有$\lVert A_k x - b \rVert^{2} = \sum_{i \le k} (\sigma_i y_i - c_i)^{2} + \sum_{i > k} c_i^{2}$。最小值点满足：当$i \le k$时$y_i = c_i / \sigma_i$，当$i > k$时$y_i$可取任意值。因此，$x = x_k + w$，其中$w$属于$v_{k + 1}, \dots, v_n$与$\lVert x \rVert^{2} = \lVert x_k \rVert^{2} + \lVert w \rVert^{2}$的线性张成。
:::

::: solution exr:svdc-chan
QR 的运算量是$2 m n^{2} - \tfrac23 n^{3}$，在$R$上做@alg:svdc-bidiagonalize的运算量是$4 n^{3} - \tfrac43 n^{3} = \tfrac83 n^{3}$，合计$2 m n^{2} + 2 n^{3}$。当$2 m n^{2} > \tfrac{10}{3} n^{3}$时，它小于$4 m n^{2} - \tfrac43 n^{3}$，即$m > \tfrac53 n$。当$m / n \to \infty$时，运算量的比值趋于$\tfrac12$。
:::

::: solution exr:svdc-perturbation
在@lem:weyl-singular中取$X = A$、$Y = E$和$j = 1$，得$\sigma_i(A + E) \le \sigma_i(A) + \lVert E \rVert_2$。取$X = A + E$和$Y = -E$，得$\sigma_i(A) \le \sigma_i(A + E) + \lVert E \rVert_2$。对特征值，由$A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$和$E = \begin{pmatrix} 0 & 0 \\ \epsilon & 0 \end{pmatrix}$可得特征值$\pm \sqrt{\epsilon}$；当$\epsilon < 1$时，这些特征值的变动超过$\lVert E \rVert_2 = \epsilon$。
:::

::: solution exr:svdc-filter
由完整奇异值分解，有$A^{\mathsf T} A + \lambda^{2} I = V (\Sigma^{\mathsf T} \Sigma + \lambda^{2} I) V^{\mathsf T}$和$A^{\mathsf T} b = V \Sigma^{\mathsf T} c$。因此$V^{\mathsf T} x_\lambda$的元素为$\sigma_i c_i / (\sigma_i^{2} + \lambda^{2}) = \varphi_i c_i / \sigma_i$。当$\lambda \to 0$时，对$\sigma_i > 0$有$\varphi_i \to 1$，而$\sigma_i = 0$的项为 0。极限是$\sum_{\sigma_i > 0} (c_i / \sigma_i) v_i = A^{+} b$，满列秩时即为$x_{\mathrm{LS}}$。
:::

::: solution exr:svdc-tls
$C^{\mathsf T} C v = \sigma^{2} v$的上部读作$A^{\mathsf T} A w + A^{\mathsf T} b \, v_{n + 1} = \sigma^{2} w$，其中$w = (v_1, \dots, v_n)$。两边除以$-v_{n + 1}$，得$A^{\mathsf T} A x - A^{\mathsf T} b = \sigma^{2} x$。在$A$的奇异值分解中，$x_{\mathrm{TLS}}$的系数是$\sigma_i c_i / (\sigma_i^{2} - \sigma^{2})$，$x_{\mathrm{LS}}$的系数是$c_i / \sigma_i$。由于$\sigma_i > \sigma \ge 0$，前者的每一项至少与后者的对应项一样大。
:::

::: solution exr:svdc-implicit-shift
$T$的非对角线元素为$d_i f_i \ne 0$，因此$T - \mu I$是未约化且非奇异的。在它的QR分解$R$中，$Q = (T - \mu I) R^{-1}$是非奇异的，且为上赫申伯格矩阵，具有$q_{k + 1, k} \ne 0$。则$Q^{\mathsf T} T Q = R Q + \mu I$也是上赫申伯格矩阵，且其次对角线元素非零，且它是对称的，因此是未约化的三对角矩阵。矩阵$\bar B^{\mathsf T} \bar B = \bar V^{\mathsf T} T \bar V$是三对角矩阵，其元素为$\bar V e_1 = \pm Q e_1$。根据递推关系@eq:arn-lanczos，$Q$的每一列由前两列按符号决定得出，因为非对角线元素非零。$\bar V$的列也满足相同的递推关系。归纳可得$\bar V = Q D$，进而得到@eq:svdc-implicit。
:::

::: solution exr:svdc-lcurve
对$\sigma_i > 0$有$\varphi_i' = d\varphi_i / d\lambda = -2 \lambda \sigma_i^{2} / (\sigma_i^{2} + \lambda^{2})^{2} < 0$。在@eq:svdc-lnorms中，$\rho^{2}$的项增大，$\eta^{2}$的项减小；若存在$c_i \ne 0$满足$\sigma_i > 0$，则变化是严格的。接下来，$d(\eta^{2}) / d\lambda = \sum 2 \varphi_i \varphi_i' c_i^{2} / \sigma_i^{2}$，$d(\rho^{2}) / d\lambda = -\sum 2 (1 - \varphi_i) \varphi_i' c_i^{2}$。由于$\varphi_i / \sigma_i^{2} = 1/(\sigma_i^{2} + \lambda^{2}) = (1 - \varphi_i) / \lambda^{2}$，该比值为$-1/\lambda^{2}$。
:::

::: solution exr:svdc-demmel-kahan
由极小极大刻画，有$\sigma_i(X Y) \le \lVert X \rVert_2 \sigma_i(Y)$和$\sigma_i(Y X) \le \lVert X \rVert_2 \sigma_i(Y)$，这就得到第一个结论。要把$d_k$乘以$\alpha$，取$D_1$：其第$k, \dots, n$和$D_2$行置为$\alpha$，第$k + 1, \dots, n$列置为$1/\alpha$，其余位置为 1。要把$f_k$缩放，取$D_2$：其第$k + 1, \dots, n$和$D_1$列置为$\alpha$，第$k + 1, \dots, n$行置为$1/\alpha$。每次缩放使每个$\sigma_i$的变化幅度不超过$\max(\lvert \alpha \rvert, 1/\lvert \alpha \rvert)$。依次进行这$2n - 1$次缩放，并把各因子相乘。
:::

::: solution exr:svdc-history
Stewart[@stewart1993]指出，Beltrami 用$A^{\mathsf T} A$和$A A^{\mathsf T}$的特征向量，研究了奇异值互不相同的实方阵。Jordan 独立地通过在单位向量上最大化$x^{\mathsf T} A y$并作降阶，处理了一般情形。Schmidt 于 1907 年为积分算子证明了这一逼近定理。Eckart 和 Young 于 1936 年对矩阵重新发现了它[@eckart1936]，于是它以他们的名字命名。
:::

::: solution exr:svdc-deblur
在噪声情况下，$10^{-2}$ 的系数比 $10^{-4}$ 更早达到噪声水平，因此可用的项更少，误差更大。跳跃部分保持模糊，因为需要较晚的奇异向量。在二维情况下，$B = A X A$ 对应于对称的 $A$，而 $\hat X = V F V^{\mathsf T}$ 与 $f_{ij} = \varphi_{ij} (u_i^{\mathsf T} B u_j) / (\sigma_i \sigma_j)$ 相关。
:::

::: solution exr:svdc-lean
`Matrix.mul_fin_two`把乘积变成一个由四个元素$3 \cdot 3 + 4 \cdot 4$等组成的矩阵，`norm_num`对它们求值。`Matrix.det_fin_two_of`给出$25 \cdot 25 - 20 \cdot 20 = 225$。

```lean
import Mathlib

theorem svdc_gram :
    !![(3 : ℝ), 4; 0, 5] * !![(3 : ℝ), 0; 4, 5] = !![25, 20; 20, 25] ∧
      (!![(25 : ℝ), 20; 20, 25]).det = 225 := by
  constructor
  · rw [Matrix.mul_fin_two]
    norm_num
  · rw [Matrix.det_fin_two_of]
    norm_num
```
:::
