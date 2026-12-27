---
title: 算子与弱解
---

## 散度形式的算子

::: definition def:ewk-elliptic (散度形式的一致椭圆算子)
设$A \colon U \to \mathbb{R}^{n \times n}$、$b \colon U \to \mathbb{R}^n$和$c \colon U \to \mathbb{R}$均为可测且有界。算子
$$ Lu = -\operatorname{div}(A \nabla u) + b \cdot \nabla u + c u $$ {#eq:ewk-operator}
它以系数 $A$、$b$、$c$ 呈**散度形式**。如果存在常数 $0 < a_0 \le a_1$，使得对几乎所有的 $x \in U$ 和所有的 $\xi \in \mathbb{R}^n$ 成立，则称它**一致椭圆**。
$$ A(x) \xi \cdot \xi \ge a_0 |\xi|^2 , \qquad |A(x) \xi| \le a_1 |\xi| . $$ {#eq:ewk-elliptic}
:::

矩阵 $A$ 不必是对称的。当 $A = I$、$b = 0$、$c = 0$ 时，我们得到 $L = -\Delta$。本章中的算子 $L$ 都是散度形式的一致椭圆算子，且界 $a_0$、$a_1$ 属于 $A$。

在木梁中，热量沿纤维方向比横跨纤维方向更容易传导。这时 $A(x)$ 是对称矩阵，其特征向量就是沿纤维和横跨纤维的方向。对于对称的 $A$，条件 @eq:ewk-elliptic 表示所有特征值都位于 $[a_0, a_1]$ 中。用图来说：集合 $\{ \xi : A(x) \xi \cdot \xi = 1 \}$ 是两个不依赖于 $x$ 的球面之间的椭圆或椭球（@fig:ewk-ellipse）。

::: figure fig:ewk-ellipse {fig=n11-ewk-ellipse width=0.95}
椭圆 $A(x) \xi \cdot \xi = 1$ 在若干点 $x$ 处，对应于满足 $a_0 = 1$ < 特征值 < $a_1 = 4$ 的对称 $A$。每个椭圆都位于半径为 $a_1^{-1/2} = \frac12$ 和 $a_0^{-1/2} = 1$ 的两个虚线圆之间。(a) $A$ 变化缓慢。(b) $A$ 取两个值，如同复合材料中的情形。
:::

对于检验函数，$Lu \cdot v$ 的积分变为双线性型
$$ a(u, v) = \int_U \big( A \nabla u \cdot \nabla v + (b \cdot \nabla u) \, v + c \, u v \big) \, dx , \qquad u, v \in H^1(U) . $$ {#eq:ewk-form}
它是有界的：由柯西-施瓦茨不等式可知
$$ |a(u, v)| \le M \, \lVert u \rVert_{H^1(U)} \lVert v \rVert_{H^1(U)} , \qquad M = a_1 + \lVert b \rVert_{L^\infty(U)} + \lVert c \rVert_{L^\infty(U)} . $$ {#eq:ewk-bounded}

::: definition def:ewk-weak-solution (弱解)
设$\ell$是$H_0^1(U)$上的有界线性泛函，例如$\ell(v) = \int_U f v \, dx$，其中$f \in L^2(U)$。若函数$u \in H^1(U)$在$U$中是$Lu = \ell$的**弱解**，则
$$ a(u, v) = \ell(v) \qquad \text{for all } v \in H_0^1(U) . $$ {#eq:ewk-weak}
如果$u$也属于$H_0^1(U)$，则它是$Lu = \ell$在$U$中于$u = 0$上$\partial U$的弱解。
:::

只需检验$v \in C_c^\infty(U)$，因为两边在$v$上都连续。对于$\ell(v) = \int_U fv \, dx$，我们写出$Lu = f$。

::: proposition prop:ewk-classical (经典解是弱解)
设$A$属于类$C^1$，且$f \in L^2(U)$连续。若$u \in H^1(U)$属于类$C^2$，并在$U$的每一点满足$Lu = f$，则$u$是$Lu = f$的弱解。
:::

::: proof
设 $v \in C_c^\infty(U)$。$v A \nabla u$ 经 $0$ 延拓后属于 $C^1$ 类，且具有紧支集，因此其散度的积分为 $0$。即 $\int_U A \nabla u \cdot \nabla v \, dx = -\int_U \operatorname{div}(A \nabla u) \, v \, dx$。再加入含 $b$ 和 $c$ 的项。
:::

对属于$C^2$类的$u$，其逆命题就是@exr:ewk-classical。因此，对光滑函数而言，这一新说法不会改变什么。

## 表面处发生了什么

弱方程知道在$A$跃变的表面上必须发生什么。

::: proposition prop:ewk-transmission (界面处的条件)
设$U_1$和$U_2$是$U$中互不相交的 Lipschitz 区域，使得$\Gamma = U \setminus (U_1 \cup U_2)$的测度为$0$。设$A = A_i$在$U_i$上成立，其中$A_i$在$\bar U_i$上属于$C^1$类。设$u = u_i$在$U_i$上成立，其中$u_i$在$\bar U_i$上属于$C^2$类，并设$f \in L^2(U)$。那么，$u$属于$H^1(U)$，且是$-\operatorname{div}(A \nabla u) = f$在$U$中的弱解，当且仅当下面三个条件成立。

1. $-\operatorname{div}(A_i \nabla u_i) = f$ 几乎处处在 $U_i$ 中，对于 $i = 1, 2$。
2. $u_1 = u_2$在$\Gamma$上。
3. $A_1 \nabla u_1 \cdot \nu = A_2 \nabla u_2 \cdot \nu$ 在 $\Gamma$ 上几乎处处成立，其中 $\nu$ 是区域 $U_1$ 的外法向量。
:::

::: proof
在$\Gamma$的某一点附近，不妨设区域$U_1$位于一个利普希茨图的上方。该图下方的开集除去一个零测集后属于$U_2$。利普希茨区域位于其边界的一侧，因此在那一侧$U_2$等于这个集合。于是$\Gamma = U \cap \partial U_1 = U \cap \partial U_2$，且$U_2$在$\Gamma$上的外法向量为$-\nu$。

*函数。* 设 $\varphi \in C_c^\infty(U)$。由@eq:esb-divergence在区域$U_1$和$U_2$中
$$ \int_U u \, \partial_j \varphi \, dx = -\sum_i \int_{U_i} \varphi \, \partial_j u_i \, dx + \int_\Gamma (u_1 - u_2) \, \varphi \, \nu_j \, dS . $$
若条件 2 成立，则定义在$U_i$上、取值为$\partial_j u_i$的函数就是弱导数$\partial_j u$。它有界，所以$u \in H^1(U)$。反过来，设$u \in H^1(U)$。在$U_i$中取检验函数，可得$\partial_j u = \partial_j u_i$在该处成立。因此对所有的$\varphi$和$j$，在$\Gamma$上的积分都是$0$。于是$(u_1 - u_2) \nu = 0$在$\Gamma$上几乎处处成立，再由连续性得$u_1 = u_2$在$\Gamma$上成立。

*方程。* 同样地
$$ \int_U A \nabla u \cdot \nabla \varphi \, dx = -\sum_i \int_{U_i} \operatorname{div}(A_i \nabla u_i) \, \varphi \, dx + \int_\Gamma (A_1 \nabla u_1 - A_2 \nabla u_2) \cdot \nu \, \varphi \, dS . $$ {#eq:ewk-jump}
若条件 1 和条件 3 成立，则右边为$\int_U f \varphi \, dx$。反过来，设$u$是弱解。在$U_i$中取检验函数可得条件 1。于是对所有$\varphi \in C_c^\infty(U)$，在$\Gamma$上的积分都是$0$，这就给出了条件 3。
:::

条件 2 和条件 3 合称**传输条件**：函数和穿过界面的通量都是连续的。梯度不连续。

::: example ex:ewk-angles (折射定律)
设一边 $A = k_1 I$，另一边 $A = k_2 I$。由条件 2，$\nabla u_1$ 和 $\nabla u_2$ 沿 $\Gamma$ 的分量相等。记其长度为 $t$。由条件 3，它们沿 $\nu$ 的分量分别为 $\frac{q}{k_1}$ 和 $\frac{q}{k_2}$，且具有相同的 $q$。因此，通量与法向量之间的夹角 $\theta_i$ 满足
$$ \frac{\tan \theta_1}{\tan \theta_2} = \frac{k_1 t / q}{k_2 t / q} = \frac{k_1}{k_2} . $$ {#eq:ewk-angles}
在导电性更好的材料中，磁通量与法线方向的夹角更大。@fig:ewk-interface展示了均匀磁场中一个圆盘的情况。
:::

::: figure fig:ewk-interface {fig=n11-ewk-interface width=0.85}
周围平面介质导热系数为 $1$ 时，与其导热系数不同的圆盘附近的热流线。(a) 圆盘内为 $4$，热流线进入圆盘。(b) 圆盘内为 $\frac14$，热流线绕过圆盘。两种情况下圆盘内的通量都是常量，而热流线按 @eq:ewk-angles 发生偏折。
:::

::: pitfall pit:ewk-nondivergence (不必进行散度运算)
对光滑的$A$，可以写成$\operatorname{div}(A \nabla u) = \sum a_{ij} \, \partial_{ij} u + \sum (\partial_i a_{ij}) \, \partial_j u$。若$A$跳跃，右边就没有意义：第一项在$n = 1$时是跳跃乘以点质量，在$n \ge 2$时是跳跃乘以界面上的测度。方程$-\operatorname{div}(A \nabla u) = f$和$-\sum a_{ij} \, \partial_{ij} u = f$是两个不同的问题。前者在本章中讨论；第 5 章至第 8 章讨论后者，主要针对更光滑的系数，第 10 章则讨论系数仅为可测的情形。
:::

::: check chk:ewk-definition
1. 求$A = \begin{pmatrix} 1 & -3 \\ 3 & 1 \end{pmatrix}$中的最佳常数$a_0$和$a_1$。
2. $Lu = -(|x| \, u')'$在$(-1, 1)$上是否一致椭圆？
3. 设 $b = 0$ 和 $c = 0$。常数函数是否是 $Lu = 0$ 在 $U$ 中的弱解？它是否是有界区域 $U$ 的狄利克雷问题的解？
4. 在@prop:ewk-transmission的证明中，哪里需要用到$\varphi = 0$在$\partial U$附近这一条件？
:::
