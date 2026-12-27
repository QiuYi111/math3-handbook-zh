---
title: 半直积
---

A3 构造了两个抽象群的半直积。这里的新内容是：它的光滑版本、它的李代数，以及四个将在全书后面反复出现的群。

平面的运动是形如 $x \mapsto Rx + b$ 的映射，其中 $R \in O(2)$，$b \in \mathbb{R}^2$。先做 $x \mapsto R'x + b'$，再做 $x \mapsto Rx + b$，就得到 $x \mapsto RR'x + (b + Rb')$。旋转作用于平移（@fig:gliea-semidirect）。

::: definition def:gliea-semidirect (李群的半直积) {lean="none: Mathlib has the semidirect product of groups, but not of Lie groups"}
设 $N$ 和 $H$ 是李群。对每个 $h \in H$，设 $\alpha_h$ 是 $N$ 的自同构，满足 $\alpha_{hh'} = \alpha_h \circ \alpha_{h'}$，使得 $(h, n) \mapsto \alpha_h(n)$ 是光滑的。李群的**半直积 $N \rtimes H$**是流形 $N \times H$，其乘法为
$$ (n, h)(n', h') = \big( n \, \alpha_h(n'), \, hh' \big) . $$ {#eq:gliea-semidirect}
:::

A3 验证了群的各条公理（@thm:sdp-semidirect-group）。乘法是光滑的，$(n, h)^{-1} = (\alpha_{h^{-1}}(n^{-1}), h^{-1})$ 也是光滑的。$(n, e)$ 中的元素构成一个闭正规子群，$(e, h)$ 中的元素构成一个闭子群，并且
$$ (e, h)(n, e)(e, h)^{-1} = (\alpha_h(n), e) . $$ {#eq:gliea-conjugation}

::: figure fig:gliea-semidirect {fig=g12-gliea-semidirect width=0.95}
平面运动的两种表示：以有序对 $(b, R)$ 表示，并给出它们的乘积。原点处的旗标标记单位运动。运动 $(b, R)$ 先将旗标旋转 $R$，再将其底端移到 $b$。乘积 $(b, R)(b', R')$ 将底端移到 $b + Rb'$：第二次平移被旋转了 $R$。
:::

微分 $a_h = d(\alpha_h)_e$ 是 $N$ 的李代数 $\mathfrak{n}$ 的自同构，满足 $a_{hh'} = a_h a_{h'}$。映射 $h \mapsto a_hY$ 是光滑的：$a_hY$ 是映射 $(h, n) \mapsto \alpha_h(n)$ 的微分在 $(h, e)$ 上的向量 $(0, Y)$ 处取的值（@prop:tgt-global-differential）。因此 $a \colon H \to GL(\mathfrak{n})$ 是李群同态。令 $\delta = da_e \colon \mathfrak{h} \to \mathfrak{gl}(\mathfrak{n})$。

::: proposition prop:gliea-semidirect-algebra (半直积的李代数) {lean="none: Mathlib has no semidirect product of Lie algebras"}
每个 $\delta(A)$ 都是 $\mathfrak{n}$ 的导子。$N \rtimes H$ 的李代数是 $\mathfrak{n} \oplus \mathfrak{h}$，其括号为
$$ [(X, A), (Y, B)] = \big( [X, Y] + \delta(A)Y - \delta(B)X, \; [A, B] \big) . $$ {#eq:gliea-semidirect-bracket}
:::

::: proof
将 $h = \exp(tA)$ 代入 $a_h[X, Y] = [a_hX, a_hY]$。在 $t = 0$ 处求导得到 $\delta(A)[X, Y] = [\delta(A)X, Y] + [X, \delta(A)Y]$。所以 $\delta(A)$ 是导子。

包含映射 $n \mapsto (n, e)$ 和 $h \mapsto (e, h)$ 都是同态。因此当 $A = B = 0$ 或 $X = Y = 0$ 时，该公式成立。剩下只需证明 $[(0, A), (Y, 0)] = (\delta(A)Y, 0)$。

我们在 $(n, h)$ 处计算左不变向量场。由于 $(n, h)(e, \exp tA) = (n, h\exp tA)$，$(0, A)$ 的向量场是 $(0, A^L)$。由于 $(n, h)(\exp tY, e) = (n\alpha_h(\exp tY), h)$，$(Y, 0)$ 的向量场是 $\big( (a_hY)^L(n), 0 \big)$。选取 $\mathfrak{n}$ 的一组基 $Y_i$，并写出 $a_hY = \sum_i c_i(h) Y_i$。则第二个向量场是 $\sum_i c_i(h) W_i$，其中 $W_i$ 是向量场 $(Y_i^L(n), 0)$。向量场 $(0, A^L)$ 与 $W_i$ 作用在不同的因子上，因此由 @eq:vff-bracket-coordinates 可知它们的括号为 $0$。由 @thm:vff-bracket-jacobi 的第3部分，$(0, A^L)$ 与 $\sum_i c_iW_i$ 的括号为 $\sum_i (A^Lc_i) W_i$。在 $(e, e)$ 处，这等于
$$ \sum_i \frac{d}{dt}\Big|_{t=0} c_i(\exp tA) \, Y_i = \frac{d}{dt}\Big|_{t=0} a_{\exp tA}Y = \delta(A)Y . $$
:::

如果$N$是向量空间$V$，且$H$通过同态$H \to GL(V)$作用，则$\alpha_h$是线性的，$\mathfrak{n} = V$具有括号$0$，且$\delta(A)$是$A$在$V$上的作用。

## 四组

**$\mathbb{R}^n$ 的运动。** $E(n) = \mathbb{R}^n \rtimes O(n)$ 的维数是 $n + n(n-1)/2$。它是 $\mathbb{R}^n$ 上所有保持距离的映射构成的群：这样的映射若满足 $f(0) = 0$，就保持标量积，因此把 $\sum x_ie_i$ 映射到 $\sum x_if(e_i)$，并且是正交的。对于 $n = 2$，设 $P_1, P_2$ 为平移，$\Theta$ 为旋转的生成元。则 $[\Theta, P_1] = P_2$、$[\Theta, P_2] = -P_1$ 和 $[P_1, P_2] = 0$。

**满足 $a > 0$ 的映射 $x \mapsto ax + b$。** 这是 $\mathbb{R} \rtimes \mathbb{R}_{>0}$，其中 $a$ 通过乘以 $a$ 作用于 $\mathbb{R}$。与 G4 中一样，我们以尺度在前的顺序写 $(a, b)$，其中 $(a, b)$ 是矩阵 $\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$。李代数的基为 $v_1$（尺度）和 $v_2$（平移），满足 $[v_1, v_2] = v_2$。@fig:gliea-axb 画出了它的向量场。

::: figure fig:gliea-axb {fig=g12-gliea-axb width=1.0}
半平面$a > 0$上的映射群$ax + b$，其中$b$向右，$a$向上。(a) 左不变场$v_1^L = a \, \partial_a$和$v_2^L = a \, \partial_b$的长度随$a$增大。(b) 右不变场是$v_1^R = a \, \partial_a + b \, \partial_b$和$v_2^R = \partial_b$。在标记点$e = (1, 0)$处，两对场相同。
:::

**庞加莱群。** 设$\mathbb{R}^{1,3}$为$\mathbb{R}^4$，带有形式$I_{1,3}$和坐标$x_0$（时间）、$x_1, x_2, x_3$。**庞加莱群**是$\mathbb{R}^{1,3} \rtimes O(1, 3)$，维数为$4 + 6 = 10$。有些书用这个名称指它的恒等连通分支。

**海森堡群。** **海森堡群**$\mathrm{Heis}$是$\mathbb{R}^3$与
$$ (x, y, z)(x', y', z') = (x + x', \, y + y', \, z + z' + xy') , $$ {#eq:gliea-heisenberg}
后者的乘积，由矩阵$\begin{pmatrix} 1 & x & z \\ 0 & 1 & y \\ 0 & 0 & 1 \end{pmatrix}$给出。它同构于$\mathbb{R}^2 \rtimes \mathbb{R}$，其中$x$按$\alpha_x(y, z) = (y, z + xy)$作用。它的李代数是A9（@def:lalg-heisenberg）的$\mathfrak{n}_3$，三个基向量满足$[x, y] = z$。

::: example ex:gliea-poincare (一个速度提升与一个平移)
设$P_0, \dots, P_3$为沿$\mathbb{R}^{1,3}$各坐标轴的平移。速度提升$B_s$在坐标$x_0, x_1$下，对角元素为$\cosh s$，非对角元素为$\sinh s$。它的生成元$K_1$把$e_0$映到$e_1$，把$e_1$映到$e_0$。因此@eq:gliea-semidirect-bracket给出
$$ [K_1, P_1] = P_0 , \qquad [K_1, P_0] = P_1 . $$
设$T_c$为沿$c$的平移。在群中，@eq:gliea-conjugation给出$B_sT_{e_1}B_s^{-1} = T_c$，其中$c = (\sinh s, \cosh s, 0, 0)$。速度提升把一个空间位移变成一个带有时间分量的位移。在物理中，$P_1$表示沿$x_1$方向的动量，$P_0$表示能量。所以速度提升与动量的括号运算给出能量。
:::

::: check chk:gliea-semidirect
1. 求$E(n)$中的$(b, R)^{-1}$。
2. 对于哪些作用$\alpha$，$N \rtimes H$作为群乘积$N \times H$，以恒等映射为同构？
3. 使用@eq:gliea-semidirect-bracket计算$[(b, A), (b', A')]$在$E(n)$的李代数中的值。
:::
