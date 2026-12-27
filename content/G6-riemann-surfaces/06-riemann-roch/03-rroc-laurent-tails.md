---
title: 洛朗尾项与第一形式
---

黎曼的计数从微分出发。第二种方法直接从极点出发：写出函数应有的洛朗尾项，并衡量找到该函数的障碍。

## 芽的族

亚纯函数在$p$处的芽，是定义在$p$的某个邻域上的亚纯函数；若两个这样的函数在$p$附近相等，就视为同一个芽。在以$p$为中心的坐标图$z$中，芽就是只有有限个负次幂项的收敛洛朗级数。它在$p$处有阶，其中$\operatorname{ord}_p 0 = \infty$。

设$\mathcal{M}(X)$是$X$上全体亚纯函数构成的域。设$\mathcal{R}$是全体族$r = (r_p)_{p \in X}$构成的集合，其中$r_p$是亚纯函数在$p$处的芽，并且除有限多个$p$外，$r_p$在$p$处全纯。不同点上的芽$r_p$之间彼此没有关系。族按点逐点相加和相乘，所以$\mathcal{R}$是一个环，也是一个复向量空间。函数$f \in \mathcal{M}(X)$只有有限个极点，所以它的芽构成一个族，我们也把它记作$f$。这样就有$\mathcal{M}(X) \subseteq \mathcal{R}$。对除子$D$，令
$$ \mathcal{R}(D) = \{ r \in \mathcal{R} : \operatorname{ord}_p r_p \geq - D(p) \text{ for each } p \in X \} . $$ {#eq:rroc-families-bounded}
然后 $\mathcal{R}(D) \cap \mathcal{M}(X) = L(D)$。较大的空间 $\mathcal{R}(D)$在每一点处提出相同的要求，但它不要求这些芽相互吻合。

::: definition def:rroc-laurent-tail (洛朗尾项除子)
设$D$是$X$上的除子。**$D$的洛朗尾项除子**是商空间$\mathcal{T}(D) = \mathcal{R}/\mathcal{R}(D)$中的一个元素。
:::

::: lean def:rroc-laurent-tail
:::

选择一个以每个$p$为中心的图表$z_p$。从芽$r_p$中去掉至少$-D(p)$阶的项，不会改变$r$的类。因此，$\mathcal{T}(D)$中的每一个元素都由一个唯一的有限和族给出。
$$ \sum_{j < - D(p)} c_{p, j} \, z_p^{\, j} , $$ {#eq:rroc-tail}
其中除有限多个外都是$0$（@fig:rroc-tails）。对于$D = 0$，这些是$r_p$的主部。对于$D(p) > 0$，极点的前几项不予记录，而对于$D(p) < 0$，正规部分的一些项也予以省略。

::: figure fig:rroc-tails {fig=g6-rroc-tails width=0.95}
$D = 2 p_1 - p_2$的洛朗尾除子。在$p_1$处记录$z^j$中满足$j < -2$的项，在$p_2$处记录满足$j < 1$的项，在其他每一点，如同在$p_3$处，记录满足$j < 0$的项。实心点表示该项被记录，空心点表示该项被舍去。
:::

## 一阶上同调

亚纯函数$f$以这些局部函数的尾部为其尾部。我们要问：哪些尾部能由这种函数产生？这就是紧致曲面上的米塔格-莱弗勒问题。在$\mathbb{C}$上，每种主部都来自一个函数（@thm:ent-mittag-leffler）。在$X$上则存在障碍。

::: definition def:rroc-h1 (一阶上同调)
$X$上**除子$D$的一阶上同调**是商空间
$$ H^1(D) = \mathcal{R}/(\mathcal{R}(D) + \mathcal{M}(X)) , $$ {#eq:rroc-h1}
也就是说，$\mathcal{T}(D)$模去亚纯函数的尾部。其维数，起初可能为无穷，记作$h^1(D)$。
:::

::: lean def:rroc-h1
:::

$r$在$H^1(D)$中的类是$0$当且仅当存在$f \in \mathcal{M}(X)$，使得对每个$p$都有$\operatorname{ord}_p(r_p - f) \geq - D(p)$。

::: example ex:rroc-h1-sphere (球面)
设$X = \mathbb{P}^1$。设$r \in \mathcal{R}$。在$\mathbb{C}$的各点处加上它的主部，并在$\infty$处加上一个多项式作为其主部。这些项之和是$f$，使得所有$r_p - f$都是全纯的。因此$H^1(0) = 0$。现在设$D = -2 [0]$。我们需要$r_0 - f$在$0$处至少具有$2$阶零点。函数$f$只在相差一个常数的意义下确定，所以我们可以得到$(r_0 - f)(0) = 0$。于是，$r_0 - f$中$z$的系数是一个关于$r$线性依赖的数。它恰好当$r \in \mathcal{R}(D) + \mathcal{M}(X)$时等于$0$。所以$h^1(-2 [0]) = 1$。由$r_0 = z$以及$p \neq 0$时的$r_p = 0$所构成的族给出一组基。
:::

## 两个除子

::: lemma lem:rroc-add-point (比较两个除子）{lean="none: 证明需要 l(D) is finite, which rests on the degree of a holomorphic map that Mathlib does not have"}
设$D \leq E$是$X$上的除子。自然映射$H^1(D) \to H^1(E)$是满射，并且它的核的维数为
$$ (\deg E - \deg D) - (l(E) - l(D)) . $$ {#eq:rroc-kernel}
所以$h^1(D)$是有限的当且仅当$h^1(E)$是，然后
$$ l(E) - h^1(E) - \deg E = l(D) - h^1(D) - \deg D . $$ {#eq:rroc-invariant}
:::

::: proof
由于$\mathcal{R}(D) \subseteq \mathcal{R}(E)$，该映射有定义且为满射。它的核是
$$ \frac{\mathcal{R}(E) + \mathcal{M}(X)}{\mathcal{R}(D) + \mathcal{M}(X)} \cong \frac{\mathcal{R}(E)}{\mathcal{R}(E) \cap (\mathcal{R}(D) + \mathcal{M}(X))} . $$
设$r = s + f$位于最后一个商空间中，其中$s \in \mathcal{R}(D)$且$f \in \mathcal{M}(X)$。那么$f = r - s \in \mathcal{R}(E) \cap \mathcal{M}(X) = L(E)$。因此这个空间是$\mathcal{R}(D) + L(E)$，而核是$\mathcal{R}(E)/\mathcal{R}(D)$模去$L(E)$的像所得的商空间。

$\mathcal{R}(E)/\mathcal{R}(D)$中的元素由$z_p^{\, j}$的系数给出，其中$-E(p) \leq j < -D(p)$。因此它的维数是$\sum_p (E(p) - D(p)) = \deg E - \deg D$。$L(E)$在其中的像是$L(E)/L(D)$，因为$L(E) \cap \mathcal{R}(D) = L(D)$。这就证明了@eq:rroc-kernel。其余部分由$h^1(D) = h^1(E) + \dim(\text{kernel})$得出。
:::

对于$E = D + p$，度之差是$1$。因此，添加一个点时，无论$D$是否有效，都恰好发生两种情况之一：要么$l$增加$1$而$h^1$不变，要么$l$不变而$h^1$减少$1$。新增一个极点，要么给出一个新的函数，要么它消除一个障碍（@fig:rroc-add-point）。

::: figure fig:rroc-add-point {fig=g6-rroc-add-point width=0.85}
从$n \infty$到$(n + 1) \infty$的步骤在$y^2 = x^5 - 1$上进行。轴上方的条形表示$l(n \infty)$，下方的条形表示$h^1(n \infty)$。每一步中恰好有一个发生变化：上方条形增加一个单位，或者下方条形减少一个单位。
:::

这个引理并没有说任何$h^1(D)$都是有限的。为此，我们需要一个已知其有限的除子。

## D 等于 0 的情形

对于$r \in \mathcal{R}$和$\omega \in \Omega(X)$，在$r_p$为全纯的每个$p$处，留数$\operatorname{Res}_p(r_p \omega)$为$0$。因此这些留数在$X$上的和是有限的。

::: proposition prop:rroc-h1-zero (0 的一阶上同调) {lean="none: the proof needs the residue theorem on a compact surface and differentials with given singularities, which Mathlib does not have"}
设$X$是亏格为$g$的紧黎曼面，设$r \in \mathcal{R}$。$r$在$H^1(0)$中的类是$0$，当且仅当
$$ \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) = 0 \qquad \text{for each } \omega \in \Omega(X) . $$ {#eq:rroc-mittag-leffler}
空间$H^1(0)$通过这一配对与$\Omega(X)$对偶，并且$h^1(0) = g$。
:::

::: proof
*第一步：从尾部到形式。* 设$S$是使$r_p$不全纯的有限点集。对$p \in S$，选取彼此不交的闭坐标圆盘$|z_p| \leq \delta$，使得$r_p$在其圆盘的邻域内是亚纯的，并且除$p$外没有极点。设$\chi_p$是$X$上的光滑函数，在$p$附近为$1$，在$p$的圆盘外为$0$。那么
$$ \rho = \sum_{p \in S} \chi_p \, r_p $$ {#eq:rroc-rho}
在$X \setminus S$上是光滑函数。在$p \in S$附近，它是$p$之外的全纯函数$r_p$，所以在那里$\bar\partial \rho = 0$成立。设$\eta$在$X \setminus S$上为$\bar\partial \rho$，在$S$上为$0$。这是$X$上的$(0, 1)$型光滑形式。

*第二步：$r$的类是$0$，当且仅当存在$X$上的光滑函数$F$，使$\eta = \bar\partial F$。* 假设对$p$中的每个点，$r_p - f$都全纯，并且$f \in \mathcal{M}(X)$。那么$f$在$S$之外全纯。函数$F = \rho - f$在$S$之外光滑，并且在$p \in S$附近为$r_p - f$，而它在$p$处全纯。因此$F$在$X$上光滑，并且$\bar\partial F = \eta$。反之，设$\eta = \bar\partial F$，并设$X \setminus S$上的$f = \rho - F$。在那里$\bar\partial f = 0$，所以$f$全纯。在$p \in S$附近，$\bar\partial F = \eta = 0$，所以$F$在那里全纯，并且$f = r_p - F$。因此$f \in \mathcal{M}(X)$，并且对每个$p$，$r_p - f$都是全纯的。

*第三步：积分。* 设$\omega \in \Omega(X)$，并设$X_\varepsilon$为$X$去掉开圆盘$|z_p| < \varepsilon$、$p \in S$ 后的部分，其中$\varepsilon$如此小，使得在它们上$\eta = 0$成立。在$X_\varepsilon$上，$d(\rho \, \omega) = \bar\partial \rho \wedge \omega$，因为$d \omega = 0$且$\partial \rho \wedge \omega = 0$。$X_\varepsilon$的边界由圆周$|z_p| = \varepsilon$组成；作为$X_\varepsilon$的边界，每一个都沿顺时针方向绕行。由斯托克斯定理（@eq:sdf-stokes）
$$ \int_X \eta \wedge \omega = \int_{\partial X_\varepsilon} \rho \, \omega = - \sum_{p \in S} \int_{|z_p| = \varepsilon} r_p \, \omega = - 2 \pi i \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) , $$ {#eq:rroc-residue-integral}
第三项中的圆圈逆时针方向运行。

*第四步：第一个结论。* 由@cor:hodg-dbar，对光滑的$F$，$\eta = \bar\partial F$成立当且仅当对所有的$\omega \in \Omega(X)$，$\int_X \eta \wedge \omega = 0$成立。结合第二、三步，这等价于@eq:rroc-mittag-leffler。

*第五步：对偶性。* 由第4步可知，将$r$的类映射到函数泛函$\omega \mapsto \sum_p \operatorname{Res}_p(r_p \, \omega)$的映射在$H^1(0)$到$\Omega(X)$的对偶空间中是良定义且单射的。如果它不是满射，则存在一个非零的$\omega \in \Omega(X)$，使得图像中的所有泛函在其上都为$0$。但设$p$为任意一点，$z$是以$p$为中心的局部坐标系，且$\omega = (a z^k + \cdots) \, dz$满足$a \neq 0$。具有$r_p = z^{-k - 1}$和$r_q = 0$的族在$q \neq p$处给出值$a \neq 0$。因此该映射是同构的，且$h^1(0) = \dim \Omega(X) = g$。
:::

这解决了主部的 Mittag-Leffler 问题，并履行了第3.6节的承诺。

::: corollary cor:rroc-mittag-leffler (紧致曲面上的主部) {lean="none: the proof uses that the first cohomology of the divisor 0 is zero, which needs the residue theorem on a compact surface that Mathlib does not have"}
在$X$的有限多个点$p_1, \dots, p_k$处给定主部，由$r_1, \dots, r_k$给出。在$X$上存在一个亚纯函数，它具有这些主部并且没有其他极点，当且仅当对每个$\omega \in \Omega(X)$都有$\sum_i \operatorname{Res}_{p_i}(r_i \, \omega) = 0$。这个函数在相差一个可加常数的意义下是唯一的。
:::

::: proof
在$p_i$处为$r_i$、在其他处为$0$的族，其类在$H^1(0)$中为$0$，当且仅当这样的函数存在。两个解的差在$X$上全纯，所以它是常数。
:::

所以，对主部而言，$g$的线性条件是必要且充分的。在$\mathbb{C}/\Lambda$上，对于$\omega = dz$：函数$r_i$在坐标$z$处的留数之和为$0$。

## 第一形式

::: theorem thm:rroc-first-form (黎曼-罗赫定理，第一形式) {lean="none: the proof uses that the first cohomology of the divisor 0 is zero, which needs the residue theorem on a compact surface that Mathlib does not have"}
设$D$是紧黎曼曲面$X$上的一个除子，且其亏格为$g$。则$h^1(D)$是有限的，且
$$ l(D) - h^1(D) = \deg D + 1 - g . $$ {#eq:rroc-first-form}
:::

::: proof
对于$D = 0$，由@prop:rroc-h1-zero我们有$l(0) - h^1(0) = 1 - g$。设$D$是任意除子，并设$E$是满足$E(p) = \max(D(p), 0)$的除子。那么$0 \leq E$且$D \leq E$。由引理@lem:rroc-add-point用于$0 \leq E$，$h^1(E)$是有限的，而且@eq:rroc-first-form对$E$成立。对$D \leq E$应用同一引理，$h^1(D)$是有限的，而且@eq:rroc-first-form对$D$成立。
:::

由于$h^1(D) \geq 0$，黎曼不等式@eq:rroc-riemann-inequality现在对每个除子$D$，无论有效与否，都成立。$l(D)$超出$\deg D + 1 - g$的部分是$h^1(D)$。它度量障碍。下一节用微分来计算它。

::: check chk:rroc-laurent-tails
1. 证明：对$\mathbb{P}^1$上的每个满足$\deg D \geq -1$的除子$D$，都有$H^1(D) = 0$。
2. 在$\mathbb{C}/\Lambda$上，设$r$在$0$处有芽$1/z$，在其他处为$0$。证明它在$H^1(0)$中的类不是$0$，而它在$H^1([0])$中的类是$0$。
3. 设 $D \leq E$ 和 $h^1(D) = 0$。证明 $h^1(E) = 0$ 和 $l(E) - l(D) = \deg E - \deg D$。
:::
