---
title: 紧群上的平均
---

紧群的哈尔测度总质量为$1$，并且左右都不变。因此，可以对群上的函数求平均。对于有限群，这就是把有限和除以元素个数。

设$V$是有限维的实或复向量空间，设$\rho \colon G \to GL(V)$是连续同态。由@thm:gexp-continuous-smooth可知它是光滑的。我们称它为$G$在$V$上的一个表示。子空间$W$称为不变的，如果对所有$g \in G$都有$\rho(g)W \subseteq W$。取值于$V$的连续函数的积分按每个坐标分别取。在复的情形，标量积是埃尔米特内积。

::: theorem thm:lhaa-averaging (不变的标量积) {lean="none: the proof is long and is left to a later pass"}
设$\rho$是紧致李群$G$在$V$上的一个表示。则在$V$上存在一个标量积，使得
$$ \langle \rho(g)v, \rho(g)w \rangle = \langle v, w \rangle \qquad \text{for all } g \in G , \; v, w \in V . $$
:::

::: proof
在$V$上任取一个标量积$(\ ,\ )$，并令
$$ \langle v, w \rangle = \int_G \big( \rho(x)v, \rho(x)w \big) \, dx . $$ {#eq:lhaa-average}
被积函数在紧集$G$上连续。积分与$(\ ,\ )$一样是线性的；并且对于$v \ne 0$，$\langle v, v \rangle$的被积函数处处为正，因此$\langle v, v \rangle > 0$。如果把$v, w$换成$\rho(g)v, \rho(g)w$，那么$\rho(x)$就变成$\rho(xg)$。积分保持不变，因为$\mu_G$是右不变的。
:::

::: corollary cor:lhaa-complete-reducibility (完全可约性) {lean="none: the proof needs the invariant scalar product, which this library has not stated yet"}
设$\rho$是紧李群在$V$上的一个表示。每个不变子空间$W$都有不变补空间。因此，$V$是不可约不变子空间的直和。不可约的意思是：子空间不是$0$，并且除了$0$和自身之外，不包含其他不变子空间。
:::

::: proof
设$W^\perp$是一个不变标量积下的正交补。如果$w' \in W^\perp$和$w \in W$，那么$\langle \rho(g)w', w \rangle = \langle w', \rho(g^{-1})w \rangle = 0$。所以$W^\perp$是不变的。第二个结论可由对$\dim V$的归纳法得出。
:::

对于非紧致的群$\mathbb{R}$，此命题不成立。在表示$t \mapsto \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$中，直线$\mathbb{R}\mathbf{e}_1$是不变的，且没有不变补空间。

::: proposition prop:lhaa-orthogonal (紧矩阵群) {lean="none: the proof needs the invariant scalar product, which this library has not stated yet"}
设$K$是$GL(n, \mathbb{R})$的紧子群。那么存在$A \in GL(n, \mathbb{R})$，使得$AKA^{-1} \subseteq O(n)$。$GL(n, \mathbb{C})$的紧子群与$U(n)$的一个子群共轭。
:::

::: proof
$K$是闭的，因此是李群。$\mathbb{R}^n$上的不变标量积具有形式$\langle v, w \rangle = v^{\mathsf{T}}Sw$，其中$S$是对称正定的。写成$S = A^{\mathsf{T}}A$，其中$A$可逆。于是$|Av|^2 = \langle v, v \rangle$，所以对$k \in K$有$|AkA^{-1}v|^2 = \langle kA^{-1}v, kA^{-1}v \rangle = \langle A^{-1}v, A^{-1}v \rangle = |v|^2$。因此$AkA^{-1}$是正交的。复情形相同，把$A^*$换成相应的共轭转置。
:::

@fig:lhaa-average展示了一组三个旋转的平均。我们用单位椭圆$\langle v, v \rangle = 1$来画出标量积。

::: figure fig:lhaa-average {fig=g12-lhaa-average width=0.62}
标量积的单位椭圆$\frac14x_1y_1 + x_2y_2$及其在旋转角度$120^\circ$和$240^\circ$下的像。三个标量积的平均值为$\frac58(x_1y_1 + x_2y_2)$。其单位曲线是半径为$\sqrt{8/5} \approx 1.265$的圆。
:::

向量也可以求平均。对$v \in V$，令$Pv = \int_G \rho(x)v \, dx$。由左不变性，$\rho(g)Pv = Pv$；如果所有$\rho(g)$都固定$v$，那么$Pv = v$。因此，$P$是$V$到子空间$V^G$上的投影，这个子空间由$G$固定的向量组成。投影的迹等于其像的维数，所以
$$ \int_G \operatorname{tr}\rho(x) \, dx = \dim V^G . $$ {#eq:lhaa-trace}

::: example ex:lhaa-trace (平方迹的平均值)
让$SO(3)$通过$\rho(g)B = gBg^{-1}$作用在实$3 \times 3$矩阵上。在矩阵单位的基下，$\rho(g)$的迹是$\sum_{i,j} g_{ii}(g^{-1})_{jj} = (\operatorname{tr} g)^2$，因为$\operatorname{tr} g^{-1} = \operatorname{tr} g$。矩阵$B$被固定，当且仅当它与所有旋转都可交换。这样，它与绕各轴转$180^\circ$也可交换，所以它是对角矩阵；它也与转$90^\circ$可交换，所以它是$cI$。因此，$(\operatorname{tr} g)^2$的平均值是$1$。
:::

## 紧群的李代数

紧群的伴随表示具有不变的标量积。

::: definition def:lhaa-compact-algebra (紧李代数)
有限维实李代数$\mathfrak{g}$若具有一个标量积，使得下文成立，则称为**紧李代数**。
$$ \langle [X, Y], Z \rangle = -\langle Y, [X, Z] \rangle \qquad \text{for all } X, Y, Z \in \mathfrak{g} . $$ {#eq:lhaa-invariant}
:::

::: lean def:lhaa-compact-algebra
:::

这样的标量积称为不变的，见@def:kill-invariant。该条件说明每个$\operatorname{ad} X$都是反对称的。

::: theorem thm:lhaa-compact-algebra (紧李代数) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设$\mathfrak{g}$为有限维实李代数。下列条件等价：

1. $\mathfrak{g}$是紧李代数。
2. $\mathfrak{g} = \mathfrak{z}(\mathfrak{g}) \oplus \mathfrak{s}$，其中$\mathfrak{z}(\mathfrak{g})$是中心，$\mathfrak{s}$是一个理想，其基灵型为负定。
3. $\mathfrak{g}$是紧致李群的李代数。

这时$\mathfrak{s} = [\mathfrak{g}, \mathfrak{g}]$。
:::

::: proof
*从 3 到 1。* 取一个在$\operatorname{Ad}(G)$下不变的标量积。对$\langle \operatorname{Ad}(\exp tX)Y, \operatorname{Ad}(\exp tX)Z \rangle = \langle Y, Z \rangle$在$t = 0$处求导。由@eq:gliea-ad可知，结果就是@eq:lhaa-invariant。

*从 1 到 2。* 设$\mathfrak{s}$是$\mathfrak{z}(\mathfrak{g})$的正交补。它是一个理想：对$Y \in \mathfrak{s}$，以及$\langle [X, Y], Z \rangle = -\langle Y, [X, Z] \rangle = 0$中属于中心的$Z$。设$X \in \mathfrak{g}$，并设$e_1, \dots, e_n$是$\mathfrak{g}$的一组标准正交基。由于$\operatorname{ad} X$是反对称的，
$$ \kappa(X, X) = \operatorname{tr}(\operatorname{ad} X)^2 = -\sum_i |[X, e_i]|^2 \le 0 , $$ {#eq:lhaa-killing-negative}
而这只在$X$属于中心时才等于$0$。所以$\kappa$在$\mathfrak{s}$上是负定的。对$X \in \mathfrak{s}$，映射$\operatorname{ad} X$在中心上为$0$，并且保持$\mathfrak{s}$不变。因此，$\kappa$在$\mathfrak{s}$上就是$\mathfrak{s}$的基灵型。

*从 2 到 3。* 设$k = \dim\mathfrak{z}(\mathfrak{g})$。环面$T^k$是紧的，其李代数为$\mathbb{R}^k$。设$\kappa$是$\mathfrak{s}$的基灵型，设$K = \operatorname{Aut}(\mathfrak{s})$是李代数$\mathfrak{s}$的自同构群。它是$GL(\mathfrak{s})$的闭子群。由@prop:kill-iso可知，它位于标量积$-\kappa$的正交群中，因此是紧的。由@eq:gsub-algebra可知，它的李代数由$\mathfrak{s}$上的线性映射$D$组成，且对所有$t$有$e^{tD} \in K$。对$e^{tD}[Y, Z] = [e^{tD}Y, e^{tD}Z]$在$t = 0$处求导，可看出这样的$D$是导子。若$\mathfrak{s} \ne 0$，则由@thm:kill-cartan-semisimple知它是半单的。于是由@thm:kill-derivations-inner得$D = \operatorname{ad} X$，其中$X \in \mathfrak{s}$。反之，若$D$是导子，则$e^{-tD}[e^{tD}Y, e^{tD}Z]$的导数为$0$，因此它是$[Y, Z]$，且$e^{tD} \in K$。$\mathfrak{s}$的中心是$0$，所以$K$的李代数是$\operatorname{ad}\mathfrak{s} \cong \mathfrak{s}$。因此，$T^k \times K$是紧群，其李代数为$\mathfrak{g}$。

*最后一个结论。* $[\mathfrak{g}, \mathfrak{g}] = [\mathfrak{s}, \mathfrak{s}]$，而这就是$\mathfrak{s}$，因为$\mathfrak{s}$是单理想$L_i = [L_i, L_i]$的直和（@thm:kill-simple-ideals）。
:::

所以$\mathfrak{u}(n)$是紧的，中心为$i\mathbb{R}I$，并且$\mathfrak{s} = \mathfrak{su}(n)$。代数$\mathfrak{sl}(2, \mathbb{R})$不是紧的，因为它的基灵型既有正值也有负值。

::: pitfall pit:lhaa-compact-algebra
具有紧致李代数的李群未必是紧致的。群 $\mathbb{R}$ 的代数与圆群相同。
:::

::: check chk:lhaa-averaging
1. 在@thm:lhaa-averaging的证明中，哪两处用到了$G$是紧的这个条件？
2. 求$gBg^{-1}$在$g \in SO(3)$上的平均，其中$B$是实的$3 \times 3$矩阵。
3. 映射$ax + b$所成群构成的群的李代数是紧的吗？
:::
