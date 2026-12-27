---
title: 边界点
---

## 霍普夫引理

设 $u$ 在 $U$ 上是调和的且不是常数，并且它在 $\bar U$ 上的最大值在某边界点 $z$ 处取得。当我们从 $z$ 向 $U$ 移动时，函数值减小。所以它在 $\nu$ 方向上的导数至少为 $0$。霍普夫引理说，它实际上是正的。

::: theorem thm:plp-hopf (霍普夫边界点引理) {lean="none: Mathlib has no Hopf boundary point lemma and no interior ball condition"}
设$B = B(c, R)$，设$z \in \partial B$，设$\nu = (z - c)/R$。设$u$在$B$上属于类$C^2$，并在$B \cup \{z\}$上连续，且在$B$上满足$\Delta u \ge 0$。
$$ u(x) < u(z) \quad \text{for all } x \in B . $$
然后
$$ \liminf_{t \to 0^+} \frac{u(z) - u(z - t\nu)}{t} > 0 . $$ {#eq:plp-hopf}
具体来说，如果 $u$ 从内部沿外法向的导数为 $\partial_\nu u(z)$，那么它是正的。
:::

::: proof
证明分三步。先把球缩小，使得 $u$ 可以连续延拓到整个球面。在球壳上构造函数 $v$，它在外球面上取值为 $0$，满足 $\Delta v > 0$，并且向外减小，减小速率是正的。然后把 $u - u(z)$ 与 $-v$ 的倍数作比较。

*第 1 步。* 以$\frac12(c + z)$为球心、半径为$\frac{R}{2}$的球，其边界包含$z$，且具有相同的$\nu$。它的闭包包含在$B \cup \{z\}$中。因此，我们可以用这个球替换$B$。于是$u$在$\bar B$上连续，并且在$\bar B$上除了$z$之外处处满足$u < u(z)$。我们再将新的半径记作$R$，并把球心移到$0$。

*步骤2.* 设 $A = \{ x : \frac{R}{2} < |x| < R \}$，并对 $\alpha > 0$设
$$ v(x) = e^{-\alpha |x|^2} - e^{-\alpha R^2} . $$ {#eq:plp-barrier}
则$v = 0$在$|x| = R$上成立，且$v > 0$在$A$上成立。由$\partial v/\partial x_j = -2\alpha x_j e^{-\alpha |x|^2}$得
$$ \Delta v = e^{-\alpha |x|^2} \big( 4\alpha^2 |x|^2 - 2n\alpha \big) . $$
在$A$上有$4\alpha^2 |x|^2 \ge \alpha^2 R^2$。所以当$\alpha = 4n/R^2$时，括号中的值至少为$\alpha (\alpha R^2 - 2n) = 2n\alpha > 0$，且$\Delta v > 0$在$A$上成立。

*第3步.* 球面 $|x| = \frac{R}{2}$ 是紧致的，且 $u < u(z)$ 在其上成立。因此存在一个 $m > 0$，在该球面上满足 $u \le u(z) - m$。选取 $\eta > 0$ 足够小，使得 $\eta v \le m$ 在此球面上成立，且令
$$ w = u - u(z) + \eta v $$
在$\bar A$上。在内球面上$w \le -m + m = 0$。在外球面上$v = 0$且$w = u - u(z) \le 0$。进一步，$\Delta w \ge \eta \Delta v > 0$在$A$上成立。由@lem:plp-weak-maximum，$w \le 0$在$A$上成立。当$t > 0$很小时，在点$z - t\nu \in A$处得到
$$ \frac{u(z) - u(z - t\nu)}{t} \ge \eta \, \frac{v(z - t\nu)}{t} \longrightarrow -\eta \, \partial_\nu v(z) = 2\eta \alpha R e^{-\alpha R^2} > 0 \qquad (t \to 0^+) . $$
所以下极限至少为$2 \eta \alpha R e^{-\alpha R^2}$。
:::

这就是**霍普夫边界点引理**，@fig:plp-hopf给出了它的证明。像$v$这样，在边界点附近控制另一个函数，用来控制另一个函数的函数，称为障碍函数。第四章还会用到障碍函数。环是必要的：在球的中心处$\Delta v = -2n\alpha < 0$。

::: figure fig:plp-hopf {fig=n9-plp-hopf width=0.95}
霍普夫引理的证明。(a) 半径为 $\frac{R}{2}$ 和 $R$ 的球面之间的环带 $A$，以及具有法向量 $\nu$ 的边界点 $z$。(b) 沿指向 $z$ 的半径，在平面中对于 $u = x_1$，且 $R = 1$：$u - u(z)$ 的图像位于 $-\eta v$ 下方，后者以正斜率到达 $z$。这里 $\alpha = 4.5$ 和 $\eta = 1.59$。每个 $\alpha > 4$ 都在这个环带上得到 $\Delta v > 0$，因此这个较小的值也适用。
:::

::: example ex:plp-hopf-hypotheses (这些假设的作用)
对于单位球上的$u = x_1$，$z = (1, 0, \dots, 0)$是最大值点，且$\partial_\nu u(z) = 1$。对于同一球上的函数$u = -(1 - x_1)^2$，在$z$处的导数为$0$，尽管在内部有$u < u(z)$。该引理不适用，因为$\Delta u = -2 < 0$。在$U$的一个角处，不存在位于$U$内且与该角相切的球。在这样的角处，调和函数可以取得最大值，而其导数为$0$（@exr:plp-corner）。
:::

## 诺伊曼问题

::: definition def:plp-neumann (诺伊曼问题)
设$U$是有界开集，边界为$C^1$类。**拉普拉斯方程的诺伊曼问题**：在$U$上给定数据$f$，在$\partial U$上给定数据$h$，求$u$，使得
$$ -\Delta u = f \ \text{ on } U , \qquad \partial_\nu u = h \ \text{ on } \partial U . $$ {#eq:plp-neumann}
这里$u$在$U$上属于$C^2$类，且直到边界属于$C^1$类：$u$及其一阶导数可连续延拓到$\bar U$。导数$\partial_\nu u$就是延拓后的梯度下的导数，即$\nabla u \cdot \nu$。
:::

::: lean def:plp-neumann
:::

对于稳定温度，$h = 0$表示边界不允许热量通过。如果$u$是解，那么对每个常数$C$，$u + C$也是解。而且数据必须相容。如果$\partial U$是光滑的，且$u$光滑到边，则散度定理给出$\int_{\partial U} h \, dS = -\int_U f \, dx$（@ex:pcl-neumann给出$f = 0$的情形）。是否存在彼此相差超过一个常数的解？

如果存在球$B \subseteq U$满足$z \in \partial B$，我们就说$U$在$z \in \partial U$处有内切球。若$\partial U$属于$C^1$类，则$\partial B$与$\partial U$在$z$处的切平面一致。因此，$B$与$U$在$z$处的外法向量也一致。$C^2$类边界在每个点处都有内切球[@gilbargtrudinger2001，第3.2节]。

::: corollary cor:plp-neumann (在相差一个常数的意义下唯一) {lean="none: needs the Green identities on a domain with a normal derivative, which Mathlib does not have"}
设$U$有界、开且连通，边界属于$C^1$类，并且每个边界点处都有内切球。设$u_1$和$u_2$是诺伊曼问题@eq:plp-neumann的解，具有相同的数据$f$和$h$。则$u_1 - u_2$是常数。
:::

::: proof
函数$w = u_1 - u_2$在$U$上调和，直到边界属于$C^1$类，且$\partial_\nu w = 0$。假设$w$不是常数。它在紧集$\bar U$上取得最大值，而由@thm:plp-strong-maximum的第1部分，$U$中没有最大值点。因此存在最大值点$z \in \partial U$，且对所有$x \in U$有$w(x) < w(z)$。

设$B \subseteq U$是$z$处的内切球。由@thm:plp-hopf知$\frac1t \big( w(z) - w(z - t\nu) \big)$的下极限为正。但这个商式的极限为$\partial_\nu w(z)$。事实上
$$ \frac{w(z) - w(z - t\nu)}{t} = \frac1t \int_0^t \nabla w(z - s\nu) \cdot \nu \, ds , $$
且$\nabla w$在$\bar U$上连续。所以$\partial_\nu w(z) > 0$，这是一个矛盾。
:::

如果$U$不连通，则每个连通分支上都是常数，而这些常数可以不同。

如果数据满足相容性条件且光滑，并且$U$是光滑连通区域，则存在解。第8章的方法可用于证明。

::: check chk:plp-hopf
1. 设$u$在闭单位球的邻域内调和且不是常数，并且它在闭球上的最小值在边界点$z$处取得。$\partial_\nu u(z)$的符号是什么？
2. 对于哪些$f = \text{const}$，在$\mathbb{R}^n$的单位球上，问题$-\Delta u = f$、$\partial_\nu u = 1$有解？找出一个解。
3. 为什么@thm:plp-hopf的证明不在整个球上使用$v$？
:::
