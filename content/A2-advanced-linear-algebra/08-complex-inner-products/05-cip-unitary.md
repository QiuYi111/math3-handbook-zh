---
title: 酉算子
---

兰兰所研究的矩阵A1保持长度与角度。在$\mathbb{C}$上同样的思想得到酉算子，即复内积空间的对称性。在量子力学中，封闭系统随时间演化由酉算子实现，傅里叶变换也是酉的。

## 六种等价的检验方法

::: definition def:cip-unitary (酉算子)
设$V$是有限维复内积空间。若$\langle Uu, Uv \rangle = \langle u, v \rangle$对所有$u$和$v$（属于$V$）都成立，则$V$上的算子$U$是**酉算子**。若$U^*U = I$，则复方阵$U$是**酉矩阵**。
:::

::: lean def:cip-unitary
:::

根据下一个定理，一个算子是酉算子当且仅当它在一组正交归一基下的矩阵是酉矩阵。

::: theorem thm:cip-unitary-equivalent (酉算子的检验)
设$U$是$V$（维数$n$为有限）上的算子。以下各条等价：

1. $U$是酉算子：对所有$u$和$v$都有$\langle Uu, Uv \rangle = \langle u, v \rangle$；
2. 对每个 $v$，都有 $\lVert Uv \rVert = \lVert v \rVert$；
3. $U^*U = I$;
4. $U$可逆且$U^{-1} = U^*$；
5. $U$将$V$的每一个正交归一基映射为一个正交归一基；
6. $U$在某个正交归一基下的矩阵，其列向量是正交归一向量。
:::

::: proof
(1) 推出 (2)：令$u = v$。(2) 推出 (1) 用极化恒等式，正如@sec:cip-orthonormal在@prop:cip-polarization之后所表明的。

(1) 推出 (3)：对所有 $u$ 和 $v$，
$$ \langle U^*Uu, v \rangle = \langle Uu, Uv \rangle = \langle u, v \rangle , $$
由@eq:cip-adjoint取$w = Uu$得到。所以$\langle (U^*U - I)u, v \rangle = 0$对每个$v$都成立，从而$U^*Uu = u$。(3) 推出 (1)：$\langle Uu, Uv \rangle = \langle U^*Uu, v \rangle = \langle u, v \rangle$。

(3) 和 (4) 等价，因为$V$是有限维的：若$U^*U = I$，则$U$是单射，于是$U$可逆，且$U^* = U^*UU^{-1} = U^{-1}$。

(1) 推出 (5)：如果 $e_1, \dots, e_n$ 是正交归一的，那么 $\langle Ue_j, Ue_k \rangle = \langle e_j, e_k \rangle$，因此 $Ue_1, \dots, Ue_n$ 是一个由 $n$ 个向量组成的正交归一向量列，这是一个基。

(5) 推出 (6)：取定一组标准正交基 $e_1, \dots, e_n$。$U$ 的矩阵的第 $k$ 列是 $Ue_k$ 的坐标。由 @eq:cip-parseval，两列的内积等于向量 $Ue_j$ 与 $Ue_k$ 的内积，其值为 1 或 0。

(6) 推出 (3)：设$M$是$U$在正交归一基下的矩阵，其列向量正交归一。矩阵$M^*M$的$(j, k)$元素是第$j$列与第$k$列的内积，所以$M^*M = I$。由@sec:cip-adjoint，$U^*$在同一基下的矩阵是$M^*$，所以$U^*U$的矩阵是$M^*M = I$，从而有$U^*U = I$。
:::

::: lean thm:cip-unitary-equivalent
:::

对矩阵要用检验 6。检验 2 说明$U$保持距离；检验 4 说明求逆的代价为零。

::: check chk:cip-unitary
矩阵$\frac{1}{\sqrt2}\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$是酉矩阵吗？用检验 6。
:::

酉算子的乘积和逆仍是酉的，因为$(UV)^*UV = V^*U^*UV = V^*V = I$和$(U^{-1})^* = (U^*)^* = U$。所以，酉的$n \times n$矩阵构成一个群，称为[酉群]{.idx}$\mathrm{U}(n)$。当$n = 1$时，它是单位圆。实酉矩阵就是正交矩阵（@def:orthogonal-matrix，A1）。由检验 3 得$|\det U|^2 = 1$。

## 单位圆上的特征值

设$Uv = \lambda v$，且$v \neq 0$。则$\lVert v \rVert = \lVert Uv \rVert = |\lambda|\,\lVert v \rVert$，所以$|\lambda| = 1$。酉算子的每个特征值都在单位圆上。@fig:cip-unitary-spectrum中，10 阶随机酉矩阵和@sec:cip-fourier的傅里叶矩阵展示了这一点。

::: figure fig:cip-unitary-spectrum {fig=a2-cip-unitary-spectrum width=0.95}
两个酉矩阵的特征值画在复平面上，并标出单位圆。左图：一个 10 阶随机酉矩阵有十个特征值（彩色），全部在圆上。右图：8 阶傅里叶矩阵只有特征值$1$、$-1$、$i$和$-i$，重数标在旁边，因为它的四次方是$I$。
:::

不同特征值对应的特征向量是正交的。设$Uu = \lambda u$和$Uv = \mu v$，且$\lambda \neq \mu$。则
$$ \langle u, v \rangle = \langle Uu, Uv \rangle = \overline{\lambda}\mu\,\langle u, v \rangle . $$
因为$|\lambda| = 1$，$\overline{\lambda} = 1/\lambda$，所以$\overline{\lambda}\mu = \mu/\lambda \neq 1$。因此$\langle u, v \rangle = 0$。

::: example ex:cip-rotation (绕$\mathbb{C}$的旋转)
旋转$R = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$是正交的，所以是酉的。当$0 < \theta < \pi$时，它没有实特征向量，因为它转动$\mathbb{R}^2$中的每条直线。在$\mathbb{C}$上，它有两个：
$$ R\begin{pmatrix} 1 \\ -i \end{pmatrix} = \begin{pmatrix} \cos\theta + i\sin\theta \\ \sin\theta - i\cos\theta \end{pmatrix} = e^{i\theta}\begin{pmatrix} 1 \\ -i \end{pmatrix}, \qquad R\begin{pmatrix} 1 \\ i \end{pmatrix} = e^{-i\theta}\begin{pmatrix} 1 \\ i \end{pmatrix} . $$
特征向量是正交的：$\langle (1, -i), (1, i) \rangle = 1 + i^2 = 0$。在正交归一基$(1, \mp i)/\sqrt2$下，旋转是对角的。
:::

由第 9 章的谱定理，每个酉算子都有一组由特征向量构成的正交归一基。在$\mathbb{R}$上这不再成立，旋转就是例子。

## 酉等价

设$T$是$V$上的算子，它在正交归一基$e_1, \dots, e_n$下的矩阵为$A$。它在另一组正交归一基$f_1, \dots, f_n$下的矩阵为$B = P^{-1}AP$，其中$P$的第$k$列是$f_k$在基$e$下的坐标。由@eq:cip-parseval，$P$的各列正交归一，所以$P$是酉矩阵，并且
$$ B = P^*AP . $$ {#eq:cip-unitary-equivalence}
如此相关的两个矩阵称为[酉等价]{.idx}。酉等价保持共轭转置，即$B^* = P^*A^*P$，而普通的相似变换不保持。第 9 章表明，矩阵酉等价于一个对角矩阵当且仅当$A^*A = AA^*$。
