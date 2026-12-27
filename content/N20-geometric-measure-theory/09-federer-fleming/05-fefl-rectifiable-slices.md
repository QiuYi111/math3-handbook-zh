---
title: 由切片得到可求长性
---

由@prop:fefl-slices-whole，可求长电流的切片是整重数点的有限和。本节证明逆命题。它把关于$m$维集合的陈述转化为关于点的陈述。

::: theorem thm:fefl-rectifiable-slices (由切片得到可求长性) {lean="none: Mathlib has no currents and no rectifiable sets"}
设$T$是$\mathbb{R}^n$上紧支集、维数为$m \ge 1$的正规电流。假设对每个到$m$个坐标的坐标投影$\pi$和几乎每一个$y \in \mathbb{R}^m$，切片$T_y$都是整重数点的有限和。则$T$可求长。
:::

一个投影不够。@ex:curr-spread中流经正方形的流按坐标$x_2$的切片是$0$，但它按$x_1$的切片分布在若干线段上。零切片算作空和。对$m = n$，该定理说：若$u$几乎处处取整数值，则$[\![\mathbb{R}^n]\!] \llcorner u$可求长。

证明分为四步。切片上的点位于可数多个利普希茨图化集上。所以测度$\lVert T \rVert$集中在一个可求长集上。然后一次吹起给出$\vec{T}$的方向，切片给出重数。

## 这些点位于图上

::: lemma lem:fefl-graphs (切片上的点位于图上) {lean="none: Mathlib has no currents"}
设$T$和$\pi$如定理中所述。存在可数多个利普希茨映射$g_i \colon \mathbb{R}^m \to \mathbb{R}^n$，使得对几乎每一个$y$，和$T_y$中所有点都在$\bigcup_i g_i(\mathbb{R}^m)$中。
:::

::: proof
设$N$为@thm:fefl-slices-bv第三部分中的零测集，再添上使$T_y$不是整重数点有限和的那些$y$。取整数$\lambda \ge 1$、$q \ge 1$和$z \ne 0$，并令$\rho = \frac1q$。设$X(\lambda, \rho, z)$为使$y = \pi(x)$满足以下条件的点$x \in \mathbb{R}^n$的集合：

- $y \notin N$ 和 $M\nu(y) \le \lambda$；
- $T_y$在$x$处的重数为$z$，且$T_y$中所有其他点与$x$的距离至少为$\rho$。

由@lem:fefl-maximal，$M\nu(y) < \infty$几乎对所有$y$成立。因此，对于几乎所有的$y$，$T_y$中的所有点都包含在这些可数多个集合的并集中。

设$x, x' \in X(\lambda, \rho, z)$与$|x - x'| < \frac \rho2$，且设$y = \pi(x)$和$y' = \pi(x')$。用$\varphi(w) = \max \big( 0, \frac \rho2 - |w - x| \big)$检验切片。该函数的利普希茨常数为$1$，取值在$[0, 1]$内。在$T_y$中仅$x$这一点有效，因此$T_y(\varphi) = z \frac \rho2$。除$x'$外，$T_{y'}$中的所有点到$x'$的距离至少为$\rho$，故这些点位于$\varphi$的支撑集之外。所以$T_{y'}(\varphi) = z \big( \frac \rho2 - |x - x'| \big)$。现在@eq:fefl-slices-lipschitz给出
$$ |x - x'| \le |z| \, |x - x'| = |T_y(\varphi) - T_{y'}(\varphi)| \le 2 c \lambda \, |\pi(x) - \pi(x')| . $$ {#eq:fefl-graph}
将$X(\lambda, \rho, z)$切成可数多块，每块的直径都小于$\frac \rho2$。在每一块上，$\pi$是单射，其逆映射在$\mathbb{R}^m$的一个子集上是利普希茨的。由@thm:lipf-kirszbraun可知，它可延拓为$\mathbb{R}^m$上的利普希茨映射$g_i$。
:::

证明中并没有用到集合$X(\lambda, \rho, z)$是否可测。像集$g_i(\mathbb{R}^m)$是紧集的可数并，而下文只用到这些像集。

## 图上的电流

::: proof {of=thm:fefl-rectifiable-slices}
*第一步：集合。* 对一个多重指标$I$，设$W_I = \bigcup_i g_i(\mathbb{R}^m)$为@lem:fefl-graphs在投影到坐标$I$下的取值集合。设$A$是不与$W_I$相交的博雷尔集。则对几乎每个$y$有$T_y(A) = 0$，再由@eq:fefl-slice-measure得$T_I(A) = 0$。令$W$为所有$W_I$的并集。在$W$之外，所有测度$T_I = \langle dx^I, \vec{T} \rangle \, \lVert T \rVert$都是$0$。由于$\vec{T} \ne 0$几乎处处成立，故$\lVert T \rVert(\mathbb{R}^n \setminus W) = 0$。

集合$W$是可数多个测度有限的集合$\mathcal{H}^m$的并。由@thm:curr-absolute，$\lVert T \rVert$在满足$\mathcal{H}^m = 0$的集合上为$0$。于是 Radon–Nikodym 定理（@thm:radn-radon-nikodym）给出博雷尔函数$\theta \ge 0$，使得$\lVert T \rVert = \theta \, \mathcal{H}^m \llcorner W$。令$E$为$W$中满足$0 < \theta < \infty$的部分。这个集合是$m$可求长的，并且$\lVert T \rVert = \theta \, \mathcal{H}^m \llcorner E$。集合$E_k = \{ x \in E : \theta(x) > \frac1k \}$测度有限，它们的并是$E$。

*第二步：方向。* 固定$k$。我们断言$\vec{T}(x)$是近似切平面$V = T_xE_k$在$\mathcal{H}^m$-几乎处处的$x \in E_k$处的一个定向。在几乎每个这样的$x$处，平面$V$存在（@thm:rcfb-tangent），并且还有以下三条事实：

- $x$是关于测度$\mathcal{H}^m \llcorner E_k$（@cor:hcov-lebesgue-points）的$\theta \, \vec{T}$的一个勒贝格点；
- 由@thm:hcov-density-comparison的第1部分，测度$\lVert T \rVert \llcorner (\mathbb{R}^n \setminus E_k)$在$x$处的$m$维密度为$0$，因为$E_k$的这个测度为$0$；
- $\lVert \partial T \rVert$在$x$处的$m$维上密度有限。由同一定理，该密度不小于$t$的点集，其测度至多为$\frac1t \mathbf{M}(\partial T)$。

设$v \perp V$为单位向量，其对偶余矢为$v^\flat$，设$\alpha$为常数$(m-1)$余矢。取$\zeta \in C_c^\infty(B(0, 1))$满足$\int_V \zeta \, d\mathcal{H}^m = 1$。对于$r > 0$，令$w = \frac{z - x}{r}$和$f_r(z) = r \, \zeta(w) \, \langle v, w \rangle$。则$df_r = \zeta(w) \, v^\flat + \langle v, w \rangle \, d\zeta(w)$。由第三条事实
$$ r^{-m} \, |T(df_r \wedge \alpha)| = r^{-m} \, |\partial T(f_r \alpha)| \le c \, r \cdot r^{-m} \, \lVert \partial T \rVert( B(x, r) ) \to 0 \qquad (r \to 0) . $$
由前两条事实及@eq:rcfb-tangent，左边的极限为$\theta(x)$乘以以下数的绝对值
$$ \int_V \big\langle \big( \zeta \, v^\flat + \langle v, w \rangle \, d\zeta \big) \wedge \alpha , \, \vec{T}(x) \big\rangle \, d\mathcal{H}^m(w) = \langle v^\flat \wedge \alpha, \, \vec{T}(x) \rangle , $$ {#eq:fefl-direction}
因为$\langle v, w \rangle = 0$在$V$上成立。所以这个数对所有$v \perp V$和所有$\alpha$都是$0$。取一组标准正交基$e_1, \dots, e_n$，使$e_1, \dots, e_m \in V$。则当$K$含有大于$m$的指标时，$\vec{T}(x)$在$e_K$处的系数是$0$。因此$\vec{T}(x)$是$e_1 \wedge \dots \wedge e_m$的倍数，而$\lVert \vec{T}(x) \rVert = 1$使得这个因子为$\pm 1$。

由@cor:rcfb-locality可知，这些平面在不同的$k$下保持一致。因此$\tau = \vec{T}$是$E$的一个方向。

*第三步：重数。* 固定$k$和$I$，记投影为$\pi$。像@prop:fefl-slices-whole的证明那样，$E_k$上的余面积公式对每个博雷尔集$A \subset E_k$和每个博雷尔集$C \subset \mathbb{R}^m$给出
$$ \int_C T_y(A) \, dy = T_I(A \cap \pi^{-1}(C)) = \int_C \, \sum_{x \in A, \, \pi(x) = y} \operatorname{sgn} \langle dx^I, \tau(x) \rangle \, \theta(x) \, dy . $$
对可数多个集合$A = E_k \cap Q$使用此式，其中$Q$是有限个球心与半径均为有理数的球的并。对几乎每条$y$，两个测度$T_y \llcorner E_k$与$\sum \pm \theta(x) [\![x]\!]$在这些集合上都相等，因此二者相等。所以对每个满足$\langle dx^I, \tau(x) \rangle \ne 0$的$x \in E_k \cap \pi^{-1}(y)$，$\theta(x)$都是整数。

设$Z \subset E_k$是使$\theta$不为整数的集合。由余面积公式，$\int_Z |\langle dx^I, \tau \rangle| \, d\mathcal{H}^m$等于一个积分：在$y$上，对被积函数“$Z$中位于$y$上方的点的个数”积分。由同一公式，满足$\langle dx^I, \tau \rangle = 0$的点只出现在$y$的零测集上方。所以该积分为$0$。这对每个$I$成立，且$\sum_I \langle dx^I, \tau \rangle^2 = |\tau|^2 = 1$。因此$\mathcal{H}^m(Z) = 0$。于是$\theta$在$E$上几乎处处取值于$\{1, 2, 3, \dots\}$，而$T$是由$E$、$\theta$和$\tau$给出的可求长流。
:::

第二步没有用到整数值。它表明，位于可求长集上的法向流总是与该集合相切。整数值在其中两处是必需的：切片的点不能太多；以及在@eq:fefl-graph中，重数不能接近$0$。

::: check chk:fefl-rectifiable-slices
1. 设$T$为电流$[\![(0, y), (1, y)]\!]$在$0 \le y \le 1$上的平均值。证明中的哪一步失败了？
2. 设$T = \frac12 [\![S]\!]$为单位圆$S$。三步中的哪些结论仍然成立？
3. 在证明@lem:fefl-graphs时，为什么要在比较两个点之前先固定重数$z$？
:::
