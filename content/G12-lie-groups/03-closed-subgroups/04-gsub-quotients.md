---
title: 陪集空间
---

设$H$是李群$G$的子群，设$\pi \colon G \to G/H$、$\pi(g) = gH$是到陪集集合的映射。我们给$G/H$赋予商拓扑：集合$V \subseteq G/H$是开集，当且仅当$\pi^{-1}(V)$是开集。那么$\pi$是开映射。事实上，若$U \subseteq G$是开集，则$\pi^{-1}(\pi(U)) = UH$是一族开集$Uh$的并。

::: example ex:gsub-rq (一个不是豪斯多夫空间的商空间)
设$G = \mathbb{R}$，并设$H = \mathbb{Q}$。$\mathbb{R}/\mathbb{Q}$的非空开集$V$的原像包含一个区间。这个原像是若干陪集$x + \mathbb{Q}$的并，每个陪集都与该区间相交。因此$V$就是整个空间。两个不同的点没有不相交的邻域，$\mathbb{R}/\mathbb{Q}$不是豪斯多夫空间。它的点数与$\mathbb{R}$一样多。
:::

## 定理

::: theorem thm:gsub-quotient (商流形) {lean="none: Mathlib has no smooth structure on the quotient G/H"}
设$H$是李群$G$的一个闭子群。

1. $G/H$是豪斯多夫空间，并且恰有一个光滑结构使$\pi \colon G \to G/H$成为淹没。它的维数是$\dim G - \dim H$。
2. 作用$G \times G/H \to G/H$，$(g, xH) \mapsto gxH$，是光滑且传递的。
3. $d\pi_e$是满射，其核为$\mathfrak{h}$。因此$T_{eH}(G/H) = \mathfrak{g}/\mathfrak{h}$。
:::

::: proof
*拓扑。* $G$的可数基的像构成$G/H$的可数基，因为$\pi$是开映射。设$xH \ne yH$。集合$\{ (a, b) \in G \times G : a^{-1}b \in H \}$是闭的，因为$H$是闭的，而$(x, y)$不在其中。因此存在开集$A \ni x$和$B \ni y$，使得对$a \in A$中的$a^{-1}b \notin H$、$b \in B$均成立。于是$\pi(A)$和$\pi(B)$是开集且不相交。

*切片。* 取@thm:gsub-closed-subgroup的证明中的$\mathfrak{m}$、$\Phi$和$W$。于是$\Phi(Y, X) = \exp Y\exp X$是$U_{\mathfrak{m}} \times U_{\mathfrak{h}}$到$W$的微分同胚，并且$H \cap W = \exp U_{\mathfrak{h}}$。设$V \subseteq U_{\mathfrak{m}}$是以$0$为心的球，它小到使$\exp(-Y')\exp Y \in W$对$Y, Y' \in V$成立。我们断言
$$ \Psi \colon V \times H \to G , \qquad \Psi(Y, h) = (\exp Y)h $$ {#eq:gsub-tube}
是映射到$G$的一个开集上的微分同胚。

它是单射。设$(\exp Y)h = (\exp Y')h'$。则$\exp(-Y')\exp Y = h'h^{-1}$在$H \cap W$中，因此它等于$\exp X$，其中取$X \in U_{\mathfrak{h}}$。由此得$\Phi(Y, 0) = \exp Y = \exp Y'\exp X = \Phi(Y', X)$。由于$\Phi$是单射，$Y = Y'$且$X = 0$，进而$h = h'$。映射$\Psi$在点$(Y, e)$处的微分是可逆的，因为在那里$\Psi$在坐标$h = \exp X$下为$\Phi$。由于$\Psi(Y, hh') = \Psi(Y, h)h'$，它在所有点处都可逆。微分处处可逆的单射映射是到开集上的微分同胚。

*坐标卡。* 对$g \in G$，令$\varphi_g \colon V \to G/H$，$\varphi_g(Y) = g(\exp Y)H$。它是连续的。它是单射，因为$\Psi$是单射。若$V' \subseteq V$是开集，则$\varphi_g(V') = \pi(g\Psi(V' \times H))$是开集。所以$\varphi_g$是从$N_g$上某个开集到其自身的同胚，且该开集包含$gH$。对$x \in \pi^{-1}(N_g) = g\Psi(V \times H)$，令$\sigma_g(x) \in V$为$\Psi^{-1}(g^{-1}x)$的第一个分量。这是光滑映射，并且
$$ \varphi_g^{-1}(xH) = \sigma_g(x) . $$ {#eq:gsub-chart}
坐标变换为$\varphi_{g'}^{-1}\varphi_g(Y) = \sigma_{g'}(g\exp Y)$，是光滑的。坐标系$\varphi_g^{-1}$构成一个维度为$\dim \mathfrak{m} = \dim G - \dim H$的光滑流形结构。在这些坐标系中，$\pi$等于$\sigma_g$，即一个微分同胚后接一个投影。因此，$\pi$是一个子浸入。

*唯一性。*设$\pi$对两种光滑结构都是淹没。从第一种结构到第二种结构的恒等映射，与$\pi$复合，得多$\pi$，它是光滑的。因此由@cor:sie-characteristic，恒等映射是光滑的。其逆映射也同样如此。

*第二、三部分。* 映射$\mathrm{id} \times \pi \colon G \times G \to G \times G/H$是满淹没。与它复合的作用是$(g, x) \mapsto \pi(gx)$，是光滑的。因此由@cor:sie-characteristic可知该作用是光滑的。它是传递的，因为$g(eH) = gH$。最后，$d\pi_e$是满射，并且它在$\mathfrak{h}$上为$0$，因为$\pi$在$H$上是常数。由维数可知其核是$\mathfrak{h}$。
:::

流形$G/H$称为**李群的陪集空间**。集合$\exp V$是横截于陪集的一个切片（@fig:gsub-slice）。它必须很小。在图中，一条横截$H$且长于$1/\sqrt{13}$的线段会与某个陪集相交两次。从$G/H$到流形的映射$f$是光滑的，当且仅当$f \circ \pi$在$G$上是光滑的，依据@cor:sie-characteristic。

::: figure fig:gsub-slice {fig=g12-gsub-slice width=1.0}
$G = T^2$和$H = L_{2/3}$的一个切片。（a）切片$\exp V$是粗线段。它在$H$附近与每个陪集相交一次，因此$V \times H$是环面上的一个带。（b）在$G/H$（一个圆）中，每个陪集是一个点，切片是一条弧。它是关于点$eH$的坐标图。
:::

## 商群

::: corollary cor:gsub-quotient-group (商群与同态) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
设$G$为李群，$N$为闭合的正规子群。

1. $G/N$是一个李群。$N$的李代数$\mathfrak{n}$是$\mathfrak{g}$的一个理想，$G/N$的李代数是$\mathfrak{g}/\mathfrak{n}$。
2. 设$F \colon G \to G'$是李群同态。则$G/\ker F$同构于像$F(G)$，它是$G'$的李子群。若$F$是满射，且$G$有可数基，则$G/\ker F \cong G'$。
3. 设$H$是闭子群，且具有可数基，使得$HN$为闭集。则$H/(H \cap N) \cong HN/N$。
4. 设$M \supseteq N$是$G$的一个闭正规子群，其中$G$具有可数基。则$(G/N)/(M/N) \cong G/M$。
:::

::: proof
1\. 与满浸没$\pi \times \pi$复合的乘积$G/N$是$(x, y) \mapsto \pi(xy)$，它是光滑的。所以由@cor:sie-characteristic，该乘积是光滑的，逆映射同理。现在$\pi$是李群同态，且$d\pi_e$是李代数同态。它是满射，核为$\mathfrak{n}$，所以$\mathfrak{n}$是理想，且$\mathfrak{g}/\mathfrak{n}$是$G/N$的李代数。

2\. 设$N = \ker F$，它是闭集。映射$\bar F \colon G/N \to G'$，$gN \mapsto F(g)$，是良定义且单射的，且$\bar F \circ \pi = F$是光滑的。因此$\bar F$是李群的单射同态，其像是李子群。若$F$是满射，则$\bar F$是双射，且@cor:gliea-bijective适用。

3．群$HN$是闭的，因此它是李群，带有闭正规子群$N$。$HN/N$中的每个陪集都具有形式$hN$。所以同态$H \to HN/N$，$h \mapsto hN$，是满射。其核为$H \cap N$。利用第2部分。

4\. 同态$G/N \to G/M$，$gN \mapsto gM$，是光滑且满射的，核为$M/N$。利用第2部分。
:::

::: example ex:gsub-quotients (三个商)
同态 $t \mapsto e^{2\pi it}$ 给出 $\mathbb{R}/\mathbb{Z} \cong U(1)$。行列式 $U(n) \to U(1)$ 给出 $U(n)/SU(n) \cong U(1)$。从 $SU(2)$ 到 $SO(3)$ 的同态 @thm:lgp-su2-so3 给出 $SU(2)/\{\pm I\} \cong SO(3)$。
:::

::: pitfall pit:gsub-hn
在第3部分中，集合$HN$不必是闭集。在$\mathbb{R}$中，令$H = \mathbb{Z}$和$N = \sqrt 2 \, \mathbb{Z}$。两者都是闭集，但$H + N$是稠密且可数的。如果$H$和$N$中的一个为紧集，则$HN$是闭集。
:::

::: check chk:gsub-quotients
1. $GL(n, \mathbb{R})/SL(n, \mathbb{R})$的点和维度是什么？说出这个群的名称。
2. 设$H$在$G$中是开集。描述流形$G/H$。
3. 哪个同态表明$\mathbb{C}^*/\{ z : |z| = 1 \}$与$\mathbb{R}_{>0}$同构？
:::
