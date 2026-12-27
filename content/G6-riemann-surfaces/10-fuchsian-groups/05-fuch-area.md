---
title: 面积与签名
---

基本多边形的角由椭圆点决定，而这些角又决定了面积。所以$H/\Gamma$的面积只依赖于几个整数。这给出一个最小面积，并由此得到 Hurwitz 界。

## 尖点与签名

::: definition def:fuch-cusp (尖点)
**Fuchsian 群$\Gamma$的尖点**是$\mathbb{R} \cup \{ \infty \}$中某个点，它$\Gamma$的一个抛物元素的不动点。
:::

::: lean def:fuch-cusp
:::

$\Gamma$的一个*基本多边形*是一个测地多边形$P$，其顶点可以在无穷远处，它是一个基本域，并且有一个由$\Gamma$中元素给出的边配对。例如，紧致的 Dirichlet 域就是这样的，由@thm:fuch-dirichlet可知。$F$模域也是，它有一个顶点在无穷远处，即尖点$\infty$。

给$P$添上它的无穷远顶点并粘合各边。由@prop:cw-word-surface，结果是一个闭曲面。每个$g_s$都会反转我们沿$P$绕行的方向，所以在$P$的词中，每个字母以每个指数各出现一次。因此由@thm:cw-classification，该曲面是$S^2$或某个$M_g$，它的亏格为$g$。设$v \in H$是$P$的一个顶点，其循环为$v_1, \dots, v_n$，并设$m = |\Gamma_v|$。如果我们像第10.4节那样沿边绕$v$一周，只会遇到满足$hP$的多边形，其中对某个$k$有$h v_k = v$。它们恰好填满$v$周围的一个圆盘一次，所以没有其他$hP$包含$v$。对每个$k$，这样的$h$有$m$个。所以该循环的角度和是$\frac{2 \pi}{m}$。

::: definition def:fuch-signature (签名) {lean="none: the definition uses the genus of the quotient surface, which Mathlib does not have"}
设$\Gamma$有基本多边形$P$。**Fuchsian 群$\Gamma$的签名**是$(g; m_1, \dots, m_r; s)$，其中$g$是上述闭曲面的亏格。$m_i$是$H$中顶点循环对应的数$|\Gamma_v| \geq 2$，$s$是无穷远顶点循环的个数。若$s = 0$，我们记为$(g; m_1, \dots, m_r)$。
:::

$m_i$是$H/\Gamma$中椭圆点的阶。若$P$是紧致的，则闭曲面是$H/\Gamma$，如@thm:fuch-poincare-polygon的证明中那样。一般情形下，它是$H/\Gamma$再加上$s$个点，每个尖点轨道对应一个点。我们不加证明地陈述这一点，并且不使用它。所以签名属于$\Gamma$，而不属于$P$。

## 面积

::: theorem thm:fuch-area (Fuchsian 群的面积) {lean="none: Mathlib has no hyperbolic area of a fundamental domain"}
设$\Gamma$是 Fuchsian 群。
1. $\Gamma$的两个基本域，若边界面积均为$0$，则它们面积相同。对于$\Gamma$中指数为$n$的子群，这个面积是$n$倍。
2. 若$\Gamma$有基本多边形且签名为$(g; m_1, \dots, m_r; s)$，这个面积是
$$ 2 \pi \Big( 2g - 2 + s + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:fuch-area}
3. 一个亏格为$g \geq 2$的紧黎曼面具有双曲面积$2 \pi (2g - 2)$。
:::

::: proof
1. 设$A$和$B$为两个基本域。由@thm:fuch-discrete，$\Gamma$是可数的。集合$A \cap gB$覆盖$A$，且其两两重叠的部分面积为$0$；对$B \cap g^{-1} A = g^{-1}(A \cap gB)$也一样。自同构保持面积（@prop:unfm-area）。所以两个面积都等于$\sum_g \operatorname{area}(A \cap gB)$。若$h_1, \dots, h_n$表示子群$\Gamma'$的陪集$\Gamma' h_i$，则$h_1 A \cup \dots \cup h_n A$是$\Gamma'$的基本域。
2. 设$P$有$2k$条边，$H$中有$V$个顶点循环。闭曲面有$V + s$个顶点、$k$条边和一个面，所以$V + s - k + 1 = 2 - 2g$。角度和为$\frac{2 \pi}{m}$，其中对不计入签名的循环取$m = 1$，对无穷远处的顶点取$0$。由@cor:fuch-polygon-area，面积为
$$ (2k - 2) \pi - \sum \frac{2 \pi}{m} = 2 \pi \Big( k - 1 - V + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) , $$
以及$k - 1 - V = 2g - 2 + s$。
3. 该曲面是$H/\Gamma$，其中$\Gamma$是 Fuchs 群且不含椭圆元素。由@thm:fuch-dirichlet可知，狄利克雷域是紧的。其内部等距映射到一个补集面积为$0$的集合上。该符号对应的闭曲面就是$H/\Gamma$本身，因此其亏格为$g$，且$s = r = 0$。
:::

这证明了第9.7节预告的公式。对于模群，$F$在$i$处的角为$0$、$\frac{\pi}{3}$、$\frac{\pi}{3}$和$\pi$。它的面积是$2 \pi - \frac{5 \pi}{3} = \frac{\pi}{3}$。循环为$\{ \infty \}$、$\{ i \}$和$\{ \rho, \rho + 1 \}$，因此$k = 2$、$g = 0$，其符号为$(0; 2, 3; 1)$。Fuchs 群不一定有基本多边形，例如平凡群。西格尔证明了有限面积的狄利克雷域只有有限条边[@siegel1945]。我们不用这个结论。

::: proposition prop:fuch-least-area (最小面积) {lean="none: the proof uses the area formula for a Fuchsian group, which needs hyperbolic area that Mathlib does not have"}
设$\Gamma$有一个面积为$A$的基本多边形。则$A \geq \frac{\pi}{21}$，等号成立恰好对应符号$(0; 2, 3, 7)$，且$\Delta(2, 3, 7)$具有此符号。若$s \geq 1$，则$A \geq \frac{\pi}{3}$，等号成立恰好对应模群的符号$(0; 2, 3; 1)$。
:::

::: proof
若$s = 0$，则$\frac{A}{2 \pi} = 2g - 2 + \sum (1 - \frac{1}{m_i}) > 0$。@thm:brc-hurwitz-bound的证明表明：这种形式的正数，当整数$g \geq 0$和$m_i \geq 2$时，至少为$\frac{1}{42}$，等号成立恰好对应$(0; 2, 3, 7)$。由@prop:fuch-triangle-groups可知，群$\Delta(2, 3, 7)$有一个基本多边形，边数为$k = 2$，顶点数为$V = 3$，因此$g = 0$，其角和给出$m_i = 2, 3, 7$。

设$s \geq 1$。若$g \geq 1$或$s \geq 3$，则$\frac{A}{2 \pi} \geq 1$。若$g = 0$且$s = 2$，则$\frac{A}{2 \pi} = \sum (1 - \frac{1}{m_i}) \geq \frac{1}{2}$，因为和为正。设$g = 0$和$s = 1$，所以$\frac{A}{2 \pi} = - 1 + \sum (1 - \frac{1}{m_i})$。由于这是正数，$r \geq 2$。对于$r \geq 3$，它至少为$\frac{1}{2}$。对于$r = 2$，它等于$1 - \frac{1}{m_1} - \frac{1}{m_2}$，而$m_1 = m_2 = 2$的情况已排除。所以它至少为$1 - \frac{1}{2} - \frac{1}{3} = \frac{1}{6}$，仅当$2$和$3$时取等。
:::

## 再谈 Hurwitz 界

第2.7节证明了紧黎曼面的亏格为$g \geq 2$时，其有限自同构群至多有$84(g - 1)$个元素。现在我们证明整个自同构群总是有限的，因此该上界适用于它。

::: proposition prop:fuch-hurwitz-area (紧黎曼曲面的自同构) {lean="none: the proof uses the Hurwitz bound and the area of a Fuchsian group, which Mathlib does not have"}
设$X$为一个亏格为$g \geq 2$的紧黎曼面。则$\operatorname{Aut}(X)$是有限的，至多有$84(g - 1)$个元素。
:::

::: proof
设$X = H/\Gamma$如@thm:unfm-quotients。由其证明的第3部分，$X$的每个自同构都提升为$H$的一个自同构$h$，满足$h \Gamma h^{-1} = \Gamma$，而每个这样的$h$都给出$X$的一个自同构。它恰好当$h \in \Gamma$时是恒等映射。所以$\operatorname{Aut}(X) \cong N/\Gamma$，其中$N = \{ h : h \Gamma h^{-1} = \Gamma \}$。

*$N$是离散的。* 否则存在$h_n \in N$、$h_n \neq 1$，使$h_n \to 1$。群$\Gamma \cong \pi_1(X)$不是阿贝尔群（@exr:svk-genus-onto-free），所以存在$\gamma_1, \gamma_2 \in \Gamma$使$\gamma_1 \gamma_2 \neq \gamma_2 \gamma_1$。离散群$\Gamma$的元素$h_n \gamma_j h_n^{-1}$收敛到$\gamma_j$。所以当$n$充分大时，它们等于$\gamma_j$，且$\gamma_1$、$\gamma_2$都与同一个$h = h_n \neq 1$可交换。我们证明所有与$h$可交换的元素彼此都可交换，这是矛盾。我们用@prop:fuch-trace-types的标准形式。若$h$是椭圆型，则该元素固定同一个点$p$，所以是绕$p$的旋转。若$h(z) = z \pm 1$，它固定$\infty$，是平移。若$h(z) = \lambda z$，它保持$\{ 0, \infty \}$，而映射$- \mu/z$不与$h$可交换，所以是$\mu z$。

*面积。* 设$E$是$N$以$p$为中心的狄利克雷域。它包含于$\Gamma$的紧狄利克雷域$D_p$中。所以$E$是$N$的基本多边形，面积为$A \geq \frac{\pi}{21}$。若$h_1, \dots, h_n$位于不同的陪集$\Gamma h_i$中，则这些集合$h_i E$的内部映射为$X$中互不相交的集合。所以$n A \leq 2 \pi (2g - 2)$，并且
$$ |\operatorname{Aut}(X)| = |N/\Gamma| \leq \frac{4 \pi (g - 1)}{\pi/21} = 84 (g - 1) . $$
:::

::: example ex:fuch-genus-three (一个有168个自同构的曲面)
设$\bar{S}$和$\bar{T}$分别是$S$和$T$在$\operatorname{PSL}(2, \mathbb{F}_7)$中的像。则$\bar{S}^2 = 1$、$(\bar{S} \bar{T})^3 = 1$和$\bar{T}^7 = 1$成立。$\bar{S}$与$\bar{S} \bar{T}$的乘积是$\bar{T}$。因此，由@prop:fuch-triangle-groups中的关系可知，存在从$\Delta(2, 3, 7)$到$\operatorname{PSL}(2, \mathbb{F}_7)$的满同态，其核为$x \mapsto \bar{S}$和$y \mapsto \bar{S} \bar{T}$。设$\Gamma$为其核。由@thm:fuch-poincare-polygon的第2部分可知，$\Delta(2, 3, 7)$中的椭圆元素与$x$的某次幂、$y$或$xy$共轭，且这些元素的像具有相同的阶数$2$、$3$、$7$。因此，$\Gamma$中没有椭圆元素。它具有指数$168$，所以$X = H/\Gamma$是紧致的，面积为$168 \cdot \frac{\pi}{21} = 8 \pi$。因此，$X$的亏格为$3$，达到了界$84 \cdot 2 = 168$。它由$336$个三角形构成，即由$24$个七边形（@fig:fuch-klein）构成。已知$X$是克莱因四次曲面[@klein1879；@elkies1999]。我们不证明这一点。
:::

::: check chk:fuch-area
1. 求符号$(1; 2)$的面积，并证明符号$(0; m_1, m_2)$不可能出现。
2. 假设紧曲面$X$的亏格为$2$，有一个阶为素数$p$且无不动点的自同构$\neq 1$。证明这种情况不可能发生。
3. 模域的面积是$\frac{\pi}{3}$。求$\Gamma(7)$的一个基本域的面积。
:::
