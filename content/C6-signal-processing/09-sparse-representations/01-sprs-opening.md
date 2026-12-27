---
title: 稀疏向量与最佳逼近
---

一个音调在傅里叶基中需要一项，在样本基中需要所有项。对于一个点击声则正好相反。

::: definition def:sprs-sparse (稀疏向量，最佳逼近)
设$x \in \mathbb{K}^N$。其支持集为$\operatorname{supp} x = \{ j : x_j \ne 0 \}$，$\lVert x \rVert_0$是支持集中元素的个数。若$\lVert x \rVert_0 \le k$，则向量$x$是一个至多含$k$个非零分量的**稀疏向量**，也称 **k-稀疏向量**。$x$的一个**最佳 k 项逼近**是一个$k$-稀疏向量$z$，它的误差$\lVert x - z \rVert$最小。该误差是
$$ \sigma_k(x) = \min \{ \lVert x - z \rVert : \lVert z \rVert_0 \le k \} . $$ {#eq:sprs-sigma}
对于1-范数下的误差，我们记作$\sigma_k(x)_1 = \min \{ \lVert x - z \rVert_1 : \lVert z \rVert_0 \le k \}$。
:::

::: lean def:sprs-sparse
:::

$\lVert x \rVert_0$不是范数，尽管它写起来像范数：$\lVert 2x \rVert_0 = \lVert x \rVert_0$。但$\lVert x + z \rVert_0 \le \lVert x \rVert_0 + \lVert z \rVert_0$。

为了求最佳逼近，先选定其支持集$S$。在支持集包含于$S$的向量中，最佳$z$满足：对$j \in S$有$z_j = x_j$，平方误差是$\sum_{j \notin S} |x_j|^2$。所以，我们保留大小最大的$k$个元素，把其余元素设为$0$。当两个元素大小相同时，最佳逼近可能不止一个。对1-范数，同一个支持集也是最佳的。

设$f = \sum_j x_j g_j$，其中$g_1, \dots, g_N$是一组标准正交基。由帕塞瓦尔恒等式（@thm:hilb-parseval），含$k$项的求和的误差等于其系数的误差。因此，$\sigma_k(x)$也说明了用$k$个基函数逼近信号$f$的好坏。

## 1-范数给出的界

当各项衰减时，误差较小。各项大小之和衡量这种衰减。

::: theorem thm:sprs-stechkin (斯捷奇金界) {lean="none: the bound needs the k largest entries of a vector and a comparison of their tail with the 1-norm, which has no short proof from Mathlib"}
设 $x \in \mathbb{K}^N$ 和 $1 \le k \le N$。则
$$ \sigma_k(x) \le \frac{\lVert x \rVert_1}{2 \sqrt k} . $$ {#eq:sprs-stechkin}
:::

::: proof
把各元素的大小按降序排列：$c_1 \ge c_2 \ge \dots \ge c_N \ge 0$。设$\alpha = \sum_{j \le k} c_j$，$\beta = \sum_{j > k} c_j$，所以$\alpha + \beta = \lVert x \rVert_1$。对$j > k$，$c_j$至多等于$c_1, \dots, c_k$中的每一个，因此也至多等于它们的平均值$\frac\alpha k$。因此
$$ \sigma_k(x)^2 = \sum_{j > k} c_j^2 \le \frac\alpha k \sum_{j > k} c_j = \frac{\alpha\beta}{k} \le \frac{(\alpha + \beta)^2}{4k} . $$
最后一步是$4\alpha\beta \le (\alpha + \beta)^2$，这成立是因为$(\alpha - \beta)^2 \ge 0$。
:::

常数$\frac12$不能再减小，这一点由@exr:sprs-equality说明。注意，这个界里没有出现长度$N$。一个1-范数很小的长向量，与一个只有少数非零分量的向量很接近。

::: example ex:sprs-harmonic (元素 1/j)
设 $x_j = \frac1j$对 $j = 1, \dots, 1000$，且 $k = 10$。最佳逼近保留 $1, \frac12, \dots, \frac1{10}$。其误差为 $0.30687$。1-范数为 $7.48547$，所以上界为 $\frac{7.48547}{2\sqrt{10}} = 1.18356$。两者都大致按 $k^{-1/2}$ 下降（@fig:sprs-stechkin）。
:::

::: figure fig:sprs-stechkin {fig=c6-sprs-stechkin width=0.62}
用$k$项近似$(1, \frac12, \dots, \frac1{1000})$的误差及@thm:sprs-stechkin的上界。两轴为对数坐标。点标记$k = 10$。
:::

如果我们知道衰减率，就能得到误差的速率。设按递减顺序排列的量满足$c_j \le C j^{-s}$，其中$s > \frac12$。则有$\sigma_k(x)^2 \le C^2 \int_k^\infty t^{-2s} \, dt$，因此$\sigma_k(x) \le C (2s - 1)^{-1/2} k^{1/2 - s}$。下一节将求出具有跳跃的函数的此类速率。

::: check chk:sprs-opening
1. 对于$x = (0, 3, 0, -4)$，$\lVert x \rVert_0$和$\sigma_1(x)$分别是什么？
2. 为什么排列$x$的各项后，$\sigma_k(x)$不变？
3. 设$\lVert x \rVert_1 = 6$。由@thm:sprs-stechkin，要使误差不超过$0.5$，需要多少项？
:::
