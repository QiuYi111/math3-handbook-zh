---
title: 小尺度下的混合物
---

## 具有隐含结构的材料

混凝土、骨骼和碳纤维都是混合物。从远处看，它们显得均匀，工程师希望用一个数值表示其导电性。@prop:ewk-harmonic-mean给出了薄层的这个数值：垂直于各层方向上是调和平均数。那么在平面和空间中又是什么情况呢？

设$A$在每个变量上的周期为$1$，并设$Y = (0, 1)^n$。对于$\varepsilon > 0$，我们考察方程
$$ -\operatorname{div} \big( A(\tfrac x\varepsilon) \nabla u_\varepsilon \big) = f \quad \text{in } U , \qquad u_\varepsilon \in H_0^1(U) . $$ {#eq:edg-periodic}
**周期均匀化**是研究此类方程极限$\varepsilon \to 0$的学问。设$H_{\mathrm{per}}^1$为使函数在每个球内属于$H^1$、且在每个变量上的周期为$1$的$\mathbb{R}^n$上函数空间。

考察材料中的一小块，它相对于图案较大，相对于$U$较小。在该小块上，$\nabla u_\varepsilon$有平均值$e$。在单元中，解为$e \cdot y$加上一个周期修正项。因此，对$e \in \mathbb{R}^n$，令$\chi_e \in H_{\mathrm{per}}^1$为在$Y$上平均值为$0$且满足下式的函数：
$$ \int_Y A (e + \nabla \chi_e) \cdot \nabla \varphi \, dy = 0 \qquad \text{for all } \varphi \in H_{\mathrm{per}}^1 . $$ {#eq:edg-cell}
由@thm:hilb-lax-milgram可知，它存在且唯一，因为@thm:esm-poincare-wirtinger在平均值为$0$的函数上以$\lVert \nabla \chi \rVert$为界估计范数。平均通量
$$ \bar A e = \int_Y A (e + \nabla \chi_e) \, dy $$ {#eq:edg-homogenized}
关于$e$是线性的。矩阵$\bar A$是$A$的**均匀化系数**。它是常数。

::: proposition prop:edg-homogenization (均匀化)
设$U$有界，$f \in L^2(U)$，且设$A$满足@eq:ewk-elliptic，并在每个变量中具有周期$1$。当$\varepsilon \to 0$时，方程@eq:edg-periodic的解$u_\varepsilon$在$L^2(U)$中收敛，并在$H_0^1(U)$中弱收敛到方程的解$u \in H_0^1(U)$。
$$ -\operatorname{div}(\bar A \nabla u) = f \quad \text{in } U . $$ {#eq:edg-limit}
通量$A(\frac x\varepsilon) \nabla u_\varepsilon$在$L^2(U)$中弱收敛到$\bar A \nabla u$。
:::

::: proof
*思路。*仅弱收敛的两个序列不能相乘。$A(\frac x\varepsilon)$与$\nabla u_\varepsilon$的乘积就是这种情况。我们同样用振荡的函数来检验，这些函数由$A$本身构造。这样不良乘积就相互抵消了。这是塔塔尔的想法。

*平均值。*若将$\psi \in L^2(Y)$按周期$1$延拓，则$\psi(\frac x\varepsilon) \rightharpoonup \int_Y \psi \, dy$在$L^2(U)$中弱收敛。范数有界，并且对立方体的特征函数，两边之差只来自与立方体边界相交的单元。

*矩阵$\bar A$。*取$\varphi = \chi_e$、@eq:edg-cell得
$$ \bar A e \cdot e = \int_Y A (e + \nabla \chi_e) \cdot (e + \nabla \chi_e) \, dy \ge a_0 \int_Y |e + \nabla \chi_e|^2 \, dy \ge a_0 |e|^2 , $$
因为$\nabla \chi_e$的平均值为$0$。设$\chi_e'$为转置矩阵$A^{\mathsf T}$对应的函数。对$A$和$A^{\mathsf T}$应用@eq:edg-cell，
$$ \int_Y A^{\mathsf T} (e' + \nabla \chi_{e'}') \, dy \cdot e = \int_Y A (e + \nabla \chi_e) \cdot (e' + \nabla \chi_{e'}') \, dy = \bar A e \cdot e' . $$
所以$A^{\mathsf T}$的均匀化系数是$\bar A^{\mathsf T}$。

*弱极限。*检验函数$u_\varepsilon$表明$u_\varepsilon$在$H_0^1(U)$中有界。所以通量$\sigma_\varepsilon = A(\frac x\varepsilon) \nabla u_\varepsilon$在$L^2(U)$中有界。由@thm:wtop-reflexive-ball和@thm:esm-rellich-kondrachov，存在序列$\varepsilon \to 0$，使$u_\varepsilon \rightharpoonup u$在$H_0^1(U)$中弱收敛，$u_\varepsilon \to u$在$L^2(U)$中收敛，$\sigma_\varepsilon \rightharpoonup \sigma$在$L^2(U)$中弱收敛。极限满足对所有$v \in H_0^1(U)$有$\int_U \sigma \cdot \nabla v \, dx = \int_U f v \, dx$。我们必须证明$\sigma = \bar A \nabla u$。

*振荡的检验函数。*设$e \in \mathbb{R}^n$，并设$w_\varepsilon(x) = e \cdot x + \varepsilon \chi_e'(\frac x\varepsilon)$。则$w_\varepsilon \to e \cdot x$在$L^2(U)$中成立。场$\tau_\varepsilon = A^{\mathsf T}(\frac x\varepsilon) \nabla w_\varepsilon$满足$\int \tau_\varepsilon \cdot \nabla v \, dx = 0$对所有$v \in H_0^1(U)$成立。为此，对$A^{\mathsf T}$使用@eq:edg-cell，其中$\varphi$是$v(\varepsilon y)$沿整数向量平移后的和。此外，$\tau_\varepsilon \rightharpoonup \bar A^{\mathsf T} e$弱收敛。设$\varphi \in C_c^\infty(U)$。我们把$\varphi w_\varepsilon$代入$u_\varepsilon$的方程，把$\varphi u_\varepsilon$代入$w_\varepsilon$的方程：
$$ \int_U \varphi \, \sigma_\varepsilon \cdot \nabla w_\varepsilon + \int_U w_\varepsilon \, \sigma_\varepsilon \cdot \nabla \varphi = \int_U f \varphi w_\varepsilon , \qquad \int_U \varphi \, \tau_\varepsilon \cdot \nabla u_\varepsilon + \int_U u_\varepsilon \, \tau_\varepsilon \cdot \nabla \varphi = 0 . $$ {#eq:edg-tartar}
第一个积分相同：两者都是$\int \varphi \, A(\frac x\varepsilon) \nabla u_\varepsilon \cdot \nabla w_\varepsilon$。相减后它们就消去了。在其余所有积分中，一个因子弱收敛，另一个按范数收敛。取极限，
$$ \int_U (e \cdot x) \, \sigma \cdot \nabla \varphi \, dx - \int_U u \, \bar A^{\mathsf T} e \cdot \nabla \varphi \, dx = \int_U f \varphi \, (e \cdot x) \, dx = \int_U \sigma \cdot \nabla \big( \varphi \, (e \cdot x) \big) \, dx . $$
所以$\int \varphi \, \sigma \cdot e \, dx = - \int u \, \bar A^{\mathsf T} e \cdot \nabla \varphi \, dx = \int \varphi \, \bar A \nabla u \cdot e \, dx$。这对所有$\varphi$和$e$成立，因而$\sigma = \bar A \nabla u$。方程@eq:edg-limit的解唯一。所以每个序列$\varepsilon \to 0$都有一个子列趋于同样的极限，于是整个族收敛。
:::

$A(\frac x\varepsilon)$的弱极限是算术平均，一般不等于$\bar A$。现在本节与主要定理相通。所有矩阵$A(\frac x\varepsilon)$都有相同的常数$a_0$和$a_1$。设$f \in L^2(U) \cap L^{q/2}(U)$、$q > n$，且设$U$的补集是厚的。由@thm:edg-boundary，函数$u_\varepsilon$在$C^{0,\gamma}(\bar U)$中有界，对所有$\varepsilon$可用同一个$\gamma$。由@thm:asc-arzela-ascoli，它们收敛到$u$，且是一致收敛的（@fig:edg-homogenization）。利用$A$光滑性的估计无法证明这一点，因为$A(\frac x\varepsilon)$的导数按$\frac1\varepsilon$增长。

::: figure fig:edg-homogenization {fig=n11-edg-homogenization width=0.95}
@eq:edg-periodic在单位正方形内的解，满足$f = 1$，画在直线$x_2 = 0.45$上。材料是导电率为$1$和$9$的棋盘。粗曲线是$\bar A = 3$时的极限。(a)$\varepsilon = \frac14$。(b)$\varepsilon = \frac1{16}$。
:::

## 上下界与精确值

设$A = k(y) I$，其中$k$是标量函数。由@eq:edg-cell，数$\bar A e \cdot e$是$\int_Y k \, |e + \nabla \varphi|^2 \, dy$在所有$\varphi \in H_{\mathrm{per}}^1$上的最小值。取$\varphi = 0$可得上界。柯西-施瓦茨不等式给出$|e|^2 = \big| \int_Y (e + \nabla \varphi) \, dy \big|^2 \le \int_Y \frac{dy}{k} \int_Y k \, |e + \nabla \varphi|^2 \, dy$。所以
$$ \Big( \int_Y \frac{dy}{k} \Big)^{-1} |e|^2 \le \bar A e \cdot e \le \int_Y k \, dy \; |e|^2 . $$ {#eq:edg-means}
层状材料中两种情况都会出现：垂直于层和沿层（@ex:ewk-means）。

::: proposition prop:edg-checkerboard (棋盘)
把平面分成边长为$\frac12$的正方形，按棋盘方式着色，白色正方形上取$A = a I$，黑色正方形上取$A = b I$，其中$a, b > 0$。则$\bar A = \sqrt{ab} \, I$。
:::

@exr:edg-turn要求给出证明。旋转$90$度会把梯度变成一个散度为$0$的场。于是它把$A$的问题变成$A^{-1}$的问题，并且除了因子$ab$之外，这就是互换颜色后的同一个棋盘。

::: example ex:edg-checkerboard (导电率 1 和 4)
$1$和$4$的棋盘导电效果等同于导电率为$2$的均匀平板。调和平均数是$1.6$，算术平均数是$2.5$，而$2$介于两者之间。材料的比例不能决定结果。同样两种材料各占一半的层状材料，在一个方向上为$1.6$，在另一个方向上为$2.5$。
:::

@fig:edg-opening中的颗粒不是周期的。每个颗粒的材料由抛硬币决定。对处处具有相同分布规律、且相隔很远的部分几乎相互独立的随机图样，也存在一个常数矩阵$\bar A$。单元被换成一个大的方盒。盒子上的平均值是随机的，问题在于它稳定下来的速度有多快。Armstrong、Kuusi 和 Mourrat 的著作@armstrong2019给出了精确答案。他们出发的想法与本章接近：在大尺度上，解的行为像常系数方程的解。所以它们在大尺度上比在小尺度上更规则。@exr:edg-random衡量边长为$16$、$32$和$64$的盒子的离散程度。

::: check chk:edg-homogenization
1. 对$n = 1$，由@eq:edg-cell计算$\chi_e$和$\bar A$。
2. @eq:edg-tartar中每个方程里的哪两个序列都只弱收敛？为什么它们的乘积不出现在极限中？
3. 棋盘的两个导电率是$1$和$100$。将$\bar A$与@eq:edg-means中的界比较。
4. $\nabla u_\varepsilon \to \nabla u$在$L^2(U)$的范数下成立吗？
:::
