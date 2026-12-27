---
title: 正定核
---

特征的内积得到的格拉姆矩阵是半正定的。本节把这一性质作为定义，给出由旧核构造新核的规则，并证明高斯核具有这一性质。@sec:krn-rkhs证明这一性质也是充分的：每个这样的函数都是某个特征映射的内积。

## 定义

在整节中，$\mathcal{X}$是一个非空集合，即可能的数据点的集合。通常$\mathcal{X} = \mathbb{R}^p$，但它也可以是字符串集合或图集合。

::: definition def:krn-kernel (正定核)
一个函数$k \colon \mathcal{X} \times \mathcal{X} \to \mathbb{R}$在$\mathcal{X}$上是**正定核**，当且仅当$k(x, y) = k(y, x)$对所有$x, y$成立，且对于每一个$n \ge 1$以及所有点$x_1, \dots, x_n \in \mathcal{X}$，以$K_{ij} = k(x_i, x_j)$为元素的Gram矩阵$K \in \mathbb{R}^{n \times n}$是半正定的（@def:positive-semidefinite）。也就是说，对所有$c \in \mathbb{R}^n$，
$$ c^{\mathsf T} K c = \sum_{i = 1}^n \sum_{j = 1}^n c_i c_j \, k(x_i, x_j) \ge 0 . $$ {#eq:krn-psd}
:::

::: lean def:krn-kernel
:::

这个名字是历史上的叫法。格拉姆矩阵只需要是半正定的，有些作者把同一概念称为半正定核。取$n = 1$时，定义给出$k(x, x) \ge 0$。取$n = 2$时，矩阵的行列式非负，于是得到$k(x, y)^2 \le k(x, x) \, k(y, y)$，这就是核的柯西-施瓦茨不等式。

并非每个对称函数都是核。平方距离$k(x, y) = \lVert x - y \rVert^2$在两个点处（其中$d = \lVert x - y \rVert^2 > 0$）的格拉姆矩阵为$\begin{pmatrix} 0 & d \\ d & 0 \end{pmatrix}$。它的行列式是$-d^2 < 0$，所以它有一个负特征值。

## 由旧核构造新核

基本例子是特征的内积。其余结果都由它通过和、乘积和极限得到。乘积情形要用到舒尔关于两个同阶矩阵逐项乘积$(A \circ B)_{ij} = A_{ij} B_{ij}$的定理。

::: theorem thm:krn-schur (舒尔乘积定理)
如果$A, B \in \mathbb{R}^{n \times n}$是半正定的，则$A \circ B$也是半正定的。
:::

::: proof
由谱定理（@thm:spectral-real），$B = \sum_{l = 1}^n \mu_l v_l v_l^{\mathsf T}$，其中特征值$\mu_l \ge 0$、特征向量$v_l$是标准正交的。于是$B_{ij} = \sum_l \mu_l v_{li} v_{lj}$，并且对每个$c \in \mathbb{R}^n$，
$$ c^{\mathsf T} (A \circ B) c = \sum_{l = 1}^n \mu_l \sum_{i, j} (c_i v_{li}) A_{ij} (c_j v_{lj}) = \sum_{l = 1}^n \mu_l \, (c \circ v_l)^{\mathsf T} A \, (c \circ v_l) \ge 0 , $$
因为每个$\mu_l \ge 0$都成立，而且$A$的每个二次型都非负。
:::

::: lean thm:krn-schur
:::

::: proposition prop:krn-closure (核的规则)
设$k_1$和$k_2$是定义在$\mathcal{X}$上的正定核。

1. 若$\varphi$将$\mathcal{X}$映射到内积空间$V$，则$k(x, y) = \langle \varphi(x), \varphi(y) \rangle$是正定核。
2. 对于$a, b \ge 0$，函数$a k_1 + b k_2$是正定核。
3. 乘积$k_1(x, y) \, k_2(x, y)$是正定核。
4. 若正定核$k_m$在每一对点$(x, y)$上收敛于$k(x, y)$，则$k$为正定核。
5. 若$q(t) = \sum_m a_m t^m$是所有$a_m \ge 0$的多项式，则$q(k_1(x, y))$是正定核，$\exp(k_1(x, y))$也是正定核。
6. 对于每个函数$f \colon \mathcal{X} \to \mathbb{R}$，函数$f(x) \, k_1(x, y) \, f(y)$是一个正定核。
:::

::: proof
各部分中的对称性都很容易验证。固定点$x_1, \dots, x_n$和向量$c \in \mathbb{R}^n$，令$K_1$和$K_2$分别是$k_1$和$k_2$的格拉姆矩阵。

1. $\sum_{i, j} c_i c_j \langle \varphi(x_i), \varphi(x_j) \rangle = \big\lVert \sum_i c_i \varphi(x_i) \big\rVert^2 \ge 0$，这里用到内积对每个变元的线性。
2. $c^{\mathsf T} (a K_1 + b K_2) c = a \, c^{\mathsf T} K_1 c + b \, c^{\mathsf T} K_2 c \ge 0$.
3. 乘积的格拉姆矩阵是$K_1 \circ K_2$，由@thm:krn-schur知它是半正定的。
4. 每个二次型$\sum_{i, j} c_i c_j k_m(x_i, x_j)$都大于等于0，而大于等于0的数列的极限也大于等于0。
5. 常数函数1是核，由第1部分，取$\varphi(x) = 1 \in \mathbb{R}$。由第3部分和归纳法，每个幂$k_1^m$都是核；再由第2部分，$q(k_1)$也是核。$\exp(t) = \sum_m t^m / m!$的部分和系数非负，并且在每个$t$处收敛，所以由第4部分得到$\exp(k_1)$。
6. 设$F$为对角矩阵，其对角元为$f(x_i)$。格拉姆矩阵为$F K_1 F$，且$c^{\mathsf T} F K_1 F c = (F c)^{\mathsf T} K_1 (F c) \ge 0$。
:::

::: lean prop:krn-closure
:::

由第1部分及$\varphi(x) = x$可知，线性核$\langle x, y \rangle$在$\mathbb{R}^p$上是正定的。其格拉姆矩阵是第1章中的格拉姆矩阵$X X^{\mathsf T}$（@def:dmx-gram）。由第2部分和第5部分可知，多项式核$(\langle x, y \rangle + r)^d$对$r \ge 0$和每个次数$d$都是正定的。当$r = 0$且$d = 2$时，它是平面上的特征$(x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$的内积，如@exr:krn-square-features所示。

## 高斯核

对于宽度$\sigma > 0$，$\mathbb{R}^p$上的**高斯核**为
$$ k(x, y) = \exp\Big( -\frac{\lVert x - y \rVert^2}{2 \sigma^2} \Big) . $$ {#eq:krn-gaussian}
它只取决于两点间的距离。当$x = y$时，其值为1；两点相距越远，其值越接近0，变化尺度为$\sigma$。

::: proposition prop:krn-gaussian (高斯核是正定的)
对于每一个$\sigma > 0$，高斯核@eq:krn-gaussian是定义在$\mathbb{R}^p$上的正定核。
:::

::: proof
展开平方得$\lVert x - y \rVert^2 = \lVert x \rVert^2 - 2 \langle x, y \rangle + \lVert y \rVert^2$。于是
$$ k(x, y) = f(x) \, \exp\Big( \frac{\langle x, y \rangle}{\sigma^2} \Big) \, f(y) , \qquad f(x) = \exp\Big( -\frac{\lVert x \rVert^2}{2 \sigma^2} \Big) . $$
函数$\langle x, y \rangle / \sigma^2$是线性核的正倍数，所以由@prop:krn-closure的第1部分和第2部分可知，它是一个核。它的指数函数由第5部分可知是核，而因子$f(x)$和$f(y)$根据第6部分使其仍为核。
:::

::: lean prop:krn-gaussian
:::

该证明给出一个无穷维的特征映射。指数级数中每个次数$m$对应一项$\langle x, y \rangle^m / (\sigma^{2m} m!)$，它是$m$次单项式的内积，其权重随次数迅速下降。

@fig:krn-kernels画出了直线上三个核的函数$k(\cdot, y)$。线性函数的和$\sum_i \alpha_i k(\cdot, x_i)$仍是线性的，而多个峰的和几乎可以取任何形状。这就是高斯核能拟合曲线边界和曲线趋势的原因。

::: figure fig:krn-kernels {fig=c5-krn-kernels width=0.95}
函数 $x \mapsto k(x, y)$ 到 $[-2, 2]$ 对应于 $y = -1$、$0.5$ 和 $1$。 (a) 线性核 $xy$。 (b) 多项式核 $(1 + xy)^2$，在 $x = 0$ 处等于 1。曲线 $y = -1$ 和 $y = 1$ 在一端达到 9。 (c) 高度为 1、中心在 $y$ 的高斯核，形状为一个峰值。
:::

## 宽度

宽度决定了什么算作“接近”。对于高斯核的特征映射$\varphi$，$k(x, x) = 1$把特征映射到单位球面上，且
$$ \lVert \varphi(x) - \varphi(y) \rVert^2 = k(x, x) + k(y, y) - 2 k(x, y) = 2 - 2 k(x, y) . $$
距离远小于$\sigma$的两个点具有相近的特征。距离远大于$\sigma$的两个点具有几乎正交的特征。

@fig:krn-gram给出了模拟环上40个点的格拉姆矩阵在三种宽度下的情形。当$\sigma \to 0$时，它趋于单位矩阵；当$\sigma \to \infty$时，它趋于全1矩阵。这两个极限都不包含数据的信息。有用的宽度介于组内距离与组间距离之间。

::: figure fig:krn-gram {fig=c5-krn-gram width=0.95}
模拟环上40个点（每环20个，按角度排序）的高斯格拉姆矩阵，宽度为$\sigma = 0.3$、1和3。当矩阵元素接近1时单元格为深色，接近0时为白色。（a）$\sigma = 0.3$：沿对角线有一条带状区域，环之间的所有元素都小于$10^{-4}$。（b）$\sigma = 1$：内环形成一个比环间元素更深的块，环间最大元素为0.285。（c）$\sigma = 3$：环间所有元素都不小于0.377。
:::

::: check chk:krn-kernels
1. 证明在点 1 和点 2 处，$k(x, y) = \min(x, y)$在$\{1, 2\}$上的Gram矩阵是半正定的。
2. $k(x, y) = \langle x, y \rangle - 1$是$\mathbb{R}^p$上的正定核吗？试取一个点。
3. 对于宽度为$\sigma$的高斯核，$k(x, y) = 1/2$发生在什么距离处？
:::
