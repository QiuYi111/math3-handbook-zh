---
title: 校准
---

@thm:fefl-plateau给出了极小化元，但没有把它展示出来。这里我们从给定的曲面出发，证明没有其他具有相同边界的曲面面积更小。证明需要一个微分形式，并一次性把它与所有竞争者作比较。

::: definition def:fefl-calibration (校准)
令$1 \le m \le n$。**校准**是$\mathbb{R}^n$上的闭光滑$m$-形式$\phi$，其每一点的余质量至多为$1$。具有紧支撑和有限质量、维数为$m$的流$T$称为$\phi$的**校准流**，如果$T(\phi) = \mathbf{M}(T)$。
:::

总有$T(\phi) = \int \langle \phi, \vec{T} \rangle \, d\lVert T \rVert \le \mathbf{M}(T)$。所以$T$是校准的，当且仅当$\langle \phi, \vec{T} \rangle = 1$对$\lVert T \rVert$几乎处处成立。

::: proposition prop:fefl-calibration (校准电流具有最小质量) {lean="none: Mathlib has no currents and no comass"}
设$T$是关于$\phi$的校准电流，维数为$m \ge 1$。设$T'$是质量有限、紧支且满足$\partial T' = \partial T$的电流。则$\mathbf{M}(T) \le \mathbf{M}(T')$，等号成立当且仅当$T'$也关于$\phi$校准。特别地，校准的积分电流是质量最小的。
:::

::: proof
由@cor:curr-cone，循环$T' - T$是某个紧支电流$R$的边界。由于$d\phi = 0$，我们有$(T' - T)(\phi) = R(d\phi) = 0$。所以
$$ \mathbf{M}(T) = T(\phi) = T'(\phi) \le \mathbf{M}(T') , $$ {#eq:fefl-calibration}
最后两个数相等，当且仅当$T'$是校准的。
:::

在@fig:fefl-calibration中，一个平盘与覆盖在其上的穹顶进行了比较。

::: figure fig:fefl-calibration {fig=n20-fefl-calibration width=0.95}
一个扁平圆盘和一个具有相同边界的穹顶，从侧面观察，以及一个校准场。（a）该场是圆盘的单位法向量，因此通过它的通量等于其面积。（b）相同的通量穿过穹顶，但场并不处处垂直于穹顶表面。因此，穹顶的表面积更大。
:::

::: example ex:fefl-disc (平面片与极小图)
设$T = [\![D]\!]$，其中$D$是$x_3 = 0$中的单位圆盘，$\mathbb{R}^3$。常值形式$\phi = dx^1 \wedge dx^2$是校准，且$T(\phi) = \pi$。所以该圆盘是质量最小的。若$T'$是另一个质量最小的电流，则$\vec{T'} = e_1 \wedge e_2$几乎处处成立，而穹顶不具有这一性质。

当$m = n - 1$时，一个形式就是一个向量场：$\phi = \sum_i (-1)^{i-1} X_i \, dx^1 \wedge \dots \widehat{dx^i} \dots \wedge dx^n$，满足$d\phi = \operatorname{div} X \, dx^1 \wedge \dots \wedge dx^n$。由@prop:curr-comass-rules的第3部分，它的共质量是$|X|$。所以超曲面的校准是一个无散度、长度至多为$1$的场，它在曲面上就是单位法向量。对于光滑函数$v$的图像，单位法向量的竖直平移给出这个场
$$ X(x, t) = \frac{(-\nabla v(x), 1)}{\sqrt{1 + |\nabla v(x)|^2}} , \qquad \operatorname{div} X = - \operatorname{div} \frac{\nabla v}{\sqrt{1 + |\nabla v|^2}} . $$
它无散度，当且仅当$v$满足极小曲面方程。若$v$是$\mathbb{R}^{n-1}$上的解，则其图像中每个边界质量有限的有界部分都是质量最小的。
:::

由@eq:fefl-calibration，校准电流即使在具有实数重数的电流中也是质量最小的。所以，只在积分电流中最好的积分电流不一定有校准。

## 复曲面

设$\mathbb{C}^k = \mathbb{R}^{2k}$取坐标为$z_j = x_j + i y_j$，按顺序$(x_1, y_1, \dots, x_k, y_k)$。设$Jv = iv$，并设
$$ \Omega = \sum_{j=1}^k dx^j \wedge dy^j , \qquad \Omega(v, w) = \langle Jv, w \rangle . $$ {#eq:fefl-kaehler}
复子空间$V$的复维数为$p$，它具有由$u_1, Ju_1, \dots, u_p, Ju_p$给出的*自然定向*，其中$u_1, \dots, u_p$是酉基。

::: theorem thm:fefl-wirtinger (对于微分形式的 Wirtinger 不等式) {lean="none: Mathlib has the exterior powers of a module but no comass"}
设$1 \le p \le k$。对标准正交向量$v_1, \dots, v_{2p} \in \mathbb{C}^k$
$$ \Big| \Big\langle \frac{\Omega^p}{p!} , \, v_1 \wedge \dots \wedge v_{2p} \Big\rangle \Big| \le 1 . $$ {#eq:fefl-wirtinger}
这个值为$1$，当且仅当这些向量张成一个复子空间并具有它的自然定向。所以$\frac{1}{p!} \Omega^p$是校准。
:::

这是**形式的魏尔廷格不等式**。

::: proof
设$V$是这些向量张成的空间，$P$是到$V$的正交投影。映射$A = PJ$在$V$上满足$\langle Av, w \rangle = \Omega(v, w) = -\langle v, Aw \rangle$。所以$A$是斜对称的，特别是正规的。我们使用@cor:spec-real-normal-form的典范形。$A$的实特征值是$0$，每个$2$阶块的特征值是$\pm ib$。由于$\dim V$是偶数，零的个数为偶数，可以把零成对取值。所以$V$有一个标准正交基$e_1, f_1, \dots, e_p, f_p$，满足$Ae_j = \lambda_j f_j$、$Af_j = -\lambda_j e_j$和$\lambda_j \ge 0$。在对偶基中
$$ \Omega|_V = \sum_{j=1}^p \lambda_j \, e_j^* \wedge f_j^* , \qquad \frac{1}{p!} \Omega^p \big|_V = \lambda_1 \cdots \lambda_p \; e_1^* \wedge f_1^* \wedge \dots \wedge e_p^* \wedge f_p^* , $$
因为$2$-形式彼此可交换，而$e_j^* \wedge f_j^*$的平方为$0$。@eq:fefl-wirtinger中的值是$\pm \lambda_1 \cdots \lambda_p$，当$v_1, \dots, v_{2p}$取新基的定向时符号为$+$。由柯西-施瓦茨不等式得$\lambda_j = \langle Je_j, f_j \rangle \le |Je_j| \, |f_j| = 1$。这就证明了@eq:fefl-wirtinger。

若值为$1$，则符号为$+$，且每个$\lambda_j = 1$。柯西-施瓦茨不等式取等号给出$f_j = Je_j$。所以$V$是复子空间，而$e_j$构成它的一个酉基。反之，对复子空间$V$，在$V$上有$A = J$，取一组基$u_1, Ju_1, \dots$就得到$\lambda_j = 1$。形式$\Omega$的系数为常数，因而闭。
:::

::: corollary cor:fefl-complex (复曲面是质量最小的) {lean="none: Mathlib has no currents"}
设$T$是$\mathbb{C}^k$中维数为$2p$、紧支的积分电流。假设在$\lVert T \rVert$-几乎处处的点，$\vec{T}$是一个复子空间的自然定向。则$T$是质量最小的。
:::

这适用于复子流形的每个有界部分，只要其边界质量有限。如果奇点构成零测集，而$T$仍是有相同边界的积分电流，奇点也无妨。

::: example ex:fefl-cusp (面积最小的奇异曲面)
设$f(t) = (t^2, t^3)$，其中$t \in \mathbb{C}$；并设$T = f_\# [\![ \{|t| \le \sigma\} ]\!]$取值于$\mathbb{C}^2$。其像落在曲线$w^2 = z^3$上，见@fig:fefl-cusp。该映射是单射，因为$t = \frac wz$对$z \ne 0$成立。对$t \ne 0$，它的微分是复线性的，其像为$\mathbb{C} \cdot (2t, 3t^2)$。所以$T$是重数为$1$的积分电流，由@cor:fefl-complex可知它是质量最小的。

$f$的雅可比是$|f'(t)|^2 = 4|t|^2 + 9|t|^4$。取$s = \sigma^2$，面积是
$$ \mathbf{M}(T) = 2\pi \int_0^\sigma (4 \rho^2 + 9 \rho^4) \, \rho \, d\rho = \pi \, (2 s^2 + 3 s^3) . $$ {#eq:fefl-cusp-area}
因为$|f(t)|^2 = |t|^4 + |t|^6$，半径为$r$的球内部分属于$s^2 + s^3 = r^2$。取$r = 1$，由此得到$s = 0.7549$，面积为$\pi (2 + s^3) = 7.635$。当$r \to 0$时，有$s \approx r$，面积除以$\pi r^2$趋于$2$。对经过$0$的$C^1$曲面，这个极限是$1$。所以$T$的支撑在$0$附近不是$C^1$曲面，然而没有其他具有相同边界的曲面面积更小。
:::

::: figure fig:fefl-cusp {fig=n20-fefl-cusp width=0.95}
曲面$w^2 = z^3$在$0$附近。(a) 在圆周$|z| = r$上$w$的两个实部，随$z$的角变化。其中一条曲线要绕两圈才闭合。(b) 半径为$r$的球内的面积除以$\pi r^2$。当$r \to 0$时趋于$2$。
:::

奇点能有多糟？设$T$是$\mathbb{R}^n$中维度为$m \ge 2$的质量极小流，且$n - m \ge 2$。阿尔姆格林证明：$\operatorname{supp} T \setminus \operatorname{supp} \partial T$中那些附近支撑不是光滑曲面的点，构成一个维度至多为$m - 2$的集合[@almgren2000]。德莱利斯与斯帕达罗给出了更简短的证明[@delellisspadaro2014; @delellisspadaro2016; @delellisspadaro2016a]。我们只陈述这个定理。@ex:fefl-cusp表明，在$m = 2$的情形下，数$m - 2$不能再改进。

::: check chk:fefl-calibrations
1. $\phi = 2 \, dx^1 \wedge dx^2$是$\mathbb{R}^3$上的校准吗？$\phi = \cos(x_1) \, dx^1 \wedge dx^2$是吗？
2. 设$T = [\![D]\!] - [\![D']\!]$，其中两个圆盘不相交，都在平面$x_3 = 0$内。$T$是否被$dx^1 \wedge dx^2$校准？它是否质量极小？
3. 计算 $\langle \Omega, v \wedge w \rangle$ 在 $\mathbb{C}^2$ 中对于 $v = \partial_{x_1}$ 和 $w = \cos \alpha \, \partial_{y_1} + \sin \alpha \, \partial_{x_2}$ 的值。
:::
