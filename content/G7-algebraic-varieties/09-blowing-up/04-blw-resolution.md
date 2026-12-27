---
title: 平面曲线的奇点消解
---

## 一次吹胀对局部环的影响

双切结点 $y^2 = x^4$ 变为结点，结点再变为两个光滑点。要说明这一过程总会终止，需要一个每步都下降的数。重数并不下降：双切结点和结点的重数都是 $2$。我们到局部环中去找这个数。

设 $f \in k[x, y]$ 在原点的重数为 $m \ge 1$，且 $x = 0$ 不是 $f$ 在该点的切线。通过坐标的线性变换可以达到这种情形，且吹胀与坐标无关（@prop:blw-local）。令
$$ R = k[x, y]_{(x, y)} , \qquad \mathcal{O} = R/(f) , \qquad \mathcal{O}_1 = \mathcal{O}[y_1] \subseteq \mathcal{O}[1/x] , \quad y_1 = y/x . $$
这里 $x$ 不能整除 $f$，所以 $x$ 不是 $\mathcal{O}$ 的零因子，且 $\mathcal{O} \subseteq \mathcal{O}[1/x]$ 成立。设 $\mathfrak{m}$ 是 $\mathcal{O}$ 的极大理想。对第一个坐标图中坐标为 $(0, c)$ 的点 $q$，令
$$ \mathcal{O}_q = k[x, y_1]_{(x, y_1 - c)}/(f_1) $$
是严格变换 $f_1$ 在 $q$ 处的局部环。

::: lemma lem:blw-ring (严格变换的环) {lean="none: Mathlib has no local ring of a plane curve at a point with the ring of its strict transform, so these dimensions have no statement there"}
1. $\mathcal{O}$-模 $\mathcal{O}_1$ 由 $1, y_1, \dots, y_1^{m - 1}$ 生成。
2. 严格变换在原点上的所有点都位于第一个坐标图中。$\mathcal{O}_1$ 在其极大理想处的局部化是这些点 $q$ 对应的环 $\mathcal{O}_q$。
3. $\dim_k \mathcal{O}_1/\mathcal{O} = m(m - 1)/2$ 和 $\dim_k \mathcal{O}_1/x\mathcal{O}_1 = m$。
4. 设 $t \in \mathcal{O}$ 不是零因子。则 $\dim_k \mathcal{O}/t\mathcal{O} = \dim_k \mathcal{O}_1/t\mathcal{O}_1 = \sum_q \dim_k \mathcal{O}_q/t\mathcal{O}_q$。
:::

::: proof
*第一部分.* $f$ 的所有项次数至少为 $m$。因此 $f = \sum_{j = 0}^m a_jx^{m - j}y^j$，其中 $a_j \in k[x, y]$，且 $a_m(0, 0)$ 是 $y^m$ 在 $f_m$ 中的系数。它不是 $0$，因为 $x$ 不能整除 $f_m$。所以 $a_m$ 是 $R$ 的单位。我们除以 $x^m$，在 $\mathcal{O}[1/x]$ 中得到 $\sum_j a_jy_1^j = 0$。因此 $y_1^m$ 是 $y_1$ 的低次幂的线性组合，由归纳法，所有高次幂也是如此。

*第二部分.* 不在第一个图表上的点$E$属于$x = 0$，该点没有切线。令$A = k[x, y_1]/(f_1)$。素元$x$不整除$f_1$，所以$A \subseteq A[1/x]$，且$A[1/x] = (k[x, y]/(f))[1/x]$。令$S \subseteq k[x, y]$为满足$s(0, 0) \ne 0$的多项式构成的集合。由此得$\mathcal{O}_1 = S^{-1}A$。由第一部分，环$\mathcal{O}_1$在$\mathcal{O}$上是有限的，所以$\mathcal{O}_1$的每个极大理想$M$都包含$\mathfrak{m}$。因此素理想$M \cap A$包含$x$，也包含$f_1(0, y_1) = f_m(1, y_1)$。所以它是严格变换上某点$q = (0, c)$的极大理想。反之，$S$中的元素在这样的点$q$处不为零。因此每个$q$给出$\mathcal{O}_1$的一个极大理想，且该处的局部化为$\mathcal{O}_q$。

*第三部分.* 理想$\mathfrak{m}^{m - 1}$由满足$j \le m - 1$的元素$x^{m - 1 - j}y^j = x^{m - 1}y_1^j$生成。由第一部分，
$$ \mathfrak{m}^{m - 1} = x^{m - 1}\mathcal{O}_1 . $$ {#eq:blw-conductor}
由于$f$中没有次数小于$m$的项，环$\mathcal{O}/\mathfrak{m}^{m - 1}$以次数不超过$m - 2$的单项式为基，所以其维数为$m(m - 1)/2$。商$\mathcal{O}_1/x\mathcal{O}_1 = k[y_1]/(f_m(1, y_1))$的维数为$m$。乘以$x$在$\mathcal{O}_1$上是单射，所以$\dim \mathcal{O}_1/x^{m - 1}\mathcal{O}_1 = m(m - 1)$。两个维数相减，得到$\dim \mathcal{O}_1/\mathcal{O} = m(m - 1)/2$。

*第四部分.* $t\mathcal{O}_1 \subseteq \mathcal{O}_1$和$\mathcal{O} \subseteq \mathcal{O}_1$都包含$t\mathcal{O}$。乘以$t$给出$\mathcal{O}_1/\mathcal{O} \cong t\mathcal{O}_1/t\mathcal{O}$。所以这两个商环有相同的有限维数。环$\mathcal{O}/t\mathcal{O}$的维数有限（@prop:bzt-finite），我们用两种方法计算$\dim \mathcal{O}_1/t\mathcal{O}$：
$$ \dim \mathcal{O}_1/t\mathcal{O}_1 + \dim t\mathcal{O}_1/t\mathcal{O} = \dim \mathcal{O}_1/\mathcal{O} + \dim \mathcal{O}/t\mathcal{O} . $$
这给出了第一个方程。第二个是有限代数分解为其局部环（A7，@thm:nart-structure）。
:::

## 落下的数字

现在设$f$没有重因子。设$g_1, \dots, g_s$为它在原点处为零的不可约因子，$C_1, \dots, C_s$为这些方程所表示的曲线。$\mathcal{O}$的全商环是$Q = k(C_1) \times \cdots \times k(C_s)$。设$\mathcal{O}'$为$\mathcal{O}$在$Q$中的整闭包。

::: definition def:blw-delta (数字$\delta$)
设$\mathcal{O}$为不含重因式的平面曲线在$p$处的局部环。我们定义$\delta(p) = \dim_k \mathcal{O}'/\mathcal{O}$。
:::

::: lean def:blw-delta
:::

这个数只依赖于环$\mathcal{O}$。如果$p$是光滑点，那么$\mathcal{O}$是离散赋值环（@thm:pcrv-dvr），且$\delta(p) = 0$。

::: lemma lem:blw-delta-finite (这个数是有限的) {lean="none: Mathlib has the finiteness of the integral closure only for some classes of rings, not for the local ring of a plane curve at a point"}
$\mathcal{O}$-模$\mathcal{O}'$是有限生成的，且$\delta(p)$有限。
:::

::: proof
环$\mathcal{O}'$是环$R/(g_i)$在域$k(C_i)$中的整闭包的直积。所以对第一个论断，我们可以取$f$不可约。两个导数$f_x$和$f_y$不全为$0$，否则$f$是$x^\ell$和$y^\ell$的多项式，且$\ell = \operatorname{char} k > 0$，于是它是$\ell$次幂。令$x' = x + ty$，其中$t \in k$。对除有限多个外的所有$t$，多项式$g(x', y) = f(x' - ty, y)$在$y$中有常数首项系数，且它$f_y - tf_x$在$y$中的导数不为$0$。对这样的$t$，元素$y$在$k[x']$上整，且$k(C)$是$k(x')$的有限可分扩张。所以$k[x']$在$k(C)$中的整闭包$B$是有限$k[x']$-模（A7，@thm:intx-finite-closure）。它包含$k[C]$，并且是它的整闭包。局部化即得该论断（A7，@prop:intx-normal-local）。

现在让$f$又有$s$个因子。有限多个元素生成$\mathcal{O}'$，所以它们有公分母：存在非零因子$h \in \mathcal{O}$，使$h\mathcal{O}' \subseteq \mathcal{O}$。那么$\mathcal{O}' \cong h\mathcal{O}'$，并且
$$ \dim \mathcal{O}'/\mathcal{O} = \dim h\mathcal{O}'/h\mathcal{O} \le \dim \mathcal{O}/h\mathcal{O} < \infty . $$
:::

::: proposition prop:blw-delta (爆破会降低$\delta$) {lean="none: Mathlib has no strict transform of a plane curve with the delta invariants of its points, so this formula has no statement there"}
设$p$是无重因子的平面曲线上的一个重数为$m$的点。则
$$ \delta(p) = \frac{m(m - 1)}{2} + \sum_q \delta(q) , $$ {#eq:blw-delta}
其中$q$遍历严格变换中位于$p$上方的点。特别地，$\delta(p) = 0$当且仅当$p$是光滑点。
:::

::: proof
我们使用@lem:blw-ring的坐标。$Q$中的元素$y_1$在$\mathcal{O}$上整，所以$\mathcal{O} \subseteq \mathcal{O}_1 \subseteq \mathcal{O}'$。第一步的维数为$m(m - 1)/2$。商$\mathcal{O}'/\mathcal{O}_1$是有限维$\mathcal{O}_1$-模，所以它是其在$\mathcal{O}_1$的极大理想处局部化的直和。设$q$是其中一点。$Q$在$q$处的局部化保留了那些严格变换经过$q$的曲线的因子$k(C_i)$，其余因子变为$0$。所以它是$\mathcal{O}_q$的全商环。$\mathcal{O}'$的局部化是$\mathcal{O}_q$在其内的整闭包（A7，@prop:intx-normal-local）。因此$q$处的直和项的维数为$\delta(q)$。若$m \ge 2$，则$\delta(p) \ge 1$。
:::

## 过程停止

::: definition def:blw-resolution (消解) {lean="none: Mathlib has no finite morphisms of projective curves and no smooth points of curves as varieties, so resolutions have no statement there"}
设$C$和$C'$是纯维数为$1$的射影簇，且$C'$光滑。有限态射$\nu : C' \to C$称为曲线$C$的**奇点消解**，如果它在$C$的光滑点集上是同构。
:::

设$F$是$\mathbb{P}^2$中无重因子的曲线。令$S_0 = \mathbb{P}^2$，$C^{(0)} = V(F)$。只要$C^{(i)} \subseteq S_i$有奇点$p_i$，就令$S_{i + 1}$为$S_i$在$p_i$处的爆破，并令$C^{(i + 1)}$为$C^{(i)}$的严格变换。由@cor:blw-smooth-surface，$S_i$的每一点都有邻域是平面的开子集。所以$C^{(i)}$中一点的相交重数和$\delta$有意义。二者都只依赖于$C^{(i)}$在该点处的局部环（@prop:pcrv-local-ring）。

::: theorem thm:blw-resolution (平面曲线的消解) {lean="none: Mathlib has no blow-ups of plane curves and no delta invariant of their points, so the resolution of plane curves has no statement there"}
设$F$是$\mathbb{P}^2$中无重因子的曲线，基域为任意特征的代数闭域。

1. 该过程停止：对于某个$N$，曲线$C^{(N)}$是光滑的。
2. 映射$C^{(N)} \to V(F)$是一个奇点消解。
3. 对$F$的每个奇点$p$，都有$\delta(p) = \sum_q m_q(m_q - 1)/2$。这里$q$遍历$p$以及$p$上方被爆破的点，$m_q$是曲线在该步中于$q$处的重数。
:::

::: proof
*第一部分.* 曲线$V(F)$只有有限多个奇点（@prop:pcrv-finite-singular）。爆破只在$p_i$上方改变曲线，新曲线在那里只有有限多个点。所以每个$C^{(i)}$都只有有限多个奇点。令$\delta(C^{(i)})$为它们各自的$\delta$之和。由@prop:blw-delta，
$$ \delta(C^{(i + 1)}) = \delta(C^{(i)}) - \frac{m(m - 1)}{2} , \qquad m = m_{p_i}(C^{(i)}) \ge 2 . $$
所以这个和至少减少$1$，过程至多经过$\delta(V(F))$步就停止。

*第二部分.* 簇$C^{(N)}$是射影簇$S_N$中的闭子簇，且是纯维数为$1$的光滑簇。每一步在曲线上的纤维都有限，所以到$V(F)$的映射有有限纤维。因此它是有限态射（@prop:vdim-finite-fibres）。我们只爆破$F$的奇点上方的点，其余部分由@eq:blw-outside给出。

*第三部分.* 反复应用@eq:blw-delta。最后所有$\delta(q)$都为$0$。
:::

若$F$不可约，则$C^{(N)}$是不可约的光滑射影曲线，且与$V(F)$有相同的函数域。所以它是@thm:cdiv-model的光滑射影模型，我们用几何方法求出了它。对于有多个分支的曲线，消解由各分支的模型组成。它们互不相交，因为公共点是奇点。

## 二重点

::: proposition prop:blw-double (类型$A_n$变为$A_{n - 2}$) {lean="none: Mathlib has no strict transforms of plane curves and no types A_n of double points, so this statement is not there"}
设$\operatorname{char} k \ne 2$，并设$p$是平面曲线上的$A_n$型点。在$p$上方，当$n = 1$时严格变换有两个点，当$n \ge 2$时有一个点。当$n \le 2$时这些点是光滑的。若$n \ge 3$，该点为$A_{n - 2}$型。数$\delta(p)$是$(n + 1)/2$的整数部分，这也是$p$上方的爆破次数。
:::

::: proof
设$p$为原点。经过线性变换后，$f$含有项$cy^2$，其中$c \ne 0$。由@lem:pcrv-square，存在幂级数$a$，满足$a(0) = 0$和$f_y(x, a) = 0$，且
$$ f(x, a + u) = g(x) + e(x, u)u^2 , \qquad \operatorname{ord} g = n + 1 , $$
其中$e$是单位。记$a = xa_1$，$u = xu_1$，再除以$x^2$：
$$ f_1(x, a_1 + u_1) = \frac{g(x)}{x^2} + e(x, xu_1)u_1^2 . $$ {#eq:blw-double}
对于$x = 0$，右边是$g_2 + e(0, 0)u_1^2$，其中$g_2$是$x^2$在$g$中的系数。若$n = 1$，则$g_2 \ne 0$。有两个不同的零点，由@prop:blw-strict它们给出两个光滑点。若$n \ge 2$，则只有点$q$，且$u_1 = 0$。若$n = 2$，则$g/x^2$的阶为$1$，且$q$光滑。若$n \ge 3$，则$q$的重数为$2$。对$x^2f_1(x, y_1) = f(x, xy_1)$求导，可见$a_1$是$f_1$关于$y_1$的导数的零点。所以@eq:blw-double是$f_1$在$q$处的配方，其幂级数$g/x^2$的阶为$n - 1$。二重点的类型是这个阶减去$1$，所以是$A_{n - 2}$。我们爆破的所有点重数都是$2$，由此得到$\delta(p)$。
:::

所以$y^2 = x^{2r}$需要$r$次吹胀，如@fig:blw-a-series所示。

::: figure fig:blw-a-series {fig=g7-blw-a-series width=0.95}
曲线$y^2 = x^6$带有类型$A_5$的点，其严格变换$y_1^2 = x^4$带有类型$A_3$，下一步的曲线$y_2^2 = x^2$带有类型$A_1$，最后一条曲线有两个光滑点。每一步中，两条分支的接触阶数减少一阶。
:::

::: example ex:blw-e8 (三重点)
曲线$y^3 = x^5$在原点处有一个三重点，唯一的切线为$y = 0$。我们得到$f_1 = y_1^3 - x^2$，这是一个尖点，其切线$x = 0$为$E$。再次爆破，这次用$x = x_1y_1$。结果是$y_1 = x_1^2$，它是光滑的。所以$\delta = 3 + 1 = 4$。整闭包给出相同的数。取$x = t^3$和$y = t^5$，该环由$t^3$和$t^5$生成。未出现的指数为$1, 2, 4, 7$，共四个。
:::

::: check chk:blw-resolution
1. 求$\delta$由$y^2 = x^3$从@eq:blw-delta得到，并与环$k[t^2, t^3]$比较。
2. 普通$m$重点的$\delta$是什么？
3. 在@lem:blw-ring中，为什么$x = 0$不能是切线？看$f = x$。
:::
