---
title: 练习
---

::: exercise exr:orth-check-inner {level=1}
下列哪些是$\mathbb{R}^2$上的内积？对于每一个不是内积的情况，请指出哪一条规则不成立，并给出相应的向量来说明。

1. $\langle \mathbf{x}, \mathbf{y} \rangle = 2x_1y_1 + x_2y_2$
2. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_1 + x_2y_2 + 1$
3. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_2 + x_2y_1$
4. $\langle \mathbf{x}, \mathbf{y} \rangle = x_1y_1 + x_1y_2 + x_2y_1 + 2x_2y_2$
:::

::: exercise exr:orth-project-lines {level=1}
求$\mathbf{b}$在过$\mathbf{a}$的直线上的投影，求误差$\mathbf{e}$，并验证$\mathbf{e} \cdot \mathbf{a} = 0$。

1. $\mathbf{b} = (1, 1)$ 和 $\mathbf{a} = (3, 4)$。
2. $\mathbf{b} = (1, 2, 2)$ 和 $\mathbf{a} = (1, 0, 1)$。
3. $\mathbf{b} = (1, 0, 0, 0)$ 和 $\mathbf{a} = (1, 1, 1, 1)$。
:::

::: exercise exr:orth-check-orthonormal {level=1}
设 $\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$，$\mathbf{q}_2 = \tfrac12(1, 1, -1, -1)$，$\mathbf{q}_3 = \tfrac12(1, -1, 1, -1)$，$\mathbf{q}_4 = \tfrac12(1, -1, -1, 1)$。

1. 证明它们构成$\mathbb{R}^4$的标准正交基。
2. 求此基底下$\mathbf{v} = (1, 2, 3, 4)$的坐标，需进行四次点积运算，并验证@eq:orth-parseval。
:::

::: exercise exr:orth-gs-hand {level=1}
对$\mathbf{a}_1 = (1, 1, 1, 1)$和$\mathbf{a}_2 = (1, 2, 3, 4)$应用Gram-Schmidt过程。把结果写成$A = QR$，其中$A$是列向量为$\mathbf{a}_1$和$\mathbf{a}_2$的$4 \times 2$矩阵。
:::

::: exercise exr:orth-angle-functions {level=1}
使用内积 $\langle f, g \rangle = \int_0^1 f g \, dx$。

1. 求$x$和$x^2$的长度以及它们之间的夹角。
2. 求使得$x^2 - cx$与$x$正交的数$c$。
:::

::: exercise exr:orth-complement-compute {level=1}
求$W^{\perp}$的一个基。

1. $W$是经过$(1, 2, 3)$的$\mathbb{R}^3$。
2. $W$是$(1, 0, 1, 0)$和$(0, 1, 0, 1)$在$\mathbb{R}^4$中的张成。
3. $W$是$\mathbb{R}^3$中的平面$x + y + z = 0$。
:::

::: exercise exr:orth-projection-matrix {level=2}
设$W$为位于$\mathbb{R}^3$中的平面，由$(1, 0, 1)$和$(1, 1, 0)$张成。

1. 求$W$的投影矩阵$P$，它满足@eq:orth-projection-matrix，并验证$P^2 = P = P^{\mathsf T}$。
2. 求向量$\mathbf{n}$，它是$W$的法向量，并验证$I - P = \mathbf{n}\mathbf{n}^{\mathsf T}/(\mathbf{n}^{\mathsf T}\mathbf{n})$。
3. 证明：每个矩阵 $P$ 只要满足 $P^2 = P = P^{\mathsf T}$，就是其自身列空间 $C(P)$ 的投影矩阵：对任意 $\mathbf{b}$，$P\mathbf{b}$ 在 $C(P)$ 中，且 $\mathbf{b} - P\mathbf{b}$ 与 $C(P)$ 正交。
:::

::: exercise exr:orth-qr-small {level=2}
求 @thm:qr 的因式分解 $A = QR$，对于 $A = \begin{bmatrix} 1 & 3 \\ 1 & 1 \\ 1 & 1 \\ 1 & 3 \end{bmatrix}$。然后使用 $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ 求 $\mathbf{b} = (1, 2, 3, 4)$ 在 $C(A)$ 上的投影。
:::

::: exercise exr:orth-four-subspaces {level=2}
设 $A = \begin{bmatrix} 1 & 2 & 0 \\ 2 & 4 & 1 \end{bmatrix}$。求 $A$ 的四个子空间的基，并验证 $N(A) = C(A^{\mathsf T})^{\perp}$ 和 $N(A^{\mathsf T}) = C(A)^{\perp}$。将 $\mathbf{x} = (1, 1, 1)$ 分解为 $\mathbf{x}_r + \mathbf{x}_n$，其中 $\mathbf{x}_r$ 在行空间，$\mathbf{x}_n$ 在零空间，并验证 $A\mathbf{x} = A\mathbf{x}_r$。
:::

::: exercise exr:orth-parallelogram {level=2}
1. 在每个内积空间中证明平行四边形法则 $\lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2$。它说明了平行四边形的对角线有什么性质？
2. 在$\mathbb{R}^2$上令$\lVert \mathbf{x} \rVert_{\max} = \max(|x_1|, |x_2|)$。证明不存在内积，使得对每个$\mathbf{x}$都有$\langle \mathbf{x}, \mathbf{x} \rangle = \lVert \mathbf{x} \rVert_{\max}^2$。
:::

::: exercise exr:orth-reflector-three {level=2}
设 $\mathbf{x} = (1, 2, 2)$。

1. 求函数`Reflector`返回的向量$\mathbf{v}$和数$\alpha$，以及@eq:orth-householder给出的矩阵$H$。
2. 验证$H\mathbf{x} = \alpha\mathbf{e}_1$，验证$H$是对称的，并验证$H^2 = I$。
3. 计算 $H(0, 3, 0)$，并验证它的长度是 3。
:::

::: exercise exr:orth-nearest-line {level=2}
使用$\langle f, g \rangle = \int_0^1 f g \, dx$。用正规方程，对基$1, x$求最接近$x^2$的多项式$a + bx$。验证误差与$1$和$x$都正交，并计算距离。
:::

::: exercise exr:orth-complement-proof {level=3 lean=true}
设$W$是有限维内积空间$V$的一个子空间，维数为$k$和$n$。

1. 设$\mathbf{q}_1, \dots, \mathbf{q}_k$为$W$的一个标准正交基，按@cor:orth-basis-exists把它扩充为$V$的标准正交基$\mathbf{q}_1, \dots, \mathbf{q}_n$。证明$W^{\perp} = \operatorname{span}(\mathbf{q}_{k+1}, \dots, \mathbf{q}_n)$。由此推出@thm:complement中的三个结论，但把$\mathbb{R}^n$换成$V$。
2. 设$U$为第二个子空间。证明$(U + W)^{\perp} = U^{\perp} \cap W^{\perp}$和$(U \cap W)^{\perp} = U^{\perp} + W^{\perp}$。
:::

::: exercise exr:orth-group {level=3 lean=true}
1. 再证明一次：两个正交的$n \times n$矩阵的乘积是正交矩阵，且对每个正交的$Q$，$\det Q = \pm 1$。
2. 证明：一个上三角的正交矩阵是对角矩阵，其对角元素为$1$或$-1$。
3. 利用第2部分，为@thm:qr中$A$取方阵时的唯一性给出第二种证明：从$Q_1R_1 = Q_2R_2$出发，考察$Q_2^{\mathsf T}Q_1 = R_2R_1^{-1}$。
:::

::: exercise exr:orth-legendre {level=3}
在次数不超过3的多项式上使用$\langle p, q \rangle = \int_{-1}^{1} p q \, dx$。

1. 对$1, x, x^2, x^3$应用Gram-Schmidt过程，但不进行单位化处理。证明得到$1$、$x$、$x^2 - \tfrac13$和$x^3 - \tfrac35 x$。
2. 将每个多项式缩放，使其在$x = 1$处的值为1。这些是勒让德多项式$P_0, \dots, P_3$。
3. 解释为什么在这个内积下，$x$的每个奇数次幂都与每个偶数次幂正交，以及这如何使第1部分的工作量减半。
:::

::: exercise exr:orth-reorthogonalize {level=3 compute=true}
编写一个函数，实现带第二遍的经典Gram-Schmidt方法：按@alg:gram-schmidt算出$\mathbf{v}_j$后，减去它在$\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$上的投影，再减一次，然后缩放。对阶数为6、8、10、12的希尔伯特矩阵，用经典Gram-Schmidt、修改型Gram-Schmidt和你的函数测量$\lVert Q^{\mathsf T}Q - I \rVert$。用@sec:householder的论证解释结果。
:::

::: exercise exr:orth-householder-count {level=4 compute=true source=householder1958}
1. 计算@alg:householder-qr中第3至第5步对一个$m \times n$矩阵的乘法和加法次数，并证明总数约为$2mn^2 - \tfrac23 n^3$。
2. 以相同的方式计算@alg:gram-schmidt中的运算，并进行比较。
3. 给Go函数`Householder`和`Modified`加上计数器，取若干个尺寸，对满足$m = 2n$和$m = n$的随机矩阵运行，把计数与你的公式比较。Householder的论文也以同样的方式把自己的方法与消元法作比较。
:::

::: exercise exr:orth-cartan-dieudonne {level=4 source=gallier2011}
证明：每个正交$n \times n$矩阵$Q$都是至多$n$个 Householder 反射的乘积，其中不含任何反射的乘积是$I$。由此推出：$\det Q = 1$当且仅当反射的个数为偶数。这是 Cartan–Dieudonné 定理在$\mathbb{R}^n$上的情形，也就是 Cartan–Dieudonné 定理。
:::

## 讨论

- 向朋友解释：为什么平面上离平面外一点最近的点，是从该点向平面所作垂线的垂足。用一张纸当作平面，用一支笔当作误差，并用到勾股定理。
- 与同伴讨论：两个函数正交是什么意思。在$[0, 1]$上画出$1$和$x - \tfrac12$，指出面积相互抵消的部分，然后试着在$[-\pi, \pi]$上画出$\sin x$和$\cos x$。
- 解释：一台能精确计算$A = QR$的计算机为什么不关心用的是 Gram-Schmidt 还是反射，而一台真实的计算机为什么关心。
- 一个小项目：编写一个程序，读取你输入的矩阵，对其各列做 Gram-Schmidt 过程，并输出$Q$、$R$和$\lVert Q^{\mathsf T}Q - I \rVert$。试着在@sec:cost中的希尔伯特矩阵上运行，再在一个元素随机的矩阵上运行，并向大家展示两者的差别。
