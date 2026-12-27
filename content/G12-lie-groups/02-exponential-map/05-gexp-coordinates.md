---
title: 坐标
---

指数映射给出 $G$ 的坐标图，它与乘积相容。在 $\mathfrak{g}$ 的基 $E_1, \dots, E_n$ 下，数 $(x_1, \dots, x_n)$ 是 $\exp(x_1 E_1 + \dots + x_n E_n)$ 的**第一类坐标**，也是 $\exp(x_1 E_1) \exp(x_2 E_2) \cdots \exp(x_n E_n)$ 的**第二类坐标**。一般说来，两者都只在 $e$ 附近才是坐标。

::: proposition prop:gexp-coordinates (第一类和第二类坐标) {lean="none: Mathlib has no exponential map of a Lie group"}
设 $\mathfrak{g} = V_1 \oplus \dots \oplus V_k$ 作为向量空间。则映射 $\Psi(X_1 + \dots + X_k) = \exp X_1 \exp X_2 \cdots \exp X_k$，其中 $X_i \in V_i$，是从 $0$ 的一个邻域到 $e$ 的一个邻域的微分同胚。情形 $k = 1$ 给出第一类坐标，$k = n$ 给出第二类坐标。
:::

::: proof
映射$\Psi$是光滑的。$\exp(tX_1) \cdots \exp(tX_k)$在$t = 0$处的速度为$X_1 + \dots + X_k$。因此$d\Psi_0$是恒等映射，且可应用反函数定理（@thm:tgt-inverse-function）。
:::

::: example ex:gexp-euler (绕三个轴的转动)
在$SO(3)$中取$\Psi(x, y, z) = \exp(x\hat{\mathbf{e}}_1) \exp(y\hat{\mathbf{e}}_2) \exp(z\hat{\mathbf{e}}_3)$。由@lem:gexp-left-velocity可知，三条坐标曲线的左速度分别为$R_z^{-1} R_y^{-1} \mathbf{e}_1$、$R_z^{-1} \mathbf{e}_2$和$\mathbf{e}_3$，其中$R_y$和$R_z$分别是第二曲率和第三曲率。它们的行列式为$\det(R_y^{-1} \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3) = \cos y$。因此，二阶坐标在$y = \pm 90^\circ$处失效，此时第一轴与第三轴变得平行。
:::

在含$[X, Y] = Z$和$Z$为中心元的海森堡代数中，公式$X * Y = X + Y + \frac{1}{2} [X, Y]$给出了两种表示之间的变换：
$$ \exp(xX) \exp(yY) \exp(zZ) = \exp\big( xX + yY + (z + \tfrac{1}{2} xy) Z \big) . $$ {#eq:gexp-heisenberg-kinds}

## 每个李群都是解析的

$\mathbb{R}^m$与$\mathbb{R}^n$的开集之间的映射称为实解析映射，如果它在每一点附近的分量都是坐标的收敛幂级数。解析映射的和、积与复合仍是解析映射，反函数定理中的局部逆映射也是如此。映射$(X, Y) \mapsto X * Y$在$(0, 0)$附近是解析的。理由如下：取范数$|\sum x_i E_i| = K \sum |x_i|$，其中$K$取得足够大，使得把所有结构常数都换成其绝对值后，$C = 1$对这些括号仍成立。那么@thm:gexp-dynkin的证明也给出了$X$和$Y$的坐标中所有单项式绝对值之和的一个界。

::: proposition prop:gexp-analytic (解析结构) {lean="none: the proof needs the Baker, Campbell and Hausdorff formula, which Mathlib does not have"}
在$\mathfrak{g}$中存在以$0$为中心的球$B$，使得集合$g \exp B$上的坐标图$g \exp X \mapsto X$（其中$g \in G$）具有解析的过渡映射。在这些坐标图中，$G$的乘积与逆都是解析的，每个李群同态也是解析的。
:::

::: proof
设$B'$是一个球，$\exp$在其上是对某个开集的微分同胚。取$B$足够小，使得当$X, Y, Z \in B$时，$(X * Y) * Z$有定义、是解析的，并且属于$B'$。

*过渡映射。* 设$g \exp X = h \exp Y$与$X, Y \in B$，且设$g \exp X_0 = h \exp Y_0$为同一类的固定点。则$h^{-1} g = \exp Y_0 \exp(-X_0)$。因此$\exp Y = \exp Y_0 \exp(-X_0) \exp X$。由于$\exp$在$B'$上是单射，故$Y = \big( Y_0 * (-X_0) \big) * X$，这在$X$内是解析的。

*运算。* 在$G \times G$的点$(g_0, h_0)$附近有
$$ (g_0 \exp X)(h_0 \exp Y) = g_0 h_0 \exp\big( (\operatorname{Ad}(h_0^{-1}) X) * Y \big) , \qquad (g_0 \exp X)^{-1} = g_0^{-1} \exp\big( {-\operatorname{Ad}(g_0) X} \big) . $$
第一个在$(0, 0)$附近关于$(X, Y)$是解析的，第二个是线性的。对于同态$F$，$F(g_0 \exp X) = F(g_0) \exp(dF_e X)$在坐标图中是线性的。
:::

每个李群都是一个实解析流形，其运算为解析运算，尽管定义仅要求运算是光滑的。

::: check chk:gexp-coordinates
1. 使用@eq:gexp-heisenberg-kinds将$\exp(X + Y)$写成第二种坐标的形式。
2. $SO(3)$在@ex:gexp-euler中的哪些坐标属于以$y$轴为轴、转角为$90^\circ$的旋转？为什么它们不是该位置的坐标？
:::
