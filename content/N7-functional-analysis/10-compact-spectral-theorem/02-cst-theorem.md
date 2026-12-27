---
title: 谱定理
---

本节中$H \ne \{0\}$，且$T \in B(H)$是紧自伴算子，所以对一切$x, y \in H$都有$\langle x, T y \rangle = \langle T x, y \rangle$。因此对每个$x$，$\langle x, T x \rangle$是实数。证明分四步。

## 第一步：模最大的特征值

对于对称矩阵，$\langle x, A x \rangle$在单位球上的最大值和最小值都是特征值，并分别在特征向量处取到。@fig:cst-quadratic-form展示了这一点，其中
$$ A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix} , \qquad \langle x, A x \rangle = 1 + 2 \sin 2\theta \quad \text{for } x = (\cos\theta, \sin\theta) . $$
最大值$3$在$\theta = \pi/4$处取到，对应的特征向量是$(1, 1)/\sqrt2$；最小值$-1$在$\theta = 3\pi/4$处取到，对应的特征向量是$(-1, 1)/\sqrt2$。因此$\lVert A \rVert = 3$，它是特征值的模的最大者。

::: figure fig:cst-quadratic-form {fig=n7-cst-quadratic-form width=0.95}
对称矩阵$A$的两行是$(1, 2)$和$(2, 1)$。左图：单位圆及它在$A$下的像，即一个椭圆，其轴沿特征向量方向（箭头）。右图：当$x = (\cos\theta, \sin\theta)$、$0 \le \theta \le \pi$时，$\langle x, A x \rangle$的取值，标出了它的极值点（圆点）。
:::

在无限维空间中，$|\langle x, T x \rangle|$的上确界未必被取到。$T$的紧性则给出对应的特征向量。

::: proposition prop:cst-norm-eigenvalue (模最大的特征值)
设$T \in B(H)$为紧自伴算子。则$\lVert T \rVert$或$-\lVert T \rVert$是$T$的特征值。
:::

::: proof
若$T = 0$，则每个$x \ne 0$都是$0 = \lVert T \rVert$的特征向量。设$T \ne 0$。由@prop:sptr-numerical-norm可知，存在单位向量$x_n$满足$|\langle x_n, T x_n \rangle| \to \lVert T \rVert$。其证明仅使用平行四边形法则和$\langle x, T y \rangle = \langle T x, y \rangle$，因此也适用于实数标量。数值$\langle x_n, T x_n \rangle$为实数，故存在一个子列收敛于$\mu = \lVert T \rVert$或收敛于$\mu = -\lVert T \rVert$。保留该子列。然后
$$ \lVert T x_n - \mu x_n \rVert^2 = \lVert T x_n \rVert^2 - 2 \mu \langle x_n, T x_n \rangle + \mu^2 \le 2 \mu^2 - 2 \mu \langle x_n, T x_n \rangle \to 0 . $$
由于$T$是紧集且$(x_n)$是有界的，因此存在一个进一步的子列满足$T x_{n_k} \to y$。同样地，$\mu x_{n_k} \to y$也成立，所以$\lVert y \rVert = |\mu| > 0$。由连续性可知，$T y = \lim T(\mu x_{n_k}) = \mu y$。因此，$\mu$是一个特征值，对应的特征向量为$y$。
:::

::: lean prop:cst-norm-eigenvalue
:::

对于$K$，该命题给出@exr:bop-k-norm的特征值$\lVert K \rVert = 1/\pi^2$。对复数标量，还有另一条途径。由@thm:sptr-self-adjoint，$W(T)$的两个端点都属于$\sigma(T)$；再由@prop:sptr-numerical-norm，模较大的那个是$\lVert T \rVert$或$-\lVert T \rVert$。对于$T \ne 0$，@thm:fred-spectrum的第1部分说明它是特征值。

## 第二步：不变补空间

::: proposition prop:cst-invariant (不变正交补空间)
设$T \in B(H)$为自伴算子，且$E \subseteq H$为一个子空间，满足$T(E) \subseteq E$。则$T(E^\perp) \subseteq E^\perp$。若此外$T$是紧算子，则$T$在闭子空间$E^\perp$上的限制是希尔伯特空间$E^\perp$上的紧自伴算子。
:::

::: proof
设$y \in E^\perp$和$x \in E$。则$T x \in E$，所以$\langle x, T y \rangle = \langle T x, y \rangle = 0$。因此$T y \in E^\perp$。$T$在$E^\perp$上的限制$S$对$x, y \in E^\perp$满足$\langle x, S y \rangle = \langle S x, y \rangle$，所以它是自伴的。$E^\perp$的单位球包含在$H$的单位球中，所以它在$S$下的像在$H$中相对紧。由于$E^\perp$是闭的，这个像的闭包包含在$E^\perp$中，并且在其中是紧的。
:::

::: lean prop:cst-invariant
:::

## 第三步：一列特征向量

设$\mu_1$为@prop:cst-norm-eigenvalue的特征值，满足$|\mu_1| = \lVert T \rVert$，并设$e_1$为其单位特征向量。若$\mu_1 = 0$，则$T = 0$，我们就停止。否则令$H_1 = \{ e_1 \}^\perp$。$e_1$的张成空间是不变子空间，因此由@prop:cst-invariant可知，$T$在$H_1$上的限制$T_1$是紧的且自伴。对$T_1$应用@prop:cst-norm-eigenvalue。这就得到一个单位向量$e_2 \in H_1$，满足$T e_2 = \mu_2 e_2$和$|\mu_2| = \lVert T_1 \rVert \le |\mu_1|$。

继续以同样的方式。经过$n$步后，我们得到正交归一的特征向量$e_1, \dots, e_n$，其中
$$ T e_k = \mu_k e_k , \qquad |\mu_k| = \lVert T_{k-1} \rVert , \qquad |\mu_1| \ge |\mu_2| \ge \cdots \ge |\mu_n| > 0 , $$
其中$T_k$是$T$在$H_k = \{ e_1, \dots, e_k \}^\perp$上的限制，且$T_0 = T$。当$T_n = 0$或$H_n = \{0\}$时，过程停止；否则它会给出一个无穷正交序列。于是$\mu_n \to 0$。事实上，对于$n \ne m$，
$$ \lVert T e_n - T e_m \rVert^2 = \lVert \mu_n e_n - \mu_m e_m \rVert^2 = \mu_n^2 + \mu_m^2 . $$
序列$(T e_n)$有收敛的子列，因为$T$是紧的。沿该子列，左边趋于$0$，所以沿该子列有$\mu_n^2 \to 0$。由于$|\mu_n|$递减，故$\mu_n \to 0$。

## 第4步：展开

::: theorem thm:cst-spectral (紧自伴算子的谱定理)
设$H$为$\mathbb{R}$或$\mathbb{C}$上的希尔伯特空间，并设$T \in B(H)$是紧的且自伴。存在一个在$H$中的正交序列$(e_n)$（有限或无限），以及实数$\mu_n \ne 0$，满足$T e_n = \mu_n e_n$和$|\mu_1| \ge |\mu_2| \ge \cdots$，使得：

1. 如果该序列是无限序列，则$\mu_n \to 0$；
2. 对每一个$x \in H$，
$$ T x = \sum_{n} \mu_n \langle e_n, x \rangle \, e_n ; $$ {#eq:cst-expansion}
3. $H$是$\ker T$与$e_n$的闭张成空间的正交和；
4. $T$的每个特征值$\mu \ne 0$都等于某个$\mu_n$，且其特征空间由满足$\mu_n = \mu$的有限多个$e_n$张成。
:::

::: proof
取步骤3中的$e_n$和$\mu_n$。第1部分已在步骤3中证明。对于第2部分，令$x \in H$，并令
$$ y_N = x - \sum_{n \le N} \langle e_n, x \rangle \, e_n . $$
则$y_N \in H_N$，并且由贝塞尔不等式得$\lVert y_N \rVert \le \lVert x \rVert$。由于$T e_n = \mu_n e_n$，
$$ \Big\lVert T x - \sum_{n \le N} \mu_n \langle e_n, x \rangle \, e_n \Big\rVert = \lVert T y_N \rVert \le \lVert T_N \rVert \, \lVert y_N \rVert \le \lVert T_N \rVert \, \lVert x \rVert . $$
如果序列在$N$处停止，则$T_N = 0$或$H_N = \{0\}$，且右边为$0$。否则$\lVert T_N \rVert = |\mu_{N+1}| \to 0$。这就证明了@eq:cst-expansion。

对于第3部分，令$P x = \sum_n \langle e_n, x \rangle e_n$，它是到$e_n$的闭张成空间$E$上的正交投影（将@thm:hilb-parseval应用在$E$上）。由@eq:cst-expansion及$T$的连续性，得$T(x - P x) = T x - \sum_n \mu_n \langle e_n, x \rangle e_n = 0$。因此$x = P x + (x - P x)$，其中$x - P x \in \ker T$。反之，每个$z \in \ker T$都与$E$正交，因为$\langle e_n, z \rangle = \langle T e_n, z \rangle / \mu_n = \langle e_n, T z \rangle / \mu_n = 0$。

对于第4部分，令$T x = \mu x$且$\mu \ne 0$。则由@eq:cst-expansion，$x = T x / \mu$属于$E$，并且@eq:cst-expansion与$e_m$的内积给出$(\mu_m - \mu) \langle e_m, x \rangle = 0$。因此$x$是满足$\mu_m = \mu$的有限多个$e_m$的线性组合。
:::

::: lean thm:cst-spectral
:::

这就是**紧自伴算子的谱定理**。它不需要假设$H$可分。序列$(\mu_n)$把每个非零特征值列出的次数等于其特征空间的维数，而该维数是有限的。这再次给出@thm:fred-spectrum的第1部分和第2部分，现在对实标量也有了证明。@fig:cst-steps按四个步骤展示了$\mathbb{R}^3$中的情形。

::: figure fig:cst-steps {fig=n7-cst-steps width=0.5}
对称$3 \times 3$矩阵的四个步骤。特征向量$e_1$，包含$e_2$的不变平面$H_1 = \{e_1\}^\perp$（阴影），以及$e_3$所在的直线$H_2 = \{e_1, e_2\}^\perp$（虚线）。
:::

::: corollary cor:cst-eigenbasis (一组完整的特征向量系统)
设$H$是可分的，且$T \in B(H)$是紧且自伴的。则$H$具有$T$的可数完备正交归一系特征向量。若$\ker T = \{0\}$，则@thm:cst-spectral的$e_n$构成这样的系。
:::

::: proof
闭子空间$\ker T$可分，因此由@thm:hilb-separable可知它有一个可数完备正交归一系。它的向量都是$0$的特征向量。它们与$e_n$一起构成一个正交归一系，且由@thm:cst-spectral的第3部分可知它是完备的。
:::

::: lean cor:cst-eigenbasis
:::

## 再次回到正弦函数

对于$K$，特征向量是$e_n = \sqrt2 \sin(n \pi x)$的倍数，且$\ker K = \{0\}$。设$K f = 0$，并设$u$属于$C^2$类且满足$u(0) = u(1) = 0$。则$u = K(-u'')$，所以$\langle u, f \rangle = \langle -u'', K f \rangle = 0$，且这些$u$是稠密的。因此由@cor:cst-eigenbasis和@thm:cst-spectral的第4部分可知，$e_n$构成$L^2[0, 1]$的一个完备正交归一系。在这个基下，$K$是对角矩阵，对角元为$1/(n^2 \pi^2)$，正如第3章所预告的，并且对每个$f \in L^2[0, 1]$，@eq:cst-string-expansion成立。

@thm:cst-spectral兑现了A2第9章和14.6节、以及N3第10章中给出的结论。

::: check chk:cst-theorem
1. 设$T$是作用于$\ell^2$上的对角算子$T x = (x_1, x_2/2, x_3/3, \ldots)$。求@thm:cst-spectral的$\mu_n$和$e_n$。
2. 设$T$是紧的且自伴，满足$\lVert T \rVert = 1$，并假设$1$不是特征值。@prop:cst-norm-eigenvalue给出了什么？
3. 设$u$为单位向量，$T x = \langle u, x \rangle u - \langle v, x \rangle v$，其中$v \perp u$为单位向量。求$\ker T$及展开式@eq:cst-expansion。
:::
