---
title: 消元的向后误差
---

解$H_8 x = b$，其中$H_8$是 8 阶希尔伯特矩阵，元素$1/(i + j - 1)$四舍五入到双精度，$b$是全 1 向量。带部分选主元的 LU 分解返回$\hat{x}$，相对误差约为$10^{-8}$：有一半的数字是错的。但残差很小。向后误差$\lVert b - H_8 \hat{x} \rVert_\infty / (\lVert H_8 \rVert_\infty \lVert \hat{x} \rVert_\infty + \lVert b \rVert_\infty)$约为$4 \cdot 10^{-18}$，小于$u$。所以$\hat{x}$是与存储的系统只差最后一个二进制位的精确解，丢失的数字来自条件数$\kappa_\infty(H_8) \approx 3.4 \cdot 10^{10}$，而不是算法。本节证明这是消元的一般行为，唯一可能破坏它的因素是增长因子。

## 威尔金森定理

我们用第 1 章的向后误差，采用@thm:dls-triangular-backward的分量形式。记$\lvert M \rvert$为$M$各元素绝对值组成的矩阵，矩阵不等式逐元素理解。

::: theorem thm:dls-wilkinson (高斯消元法的逆向误差) {lean="none: the proof is long: an induction on the steps of elimination in the standard model of this library"}
设$A$是$n \times n$矩阵，且$3nu < 1$，假设带行交换$P$的浮点消元一直进行到底，得到因子$\hat{L}$和$\hat{U}$。则
$$ \hat{L} \hat{U} = PA + \Delta A_1 , \qquad \lvert \Delta A_1 \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert . $$
若用前向代换和回代由$\hat{L}$和$\hat{U}$算出$\hat{x}$，则
$$ (A + \Delta A) \hat{x} = b , \qquad \lvert \Delta A \rvert \le \gamma_{3n} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert . $$ {#eq:dls-wilkinson}
:::

::: proof
行交换是精确的，因此我们可以假设先对 $A$ 进行了行交换，并证明 $PA$ 的结果，将其再次称为 $A$。固定 $(i, j)$ 与 $i \le j$。消去过程在步骤 $k = 1, \dots, i - 1$ 中将 $a_{ij}$ 由 $s_k = \operatorname{fl}(s_{k - 1} - \operatorname{fl}(\hat{l}_{ik} \hat{u}_{kj}))$ 变为 $s_0 = a_{ij}$，然后变为 $\hat{u}_{ij} = s_{i - 1}$，这是向前代入一个行的计算过程，不包含最终的除法步骤。@thm:dls-triangular-backward 的证明步骤给出
$$ a_{ij} = \sum_{k < i} \hat{l}_{ik} \hat{u}_{kj} (1 + \theta_{k}) + \hat{u}_{ij} (1 + \theta_{i}) , $$
其中每个$1 + \theta_k$是至多$n$个因子$1 + \delta$与$\lvert \delta \rvert \le u$的乘积，因此$\lvert \theta_k \rvert \le \gamma_n$由@lem:nla-gamma得出。对于$i > j$，该项在第$k < j$步被修改，然后进行除法：$\hat{l}_{ij} = \operatorname{fl}(s_{j - 1} / \hat{u}_{jj})$。这是一次完整的前向代入过程，同样的论证可得$a_{ij} = \sum_{k \le j} \hat{l}_{ik} \hat{u}_{kj} (1 + \theta_k)$与$\lvert \theta_k \rvert \le \gamma_n$。在两种情况下均有$(\hat{L} \hat{U})_{ij} - a_{ij} = -\sum_k \hat{l}_{ik} \hat{u}_{kj} \theta_k$，其大小至多为$\gamma_n (\lvert \hat{L} \rvert \lvert \hat{U} \rvert)_{ij}$。这证明了第一个命题。

对于求解，@thm:dls-triangular-backward给出$(\hat{L} + \Delta L) \hat{y} = Pb$和$(\hat{U} + \Delta U) \hat{x} = \hat{y}$，其中$\lvert \Delta L \rvert \le \gamma_n \lvert \hat{L} \rvert$，$\lvert \Delta U \rvert \le \gamma_n \lvert \hat{U} \rvert$。因此
$$ (\hat{L} + \Delta L)(\hat{U} + \Delta U) \hat{x} = (PA + \Delta A_1 + \hat{L} \Delta U + \Delta L \hat{U} + \Delta L \Delta U) \hat{x} = Pb . $$
四个误差项都由$(3 \gamma_n + \gamma_n^{2}) \lvert \hat{L} \rvert \lvert \hat{U} \rvert$界定。取$t = nu$，
$$ 3 \gamma_n + \gamma_n^{2} = \frac{3t - 2t^{2}}{(1 - t)^{2}} \le \frac{3t}{1 - 3t} = \gamma_{3n} , $$
因为交叉相乘得到$3t - 11t^{2} + 6t^{3} \le 3t - 6t^{2} + 3t^{3}$，即$3t^{3} \le 5t^{2}$，这对$t < 1$成立。乘以$P^{\mathsf T}$得到@eq:dls-wilkinson。
:::

该界用计算出的因子表示，因此它刻画的是这些因子中元素的大小。若$\lvert \hat{L} \rvert \lvert \hat{U} \rvert$的大小与$\lvert A \rvert$相当，则消元在最强意义下向后稳定。如果元素增大，该界也随之增大。这就是@sec:dls-pivoting中的增长因子。

::: corollary cor:dls-normwise (范数向后误差) {lean="none: the proof needs the backward error of Gaussian elimination, which this library has not stated yet"}
在部分主元选取下，@thm:dls-wilkinson的解满足$(A + \Delta A) \hat{x} = b$，其中
$$ \lVert \Delta A \rVert_\infty \le \gamma_{3n} \, n^{2} \rho_n \lVert A \rVert_\infty , $$
其中$\rho_n$是计算消元的增长因子。
:::

::: proof
部分主元选取给出$\lvert \hat{l}_{ij} \rvert \le 1$，因此$\lvert \hat{L} \rvert$的每一行元素之和至多为$n$。$\hat{U}$的每个元素都是消元过程中某个矩阵的元素，所以$\lvert \hat{u}_{ij} \rvert \le \rho_n \max \lvert a_{ij} \rvert \le \rho_n \lVert A \rVert_\infty$，且$\lvert \hat{U} \rvert$的每一行元素之和至多为$n \rho_n \lVert A \rVert_\infty$。$\infty$-范数是最大的行和，它对$M$和$\lvert M \rvert$相同，不随行的置换改变，并且具有次乘性。因此$\lVert \Delta A \rVert_\infty \le \gamma_{3n} \cdot n \cdot n \rho_n \lVert A \rVert_\infty$。
:::

因子$n^{2}$是最坏情况；长计算中的舍入误差往往相互抵消，实际中只要$\rho_n$很小，$\lVert \Delta A \rVert / \lVert A \rVert$通常只是$u$的较小倍数。真正的困难在于$\rho_n$，而@prop:dls-growth-bound表明它可能达到$2^{n - 1}$。

## 从向后误差到向前误差

向后误差界通过 A2 的扰动定理转化为向前误差界。把$E = \Delta A$和$e = 0$代入@thm:man-perturbation：
$$ \frac{\lVert \hat{x} - x \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{\kappa_\infty(A) \, \epsilon}{1 - \kappa_\infty(A) \, \epsilon} , \qquad \epsilon = \gamma_{3n} \, n^{2} \rho_n . $$
换句话说：向前误差$\lesssim$条件数$\times$向后误差。算法控制第二个因子；第一个因子属于问题本身，同一精度下的任何算法都无法消除它。

@fig:dls-backward展示了具有指定条件数的矩阵的两种误差。向后误差完全不依赖$\kappa$；向前误差与$\kappa$成正比。估计$\kappa u$是合理的：对于$\kappa \ge 10^{4}$，观测误差位于其下方三个数量级以内，且大多数位于一个数量级以内。

::: figure fig:dls-backward {fig=c1-dls-backward width=0.9}
带部分主元选取的 LU 分解对随机$20 \times 20$矩阵的向后误差（圆点）和向前误差（空心强调圆圈），其中$\kappa_2(A) = 1, 10, \dots, 10^{13}$，每个取值五个矩阵，两个坐标轴均以十的幂为刻度。所有矩阵的向后误差都低于$u \approx 1.1 \cdot 10^{-16}$。向前误差跟随虚线$\kappa u$：它保持在$20 \kappa u$以下，并且对于$\kappa \ge 10^{4}$高于$\kappa u / 10^{3}$。
:::

例：对于上面的$H_8$，$\kappa_\infty u \approx 3.4 \cdot 10^{10} \cdot 1.1 \cdot 10^{-16} \approx 3.8 \cdot 10^{-6}$，而观测到的误差$10^{-8}$在其下方。

非例：小残差不能说明误差小。对于$H_8$，残差处于舍入误差量级，而误差为$10^{-8}$。对于病态矩阵，残差只度量向后误差。要了解向前误差，需要估计$\kappa$，LAPACK 用$O(n^{2})$次浮点运算从因子计算出该估计 [@higham2002，第 15 章]。

::: pitfall pit:dls-residual
通过计算$b - A\hat{x}$并发现其很小来检查答案的程序，检查的是算法，而不是答案。应在解旁边报告条件数或其估计值。
:::

::: check chk:dls-backward
1. 为什么@thm:dls-wilkinson的界用$\lvert \hat{L} \rvert \lvert \hat{U} \rvert$表示，而不用$\lvert A \rvert$表示？
2. 一个方程组有$\kappa_\infty(A) = 10^{6}$和$\rho_n = 4$。在双精度下，带部分主元选取的 LU 分解大约能给出多少位正确数字？
3. 如果采用完全主元选取，@fig:dls-backward中的两个误差哪一个会改变？
:::
