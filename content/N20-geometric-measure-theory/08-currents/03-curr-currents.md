---
title: 电流
---

本节确定符号，并定义边界与质量。

## 形式与符号

一个次数为$m$的$U$上的形式是$\omega = \sum_I \omega_I \, dx^I$，其系数光滑。$\mathcal{D}^m(U)$是$U$中$m$形式的紧支撑空间。我们说$\omega_j \to \omega$在$\mathcal{D}^m(U)$中，如果所有支撑都包含在一个$U$的紧子集内，且所有系数的导数一致收敛。我们用$\sup \lVert \omega \rVert$表示组合质量$\lVert \omega(x) \rVert$的最大值。

符号为G4：$d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \alpha \wedge d\beta$用于$k$-形式$\alpha$，且边界以外法向量优先（@def:stk-boundary-orientation）。在平面中，圆盘的边界沿逆时针方向进行。

在最高阶情况下，这些符号的如下形式是有用的。对于向量场 $X$，令 $\omega_X = \sum_i (-1)^{i-1} X_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$。则
$$ d\omega_X = \operatorname{div} X \, dx^1 \wedge \dots \wedge dx^n , \qquad \lVert \omega_X \rVert = |X| , \qquad \langle \omega_X, \tau \rangle = X \cdot \nu $$ {#eq:curr-field-form}
如果$\nu$是单位向量，且$\tau$是具有$\nu \wedge \tau = e_1 \wedge \dots \wedge e_n$的单位$(n-1)$-向量。第二个等式成立，因为$(n-1)$-余矢的共质是其欧几里得范数。对于第三个等式，$\omega_X(v_2, \dots, v_n) = \det(X, v_2, \dots, v_n)$。每一个$(n-1)$-形式都等于某个$X$的$\omega_X$。

::: definition def:curr-current (电流)
$U$上的$m$维**流**是指一个线性泛函$T \colon \mathcal{D}^m(U) \to \mathbb{R}$，只要$\mathcal{D}^m(U)$中$\omega_j \to \omega$，就有$T(\omega_j) \to T(\omega)$。这些流构成的空间是$\mathcal{D}_m(U)$。

$T$的边界是当前的$\partial T \in \mathcal{D}_{m-1}(U)$与$\partial T(\omega) = T(d\omega)$。对于$m = 0$，我们取$\partial T = 0$。$\operatorname{supp} T$的支撑是$U$中去掉最大的开集$V$的部分，该开集满足对所有$\omega$（其支撑在$V$内）都有$T(\omega) = 0$。我们记为$T_j \to T$，当且仅当对每个$\omega \in \mathcal{D}^m(U)$都有$T_j(\omega) \to T(\omega)$。
:::

当$m = 0$时，电流就是一个分布：@def:lcvx-distribution中的界与我们对序列的条件等价。当$m > 0$时，电流是一个由$\binom{n}{m}$个分布组成的组，每个对应一个$dx^I$。由单位分解可知，最大的开集$V$存在。由于$dd = 0$，有$\partial \partial T = 0$。若$T$具有紧支撑，则对$U$上的每个光滑形式$\omega$，$T(\omega)$都有定义：把$\omega$乘以一个在$\operatorname{supp} T$附近取$1$的截断函数。

第一个例子是定向曲面。设$M \subset U$是维数为$m$、带有边界的定向子流形，且作为$U$中的子集是闭的。则$[\![M]\!](\omega) = \int_M \omega$是一个电流，斯托克斯定理（@thm:stk-stokes）指出
$$ \partial [\![M]\!] = [\![\partial M]\!] . $$ {#eq:curr-stokes}
同样的公式也适用于单纯形和立方体，只要给它们的各个面赋予定向（把棱角磨圆再取极限）。对一个点，有$[\![p]\!](f) = f(p)$。从$p$到$q$的线段$[\![p, q]\!]$的边界是$[\![q]\!] - [\![p]\!]$。可测集$E \subset U$给出$[\![E]\!](g \, dx^1 \wedge \dots \wedge dx^n) = \int_E g \, dx$。对于$L^1_{\mathrm{loc}}(U)$中的函数$u$，用$\int_U g u \, dx$定义$[\![U]\!] \llcorner u$，并且@eq:curr-field-form给出
$$ \partial \big( [\![U]\!] \llcorner u \big)(\omega_X) = \int_U u \operatorname{div} X \, dx . $$ {#eq:curr-top-boundary}
若$E$具有光滑边界、外法向量为$\nu_E$，对$u = \mathbf{1}_E$而言这就是$\int_{\partial E} X \cdot \nu_E \, d\mathcal{H}^{n-1}$。所以$\partial [\![E]\!]$就是对$\partial E$积分，其中$\nu = \nu_E$的$\tau$取@eq:curr-field-form。对区间来说，$\partial [\![a, b]\!] = [\![b]\!] - [\![a]\!]$。

::: example ex:curr-triangles (三个共用一条边的三角形)
对于点$p, q, r$，设$[\![p, q, r]\!]$是定向为$(q - p) \wedge (r - p)$的三角形。则
$$ \partial [\![p, q, r]\!] = [\![q, r]\!] - [\![p, r]\!] + [\![p, q]\!] . $$
设$r_1, r_2, r_3$是$\mathbb{R}^3$中位于过$p$和$q$的直线附近的三个点，并加上三个三角形$[\![p, q, r_i]\!]$。边$[\![p, q]\!]$出现三次。它在边界中的重数为$3$，如@fig:curr-boundary(b) 所示。如果两个三角形沿公共边的定向相反，如 (a) 所示，那么这条边就在边界中消失。
:::

::: figure fig:curr-boundary {fig=n20-curr-boundary width=0.95}
(a) 两个三角形$[\![p, q, r_1]\!]$和$-[\![p, q, r_2]\!]$。公共边上的两个方向相互抵消，边界是围绕两者的曲线。(b) 三个三角形$[\![p, q, r_i]\!]$，它们在公共边上方向相同。边界中这条边出现三次。
:::

## 质量

::: definition def:curr-mass (质量)
**电流** $T \in \mathcal{D}_m(U)$ 的质量是
$$ \mathbf{M}(T) = \sup \{ T(\omega) : \omega \in \mathcal{D}^m(U), \ \sup \lVert \omega \rVert \le 1 \} . $$ {#eq:curr-mass}
对一个开集$V \subset U$，令$\mathbf{M}_V(T)$为对所有支撑在$V$中的微分形式取的上确界。如果对每个开集$V$（其闭包紧含于$U$中）都有$\mathbf{M}_V(T) < \infty$，则称该电流具有*局部有限质量*。
:::

质量只能在极限情况下减少：如果 $T_j \to T$，那么
$$ \mathbf{M}_V(T) \le \liminf_{j \to \infty} \mathbf{M}_V(T_j) , $$ {#eq:curr-lsc}
因为 $T(\omega) = \lim_j T_j(\omega) \le \liminf_j \mathbf{M}_V(T_j)$ 对于每个 $\omega$ 在上确界处成立。

::: proposition prop:curr-finite-mass (质量有限的电流是测度) {lean="none: Mathlib has no currents and no comass"}
设$T \in \mathcal{D}_m(U)$具有局部有限的质量。则存在$U$上的Radon测度$\lVert T \rVert$，以及一个Borel映射$\vec{T} \colon U \to \Lambda_m \mathbb{R}^n$，使得对$\lVert T \rVert$-几乎每个$x$，质量范数满足$\lVert \vec{T}(x) \rVert = 1$，并且
$$ T(\omega) = \int_U \langle \omega, \vec{T} \rangle \, d\lVert T \rVert \qquad \text{for } \omega \in \mathcal{D}^m(U) . $$ {#eq:curr-representation}
该测度唯一，该映射几乎处处唯一，并且对每个开集$V \subset U$都有$\lVert T \rVert(V) = \mathbf{M}_V(T)$。
:::

::: proof
*存在性。* 设$V$是$U$中的开集，且其闭包为紧集。对于在$V$中有支撑的$\omega$，有$|T(\omega)| \le \mathbf{M}_V(T) \sup \lVert \omega \rVert$。通过平滑化，每一个在$V$内具有紧支撑的连续$m$形式都是这样$\omega$的等度极限，其支撑位于$V$的一个紧子集内。因此，$T$可延拓到所有在$U$内具有紧支撑的连续$m$形式，且保持相同的界。由@thm:hcov-vector-riesz和@prop:hcov-polar可知，存在一个Radon测度$\mu$和一个Borel映射$\sigma$，其欧几里得范数为$|\sigma| = 1$，使得$T(\omega) = \int \langle \omega, \sigma \rangle \, d\mu$成立。质量范数$\lVert \sigma \rVert$介于$1$与一个常数之间。设$\lVert T \rVert = \lVert \sigma \rVert \mu$和$\vec{T} = \sigma / \lVert \sigma \rVert$。

*唯一性。* 向量测度 $\vec{T} \, \lVert T \rVert$ 由 @thm:hcov-vector-riesz 唯一确定。它相对于其总变差 $\mu$ 的密度 $\sigma$ 几乎处处唯一，且 $\lVert T \rVert$ 和 $\vec{T}$ 如上由 $\mu$ 和 $\sigma$ 推出。

*质量。* 由于$\langle \omega, \vec{T} \rangle \le \lVert \omega \rVert$，我们有$\mathbf{M}_V(T) \le \lVert T \rVert(V)$。对于另一个不等式，令$\varepsilon > 0$和$c < \lVert T \rVert(V)$。令$\varphi_1, \varphi_2, \dots$在$m$-余矢量集合中稠密，其共质不超过$1$。对几乎每一个$x$，$\langle \varphi_i, \vec{T}(x) \rangle$在$i$上的上确界为$\lVert \vec{T}(x) \rVert = 1$。令$A_i \subset V$为$x$的博雷尔集，其中$i$是第一个满足$\langle \varphi_i, \vec{T}(x) \rangle > 1 - \varepsilon$的下标。这些集合互不相交且覆盖了$V$的几乎全部部分。因此存在$N$以及对应于$i \le N$的紧集$K_i \subset A_i$，满足$\lVert T \rVert(K_1 \cup \dots \cup K_N) > c$。令$K$为其并集。这些$K_i$具有互不相交的开邻域$V_i \subset V$，其闭包紧致且$\lVert T \rVert \big( \bigcup_i V_i \setminus K \big) < \varepsilon$。选取光滑函数$0 \le \chi_i \le 1$，其在$V_i$中有紧支集，在$K_i$上定义于$\chi_i = 1$。形式$\omega = \sum_i \chi_i \varphi_i$在每一点处的共质不超过$1$。
$$ \mathbf{M}_V(T) \ge T(\omega) \ge (1 - \varepsilon) \lVert T \rVert(K) - \lVert T \rVert \Big( \bigcup_i V_i \setminus K \Big) > (1 - \varepsilon) c - \varepsilon . $$
设 $\varepsilon \to 0$ 和 $c \to \lVert T \rVert(V)$。
:::

每一个测度与域的组合都通过@eq:curr-representation产生一个电流。对于一个定向曲面$M$，设$\tau(x) = u_1 \wedge \dots \wedge u_m$为$T_xM$的一个正交归一基。则$[\![M]\!](\omega) = \int_M \langle \omega, \tau \rangle \, d\mathcal{H}^m$，且$\tau$是简单的，其具有$\lVert \tau \rVert = 1$。因此$\lVert [\![M]\!] \rVert = \mathcal{H}^m \llcorner M$，质量等于面积。同样地，$\lVert [\![U]\!] \llcorner u \rVert$是$|u|$倍的勒贝格测度。

## 限制

@eq:curr-representation的表示对具有有界Borel系数的形式成立。对于一个有界Borel函数$h$，令
$$ (T \llcorner h)(\omega) = \int_U h \, \langle \omega, \vec{T} \rangle \, d\lVert T \rVert , \qquad T \llcorner A = T \llcorner \mathbf{1}_A . $$
对于一个光滑形式$\alpha$的次数$k \le m$，设$(T \llcorner \alpha)(\omega) = T(\alpha \wedge \omega)$。它的维数为$m - k$，且对每一个电流都有定义。对于一个光滑函数$h$，有$h \, d\omega = d(h \omega) - dh \wedge \omega$，所以
$$ \partial(T \llcorner h) = (\partial T) \llcorner h - T \llcorner dh . $$ {#eq:curr-product-rule}
由@prop:curr-comass-rules的第4部分可知，$\mathbf{M}(T \llcorner dh) \le \sup |dh| \, \mathbf{M}(T)$。

::: check chk:curr-currents
1. 哪个电流在$\mathbb{R}$上是$\partial [\![0, 1]\!] \llcorner h$的光滑函数$h$？验证@eq:curr-product-rule在$T = [\![0, 1]\!]$上的情况。
2. 设 $T(\omega) = \omega_1(0)$ 在 $\omega = \omega_1 \, dx + \omega_2 \, dy$ 上关于 $\mathbb{R}^2$。求 $\mathbf{M}(T)$、$\lVert T \rVert$ 和 $\partial T$。$\partial T$ 的质量是有限的吗？
3. 为何@prop:curr-finite-mass中最后一个命题的证明不能与$\langle \omega, \vec{T} \rangle = 1$的形式相同？
:::
