---
title: 内积与矩阵乘积
---

本卷中的每个算法都以内积为基础。消去法用内积更新各个元素，代入法、Householder 反射和 Krylov 方法中的矩阵-向量乘积也是如此。因此，首先要了解一个内积的误差。

## 内积

A2 证明了从左到右求和的内积的界限（@prop:nla-dot）。求和的顺序会影响常数，而下面的证明会逐项追踪误差。

::: proposition prop:bks-dot-order (任意顺序的内积)
设 $x, y \in \mathbb{R}^n$ 是$F$中的向量，满足$nu < 1$，再设$\hat{s}$ 是在标准模型下按任意顺序把乘积相加而算得的$s = x^{\mathsf T} y$。则
$$ \hat{s} = \sum_{i = 1}^{n} x_i y_i (1 + \theta^{(i)}) , \qquad \lvert \theta^{(i)} \rvert \le \gamma_{1 + a_i} , $$ {#eq:bks-dot-order}
其中$a_i$是项$x_i y_i$所经过的加法次数。因此$\lvert \hat{s} - s \rvert \le \gamma_n \lvert x \rvert^{\mathsf T} \lvert y \rvert$，且若按成对的方式求和，则$\lvert \hat{s} - s \rvert \le \gamma_{\lceil \log_2 n \rceil + 1} \lvert x \rvert^{\mathsf T} \lvert y \rvert$。
:::

::: proof
计算出的乘积是 $x_i y_i (1 + \delta)$。每次加法都会把它的结果，连同其中包含的每一项，乘以一个因子 $1 + \delta$。因此项 $x_i y_i$ 经过 $1 + a_i$ 个因子到达 $\hat{s}$，再由 @lem:bks-gamma-rules 得到 @eq:bks-dot-order。由 $n$ 项组成的和有 $n - 1$ 次加法，所以 $a_i \le n - 1$。按成对方式求和时，每一项最多经过 $\lceil \log_2 n \rceil$ 次加法，如 @prop:flp-pairwise 所示。由三角不等式和 $\gamma_k \le \gamma_n$ 在 $k \le n$ 时的情形，可得关于 $\lvert \hat{s} - s \rvert$ 的界限。
:::

从左到右求和时，前两项经过$n - 1$次加法，最后一项经过 1 次。所以先加小项更划算。另一种做法是把和分成每块 $b$ 项。这时每一项最多经过$b - 1 + n/b - 1$次加法，约为$2 \sqrt n$次，其中取$b = \sqrt n$。使用 FMA 时，按$s \leftarrow \operatorname{fl}(x_i y_i + s)$计算的一步只舍入一次，而不是两次。同样的证明于是表明，除第一项外，每一项都少一个因子。

$\gamma_n$是最坏情况下的界限。每次舍入误差都有正负号，许多次舍入的误差会部分抵消。@fig:bks-dot-error展示了单精度下随机数的内积。测试`TestDotError`测量了$n = 10$时的相对误差$1.35u$、$n = 10^4$时的相对误差$13.1u$，以及$n = 10^6$时的相对误差$2.44 \cdot 10^3 u$。最后一项比$nu$小$2.44 \sqrt n \, u$倍和$400$倍。@sec:bks-precision解释了$\sqrt n$这种变化规律。

::: figure fig:bks-dot-error {fig=c3-bks-dot-error width=0.95}
长度为$n$的向量，其分量在$[0, 1]$上均匀分布；在单精度下，其中$u = 2^{-24}$。从左到右求和时，误差沿着直线$\sqrt n \, u$变化，在$n = 10^6$附近超过这条线，但远低于界限$nu$。按成对方式求和时，对每个$n$，误差都低于$2u$。
:::

## 矩阵乘积

乘积 $C = AB$ 由大小为 $m \times n$ 的 $A$ 和大小为 $n \times p$ 的 $B$ 组成，包含 $mp$ 个长度为 $n$ 的内积。通常的循环顺序以及快速库使用的分块方式，都会把每个 $c_{ij}$ 算成 $n$ 个乘积 $a_{ik} b_{kj}$ 的某种顺序之和。因此，下面的定理对以上各种做法都成立。

::: theorem thm:bks-matmul (矩阵乘积的误差) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
设$A$和$B$是$F$中的矩阵，满足$nu < 1$，再设$\hat{C}$由任意算法算得：在标准模型下，该算法把$C = AB$的每个元素都算成乘积 $a_{ik} b_{kj}$ 的某种顺序之和。则
$$ \lvert C - \hat{C} \rvert \le \gamma_n \lvert A \rvert \, \lvert B \rvert . $$ {#eq:bks-matmul}
在1-范数、$\infty$-范数以及弗罗贝尼乌斯范数中，$\lVert C - \hat{C} \rVert \le \gamma_n \lVert A \rVert \, \lVert B \rVert$。
:::

::: proof
$\hat{c}_{ij}$ 是$A$的第$i$行与$B$的第$j$列的内积，按某种顺序算得。由@prop:bks-dot-order得$\lvert c_{ij} - \hat{c}_{ij} \rvert \le \gamma_n \sum_k \lvert a_{ik} \rvert \lvert b_{kj} \rvert = \gamma_n (\lvert A \rvert \, \lvert B \rvert)_{ij}$。这个式子就是 @eq:bks-matmul。对上述三个范数，对任意矩阵 $M$ 都有 $\lVert M \rVert = \lVert\, \lvert M \rvert \,\rVert$；又由 $\lvert M \rvert \le \lvert N \rvert$ 得 $\lVert M \rVert \le \lVert N \rVert$。由于这些范数相互相容，所以 $\lVert C - \hat{C} \rVert \le \gamma_n \lVert\, \lvert A \rvert \, \lvert B \rvert \,\rVert \le \gamma_n \lVert A \rVert \, \lVert B \rVert$。
:::

这个界限是逐元素的，也是最强的形式。它说明每个元素的误差相对于$(\lvert A \rvert \, \lvert B \rvert)_{ij}$很小，而不是相对于$\lvert c_{ij} \rvert$很小。当各项乘积相互抵消时，$\lvert c_{ij} \rvert$可能远小于$(\lvert A \rvert \, \lvert B \rvert)_{ij}$，此时$\hat{c}_{ij}$的相对误差就可能很大。任何先算出乘积再相加的算法都无法避免这一点。@fig:bks-matmul测量了随机矩阵下的这个比值。

::: figure fig:bks-matmul {fig=c3-bks-matmul width=0.95}
对于元素在$[-1, 1]$上均匀分布的随机$n \times n$矩阵，其乘积中按元素取值的$\lvert c_{ij} - \hat{c}_{ij} \rvert / (\lvert A \rvert \, \lvert B \rvert)_{ij}$的最大值和平均值（单精度）。最大值保持在$u$到$4u$之间，平均值接近$u/3$，而@thm:bks-matmul的界限$\gamma_n$增长到$256 u$。
:::

测试`TestMatmul`给出了$n = 8$、32、128 和 256 时的最大比值，分别为$1.24u$、$1.98u$、$2.58u$和$3.83u$。在这个例子中，界限$\gamma_n$比实际值大 6 到 70 倍。

## Strassen 方法

A2 证明了 Strassen 恒等式（@prop:tp-strassen），它用 7 次块乘积代替 8 次，来计算两个 $2 \times 2$ 分块矩阵的乘积。递归使用该恒等式，可以用 $O(n^{\log_2 7}) \approx O(n^{2.81})$ 次运算 [@strassen1969] 计算 $n \times n$ 矩阵的乘积。实际中递归会停在阶数为 $n_0$ 的块上，这些块用经典方法相乘。该方法在相乘之前会先算出形如 $A_{11} + A_{22}$ 的和。因此，$\hat{C}$ 的一个元素不再是乘积 $a_{ik} b_{kj}$ 之和，@thm:bks-matmul 也就不能适用。已知最好的界限按最大元素取范数，即 $\lVert M \rVert_{\max} = \max_{i, j} \lvert m_{ij} \rvert$。

::: proposition prop:bks-strassen (Strassen 方法的误差) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
设 $n = 2^k$，并设 $\hat{C}$ 是用 Strassen 方法计算的 $AB$，其中矩阵为 $n \times n$ 阶矩阵，阶数为 $n_0 = 2^r$ 的块用经典方法计算。则
$$ \lVert C - \hat{C} \rVert_{\max} \le \Bigl[ \Bigl( \frac{n}{n_0} \Bigr)^{\log_2 12} (n_0^2 + 5 n_0) - 5n \Bigr] u \, \lVert A \rVert_{\max} \lVert B \rVert_{\max} + O(u^2) . $$ {#eq:bks-strassen}
:::

对于 $n_0 = n$，该界为 $n^2$，即 @thm:bks-matmul 在该范数下给出的界 $n \gamma_n \approx n^2 u$。递归每深入一层，该界就乘以约 3 到 4，并且每八次运算节省一个块乘积。证明追踪误差经过递归一层的变化，并求解递推关系 [@higham2002, 定理 23.2]。@exr:bks-strassen-error 要求给出这一内容。该界没有分量形式，@fig:bks-strassen 表明递归深度带来的增长确实存在，尽管比该界的增长慢得多。

::: figure fig:bks-strassen {fig=c3-bks-strassen width=0.95}
单精度下 Strassen 方法用于阶为 256 的随机矩阵时的误差$\lVert C - \hat{C} \rVert_{\max} / (u \lVert A \rVert_{\max} \lVert B \rVert_{\max})$，随递归层数的变化。深度 0 是经典方法。界@eq:bks-strassen（虚线）约上升 3 个数量级，观测到的误差约上升 1 个数量级。
:::

测试 `TestStrassen` 测得深度 0 时的误差为 $1.16 \cdot 10^3$、深度 6 时的误差为 $2.25 \cdot 10^4$（以 $u \lVert A \rVert_{\max} \lVert B \rVert_{\max}$ 为单位），对应的界分别为 $6.55 \cdot 10^4$ 和 $1.07 \cdot 10^8$。因此在该测试中，误差增至 19 倍，而标量乘法次数除以 $(8/7)^6 \approx 2.2$。计入块加法后，总浮点运算次数除以约 1.4。Strassen 方法在范数意义下稳定，但在分量意义下不稳定。库函数只在可以接受这一点时才使用它。

::: check chk:bks-products
1. 对从左到右求和的 $n = 8$ 项，每一项要经过多少次加法？最后一项的常数是多少？
2. 对 $A = \begin{bmatrix} 1 & 1 \end{bmatrix}$ 和 $B = \begin{bmatrix} 1 \\ -1 + 10^{-8} \end{bmatrix}$，计算 $\lvert A \rvert \, \lvert B \rvert$ 和 $AB$。双精度下，@eq:bks-matmul 允许 $\hat{c}_{11}$ 有多大的相对误差？
3. 对 $n = 256$ 和 $n_0 = 32$，计算 @eq:bks-strassen。
:::
