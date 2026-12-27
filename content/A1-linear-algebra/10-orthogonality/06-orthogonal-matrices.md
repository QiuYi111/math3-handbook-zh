---
title: 正交矩阵
---

转动桌上的一张纸，或者把它翻过来。纸上每个点到其他点的距离都不变，画在纸上的图中每个角也不变。在$\mathbb{R}^n$中，保持所有长度的线性变换由列向量正交归一的方阵给出。它们是旋转、反射以及它们的乘积，也是可用于数据而不改变任何距离的矩阵。它们的逆就是转置，所以撤销这些变换不需要什么代价。

## 定义

::: definition def:orthogonal-matrix (正交矩阵)
**正交矩阵**是满足$Q^{\mathsf T}Q = I$的方阵$Q$（$n \times n$矩阵）。
:::

由@eq:orth-qtq可知，该条件说明$Q$的列向量正交归一，所以它们构成$\mathbb{R}^n$的一组正交归一基。名字叫“正交”，尽管这些列向量更好：它们是正交归一的。这个名字很古老，我们沿用下来。

::: example ex:orth-matrices (正交矩阵)
1. 转角为$\theta$的旋转：$\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$。它的列向量是单位向量，它们的点积是$-\cos\theta\sin\theta + \sin\theta\cos\theta = 0$。
2. 每一个置换矩阵。它的列向量是$\mathbf{e}_1, \dots, \mathbf{e}_n$的某种重新排列。
3. 矩阵 $\tfrac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix}$。每列的长度为 $\sqrt{1 + 4 + 4}/3 = 1$，各列之间的点积为 $(2 + 2 - 4)/9$、$(2 - 4 + 2)/9$ 和 $(4 - 2 - 2)/9$，均为 0。
4. 矩阵$\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$不是正交矩阵。它的列向量互相正交，但长度是$\sqrt2$。除以$\sqrt2$后，它才是正交矩阵。
5. 剪切$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$不正交，因为$(1, 0) \cdot (1, 1) = 1$。
:::

## 长度和角度保持不变

::: proposition prop:orthogonal-matrix (正交矩阵保持长度)
对于方阵$Q$，大小为$n \times n$，下列命题等价：

1. $Q^{\mathsf T}Q = I$;
2. $QQ^{\mathsf T} = I$，即$Q$可逆且$Q^{-1} = Q^{\mathsf T}$；
3. 对$\mathbb{R}^n$中每个$\mathbf{x}$，都有$\lVert Q\mathbf{x} \rVert = \lVert \mathbf{x} \rVert$；
4. 对所有$\mathbf{x}$、$\mathbf{y}$属于$\mathbb{R}^n$，都有$(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x} \cdot \mathbf{y}$。
:::

::: proof
由@thm:one-sided-inverse可知，第1部分和第2部分等价：对于方阵，$Q^{\mathsf T}Q = I$使$Q^{\mathsf T}$成为$Q$的逆矩阵，于是$QQ^{\mathsf T} = I$也成立；反过来，把$Q^{\mathsf T}$换成$Q$即可。

由@eq:transpose-dot，第1部分推出第4部分：$(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{y} = \mathbf{x}^{\mathsf T}\mathbf{y}$。在第4部分中取$\mathbf{y} = \mathbf{x}$，就得到第3部分。

第3部分通过一个称为[极化]{.idx}的技巧推出第4部分。由@prop:orth-pythagoras，$\mathbf{x} \cdot \mathbf{y} = \tfrac12(\lVert \mathbf{x} + \mathbf{y} \rVert^2 - \lVert \mathbf{x} \rVert^2 - \lVert \mathbf{y} \rVert^2)$，所以只要知道长度，就知道点积。利用第3部分和$Q\mathbf{x} + Q\mathbf{y} = Q(\mathbf{x} + \mathbf{y})$，
$$ (Q\mathbf{x}) \cdot (Q\mathbf{y}) = \tfrac12\left(\lVert Q(\mathbf{x} + \mathbf{y}) \rVert^2 - \lVert Q\mathbf{x} \rVert^2 - \lVert Q\mathbf{y} \rVert^2\right) = \tfrac12\left(\lVert \mathbf{x} + \mathbf{y} \rVert^2 - \lVert \mathbf{x} \rVert^2 - \lVert \mathbf{y} \rVert^2\right) = \mathbf{x} \cdot \mathbf{y} . $$
第4部分推出第1部分：$Q^{\mathsf T}Q$的$(i, j)$项是$(Q\mathbf{e}_i) \cdot (Q\mathbf{e}_j) = \mathbf{e}_i \cdot \mathbf{e}_j$，当$i = j$时为1，否则为0。
:::

由第4部分可知，正交矩阵也保持角度，因为角度的余弦是点积与长度之比。由第2部分可知，正交矩阵的行向量也是正交归一的。这一点从元素上不容易看出：对于上面的$3 \times 3$例子，行向量就是列向量；但对于转角为$30^\circ$的旋转，行向量和列向量不同，而且两者都是正交归一的。

::: proposition prop:orth-matrix-group (乘积、逆矩阵和行列式)
设$Q$以及$Q_1$和$Q_2$都是$n \times n$正交矩阵。则$Q_1Q_2$和$Q^{-1} = Q^{\mathsf T}$都是正交矩阵，并且$\det Q = 1$或$\det Q = -1$。
:::

::: proof
由@prop:transpose-product，$(Q_1Q_2)^{\mathsf T}(Q_1Q_2) = Q_2^{\mathsf T}Q_1^{\mathsf T}Q_1Q_2 = Q_2^{\mathsf T}Q_2 = I$。对于逆矩阵，由@prop:orthogonal-matrix的第2部分，$(Q^{\mathsf T})^{\mathsf T}Q^{\mathsf T} = QQ^{\mathsf T} = I$。对于行列式，由@thm:det-product和@prop:det-transpose得$1 = \det I = \det(Q^{\mathsf T}Q) = \det Q^{\mathsf T} \det Q = (\det Q)^2$。
:::

::: lean prop:orth-matrix-group
:::

第7章把$|\det A|$解释为$A$缩放体积的倍数。正交矩阵保持长度和角度，所以单位立方体仍是单位立方体，乘数为1。符号说明$Q$保持定向（$\det Q = 1$）还是把它翻转（$\det Q = -1$）。

## 平面

在平面上有两类，@fig:orthogonal-maps各展示了一个。

::: proposition prop:orth-two-by-two (2阶正交矩阵)
每个$2 \times 2$正交矩阵都是下面之一：
$$ \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} \ (\det = 1), \qquad \begin{bmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{bmatrix} \ (\det = -1) $$
其中$\theta$是某个角。第一个是转角为$\theta$的旋转。第二个是关于过原点、角度为$\theta/2$的直线的反射。
:::

::: proof
第一列是单位向量，所以对某个$\theta$，它是$(\cos\theta, \sin\theta)$。第二列是与它正交的单位向量。由@thm:complement，与$(\cos\theta, \sin\theta)$正交的向量构成一条直线，即过$(-\sin\theta, \cos\theta)$的直线，其上的两个单位向量是$\pm(-\sin\theta, \cos\theta)$。这就给出这两个矩阵，行列式分别为$\cos^2\theta + \sin^2\theta = 1$和$-\cos^2\theta - \sin^2\theta = -1$。

对于第二个矩阵$F$，设$\mathbf{u} = (\cos\frac\theta2, \sin\frac\theta2)$，$\mathbf{u}' = (-\sin\frac\theta2, \cos\frac\theta2)$。关于$\theta - \frac\theta2$的余弦和正弦公式给出$F\mathbf{u} = \mathbf{u}$和$F\mathbf{u}' = -\mathbf{u}'$。所以$F$保持$\mathbf{u}$所在的直线，并把它正交的直线翻转，这正是关于$\mathbf{u}$所在直线的反射。
:::

::: figure fig:orthogonal-maps {fig=a1-orthogonal-maps width=0.95}
两种 2 阶正交矩阵。（a）旋转$60^\circ$的矩阵行列式为 1，翻转后的旗帜沿同一方向绕行。（b）关于位于$30^\circ$的虚线的反射，其中$\theta = 60^\circ$位于@prop:orth-two-by-two，其行列式为$-1$，旗帜沿相反方向绕行。
:::

在$\mathbb{R}^3$中，行列式为 1 的正交矩阵是绕轴的旋转。这条轴是一组满足$Q\mathbf{v} = \mathbf{v}$的向量，也就是第 8 章所说的特征值为 1 的特征向量。$n$阶正交矩阵都是至多$n$个反射的乘积；@exr:orth-cartan-dieudonne要求你用下一节的反射来证明这一点。

::: example ex:orth-symmetric-reflection (一个对称的正交矩阵)
设$Q = \tfrac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix}$，它是@ex:orth-matrices中的矩阵。它是对称的，所以$Q^{\mathsf T}Q = Q^2 = I$：做两次就得到单位矩阵，就像反射一样。事实上，取$\mathbf{u} = (1, -1, -1)/\sqrt3$时，
$$ \mathbf{u}\mathbf{u}^{\mathsf T} = \frac13\begin{bmatrix} 1 & -1 & -1 \\ -1 & 1 & 1 \\ -1 & 1 & 1 \end{bmatrix}, \qquad I - 2\mathbf{u}\mathbf{u}^{\mathsf T} = \frac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix} = Q . $$
矩阵$\mathbf{u}\mathbf{u}^{\mathsf T}$是沿直线$\mathbf{u}$由@eq:orth-line-matrix所作的投影。因此，$Q\mathbf{x} = \mathbf{x} - 2(\mathbf{u} \cdot \mathbf{x})\mathbf{u}$消去了$\mathbf{x}$在$\mathbf{u}$方向上的两倍分量：它是关于平面$\mathbf{u}^{\perp}$、平面$x - y - z = 0$的反射。对于$\mathbf{x} = (1, 1, 1)$，$Q\mathbf{x} = \tfrac13(5, 1, 1)$。验证长度：$\lVert \mathbf{x} \rVert^2 = 3$和$\lVert Q\mathbf{x} \rVert^2 = (25 + 1 + 1)/9 = 3$。验证行列式：按第一行展开得$27\det Q = 1(1 - 4) - 2(2 + 4) + 2(-4 - 2) = -27$，所以$\det Q = -1$，正如每个反射的情况一样。
:::

::: pitfall pit:orth-columns-orthonormal
“正交列”并不足够。矩阵$\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$具有正交列，但$Q^{\mathsf T}Q = 2I$，它使面积加倍且将长度放大为$\sqrt2$。先将每一列除以其长度。
:::

::: pitfall pit:orth-det-not-enough
行列式为$\pm1$的矩阵并不一定是正交矩阵。剪切变换$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$的行列式为1，保持面积，但将$(0, 1)$拉伸为$(1, 1)$，长度变为$\sqrt2$。
:::

::: pitfall pit:orth-tall-q
若$Q$是$m \times n$矩阵，列向量两两正交且长度为 1，且$m > n$，则$Q^{\mathsf T}Q = I_n$但$QQ^{\mathsf T} \neq I_m$。乘积$QQ^{\mathsf T}$是投影到$C(Q)$的投影矩阵，其秩为$n < m$。这样的$Q$仍保持长度，$\lVert Q\mathbf{x} \rVert = \lVert \mathbf{x} \rVert$，但它不是正交矩阵，因为不是方阵。
:::

::: check chk:orthogonal-matrices
1. 对于哪些数$a$和$b$，$\begin{bmatrix} a & b \\ \tfrac35 & \tfrac45 \end{bmatrix}$是正交的？
2. 设$Q$为正交矩阵。$\det Q^{\mathsf T}$、$\det Q^{-1}$和$\det Q^3$分别是什么？
3. 正交矩阵 $Q$将 $\mathbf{x}$映射到 $(3, 4, 12)$。$\lVert \mathbf{x} \rVert$是什么？
:::
