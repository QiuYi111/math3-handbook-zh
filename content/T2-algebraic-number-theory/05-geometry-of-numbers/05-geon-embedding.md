---
title: 标准嵌入
---

现在设$K$是次数为$n$、签名为$(r_1, r_2)$（@def:nfld-signature）的数域。我们同时使用$K$的所有嵌入。设$\sigma_1, \dots, \sigma_{r_1}$为实嵌入。从每一对复嵌入中选取一个，将之记为$\sigma_{r_1+1}, \dots, \sigma_{r_1+r_2}$。于是所有嵌入为$\sigma_1, \dots, \sigma_{r_1+r_2}$，其复共轭为$\bar\sigma_{r_1+1}, \dots, \bar\sigma_{r_1+r_2}$。

::: definition def:geon-embedding (标准嵌入)
**数域的典范嵌入**$K$是映射$j_K \colon K \to \mathbb{R}^n$，其中
$$ j_K(\alpha) = \bigl( \sigma_1(\alpha), \dots, \sigma_{r_1}(\alpha), \operatorname{Re}\sigma_{r_1+1}(\alpha), \operatorname{Im}\sigma_{r_1+1}(\alpha), \dots, \operatorname{Re}\sigma_{r_1+r_2}(\alpha), \operatorname{Im}\sigma_{r_1+r_2}(\alpha) \bigr) . $$
:::

::: lean def:geon-embedding
:::

坐标的个数为$r_1 + 2r_2 = n$。这个映射是可加的，并且是单射。改变嵌入的次序只会置换坐标，在一对中改选另一个只会改变一个虚部的符号。这些都不改变体积。

我们将$\mathbb{R}^n$中的点写作$(x_1, \dots, x_{r_1}, z_1, \dots, z_{r_2})$，其中$x_i$为实数，$z_k$为复数，而$z_k$代表两个实坐标。由@eq:nfld-trace-norm可知，$\alpha$的范数是点$j_K(\alpha) = (x_1, \dots, z_{r_2})$的函数。一对嵌入给出因子$z_k\bar z_k$，所以
$$ \operatorname{N}(\alpha) = x_1 \cdots x_{r_1} \, \lvert z_1 \rvert^2 \cdots \lvert z_{r_2} \rvert^2 . $$ {#eq:geon-norm}

::: theorem thm:geon-covolume (理想是格。)
设$\mathfrak{a}$是$\mathcal{O}_K$的一个非零理想。则$j_K(\mathfrak{a})$是$\mathbb{R}^n$中的格，且
$$ \operatorname{covol}(j_K(\mathfrak{a})) = 2^{-r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
特别是 $\operatorname{covol}(j_K(\mathcal{O}_K)) = 2^{-r_2}\sqrt{\lvert d_K \rvert}$。
:::

::: proof
作为阿贝尔群，$\mathfrak{a}$以$\alpha_1, \dots, \alpha_n$为基（@cor:nfld-ideal-rank）是自由的。设$A$是以$j_K(\alpha_1), \dots, j_K(\alpha_n)$为列的实矩阵。群$j_K(\mathfrak{a})$由这些列生成。因此只需证明$\lvert\det A\rvert$就是定理中的数。它不是$0$，于是这些列构成$\mathbb{R}^n$的一组基。

设$M$是一个复矩阵，对$K$的$n$个嵌入$\sigma$中的每一个，它有一行$(\sigma(\alpha_1), \dots, \sigma(\alpha_n))$。实嵌入在$M$和$A$中给出相同的行。一对复嵌入则在$M$中给出两行$z$和$\bar z$，并在$A$中给出两行$x$和$y$，其中$z = x + iy$。把行$z$加到行$\bar z$上，得到行$2x$和$\bar z = x - iy$。再从第二行减去第一行的一半，得到$2x$和$-iy$。这些步骤不改变行列式。因此每对嵌入贡献一个因子$-2i$，且
$$ \det M = \pm(-2i)^{r_2}\det A, \qquad \lvert\det A\rvert = 2^{-r_2}\lvert\det M\rvert . $$ {#eq:geon-det}

由@prop:nrmd-square可知，$(\det M)^2$是$\alpha_1, \dots, \alpha_n$的判别式。设$\omega_1, \dots, \omega_n$为整数基，且$\alpha_k = \sum_l c_{kl}\omega_l$。则判别式由@prop:nrmd-change得为$\det(c_{kl})^2d_K$，由@prop:idfn-norm-determinant得为$\lvert\det(c_{kl})\rvert = \operatorname{N}\mathfrak{a}$。因此$\lvert\det M\rvert = \sqrt{\lvert d_K\rvert} \cdot \operatorname{N}\mathfrak{a}$。
:::

::: lean thm:geon-covolume
:::

判别式平方根，第二章中用迹定义，是一个体积，至多相差一个$2$的幂。@eq:geon-det的平方对于$\mathcal{O}_K$是$d_K = (-4)^{r_2}(\det A)^2$。这再次表明$d_K$的符号是$(-1)^{r_2}$。

::: example ex:geon-covolumes (三个整数环)
1. 对于$K = \mathbb{Q}(\sqrt2)$，向量$j_K(1) = (1, 1)$和$j_K(\sqrt2) = (\sqrt2, -\sqrt2)$是$j_K(\mathcal{O}_K)$的一组基。行列式为$-2\sqrt2$，余体积为$\sqrt8 = \sqrt{d_K}$。这是@fig:nfld-real-dense的下半部分。
2. 对于$K = \mathbb{Q}(\sqrt{-5})$，基是$(1, 0)$，$(0, \sqrt5)$。共体积$\sqrt5$为$\frac12\sqrt{20}$，正如定理在$r_2 = 1$时所说。
3. 对于$K = \mathbb{Q}(\theta)$与$\theta = \sqrt[3]2$，我们有$\mathcal{O}_K = \mathbb{Z}[\theta]$和$d_K = -108$（@sec:nrmd-finding）。晶格位于$\mathbb{R} \times \mathbb{C} = \mathbb{R}^3$中，其共体积为$\frac12\sqrt{108} = 3\sqrt3 = 5.19\ldots$。
:::

::: pitfall pit:geon-normalization (因子$2^{-r_2}$)
有些书籍以另一种方式将$\mathbb{C}$与$\mathbb{R}^2$等同，或在每个复坐标中将面积乘以$2$。在[@neukirch1999，第一章]中，体积是我们的$2^{r_2}$倍，因此其中$\mathcal{O}_K$的共体积为$\sqrt{\lvert d_K \rvert}$。凸集的体积也获得相同的倍数。因此，闵可夫斯基定理在两种情况下给出相同的元素，但两本书中的体积不可混用。
:::

@fig:geon-real-field展示了$\mathbb{Q}(\sqrt2)$的格，并用正方形框出$0$。在正方形上，和$\lvert x \rvert + \lvert y \rvert$有界，因此积$\lvert xy \rvert$也有界。这就是下一节的基本思想。

::: figure fig:geon-real-field {fig=t2-geon-real-field width=0.68}
$\mathbb{Q}(\sqrt2)$中的整数表示为平面中的点$(\alpha, \alpha')$，其中$\alpha'$是$\alpha$的共轭。正方形$\lvert x \rvert + \lvert y \rvert \leq t$的面积为$2t^2 = 4\sqrt8$，因此它必定包含一个除$0$外的格点。它包含$\pm(1, 1)$。该正方形位于曲线$xy = \pm t^2/4$之间，所以其中各点的范数的绝对值至多为$\sqrt2$。
:::

::: check chk:geon-embedding
1. 写出$K = \mathbb{Q}(i)$的$j_K$，并求理想$(2 + i)$的共体积。
2. 求 $j_K(\mathcal{O}_K)$ 关于 $K = \mathbb{Q}(\sqrt{-3})$ 和 $K = \mathbb{Q}(\sqrt5)$ 的余体积。
3. 域$K = \mathbb{Q}(\zeta_5)$的判别式为$125$。求$r_1$、$r_2$及$j_K(\mathcal{O}_K)$的余体积。
:::
