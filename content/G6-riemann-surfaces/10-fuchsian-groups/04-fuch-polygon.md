---
title: 庞加莱多边形定理
---

第 10.3 节从群出发，得到多边形。现在我们从一个多边形和一个边配对出发，问这个多边形是不是一块拼砖。只需检查被粘合在一起的顶点处的角度和。

## 顶点循环

设$P$是带有边配对$s \mapsto g_s$的紧致测地多边形。我们逆时针绕$P$一周。设$s$是从顶点$v$出发的边。由于$P$和$g_s P$位于$s'$的两侧，映射$g_s$反转方向，而$\sigma(v) = g_s(v)$是$s'$的终点顶点。所以$\sigma$是顶点的一个置换，它的循环称为$P$的*顶点循环*。它们是被粘合到同一点的顶点集合。

设$v_0$是一个顶点，$v_k = \sigma^k(v_0)$，设$s_k$是从$v_k$出发的边，并设$n$是循环的长度，所以$v_n = v_0$。令
$$ h_0 = 1 , \qquad h_k = g_{s_0}^{-1} g_{s_1}^{-1} \cdots g_{s_{k-1}}^{-1} . $$ {#eq:fuch-cycle}
于是$h_k v_k = v_0$。多边形$h_k P$和$h_{k+1} P$共用边$h_k s_k$，并位于该边的两侧。所以$P, h_1 P, h_2 P, \dots$按顺时针顺序环绕$v_0$，每一个紧挨着前一个（@fig:fuch-triangle）。从边$s_0$到边$h_n s_n = h_n s_0$，我们转过的角度等于$P$在$v_1, \dots, v_n$处的角度之和，即该循环的*角和*。所以$h_n$是绕$v_0$顺时针旋转角和。

## 定理

::: theorem thm:fuch-poincare-polygon (庞加莱多边形定理（紧致情形）) {lean="none: the proof needs a covering argument for the tiling by the images of the polygon, which Mathlib does not have"}
设$P$为一个紧致测地多边形，其边配对为$s \mapsto g_s$。对每个顶点循环，其角和为$\frac{2 \pi}{m}$，其中$m \geq 1$为整数。设$\Gamma$为由$g_s$生成的群。
1. $\Gamma$是 Fuchs 群，$P$是它的基本域，$H/\Gamma$是把$P$对每个$s$按$g_s$将$s$粘到$s'$上所得的空间。
2. 顶点$v$的稳定子$\Gamma_v$有$m$个元素，其中$\frac{2 \pi}{m}$是其循环的角和。$P$中不是顶点的每一点都有平凡稳定子。
3. $g_s$之间的所有关系都可由$g_{s'} = g_s^{-1}$以及关系$h_n^m = 1$推出，每个循环对应一个。
:::

::: proof
设$G$是一个群，每条边对应一个生成元，并满足第 3 部分的关系。这些关系在$\Gamma$中成立，因为$h_n$是转角为$\frac{2 \pi}{m}$的旋转。所以存在从$G$到$\Gamma$的满同态，且$G$通过它作用在$H$上。我们粘贴$P$的副本$\{ g \} \times P$，每个$g \in G$对应一个。设$Z$是$G \times P$（其中$G$离散）按由下列关系生成的等价关系所取的商：
$$ (g, x) \sim (g g_s^{-1}, g_s x) \qquad (x \in s) . $$ {#eq:fuch-gluing}
映射$\varphi(g, x) = gx$在$Z$上是良定义的。我们证明$\varphi \colon Z \to H$是一个同胚。

*圆盘*。我们断言：$Z$的每一点$z = [(g, x)]$都有一个邻域$N_\varepsilon(z)$，当$\varepsilon$充分小时，$\varphi$把它同胚地映到以$gx$为中心、半径为$\varepsilon$的圆盘$B(gx, \varepsilon)$上。由$G$的作用，我们可以取$g = 1$。如果$x$是$P$的内点，它的类只有一个元素。如果$x$在当前边的内部，类由$(1, x)$和$(g_s^{-1}, g_s x)$组成，我们粘合两个半圆盘。设$x = v_0$是一个顶点。该类由元素$(h_k, v_k)$、$k \geq 0$组成，其中$h_k$现在是$G$中的乘积@eq:fuch-cycle。我们有$v_{nm} = v_0$和$h_{nm} = h_n^m = 1$。对于$0 < k < nm$，我们有$(h_k, v_k) \neq (1, v_0)$。若$v_k \neq v_0$，这很明显；否则$k = nj$，且$h_n^j$的作用是转角为$\frac{2 \pi j}{m}$的旋转。所以该类有$nm$个元素。这$nm$个扇形$h_k (P \cap B(v_k, \varepsilon))$环绕$v_0$，每个沿一条半径与下一个粘合，角度之和为$m \cdot \frac{2 \pi}{m} = 2 \pi$。所以它们恰好拼成一个圆盘$B(v_0, \varepsilon)$。

*豪斯多夫*。设$z \neq z'$在$Z$中。如果$\varphi(z) \neq \varphi(z')$，不相交圆盘的原像把它们分开。如果$\varphi(z) = \varphi(z') = w$，取$\varepsilon$足够小，对两者都适用。$N_\varepsilon(z)$和$N_\varepsilon(z')$的公共点位于一个同时属于两者的副本$\{ g \} \times P$中。那么两个类都含有$(g, g^{-1} w)$，且$z = z'$。

*统一半径*。我们找出$r > 0$，使得$\varepsilon = r$对所有$z$都可用。对$x \in P$，设$\varepsilon_x$对$[(1, x)]$可用。如果$y \in P$且$d(x, y) < \frac{1}{2} \varepsilon_x$，那么$B(y, \frac{1}{2} \varepsilon_x)$在$N_{\varepsilon_x}$中的原像表明$\frac{1}{2} \varepsilon_x$对$[(1, y)]$可用。有限多个圆盘$B(x, \frac{1}{2} \varepsilon_x)$覆盖紧致的$P$。设$r$是其中最小的半径。

*覆盖。* 设$w \in H$且$U = B(w, \frac{r}{2})$。若$\varphi(z) \in U$，则$U \subset B(\varphi(z), r)$，且$N_r(z)$包含一个开集$V_z$，满足$z \in V_z$，使得$\varphi$同胚映射到$U$上。若$V_z$与$V_{z'}$相交，则二者相等，因为两个逆映射$U \to Z$在一个既开又闭且非空的集合上一致。为了证明是闭集，我们用到$Z$是豪斯多夫空间。所以$\varphi^{-1}(U)$是这样的层的不交并。若对某个$w$它是空的，则$U$中没有点属于像集。所以像集既开又闭，且$\varphi$是满射。所以$\varphi$是覆盖映射。

空间$Z$是连通的，因为$P$是连通的，且$g$和$g g_s^{-1}$的副本共用一条边。由于$H$是单连通的，$H$的恒等映射可以经过任意一点$z$（@cor:covr-simply-connected-lift）提升为$H \to Z$。其像集既开又闭，所以它是$Z$，且$\varphi$是同胚。

*结论。* 若$g \in G$作用为恒等，则对$P$的内点$x$有$\varphi(g, x) = \varphi(1, x)$，所以$(g, x) \sim (1, x)$且$g = 1$。于是$G = \Gamma$，这正是第3部分。集合$gP$覆盖$H$。若$x$是$P$的内点且$x = gy$，其中$y \in P$，则$(1, x) \sim (g, y)$，所以$g = 1$。因此$P$是基本域。特别地，对所有的$g \neq 1$，$gx$都在$x$的一个固定邻域之外，所以$\Gamma$是离散的。点$x \in P$的稳定子由满足$(g, x) \sim (1, x)$的$g$组成。上面的类给出第2部分。点$x$、$y$（属于$P$）在同一轨道中，当且仅当对某个$g$有$(1, x) \sim (g, y)$，即它们被粘合在一起。所以$P \to H/\Gamma$从粘合空间到$H/\Gamma$诱导出一个连续双射。粘合空间是紧致的。对每个 Fuchsian 群$\Gamma$，空间$H/\Gamma$是豪斯多夫空间：设$x$和$y$是不同轨道的点，$K$是一个闭圆盘，把二者都包含在其内部。由@thm:fuch-discrete，只有有限多个$gK$与$K$相交，且对所有的$g$有$gx \neq y$。所以$x$和$y$周围的小圆盘的轨道互不相交。所以该双射是同胚。
:::

这是**庞加莱多边形定理**的紧致情形[@poincare1882]。该定理也适用于顶点在无穷远的多边形，只要对每一个这样的顶点循环，@eq:fuch-cycle中的元素$h_n$是抛物型的。我们不加证明地陈述这一点[@beardon1983]，仅在注释中使用它。

::: figure fig:fuch-triangle {fig=g6-fuch-triangle width=1.0}
(a) 长度为$n = 2$、角度和为$\frac{2 \pi}{3}$的顶点循环。三个$P$的副本填满$v_0$周围的圆盘。(b) 用角度为$\frac{\pi}{2}$、$\frac{\pi}{3}$、$\frac{\pi}{7}$的三角形铺满圆盘。一个阴影三角形和一个白色相邻三角形合起来是群$\Delta(2, 3, 7)$的一个基本域。在一个角度为$\frac{\pi}{7}$的点周围，十四个三角形构成铺砌$\{ 7, 3 \}$的一个七边形。
:::

::: example ex:fuch-octagon-group (八边形群)
设$P$为@ex:fuch-octagon的八边形。由@prop:svk-surfaces可知，其粘合词将所有顶点合为一点，因此只有一个循环，角度和为$8 \cdot \frac{\pi}{4} = 2 \pi$，且$m = 1$。所以$P$的像铺满圆盘。群$\Gamma$没有椭圆元素，且$\mathbb{D}/\Gamma$是亏格为$2$的紧致曲面。由第3部分可知，唯一的关系是$h_8 = 1$，它具有@prop:svk-surfaces中$\pi_1(M_2)$的关系的形式。
:::

同样地，边数为$4g$、角度为$\frac{2 \pi}{4g}$的正多边形对每个亏格$g \geq 2$都给出一个曲面。

## 三角群

::: proposition prop:fuch-triangle-groups (三角群) {lean="none: the proof uses the polygon theorem of Poincaré and hyperbolic area, which Mathlib does not have"}
设$p, q, r \geq 2$为整数，且$\frac{1}{p} + \frac{1}{q} + \frac{1}{r} < 1$成立。存在一个测地三角形$ABC$，它在$A$、$B$、$C$处的角分别为$\frac{\pi}{p}$、$\frac{\pi}{q}$、$\frac{\pi}{r}$。设$x$和$y$分别为以$A$和$B$为中心、逆时针旋转$\frac{2 \pi}{p}$和$\frac{2 \pi}{q}$的旋转。由$x$和$y$生成的群$\Delta(p, q, r)$是 Fuchsian 群，满足关系$x^p = y^q = (xy)^r = 1$，其余关系都由此推出。该三角形及其关于$AB$的镜像构成一个基本域，其面积为$2 \pi \big( 1 - \frac{1}{p} - \frac{1}{q} - \frac{1}{r} \big)$。
:::

::: proof
将$A = 0$放在$\mathbb{D}$中，使一边在半径$[0, 1)$上，另一边在夹角为$\frac{\pi}{p}$的射线上。设$B$在$[0, 1)$上，并作过$B$的测地线，使它和$BA$的夹角为$\frac{\pi}{q}$。若$B$接近$0$，三角形很小，其面积趋于$0$，所以$C$处的角趋于$\pi - \frac{\pi}{p} - \frac{\pi}{q} > \frac{\pi}{r}$。若$B$接近单位圆，过$B$的测地线始终靠近点$1$，不与射线相交。所以当$B$远离$0$时，点$C$到达单位圆。在此之前，$C$处的角连续变化，并趋于$0$。所以它取到值$\frac{\pi}{r}$。

按逆时针方向标出$A$、$B$、$C$。设$C'$是$C$的镜像，设$P$为四边形$A C' B C$。它在$A$、$C'$、$B$、$C$处的角分别为$\frac{2 \pi}{p}$、$\frac{\pi}{r}$、$\frac{2 \pi}{q}$、$\frac{\pi}{r}$。它们都不超过$\pi$，所以$P$是凸的。映射$x$把边$AC'$映到$AC$，映射$y$把$BC$映到$BC'$。这是一个边配对，其循环为$\{ A \}$、$\{ B \}$和$\{ C, C' \}$，角度和分别为$\frac{2 \pi}{p}$、$\frac{2 \pi}{q}$和$\frac{2 \pi}{r}$。各循环的关系（差一个逆）为$x^p = 1$、$y^q = 1$和$(xy)^r = 1$，因为$y$把$C$映到$C'$，而$x$把$C'$映回$C$。现在应用@thm:fuch-poincare-polygon和@prop:fuch-triangle-area。
:::

群$\Delta(p, q, r)$是**三角群**。@fig:fuch-triangle(b) 显示了$(2, 3, 7)$。

::: check chk:fuch-polygon
1. 一个正方形，当相对边粘合时，只有一个顶点循环。为什么$H$中没有任何正方形在这一粘合方式与$m = 1$下满足该定理的条件？哪些角给出$m = 2$？
2. 对于哪些$n \geq 3$，角度为$\frac{2 \pi}{n}$的正七边形存在？
3. 求$\Delta(2, 4, 5)$的基本域的面积。
:::
