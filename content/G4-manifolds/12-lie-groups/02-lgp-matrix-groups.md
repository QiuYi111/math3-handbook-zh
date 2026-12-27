---
title: 矩阵群
---

平面的旋转是矩阵$\begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$，它们的乘积会相加角度，例如$e^{it} \in S^1$所示。因此，$SO(2)$与$S^1$是同一个李群，以两种形式存在：一种在$\mathrm{GL}_2(\mathbb{R})$中，另一种在$\mathbb{C}$中。许多李群以水平集的形式存在于$\mathrm{GL}_n(\mathbb{R})$中，第三章已发现其中几个。

## 是子流形的子群

设$H$是李群$G$的一个子群，且也是嵌入的流形。乘积$H \times H \to G$是$m$的限制，因此是光滑的，其值位于$H$中。由@thm:sie-immersed-smooth可知，它作为映射到$H$是光滑的，逆映射也是如此。所以$H$是一个李群。

::: definition def:lgp-matrix-lie-group (矩阵李群)
一个**矩阵李群**是$\mathrm{GL}_n(\mathbb{R})$的一个子群，且是$\mathrm{GL}_n(\mathbb{R})$的一个闭集和嵌入流形。
:::

::: lean def:lgp-matrix-lie-group
:::

由@sec:lgp-closed-subgroups可知，第二个条件可由第一个条件推出：$\mathrm{GL}_n(\mathbb{R})$的每一个闭子群都是一个子流形。复矩阵$A + iB$作为实矩阵$\begin{pmatrix} A & -B \\ B & A \end{pmatrix}$作用于$\mathbb{C}^n = \mathbb{R}^{2n}$。这使得$\mathrm{GL}_n(\mathbb{C})$作为闭子群包含在$\mathrm{GL}_{2n}(\mathbb{R})$中，因此复矩阵群也属于矩阵李群。

我们用$A^* = \bar{A}^{\mathsf{T}}$表示共轭转置，用$J = \operatorname{diag}(1, 1, -1)$。下一命题中的群分别是正交群$O(n)$、特殊正交群$SO(n)$和特殊线性群$SL(n, \mathbb{R})$。它们还包括酉群$U(n) = \{ A \in \mathrm{GL}_n(\mathbb{C}) : A^* A = I \}$、特殊酉群$SU(n) = \{ A \in U(n) : \det A = 1 \}$以及$O(2, 1)$群的@prop:sie-lorentz。

::: proposition prop:lgp-dimensions (经典群) {lean="none: Mathlib has the classical matrix groups, but not their structure as Lie groups"}
表中每一组都是一个矩阵李群，其维度及在$I$处的切空间如所示。

| 组 | 维度 | 在 $I$ 处的切空间 |
| --- | --- | --- |
| $O(n)$, $SO(n)$ | $n(n-1)/2$ | $B^{\mathsf{T}} = -B$ |
| $SL(n, \mathbb{R})$ | $n^2 - 1$ | $\operatorname{tr} B = 0$ |
| $U(n)$ | $n^2$ | $B^* = -B$ |
| $SU(n)$ | $n^2 - 1$ | $B^* = -B$ 和 $\operatorname{tr} B = 0$ |
| $O(2, 1)$ | $3$ | $B^{\mathsf{T}} J + J B = 0$ |

群 $O(n)$、$SO(n)$、$U(n)$ 和 $SU(n)$ 是紧群，而 $SL(n, \mathbb{R})$ 对于 $n \ge 2$ 和 $O(2, 1)$ 则不是。
:::

::: proof
每组由矩阵元素的多项式方程定义，因此在$\mathrm{GL}_n$中封闭。群$O(n)$和$SO(n)$是@prop:sie-orthogonal-group，$SL(n, \mathbb{R})$是跟随其后的$\det$的水平集，而$O(2, 1)$是@prop:sie-lorentz。矩阵$\operatorname{diag}(t, 1/t, 1, \dots, 1)$表明$SL(n, \mathbb{R})$无界。

对于$U(n)$，设$F(A) = A^* A$，这是一个从$M(n, \mathbb{C}) = \mathbb{R}^{2n^2}$到矩阵空间$\mathrm{Herm}(n)$的映射，其中矩阵具有$C^* = C$，实维数为$n^2$。则$dF_A(B) = B^* A + A^* B$。对于$A \in U(n)$和$C \in \mathrm{Herm}(n)$，矩阵$B = AC/2$给出$B^* A + A^* B = C$，与$O(n)$的情况完全相同。因此$I$是正则值，$U(n)$的维数为$2n^2 - n^2 = n^2$，其在$I$处的切空间为$\ker dF_I = \{ B : B^* + B = 0 \}$。酉矩阵的列是$\mathbb{C}^n$中的单位向量，所以$U(n)$有界且紧致。

对于$SU(n)$，映射$\det \colon U(n) \to S^1$的值域在$S^1$中，因为$|\det A|^2 = \det(A^* A) = 1$。曲线$A \operatorname{diag}(e^{it}, 1, \dots, 1)$位于$U(n)$中，其行列式$e^{it} \det A$以非零速度绕行$S^1$。所以$d\det_A$是onto$T S^1$，而$SU(n) = \det^{-1}(1)$是维度为$n^2 - 1$的正则水平集。它的切空间是$d\det_I(B) = \operatorname{tr} B$在$T_I U(n)$上的核。
:::

表格给出了$U(1) = S^1$关于$n = 1$和$SO(2) = S^1$关于$n = 2$，两者均为维度$1$。$SO(3)$和$O(2, 1)$的维度均为$3$，而@sec:lgp-link-g2对二者进行比较。

## 群 SU(2) 是一个球体。

一个矩阵$A \in SU(2)$的第一列是单位列向量$(\alpha, \beta) \in \mathbb{C}^2$，其第二列是一个与第一列正交的单位向量。这样的向量是$\lambda(-\bar{\beta}, \bar{\alpha})$与$|\lambda| = 1$的乘积，然后$\det A = \lambda(|\alpha|^2 + |\beta|^2) = \lambda$。因此$\det A = 1$迫使
$$ A = \begin{pmatrix} \alpha & -\bar{\beta} \\ \beta & \bar{\alpha} \end{pmatrix} , \qquad |\alpha|^2 + |\beta|^2 = 1 . $$ {#eq:lgp-su2}
映射$A \mapsto (\alpha, \beta)$是某个线性映射的限制，它是从$SU(2)$到$S^3 \subset \mathbb{C}^2$的微分同胚。它保持了在@sec:lgp-lie-groups中发现的$S^3$的群结构。将四元数$q = a + bi + cj + dk$映射为
$$ \varphi(q) = \begin{pmatrix} a + bi & -c - di \\ c - di & a - bi \end{pmatrix} . $$ {#eq:lgp-quaternion-matrix}
映射$\varphi$是线性的，而$\varphi(i)^2 = \varphi(j)^2 = \varphi(k)^2 = -I$和$\varphi(i)\varphi(j) = \varphi(k)$通过直接乘法得到。因此，$\varphi$遵守规则@eq:lgp-hamilton且具有乘法性质，满足$\det \varphi(q) = |q|^2$。其形式为@eq:lgp-su2，其中$\alpha = a + bi$和$\beta = c - di$。所以$\varphi$是从单位四元数到$SU(2)$的李群同构。

## 组成部分

群$O(2)$由两个圆组成，即旋转和反射（@fig:sie-orthogonal）。同样地，$\det \colon O(n) \to \{ 1, -1 \}$把$O(n)$分成两个集合$SO(n)$和$\det^{-1}(-1)$，它们既开又闭。对于$n = 3$，第一个集合是连通的：每个旋转都是关于某条轴$\mathbf{n}$的$R(\mathbf{n}, \theta)$（@lem:smf-axis），并且$t \mapsto R(\mathbf{n}, t\theta)$将它连接到$I$。乘以$\operatorname{diag}(1, 1, -1)$把$SO(3)$映到另一个集合上。所以$O(3)$恰有两个连通分支。@fig:lgp-orthogonal用标准标架的像来展示这两个分支：旋转保持标架为右手系，另一个分支把它变成左手系。

::: figure fig:lgp-orthogonal {fig=g4-lgp-orthogonal width=1.0}
正交群的两个连通分支。(a)$O(2)$作用在标架$\mathbf{e}_1, \mathbf{e}_2$上：四个旋转的像保持从第一个向量到第二个向量的转向，四个反射的像则使转向反转。(b)$O(3)$作用在$\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$上：一个旋转给出右手标架，旋转后再接$\operatorname{diag}(1, 1, -1)$给出左手标架。
:::

李群 $G$ 中包含 $e$ 的成分是它的恒等分量 $G_e$。对于 $O(3)$ 来说，它是 $SO(3)$。路径论证表明 $G_e$ 是一个子群，且在 $G$ 中开。下一个引理说明，连通群的一个小部分如何控制整个群。

::: lemma lem:lgp-generated (一个邻域生成)
设$G$是一个连通李群，设$U$是包含$e$的一个开集。则$G$中的每一个元素都是$U$中元素及其逆元的乘积$u_1 u_2 \cdots u_k$。
:::

::: proof
设$H$为这些乘积的集合，是$G$的一个子群。对于$h \in H$，开集$hU$包含于$H$，因此$H$是开集。每个陪集$gH$也是开集，因为它是$H$在微同胚$L_g$下的像。$H$的补集是若干个陪集的并，因此是开集，$H$是闭集。由于$G$是连通的且$H \ne \emptyset$，故$H = G$。
:::

::: lean lem:lgp-generated
:::

## 洛伦兹群与双曲面

G2 把双曲平面构造为上叶$\mathbf{H}^2 = \{ x^2 + y^2 - z^2 = -1, z > 0 \}$（@def:hyb-hyperboloid），并在矩阵群$O^+(2, 1)$中找到了它的运动，这些矩阵属于$O(2, 1)$，且保持上叶（@def:hyb-lorentz-group）。由@lem:hyb-keep-sheet可知，这些就是满足$a_{33} > 0$的矩阵；由@prop:sie-lorentz可知，它们构成$O(2, 1)$的一个既开又闭的子群。所以$O^+(2, 1)$是维数为$3$的矩阵李群。它包含绕$z$轴的旋转$R_\theta$和 G2 中的推进$B_t$，并且@sec:lgp-actions表明它作用在$\mathbf{H}^2$上，就像$SO(3)$作用在$S^2$上一样。

::: check chk:lgp-matrix-groups
1. 求$SO(4)$、$SL(3, \mathbb{R})$和$U(3)$的维度。
2. 把四元数$\frac{1}{2}(1 + i + j + k)$按@eq:lgp-quaternion-matrix写成$SU(2)$中的矩阵，并验证其行列式为$1$。
3. 证明$\mathrm{GL}_n(\mathbb{R})$有两个部分，即集合$\det > 0$和$\det < 0$，已知其中一部分是连通的。哪一个部分是恒等分量？
:::
