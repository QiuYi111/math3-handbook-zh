---
title: 联合
---

联合$\bar d$的想法，即把两个过程并排放在一起，适用于任意两个系统。它把寻找因子映射的问题变成了在紧致空间中寻找一个点的问题。

::: definition def:orn-joining (联合)
设$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$是系统。**系统的联合**是$X \times Y$上的概率测度$\lambda$，它在$T \times S$下不变，且对所有$B \in \mathcal{B}$和$C \in \mathcal{C}$有$\lambda(B \times Y) = \mu(B)$和$\lambda(X \times C) = \nu(C)$。用$J(\mu, \nu)$表示所有联合的集合，用$J_e(\mu, \nu)$表示对$T \times S$遍历的联合的集合。
:::

所以联合是保持时间的耦合。在@fig:orn-joining的左右两端各有一个极端情形。

*独立情形。* 乘积$\mu \times \nu$是一个联合。$X$的点对$Y$的点没有任何说明。

*图的情形。* 设$\varphi$是从$X$到$Y$的因子映射。测度$\lambda_\varphi = (\mathrm{id} \times \varphi)_*\mu$是一个联合，且$\lambda_\varphi(B \times C) = \mu(B \cap \varphi^{-1}C)$。这里$X$的点决定了$Y$的点。反之，设$\lambda$是一个联合，$\varphi$是可测映射，满足对$\lambda$-几乎处处的$(x, y)$有$y = \varphi(x)$。则$\varphi$是因子映射，且$\lambda = \lambda_\varphi$（@exr:orn-graph）。若此外$x = \psi(y)$几乎必然成立，则$\varphi$是同构，其逆映射为$\psi$。

所以我们把同构看作一个从两边看都落在图上的联合。

::: figure fig:orn-joining {fig=n16-orn-joining width=0.95 panels=3}
$(\frac12, \frac12)$的移位与其自身的三个联合。每条轴显示二进制数字为$x_0, x_1, \dots$或$y_0, y_1, \dots$的数。左：乘积。右：恒等映射的图。中：在每个位置$x_i = y_i$以概率$0.9$独立出现。质量小于最大质量千分之一的方格留白。
:::

## 联合空间

从现在起，所说的系统是$X = A^{\mathbb{Z}}$和$Y = B^{\mathbb{Z}}$上具有有限字母表的不变测度$\mu$和$\nu$的移位。联合就是$(A \times B)^{\mathbb{Z}}$上移位的不变测度。集合$J(\mu, \nu)$包含$\mu \times \nu$，并且是凸集。关于像的条件是圆柱集测度的方程，而圆柱集既开又闭。所以$J(\mu, \nu)$在@prop:uqe-set的紧度量空间中是闭的，它本身也是紧度量空间。

::: proposition prop:orn-ergodic-joinings (遍历联合)
设$\mu$和$\nu$分别是$A^{\mathbb{Z}}$和$B^{\mathbb{Z}}$上移位的遍历测度。

1. 遍历联合是$J(\mu, \nu)$的端点。
2. $J_e(\mu, \nu)$是$J(\mu, \nu)$的可数多个开子集的交。
3. 若$\nu$是弱混合的，则$\mu \times \nu$是遍历联合。
:::

::: proof
*第1部分。* 由@thm:uqe-extreme，遍历联合是所有不变测度集合的端点，所以属于较小的集合$J(\mu, \nu)$。现在设$\lambda$是一个不遍历的联合，设$E$是不变集，满足$0 < \lambda(E) < 1$。则$\lambda = \lambda(E)\lambda_1 + (1 - \lambda(E))\lambda_2$，其中$\lambda_1$和$\lambda_2$是条件不变测度$\lambda(\,\cdot \mid E)$和$\lambda(\,\cdot \mid E^c)$。它们在$A^{\mathbb{Z}}$上的像是不变的，并以相同权重取$\mu$为平均。由于$\mu$是遍历的，它是端点，所以两个像都是$\mu$。同样，它们在$B^{\mathbb{Z}}$上的像都是$\nu$。所以$\lambda_1 \ne \lambda_2$是联合，而$\lambda$不是端点。

*第2部分。* 设$C_1, C_2, \dots$是$(A \times B)^{\mathbb{Z}}$的圆柱集。对于联合$\lambda$，令
$$ I_{j,n}(\lambda) = \int \Big( \frac1n \sum_{k=0}^{n-1} 1_{C_j} \circ \sigma^k - \lambda(C_j) \Big)^2 d\lambda = \frac{1}{n^2} \sum_{k, l = 0}^{n-1} \lambda(\sigma^{-k}C_j \cap \sigma^{-l}C_j) - \lambda(C_j)^2 . $$
这是$\lambda$的连续函数。由@thm:bkh-von-neumann，当$n \to \infty$时，它趋于$\lVert P 1_{C_j} - \lambda(C_j) \rVert^2$，其中$P$是$L^2(\lambda)$在不变函数上的投影。若$\lambda$是遍历的，这些极限是$0$。若它们全为$0$，则对$1_{C_j}$的线性包中的所有$f$，有$Pf = \int f \, d\lambda$。这个线性包在$L^2(\lambda)$中稠密，所以每个不变函数都是常数，从而$\lambda$是遍历的。反之，$kn$项的平均是$k$个函数$\frac1n \sum_{m<n} 1_{C_j} \circ \sigma^{m + in}$的平均，其中$0 \le i < k$。由三角不等式$I_{j,kn}(\lambda) \le I_{j,n}(\lambda)$，而$k \to \infty$表明极限至多为$I_{j,n}(\lambda)$，对每个$n$都是如此。所以，若这些数能任意接近$0$，则极限是$0$。因此$J_e(\mu, \nu)$是对$j, m \ge 1$取交集所得的$\bigcup_{n \ge 1} \{ \lambda : I_{j,n}(\lambda) < \frac1m \}$这些开集之交。

*第3部分。* 这是@thm:wmx-forms中从（1）到（4）的那一步。
:::

伯努利移位由@thm:wmx-mixing-examples知是混合的，因而也是弱混合的。所以第3部分对$\nu = q^{\mathbb{Z}}$成立，其中$q$是任意分布。

## 这个空间上的熵

当过程弱收敛时，极限的熵可能大于熵的极限（@exr:kse-not-continuous）。它不可能更小。

::: lemma lem:orn-usc (熵是上半连续的)
设$C$是有限字母表，$\lambda_j \to \lambda$是$C^{\mathbb{Z}}$上移位的不变测度。则$\limsup_j h_{\lambda_j}(\sigma) \le h_\lambda(\sigma)$。
:::

::: proof
设$\xi$是按位置$0$的符号给出的划分。由@thm:kse-kolmogorov-sinai和@prop:kse-rate的第1部分，$h_\lambda(\sigma)$是所有满足$n \ge 1$的数$\frac1n H_\lambda(\xi_0^{n-1})$的下确界。对固定的$n$，数$H_\lambda(\xi_0^{n-1})$是有限多个圆柱集测度的连续函数，所以它对$\lambda$连续。因此对每个$n$有$\limsup_j h_{\lambda_j}(\sigma) \le \frac1n H_\lambda(\xi_0^{n-1})$。对$n$取下确界。
:::

所以熵至少为$h_\lambda(\sigma) \ge c$的联合对每个$c$构成闭集。联合至少包含每一方的熵，因为每一方都是因子，至多为$h_\mu(\sigma) + h_\nu(\sigma)$。乘积达到上界。图上的联合熵为$h_\mu(\sigma)$，这是可能的最小值。

::: check chk:orn-joinings
1. 设$X$和$Y$都是只有一个点的系统。$J(\mu, \nu)$是什么？
2. 设$T$是标准空间上一个无原子的遍历系统。举出$T$与自身的无穷多个联合。
3. 计算@fig:orn-joining中中间联合的熵，单位是比特。
:::
