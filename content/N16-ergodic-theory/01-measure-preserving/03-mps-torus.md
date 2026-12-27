---
title: 旋转与环面上的映射
---

环面 $\mathbb{T}^d$ 是立方体 $[0, 1)^d$，每个坐标都模 $1$ 相加；它的测度是勒贝格测度 $m$。当 $d = 1$ 时，它就是圆周 $\mathbb{T}$。这里 $A$ 是矩阵；在其余大多数章节中，它是一个集合。

::: example ex:mps-rotation (旋转与平移)
对于 $\alpha \in \mathbb{R}^d$，$\mathbb{T}^d$ 上的映射 $R_\alpha x = x + \alpha \bmod 1$ 是*平移*；对于 $d = 1$，它是*旋转* $\alpha$。它保持 $m$。要看出这一点，把 $\mathbb{T}^d$ 上的 $f \ge 0$ 延拓为 $\mathbb{R}^d$ 上的周期函数。这个函数在每个边长为 $1$ 的立方体上的积分都相同。所以 $\int f(x + \alpha) \, dx = \int f(x) \, dx$ 在 $[0, 1)^d$ 上成立。逆映射是 $R_{-\alpha}$，因此该系统可逆。
:::

矩阵可以把环面多次折叠到自身，这时上面的论证就不够了。我们改用傅里叶系数。对 $k \in \mathbb{Z}^d$，在 $\mathbb{T}^d$ 上定义 $e_k(x) = e^{2 \pi i \, k \cdot x}$。我们称这些函数为波。当 $k \ne 0$ 时，有 $\int e_k \, dm = 0$，因为对坐标 $x_j$ 在 $k_j \ne 0$ 上积分得到 $0$。

::: lemma lem:mps-fourier (傅里叶系数确定一个测度)
设 $\nu$ 是 $\mathbb{T}^d$ 的博雷尔集上的概率测度，并且满足：对每个 $k \in \mathbb{Z}^d$，当 $k \ne 0$ 时，有 $\int e_k \, d\nu = 0$。那么 $\nu = m$。波 $e_k$ 构成 $L^2(\mathbb{T}^d, m)$ 的一组标准正交基。
:::

::: proof
波的有限线性组合构成紧空间 $\mathbb{T}^d$ 上的连续函数代数。它包含常数，对复共轭封闭，并且能分离点。由 @thm:sw-complex 可知，它在最大模下对 $C(\mathbb{T}^d, \mathbb{C})$ 稠密。概率测度 $\nu$ 和 $m$ 对每个波给出相同积分，因此对每个线性组合也给出相同积分；再取一致极限，就对每个连续函数都给出相同积分。由 @thm:rmk-riesz 可知，它们相等。

这些波是标准正交的，因为 $e_k \overline{e_l} = e_{k - l}$。连续函数在 $L^2$ 中稠密（@thm:rmk-cc-dense），而最大模下的极限也是 $L^2$ 中的极限。因此，波的线性组合在 $L^2$ 中稠密。
:::

设 $A$ 是一个 $d \times d$ 的整数矩阵。若 $x \in \mathbb{R}^d$ 加上一个整数向量，则 $Ax$ 也加上一个整数向量。因此，从 $\mathbb{T}^d$ 到自身的映射 $T x = Ax \bmod 1$ 是良定义且连续的。它是 $A$ 的**环面自同态**。当 $d = 1$ 且 $A = (2)$ 时，它是二倍映射。

::: theorem thm:mps-toral (环面上的映射)
设$T$是$d \times d$阶整数矩阵$A$的环态内射。

1. $T$保持$m$完全成立当且仅当$\det A \ne 0$。
2. 若$\det A \ne 0$，系统$(\mathbb{T}^d, m, T)$可逆当且仅当$\lvert \det A \rvert = 1$。
:::

::: proof
1. 由$k \cdot Ax = A^{\mathsf T} k \cdot x$得
$$ e_k \circ T = e_{A^{\mathsf T} k} . $$ {#eq:mps-wave-toral}
设 $\det A \ne 0$ 和 $k \ne 0$。则 $A^{\mathsf T} k \ne 0$，因此 $\int e_k \, d(T_*m) = \int e_{A^{\mathsf T} k} \, dm = 0$。由 @lem:mps-fourier 知，像测度为 $m$。若 $\det A = 0$，则系统 $A^{\mathsf T} k = 0$ 有有理解 $k \ne 0$，其倍数为整数向量。对于此 $k$，有 $e_k \circ T = 1$。所以 $\int e_k \circ T \, dm = 1$，但 $\int e_k \, dm = 0$，且 $T$ 不保持 $m$。
2. 若$\lvert \det A \rvert = 1$，则根据代数余子式公式，该逆矩阵的元素均为整数。因此$x \mapsto A^{-1} x \bmod 1$有定义，且它是$T$的连续逆。令$\lvert \det A \rvert \ge 2$。矩阵$A^{-1}$的行列式为$1 / \det A$，不是整数。因此$A^{-1}$的一列$h$不是整数向量，而$Ah$是单位矩阵的一列。于是得$\mathbb{T}^d$中的$h \ne 0$，且对每个$x$都有$T(x + h) = T x$。若$X'$的测度为$1$，则$X' \cap (X' - h)$的测度亦然。对该集合中的一点$x$，$x$和$x + h$是$X'$中具有相同像的两个点。因此$T$在$X'$上不是一一的。
:::

::: example ex:mps-toral (一个原像和六个)
兰兰的@def:sst-cat-map的矩阵由行$(2, 1)$和$(1, 1)$构成，行列式为$1$。因此它保持$m$且可逆，每个点都有一个原像（@fig:mps-cat）。

矩阵$\operatorname{diag}(2, 3)$的行列式为$6$。它的映射保持$m$，且不可逆。$(u, v)$的原像为满足$i \in \{0, 1\}$和$j \in \{0, 1, 2\}$的点$\left( \frac{u + i}{2}, \frac{v + j}{3} \right)$。这些是$6$点。@exr:mps-det-preimages表明$T$每个值被取$\lvert \det A \rvert$次。
:::

::: figure fig:mps-cat {fig=n16-mps-cat width=0.95}
猫映射。左图：单位正方形在矩阵作用下的像，被整数网格切割成四块。右图：这四块模 $1$ 填满单位正方形，且每个点恰好被覆盖一次。
:::

::: check chk:mps-torus
1. 为什么@thm:mps-toral的元素必须是整数？
2. 对于哪些矩阵$A$，环映射是恒等映射？对于哪些矩阵是常数映射？
3. 计算猫映射 $T$的 $\int \cos(2 \pi (3x + 5y)) \, d(T_*m)$。
:::
