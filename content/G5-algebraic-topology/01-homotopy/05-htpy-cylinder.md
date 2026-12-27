---
title: 柱面、锥与悬置
---

G1 中的三种粘合由空间$X$与区间构造出新空间。映射柱把任意映射在同伦等价意义下变成包含映射。锥总是可缩的。悬置把球面的维数提高一维。

## 映射柱

::: definition def:htpy-mapping-cylinder (映射柱) {lean="none: Mathlib has no mapping cylinder"}
设$f \colon X \to Y$为一个映射。**映射胞腔**$M_f$是$(X \times I) \cup_g Y$的附着空间@def:spq-adjunction，其中闭集$X \times \{ 1 \}$通过$g(x, 1) = f(x)$附着于$Y$。
:::

所以$M_f$是柱面$X \times I$，其顶面$X \times \{ 1 \}$沿$f$粘到$Y$上。我们记$[x, s]$为$(x, s)$中的点，于是$[x, 1] = f(x)$。底面$X \times \{ 0 \}$通过映射$j(x) = [x, 0]$在$M_f$中给出$X$的一个副本。@fig:htpy-mapping-cylinder展示了圆上映射$z \mapsto z^2$的映射柱：每个位于$z$上方的竖直线段，终点都在顶圆周的点$z^2$处。所以顶圆周上的每一点都接到两条线段。

::: theorem thm:htpy-mapping-cylinder (映射柱收缩到其目标空间) {lean="none: the statement uses the mapping cylinder, which Mathlib does not have"}
设$f \colon X \to Y$是一个映射。那么$Y$是$M_f$的变形收缩，同伦为
$$ H([x, s], t) = [x, (1 - t) s + t] , \qquad H(y, t) = y . $$
所以$M_f \simeq Y$。
:::

::: proof
每一点$[x, s]$沿其线段滑到顶端，在那里与$Y$在$f(x)$处相遇；而$Y$中的点保持不动。@exr:htpy-mapping-cylinder-proof要求你验证$H$是有定义且连续的；@lem:htpy-quotient-product是主要步骤。然后@lem:htpy-deformation-equivalence给出$M_f \simeq Y$。
:::

收缩$r = H_1$把$[x, s]$送到$f(x)$，所以$r j = f$。因此每个映射$f$都是映射$j$与同伦等价$r$的复合；前者把$X$作为底面放入$M_f$。在同伦等价意义下，每个映射都是子空间的包含。

::: figure fig:htpy-mapping-cylinder {fig=g5-htpy-mapping-cylinder width=0.8}
圆上映射$f(z) = z^2$的映射柱示意图。底圆是$X$，顶圆是$Y$，$X$中角度为$\theta$的点上方的线段，终点在$Y$中角度为$2\theta$的点。图中画了十六条线段；$z$和$-z$上方的线段终点相同。箭头表示到$Y$的变形收缩。
:::

## 锥

空间$X$上的**锥**是$C X = (X \times I) / (X \times \{ 1 \})$，如同 G1 中在@def:spq-adjunction之后所构造的那样。$X \times \{ 1 \}$的类是它的顶点。锥是从$X$到一点的映射（@exr:htpy-cone-cylinder）的映射柱。映射$(p, t) \mapsto (1 - t) p$给出从紧空间到豪斯多夫空间的连续双射$C S^n \to D^{n+1}$，所以由@thm:tcpt-homeomorphism得$C S^n \cong D^{n+1}$。对于$n = 1$，这就是@exr:spq-cone-suspension。

::: proposition prop:htpy-cone-contractible (锥是可缩的) {lean="none: Mathlib has no cone on a space"}
对于每个空间$X$，锥$C X$可以形变收缩到它的顶点。因此$C X$是可缩的。
:::

::: proof
同伦$J((x, s), t) = (x, (1 - t) s + t)$再接上到$C X$的商映射，对每个$t$在$X \times \{ 1 \}$上都是常值。因此由@cor:htpy-quotient-homotopy可知，它给出$C X$上的同伦$H$。它从恒等映射变到顶点处的常值映射，并且保持顶点不动。
:::

空间$X$本身不必可缩：$C S^1$是可缩的，而$S^1$不是。锥还给出了检验@prop:htpy-nullhomotopic-extends能否延拓到一切空间的方法。映射$f \colon X \to Y$是零伦的，当且仅当它能延拓到$C X$，且以$X$为底$X \times \{ 0 \}$。若$H$是从$f$到常值映射的同伦，则$H$在$X \times \{ 1 \}$上是常值，并由@thm:spq-quotient-universal给出$C X$上的一个映射。反过来，延拓$F$给出同伦$H(x, t) = F([x, t])$。

## 双角锥

**一个空间的悬垂**$X$是通过将$S X$收缩为一个点并将$X \times [-1, 1]$收缩为另一个点而得到的空间$X \times \{ 1 \}$。它是由两个以$X \times \{ -1 \}$为底的圆锥沿底面粘合而成（$X$）。@fig:htpy-cone-suspension

::: proposition prop:htpy-suspension-sphere (球面的双角锥) {lean="none: Mathlib has no suspension of a space"}
对于$n \ge 0$，双角锥$S(S^n)$同胚于$S^{n+1}$。
:::

::: proof
设$g \colon S^n \times [-1, 1] \to S^{n+1} \subseteq \mathbb{R}^{n+1} \times \mathbb{R}$为
$$ g(p, t) = \bigl( \sqrt{1 - t^2} \, p, \, t \bigr) . $$
它是连续的，并且$|g(p, t)|^2 = (1 - t^2) + t^2 = 1$。它是满射：$S^{n+1}$中的点$(u, t)$，若满足$|t| < 1$，就是$g(u / |u|, t)$，而两极$(0, \pm 1)$是$g(p, \pm 1)$。它把$S^n \times \{ 1 \}$映到北极，把$S^n \times \{ -1 \}$映到南极，并在其余点上是一一的。因此由@thm:spq-quotient-universal可知，它给出从$S(S^n)$到$S^{n+1}$的连续双射。双角锥是紧致的，因为它是紧致空间的像，而$S^{n+1}$是豪斯多夫空间，所以这个双射是同胚（@thm:tcpt-homeomorphism）。
:::

当$n = 0$时，两点$S^0$的双角锥是两端相接的两条线段，也就是一个圆。当$n = 1$时，圆周的双角锥是球面$S^2$，其中圆周$S^1 \times \{ t \}$是它的纬圆。

::: figure fig:htpy-cone-suspension {fig=g5-htpy-cone-suspension width=0.9}
(a) 圆周上的锥：当$t$从$0$增大到$1$时，圆周$S^1 \times \{ t \}$收缩到顶点。(b) 圆周的双角锥：当$t$从$-1$变为$1$时，半径为$\sqrt{1 - t^2}$的圆周$S^1 \times \{ t \}$构成球面$S^2$，见@prop:htpy-suspension-sphere。
:::

## 同一空间的两个收缩核

::: proposition prop:htpy-common-retract (同一空间的两个形变收缩核)
如果$A$和$B$都是空间$Z$的形变收缩核，那么$A$和$B$具有相同的同伦型。
:::

::: proof
由@lem:htpy-deformation-equivalence可知，把$A$和$B$包含到$Z$的包含映射都是同伦等价。因此$A \simeq Z$和$Z \simeq B$，进而$A \simeq B$，因为$\simeq$是空间上的等价关系（@sec:htpy-equivalence）。
:::

例如，闭圆环$1 \le |x| \le 2$可通过@prop:htpy-punctured-space的径向移动形变收缩到内圆，也可形变收缩到外圆。一个不那么明显的例子是映射柱$M_\varphi$，它是@prop:htpy-theta的坍缩映射$\varphi \colon \Theta \to S^1 \vee S^1$的映射柱。它由@thm:htpy-mapping-cylinder形变收缩到$S^1 \vee S^1$，又由下面的@prop:htpy-hep-retract形变收缩到θ图。@prop:htpy-common-retract的逆命题也成立，@sec:htpy-extension把它表述为：同伦等价的两个空间，是同一个空间的两个形变收缩核。

::: check chk:htpy-cylinder
1. $X$的恒等映射的映射柱是什么？把一个点包含到$I$中的包含映射的映射柱是什么？
2. 在$z \mapsto z^2$的映射柱中，$X \times I$的哪些点被粘到$Y$的点$1$上？
3. 区间$I$的双角锥，在同胚意义下是什么？
:::
