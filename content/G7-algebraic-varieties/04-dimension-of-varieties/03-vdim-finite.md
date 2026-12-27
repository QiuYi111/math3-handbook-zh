---
title: 有限态射
---

## 双曲线的两个投影

双曲线 $X = V(xy - 1)$ 上有函数 $x$ 和 $x + y$。它们都是纤维有限的映射 $X \to \mathbb{A}^1$，但表现不同（@fig:vdim-finite）。

- 在$x = 0$上没有点。当$x$趋向$0$时，$X$中的点趋于无穷。
- 令$t = x + y$。在$t$上方的点是方程$x^2 - tx + 1 = 0$的根$x$，其中$y = t - x$。对每个$t$，都有两个点，或者一个二重点。

::: figure fig:vdim-finite {fig=g7-vdim-finite width=0.95}
两条从双曲线$xy = 1$到直线的映射。左图：沿直线$x + y = t$。每条纤维是方程$x^2 - tx + 1$的根的集合。在实数图中，当$\lvert t \rvert < 2$时纤维是空的，因为两个根都不是实数。右图：沿直线$x = c$。对任何域，$0$处的纤维都是空的。
:::

区别在代数上。函数$x$满足方程$x^2 - tx + 1 = 0$，首项系数为$1$，系数在$k[t]$中。因此$k[X] = k[x, 1/x]$作为$k[t]$上的模由$1$和$x$生成。作为$k[x]$上的模，它需要所有幂$1/x, 1/x^2, \dots$，因此不是有限生成的。

::: definition def:vdim-finite (有限映射) {lean="none: Mathlib has no affine open neighbourhoods of points of quasi-projective varieties, so finite morphisms of varieties have no statement there"}
一个准射影簇的态射$\varphi : X \to Y$称为**有限态射**，如果$Y$中的每一点都有一个仿射开邻域$V$，且满足两个性质：集合$\varphi^{-1}(V)$是仿射的，其环$k[\varphi^{-1}(V)]$是通过同态$\varphi^*$对$k[V]$的有限代数。
:::

回想一下，有限代数是指作为模有限生成的代数（A7，@def:intx-finite-algebra）。如果$V$如定义中所述，且$g \in k[V]$，那么$D(g) \subseteq V$也是这样的邻域。在那里有$\varphi^{-1}(D(g)) = D(\varphi^*g)$，而作为$k[V]$上的模的生成元，在允许分母$g$之后也能生成它。同构和闭子集的包含都是有限态射，因为$k[V]$的商由$1$生成。有限代数可以复合。如果有限多个元素$b_i$作为$A$上的模生成$B$，且有限多个$c_j$作为$B$上的模生成$C$，那么乘积$b_ic_j$作为$A$上的模生成$C$。

::: proposition prop:vdim-finite (有限态射的性质) {lean="none: Mathlib has finite algebras and going up, but no finite morphisms of quasi-projective varieties, so their fibres and images have no statement there"}
设$\varphi : X \to Y$是有限态射，$Z \subseteq X$是闭子集。

1. 所有$\varphi$的纤维都是有限的。
2. 像$\varphi(Z)$在$Y$中是闭的，且$\varphi : Z \to \varphi(Z)$是有限态射。
3. $\dim \varphi(Z) = \dim Z$.
:::

::: proof
第1和第2部分可以在@def:vdim-finite的集合$V$上检验，因为这些集合覆盖了$Y$。所以设$X$和$Y$是仿射的，且$B = k[X]$是$A = k[Y]$上的有限代数。

1. 设$x_1, \dots, x_n$是$k$-代数$B$的生成元。每个$x_i$满足方程$x_i^d + a_1x_i^{d - 1} + \dots + a_d = 0$，其中$a_j \in A$（A7，@prop:intx-tower，用于$A$在$B$中的像）。在$q$处的纤维上，$a_j$取固定值$a_j(q)$。因此每个坐标$x_i$在那里至多取$d$个值。
2. 设$I = I_X(Z)$，并设$\mathfrak{a}$是它在$A$中的原像。则$V(\mathfrak{a})$是$\varphi(Z)$的闭包，且$k[Z] = B/I$是它子环$A/\mathfrak{a} = k[V(\mathfrak{a})]$上的有限代数。取$q \in V(\mathfrak{a})$及它在$A/\mathfrak{a}$中的极大理想$\mathfrak{m}$。由躺上定理（A7，@thm:intx-lying-over），$B/I$有素理想$\mathfrak{n}$满足$\mathfrak{n} \cap A/\mathfrak{a} = \mathfrak{m}$；由A7，@prop:intx-field，它也是极大的。于是对点$p \in Z$有$\mathfrak{n} = \mathfrak{m}_p$，且$\varphi(p) = q$。因此$\varphi(Z) = V(\mathfrak{a})$。
3. 开覆盖可以计算维数：由@eq:vdim-open-chains，$\dim Z$是各数$\dim(Z \cap \varphi^{-1}(V))$的最大值，对$\varphi(Z)$和集合$V$也同样成立。当$X$和$Y$是仿射的且$Z$非空时，$A/\mathfrak{a} \subseteq B/I$是整扩张，而这样的环有相同的克鲁尔维数（A7，@cor:intx-dimension）。
:::

::: pitfall pit:vdim-finite-fibres (有限纤维并不足够)
双曲线到$x$轴的投影纤维有限，但它的像$x \ne 0$不是闭集。仅仅要求映射是满射并不能解决问题。把点$(0, 0)$加到双曲线上。簇$V(xy - 1) \cup \{ (0, 0) \}$通过一个双射映到$x$轴。这个映射不是有限态射，因为闭子集$V(xy - 1)$的像不是闭集。
:::

## 投影

::: definition def:vdim-projection (从一点出发的投影）{lean=“none: Mathlib 中不存在从 P^n 的开子集到 P^(n - 1) 的态射”), so the projection from a point has no statement there"}
设$p \in \mathbb{P}^n$，并选取构成在$p$处为零的线性形式空间的一组基的线性形式$L_0, \dots, L_{n - 1}$。**从点$p$出发的投影**是态射$\pi_p : \mathbb{P}^n \setminus \{ p \} \to \mathbb{P}^{n - 1}$，$x \mapsto [L_0(x) : \dots : L_{n - 1}(x)]$。
:::

当$p = [0 : \dots : 0 : 1]$时，这个映射忽略了最后一个坐标。与$x$有相同像的点，是过$p$和$x$的直线上除$p$以外的点。换一组基会把$\pi_p$变成$\mathbb{P}^{n - 1}$的一个射影变换。

::: theorem thm:vdim-projection (投影是有限态射) {lean="none: Mathlib has no projection from a point and no finite morphisms of varieties, so the projective Noether normalization has no statement there"}
设$X \subseteq \mathbb{P}^n$是射影簇。

1. 若$p \notin X$，则$\pi_p : X \to \mathbb{P}^{n - 1}$是有限态射，其像是与$X$同维的射影簇。
2. 设 $X \ne \emptyset$ 和 $r = \dim X$。存在 $r + 1$ 个线性形式 $L_0, \dots, L_r$，它们在 $X$ 中没有公共零点。对于任意这样的形式，映射 $[L_0 : \dots : L_r] : X \to \mathbb{P}^r$ 是有限且满射的。
:::

::: proof
*第一部分。* 选取坐标，使$p = [0 : \dots : 0 : 1]$。像$X' = \pi_p(X)$是$\mathbb{P}^{n - 1}$中的闭集（@cor:mrat-image）。由于$p \notin X$，$I(X)$中某个形式在$p$处不为零。除以一个常数后，它是
$$ F = x_n^d + a_1x_n^{d - 1} + \dots + a_d , \qquad a_i \in k[x_0, \dots, x_{n - 1}] \text{ a form of degree } i , $$ {#eq:vdim-monic-form}
系数在$d \ge 1$中；或者$X$为空，无需证明。设$j < n$，$V = X' \setminus V(x_j)$。集合$V$是仿射的，且$k[V] = k[x_0/x_j, \dots, x_{n - 1}/x_j]$（作为$V$上的函数）。它的原像$X \setminus V(x_j)$也是仿射的，其环在$k[V]$上由多出的一个函数$u = x_n/x_j$生成。将$F = 0$除以$x_j^d$。得到
$$ u^d + \frac{a_1}{x_j}u^{d - 1} + \dots + \frac{a_d}{x_j^d} = 0 $$
系数在$k[V]$中。因此，该环作为$k[V]$-模由$1, u, \dots, u^{d - 1}$生成。对$j = 0, \dots, n - 1$，集合$V$覆盖$X'$。所以$X \to X'$是有限映射。闭集$X'$到$\mathbb{P}^{n - 1}$的包含映射也是有限的，$X \to \mathbb{P}^{n - 1}$同样有限：用集合$\mathbb{P}^{n - 1} \setminus V(x_j)$代替$V$。维数由@prop:vdim-finite可知相同。

*第二部分，一般步骤。* 设$M_0, \dots, M_s$是$X$中没有公共零点的线性无关线性形式。我们证明$[M_0 : \dots : M_s] : X \to \mathbb{P}^s$是有限映射，且$r \le s$。取$M_j$作为前几个坐标$x_0, \dots, x_s$。若$s < n$，则$[0 : \dots : 0 : 1] \notin X$，并从该点作投影。像$X' \subseteq \mathbb{P}^{n - 1}$仍没有满足$x_0 = \dots = x_s = 0$的点，因为投影保持这些坐标。所以我们可以重复此过程，直到进入$\mathbb{P}^s$。由第一部分，$X \setminus V(x_j)$（$j \le s$）的环是$X' \setminus V(x_j)$的环上的有限代数，依此类推。有限代数可以复合，正如我们在@def:vdim-finite之后所见，所以$X \setminus V(x_j)$的环是$\mathbb{P}^s \setminus V(x_j)$的环上的有限代数。因此该映射是有限映射。由@prop:vdim-finite，它的像是闭集，维数为$r$，所以$r \le s$。

*第二部分，这些形式。* 选取$M_0, \dots, M_s$，使它们在$X$中没有公共零点，且$s$尽可能小。它们线性无关。假设$X$在$\mathbb{P}^s$中的像不包含某点$q$。那么，在$q$处为零的那些$M_j$的线性组合中，有$s$个线性无关的组合，它们在$X$中没有公共零点。这与$s$的选择矛盾。所以该映射是满射的，且$s = r$。

*第二部分，所有这样的形式。* 设$L_0, \dots, L_r$在$X$中没有公共零点。如果它们线性相关，就可以去掉一些，一般步骤会得到$r \le r - 1$。所以它们线性无关，该映射是有限映射。它的像在$\mathbb{P}^r$中是闭集，维数为$r$，所以它就是$\mathbb{P}^r$（@exr:vdim-proper-subset）。
:::

定理的仿射形式是诺特正规化定理：对维数为$r$的仿射簇$X \ne \emptyset$，存在坐标中的线性形式，给出有限满射态射$X \to \mathbb{A}^r$（A7，@thm:nlst-noether-normalization）。由$x + y$给出的双曲线是一个例子。

## 什么时候有限纤维就够了

射影簇在无穷远处不缺任何点。因此在射影簇上，对每个态射，有限纤维就足够了。

::: proposition prop:vdim-finite-fibres (射影簇上的有限纤维) {lean="none: Mathlib has no finite morphisms of quasi-projective varieties, so a criterion by finite fibres has no statement there"}
设$X$是射影簇，$\varphi : X \to Y$是到拟射影簇的态射，且所有纤维都是有限的。那么$\varphi$是有限态射。
:::

::: proof
*图像。* 设$X \subseteq \mathbb{P}^n$。图像$\Gamma = \{ (p, \varphi(p)) \}$是$\mathbb{P}^n \times Y$中的闭集，且同构于$X$，而$\varphi$就是到$Y$的投影（@prop:mrat-graph）。固定$q \in Y$。$q$上的纤维是有限的，所以有某个超平面不经过它。选取坐标，使它为$x_0 = 0$。集合$\Gamma \cap V(x_0)$是$\mathbb{P}^n \times Y$中的闭集，所以它在$Y$中的像是闭集（@thm:mrat-complete），且不含$q$。把$Y$换成$q$的一个仿射开邻域，使它在这个像之外；把$X$换成它的原像。现在$x_0$在$\Gamma$上不为零。所以$\Gamma$是$U_0 \times Y$中的闭集，其中$U_0 \cong \mathbb{A}^n$是集合$x_0 \ne 0$。因此$\Gamma$是仿射的。

*一个分次环。* 设$A = k[Y]$，设$J \subseteq A[x_0, \dots, x_n]$是由关于$x$齐次且在$\Gamma$上为零的多项式生成的理想，并设$R = A[x_0, \dots, x_n]/J$。这是一个分次环，每一部分$R_d$都是有限生成的$A$-模。目标是缩小$Y$，并找到一个$d \ge 1$满足如下性质：有限个函数$m/x_0^{d - 1}$（其中$m$是次数为$d - 1$的单项式）作为$A$-模生成$k[\Gamma]$。设$M = R/x_0R$。集合$\Gamma$是$J$在$\mathbb{P}^n \times Y$中的零点集（@prop:mrat-product）。把这些多项式的系数在$q$处求值。得到的线性形式在$\mathbb{P}^n$中与$x_0$没有公共零点。由射影零点定理（@thm:pvar-nullstellensatz），它们与$x_0$一起生成某个次数$d \ge 1$的所有形式。所以模去$J$和$x_0$后，每个次数为$d$的形式都等于一个系数在$\mathfrak{m}_q$中的形式，即
$$ M_d = \mathfrak{m}_q M_d . $$

*再次缩小$Y$。* 由中山引理（A6，@thm:jrad-nakayama），作用于$M_d$在$\mathfrak{m}_q$处的局部化，该局部化为$0$。由于$M_d$是有限生成的，存在$f \in A$，使$f(q) \ne 0$且$fM_d = 0$。把$Y$换成$D(f)$，即处处允许分母$f$。那么$M_d = 0$，所以$R_d = x_0R_{d - 1}$。当$e \ge d$时，模$R_e$由$R_d$与次数为$e - d$的单项式之积生成，所以也有$R_e = x_0R_{e - 1}$，归纳可得
$$ R_e = x_0^{e - d + 1}R_{d - 1} \qquad (e \ge d - 1) . $$ {#eq:vdim-graded-step}

*$\Gamma$的环。* 代数$k[\Gamma]$在$A$上由函数$x_i/x_0$生成。所以它的每个元素都是$G/x_0^e$，其中$G \in R_e$，且可以取$e \ge d - 1$。由@eq:vdim-graded-step，它等于$H/x_0^{d - 1}$，其中$H \in R_{d - 1}$。因此，有限个函数$x^\alpha/x_0^{d - 1}$（$\lvert \alpha \rvert = d - 1$）作为$A$-模生成$k[\Gamma]$。这正是@def:vdim-finite在$q$附近的条件。
:::

::: check chk:vdim-finite
1. 映射$\mathbb{A}^1 \to \mathbb{A}^1$、$t \mapsto t^3 - t$是有限的吗？$t$满足哪一个首一方程？
2. 从点$[0 : 1 : 0]$投影二次曲线$V(xz - y^2) \subseteq \mathbb{P}^2$。用参数化$[s^2 : st : t^2]$时，你得到哪个映射$\mathbb{P}^1 \to \mathbb{P}^1$？各纤维有多少个点？
3. 为什么一般情况下，从$X$的点$p$作投影，在$X$整体上不是态射？@thm:vdim-projection的证明在哪里用到了$p \notin X$？
:::
