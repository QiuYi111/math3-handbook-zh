---
title: 测试题答案
---

## 你准备好了吗？

这些是书中开头@sec:g2-are-you-ready的解答。每个答案后括号内注明教授该技能的章节。如果你错过了某题，请阅读对应章节，然后再次做这道题。

1. $R_\theta = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$：它的各列是$\mathbf{e}_1$和$\mathbf{e}_2$的像。乘积$R_\alpha R_\beta$的左上角元素是$\cos\alpha\cos\beta - \sin\alpha\sin\beta = \cos(\alpha + \beta)$，其下方元素是$\sin\alpha\cos\beta + \cos\alpha\sin\beta = \sin(\alpha + \beta)$，第二列也按同样方式得到。所以$R_\alpha R_\beta = R_{\alpha + \beta}$。（A1 第 3.1 节和第 3.2 节。）
2. $S\mathbf{u} = 2\mathbf{u}(\mathbf{u}^{\mathsf{T}}\mathbf{u}) - \mathbf{u} = \mathbf{u}$，因为$\mathbf{u}^{\mathsf{T}}\mathbf{u} = 1$。对于$\mathbf{w} = (-4/5, 3/5)$，我们有$\mathbf{u}^{\mathsf{T}}\mathbf{w} = 0$，所以$S\mathbf{w} = -\mathbf{w}$。因此$S$是过$\mathbf{u}$的直线的反射。$S = \frac{1}{25}\begin{bmatrix} -7 & 24 \\ 24 & 7 \end{bmatrix}$，$S^{\mathsf{T}} S = I$和$\det S = (-49 - 576)/625 = -1$。（A1，第10.6节）
3. $(1, 2, 3) \times (0, 1, 1) = (2 \cdot 1 - 3 \cdot 1, 3 \cdot 0 - 1 \cdot 1, 1 \cdot 1 - 2 \cdot 0) = (-1, -1, 1)$。它与两个向量的点积分别是$-1 - 2 + 3 = 0$和$-1 + 1 = 0$。（A1，第1.6节。）
4. 按第一行的余子式：$1(1 \cdot 0 - 3 \cdot 1) - 2(0 \cdot 0 - 3 \cdot 2) + 1(0 \cdot 1 - 1 \cdot 2) = -3 + 12 - 2 = 7$。（A1，第7.5节。）
5. 特征多项式是 $(3 - \lambda)^2 - 1$，根为 4 和 2。单位特征向量是 $(1, 1)/\sqrt{2}$（对应特征值 4）和 $(1, -1)/\sqrt{2}$（对应特征值 2），且它们互相正交。（A1，第12.1和12.2节）
6. $\lVert Q\mathbf{x} \rVert^2 = (Q\mathbf{x})^{\mathsf{T}} Q\mathbf{x} = \mathbf{x}^{\mathsf{T}} Q^{\mathsf{T}} Q \mathbf{x} = \mathbf{x}^{\mathsf{T}}\mathbf{x} = \lVert \mathbf{x} \rVert^2$也 $1 = \det I = \det(Q^{\mathsf{T}})\det Q = (\det Q)^2$，所以 $\det Q = \pm 1$。（A1，第10.6节。）
7. 平移是$\begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$。关于$(1, 0)$的旋转，等于先平移$(-1, 0)$，再关于原点旋转，然后平移$(1, 0)$，所以它的矩阵是$\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix}$。它固定$(1, 0, 1)$，这是应该的。（A1，第6.7节。）
8. 配方法：$q = (x + y)^2 + y^2 - z^2$。在新的坐标$u = x + y$$v = y$$w = z$下，形式变为$u^2 + v^2 - w^2$，因此符号为两个正号和一个负号，$(2, 1)$。由西尔维斯特惯性定律可知，所有其他对角形式的$q$具有相同的符号。（A2，第10.4节）
9. $\mathbb{Z}/5\mathbb{Z}$是一个域，因为5是质数。$\mathbb{Z}/4\mathbb{Z}$不是：$2 \cdot 2 = 0$，所以2没有逆元。在$\mathbb{Z}/7\mathbb{Z}$中，$3 \cdot 5 = 15 = 1$，所以3的逆元是5。（A2，第1.1节）
10. $s r s = r^{-1} = r^3$：反射会逆转旋转的方向。反射包含四个元素$s$、$rs$、$r^2 s$和$r^3 s$：两条对角线上的反射和两条通过相对边中点的直线上的反射。（A3，第1.4节）
11. 每个面都可以转到另一个面，因此轨道有6个元素。则 $|G| = 6 \cdot 4 = 24$。（A3，第4.2和4.3节）
12. 设$g(x) = ax + c$，则$g^{-1}(x) = (x - c)/a$。于是$g(g^{-1}(x) + b) = x + ab$，是平移。所以每个平移的共轭都是平移，且$N$是正规子群。对于$g(x) = ax$，$x \mapsto x + b$的共轭是$x \mapsto x + ab$。群$G$是$N$与映射$x \mapsto ax$构成的群的半直积。（A3，第3.3节和第7.3节。）
13. 是的，四个旋转构成一个阶为8的群中的指数为2的子群。指数为2的子群是正规子群，因为它的左陪集和右陪集都是该子群及其补集。（A3，第3.3节）
14. 在三角形$ABC$和$ACB$中，边$AB$和$AC$分别与边$AC$和$AB$长度相等，且$A$处的角是同一个角。由SAS，这两个三角形全等，其中$B$对应$C$。所以$B$处的角等于$C$处的角。（S16，第2.3节）
15. 最大的角对着边7。$\cos C = (3^2 + 5^2 - 7^2)/(2 \cdot 3 \cdot 5) = -15/30 = -1/2$，所以$C = 120^\circ$。内角和是$180^\circ$，所以另外两个角的和是$60^\circ$。（S19，第4.3节；S16，第3.4节）
