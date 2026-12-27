---
title: 两者何时一致
---

## 从方程到和

本节中$X$是 Noether 整正规概形。两类除子在这上面都有意义。设$D$是 Cartier 除子，在$U_i$上的局部方程为$f_i$。对素除子$Y$，选取满足$Y \cap U_i \neq \varnothing$的$i$，并令$v_Y(D) = v_Y(f_i)$。换另一种选择时，$f_i$只相差$\mathcal{O}_{X, y}$中的一个单位，其中$y$是$Y$的泛点。因此
$$ [D] = \sum_Y v_Y(D)\,Y $$ {#eq:lbd-associated-weil}
是有定义的。由@lem:lbd-finite，这个和是有限的，因为只有有限多个$U_i$覆盖$X$。映射$D \mapsto [D]$是同态，并把$f$的主除子映到$\operatorname{div} f$。因此它给出同态$\operatorname{Pic}(X) \to \operatorname{Cl}(X)$。

::: definition def:lbd-factorial (局部阶乘)
**局部阶乘概形**是指所有局部环$\mathcal{O}_{X, x}$都是唯一分解整环的概形。
:::

::: lean def:lbd-factorial
:::

::: theorem thm:lbd-factorial (Weil除子与Cartier除子) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
设$X$是 Noether 整正规概形。

1. 从卡特尔除子到魏尔除子的映射$D \mapsto [D]$是单射的，映射$\operatorname{Pic}(X) \to \operatorname{Cl}(X)$也是单射的。除子$D$有效当且仅当$[D]$有效。
2. 映射$D \mapsto [D]$是双射当且仅当$X$是局部阶乘的。$\operatorname{Pic}(X) \to \operatorname{Cl}(X)$也是如此。
:::

::: proof
1. 若$[D] \geq 0$，则每个$f_i$在$U_i$的余维一的点处是正则的。因此$f_i \in \mathcal{O}_X(U_i)$由@cor:lbd-codim-one得出，且$D$是有效的。逆命题由定义可得。若$[D] = 0$，则$f_i$为单位（由同一推论可知），且$D = 0$。若$[D] = \operatorname{div} f$，则$D$是$f$的主Cartier除子，因为二者具有相同的像。

2. 先设$X$局部阶乘，并设$Y$是素除子。只需找到一个 Cartier 除子$D$，使$[D] = Y$。令$x \in X$。若$x \in Y$，则$Y$在$\mathcal{O}_{X, x}$中由高度为$1$的素理想给出，而该素理想有生成元$f_x \in \mathcal{O}_{X, x}$。若$x \notin Y$，令$f_x = 1$。经过$x$的素除子对应于$\mathcal{O}_{X, x}$中高度为$1$的素理想。因此没有经过$x$的素除子出现在$\operatorname{div} f_x - Y$中。从$X$中去掉出现的有限多个。在剩下的开集$U_x$上，$\operatorname{div} f_x$与$Y$一致。在$U_x \cap U_{x'}$上，$f_x/f_{x'}$的所有阶都是$0$，所以由@cor:lbd-codim-one知它是单位。因此$f_x$是 Cartier 除子$D$的局部方程，且$[D] = Y$。

反之，设每个素除子都是某个 Cartier 除子$D$的$[D]$。令$x \in X$，并令$\mathfrak{p}$是$B = \mathcal{O}_{X, x}$的高度为$1$的素理想。它属于经过$x$的素除子$Y$。令$Y = [D]$，并令$f$是$D$在$x$附近的局部方程。则在$\operatorname{Spec} B$上$\operatorname{div} f = V(\mathfrak{p})$。由@prop:lbd-factorial-ring的证明可知$\mathfrak{p} = (f)$。因此由@prop:kpit-ufd知$B$是唯一分解整环。

若$\operatorname{Pic}(X) \to \operatorname{Cl}(X)$是满射，则每个 Weil 除子都可写成$[D] + \operatorname{div} f = [D + \operatorname{div} f]$。因此第 2 部分中的两个命题等价。
:::

每个正则局部环都是唯一分解整环。这是Auslander与Buchsbaum的定理@auslanderbuchsbaum1959，我们在此不予证明。因此，在每个局部环为正则的诺特整环概形上，Weil除子与Cartier除子一致。对于域上的$\mathbb{P}^n$，我们需要的条件更少，因为$A_i$是多项式环，而唯一分解整环的局部化仍是唯一分解整环。

::: corollary cor:lbd-pic-pn (射影空间上的线丛) {lean="none: the statement uses the Picard group of a scheme, which Mathlib does not have"}
设$k$为一个域，$n \geq 1$。则$\operatorname{Pic}(\mathbb{P}^n_k) \cong \mathbb{Z}$，且由$\mathcal{O}(1)$生成。
:::

::: proof
由@thm:lbd-factorial和@thm:lbd-class-pn可知，该群以生成元$\mathcal{O}(H)$对$H = V_+(x_0)$是$\mathbb{Z}$。由@ex:lbd-hyperplane可知，它同构于$\mathcal{O}(1)$。
:::

## 圆锥

二次锥面是两个群不同的最小例子（@fig:lbd-cone）。

::: proposition prop:lbd-cone (二次锥面) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
设$k$为任意特征的域，$A = k[u, v, w]/(uv - w^2)$，$X = \operatorname{Spec} A$。则$X$是正规的。直线$L = V(u, w)$是素除子，且$\operatorname{div} u = 2L$。其类生成$\operatorname{Cl}(X) \cong \mathbb{Z}/2$。但$\operatorname{Pic}(X) = 0$。
:::

::: proof
*正规性。*$A$中每个元素都有唯一的形式$a(u, v) + w\,b(u, v)$。映射$u \mapsto s^2$，$v \mapsto t^2$，$w \mapsto st$到$k[s, t]$将单项式$u^iv^j$和$wu^iv^j$映为不同的单项式。因此$A$同构于$k[s^2, t^2, st]$，即由偶数次多项式构成的环。由@ex:vspc-cone-normal中的证明可知，这个环是整闭的，该证明在每个域上都成立。

*$L$的类生成它。* 我们有$A/(u, w) = k[v]$。所以$\mathfrak{p} = (u, w)$是素的，并且它是在$(u)$上的极小素理想，因为$w^2 = uv$。它的高度是$1$。在$A_{\mathfrak{p}}$中，元素$v$是单位，且$u = w^2/v$。所以$w$生成极大理想，$v_L(w) = 1$和$v_L(u) = 2$。没有其他高度为$1$的素理想包含$u$。因此$\operatorname{div} u = 2L$。$L$的补集是$A_u = k[u, u^{-1}, w]$的谱，而它是一个唯一分解整环。由@prop:lbd-open，$[L]$生成$\operatorname{Cl}(X)$，并且$2[L] = 0$。

*这个类不为零，在顶点附近也不为零。* 设$\mathfrak{m} = (u, v, w)$，$B = A_{\mathfrak{m}}$。假设$\mathfrak{p}B = fB$。空间$\mathfrak{m}/\mathfrak{m}^2$以$u, v, w$为基，因为$uv - w^2$中没有次数小于$2$的项。$f$的倍数在其中的像的维数至多为$1$。但$u$和$w$线性无关，矛盾。所以$\mathfrak{p}B$不是主理想，因而$\mathfrak{p}$也不是。由@prop:lbd-factorial-ring或其证明可知，$L$在$X$上不是主理想，在$\operatorname{Spec} B$上也不是。

*线丛。* 由@thm:lbd-factorial可知，$\operatorname{Pic}(X)$是$\operatorname{Cl}(X) = \{0, [L]\}$的子群。如果它包含$[L]$，那么对某个Cartier除子$D$有$L = [D]$。$D$在顶点处的局部方程会使$L$在$\operatorname{Spec} B$上成为主理想。所以$\operatorname{Pic}(X) = 0$。
:::

::: figure fig:lbd-cone {fig=g13-lbd-cone width=0.85}
锥面$uv = w^2$与平面$u = 0$。平面沿直线$L$与锥面相切，所以$u$沿$L$的阶为$2$。除顶点外，在$L$的每一点附近都存在一个曲面，使得它沿$L$的阶为$1$。
:::

::: example ex:lbd-projective-cone (射影锥)
设$Q = V_+(uv - w^2)$是$\mathbb{P}^3_k$中的锥面，坐标为$u, v, w, z$，且$L = V_+(u, w)$。当$u \neq 0$时，可以解出$v$，所以$Q \setminus L \cong \mathbb{A}^2_k$。对$v \ne 0$同理，而$D_+(z) \cap Q$是仿射锥。这三个集合都是正规整环的谱；任意两个都相交，并且它们覆盖$Q$。所以$Q$是整的且正规的。由@prop:lbd-open可知，$L$的类生成$\operatorname{Cl}(Q)$。若$mL = \operatorname{div} f$，则$f$在$\mathbb{A}^2_k$上是单位，因此它是常数，且$m = 0$。故$\operatorname{Cl}(Q) = \mathbb{Z}[L]$。

对于平面截面$H = V_+(z)$，我们有$\operatorname{div}(u/z) = 2L - H$。所以$\mathcal{O}_Q(1) \cong \mathcal{O}_Q(H)$的类为$2$。$L$的奇数倍不是Cartier除子，因为$L$在顶点处不是Cartier除子，而$2L$是。所以$\operatorname{Pic}(Q) = 2\mathbb{Z}$。
:::

::: check chk:lbd-factorial
1. 求$v$与$w$在@prop:lbd-cone的锥面上的除数，并验证$\operatorname{div} u + \operatorname{div} v = 2\operatorname{div} w$。
2. 锥上的直线的层$\mathcal{I}_L$在一点处的纤维维数为$2$。是哪一点？该点处$\mathcal{I}_L \otimes \mathcal{I}_L$是否可逆？
3. 证明$\operatorname{Pic}(\mathbb{A}^n_k) = 0$，以及对于锥$X$，证明$\operatorname{Pic}(X \setminus \{\text{vertex}\}) = \mathbb{Z}/2$。利用锥仅有唯一一点处局部环不正则这一事实。
4. 设$A = k[t^2, t^3]$。证明尖点处的局部环不是离散赋值环。证明$t^2$和$t^3$在$\operatorname{Spec} A$上定义了有效的Cartier除子，并求它们作为$k$上的代数的维数。
:::
