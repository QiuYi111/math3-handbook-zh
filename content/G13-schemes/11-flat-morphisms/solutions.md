---
title: 答案与解法
---

## 自我检测

::: answer chk:flm-opening
1. $x^3y^2 = (xy)^2x = t^2x$和$xy = t$。所以该元素是$t \cdot 1 + t^2 \cdot x + 1 \cdot y^4$。
2. 恰好是$c \neq 0$时。那么$xy - c$不可约。对于$c = 0$，我们有$x \cdot y = 0$。平坦性看不出这个差别：两种情况下，这个环在$k$上的基都相同。
3. 这个环是$k[t, 1/t]$，是$k[t]$的局部化，所以是平坦的。只有$t = 0$处的纤维是空的。
4. 类为$tx - 1$。它被$t$消去，但它不是$0$，因为$t^2x - t$不能整除$tx - 1$。
:::

::: answer chk:flm-flat
1. 模$\mathbb{Z}/6$有挠，所以它不是$\mathbb{Z}$上的平坦模。对$A = \mathbb{Z} \times \mathbb{Z}$，模$A/I = \mathbb{Z} \times 0$是$A$的直和项，所以它是平坦的。像既开又闭。
2. 它对任意$n$都平坦。对于$n \ge 1$，环是$\mathbb{Z}[1/n]$；对于$n = 0$，是零环。只有$n = 1$时它才是忠实平坦的：对于$n \ge 2$，整除$n$的素数是缺失的。
3. 各分支是平面$t = 0$、$x = 0$和$y = 0$。第一个分支盖在点$t = 0$上。所以由@prop:flm-curve的第3部分可知，该概形在$t$-线上不是平坦的。
4. 一般不是。态射$X_T \to X$是$T \to S$的基变换，而不是$X \to S$的基变换。对$X = S = \mathbb{A}^1_k$和原点$T$，它是$T \to S$，而这不是平坦的。
:::

::: answer chk:flm-dimension
1. 多项式$x^2 + 2$模$5$不可约，因为$-2 = 3$不是平方。所以$(5, x^2 + 2)$是闭点，维数为$2 = 1 + 1$。素理想$(x)$位于$(0)$之上。它的高度为$1$，在一般纤维$\mathbb{A}^1_{\mathbb{Q}}$中是闭点。维数为$1 = 0 + 1$。
2. 源的局部环是 $k$，维数为 $0$。基的维数是 $2$，纤维是 $\operatorname{Spec} k$，其维数为 $0$。但 $0 \neq 2 + 0$。
3. 设$(a, b)$为像。则$a = 1 + xy$和$b = az + x$。对于$a \neq 0$，纤维是曲线$xy = a - 1$带有$z = (b - x)/a$。对于$a = 0$和$b \neq 0$，得到$x = b$和$y = -1/b$，且$z$是自由的。对于$a = b = 0$，得到$x = 0$和$a = 1$，因此该纤维为空。其余的纤维维数均为$1$。平坦态射没有维数为$2$的纤维，因为@eq:flm-equal-dimension给出$3 - 2 = 1$。（此处态射由@exr:flm-miracle可知是平坦的。）
4. 它用于第一个公式。$\dim X$在点$x$处计算，这要求所有经过$x$的分支维数都与$X$相同。$\mathbb{A}^1_S$与$\mathbb{A}^2_S$的不交并是$S$上的一个例子。$S$与空间中一个平面和一条直线的并的乘积是另一个例子。
:::

::: answer chk:flm-generic
1. 取 $a = 6$。在 $\mathbb{Z}[1/6]$ 上，该模是 $\mathbb{Z}[1/6][x]/(x^2 - x)$，以 $1, x$ 为基，秩为 $2$。
2. 不行。我们有$\mathbb{Q}_a = \mathbb{Q}$。$\mathbb{Q}$中的两个元素在$\mathbb{Z}[1/a]$上线性相关，而$\mathbb{Q}$不能由一个元素生成。$\mathbb{Q}$不是$\mathbb{Z}$上有限型代数的有限生成模。
3. 像集非空，且是闭集；由@thm:flm-open，它也是开集。因为$S$连通，所以像集是$S$。
4. 是的，这个环在$\mathbb{Z}$上是自由的，基为$1, x$，因此该态射是平的，且是有限型的。
:::

::: answer chk:flm-smooth
1. 纤维是$M/tM = k[x]_{(x)}$。元素$x$和$x - t$的像都是$x$，且乘以$x$的映射是单射，所以引理适用。元素$t$的像是$0$，引理不适用。
2. 它是平坦的，因为$\mathbb{Z}[i]$是自由的。在$p$处的纤维是$\operatorname{Spec}\mathbb{F}_p[x]/(x^2 + 1)$。它在$p \neq 2$处是光滑的，在$p = 2$处是$\operatorname{Spec}\mathbb{F}_2[x]/(x + 1)^2$。因此，该态射在所有点上都是光滑的，除了$(1 + i)$。
3. 这用于关系式$\sum_i p_iu_i = 0$成立的情形。对直线上的原点，取$P = A = k[t]$、$J = (t)$和$r = 0$。于是$J' = tA_{(t)}$属于$\mathfrak{p}R'$，但$\mathfrak{p}J' = t^2A_{(t)}$严格包含于$J'$。
4. 不对。环$k[t, x]/(x(tx - 1)^2)$在$k[t]$上平坦：由$t$给出的非零多项式都不是零因子，因为它与$x$及$tx - 1$互素。对于$t = 0$，纤维是$\operatorname{Spec} k[x]/(x)$，它是光滑的。对于$t = c \neq 0$，点$x = 1/c$是二重点。坏点$x = 1/t$当$t \to 0$时趋于无穷远。这些点的集合在$X$中是闭的，但它在直线上的像不是闭集。
:::

::: answer chk:flm-limits
1. 在$\mathbb{A}^1$中，闭子概形$tx = 1$在$t$-线上平坦，并且在$0$处的纤维为空。所以极限是空集。在$\mathbb{P}^1$中，用坐标$(w : x)$，方程是$tx = w$。对于$t = 0$，它是$w = 0$，所以极限是无穷远点。
2. 去掉分母后的方程是$ty = x$。环$k[t, x, y]/(ty - x) \cong k[t, y]$在$k[t]$上平坦。对于$t = 0$，我们得到$x = 0$，即$y$轴。
3. $\mathbb{P}^n_k \times C$的子概形$Y \times C$在$C$上平坦（由@prop:flm-permanence，因为$Y$在$k$上平坦），并且延拓了$Z^\ast$。由@thm:flm-limit中的唯一性，它就是平坦闭包。它在$o$上的纤维是$Y$到$\kappa(o)$的基变换。
4. 我们有 $z(xz - ayw) - x(z^2 - a^2w(x + w)) = -aw(yz - ax(x + w))$。所以 $h = w(yz - ax(x + w))$在 $(I : a^\infty)$中。对于 $a = 0$，理想 $I$变为 $(z^2, xz)$，而 $h$变为 $wyz$，它不在其中。所以 $h \notin I$。
:::

::: answer chk:flm-hilbert
1. 二次曲线位于一个平面内，其希尔伯特多项式为$2m + 1$。两条异面直线的希尔伯特多项式为$2m + 2$，所以不可能。二重线$z = x^2 = 0$是次数为$2$的平面曲线，其希尔伯特多项式为$2m + 1$。这是可能的：取$z = x^2 - tyw = 0$。
2. 这是一个常数$r$。在连通基底上的平坦射影点族中，各点$z$（属于$Z_s$）的数目$\dim_{\kappa(s)}\mathcal{O}_{Z_s,z}$之和是常数。
3. 对于$t \neq 0$，三个点的行列式为$t \neq 0$，因此没有线性形式在这三个点上消失。极限由三个点$(1 : 0 : 0)$、$(0 : 1 : 0)$、$(1 : 1 : 0)$组成，且有$z$在这三个点上消失。这并不矛盾。理想$J_0$不含线性形式，其希尔伯特函数为$1, 3, 3, \dots$。它刻画了这个极限，但比所有在极限上消失的形式构成的理想要小。这两个理想在充分高的次数上一致。
4. 不是。$t = c \neq 0$时的纤维是点$x = 0$，其上多项式为$1$。$t = 0$时的纤维是$\mathbb{P}^1$，其上多项式为$m + 1$。
:::

::: answer chk:flm-descent
1. 在$M = K$的阿米特尔复形中针对$K \to L$，我们有$d(x) = 1 \otimes x - x \otimes 1 = 0$。因此$x$由$K$经@thm:flm-amitsur得到。
2. 核由挠元素组成。因此，该映射不是单射，当且仅当$M$有挠元素。一般情形的证明不成立：在$\otimes\,\mathbb{Q}$之后序列是正合的，但$\mathbb{Q}$在$\mathbb{Z}$上不是忠实平坦的，所以这不能推出之前的正合性。
3. $B$-模是一对$A$-模$(N_1, N_2)$。有$N \otimes B = \prod_{i,j} N_i$和$B \otimes N = \prod_{i,j} N_j$，因此$\varphi$是一族$A$-模的同构$\varphi_{ij} : N_i \to N_j$，其中$i, j \in \{1, 2\}$。余循环条件为$\varphi_{il} = \varphi_{jl}\varphi_{ij}$。它给出$\varphi_{ii} = \operatorname{id}$和$\varphi_{21} = \varphi_{12}^{-1}$。因此，一个下降数据就是一个同构$N_1 \to N_2$。
4. 我们沿乘法$B \otimes B \otimes B \to B$拉回@eq:flm-cocycle。三个映射都变为$\psi$，因此$\psi = \psi \circ \psi$。由于$\psi$是同构，故$\psi = \operatorname{id}$。
:::

::: answer chk:flm-galois
1. $\sigma(cz) = i\bar{c}\bar{z} = \bar{c}\sigma(z)$且$\sigma^2(z) = i\,\overline{i\bar{z}} = i(-i)z = z$。固定向量是$1 + i$的实数倍，因为$i(1 - i) = 1 + i$。
2. 取 $Y = \operatorname{Spec}\mathbb{C}$。我们有 $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$，所以 $Y_{\mathbb{C}} \cong X_{\mathbb{C}}$是两个点。对于 $Y$，共轭交换这两个点，而对于 $X$，它保持这两个点不变。
3. 它同构于$\mathbb{P}^1_{\mathbb{R}}$，可用映射$(u : v) \mapsto (u^2 - v^2 : 2uv : u^2 + v^2)$看出。它有实点，因此不同构于$Q$。
4. 该作用在$L$上是线性的，不是半线性的。若$s \neq \operatorname{id}$，则存在$c \in L$使$s(c) \neq c$，于是对$v \neq 0$有$s(cv) = cv \neq s(c)s(v)$。这里$V^G = V$在$K$上的维数为$n[L : K]$。
:::

::: answer chk:flm-computing
1. 有$uF = ut(x_0 - tx_1) = x_0 - tx_1$模$1 - ut$。因此$x_0 - tx_1$属于$(I : t^\infty)$，并且生成这个理想。$t = 0$时它等于$x_0$，极限是点$(0 : 1)$。
2. 在仿射直线上，当$t = 0$时，$F_1 = tx - 1$变为$-1$，极限为空。用$w$表示无穷远点时，形式为$tx - w$，它变为$-w$。因此齐次形式找到了无穷远处的极限，而另一种形式把它丢掉了。
3. 方程$\omega v^2 = v$的解为$0$和$\omega^{-1} = \omega^2$。因此$\omega^2$是$\mathbb{F}_2$上的一组基。条件@eq:flm-norm即$\omega \cdot \omega^2 = 1$。
4. 由@prop:flm-limit-hilbert，对所有形式$F_i$，个数相等。所以程序有错，或者输入不是齐次的。
:::

## 练习题

::: solution exr:flm-integers
在$\mathbb{Z}[x]/(2x)$中，元素$x$既不是$0$，也不满足$2x = 0$。所以这个环有挠元素，不是平坦的。环$\mathbb{Z}[x]/(2x - 1) = \mathbb{Z}[1/2]$是一个局部化。它平坦但不忠实平坦，因为$2$处的纤维为空。环$\mathbb{Z}[x]/(x^2 - 2)$是以$1, x$为基的自由环，因此是忠实平坦的。
:::

::: solution exr:flm-two-points
这两个点的理想是$(x(x - t))$。环$k[t, x]/(x^2 - tx)$在$k[t]$上以$1, x$为基自由，因此是平坦的。极限是$x^2 = 0$，即在$0$处的一个二重点。同样地，$n$个点的理想是$\prod_{i = 0}^{n - 1}(x - it)$，其中$x$的次数为$n$的首一多项式。商环是秩为$n$的自由模，极限是$x^n = 0$。
:::

::: solution exr:flm-fibre-dimensions
设$(a, b)$为目标上的一个点。

对于$(x, y) \mapsto (x, xy)$：若$a \neq 0$，则纤维是点$(a, b/a)$，维数为$0$。在$(0, 0)$上，纤维是直线$x = 0$，维数为$1$。当$(0, b)$且$b \neq 0$时，纤维为空。

对于$(x, y) \mapsto (x^2, xy)$：若$a \neq 0$，则$x^2 = a$且$y = b/x$。其维数为$0$。在$(0, 0)$上，纤维是$x^2 = xy = 0$，即带有嵌入点的直线$x = 0$，维数为$1$。当$(0, b)$且$b \neq 0$时，纤维为空。

由@cor:flm-equal-dimension，平坦态射的纤维维数只能是$2 - 2 = 0$。因此这两个态射都不平坦。
:::

::: solution exr:flm-nodal-polynomial
设 $T = k[w, x, y, z]/I$。由 $F(1, 0, 0) = 0$可知 $F \in (x, y)$。理想 $zT$被 $x$、$y$和 $z$所消去，因此在度数 $m \ge 1$上由元素 $w^{m - 1}z$张成。它们不是 $0$：一个属于 $I$的元素，以 $z$的多项式形式表示，其 $z$项的系数位于 $(x, y) \subseteq k[w, x, y]$中，而 $w^{m - 1}$并不在此之中。所以 $zT$在每个度数 $m \ge 1$上的维数为 $1$。

商$T/zT$是$k[w, x, y]/(F)$。对于$m \ge d$，其在度数$m$上的维数是
$$ \binom{m + 2}{2} - \binom{m - d + 2}{2} = dm - \frac{d(d - 3)}{2} . $$
所以$I$的希尔伯特多项式是$dm - d(d - 3)/2 + 1$。当$d = 3$时，它是$3m + 1$，与扭曲三次曲线的情形相同，而@eq:flm-cubic-limit就是这一情形。
:::

::: hint exr:flm-closed-open
将$I \to A$与$A/I$作张量积。一个满足$I = I^2$的有限生成理想，由满足$e^2 = e$的元素$e$生成。
:::

::: solution exr:flm-closed-open
1. 设$\operatorname{Spec} A \subseteq X$为开集，并设$I$是$Z$在其上的理想。它是有限生成的，由@prop:mph-presentation（对于$A \to A/I$）生成。由于$A/I$是$A$上的平坦模，包含映射$I \to A$给出单射$I \otimes_A A/I = I/I^2 \to A/I$。这个映射是$0$。所以$I = I^2$。由纳卡雅马引理，存在$e \in I$使得$(1 - e)I = 0$。于是$e^2 = e$且$I = (e)$。所以$V(I) = V(e) = D(1 - e)$是开集。
2. 设$A = \prod_{n \ge 1}\mathbb{F}_2$，并设$I$为仅含有限个 1 的序列构成的理想。由@exr:flt-not-projective，每个$A$-模都是平坦的，因此$V(I) \to \operatorname{Spec} A$是平坦闭浸入。假设$V(I)$是开集。那么$D(I) = \operatorname{Spec} A \setminus V(I)$是闭集，因此是拟紧的。设$e_n$是在前$n$个位置为 1 的序列。那么$D(I) = \bigcup_n D(e_n)$，并且集合$D(e_n)$递增。所以对某个$n$有$D(I) = D(e_n)$。但在第$n + 1$位为$0$的序列构成的素理想属于$D(e_{n + 1})$，而不属于$D(e_n)$。矛盾。
:::

::: solution exr:flm-node
我们有$s^2(s^2 - 1)^2 = (s^2 - 1)^2 \cdot s^2$，所以$y^2 - x^2(x + 1)$映射到$0$。元素$x^i$和$x^iy$构成$A$在$k$上的一组基。它们的像在$s$中的次数分别为$2i$和$2i + 3$。这些次数都不同，所以这个映射是单射。它是有限的，因为$s$是首一多项式$X^2 - (x + 1)$的零点。

设$\mathfrak{m} = (x, y) \subseteq A$为节点的理想。由$x$和$y$生成的$k[s]$的理想是$(s^2 - 1)$，因为$y$映射到$s(s^2 - 1)$。所以$k[s]/\mathfrak{m}k[s]$在$A/\mathfrak{m} = k$上的维数是$2$。如果$k[s]$是$A$上的平坦模，那么$k[s]_{\mathfrak{m}}$将是$A_{\mathfrak{m}}$上的自由模（@thm:flt-local-free），其秩为$2$。但$s = y/x$位于$A$的分式域中。所以它在这个分式域上的秩是$1$。矛盾。
:::

::: solution exr:flm-three-points
1. 在$k[t, x, y]$中令$J = (x^2 - tx,\ xy,\ y^2 - ty)$。商空间在$k[t]$上由$1, x, y$张成。当$t \neq 0$时，这三个点是$J$的零点，且$1, x, y$是它们上的线性无关函数。因此$1, x, y$是$k[t]$上的基，商空间是平坦的，并且在$t \neq 0$上它是这三个点的环。极限是$(x^2, xy, y^2)$。
2. 这些点位于$y = x^2$上，它们的$x$坐标是$x^3 - t^2x$的零点。当$t \neq 0$时，这些点互不相同，因为$2 \neq 0$。环$k[t, x, y]/(y - x^2,\ x^3 - t^2x)$在$k[t]$上是自由的，基为$1, x, x^2$。极限是$(y - x^2,\ x^3)$。

这两个极限都是环维数为$3$的单点。它们不同构。在第一个环中，极大理想$(x, y)$需要两个生成元，因为它的平方是$0$。第二个环是$k[x]/(x^3)$，其极大理想由$x$生成。
:::

::: solution exr:flm-generic-fibre
设$x \in X$，并设$\operatorname{Spec} A$是$f(x)$的一个仿射开邻域。它包含$S$的一般点$\eta$，因为$\eta$属于每个非空开集。设$\operatorname{Spec} B$是$x$的一个仿射开邻域，其像落在$\operatorname{Spec} A$中。$\eta$的素理想$\mathfrak{p}_0$落在$f(x)$的素理想$\mathfrak{p}$之下，因为$S$是不可约的。由下行性质（@thm:flt-going-down），存在$B$的一个素理想位于$\mathfrak{p}_0$之上。所以$\eta \in f(X)$。

我们没有用到“有限型”。原点在仿射直线中的包含是有限型的，但不平坦，且不与一般纤维相交。
:::

::: solution exr:flm-squares
1. 每个单项式$x^ay^b$都可以唯一地写成$1, x, y, xy$中的某个元素乘以位于$x^2$和$y^2$中的单项式。因此这四个单项式是$k[x, y]$在$k[x^2, y^2]$上的一组基。自由模是平坦的。
2. 过原点的纤维是$\operatorname{Spec} k[x, y]/(x^2, y^2)$，只有一个点，其环的维数为$4$。我们有$k[x, y] = A[x, y]/(x^2 - a, y^2 - b)$，其中$A = k[a, b]$。导数的行列式为$4xy$。若$\operatorname{char} k \neq 2$，则$f$在满足$xy \neq 0$（@lem:smo-minor）的点处光滑。在其他点处，导数$2x\,dx$和$2y\,dy$不生成该理想，因此$\Omega \otimes \kappa$不是$0$。纤维的维数为$0$，所以$f$在这些点处不光滑。若$\operatorname{char} k = 2$，则$\Omega$是秩为$2$的自由模，且$f$在任何点处都不光滑。
:::

::: solution exr:flm-degree
1. 设$\operatorname{Spec} A \subseteq S$为开集，且$f^{-1}(\operatorname{Spec} A) = \operatorname{Spec} B$，其中$A$是诺特环。则$B$作为$A$-模是有限表示且平坦的，因此是局部自由的（@prop:flt-projective）。它在每个点的一个开邻域内都有基。所以它的秩是$S$上的局部常值函数。由于$S$连通，这个秩为常值。在$s$处的秩为$\dim_{\kappa(s)}(B \otimes_A \kappa(s))$，而$B \otimes_A \kappa(s)$是纤维$X_s$的环。
2. 若$X \neq \varnothing$，则某个纤维非空，因此$\deg f \ge 1$。于是所有纤维的环都不为$0$，且$f$是满射。令$\deg f = 1$。对$A$的素理想$\mathfrak{p}$，环$B \otimes_A \kappa(\mathfrak{p})$的维数为$1$，且$1 \neq 0$生成它。由中山引理，$1$生成$B_{\mathfrak{p}} \cong A_{\mathfrak{p}}$。因此，$A_{\mathfrak{p}} \to B_{\mathfrak{p}}$是秩为$1$的自由模之间的满射，并且是双射。故$A \to B$是同构。
:::

::: hint exr:flm-sequence
第二部分，令$u \in M$，且$b_1u \in \mathfrak{m}M$。写出$b_1u = \sum_i a_iu_i$，其中$a_i \in \mathfrak{m}$。这是$M/b_1M$中的一个关系，且是平凡的。
:::

::: solution exr:flm-sequence
1. 设$M_i = M/(b_1, \dots, b_i)M$。我们对$i$归纳。设$M_i$是$A$上的平坦模。它在$B$上有限生成。由假设，$b_{i + 1}$在$M_i/\mathfrak{m}M_i = (M/\mathfrak{m}M)/(b_1, \dots, b_i)(M/\mathfrak{m}M)$上是单射。由@lem:flm-slicing，它在$M_i$上也是单射，并且$M_{i + 1} = M_i/b_{i + 1}M_i$在$A$上是平坦模。
2. 设$N = M_i$，且$b = b_{i + 1}$。则$N$和$N/bN$都是$A$上的平坦模，且$b$在$N$上是单射。设$u \in N$，且$bu \in \mathfrak{m}N$。于是$bu = \sum_j a_ju_j$，其中$a_j \in \mathfrak{m}$且$u_j \in N$。在$N/bN$中，这给出$\sum_j a_j\bar{u}_j = 0$。由@thm:flt-equational，存在$c_{jl} \in A$和$v_l \in N$，使得对所有$l$都有$\sum_j a_jc_{jl} = 0$，且对某些$w_j \in N$有$u_j = \sum_l c_{jl}v_l + bw_j$。所以$bu = \sum_j a_ju_j = b\sum_j a_jw_j$。由于$b$在$N$上是单射，得到$u = \sum_j a_jw_j \in \mathfrak{m}N$。因此$b$在$N/\mathfrak{m}N$上是单射。
:::

::: hint exr:flm-quotient
比较点$x^2 = xy = y^2 = 0$处纤维的维数与该扩张的分式域扩张次数。
:::

::: solution exr:flm-quotient
1. 次数为$d$的单项式会乘上$(-1)^d$。由于在$k$中$1 \neq -1$，所以环$R$由只含偶次单项式的多项式组成。每个这样的单项式都是单项式$x^2$、$xy$、$y^2$的乘积。故$R = k[x^2, xy, y^2]$。环$k[x, y]$由$x$和$y$在$R$上生成，而它们是整元的，所以它在$R$上是有限的。

   设$\mathfrak{m} = (x^2, xy, y^2) \subseteq R$。环$k[x, y]/(x^2, xy, y^2)$作为$k$上的模时，维数为$3$。若$k[x, y]$在$R$上是平坦的，则$k[x, y]_{\mathfrak{m}}$是$R_{\mathfrak{m}}$上的自由模，秩为$3$（@thm:flt-local-free）。该秩是$k(x, y)$在$R$的分式域$E$上的扩张次数。我们有$y = x \cdot (xy)/x^2 \in E(x)$和$x^2 \in E$。因此这个次数至多为$2$。这导致矛盾。
2. 在$D(x^2) \subseteq \operatorname{Spec} R$上，环$k[x, y]$成为$k[x, y, 1/x^2]$。每个元素都是偶部与奇部之和，而奇$G$是$x \cdot (xG)/x^2$。因此该环在$R[1/x^2]$上是自由的，基为$1, x$。同样地，它在$D(y^2)$上也是自由的。由于$(xy)^2 = x^2y^2$，包含$x^2$和$y^2$的素理想也包含$\mathfrak{m}$。所以该态射在点$\mathfrak{m}$之外是平坦的。
:::

::: hint exr:flm-isomorphism
第一部分：令$\mathfrak{p} \supseteq I$，并设$\mathfrak{p}_0 \subseteq \mathfrak{p}$在$I$上极小。证明$\mathfrak{p}_0 \in Z$，并提升$\mathfrak{p}_0 \subseteq \mathfrak{p}$。第二部分：先证明$f$是同胚。
:::

::: solution exr:flm-isomorphism
1. 我们证明$Z = V(I)$，其中$I$是$A \to B/J$的核。设$\mathfrak{p} \in Z$。映射$q$是满射，因此$\mathfrak{p}$是$V(J)$的某个素理想在映射下的像，且它包含$I$。反之，设$\mathfrak{p} \supseteq I$。选取一个在$I$上极小的素理想$\mathfrak{p}_0 \subseteq \mathfrak{p}$。映射$A/I \to B/J$是单射，所以$(B/J)_{\mathfrak{p}_0} \neq 0$。该环的一个素理想给出$V(J)$的一个素理想，后者位于$I$与$\mathfrak{p}_0$之间的某个素理想之上，而它正是$\mathfrak{p}_0$。所以$\mathfrak{p}_0 \in Z$。设$\mathfrak{q}$是位于$\mathfrak{p}$之上的素理想。由下行性质，存在位于$\mathfrak{p}_0$之上的素理想$\mathfrak{q}_0 \subseteq \mathfrak{q}$。则$\mathfrak{q}_0 \in q^{-1}(Z) = V(J)$，所以$\mathfrak{q} \in V(J)$，且$\mathfrak{p} \in Z$。
2. 投影$q : Y_K \to Y$是忠实平坦的，因为它是$\operatorname{Spec} K \to \operatorname{Spec} k$的基变换。同样地，$X_K \to X$和$X_K = X \times_Y Y_K$也具有这一性质。

   *双射。* 由于$f_K$和$q$是满射，$f$是满射。设$y \in Y$，并设$E$为$Y_K$在$y$上方某点的剩余域。将$f$基变到$\operatorname{Spec} E$后是同构，因为它是$f_K$的基变换。所以$X_y \times_{\operatorname{Spec} \kappa(y)} \operatorname{Spec} E$是一个点。它映满$X_y$（@exr:fpr-surjective）。因此$X_y$是一个点。

   *同胚。* 设$F \subseteq X$为闭集。集合$q^{-1}(f(F))$是$f_K$把$F$在$X_K$中的原像映射所得的像，因为$X_K = X \times_Y Y_K$。所以它是闭集。对$Y$的仿射开集应用第1部分，可知集合$f(F)$是闭集。因此$f$是闭的连续双射。

   *同构。* 设$x \in X$，设$V = \operatorname{Spec} A$是$f(x)$的仿射开邻域，且$U \subseteq f^{-1}(V)$是$x$的仿射开邻域。集合$f(U)$是开集，因此它包含某个满足$g \in A$的$D(g) \ni f(x)$。于是$f^{-1}(D(g))$是$U$的基本开集，它属于$g$的像，所以它是仿射的。因此，在$f(x)$附近，$f$由同态$A_g \to R$给出。它在$\otimes_k K$之后，即忠实平坦基变换$A_g \to A_g \otimes_k K$之后，成为同构。由@prop:flt-faithful-module，它是同构。
:::

::: hint exr:flm-finite
$B \otimes_A A'$的每个元素都是有限和$\sum_i b_i \otimes a_i'$。
:::

::: solution exr:flm-finite
1. 设$B \otimes_A A'$在$A'$上由有限多个元素生成。每个元素都是形如$\sum_i b_i \otimes a_i'$的有限和，其中$b_i \in B$。设$N \subseteq B$是由所有这些$b_i$生成的$A$-子模。则$N \otimes_A A' \to B \otimes_A A'$是满射。所以$(B/N) \otimes_A A' = 0$，且$B/N = 0$，因为$A'$是忠实平坦的。因此$B = N$在$A$上是有限的。
2. 设$A = \mathbb{Z}[\sqrt{-5}]$、$w = 1 + \sqrt{-5}$和$M = (2, w)$。这个理想不是主理想（@sec:lbd-opening）。由于$w\bar{w} = 6$，我们有$M_3 = wA_3$，因为$2 = w\bar{w}/3$。另外$M_2 = A_2$。设$A' = A_2 \times A_3$。数$2$和$3$生成单位理想，所以$A \to A'$是忠实平坦的。模$M \otimes_A A' = M_2 \times M_3$是$A'$上秩为$1$的自由模。
:::

::: hint exr:flm-real-forms
把$Y_{\mathbb{C}}$的共轭与$v \mapsto \bar{v}$复合，并使用@cor:lbd-automorphisms。第3部分：选取$\mathbb{C}^2$的一组基，形如$e_1$、$M\bar{e}_1$。
:::

::: solution exr:flm-real-forms
1. 设$c_Y$是$Y_{\mathbb{C}}$的共轭，看作概形$\mathbb{P}^1_{\mathbb{C}}$的自同构，并设$c_0$为$v \mapsto \bar{v}$。则$c_Y \circ c_0$是$\mathbb{C}$上的自同构。由@cor:lbd-automorphisms，它是$v \mapsto Mv$，其中$M \in \operatorname{GL}_2(\mathbb{C})$。所以$c_Y$是$v \mapsto M\bar{v}$。由$c_Y^2 = \operatorname{id}$得到$M\overline{M} = \lambda \cdot 1$，其中$\lambda \in \mathbb{C}^\times$。于是$\overline{M} = \lambda M^{-1}$，从而也有$\overline{M}M = \lambda \cdot 1$。该等式的复共轭为$M\overline{M} = \bar{\lambda} \cdot 1$。所以$\lambda = \bar{\lambda}$。对$c \in \mathbb{C}^\times$，矩阵$cM$在$\mathbb{P}^1_{\mathbb{C}}$上给出同一个映射，并把$\lambda$变为$\lvert c \rvert^2\lambda$。因此我们可以取$\lambda = \pm 1$。
2. 设$\lambda = 1$。则$\sigma(v) = M\bar{v}$是$\mathbb{C}^2$上的半线性作用。由@thm:flm-galois，$\mathbb{C}^2$有一组由不动向量组成的基。设$g$是以这些向量为列的矩阵，所以$M\bar{g} = g$。则$c_Y(gv) = M\bar{g}\bar{v} = g\bar{v}$。因此，$\mathbb{P}^1_{\mathbb{C}}$的自同构$g$把$c_0$变为$c_Y$。由@prop:flm-galois-morphisms，它来自同构$\mathbb{P}^1_{\mathbb{R}} \to Y$。
3. 设$\lambda = -1$和$J(v) = M\bar{v}$。则$J$是半线性的，且$J^2 = -\operatorname{id}$。取$e_1 \neq 0$和$e_2 = J(e_1)$。若$e_2 = ce_1$，则$-e_1 = J(e_2) = \bar{c}e_2 = \lvert c \rvert^2e_1$，这不可能。所以$e_1, e_2$是基。设$g$是以$e_1, e_2$为各列的矩阵。则
   $$ J(ze_1 + we_2) = \bar{z}e_2 - \bar{w}e_1 , $$
   因此$J(gv) = g\,j(v)$，其中$j(z, w) = (-\bar{w}, \bar{z})$是@ex:flm-real-structure的映射。由@ex:flm-conic，$j$是圆锥曲线$Q$的共轭。如同第2部分，我们得到$Q \cong Y$。

   每种形式都同构于$\mathbb{P}^1_{\mathbb{R}}$或$Q$。这两种形式不互为同构，因为$Q$没有实点。
:::

::: hint exr:flm-miracle
第二部分中，设$x_1$是正则参数系的第一个元素，另外两个是$A_1 = A/x_1A$和$B_1 = B/x_1B$。比较$\mathfrak{m} \otimes_A B$与$\mathfrak{m}/x_1A \otimes_{A_1} B_1$。
:::

::: solution exr:flm-miracle
1. 设$e = \dim B/\mathfrak{m}B$，并令$y_1, \dots, y_e \in \mathfrak{n}$映射为$B/\mathfrak{m}B$的一组参数系。则$B/(x_1, \dots, x_d, y_1, \dots, y_e)$具有有限长度。这些元素的个数为$d + e = \dim A + \dim B/\mathfrak{m}B = \dim B$。因此，它们是$B$的一组参数系。
2. 我们对$d$归纳。当$d = 0$时，环$A$是域。设$d \ge 1$、$A_1 = A/x_1A$和$B_1 = B/x_1B$。环$A_1$是维数为$d - 1$的正则环（@prop:rlr-quotient）。根据第1部分以及我们可以使用的结论，$x_1, \dots, x_d, y_1, \dots, y_e$是$B$上的正则序列。因此$x_1$不是$B$的零因子。环$B_1$的维数为$d + e - 1$。元素$x_2, \dots, x_d, y_1, \dots, y_e$是它的一组参数系，也是正则序列。所以$B_1$是Cohen-Macaulay环。并且$B_1/\mathfrak{m}B_1 = B/\mathfrak{m}B$。由归纳假设，$B_1$在$A_1$上是平坦的。

   根据@exr:flt-local-criterion，只需$\mathfrak{m} \otimes_A B \to B$是单射。设$z$属于其核。$z$在$(\mathfrak{m}/x_1A) \otimes_A B = (\mathfrak{m}/x_1A) \otimes_{A_1} B_1$中的像被映为$B_1$中的$0$。这个映射是单射，因为$B_1$在$A_1$上是平坦的。所以$z$的像是$0$，且$z$来自$x_1A \otimes_A B$。因此$z = x_1 \otimes b$，其中$b \in B$。$z$在$B$中的像是$x_1b = 0$，所以$b = 0$且$z = 0$。
3. 设$x \in X$，$s = f(x)$。环$\mathcal{O}_{S,s}$和$\mathcal{O}_{X,x}$是正则的（@thm:smo-regular）。正则局部环是Cohen-Macaulay环：正则参数系的@prop:rlr-quotient中所有商环都是整环（@thm:rlr-domain），因此构成正则序列。根据@prop:kpit-fibre-dimension，有$\dim\mathcal{O}_{X,x} \le \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x}$。对于另一个不等式，我们使用证明@cor:flm-equal-dimension中的三个公式。它们给出
   $$ \dim\mathcal{O}_{X_s,x} = \dim_x X_s - \operatorname{trdeg}_{\kappa(s)}\kappa(x) \le \dim X - \dim S - \operatorname{trdeg}_{\kappa(s)}\kappa(x) = \dim\mathcal{O}_{X,x} - \dim\mathcal{O}_{S,s} . $$
   所以等式成立，且第2部分表明 $\mathcal{O}_{X,x}$ 对 $\mathcal{O}_{S,s}$ 是平的。
:::

::: solution exr:flm-random
1. 系数在$\{-2, \dots, 2\}$中的运行，对两个线性形式，其极限总是一个由两个线性形式给出的对象，希尔伯特函数为$m + 1$。对一个线性形式和一个二次形式，极限总是$2m + 1$。原因如下：对于$t \neq 0$，两个线性无关的线性形式定义一条直线，其希尔伯特函数为$m + 1$，且适用@eq:flm-limit-hilbert。在次数$1$时，理想$J_0$有两个线性无关的线性形式，而这两个形式已经给出函数$m + 1$。因此极限是一条直线。同样，二次曲线的极限是一条二次曲线，由一个线性形式和一个二次形式给出。
2. 取$x - ty$和$x - tz$。当$t = 0$时，两个方程都变为$x = 0$，即一个平面。但$t(z - y)$是它们的差，所以$z - y$属于饱和理想。程序给出$J_0 = (x,\ y - z)$，即一条直线。对于二次曲线$x - ty = 0$，$x^2 - twz = 0$时程序给出$J_0 = (x,\ wz)$，即两条直线。
:::

::: solution exr:flm-lean
Mathlib 中有定理 `Module.Flat.baseChange`。我们用它处理$A \to B$，然后处理$B \to C$。

```lean
import Mathlib.RingTheory.Flat.Stability

open TensorProduct

example (A B C M : Type*) [CommRing A] [CommRing B] [CommRing C] [Algebra A B] [Algebra B C]
    [AddCommGroup M] [Module A M] [Module.Flat A M] : Module.Flat C (C ⊗[B] (B ⊗[A] M)) := by
  have h : Module.Flat B (B ⊗[A] M) := Module.Flat.baseChange A B M
  exact Module.Flat.baseChange B C (B ⊗[A] M)
```

在纸面上：对于$B$-模$N$，有$N \otimes_B (B \otimes_A M) = N \otimes_A M$。$B$-模的单射也是$A$-模的单射，所以仍然单射。这就是@prop:flt-base-change。
:::
