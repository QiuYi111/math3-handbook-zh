---
title: 同胚
---

如果存在一个双射，把两个空间的开集一一对应起来，那么这两个空间在拓扑意义下是相同的。N3对度量空间给出了这个定义（@def:mcont-homeomorphism），而这个定义只需要连续性。

::: definition def:tmap-homeomorphism (同胚)
一个**同胚**$f \colon X \to Y$是双射，且$f$及其反函数$f^{-1}$都连续。那么$X$和$Y$是**同胚**，记作$X \cong Y$。
:::

::: lean def:tmap-homeomorphism
:::

双射$f$是同胚，当且仅当对每个$U \subseteq X$，$f(U)$是$Y$中的开集恰好等价于$U$是$X$中的开集：$f^{-1}$下$U$的原像是$f(U)$。所以，$f$把$X$的拓扑映到$Y$的拓扑上。由@prop:tmap-composition可知，同胚的逆映射和两个同胚的复合仍是同胚，所以$\cong$具有自反性、对称性和传递性。拓扑性质是指在同胚下保持不变的空间性质，例如离散、具有可数基或可度量。

::: example ex:tmap-interval-line (区间与直线)
映射$t \mapsto \tan(\pi (t - \tfrac12))$是从$(0, 1)$到$\mathbb{R}$的连续双射，其逆映射$x \mapsto \tfrac12 + \tfrac1\pi \arctan x$也是连续的。所以$(0, 1) \cong \mathbb{R}$。结合仿射映射$t \mapsto a + (b - a) t$，每个开区间$(a, b)$都与$\mathbb{R}$同胚。有界性不是拓扑性质。
:::

圆周$S^1 = \{ (u, v) \in \mathbb{R}^2 : u^2 + v^2 = 1 \}$去掉一点后与直线同胚。这个映射从北极$N = (0, 1)$经过$p$画一条直线，取它与轴$v = 0$的交点，如图@fig:tmap-stereographic所示。

::: proposition prop:tmap-stereographic (球极投影)
映射$\sigma(u, v) = u / (1 - v)$是从$S^1 \setminus \{ N \}$到$\mathbb{R}$的同胚，其逆映射为
$$ \tau(t) = \Big( \frac{2t}{t^2 + 1}, \frac{t^2 - 1}{t^2 + 1} \Big) . $$
:::

::: proof
两个映射都连续，因为它们都是多项式之比，且分母不为零，这是由于$v \ne 1$在$S^1 \setminus \{ N \}$上。点$\tau(t)$在$S^1$上，因为$(2t)^2 + (t^2 - 1)^2 = (t^2 + 1)^2$，且$\tau(t) \ne N$。接着，$1 - (t^2 - 1)/(t^2 + 1) = 2/(t^2 + 1)$，所以$\sigma(\tau(t)) = t$。对$S^1$上的$(u, v)$，若$v \ne 1$且$t = u/(1 - v)$，则得$t^2 = (1 - v^2)/(1 - v)^2 = (1 + v)/(1 - v)$。所以$t^2 + 1 = 2/(1 - v)$且$t^2 - 1 = 2v/(1 - v)$，从而$\tau(t) = (u, v)$。因此$\sigma$和$\tau$是互为逆的双射。
:::

::: figure fig:tmap-stereographic {fig=g1-tmap-stereographic width=0.95}
球极投影。从$N$经过圆上一点$p$的直线与轴交于$\sigma(p)$。靠近$N$的点在轴上跑得很远，圆的下半部分映到$(-1, 1)$。
:::

同样的公式适用于$\mathbb{R}^{n+1}$（@exr:mcon-sphere）。连续双射未必是同胚，N3 提供了一个例子（@ex:mcont-circle-bijection）。用开集的语言来解释，原因很简单。

::: example ex:tmap-wrap (把区间绕在圆周上)
映射$w(t) = (\cos 2\pi t, \sin 2\pi t)$是从$[0, 1)$到$S^1$的连续双射。集合$U = [0, \tfrac14)$在$[0, 1)$中是开集，因为$(-1, \tfrac14) \cap [0, 1)$。它的像$w(U)$是一段弧，从$w(0) = (1, 0)$开始，只朝一个方向延伸。$S^1$中每个包含$(1, 0)$的开集，也都包含形如$w(t)$的点，其中$t$接近$1$，而这些点不在$w(U)$中。所以$w(U)$不是开集，$w^{-1}$也不连续（@fig:tmap-wrap）。
:::

::: figure fig:tmap-wrap {fig=g1-tmap-wrap width=0.95}
映射$w$把$[0, 1)$绕圆周转一圈。开集$U = [0, \tfrac14)$映成一段粗弧，其终点是$w(0)$。灰色点$w(t)$在$t$接近$1$时，从下方靠近$w(0)$，位于$w(U)$之外。
:::

要证明两个空间不同胚，我们找一个空间有而另一个没有的拓扑性质。N3计算去掉一个点后剩下的块数（@def:mcon-cut-point），@fig:tmap-letters用这种方法给大写字母分类。同一个方框里的字母同胚；第四章将证明拓扑空间的不变量。

::: figure fig:tmap-letters {fig=g1-tmap-letters width=1}
用细笔画出的八类大写字母。圆点标出三条或更多笔画相交的地方。同一方框里的字母同胚，不同方框里的字母不同胚。
:::

有时，一个空间会作为另一个空间的副本嵌在其中。

::: definition def:tmap-embedding (嵌入)
一个映射$f \colon X \to Y$是**嵌入**，当它既是单射又是连续的，且双射$f \colon X \to f(X)$是同胚，具有$f(X)$上的子空间拓扑。
:::

::: lean def:tmap-embedding
:::

子集$A \subseteq X$的含入映射是嵌入。对连续映射$g \colon \mathbb{R} \to \mathbb{R}$，映射$x \mapsto (x, g(x))$是$\mathbb{R}$到$g$的图像的嵌入，因为它的逆是投影$(x, y) \mapsto x$的限制。映射$w$将@ex:tmap-wrap…，它是单射且连续的，但不是嵌入。

::: check chk:tmap-homeomorphisms
1. 找出从$(0, 1)$到$(0, \infty)$的同胚映射。
2. 从$\mathbb{R}$（带有离散拓扑）到$\mathbb{R}$（带有通常拓扑）的恒等映射是否是同胚？
3. 证明：一个同胚将每个集合$A$的闭包映射到集合$f(A)$的闭包。
:::
