---
title: 答案与解法
---

## 自查

::: answer chk:trnv-opening
1. 公共点满足$x^3 = tx$。在$x = 0$处，斜率为$0$和$t$。在$x = \pm\sqrt{t}$处，当$t > 0$时，斜率为$3t$和$t$。因此，直线与曲线横截当且仅当$t \neq 0$。
2. 函数$x^2 + \varepsilon$在$\varepsilon > 0$时没有零点。若$|g' - f'| < 1$，则$g'(1) > 2 - 1 > 0$，且$g'(-1) < -2 + 1 < 0$。由介值定理，$g'$在$[-1, 1]$内有一个零点。
3. $Z$的余维数是$3$，而$\dim S^2 = 2 < 3$。因此$f \pitchfork Z$说明$f(S^2)$不与$Z$相交。
:::

::: answer chk:trnv-preimages
1. 我们有$f^{-1}(Z) = \{0, 1\}$和$f'(0) = 1$，$f'(1) = -1$，所以$f \pitchfork Z$。边界$\partial X = \{0, 1\}$的维数是$0$，而$\partial f$把两个点都映到$Z$中。因此$\partial f$与$Z$不横截。该定理不适用：$f^{-1}(Z)$是维数为$0$的流形，边界为空，但它位于$\partial X$中。
2. 圆柱从$x = 3 - b$延伸到$x = 3 + b$。当$b < 2$时，交集为空。当$b = 2$时，交集是点$(1, 0, 0)$。当$2 < b < 4$时，交集是一条闭曲线。当$b = 4$时，交集是点$(-1, 0, 0)$；当$b > 4$时，交集又为空，此时球面位于圆柱内部。对所有$b$，除$2 = |1 - 3|$和$4 = |1 + 3|$外，两个曲面都横截。
3. 由$X$和$S$的图卡可得到$X \times S$的图卡，其取值于$\mathbb{H}^m \times \mathbb{R}^p$，后者是一个半空间。如果$S$有边界，那么乘积会在$\partial X \times \partial S$中各点处出现角点。
:::

::: answer chk:trnv-approximation
1. 在$y \in S^{n-1}$处的法线是经过$\mathbf{0}$和$y$的直线。线段可以向内延伸到$\mathbf{0}$，但不超过它；向外则可以无限延伸。因此$U = \mathbb{R}^n \setminus \{\mathbf{0}\}$是可能的，且满足$\rho(u) = u/|u|$。它是最大的。点$\mathbf{0}$位于所有点$y$的法线上，而$\rho$在该处只能取一个值。
2. 这一步使$H'$在$t$中对$t \leq 1/3$和$t \geq 2/3$为常数。因此$H'$在闭集$X \times ((-\infty, 0] \cup [1, \infty))$附近是光滑的，其中$f_0$和$f_1$必须保持不变。
3. 它适用于$E$在$C$上是单射的情形，因此恰好适用于长度小于$2\pi$的区间。
:::

::: answer chk:trnv-theorem
1. 若$\dim X < \operatorname{codim} Z$，则横截映射避开$Z$。因此$f$同伦于一个附近映射，其像避开$Z$。
2. 在$\gamma$的零点处，$\gamma^2$的导数为$2\gamma \, d\gamma = 0$。因此$dG$在该处没有来自推力项的分量，在$X$的方向上等于$df_x$。把$\gamma^2$换成$\gamma$时结论相同，因为$\gamma \geq 0$在其零点处取极小值；但在$\partial X$上，极小值并不能使导数为$0$，平方恰好排除了这种情况。
3. 由@cor:trnv-smooth-homotopy可知，存在从$f$到$g$的光滑同伦。在$M \times [0, 1]$上，它的边界映射由$f$和$g$给出，这两个映射都与$Z$横截。现在@cor:trnv-fixed-boundary在内部对它进行修改。
:::

::: answer chk:trnv-complement
1. $L$的余维数是$n - 1$。当$n = 1$时，补集为空；当$n = 2$时，补集有两个连通分支。当$n \geq 3$时，它是连通的。当$n = 3$时，它的群是$\mathbb{Z}$，因为它可以收缩到绕$L$的一个圆周上。当$n \geq 4$时，它是单连通的。
2. 闭集的补集是开集，所以$M \setminus Z$是流形，微小的改动仍留在其中。而@thm:trnv-extension需要一个闭的$Z$，才能知道在$C$上避开$Z$的映射在$C$附近依然有效。
3. 平移使所有点移动相同。当$N = \mathbb{R}^n$时，$f(x) + \mathbf{a} = f(y) + \mathbf{a}$成立当且仅当$f(x) = f(y)$成立，因此没有重合点消失。
:::

::: answer chk:trnv-stability
1. 不对。对于圆周上的恒等映射，映射$g_n(x) = x + \tfrac2n \sin nx$满足$d_0(f, g_n) \leq 2/n$，但它们不是浸入。
2. 证明用到了$g(M_0)$在$N_0$中是开集。在边界点这一点可能不成立。对于闭圆盘，映射$x \mapsto (1 - \varepsilon) x$可以任意接近恒等映射，但它们不是满射。
3. 是的。数$0$是$g$的正则值当且仅当$g \pitchfork \{0\}$，并且$\{0\}$是$\mathbb{R}$的闭子流形。
:::

::: answer chk:trnv-jets
1. $2 + \binom{4}{2} = 8$。坐标是$x_1$、$x_2$、值$y$、两个一阶导数和三个二阶导数。
2. 两个导数坐标都等于$0$的集合。它是闭集，余维数为$2$。圆的维数是$1$，所以横截的2-射流会避开这个集合。圆周上不含这类点的函数构成开稠密集。
3. 恒定推力改变$f$的值，但不改变其一阶导数。所以$(x, p) \mapsto j^1 f_p(x)$不是淹没，这族映射在$j^1 f(x)$附近不能覆盖所有1-射流。
:::

::: answer chk:trnv-generic
1. 余维数是$(3 - 1)(3 - 1) = 4 > 3$。所以一般位置的映射没有秩为$1$的点。
2. 对$(x, y^2 + xy)$，我们有$g_y = 0$和$g_{yy} = 2$，所以$\mathbf{0}$是折点。对$(x, y^4 + xy)$，我们有$g_{xy} = 1$和$g_{yy} = g_{yyy} = 0$。1-射流横截，但该点既不是折点也不是尖点。对$(x, y^3)$，我们有$g_{xy} = g_{yy} = 0$，所以1-射流不横截，该点两者都不是。
3. 折点。赤道上一点的核是$z$方向，而赤道是水平的，所以核不与赤道相切。1-射流在该处横截：在$(1, 0, 0)$附近，映射在坐标换序后为$(y, z) \mapsto (y, \sqrt{1 - y^2 - z^2})$，它在$z$方向的二阶导数在该点为$-1$。借助绕$z$轴的旋转，整个赤道都成立。
:::

::: answer chk:trnv-computing
1. 对于相切的圆，每个$w$的答案都是“未定”。把圆心推近会得到两个经过认证的交点。把圆心推远则得到空列表，这证明两圆不相交。
2. $B$边界上的零点绝不在$B$的内部，所以$B$的任何认证都找不到它。在$B'$中它是内点。
3. 映射$F$的每个分量改变至多$2 \cdot 10^{-4} \leq \mu$，每个偏导数改变至多$10^{-4}$。所以这对映射也恰好有6个交点，并且是横截的。
:::

::: answer chk:trnv-g29-link
1. 这里$g_y = 4y^3 + x + 2\varepsilon y$，$g_{yy} = 12y^2 + 2\varepsilon$，$g_{yyy} = 24y$，$g_{xy} = 1$。当$\varepsilon > 0$时，有$g_{yy} > 0$，所以只有折点。当$\varepsilon < 0$时，有两个尖点，位于$y = \pm\sqrt{-\varepsilon/6}$，其中$g_{yyy} \neq 0$。其他奇点都是折点。
:::

## 练习题

::: solution exr:trnv-line-plane
切空间是$\mathbb{R}\mathbf{v}$和$\{ \mathbf{w} : \mathbf{a} \cdot \mathbf{w} = 0 \}$。它们张成$\mathbb{R}^3$当且仅当$\mathbf{a} \cdot \mathbf{v} \neq 0$。若$\mathbf{a} \cdot \mathbf{v} = 0$，则$\mathbf{a} \cdot (\mathbf{p} + t\mathbf{v})$与$t$无关。所以直线位于$E$内，不横截；或者直线避开$E$，是横截的。

两条直线的切空间至多张成一个平面。所以两条直线横截当且仅当它们没有公共点。
:::

::: solution exr:trnv-diagonal
一个公共点是$(x, x)$与$f(x) = x$。该点处的切空间分别由$(1, f'(x))$和$(1, 1)$张成。它们张成$\mathbb{R}^2$当且仅当$f'(x) \neq 1$。

对于$f(x) = x^2 + c$，坏点满足$2x = 1$和$x = x^2 + c$，因此有$x = 1/2$和$c = 1/4$。图像与对角线横截相交恰好当$c \neq 1/4$。对于$c < 1/4$，有两个不动点；对于$c > 1/4$，没有不动点。
:::

::: solution exr:trnv-subspaces
线性子空间在每一点处的切空间就是该子空间本身。点$\mathbf{0}$同时属于$V$和$W$，因此横截性推出$V + W = \mathbb{R}^n$。反之，若$V + W = \mathbb{R}^n$，则该条件在每个公共点处成立。

这些仿射子空间有公共点当且仅当$\mathbf{q} - \mathbf{p} \in V + W$。所以它们横截当且仅当$V + W = \mathbb{R}^n$或$\mathbf{q} - \mathbf{p} \notin V + W$。在第二种情况下，它们不相交。
:::

::: solution exr:trnv-sphere-hyperboloid
公共点处的法向量是$(x, y, z)$和$(x, y, -z)$。它们平行当且仅当$z = 0$或$x = y = 0$。双曲面上没有满足$x = y = 0$的点。若$z = 0$，则$x^2 + y^2 = 1$，并且该点位于球面上恰好当$r = 1$。所以这两个曲面横截恰好当$r \neq 1$。

在交线上，有$x^2 + y^2 = 1 + z^2$和$1 + 2z^2 = r^2$。对于$r < 1$，交线是空集。对于$r = 1$，交线是圆$x^2 + y^2 = 1$，$z = 0$，即两曲面相切之处。对于$r > 1$，交线是两个高度为$z = \pm\sqrt{(r^2 - 1)/2}$的圆。
:::

::: solution exr:trnv-lean-dimension
Mathlib 提供了两个子空间的和与交的维数公式。我们将假设条件代入该公式。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

example {n : ℕ} (V W : Submodule ℝ (Fin n → ℝ)) (h : V ⊔ W = ⊤) :
    Module.finrank ℝ ↥(V ⊓ W) + n = Module.finrank ℝ V + Module.finrank ℝ W := by
  have key := Submodule.finrank_sup_add_finrank_inf_eq V W
  rw [h, finrank_top, Module.finrank_fin_fun] at key
  omega
```

用余维数表示，它说明$\operatorname{codim}(V \cap W) = \operatorname{codim} V + \operatorname{codim} W$。这是@thm:trnv-preimage-boundary的线性情形。
:::

::: solution exr:trnv-near-homotopic
1. 设$\rho \colon U \to N$是@lem:trnv-retraction的收缩。将$y \in N$映到其到闭集$\mathbb{R}^K \setminus U$的距离的函数连续且为正，因此在紧集$N$上有最小值$\varepsilon > 0$。（若$U = \mathbb{R}^K$，取$\varepsilon = 1$。）令$|f(x) - g(x)| < \varepsilon$。点$(1 - t) f(x) + t g(x)$到$f(x)$的距离小于$\varepsilon$，所以它们位于$U$内。因此$H(x, t) = \rho((1 - t) f(x) + t g(x))$是从$f$到$g$的同伦。若$f(x) = g(x)$，则$H(x, t) = \rho(f(x)) = f(x)$。若$f$和$g$光滑，则$H(x, h(t))$在$X \times \mathbb{R}$上光滑，步长为$h$的@lem:pou-step。
2. 对于$S^n$，取$U = \mathbb{R}^{n+1} \setminus \{\mathbf{0}\}$和$\rho(u) = u/|u|$。若$|f(x) - g(x)| < 2$，则$f(x)$和$g(x)$不是对径点。因此两点间的线段不含$\mathbf{0}$，且$H$有定义。$S^1$中任意两点的距离至多为$2$。所以若$\varepsilon > 2$，到$S^1$的所有映射都会彼此同伦。但$S^1$的恒等映射的次数为$1$，常值映射的次数为$0$，所以它们不同伦（@prop:fgrp-circle-classes）。
:::

::: solution exr:trnv-composite
设$f(x) \in Z$，因此$g(f(x)) = c$。线性映射$dg$在$f(x)$处满射，其核为$T_{f(x)}Z$。对于满射的线性映射$A \colon V \to W$和子空间$V' \subseteq V$，有$A(V') = W$当且仅当$V' + \ker A = V$。取$V' = df_x(T_xM)$，这表示：$d(g \circ f)_x$满射当且仅当$df_x(T_xM) + T_{f(x)}Z = T_{f(x)}N$。满足$x$的点$f(x) \in Z$就是满足$(g \circ f)(x) = c$的点。因此这两个条件相同。
:::

::: solution exr:trnv-special-linear
$\det$在可逆的$A$处的导数是$B \mapsto \det(A) \operatorname{tr}(A^{-1}B)$。所以$SL(n, \mathbb{R})$是正则值$1$的水平集，它在$A$处的切空间是$\{ B : \operatorname{tr}(A^{-1}B) = 0 \}$，其余维数为$1$。设$A \in V \cap SL(n, \mathbb{R})$。矩阵$B = A$属于$V$，即$V$在$A$处的切空间，且$\operatorname{tr}(A^{-1}A) = n \neq 0$。所以$V$不包含于$SL(n, \mathbb{R})$的切空间，这两个空间张成全部矩阵。

由@thm:trnv-preimage-boundary可知，交集为空或维数为$\dim V - 1$。对于对角矩阵，这个维数是$n - 1$，且$I$是一个公共点。对于斜对称矩阵，这个维数是$\tfrac12 n(n - 1) - 1$。若$n$为奇数，则$\det A = \det(-A^{\mathsf T}) = -\det A$，所以$\det A = 0$，交集为空。若$n$为偶数，则对角块为$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$的分块矩阵是斜对称的，其行列式为$1$。
:::

::: solution exr:trnv-sphere-off
由@thm:trnv-whitney-approximation可知，该映射同伦于一个光滑映射；由@thm:trnv-homotopy可知，此光滑映射同伦于一个映射$g \pitchfork Z$。由于$k < c$，映射$g$避开$Z$。

设$k + 1 < c$，并设$f_0, f_1 \colon S^k \to N \setminus Z$在$N$中同伦。由于$Z$是闭集，$N \setminus Z$是流形，且在其中$f_0$和$f_1$同伦于光滑映射。因此可设它们光滑。由@cor:trnv-smooth-homotopy可知，在$N$中存在从$f_0$到$f_1$的光滑同伦$G$。把它看作流形$X = S^k \times [0, 1]$上的映射。其边界映射避开$Z$，所以它与$Z$横截。由@cor:trnv-fixed-boundary可知，存在$X$上的映射$G' \pitchfork Z$，其边界映射相同。由于$\dim X = k + 1 < c$，映射$G'$避开$Z$。它是在$N \setminus Z$中从$f_0$到$f_1$的同伦。
:::

::: solution exr:trnv-sphere-null
由@thm:trnv-whitney-approximation可知，可设映射$f \colon S^k \to S^n$光滑。由于$k < n$，$S^k$中每一点都是临界点。由萨德定理（@thm:pou-sard）可知，$f(S^k)$的测度为零，因此存在不在其中的点$q \in S^n$。从$q$出发的球极投影是同胚$S^n \setminus \{q\} \to \mathbb{R}^n$。在$\mathbb{R}^n$中，映射$t \mapsto (1 - t) u$把每个点$u$映到$\mathbf{0}$。所以$f$在$S^n \setminus \{q\}$中同伦于常值映射。

第一步是必要的。连续映射$S^k \to S^n$可以是满射，如皮亚诺曲线所示。
:::

::: solution exr:trnv-compute-cubic
1. 当且仅当$4a^3 + 27b^2 < 0$，即$a = -u$且$u > 0$、$|b| < 2u^{3/2}/\sqrt{27}$时，恰有三个根。对于$u \leq c \leq 27/4$，有$2u^{3/2}/\sqrt{27} \leq c$，所以该区域位于正方形内。它的面积是
$$ \int_0^c \frac{4 u^{3/2}}{\sqrt{27}} \, du = \frac{8 \, c^{5/2}}{5 \sqrt{27}} . $$
正方形的面积是$4c^2$。所以这部分是$\dfrac{2 \sqrt c}{5\sqrt{27}} \approx 0.0770 \sqrt c$。
2. `examples/G9/transversality/cubic.go`中的函数`ShareOfThree`做这件事。函数$y^3 + ay + b$恰有三个根当且仅当$a < 0$，且它在$-\sqrt{-a/3}$处为正、$\sqrt{-a/3}$处为负。表格显示了一次运行中，每个$c$有$1000$对数据。没有一对与$4a^3 + 27b^2$的符号不符。三次运行使用相同的随机数，所以误差方向相同。计数部分的标准差分别为$0.006$、$0.008$和$0.011$。

| $c$ | 三个根 | 预期部分 |
| --- | --- | --- |
| $1/4$ | $0.049$ | $0.0385$ |
| $1$ | $0.097$ | $0.0770$ |
| $4$ | $0.178$ | $0.1540$ |

3. 根是$(-a, -b)$在$(x, y) \mapsto (x, y^3 - xy)$映射下的原像，即@ex:trnv-cusp的映射。重根意味着$(-a, -b)$位于$S(f)$的像集上，该像集是临界值的集合。根据萨德定理（@thm:pou-sard），这个集合的测度为零，因此随机一对点落在其外部的概率为$1$。
:::

::: solution exr:trnv-noncompact
设$\beta \colon \mathbb{R} \to [0, 1]$光滑，满足$\beta(0) = 1$，且对$|x| \geq 1$有$\beta(x) = 0$。设$q(x) = 1/(1 + x^2)$，并设$g_n(x) = (x, \, q(x)(1 - \beta(x - n)))$。第二分量至少为$0$，且在$x = n$处为$0$。所以它在该处的导数为$0$，并且$g_n$在$n$处不与$x$轴横截。差$g_n - f$的第二分量是$-q(x) \beta(x - n)$，它在$[n - 1, n + 1]$外为$0$。由于$q$和$q'$在无穷远处趋于$0$，且$\beta$、$\beta'$有界，所以该差及其导数一致趋于$0$。

所以，对于闭集$Z$的映射，在紧集上的一致有界或在$\mathbb{R}$上的一致有界情况下都不是开映射。设$\delta(x) = q(x)/2$。若$|g - f| < \delta$，则$g$的第二分量大于$q/2 > 0$。因此$g$避开$Z$且与之相切。
:::

::: solution exr:trnv-embeddings-open
1. 首先，$|g'(t)| > 1 - 2/\pi > 0$，所以$g$定义浸入。设$s < t$是不同点的参数。我们可以取$d = t - s \in (0, \pi]$：给其中一个参数加上一个周期，再交换它们的名字。于是$|\gamma(t) - \gamma(s)| = 2 \sin(d/2) \geq 2d/\pi$，因为正弦在$[0, \pi/2]$上为凹函数。取$u = g - \gamma$，可得$|u(t) - u(s)| \leq \int_s^t |u'| < 2d/\pi$。所以$g(t) - g(s) \neq \mathbf{0}$。紧致圆周上的单射浸入是嵌入。
2. 设$c > 2/\pi$。选取周期为$2\pi$的光滑函数$\lambda$，满足$|\lambda| \leq c$，在$[0, \pi]$上的积分为$2$，在$[\pi, 2\pi]$上的积分为$-2$。这是可行的，因为$c\pi > 2$：在区间$[0, \pi]$的大部分上取介于$2/\pi$和$c$之间的常数，在两端附近光滑下降到$0$，并在$[\pi, 2\pi]$上取相反数。令$g(t) = \gamma(t) + \bigl( \int_0^t \lambda, \, 0 \bigr)$。它的周期为$2\pi$，且$|g' - \gamma'| \leq c$。但$g(0) = (1, 0)$且$g(\pi) = (-1 + 2, 0) = (1, 0)$，所以$g$不是单射。
3. *这个数$a$。* 如果不存在，则有$x_j \neq y_j$个$|f(x_j) - f(y_j)|/|x_j - y_j| \to 0$。取子列后，$x_j \to x$且$y_j \to y$。于是$f(x) = f(y)$，从而$x = y$。与@eq:trnv-difference-quotient中一样，在坐标卡中，对向量$u \neq \mathbf{0}$，商趋于$|df_x(u)|$，至多差一个从下方有界的因子。因此$df_x(u) = \mathbf{0}$，矛盾。*这个数$C$。* 取有限多个坐标卡，其像包含闭球$\overline{B_i}$，使得这些开球覆盖$M$。由勒贝格数引理，存在一个$\eta > 0$，使得$M$中满足$|x - y| < \eta$的两点落在同一个球内。*靠近对角线：* 若$|x - y| < \eta$，则沿球内的线段积分$u$的导数。它至多是常数倍的$d_1(f, g)$，而坐标卡中的距离至多是常数倍的$|x - y|$。*远离对角线：* 若$|x - y| \geq \eta$，则$|u(x) - u(y)| \leq 2 d_1(f, g) \leq (2/\eta) \, d_1(f, g) \, |x - y|$。取较大的常数为$C$。现在令$d_1(f, g) < \delta = a/(2C)$。于是$|g(x) - g(y)| \geq (a - a/2)|x - y|$，所以$g$是单射。对于$M$中过$x$、速度为$v$的曲线，同样的估计给出$|dg_x(v)| \geq (a/2)|v|$。因此$g$是单射浸入，因而是嵌入。
:::

::: solution exr:trnv-symmetric-rank
设$A_0$为秩为$i$的对称矩阵。$A_0$的像是$\ker A_0$的正交补。在一组标准正交基下，若后$n - i$个向量张成$\ker A_0$，则矩阵$A_0$的块为$P_0$、$0$、$0$、$0$，其中$P_0$是一个$i$阶可逆对称矩阵。换到另一组标准正交基，是对称矩阵空间上的一个线性同构，且保持秩不变。对于接近$A_0$的对称矩阵$A$，用$P$、$Q$、$Q^{\mathsf T}$、$S$记它的块。由@eq:trnv-block，秩为$i$当且仅当
$$ \Psi(A) = S - Q^{\mathsf T} P^{-1} Q = 0 . $$
矩阵$\Psi(A)$是$n - i$阶对称矩阵，且$\Psi$是到这些矩阵所成空间的淹没，因为$S$是自由的。该空间的维数为$\tfrac12(n - i)(n - i + 1)$，即余维数。

在$A_0$处有$Q = 0$，所以$\Psi$的导数把$B$映到$S$处的块。它的核由这样的对称矩阵$B$组成：其相应块为$0$。这就是说，对所有$\mathbf{v}, \mathbf{w} \in \ker A_0$都有$\mathbf{v}^{\mathsf T} B \mathbf{w} = 0$。

核的维数分别为$1$、$2$、$3$时，其余维数分别为$1$、$3$、$6$。一个带一个或两个参数、与所有这些子流形都横截的族，其中的矩阵核的维数至多为$1$。在带三个参数的族中，维数为$2$的核可以出现在孤立点处，并在推移后保持在那里。
:::

::: solution exr:trnv-distinct-values
我们称练习中的函数为好的。

*稠密性。* 由@cor:trnv-generic，在给定函数附近存在一个$f$，其在临界点$p_1, \dots, p_l$处的海森矩阵可逆。选取光滑函数$\beta_i \geq 0$，其支集互不相交，且在$p_i$的邻域$V_i$上满足$\beta_i = 1$。令$f_{\mathbf{c}} = f + \sum c_i \beta_i$。在紧集$M \setminus \bigcup V_i$上，微分$df$没有零点。所以当$|\mathbf{c}|$很小时，$f_{\mathbf{c}}$的微分在那里也没有零点。在$V_i$上有$df_{\mathbf{c}} = df$。所以$f_{\mathbf{c}}$有相同的临界点，这些点处的海森矩阵也相同，而函数值为$f(p_i) + c_i$。对任意小的$\mathbf{c}$，这些函数值互不相同。当$\mathbf{c} \to \mathbf{0}$时，对每个$q$都有$d_q(f_{\mathbf{c}}, f) \to 0$。

*开性。* 设$f$是好的。在每个$p_i$附近取一个坐标卡和其中以$p_i$为中心的闭小球$K_i$，使得矩阵$A = \operatorname{Hess} f(p_i)$在$K_i$上按算子范数满足$|\operatorname{Hess} f(x) - A| \leq \tfrac14 |A^{-1}|^{-1}$。若$d_2(f, g)$很小，则在$K_i$上有$|\operatorname{Hess} g(x) - A| \leq \tfrac12 |A^{-1}|^{-1}$。由中值定理，$|\nabla g(x) - \nabla g(y) - A(x - y)| \leq \tfrac12 |A^{-1}|^{-1} |x - y|$，且$|A(x - y)| \geq |A^{-1}|^{-1}|x - y|$。所以$\nabla g$在$K_i$上是单射，而$g$在$K_i$内至多有一个临界点。该点处的海森矩阵可逆。在$K_i$的内部之外，微分$df$在某个紧集上无零点，所以当$d_1(f, g)$很小时，$dg$在那里也无零点。把$K_i$取得足够小，使得区间$f(K_i)$互不相交。当$d_0(f, g)$很小时，集合$g(K_i)$也互不相交。所以$g$的不同临界点有不同的函数值。
:::

::: solution exr:trnv-circle-maps
称为$f$良好的，如果它满足该条件。每个映射附近都存在一个良好的映射。首先，@thm:trnv-jet对于$L_0(S^1, S^1)$，其余维数为$1$，给出一个在其附近的映射，该映射在每个临界点处二阶导数不是$0$。然后我们使值不同，如同@exr:trnv-distinct-values的解所示。如果$f$是稳定的，则$f = \psi \circ g \circ \varphi$具有一个良好的$g$以及微同胚$\psi$、$\varphi$。$f$的临界点是$\varphi^{-1}(q)$，对应于$q$的临界点$g$。由链式法则$f'' \neq 0$可知，在那里，含有$g'(q) = 0$的项消失。值为$\psi(g(q))$，且全部不同。因此$f$是良好的。

现在设$f$是好的，并设$g$靠近$f$。

*无临界点。* 设$F, G \colon \mathbb{R} \to \mathbb{R}$为提升，满足$F(x + 2\pi) = F(x) + 2\pi d$。导数$F'$和$G'$没有零点，且符号相同。映射$f$和$g$有相同的度$d$，因为相近的映射同伦（@exr:trnv-near-homotopic）。这里$d \neq 0$，因为$F$单调。所以$F$和$G$是$\mathbb{R}$的微分同胚。令$\Phi = F^{-1} \circ G$。则$F(\Phi(x) + 2\pi) = G(x) + 2\pi d = G(x + 2\pi)$，所以$\Phi(x + 2\pi) = \Phi(x) + 2\pi$。因此$\Phi$定义$S^1$的微分同胚$\varphi$，且$g = f \circ \varphi$。

*有临界点。* 设$p_1, \dots, p_l$为$f$按循环顺序排列的临界点。由@exr:trnv-distinct-values的证明，$g$在每个$p_i$附近至多有一个临界点，没有其他临界点。因为$f'$在$p_i$处变号，所以$g'$在$p_i$附近也变号。于是在$p_i$附近恰有一个$g$的临界点$q_i$。函数值$w_i = g(q_i)$分别靠近不同的数$v_i = f(p_i)$，所以它们在$S^1$上有相同的循环顺序。存在$S^1$的一个接近恒等映射的微分同胚$\psi$，满足对所有$i$都有$\psi(v_i) = w_i$：在互不相交的小弧内移动$v_i$。我们把$f$换成$\psi \circ f$，并可取$v_i = w_i$。

选取彼此接近的提升$F$和$G$。则$F(p_i) = G(q_i)$，因为它们都是$v_i$的提升且彼此接近。在从$p_i$到$p_{i+1}$的弧上，函数$F$严格单调；在从$q_i$到$q_{i+1}$的弧上，函数$G$也严格单调，且端点值相同。令$\varphi$在每条弧上取为$F^{-1} \circ G$，即$F$在该弧上的限制的逆。这些映射拼成$S^1$的同胚$\varphi$，满足$f \circ \varphi = g$。它在弧内光滑，且$\varphi' > 0$。在$p_i$附近，由泰勒公式有$F(x) = v \pm (x - p_i)^2 k(x)$，其中$k > 0$光滑，所以有光滑坐标$u = (x - p_i)\sqrt{k(x)}$使得$F = v \pm u^2$。同理，在$q_i$附近有光滑坐标$w$使得$G = v \pm w^2$，且符号相同，因为二阶导数相近。映射$\varphi$保持临界点两侧，所以它由$u = w$给出。因此$\varphi$光滑，在$q_i$处也满足$\varphi' > 0$。所以$g = f \circ \varphi$，其中$\varphi$是微分同胚，从而$f$是稳定的。
:::

::: solution exr:trnv-triple-points
*族。* 设$j \colon S \to \mathbb{R}^a$是嵌入，并设$\mathcal{P}$是次数至多为$3$的多项式映射$\mathbb{R}^a \to \mathbb{R}^3$所成的空间。令$g_p = f + p \circ j$。当$p$很小时，由@thm:trnv-stability，它在每个$d_q$中的$f$附近都是浸入。

*不同点处的值。* 设$u_1, \dots, u_4 \in \mathbb{R}^a$互不相同。对每个$i$，存在次数至多为$3$的多项式，它在$u_i$处取$1$，在其余三个点处取$0$。它是三个仿射函数的乘积。每个仿射函数在$u_i$处取$1$，在另一个点处取$0$。所以$p \mapsto (p(u_1), \dots, p(u_4))$是映到$(\mathbb{R}^3)^4$上的满射。两个点和三个点的情形也如此。

*横截性。* 设$S^{(k)}$为$S$中$k$个不同点的元组所成的流形，维数为$2k$。映射$(x_1, \dots, x_k, p) \mapsto (g_p(x_1), \dots, g_p(x_k))$从$S^{(k)} \times \mathcal{P}$到$(\mathbb{R}^3)^k$在$k \leq 4$时是淹没。所以由@thm:trnv-parametric，对几乎每个$p$，映射$S^{(k)} \to (\mathbb{R}^3)^k$在$k = 2, 3, 4$时与$\Delta_k = \{ (y, \dots, y) \}$横截。$\Delta_k$的余维数是$3(k - 1)$。固定一个这样的小$p$，并令$g = g_p$。

*四个点。* 这里$8 < 9$，所以没有这样的点。

*紧性。* 因为$g$是浸入，$S$的每一点都有一个邻域，$g$在其中是单射。由勒贝格数引理，存在$\eta > 0$，使得当$g(x) = g(y)$且$x \neq y$时，$x$和$y$的距离至少为$\eta$。所以由$S^{(k)}$中满足$W_k$的元组组成的集合，在$k$个$S$的乘积中是闭集，从而是紧的。

三个点。$S^{(3)}$的维数是$6$，这是$\Delta_3$的余维数。所以$W_3$是一个维数为$0$的紧致流形，是一个有限点集。

*两个点。* 集合$W_2$是维数为$4 - 3 = 1$的紧致子流形。在$(x, y) \in W_2$处，横截性说明向量$(dg_x(v), dg_y(w))$和$(z, z)$张成$\mathbb{R}^3 \times \mathbb{R}^3$。在$(a, b) \mapsto a - b$下，该映射是满射，其核为$T\Delta_2$，这说明$dg_x(T_xS) + dg_y(T_yS) = \mathbb{R}^3$。所以两个切平面不同，两片以一定角度相交。
:::

::: solution exr:trnv-cusp-form
*准备工作。* 我们把目标坐标$Y$替换为$Y - g_x(\mathbf{0}) X$。于是$g_x(\mathbf{0}) = 0$，并且在$\mathbf{0}$处的条件$g_y = g_{yy} = 0$、$g_{xy} \neq 0$、$g_{yyy} \neq 0$保持不变。因此，函数$g$在$\mathbf{0}$处的泰勒级数中没有次数不超过$1$的项，没有$y^2$项，有$g_{xy} \, xy$项，还有带有$e = g_{yyy}/6 \neq 0$的$e y^3$项。

*除法步骤。* 我们把给定的命题关于$u = y^3$写成
$$ y^3 = 3a(f) \, y^2 + b(f) \, y + c(f) $$
其中$a$、$b$、$c$是$\mathbf{0}$附近关于$(X, Y)$的光滑函数。我们在$\mathbf{0}$处比较泰勒系数，此时$f = (x, g)$。

- 常数项给出$c(\mathbf{0}) = 0$。$y$项给出$b(\mathbf{0}) = 0$，$y^2$项给出$a(\mathbf{0}) = 0$，因为$g$中没有这两项。
- $x$项得到$c_X(\mathbf{0}) = 0$。
- $y^3$项给出$1 = c_Y(\mathbf{0}) \, e$。乘积$a(f)y^2$和$b(f)y$不含$y^3$，因为$g(0, y)$从$e y^3$开始。所以$c_Y(\mathbf{0}) \neq 0$。
- $xy$项给出$0 = b_X(\mathbf{0}) + c_Y(\mathbf{0}) \, g_{xy}$。$c$的$2$次项只贡献$x^2$和次数至少为$3$的项。所以$b_X(\mathbf{0}) \neq 0$。

*配立方。* 令$y' = y - a(f)$。由$y^3 - 3a y^2 - b y - c = 0$和$y = y' + a$，我们得到
$$ y'^3 - (b + 3a^2) \, y' - (c + ab + 2a^3) = 0 . $$
设$b' = b + 3a^2$和$c' = c + ab + 2a^3$是$(X, Y)$的两个函数。方程变成$c'(f) = y'^3 - b'(f) \, y'$。

*坐标。* 在目标空间取$X' = b'(X, Y)$和$Y' = c'(X, Y)$。在$\mathbf{0}$处函数$a$、$b$、$c$都为零，所以$b'_X = b_X \neq 0$、$c'_X = c_X = 0$、$c'_Y = c_Y \neq 0$。雅可比行列式为$b_X c_Y \neq 0$。在源空间取$x' = b'(f(x, y))$和$y' = y - a(f(x, y))$。由于$f$在$\mathbf{0}$处的偏导数为$(1, 0)$和$(0, 0)$，$x'$的偏导数为$b_X$和$0$，并且$\partial y'/\partial y = 1$。行列式为$b_X \neq 0$。由反函数定理，这两组都是$\mathbf{0}$附近的坐标。在这些坐标中，映射$f$为
$$ X' = x' , \qquad Y' = y'^3 - x' y' . $$
:::
