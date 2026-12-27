---
title: 线性映射及其范数
---

在N1中，函数$f$在$a$处的导数是数$f'(a)$；当$x$变化量为$h$时，切线变化$f'(a) h$。第四章说明，从$\mathbb{R}^n$到$\mathbb{R}^m$的函数的导数是线性映射。为估计误差，我们需要线性映射的大小：它能将向量拉伸到什么程度？本节给出这个大小，并用矩阵的元素给出上界。

由A1可知，每一个线性映射$T \colon \mathbb{R}^n \to \mathbb{R}^m$都是乘以一个$m \times n$矩阵$A$的结果，该矩阵的列$j$是$T(\mathbf{e}_j)$（@thm:matrix-of-map）。我们常使用相同的字母表示映射及其矩阵，并将$A\mathbf{x}$写作$T(\mathbf{x})$。

看剪切$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$。它将$\mathbf{e}_1$映射到$(1, 0)$，长度为1；将$\mathbf{e}_2$映射到$(1, 1)$，长度为$\sqrt 2 \approx 1.414$。单位向量$(1, 1)/\sqrt 2$映射到$(2, 1)/\sqrt 2$，长度为$\sqrt{5/2} \approx 1.581$。有些单位向量被拉伸得更多，最大的拉伸因子就是我们要求的大小。首先我们证明这些因子是有界的。

::: proposition prop:operator-norm-bound (由元素得到的界)
设$A = (a_{ij})$为一个$m \times n$矩阵。对每个$\mathbf{x}$∈$\mathbb{R}^n$，
$$ \lVert A\mathbf{x} \rVert \le \Big( \sum_{i=1}^{m} \sum_{j=1}^{n} a_{ij}^2 \Big)^{1/2} \lVert \mathbf{x} \rVert , $$ {#eq:rn-frobenius-bound}
并且对每个$i$和$j$，都存在单位向量$\mathbf{x}$，满足$\lVert A\mathbf{x} \rVert \ge |a_{ij}|$。
:::

::: proof
设$\mathbf{r}_i$为$A$的第$i$行。$A\mathbf{x}$的第$i$个坐标是$\mathbf{r}_i \cdot \mathbf{x}$。由柯西-施瓦茨不等式得$(\mathbf{r}_i \cdot \mathbf{x})^2 \le \lVert \mathbf{r}_i \rVert^2 \lVert \mathbf{x} \rVert^2$。对$i$求和，得
$$ \lVert A\mathbf{x} \rVert^2 \le \big( \lVert \mathbf{r}_1 \rVert^2 + \dots + \lVert \mathbf{r}_m \rVert^2 \big) \lVert \mathbf{x} \rVert^2 , $$
括号内的和是所有$a_{ij}^2$之和。对于第二个结论，取$\mathbf{x} = \mathbf{e}_j$。则$A\mathbf{e}_j$是$A$的第$j$列。由@eq:rn-coordinate-bound，它的范数至少等于其第$i$个坐标的大小$|a_{ij}|$。
:::

::: lean prop:operator-norm-bound
:::

@eq:rn-frobenius-bound中括号内的数是A1（@def:frobenius-norm）的Frobenius范数$\lVert A \rVert_F$。因此，集合$\lVert A\mathbf{x} \rVert$中满足$\lVert \mathbf{x} \rVert \le 1$的数有上界$\lVert A \rVert_F$。由$\mathbb{R}$的完备性，该集合有上确界。

::: definition def:operator-norm (算子范数)
线性映射$T \colon \mathbb{R}^n \to \mathbb{R}^m$的**算子范数**是这个数
$$ \lVert T \rVert = \sup \{ \lVert T\mathbf{x} \rVert : \mathbf{x} \in \mathbb{R}^n, \ \lVert \mathbf{x} \rVert \le 1 \} . $$
矩阵的算子范数是其作为映射的算子范数。
:::

::: lean def:operator-norm
:::

对每个$\mathbf{x} \ne \mathbf{0}$，向量$\mathbf{x} / \lVert \mathbf{x} \rVert$的范数都是1，因此$\lVert T\mathbf{x} \rVert / \lVert \mathbf{x} \rVert \le \lVert T \rVert$。由此得到我们最常用的不等式：
$$ \lVert T\mathbf{x} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} \rVert \quad \text{for all } \mathbf{x} \text{ in } \mathbb{R}^n . $$ {#eq:rn-operator-inequality}
反之，若对所有$\mathbf{x}$都有$\lVert T\mathbf{x} \rVert \le M \lVert \mathbf{x} \rVert$，则定义集合中的每个数都不超过$M$，且$\lVert T \rVert \le M$。因此，$\lVert T \rVert$是使@eq:rn-operator-inequality成立的最小数$M$。由@prop:operator-norm-bound，
$$ \max_{i, j} |a_{ij}| \le \lVert A \rVert \le \lVert A \rVert_F . $$ {#eq:rn-entry-bounds}

A1用最大值代替上确界定义了同一个数：谱范数（@def:spectral-norm）。由@thm:norm-sigma，它就是$A$的最大奇异值$\sigma_1$。两个定义一致，因为A1表明最大因子$\sigma_1$在单位向量处达到。对我们的需要来说，界@eq:rn-entry-bounds通常就够了，而且不需要奇异值。

::: example ex:rn-shear-norm (剪切的范数)
对于上述剪切$S$，$S^{\mathsf T} S = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$的特征值为$(3 \pm \sqrt 5)/2$。所以$\lVert S \rVert = \sigma_1 = \sqrt{(3 + \sqrt 5)/2} = (1 + \sqrt 5)/2 \approx 1.618$，即黄金比例；你可以验证$\big((1 + \sqrt 5)/2\big)^2 = (3 + \sqrt 5)/2$。由界@eq:rn-entry-bounds得$1 \le \lVert S \rVert \le \sqrt 3 \approx 1.732$。@fig:rn-operator-norm显示了单位圆的像，是一个最长的半轴为$\lVert S \rVert$的椭圆。
:::

::: figure fig:rn-operator-norm {fig=n2-operator-norm width=0.8}
剪切$S$将单位圆（a）映射为椭圆（b）。单位向量$\mathbf{u}$变为椭圆的最长半径$S\mathbf{u}$，其长度是算子范数$\lVert S \rVert = (1 + \sqrt 5)/2 \approx 1.618$。最短半径的长度为$1/\lVert S \rVert \approx 0.618$，因为$\det S = 1$。
:::

::: proposition prop:rn-operator-norm-rules (算子范数的规则)
设$S$和$T$是从$\mathbb{R}^n$到$\mathbb{R}^m$的线性映射，设$R$是从$\mathbb{R}^m$到$\mathbb{R}^p$的线性映射，设$c$为一个数。则：

1. $\lVert T \rVert \ge 0$，并且仅当$T = 0$时$\lVert T \rVert = 0$；
2. $\lVert cT \rVert = |c| \, \lVert T \rVert$;
3. $\lVert S + T \rVert \le \lVert S \rVert + \lVert T \rVert$;
4. $\lVert R \circ T \rVert \le \lVert R \rVert \, \lVert T \rVert$.
:::

::: proof
若$\lVert T \rVert = 0$，则对每个$\mathbf{x}$，由@eq:rn-operator-inequality得$T\mathbf{x} = \mathbf{0}$，因此$T = 0$。第二部分成立，是因为对每个$\mathbf{x}$有$\lVert cT\mathbf{x} \rVert = |c| \, \lVert T\mathbf{x} \rVert$。对于第三部分，有$\lVert (S + T)\mathbf{x} \rVert \le \lVert S\mathbf{x} \rVert + \lVert T\mathbf{x} \rVert \le (\lVert S \rVert + \lVert T \rVert) \lVert \mathbf{x} \rVert$，再由@eq:rn-operator-inequality后的反向说明即得结论。对于第四部分，应用两次@eq:rn-operator-inequality：$\lVert R(T\mathbf{x}) \rVert \le \lVert R \rVert \, \lVert T\mathbf{x} \rVert \le \lVert R \rVert \, \lVert T \rVert \, \lVert \mathbf{x} \rVert$。
:::

::: lean prop:rn-operator-norm-rules
:::

第1至第3部分说明，算子范数是$m \times n$矩阵上的一个范数，这些矩阵构成空间$\mathbb{R}^{mn}$。由@thm:norms-equivalent，它等价于该空间的其他每个范数；@eq:rn-entry-bounds给出了矩阵元素的最大值范数和Frobenius范数的常数。第4部分对$\mathbb{R}^{mn}$的大多数范数没有对应结果，这正是我们更愿意用算子范数的原因：第五章用它来界定复合函数的导数。

## 线性映射是连续的

::: proposition prop:linear-maps-continuous (线性映射是连续的。)
设$T \colon \mathbb{R}^n \to \mathbb{R}^m$是线性的。则
$$ \lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} - \mathbf{y} \rVert \quad \text{for all } \mathbf{x}, \mathbf{y} \text{ in } \mathbb{R}^n . $$
特别地，如果 $\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$，则 $\lVert T\mathbf{x}_k - T\mathbf{a} \rVert \to 0$。
:::

::: proof
由线性性，$T\mathbf{x} - T\mathbf{y} = T(\mathbf{x} - \mathbf{y})$，且@eq:rn-operator-inequality给出了它的范数的界。第二个结论由夹逼定理（@thm:squeeze）得出。
:::

::: lean prop:linear-maps-continuous
:::

若一个函数对固定的$L$满足$\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$，就称它是[Lipschitz]{.idx}的，常数是$L$。因此，每个线性映射都是Lipschitz的，常数是$\lVert T \rVert$。用第二章的话说，它是连续的，而且是一致连续的：当$T \ne 0$时，对每个$\varepsilon > 0$，数$\delta = \varepsilon / \lVert T \rVert$对所有点同时适用。在无限维空间中，线性映射可能不连续；这是有限维性$\mathbb{R}^n$又一次帮到我们的地方。

::: pitfall
矩阵元素的最大值并不是算子范数。对所有元素都为1的$n \times n$矩阵$J$，最大元素是1，但$J(1, \dots, 1) = (n, \dots, n)$，所以$\lVert J \rVert \ge \lVert (n, \dots, n) \rVert / \lVert (1, \dots, 1) \rVert = n$。这里Frobenius范数也是$n$，所以$\lVert J \rVert = n$。当矩阵元素很多时，即使每个元素都很小，也能把向量拉伸很大的倍数。
:::

::: check chk:rn-linear-maps
1. 计算$\lVert A \rVert$，其中$A = \begin{bmatrix} 3 & 0 \\ 0 & -5 \end{bmatrix}$，再计算平面旋转的算子范数。
2. 对$A = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$，用@eq:rn-entry-bounds给出$\lVert A \rVert$的上界和下界，并与$\lVert A \rVert = 3$比较。
3. 设$\lVert T \rVert = 2$。当$\lVert \mathbf{x} - \mathbf{y} \rVert \le 0.01$时，求$\lVert T\mathbf{x} - T\mathbf{y} \rVert$的上界。
:::
