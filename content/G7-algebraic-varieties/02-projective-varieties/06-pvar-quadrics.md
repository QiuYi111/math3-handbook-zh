---
title: 坐标变换与二次曲线、二次曲面
---

## 射影线性群

一个可逆矩阵$A$的大小为$n + 1$，将经过$0$的直线映射到经过$0$的直线。因此，它给出了$\mathbb{P}^n$的一个双射$[a] \mapsto [Aa]$，我们称之为*射影变换*或*坐标变换*。

::: lemma lem:pvar-pgl (等价的射影映射) {lean="none: Mathlib has the projective linear group as a quotient of GL by the scalars, but not the action of a matrix on Projectivization with this criterion"}
两个可逆矩阵$A$和$B$在$\mathbb{P}^n$上产生相同的射影映射，当且仅当$B = \lambda A$对某个$\lambda \ne 0$在$k$中成立。
:::

::: proof
若$B = \lambda A$，则$[Ba] = [Aa]$对所有$a$成立。反过来，设这两个映射相等。那么$M = A^{-1}B$固定每个点，所以每个非零向量都是$M$的特征向量。取相互独立的$u$和$v$，令$Mu = \lambda u$、$Mv = \mu v$、$M(u + v) = \nu(u + v)$。比较系数得$\lambda = \nu = \mu$。所以所有特征值都相等，$M = \lambda I$，从而$B = \lambda A$。
:::

所以射影映射的群是$\mathrm{PGL}_{n + 1}(k)$，即群$\mathrm{GL}_{n + 1}(k)$模去单位矩阵的非零倍。射影映射$T : [a] \mapsto [Aa]$把形式$F(x)$的零点集映为形式$F(A^{-1}x)$的零点集，后者是次数相同的形式。所以$T$是同胚，并把线性子空间映成维数相同的线性子空间。如果有一个射影映射把一个簇映到另一个簇，就称这两个簇*射影等价*。射影映射可以把任意超平面映到任意另一个超平面，所以无穷远超平面在这里没有特殊地位。

::: example ex:pvar-swap (从抛物线到双曲线)
射影映射$[x : y : z] \mapsto [y : z : x]$把曲线$x^2 = yz$映到曲线$z^2 = xy$。在$z = 1$中，第一条曲线是抛物线$y = x^2$，第二条是双曲线$xy = 1$。在仿射坐标里，这个映射是$(x, y) \mapsto (y/x, \, 1/x)$。直线$x = 0$映到无穷远处。
:::

## 按秩分类的二次曲面

设$\operatorname{char} k \ne 2$。关于$x_0, \dots, x_n$的$2$次形式$Q$可以写成$Q(x) = x^{\mathsf T}Mx$，当且仅当存在唯一的对称矩阵$M$，其中元素$m_{ii}$是$x_i^2$的系数，而$m_{ij}$是$x_ix_j$的系数的一半（A2，@thm:form-polarization）。形式$Q$的*秩*就是矩阵$M$的秩。坐标变换把$M$换成合同矩阵$P^{\mathsf T}MP$，所以不改变秩。

::: theorem thm:pvar-quadrics (按秩分类的二次曲面）{lean="none: Mathlib 有二次型的对角化，但没有标准型 x_0^2 + ... + x_(r-1)^2 over an algebraically closed field with the classes of quadrics in P^n"}
设$k$代数闭，且$\operatorname{char} k \ne 2$。设$n \ge 1$，并设$Q$是$\mathbb{P}^n$上的非零$2$次形式，秩为$r$。

1. 存在可逆矩阵$P$使$Q(Px) = x_0^2 + x_1^2 + \dots + x_{r - 1}^2$。
2. 两个二次曲面$V(Q)$和$V(Q')$射影等价，当且仅当$Q$和$Q'$的秩相同。所以$\mathbb{P}^n$中有$n + 1$类二次曲面，其中$r = 1, \dots, n + 1$。
3. $Q$是两个一次形式的乘积，当且仅当$r \le 2$。
:::

::: proof
1. 矩阵$M$合同于对角矩阵$\operatorname{diag}(d_0, \dots, d_n)$（A2，@thm:form-orthogonal-basis）。合同变换保持秩，所以恰好有$r$个$d_i$不等于$0$，重排坐标后它们是$d_0, \dots, d_{r - 1}$。域中有$c_i$满足$c_i^2 = d_i$。对$i < r$，把$x_i$换成$x_i/c_i$。
2. 若秩相同，第一部分给出从每个二次曲面到二次曲面$x_0^2 + \dots + x_{r - 1}^2 = 0$的射影映射，所以它们等价。反过来，设射影映射把$V(Q)$映到$V(Q')$。在$Q'$中作坐标变换（秩不变），并且可以假设$V(Q) = V(Q')$。由@thm:pvar-nullstellensatz，得$\operatorname{rad}(Q) = \operatorname{rad}(Q')$，因为由@prop:pvar-line-hypersurface得$V(Q) \ne \emptyset$。若$Q$无重因式，则$\operatorname{rad}(Q) = (Q)$，所以$Q$整除$Q'$。两者次数都是$2$，所以$Q' = cQ$，秩也相同。若$Q'$也无重因式，结论同样成立。若两者都有重因式，则各自是某个一次形式的常数倍平方，两者秩都是$1$。
3. 若$r \le 2$，由第一部分可以取$Q = x_0^2$或$Q = x_0^2 + x_1^2 = (x_0 + ix_1)(x_0 - ix_1)$，其中$i^2 = -1$。反过来，设$Q = \ell m$，其中$\ell$和$m$是一次形式。选取坐标，使$\ell$为$y_0$，而$m$为$cy_0$或$y_1$。在这些坐标下，$Q$的矩阵除左上角$2$阶块之外都是$0$，所以$r \le 2$。
:::

$M$的核有几何意义。在第一部分的坐标中，它是$x_0 = \dots = x_{r - 1} = 0$，而$n - r$维线性子空间$\mathbb{P}(\ker M)$是二次曲面的*顶点*。当$n \ge 2$时，秩为$r \le n$的二次曲面是一个锥面：它是把曲面上各点与顶点中的一点$v$连起来的直线的并。确实，当$Mv = 0$时，$Q(sa + tv) = s^2Q(a)$。图@fig:pvar-ranks展示了$\mathbb{P}^3$中的四种情形。

::: figure fig:pvar-ranks {fig=g7-pvar-ranks width=0.98}
按秩分类的$\mathbb{P}^3$中的二次曲面，只看一个仿射部分。(a) 秩$4$，是曲面$x^2 + y^2 - z^2 = 1$，上面有两族直线。(b) 秩$3$，是以【…】为顶点的锥面。(c) 秩$2$，是两个平面。(d) 秩$1$，是一个平面算两次。图中只画了实点。
:::

在$\mathbb{R}$上分类更多：$x_0^2 + x_1^2 - x_2^2$和$x_0^2 + x_1^2 + x_2^2$的秩相同，但只有前者有实零点。在$k$上，二次曲线有三类：秩为$3$的二次曲线、一对直线，以及一条二重直线。

::: example ex:pvar-rank-example (求秩)
设$Q = x^2 + 2xy + 4yz - 4z^2$。配方得$Q = (x + y)^2 - y^2 + 4yz - 4z^2 = (x + y)^2 - (y - 2z)^2$。所以秩为$2$，且$Q = (x + 2y - 2z)(x + 2z)$。这条二次曲线是一对直线，它们相交于顶点$[-2 : 2 : 1]$。
:::

## 秩为3的圆锥面

由@thm:pvar-quadrics，当$\operatorname{char} k \ne 2$时，所有秩为$3$的二次曲线射影等价。这回答了第 1 节的问题。椭圆、抛物线和双曲线在$\mathbb{C}$上的闭包是同一条曲线，只是从三块里看到。它的一个好方程是$xz = y^2$，因为它自带全部点的清单。

::: proposition prop:pvar-conic-line (圆锥曲线作为一条直线) {lean="none: the bijection from P^1 to the conic xz = y^2 is a computation with representatives in Projectivization that Mathlib does not give as a short proof"}
映射$[s : t] \mapsto [s^2 : st : t^2]$是从$\mathbb{P}^1$到$\mathbb{P}^2$中二次曲线$V(xz - y^2)$的双射。这对任何域都成立。
:::

::: proof
这个映射是良定义的：把$s$和$t$同时乘以$\lambda$，三个坐标都乘上$\lambda^2$，且它们不全为$0$。像点落在二次曲线上。设$[a : b : c]$满足$ac = b^2$。若$a \ne 0$，可以取$a = 1$，于是$c = b^2$，这个点是$[1 : b]$的像。没有别的点映到它，因为$s \ne 0$和$t/s = b$已经确定。若$a = 0$，则$b = 0$，这个点是$[0 : 0 : 1]$，只是$[0 : 1]$的像。
:::

取$s = 1$，这就是从$\mathbb{A}^1$到二次曲线的映射$t \mapsto [1 : t : t^2]$。它漏掉二次曲线上的一个点，即$t = \infty$的像。第 3 章说明，这条二次曲线与$\mathbb{P}^1$是同构的簇。

::: pitfall pit:pvar-char-two (特征为 2)
在特征$2$下，$2$次形式一般不能写成对称矩阵的形式，因为系数的一半取不了。对角形式$\sum_i d_ix_i^2$在那里就是线性形式$\sum_i c_ix_i$的平方，其中$c_i^2 = d_i$。所以$x^2 + yz$不是平方，没有对角形式。@exr:pvar-char-two展示了这条二次曲线的一个性质，秩为$3$的二次曲线在其他特征下都不具有这个性质。
:::

::: check chk:pvar-quadrics
1. $x_0x_1 + x_2x_3$的秩是多少？$x_0x_1$的秩是多少？
2. $\mathbb{P}^n$上哪些矩阵给出恒等映射？
3. $\mathbb{P}^3$中秩为$3$的二次曲面：它的顶点是什么？
:::
