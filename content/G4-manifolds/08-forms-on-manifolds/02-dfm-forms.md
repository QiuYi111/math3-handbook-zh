---
title: 流形上的微分形式
---

流形上的$1$-形式是余向量场，如第7章所述。@fig:dfm-opening的（a）图把函数的微分$df$画成平面上一叠等高线。一个$2$-形式在每个切空间上放置一个交错$2$-张量。（b）图把它在$S^2$上画成一片小正方形，每个正方形都有一个转向。

## 交错张量丛

设$M$是一个光滑$n$维流形。第7章构造了丛$T^kT^*M$，它在$p$处的纤维是$T^k(T_p^*M)$。每个纤维里都有交错张量，即$\Lambda^k(T_p^*M)$。设$\Lambda^kT^*M$是这些空间的不交并，带有到$M$的投影。

设$(U, (x^i))$为一个坐标图。在每一个$p \in U$处，余向量$dx^1|_p, \dots, dx^n|_p$构成坐标向量（@eq:tgt-df-coordinates）的对偶基。因此由@prop:dfm-wedge-basis可知，张量$dx^I|_p$构成$\Lambda^k(T_p^*M)$的一个基，且每一个$\alpha \in \Lambda^k(T_p^*M)$都是$\sum_I \alpha_I \, dx^I|_p$，其中
$$ \alpha_I = \alpha\Big( \frac{\partial}{\partial x^{i_1}}\Big|_p, \dots, \frac{\partial}{\partial x^{i_k}}\Big|_p \Big) . $$ {#eq:dfm-components}
在另一张坐标图$(\tilde{x}^j)$中，@eq:tgt-covector-change把每个$d\tilde{x}^j$写成$dx^i$的线性组合。取其中$k$个的楔积，再用@eq:dfm-wedge-det展开：
$$ d\tilde{x}^J = \sum_I \det\Big( \frac{\partial \tilde{x}^{j_a}}{\partial x^{i_b}} \Big)_{a, b = 1}^{k} \, dx^I . $$ {#eq:dfm-basis-change}
系数是雅可比矩阵的$k \times k$余子式，是重叠区域上的光滑函数。如同@sec:vbd-constructions所示，框架$(dx^I)$使$\Lambda^kT^*M$具有秩为$\binom{n}{k}$的光滑向量丛结构，其过渡函数即为余子式。它是$T^kT^*M$的子丛，且$\Lambda^1T^*M = T^*M$。

::: definition def:dfm-k-form (微分形式)
流形$M$上的**微分形式**，次数为$k$，也称$k$-形式，是$\Lambda^kT^*M$的一个光滑截面$\omega$：在每一点$p$处，它是$T_pM$上的交错$k$-张量$\omega_p$，并且关于$p$光滑。一个$0$-形式就是光滑函数。我们用$\Omega^k(M)$表示$M$上$k$-形式的向量空间。
:::

::: lean def:dfm-k-form
:::

所以一个$k$-形式是阶数为$k$的交错协变张量场（@def:tlie-tensor-field）。在坐标图中，它是
$$ \omega = \sum_{I} \omega_I \, dx^I = \sum_{i_1 < \dots < i_k} \omega_{i_1 \dots i_k} \, dx^{i_1} \wedge \dots \wedge dx^{i_k} , $$ {#eq:dfm-form-coordinates}
其分量为@eq:dfm-components。形式$\omega$光滑，当且仅当它在一个图册的每张坐标图中的分量都光滑。由于当$k > n$时$\Lambda^k(T_p^*M) = 0$，次数高于$n$的形式只有零形式。次数为$n$的形式称为顶形式；在坐标图中，每个顶形式都是$f \, dx^1 \wedge \dots \wedge dx^n$。

@sec:dfm-alternating中的运算可以逐点进行。对$\alpha \in \Omega^k(M)$和$\beta \in \Omega^l(M)$，楔积$(\alpha \wedge \beta)_p = \alpha_p \wedge \beta_p$是一个$(k + l)$-形式。它在坐标图中的分量，是$\alpha$与$\beta$的分量之积按@eq:dfm-wedge求和，所以它是光滑的。对函数$f$，有$f \wedge \beta = f \beta$。在楔积下，和$\Omega(M) = \bigoplus_k \Omega^k(M)$构成一个代数，其中规则1到3成立。对向量场$X$，内乘$(i_X \omega)_p = i_{X_p} \omega_p$是一个$(k - 1)$-形式，满足$i_X(\omega)(X_2, \dots, X_k) = \omega(X, X_2, \dots, X_k)$。

## 球面上的微分形式

球面上有一个用于测量面积的$2$-形式。对$p \in S^2$和$v, w \in T_pS^2 = p^\perp$，定义
$$ \omega_p(v, w) = \det(p, v, w) = p \cdot (v \times w) . $$ {#eq:dfm-area-form}
它对$v$和$w$是交替且双线性的。对正交单位向量对$v$、$w$，向量$v \times w$是$\pm p$，因此$\omega_p(v, w) = \pm 1$。当$(v, w)$从外部看是逆时针时，符号为$+$，这正是@fig:dfm-opening中小正方形的转向。所以$\omega_p(v, w)$是$v$和$w$张成的平行四边形的面积，并带此符号。我们称$\omega$为$S^2$的面积形式。由@ex:dfm-oriented-plane和$\mathbf{n} = p$，$\omega$是$2$-形式在【S2 上的】限制
$$ \Phi = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy $$ {#eq:dfm-area-form-r3}
将$\mathbb{R}^3$作用于与$S^2$相切的向量上。

::: example ex:dfm-area-spherical (球坐标中的面积形式)
采用球坐标系 $x = \sin\varphi \cos\theta$、$y = \sin\varphi \sin\theta$、$z = \cos\varphi$，其中 $0 < \varphi < \pi$ 和 $\theta$ 在长度为 $2\pi$ 的区间内。坐标向量为
$$ \partial_\varphi = (\cos\varphi \cos\theta, \ \cos\varphi \sin\theta, \ -\sin\varphi) , \qquad \partial_\theta = (-\sin\varphi \sin\theta, \ \sin\varphi \cos\theta, \ 0) . $$
它们的叉积是$\partial_\varphi \times \partial_\theta = \sin\varphi \, p$。所以由@eq:dfm-area-form，$\omega(\partial_\varphi, \partial_\theta) = \sin\varphi$，再结合@eq:dfm-components
$$ \omega = \sin\varphi \, d\varphi \wedge d\theta . $$ {#eq:dfm-area-spherical}
该分量为正，所以坐标图$(\varphi, \theta)$的转向与@fig:dfm-opening中小正方形的转向一致。@fig:dfm-area-form中的格子$\pi/3 \le \varphi \le \pi/2$、$\pi/6 \le \theta \le \pi/3$在坐标图里是矩形。按 N2 中曲面面积公式，它在球面上的面积是$\int_{\pi/6}^{\pi/3} \int_{\pi/3}^{\pi/2} \sin\varphi \, d\varphi \, d\theta = \frac{\pi}{6} \cdot \frac12 = \frac{\pi}{12}$。阿基米德给出同样的数：高度$0$和$\frac12$之间的带面积为$2\pi \cdot \frac12$，而该格占其中$\frac{1}{12}$。
:::

::: figure fig:dfm-area-form {fig=g4-dfm-area-form width=1.0}
$S^2$在两个坐标图中的面积形式。（a）球面上从赤道到纬度$30^\circ$的格子$\pi/3 \le \varphi \le \pi/2$、$\pi/6 \le \theta \le \pi/3$，一角处有坐标向量$\partial_\varphi$和$\partial_\theta$。（b）同一格子在坐标图$(\varphi, \theta)$中，画成矩形，横向为$\theta$，纵向为$\varphi$；它的面积是$\sin\varphi$在该矩形上的积分，为$\pi/12 \approx 0.2618$。（c）同一格子在以北极为极点的立体投影坐标图中，是环带$1 \le r \le \sqrt3$中介于角$\pi/6$和$\pi/3$之间的部分；$4/(1 + u^2 + v^2)^2$在它上面的积分同样是$\pi/12$。
:::

在@eq:smf-stereographic的立体投影坐标图$(u, v) = \varphi_N(x, y, z)$中，同一个形式是
$$ \omega = -\frac{4}{(1 + u^2 + v^2)^2} \, du \wedge dv , $$ {#eq:dfm-area-stereo}
这由@ex:dfm-stereo-pullback证明。符号是$-$：从球外看，该坐标图是顺时针转向。

## 环面上的微分形式

在环面$T^2 = S^1 \times S^1$上，@ex:smf-torus的两套角坐标图相差一个平移，平移量为$2\pi$的整数倍。所以两个角的微分$d\theta$和$d\varphi$不依赖坐标图。它们是整个$T^2$上的两个$1$-形式，尽管$\theta$和$\varphi$不是$T^2$上的函数。它们的楔积
$$ d\theta \wedge d\varphi $$
是$T^2$上的一个$2$-形式，且在任何点都不是$0$。$T^2$上的每个$2$-形式都是$T^2$上某个光滑函数$f$的$f \, d\theta \wedge d\varphi$，因为$2$维空间的$\Lambda^2$的维数是$1$。每个$1$-形式是$a \, d\theta + b \, d\varphi$，其中$a$和$b$是光滑函数。@fig:dfm-opening的（c）图在把对边粘合的正方形上画出$d\theta \wedge d\varphi$：每个小格面积相同，转向也相同。

## 没有外围空间的微分形式

微分形式存在于切空间上，因此不需要流形周围有额外的空间。第一章中的两个例子说明了这一点。

::: example ex:dfm-projective (射影平面上的微分形式)
设$\pi \colon S^2 \to \mathbb{R}P^2$把$p$映到直线$[p]$（@def:smf-real-projective-space），并设$a(p) = -p$为对径映射。在每个点附近，$\pi$都是微分同胚，且$\pi \circ a = \pi$。因此，$\mathbb{R}P^2$上的$k$-形式等同于$S^2$上的$k$-形式$\eta$，且该形式在$p$和$-p$处的值相同。这里，$p$处的向量$v$与$-p$处的$da_p(v) = -v$对应，所以条件写为$\eta_{-p}(-v_1, \dots, -v_k) = \eta_p(v_1, \dots, v_k)$。

面积形式不满足这个检验：$\omega_{-p}(-v, -w) = \det(-p, -v, -w) = -\omega_p(v, w)$。因此$\omega$不是$\mathbb{R}P^2$上的微分形式拉回的。形式$z \, \omega$满足该检验，因为因子$z$也变号。$1$-形式$x \, dy - y \, dx$也满足：在$-v$上的$-p$处，它取值为$(-x)(-v^2) - (-y)(-v^1) = x v^2 - y v^1$。所以$\mathbb{R}P^2$上有$2$-形式$z \, \omega$，它在赤道的像上取值为$0$。第九章表明，$\mathbb{R}P^2$上的每个$2$-形式都有零点，因为$\mathbb{R}P^2$不可定向。
:::

::: example ex:dfm-so3 (旋转群上的微分形式)
旋转矩阵的元素$R_{ij}$是$SO(3)$上的光滑函数（@thm:smf-so3），所以它们的微分$dR_{ij}$是$SO(3)$上的$1$-形式。在单位元处，切空间是反对称矩阵构成的空间。
$$ \hat{a} = \begin{pmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{pmatrix} , \qquad a \in \mathbb{R}^3 , $$
并且$dR_{ij}|_I(\hat{a}) = \hat{a}_{ij}$。所以$dR_{32}$、$dR_{13}$和$dR_{21}$在$I$处的值分别为$a_1$、$a_2$和$a_3$。它们构成$\hat{e}_1, \hat{e}_2, \hat{e}_3$的对偶基，而$3$-形式$dR_{32} \wedge dR_{13} \wedge dR_{21}$在$I$处的$(\hat{a}, \hat{b}, \hat{c})$上取值为$\det(a, b, c)$。它在$I$处的值不是$0$，所以由连续性，它在$I$附近也不取$0$。第十二章通过左平移把这个形式从$I$移到每一点，得到$SO(3)$上处处不为$0$的$3$-形式。
:::

## N2 中的形式 {#sec:dfm-forms-link-n2 link=N2}

N2 在开集$U \subseteq \mathbb{R}^n$上把$k$次微分形式定义为表达式$\sum_I a_I \, dx_I$（@def:k-form），其中用到@def:wedge-product的楔积。开集只有一个坐标卡，即恒等映射，所以可看作流形。在这个坐标卡中，@eq:dfm-form-coordinates就是 N2 中的表达式，其中$dx_i$写作$dx^i$。所以 N2 中的形式就是$\mathbb{R}^n$的开集上的@def:dfm-k-form中的形式，而 N2 中的楔积就是本节的楔积。N2 把符号$dx_I$视为形式符号；这里$dx^I|_p$是$T_pU = \mathbb{R}^n$上的交错张量，它在向量上的取值是向量所成矩阵的一个子式。流形上新增的内容是坐标卡的变换@eq:dfm-basis-change，N2 中它以变量替换的拉回形式出现。

::: check chk:dfm-forms
1. 用@eq:dfm-basis-change，把$\mathbb{R}^2$上的$2$-形式$dx \wedge dy$写成极坐标$x = r \cos t$、$y = r \sin t$的形式。
2. 计算$S^2$上点$p = (0, 0, 1)$处的$\omega_p(e_1, e_2)$和$\omega_p(e_2, e_1)$。
3. $S^2$上的$1$-形式$z \, dz$是否来自$\mathbb{R}P^2$上的形式？
:::
