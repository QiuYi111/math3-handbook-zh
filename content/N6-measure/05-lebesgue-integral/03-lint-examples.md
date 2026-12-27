---
title: 和与点质量
---

积分的定义适用于每个测度空间，不只适用于直线。在集合$\mathbb{N} = \{1, 2, 3, \dots\}$上取计数测度，每个点的测度都是$1$。函数$a : \mathbb{N} \to [0, \infty]$是一个序列，其图像下的面积是一排宽度为$1$的竖条，如@fig:lint-counting所示。因此$a$的积分应当是级数$\sum a_n$的和。

::: figure fig:lint-counting {fig=n6-lint-counting width=0.8}
把序列$a_n = 1/n^2$看作$\mathbb{N}$上带计数测度的函数。每个点$n$带质量$1$，对$n \le 12$中的点，画成宽为$1$、高为$a_n$的竖条。所有竖条的总面积是$\sum a_n = \pi^2/6 \approx 1.645$。
:::

## 一个公式涵盖三种情形

回想@ex:salg-measure-examples上的测度$\mu = \sum_k w_k \delta_{x_k}$，其中点$x_k \in X$的权重为$w_k \ge 0$：它给集合$E$赋的总权重是$E$中所有点的权重之和$\sum_{k : x_k \in E} w_k$。

::: proposition prop:lint-counting (关于点质量的积分)
设$X$带有σ-代数$\mathcal{P}(X)$，设$x_1, x_2, \dots \in X$，设$w_1, w_2, \dots \ge 0$，并设$\mu = \sum_k w_k \delta_{x_k}$。则对每个$f : X \to [0, \infty]$
$$ \int f \, d\mu = \sum_k w_k \, f(x_k) . $$
特别是：

1. 对于$\mathbb{N}$上的计数测度，$\int a \, d\mu = \sum_{n=1}^\infty a_n$；
2. 对于狄拉克测度$\delta_x$，$\int f \, d\delta_x = f(x)$。
:::

::: proof
对于标准形式的简单$\varphi = \sum_i a_i \mathbf{1}_{A_i}$，集合$A_i$互不相交且覆盖$X$，所以
$$ \int \varphi \, d\mu = \sum_i a_i \sum_{k : x_k \in A_i} w_k = \sum_k w_k \, \varphi(x_k) . $$
现在设$\varphi_n$为$f$的阶梯函数（@thm:mfn-simple-approx）。由@thm:lint-simple-increasing，有$\int f \, d\mu = \lim_n \sum_k w_k \, \varphi_n(x_k)$。各项$b_{n,k} = w_k \varphi_n(x_k)$至少为$0$，随$n$增大，并趋于$w_k f(x_k)$。对这样的项，极限与求和可以交换，因为两者都是上确界：
$$ \lim_n \sum_k b_{n,k} = \sup_n \sup_K \sum_{k \le K} b_{n,k} = \sup_K \sup_n \sum_{k \le K} b_{n,k} = \sup_K \sum_{k \le K} w_k f(x_k) . $$
最后一步用到了：有限个收敛序列之和收敛于各极限之和。右边是$\sum_k w_k f(x_k)$。$\mathbb{N}$上的计数测度是$x_k = k$且$w_k = 1$的情形，而$\delta_x$是只有一个点、权重为$1$的情形。
:::

这里每个σ-代数都是$\mathcal{P}(X)$，所以每个函数都可测。对于非负项级数，@thm:lint-additive是规则$\sum (a_n + b_n) = \sum a_n + \sum b_n$，而@thm:lint-simple-increasing包含了$\sum a_n$的部分和达到其和这一事实：当所有$a_n$都有限时，取$\varphi_N = a \mathbf{1}_{\{1, \dots, N\}}$。

## 例子

设$\mu = \sum_{k \ge 1} 2^{-k} \delta_k$在$\mathbb{N}$上。这是一个概率，因为$\sum 2^{-k} = 1$。它是抛一枚均匀硬币直到首次出现正面时的投掷次数的分布。由@prop:lint-counting，
$$ \int x \, d\mu(x) = \sum_{k=1}^\infty k \, 2^{-k} = 2 , \qquad \int x^2 \, d\mu(x) = \sum_{k=1}^\infty k^2 \, 2^{-k} = 6 . $$
第一个是等待正面的平均等待时间。函数$x \mapsto 2^x$的积分是$\sum_k 2^k 2^{-k} = \infty$。

点质量可以和勒贝格测度相加。对于$\mathbb{R}$的博雷尔集上的$\mu = m + 3\delta_0$，由@def:lint-simple-integral可知，每个简单函数都有$\int \varphi \, d\mu = \int \varphi \, dm + 3 \varphi(0)$。主要引理把这一点推广到每个可测函数$f \ge 0$：
$$ \int f \, d(m + 3 \delta_0) = \int f \, dm + 3 f(0) . $$
对$f = \mathbf{1}_{[0, 1]}$，它是$1 + 3 = 4$。求和、区间上的积分以及点处的值，是同一个积分的三种情形。正因如此，概率论才能用一个公式处理离散分布、有密度的分布以及两者的混合。

::: check chk:lint-examples
1. 对$f(n) = 1/(n(n + 1))$和$\mathbb{N}$上的计数测度$\mu$，计算$\int f \, d\mu$。
2. 计算$\int (x^2 + 1) \, d(\delta_1 + \delta_2)$。
3. 设$\mu$为$\mathbb{R}$上的计数测度、σ-代数为$\mathcal{P}(\mathbb{R})$。证明：当$f > 0$在不可数多个点成立时，$\int f \, d\mu = \infty$。
:::
