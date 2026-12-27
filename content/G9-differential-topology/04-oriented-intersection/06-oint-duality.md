---
title: 作为积分来看交点
---

G4 用积分计算映射的度。每个交数也可以这样算。我们把一个子流形替换为一个集中在它附近的闭形式。

## 管上的形式

设$S$为$M$的紧致子流形，两者都没有边界，余维数为$k$，法丛$\nu$可定向。如同第2章，$M$位于某个$\mathbb{R}^K$中，并且$\nu_z$是$T_zS$在$T_zM$中的正交补。对于曲面中的曲线$S$，我们沿每个法方向$v$取形式$\rho(v) \, dv$，其中$\rho \geq 0$是截断函数，积分为$1$。@fig:oint-thom-form画出了它。当$k = 1$时这个形式是闭的，因为$v$是整个管上的函数。如果$k \geq 2$时，法空间可以扭曲，就不存在整体坐标$v^1, \dots, v^k$。这时构造还需要一个新想法。

::: figure fig:oint-thom-form {fig=g9-oint-thom-form width=0.95}
(a) 曲面中闭曲线$S$的管，画出了一些纤维。该形式在$S$附近很大，在管的边缘附近为$0$。(b) 沿一条半径小于$c$的纤维$D_z$，该形式在纤维上是$\rho(v) \, dv$，$\rho$下方的面积为$1$。
:::

::: lemma lem:oint-thom-form (Thom 形式) {lean="none: Mathlib has no differential forms on manifolds and no tubular neighbourhoods"}
设$S$和$\nu$如前，满足$k \geq 1$，并设$c > 0$。在$\nu$的全空间上存在一个闭的$k$-形式$\tau$，它在所有满足$|v| \geq c$的$v \in \nu$处为$0$，且
$$ \int_{\nu_z} \tau = 1 \qquad \text{for each } z \in S . $$ {#eq:oint-thom-fibre}
:::

::: proof
*构造。* 设$\nu_z'$是$\nu_z$在$\mathbb{R}^K$中的正交补，设$l = K - k$，并按$\nu_z \oplus \nu'_z = \mathbb{R}^K$对其定向。设$\Omega = \rho \, dy^1 \wedge \dots \wedge dy^K$是$\mathbb{R}^K$上的形式，其积分为$1$，且对$|y| \geq c$有$\rho(y) = 0$。设$P$是所有满足$z \in S$、$v \in \nu_z$和$w \in \nu'_z$的$(z, v, w)$构成的流形，设$\alpha$是$\Omega$沿$(z, v, w) \mapsto v + w$的拉回。它是闭的。在$(z, v) \in \nu$处，对$X_1, \dots, X_k \in T_{(z, v)}\nu$，令
$$ \tau(X_1, \dots, X_k) = \int_{w \in \nu'_z} \alpha(\tilde{X}_1, \dots, \tilde{X}_k, \cdot) , $$ {#eq:oint-fibre-integral}
其中$\tilde{X}_i$是$P$在$(z, v, w)$处的切向量，它投影到$X_i$。换一个$\tilde{X}_i$会使它改变一个与$\nu'_z$相切的向量。这不影响结果：这时$\alpha$作用在$l$个张成$\nu_z'$的向量上，还作用在$\nu'_z$中的一个向量上。

*它是闭的。* 在$S$的一个小开集上选取$\nu'$的一组标架。因此$P$在局部上是$Q \times \mathbb{R}^l$，其中$Q \subseteq \nu$是开集，并具有纤维坐标$w^1, \dots, w^l$。我们有$\alpha = \beta_w \wedge dw^1 \wedge \dots \wedge dw^l + \gamma$，其中$\beta_w$是$Q$上一个依赖于$w$的$k$-形式，而$\gamma$的每一项都少于$l$个因子$dw^i$。于是$\tau = \int \beta_w \, dw$。在$d\alpha = 0$中考察含有全部$l$个因子$dw^i$的项。它们是$d_Q \beta_w \wedge dw^1 \wedge \dots \wedge dw^l$以及在$d\gamma$中的项，这些项的系数是$w$中紧支集函数的导数$\partial/\partial w^i$。这些导数在$\mathbb{R}^l$上的积分为$0$。所以$d\tau = \int d_Q \beta_w \, dw = 0$。

*其他性质。* 我们有$|v + w|^2 = |v|^2 + |w|^2$，所以若$|v| \geq c$，则$\alpha = 0$。由菲比尼定理和顺序$\nu_z \oplus \nu'_z$，$\tau$在$\nu_z$上的积分等于$\Omega$在$\mathbb{R}^K$上的积分，即$1$。
:::

这样的形式是$\nu$的一个** Thom 形式**。由@lem:trnv-compact-tube可知，对小的$c$，存在一个微分同胚$e$，把长度小于$c$的向量映到$M$中$S$周围的管状邻域上。选取$\tau$，使得在$c' < c$时，在$|v| \geq c'$上有$\tau = 0$。则
$$ \eta_S = (e^{-1})^* \tau \text{ on the tube}, \qquad \eta_S = 0 \text{ outside} $$ {#eq:oint-dual-form}
是$M$上的光滑闭$k$-形式。它是**子流形的对偶形式**，此处为$S$的对偶形式。若$k = 0$，则$S$既开又闭，而$\eta_S$是这样一个函数：在$S$上取$\pm 1$，在其余处取$0$，并带有$\nu$的定向符号。

::: proposition prop:oint-dual-form (子流形的对偶形式) {lean="none: Mathlib has no integration of differential forms on manifolds"}
设$M$是定向流形，$S \subseteq M$是$s$维的紧致定向子流形，两者均无边界。令$\nu$具有定向$\nu \oplus TS = TM$。那么对$M$上的每个闭$s$-形式$\omega$
$$ \int_S \omega = \int_M \eta_S \wedge \omega . $$ {#eq:oint-dual-rule}
如果$M$是紧致且连通的，此规则决定了$\eta_S$在$H^k(M)$中的类别。
:::

::: proof
设$k \geq 1$。情形$k = 0$显然成立。将$\nu$的总空间以纤维为先进行定向。由于$de$在零截面处对$\nu_z \oplus T_zS$是恒等映射，$e$在那里保持定向，并由连续性在每个纤维圆盘上保持定向。所以右边为$\int_\nu \tau \wedge e^*\omega$。设$\pi \colon \nu \to S$为投影。映射$v \mapsto rv$（对$r \in [0, 1]$）构成从$\pi$后接零截面到恒等映射的同伦。因此由@thm:drc-homotopy-invariance的证明，对长度小于$c$的向量上的形式$\beta$，有$e^*\omega - \pi^*(\omega|_S) = d\beta$。现在$\tau \wedge d\beta = (-1)^k d(\tau \wedge \beta)$，且$\tau \wedge \beta$具有紧支集。所以由@thm:stk-stokes，$\tau \wedge d\beta$的积分是$0$。在以纤维为先的局部乘积中，$\tau$中只有带有全部$k$个纤维方向的项对$\tau \wedge \pi^*(\omega|_S)$有贡献。由菲比尼定理和@eq:oint-thom-fibre
$$ \int_\nu \tau \wedge \pi^*(\omega|_S) = \int_S \Bigl( \int_{\nu_z} \tau \Bigr) \omega = \int_S \omega . $$
最后一个结论成立是因为配对@eq:drc-poincare-pairing是非退化的。
:::

*其他书籍。* Bott 和 Tu [@bott1982，第5节和第6节] 使用$\int_S \omega = \int_M \omega \wedge \eta'$，并将纤维放在最后。由于$\omega$和$\eta_S$的次数分别为$s$和$k$，这得到$\eta' = (-1)^{ks} \eta_S$。

::: example ex:oint-torus-forms (环面)
在$T^2$上，设$S_{(a, b)}$为闭曲线，其同调类为$(a, b)$，且$\gcd(a, b) = 1$。则$\int_S dx = a$且$\int_S dy = b$。形式$b \, dx - a \, dy$满足规则@eq:oint-dual-rule：
$$ \int_{T^2} (b \, dx - a \, dy) \wedge dx = a , \qquad \int_{T^2} (b \, dx - a \, dy) \wedge dy = b . $$
所以它属于$\eta_S$的类，尽管它并不在$S$附近。对于两个类
$$ \int_{T^2} (b \, dx - a \, dy) \wedge (d \, dx - c \, dy) = ad - bc . $$
这是交点数@eq:oint-torus。下一个定理说明这并非偶然。
:::

## 交点数作为积分

::: theorem thm:oint-intersection-form (交点数作为积分) {lean="none: Mathlib has no integration of differential forms on manifolds"}
设$M$是定向流形，$T \subseteq M$是余维为$k \geq 1$的紧致定向子流形，两者均无边界。

1. 若$X$是无边界的、维数为$k$的紧致定向流形，且$f \colon X \to M$是光滑的，则$I(f, T) = \int_X f^* \eta_T$。
2. 如果$S \subseteq M$是维数为$k$、无边界的紧致定向子流形，则
$$ S \cdot T = \int_S \eta_T = \int_M \eta_S \wedge \eta_T . $$ {#eq:oint-intersection-form}
:::

::: proof
第2部分由第1部分应用于$S$的包含映射，以及由@prop:oint-dual-form应用于$\omega = \eta_T$推出。在第1部分中，两边只依赖于$f$的同伦类：右边由@thm:drc-homotopy-invariance和斯托克斯定理决定。所以设$f \pitchfork T$和$f^{-1}(T) = \{x_1, \dots, x_m\}$。

*可以取细管。* 对$r \in (0, 1]$，令$\tau_r$为$\tau$在$v \mapsto v/r$下的拉回。它是 Thom 形式，对$|v| \geq rc'$取值为$0$。映射$v \mapsto tv$（对$1 \leq t \leq 1/r$）构成同伦，它们对$\tau$的拉回对$|v| \geq c'$取值为$0$。所以$\tau_r - \tau = d\beta$，其中$\beta$对$|v| \geq c'$也取值为$0$。因此$\eta_T$的类以及$f^*\eta_T$的积分都不依赖于$r$。

*在一点附近。* 设$z = f(x_i)$。在$T$中$z$的一个微分同胚于球的开邻域$O$上，选取$\nu$的一个正定向标准正交标架。于是在$x_i$附近，映射$e^{-1} \circ f$是一对$(b, a)$，满足$b(x) \in O$和$a(x) \in \mathbb{R}^k$。由于$f \pitchfork T$，$a$在$x_i$处的导数可逆，且由原像定向的定义，其行列式的符号为$\operatorname{sign}(x_i)$。所以$a$是从$x_i$的小邻域$B_i$到$\mathbf{0}$周围球面的微分同胚。集合$B_i$互不相交。对小的$r$，半径$rc'$的球对每个$i$都落在$a(B_i)$中，而$f$把紧集$X \setminus \bigcup_i B_i$映到半径$rc'$的管外。所以$\int_X f^*\eta_T$是这些$B_i$上积分之和。

*值。* 将$O$收缩到$z$，保持$a$不变。这是在$B_i$上从$(b, a)$到$(z, a)$的同伦。在整个同伦过程中，$\tau_r$的拉回对$|a(x)| \geq rc'$取值为$0$，所以由斯托克斯定理，积分不变。最后它等于$a^*(\tau_r|_{\nu_z})$的积分。由@eq:oint-thom-fibre且由于$a$是微分同胚，它等于$\operatorname{sign}(x_i)$。
:::

所以形式的外积是交集的代数，它对应上同调中的杯积（@thm:drc-de-rham）。若$M$紧致，则$S \cdot T$只依赖于$\eta_S$和$\eta_T$的类。

## 向量丛的欧拉数

设$\pi \colon E \to S$是秩为$k$的定向向量丛，底空间$S$是维数为$k$的紧定向无边流形。零截面是维数为$2k$的流形$E$中$S$的一个副本。

::: definition def:oint-euler-number (欧拉数) {lean="none: Mathlib has no intersection numbers of submanifolds"}
将总空间$E$先沿纤维方向，再沿底空间方向进行定向。向量丛的**欧拉数**，此处为$E$，是零截面的自交数。
$$ e(E) = S \cdot S \quad \text{in } E . $$ {#eq:oint-euler-number}
:::

截面$\sigma$通过$t\sigma$同伦于零截面。所以$e(E) = I(\sigma, S)$。设$\sigma$只有非退化零点，并设$A$是$\sigma$在零点$p$处以正标架表示的导数，视为映射$T_pS \to E_p$。$p$的符号是
$$ \det \begin{pmatrix} A & 0 \\ I & I \end{pmatrix} = \det A , \qquad \text{so} \qquad e(E) = \sum_{\sigma(p) = 0} \operatorname{sign} \det A_p . $$ {#eq:oint-euler-zeros}
满足$e(E) \neq 0$的丛没有无零点截面。若$E$的定向以底空间为先，则该数乘以因子$(-1)^{k^2}$。这没有影响，因为对奇数的$k$，由@prop:oint-symmetry第4部分，该数为$0$。纤维或$S$的新定向会改变$e(E)$的符号。对切丛$E = TS$，两者一起改变，所以$e(TS)$与定向无关。由@eq:oint-euler-zeros，它是$S$上一个场的不动点指数之和。若$S$是$2k$维定向流形的子流形，则管状邻域给出$S \cdot S = e(\nu_S)$。

::: example ex:oint-clutching (球面上的束)
设$E_{R_m}$是$S^2$上@def:vbd-clutching的丛，其粘合函数为$R_m(\theta)$，即旋转$m\theta$。其转移矩阵的行列式为正，所以这两个平凡化保持定向。令$S^2$的定向为球体边界的定向。坐标图$\varphi_S$是从南极点投影，它保持定向，而$\varphi_N$反转定向。

在圆盘$|\varphi_N| \leq 1$（即球面的下半部分）上取常截面$\mathbf{e}_1$。在赤道上，另一个平凡化把这个截面表示为$R_m(\theta)\mathbf{e}_1$，即复数的$e^{im\theta}$。两个坐标图在那里具有相同的角$\theta$。令$v = \varphi_S(p)$视为复数。对$m \geq 0$，函数为$v^m$；对$m < 0$，函数为$\bar{v}^{|m|}$，把截面延拓到圆盘$|v| \leq 1$上。对$m = 0$不存在零点，值为$0$。对$m \neq 0$，唯一的零点是北极点，它在小圆上的度为$m$。若把它分解为退化零点，则@lem:oint-direction给出
$$ e(E_{R_m}) = m . $$ {#eq:oint-clutching}
*切丛。* 由@eq:vbd-ts2-clutching，其坐标标架通过行列式为$-1$的矩阵粘合，因为$\varphi_N$反转定向。反射$\varphi_N$的第二个标架向量。这使第二列乘以$-1$，所得矩阵为$-R_2(\theta)$，即旋转$2\theta + \pi$。它的绕数为$2$，所以$e(TS^2) = 2$。这是高度场的不动点指数之和。
:::

在$\mathbb{C}P^2$中，直线$L$有$L \cdot L = 1$，所以其法丛的欧拉数为$1$。它与丛$E_{R_1}$同构：$L$的管状邻域不是乘积，尽管$L$是一个球面。

::: check chk:oint-duality
1. 设$S$是$n$维定向流形$M$中的一点。@eq:oint-dual-rule对$\eta_S$说明了什么？
2. 设$S = S^1 \times \{q\}$在$S^1 \times S^2$中，并设$T = \{p\} \times S^2$。给出$\eta_S$和$\eta_T$类中的闭形式，并计算$S \cdot T$，差一个符号不论。
3. 哪些向量丛$E_{R_m}$具有无零点的截面？
:::
