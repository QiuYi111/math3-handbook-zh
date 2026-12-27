---
title: 关联
---

链条的两个环无法被拉开。空间中的两条曲线都是闭合的、互不相交的、维数为$1 + 1 < 3$，所以它们没有相交数。但如果一条曲线围成一个圆盘，另一条曲线就能穿过这个圆盘。带符号的穿越次数与圆盘无关。我们用次数来定义它，不需要用到圆盘。

## 这个数

::: definition def:oint-linking-number (环绕数) {lean="none: Mathlib has no degree of maps between manifolds"}
设$K$和$L$是不带边界的紧致定向流形，维数分别为$k$和$l$，满足$k + l \geq 1$。设它们是$\mathbb{R}^{k + l + 1}$中互不相交的子流形。$K$与$L$的**环绕数**是映射的次数
$$ \operatorname{lk}(K, L) = \deg \lambda , \qquad \lambda \colon K \times L \to S^{k + l} , \quad \lambda(x, y) = \frac{y - x}{|y - x|} . $$ {#eq:oint-linking}
这里$K \times L$带有乘积定向。对于两个互不相交的连续映射$K \to \mathbb{R}^{k + l + 1}$和$L \to \mathbb{R}^{k + l + 1}$，这个数用同样的公式定义。
:::

*它是一个不变量。* 如果两个映射连续移动且始终互不相交，那么$\lambda$经过同伦后，数值保持不变。曲线在移动过程中甚至可以穿过自己。

*它几乎是斜对称的。* 映射$(y, x) \mapsto (x - y)/|x - y|$是交换两个因子，再经过$\lambda$，再接上对径映射。前一因子的符号是$(-1)^{kl}$，后一因子的符号是$(-1)^{k + l + 1}$（@prop:drc-antipodal）。所以
$$ \operatorname{lk}(L, K) = (-1)^{(k + 1)(l + 1)} \operatorname{lk}(K, L) . $$ {#eq:oint-linking-swap}
对于$\mathbb{R}^3$中的两条曲线，符号是$+1$。

::: proposition prop:oint-linking-bound (环绕数与边界流形) {lean="none: Mathlib has no degree of maps between manifolds"}
设$K$和$L$如@def:oint-linking-number所述。设$W$是维数为$k + 1$的紧致定向流形，且$\partial W = K$，设$F \colon W \to \mathbb{R}^{k + l + 1}$是光滑映射，在$K$上等于包含映射，并且与$L$横截。则
$$ \operatorname{lk}(K, L) = (-1)^{k + 1} \sum_{F(w) \in L} \operatorname{sign}(w) , $$ {#eq:oint-linking-bound}
其中$\operatorname{sign}(w)$是原像定向：先$dF(T_wW)$，再$T L$。特别地，如果$K$以紧致定向的$W \subset \mathbb{R}^{k + l + 1} \setminus L$为边界，则$\operatorname{lk}(K, L) = 0$。
:::

::: proof
设$\Psi \colon W \times L \to \mathbb{R}^{k + l + 1}$，$\Psi(w, y) = y - F(w)$。两边维数都是$k + l + 1$。$W \times L$的边界是带乘积定向的$K \times L$，因为$W$的外向向量排在前面。在那里$\Psi$没有零点，且$\Psi/|\Psi| = \lambda$。$\Psi$的零点是对$(w, F(w))$，满足$F(w) \in L$。设$A$和$C$的列分别是$T_wW$和$T_yL$的正基的像。那么$d\Psi$的矩阵是$\begin{pmatrix} -A & C \end{pmatrix}$，且
$$ \det \begin{pmatrix} -A & C \end{pmatrix} = (-1)^{k + 1} \det \begin{pmatrix} A & C \end{pmatrix} . $$
这不为$0$，因为$F \pitchfork L$。$\det \begin{pmatrix} A & C \end{pmatrix}$的符号是$\operatorname{sign}(w)$。所以命题对$\Psi$成立，依据是@lem:oint-direction。
:::

对于$\mathbb{R}^3$中的曲线$K$，因子是$+1$：*环绕数计算$L$穿过由$K$围成的曲面的次数，带符号*。@fig:oint-linking展示了一个圆盘。按右手定则，如果$L$沿拇指方向穿过、手指沿$K$方向弯曲，这次穿过就是正的。

::: figure fig:oint-linking {fig=g9-oint-linking width=0.95}
曲线$K$围成一个圆盘。(a)$L$穿过圆盘一次，符号为$+1$。所以$\operatorname{lk}(K, L) = 1$。(b)$L$穿过两次，符号分别为$+1$和$-1$。所以$\operatorname{lk}(K, L) = 0$，而这里的$L$可以提到求和号外。
:::

## 高斯积分公式

次数是积分，依据@lem:oint-degree-homology。对于曲线，这给出了高斯在1833年写下的公式。

设$K$和$L$为位于$\mathbb{R}^3$内的闭合曲线，其参数化分别为$x(s)$和$y(t)$。$S^2$的面积微元为$\sigma_u(a, b) = \det(u, a, b)$，其积分值为$4\pi$。设$r = y(t) - x(s)$，则$\lambda = r/|r|$。$\lambda$的导数是$r$的导数除以$|r|$，加上$r$的倍数，这些项在行列式中不影响结果。所以
$$ \lambda^* \sigma (\partial_s, \partial_t) = \frac{\det(r, \partial_s r, \partial_t r)}{|r|^3} = \frac{\det(y - x, -x', y')}{|y - x|^3} = \frac{\det(x - y, x', y')}{|x - y|^3} . $$
于是
$$ \operatorname{lk}(K, L) = \frac{1}{4\pi} \oint_K \oint_L \frac{\det \bigl( x(s) - y(t), \, x'(s), \, y'(t) \bigr)}{|x(s) - y(t)|^3} \, dt \, ds . $$ {#eq:oint-gauss}
这就是**高斯环绕积分**。右边是整数，尽管公式本身看不出这一点。

::: example ex:oint-hopf-link (霍普夫链环)
设$K$为单位圆$x(s) = (\cos s, \sin s, 0)$，设$L$为过其圆心的圆$y(t) = (1 + \cos t, 0, \sin t)$。两者互不相交。

*用圆盘。* $K$是以$(\mathbf{e}_1, \mathbf{e}_2)$为基的单位圆盘的边界。$L$与平面$z = 0$交于$(2, 0, 0)$中的点$t = 0$，该点在圆盘外，又交于点$t = \pi$，即$\mathbf{0}$。在那里$y'(\pi) = (0, 0, -1)$，所以符号是$\det(\mathbf{e}_1, \mathbf{e}_2, -\mathbf{e}_3) = -1$的符号。由@prop:oint-linking-bound，$\operatorname{lk}(K, L) = -1$。如果$L$沿相反方向绕行，这个数是$1$。

*用积分。* 计算行列式和距离，得到
$$ \operatorname{lk}(K, L) = \frac{1}{4\pi} \int_0^{2\pi} \!\! \int_0^{2\pi} \frac{\cos t - \cos s - \cos s \cos t}{\bigl( 3 + 2\cos t - 2\cos s \, (1 + \cos t) \bigr)^{3/2}} \, dt \, ds . $$ {#eq:oint-hopf-integral}
这个函数光滑且周期，所以梯形法则收敛很快。每个方向用$64$个点时，第4.9节中的程序求出$-1.000000000000$。
:::

::: example ex:oint-spheres-link (一个点和一个球面)
定义也适用于$\mathbb{R}^{k + 1}$中的球面$K = S^{k}$，取$l = 0$，此时$L$是有限个带符号点。对于开球内的一个点$y$，符号为$+1$；当球为$W$时，由@prop:oint-linking-bound得$\operatorname{lk}(S^k, y) = (-1)^{k + 1}$，而对于球外的$y$，其值为$0$。反过来取顺序@eq:oint-linking-swap，得$\operatorname{lk}(y, S^k) = (-1)^{k+1}(-1)^{k + 1} = 1$。这就是$S^k$绕$y$的绕数。所以绕数是环绕数的特例，而@def:mint-winding-number是其模$2$的值。
:::

::: pitfall pit:oint-linking (一条穿过另一条曲线的曲线)
$\mathbb{R}^3$中的两条曲线在运动过程中必须彼此不相交。如果一条$L$穿过$K$一次，则$\operatorname{lk}(K, L)$会改变$1$或$-1$。事实上，$L$会与由$K$所围成的盘获得或失去一个交叉点。对于两条曲线而言，$K$和$L$的顺序无关紧要。在其他维度中，顺序可能重要，由@eq:oint-linking-swap中的符号决定，如$S \cdot Z$和$Z \cdot S$在@prop:oint-symmetry中的情况。
:::

如果两条曲线可以相互拉开，则它们的链接数为$0$。反之不成立，第4.9节给出了一个例子。第八章使用更高维度的链接数：G5的霍普夫不变量是两个预像的链接数。

::: check chk:oint-linking
1. 设$K$和$L$是同一平面上两个不相交的圆。$\operatorname{lk}(K, L)$是什么？
2. 在哪些维度中$k = l$的顺序重要？$K$与$L$的顺序是否重要？
3. 设$K$为圆$x^2 + y^2 = 1$，$z = 0$。一条曲线$L$沿$z$轴向上运行$3$次，并在远处闭合。$\operatorname{lk}(K, L)$和$\operatorname{lk}(-K, L)$是什么？
:::
