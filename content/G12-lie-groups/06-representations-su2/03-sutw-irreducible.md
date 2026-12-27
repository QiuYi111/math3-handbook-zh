---
title: 表示 V_m
---

群 $SU(2)$由矩阵组成
$$ g = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix} , \qquad |a|^2 + |b|^2 = 1 . $$ {#eq:sutw-element}
它作用于$\mathbb{C}^2$中的列向量$z = (z_1, z_2)$，因而也作用于$z$的函数上。对$m \ge 0$，设$V_m$是$z_1, z_2$中次数为$m$的齐次多项式空间，满足
$$ (gp)(z) = p(g^{-1}z) = p(\bar a z_1 - bz_2, \; \bar b z_1 + az_2) . $$ {#eq:sutw-action}
我们曾在@ex:lcor-su2-reps中遇到这种表示。它的维数是$m + 1$。我们取基
$$ p_j = \frac{z_2^{m - j}(-z_1)^j}{\sqrt{(m - j)! \, j!}} , \qquad j = 0, 1, \dots, m . $$ {#eq:sutw-basis}

对角矩阵$d(t) = \operatorname{diag}(e^{it}, e^{-it})$在$SU(2)$中构成一个圆群$T$。由@eq:sutw-action得
$$ d(t)p_j = e^{i(m - 2j)t}p_j . $$ {#eq:sutw-torus-action}
数$m, m - 2, \dots, -m$是$V_m$的[权重]{.idx}，而$p_j$是权重为$m - 2j$的权重向量。

## 李代数的作用

在表示中，对$X \in \mathfrak{su}(2)$和$v$，用$Xv$表示$\exp(tX)v$在$t = 0$处的导数。这是$\mathfrak{su}(2)$的一个表示。$\mathfrak{sl}(2, \mathbb{C})$中的每个矩阵都是形如$X + iY$的矩阵，其中$X, Y \in \mathfrak{su}(2)$唯一（@eq:gliea-skew-hermitian）；由$(X + iY)v = Xv + i(Yv)$可知，代数$\mathfrak{sl}(2, \mathbb{C})$也起作用。在$V_m$上，链式法则给出：对@eq:lgp-sl2-brackets中的矩阵$H, E, F$，
$$ H = -z_1\frac{\partial}{\partial z_1} + z_2\frac{\partial}{\partial z_2} , \qquad E = -z_2\frac{\partial}{\partial z_1} , \qquad F = -z_1\frac{\partial}{\partial z_2} . $$ {#eq:sutw-operators}
把这个结果应用到基上，得到
$$ Hp_j = (m - 2j)p_j , \quad Ep_j = \sqrt{j(m - j + 1)}\,p_{j-1} , \quad Fp_j = \sqrt{(j + 1)(m - j)}\,p_{j+1} , $$ {#eq:sutw-ladder}
其中$p_{-1} = p_{m+1} = 0$（@fig:sutw-weights）。@eq:sutw-basis中的符号和根号使这些因子为正，并且在$E$和$F$处相等。

::: figure fig:sutw-weights {fig=g12-sutw-weights width=0.9}
$V_4$的权重在一条直线上。$E$向上走两步，$F$向下走两步。这些数就是@eq:sutw-ladder的因子。
:::

::: proposition prop:sutw-scalar-product (标量积）{lean="none: 该陈述使用了 SU(2) 的表示 V_m), which this library has not defined yet"}
在$V_m$上使$p_0, \dots, p_m$成为标准正交基的标量积在$SU(2)$下不变。
:::

::: proof
由@eq:sutw-ladder可知，$H$是自伴的，且$E^* = F$。$\mathfrak{su}(2)$中的矩阵形如$X = isH + \beta E - \bar\beta F$，其中$s \in \mathbb{R}$和$\beta \in \mathbb{C}$。因此在$V_m$上有$X^* = -isH + \bar\beta F - \beta E = -X$。故$\exp X$按酉映射作用。指数生成连通群$SU(2)$（@lem:lgp-generated）。
:::

## 分类

::: theorem thm:sutw-irreducible (不可约表示）{lean="none: 该陈述使用了 SU(2) 的表示 V_m), which this library has not defined yet"}
1. 每一个$V_m$都是$SU(2)$的一个不可约表示。
2. $SU(2)$的每个有限维不可约复表示都同构于唯一的$V_m$。
3. 表示$V_m$来自$SO(3)$的一个表示，当且仅当$m$是偶数。$V_{2l}$中的空间，其中$l \ge 0$，维数为$2l + 1$，是$SO(3)$的全部有限维不可约复表示。
:::

::: proof
*第一部分.* 设$U \ne 0$是$V_m$的一个不变子空间。对$u \in U$，$U$中曲线的导数$Xu$属于$U$。所以$H$、$E$和$F$保持$U$不变。所以$U$包含$H$的一个特征向量。由于特征值$m - 2j$互不相同，这个特征向量是某个$p_j$乘以一个常数因子。由@eq:sutw-ladder，$E$和$F$把$p_j$变到所有其他$p_k$。所以$U = V_m$。

*第二部分.* 设$V$是不可约的，且是有限维的。同态$SU(2) \to GL(V)$是光滑的（@thm:gexp-continuous-smooth），所以$\mathfrak{sl}(2, \mathbb{C})$作用于$V$。如果这个代数保持子空间$U$，那么每个满足$X \in \mathfrak{su}(2)$的$\exp X$都保持$U$。这些元素生成连通群$SU(2)$，所以$U = 0$或$U = V$。因此$V$是$\mathfrak{sl}(2, \mathbb{C})$的一个不可约模。第一部分的证明表明，$V_m$也是如此。由@thm:sltw-classification可知，每个维度在同构意义下只有一个不可约模。所以取$m = \dim V - 1$，存在一个与代数交换的线性双射$A \colon V_m \to V$。于是对$X \in \mathfrak{su}(2)$，$A$与$\exp X$交换，从而与整个$SU(2)$交换。不同的$m$给出不同的维数。

*第三部分.* 同态$\rho \colon SU(2) \to SO(3)$是满射，其核为$\{1, -1\}$（@thm:lgp-su2-so3）。元素$-1$在$V_m$上的作用为$p(z) \mapsto p(-z) = (-1)^mp(z)$。如果$g$的作用只依赖于$\rho(g)$，那么$-1$的作用为$1$，所以$m$是偶数。反之，设$m$是偶数。那么$\rho(g) \mapsto (g \text{ on } V_m)$是良定义的同态。它是连续的，因为$SO(3)$是商群$SU(2)/\{1, -1\}$。$SO(3)$的一个表示与它和$\rho$的复合有相同的不变子空间，所以第二部分给出最后的结论。
:::

由@cor:lhaa-complete-reducibility可知，$SU(2)$的每个有限维表示$V$都是一些空间$V_m$的和。记作$V \cong \bigoplus_m a_mV_m$，其中$a_m$是$V_m$的重数。

## 旋转

我们固定映射$\rho$。点$(x, y, z) \in \mathbb{R}^3$对应矩阵
$$ M(x, y, z) = \begin{pmatrix} iz & -y + ix \\ y + ix & -iz \end{pmatrix} \in \mathfrak{su}(2) , \qquad M(\rho(g)v) = g\,M(v)\,g^{-1} . $$ {#eq:sutw-rotation}
这是@thm:lgp-su2-so3在虚四元数的右手标准正交基$-k, j, i$下的映射：$M(x, y, z)$是四元数$-xk + yj + zi$在@eq:lgp-quaternion-matrix中的矩阵。所以$\cos\frac\theta2 + \sin\frac\theta2\,\mathbf{n}$对应绕$\mathbf{n}$转$\theta$的旋转。特别地
$$ d(t) \mapsto \text{the turn by } 2t \text{ about the } z\text{-axis} , \qquad r(\beta) = \begin{pmatrix} \cos\frac\beta2 & -\sin\frac\beta2 \\ \sin\frac\beta2 & \cos\frac\beta2 \end{pmatrix} \mapsto \text{the turn by } \beta \text{ about the } y\text{-axis} . $$ {#eq:sutw-turns}

::: pitfall pit:sutw-half-angle (因子 2)
$d(t)$的参数$t$是旋转角$\theta = 2t$的一半。所以$d(t)$在$p_j$上的作用为$e^{i(m - 2j)t} = e^{i(m/2 - j)\theta}$，而$m/2 - j$是整数，当且仅当$m$是偶数。
:::

::: example ex:sutw-small ($V_1$ 和 $V_2$)
当$m = 1$时，基是$p_0 = z_2$、$p_1 = -z_1$。由@eq:sutw-action，$gp_0 = \bar bz_1 + az_2 = ap_0 - \bar bp_1$和$gp_1 = bp_0 + \bar ap_1$。所以$g$的矩阵就是$g$本身，且$V_1 \cong \mathbb{C}^2$。

当$m = 2$时，空间$V_2$同构于带有旋转$\rho(g)$的$\mathbb{C}^3$。写成$\mathbb{R}^3$上的线性函数，基是
$$ p_0 = -\tfrac{1}{\sqrt2}(x - iy) , \qquad p_1 = z , \qquad p_2 = \tfrac{1}{\sqrt2}(x + iy) . $$ {#eq:sutw-linear-functions}
绕$z$轴转$\theta$把函数$x - iy$变为$e^{i\theta}(x - iy)$，所以它的权为$2$。所以该空间包含某个满足$m \ge 2$的$V_m$。由于它的维数为$3$，它就是$V_2$。如@eq:sutw-ladder中那样，算符$F$给出$Fp_0 = \sqrt2\,p_1$和$Fp_1 = \sqrt2\,p_2$。
:::

::: check chk:sutw-irreducible
1. 哪些$V_m$是$SO(3)$的表示？它们的维数是多少？
2. 求$V_3$的权重，并计算$EFp_0$。
3. 系为$m$的$z_1, z_2$的实多项式组成的实空间，在$SU(2)$作用下不变吗？
:::
