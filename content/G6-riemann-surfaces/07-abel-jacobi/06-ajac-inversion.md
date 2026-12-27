---
title: 雅可比反演
---

阿贝尔定理描述了作用在次数为$0$的除子上的映射$A$的核。像是整个雅可比簇，并且次数为$g$的有效除子已经足够。我们首先把这些除子构造成复流形。

## 对称幂

设 $d \geq 1$。对称群 $S_d$通过坐标置换作用于 $X^d$。轨道等价于一个有效除子 $p_1 + \dots + p_d$，其次数为 $d$。

::: definition def:ajac-symmetric-power (对称幂)
**曲面的对称幂**：曲面$X$的$d$次对称幂是空间$\operatorname{Sym}^d X = X^d / S_d$，赋予商拓扑。它的点是$X$上次数为$d$的有效除子。
:::

::: lean def:ajac-symmetric-power
:::

在有两个相等项的点处，$X^d$的坐标无法给出坐标图。对于$X = \mathbb{C}$和$d = 2$，当已知$z_1 + z_2$和$z_1 z_2$时，可知无序对$\{z_1, z_2\}$。这一想法一般也成立。

设$D = m_1 p_1 + \dots + m_r p_r$，其中不同点为$p_i$和$m_i \geq 1$。选取围绕$p_i$的不相交坐标邻域$U_i$，其坐标映射为$z_i$。令$\mathcal{U}$为$\operatorname{Sym}^d X$中每个$i$恰好有$m_i$个点落在$U_i$的除子集合。若$x_1, \dots, x_{m_i}$是此类除子$E$在$U_i$中的点，则
$$ P_i(T) = \prod_{k=1}^{m_i} \big( T - z_i(x_k) \big) = T^{m_i} - s_{i1} T^{m_i - 1} + \dots + (-1)^{m_i} s_{i m_i} . $$ {#eq:ajac-symmetric-chart}
$s_{i1}, \dots, s_{i m_i}$是坐标的初等对称函数。对所有$i$合并来看，共有$d$个数。

::: proposition prop:ajac-symmetric-power (对称幂是一个流形) {lean="none: Mathlib has no manifold structure on the quotient of a manifold by a finite group with fixed points"}
1. $\operatorname{Sym}^d X$是一个紧致、连通的豪斯多夫空间。映射$E \mapsto (s_{ik})$将集合$\mathcal{U}$映射为局部坐标，使其成为一个复维度为$d$的复流形。商映射$X^d \to \operatorname{Sym}^d X$是全纯的。
2. 映射$A_d \colon \operatorname{Sym}^d X \to \operatorname{Jac} X$，即$A_d(p_1 + \dots + p_d) = A(p_1) + \dots + A(p_d)$，是全纯的。
:::

::: proof
*空间。* 商空间$\operatorname{Sym}^d X$紧致且连通，因为$X^d$紧致且连通。在豪斯多夫空间$X^d$中，两个不同的轨道是互不相交的有限集。它们有互不相交的开邻域。把这两个邻域在所有置换下的像取并，所得到的两个集合仍然互不相交、为开集且置换不变。因此商空间是豪斯多夫的。

*图表是同胚映射。* 点集$X^d$在$m_i$个坐标下的$U_i$部分是开集，因此$\mathcal{U}$是开集。它同构于空间$U_i^{m_i}/S_{m_i}$的乘积。因此考虑一个圆盘$U = \{ |z| < 1 \}$和一个数$m$。映射$s \colon \mathbb{C}^m \to \mathbb{C}^m$将$(z_1, \dots, z_m)$映射到其初等对称函数，是连续的。它是满射，因为每个首一多项式都可以分解为一次因式的乘积，且其纤维是$S_m$的轨道。多项式的根关于其系数是有界的，因此紧集的原像是紧集。故$s$是闭映射，并给出同胚映射$\mathbb{C}^m/S_m \to \mathbb{C}^m$。集合$U^m$是开集且不变，因此其像也是开集，且$s$在$U^m/S_m$上限制为该像上的同胚映射。

*坐标变换是全纯的。* 设$F$是点$q \in U_i$邻域上的全纯函数，$V \subset U_i$是围绕$q$的小圆盘，且$F$在其闭包上全纯。对于接近给定除子$E$的所有除子$E'$，只要$E$中没有点落在圆周$\partial V$上，留数定理给出
$$ \sum_{x \in E', \, x \in V} F(x) = \frac{1}{2 \pi i} \int_{\partial V} F(z) \, \frac{P_i'(z)}{P_i(z)} \, dz , $$ {#eq:ajac-power-sum}
其中点按重数重复计数，且$z = z_i$。$P_i$的系数是$E'$的坐标$\pm s_{ik}$，且$P_i$在$\partial V$上无零点。因此右边是这些坐标的全纯函数。现在设$z'_j$为$U'_j$上第二个坐标系的一个坐标图。设$E$是两个坐标系中都存在的除子，并在$E$中各点$U'_j$附近取小圆盘$V$。把这些$V$上的@eq:ajac-power-sum求和，其中$F = (z'_j)^n$，可以看出$U'_j$中各点的坐标$z'_j$的幂和是$E$附近旧坐标的全纯函数。由牛顿恒等式，初等对称函数是幂和的多项式。因此坐标变换是全纯的。

*两个映射。* 在坐标图中，商映射由多项式$s_{ik}$给出。对于$A_d$，设$H_i$为$\omega_1, \dots, \omega_g$在$U_i$上的原函数构成的向量，满足$A = H_i \bmod \Lambda$。则在$E$附近$A_d(E') = \sum_i \sum_{x \in E', \, x \in U_i} H_i(x) \bmod \Lambda$，该和由@eq:ajac-power-sum知是全纯的。
:::

@fig:ajac-symmetric-square展示了情况$d = 2$。如果$D$的点各不相同，则所有$m_i$都是$1$，图表的坐标就是数字$z_i(x_i)$本身。

::: figure fig:ajac-symmetric-square {fig=g6-ajac-symmetric-square width=0.9}
对称平方。（a）曲线与自身的乘积，画成带实坐标的正方形。点对$(x_1, x_2)$和$(x_2, x_1)$位于镜像位置，对角线不动。（b）在坐标$s_1 = x_1 + x_2$和$s_2 = x_1 x_2$下的像。对角线映射到抛物线$s_1^2 = 4 s_2$上。实点对的像止于抛物线。抛物线之外是共轭复数点对。
:::

## 定理

::: theorem thm:ajac-inversion (雅可比反演定理) {lean="none: the proof uses the symmetric power as a manifold and the theorem of Abel, which Mathlib does not have"}
设$X$为一个亏格为$g \geq 1$的紧黎曼面。映射$A_g \colon \operatorname{Sym}^g X \to \operatorname{Jac} X$是满射。因此对每个$x \in \operatorname{Jac} X$，都存在点$p_1, \dots, p_g \in X$使得
$$ A(p_1) + \dots + A(p_g) = x . $$ {#eq:ajac-inversion}
:::

这是**雅可比反演定理**。

::: proof
*第1步：一般点。*取点$p_1, \dots, p_g$，使得没有非零的$\omega \in \Omega(X)$在所有点处都为零。令$\Omega_k$为所有在$p_1, \dots, p_k$处为零的$\omega \in \Omega(X)$组成的空间，其中$\Omega_0 = \Omega(X)$。若$\Omega_k \neq 0$，在其中取一个非零形式，再取一点$p_{k+1}$，使该形式在这一点不为$0$。在某个坐标图中，$p_{k+1}$处的取值构成一个非零线性映射$\Omega_k \to \mathbb{C}$，因此$\dim \Omega_{k+1} = \dim \Omega_k - 1$。所以$\Omega_g = 0$。这些点两两不同，因为为$p_{k+1}$选的形式在之前的点处都为零。

*第2步：像中的开集。* 设$D_0 = p_1 + \dots + p_g$。在$D_0$附近，$\operatorname{Sym}^g X$的坐标为$(z_1, \dots, z_g)$，其中$z_i$是$p_i$处的坐标图。设$\omega_j = h_{ij}(z_i) \, dz_i$在$p_i$附近。由@eq:ajac-derivative，$A_g$的第$j$个分量对$z_i$的导数在$D_0$处为$h_{ij}(p_i)$。若向量$t$满足对所有$i$都有$\sum_j h_{ij}(p_i) \, t_j = 0$，则它给出一个微分$\sum_j t_j \omega_j \in \Omega_g = 0$，所以$t = 0$。因此该矩阵可逆，由@thm:inverse-function，$A_g$的像包含一个开集$W$，且$A_g(D_0) \in W$。

*第3步：所有点。* 设$x \in \operatorname{Jac} X$为$v \in \mathbb{C}^g$的类。对于一个大的整数$N$，点$A_g(D_0) + (v/N \bmod \Lambda)$属于$W$。因此，它对一个次数为$g$的有效除子$D_1$是$A_g(D_1)$的。除子$E = N (D_1 - D_0) + g \, p_0$的次数为$g$，且$A(E) = N \cdot (v/N \bmod \Lambda) = x$，因为$A(p_0) = 0$。由@thm:rroc-riemann-roch得$l(E) \geq g + 1 - g = 1$。一个非零的$f \in L(E)$给出次数为$g$的有效除子$D = E + \operatorname{div} f$。由@thm:ajac-abel、$A(\operatorname{div} f) = 0$可知，所以$A_g(D) = A(E) = x$。
:::

::: proposition prop:ajac-classes (除子类与雅可比簇) {lean="none: the proof uses the theorem of Abel and the Jacobi inversion theorem, which Mathlib does not have"}
设$X$为一个紧黎曼面。映射$A$诱导出群同构$\operatorname{Cl}^0(X) \cong \operatorname{Jac} X$。对$g \geq 1$及次数为$g$的有效除子$D$，经过$D$的$A_g$的纤维就是线性系统$|D|$。该纤维多于一个点，当且仅当某个非零的$\omega \in \Omega(X)$在$D$上恒为零，即$\operatorname{div} \omega \geq D$。
:::

::: proof
由@thm:ajac-abel可知，$A$在$\operatorname{Cl}^0(X)$上良定义且单射。对于$g = 0$，两个群均为平凡群。对于$g \geq 1$和$x \in \operatorname{Jac} X$，取$D$与$A_g(D) = x$。则$D - g \, p_0$的次数为$0$，其像为$x$。两个次数为$g$的有效分歧具有相同的$A_g$像，当且仅当它们线性等价。若$l(D) = 1$，则$|D| = \{D\}$。若$l(D) \geq 2$，则$|D|$有多个点，因为两个具有相同分歧的函数相差一个常数因子。由@thm:rroc-riemann-roch、$l(D) = 1 + l(K - D)$及$l(K - D)$可知，$\omega \in \Omega(X)$在$\operatorname{div} \omega \geq D$条件下的空间维数为$0$。
:::

映射$A_g$不必是单射。对于$g = 2$，有效典范除子构成线性系$|K|$，它是$\mathbb{P}^1$在$\operatorname{Sym}^2 X$中的一份副本，因为$l(K) = 2$。映射$A_2$把$|K|$的所有点都映到同一个点。在$y^2 = x^5 - 1$上，这份副本由配对$p + \sigma(p)$组成。

## 亏格 1

::: theorem thm:ajac-genus-one (亏格为 1 的曲面是环面。) {lean="none: the proof uses the theorem of Abel and the Jacobi inversion theorem, which Mathlib does not have"}
设$X$为一个亏格为$1$的紧黎曼面，具有非零的$\omega \in \Omega(X)$，其周期构成的格子为$\Lambda$。阿贝尔-雅可比映射$A \colon X \to \mathbb{C}/\Lambda$是双全纯的。
:::

::: proof
由@thm:ajac-embedding，$A$是全纯且单射的。它不是常值映射，所以由@prop:rsurf-onto可知它是满射。它的导数处处为$0$，所以其逆映射是全纯的。
:::

由@eq:ajac-change可知，所有$X$的正规基的个数$\tau$构成一个$\operatorname{SL}_2(\mathbb{Z})$的轨道。双全纯映射将正规基映为正规基，因此双全纯曲面具有相同的轨道。由于$X \cong \mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$，若两个曲面的亏格为$1$，则它们双全纯当且仅当它们有相同的轨道。该定理还为每一立方体给出一个晶格。

::: example ex:ajac-cubic (立方体的晶格)
设$a, b \in \mathbb{C}$使$4x^3 - ax - b$的根互不相同，设$X$是紧曲面$y^2 = 4x^3 - ax - b$，并取$\omega = dx/y$和$p_0 = \infty$。设$\Lambda$是$\omega$和$z$的周期格，$\mathbb{C}/\Lambda$是坐标。由@thm:ajac-genus-one，$x$和$y$是$\mathbb{C}/\Lambda$上$z$的函数，而$A^* dz = \omega$给出$x'(z) = y$。所以$x'^2 = 4x^3 - ax - b$。函数$x$在$z = 0$处有一个$2$阶极点。它是偶函数，因为$\sigma(x, y) = (x, -y)$具有性质$\sigma^* \omega = - \omega$且固定$\infty$。把$x = c z^{-2} + k + O(z^2)$（其中$c \neq 0$）代入方程。含$z^{-6}$的项给出$4c^2 = 4c^3$，所以$c = 1$。含$z^{-4}$的项给出$0 = 12 k$。所以$x - \wp$没有极点，在$z = 0$处的值为$0$。它就是$0$，并且由@thm:ell-differential-equation，有$x = \wp(z)$、$y = \wp'(z)$、$a = g_2(\Lambda)$和$b = g_3(\Lambda)$。该参数化的逆是椭圆积分$z = \int_\infty^{(x, y)} dx/y$，至多相差周期。
:::

::: check chk:ajac-inversion
1. 哪个$\operatorname{Sym}^3 \mathbb{C}$的因数具有坐标$s_1 = 3$、$s_2 = 3$、$s_3 = 1$？商映射$\mathbb{C}^3 \to \operatorname{Sym}^3 \mathbb{C}$在该点附近是否是单射的？
2. 在@thm:ajac-inversion的证明第3步中，为何不取$D = E$？
3. 在$y^2 = x^5 - 1$上，关于$p_0 = \infty$，找出所有次数为$2$的有效除子$D$，满足$A_2(D) = 0$。
:::
