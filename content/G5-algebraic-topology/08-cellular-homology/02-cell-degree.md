---
title: 球面映射的度
---

由@thm:exc-spheres，当$n \ge 1$时$H_n(S^n) \cong \mathbb{Z}$。同态$\mathbb{Z} \to \mathbb{Z}$是乘以某个整数，且该整数与生成元的选择无关，因为$-1$倍的生成元是唯一的另一个生成元。因此每个映射$S^n \to S^n$都对应一个整数。

::: definition def:cell-degree (度) {lean="none: the definition uses the homology of spheres, which Mathlib does not have"}
1. 设$n \ge 1$，并设$f \colon S^n \to S^n$是一个映射。**球面映射的度**$f$是整数$\deg f$，使得对所有的$\alpha \in H_n(S^n)$都有$f_*(\alpha) = (\deg f) \, \alpha$。
2. 设$X$和$Y$是满足$H_n(X) \cong H_n(Y) \cong \mathbb{Z}$的空间，取$H_n(X)$的生成元$[X]$和$H_n(Y)$的生成元$[Y]$。映射$f \colon X \to Y$的度是整数$\deg f$，满足$f_*[X] = (\deg f) [Y]$。
:::

在第二部分中，两个生成元中有一个变号时度变号，两个都变号时度不变。第二部分适用于同维数两个球面之间的映射，即使它们不是同一个集合，例如边界$\partial D^{n+1}$和商空间$D^n / \partial D^n$，只要在每个球面上固定一个生成元。它也适用于闭的可定向曲面。由@thm:exc-spheres和@sec:exc-mayer-vietoris的梅耶-维托里斯序列，对字为$a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$的曲面$M_g$，有$H_2(S^2) \cong \mathbb{Z}$和$H_2(M_g) \cong \mathbb{Z}$。生成元的选择相当于给曲面定向，而$\deg f$计算$f$覆盖目标曲面的次数，并带符号。

对于$n = 1$，其度数是第2章环路的度数。设$f(1) = 1$，令$\omega(t) = e^{2 \pi i t}$为生成$\pi_1(S^1, 1)$（@thm:fgrp-circle）的环路。则$f_*[\omega] = [f \circ \omega] = d [\omega]$在$\pi_1$中，其中$d$是按@def:fgrp-loop-degree的意义定义的环路$f \circ \omega$的度数。Hurewicz 映射$h$与@thm:shom-hurewicz$f_*$可交换。它是同构，因为$\pi_1(S^1)$是阿贝尔群。因此，$f_*$在$H_1(S^1)$上也是乘以$d$的映射，且$\deg f = d$。若$f(1) \neq 1$，则将$f$与一个旋转复合，该旋转同伦于恒等映射。

## 性质

映射$f \colon S^n \to S^n$的*悬挂*是$S(S^n) \cong S^{n+1}$的映射$S f$，它把点$(x, t)$映到$(f(x), t)$。在球面上，它保持最后一个坐标不变，并在每个水平截面上施加$f$，再缩放为单位球面。

::: theorem thm:cell-degree-properties (度数的性质) {lean="none: the statement uses the degree of a map of spheres, which this library has not defined yet"}
设$n \ge 1$，并设$f, g \colon S^n \to S^n$为映射。

1. $\deg \mathrm{id} = 1$且$\deg (g \circ f) = \deg g \cdot \deg f$。
2. 如果$f$和$g$同伦，那么$\deg f = \deg g$。
3. 如果$f$不是满射，则$\deg f = 0$。
4. 如果$f$是同伦等价，那么$\deg f = \pm 1$。
5. 悬挂$S f \colon S^{n+1} \to S^{n+1}$满足$\deg S f = \deg f$。
6. $S^n$在过$0$的超平面中的每个反射，其度数都是$-1$。
:::

::: proof
第 1 点由 $\mathrm{id}_* = \mathrm{id}$ 和 $(g \circ f)_* = g_* f_*$ 得出。第 2 点就是同伦不变性（@thm:shom-homotopy-invariance）。为证第 3 点，取一个不在 $f$ 的像中的点 $p$。于是 $f$ 可以通过 $S^n \setminus \{ p \}$ 分解。由球极投影可知，这个空间同胚于 $\mathbb{R}^n$，因此可缩。由于 $n \ge 1$，它的 $H_n$ 群是 $0$，所以 $f_* = 0$。最后看第 4 点。设 $g$ 是同伦逆，由前两点得到 $\deg g \cdot \deg f = \deg \mathrm{id} = 1$。满足这个条件的整数只有 $\pm 1$。

对于第5部分，@prop:exc-suspension的同构$\tilde{H}_{n+1}(S X) \cong \tilde{H}_n(X)$是自然的。其证明用到对$(C X, X)$的边界映射和商映射$C X \to S X$，而映射$f \colon X \to X$诱导出锥和悬挂的映射，并与这两者都可交换。因此在该同构下，$H_{n+1}(S^{n+1})$上的$(S f)_*$对应于$H_n(S^n)$上的$f_*$，且两者都是乘以同一个整数。

对于第6部分，先设$n = 1$，并设$r(x_0, x_1) = (-x_0, x_1)$。用复数记号，$r(z) = -\bar{z}$，而环路$r \circ \omega$是$t \mapsto -e^{-2 \pi i t} = e^{i \pi (1 - 2 t)}$。它提升为$t \mapsto \frac{1}{2} - t$，因此其度数为$-1$。对于$n \ge 2$，反射$r(x_0, \ldots, x_n) = (-x_0, x_1, \ldots, x_n)$是$S^{n-1}$中同一反射的悬挂，由第5部分经归纳得度数$-1$。设$r_u$为关于与单位向量$u$正交的超平面的反射，设$R_\theta$为在包含$\nu = (1, 0, \ldots, 0)$和$u$的平面内旋转角$\theta$的旋转，满足$R_\theta \nu = u$。则$r_u = R_\theta \, r \, R_\theta^{-1}$。旋转$R_{s \theta}$随$0 \le s \le 1$变化，构成从恒等映射到$R_\theta$的同伦，因此由第1和第2部分得$\deg r_u = \deg r = -1$。
:::

反射会反转小圆圈的转动方向。@fig:cell-reflection展示了$S^2$上的一个小圆圈，从外部看它沿逆时针方向转动，而它关于一个平面的反射像则沿顺时针方向转动。度数$-1$就是这种反转的同调形式。

::: figure fig:cell-reflection {fig=g5-cell-reflection width=0.75}
反射$r$是$S^2$关于过球心的竖直平面的反射。位于该平面右侧的小圆圈$c$，从外部看按逆时针方向定向，它映到左侧的圆圈$r(c)$，该圆圈按顺时针方向定向。映射$r$的度数为$-1$。
:::

对径映射$a(x) = -x$是$n + 1$个关于坐标超平面的反射的复合。这给出了它的度数，而该度数随后决定了每个无不动点的映射。

::: proposition prop:cell-antipodal (对径映射) {lean="none: the statement uses the degree of a map of spheres, which this library has not defined yet"}
设$n \ge 1$，并设$a \colon S^n \to S^n$为对径映射。

1. $\deg a = (-1)^{n+1}$.
2. 若$f \colon S^n \to S^n$没有不动点，则$f$同伦于$a$，且$\deg f = (-1)^{n+1}$。
3. 若对所有$x$都有$f(x) \neq -x$，则$f$同伦于恒等映射，且$\deg f = 1$。
:::

::: proof
第1部分由第6部分和@thm:cell-degree-properties的第1部分推出。对于第2部分，从$f(x)$到$-x$的线段不经过$0$。事实上，若$(1 - t) f(x) - t x = 0$，则比较长度可得$1 - t = t$，于是$t = \frac{1}{2}$且$f(x) = x$。所以
$$ h_t(x) = \frac{(1 - t) f(x) - t x}{| (1 - t) f(x) - t x |} $$
是从$f$到$a$的同伦。第3部分用从$f(x)$到$x$的线段做同样的论证。
:::

当$n$为偶数时，$a$的度为$-1$，因此$a$不与恒等映射同伦。当$n$为奇数时，则：在$S^{2k-1} \subseteq \mathbb{C}^k$上的复坐标下，映射$x \mapsto e^{i \pi t} x$（对$0 \le t \le 1$）构成从恒等映射到$a$的同伦。相同的坐标在每个奇数维球面上给出一个切向量场。

::: proposition prop:cell-hairy-ball (球面上的切向量场) {lean="none: the proof needs the degree of the antipodal map, which this library has not stated yet"}
设$n \ge 1$。球面$S^n$上存在没有零点的连续切向量场，即存在映射$v \colon S^n \to \mathbb{R}^{n+1}$，使得对所有$x$都有$v(x) \perp x$和$v(x) \neq 0$，当且仅当$n$是奇数。
:::

::: proof
对于$n = 2k - 1$，取$v(x_0, x_1, \ldots, x_{2k-2}, x_{2k-1}) = (-x_1, x_0, \ldots, -x_{2k-1}, x_{2k-2})$。则$v(x) \cdot x = 0$且$|v(x)| = |x| = 1$。反过来，设$v$是这样的场，并把它除以其长度，使$|v(x)| = 1$。则
$$ h_t(x) = \cos(\pi t) \, x + \sin(\pi t) \, v(x) $$
的长度为$1$，因为$x \perp v(x)$。这是从恒等映射到$a$的同伦。所以由@prop:cell-antipodal得$1 = \deg a = (-1)^{n+1}$，从而$n$是奇数。
:::

对于$n = 2$，这就是毛球定理：一个长满头发的球，无法梳平而不留下发旋。G3 证明了曲面上光滑切向量场的情形，条件是$\chi \neq 0$。这里场只要求连续，而且维数可以是任意偶数。一个零点就够了。场@fig:cell-hairy-ball由平面上的常向量场$(1, 0)$经北极$N$的球极投影得到，而$N$是它唯一的零点。

::: figure fig:cell-hairy-ball {fig=g5-cell-hairy-ball width=0.8}
$S^2$上只有一个零点的切向量场，零点在北极$N$。(a) 场在球极投影的坐标卡$w = 1 / \bar{z}$中靠近$N$处的样子，在那里它是$-w^2$。(b) 沿绕$N$的小圆圈，场的方向转了两次，所以方向的环路度数为$2$。
:::

在$N$附近，平面上的常向量场变成绕小圆圈转两圈的场。其方向的环路度数为$2 = 1 + (-1)^2$，而@exr:cell-hopf1927表明，$S^n$上只有一个零点的场，其方向总是绕零点转$1 + (-1)^n$圈。

## 局部次数

一张把某点覆盖多次的映射，其度数是各原像贡献之和。设$f \colon S^n \to S^n$且$n \ge 1$，并设$y$为一个点，其原像为有限集$\{ x_1, \ldots, x_m \}$。选取包含$y$的开集$V$，以及两两不相交的开集$U_i$，满足$x_i \in U_i$和$f(U_i) \subseteq V$。则$f$把对$(U_i, U_i \setminus x_i)$映入$(V, V \setminus y)$。

对$S^n$中开集$U$内的每一点$x$，映射
$$ H_n(S^n) \xrightarrow{j} H_n(S^n, S^n \setminus x) \xleftarrow{k} H_n(U, U \setminus x) $$ {#eq:cell-local-groups}
都是同构。映射$j$是同构，这由对（@prop:exc-pair-sequence）的序列得到，因为$S^n \setminus x \cong \mathbb{R}^n$可缩。映射$k$是同构，这由切除（@thm:exc-excision）得到，其中从开集$S^n \setminus x$中切除闭集$S^n \setminus U$。因此所选$H_n(S^n)$的生成元给出了每个局部群$H_n(U, U \setminus x)$的生成元。

::: definition def:cell-local-degree (局部度数) {lean="none: the definition uses relative homology, which Mathlib does not have"}
在这种情况下，$f$在$x_i$处的**局部度数**$\deg f |_{x_i}$是满足$f_*(\alpha_i) = d \, \beta$的整数$d$，其中$\alpha_i$和$\beta$是由@eq:cell-local-groups给出的$H_n(U_i, U_i \setminus x_i)$和$H_n(V, V \setminus y)$的生成元。
:::

更小的集合$U_i$和$V$给出同一个整数，因为较小对的包含映射与@eq:cell-local-groups的映射可交换。所以局部度数只取决于$f$在$x_i$附近的行为。若$f$在$x_i$附近与$S^n$的同胚$h$一致，则$\deg f |_{x_i}$是$h$在$x_i$处的局部度数。由下一个引理，这等于$\deg h = \pm 1$，因为$h$把每一点恰好覆盖一次。

::: lemma lem:cell-local-sum (度数是局部度数之和) {lean="none: the statement uses the local degree, which this library has not defined yet"}
在这种情况下，$\deg f = \sum_{i=1}^{m} \deg f |_{x_i}$。
:::

::: proof
设$U = U_1 \cup \cdots \cup U_m$且$F = \{ x_1, \ldots, x_m \}$。考虑下图：
$$ \begin{array}{ccc} H_n(S^n) & \xrightarrow{f_*} & H_n(S^n) \\ \downarrow & & \downarrow \\ H_n(S^n, S^n \setminus F) & \xrightarrow{f_*} & H_n(S^n, S^n \setminus y) \\ \uparrow & & \uparrow \\ \bigoplus_i H_n(U_i, U_i \setminus x_i) & \xrightarrow{\oplus f_*} & H_n(V, V \setminus y) \end{array} $$
其中竖直映射来自对的包含映射。该图可交换。左下的映射由切除$S^n \setminus U$可知是同构，因为不相交并$U$的链按$U_i$分解。右侧的竖直映射是@eq:cell-local-groups中的同构。

设$\gamma$为所选$H_n(S^n)$的生成元。从$(S^n, S^n \setminus F)$到$(S^n, S^n \setminus x_i)$的包含映射消去下标不为$\ne i$的分量，并把第$i$个分量按$k$映射。所以，按$\alpha_i$的定义，$\gamma$在左下群中的像是$\alpha_1 + \cdots + \alpha_m$。它沿底行映到$H_n(V, V \setminus y)$中的像是$\sum_i (\deg f |_{x_i}) \, \beta$，沿顶行则是$(\deg f) \, \beta$。
:::

圆的映射$f(z) = z^k$（$k \ge 1$）说明了这一点。点$1$有$k$个原像$e^{2 \pi i j / k}$（@fig:cell-local-degree）。在每个原像附近，$f$把一小段弧映成绕$1$的一圈弧，并保持逆时针方向。它在那里与一个保持方向的圆的同胚一致。这样的同胚的提升使值增加$2 \pi$，所以其度数为$1$。因此每个局部度数都是$1$，且$\deg f = k$，与第2章相同。

::: figure fig:cell-local-degree {fig=g5-cell-local-degree width=0.8}
圆上的映射$f(z) = z^3$。点$1$的三个原像就是单位立方根。每个立方根周围的一小段弧，沿逆时针方向绕行一次，映到$1$周围的一小段弧上，所以每个局部度数都是$1$，于是$\deg f = 1 + 1 + 1 = 3$。
:::

映射$z \mapsto \bar{z}^k$的度是$-k$，常值映射的度是$0$。由@thm:cell-degree-properties的第5部分可知，这些映射的悬挂映射在每一维上的度都相同。所以对每个$n \ge 1$和每个整数$k$，都存在一个度为$k$的映射$S^n \to S^n$。霍普夫的一个定理（本卷未予证明）指出，这种映射由度完全决定：两个映射$S^n \to S^n$同伦，当且仅当它们的度相等。

## 曲面的映射

@def:cell-degree的第2部分指出，选好生成元后，可以给出两个满足$H_2 \cong \mathbb{Z}$的闭曲面之间的映射的度。映射$f \colon S^2 \to T^2$的度为$0$。事实上，平面$\mathbb{R}^2$覆盖$T^2$，而$S^2$是单连通的，所以$f$可以提升为映射$S^2 \to \mathbb{R}^2$（@cor:covr-simply-connected-lift）。于是$f$穿过一个可缩空间分解，从而$f_* = 0$在$H_2$上成立。反过来，把$T^2$的$1$-骨架压缩成一个点，就得到一个度为$\pm 1$的映射$T^2 \to T^2 / T^1 \cong S^2$。这一点由@sec:cell-computations证明，其中$H_2$的生成元由$2$-胞腔给出。

::: check chk:cell-degree
1. 求$S^1$、$S^2$和$S^3$的对径映射的度。这三个映射中，哪一个与恒等映射同伦？
2. 设映射$f(x_0, x_1, x_2) = (x_0, x_1, |x_2|)$是从$S^2$到自身的映射。求北极点$(0, 0, 1)$的原像及其局部度数，并验证@lem:cell-local-sum。
3. 证明映射$S^2 \to S^2$的度为$0$时，存在一个不动点以及一个点$x$，满足$f(x) = -x$。
:::
