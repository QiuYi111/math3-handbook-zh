---
title: Calderón-Zygmund 不等式
---

## 在 1 和 2 之间

我们对$p = 1$有弱界，对$p = 2$有界。介于两者之间的所有指数都可以由此得到。思路是再做一次切割：在每个高度$t$，$f$的大值归入$p = 1$，小值归入$p = 2$。

::: lemma lem:ecz-interpolation (由弱估计插值)
设$S$是从$L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$到$L^2(\mathbb{R}^n)$的线性映射，且
$$ \big| \{ |Sf| > t \} \big| \le \frac{C_1}{t} \lVert f \rVert_1 , \qquad \lVert Sf \rVert_2 \le C_2 \lVert f \rVert_2 \qquad \text{for all } f \text{ and } t > 0 . $$
设 $1 < p < 2$。则
$$ \lVert Sf \rVert_p^p \le \Big( \frac{2 C_1 \, p}{p - 1} + \frac{4 C_2^2 \, p}{2 - p} \Big) \lVert f \rVert_p^p \qquad \text{for all } f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n) . $$ {#eq:ecz-interpolation}
:::

::: proof
对$t > 0$，设$f = f_1 + f_2$，其中在$|f| > t$处$f_1 = f$，其他地方$f_1 = 0$。两部分都属于$L^1 \cap L^2$。当$|Sf| > t$时，$|S f_1|$和$|S f_2|$中有一个大于$\frac t2$。所以
$$ \big| \{ |Sf| > t \} \big| \le \frac{2 C_1}{t} \int_{\{ |f| > t \}} |f| \, dx + \frac{4 C_2^2}{t^2} \int_{\{ |f| \le t \}} f^2 \, dx . $$
乘以$p t^{p-1}$，并在$t > 0$上积分。由关于$|Sf|^p$的@prop:fub-layer-cake及变量替换，左边变为$\lVert Sf \rVert_p^p$。在右边交换积分次序：
$$ \lVert Sf \rVert_p^p \le 2 C_1 p \int |f| \int_0^{|f(x)|} t^{p-2} \, dt \, dx + 4 C_2^2 \, p \int f^2 \int_{|f(x)|}^\infty t^{p-3} \, dt \, dx . $$
内层积分是$\frac{|f|^{p-1}}{p-1}$和$\frac{|f|^{p-2}}{2-p}$，因为$1 < p < 2$。
:::

两个积分说明了为何端点不包含在内。在$p = 1$处，第一个积分在$t = 0$处发散。在$p = 2$处，第二个积分在无穷远处发散，尽管该处的界限是成立的。

## 2 的另一侧

对$p > 2$，我们使用对偶。算子$T$可以从积分的一个因子移到另一个因子。所以$L^{p'}$中的界给出$L^p$中的界，且常数相同。@fig:ecz-interpolation展示整个过程。

::: figure fig:ecz-interpolation {fig=n11-ecz-interpolation width=0.85}
指数在直线$\frac1p$上的情形。点$\frac1p = \frac12$是普朗歇尔定理，$\frac1p = 1$处只有弱界（空心圆）。插值给出两者之间的开区间。反射$\frac1p \mapsto 1 - \frac1p$是对偶。在$\frac1p = 0$处没有界。
:::

::: theorem thm:ecz-inequality (Calderón-Zygmund 不等式)
设$1 < p < \infty$。存在只依赖于$n$和$p$的常数$C$，使得
$$ \lVert Tf \rVert_p \le C \lVert f \rVert_p \qquad \text{for all } f \in L^p(\mathbb{R}^n) \cap L^2(\mathbb{R}^n) . $$ {#eq:ecz-operator-lp}
所以 $T$ 可以连续延拓到 $L^p(\mathbb{R}^n)$。对所有 $u \in W^{2,p}(\mathbb{R}^n)$，都成立 **Calderón-Zygmund 不等式**：
$$ \lVert D^2 u \rVert_p \le C \, \lVert \Delta u \rVert_p . $$ {#eq:ecz-inequality}
:::

::: proof
*$1 < p < 2$.* 对于$f \in L^1 \cap L^2$，这是@lem:ecz-interpolation与@thm:ecz-weak-bound和@prop:ecz-operator。对于$f \in L^p \cap L^2$，设$f_k = f$在$B_k$上，而$f_k = 0$在外部。那么$f_k \in L^1 \cap L^2$和$f_k \to f$在$L^p$及在$L^2$中。$T f_k$的一个子列几乎处处收敛到$Tf$，且Fatou引理给出@eq:ecz-operator-lp。

*$p > 2$.* 设 $f \in L^p \cap L^2$。对于 $g \in L^{p'} \cap L^2$
$$ \Big| \int (Tf) \, g \, dx \Big| = \Big| \int f \, (Tg) \, dx \Big| \le \lVert f \rVert_p \, \lVert Tg \rVert_{p'} \le C \lVert f \rVert_p \, \lVert g \rVert_{p'} . $$
所以$g \mapsto \int (Tf) g \, dx$可延拓为$L^{p'}(\mathbb{R}^n)$上的泛函，其范数至多为$C \lVert f \rVert_p$。由@thm:refl-lp-dual，它由函数$h \in L^p$给出，且$\lVert h \rVert_p \le C \lVert f \rVert_p$。由于对所有具有紧支集的有界$g$都有$\int (Tf - h) g \, dx = 0$，故几乎处处$Tf = h$。

*$u$的不等式.* 设$u \in C_c^\infty(\mathbb{R}^n)$。由@prop:ecz-operator得$\partial_{ij} u = -T_{ij}(\Delta u)$。对$i$和$j$求和。由@prop:esb-local-approximation，这些函数在$W^{2,p}(\mathbb{R}^n)$中稠密，且@eq:ecz-inequality的两边在该空间中连续。
:::

常数在两端都必须增大，原因见@prop:ecz-endpoint。对$n = 2$和$T_{12}$，最小常数是已知的（@sec:ecz-computing）。

::: example ex:ecz-disc (有界的右端项)
设$n = 2$和$u = \zeta \, xy \log r$，其中$\zeta \in C_c^\infty(B_1)$和$\zeta = 1$在$B_{1/2}$上。则$\Delta u$有界，因此对任意$p$都有$\Delta u \in L^p$。函数$u$属于$H^2(\mathbb{R}^2)$，所以$\partial_{ij} u = -T_{ij}(\Delta u)$。由@eq:ecz-operator-lp可知，对$2 \le p < \infty$，所有二阶导数都在$L^p$中，因此对任意$p < \infty$也成立，因为$u$具有紧支集。这与$\partial_{12} u = \log r + O(1)$相符，因为
$$ \int_{B_{1/2}} |\log r|^p \, dx = 2\pi \int_{\log 2}^\infty s^p e^{-2s} \, ds < \infty . $$
当$p$很大时，由斯蒂尔林公式，右边的$p$次方根接近$\frac{p}{2e}$。因此$\lVert \partial_{12} u \rVert_p$的增长相当于$p$的某个常数倍，$C$也必须如此。
:::

## 常系数

设$A_0$为一个常数对称矩阵，满足@eq:ewk-elliptic，其中常数为$a_0$和$a_1$。我们记$A_0 : D^2 u = \sum_{i,j} (A_0)_{ij} \, \partial_{ij} u$。通过线性变量替换，可将其化为拉普拉斯算子。设$R$为$A_0$的正平方根，并设$v(x) = u(Rx)$。则有$D^2 v(x) = R \, D^2 u(Rx) \, R$，且该矩阵的迹为$(A_0 : D^2 u)(Rx)$。因此，@eq:ecz-inequality对$v$给出
$$ \lVert D^2 u \rVert_p \le C_0 \, \lVert A_0 : D^2 u \rVert_p \qquad \text{for } u \in W^{2,p}(\mathbb{R}^n) , $$ {#eq:ecz-constant}
其中$C_0$仅依赖于$n$、$p$、$a_0$和$a_1$。变量替换引入的因子$\det R$出现在等式两边。

有一个半空间版本。设$\mathbb{R}^n_+ = \{ x_n > 0 \}$，且设$u \in W^{2,p}(\mathbb{R}^n_+)$的迹为$0$。

::: lemma lem:ecz-half-space (半空间)
设$1 < p < \infty$。设$u \in W^{2,p}(\mathbb{R}^n_+)$在某个有界集外为$0$，且在$\{ x_n = 0 \}$上的迹为$0$。则
$$ \lVert D^2 u \rVert_{L^p(\mathbb{R}^n_+)} \le C_0 \, \lVert A_0 : D^2 u \rVert_{L^p(\mathbb{R}^n_+)} , $$ {#eq:ecz-half-space}
其中$C_0$仅依赖于$n$、$p$、$a_0$和$a_1$。
:::

::: proof
*拉普拉斯算子。* 设$\tilde u(x', x_n) = u(x', x_n)$对于$x_n > 0$成立，且$\tilde u(x', x_n) = -u(x', -x_n)$对于$x_n < 0$成立。我们证明$\tilde u \in W^{2,p}(\mathbb{R}^n)$，并且$\Delta \tilde u$是$\Delta u$的奇延拓。则@eq:ecz-inequality对$\tilde u$给出结论，且$\mathbb{R}^n$上的所有范数都是$2^{1/p}$倍的$\mathbb{R}^n_+$上的范数。

若$w \in W^{1,p}(\mathbb{R}^n_+)$的迹为$0$，则其奇延拓$\tilde w$属于$W^{1,p}(\mathbb{R}^n)$。对$\varphi \in C_c^\infty(\mathbb{R}^n)$，在平面两侧用@cor:esb-green分部积分，积分区域为半球，这些半球在$\mathbb{R}^n_\pm$中包含$\varphi$的支集，并包含其边界。平面上的积分含有$w$的迹，因此为$0$。对$i < n$，导数$\partial_i \tilde w$是$\partial_i w$的奇延拓，而$\partial_n \tilde w$是$\partial_n w$的偶延拓。属于$W^{1,p}(\mathbb{R}^n_+)$的函数的偶延拓总属于$W^{1,p}(\mathbb{R}^n)$，因为平面上的两个积分相互抵消。

用于$w = u$。对于$i < n$，导数$\partial_i u$的迹$0$是：差商$D_i^h u$的迹$0$，且它们收敛到$\partial_i u$在$W^{1,p}(\mathbb{R}^n_+)$中。因此其奇延拓属于$W^{1,p}(\mathbb{R}^n)$。函数$\partial_n u$的偶延拓也存在。故得$\tilde u \in W^{2,p}(\mathbb{R}^n)$。二阶导数$\partial_{ii} \tilde u$带有$i < n$是奇函数。函数$\partial_{nn} \tilde u$是偶函数的导数，因此它也是奇函数。

*一般矩阵。* 取证明@lem:esc-half-decay中的线性映射$S$，满足$S A_0 S^T = I$，它把半空间映射到自身。对于$v$且$u(x) = v(Sx)$，有$D^2 u(x) = S^T D^2 v(Sx) \, S$和$(A_0 : D^2 u)(x) = \Delta v(Sx)$。现在对$v$使用第一部分。
:::

::: check chk:ecz-inequality
1. 设$S$满足@lem:ecz-interpolation的假设条件，且$C_1 = C_2 = 1$成立。你能得到关于$p = \frac32$的什么界？
2. 证明 $\lVert \Delta u \rVert_p \le C(n) \lVert D^2 u \rVert_p$。你得到 $p = 2$ 的常数是多少？
3. 设对某个$u \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$，有$\Delta u \in L^p$。是否可推出$D^2 u \in L^p$？试着用调和多项式。
4. 为何@lem:ecz-half-space的证明对这样的函数$u$失效：它在$0$附近具有迹$1$？
:::
