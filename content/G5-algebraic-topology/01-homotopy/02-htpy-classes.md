---
title: 同伦类
---

同伦把从$X$到$Y$的映射分成若干个类。本节说明这些类是良定义的，复合保持这些类，并且映入凸集的映射只有一类。

## 等价关系

::: theorem thm:htpy-equivalence-relation (同伦是一种等价关系)
设$X$和$Y$为空间。在从$X$到$Y$的映射集合上，关系$f \simeq g$是一个等价关系。
:::

::: proof
自反性：$H(x, t) = f(x)$是从$f$到$f$的同伦。对称性：如果$H$是从$f$到$g$的同伦，那么$\bar{H}(x, t) = H(x, 1 - t)$是从$g$到$f$的同伦。传递性：设$F$从$f$到$g$，$G$从$g$到$h$。令
$$ H(x, t) = \begin{cases} F(x, 2t) & 0 \le t \le \tfrac12 , \\ G(x, 2t - 1) & \tfrac12 \le t \le 1 . \end{cases} $$
集合$X \times [0, \tfrac12]$和$X \times [\tfrac12, 1]$是闭集，并且覆盖$X \times I$，在$t = \tfrac12$处两个公式都给出$g(x)$。因此$H$由粘贴引理（@thm:tmap-pasting）连续，且从$f$到$h$。
:::

证明先以两倍速度播放$F$的影片，再播放$G$的影片。它对$X$没有要求，这与 G1 中用$C(X, Y)$中路径的证明不同。

::: proposition prop:htpy-composition (复合保持同伦)
设$f_0 \simeq f_1 \colon X \to Y$和$g_0 \simeq g_1 \colon Y \to Z$。则$g_0 f_0 \simeq g_1 f_1$。
:::

::: proof
设$F$从$f_0$到$f_1$，$G$从$g_0$到$g_1$。那么$K(x, t) = G(F(x, t), t)$是映射$(x, t) \mapsto (F(x, t), t)$（从$X \times I$到$Y \times I$）与$G$的复合，所以它连续。它从$g_0 f_0$到$g_1 f_1$。
:::

常常要求同伦固定某些点，例如第二章中路径的端点。

::: definition def:htpy-rel (相对于子空间的同伦)
设$A \subseteq X$，且$f, g \colon X \to Y$在$A$上一致。从$f$到$g$的**相对于子空间**$A$的同伦是同伦$H$，满足$H(a, t) = f(a)$对所有$a \in A$和$t \in I$成立。我们记作$f \simeq g \ \mathrm{rel}\ A$。
:::

证明@thm:htpy-equivalence-relation中的三个同伦保持$A$不变，当$F$和$G$不变时。因此，相对于$A$的同伦也是一种等价关系。

## 类的集合

$f$在$\simeq$下的类是它的**同伦类**$[f]$，$[X, Y]$是从$X$到$Y$的映射的同伦类集合。由@prop:htpy-composition，规则$[g] \circ [f] = [g \circ f]$是从$[Y, Z] \times [X, Y]$到$[X, Z]$的良定义映射。有两种情形容易计算。

- 从点$\{ * \}$到$Y$的映射就是$Y$中的点；两个这样的映射之间的同伦是一条道路（@def:mcon-path、@def:tcon-path-connected）。所以$[\{ * \}, Y]$是$Y$的道路分支集合（@def:tcon-path-component）。
- 由直线，任何两个映入$\mathbb{R}^n$的映射都同伦。所以$[X, \mathbb{R}^n]$恰好有一个元素。

第二种情况对每一个凸集都成立，同伦保持两个映射相等的点不变。

::: proposition prop:htpy-convex (映射到凸集中)
设$C \subseteq \mathbb{R}^n$为凸集，设$f, g \colon X \to C$为映射。设$A$为满足$f(x) = g(x)$的点$x$的集合。则由直线同伦，$f \simeq g \ \mathrm{rel}\ A$。
$$ H(x, t) = (1 - t) f(x) + t g(x) . $$
:::

::: proof
作为映入$\mathbb{R}^n$的映射，$H$是连续的，因为加法和数乘是连续的。对每个$x$和$t$，$H(x, t)$位于从$f(x)$到$g(x)$的线段上；因为$C$是凸的，该线段位于$C$中。所以$H$是映入$C$的映射。我们有$H_0 = f$和$H_1 = g$，并且对$x \in A$，对所有$t$都有$H(x, t) = (1 - t) f(x) + t f(x) = f(x)$。
:::

例如，@exr:fsp-homotopy-plane中的两个映射由直线同伦。@fig:htpy-straight-line展示了从圆到圆盘$D^2$的两个映射，圆盘是凸集，以及它们之间的直线同伦。

::: figure fig:htpy-straight-line {fig=g5-htpy-straight-line width=0.8}
从圆到圆盘$D^2$的两个映射：$f(s) = (-0.45 + 0.3 \cos s, 0.3 \sin s)$，一个小圆，以及$g(s) = (0.4 + 0.35 \cos s, 0.35 \sin 2s)$，一条自相交的曲线。灰色线段对十二个$s$值连接$f(s)$和$g(s)$，虚线为$H_{1/3}$和$H_{2/3}$。每个点$f(s)$沿其线段移到$g(s)$。
:::

证明所需的比凸性更少。如果从$c$到$C$中每个点的线段都在$C$中，就称集合$C$关于点$c$是星形的。那么每个映射$f \colon X \to C$都同伦于常值映射$c$，由$H(x, t) = (1 - t) f(x) + t c$。字母 X 画成两条相交的线段，关于其中心是星形的。

## 零伦映射

::: definition def:htpy-nullhomotopic (零伦映射)
如果映射$f \colon X \to Y$同伦于常值映射，就称它是**零伦映射**。
:::

映入凸集或星形集的映射都是零伦的。每个不是满射的映射$f \colon X \to S^n$也是零伦的。如果$f$不取点$p$，那么$f$映入$S^n \setminus \{ p \}$。经旋转后，由@prop:tcpt-sphere的证明中的球极投影，这个集合与$\mathbb{R}^n$同胚；而在$\mathbb{R}^n$中，直线给出同伦。对从球面出发的映射，有一个延拓判别法。

::: proposition prop:htpy-nullhomotopic-extends (球面的零伦映射) {lean="none: the proof needs the disc as the cone on the sphere, which Mathlib does not have"}
映射$f \colon S^n \to Y$是零伦的，当且仅当它延拓为映射$F \colon D^{n+1} \to Y$。
:::

::: proof
如果$F$延拓$f$，那么$H(x, t) = F((1 - t) x)$是从$f$到常值映射$F(0)$的同伦。

反过来，设$H$是从$f$到常值映射$y_0$的同伦。设$p \colon S^n \times I \to D^{n+1}$为$p(x, t) = (1 - t) x$。它连续且满射。其定义域是紧致的，而$D^{n+1}$是豪斯多夫空间，因此$p$是闭集（@thm:tcpt-homeomorphism），所以它是商映射（@prop:spq-closed-surjection）。对于$z \neq 0$，集合$p^{-1}(z)$都是单点，而对于$p^{-1}(0) = S^n \times \{ 1 \}$，$H$取值为$y_0$。因此由@thm:spq-quotient-universal可知存在一个映射$F \colon D^{n+1} \to Y$满足$F((1 - t) x) = H(x, t)$。对于$t = 0$，这在$S^n$上给出$F(x) = f(x)$。
:::

那么，$S^1$的恒等映射是否零伦（nullhomotopic），等价于是否存在一个把圆盘缩到其边界圆周上的收缩映射（在@sec:htpy-retraction的意义下）。第二章表明，这样的收缩映射不存在。

::: check chk:htpy-classes
1. 设$f, g \colon S^1 \to S^1$为$f(z) = z$和$g(z) = -z$，用复数记号。为什么$\mathbb{R}^2$中的直线同伦不是到$S^1$的映射之间的同伦？
2. $[\{ * \}, S^0]$有多少个元素？$[\{ * \}, S^1 \vee S^1]$呢？
3. 在@prop:htpy-nullhomotopic-extends的证明中，当$F(x) = |x|^2$在$D^2$上成立时，$F(0)$是哪一个常值映射？
:::
