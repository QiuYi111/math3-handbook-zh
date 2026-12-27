---
title: 二次型
---

上一节的平方$\lvert Ax \rvert^2$是独立项之和。一般的二次型$\langle X, AX \rangle = \sum_{i,j} a_{ij} X_i X_j$关于独立变量则不是，因为每个$X_i$出现在$2n - 1$项中。Bernstein 不等式处理的是$a_{ii} X_i^2$这些项。对$i \ne j$的项，我们把$X$的两个副本中的一个换成独立的副本。这就是**解耦**。

::: lemma lem:rmn-decoupling (解耦) {lean="none: not in Mathlib"}
设$X = (X_1, \ldots, X_n)$的坐标相互独立，均值为$0$，且方差有限；设$X'$是$X$的一个独立副本；设$B$是一个实数$n \times n$矩阵，其对角线元素全为零。则对每一个凸函数$F: \mathbb{R} \to \mathbb{R}$
$$ \mathbb{E} F( \langle X, BX \rangle ) \le \mathbb{E} F( 4 \langle X, BX' \rangle ) . $$ {#eq:rmn-decoupling}
:::

证明取一个随机指标集$I$，每个指标以概率$\frac12$入选。对于一对$i \ne j$，$i \in I$且$j \notin I$的概率为$\frac14$，这就是$4$的来源。对固定的$I$，第一个因子的指标在$I$中，第二个因子的指标在$I$之外。所以这两族相互独立，$X_j$可用$X_j'$替换。步骤见@exr:rmn-decoupling。

::: theorem thm:rmn-hanson-wright (Hanson-Wright 不等式) {lean="none: the sub-Gaussian norm is not in Mathlib"}
设$X = (X_1, \ldots, X_n)$的坐标独立，均值为$0$，且$\lVert X_i \rVert_{\psi_2} \le K$，其中$K > 0$。设$A \ne 0$是一个实$n \times n$矩阵。则对任意$t \ge 0$
$$ \mathbb{P}\big( \lvert \langle X, AX \rangle - \mathbb{E} \langle X, AX \rangle \rvert \ge t \big) \le 2 \exp\Big( - c \min\Big( \frac{t^2}{K^4 \lVert A \rVert_F^2} , \frac{t}{K^2 \lVert A \rVert} \Big) \Big) . $$ {#eq:rmn-hanson-wright}
:::

这就是 **Hanson-Wright 不等式**。矩阵不必对称，$c$是普适常数。

::: proof
设$B$为$A$，其对角线元素为零。设$M$为@eq:rmn-hanson-wright中的最小值。对于$t = 0$，上界为$2$，因此设$t > 0$。若$A$或矩阵$B$的对角线为零，则这一部分为$0$，无需证明。

*第1步：对角线。* 变量$X_i^2 - \mathbb{E} X_i^2$相互独立，各自的$\psi_1$范数至多为$2K^2$（@lem:sgv-product，@sec:sgv-psi1）。另外，$\sum_i a_{ii}^2 \le \lVert A \rVert_F^2$和$\lvert a_{ii} \rvert = \lvert \langle A e_i, e_i \rangle \rvert \le \lVert A \rVert$。因此由@eq:sgv-bernstein-weights得
$$ \mathbb{P}\Big( \Big\lvert \sum_i a_{ii} (X_i^2 - \mathbb{E} X_i^2) \Big\rvert \ge \frac t2 \Big) \le 2 \exp\Big( - \min\Big( \frac{t^2}{64 K^4 \lVert A \rVert_F^2} , \frac{t}{8 K^2 \lVert A \rVert} \Big) \Big) \le 2 e^{-M/64} . $$ {#eq:rmn-diagonal}

*第2步：非对角部分的指数矩。* 设$\lambda \in \mathbb{R}$。由@lem:rmn-decoupling得$\mathbb{E} e^{\lambda \langle X, BX \rangle} \le \mathbb{E} e^{4 \lambda \langle X, BX' \rangle}$。固定$X'$后，指数是独立项$4 \lambda (BX')_i X_i$的和。由@thm:sgv-equivalence，每一项满足$\mathbb{E} e^{s X_i} \le e^{K^2 s^2}$。因此对$X$取平均后至多为$e^{16 K^2 \lambda^2 \lvert BX' \rvert^2}$。现在取标准高斯向量$g$，它与$X'$独立，使指数关于$X'$成为线性函数。令$a^2 = 32 K^2 \lambda^2$，且$a \ge 0$，
$$ \mathbb{E} e^{16 K^2 \lambda^2 \lvert BX' \rvert^2} = \mathbb{E} e^{a \langle g, BX' \rangle} = \mathbb{E} e^{a \langle B^{\mathsf T} g, X' \rangle} \le \mathbb{E} e^{K^2 a^2 \lvert B^{\mathsf T} g \rvert^2} . $$
最后一步先对$X'$取平均，并固定$g$。所有被积函数都非负，因此可以用Tonelli定理（@thm:fub-tonelli）交换积分次序。

*第3步：高斯积分。* 设$s_1 \ge \cdots \ge s_n$为$B$的奇异值。由奇异值分解和高斯分布的旋转不变性，$\lvert B^{\mathsf T} g \rvert^2$与$\sum_k s_k^2 g_k^2$同分布。当$b < \frac12$时，有$\mathbb{E} e^{b g_k^2} = (1 - 2b)^{-1/2}$；当$0 \le y \le \frac12$时，有$(1 - y)^{-1/2} \le e^y$。因此，当$64 K^4 \lambda^2 \lVert B \rVert^2 \le \frac12$时，
$$ \mathbb{E} e^{\lambda \langle X, BX \rangle} \le \prod_k \big( 1 - 64 K^4 \lambda^2 s_k^2 \big)^{-1/2} \le e^{64 K^4 \lambda^2 \lVert B \rVert_F^2} . $$ {#eq:rmn-chaos-moment}

*第4步：非对角部分的尾概率。* 若$B \ne 0$，令$u = t/2$，$\lambda = \min\big( \frac{u}{128 K^4 \lVert B \rVert_F^2} , \frac{1}{12 K^2 \lVert B \rVert} \big)$。这个$\lambda$满足第3步的条件。由马尔可夫不等式得$\mathbb{P}( \langle X, BX \rangle \ge u ) \le e^{-\lambda u + 64 K^4 \lambda^2 \lVert B \rVert_F^2} \le e^{-\lambda u/2}$，而$-B$有相同的上界。这里$\lVert B \rVert_F \le \lVert A \rVert_F$，且$\lVert B \rVert \le \lVert A \rVert + \max_i \lvert a_{ii} \rvert \le 2 \lVert A \rVert$。因此
$$ \mathbb{P}\Big( \lvert \langle X, BX \rangle \rvert \ge \frac t2 \Big) \le 2 \exp\Big( - \min\Big( \frac{t^2}{1{,}024 K^4 \lVert A \rVert_F^2} , \frac{t}{96 K^2 \lVert A \rVert} \Big) \Big) \le 2 e^{-M/1{,}024} . $$

*第5步：求和。* 因为$\mathbb{E} \langle X, BX \rangle = 0$，@eq:rmn-hanson-wright中的概率至多为$4 e^{-M/1{,}024}$。概率也至多为$1$，且当$y \ge 0$时$\min(1, 4 e^{-y}) \le 2 e^{-y/2}$。因此取$c = 1/2{,}048$就够了。
:::

该上界在$t = K^2 \lVert A \rVert_F^2 / \lVert A \rVert$之前是高斯型，之后是指数型。@fig:rmn-chaos给出了一个例子。

::: figure fig:rmn-chaos {fig=p8-rmn-chaos width=0.85}
标准高斯向量$g$取值于$\mathbb{R}^{101}$、对角矩阵$A$的对角线上有一个元素为$10$、其余$100$个元素皆为$1$时，$\mathbb{P}( \langle g, Ag \rangle - \mathbb{E} \langle g, Ag \rangle \ge t )$的对数：实线为精确分布；虚线为$-t^2/(4 \lVert A \rVert_F^2)$，即高斯速率；点线为斜率$-1/(2 \lVert A \rVert)$对应的指数速率。
:::

::: example ex:rmn-chi-squared (回到卡方定律)
设 $A = I_n$ 和 $X = g$。则 $\lVert A \rVert_F^2 = n$ 和 $\lVert A \rVert = 1$，且 @eq:rmn-hanson-wright 以 $2 \exp(-c' \min(t^2/n, t))$ 为界束缚了 $\mathbb{P}( \lvert \lvert g \rvert^2 - n \rvert \ge t )$。这是 @eq:sgv-chi-squared，其中包含 $c' = \frac18$。对于正交投影 $P$ 到一个维数为 $k$ 的子空间，这些数值是 $\lVert P \rVert_F^2 = \operatorname{tr} P = k$ 和 $\lVert P \rVert = 1$。该界限相当于若干个 $k$ 的平方和，尽管所有 $n$ 坐标均出现。
:::

::: corollary cor:rmn-distance (到子空间的距离) {lean="none: rests on thm:rmn-hanson-wright"}
设$X$如@thm:rmn-hanson-wright所述，对每个$i$有$\mathbb{E} X_i^2 = 1$。设$H$是$\mathbb{R}^n$的一个固定子空间，维数为$n - k$，其中$k \ge 1$。则对每一个$t \ge 0$
$$ \mathbb{P}\big( \big\lvert \operatorname{dist}(X, H) - \sqrt k \big\rvert \ge t \big) \le 2 e^{-c t^2/K^4} . $$ {#eq:rmn-distance}
:::

证明是练习@exr:rmn-distance。当$k = n$时，推论就是@thm:rvd-norm。当$k$较小时，它说明不了什么：一个符号向量到$H = \{ x_1 = x_2 \}$的距离为$0$的概率是$\frac12$。

::: check chk:rmn-chaos
1. 取$n = 1$和$F(x) = x^2$。证明当$\mathbb{E} X_1^4$很大时，对有非零对角元的矩阵，@eq:rmn-decoupling不成立。
2. 设$X$是随机符号向量，$A$是对角矩阵。@thm:rmn-hanson-wright说明了什么？正确的结论是什么？
3. 设各坐标的均值为$0$、方差为$1$，计算$\mathbb{E} \langle X, AX \rangle$。
:::
