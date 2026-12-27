---
title: 曲面与函数域
---

曲面之间的全纯映射会把函数拉回。这把关于曲面的问题转化为关于域的问题。本节中函数域之间的同态都是*在$\mathbb{C}$上的*：它们把每个常数映到自身。它们都是单射，正如所有域的同态一样。

::: proposition prop:acrv-field-maps (曲面的映射与场的映射) {lean="none: the proof uses that the function field is a finite extension, which rests on the degree of a holomorphic map that Mathlib does not have"}
设$X$和$Y$为紧致黎曼面。

1. 非常数的全纯映射$F \colon X \to Y$给出一个在$\mathbb{C}$上的同态$F^* \colon \mathcal{M}(Y) \to \mathcal{M}(X)$，$F^* h = h \circ F$。如果$E \colon Y \to Z$是另一个这样的映射，则$(E \circ F)^* = F^* E^*$。
2. 扩张$\mathcal{M}(X)$在$F^* \mathcal{M}(Y)$上的次数是$\deg F$。
3. 每个在$\mathbb{C}$上的同态$\alpha \colon \mathcal{M}(Y) \to \mathcal{M}(X)$都恰好是一个非常数全纯映射$F$的$F^*$。
:::

::: proof
*第1部分。* $F$是满射，因此$h \circ F$不是常数$\infty$，并且它是亚纯的。和、积与复合的规则是显然的。

*第2部分。* 设$f \in \mathcal{M}(Y)$的次数为$m \geq 1$。则$F^* f = f \circ F$的次数为$m \deg F$。由@thm:acrv-finite-extension知，$\mathcal{M}(X)$在$\mathbb{C}(F^* f)$上的次数为$m \deg F$，而$F^* \mathcal{M}(Y)$在它上的次数为$m$。塔律（@thm:fld-tower）给出商$\deg F$。

*第3部分，存在性。* 设$g$是$Y$的亏格，并对一个点$q \in Y$令$D = (2g + 1) q$。由于$1 \in L(D)$，存在$L(D)$的一组基$f_0 = 1, f_1, \dots, f_n$，其中$n \geq 1$。由@thm:acrv-very-ample知，$\varphi_D = (1 : f_1 : \dots : f_n)$把$Y$嵌入$\mathbb{P}^n$中，其像为$C$。令$u_j = \alpha(f_j)$。它们是$X$上的亚纯函数，且$\psi = (1 : u_1 : \dots : u_n)$延拓为全纯映射$X \to \mathbb{P}^n$，如@thm:divl-linear-system-map的第1部分那样。若齐次多项式$G$在$C$上为零，则$\mathcal{M}(Y)$中有$G(1, f_1, \dots, f_n) = 0$。作用$\alpha$：$\mathcal{M}(X)$中有$G(1, u_1, \dots, u_n) = 0$，所以$G$在$\psi(X)$上为零。由@thm:acrv-algebraic的第1部分，$\psi(X) \subseteq C$。因此$F = \varphi_D^{-1} \circ \psi$是一个全纯映射$X \to Y$，且对每个$j$都有$f_j \circ F = u_j$。这里$f_1$不是常数，所以$u_1$也不是常数，因为$\alpha$是单射且固定常数。因此$F$不是常数。由@cor:acrv-rational-functions知，每个$h \in \mathcal{M}(Y)$都是$f_1, \dots, f_n$的有理表达式。同态$F^*$和$\alpha$在$f_j$上以及在$\mathbb{C}$上一致，因此它们相等。

*第3部分，唯一性。* 设$F^* = E^*$，并假设对某个$p \in X$有$F(p) \neq E(p)$。由@lem:acrv-values知，存在$h \in \mathcal{M}(Y)$，它在这两个点处取不同的有限值。于是$h \circ F \neq h \circ E$，矛盾。
:::

::: example ex:acrv-subfield (一个二次映射)
在$X$：$y^2 = x^6 - 1$上（亏格为$2$），以及在$Y$：$v^2 = u^3 - 1$上（亏格为$1$），取$\alpha(u) = x^2$和$\alpha(v) = y$。$Y$的方程映为$X$的方程，因此$\alpha$是域的同态。它对应于映射$F(x, y) = (x^2, y)$。元素$1, x$构成$\mathcal{M}(X)$在$\mathbb{C}(x^2, y)$上的一组基，所以$\deg F = 2$。由@eq:brc-riemann-hurwitz知，$F$有$2$个分歧点，因为$2 = 2 \cdot 0 + 2$。这些点就是$(0, \pm i)$。
:::

::: theorem thm:acrv-equivalence (曲面与它们的函数域) {lean="none: the proof uses the maps of surfaces and of fields and the construction of a surface from a field of transcendence degree 1, which Mathlib does not have"}
1. 两个紧致黎曼面$X$和$Y$双全纯，当且仅当$\mathcal{M}(X)$和$\mathcal{M}(Y)$在$\mathbb{C}$上同构。映射$F \mapsto F^*$是从双全纯映射$X \to Y$到在$\mathbb{C}$上的同构$\mathcal{M}(Y) \to \mathcal{M}(X)$的双射。
2. 设$P \in \mathbb{C}[x, y]$是$y$中次数为$n \geq 1$的不可约多项式，并设$X_P$是由@thm:brc-algebraic-function得到的曲面。则$\mathcal{M}(X_P) \cong \mathbb{C}(x)[y]/(P)$。
3. 每个紧致黎曼面都与某个曲面$X_P$双全纯。
:::

::: proof
*第1部分。* 若$F$是双全纯的，其逆为$E$，则$F^* E^* = (E \circ F)^*$和$E^* F^*$都是恒等映射。反之，设$\alpha \colon \mathcal{M}(Y) \to \mathcal{M}(X)$是同构。由@prop:acrv-field-maps知$\alpha = F^*$和$\alpha^{-1} = E^*$。则$(E \circ F)^* = F^* E^*$是恒等映射，$(F \circ E)^*$也是恒等映射。由唯一性，$E \circ F$和$F \circ E$是恒等映射。因此$F$是双全纯的，并且它是唯一满足$F^* = \alpha$的映射。

*第 2 部分。* 在$X_P$上，函数$x$的次数为$n$。对几乎所有$t$，它在$t$上的纤维由点$(t, y_i)$组成，其中$y_i$取$P(t, y)$的$n$个不同根。所以$y$在那里有$n$个不同的值，并且@thm:acrv-primitive以$f = x$和$w = y$适用。在$(x, y)$处为零的不可约多项式，在不计常数因子的意义下是$P$，而@eq:acrv-field-quotient就是结论。

*第3部分。* 对$X$取$f$、$w$和$P$如@thm:acrv-primitive中所述。由@thm:hodg-functions-exist知存在非常数函数。于是$\mathcal{M}(X) \cong \mathbb{C}(x)[y]/(P) \cong \mathcal{M}(X_P)$。用第1部分。
:::

这就是第2.6节遗留的存在定理的代数形式：每个紧致黎曼面都是某个代数函数的曲面。这种对应关系反转映射的方向（@fig:acrv-dictionary）。例如，设$x, y$为克莱因四次曲线上的仿射坐标，其中$z = 1$和$\zeta = e^{2 \pi i/7}$。由@prop:brc-klein-automorphisms的自同构$\alpha$给出函数域的自同构$\alpha^*$，满足$x \mapsto \zeta^{-1} x$和$y \mapsto \zeta^2 y$。

::: figure fig:acrv-dictionary {fig=g6-acrv-dictionary width=0.95}
左边是曲面，右边是它们的函数域。从$X$到$Y$的$n$次映射$F$对应于反方向上的同态$F^*$，而$\mathcal{M}(X)$是其像的$n$次扩张。关于$X$的$n$次函数是到$\mathbb{P}^1$的映射，它对应于域$\mathbb{C}(f)$的包含。
:::

第二章还预告过，每个超椭圆曲面都有一个已知形式的方程。

::: proposition prop:acrv-hyperelliptic-equation (带有二次函数的曲面) {lean="none: the proof uses the function field of a compact surface and the genus, which Mathlib does not have"}
设$X$为一个亏格为$g$的紧黎曼面，其上有定义在度数为$2$的函数$f$。则$X$与亏格为@prop:brc-hyperelliptic-genus的曲面$y^2 = h(x)$共形等价，其中$h$是具有互异根的次数为$2g + 1$或$2g + 2$的多项式。该共形等价映射将$f$映射到$x$。
:::

::: proof
由@thm:acrv-finite-extension知，对某些$w$和$w^2 + b(f) w + c(f) = 0$，$1, w$是$\mathcal{M}(X)$在$\mathbb{C}(f)$上的基。将$w$换为$w + \frac{1}{2} b(f)$。于是$w^2 = r(f)$满足$r \in \mathbb{C}(t)$。将$w$乘以$f$的有理函数：$r$的分母以及所有一次因子的平方都可消去。因此$w^2 = h(f)$，其中$h$是根互异的多项式。它不是常数，因为$w \notin \mathbb{C}(f)$。多项式$y^2 - h(x)$不可约，因为$h$在$\mathbb{C}(x)$中不是平方。所以$\mathcal{M}(X) \cong \mathbb{C}(x)[y]/(y^2 - h(x))$。在由$y^2 = h(x)$给出的曲面$X_h$上，$x$的次数为$2$，且$y$在一般纤维上取两个值$\pm \sqrt{h(t)}$，因此$\mathcal{M}(X_h)$就是同一个域。该同构将$f$映到$x$，并且来自一个双全纯映射$X_h \to X$。由@prop:brc-hyperelliptic-genus知，$X_h$的亏格为$\lceil \deg h/2 \rceil - 1$，即$g$。
:::

::: check chk:acrv-equivalence
1. 全纯映射$\mathbb{P}^1 \to \mathbb{P}^1$对应于$\mathbb{C}$上哪个满足$z \mapsto z^3 + 1$的同态$\mathbb{C}(z) \to \mathbb{C}(z)$？它的次数是多少？
2. 设$Y$是紧的，且$\mathcal{M}(Y) \cong \mathbb{C}(z)$在$\mathbb{C}$上成立。$Y$是什么？
3. 系数的复共轭是同态$\mathbb{C}(z) \to \mathbb{C}(z)$。为什么它不来自全纯映射？
:::
