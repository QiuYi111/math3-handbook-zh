---
title: 正则同伦
---

哪些浸入可以相互移动？对于平面内的闭合曲线，一个整数给出了答案；而对于空间中的闭合曲线，则没有任何障碍。

## 两个定义

在本章中，$M$是一个维度为$m$的流形，$N$是一个维度为$n$的流形，两者均无边界。

::: definition def:hpri-regular-homotopy (正则同伦) {lean="none: Mathlib has immersions of manifolds, but no homotopies through immersions"}
设$f_0, f_1 \colon M \to N$为浸入。从$f_0$到$f_1$的**正则同伦**是光滑同伦$H \colon M \times \mathbb{R} \to N$从$f_0$到$f_1$，使得对每个$t \in [0, 1]$，$H_t$均为浸入。则浸入$f_0$与$f_1$称为*正则同伦*。
:::

至于光滑同伦，只有$[0, 1]$中的时刻才重要。在@eq:pou-step的第$h$步中，我们把$H_t$替换为$H_{h(3t - 1)}$。新的同伦在$t \leq 1/3$和$t \geq 2/3$时是常量。因此，两个正则同伦可以拼接成一个。正则同伦关系是一种等价关系。

浸入的微分是丛同态$TM \to TN$，它在每个纤维上都是单射。现在我们忘掉它是微分这一点。

::: definition def:hpri-formal-immersion (形式浸入) {lean="none: Mathlib has no type of the injective bundle maps between two tangent bundles"}
$M$在$N$中的**形式浸入**是一对$(f, A)$，由光滑映射$f \colon M \to N$和$f$上的光滑丛同态$A \colon TM \to TN$组成，其中各个映射$A_x \colon T_xM \to T_{f(x)}N$都是单射。如果$A = df$，就称它是*完整的*。

形式浸入的*同伦*是一族形式浸入$(f_t, A_t)$，$0 \leq t \leq 1$，它光滑依赖于$(x, t)$。
:::

完整的（holonomic）形式浸入就是浸入。正则同伦$H$给出形式浸入的同伦$(H_t, dH_t)$。反过来，就是本章的主题：从$df_0$到$df_1$的形式浸入的同伦能否给出一个正则同伦？这个问题只对$m \leq n$有意义，因为当$m > n$时，不存在单射的线性映射$T_xM \to T_yN$。@fig:hpri-formal展示了一个不完整的形式浸入。@lem:hpri-smoothing将说明，即使同伦只是连续的，也没有区别。

::: figure fig:hpri-formal {fig=g9-hpri-formal width=1.0}
曲面在空间中的形式浸入。（a）平面$A_x(T_xM)$是曲面的切平面：这一对（映射和丛同态）是完整的。（b）同一映射配上另一组平面。每个平面都从切平面转开了，但映射$T_xM \to \mathbb{R}^3$仍然是单射。
:::

## 转数

我们把平面上的一个点写成复数，并取$S^1 = \mathbb{R}/\mathbb{Z}$。因此，一条正则闭曲线就是一个浸入$S^1 \to \mathbb{C}$，或者说是一个满足$c(s + 1) = c(s)$和$c'(s) \neq 0$的光滑函数$c \colon \mathbb{R} \to \mathbb{C}$。它的*切线环*是$c'/|c'| \colon S^1 \to S^1$。

通过路径的提升（@prop:fgrp-path-lifting），存在一个连续函数$u \colon \mathbb{R} \to \mathbb{R}$，使得
$$ c'(s) = |c'(s)| \, e^{i u(s)} . $$ {#eq:hpri-angle}
函数$u$是光滑的，因为$u \mapsto e^{iu}$是到圆周上的局部微分同胚。它在相差$2\pi\mathbb{Z}$中一个常数的意义下是唯一的。我们称它为$c$的*角度*。

::: definition def:hpri-turning (转数) {lean="none: Mathlib has no degree of a loop in the circle and no turning number"}
正则闭曲线$c$的*转数*是其切线环的度数。因此，它是整数
$$ \operatorname{tn}(c) = \frac{u(1) - u(0)}{2\pi} $$ {#eq:hpri-turning}
其中$u$是$c$的一个角度。
:::

::: proposition prop:hpri-turning (转数的性质) {lean="none: Mathlib has no turning number"}
设$c$是正则闭曲线，$u$是它的角度。

1. 对每个$s$都有$u(s + 1) - u(s) = 2\pi \operatorname{tn}(c)$。所以$\operatorname{tn}(c)$与基点的选取无关。
2. 对于曲线$\bar{c}(s) = c(-s)$，以及$c$关于一条直线的镜像$c^*$，都有$\operatorname{tn}(\bar{c}) = \operatorname{tn}(c^*) = -\operatorname{tn}(c)$。
3. 正则同伦的曲线转数相同。
:::

::: proof
1. 由于$c'$的周期是$1$，连续函数$u(s + 1) - u(s)$的取值都在$2\pi\mathbb{Z}$中。所以它是常数，并且在$s = 0$处等于$2\pi \operatorname{tn}(c)$。另一个角度与$u$只相差一个常数，这个常数会被消去。

2. 我们有$\bar{c}'(s) = -c'(-s)$，所以$u(-s) + \pi$是$\bar{c}$的一个角度。它改变了$u(-1) - u(0) = -2\pi \operatorname{tn}(c)$。关于直线的反射具有形式$z \mapsto a \bar{z} + b$，其中$a = e^{i\alpha}$。因此$\alpha - u$是$c^*$的一个角度。

3. 对于正则同伦$c_t$，映射$(s, t) \mapsto c_t'(s) / |c_t'(s)|$是圆周上环路的同伦。因此度数是常数（@lem:fgrp-degree-homotopy）。
:::

::: example ex:hpri-turning (转数)
对于$k \neq 0$，曲线$e^{2\pi i k s}$绕圆周转$|k|$圈；如果$k < 0$，则沿负方向转。它的导数是$2\pi i k \, e^{2\pi i k s}$，所以它的转数是$k$。特别地，圆以及反向的圆，它们的转数分别是$1$和$-1$。由@prop:hpri-turning可知，平面内任何正则同伦都无法把圆翻转过来。

八字形曲线$c(s) = \bigl( \sin 2\pi s, \sin 4\pi s \bigr)$有$c'(s) = 2\pi (\cos 2\pi s, 2\cos 4\pi s)$。如果$\cos 2\pi s = 0$，那么$\cos 4\pi s = -1$，所以$c$是正则的。此外$c'(-s) = c'(s)$。所以$u(-s) - u(s)$是常数，并且在$s = 0$处为$0$。由此得到$u(1/2) = u(-1/2)$，转数为$0$。@fig:hpri-turning展示了四条转数各不相同的曲线。
:::

::: figure fig:hpri-turning {fig=g9-hpri-turning width=1.0}
四条正则闭曲线及其若干切线方向，每条曲线下方画出它的切线环，即角度$u / 2\pi$。（a）八字形曲线的转数是$0$。（b）卵形线的转数是$1$。（c）带一个小内环的曲线，其转数是$2$。（d）沿负方向绕行的圆，其转数是$-1$。
:::

## 平面上的曲线

::: theorem thm:hpri-whitney-graustein (Whitney–Graustein 定理) {lean="none: Mathlib has no turning number and no regular homotopy"}
平面内两条正则闭曲线正则同伦，当且仅当它们的转数相同。
:::

由@ex:hpri-turning可知，对每个整数$k$，都存在转数为$k$的曲线。因此，**Whitney–Graustein 定理**说明：正则闭曲线的类与整数一一对应。

::: proof
*思路。* 一个方向由@prop:hpri-turning给出。另一个方向，我们把两条曲线都化成标准形式。然后用线段连接两个*角度*，再通过积分求出曲线。周期函数的积分只有在平均值为$0$时才是周期的，所以我们减去平均值。必须证明这样不会使导数变成$0$。

*标准形式。* 设$c$是正则的，长度为$L$，转数为$k$。以下同伦都是正则同伦。

- 把$c$依次乘以从$1$到$1/L$的数。现在长度是$1$。
- 设$\sigma(s) = \int_0^s |c'|$。这是$\mathbb{R}$到自身的微分同胚，满足$\sigma(s + 1) = \sigma(s) + 1$。函数$\varphi_r(s) = (1 - r) s + r \sigma^{-1}(s)$的导数为正，并且$\varphi_r(s + 1) = \varphi_r(s) + 1$。所以$c \circ \varphi_r$，$0 \leq r \leq 1$，是从$c$到一条满足$|c'| = 1$的曲线的正则同伦。
- 改变基点：对固定的数$b$和$0 \leq r \leq 1$，取$c(s + rb)$。然后旋转$c$，再平移它。

在最后两步中，我们可以假设 $c(0) = 0$ 和 $c'(s) = e^{iu(s)}$ 与 $u(0) = 0$。若 $k = 0$，则角 $u$ 具有周期 $1$。此时，我们选择新的基点为 $u$ 取最大值的点。旋转后，得到 $u(0) = 0$ 和 $u \leq 0$。

*同伦。* 设$c_0$和$c_1$都是标准形式，转数同为$k$，角度分别为$u_0$和$u_1$。对$0 \leq r \leq 1$，令
$$ u_r = (1 - r) u_0 + r u_1, \qquad m_r = \int_0^1 e^{i u_r(s)} \, ds, \qquad c_r(s) = \int_0^s \bigl( e^{i u_r(\sigma)} - m_r \bigr) \, d\sigma . $$ {#eq:hpri-wg}
由于$u_r(s + 1) = u_r(s) + 2\pi k$，函数$e^{iu_r}$的周期是$1$。被积函数的周期是$1$，平均值是$0$，所以$c_r$的周期是$1$。它关于$(r, s)$是光滑的。当$r = 0$时，有$m_0 = \int_0^1 c_0' = 0$，所以@eq:hpri-wg还原为$c_0$；同样地，$c_1$也成立。

*函数$u_r$不是常数。* 当$k \neq 0$时，这一点由$u_r(1) - u_r(0) = 2\pi k$可知。设$k = 0$，并假设$u_r$是常数。那么$u_r = u_r(0) = 0$。$(1 - r) u_0$和$r u_1$都$\leq 0$，所以都等于$0$。$1 - r$和$r$中至少有一个不为$0$，所以处处有$u_0 = 0$或$u_1 = 0$。以这个角度得到的曲线是$c_i(s) = s$，它不是闭曲线。矛盾。

*曲线$c_r$是正则的。* 我们证明$|m_r| < 1$。于是$c_r'(s) = e^{iu_r(s)} - m_r \neq 0$。记$m_r = |m_r| e^{i\alpha}$。那么
$$ |m_r| = \int_0^1 \operatorname{Re} \bigl( e^{i(u_r(s) - \alpha)} \bigr) \, ds = \int_0^1 \cos \bigl( u_r(s) - \alpha \bigr) \, ds . $$
被积函数是连续的，其值最多为$1$。它并非处处为$1$，否则$u_r$的所有值都将落在$\alpha + 2\pi\mathbb{Z}$内，从而为常数。因此，积分小于$1$。
:::

当$k = 0$时，基点的选择很重要。没有基点，可能出现$u_1 = -u_0$，这时就有$u_{1/2} = 0$和$c_{1/2}' = 0$。

## 空间中的曲线

对于$\mathbb{R}^3$中的正则闭曲线$c$，它的切线环位于球面$S^2$上。$S^2$中的环路没有度数，所以我们预计没有障碍。

::: proposition prop:hpri-space-curves (空间中的闭曲线) {lean="none: Mathlib has no regular homotopy"}
$\mathbb{R}^3$中任意两条正则闭曲线都正则同伦。
:::

::: proof
与上一个证明一样，我们可以假设$|c_i'| = 1$和$c_i(0) = \mathbf{0}$对$i = 0, 1$成立。切线环$T_i = c_i' \colon S^1 \to S^2$的平均值是$\int_0^1 T_i = \mathbf{0}$。所以它们不是常数。

*由非常值回路组成的路径。* $S^1$的每个点都是$T_i$的临界点。因此由 Sard 定理（@thm:pou-sard），两个像在$S^2$中的测度都为零，于是存在一点$q$同时不在两个像中。从$q$出发的立体投影是一个微分同胚$\psi \colon S^2 \setminus \{q\} \to \mathbb{R}^2$。设$a_i = \psi \circ T_i$。对$j = 1, 2, 3$，令$e_j(s) = (\cos 2\pi j s, 0)$。假设某一个回路$(1 - r) a_i + r e_j$是非常值的。那么$r \neq 0$，且存在数$\mu \neq 0$使$e_j' = \mu a_i'$。任意两个函数$e_1', e_2', e_3'$都不成比例，所以对每个$i$，至多有一个$j$满足上述情形。因此存在$j$，使得这种情形对$a_0$和$a_1$都不成立。我们沿$a_0$到$e_j$以及从$e_j$到$a_1$的线段前进，并在$e_j$处借助步长$h$把两段光滑地接起来。借助$\psi^{-1}$，这就给出$S^2$中由回路组成的光滑族$T_r$，$0 \leq r \leq 1$，它在$T_0$处开始，在$T_1$处结束，并且不含常值回路。

*积分。* 设$m_r = \int_0^1 T_r$，并令$c_r(s) = \int_0^s (T_r - m_r)$。如前所述，$c_r$的周期为$1$。若$m_r \neq \mathbf{0}$，则$|m_r|$是函数$\langle T_r(s), m_r / |m_r| \rangle$的平均值。它至多为$1$，而且不会处处等于$1$，因为$T_r$不是常数。所以$|m_r| < 1$，且$c_r' = T_r - m_r \neq \mathbf{0}$。由于$m_0 = m_1 = \mathbf{0}$，这一族曲线连接了两条给定的曲线。
:::

## 球面上的曲线

在球面上，平面图会误导人。那里空间更大，因为曲线可以绕到背面。但也有新的内容需要计算。

::: example ex:hpri-sphere-curves (球面上圆的两个方向)
纬线圈
$$ c_h(s) = \bigl( \sqrt{1 - h^2} \cos 2\pi s, \ \sqrt{1 - h^2} \sin 2\pi s, \ h \bigr), \qquad -1 < h < 1, $$
它们是$S^2$上的正则曲线。将$h$从$1/2$移到$-1/2$，越过赤道。然后绕第一条轴把球面旋转角度$\pi$。这个映射把$(x, y, z)$映到$(x, -y, -z)$。终点是$c_{1/2}(-s)$。因此在球面上，这个圆与方向相反的圆是正则同伦的。在平面上则不是。

*一个不变量。* 对$S^2$上的正则闭曲线$c$，令$v = c'/|c'|$，并令$\Phi_c(s) \in SO(3)$为以$c(s)$、$v(s)$、$c(s) \times v(s)$为列构成的矩阵。这是$SO(3)$中的一个环路。由@thm:lgp-su2-so3，覆盖$\rho \colon S^3 \to SO(3)$把$q$和$-q$映到同一个旋转。把$\Phi_c$提升为$S^3$中的路径$\tilde{\Phi}$（@lem:lgp-lifting）。于是$\tilde{\Phi}(1) = \varepsilon(c) \tilde{\Phi}(0)$，其中符号$\varepsilon(c) = \pm 1$。另一个提升是$-\tilde{\Phi}$，它的符号相同。对正则同伦$c_t$，矩阵$\Phi_{c_t}(s)$连续依赖于$(s, t)$。它们提升为正方形上的连续映射，所以该符号不能改变。

*来自平面的曲线的值。* 设$\psi \colon \mathbb{R}^2 \to S^2 \setminus \{q\}$为立体投影的逆。设$c$是平面中的正则闭曲线，它的角函数为$u$，转向数为$k$。我们证明$\varepsilon(\psi \circ c) = (-1)^k$。对$0 < t \leq 1$，曲线$\psi(tc)$是正则的。它们的单位切向量为$v_t = d\psi_{tc}(c') / |d\psi_{tc}(c')|$，这个公式对$t = 0$也成立。因此回路$\Phi_{\psi(tc)}$可以连续延拓到$t = 0$。极限的第一个列向量是$x_0 = \psi(\mathbf{0})$。第二个列向量是$d\psi_{\mathbf{0}}(e^{iu(s)})$除以其长度。由于$\psi$保持角度，这个向量是一个固定单位向量绕$x_0$转过角度$u(s)$或$-u(s)$得到的。所以极限回路是$R(x_0, \pm u(s)) \, \Phi$，其中$\Phi$是固定矩阵。由@thm:lgp-su2-so3的第 2 部分，它提升为
$$ \bigl( \cos \tfrac{u(s)}{2} \pm \sin \tfrac{u(s)}{2} \, x_0 \bigr) \, q_0 . $$
从$s = 0$到$s = 1$，数$u/2$增加了$k\pi$，因此因子改变了符号$k$次。这得到$(-1)^k$。

*八字形。* 在球面上，圆的符号是$-1$，八字形的符号是$+1$。所以即使是在球面上，它们也不正则同伦。@exr:hpri-sphere-two-classes表明这个符号是唯一的不变量。
:::

::: check chk:hpri-regular
1. 曲线$c(s) = e^{2\pi i s} + \frac{1}{4} e^{6 \pi i s}$的转向数是多少？先证明$c$是正则的。
2. 在@thm:hpri-whitney-graustein的证明中，设$c_0$为这个圆，$c_1$为换另一个基点的同一个圆。$c_r$的正规形式是什么？
3. 对平面中的曲线，@prop:hpri-space-curves的证明在哪里失效？
:::
