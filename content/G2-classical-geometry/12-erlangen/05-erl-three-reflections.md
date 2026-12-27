---
title: 三次反射在三种几何中
---

本书已经三次证明三反射定理：对平面（@thm:ipl-three-reflections）、对球面（@thm:sph-three-reflections）和对双曲平面（@thm:hyb-three-reflections）。三个证明的结构相同。一次反射把基点的像移回基点，其余部分属于稳定子群$\mathrm{O}(2)$，最多再用两次反射就能做到。@sec:erl-homogeneous解释了原因：这三个平面都是形如$G / \mathrm{O}(2)$的空间，其中三个群$G$具有相同的$\mathrm{O}(2)$。在本节中，一个证明涵盖全部三种情况。

设$V$是维数为$n$的实向量空间，带有非退化的对称双线性型$B$（@def:form-nondegenerate）。群$\mathrm{O}(B)$是$V$上满足下述条件的线性映射$A$的集合：对所有$x$和$y$，都有$B(A x, A y) = B(x, y)$。向量$v$在$B(v, v) \ne 0$时称为**各向异性**的。

::: definition def:erl-form-reflection (形式的反射)
设$v$是各向异性的。关于$v$的$B$的反射是如下线性映射
$$r_v(x) = x - 2 \frac{B(x, v)}{B(v, v)} v.$$
一个**形式的反射**是这种类型的映射。
:::

::: lean def:erl-form-reflection
:::

映射$r_v$将$v$送到$-v$，并固定$v^{\perp} = \{x : B(x, v) = 0\}$中的每个向量。由于$B(v, v) \ne 0$，每个$x$都可写成$\lambda v + x'$，其中$\lambda = B(x, v) / B(v, v)$，$x'$属于$v^{\perp}$。所以$r_v r_v$是恒等映射，并且$\det r_v = -1$。展开$B(r_v x, r_v y)$：中间两项给出$-4 B(x, v) B(y, v) / B(v, v)$，最后一项给出$+4 B(x, v) B(y, v) / B(v, v)$。所以$r_v$属于$\mathrm{O}(B)$。对于点积，$r_v$是豪斯霍尔德反射（@def:householder-reflection）；在$S^2$上，它是极点$v / |v|$对应的大圆反射（@def:sph-reflection）。对于洛伦兹型和一个类空的$v$，它是@def:hyb-reflection的双曲反射。

::: algorithm alg:erl-form-reflection (形式的反射的矩阵)
1. 已知$B$在某个基下的对称矩阵$G$，以及向量$v$的坐标，计算$w = G v$和$q = v^{\mathsf T} w$
2. 若$q = 0$，则报告$v$是各向同性的，不存在反射
3. 返回矩阵 $I - \frac{2}{q} v w^{\mathsf T}$
:::

第三步的矩阵把$x$映到$x - 2 (w^{\mathsf T} x / q) v$，并且$w^{\mathsf T} x = B(x, v)$。前面的三个证明都用到了下面这个引理，只是形式不同：@lem:ipl-bisector、@lem:sph-swap和@lem:hyb-swap。

::: lemma lem:erl-reflection-moves-vector (把一个向量映到另一个向量的反射)
设$x$和$y$是满足$B(x, x) = B(y, y)$和$B(x - y, x - y) \ne 0$的向量。那么$r_{x - y}$交换$x$和$y$。
:::

::: proof
设$v = x - y$。则$B(v, v) = B(x, x) - 2 B(x, y) + B(y, y) = 2 B(x, x) - 2 B(x, y) = 2 B(x, v)$。因此$r_v(x) = x - v = y$。由于$r_v r_v$是恒等变换，所以$r_v(y) = x$。
:::

::: lean lem:erl-reflection-moves-vector
:::

## 统一证明

::: theorem thm:erl-three-reflections (三种几何中的反射) {lean="none: the proof needs the theorem of Cartan and Dieudonné, which Mathlib does not have"}
设$B$是$\mathbb{R}^3$上的非退化对称双线性型，符号差为$(3, 0)$或$(2, 1)$。那么$\mathrm{O}(B)$中的每个元素都是$B$中至多三个反射的乘积。
:::

::: proof
由@thm:form-real-classification可知，存在一组基$e_1, e_2, e_3$，使得$B$的矩阵为$J = \operatorname{diag}(1, 1, \varepsilon)$，其中$\varepsilon = 1$或$\varepsilon = -1$。在由$e_1$和$e_2$张成的平面$e_3^{\perp}$上，无论哪种情况，$B$都是点积。设$A$属于$\mathrm{O}(B)$，并设$w = A e_3$，于是$B(w, w) = B(e_3, e_3) = \varepsilon$。

第一步。若$w \ne e_3$，则$v = w - e_3$是各向异性的。事实上$B(v, v) = 2 \varepsilon - 2 B(w, e_3)$。当$\varepsilon = 1$时，该形式是点积，柯西-施瓦茨不等式给出$B(w, e_3)^2 \le 1$。当$\varepsilon = -1$时，向量$e_3$是类时向量，由@thm:hyb-reverse-cauchy-schwarz可得$B(w, e_3)^2 \ge 1$。两种情况下，等号成立当且仅当$w = \pm e_3$。若$B(v, v) = 0$，则$B(w, e_3) = \varepsilon$，所以等号成立，有$w = \pm e_3$，而$w = -e_3$会得到$B(w, e_3) = -\varepsilon$。于是$w = e_3$，但这种情况我们已排除。由@lem:erl-reflection-moves-vector可得$r_v(w) = e_3$，并且$A_1 = r_v A$保持$e_3$不变。若$w = e_3$，令$A_1 = A$。

第二步。对$e_3^{\perp}$中的$y$，有$B(A_1 y, e_3) = B(A_1 y, A_1 e_3) = B(y, e_3) = 0$。所以$A_1$把平面$e_3^{\perp}$映到自身，并保持其上的点积不变。在基$e_1, e_2, e_3$下，它的矩阵为$\operatorname{diag}(Q, 1)$，其中$Q$属于$\mathrm{O}(2)$，因为第三列是$e_3$，且当$i = 1, 2$时$B(A_1 e_i, e_3) = 0$。

第三步。由@prop:ipl-o2，$Q$是反射$S_\varphi$或旋转$R_\theta = S_{\theta/2} S_0$。对$e_3^{\perp}$中的单位向量$u$，$B$关于$r_u$的反射矩阵为$\operatorname{diag}(H_u, 1)$，其中$H_u$是$\mathbb{R}^2$的豪斯霍尔德反射，而且每个$S_\varphi$都是这样的$H_u$。所以$A_1$是至多两个反射$r_u$的乘积，因此$A = r_v A_1$是至多三个反射的乘积。
:::

这个证明还能得出更多结论。如果$A$保持$e_3$不变，那么至多需要两个反射；反射个数为偶数当且仅当$\det A = 1$。

**球面。** 当$\varepsilon = 1$时，$\mathrm{O}(B) = \mathrm{O}(3)$是$S^2$（@thm:sph-isometries）的等距群，定理为@thm:sph-three-reflections。第一步是针对平分$e_3$和$w$的大圆作反射。

**双曲平面。** 当$\varepsilon = -1$时，$B$是洛伦兹型。设$A$属于$\mathrm{O}^+(2,1)$。那么$w$属于$\mathbf{H}^2$，有$B(v, v) = 2 (\cosh d(w, e_3) - 1) > 0$，并且$v$是类空向量。第三步中的向量$u$也是类空向量。所以所有反射都是双曲反射，定理为@thm:hyb-three-reflections。当$A$不在$\mathrm{O}^+(2,1)$中时，向量$w$位于下叶，$v$是类时向量，且$r_v$交换两叶。

**欧几里得平面。** 这个平面不是非退化型的二次曲面，但这个证明通过仿射坐标图仍然适用。当$\varepsilon = \pm 1$，有$J^2 = I$，而对余向量$m = J v$，有$B(x, v) = m \cdot x$和$B(v, v) = m^{\mathsf T} J m$。所以
$$r_v(x) = x - 2 \frac{m \cdot x}{m^{\mathsf T} J m} \, J m,$$
固定平面$m \cdot x = 0$的反射。当$\varepsilon = 0$时，只要$m_1^2 + m_2^2 \ne 0$，且$J = \operatorname{diag}(1, 1, 0)$，这个公式也成立。在坐标图$x = (u, 1)$上，它给出
$$(u, 1) \mapsto \Big( u - 2 \frac{m_1 u_1 + m_2 u_2 + m_3}{m_1^2 + m_2^2} (m_1, m_2), \ 1 \Big),$$
$\mathbb{R}^2$关于直线$m_1 u_1 + m_2 u_2 + m_3 = 0$的反射（@def:ipl-reflection）。第一步的余向量是$m = J(w - e_3) = (w_1, w_2, \varepsilon (w_3 - 1))$。在$S^2$和$\mathbf{H}^2$上有$w_1^2 + w_2^2 = \varepsilon (1 - w_3^2)$，所以当$w_3 \ne -1$时，
$$m = \Big( w_1, \ w_2, \ -\frac{w_1^2 + w_2^2}{1 + w_3} \Big). \qquad (\ast)$$
当$\varepsilon = 0$时，等距变换$u \mapsto Q u + t$的矩阵的第$w = (t, 1)$行为$(Q, t)$和$(0, 1)$。于是由$(\ast)$得$m = (t, -|t|^2/2)$，它对应的直线$t \cdot u = |t|^2 / 2$是$0$和$t$的垂直平分线。第二步和第三步不变，因为经过基点的直线的反射有$m_3 = 0$，用不到$\varepsilon$。所以同样的三步证明@thm:ipl-three-reflections；第一个镜面的公式$(\ast)$是三平面通用的一个公式。

::: example ex:erl-milestone (在三个平面中表示同一个等距变换)
设$S$是直线$x_2 = 0$上的反射，$R$是绕基点转$1$的旋转，$T$是沿直线$x_2 = 0$平移$1$。那么$T$是绕$e_2$的旋转，它把$e_3$映到$S^2$上的$(\sin 1, 0, \cos 1)$；同时它也是在$\mathrm{E}^2$中平移$(1, 0)$的平移，还是$\mathbf{H}^2$上沿@def:hyb-translation平移的双曲平移$B_1$。在每个平面中取$f = T R S$，于是$w = (\sin 1, 0, \cos 1)$，$(1, 0, 1)$或$(\sinh 1, 0, \cosh 1)$。公式$(\ast)$给出第一个镜面
$$m_1 = (0.8415, 0, -0.4597), \qquad (1, 0, -0.5), \qquad (1.1752, 0, -0.5431).$$
那么$A_1 = r_{m_1} f$是绕$e_3$转$\pi - 1$的旋转，所以另外两个镜面在三个平面中相同：$m_2 = (-\cos \tfrac12, \sin \tfrac12, 0)$和$m_3 = (0, 1, 0)$。@fig:erl-three-reflections画出了它们。
:::

::: figure fig:erl-three-reflections {fig=g2-erl-three-reflections width=1.0}
@ex:erl-milestone的等距变换$f = T R S$在$S^2$、$\mathrm{E}^2$和$\mathbf{H}^2$中的情形（在克莱因模型中绘制），并画出三角形$T_0$及其像$f(T_0)$。第一条镜线$m_1$位于基点$o$和$f(o)$的正中间。镜线$m_2$和$m_3$都经过$o$，并且在三幅图中方程相同。
:::

::: check chk:erl-three-reflections
1. 对于$\mathbb{R}^3$和$v = (1, 1, 0)$上的点积，写出矩阵$r_v$。
2. 对于洛伦兹形式，是否存在一个反射 $r_v$ 与 $v = (1, 0, 1)$？
3. 在@ex:erl-milestone中，验证$m_1 = (1, 0, -\tfrac12)$是$\mathrm{E}^2$中的直线$u_1 = \tfrac12$，且$\mathbf{H}^2$中的直线$m_1$是克莱因模型中的弦$u_1 = \tanh \tfrac12$。
:::
