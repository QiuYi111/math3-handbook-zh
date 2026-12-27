---
title: 还有什么是灵活的
---

凸积分需要一个丰富的多值关系。本节列举其他同类定理。这些大定理这里只陈述结论并给出出处，但我们会用例子说明它们的含义。

## 开流形

如果流形没有边界，也没有紧连通分支，就称它是*开*的。在开流形上，可以把困难推到无穷远处，这可以代替丰富性。

如果关系$\mathcal{R} \subseteq J^1(M, N)$不依赖于$M$的坐标，就称它是*不变的*：对$M$的任意两个开子集之间的每个微分同胚$\varphi$，以及定义域中包含$x$的每个$(x, y, L) \in \mathcal{R}$，都有$(\varphi(x), y, L \circ d\varphi_x^{-1}) \in \mathcal{R}$。对$L$的秩施加的条件是不变的。

::: theorem thm:hpri-open-manifolds (格罗莫夫定理的陈述) {lean="none: Mathlib has no relations as sets of jets and no spaces of formal solutions"}
设$M$为开流形，$N$为无边界流形，$\mathcal{R} \subseteq J^1(M, N)$为开的不变关系。那么$\mathcal{R}$的每个形式解都可以通过形式解同伦到一个完整解。此外，从解空间到形式解空间的映射是弱同伦等价。
:::

我们不证明它@gromov1986；@eliashberg2002。两种情况更早。Hirsch 与 Poénaru 证明：切丛平凡的$n$维开流形可以浸入$\mathbb{R}^n$@hirsch1961；@poenaru1962。对于关系“$L$是满射”（其中$m \geq n$），这是 Phillips 的定理：在开流形上，每个满射的向量丛同态$TM \to TN$都与某个浸没映射的微分同伦@phillips1967。闭流形说明开性是必要的。环面$T^2$是平行化的，所以$\mathbb{R}$是$T^2$的一个形式浸没的目标空间。但$T^2$上的函数有最大值，在该点它不是浸没。

$m = n$的情况不是@thm:hpri-ample的情况。如果$L$在$\mathbb{R}^n$上可逆，那么保持其可逆的$L'(v)$的取值填满两个开半空间，且每个半空间都是凸的。这是@fig:hpri-ample的第三个切片。

::: example ex:hpri-torus-point (平面中去掉一点的环面)
令$T = \mathbb{R}^2 / \mathbb{Z}^2$，并令$q$为$(\frac{1}{2}, \frac{1}{2})$所在的类。$T$的切丛是平凡的，因此$T \setminus \{q\}$在$\mathbb{R}^2$中有一个形式浸入。由@thm:hpri-open-manifolds可知它有浸入。我们可以手工找出一个。

*把洞变大。* 设$\overline{D}$是以$q$为圆心、半径为$0.4$的闭圆盘。用微分同胚$(0, 0.5) \to (0.4, 0.5)$作用于到$q$的距离，其中该微分同胚在$0.5$附近是恒等映射，由此得到从$T \setminus \{q\}$到$T \setminus \overline{D}$的微分同胚。取坐标$x, y \in [-\frac{1}{2}, \frac{1}{2}]$。满足$|x| \geq \frac{1}{4}$和$|y| \geq \frac{1}{4}$的点到$q$的距离至多为$\sqrt{2}/4 < 0.4$。所以$T \setminus \overline{D}$位于两条带$|y| < \frac{1}{4}$和$|x| < \frac{1}{4}$的并$W$中。

*把带状区域平铺到平面中。* 设$c_1 \colon \mathbb{R}/\mathbb{Z} \to \mathbb{R}^2$为一条正则闭曲线，满足当$|x| \leq \frac{1}{4}$时$c_1(x) = (x, 0)$，其曲率绝对值小于$4$：一个大的圆角矩形。设$c_2$是一条这样的曲线，满足当$|y| \leq \frac{1}{4}$时$c_2(y) = (0, y)$。取左侧的单位法向量$n_1$和$n_2$，令
$$ g(x, y) = c_1(x) + y \, n_1(x) \ \text{on the band } |y| < \tfrac{1}{4}, \qquad g(x, y) = c_2(y) - x \, n_2(y) \ \text{on the band } |x| < \tfrac{1}{4} . $$
在带状区域相交的正方形上，两个公式都给出$g(x, y) = (x, y)$。$c_1(x) + y n_1(x)$对$x$的导数是$(1 - y \kappa_1(x)) c_1'(x)$，其中$\kappa_1$是曲率。它是$c_1'(x)$的正倍数，而对$y$的导数与它正交。所以$g$是从$W$到平面的浸入，并限制到$T \setminus \overline{D}$。

两条带状区域还在平面上的另一处相交。在那里$g$不是单射，但它是浸入。闭环面不能浸入平面，因为它的像会既开又紧。
:::

## 保持长度的映射

设$M$是带有黎曼度量的流形。如果对所有切向量$v$都有$|df_x(v)| = |v|$，就称$C^1$映射$f \colon M \to \mathbb{R}^q$是*等距的*。如果对所有$v \neq 0$都有$|df_x(v)| < |v|$，就称它是*严格短的*。

::: theorem thm:hpri-nash-kuiper (纳什与凯珀定理的陈述) {lean="none: Mathlib does not have the theorem of Nash and Kuiper"}
设$M$是无边界的紧黎曼流形，设$f \colon M \to \mathbb{R}^q$是严格短的光滑嵌入，且$q \geq m + 1$。那么对每个$\varepsilon > 0$，存在$C^1$类的等距嵌入$g \colon M \to \mathbb{R}^q$，使得对所有$x$都有$|g(x) - f(x)| < \varepsilon$。
:::

纳什证明了$q \geq m + 2$的情形@nash1954，凯珀证明了$q = m + 1$的情形@kuiper1955。因此，半径为$1$的球面有一个$C^1$类的等距嵌入，可以嵌入到任意小的球中：从$f(x) = \varepsilon x$开始。对$C^2$类的映射，这是不成立的。$\mathbb{R}^3$中一个$C^2$类的紧曲面会从其最小外接球（半径为$r$）的内部与它相切。在该点，曲率至少为$1/r^2$，而$C^2$类的等距映射保持曲率。对于光滑映射，这是高斯的一个定理，它对$C^2$类也成立。

等距映射对应的关系不是开关系。其切片是球面或圆，它们的凸包是球，而不是整个空间。因此@thm:hpri-ample不适用，但褶皱法适用。如果$f$是短的，那么向量$\partial_jf$位于允许值球面的*内部*，所以它是该球面上某个环的平均值。一次褶皱使某一方向上的长度接近正确。误差不为$0$，因此从略小的长度开始，重复这一过程。映射在$C^1$中收敛，而二阶导数不一致有界。

::: example ex:hpri-flat-torus (空间中的平坦环面)
环面$T = \mathbb{R}^2 / \mathbb{Z}^2$带有度量$dx^2 + dy^2$，曲率为$0$。由上面的论证，它在$\mathbb{R}^3$中没有$C^2$类的等距嵌入。旋转环面
$$ f(x, y) = \bigl( (R + r \cos 2\pi y) \cos 2\pi x, \ (R + r \cos 2\pi y) \sin 2\pi x, \ r \sin 2\pi y \bigr) $$
取$R = 0.1$和$r = 0.045$时它是严格短的：$|\partial_yf| = 2\pi r \approx 0.283$和$|\partial_xf| \leq 2\pi (R + r) \approx 0.911$，且这两个向量正交。

第一步用@eq:hpri-bessel-loop中的环路，沿方向$y$对$f$做褶皱，其中$\ell = 1$，$T$是$\partial_yf$的方向，$n$是曲面的单位法向量。结果$f_1$是一个旋转曲面，其经线是波浪形的。取$20$个波时，有$|\partial_xf_1| < 0.98$，所以$f_1$在方向$x$上仍是短的。第二步沿这个方向对$f_1$做褶皱，得到$f_2$。@fig:hpri-torus展示了这两个曲面。一个程序计算了第二步中$f_2$对$2000$个波的导数。它得到$|\partial_xf_2|$在$0.999$与$1.001$之间，$|\partial_yf_2|$在$0.91$与$1.09$之间。两向量夹角的余弦小于$0.0003$。所以$f_2$近乎等距。

2012年，Borrelli、Jabrane、Lazarus 和 Thibert 用这种方法，通过沿三个方向的一串褶皱计算出了一个平坦环面@borrelli2012。其极限是$C^1$类曲面，看起来像分形，但在每一点都有切平面。
:::

::: figure fig:hpri-torus {fig=g9-hpri-torus width=1.0}
（a）做一步后的旋转环面：波沿经线方向。（b）做两步后环面的一部分：另一个方向上更小的波叠在第一批波上。为了看清它们，这里第二步只用了$120$个波。
:::

## 其他维数的球面

对于哪些$n$，可以把$S^n \subset \mathbb{R}^{n+1}$翻转为里外颠倒？由@pit:hpri-antipodal可知，问题在于$\iota$和$r \circ \iota$是否正则同伦，其中$r$是关于某个超平面的反射。

::: theorem thm:hpri-which-spheres (哪些球面可以里外翻转) {lean="none: Mathlib has no regular homotopies and no theorem on parallelizable spheres"}
包含映射$\iota \colon S^n \to \mathbb{R}^{n + 1}$与$r \circ \iota$正则同伦，当且仅当$n = 0$、$n = 2$或$n = 6$。
:::

::: proof
*计划。* 我们证明，对于$n \geq 1$，球面$S^n$可以翻转到内部，当且仅当$S^{n+1}$可平行化。然后我们使用一个不在此证明的定理：Bott 与 Milnor [@bottmilnor1958] 以及 Kervaire [@kervaire1958] 证明了$S^1$、$S^3$和$S^7$是唯一正维度的可平行化球面。

*$n = 0$的情形。* 球面$S^0$由直线上的点$1$和$-1$构成。在维度$0$中，每个映射都是浸入，因此这些点可以相互穿过。

*从浸入到矩阵。* 设$n \geq 1$。对$x \in S^n$，令$r_x$为$\mathbb{R}^{n+1}$关于$r_x(x) = -x$和$r_x(v) = v$的反射，其中$v$垂直于$x$。如同@cor:hpri-smale-sphere的证明中一样，我们用$A$的法向量把每个形式浸入延拓为映射$B \colon S^n \to GL_{n+1}^+$，且同伦对应同伦。对$d\iota$，得$B_x = I$。对$d(r \circ \iota)$，法向量必须是$-r(x)$，因为$r$的行列式为$-1$。所以$B'_x = r \circ r_x$。由@thm:hpri-smale-hirsch，球面可以翻转到内部，当且仅当$x \mapsto r \circ r_x$在$GL_{n+1}^+$中同伦于常值映射$I$。这成立当且仅当$x \mapsto r_x$在$GL_{n+1}(\mathbb{R})$中同伦于常值映射。

从矩阵到切丛。写$\mathbb{R}^{n+2} = \mathbb{R} e_0 \oplus \mathbb{R}^{n+1}$。对于点$y \neq -e_0$∈$S^{n+1}$，令$P_y$为从$e_0$到$y$沿大圆的旋转，该旋转在与$e_0$和$y$垂直的向量上是恒等变换。它将$\mathbb{R}^{n+1} = T_{e_0}S^{n+1}$映射到$T_yS^{n+1}$。以相同方式，对$y \neq e_0$∈$-e_0$定义$Q_y$。在赤道上的点$x \in S^n$处，$P_x(x) = -e_0$和$Q_x(x) = e_0$，且二者都在与$x$垂直的$\mathbb{R}^{n+1}$的向量上是恒等变换。所以$Q_x^{-1} P_x = r_x$。

$TS^{n+1}$的平凡化由两个闭半球到$GL_{n+1}(\mathbb{R})$的连续映射$a, b$构成，在赤道上满足$P_x a(x) = Q_x b(x)$，即$r_x = b(x) a(x)^{-1}$。两个半球都可以收缩，所以此时$x \mapsto r_x$同伦于常值映射。反过来，从常值映射到$x \mapsto r_x$的同伦是$b$到下半球的延拓，再结合$a = I$就得到平凡化。它是连续的。在它的$n + 1$附近，光滑向量场在每一点仍线性无关，所以也存在光滑平凡化。

所以对$n \geq 1$，球面$S^n$可以翻转到内部，当且仅当$n + 1$为$3$或$7$，或为$n + 1 = 1$（此处已排除）。
:::

对$n = 1$，这再次说明圆不能翻转到内部，而原因现在是$S^2$不可平行化（@thm:vbd-ts2-nontrivial）。

::: check chk:hpri-flexible
1. 设$f \colon M \to N$是子浸入，其中$M$紧致、非空且无边界，$N$连通。证明$f$是满射，且$N$紧致。为什么这说明存在许多形式浸入，它们不同伦于全纯浸入？
2. 为什么$f(x) = \varepsilon x$在$S^2$上以$\varepsilon < 1$严格压缩，而$f(x) = -x$不是？
3. 在@ex:hpri-torus-point中，我们在哪里用到$c_1$的曲率小于$4$？
:::
