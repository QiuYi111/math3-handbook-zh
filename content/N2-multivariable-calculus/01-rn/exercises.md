---
title: 练习
---

::: exercise exr:rn-norms-practice {level=1}
设$\mathbf{x} = (1, -2, 0, 2)$和$\mathbf{y} = (3, 0, -1, 1)$是$\mathbb{R}^4$中的向量。

1. 计算$\lVert \mathbf{x} \rVert$、$\lVert \mathbf{x} \rVert_1$和$\lVert \mathbf{x} \rVert_\infty$，并对$\mathbf{y}$计算同样的三个量。
2. 计算距离$d(\mathbf{x}, \mathbf{y})$，以及$\mathbf{x}$与$\mathbf{y}$在1-范数和最大范数下的距离。
3. 计算 $\mathbf{x} \cdot \mathbf{y}$，以及 $\mathbf{x}$ 与 $\mathbf{y}$ 之间的夹角。
:::

::: exercise exr:rn-cauchy-schwarz-practice {level=1}
1. 验证$\mathbf{x} = (2, 1, -2)$和$\mathbf{y} = (1, 3, 1)$的柯西-施瓦茨不等式。
2. 在球面 $x^2 + y^2 + z^2 = 1$上，求 $x + 2y + 2z$的最大值及其取得的点。
3. 证明对所有实数$a$、$b$和$c$，均有$(a + b + c)^2 \le 3(a^2 + b^2 + c^2)$。
:::

::: exercise exr:rn-lines-planes {level=1}
1. 写出经过$(1, 2, 3)$和$(2, 0, 4)$的直线的参数方程。判断它是否与平面$x + y + z = 3$和平面$2x + y + z = 3$相交，并求出交点。
2. 求过点$(1, 1, 0)$、$(0, 1, 1)$和$(1, 0, 1)$的平面的法向量方程。
3. 求原点到$\mathbb{R}^5$中超平面$x_1 - x_2 + 2x_3 - 3x_4 + x_5 = 8$的距离，以及垂足。
:::

::: exercise exr:rn-unit-spheres {level=1}
1. 在平面上画出集合$\lVert \mathbf{x} \rVert_1 = 2$、$\lVert \mathbf{x} \rVert = 2$和$\lVert \mathbf{x} \rVert_\infty = 2$，并绘制成一幅图。
2. 画出平面中到$(1, 1)$的最大范数距离不超过$\tfrac12$的所有点。
3. $\mathbb{R}^2$中的哪些点具有$\lVert \mathbf{x} \rVert_\infty = \lVert \mathbf{x} \rVert$？
:::

::: exercise exr:rn-operator-practice {level=1}
对每个矩阵，先计算算子范数的上下界@eq:rn-entry-bounds，再计算范数。

1. $\begin{bmatrix} 0 & 2 \\ -3 & 0 \end{bmatrix}$. 求它将 $\mathbf{e}_1$ 和 $\mathbf{e}_2$ 映射到何处。
2. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$.
3. $1 \times 3$矩阵$\begin{bmatrix} 1 & 2 & 2 \end{bmatrix}$。
:::

::: exercise exr:rn-reverse-triangle {level=2}
设$\nu$是$\mathbb{R}^n$上的一个范数。

1. 证明对所有$\mathbf{x}$和$\mathbf{y}$，反三角不等式$|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le \nu(\mathbf{x} - \mathbf{y})$都成立。
2. 推导出若$\nu(\mathbf{x}_k - \mathbf{a}) \to 0$，则$\nu(\mathbf{x}_k) \to \nu(\mathbf{a})$。
3. 对于欧几里得范数，找出所有$\mathbf{x}$和$\mathbf{y}$，使得第1部分成立等式。
:::

::: exercise exr:rn-diagonal-norm {level=2}
1. 设$D$是对角矩阵$n \times n$，其对角元为$d_1, \dots, d_n$。证明$\lVert D \rVert = \max_i |d_i|$，没有奇异值。
2. 证明：对每个正交矩阵$\lVert Q \rVert = 1$，有$Q$；对每个$n \times m$矩阵$A$，有$\lVert QA \rVert = \lVert A \rVert$。
3. 推导当 $Q$ 为正交矩阵且 $D$ 为对角矩阵时，$Q D$ 的算子范数。
:::

::: exercise exr:rn-is-it-a-norm {level=2}
决定下列哪些函数在$\mathbb{R}^2$上是范数。证明范数的规则，或说明哪个规则不成立。

1. $\nu(x, y) = 2|x| + 3|y|$.
2. $\nu(x, y) = \sqrt{x^2 + 4y^2}$.
3. $\nu(x, y) = |x - y|$.
4. $\nu(x, y) = \big(\sqrt{|x|} + \sqrt{|y|}\big)^2$.
5. $\nu(x, y) = \max(|x|, |x + y|)$.
:::

::: exercise exr:rn-norm-constants {level=2}
1. 求平面范数$\nu(x, y) = \sqrt{x^2 + 4y^2}$的最佳常数$c$和$C$，使$c \lVert \mathbf{x} \rVert \le \nu(\mathbf{x}) \le C \lVert \mathbf{x} \rVert$成立。画出两个单位球。
2. 证明对$\mathbb{R}^n$中的每个$\mathbf{x}$，$\lVert \mathbf{x} \rVert_1 \le n \lVert \mathbf{x} \rVert_\infty$都成立，并且常数$n$不能再减小。
3. $\mathbb{R}^n$中哪些$\mathbf{x}$满足$\lVert \mathbf{x} \rVert_1 = \sqrt n \, \lVert \mathbf{x} \rVert$？
:::

::: exercise exr:rn-distance-sets {level=2}
1. 设$\mathbf{p}$和$\mathbf{q}$是$\mathbb{R}^n$上的两个不同点。证明具有$d(\mathbf{x}, \mathbf{p}) = d(\mathbf{x}, \mathbf{q})$的点$\mathbf{x}$构成一个超平面，并给出该超平面的法向量及其上的一点。
2. 求两个平行超平面$\mathbf{a} \cdot \mathbf{x} = b_1$与$\mathbf{a} \cdot \mathbf{x} = b_2$之间的距离，即第一个超平面上的点与第二个超平面上的点之间的最小距离。
:::

::: exercise exr:rn-operator-compute {level=2 compute=true}
编写一个程序，来估计$A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$的算子范数。对满足$k = 0, 1, \dots, m - 1$的单位向量$\mathbf{u}_k = (\cos(\pi k/m), \sin(\pi k/m))$计算$\lVert A\mathbf{u}_k \rVert$，并取其中的最大值。

1. 打印$m = 4, 16, 64, 256$的估计值，并将它与$A$的特征值给出的精确值作比较。
2. 为什么角度从 0 到 $\pi$就足够了，而不是从 0 到 $2\pi$？
3. 证明估计误差按$1/m^2$衰减，而不是按$1/m$衰减。将$\lVert A\mathbf{u} \rVert^2$写成角度的函数，并考察它在最大值附近的情况。
:::

::: exercise exr:rn-max-row-sum {level=3}
$\mathbb{R}^n$上的范数$\nu$与$\mathbb{R}^m$上的范数$\mu$，给出$m \times n$矩阵的算子范数$\lVert A \rVert_{\nu, \mu} = \sup \{ \mu(A\mathbf{x}) : \nu(\mathbf{x}) \le 1 \}$。

1. 证明：两侧都用最大范数时，算子范数是最大的行和：$\lVert A \rVert_{\infty, \infty} = \max_i \sum_j |a_{ij}|$。
2. 证明：两侧都用1-范数时，算子范数是最大的列和：$\lVert A \rVert_{1, 1} = \max_j \sum_i |a_{ij}|$。
3. 计算@ex:rn-shear-norm中剪切$S$的这两种算子范数，并与$\lVert S \rVert$作比较。
:::

::: exercise exr:rn-two-by-two {level=3}
设$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$，令$s = a^2 + b^2 + c^2 + d^2$，设$\Delta = ad - bc$。

1. 证明：
$$ \lVert A \rVert^2 = \frac{s + \sqrt{s^2 - 4\Delta^2}}{2} . $$
使用$A^{\mathsf T} A$的特征值及其迹和行列式。
2. 在@ex:rn-shear-norm的剪切$S$上检验这个公式。
3. 推导出：$\lVert A \rVert = \lVert A \rVert_F / \sqrt 2$当且仅当$A$是某个正交矩阵的倍数。
:::

::: exercise exr:rn-norms-compact {level=3}
给出@thm:norms-equivalent中下界的另一个证明。利用这一点：$\mathbb{R}^n$中闭有界集上的连续函数必取得最小值（见第2章的@thm:extreme-value-rn），考虑单位球面$\{\mathbf{x} : \lVert \mathbf{x} \rVert = 1\}$上的情况。先证明每个范数$\nu$都是连续的：$|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le C \lVert \mathbf{x} - \mathbf{y} \rVert$。
:::

::: exercise exr:rn-equality-triangle {level=3}
1. 证明：$\lVert \mathbf{x} + \mathbf{y} \rVert = \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$在欧几里得范数下成立，当且仅当其中一个向量是另一个的非负倍数。
2. 举例说明这对最大范数和1-范数不成立：在平面中给出向量$\mathbf{x}$和$\mathbf{y}$，它们不是彼此的倍数，却使三角不等式取等号。
3. 推导出：不存在可逆的$2 \times 2$矩阵$B$，使$\lVert B\mathbf{x} \rVert = \lVert \mathbf{x} \rVert_\infty$对所有$\mathbb{R}^2$中的$\mathbf{x}$都成立。因此，最大范数不是欧几里得范数换用其他坐标后的形式，尽管两者等价。
:::

::: exercise exr:rn-triangle-lean {level=2 lean=true}
在 Mathlib 中，书中的空间$\mathbb{R}^3$记为`EuclideanSpace ℝ (Fin 3)`，范数$\lVert \mathbf{x} \rVert$写作`‖x‖`。证明该空间中$\mathbf{x}$和$\mathbf{y}$的三角不等式$\lVert \mathbf{x} + \mathbf{y} \rVert \le \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$，再证明该空间中的反向三角不等式@exr:rn-reverse-triangle。
:::

::: lean exr:rn-triangle-lean
:::

::: exercise exr:rn-minkowski {level=4 source=minkowski1896}
设$K$是$\mathbb{R}^n$的子集。证明：$K$是范数$\nu$的单位球$\{\nu \le 1\}$，当且仅当$K$具有以下五个性质：

1. $K$有界；
2. $K$包含一个球$\lVert \mathbf{x} \rVert \le r$，其中$r > 0$；
3. $K$具有对称性：$-\mathbf{x} \in K$对每个$\mathbf{x} \in K$；
4. $K$是凸的：它包含其任意两点之间的线段；
5. $K$包含每个满足$t\mathbf{x} \in K$（对所有$0 < t < 1$）的点$\mathbf{x}$。

反过来，令$\nu(\mathbf{x}) = \inf \{ t > 0 : \mathbf{x} / t \in K \}$为$K$的规范函数。
:::
