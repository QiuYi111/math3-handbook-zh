---
title: 把等距变换写成仿射映射
---

形如$x \mapsto Ax + b$的映射是平面的仿射映射，其中$A$为矩阵，$b$为向量；第五章将研究这些映射。我们现在证明每个等距变换都是这样的映射，且$A$是正交矩阵。

::: theorem thm:ipl-affine (等距变换是仿射映射)
一个映射$f \colon \mathbb{R}^2 \to \mathbb{R}^2$是等距变换当且仅当$f(x) = Ax + b$，其中$A$是正交矩阵，$b$是向量。有序对$(A, b)$是唯一的：$b = f(O)$，且$A$的列是$f(1, 0) - b$和$f(0, 1) - b$。
:::

::: proof
如果$A$是正交的，则$\lVert (Ax + b) - (Ay + b) \rVert = \lVert A(x - y) \rVert = \lVert x - y \rVert$，因此$x \mapsto Ax + b$是等距变换。

反之，设$f$是一个等距变换，设$b = f(O)$和$g(x) = f(x) - b$。则$g$是具有$g(O) = O$的等距变换，因此对每个$x$都有$\lVert g(x) \rVert = \lVert x \rVert$。从
$$\lVert g(x) - g(y) \rVert^2 = \lVert g(x) \rVert^2 - 2\, g(x) \cdot g(y) + \lVert g(y) \rVert^2$$
与不含$g$的同一方程联立，可得$g(x) \cdot g(y) = x \cdot y$。设$\mathbf{e}_1 = (1, 0)$和$\mathbf{e}_2 = (0, 1)$。向量$g(\mathbf{e}_1)$和$g(\mathbf{e}_2)$是标准正交的，所以以它们为列的矩阵$A$是正交矩阵。$g(x)$在这个基下的坐标是$g(x) \cdot g(\mathbf{e}_i) = x \cdot \mathbf{e}_i = x_i$。所以$g(x) = x_1 g(\mathbf{e}_1) + x_2 g(\mathbf{e}_2) = Ax$，且$f(x) = Ax + b$。$b$的公式和各列的表达式表明，(A, b) 唯一。
:::

::: lean thm:ipl-affine
:::

在证明中，点积起了关键作用。斯坦尼斯拉夫·马祖尔与斯坦尼斯瓦夫·乌拉姆于1932年证明，一个实赋范空间到另一个实赋范空间上的等距映射都是仿射的，完全不需要点积 [@mazurulam1932]。

::: definition def:ipl-orthogonal-group (正交群)
**正交群** $O(2)$是正交 $2 \times 2$矩阵的集合，配备矩阵乘法。**特殊正交群** $SO(2)$是其子群，由行列式为 $1$的矩阵构成。
:::

::: lean def:ipl-orthogonal-group
:::

这些都是群：两个正交矩阵的乘积仍是正交矩阵，且$A$的逆是$A^{\mathsf{T}}$。由于$\det(A^{\mathsf{T}} A) = 1$，正交矩阵的行列式是$1$或$-1$。对于角度$\varphi$，令
$$S_\varphi = \begin{pmatrix} \cos 2\varphi & \sin 2\varphi \\ \sin 2\varphi & -\cos 2\varphi \end{pmatrix}.$$

::: proposition prop:ipl-o2 (O(2) 的元素)
$SO(2)$的每一个元素都是一个旋转矩阵$R_\theta$。$O(2)$的每一个元素，其行列式为$-1$，是一个矩阵$S_\varphi$，而$x \mapsto S_\varphi x$是关于通过$O$且方向为$(\cos\varphi, \sin\varphi)$的直线的反射。
:::

::: proof
正交矩阵$A$的第一列是单位向量$(\cos\theta, \sin\theta)$。第二列是与它垂直的单位向量，所以是$(-\sin\theta, \cos\theta)$或$(\sin\theta, -\cos\theta)$。第一种情形下$A = R_\theta$，并且$\det A = 1$。第二种情形下$\det A = -1$，并且$A = S_\varphi$，其中$\varphi = \theta/2$。令$\mathbf{u} = (\cos\varphi, \sin\varphi)$，$\mathbf{n} = (-\sin\varphi, \cos\varphi)$。倍角公式给出$S_\varphi \mathbf{u} = \mathbf{u}$和$S_\varphi \mathbf{n} = -\mathbf{n}$。关于过$O$且方向为$\mathbf{u}$的直线的反射，对$\mathbf{u}$和$\mathbf{n}$的作用与此相同，所以这两个线性映射一致。
:::

::: lean prop:ipl-o2
:::

::: definition def:ipl-euclidean-group (欧几里得群)
**欧几里得群** $E(2)$是平面的等距变换的集合，其运算为复合运算。
:::

::: lean def:ipl-euclidean-group
:::

由@thm:ipl-three-reflections可知，每个等距变换都有一个逆变换，且该逆变换也是等距变换，因此$E(2)$是一个群。借助@thm:ipl-affine，我们可以将$E(2)$中的元素表示为一对$(A, b)$。$x \mapsto A'x + b'$接着$x \mapsto Ax + b$的复合是$x \mapsto AA'x + (Ab' + b)$，所以
$$(A, b)(A', b') = (AA', Ab' + b).$$
这是A3的半直积规则。

::: proposition prop:ipl-semidirect (E(2) 作为半直积) {lean="none: this library has not stated it yet"}
平移构成$E(2)$的正规子群$T$，同构于$\mathbb{R}^2$。固定$O$的等距变换构成同构于$O(2)$的子群。群$E(2)$是半直积$\mathbb{R}^2 \rtimes O(2)$，其中$A$通过$\mathbf{v} \mapsto A\mathbf{v}$作用在$\mathbb{R}^2$上。
:::

::: proof
由乘积法则可知，映射$(A, b) \mapsto A$是从$E(2)$到$O(2)$上的同态。它的核是形如$(I, b)$的数对，即平移组，所以$T$是正规子群。形如$(A, 0)$的数对构成一个子群，它与$T$只交于单位元。每个数对都可写成乘积$(A, b) = (I, b)(A, 0)$。由@thm:sdp-internal-semidirect可知，$E(2)$是$T$与该子群的半直积，作用为$(A, 0)(I, \mathbf{v})(A, 0)^{-1} = (I, A\mathbf{v})$。
:::

$A$的行列式将等距变换分为两类。

::: definition def:ipl-direct (直接与反向等距变换)
一个等距变换$x \mapsto Ax + b$在$\det A = 1$时称为**直接等距变换**，在$\det A = -1$时称为**反向等距变换**。
:::

::: lean def:ipl-direct
:::

平移和旋转是直接变换。反射是反向变换：在@prop:ipl-reflection-facts的证明中，其线性部分是一个Householder矩阵$I - 2\mathbf{n}\mathbf{n}^{\mathsf{T}}$，行列式为$-1$。直接变换保持每个三角形的定向，而反向变换则使其反转，如@fig:ipl-opening所示。

::: corollary cor:ipl-orientation (反射次数) {lean="none: this library has not stated it yet"}
$k$次反射的乘积在$k$为偶数时是直接等距变换，在$k$为奇数时是反向等距变换。因此，不存在既是偶数个反射之积又是奇数个反射之积的等距变换。
:::

::: proof
映射$(A, b) \mapsto \det A$是$E(2)$到$\{1, -1\}$的同态，并将每个反射映射到$-1$。
:::

特别地，一个反射绝不可能是两个反射的乘积，一个旋转也绝不可能是三个反射的乘积。

::: check chk:ipl-affine
1. 把绕$P = (1, 2)$旋转$\rho_{P, \pi/2}$写成$x \mapsto Ax + b$。
2. 以$(3/5, 4/5)$和$(4/5, -3/5)$为行的矩阵属于$SO(2)$吗？若不属于，求其对称轴。
3. 计算$E(2)$中的$(R_{\pi/2}, (1, 0))(I, (0, 1))$的乘积。
:::
