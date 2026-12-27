---
title: 求值映射与指数律
---

映射空间是有用的，前提是能对它的点进行计算：把映射作用于一点，并在二元映射与一元映射族之间互相转换。

::: definition def:fsp-evaluation (求值映射)
设$X$和$Y$是空间。**求值映射**是$\operatorname{ev} \colon C(X, Y) \times X \to Y$，$\operatorname{ev}(f, x) = f(x)$。
:::

::: lean def:fsp-evaluation
:::

对于每个固定的$f$，映射$x \mapsto f(x)$是连续的，对于每个固定的$x$，映射$f \mapsto f(x)$是连续的，因为$V(\{ x \}, U)$是开集。同时在两个变量中连续需要对$X$施加一个条件。

::: theorem thm:fsp-evaluation (求值是连续的)
若$X$是局部紧豪斯多夫空间，则对每个空间$Y$，$\operatorname{ev} \colon C(X, Y) \times X \to Y$都是连续的。
:::

::: proof
设 $(f, x) \in C(X, Y) \times X$，设 $W$是 $Y$的一个开集，且包含 $f(x) \in W$。集合 $f^{-1}(W)$是开集，并包含 $x$。由 @lem:cplt-lch-closures可知，存在一个开集 $V \ni x$，使得 $\overline{V}$是紧致的且 $\overline{V} \subseteq f^{-1}(W)$。于是 $V(\overline{V}, W) \times V$是 $(f, x)$的一个开邻域。对于其中的 $(g, y)$，有 $g(y) \in g(\overline{V}) \subseteq W$。因此，$\operatorname{ev}$将这个邻域映射到 $W$。
:::

::: lean thm:fsp-evaluation
:::

条件很重要：对$X = \mathbb{Q}$和$Y = \mathbb{R}$，求值映射不连续（@exr:fsp-eval-rationals）。设$f \colon X \times Y \to Z$是二元映射。对每个$x$，令$\hat{f}(x) \colon Y \to Z$是映射$y \mapsto f(x, y)$。于是$\hat{f}$把$X$中的点送到一个映射，且$\hat{f}(x)(y) = f(x, y)$。

::: theorem thm:fsp-exponential-law (指数律)
设$X$、$Y$和$Z$为空间，$f \colon X \times Y \to Z$为一个映射。

1. 若$f$连续，则每个$\hat{f}(x)$都连续，且$\hat{f} \colon X \to C(Y, Z)$连续。
2. 若$Y$是局部紧豪斯多夫空间且$\hat{f} \colon X \to C(Y, Z)$是连续的，则$f$是连续的。
:::

::: proof
1. 映射$\hat{f}(x)$是$f$与连续映射$y \mapsto (x, y)$的复合。设$x \in X$满足$\hat{f}(x) \in V(K, U)$，于是$f(\{ x \} \times K) \subseteq U$。集合$f^{-1}(U)$是开的，且包含$\{ x \} \times K$。由管状引理（@thm:tcpt-tube），存在开集$N \ni x$使$N \times K \subseteq f^{-1}(U)$。于是$\hat{f}(N) \subseteq V(K, U)$。所以每个子基本集的原像都是开集。
2. 映射$f$是$\hat{f} \times \mathrm{id}_Y \colon X \times Y \to C(Y, Z) \times Y$与$\operatorname{ev}$的复合，且由@thm:fsp-evaluation知$\operatorname{ev}$连续。
:::

::: lean thm:fsp-exponential-law
:::

所以对局部紧豪斯多夫空间$Y$，映射$f \mapsto \hat{f}$是从$C(X \times Y, Z)$到$C(X, C(Y, Z))$的双射。若用$Z^Y$表示映射的集合，它就写成$Z^{X \times Y} = (Z^Y)^X$，与数的幂一样。这就是名称的由来（@fig:fsp-curry）。计算机科学称$\hat{f}$为$f$的*柯里化*形式，以 Haskell Curry 命名。

::: figure fig:fsp-curry {fig=g1-fsp-curry width=0.75}
指数律。二元连续映射$f$给出到映射空间的连续映射$\hat{f}$，而$f$通过求值从$\hat{f}$得到：$f = \operatorname{ev} \circ (\hat{f} \times \mathrm{id}_Y)$。反过来需要$Y$是局部紧豪斯多夫空间。
:::

## 同伦作为路径

记$I = [0, 1]$。

::: definition def:fsp-homotopy (同伦)
设$f, g \colon X \to Y$连续。从$f$到$g$的**同伦**是连续映射$H \colon X \times I \to Y$，使得对所有$x$有$H(x, 0) = f(x)$和$H(x, 1) = g(x)$。若从$f$到$g$存在同伦，则称映射$f$和$g$**同伦**。
:::

::: lean def:fsp-homotopy
:::

地图$H_t = H(\cdot, t)$将$f$变形为$g$，当$t$从$0$变化到$1$（@fig:fsp-homotopy）时。例如，任意两个地图$f, g \colon X \to \mathbb{R}^n$是同伦的，由$H(x, t) = (1 - t) f(x) + t g(x)$实现。

::: figure fig:fsp-homotopy {fig=g1-fsp-homotopy width=0.9}
在平面内，两条环路之间的同伦关系用一组画面表示：映射$H_t \colon S^1 \to \mathbb{R}^2$对应$t = 0, 1/4, 1/2, 3/4, 1$。环路$f = H_0$是一个圆，$g = H_1$是一个较小的椭圆。路径$t \mapsto H_t$在空间$C(S^1, \mathbb{R}^2)$中运行。
:::

::: proposition prop:fsp-homotopy-paths (同伦是路径)
设$X$是一个局部紧豪斯多夫空间，$Y$是一个空间。两个映射$f, g \in C(X, Y)$同伦，当且仅当$C(X, Y)$中有一条路径把$f$连接到$g$。因此，同伦类就是$C(X, Y)$的路径分支。
:::

::: proof
交换两个因子的位置：映射$H \colon X \times I \to Y$就是$I \times X$上的映射$(t, x) \mapsto H(x, t)$。由@thm:fsp-exponential-law的第1部分，同伦$H$给出$C(X, Y)$中从$f$到$g$的连续路径$t \mapsto H_t$。反之，设$\gamma \colon I \to C(X, Y)$是从$f$到$g$的路径。由第2部分，取$X$为局部紧因子，则映射$(t, x) \mapsto \gamma(t)(x)$连续，并且它是从$f$到$g$的同伦。最后一句由@def:tcon-path-component得出。
:::

::: lean prop:fsp-homotopy-paths
:::

证明的前半部分不需要对$X$加任何条件。对局部紧豪斯多夫空间$X$，该命题再次说明了同伦是等价关系，因为$\simeq$是等价关系。直接证明可以粘合同伦，并且对每个$X$都成立。G5研究环路的同伦类，以及这些同伦类构成的群。

::: check chk:fsp-evaluation
1. 对于$f(x, y) = x y$中的$\mathbb{R} \times \mathbb{R}$，$\hat{f}(2)$是什么？
2. 给出从$\mathbb{R}^2$上的恒等映射到常值映射$0$的一个同伦。
3. 设$\gamma(t)(x) = t x$在$X = \mathbb{R}$上。那么$\gamma$是$C(\mathbb{R}, \mathbb{R})$中的路径吗？它也会是均匀度量下的路径吗？
:::
