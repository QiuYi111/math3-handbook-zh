---
title: 答案与解法
---

## 自我检测

::: answer chk:cond-opening
1. 对于$\delta = 1$，$\kappa_\infty(A) = (2 + 1)^2/1 = 9$。右边$b = (2, 3)$得到$x = (1, 1)$，而$b = (2, 4)$得到$x = (0, 2)$。
2. $(2 + \delta)^2 \le 10 \delta$表示$\delta^2 - 6\delta + 4 \le 0$，因此$3 - \sqrt5 \le \delta \le 3 + \sqrt5$，关于$0.76 \le \delta \le 5.24$。
3. 存储的数据相对误差可达$u \approx 1.1 \cdot 10^{-16}$和$\kappa_\infty(A) u \approx 1.1 \cdot 10^{-4}$。因此，一种方法最多可保证约4位正确数字，没有任何方法能保证更多。
:::

::: answer chk:cond-vector-norms
1. $\lVert x \rVert_1 = 5$，$\lVert x \rVert_2 = 3$，$\lVert x \rVert_4 = 33^{1/4} \approx 2.397$和$\lVert x \rVert_\infty = 2$。
2. 对于1范数，$y = (1, -1, 1)$：$\lVert y \rVert_\infty = 1$和$y^{\mathsf T} x = 5$。对于$\infty$范数，$y = (0, -1, 0)$或$y = (0, 0, 1)$，或任意$(0, -t, 1 - t)$满足$0 \le t \le 1$：$\lVert y \rVert_1 = 1$和$y^{\mathsf T} x = 2$。
3. 范数仅依赖于$|x_1|$和$|x_2|$，因此是绝对的。其单位球是顶点为$(\pm\frac12, 0)$和$(0, \pm 1)$的菱形，且$|y_1 x_1 + y_2 x_2|$在此球上的最大值出现在顶点处。所以对偶范数是$\max(|y_1|/2, |y_2|)$。
:::

::: answer chk:cond-matrix-norms
1. $\lVert A \rVert_1 = 4$、$\lVert A \rVert_\infty = 3$和$\lVert A \rVert_F = \sqrt{14}$。矩阵$A^{\mathsf T} A$的行是$(4, -2)$和$(-2, 10)$，所以$\lVert A \rVert_2^2 = 7 + \sqrt{13} \approx 10.6 \le 12$。
2. 由@lem:cond-rank-one可知，1-范数的对偶是$\infty$-范数，$\lVert ab^{\mathsf T} \rVert_1 = \lVert a \rVert_1 \lVert b \rVert_\infty = 3 \cdot 3 = 9$。
3. $\lVert A \rVert_{S_1} = 7$，$\lVert A \rVert_{S_2} = 5$和$\lVert A \rVert_{S_\infty} = 4$。
:::

::: answer chk:cond-problems
1. $A^{-1}$有行$(-2, 1)$和$(\frac32, -\frac12)$。所以$\lVert A \rVert_1 = 6$、$\lVert A^{-1} \rVert_1 = \frac72$和$\kappa_1(A) = 21$，与$\kappa_\infty(A)$相同。
2. 在$\lVert A^{-1} \rVert_\infty = 10^6$处，$b = (1, 0)$，$A^{-1} b = (1, 0)$，条件数为$10^6 \cdot 1/1 = 10^6$。在$b = (0, 1)$处，$A^{-1} b = (0, 10^6)$，它为$10^6 \cdot 1/10^6 = 1$。
3. $\varepsilon \kappa(A) = 10^{-4}$，因此第二个界限得到 $2 \cdot 10^{-4}/(1 - 10^{-4}) \approx 2.0002 \cdot 10^{-4}$。
:::

::: answer chk:cond-distance
1. 最小奇异值是 $0.01$，因此距离是 $0.01$，且 $\operatorname{diag}(3, 0)$ 是一个最接近的奇异矩阵。
2. $A^{-1}$有行$(2, -1)$和$(-1, 1)$，所以有$\lVert A^{-1} \rVert_\infty = 3$和$\operatorname{dist}_\infty(A) = \frac13$。
3. 不对。奇异矩阵的相对距离是$10^{-20}$，远低于$u \approx 1.1 \cdot 10^{-16}$。对矩阵元素进行舍入操作，可能使其存储的矩阵变为奇异或非奇异，因此数据并不能决定这个问题。
:::

::: answer chk:cond-componentwise
1. $|A^{-1}| \, |A| = I$，因此$\operatorname{cond}(A) = 1$，而$\kappa_\infty(A) = 10^8$。对角系统通过逐项精确输入的方式求解，精度完整。
2. $|A^{-1}| \, |A|$有行$(5, 8)$和$(3, 5)$，所以有$|A^{-1}| \, |A| \, |x| = (5, 3)$和$\operatorname{cond}(A, x) = 5$。
3. $|A|$的行和为3和7，所以$D = \operatorname{diag}(\frac13, \frac17)$。然后$\lVert DA \rVert_\infty = 1$，$(DA)^{-1} = A^{-1} D^{-1}$的行是$(-6, 7)$和$(\frac92, -\frac72)$，且$\lVert (DA)^{-1} \rVert_\infty = 13$。
:::

::: answer chk:cond-pictures
1. $x = H_2^{-1}(1, 0) = (4, -6)$ 和 $x = H_2^{-1}(1, 1) = (-2, 6)$。
2. $\kappa_\infty(H_8) u \approx 3.8 \cdot 10^{-6}$，所以经验法则保证约有5位正确数字。用软件包`norms`的测试`TestHilbertSolve`检验，得到的误差为$4.2 \cdot 10^{-7}$，稍好一些。
3. $V$有行$(1, 0)$和$(1, 1)$，$V^{-1}$有行$(1, 0)$和$(-1, 1)$。所以$\kappa_\infty(V) = 2 \cdot 2 = 4$。
:::

## 练习题

::: solution exr:cond-norms-by-hand
1. $\lVert x \rVert_1 = 11$，$\lVert x \rVert_2 = \sqrt{49} = 7$和$\lVert x \rVert_\infty = 6$。
2. 对于1范数，取$y = (1, -1, 1)$，有$\lVert y \rVert_\infty = 1$和$y^{\mathsf T} x = 11$。对于2范数，取$y = x/7$，有$y^{\mathsf T} x = 49/7 = 7$。对于$\infty$范数，取$y = (0, -1, 0)$，有$\lVert y \rVert_1 = 1$和$y^{\mathsf T} x = 6$。
3. 对于1范数，$y^{\mathsf T} x = \sum_i y_i x_i = \sum_i |x_i|$且$|y_i| \le 1$，这迫使在每个$x_i \ne 0$处都有$y_i = \operatorname{sign} x_i$，而这里没有零元素。对于$\infty$范数，$|y^{\mathsf T} x| \le 6 \sum_i |y_i|$，仅当$y$在$|x_i| < 6$处为零时取等号，因此$y = (0, -1, 0)$。对于2范数，柯西-施瓦茨不等式取等号时，$y$必须是$x$的倍数。当$x = (0, -6, 3)$时，凡满足$|s| \le 1$的$y = (s, -1, 1)$都是1范数的对偶向量。当$x = (2, -6, 6)$时，凡满足$0 \le t \le 1$的$y = (0, -t, 1 - t)$都是$\infty$范数的对偶向量。
:::

::: solution exr:cond-kappa-by-hand
1. $\det A = 1$，$A^{-1}$的行是$(1, -1)$和$(-1, 2)$。四个范数$\lVert A \rVert_1$、$\lVert A \rVert_\infty$、$\lVert A^{-1} \rVert_1$和$\lVert A^{-1} \rVert_\infty$都等于3，所以$\kappa_1(A) = \kappa_\infty(A) = 9$。
2. 特征值是$\lambda^2 - 3\lambda + 1$的根，即$(3 \pm \sqrt5)/2$。对于对称正定矩阵，特征值就是奇异值，所以$\kappa_2(A) = (3 + \sqrt5)/(3 - \sqrt5) = (3 + \sqrt5)^2/4 = (7 + 3\sqrt5)/2 \approx 6.854$。
3. 由@eq:cond-two-norm-bound得$\lVert A \rVert_2 \le \sqrt{3 \cdot 3} = 3$，$A^{-1}$也如此，所以$\kappa_2(A) \le 9 = \kappa_\infty(A)$。测试`TestExerciseNumbers`检验这些数值。
:::

::: solution exr:cond-skeel-by-hand
1. $|A^{-1}| \, |A|$的行是$(3, 2)$和$(4, 3)$，所以$\operatorname{cond}(A) = 7 < 9 = \kappa_\infty(A)$。
2. 对于$x = (1, 0)$，有$|A^{-1}| \, |A| \, |x| = (3, 4)$和$\operatorname{cond}(A, x) = 4$。对于$x = (1, -1)$，由$|x| = (1, 1)$得$(5, 7)$和$\operatorname{cond}(A, x) = 7$。
3. $|A|$的行和为3和2，所以$D = \operatorname{diag}(\frac13, \frac12)$。于是$DA$的行是$(\frac23, \frac13)$和$(\frac12, \frac12)$，且$\lVert DA \rVert_\infty = 1$；$(DA)^{-1} = A^{-1} D^{-1}$的行是$(3, -2)$和$(-3, 4)$，范数为7。
:::

::: solution exr:cond-distance-by-hand
1. $\lVert A^{-1} \rVert_\infty = 3$，所以$\operatorname{dist}(A) = \frac13$。
2. 取$w = (-1, 1)$，有$\lVert w \rVert_\infty = 1$。于是$x = A^{-1} w = (-2, 3)$有$\lVert x \rVert_\infty = 3 = \lVert A^{-1} \rVert_\infty$。$x$的对偶向量是$y = (0, 1)$。所以$\Delta A = -w y^{\mathsf T}/3$的行是$(0, \frac13)$和$(0, -\frac13)$，$A + \Delta A$的行是$(2, \frac43)$和$(1, \frac23)$。它的行列式是$\frac43 - \frac43 = 0$，且$(A + \Delta A) x = 0$。
3. 在2-范数下，距离是最小奇异值$(3 - \sqrt5)/2 \approx 0.382$。它略大于$\frac13$，且两个距离最多相差因子$\sqrt2$，由@eq:cond-two-norm-bound得出。
:::

::: solution exr:cond-norm-equivalence
1. $\lVert x \rVert_1^2 = \sum_{i, j} |x_i| \, |x_j| \ge \sum_i |x_i|^2 = \lVert x \rVert_2^2$，当至多一个项不为0时取等号。由柯西-施瓦茨不等式，$\sum_i 1 \cdot |x_i| \le \sqrt n \, \lVert x \rVert_2$，当所有$|x_i|$相等时取等号。
2. $\lVert Ax \rVert_1 \le \sqrt n \, \lVert Ax \rVert_2 \le \sqrt n \, \lVert A \rVert_2 \lVert x \rVert_2 \le \sqrt n \, \lVert A \rVert_2 \lVert x \rVert_1$给出上界。$\lVert Ax \rVert_2 \le \lVert Ax \rVert_1 \le \lVert A \rVert_1 \lVert x \rVert_1 \le \sqrt n \, \lVert A \rVert_1 \lVert x \rVert_2$给出下界。
3. 对$A$和$A^{-1}$应用第2部分并相乘：$\kappa_2(A)/n \le \kappa_1(A) \le n \kappa_2(A)$。@eq:cond-two-norm-bound且$m = n$，同理得$\kappa_\infty(A)/n \le \kappa_2(A) \le n \kappa_\infty(A)$。合起来看，$\kappa_1(A)$和$\kappa_\infty(A)$最多相差因子$n^2$。
:::

::: solution exr:cond-weighted-dual
1. $\lVert Wx \rVert_p = 0$给出$Wx = 0$，所以$x = 0$，因为$W$是可逆的。齐次性和三角不等式来自$p$-范数的性质，因为$W$是线性的。
2. 由@thm:cond-holder得$|y^* x| = |(W^{-*} y)^* (Wx)| \le \lVert W^{-*} y \rVert_q \lVert Wx \rVert_p$，所以$\lVert y \rVert_{W, D} \le \lVert W^{-*} y \rVert_q$。把定理中的$p$和$q$互换，得向量$z \ne 0$满足$|(W^{-*} y)^* z| = \lVert W^{-*} y \rVert_q \lVert z \rVert_p$，且$x = W^{-1} z$能达到上界。
3. 范数是 $\lVert Wx \rVert_\infty$，其中 $W$ 是行分别为 $(1, 1)$ 和 $(1, -1)$ 的矩阵。由于 $W^{\mathsf T} = W$ 和 $W^2 = 2I$，$W^{-*} = W/2$，其对偶范数是 $(|y_1 + y_2| + |y_1 - y_2|)/2 = \max(|y_1|, |y_2|)$。这很明显，因为 $\max(|x_1 + x_2|, |x_1 - x_2|) = |x_1| + |x_2|$：范数是 1-范数，其对偶范数是 $\infty$-范数。
:::

::: solution exr:cond-dual-one-inf
1. $|y^* x| \le \sum_i |y_i| \, |x_i| \le \max_i |y_i| \, \lVert x \rVert_1$，因此对偶范数至多为$\lVert y \rVert_\infty$。如果$|y_k|$是最大的，那么$x = e_k$得出$|y^* x| = |y_k|$和$\lVert x \rVert_1 = 1$。
2. $|y^* x| \le \lVert x \rVert_\infty \sum_i |y_i|$。取$x_i = y_i/|y_i|$，并在$y_i = 0$处取$x_i = 0$，则对$y \ne 0$有$\lVert x \rVert_\infty = 1$和$y^* x = \sum_i \bar y_i y_i/|y_i| = \lVert y \rVert_1$。
3. 在@lem:cond-rank-one中取两个空间的1-范数。根据第1部分，1-范数的对偶是$\infty$-范数，因此$\lVert ab^* \rVert_1 = \lVert a \rVert_1 \lVert b \rVert_\infty$。
:::

::: solution exr:cond-frobenius
1. 每个算子范数都满足$\lVert I \rVert = \max_{x \ne 0} \lVert x \rVert/\lVert x \rVert = 1$，而$\lVert I \rVert_F = \sqrt n > 1$在$n \ge 2$时成立。
2. 由柯西-施瓦茨不等式，$|(AB)_{ij}|^2 = |\sum_k a_{ik} b_{kj}|^2 \le \sum_k |a_{ik}|^2 \sum_k |b_{kj}|^2$。对$i$和$j$求和：$\lVert AB \rVert_F^2 \le \lVert A \rVert_F^2 \lVert B \rVert_F^2$。
3. 设$b_j$为$B$的列向量。则$\lVert AB \rVert_F^2 = \sum_j \lVert A b_j \rVert_2^2 \le \lVert A \rVert_2^2 \sum_j \lVert b_j \rVert_2^2 = \lVert A \rVert_2^2 \lVert B \rVert_F^2$。由于$\lVert A \rVert_2 \le \lVert A \rVert_F$由@eq:cond-two-frobenius得出，这比第2部分更精确。
:::

::: solution exr:cond-kappa-two
1. $\lVert A \rVert_2 = \sigma_1$由@thm:norm-sigma得出。由$A = U \Sigma V^*$可知，$A^{-1} = V \Sigma^{-1} U^*$的奇异值为$1/\sigma_i$，因此$\lVert A^{-1} \rVert_2 = 1/\sigma_n$。矩阵$UAV$具有与$A$相同的奇异值。
2. $A^* A = V \Sigma^2 V^*$是一个奇异值分解，其奇异值为$\sigma_i^2$，因此$\kappa_2(A^* A) = \sigma_1^2/\sigma_n^2$。
3. $\sigma_1^2$和$\sigma_2^2$是$t^2 - 30t + 4$的根，即$15 \pm \sqrt{221}$。所以$\sigma_1 \approx 5.4650$、$\sigma_2 \approx 0.36597$、$\kappa_2(A) \approx 14.933$和$\kappa_2(A^* A) = (15 + \sqrt{221})^2/4 \approx 222.996$。测试`TestExerciseNumbers`检验它们。
:::

::: solution exr:cond-schatten-two
1. $\sum_i \sigma_i^2 = \operatorname{tr}(A^* A) = \lVert A \rVert_F^2$给出$p = 2$。由@thm:norm-sigma得$\lVert A \rVert_{S_\infty} = \sigma_1 = \lVert A \rVert_2$。Ky Fan$\nu$范数是所有奇异值之和，$\lVert A \rVert_{S_1}$也是如此。
2. $(\sigma_1 + \sigma_2)^2 = \sigma_1^2 + \sigma_2^2 + 2 \sigma_1 \sigma_2$，以及 $\sigma_1 \sigma_2 = |\det \Sigma| = |\det A|$，因为 $|\det U| = |\det V| = 1$。
3. $\lVert A \rVert_F^2 = 30$和$|\det A| = 2$，所以$\lVert A \rVert_{S_1} = \sqrt{34} \approx 5.831$、$\lVert A \rVert_{S_2} = \sqrt{30} \approx 5.477$和$\lVert A \rVert_{S_\infty} \approx 5.465$。排序成立，如@fig:cond-schatten所示。
:::

::: solution exr:cond-column-scaling
1. $(A D_t)^{-1} = D_t^{-1} A^{-1}$，所以$|(A D_t)^{-1}| \, |A D_t| = D_t^{-1} M D_t$，其中$M = |A^{-1}| \, |A|$是由@exr:cond-skeel-by-hand的第$(3, 2)$行和第$(4, 3)$行构成的矩阵。$D_t^{-1} M D_t$的行是$(3, 2t)$和$(4/t, 3)$，行和分别为$3 + 2t$和$3 + 4/t$。
2. 第一个和当$t \to \infty$时趋于无穷，第二个和当$t \to 0$时趋于无穷。第一个和递增，第二个和递减，所以两者中较大者在两者相等时最小，此时$2t = 4/t$，即$t = \sqrt2$，值为$3 + 2\sqrt2$。
3. 取$x = D_t z$，则方程组$A D_t z = b$的解为$z = D_t^{-1} x$，即新单位下的向量$x$。于是$\operatorname{cond}(A D_t, z)$为$\lVert D_t^{-1} |A^{-1}| \, |A| \, |x| \rVert_\infty / \lVert D_t^{-1} x \rVert_\infty$，它是以新单位权重衡量的误差上界。测试`TestExerciseNumbers`检验第1部分的公式。
:::

::: solution exr:cond-residual
1. $A(\hat x - x) = -r$，所以 $\lVert \hat x - x \rVert \le \lVert A^{-1} \rVert \, \lVert r \rVert$。除以 $\lVert x \rVert \ge \lVert b \rVert / \lVert A \rVert$。
2. $A \hat x = (2, 2)$，所以$r = (0, \delta)$和$\lVert r \rVert_\infty / \lVert b \rVert_\infty = \delta/(2 + \delta)$。解为$x = (1, 1)$，所以相对误差为$\lVert (1, -1) \rVert_\infty / 1 = 1$。第1部分的界为$\kappa_\infty(A) \delta/(2 + \delta) = 2 + \delta$，所以这里它接近精确。
3. 一个小的残差说明$\hat x$解决了附近的问题：它衡量的是一个反向误差，正如第二章所精确定义的那样。$\hat x$中的误差仍可能大$\kappa(A)$倍。
:::

::: solution exr:cond-dual-operator
1. 由@eq:cond-dual-holder，$|y^* A x| \le \lVert y \rVert_D \lVert Ax \rVert \le \lVert y \rVert_D \lVert A \rVert \, \lVert x \rVert$。
2. 第一部分给出$\le$。选一个单位向量$x$，使$\lVert Ax \rVert = \lVert A \rVert$成立。若$A \ne 0$，则由@prop:cond-dual-dual可知，存在$Ax$的对偶向量$y$，且满足$\lVert y \rVert_D = 1$和$y^* A x = \lVert Ax \rVert = \lVert A \rVert$。
3. 由@def:cond-dual-norm，$\lVert A^* y \rVert_D = \max_{\lVert x \rVert = 1} |(A^* y)^* x| = \max_{\lVert x \rVert = 1} |y^* A x|$。第2部分给出$\lVert y \rVert_D = 1$上的最大值$\lVert A \rVert$。当两个空间都使用$\infty$-范数时，由@exr:cond-dual-one-inf可知，对偶范数都是1-范数，这说明$\lVert A^* \rVert_1 = \lVert A \rVert_\infty$。
:::

::: solution exr:cond-unitarily-bounds
1. 写出$A = U \Sigma V^*$。然后写出$\lVert A \rVert = \lVert \Sigma \rVert$，以及$g(s) = \lVert \operatorname{diag}(s) \rVert$，对于对角线为$s \in F^\nu$的$m \times n$矩阵，是$F^\nu$上的一个范数。一个对角线元素为$s_i/|s_i|$的酉对角矩阵将$\operatorname{diag}(s)$变为$\operatorname{diag}(|s|)$，因此$g$是绝对的。对行进行排列，并对列进行相同的排列，会改变对角线的顺序，因此$g$是对称的。
2. 由@prop:cond-absolute-monotone可知，$g$是单调的。由于$|\sigma_1 e_1| \le |\sigma|$逐项成立，故$\lVert A \rVert = g(\sigma) \ge g(\sigma_1 e_1) = \sigma_1 \lVert E_{11} \rVert = \sigma_1$。
3. 由$\Sigma = \sum_i \sigma_i E_{ii}$，以及由第1部分得到的$\lVert E_{ii} \rVert = \lVert E_{11} \rVert = 1$，三角不等式给出$\lVert A \rVert \le \sum_i \sigma_i$。
:::

::: solution exr:cond-p-monotone
1. 设$\lVert x \rVert_p = 1$。则$|x_i| \le 1$，所以$|x_i|^r \le |x_i|^p$，进而$\sum_i |x_i|^r \le 1$，即$\lVert x \rVert_r \le 1$。情形$r = \infty$就是$\max_i |x_i| \le 1$。由齐次性可得一般情形。
2. 设$r < \infty$，$s = r/p$，共轭指数为$s'$，其中$1/s' = 1 - p/r$。由@thm:cond-holder得$\sum_i |x_i|^p \cdot 1 \le (\sum_i |x_i|^r)^{p/r} n^{1 - p/r}$。再取$1/p$次幂。当$r = \infty$时，界$\lVert x \rVert_p \le n^{1/p} \lVert x \rVert_\infty$可直接得到。
3. 第1部分和第2部分给出$\lVert x \rVert_\infty \le \lVert x \rVert_p \le n^{1/p} \lVert x \rVert_\infty$和$n^{1/p} \to 1$。由第1部分可知，$p$-范数的单位球包含在$r$-范数的单位球内，所以当$p$增大时，@fig:cond-unit-balls的单位球向正方形靠近。
:::

::: solution exr:cond-componentwise-sharp
1. $|D_1| \le I$ 和 $|D_2| \le I$，所以 $|\Delta A| \le \varepsilon |D_1| \, |A| \, |D_2| \le \varepsilon |A|$。
2. 由@lem:man-near-invertible和$(A + \Delta A)(x + \Delta x) = b$可得$\Delta x = -(A + \Delta A)^{-1} \Delta A \, x = -A^{-1} \Delta A \, x + O(\varepsilon^2)$。$-A^{-1} \Delta A \, x$的第$i$个分量是$\varepsilon \sum_j \xi_{ij} \operatorname{sign} \xi_{ij} \sum_k |a_{jk}| \operatorname{sign} x_k \, x_k = \varepsilon \sum_j |\xi_{ij}| \sum_k |a_{jk}| \, |x_k|$。
3. $\lVert \Delta x \rVert_\infty \ge |\Delta x_i| = \varepsilon \lVert\, |A^{-1}| \, |A| \, |x| \,\rVert_\infty - O(\varepsilon^2)$。两边除以$\lVert x \rVert_\infty$。所以@eq:cond-componentwise-bound是紧的，只差因子2，该因子来自$\Delta b$。
:::

::: solution exr:cond-dual-unique
1. 对数严格凹，所以当$a^p = b^q$不成立时，@thm:cond-holder证明中的不等式是严格的。
2. 设$y$为对偶向量，因此有$y^* x = \lVert x \rVert_p$和$\lVert y \rVert_q = 1$。在@eq:cond-holder的第一个不等式中取等号，迫使对所有$i$有$\bar y_i x_i \ge 0$；在第二个不等式中取等号，则由第1部分可知，对所有$i$有$|y_i|^q = |x_i|^p/\lVert x \rVert_p^p$。由于$p/q = p - 1$，这就得到$y_i = x_i |x_i|^{p - 2}/\lVert x \rVert_p^{p - 1}$，其中$y_i = 0$，且$x_i = 0$。
3. 对$\infty$-范数下的$x = (1, 1)$，$y_1 + y_2 = 1$和$|y_1| + |y_2| = 1$给出$y = (t, 1 - t)$，其中$0 \le t \le 1$。对1-范数下的$x = (1, 0)$，有$y = (1, s)$，其中$|s| \le 1$。这两个点都是各自单位球的顶点；过顶点且不与单位球相交的每条直线都给出一个对偶向量。
:::

::: solution exr:cond-trace-inequality
写出$A = U \Sigma_A V^*$和$B = X \Sigma_B Y^*$，并用零补成方阵。则$\operatorname{tr}(A^* B) = \operatorname{tr}(\Sigma_A W \Sigma_B Z)$，其中酉矩阵$W = U^* X$和$Z = Y^* V$，所以
$$ |\operatorname{tr}(A^* B)| \le \sum_{i, j} \sigma_i(A) \sigma_j(B) \, |w_{ij}| \, |z_{ji}| \le \sum_{i, j} \sigma_i(A) \sigma_j(B) \, \tfrac12 \big( |w_{ij}|^2 + |z_{ji}|^2 \big) . $$
元素为$|w_{ij}|^2$和$|z_{ji}|^2$的矩阵是双随机矩阵。由伯克霍夫定理，双随机矩阵上的线性函数在置换矩阵处取最大值。在所有置换中，恒等置换给出最大的和，因为两个奇异值序列都递减。这就得到@eq:cond-trace-inequality[@hornjohnson2013]。为得三角不等式，迹不等式和@thm:cond-holder给出$\lVert A \rVert_{S_p} = \max \{ |\operatorname{tr}(A^* B)| : \lVert B \rVert_{S_q} \le 1 \}$，其中$B = U \operatorname{diag}(z) V^*$在奇异值的对偶向量$z$处达到最大值。满足三角不等式的函数，其最大值也满足三角不等式。
:::

::: solution exr:cond-turing
1. $\lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt n \lVert A \rVert_2$，以及$B$的同样结论，给出$\kappa_2(A) \le \lVert A \rVert_F \lVert B \rVert_F \le n \kappa_2(A)$，所以$\kappa_2(A)/n \le N \le \kappa_2(A)$。再有$\max |a_{ij}| \le \lVert A \rVert_2 \le \lVert A \rVert_F \le n \max |a_{ij}|$，由此得$\kappa_2(A)/n \le M \le n \kappa_2(A)$。
2. $\lVert H_2 \rVert_F = \sqrt{58}/6 \approx 1.269$且$\lVert H_2^{-1} \rVert_F = \sqrt{232} \approx 15.23$，所以$N \approx 9.667$，略高于$\kappa_2(H_2)/2 \approx 9.64$。$M = 2 \cdot 1 \cdot 12 = 24$。测试`TestExerciseNumbers`检查这三个数。
3. 由柯西–施瓦茨不等式，$n = \operatorname{tr}(AB) \le \lVert A \rVert_F \lVert B \rVert_F$，所以$N \ge 1$，且$N = 1$当且仅当$I$时成立。$AB = I$的每个对角元素都是$1 = \sum_k a_{ik} b_{ki} \le n \max |a_{ij}| \max |b_{ij}|$，所以$M \ge 1$。图灵用这些数来估计消元过程的误差，他的论文是已知最早使用“条件数”这一名称的来源[@turing1948]。
:::

::: solution exr:cond-hilbert-compute
包`norms`中的测试`TestHilbertSolve`完成第1部分。对每个$n$，相对残差都低于$3 \cdot 10^{-16}$。当$n = 8$时误差为$4.2 \cdot 10^{-7}$，$n = 10$时为$3.2 \cdot 10^{-4}$，$n = 12$时为$0.36$，$n = 13$时为$4.2$，并且始终低于$u \kappa_\infty(H_n)$。对第2部分，`TestHilbertDouble`给出相对误差：当$n = 4$时为$9.2 \cdot 10^{-14}$，$n = 10$时为$1.0 \cdot 10^{-4}$，$n = 12$时为$6.9 \cdot 10^{-2}$。对第3部分，如第3章所述，部分主元LU分解在实践中是后向稳定的，所以对每个$n$，残差的大小为$u$。于是由@thm:cond-perturbation，误差最多大$\kappa_\infty(H_n)$倍。从$n = 12$起，$\hat x$的各位数字都不正确。
:::

::: solution exr:cond-lean-hilbert
```lean
import Mathlib

open Matrix

def H₂ : Matrix (Fin 2) (Fin 2) ℚ := !![1, 1/2; 1/2, 1/3]

def K₂ : Matrix (Fin 2) (Fin 2) ℚ := !![4, -6; -6, 12]

theorem K₂_mul_H₂ : K₂ * H₂ = 1 := by
  ext i j
  fin_cases i <;> fin_cases j <;> simp [K₂, H₂, Matrix.mul_apply, Fin.sum_univ_two] <;> norm_num

theorem inv_H₂ : H₂⁻¹ = K₂ := Matrix.inv_eq_left_inv K₂_mul_H₂

theorem kappa_inf_H₂ :
    max (|(1 : ℚ)| + |1/2|) (|(1/2 : ℚ)| + |1/3|) * max (|(4 : ℚ)| + |-6|) (|(-6 : ℚ)| + |12|) = 27 := by
  norm_num [abs_of_pos]
```
第一个证明检验了$K_2 H_2$的四个元素。对于一个方阵，左逆就是逆矩阵，而`Matrix.inv_eq_left_inv`将$K_2 H_2 = I$变为$H_2^{-1} = K_2$。最后一条是$\frac32 \cdot 18 = 27$，而`norm_num`计算了它。
:::
