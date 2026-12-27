---
title: 雅可比式
---

本节说明周期向量构成一个格，并把曲面映射到$\mathbb{C}^g$关于这个格的商空间。

## 周期格

设$X$是亏格为$g$的紧黎曼面，$\omega_1, \dots, \omega_g$是$\Omega(X)$的一组基。对同调类$c \in H_1(X, \mathbb{Z})$，令$\Pi(c) = \big( \int_c \omega_1, \dots, \int_c \omega_g \big) \in \mathbb{C}^g$。集合$\Lambda = \{ \Pi(c) : c \in H_1(X, \mathbb{Z}) \}$是$\mathbb{C}^g$的子群。$\mathbb{C}^g$中的一个*格*是一个子群$\mathbb{Z} v_1 + \dots + \mathbb{Z} v_{2g}$，其中$v_1, \dots, v_{2g}$在$\mathbb{R}$上线性无关。

::: theorem thm:ajac-lattice (周期格) {lean="none: the proof uses the period matrix and the bilinear relations of Riemann, which Mathlib does not have"}
集合$\Lambda$是$\mathbb{C}^g$中的格，且$\Pi \colon H_1(X, \mathbb{Z}) \to \Lambda$是同构。若$\omega_1, \dots, \omega_g$是周期矩阵$Z$对应的正规基，则$\Lambda = \mathbb{Z}^g + Z \mathbb{Z}^g$。
:::

::: proof
设$c_1, \dots, c_{2g}$为$H_1(X, \mathbb{Z})$的一个基。向量$\Pi(c_i)$生成$\Lambda$。假设$\sum_i r_i \Pi(c_i) = 0$与$r_i \in \mathbb{R}$。则对所有$\omega \in \Omega(X)$有$\sum_i r_i \int_{c_i} \omega = 0$。$r_i$是实数，因此$\bar\omega$也是实数，进而每个和$\alpha + \bar\beta$与$\alpha, \beta \in \Omega(X)$也成立。由@thm:hodg-dimension的第3部分可知，存在这样的和，使得对所有$i$有$\int_{c_i} (\alpha + \bar\beta) = r_i$。所以$\sum_i r_i^2 = 0$，且所有$r_i$都是$0$。

在归一化基下，$\Pi(a_k) = (\delta_{k1}, \dots, \delta_{kg})$是单位向量，$\Pi(b_k) = (Z_{k1}, \dots, Z_{kg})$是$Z$的第$k$行。由@prop:ajac-symmetric，它也是第$k$列。
:::

## 雅可比行列式与映射到它的映射

::: definition def:ajac-jacobian (雅可比式) {lean="none: the definition uses the lattice of the periods of holomorphic differentials, which Mathlib does not have"}
紧黎曼面$X$的**雅可比簇**是商群$\operatorname{Jac} X = \mathbb{C}^g / \Lambda$。它也称为$X$的雅可比簇。
:::

作为实李群，$\operatorname{Jac} X \cong \mathbb{R}^{2g}/\mathbb{Z}^{2g}$是紧致且连通的。$\mathbb{C}^g$中的小球到$\operatorname{Jac} X$的单射是其上的坐标图，坐标图的变换是加上$\Lambda$中的元素。因此，$\operatorname{Jac} X$是$g$维复流形，群运算是全纯的。商映射$\mathbb{C}^g \to \operatorname{Jac} X$是覆叠映射。$\Omega(X)$的另一组基通过一个可逆线性映射改变$\mathbb{C}^g$，该映射把旧格映到新格，所以两组基对应的雅可比簇作为复李群同构。当$g = 0$时，雅可比簇是一个点。

::: definition def:ajac-abel-jacobi (阿贝尔-雅可比映射) {lean="none: the definition integrates holomorphic differentials along paths on the surface, and Mathlib has no differential forms on a manifold"}
设$p_0 \in X$。黎曼面$X$以$p_0$为基点的**阿贝尔-雅可比映射**是
$$ A \colon X \to \operatorname{Jac} X , \qquad A(p) = \Big( \int_{p_0}^p \omega_1 , \dots , \int_{p_0}^p \omega_g \Big) \bmod \Lambda , $$ {#eq:ajac-abel-jacobi}
其中所有$g$的积分都使用相同的路径。对于在$X$上的除子$D = \sum_p n_p \, p$，定义$A(D) = \sum_p n_p A(p)$。
:::

值$A(p)$与路径无关，因为从$p_0$到$p$的两条路径之差是一条闭路，其向量在$\Lambda$中。映射$D \mapsto A(D)$是同态$\operatorname{Div}(X) \to \operatorname{Jac} X$。若把$p_0$换成$p_1$，则$A(p)$改变常数$-A(p_1)$，$A(D)$改变$- \deg(D) \, A(p_1)$。所以对次数为$0$的除子，映射$A$与基点无关。

若$D$的次数为$0$，我们可以写出$D = \sum_k (p_k - q_k)$，其点可能重复，并选择从$q_k$到$p_k$的路径$\gamma_k$。然后
$$ A(D) = \sum_k \Pi(\gamma_k) \bmod \Lambda , \qquad \Pi(\gamma) = \Big( \int_\gamma \omega_1, \dots, \int_\gamma \omega_g \Big) . $$ {#eq:ajac-chain}

在以$p$为中心的圆盘上取坐标图$z$，设$\omega_j = h_j(z) \, dz$，并设$H_j$是$h_j$的一个原函数。在那里，$A$是映射$z \mapsto (H_1(z), \dots, H_g(z))$加上一个常数，再模$\Lambda$。因此$A$是全纯的，它在$p$处的导数是向量
$$ \big( h_1(p), \dots, h_g(p) \big) . $$ {#eq:ajac-derivative}
若$g \geq 1$，则存在某个全纯微分，它在$p$处不$0$（@prop:rroc-canonical），所以该向量不$0$。从黎曼面到复流形的全纯映射，若其导数处处不$0$，就称为*浸入*。因此，对$g \geq 1$，阿贝尔-雅可比映射是浸入。

::: proposition prop:ajac-torus-period (环面) {lean="none: the statement uses a canonical homology basis and the Abel-Jacobi map, which Mathlib does not have"}
设$\operatorname{Im} \tau > 0$，设$X = \mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$，并设$a$和$b$分别是路径$t \mapsto [t]$的类和路径$t \mapsto [t\tau]$的类，其中$0 \leq t \leq 1$。则$a, b$是标准同调基，$dz$是$\Omega(X)$的归一化基，且$Z = (\tau)$。$X$的雅可比簇是$X$，且$A(p) = p - p_0$。
:::

::: proof
写出$z = s + t \tau$，其中$s, t \in \mathbb{R}$。形式$ds$和$dt$在$X$上是闭形式，并且$\int_X ds \wedge dt = 1$，因为$\operatorname{Im} \tau > 0$。对$\eta_a = - dt$和$\eta_b = ds$，有$\int_X \eta_a \wedge ds = 1 = \int_a ds$和$\int_X \eta_a \wedge dt = 0 = \int_a dt$；类似地，对$\theta = ds, dt$，有$\int_X \eta_b \wedge \theta = \int_b \theta$。每个闭形式都是$ds$、$dt$和一个恰当形式的组合，所以这些是@eq:ajac-dual-form中的形式。因此$a \cdot b = \int_a \eta_b = \int_a ds = 1$。由@prop:ajac-intersection的第2部分可知，$a, b$是一组基，而且是标准基。现在有$\int_a dz = 1$和$\int_b dz = \tau$。周期格是$\mathbb{Z} + \tau\mathbb{Z}$，最后一条就是@eq:ajac-torus-map。
:::

@fig:ajac-lattice显示亏格为$1$时的格，$\mathbb{C}^2$中显示两个环面乘积的格。这里不讨论$\mathbb{C}^g$中哪些格是曲面的周期格。

::: figure fig:ajac-lattice {fig=g6-ajac-lattice width=0.95}
周期晶格。（a）环面在$\mathbb{C}$中的晶格$\mathbb{Z} + \tau\mathbb{Z}$。（b）对于对角矩阵$Z$，其元素为$\tau_1, \tau_2$，$\mathbb{C}^2$中晶格$\mathbb{Z}^2 + Z\mathbb{Z}^2$的一个点是一对点（圈出），其中一点来自$\mathbb{Z} + \tau_1\mathbb{Z}$，另一点来自$\mathbb{Z} + \tau_2\mathbb{Z}$。
:::

::: example ex:ajac-two-torsion (2 阶点)
设$X$为曲面$y^2 = x^5 - 1$，基点为$p_0 = \infty$，并设$\sigma(x, y) = (x, -y)$。由于$\sigma^* \omega_j = - \omega_j$且$\sigma(\infty) = \infty$，我们有$A(\sigma(p)) = - A(p)$。分歧点$w_k = (\zeta^k, 0)$被$\sigma$固定，因此$2 A(w_k) = 0$在$\operatorname{Jac} X$中。由@ex:ajac-half-periods知，$A(w_1) - A(w_0)$是格中半个向量$\Pi(\pm c_1)$的类。由于$c_1$是$H_1(X, \mathbb{Z})$的一组基中的元素，其一半不在$\Lambda$中，故$A(w_1) \neq A(w_0)$。
:::

::: check chk:ajac-jacobian
1. 定理@thm:ajac-lattice的证明中，哪里用到了系数$r_i$是实数这一条件？
2. 设$X$的亏格为$g \geq 1$。有多少个点$x \in \operatorname{Jac} X$满足$2x = 0$？
3. 设$D = p + q$在亏格为$1$的曲面上。若基点从$p_0$变到$p_1$，$A(D)$如何变化？
:::
