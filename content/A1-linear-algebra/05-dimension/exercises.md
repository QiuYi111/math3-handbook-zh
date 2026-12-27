---
title: 练习
---

::: exercise exr:independent-test {level=1}
判断每组向量是否线性无关。若组内向量线性相关，请给出一个依赖关系。

1. $(1, 1, 0)$、$(1, 0, 1)$、$(0, 1, 1)$在$\mathbb{R}^3$中。
2. $(1, 2, 3, 4)$、$(2, 3, 4, 5)$、$(3, 4, 5, 6)$在$\mathbb{R}^4$中。
3. $1 + x$、$1 - x$、$x^2$在$\mathcal{P}_2$中。
4. $\begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$、$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$、$\begin{bmatrix} 1 & 0 \\ -1 & 0 \end{bmatrix}$在$\mathbb{R}^{2 \times 2}$中。
:::

::: exercise exr:bases-of-subspaces {level=1}
找出每个子空间的一组基及其维数。

1. $\mathbb{R}^3$中的平面$x - y + 2z = 0$。
2. $\mathbb{R}^4$中满足$x_1 + x_2 = 0$和$x_3 - x_4 = 0$的向量。
3. $\mathcal{P}_3$中满足$p(1) = 0$的多项式$p$。
4. $(1, 2, 1)$、$(2, 4, 2)$、$(1, 0, 1)$和$(0, 2, 0)$在$\mathbb{R}^3$中的张成。
:::

::: exercise exr:dimension-count {level=1}
真或假？给出理由或例子。

1. $\mathbb{R}^3$中的四个向量可以线性无关。
2. 三个向量可以张成$\mathbb{R}^4$。
3. 如果四个向量张成一个4维空间，那么它们就是这个空间的一个基。
4. $\mathbb{R}^5$的一个5维子空间就是$\mathbb{R}^5$。
5. $\mathbb{R}^2$中任意两个非零向量都是$\mathbb{R}^2$的一个基。
:::

::: exercise exr:coordinates-r2 {level=1}
1. 求$(1, 0)$、$(0, 1)$和$(5, 1)$在$\mathbb{R}^2$的基$(1, 1)$、$(1, -1)$下的坐标。
2. 求同样这三个向量在@fig:basis-grid的基$(2, 1)$、$(1, 2)$下的坐标。
3. 向量$\mathbf{x}$在基$(2, 1)$、$(1, 2)$下的坐标是$(3, -1)$。$\mathbf{x}$是什么？
:::

::: exercise exr:four-small {level=1}
求$A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \end{bmatrix}$的四个子空间各自的基和维数。验证每个特解都与$R$的某一行正交，并验证$N(A^{\mathsf T})$的基与$A$的列正交。
:::

::: exercise exr:extend-small {level=1}
用@alg:extend-basis把$(1, 2, 0, 0)$和$(0, 1, 1, 0)$扩充为$\mathbb{R}^4$的一个基。
:::

::: exercise exr:matrices-conditions {level=2}
求每种$n \times n$矩阵所成空间的维数，并对$n = 3$给出一个基。

1. 对称矩阵，$A^{\mathsf T} = A$。
2. 反对称矩阵，$A^{\mathsf T} = -A$。
3. 上三角矩阵。
4. 迹为0的矩阵。
5. 仅当$n = 2$时：满足$AJ = JA$的矩阵$A$，其中$J = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$。
:::

::: exercise exr:polynomials-conditions {level=2}
求$\mathcal{P}_4$的每个子空间的维数，并给出一个基。

1. 满足$p(0) = 0$的多项式。
2. 满足$p(1) = p(-1)$的多项式。
3. 偶多项式，$p(-x) = p(x)$。
4. 满足$p(0) = 0$和$p'(0) = 0$的多项式。
5. 满足$\int_{-1}^{1} p(x) \, dx = 0$的多项式。
:::

::: exercise exr:coordinates-lagrange {level=2}
1. 写出$\mathcal{P}_2$在点$-1$、$0$、$1$处的拉格朗日基$L_{-1}$、$L_0$、$L_1$。
2. 求这个基底下$1$、$x$和$x^2$的坐标。
3. 设$3 \times 3$矩阵$M$的各列是$L_{-1}$、$L_0$、$L_1$在单项式基下的坐标。设$V$的各列是$1$、$x$、$x^2$在拉格朗日基下的坐标。证明$MV = I$。
:::

::: exercise exr:four-subspaces-3x4 {level=2}
设$A = \begin{bmatrix} 1 & 2 & 0 & 1 \\ 0 & 1 & 1 & 0 \\ 1 & 3 & 1 & 1 \end{bmatrix}$。求它的简化行阶梯形和秩。

1. 将$[\,A \mid I\,]$化为简化行阶梯形，并求它的秩。
2. 求出这四个子空间各自的基，再对照@sec:four-subspaces中的表格检查四个维数。
3. 求$\mathbf{b}$的条件，使得$A\mathbf{x} = \mathbf{b}$有解，并将其与$N(A^{\mathsf T})$联系起来。
:::

::: exercise exr:sum-dimension-r4 {level=2}
在$\mathbb{R}^4$中，设$U$由$(1, 1, 0, 0)$和$(0, 1, 1, 0)$张成，$W$由$(1, 2, 1, 0)$和$(0, 0, 0, 1)$张成。求$\dim (U + W)$，并求$U \cap W$的一组基，再验证@thm:dimension-of-sum。
:::

::: exercise exr:independent-functions {level=2}
哪些列表在$\mathcal{F}(\mathbb{R})$中是线性无关的？

1. $e^x$, $e^{2x}$, $e^{3x}$.
2. $1$, $x$, $\lvert x \rvert$.
3. $\sin x$, $\sin (x + 1)$, $\sin (x + 2)$.
4. $1$, $\cos 2x$, $\cos^2 x$.
:::

::: exercise exr:three-lines {level=2}
对于三个有限集合，$|S \cup T \cup X| = |S| + |T| + |X| - |S \cap T| - |S \cap X| - |T \cap X| + |S \cap T \cap X|$。证明相同的公式若用$\dim$、子空间的和与交，是不成立的：取三条通过$\mathbf{0}$的不同直线在$\mathbb{R}^2$中。
:::

::: exercise exr:dimension-of-sum-proof {level=3 lean=true}
对$\mathbb{R}^m$的子空间，给出@thm:dimension-of-sum的另一个证明。设$m \times p$矩阵$A$的各列是$U$的一组基，$m \times q$矩阵$B$的各列是$W$的一组基。

1. 证明$U + W = C([\,A \ B\,])$。
2. 证明$(\mathbf{x}, \mathbf{z}) \mapsto A\mathbf{x}$把$N([\,A \ B\,])$映满$U \cap W$，且零空间中不同的向量会映到不同的向量。
3. 证明$N([\,A \ B\,])$的一组基映到$U \cap W$的一组基，并用@eq:dim-column-null完成证明。
:::

::: exercise exr:rank-of-sum {level=3 lean=true}
设$A$和$B$为$m \times n$矩阵。

1. 证明$C(A + B) \subseteq C(A) + C(B)$。
2. 证明 $\operatorname{rank}(A + B) \le \operatorname{rank} A + \operatorname{rank} B$。
3. 找出使等号成立的$2 \times 2$矩阵，并另找出使$\operatorname{rank}(A + B) < \operatorname{rank} A$成立的矩阵。
:::

::: exercise exr:sines-independent {level=3}
证明函数$\sin x, \sin 2x, \dots, \sin nx$在$\mathcal{F}(\mathbb{R})$中对每个$n$线性无关。
:::

::: exercise exr:hyperplanes {level=3}
$\mathbb{R}^n$中的超平面是维数为$n - 1$的子空间。

1. 证明：非零的$1 \times n$矩阵的零空间是超平面；反过来，每个超平面都是某个这种矩阵的零空间。
2. 证明：$k$个$\mathbb{R}^n$中的超平面的交是一个维数至少为$n - k$的子空间。
3. 利用第2部分，再次推出@cor:more-unknowns。
:::

::: exercise exr:oddtown {level=4 lean=true source=babai1992}
一座小镇有$n$人，他们组成了$m$个俱乐部。镇上的规定是：每个俱乐部都有奇数个成员；任意两个不同的俱乐部，共同的成员数都是偶数。证明$m \le n$。在$\mathbb{F}_2^n$中，对每个俱乐部$i$，取一个在其每个成员的位置上都是1的向量$\mathbf{v}_i$，并证明$\mathbf{v}_1, \dots, \mathbf{v}_m$在$\mathbb{F}_2$上线性无关。然后对每个$n$，找出一个恰有$n$个俱乐部的小镇，并说明当俱乐部成员数都是偶数时，这个上界不成立。

巴拜和弗兰克尔把这道题作为线性代数方法的第一个例子[@babai1992, 第一章]。
:::

::: exercise exr:equal-sum-squares {level=4 compute=true source=hefferon2020}
称一个$3 \times 3$矩阵为等和方阵，如果它的三行、三列和两条对角线上的数之和都等于同一个数，即公共和。矩阵中的数可以是任意实数。古老的谜题要求填出这种方阵，且其中的数为$1, 2, \dots, 9$。

1. 证明：等和方阵构成$\mathbb{R}^{3 \times 3}$的一个子空间$\mathcal{M}$。
2. 将条件写成由这9个数和公共和组成的齐次方程组，再用调用Go函数`RREF`的程序求$\dim \mathcal{M}$。
3. 求$\mathcal{M}$的一组基。验证洛书方阵（各行依次为$(4, 9, 2)$、$(3, 5, 7)$、$(8, 1, 6)$）属于$\mathcal{M}$，并求出它在这组基下的坐标。
4. 证明等和方阵的中心元素总是等于公共和的三分之一。
5. 若只要求每行之和与每列之和都相等，求这类方阵构成的空间的维数。

赫弗伦在书[@hefferon2020]的一个专题中讨论了这类方阵。
:::

## 讨论一下

- 和同伴讨论：为什么线性无关的定义要同时考虑所有向量，而不是“没有一个向量能由其余向量的线性组合表示”？哪种形式用消元法检验更方便？
- 向朋友解释：为什么$\mathbb{R}^3$中过原点的平面有很多组基，但维数总是2。画出同一平面的两组基。
- 讨论：为什么向量的坐标依赖基的排列顺序，而维数完全不依赖基？
- 用@fig:row-column-rank中的矩阵$\begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$教小金认识四个子空间。让小金找出这四条直线，并验证它们两两垂直。
- 小项目：了解一种颜色如何用坐标表示为一组三原色基下的坐标，以及当屏幕换用另一组颜色基时，会发生什么变化。
