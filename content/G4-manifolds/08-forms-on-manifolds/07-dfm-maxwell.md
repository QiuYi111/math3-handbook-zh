---
title: 麦克斯韦方程组
---

空间中的电场$E$和磁场$B$是$\mathbb{R}^3$上随时刻$t$变化的两个矢量场。麦克斯韦四个方程把它们与电荷密度$\rho$和电流密度$J$联系起来。用形式语言说，$E$和$B$合为$\mathbb{R}^4$上的一个$2$-形式，四个方程变成两个：$dF = 0$和$d{\star}F = j$。@fig:dfm-maxwell以表格的形式展示这个形式及其导数。

我们采用光速及真空常数为$1$的单位制。$\mathbb{R}^4$的坐标是$(t, x, y, z)$，$E \cdot dx$代表$E_x \, dx + E_y \, dy + E_z \, dz$。

::: figure fig:dfm-maxwell {fig=g4-dfm-maxwell width=1.0}
电磁场形式。(a) $F$在@eq:dfm-maxwell-form中的分量$F_{\mu\nu} = F(e_\mu, e_\nu)$，按$(t, x, y, z)$的顺序排成一个$4 \times 4$反称表。$t$所在的行和列包含电场$E$，$x$、$y$、$z$所在的块包含磁场$B$。(b) $3$-形式$dF$的四个分量。$dx \wedge dy \wedge dz$的系数是$\operatorname{div} B$，$dy \wedge dz \wedge dt$、$dz \wedge dx \wedge dt$和$dx \wedge dy \wedge dt$的系数是$\operatorname{curl} E + \partial_t B$的分量。
:::

## 2-形式表示的场

在@sec:dfm-exterior-derivative中，向量场$B$在$\mathbb{R}^3$上给出了通量形式$\Phi_B$，向量场$E$给出了功的形式$\omega_E = E \cdot dx$。在$\mathbb{R}^4$上，两者合并为一种形式。

场$E$和$B$的**电磁场形式**是$\mathbb{R}^4$上的$2$-形式
$$ F = B_x \, dy \wedge dz + B_y \, dz \wedge dx + B_z \, dx \wedge dy + (E \cdot dx) \wedge dt . $$ {#eq:dfm-maxwell-form}
它的六个分量是$B$的三个和$E$的三个，如图@fig:dfm-maxwell(a) 所示。由@prop:dfm-wedge-basis，空间$\Lambda^2((\mathbb{R}^4)^*)$的维数为$\binom{4}{2} = 6$，所以$\mathbb{R}^4$上的每个$2$-形式恰好是唯一一对$(E, B)$的场形式。

::: proposition prop:dfm-maxwell (麦克斯韦齐次方程组) {lean="none: this library has not stated it yet"}
设$E$和$B$是$\mathbb{R}^4$的某个开集上的光滑场，$F$是它们的场形式。则
$$ dF = (\operatorname{div} B) \, dx \wedge dy \wedge dz + \sum_{\mathrm{cyc}} (\operatorname{curl} E + \partial_t B)_x \, dy \wedge dz \wedge dt , $$ {#eq:dfm-maxwell-df}
其中求和取循环顺序$(x, y, z)$、$(y, z, x)$和$(z, x, y)$。所以$dF = 0$当且仅当
$$ \operatorname{div} B = 0 , \qquad \operatorname{curl} E + \partial_t B = 0 . $$
:::

::: proof
在$d(B_x \, dy \wedge dz)$中，仅$\partial_x B_x \, dx$和$\partial_t B_x \, dt$来自$dB_x$。前者给出$\partial_x B_x \, dx \wedge dy \wedge dz$。后者给出$\partial_t B_x \, dt \wedge dy \wedge dz = \partial_t B_x \, dy \wedge dz \wedge dt$，因为把$dt$移到两个因子之后不改变符号。在$d(E_x \, dx \wedge dt)$中，仅$\partial_y E_x$和$\partial_z E_x$存活。它们分别给出$-\partial_y E_x \, dx \wedge dy \wedge dt$和$\partial_z E_x \, dz \wedge dx \wedge dt$。在循环顺序中也同样成立。收集$dy \wedge dz \wedge dt$的系数得到$\partial_y E_z - \partial_z E_y + \partial_t B_x$，即$\operatorname{curl} E + \partial_t B$的$x$分量。其他系数同理可得。四个基本$3$-形式线性无关，因此得到最后的结论。
:::

第一个方程说明不存在磁单极。第二个是法拉第定律：时变的磁场会在闭合回路中激发电场。证明见四维中的@eq:dfm-grad-curl-div。

## 星运算与源

另外两个方程需要时空的度量。闵可夫斯基度量$-dt^2 + dx^2 + dy^2 + dz^2$有其自身的霍奇星运算，由$\alpha \wedge \star\beta = \langle \alpha, \beta \rangle \, \mathrm{vol}$定义，其中取$\mathrm{vol} = dt \wedge dx \wedge dy \wedge dz$和$\langle dt, dt \rangle = -1$。该度量不是正定的，所以它把A2中内积的@def:wedge-hodge-star推广到这里。在$\mathbb{R}^4$的$2$-形式上，它是如下线性映射：
$$ {\star}(dy \wedge dz) = -\, dx \wedge dt , \qquad {\star}(dx \wedge dt) = dy \wedge dz , $$ {#eq:dfm-minkowski-star}
循环顺序中也是如此。因此${\star}F$等于$F$，其中把$E$换成$-B$，把$B$换成$E$，并且${\star}{\star}F = -F$。电荷与电流合并成$3$-形式
$$ j = \rho \, dx \wedge dy \wedge dz - (J_x \, dy \wedge dz + J_y \, dz \wedge dx + J_z \, dx \wedge dy) \wedge dt . $$
把$E$和$B$代入@eq:dfm-maxwell-df，$d{\star}F$在$dx \wedge dy \wedge dz$处的系数为$\operatorname{div} E$，其余三个位置的分量为$\partial_t E - \operatorname{curl} B$的分量。因此$d{\star}F = j$是一对：
$$ \operatorname{div} E = \rho , \qquad \operatorname{curl} B - \partial_t E = J . $$
这两个方程就是高斯定律和带麦克斯韦修正的安培定律。由于$d^2 = 0$，方程$d{\star}F = j$推出$dj = 0$。简单计算可得
$$ dj = -(\partial_t \rho + \operatorname{div} J) \, dx \wedge dy \wedge dz \wedge dt , $$ {#eq:dfm-charge}
所以$dj = 0$就是电荷守恒：$\partial_t \rho + \operatorname{div} J = 0$。项$\partial_t E$即麦克斯韦位移电流，使这些方程与该定律相容。

位于原点、电荷量为$q$的静止点电荷，其场为$E = q \, p / (4\pi r^3)$和$B = 0$。在固定时刻，${\star}F$在空间中的部分是$E$的通量形式，它等于$q \sigma / 4\pi$与$\sigma$的闭形式@prop:dfm-area-form-closed之和。它在原点周围每个球面上的积分是$q$，这由$S^2$的面积$4\pi$可得。

## 势 {#sec:dfm-maxwell-link-n2 link=N2}

在整个$\mathbb{R}^4$上（它是星形的），闭形式$F$由@thm:poincare-lemma-forms可知是恰当的。所以对$1$-形式$A$（即势），有$F = dA$。写成$A = -\phi \, dt + A_x \, dx + A_y \, dy + A_z \, dz$，其中$\phi$是函数，$\vec{A} = (A_x, A_y, A_z)$是场。于是
$$ dA = \Phi_{\operatorname{curl} \vec{A}} + \big( (-\nabla\phi - \partial_t \vec{A}) \cdot dx \big) \wedge dt , $$
所以$B = \operatorname{curl} \vec{A}$和$E = -\nabla\phi - \partial_t \vec{A}$。这就是N2中的标势和矢势。势并不唯一：对$\mathbb{R}^4$上的每个函数$f$，势$A + df$给出同一个场，因为$d(df) = 0$。这种对$A$的改变称为规范变换。本材料检查了$dF = 0$对$F = dA$的成立，以及在其$20$次试验中的规范自由度。

在一个不是星形的开集上，闭的$F$不一定有势。位于原点、强度为$g$的磁单极会有$B = g \, p / r^3$和$E = 0$。于是$F = g \sigma$在$(\mathbb{R}^3 \setminus \{0\}) \times \mathbb{R}$上成立，它闭而不恰当，由@sec:dfm-closed-exact可知。

::: check chk:dfm-maxwell
1. 写出常数场$E = (0, 0, 1)$和$B = (0, 0, 2)$的场形式$F$。是否$dF = 0$？
2. 求常数磁场$B = (0, 0, 2)$的场形式$F = 2 \, dx \wedge dy$的一个势$A$。
3. 由@eq:dfm-minkowski-star计算${\star}{\star}(dx \wedge dt)$。
:::
