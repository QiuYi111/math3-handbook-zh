---
title: 高斯方程与科达齐-曼纳尔迪方程
---

曲线的费雷内方程对任意曲率和挠率都成立，并且@thm:scv-fundamental可由任意两个这样的函数构造一条曲线。对曲面则不然。六个函数$E$、$F$、$G$、$e$、$f$、$g$不能任意选取，因为$\mathbf{x}$的三阶导数不能依赖求导顺序。本节把这个条件化为三个方程。

## 标架的混合导数

将@thm:schwarz分别用于$\mathbf{x}_u$和$\mathbf{x}_v$的每个坐标分量，得
$$ (\mathbf{x}_{uu})_v = (\mathbf{x}_{uv})_u , \qquad (\mathbf{x}_{uv})_v = (\mathbf{x}_{vv})_u . $$ {#eq:egr-mixed}
我们用@eq:egr-frame和@eq:gmap-weingarten展开两边。对于第一个方程，乘积法则给出
$$ (\mathbf{x}_{uu})_v = (\Gamma^1_{11})_v\,\mathbf{x}_u + \Gamma^1_{11}\,\mathbf{x}_{uv} + (\Gamma^2_{11})_v\,\mathbf{x}_v + \Gamma^2_{11}\,\mathbf{x}_{vv} + e_v\,\mathbf{N} + e\,\mathbf{N}_v , $$
$$ (\mathbf{x}_{uv})_u = (\Gamma^1_{12})_u\,\mathbf{x}_u + \Gamma^1_{12}\,\mathbf{x}_{uu} + (\Gamma^2_{12})_u\,\mathbf{x}_v + \Gamma^2_{12}\,\mathbf{x}_{uv} + f_u\,\mathbf{N} + f\,\mathbf{N}_u . $$
现在我们写出 $\mathbf{x}_{uu}$、$\mathbf{x}_{uv}$、$\mathbf{x}_{vv}$ 与 @eq:egr-frame，以及 $\mathbf{N}_u = a_{11}\mathbf{x}_u + a_{21}\mathbf{x}_v$、$\mathbf{N}_v = a_{12}\mathbf{x}_u + a_{22}\mathbf{x}_v$。两边都是 $\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$ 的组合。这三个向量构成一组基，因此两边的系数相等。$\mathbf{x}_v$与$\mathbf{N}$的系数给出了本节的两个定理。

## 高斯方程

::: theorem thm:egr-gauss-equation (高斯方程)
一个坐标图的克里斯托费尔符号与高斯曲率满足
$$ (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} = -E\,K . $$ {#eq:egr-gauss}
:::

::: proof
在$(\mathbf{x}_{uu})_v$中，向量$\mathbf{x}_v$来自四项：$(\Gamma^2_{11})_v\,\mathbf{x}_v$，$\Gamma^1_{11}\mathbf{x}_{uv}$中沿$\Gamma^1_{11}\Gamma^2_{12}\,\mathbf{x}_v$的部分，$\Gamma^2_{11}\mathbf{x}_{vv}$中沿$\Gamma^2_{11}\Gamma^2_{22}\,\mathbf{x}_v$的部分，以及$e\,a_{22}\,\mathbf{x}_v$。在$(\mathbf{x}_{uv})_u$中，它来自$(\Gamma^2_{12})_u$、$\Gamma^1_{12}\Gamma^2_{11}$、$\Gamma^2_{12}\Gamma^2_{12}$和$f a_{21}$。所以@eq:egr-mixed给出
$$ (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} = e\,a_{22} - f\,a_{21} . $$
由@thm:gmap-weingarten，取$D = EG - F^2$，
$$ e\,a_{22} - f\,a_{21} = \frac{e(fF - gE) - f(eF - fE)}{D} = -E\,\frac{eg - f^2}{D} = -E\,K , $$
由@eq:gcv-formulas得。
:::

我们把@eq:egr-gauss称为该坐标卡的**高斯方程**。它的左边只含有 Christoffel 符号及其一阶导数，以及$E > 0$。因此，该方程通过$E$、$F$、$G$及其最高二阶的导数给出了$K$。这就是“绝妙定理”，@sec:egr-theorem给出了它的推论。在同一方程中，$\mathbf{x}_u$的系数以同样的方式给出
$$ (\Gamma^1_{12})_u - (\Gamma^1_{11})_v + \Gamma^2_{12}\Gamma^1_{12} - \Gamma^2_{11}\Gamma^1_{22} = F\,K , $$ {#eq:egr-gauss-f}
因为$e\,a_{12} - f\,a_{11} = FK$。@eq:egr-mixed式的第二个方程给出两个类似的公式，分别对应于$GK$和再次对应于$FK$。这些公式对每一张坐标图都成立，我们仅使用@eq:egr-gauss。

::: example ex:egr-gauss-revolution (旋转曲面的高斯方程)
由@ex:egr-revolution可知，@prop:gcv-revolution的坐标图满足$\Gamma^1_{12} = \varphi'/\varphi$、$\Gamma^2_{11} = -\varphi\varphi'$，其余符号都为零。@eq:egr-gauss的左边是
$$ 0 + (\varphi\varphi')' - \frac{\varphi'}{\varphi}\,\varphi\varphi' = \varphi'^2 + \varphi\varphi'' - \varphi'^2 = \varphi\varphi'' . $$
以$E = \varphi^2$代入，方程变为$\varphi\varphi'' = -\varphi^2 K$，因此得$K = -\varphi''/\varphi$。这又是@eq:gcv-revolution，现在无需法向量即可求得。
:::

## 科达齐-曼纳尔迪方程

::: theorem thm:egr-codazzi (科达齐-曼纳尔迪方程)
坐标图第二基本形式的系数满足
$$ \begin{aligned} e_v - f_u &= e\,\Gamma^1_{12} + f\,(\Gamma^2_{12} - \Gamma^1_{11}) - g\,\Gamma^2_{11} , \\ f_v - g_u &= e\,\Gamma^1_{22} + f\,(\Gamma^2_{22} - \Gamma^1_{12}) - g\,\Gamma^2_{12} . \end{aligned} $$ {#eq:egr-codazzi}
:::

::: proof
向量$\mathbf{N}$只出现在@eq:egr-frame中的项以及$e_v\mathbf{N}$、$f_u\mathbf{N}$中，因为$\mathbf{N}_u$和$\mathbf{N}_v$都是切向量。在$(\mathbf{x}_{uu})_v$中它的系数是$\Gamma^1_{11} f + \Gamma^2_{11} g + e_v$，在$(\mathbf{x}_{uv})_u$中是$\Gamma^1_{12} e + \Gamma^2_{12} f + f_u$。两者相等，这正是@eq:egr-codazzi的第一行。在@eq:egr-mixed的第二个方程中，
$$ (\mathbf{x}_{uv})_v = (\Gamma^1_{12})_v\,\mathbf{x}_u + \Gamma^1_{12}\,\mathbf{x}_{uv} + (\Gamma^2_{12})_v\,\mathbf{x}_v + \Gamma^2_{12}\,\mathbf{x}_{vv} + f_v\,\mathbf{N} + f\,\mathbf{N}_v , $$
$$ (\mathbf{x}_{vv})_u = (\Gamma^1_{22})_u\,\mathbf{x}_u + \Gamma^1_{22}\,\mathbf{x}_{uu} + (\Gamma^2_{22})_u\,\mathbf{x}_v + \Gamma^2_{22}\,\mathbf{x}_{uv} + g_u\,\mathbf{N} + g\,\mathbf{N}_u . $$
$\mathbf{N}$的系数是$\Gamma^1_{12} f + \Gamma^2_{12} g + f_v$和$\Gamma^1_{22} e + \Gamma^2_{22} f + g_u$，它们相等。这是第二行。
:::

方程@eq:egr-codazzi称为**科达齐-曼纳尔迪方程**。它们关于$e$、$f$、$g$是线性的，系数由第一基本形式决定。$\mathbf{N}$的混合偏导数方程没有给出新内容：它可由上面三个方程推出。合起来，@eq:egr-gauss和@eq:egr-codazzi是曲面的[相容方程]{.idx}。@sec:egr-bonnet说明这些就是全部条件。

::: example ex:egr-codazzi-lines (沿曲率线的科达齐方程)
设坐标曲线是曲率线，因此$F = f = 0$，并设$k_1 = e/E$和$k_2 = g/G$是沿这些曲线的主曲率。取@eq:egr-christoffel-orthogonal，@eq:egr-codazzi的第一行是
$$ e_v = \frac{E_v}{2}\Big( \frac{e}{E} + \frac{g}{G} \Big) = \frac{E_v}{2}\,(k_1 + k_2) . $$
由于$e_v = (k_1E)_v = (k_1)_v E + k_1E_v$，这是$(k_1)_v = \frac{E_v}{2E}(k_2 - k_1)$。同理，$(k_2)_u = \frac{G_u}{2G}(k_1 - k_2)$。所以，主曲率只能沿着另一族曲率线、在度量也发生变化的地方改变。
:::

## 曲线与曲面之间的差距

曲线的曲率$\kappa > 0$和挠率$\tau$可以是任意光滑的。而曲面则不同：六个系数必须满足三个二阶方程，大多数选择都不满足。

::: example ex:egr-not-compatible (不属于任何曲面的形式)
在圆盘上取$E = G = 1$、$F = 0$及$e = 1$、$f = 0$、$g = 0$。所有克里斯托费尔符号都为零，所以@eq:egr-gauss要求$K = 0$，确实有$eg - f^2 = 0$。科达齐方程要求$e_v = f_u$和$f_v = g_u$，它们也成立。这些是半径为$1$、取内法向的圆柱面的形式。现在把$g$改为$1$。于是$eg - f^2 = 1$，但@eq:egr-gauss仍要求$K = 0$。所以没有曲面具有这两种形式。
:::

::: check chk:egr-compatibility
1. 对于极坐标平面@ex:egr-polar，用$K = 0$检验@eq:egr-gauss。
2. 坐标图满足$E = G = 1$和$F = 0$。科达齐-曼纳尔迪方程对$e$、$f$、$g$说明了什么？
:::
