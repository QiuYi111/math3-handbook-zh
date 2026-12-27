---
title: 网络中的两个群体
---

一个由$n$人组成的网络是一个表格：$a_{ij} = 1$如果$i$和$j$互相认识，$0$如果他们不认识。假设这些人被分成两个组，且同一组内的两个人相互认识的次数更多。我们看到表格，但看不到分组情况。能否找出这些组？

::: definition def:rmn-block-model (两组人数相等) {lean="none: a random graph with two groups is not in Mathlib"}
设$n$为偶数，$0 < q < p \le 1$，并设$v \in \{-1, 1\}^n$的各项之和为$0$。这两组是$\{ i : v_i = 1 \}$和$\{ i : v_i = -1 \}$。**随机块模型**是一个随机对称矩阵$A$，其上三角元素$a_{ij} \in \{0, 1\}$（$i \le j$）相互独立，其中$\mathbb{P}(a_{ij} = 1)$在$i$和$j$属于同一组时为$p$，否则为$q$。
:::

对角线元素也以概率$p$取1，因此均值很简单。在没有自环的网络中，对角线元素为$0$。这等于给矩阵加上一个对角矩阵，其范数至多为$1$。

当$e = (1, \ldots, 1)$时，均值为
$$ \bar A = \mathbb{E} A = \frac{p + q}{2} \, e e^{\mathsf T} + \frac{p - q}{2} \, v v^{\mathsf T} . $$ {#eq:rmn-mean-matrix}
向量$e$和$v$正交，且$\lvert e \rvert^2 = \lvert v \rvert^2 = n$。因此$\bar A$的特征值为$n \frac{p+q}{2}$和$n \frac{p-q}{2}$，其余特征值全为$0$。第二个特征向量$v / \sqrt n$的符号就给出两组。我们看到的矩阵是$\bar A$加噪声。什么时候$A$的特征向量会接近$\bar A$的特征向量？

::: theorem thm:rmn-davis-kahan (一个特征向量的Davis-Kahan定理) {lean="none: not in Mathlib"}
设$S$和$T$是实对称$n \times n$矩阵，$S$的特征值为$\lambda_1 \ge \cdots \ge \lambda_n$，$T$的特征值为$\lambda_1' \ge \cdots \ge \lambda_n'$。固定$k$，假设$\gamma = \min_{j \ne k} \lvert \lambda_j - \lambda_k \rvert > 0$。设$x$和$y$是单位向量，满足$Sx = \lambda_k x$和$Ty = \lambda_k' y$。令$\alpha \in [0, \frac\pi2]$为过$x$和$y$的两条直线间的夹角。则
$$ \sin \alpha \le \frac{2 \lVert S - T \rVert}{\gamma} , \qquad \min_{s \in \{-1, 1\}} \lvert x - s y \rvert \le \frac{2 \sqrt2 \, \lVert S - T \rVert}{\gamma} . $$ {#eq:rmn-davis-kahan}
:::

这是**Davis-Kahan定理**的一种形式。特征向量只在差一个符号的意义下确定，所以第二个界的右边取两个符号中的较优者。

::: proof
由韦伊不等式（@cor:man-weyl）$\lvert \lambda_k' - \lambda_k \rvert \le \lVert S - T \rVert$。所以
$$ \lvert (S - \lambda_k) y \rvert \le \lvert (S - T) y \rvert + \lvert (T - \lambda_k') y \rvert + \lvert \lambda_k' - \lambda_k \rvert \le 2 \lVert S - T \rVert . $$
把$y = \langle y, x \rangle x + h$写成这样的形式，其中$h$与$x$正交。于是$\lvert \langle y, x \rangle \rvert = \cos \alpha$，且$\lvert h \rvert = \sin \alpha$。向量$h$是$S$的其余特征值（@thm:spectral-real）所对应的特征向量的线性组合，所以$\lvert (S - \lambda_k) y \rvert = \lvert (S - \lambda_k) h \rvert \ge \gamma \lvert h \rvert$。这就是第一个界。对符号$s$取$s \langle x, y \rangle = \cos \alpha$，则$\lvert x - s y \rvert^2 = 2 - 2 \cos \alpha \le 2 (1 - \cos^2 \alpha) = 2 \sin^2 \alpha$。
:::

特征值间隙是必要的。当$\gamma = 0$时，特征向量$x$本身就不唯一，对$S$作很小的改动就能它转过任意角度。@fig:rmn-angle给出了一个$\gamma = 1$的例子。

::: figure fig:rmn-angle {fig=p8-rmn-angle width=0.85 panels=2}
(a) 对应最大特征值的单位特征向量：$S = \operatorname{diag}(2, 1)$的$x$和$T = S + E$的$y$，其中$E$对角线上为零，旁边为$0.3$。夹角为$\alpha = 15.5$度，灰线是单位圆的一部分。(b) 若$E$的元素取$r$而非$0.3$，使$\lVert E \rVert = r$，则实线为$\sin \alpha$。虚线是界$2r$。
:::

::: theorem thm:rmn-communities (找出两组) {lean="none: rests on thm:rmn-upper"}
设$A$为@def:rmn-block-model中的矩阵，并设$\mu = \min(q, p - q)$。设$w$是$A$对应第二大特征值的单位特征向量。对符号$s \in \{-1, 1\}$，统计满足以下条件的顶点$i$：$s w_i$的符号与$v_i$不同。对两个符号中的一个，这个数至多为$C / \mu^2$的概率至少为$1 - 2e^{-n}$。常数$C = 1{,}152$就够了。
:::

::: proof
第一步：噪声。设 $E = A - \bar A$，设 $x$为单位向量。则
$$ \langle Ex, x \rangle = \sum_i E_{ii} x_i^2 + \sum_{i < j} 2 E_{ij} x_i x_j $$
它是相互独立的项之和，每一项的均值为$0$。每个$E_{ij}$都落在一个长度为$1$的区间内。各项系数的平方和为$\sum_i x_i^4 + 4 \sum_{i<j} x_i^2 x_j^2 \le 2 \lvert x \rvert^4 = 2$。由Hoeffding不等式（@thm:hoeffding）得$\mathbb{P}( \lvert \langle Ex, x \rangle \rvert \ge u ) \le 2e^{-u^2}$。与@thm:rmn-upper的证明一样，现在只需$9^n$个点的网，其中$u^2 = n \log 9 + t^2$，@eq:rmn-net-symmetric，
$$ \mathbb{P}\big( \lVert E \rVert \le 3 (\sqrt n + t) \big) \ge 1 - 2e^{-t^2} \qquad (t \ge 0) , $$ {#eq:rmn-noise}
因为$2 \sqrt{\log 9} < 3$。取$t = \sqrt n$，得到概率至少为$1 - 2e^{-n}$的$\lVert E \rVert \le 6 \sqrt n$。

$\bar A$的第二个特征值$n \frac{p-q}{2}$与最大特征值相距$nq$，与$0$相距$n \frac{p-q}{2}$。因此$\gamma \ge n \mu / 2$，且$\gamma > 0$。

*第3步：计数。* 由@thm:rmn-davis-kahan，存在符号$s$，使得$\big\lvert \frac{v}{\sqrt n} - s w \big\rvert \le 2 \sqrt2 \cdot \frac{6 \sqrt n}{n \mu/2} = \frac{24 \sqrt2}{\mu \sqrt n}$。两边乘$\sqrt n$再平方：
$$ \sum_{i=1}^n \big( v_i - s \sqrt n \, w_i \big)^2 \le \frac{1{,}152}{\mu^2} . $$
若$s w_i$与$v_i = \pm 1$符号不同，则第$i$项至少为$1$。所以这样的$i$至多有$1{,}152/\mu^2$个。
:::

对固定的$p$和$q$，错误数不随$n$增长。这个常数远大于小网络的情形：当$\mu = 0.1$时，界为$115{,}200$人。在实际样本中，该方法的实际效果好得多。

::: example ex:rmn-network (四百人)
设 $n = 400$、$p = 0.3$ 和 $q = 0.1$。$\bar A$ 的特征值为 $400 \cdot 0.2 = 80$ 和 $400 \cdot 0.1 = 40$。在 @fig:rmn-network 的样本中，$A$ 的三个最大特征值分别为 $81.3$、$41.3$ 和 $15.2$，噪声的范数为 $\lVert E \rVert = 15.3$。第二个特征向量的符号能准确无误地分出两组。@exr:rmn-errors 统计了较小的 $p - q$ 所对应的错误数。
:::

::: figure fig:rmn-network {fig=p8-rmn-network width=1.0 panels=3}
一张表格包含$n = 400$、$p = 0.3$和$q = 0.1$。（a）前$100$人的部分表格，每人对应一个点表示$1$。（b）按照第二个特征向量$w$对这些人进行排序后的相同部分。（c）所有人的$\sqrt n \, w$的排序后值。虚线位于$-1$和$1$，对应$\bar A$的数值。
:::

许多大型网络具有概率$p$和$q$，这些概率随着$n$的增长而趋近于$0$。对于这类网络，界限@eq:rmn-noise过于宽松，因为它未利用矩阵元素方差较小这一性质。第七章对此进行了修正。

::: check chk:rmn-communities
1. 证明中使用了$q > 0$的地方在哪里？哪个特征向量使$q = 0$出现问题？
2. 为什么定理不能说明哪一组是哪一个？
3. 设 $S = \operatorname{diag}(1, 1)$。对每一个单位向量 $y$，求一个在 $S$ 附近、以 $y$ 为最大特征值的特征向量的矩阵 $T$。
:::
