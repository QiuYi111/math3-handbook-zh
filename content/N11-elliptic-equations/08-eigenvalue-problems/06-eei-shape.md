---
title: 域的形状
---

## 一个移动的边界

制鼓者在鼓边的一侧稍微打磨了一下。音调会怎样变化？极值公式告诉我们变化的方向。现在我们来计算变化率。

设$U$有界，其边界属于$C^\infty$类，且设$V \colon \mathbb{R}^n \to \mathbb{R}^n$属于$C^\infty$类。每个点$x$移动到$\Phi_t(x) = x + t V(x)$，且$U_t = \Phi_t(U)$成立。当$|t|$很小时，映射$\Phi_t$是$\bar U$的一个邻域到其像上的微分同胚。

::: proposition prop:eei-hadamard (哈达玛变分公式)
设$\lambda = \lambda_k(U)$是$-\Delta$的一个简单特征值，对应零边界值，且$\varphi$是对应的特征函数，满足$\lVert \varphi \rVert = 1$。则$t \mapsto \lambda_k(U_t)$在$t = 0$处可导，且
$$ \frac{d}{dt} \lambda_k(U_t) \Big|_{t=0} = - \int_{\partial U} (\partial_\nu \varphi)^2 \; V \cdot \nu \, dS . $$ {#eq:eei-hadamard}
:::

::: proof
回到固定域。代入$J_t = \det D\Phi_t > 0$和$A_t = J_t \, (D\Phi_t)^{-1} (D\Phi_t)^{-\mathsf T}$。由@prop:esb-change可知，映射$u \mapsto v = u \circ \Phi_t$将$H_0^1(U_t)$映射到$H_0^1(U)$，且
$$ \int_{U_t} \nabla u \cdot \nabla \tilde u \, dy = \int_U A_t \nabla v \cdot \nabla \tilde v \, dx , \qquad \int_{U_t} u \tilde u \, dy = \int_U J_t \, v \tilde v \, dx . $$
所以$\lambda(t) = \lambda_k(U_t)$是矩阵$A_t$和密度$\rho = J_t$在$U$中的第$k$个特征值。由于$D\Phi_t = I + t \, DV$，在$\bar U$上一致成立。
$$ A_t = I + t A' + O(t^2) , \quad A' = (\operatorname{div} V) I - DV - (DV)^{\mathsf T} , \qquad J_t = 1 + t \operatorname{div} V + O(t^2) . $$
由@cor:eei-monotone$\lambda(t) \to \lambda$得$t \to 0$。

*特征函数收敛。* 设$v_t \in H_0^1(U)$为$\lambda(t)$的特征函数，满足$\int_U J_t v_t^2 \, dx = 1$和$\int_U v_t \varphi \, dx \ge 0$。这些函数在$H_0^1(U)$中有界。设$t_j \to 0$。$v_{t_j}$的一个子列在$H_0^1(U)$中弱收敛，在$L^2(U)$中强收敛到一个函数$v$。方程的极限是$\int \nabla v \cdot \nabla \psi = \lambda \int v \psi$对所有$\psi$成立，且$\lVert v \rVert = 1$。由于$\lambda$是单重的，故有$v = \varphi$或$v = -\varphi$，且符号条件决定了$v = \varphi$。因此$v_t \rightharpoonup \varphi$在$H_0^1(U)$中对$t \to 0$成立。

*导数。* 用$\varphi$检验$v_t$的方程，用$v_t$检验$\varphi$的方程。两式相减得
$$ \int_U (A_t - I) \nabla v_t \cdot \nabla \varphi \, dx = \lambda(t) \int_U (J_t - 1) \, v_t \varphi \, dx + \big( \lambda(t) - \lambda \big) \int_U v_t \varphi \, dx . $$
除以$t$，令$t \to 0$。最后一个积分收敛于$1$。因此导数存在，且
$$ \lambda'(0) = \int_U \big( A' \nabla \varphi \cdot \nabla \varphi - \lambda \, (\operatorname{div} V) \, \varphi^2 \big) \, dx . $$ {#eq:eei-hadamard-volume}

*边界上的积分。* 由@prop:eei-regularity$\varphi \in C^\infty(\bar U)$可知。我们断言，被积函数是如下向量的散度：
$$ F = \big( |\nabla \varphi|^2 - \lambda \varphi^2 \big) V - 2 (V \cdot \nabla \varphi) \nabla \varphi . $$
确实，
$$ \operatorname{div} F = \big( |\nabla \varphi|^2 - \lambda \varphi^2 \big) \operatorname{div} V + V \cdot \nabla |\nabla \varphi|^2 - 2 \lambda \varphi \, V \cdot \nabla \varphi - 2 \nabla (V \cdot \nabla \varphi) \cdot \nabla \varphi - 2 (V \cdot \nabla \varphi) \Delta \varphi . $$
第三项和最后一项相互抵消，因为$\Delta \varphi = -\lambda \varphi$。第四项是$-2 \, DV \, \nabla \varphi \cdot \nabla \varphi - V \cdot \nabla |\nabla \varphi|^2$。各项之和就是被积函数。在$\partial U$上，有$\varphi = 0$和$\nabla \varphi = (\partial_\nu \varphi) \nu$。因此$F \cdot \nu = (\partial_\nu \varphi)^2 \, V \cdot \nu - 2 (\partial_\nu \varphi)^2 \, V \cdot \nu$，由散度定理得@eq:eei-hadamard。
:::

这是**哈达玛变分公式**。只有$V$在边界上的法向部分起作用，这是必然的：沿边界运动对区域的影响只有$t$的二阶量。权重$(\partial_\nu \varphi)^2$反映了边界在哪里敏感。在小于$\pi$的角点附近，权重很小，因此在角点处切去一块对音调影响很小。在边的中部，权重很大。

::: example ex:eei-disc-grows (圆盘增大)
设$U$为单位圆盘，$V(x) = x$。则$U_t$是半径为$1 + t$的圆盘，且$\lambda_1(U_t) = \frac{j_{0,1}^2}{(1 + t)^2}$。在$0$处的导数为$-2 j_{0,1}^2 = -11.566$。该公式换个说法就是：
$$ \int_{\partial U} (\partial_\nu \varphi)^2 \; x \cdot \nu \, dS = 2 \lambda . $$ {#eq:eei-rellich}
缩放关系$\lambda_k((1 + t)U) = (1 + t)^{-2} \lambda_k(U)$对每个$U$成立，因此关系@eq:eei-rellich对每个$U$和$\lambda$成立，如@prop:eei-hadamard所示。一个计算$\varphi$的程序可以将其作为检验。对于区域$\partial_\nu \varphi$，其在圆周上为常数，值为$-\sqrt{\lambda / \pi} = -1.357$。对于也改变形状的场$V$，参见@fig:eei-hadamard。
:::

::: figure fig:eei-hadamard {fig=n11-eei-hadamard width=0.95}
（a）单位圆盘以及集合$U_t$，其中$V(x, y) = \big( \frac14 (1 + x)^2, 0 \big)$取$t = 0.2$和$0.4$。箭头表示边界的运动方向。（b）用试探函数算出的特征值$\lambda_1(U_t)$，以及@eq:eei-hadamard中斜率为$-\frac12 j_{0,1}^2 = -2.892$的直线。
:::

## 最好的形状

在所有面积相同的膜中，哪一个的音调最低？设$V$使面积在一阶上保持不变，即$\int_{\partial U} V \cdot \nu \, dS = 0$。如果$U$是最优的，则导数@eq:eei-hadamard对所有这样的$V$都等于$0$。因此$(\partial_\nu \varphi)^2$在$\partial U$上为常数。圆盘具有这一性质，它就是答案。**Faber–Krahn 不等式**指出：对每个有界开集$U \subset \mathbb{R}^2$
$$ \lambda_1(U) \ge \frac{\pi \, j_{0,1}^2}{|U|} = \frac{18.168}{|U|} , $$ {#eq:eei-faber-krahn}
这里取等号当且仅当区域为圆盘。在$\mathbb{R}^n$中，体积为$|U|$的球的第一特征值最小。Faber 和 Krahn 分别于 1923 年和 1925 年证明了平面情形[@faber1923; @krahn1925]。证明把$\varphi_1$的水平集替换成等体积的球，并需要精确的等周不等式。第 N20 卷给出了该不等式。我们只在@sec:eei-computing中用到这个不等式。

较弱的界在这里就够了。@lem:emx-volume取$v = \varphi_1$得$\lVert \varphi_1 \rVert^2 \le C_n^2 \, |U|^{2/n} \, \lVert \nabla \varphi_1 \rVert^2$，所以
$$ \lambda_1(U) \ge \frac{1}{C_n^2 \, |U|^{2/n}} , \qquad \text{for } n = 2 : \quad \lambda_1(U) \ge \frac{8}{|U|} . $$ {#eq:eei-volume}
单位正方形的面积是$19.74$。数$8 < 18.17 < 19.74$显示了正方形与圆有多接近。

对于第二个特征值，圆盘不是最佳形状。总面积$1$的两个相等圆盘有$\lambda_2 = \lambda_1 = 2 \pi j_{0,1}^2 = 36.34$，面积$1$的一个圆盘有$\lambda_2 = \pi j_{1,1}^2 = 46.12$。

::: check chk:eei-shape
1. 在区间$(0, l)$上取$V(x) = x$和$\varphi = \sqrt{2/l} \, \sin \frac{\pi x}{l}$，检验@eq:eei-hadamard。
2. 在单位正方形中，右侧以速度$1$向外移动。由@eq:eei-hadamard求$\lambda_1$的变化率，并与$\pi^2 (1 + \frac{1}{(1 + t)^2})$比较。
3. 为什么@eq:eei-hadamard对方形特征值$\lambda_2 = \lambda_3$可能失效？
4. @eq:eei-volume在维数$1$下对$\lambda_1$给出什么界？与真实值比较。
:::
