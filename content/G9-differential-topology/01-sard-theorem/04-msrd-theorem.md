---
title: 定理
---

::: theorem thm:msrd-morse-sard (莫尔斯-萨德定理 {lean="none: Mathlib 仅包含等维情况的定理 (MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero})"}
设$M$和$N$是分别具有维数$m$和$n$的光滑流形。设$f \colon M \to N$是类$C^k$的映射，其中整数$k \geq \max(m - n + 1, 1)$。则$f$的临界值集合在$N$中测度为零。
:::

这是**莫尔斯-萨德定理**。A. P. 莫尔斯证明了函数的情形，萨德证明了任意$n$的情形 [@morse1939; @sard1942]。在维数较小的情形，该定理需要以下光滑性条件。

| $m$ | $n = 1$ | $n = 2$ | $n = 3$ |
| --- | --- | --- | --- |
| $1$ | $C^1$ | $C^1$ | $C^1$ |
| $2$ | $C^2$ | $C^1$ | $C^1$ |
| $3$ | $C^3$ | $C^2$ | $C^1$ |
| $4$ | $C^4$ | $C^3$ | $C^2$ |

在临界点处，$df_p$的秩可以是满足$r \leq m$的任意数$r < n$。我们从$r = 0$开始，再把其他秩的情形化归到这一情形。

## 秩为零的点

::: proposition prop:msrd-rank-zero (微分等于零的点) {lean="none: Mathlib has no theorem of Morse and Sard for different dimensions"}
设$m \geq n \geq 1$和$k \geq m - n + 1$。设$U \subseteq \mathbb{R}^m$是开集，$f \colon U \to \mathbb{R}^n$属于类$C^k$，并设$A$为满足$Df(p) = 0$的点$p \in U$组成的集合。则$f(A)$的测度为零。
:::

::: proof
偏导数$\partial_j f^i$属于类$C^{k-1}$，并在$A$上恒为零。对$A$和数$k - 1 \geq 0$应用@lem:msrd-flat。可数集$A_0$的像是可数的。设$A_i$为另一块，其$C^1$嵌入$\psi \colon B \to U$是从维数为$d \leq m$的球出发的嵌入。设$\varepsilon > 0$。对于有限多个函数$\partial_j f^i$，存在一个如@eq:msrd-flat中的$\delta > 0$。设$x, y \in B$，满足$\psi(y) \in A_i$和$|x - y| < \delta$。我们像@eq:msrd-flat-integral中那样，对$f$的每个分量，沿从$y$到$x$的线段积分。这得到
$$ |f(\psi(x)) - f(\psi(y))| \leq c \, \varepsilon |x - y|^k , $$ {#eq:msrd-rank-zero}
其中常数$c$只依赖于$m$、$n$和$\psi$。因此，映射$f \circ \psi$在有界集$E = \psi^{-1}(A_i) \subseteq \mathbb{R}^d$上满足@lem:msrd-cubes的假设，指数为$k$。我们有
$$ kn - m \geq (m - n + 1)n - m = (m - n)(n - 1) \geq 0 . $$ {#eq:msrd-order}
所以$kn \geq m \geq d$，从而$f(A_i) = (f \circ \psi)(E)$的测度为零。部分有可数多个。
:::

当$n = 1$时，集合$A$包含所有临界点，于是定理对函数得证。

## 更高秩的点

::: proof
@thm:msrd-morse-sard的证明。在秩为$r$的点处，我们把$f$的$r$个分量取作坐标并固定它们。于是在每个切片上秩为$0$，@prop:msrd-rank-zero适用。

若$M$为空或$n = 0$，则没有临界点。若$m < n$，则$f(M)$的测度为零，正如我们在@sec:msrd-small-sets中所见。因此设$m \geq n \geq 1$。$M$的坐标图经$f$后落在$N$的坐标图中，这样的坐标图可数个就能覆盖$M$。因此可以假设$M = U$在$\mathbb{R}^m$中是开集，且$N = \mathbb{R}^n$。

对$0 \leq r < n$，设$S_r$为$U$中$Df$的秩恰好为$r$的点组成的集合。临界点是这些集合的并。由@prop:msrd-rank-zero，集合$f(S_0)$的测度为零。设$1 \leq r < n$和$p \in S_r$。对$\mathbb{R}^m$和$\mathbb{R}^n$中的坐标作置换后，满足$1 \leq i, j \leq r$的矩阵$(\partial_j f^i(p))$是可逆的。映射
$$ \eta(x) = \bigl( f^1(x), \dots, f^r(x), x^{r+1}, \dots, x^m \bigr) $$
属于$C^k$类，在$p$处的导数可逆。因此，它把$p$的一个邻域$V$双射地映为开集$V'$，其反函数也属于$C^k$类（@thm:inverse-function，@rem:inv-ck）。把$V'$中的点写成$(u, v)$，其中$u \in \mathbb{R}^r$，$v \in \mathbb{R}^{m-r}$。于是
$$ f \circ \eta^{-1}(u, v) = \bigl( u, g(u, v) \bigr) , \qquad D(f \circ \eta^{-1}) = \begin{pmatrix} 1 & 0 \\ \ast & D_v g \end{pmatrix} , $$ {#eq:msrd-normal-form}
其中$g \colon V' \to \mathbb{R}^{n-r}$属于$C^k$类。该矩阵的秩等于$r$加上$D_v g$的秩。因此，集合$T = \eta(S_r \cap V)$由方程$D_v g = 0$给出。它在$V'$中是闭的。

因此$T$是可数个紧集的并集，$f(S_r \cap V) = (f \circ \eta^{-1})(T)$也是如此。固定$u \in \mathbb{R}^r$。$f(S_r \cap V)$在$u$处的切片是取值为$g(u, v)$的所有$(u, v) \in T$。这些是映射$g(u, \cdot)$在导数为$0$的点处的取值。该映射从$\mathbb{R}^{m-r}$的一个开集映射到$\mathbb{R}^{n-r}$，且
$$ k \geq m - n + 1 = (m - r) - (n - r) + 1 , \qquad m - r \geq n - r \geq 1 . $$
由@prop:msrd-rank-zero可知，这条切片的测度为零。由@lem:msrd-slices可知，集合$f(S_r \cap V)$的测度为零。可数多个集合$V$覆盖了$S_r$，所以$f(S_r)$的测度为零。
:::

::: example ex:msrd-cusp (平面上的一个尖点)
设$f(x, y) = (x, \, y^3 - 3xy)$。它有形式@eq:msrd-normal-form，其中$u = x$，$g(x, y) = y^3 - 3xy$。导数$\partial_y g = 3y^2 - 3x$在抛物线$x = y^2$上为$0$。所以临界点构成一条光滑曲线，临界值是这些点：
$$ f(y^2, y) = (y^2, \, -2y^3) . $$
它们构成一条曲线，在原点处有尖点（@fig:msrd-cusp）。点$(a, b)$的原像个数等于方程$y^3 - 3ay = b$的实根个数：当$b^2 < 4a^3$时有三个，当$b^2 > 4a^3$时有一个。当$b^2 = 4a^3$时有两个，但原点处只有一个。
:::

::: figure fig:msrd-cusp {fig=g9-msrd-cusp width=0.95}
映射$(x, y) \mapsto (x, y^3 - 3xy)$。(a) $(x, y)$平面中临界点构成的抛物线。(b) 临界值。尖点内的点有三个原像，尖点外的点有一个原像。数字表示原像的个数。
:::

当$n \geq 1$时，该定理给出许多正则值，但这样的值可能没有原像。

::: check chk:msrd-theorem
1. 定理对行列式$\mathbb{R}^{3 \times 3} \to \mathbb{R}$需要多少阶导数？对从$\mathbb{R}^9$到$\mathbb{R}^8$的映射呢？
2. 在哪个步骤中，证明使用了$T$是可数个紧集的并集这一事实？
3. 计算映射@ex:msrd-cusp在原点处的$df$的秩。其他临界点处的秩是多少？
4. 设$f \colon \mathbb{R}^3 \to \mathbb{R}^2$属于$C^2$类。在秩为$0$的点处，指数$k - 1$中的哪一个会进入@lem:msrd-flat？$kn - m$有多大？
:::
