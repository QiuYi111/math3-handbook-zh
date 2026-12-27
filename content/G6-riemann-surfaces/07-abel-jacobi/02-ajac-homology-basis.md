---
title: 典范同调基
---

群$H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$并未说明哪些闭路相交。G5的上积携带了这一信息。本节把它转移到闭路上，选出一个交叉表最简单的基，并在每个曲面$y^2 = h(x)$上找到这样的基。

## 交点数

设$X$为具有复结构定向的亏格为$g$的紧黎曼面，$[X] \in H_2(X, \mathbb{Z})$为其基本类（@def:pdual-fundamental-class）。对于$X$上的闭实$1$-形式$\theta$和$\eta$，
$$ \int_X \theta \wedge \eta = \langle [\theta] \smile [\eta] , [X] \rangle . $$ {#eq:ajac-wedge-cup}
这是一个标准事实：光滑三角剖分$X$中所有正定向三角形的和表示$[X]$。因此，一个$2$-形式的上同调类与$[X]$的配对就是它在$X$上的积分；德·拉姆定理（@thm:drc-de-rham）把楔积转化为杯积。

由庞加莱对偶（@thm:pdual-closed），每个类$c \in H_1(X, \mathbb{Z})$都恰好是某个$\xi_c \in H^1(X; \mathbb{Z})$的$\xi_c \frown [X]$。我们用@def:pdual-intersection-form的交形式来定义两个类$a, b \in H_1(X, \mathbb{Z})$的*交数*，
$$ a \cdot b = \langle \xi_a \smile \xi_b , [X] \rangle \in \mathbb{Z} . $$ {#eq:ajac-intersection-number}
设$\eta_c$是$H^1(X; \mathbb{R})$中$\xi_c$类的闭实形式。对每个闭形式$\theta$，规则$\langle \theta, \xi_c \frown [X] \rangle = \langle \xi_c \smile \theta, [X] \rangle$（@prop:pdual-cap-cup）和@eq:ajac-wedge-cup给出
$$ \int_c \theta = \int_X \eta_c \wedge \theta , \qquad \text{so} \qquad a \cdot b = \int_X \eta_a \wedge \eta_b = \int_a \eta_b . $$ {#eq:ajac-dual-form}
由@prop:drc-poincare-duality，第一个公式把$\eta_c$确定到相差一个恰当形式。由线性性，它对复闭$\theta$也成立。

::: proposition prop:ajac-intersection (交数) {lean="none: Mathlib has singular homology but no intersection pairing on the first homology of a surface"}
设$X$为一个亏格为$g \geq 1$的紧黎曼面。

1. 数$a \cdot b$关于$a, b \in H_1(X, \mathbb{Z})$是双线性的，且$b \cdot a = - a \cdot b$。
2. 如果$2g$个类$c_1, \dots, c_{2g}$满足$\det(c_i \cdot c_j) = \pm 1$，它们就构成$H_1(X, \mathbb{Z})$的一个基。
3. 设$\varphi \colon X \to M_g$是到词语$a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$所表示曲面的同胚，设$a_i, b_i \in H_1(X, \mathbb{Z})$是$\varphi$映到闭路$a_i, b_i$的那些类。如果$\varphi_*[X] = [M_g]$，则
$$ a_i \cdot b_j = \delta_{ij} , \qquad a_i \cdot a_j = b_i \cdot b_j = 0 \qquad (1 \leq i, j \leq g) . $$ {#eq:ajac-canonical-table}
如果$\varphi_*[X] = - [M_g]$，那么把每个$i$的$a_i$和$b_i$交换后，同样成立。
:::

::: proof
1. 映射$c \mapsto \xi_c$是线性的，且$\int_X \eta_a \wedge \eta_b = - \int_X \eta_b \wedge \eta_a$。

2. 群$H^1(X; \mathbb{Z}) \cong \operatorname{Hom}(H_1(X, \mathbb{Z}), \mathbb{Z})$没有挠元。由@thm:pdual-pairing，交数$a \cdot b$在$H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$的一个基下的矩阵$J$的行列式为$\pm 1$。把$c_i$在这个基下的坐标写成整数矩阵$C$的列。于是$\det(C^{\mathsf T} J C) = \pm 1$，所以$(\det C)^2 = 1$，并且$C$在$\mathbb{Z}$上可逆。

3. 设$\alpha_i, \beta_i \in H^1(X; \mathbb{Z})$与类$a_i, b_i$对偶。先假设$\varphi_*[X] = [M_g]$。由@prop:cup-surfaces和$\langle \alpha_i \smile \beta_j, [X] \rangle = \delta_{ij} = - \langle \beta_j \smile \alpha_i, [X] \rangle$，两个$\alpha$之间或两个$\beta$之间的乘积为$0$。于是$\langle - \beta_i \smile \alpha_j , [X] \rangle = \delta_{ij}$和$\langle - \beta_i \smile \beta_j, [X] \rangle = 0$。这说明$\alpha_j$和$\beta_j$在$- \beta_i \frown [X]$上的值分别为$\delta_{ij}$和$0$，所以该类是$a_i$，并且$\xi_{a_i} = - \beta_i$。同样有$\xi_{b_i} = \alpha_i$。又有$a_i \cdot b_j = \langle - \beta_i \smile \alpha_j , [X] \rangle = \delta_{ij}$，其余乘积为$0$。如果$\varphi_*[X] = - [M_g]$，所有数都变号，于是$b_i \cdot a_j = \delta_{ij}$，交换便得到该表。
:::

::: definition def:ajac-canonical-basis (典范同调基) {lean="none: the definition uses the intersection pairing and the genus of a surface, which Mathlib does not have"}
亏格为$g$的紧黎曼面$X$的一个**典范同调基**，是$H_1(X, \mathbb{Z})$的一个满足交数公式@eq:ajac-canonical-table的基$a_1, b_1, \dots, a_g, b_g$。
:::

这样的基对每个$X$都存在。对于$g \geq 1$，这就是第3部分，因为由@def:rsurf-genus可知$X$同胚于$M_g$。对于$g = 0$，基为空。它不唯一。对于$g = 1$，类$a' = p a + q b$和$b' = r a + s b$满足$a' \cdot b' = ps - qr$，所以它们构成典范基当且仅当$ps - qr = 1$。@fig:ajac-polygon画出这个多边形，@fig:ajac-cycles画出亏格为$2$的曲面上的四条曲线。

::: figure fig:ajac-polygon {fig=g6-ajac-polygon width=0.5}
标有词$a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$的八边形，从最左下方的顶点起逆时针读取。同色的边按箭头方向粘合，所有角合并成一点。经过该点的四条闭路构成亏格为$2$的曲面的一个典范基，定向取平面上的一致定向。
:::

::: figure fig:ajac-cycles {fig=g6-ajac-cycles width=0.85}
空间中亏格为$2$的曲面上的典范基曲线。曲线$a_i$（实线）绕过近侧的第$i$个孔，$b_i$（虚线）穿过该孔。曲线$b_i$的点线部分在远侧，因此$a_i$和$b_i$交于一点，而不同环柄上的曲线互不相交。
:::

## 曲线的交叉

交数计算交叉次数。我们只需要最简单的情形。设$\psi \colon \{ 1/R < |w| < R \} \to N$是圆环到开集$N \subset X$的保向微分同胚，设$c$是闭路$\psi(e^{i \varphi})$，其中$0 \leq \varphi \leq 2 \pi$。$N$中$|w| < 1$的部分在$c$的左侧，$|w| > 1$的部分在右侧。

::: lemma lem:ajac-crossing (一个交叉点) {lean="none: Mathlib has singular homology but no intersection pairing on the first homology of a surface"}
设$c'$是$X$上的闭路。如果$c'$不与$c$相交，则$c' \cdot c = 0$。如果$c'$与$c$恰好相交一次，并从$c$的左侧穿到右侧，则$c' \cdot c = 1$。
:::

::: proof
设$\rho$是$N$上的光滑函数，只依赖于$|w|$，在$|w| \leq 1 - \varepsilon$上$\rho = 1$，在$|w| \geq 1 + \varepsilon$上$\rho = 0$。形式$- d\rho$通过$0$延拓后，成为$X$上的闭形式$\eta$。对于闭形式$\theta$，在$|w| = 1 - \varepsilon$与$|w| = 1 + \varepsilon$之间的圆环上应用斯托克斯定理，得到
$$ \int_X \eta \wedge \theta = - \int_N d(\rho \theta) = \int_{|w| = 1 - \varepsilon} \theta = \int_c \theta . $$
圆环边界上的内圆带有一个负号，两个负号相消。最后一步是在圆环$1 - \varepsilon \leq |w| \leq 1$上应用斯托克斯定理@eq:sdf-stokes，其中$d\theta = 0$。因此$\eta$是@eq:ajac-dual-form的一个形式$\eta_c$，且$c' \cdot c = \int_{c'} \eta$。如果$c'$不与$c$相交，就取$\varepsilon$足够小，使得$c'$不与圆环相交。积分是$0$。在另一种情形中，$c'$周围的一小段仍留在$N$内，而$c'$的其余部分与$c$有正距离。当$\varepsilon$足够小时，只有这一小段与圆环相交。在它上面，$\rho$从$1$走到$0$，因此$\int_{c'} \eta = -(0 - 1) = 1$。
:::

在环面$\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$上，设$a$为路径$t \mapsto [t]$，$b$为路径$t \mapsto [it]$。路径$a$从$b$的左侧走到右侧，因此$a \cdot b = 1$。一般地，若$a$和$b$在该处的方向按此顺序构成正标架，则$a \cdot b = 1$对一个交叉点成立。

## $y^2 = h(x)$上的一个基

设$h$为一个首一多项式，具有互异的根，次数为$N = 2g + 1$或$N = 2g + 2$，其中$g \geq 1$。设$X$为亏格为$g$的紧致曲面$y^2 = h(x)$。将根编号为$e_1, \dots, e_N$，使得线段$[e_k, e_{k+1}]$满足$1 \leq k \leq 2g$，且不含其他根，仅在端点处相交。这是可行的：按实部排序，实部相等时按虚部排序。

放入 $m_k = \frac{1}{2}(e_k + e_{k+1})$、$r_k = \frac{1}{2}(e_{k+1} - e_k)$ 和 $h(x) = (x - e_k)(x - e_{k+1}) \, q_k(x)$。多项式 $q_k$ 在线段上无零点，因此在线段上具有连续的平方根 $s_k$，符号上唯一确定。考虑闭合路径
$$ c_k \colon \quad x = m_k + r_k \cos \varphi , \qquad y = i \, r_k \sin \varphi \; s_k(x) , \qquad 0 \leq \varphi \leq 2 \pi . $$ {#eq:ajac-circle}
它位于$X$，因为$(x - e_k)(x - e_{k+1}) = r_k^2 (\cos^2 \varphi - 1)$。它经过从$e_{k+1}$到$e_k$的线段，一次在一张面上，另一次在另一张面上。

::: proposition prop:ajac-hyperelliptic-basis (一个在$y^2 = h(x)$) 中的典范基底 {lean="none: 该陈述使用了典范同调基底以及 y² = h(x 的坐标图), which Mathlib does not have"}
根的符号$s_1, \dots, s_{2g}$可被选取使得$c_k \cdot c_{k+1} = 1$对$1 \leq k < 2g$成立。则具有$1 \leq j \leq g$的类$a_j = c_1 + c_3 + \dots + c_{2j - 1}$和$b_j = c_{2j}$构成$X$的一个标准同调基。
:::

::: proof
*曲线。* 当$R > 1$接近$1$时，公式$x = m_k + \frac{1}{2} r_k (w + w^{-1})$和$y = \frac{1}{2} r_k (w - w^{-1}) \, s_k(x)$定义一个从$1/R < |w| < R$到$X$的全纯映射，因为$x$的像是围绕线段的一条细长椭圆。该映射是单射的：$w$和$w^{-1}$的$x$相同，而$y$的值相反。因此它双全纯地映到一个开集上，且$c_k$是$w = e^{i \varphi}$的像。用$- s_k$代替$s_k$可得到角$- \varphi$的点，因此$c_k$反向而行，其类改变符号。

*交叉点。* 若$|j - k| \geq 2$，则这些线段互不相交，且$c_j \cdot c_k = 0$。曲线$c_k$和$c_{k+1}$只在点$(e_{k+1}, 0)$相交，其中$y$是坐标图。在那里，$c_k$以$\varphi = 0$为参数，满足$dy/d\varphi = u$，而$c_{k+1}$以$\varphi = \pi$为参数，满足$dy/d\varphi = v$，其中
$$ u = i \, r_k \, s_k(e_{k+1}) , \qquad v = - i \, r_{k+1} \, s_{k+1}(e_{k+1}) . $$ {#eq:ajac-directions}
在该点附近$x - e_{k+1} = y^2/h'(e_{k+1}) + \cdots$。如果$u/v$为实数，则$u^2/v^2 > 0$，并且两条线段会从$e_{k+1}$出发，沿同一方向延伸。这是不可能的。所以两条曲线相交，且$c_k \cdot c_{k+1} = \pm 1$由@lem:ajac-crossing决定。当且仅当$\operatorname{Im}(\bar u v) > 0$时，符号为$+$。自由选取$s_1$，然后依次选取$s_2, \dots, s_{2g}$的符号。

*表格。* 类$b_i$与$b_j$满足$b_i \cdot b_j = 0$，$a_i$与$a_j$也如此，因为所有下标具有相同的奇偶性。在$a_j \cdot b_i$中，只有项$c_{2i - 1} \cdot c_{2i} = 1$和$c_{2i + 1} \cdot c_{2i} = -1$能出现。当$j < i$时，两者都不出现；当$j = i$时，只有第一项出现；当$j > i$时，两项都出现。所以$a_j \cdot b_i = \delta_{ij}$。这些$2g$个类组成的矩阵的行列式为$1$，由@prop:ajac-intersection的第2部分，它们构成一个基。
:::

@fig:ajac-hyperelliptic-basis展示了$y^2 = x^5 - 1$与$e_k = \zeta^{k - 1}$的曲线，其中四条线段是一个正五边形的边。基为$a_1 = c_1$、$b_1 = c_2$、$a_2 = c_1 + c_3$和$b_2 = c_4$。以$c_3$代替$a_2$时，它就不再是典范基，因为$c_3 \cdot c_2 = -1$。

::: figure fig:ajac-hyperelliptic-basis {fig=g6-ajac-hyperelliptic-basis width=0.95}
曲线$c_1, \dots, c_4$在$y^2 = x^5 - 1$上。（a）在$x$平面中，每条$c_k$都覆盖线段$[\zeta^{k-1}, \zeta^k]$上方的部分。环路画得略离开线段，在一张面上画成实线，在另一张面上画成虚线。（b）在$(\zeta, 0)$附近的分支点，在坐标图$y$中，曲线$c_1$和$c_2$相交一次，且$c_1 \cdot c_2 = 1$。
:::

::: check chk:ajac-homology-basis
1. 设$a, b$为上面平方环面的典范基。求$(2a + b) \cdot (a + b)$。这两个类构成一个基吗？
2. 在@lem:ajac-crossing中，若$c'$与$c$相交两次，第一次从左到右，第二次从右到左，则求$c' \cdot c$。
3. 对于$g = 3$，用$c_1, \dots, c_6$表示@prop:ajac-hyperelliptic-basis的典范基，并计算$a_3 \cdot b_2$。
:::
