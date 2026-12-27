---
title: 经典代数
---

## 迹为零的矩阵

::: definition def:lalg-classical (经典李代数)
设$V$是数域$k$上的维数为$n$的向量空间。

1. **一般线性李代数** $\mathfrak{gl}(V)$是线性映射 $V \to V$的空间，配备括号 $[x, y] = xy - yx$。其矩阵形式为 $\mathfrak{gl}_n$，即在 $k$上的$n \times n$矩阵，配备相同的括号。
2. **特殊线性李代数** $\mathfrak{sl}_n$是$x \in \mathfrak{gl}_n$的空间，具有$\operatorname{tr} x = 0$。
3. 设$\beta$是定义在$V$上的非退化双线性形式。若$\beta$是对称的，则**正交李代数**$\mathfrak{so}(V, \beta)$是满足$x \in \mathfrak{gl}(V)$且对所有$v, w \in V$都有$\beta(xv, w) + \beta(v, xw) = 0$的向量空间。若$\beta$是反对称的，则相同的条件定义了**辛李代数**$\mathfrak{sp}(V, \beta)$。
:::

::: lean def:lalg-classical
:::

由@prop:lalg-associative、$\mathfrak{gl}(V)$和$\mathfrak{gl}_n$可知，$\mathfrak{sl}_n$是李代数。对于@def:trace，其迹具有$\operatorname{tr}(xy) = \operatorname{tr}(yx)$，因此$\operatorname{tr}[x, y] = 0$。对于形式而言，若$x$和$y$满足该条件，则$\beta(xyv, w) = -\beta(yv, xw) = \beta(v, yxw)$，同样地，$\beta(yxv, w) = \beta(v, xyw)$成立。相减得：$\beta([x, y]v, w) = -\beta(v, [x, y]w)$，这是$[x, y]$的条件。

矩阵单位 $E_{ij}$ 构成 $\mathfrak{gl}_n$ 的一组基，其中 $E_{ij} E_{kl} = \delta_{jk} E_{il}$ 和
$$ [E_{ij}, E_{kl}] = \delta_{jk} E_{il} - \delta_{li} E_{kj} . $$ {#eq:lalg-matrix-units}
对于$n = 2$，矩阵$e$、$h$、$f$属于@eq:lalg-efh，构成$\mathfrak{sl}_2$的一个基，其中
$$ [h, e] = 2e, \qquad [h, f] = -2f, \qquad [e, f] = h . $$ {#eq:lalg-sl2-table}
(@fig:lalg-sl2-table). 第2章基于这三个规则构建出$\mathfrak{sl}_2$的所有表示。

::: figure fig:lalg-sl2-table {fig=a9-lalg-sl2-table width=0.7}
$\mathfrak{sl}_2$的括号表排成三角形：$h$把$e$缩放$2$倍，把$f$缩放$-2$倍，并且$[e, f] = h$。右表列出$[x, y]$，在同一行注明$x$。
:::

## 保持形式的矩阵

设 $\beta$ 在 $V$（@def:form-matrix）基下具有矩阵 $S$。则 $\beta(v, w) = v^{\mathsf T} S w$ 对于坐标列 $v$ 和 $w$，且 @def:lalg-classical 的条件可表示为 $x^{\mathsf T} S + S x = 0$ 对于矩阵 $x$。由于 $S^{\mathsf T} = \pm S$，这说明 $(Sx)^{\mathsf T} = x^{\mathsf T} S^{\mathsf T} = \pm x^{\mathsf T} S = \mp S x$。因此，当 $\beta$ 对称时，$x \mapsto Sx$ 是从代数到反对称矩阵的线性双射；当 $\beta$ 为交替时，是到对称矩阵的线性双射。对于 $S = I_n$，条件为 $x^{\mathsf T} = -x$，我们记 $\mathfrak{so}_n$ 为反对称 $n \times n$ 矩阵。对于矩阵
$$ J_n = \begin{bmatrix} 0 & I_n \\ -I_n & 0 \end{bmatrix} $$
在A2的标准交错形式（@thm:form-symplectic-basis）中，我们对具有$x^{\mathsf T} J_n + J_n x = 0$的$2n \times 2n$矩阵写成$\mathfrak{sp}_{2n}$。

::: proposition prop:lalg-classical-dimensions (经典代数的维数) {lean="none: this library has only the dimension of the algebra of all matrices, not of the other classical algebras"}
在任意域上，$\dim \mathfrak{gl}_n = n^2$和$\dim \mathfrak{sl}_n = n^2 - 1$，以及$\mathfrak{sp}(V, \beta)$在$\dim V = 2m$时维数为$m(2m + 1)$。若$k$的特征不是$2$，则$\mathfrak{so}(V, \beta)$在$\dim V = n$时维数为$n(n - 1)/2$。
:::

::: proof
由矩阵单位得$\dim \mathfrak{gl}_n = n^2$。迹映射$\mathfrak{gl}_n$满射到$k$，因此其核$\mathfrak{sl}_n$的维数为$n^2 - 1$。

由命题前的说明，$\mathfrak{sp}(V, \beta)$的维数等于$2m(2m + 1)/2 = m(2m + 1)$，即对称的$2m \times 2m$矩阵空间的维数。当特征不为$2$时，反对称矩阵的对角元为零，因此$\mathfrak{so}(V, \beta)$的维数为$n(n - 1)/2$。
:::

设$x$的两行是$(a, b)$和$(c, d)$。$J_1 x$的两行是$(c, d)$和$(-a, -b)$，它恰好在$d = -a$时对称。所以$\mathfrak{sp}_2 = \mathfrak{sl}_2$。

::: example ex:lalg-block-shapes (分块形状)
将一个$2n \times 2n$矩阵按块写成$x = \begin{bmatrix} A & B \\ C & D \end{bmatrix}$，共分为$n \times n$个块。然后$J_n x = \begin{bmatrix} C & D \\ -A & -B \end{bmatrix}$。这矩阵是对称的当且仅当$B^{\mathsf T} = B$、$C^{\mathsf T} = C$和$D = -A^{\mathsf T}$。所以
$$ \mathfrak{sp}_{2n} = \left\{ \begin{bmatrix} A & B \\ C & -A^{\mathsf T} \end{bmatrix} : B^{\mathsf T} = B, \ C^{\mathsf T} = C \right\} . $$
计数为$n^2 + n(n + 1) = n(2n + 1)$。对于矩阵为$S = \begin{bmatrix} 0 & I_n \\ I_n & 0 \end{bmatrix}$的对称形式，同样的计算给出$Sx = \begin{bmatrix} C & D \\ A & B \end{bmatrix}$。它恰好是斜对称的，当且仅当$B$和$C$是斜对称的，且$D = -A^{\mathsf T}$；在特征不为$2$时，这样得到维数$n^2 + n(n - 1) = 2n(2n - 1)/2$（@fig:lalg-classical-shapes）。
:::

::: figure fig:lalg-classical-shapes {fig=a9-lalg-classical-shapes width=0.95}
$n = 3$的块状结构：$S$的正交代数（左图），其角块为反对称块；$\mathfrak{sp}_6$（右图），其角块为对称块。自由项用阴影表示，由其他项决定的项为白色，强制为零的项标注为$0$。
:::

若$S' = P^{\mathsf T} S P$，则$x \mapsto P^{-1} x P$将$S$的代数同构于$S'$的代数，并保持括号。在$\mathbb{C}$上，每一个非退化的对称形式都有一个正交基（@thm:form-orthogonal-basis）。将其中每个$v$除以其在$(v, v)$上的值的平方根，可使其成为正交归一的，因此上述$S$的代数是$\mathfrak{so}_{2n}(\mathbb{C})$的一个复本。

## 三角矩阵与海森堡代数

上三角$n \times n$矩阵构成一个李代数$\mathfrak{b}_n$，严格上三角矩阵构成$\mathfrak{n}_n$。$\mathfrak{b}_n$中的每一个括号都位于$\mathfrak{n}_n$中。

::: definition def:lalg-heisenberg (海森堡李代数) {lean="none: Mathlib has no Heisenberg Lie algebra in v4.36.0"}
**海森堡李代数** 在 $k$ 上是具有基 $x, y, z$ 和括号 $[x, y] = z, [x, z] = 0, [y, z] = 0$ 的李代数。
:::

由@prop:lalg-jacobi-basis可知，只需一个测试：$[x, [y, z]] + [y, [z, x]] + [z, [x, y]] = [z, z] = 0$。代数部分$\mathfrak{n}_3$：由@eq:lalg-matrix-units，$x = E_{12}$，$y = E_{23}$和$z = E_{13}$满足$[E_{12}, E_{23}] = E_{13}$，$[E_{12}, E_{13}] = 0$和$[E_{23}, E_{13}] = 0$（@fig:lalg-heisenberg）。

::: figure fig:lalg-heisenberg {fig=a9-lalg-heisenberg width=0.8}
海森堡代数表示为$\mathfrak{n}_3$，其中$x = E_{12}$、$y = E_{23}$和$z = E_{13}$位于对角线以上。箭头指示非零括号$[x, y] = z$。
:::

## 旋转与叉积

在$\mathbb{R}$上，@eq:lalg-l-matrices的矩阵$L_1$、$L_2$、$L_3$构成$\mathfrak{so}_3$的一组基。对$\mathbf{v} = (v_1, v_2, v_3)$，令
$$ \hat{\mathbf{v}} = v_1 L_1 + v_2 L_2 + v_3 L_3 = \begin{bmatrix} 0 & -v_3 & v_2 \\ v_3 & 0 & -v_1 \\ -v_2 & v_1 & 0 \end{bmatrix} . $$ {#eq:lalg-hat}

::: proposition prop:lalg-so3-cross ($\mathfrak{so}_3$是叉积) {lean="none: this library has only that the map keeps the bracket, not that it is a bijection onto the skew-symmetric matrices"}
映射 $\mathbf{v} \mapsto \hat{\mathbf{v}}$ 是一个线性双射 $\mathbb{R}^3 \to \mathfrak{so}_3$。对所有 $\mathbf{v}, \mathbf{w} \in \mathbb{R}^3$，
$$ \hat{\mathbf{v}} \mathbf{w} = \mathbf{v} \times \mathbf{w} \qquad \text{and} \qquad \widehat{\mathbf{v} \times \mathbf{w}} = [\hat{\mathbf{v}}, \hat{\mathbf{w}}] . $$
所以带叉积的 $\mathbb{R}^3$ 与实李代数 $\mathfrak{so}_3$ 同构。
:::

::: proof
这个映射是线性的，并且是双射，因为$L_1$、$L_2$、$L_3$构成一组基。$\hat{\mathbf{v}} \mathbf{w}$的元素是$v_2 w_3 - v_3 w_2$、$v_3 w_1 - v_1 w_3$和$v_1 w_2 - v_2 w_1$，即@def:cross-product中$\mathbf{v} \times \mathbf{w}$的元素。

最后一条规则的两边都是双线性且交错的，因此只需验证它在$(\mathbf{e}_1, \mathbf{e}_2)$、$(\mathbf{e}_2, \mathbf{e}_3)$、$(\mathbf{e}_3, \mathbf{e}_1)$这对上成立。由于$\hat{\mathbf{e}}_i = L_i$，第1.1节及@eq:lalg-cross-basis给出$\widehat{\mathbf{e}_1 \times \mathbf{e}_2} = L_3 = [L_1, L_2]$，其余两对同样可得。
:::

@exr:lalg-so3-cross给出了另一种证明。这解释了初始图形：两个微小旋转的括号等于关于它们轴的叉积的微小旋转。

::: check chk:lalg-classical
1. 写出$\mathfrak{so}_4$的一个基，并将其维度与@prop:lalg-classical-dimensions核对。
2. 计算$\mathfrak{gl}_3$中的$[E_{13}, E_{32}]$和$[E_{13}, E_{31}]$，使用@eq:lalg-matrix-units。
3. 求 $\hat{\mathbf{v}}$ 的值，代入 $\mathbf{v} = (1, 2, 3)$，并验证 $\hat{\mathbf{v}} \mathbf{v} = \mathbf{0}$。
:::
