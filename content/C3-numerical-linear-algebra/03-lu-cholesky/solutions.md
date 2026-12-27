---
title: 答案与解法
---

## 自我检测

::: answer chk:luc-opening
1. $L = \begin{pmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ -1 & -1 & 1 \end{pmatrix}$和$U = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 4 \end{pmatrix}$。$LU$的第2行是$-(1, 0, 1) + (0, 1, 2) = (-1, 1, 1)$，第3行是$-(1, 0, 1) - (0, 1, 2) + (0, 0, 4) = (-1, -1, 1)$。
2. 所有大小不超过$2^{53}$的整数都能在双精度中精确表示，所以$2^{52} + 1$可以精确表示。在$2^{53}$和$2^{54}$之间，相邻数的间隔为2，所以$2^{53} + 2$可以精确表示，而$2^{53} + 1$不行。
3. $W_4^{-1}$的各行是$(\frac12, -\frac14, -\frac18, -\frac18)$、$(0, \frac12, -\frac14, -\frac14)$、$(0, 0, \frac12, -\frac12)$和$(\frac12, \frac14, \frac18, \frac18)$。每行绝对值之和为1，它们与$W_4$的乘积是$I$。
:::

::: answer chk:luc-lu
1. 乘数是$4/2 = 2$和$8/2 = 4$。活动块是$\begin{pmatrix} 3 & 3 \\ 7 & 9 \end{pmatrix} - \begin{pmatrix} 2 \\ 4 \end{pmatrix} (1, 1) = \begin{pmatrix} 1 & 1 \\ 3 & 5 \end{pmatrix}$。
2. 它执行$2n^{2}$次浮点运算，每个元素一次乘法、一次减法。它读取$A$、$x$和$y$，写入$A$，共涉及$2n^{2} + 2n$个数。它是等级2运算，比值低于1。
3. 它是等级3运算。它读取$T$，约$n^{2}/2$个数；读取$B$，并写入$X$。因此共移动约$\frac{5}{2} n^{2}$个数，比值约为$2n/5$。
:::

::: answer chk:luc-pivoting
1. 部分主元选法交换行，得到$\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$，乘子为$\frac12$，且$u_{22} = \frac32$。各阶段中最大的元素都是2，与$A$相同，所以$\rho_2 = 1$。完全主元选法把第一个大小为2的元素，即$(1, 2)$，作为主元，并交换列。得到相同的矩阵和$\rho_2 = 1$。
2. 扫描第1列时，在$(2, 1)$处找到元素2。扫描第2行，没有找到更大的元素，所以经过2次扫描后停止搜索，主元为2。它不是矩阵中最大的元素，最大的是3。
3. $f(3) = \sqrt{3} \, (2 \cdot 3^{1/2})^{1/2} \approx 3.22$.
:::

::: answer chk:luc-schur
1. $S = 5 - 2 \cdot \frac14 \cdot 2 = 4$，且$\det A = 4 \cdot 4 = 16$。
2. 如果$A$是对称的，那么$A_{11}$和$A_{22}$也是对称的，并且$A_{21} = A_{12}^{\mathsf T}$。所以$S^{\mathsf T} = A_{22}^{\mathsf T} - A_{12}^{\mathsf T} A_{11}^{-\mathsf T} A_{21}^{\mathsf T} = A_{22} - A_{21} A_{11}^{-1} A_{12} = S$。
3. 全部为正5。每个主元都是某个舒尔补的$(1, 1)$元素，根据@thm:luc-schur-spd，这些舒尔补都是正定的。
:::

::: answer chk:luc-symmetric
1. 在第1列中，$\lambda = 1$，$r = 2$，且$\lvert a_{11} \rvert = 0$，所以情形1和情形2都不成立。在第2列中，$\sigma = 1$，且$\lvert a_{22} \rvert = 0 < \alpha$，所以情形3不成立。情形4取$J$本身作为2阶主元：$L = I$，$D = J$。
2. $\alpha = (1 + 4.1231)/8 \approx 0.6404$ 和 $1 + 1/\alpha \approx 2.56$。
3. 如果 $A^{\mathsf T} = A$，那么 $(P A P^{\mathsf T})^{\mathsf T} = P A^{\mathsf T} P^{\mathsf T} = P A P^{\mathsf T}$。
:::

::: answer chk:luc-estimate
1. 由$x = (\frac12, \frac12)$得：$y = (1, \frac12)$，$\gamma = \frac32$，$\xi = (1, 1)$，$z = (2, 1)$。由于$\lVert z \rVert_\infty = 2 > z^{\mathsf T} x = \frac32$，方法转到$e_1$。在那里，$y = (2, 0)$，$\gamma = 2$，按零元素规则有$\xi = (1, 1)$，且$z = (2, 1)$。现在$z^{\mathsf T} e_1 = 2 = \lVert z \rVert_\infty$，方法停止，结果为$\gamma = 2 = \lVert B \rVert_1$。
2. 1-范数的单位球是一个有$2n$个顶点的多面体，所以凸函数$\lVert B x \rVert_1$的最大值在某个顶点处取得，而顶点处的值是一个列和。2-范数的单位球没有顶点，而$\lVert B \rVert_2$是奇异值，需要用迭代单独求解。
3. 由@thm:dls-wilkinson可知，相对误差可能大到约$\kappa_1(A) u \approx 10^{12} \cdot 1.1 \cdot 10^{-16} \approx 10^{-4}$，因此只能相信约4位数字。这个估计是一个下界，所以真正的$\kappa_1(A)$可能更大，损失也更严重。
:::

::: answer chk:luc-refinement
1. $(10^{-15} + \frac34 \cdot 10^{-16})/(1 - \frac12) = 2.15 \cdot 10^{-15}$.
2. 该定理需要$c_n u_f \kappa(A) < \frac12$，所以$\kappa(A)$必须远小于$1/(2u_f) = 1024$，最多几百。
3. 极限$(\varphi + (1 - \eta)\psi)/(1 - 2\eta)$来自残差的误差$\varphi$和更新的误差$\psi$，它们在工作精度下产生。精度$u_f$只通过$\eta$起作用，它决定收敛速度，并且使极限最多相差一个因子$1/(1 - 2\eta)$。
:::

## 练习题

::: solution exr:luc-two-by-two
1. $l_{21} = 6/4 = \frac32$ 和 $u_{22} = 3 - \frac32 \cdot 3 = -\frac32$，所以 $L = \begin{pmatrix} 1 & 0 \\ \frac32 & 1 \end{pmatrix}$ 和 $U = \begin{pmatrix} 4 & 3 \\ 0 & -\frac32 \end{pmatrix}$。
2. 第1列中的较大数值是6，所以$P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$P A = \begin{pmatrix} 6 & 3 \\ 4 & 3 \end{pmatrix}$。然后$l_{21} = \frac23$和$u_{22} = 3 - \frac23 \cdot 3 = 1$，所以$L = \begin{pmatrix} 1 & 0 \\ \frac23 & 1 \end{pmatrix}$和$U = \begin{pmatrix} 6 & 3 \\ 0 & 1 \end{pmatrix}$。
3. $P b = (9, 7)$。前代求得$y = (9, 7 - 6) = (9, 1)$，回代求得$x_2 = 1$和$x_1 = (9 - 3)/6 = 1$。检验：$4 + 3 = 7$和$6 + 3 = 9$。
:::

::: solution exr:luc-blocked-cost
1. 由$m$行、$b$列组成的面板，在第$t$列处约有$m - t$个乘子，需要更新约$(m - t)(b - t)$个元素。按$m$的首项计，这需要约$\sum_t 2 m (b - t) \approx m b^{2}$次浮点运算。各面板的阶数为$m = n, n - b, \dots, b$，所以所有面板的代价约为$b^{2} \cdot b (1 + 2 + \dots + k) \approx \frac12 b^{3} k^{2} = \frac12 n^{2} b$。用单位下三角矩阵$L_{11}$求解，每个右端项约需$b^{2}$次浮点运算，全部为$b^{2} (m - b)$，这也约等于$\frac12 n^{2} b$。
2. 更新成本为$2 b (m - b)^{2}$次浮点运算，其中$m - b = i b$用于$i = 0, \dots, k - 1$。因此总数为$2 b^{3} \sum_{i < k} i^{2} = 2 b^{3} \frac{(k - 1) k (2k - 1)}{6} = \frac23 b^{3} k^{3} - b^{3} k^{2} + \frac13 b^{3} k = \frac23 n^{3} - n^{2} b + \frac13 n b^{2}$。
3. 面板的运算量占$\frac23 n^{3}$次浮点运算中的$\frac12 n^{2} b$，比例为$3b/(4n)$。当$n = 1000$、$b = 64$时，比例为$0.048$。测试`TestBlockedFlops`得到的计数是0.049。
:::

::: solution exr:luc-schur-three
1. $\begin{pmatrix} 5 & 1 \\ 1 & 6 \end{pmatrix} - \frac14 \begin{pmatrix} 2 \\ 2 \end{pmatrix} (2, 2) = \begin{pmatrix} 4 & 0 \\ 0 & 5 \end{pmatrix}$.
2. $A_{11}^{-1} = \frac{1}{16} \begin{pmatrix} 5 & -2 \\ -2 & 4 \end{pmatrix}$，所以$(2, 1) A_{11}^{-1} = (\frac12, 0)$，且$S = 6 - (\frac12, 0) \cdot (2, 1) = 5$。
3. @prop:luc-schur-det的第3部分指出，4在$\begin{pmatrix} 4 & 0 \\ 0 & 5 \end{pmatrix}$中的舒尔补是5。因此，由第1部分得$\det A = 4 \cdot 20 = 80$，由第2部分得$\det A = \det A_{11} \cdot 5 = 16 \cdot 5 = 80$。
:::

::: solution exr:luc-blas-levels
1. 在$2n + 1$个数上约需$2n$次浮点运算，属于第1级，比率接近1。
2. $A_{22}$的$n^{2}$个元素各自接受$b$次乘法和$b$次减法，因此共执行$2 n^{2} b$次浮点运算。它读取$A_{22}$、$L_{21}$和$U_{12}$，写入$A_{22}$，共$2 n^{2} + 2 n b$个数值。它是第3级运算。
3. $2 n^{2} b/(2 n^{2} + 2 n b) = n b/(n + b)$。当$n = 1000$且$b = 64$时，该比值为$64000/1064 \approx 60.2$，接近$b$。
:::

::: solution exr:luc-small-pivot
1. $d_1 = \varepsilon$，$l_{21} = 1/\varepsilon$，且$d_2 = 0 - l_{21}^{2} d_1 = -1/\varepsilon$。约化项$-1/\varepsilon$是$A_\varepsilon$中最大项的$1/\varepsilon$倍，所以增长趋于无穷。
2. 取$\lambda = 1$，$r = 2$，且$\lvert a_{11} \rvert = \varepsilon < \alpha$。于是$\sigma = 1$，因此情形2要求$\varepsilon \ge \alpha$，不成立；情形3要求$0 \ge \alpha$，也不成立。情形4把$A_\varepsilon$作为2阶枢轴，此时$L = I$，$D = A_\varepsilon$，且无增长。
3. 取$\lambda = 2$，$r = 3$，且$a_{11} = 0$，因此情形1和情形2不成立。在第3列中，$\sigma = 3$，且$a_{33} = 0$，所以情形3不成立。情形4交换第2、3行和第2、3列，取$E = \begin{pmatrix} 0 & 2 \\ 2 & 0 \end{pmatrix}$，并且$E^{-1} = \begin{pmatrix} 0 & \frac12 \\ \frac12 & 0 \end{pmatrix}$。舒尔补为$0 - (1, 3) E^{-1} (1, 3)^{\mathsf T} = -(\frac32 + \frac32) = -3$。所以$\det A = \det E \cdot (-3) = (-4)(-3) = 12$，沿第一行展开得$0 - 1 \cdot (0 - 6) + 2 \cdot (3 - 0) = 12$。
:::

::: solution exr:luc-schur-spd-converse
1. 设$M = \begin{pmatrix} I & 0 \\ A_{21} A_{11}^{-1} & I \end{pmatrix}$。由于$A_{12} = A_{21}^{\mathsf T}$，乘积$M \operatorname{diag}(A_{11}, S) M^{\mathsf T}$的四个块为$A_{11}$、$A_{12}$、$A_{21}$和$A_{21} A_{11}^{-1} A_{12} + S = A_{22}$。
2. $M$可逆，所以当$x$取遍所有向量时，$w = M^{\mathsf T} x$也取遍所有向量；并且$w \ne 0$当且仅当$x \ne 0$。由于$x^{\mathsf T} A x = w_1^{\mathsf T} A_{11} w_1 + w_2^{\mathsf T} S w_2$，矩阵$A$正定当且仅当$\operatorname{diag}(A_{11}, S)$正定。因为$A_{11}$正定，这等价于$S$正定：一个方向取$w_1 = 0$即可。
3. 把$> 0$换成$\ge 0$，同样的论证成立。
:::

::: solution exr:luc-wilkinson-four
1. 由@thm:luc-wilkinson-matrix，$U$的最后一列是$(1, 2, 4, 8)$，其余各元素的大小至多为1。所以$\rho_4 = 8/1 = 8$。
2. 第1列每个元素的大小都是1，所以搜索需要$a_{11}$。扫描第1行找到$a_{14} = 1$，它并不更大，所以第一个主元是$a_{11}$。第一步之后，第2至第4列中的活跃块为$\begin{pmatrix} 1 & 0 & 2 \\ -1 & 1 & 2 \\ -1 & -1 & 2 \end{pmatrix}$。扫描第2列时取第2行的元素1。扫描第2行在第4列找到2，扫描第4列没有找到更大的元素。所以第二个主元是2，位于$W_4$的$(2, 4)$处。其余步骤的主元是$-2$和$-2$，任何阶段的元素大小都不超过2。所以$\rho_4 = 2$。
3. 第一步时所有元素的大小都是1，其中第一个是$a_{11}$。第二步时，最大的元素大小为2，全在第4列，其中第一个在第2行。此后完全主元选择与王主元选择相同，且$\rho_4 = 2$。所以部分主元选择给出8，王主元和完全主元选择给出2。
:::

::: solution exr:luc-alpha
1. $4\alpha^{2} - \alpha - 1 = 0$的根是$(1 \pm \sqrt{17})/8$，其中正根是$(1 + \sqrt{17})/8 \approx 0.6404$。
2. 将$(1 + 1/\alpha)^{2} = 1 + 2/(1 - \alpha)$乘以$\alpha^{2}(1 - \alpha) > 0$。得到$(1 + \alpha)^{2} (1 - \alpha) = \alpha^{2}(1 - \alpha) + 2\alpha^{2}$，即$1 + \alpha - \alpha^{2} - \alpha^{3} = 3\alpha^{2} - \alpha^{3}$，也就是$4\alpha^{2} - \alpha - 1 = 0$。
3. 证明界定了每列消除后的增长量。一个阶数为1的步骤使最大项增长至多$1 + 1/\alpha$，该值随$\alpha$减小。一个阶数为2的步骤在两列中使最大项增长至多$1 + 2/(1 - \alpha)$，该值随$\alpha$增大。每列的增长上限是$1 + 1/\alpha$与$(1 + 2/(1 - \alpha))^{1/2}$中的较大者，当两者相等时该值最小，这正是第二部分的方程。
:::

::: solution exr:luc-schur-inverse
1. 由@prop:luc-schur-det得$\det A = \det A_{11} \det S$，所以$\det S \ne 0$。
2. 块消元给出$A = \begin{pmatrix} I & 0 \\ A_{21} A_{11}^{-1} & I \end{pmatrix} \begin{pmatrix} A_{11} & A_{12} \\ 0 & S \end{pmatrix}$。第二个因子的逆是$\begin{pmatrix} A_{11}^{-1} & -A_{11}^{-1} A_{12} S^{-1} \\ 0 & S^{-1} \end{pmatrix}$，第一个因子的逆是$\begin{pmatrix} I & 0 \\ -A_{21} A_{11}^{-1} & I \end{pmatrix}$。按相反顺序将它们相乘。乘积的块$(2, 2)$是$S^{-1}$。
3. 乘积为
$$ A^{-1} = \begin{pmatrix} A_{11}^{-1} + A_{11}^{-1} A_{12} S^{-1} A_{21} A_{11}^{-1} & -A_{11}^{-1} A_{12} S^{-1} \\ -S^{-1} A_{21} A_{11}^{-1} & S^{-1} \end{pmatrix} . $$
:::

::: solution exr:luc-lean-lu
`Matrix.mul_fin_two`逐项写出两个二阶矩阵的乘积，`norm_num`验证八个有理恒等式。

```lean
import Mathlib

theorem lu_four_three :
    !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 3 / 2, 1] * !![(4 : ℚ), 3; 0, -3 / 2] := by
  rw [Matrix.mul_fin_two]
  norm_num

theorem lu_four_three_pivot :
    !![(0 : ℚ), 1; 1, 0] * !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 2 / 3, 1] * !![(6 : ℚ), 3; 0, 1] := by
  rw [Matrix.mul_fin_two, Matrix.mul_fin_two]
  norm_num
```
:::

::: solution exr:luc-refinement-steps
1. 由定理得$\lVert e_{k + 1} \rVert \le c \lVert e_k \rVert + \beta$。由归纳法得$\lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \beta (1 + c + \dots + c^{k - 1}) = c^{k} \lVert e_0 \rVert + \beta (1 - c^{k})/(1 - c)$。
2. $c = 0.05/0.95 = 1/19 \approx 0.0526$，极限为$(10^{-15} + 0.95 \cdot 10^{-16})/0.9 \approx 1.22 \cdot 10^{-15}$。当$c^{k} \cdot 10^{-3}$低于约$8.8 \cdot 10^{-15}$时，该界低于$10^{-14}$。当$k = 8$时，$c^{8} \cdot 10^{-3} \approx 5.9 \cdot 10^{-14}$过大；当$k = 9$时，该界为$4.3 \cdot 10^{-15}$。所以$k = 9$。
3. 只有当下面的条件同时成立时，才能达到界$\lVert A^{-1} E_k \rVert \le \lVert A^{-1} \rVert \lVert E_k \rVert$：$E_k$把$e_k$映射到$A^{-1}$拉伸最多的方向，且$E_k$中所有舍入误差同号相加。这两种情况实际上都不会发生：$\lVert E_k \rVert$通常远小于$\gamma_{3n}^{f} \lVert \lvert \hat{L} \rvert \lvert \hat{U} \rvert \rVert$（@sec:bks-precision对求和说明了这一点），且$E_k e_k$只有一部分大小在不利方向上。
:::

::: solution exr:luc-hager-sign
1. 在$x = e_j$处，$y = B e_j = d_j D C e_j$，且$C e_j$的元素为正，所以$\xi = d_j d$。于是$z = B^{\mathsf T} \xi = d_j D C^{\mathsf T} D d = d_j D C^{\mathsf T} \mathbf{1}$，因为$D d = \mathbf{1}$。所以$\lvert z_l \rvert = \sum_i c_{il} = \lVert B e_l \rVert_1$，且$z^{\mathsf T} e_j = z_j = \lVert B e_j \rVert_1$。检验$\lVert z \rVert_\infty \le z_j$成立当且仅当第$j$列具有最大的1-范数。若不成立，该方法就转到具有最大1-范数的第$l$列，而在$e_l$处的同样计算表明它停在那里，且$\gamma = \lVert B \rVert_1$。
2. 若$y = B x$的符号为$s d$，其中$s = \pm 1$，则$\xi = s d$且$z = s D C^{\mathsf T} \mathbf{1}$，所以同样有$\lvert z_l \rvert = \lVert B e_l \rVert_1$。该方法在$x$处停止，仅当$z^{\mathsf T} x = \frac{1}{n} \sum_l s d_l \lVert B e_l \rVert_1$等于最大列范数。这需要对所有$l$都有$s d_l = 1$，且所有列范数相等，此时$\gamma = \lVert B x \rVert_1 = z^{\mathsf T} x = \lVert B \rVert_1$。否则，它转到范数最大的一列，由第1部分可知，它在第二步停在那里。当$D = I$时，$y = C x$的元素为正，所以其符号为$d = \mathbf{1}$。
3. $y = B (\frac12, \frac12) = (1, 1)$，$\gamma = 2$，$\xi = (1, 1)$，且$z = (2, 2)$。由于$\lVert z \rVert_\infty = 2 = z^{\mathsf T} x$，该方法在$\gamma = 2$处停止，而$\lvert B \rvert$的列和为4。这里$d = (1, -1)$，且$y$的符号$(1, 1)$不是$\pm d$。在面$x_1 + x_2 = 1$上靠近$x$处，$f(x') = 2(x_1' + x_2')$为常数，所以$x$是局部最大值，但不是全局最大值。Higham的向量给出$B v = (5, -7)$和$\lVert B v \rVert_1 / \lVert v \rVert_1 = 12/3 = 4 = \lVert B \rVert_1$。
:::

::: solution exr:luc-blocked-order
1. 对各个面板归纳。在不分块形式中，第$j$列在步骤$t = 1, \dots, k - 1$中逐个接受减法$- l_{it} u_{tj}$。在分块形式中，第$k$至$e - 1$列组成的面板在之前每个分块步骤中都是$A_{22}$的一部分。每次更新$A_{22} - L_{21} U_{12}$都按$t$递增的顺序把本块的减法依次作用于它。所以在面板被分解之前，它的各列已按相同顺序接受了相同的减法，数值也相同。面板内部运行不分块的循环，所以主元搜索看到相同的数值，选出相同的行。两种形式的行交换都作用于整行。
2. 位于面板右侧第$j \ge e$列的元素$(i, j)$接受$t = k, \dots, e - 1$的减法。若$i < e$，它在求解$U_{12}$时接受这些减法，顺序为$t = k, \dots, i - 1$，用的是其上方各行的最终值$u_{tj}$。若$i \ge e$，它在更新时接受这些减法，顺序为$t = k, \dots, e - 1$，用的是$U_{12}$的最终值$u_{tj}$。在不分块形式中，它在步骤$t = k, \dots, \min(i, e) - 1$接受这些减法，$u_{tj}$相同，乘子$l_{it}$也相同。
3. IEEE算术中每次运算都以固定方式舍入精确结果，所以对相同数值做相同运算会得到相同结果；由归纳法，所有数值都一致。融合乘加只把$a - l u$舍入一次，而不是两次。如果一种形式融合而另一种不融合，因子可能在最后几位不同，主元搜索中接近相等的情况甚至可能因此选择不同的行。Go允许编译器在某些处理器上融合$x y + z$，而显式转换`float64(x*y)`可以阻止这种融合。
:::

::: solution exr:luc-rook-search
1. $B = \begin{pmatrix} 1 & 2 & 0 & 0 \\ 0 & 3 & 4 & 0 \\ 0 & 0 & 5 & 6 \\ 0 & 0 & 0 & 7 \end{pmatrix}$。依次扫描第1列、第1行、第2列、第2行、第3列、第3行和第4列，得到元素1、2、3、4、5、6和7。扫描第4行没有找到更大的元素。共扫描8次，主元为7。
2. 每次扫描（除第一次外）要么移动到一个严格更大的项，要么结束搜索，因此当前项的大小严格递增。假设列$c$被扫描了两次。第一次扫描移动到了列$c$中最大的项，其大小为$s$，且此后所有当前项都大于$s$。但第二次扫描从列$c$中的一个当前项开始，该项的大小至多为$s$。这导致矛盾。行的情况也一样。因此，列最多被扫描$m$次，行最多被扫描$m$次。
3. 阶数为$m$的活动块的一次扫描需要$m - 1$次比较，因此每一步最多需要$2m(m - 1)$次比较，整个因式分解最多需要$\sum_{m \le n} 2m(m - 1) \approx \frac23 n^{3}$次比较。阶数为$n$、满足$b_{ii} = 2i - 1$和$b_{i, i + 1} = 2i$的上双对角矩阵，由第1部分的论证可知，第一步需要进行$2n$次扫描。
:::

::: solution exr:luc-complete-conjecture
1. 哈达玛矩阵的行与列交换仍得到一个哈达玛矩阵 $G$，因此只需考虑在 $G$ 上不进行交换的消元过程，并假设该过程进行到底。最后一个主元是 $u_{nn} = \det G/\det G_{n - 1}$，其中 $G_{n - 1}$ 是阶数为 $n - 1$ 的首块。由克莱姆法则可知 $(G^{-1})_{nn} = \det G_{n - 1}/\det G$。由于 $G^{-1} = G^{\mathsf T}/n$，故有 $(G^{-1})_{nn} = g_{nn}/n = \pm 1/n$，所以 $u_{nn} = \pm n$ 且 $\rho_n \ge n$，因为 $G$ 的所有元素大小均为 1。对于 $n = 2$，由 $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ 得到 $u_{22} = -1 - 1 = -2$。对于阶数为 4 的哈达玛矩阵，其各行分别为 $(1, 1, 1, 1)$、$(1, -1, 1, -1)$、$(1, 1, -1, -1)$ 和 $(1, -1, -1, 1)$，完全主元选择得到的主元为 $1, -2, -2, 4$。
2. Gould 把这一搜索写成带约束的优化问题 [@gould1991]。未知量是矩阵的元素，目标是最后一个主元。约束条件是元素的绝对值不超过 1，并且在每一步完全选主元都取到对角元素。他用数值方法求解，找到了一个 13 阶矩阵，满足$\rho_{13} = 13.0205$。他还找到了满足$\rho_n > n$的矩阵，其中$n = 14$、15、16。在最优解处，许多约束取等号：主元与其他元素相等。这时舍入误差就可能改变主元的顺序，所以浮点运算的结果不能作为证明。用精确算术验证时，需要对舍入后的数据做一点小改动，然后确认了增长因子超过 13 [@edelman1992]。Higham 在 [@higham2002] 的第 9.4 节讲述了这个故事。
3. $f(13) \approx 30.9$，比 13.02 的两倍还要大。$n = 13$的真正值介于这两个数之间。
:::

::: solution exr:luc-benoit
1. 若$A x = b$，则$x = x_0 + w$在$x_0 = A^{\mathsf T} y$与$w$属于$A$的零空间时成立，且零空间与$A^{\mathsf T}$的像空间正交。因此$\lVert x \rVert_2^{2} = \lVert x_0 \rVert_2^{2} + \lVert w \rVert_2^{2}$对$w = 0$而言是最小的。条件$A x_0 = b$表示为$A A^{\mathsf T} y = b$。
2. $A A^{\mathsf T}$是对称的，且$y^{\mathsf T} A A^{\mathsf T} y = \lVert A^{\mathsf T} y \rVert_2^{2} > 0$对$y \ne 0$成立，因为$A^{\mathsf T}$的秩为$m$，所以其零空间是平凡的。步骤如下：形成$G = A A^{\mathsf T}$；通过@alg:cholesky对$G = L L^{\mathsf T}$进行分解；求解$L z = b$和$L^{\mathsf T} y = z$；并设定$x = A^{\mathsf T} y$。
3. 形成$G$需要计算$\frac12 m(m + 1)$个长度为$n$的内积，约需$\frac12 m^{2} n$次乘法。Cholesky 分解约需$\frac16 m^{3}$次乘法，而忽略对称性的消元法约需$\frac13 m^{3}$次乘法。求解以及$x = A^{\mathsf T} y$共需$O(m^{2} + m n)$次运算。当$m \ll n$时，形成$G$是主要开销。当$m = n$时，这项开销为$\frac12 n^{3}$，超过因式分解的开销；而利用对称性可以使因式分解的开销减半。
:::

::: solution exr:luc-growth-compute
用测试`TestRandomGrowth`得到$n = 100$时部分选主元、车选主元（rook pivoting）和完全选主元的平均增长因子$5.5$、$3.25$和$2.29$，如@sec:luc-pivoting所示；图中的程序给出$6.27$、$3.41$和$2.31$。当$n = 10$从 10 增加到 500 时，$\log \rho_n$相对于$\log n$的斜率约为 0.55、0.46 和 0.39。它们略低于 Trefethen 和 Schreiber 观察到的速率$\frac23$和$\frac12$。当$n$从 10 到 200 时，车选主元每步约需 2.5 到 3.1 次扫描。所以它的搜索开销约为部分选主元的三倍，总共约需$O(n^{2})$次比较，而完全选主元只需$\frac13 n^{3}$次比较。
:::
