---
title: 基本定理
---

一个仿射双射将直线映射为直线。在$\mathbb{R}$上，当维度至少为$2$时，逆命题成立。

::: theorem thm:afg-fundamental (仿射几何基本定理) {lean="none: the proof is long and is left to a later pass"}
设$n \ge 2$，并设$f \colon \mathbb{R}^n \to \mathbb{R}^n$是把每条直线映到直线的双射。则$f$是仿射的。
:::

这是**仿射几何的基本定理**。证明分为五个步骤。

## 第1步：子空间与平行线

逆映射$f^{-1}$也把直线映到直线：若$P'$、$Q'$在直线$m$上，且$P$、$Q$是它们的原像，则$f(PQ) = m$。

接下来，设$S \subseteq \mathbb{R}^n$是非空集合，且包含任意两点的连线。则$S$是仿射子空间。固定$P \in S$，并设$W = \{ Q - P : Q \in S \}$。若$w \in W$，则点$P + tw$在过$P$和$P + w$的直线上，所以$tw \in W$。若$u, w \in W$，则点$P + 2u$和$P + 2w$都在$S$中，它们的中点$P + u + w$也在其中。所以$W$是子空间，且$S = P + W$。

若$S$是仿射子空间，则集合$f(S)$包含过$f(X)$和$f(Y)$的直线（对$X, Y \in S$），因为这条直线是直线$XY$的像。所以$f(S)$是仿射子空间。取仿射子空间链$S_0 \subset S_1 \subset \dots \subset S_k = S$，其中$\dim S_i = i$。它们的像构成由互不相同的仿射子空间组成的链，且$f(S_0)$是一个点，所以$\dim f(S) \ge k$。对$f^{-1}$同样成立，所以$\dim f(S) = \dim S$。特别地，$f$把平面映到平面。

由@cor:afg-lines-planes可知，两条不同的直线平行，当且仅当它们位于同一平面内且不相交。映射$f$保持这两个性质，所以它把平行直线映到平行直线。

## 第2步：映射是可加的

设$g = \tau \circ f$，其中$\tau$是平移$-f(0)$。则$g$把直线映到直线，且$g(0) = 0$，所以只需证明$g$是线性的。我们首先证明$g(u + v) = g(u) + g(v)$。

设$u$和$v$线性无关。则$0$、$u$、$u + v$、$v$是平行四边形的四个顶点：$u + v$是过$u$且平行于直线$0v$的直线与过$v$且平行于直线$0u$的直线的交点。点$0$、$g(u)$、$g(v)$不在同一条直线上，因为$g^{-1}$把直线映到直线。由于$g$保持直线和平行关系，$g(u + v)$是过$g(u)$且平行于$0\,g(v)$的直线与过$g(v)$且平行于$0\,g(u)$的直线的交点。这个点就是$g(u) + g(v)$。

现在设$u$和$v$线性相关。若$u = 0$或$v = 0$，则无需证明。否则取$w$不在直线$\mathbb{R} u$上；这样的向量存在，因为$n \ge 2$。向量对$u$、$v + w$和$v$、$w$都线性无关，所以
$$ g(u + v + w) = g(u) + g(v + w) = g(u) + g(v) + g(w) . $$
向量对$u + v$、$w$也线性无关，除非$u + v = 0$，所以$g(u + v + w) = g(u + v) + g(w)$。当$u + v = 0$时这也成立，因为$g(0) = 0$。两式比较得$g(u + v) = g(u) + g(v)$。

## 第3步：标量的一个函数

设$v \ne 0$。映射$g$把过$0$的直线$\mathbb{R} v$映到过$0$和$g(v)$的直线，所以存在双射$\varphi_v \colon \mathbb{R} \to \mathbb{R}$，满足$\varphi_v(0) = 0$和$\varphi_v(1) = 1$，使得$g(tv) = \varphi_v(t) \, g(v)$。

设$v$和$w$线性无关，且$t \ne 0$。过$tv$和$tw$的直线平行于过$v$和$w$的直线；当$t = 1$时两直线重合。所以$g(tv) - g(tw) = \varphi_v(t) g(v) - \varphi_w(t) g(w)$是$g(v) - g(w)$的倍数。向量$g(v)$和$g(w)$线性无关，所以$\varphi_v(t) = \varphi_w(t)$。若$v$和$w$线性相关，就把它们分别与一个和它们都线性无关的向量比较。所以所有$\varphi_v$都是同一个函数$\varphi$。

由第2步，$\varphi(s + t) g(v) = g(sv + tv) = \bigl(\varphi(s) + \varphi(t)\bigr) g(v)$。对$t \ne 0$，$g(stv) = \varphi(s) g(tv) = \varphi(s) \varphi(t) g(v)$；还有$g(stv) = \varphi(st) g(v)$。所以$\varphi$是双射，且
$$ \varphi(s + t) = \varphi(s) + \varphi(t) , \qquad \varphi(st) = \varphi(s) \varphi(t) , $$
也就是说，是数域$\mathbb{R}$的自同构。

## 第4步：实数的域自同构

::: lemma lem:afg-real-automorphism (实数域的自同构)
域 $\mathbb{R}$ 的唯一自同构是恒等映射。
:::

::: proof
设$\varphi$是一个自同构。则$\varphi(1) = 1$；由可加性，对每个整数$k$有$\varphi(k) = k$，对每个有理数有$\varphi(p/q) = p/q$。若$s \ge 0$，则对某个实数$r$有$s = r^2$，所以$\varphi(s) = \varphi(r)^2 \ge 0$。因此$s \le t$蕴含$\varphi(s) \le \varphi(t)$。对实数$x$和有理数$a < x < b$，由此得$a \le \varphi(x) \le b$。由于$a$和$b$可以任意接近$x$，所以$\varphi(x) = x$。
:::

::: lean lem:afg-real-automorphism
:::

## 第5步：证明结束

由第3步和第4步，对所有$g(tv) = t g(v)$和$v$有$t$；由第2步，$g$是可加的。所以$g$是线性的，$f$是仿射的。这就证明了@thm:afg-fundamental。

## 定理不成立的情形

当$n = 1$时，每个双射都把唯一的直线映到自身，而$x \mapsto x^3$不是仿射的。在$\mathbb{C}$上，映射$(z_1, z_2) \mapsto (\bar z_1, \bar z_2)$把直线映到直线，因为$\overline{P + t v} = \bar P + \bar t \bar v$，但它不是$\mathbb{C}$-线性的。这里第4步不成立：共轭是$\mathbb{C}$的域自同构，但不是恒等映射。

设$F$是至少含三个元素的域，且$n \ge 2$。用同样的思路可证：$F^n$上把直线映到直线的双射都具有形式$x \mapsto M \varphi(x) + t$［@berger1987，第2章］。这里$\varphi$是$F$的自同构，作用于每个坐标。这样的映射叫作[semiaffine]{.idx}。对域$\mathbb{F}_2$，定理不成立：每条直线只有两个点，所以每个双射都把直线映到直线。$\mathbb{F}_2^2$的$24$个双射全是仿射的，而$\mathbb{F}_2^3$的$8! = 40320$个双射中只有$8 \cdot 168 = 1344$个是仿射的。@exr:afg-f2-bijections找出了证明失效的地方。

::: check chk:afg-fundamental
1. $\mathbb{R}^2$上的映射$(x, y) \mapsto (x^3, y)$把直线映到直线吗？
2. 在第1步中，为什么由$f(S_0) \subset f(S_1) \subset \dots$可得$\dim f(S) \ge k$？
3. 举一个$\mathbb{R}^2$的双射，它不是仿射变换，却把每条过$0$的直线映成一条过$0$的直线。
:::
