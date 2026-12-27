---
title: 数值秩与低秩近似
---

开头部分为一个矩阵找到了三个合理的秩。奇异值分解利用一个容差，把这一点变成了定义。

::: definition def:svdc-numerical-rank (数值秩)
设$A$为一个实$m \times n$矩阵，其奇异值为$\sigma_1 \ge \sigma_2 \ge \dots$，且设$\tau \ge 0$。矩阵$A$在容差$\tau$下的**数值秩**是满足$\sigma_i > \tau$的奇异值个数$\operatorname{rank}_\tau(A)$。
:::

对于$\tau = 0$，它就是秩。根据Eckart和Young的定理（@thm:eckart-young），在2-范数下，秩不超过$k$的最近矩阵的距离为$\sigma_{k + 1}$。因此$\operatorname{rank}_\tau(A)$是满足$\lVert A - B \rVert_2 \le \tau$的矩阵$B$的最小秩。@exr:svdc-distance证明了情形$k = n - 1$。

容差应与$A$中的不确定度相匹配。如果元素来自双精度计算，通常选择$\tau = \max(m, n)\, \varepsilon_{\mathrm{mach}} \sigma_1$。如果元素是测量得到的，只有几位有效数字，则$\tau$就是测量误差的大小。

数值秩只有在稳定时才有用，而@thm:svdc-perturbation说明了何时是稳定的。假设$\lVert E \rVert_2 \le \eta$和
$$ \sigma_k(A) > \tau + \eta , \qquad \sigma_{k + 1}(A) < \tau - \eta . $$ {#eq:svdc-rank-gap}
则$\sigma_k(A + E) > \tau$和$\sigma_{k + 1}(A + E) < \tau$，所以对每个这样的$E$都有$\operatorname{rank}_\tau(A + E) = k$。当奇异值在$\tau$附近存在一个比不确定度更宽的间隙时，秩是良定义的。在@fig:svdc-opening中并不存在这样的间隙：介于$10^{-14}$和$10^{-2}$之间的每一个容差都会在某处截断该序列。因此，数值秩依赖于$\tau$。

## 截断奇异值分解

将SVD写成$n$个秩为一的矩阵之和，并保留前$k$个：
$$ A_k = \sum_{i = 1}^{k} \sigma_i u_i v_i^{\mathsf T} = U_k \Sigma_k V_k^{\mathsf T} . $$ {#eq:svdc-ak}
这是秩为$k$的**截断 SVD**。它是对$A$的标准**低秩近似**。它需要$k(m + n + 1)$个数代替$mn$个数，并用$O(k(m + n))$次浮点运算乘以一个向量。

::: proposition prop:svdc-truncated-error (截断奇异值分解的误差)
对于$0 \le k < \min(m, n)$，
$$ \lVert A - A_k \rVert_2 = \sigma_{k + 1} , \qquad \lVert A - A_k \rVert_F = \Bigl( \sum_{j > k} \sigma_j^{2} \Bigr)^{1/2} , $$ {#eq:svdc-ak-error}
且不存在秩至多为$k$的矩阵，在任一范数下都比$A$更接近。
:::

::: proof
差值$A - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$的$u_j$和$v_j$正交归一，因此该和式是它的一个奇异值分解，其奇异值为$\sigma_{k + 1} \ge \sigma_{k + 2} \ge \dots$。由@thm:norm-sigma可知，其2-范数等于最大的奇异值，即$\sigma_{k + 1}$，而其弗罗贝尼乌斯范数是平方和的平方根。不存在秩至多为$k$的矩阵能取得更好的结果，这是@thm:eckart-young。
:::

@fig:svdc-image展示了含有一个圆、一条对角条和一个正方形的图片的截断奇异值分解。该图片的秩为25，其奇异值一开始下降很快：$\sigma_2 / \sigma_1 = 0.39$、$\sigma_6 / \sigma_1 = 0.14$和$\sigma_{21} / \sigma_1 = 0.027$。秩为5时，可以看到圆和正方形，但对角条显得模糊，并带有波纹，因为对角条远不是列轮廓与行轮廓的乘积。秩为20时，已接近原图。

::: figure fig:svdc-image {fig=c3-svdc-image width=0.95}
程序绘制的$48 \times 48$图像：阴影背景上有一个圆、一条对角条和一个正方形，以及其秩为1、5、20的截断SVD。相对误差$\lVert A - A_k \rVert_F / \lVert A \rVert_F$分别为0.50、0.23和0.039，每个值都等于@eq:svdc-ak-error中尾部和的平方根除以$\lVert A \rVert_F$。
:::

## 随机奇异值分解

对于大型矩阵，完整的奇异值分解需要$O(mn^{2})$次浮点运算，当仅需前$k$项时，计算量过大。A2（@sec:nla-randomized）从少数随机样本$A \omega$中求得$A$的列空间。随后对小矩阵做奇异值分解即可完成。这就是**随机奇异值分解** [@halko2011]。

::: algorithm alg:svdc-randomized (随机奇异值分解)
1. 画一个$n \times \ell$矩阵$\Omega$，其元素为独立的标准正态分布随机变量，$\ell = k + p$
2. $Q \leftarrow$$A \Omega$的列向量的正交归一基
3. 重复$q$次：$Q \leftarrow$$A \, (\text{an orthonormal basis of } A^{\mathsf T} Q)$的正交归一基
4. $C \leftarrow Q^{\mathsf T} A$：一个$\ell \times n$矩阵
5. 用@alg:svdc-bidiagonalize和@alg:svdc-golub-reinsch计算SVD $C = \tilde U \Sigma V^{\mathsf T}$
6. 返回$Q \tilde U$和$V$的前$k$列，以及$\sigma_1, \dots, \sigma_k$
:::

使用$A$计算乘积，每轮需$O(mn\ell)$次浮点运算。第3行执行$q$次幂步，用$(A A^{\mathsf T})^{q} A$替换$A$，此时奇异值为$\sigma_j^{2q + 1}$。其间取的正交基可防止小方向因舍入而丢失。最终得到$Q Q^{\mathsf T} A$的截断SVD，其2-范数误差至多为$\lVert A - Q Q^{\mathsf T} A \rVert_2 + \sigma_{k + 1}(Q Q^{\mathsf T} A) \le \lVert A - Q Q^{\mathsf T} A \rVert_2 + \sigma_{k + 1}$，其中第一项由随机选择控制。

::: proposition prop:svdc-randomized (霍尔科、马丁松和特罗普)
设$k \ge 2$、 $p \ge 2$，且$k + p \le \min(m, n)$成立，设$Q$来自@alg:svdc-randomized的第1、2行。则$\Omega$上的平均值满足
$$ \mathbb{E} \, \lVert A - Q Q^{\mathsf T} A \rVert_F \le \Bigl( 1 + \frac{k}{p - 1} \Bigr)^{1/2} \Bigl( \sum_{j > k} \sigma_j^{2} \Bigr)^{1/2} . $$ {#eq:svdc-hmt}
:::

这是[@halko2011]中的定理10.5。其谱范数版本是A2的@eq:nla-halko。Frobenius范数下最佳秩$k$误差是第二个因子，因此当$p = k + 1$时，平均误差至多为最佳误差的$\sqrt 2$倍。测试`TestRandomized`使用A2的矩阵，其大小为$200 \times 150$，其中$\sigma_j = 0.85^{j - 1}$，$k = 10$，$p = 5$。秩10结果的谱误差在无幂步时为$1.18 \sigma_{11}$，在一次幂步时为$1.001 \sigma_{11}$。

::: check chk:svdc-rank
1. 当$\sigma(A) = (5, 2, 10^{-3}, 10^{-9})$、 $\tau = 10^{-6}$时，$\operatorname{rank}_\tau(A)$是多少？若$A$受$E$扰动、$\lVert E \rVert_2 = 10^{-7}$，它会改变吗？
2. 一个$1000 \times 800$矩阵的秩10截断SVD需要多少个数？
3. 对于@fig:svdc-image中的矩阵，$\lVert A - A_5 \rVert_2$用奇异值如何表示？
:::
