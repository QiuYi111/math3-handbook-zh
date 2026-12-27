---
title: 联络
---

第2.1节的两条规则对任何向量丛的截面都成立。

设$\pi \colon E \to M$为一个秩为$r$（@def:vbd-vector-bundle）的向量丛，其光滑截面的空间记为$\Gamma(E)$。我们也允许复向量丛，其纤维是维度为$r$的复向量空间，且局部平凡化在纤维上是复线性的。

::: definition def:lcc-connection (联络)
一个向量丛上的**联络**$E \to M$是一个映射$\nabla \colon \mathfrak{X}(M) \times \Gamma(E) \to \Gamma(E)$，记作$(X, s) \mapsto \nabla_X s$，它在$X$和$s$上是可加的，并且对每个光滑函数$f$满足
$$ \nabla_{fX} s = f \, \nabla_X s , \qquad \nabla_X(fs) = (Xf) \, s + f \, \nabla_X s . $$ {#eq:lcc-connection}
$\nabla_X s$是$s$沿$X$的协变导数。对于复向量丛，$\nabla_X$在$\mathbb{C}$上是线性的，且$f$在第二条规则中可能有复数值。
:::

::: example ex:lcc-trivial (平凡丛)
$M \times \mathbb{R}^r$的截面是函数的向量$s = (s^1, \dots, s^r)$。映射$\nabla_X s = Xs = (Xs^1, \dots, Xs^r)$是一个联络，即平凡联络。设$A$是$M$上的$r \times r$矩阵，元素为$1$-形式。则$\nabla_X s = Xs + A(X) s$也是联络，因为附加项对$X$和$s$都关于函数线性。
:::

::: example ex:lcc-projection (投影)
设$M$是$\mathbb{R}^N$的一个子流形。在$M$上的向量场$Y$是映射$M \to \mathbb{R}^N$，且满足$Y_p \in T_pM$。定义$\nabla_X Y = (XY)^\top$，即普通导数在切空间上的正交投影。由于$f Y$是切向量，故有$(X(fY))^\top = (Xf) Y + f (XY)^\top$。因此$\nabla$是$TM$上的一个联络。对于$M \times \mathbb{R}^N$的每一个子丛，例如法丛，也是如此成立。我们称之为投影联络。
:::

## 联络是局部的

::: lemma lem:lcc-local (局部性)
设$\nabla$是$E$上的联络，并设$p \in M$。值$(\nabla_X s)_p$只依赖于向量$X_p$和$s$在$p$任意小邻域内的取值。
:::

::: proof
由可加性，我们只需证明：若$s = 0$在$p$附近，以及若$X_p = 0$，则$(\nabla_X s)_p = 0$。

设$s = 0$在开集$U \ni p$上。取光滑函数$f$，满足$f(p) = 1$，且支集在$U$中。则$fs = 0$，所以$0 = \nabla_X(fs)_p = (Xf)(p) \, s_p + f(p) (\nabla_X s)_p = (\nabla_X s)_p$。

设$X_p = 0$。在$p$处取一个坐标卡$(U, (x^i))$，满足$X = X^i \partial_i$在$U$上，并取一个函数$\chi$，满足$\chi(p) = 1$且支集包含在$U$中。若将这些场$\chi \partial_i$和函数$\chi X^i$用$0$延拓，则它们在整个$M$上有定义。于是$\chi^2 X = (\chi X^i)(\chi \partial_i)$，所以$(\nabla_X s)_p = (\nabla_{\chi^2 X} s)_p = X^i(p) \, (\nabla_{\chi \partial_i} s)_p = 0$。
:::

所以，对向量$v \in T_pM$和只在$p$附近有定义的截面$s$，$\nabla_v s \in E_p$有意义。特别地，$E$上的联络可限制到每个开集上。

## 向量丛上的所有联络

证明的后半部分给出一个一般事实。设$A \colon \mathfrak{X}(M) \times \Gamma(E) \to \Gamma(E)$在两个变量上关于函数是线性的。则$A(X, s)_p$仅依赖于$X_p$和$s_p$。因此$A$是定义在$M$上的$1$-形式，其值在丛$\operatorname{End} E$中，且在$p$处的纤维是线性映射空间$E_p \to E_p$。简言之，关于函数是线性的映射就是张量。

::: proposition prop:lcc-affine (联络空间)
1. 每一个向量丛都有一个联络。
2. 若$\nabla$和$\nabla'$是$E$上的联络，则$A = \nabla' - \nabla$是取值于$\operatorname{End} E$的$1$形式。反之，对每个这样的$A$，$\nabla + A$都是联络。
:::

::: proof
对于2，用$\nabla'$的规则减去$\nabla$的规则。项$(Xf) s$抵消，所以$A(X, fs) = f A(X, s)$。两者对$X$都关于函数线性，所以$A$是张量。逆命题是同样的计算。

对于1，用开集$U_\alpha$覆盖$M$，使$E$在每个开集上有标架。该标架在$E|_{U_\alpha}$上给出平凡联络$\nabla^\alpha$，如@ex:lcc-trivial所示。令$(\chi_\alpha)$为从属于该覆盖（@thm:pou-partition-exists）的单位分解，并设$\nabla_X s = \sum_\alpha \chi_\alpha \nabla^\alpha_X s$。$\nabla$的乘积法则含有项$\sum_\alpha \chi_\alpha (Xf) s = (Xf) s$，因为$\sum_\alpha \chi_\alpha = 1$。其他规则对每一项成立。
:::

所以，$E$上的联络构成一个没有自然原点的仿射空间。它的平移是取值于$\operatorname{End} E$的$1$-形式。

## 联络的矩阵

设$s_1, \dots, s_r$是$E$在开集$U$上的标架。每个$\nabla_X s_j$都是$s_i$的组合，系数对$X$关于函数线性。所以在$U$上存在$1$-形式$\omega^i_j$，满足
$$ \nabla_X s_j = \omega^i_j(X) \, s_i . $$ {#eq:lcc-connection-forms}
形式$\omega^i_j$是$\nabla$在标架中的**联络形式**，$\omega = (\omega^i_j)$是它们的矩阵。上指标是行，所以第$j$列是$s_j$的导数。对截面$s = y^j s_j$，乘积法则给出
$$ \nabla_X s = \big( X y^i + \omega^i_j(X) \, y^j \big) s_i , \qquad \text{in short} \quad \nabla s = dy + \omega y $$ {#eq:lcc-local-formula}
其中$y$是分量列。在带图卡标架$\partial_1, \dots, \partial_n$的切丛上，记作
$$ \nabla_{\partial_i} \partial_j = \Gamma^k_{ij} \, \partial_k , \qquad \omega^k_j = \Gamma^k_{ij} \, dx^i . $$ {#eq:lcc-gamma}
$\Gamma^k_{ij}$是$\nabla$在该坐标系中的克里斯托费尔符号。第一个下标表示导数的方向。然后
$$ \nabla_X Y = \big( X Y^k + \Gamma^k_{ij} X^i Y^j \big) \partial_k . $$ {#eq:lcc-nabla-chart}

::: proposition prop:lcc-connection-matrix (标架变换)
设$s'_j = a^i_j s_i$是$U$上的第二个坐标系，其对应的函数矩阵为可逆矩阵$a$。则$\nabla$在新坐标系中的矩阵为
$$ \omega' = a^{-1} \, da + a^{-1} \omega \, a . $$ {#eq:lcc-change-of-frame}
:::

::: proof
由乘积法则得 $\nabla s'_j = da^i_j \, s_i + a^k_j \, \omega^i_k \, s_i = (da + \omega a)^i_j \, s_i$。旧框架为 $s_i = (a^{-1})^l_i \, s'_l$。因此 $\nabla s'_j = \big( a^{-1}(da + \omega a) \big)^l_j \, s'_l$，括号中的矩阵为 $\omega'$。
:::

$a^{-1} \, da$项是来自@eq:lcc-second-derivatives的二阶导数修正项，其中$a$是雅可比矩阵。

::: example ex:lcc-polar (平面中的极坐标)
在$\mathbb{R}^2 \setminus \{0\}$上，平凡联络在框架$\partial_x, \partial_y$中有$\omega = 0$。单位向量$e_1 = \partial_r$和$e_2 = \frac{1}{r} \partial_\theta$的分量为
$$ a = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix} , \qquad \omega' = a^{-1} \, da = \begin{pmatrix} 0 & -d\theta \\ d\theta & 0 \end{pmatrix} . $$
所以 $\nabla e_1 = d\theta \, e_2$ 和 $\nabla e_2 = -d\theta \, e_1$。
:::

::: example ex:lcc-sphere-frame (球体)
在不含两极的单位球面上，取$e_1 = \partial_\varphi$，指向南方，以及$e_2 = \frac{1}{\sin\varphi} \partial_\theta$，指向东方。第2.1节通过投影计算了联络：沿纬度圈$\nabla_{\partial_\theta} e_2 = -\cos\varphi \, e_1$。同样地，$\partial_\theta e_1 = \cos\varphi \, e_2$在$\mathbb{R}^3$中。沿经线$e_2$保持不变，而$e_1$的导数垂直于球面。所以
$$ \omega = \begin{pmatrix} 0 & -\cos\varphi \, d\theta \\ \cos\varphi \, d\theta & 0 \end{pmatrix} . $$ {#eq:lcc-sphere-forms}
:::

::: pitfall pit:lcc-not-tensor
克里斯托费尔符号不是张量的分量。对于每一个点$p$，甚至存在一个框架具有$\omega_p = 0$：取$a$带有$a(p) = I$和$da_p = -\omega_p$，位于@eq:lcc-change-of-frame。
:::

::: check chk:lcc-connections
1. 设$\nabla$是黎曼流形$M$上$TM$的一个联络。固定向量场$Z$后，$\nabla'_X Y = \nabla_X Y + \langle X, Y \rangle Z$是联络吗？$\nabla'_X Y = 2 \nabla_X Y$呢？
2. 一个实线丛在$U$上具有处处不为零的截面$s$，且满足$\nabla s = \omega s$。在框架$e^h s$中，联络形式是什么？
3. 计算平面在坐标$(r, \theta)$到@ex:lcc-polar下的平凡联络的克里斯托费尔符号。
:::
