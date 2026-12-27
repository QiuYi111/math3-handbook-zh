---
title: 总体最小二乘
---

最小二乘把所有误差都归于$b$：它尽量少改变$b$，使$A x = b$可解。许多拟合中矩阵本身也被测量。对两坐标都有误差的散点拟合直线时，最小二乘量的是竖直距离，而自然的度量是垂直距离。Pearson在1901年用这种方法拟合直线[@pearson1901]。Golub和Van Loan用SVD给出了分析[@golubvanloan1980]。

::: definition def:svdc-tls (总体最小二乘)
设 $A$ 是一个具有 $m > n$ 和 $b \in \mathbb R^{m}$ 的实数 $m \times n$ 矩阵，**总最小二乘问题**是
$$ \min \bigl\lVert [\Delta A, \; \Delta b] \bigr\rVert_F \quad \text{subject to} \quad (A + \Delta A) x = b + \Delta b . $$ {#eq:svdc-tls}
满足约束且修正量最小的向量$x$是总最小二乘解$x_{\mathrm{TLS}}$。
:::

记$C = [A, \; b]$，其大小为$m \times (n + 1)$，并令$\Delta C = [\Delta A, \; \Delta b]$。约束条件即$(C + \Delta C) z = 0$，其中$z = (x, -1)$。因此，我们寻找最接近$C$的矩阵，它有一个末分量不为 0 的零向量。由@thm:eckart-young可知，秩为$n$的最接近矩阵来自$C$的最后一个奇异三元组。

::: theorem thm:svdc-tls (总最小二乘问题的解)
设$C = [A, \; b]$的奇异值为$\sigma_1(C) \ge \dots \ge \sigma_{n + 1}(C)$，设$v$是$C$的单位右奇异向量，对应$\sigma_{n + 1}(C)$，其分量为$v_1, \dots, v_{n + 1}$。若
$$ \sigma_n(A) > \sigma_{n + 1}(C) , $$ {#eq:svdc-tls-cond}
则 $v_{n + 1} \ne 0$，问题 @eq:svdc-tls有唯一解
$$ x_{\mathrm{TLS}} = -\frac{1}{v_{n + 1}} \, (v_1, \dots, v_n)^{\mathsf T} , \qquad \Delta C = -C v v^{\mathsf T} , \qquad \lVert \Delta C \rVert_F = \sigma_{n + 1}(C) . $$ {#eq:svdc-tls-x}
它也解出了$(A^{\mathsf T} A - \sigma_{n + 1}(C)^{2} I) x = A^{\mathsf T} b$。
:::

::: proof
令$\sigma = \sigma_{n + 1}(C)$，设$\Delta C$与$x$满足约束条件，且$z = (x, -1)$。则$\Delta C z = -C z$，所以
$$ \lVert \Delta C \rVert_F \ge \lVert \Delta C \rVert_2 \ge \frac{\lVert \Delta C z \rVert}{\lVert z \rVert} = \frac{\lVert C z \rVert}{\lVert z \rVert} \ge \sigma , $$
因为$\sigma^{2}$是$C^{\mathsf T} C$的最小特征值。接下来看$v_{n + 1} \ne 0$：若$v = (w, 0)$满足$\lVert w \rVert = 1$，则$\sigma = \lVert C v \rVert = \lVert A w \rVert \ge \sigma_n(A)$，与@eq:svdc-tls-cond矛盾。所以$x$在@eq:svdc-tls-x中有定义，且$z = (x, -1) = -v / v_{n + 1}$。取$\Delta C = -C v v^{\mathsf T}$，得$(C + \Delta C) v = C v - C v = 0$，所以约束成立，且$\lVert \Delta C \rVert_F = \lVert C v \rVert \lVert v \rVert = \sigma$。该上界可以达到。

为证明唯一性，设解$x'$满足$\lVert \Delta C' \rVert_F = \sigma$，则链中取等号，所以$z' = (x', -1)$取到$\lVert C z \rVert / \lVert z \rVert$的最小值。于是$z'$是$C^{\mathsf T} C$属于$\sigma^{2}$的特征向量。该特征值是单重的。事实上，$A^{\mathsf T} A$是$C^{\mathsf T} C$的主子矩阵，由柯西交错定理（@cor:man-interlacing）得$\sigma_n(C) \ge \sigma_n(A) > \sigma$。所以$z'$是$v$的倍数，且$x' = x$。@exr:svdc-tls证明了最后一条结论。
:::

若@eq:svdc-tls-cond不成立，该问题可能无解或有多个解。函数`TLS`在这种情况下会返回错误。

::: algorithm alg:svdc-tls (总最小二乘)
1. $C \leftarrow [A, \; b]$
2. 计算$\sigma_n(A)$、$\sigma_{n + 1}(C)$，以及$C$对应于$\sigma_{n + 1}(C)$的右奇异向量$v$
3. 若$\sigma_n(A) \le \sigma_{n + 1}(C)$：停止，则无唯一解
4. 返回$x = -(v_1, \dots, v_n)^{\mathsf T} / v_{n + 1}$和$\sigma_{n + 1}(C)$
:::

计算成本是分别对$A$和$C$作两次 SVD，至少是通过 QR 分解求最小二乘的四倍。当$m$远大于$n$时，先对$C$作 QR 分解可把两者都化为阶数为$n + 1$的矩阵，因为其$R$因子的前导块就是$A$的前导块。方程$(A^{\mathsf T} A - \sigma^{2} I) x = A^{\mathsf T} b$比较了这些方法。最小二乘法用$\sigma = 0$求解，Tikhonov 方法加上$\lambda^{2} I$。总最小二乘法减去$\sigma^{2} I$，使矩阵更接近奇异。因此$\lVert x_{\mathrm{TLS}} \rVert \ge \lVert x_{\mathrm{LS}} \rVert$，该问题比最小二乘法更病态。

对于过原点的直线$y = \eta t$，$A = t$和$b = y$是列向量，且$z = (\eta, -1)$。商$\lVert C z \rVert^{2} / \lVert z \rVert^{2} = \sum (\eta t_i - y_i)^{2} / (1 + \eta^{2})$是到该直线的垂直距离的平方和。所以总最小二乘法是垂直拟合，最小值为$\sigma_2(C)^{2}$。在图@fig:svdc-tls中，该和为$5.42$，而最小二乘直线的和为$5.81$。最小二乘法使斜率变平，因为$t$中的误差相当于数据中额外的离散。总最小二乘法假设各列的误差相互独立且大小相同。否则应先对各列进行缩放。

::: figure fig:svdc-tls {fig=c3-svdc-tls width=0.95}
用直线$y = \eta t$拟合 12 个中心化数据点，两坐标均有误差。左图：最小二乘法，斜率为 0.67，使竖直距离的平方（灰色线段）最小。右图：总最小二乘法，斜率为 0.82，使垂直距离的平方最小。
:::

::: check chk:svdc-tls
1. 当$b$位于$A$的列空间中时，$x_{\mathrm{TLS}}$是什么？
2. 为什么@fig:svdc-tls中的TLS斜率比最小二乘法斜率更陡？
3. 当$A$有一列全为零时，@alg:svdc-tls会怎样？
:::
