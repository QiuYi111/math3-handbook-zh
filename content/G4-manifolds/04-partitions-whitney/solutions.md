---
title: 答案与解法
---

## 自我检测

::: answer chk:pou-bumps
1. 由$p_2(s) = s^4 - 2s^3$和$p_2'(s) = 4s^3 - 6s^2$，根据@lem:pou-flat的法则得到$p_3(s) = s^2 (s^4 - 6s^3 + 6s^2) = s^6 - 6s^5 + 6s^4$，其度数为$6$。
2. 因子$h(2t + 1)$在$t \le -1/2$时取$0$，在$t \ge 0$时取$1$。因子$h(1 - 2t)$在$t \le 0$时取$1$，在$t \ge 1/2$时取$0$。因此，乘积光滑，在$(-1/2, 1/2)$之外取$0$，在$t = 0$处取$h(1)^2 = 1$。当$t \ne 0$时，有一个因子小于$1$，因为当$s < 1$时$h(s) < 1$成立。因此，乘积只在$t = 0$处取$1$。
3. 在$\lVert \mathbf{x} \rVert \le 1$处，该函数取$1$，因此在$\mathbf{0}$附近为常数。在$\mathbf{0}$之外，范数是光滑的，其复合函数也是光滑的。
:::

::: answer chk:pou-partitions
1. 根据$h(t) + h(1 - t) = 1$，取$\psi_2(x) = h(x + 1/2)$和$\psi_1(x) = 1 - \psi_2(x) = h(1/2 - x)$。于是$\operatorname{supp} \psi_1 = (-\infty, 1/2] \subseteq U_1$，$\operatorname{supp} \psi_2 = [-1/2, \infty) \subseteq U_2$。而选$\psi_2(x) = h\big( (x + 1)/2 \big)$不行：它的支集$[-1, \infty)$不在$U_2$之内。
2. 取闭圆盘$K_j = \{ \lVert \mathbf{x} \rVert \le 1 - 1/(j + 1) \}$。每个都是紧致的，$K_j$位于半径为$1 - 1/(j + 2)$的开圆盘内，该开圆盘在$\operatorname{int} K_{j+1}$中，它们的并集是开圆盘。
3. 一个函数在其支撑集$\{ (1, 0) \}$内有定义，其在该点之外为$0$，因此由连续性可知它在处处为$0$。另一个函数在$(1, 0)$处为$1$，所以它的支撑集包含$(1, 0)$，且不位于该弧上。集合$\{ (1, 0) \}$不是开集，因此这个覆盖不是开覆盖。
:::

::: answer chk:pou-uses
1. 取 $\psi(x) = h(3 - 2\lvert x \rvert)$。它对 $\lvert x \rvert \le 1$是 $1$，对 $\lvert x \rvert \ge 3/2$是 $0$，且在 $0$附近为常数，因此光滑。其支撑集 $[-3/2, 3/2]$位于 $(-2, 2)$内。函数 $h(2 - \lvert x \rvert)$的支撑集为 $[-2, 2]$，并不包含于 $(-2, 2)$内。
2. 第一个是耗尽函数：$f(x, y) \le c$给出$\lvert x \rvert \le \sqrt{c}$和$\lvert y \rvert \le c^{1/4}$，因此子水平集是闭且有界的。第二个不是：$\{ x^2 \le 1 \}$是带状区域$\lvert x \rvert \le 1$，它没有界。
3. 若$f \le c$在$M$上，则$M = f^{-1}\big( (-\infty, c] \big)$是紧集。
:::

::: answer chk:pou-sard
1. 设 $A = \{ \mathbf{a}_1, \mathbf{a}_2, \dots \}$。已知 $\varepsilon > 0$，取以 $\mathbf{a}_j$ 为中心的闭合立方体，体积为 $\varepsilon / 2^{j+1}$。这些立方体覆盖 $A$，其体积之和为 $\varepsilon / 2 < \varepsilon$。
2. $f'(x) = 3x^2 - 3$在$x = \pm 1$处为零，且$f(1) = -2$，$f(-1) = 2$。临界值为$\pm 2$。
3. 所有点都是临界点，唯一的临界值是常数 $c$。集合 $\{ c \}$ 的测度为零，正如 @thm:pou-sard 所述。萨德定理讨论的是临界值，而不是临界点。
:::

::: answer chk:pou-whitney
1. 这里 $n = 1$ 和 $k = 2$，所以映射落在 $\mathbb{R}^4$。坐标图是 $\varphi_N(x, y) = x/(1 - y)$ 和 $\varphi_S(x, y) = x/(1 + y)$。利用 $V_N = \{ y < 1/2 \}$ 和 $V_S = \{ y > -1/2 \}$ 得到 $\rho_N = h(3 - 4y)$ 和 $\rho_S = h(3 + 4y)$。然后 $F = (\rho_N \varphi_N, \ \rho_S \varphi_S, \ \rho_N, \ \rho_S)$，其中 $\rho_N \varphi_N$ 在北极处读作 $0$。
2. 沿单位向量$\mathbf{a} = (a_1, a_2, a_3)$指向$\mathbf{a}^\perp$的投影，其核为$\mathbb{R}\mathbf{a}$。若$a_3 \ne 0$，则核仅与平面$z = 0$在$\mathbf{0}$处相交，因此该投影在平面上是单射的，且是圆的嵌入。若$a_3 = 0$，则圆映射为一条线段：该映射是二对一的，在切线为$\pm \mathbf{a}$的两点上不是浸入。因此，单射投影与浸入相同，即满足$a_3 \ne 0$的情形。
3. $G(1, 0, 0) = (1, 0, 0, 0)$，$G(0, 1, 0) = (-1, 0, 0, 0)$和$G(0, 0, 1) = \mathbf{0}$。
:::

::: answer chk:pou-transversality
1. 兰兰与$x$轴相交于$t = 0$和$t = \pm 1$，速度分别为$(1, -1)$和$(1, 2)$。这些速度不在轴上，所以它们与轴一起张成$\mathbb{R}^2$，映射是横截的。抛物线与轴相交于$t = 0$，速度为$(1, 0)$，它在轴上。因此它不是横截的。
2. $S^2 \cap Z = \{ (0, 0, \pm 1) \}$。在这些点处，$T S^2$是$xy$平面，$TZ$是$z$轴，它们的和是$\mathbb{R}^3$。
3. 当它们不同时，两个通过$\mathbf{0}$的不同的平面张成$\mathbb{R}^3$，一个平面加上自身仅得到该平面本身。
:::

::: answer chk:pou-degree-mod-2
1. 对径映射是微分同胚，所以每个值都是正则值，恰有一个原像，且$\deg_2 = 1$。
2. $2\theta \equiv \pi \pmod{2\pi}$的解是$\theta = \pi/2$和$\theta = 3\pi/2$。共有两个，是偶数，与$\deg_2 = 0$一致。
3. 两者都固定$\mathbf{0}$。一个旋转角度不是$2\pi$的倍数时，不会固定其他任何点。
:::

::: answer chk:pou-link-g3
1. 它有$4$个顶点，$6$条边和$4$个三角形，所以$V - E + F = 2$。
2. 每个三角形有 $3$ 条边，每条边属于 $2$ 个三角形，因此 $E = 3F/2 = 27$。或者数一数网格中的 $9$ 条水平边、$9$ 条垂直边和 $9$ 条对角线边。
3. 是的，映射$t$是同胚，因为它的逆映射把圆上一点送到经过该点的射线与正方形的交点。在边$x = 1$上，$t(1, s) = (1, s)/\sqrt{1 + s^2}$可以延拓到整条直线$x = 1$，其速度不是$\mathbf{0}$：它的角度是$\arctan s$，导数为$1/(1 + s^2) > 0$。其他边由对称性得出。
:::

## 练习题

::: solution exr:pou-flat-bump
两个光滑函数的乘积是光滑的。当$0 < t < 1$时，两个因子都为正，且
$$ f(t) = \exp\Big( -\frac{1}{t} - \frac{1}{1 - t} \Big) = \exp\Big( -\frac{1}{t(1 - t)} \Big) . $$
在$(0, 1)$之外，一个因子是$0$。指数在$t(1 - t)$最大的地方最大，即在$t = 1/2$处。所以最大值是$f(1/2) = e^{-4} \approx 0.0183$。
:::

::: solution exr:pou-line-partition
函数$S$光滑且递增，当$x \le -1/4$时$0$，当$x \ge 1/4$时$1$。所以$\psi_k \ge 0$。若$x \le k - 3/4$，则$\psi_k(x)$的两项都是$0$；若$x \ge k + 3/4$，则两项都是$1$。所以$\operatorname{supp} \psi_k \subseteq [k - 3/4, k + 3/4] \subseteq U_k$。每个点至多属于这些区间中的两个，所以这族区间是局部有限的。固定$x$，当$N$足够大时，求和可递推相消：
$$ \sum_{k = -N}^{N} \psi_k(x) = S(x + N + 1/2) - S(x - N - 1/2) = 1 - 0 = 1 . $$
函数$\psi_k$在$S(x - k + 1/2) = 1$和$S(x - k - 1/2) = 0$时为$1$，即在$[k - 1/4, k + 1/4]$上。
:::

::: solution exr:pou-cube-map
在角内，$F$是$\theta \mapsto 3\theta$。$w = e^{i\phi}$的原像是$e^{i(\phi + 2\pi j)/3}$，其中$j = 0, 1, 2$。导数是$3 \ne 0$，所以每个点都是正则的。所以$\deg_2 F = 1$，带符号计数为$3$。映射$G$是$\theta \mapsto -3\theta$。$w$的原像是$e^{-i(\phi + 2\pi j)/3}$，也有三个且都是正则的，但每个的符号是$-1$。所以$\deg_2 G = 1$，带符号计数为$-3$。
:::

::: solution exr:pou-height-squared
$f$在$\mathbf{p}$处的微分是$\mathbf{v} \mapsto 2z v_3$在$T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$上的限制。当$z = 0$时它是$0$；当$z \ne 0$时，若$\mathbf{p}^\perp$是$xy$平面，即在两极处，它也是$0$。所以临界点是赤道和两个极点，临界值是$0$和$1$。

当$c < 0$或$c > 1$时，水平集是空集。当$c = 0$时，它是赤道。当$0 < c < 1$时，它是两个圆$z = \pm \sqrt{c}$，是正则水平集。当$c = 1$时，它是两个极点。这五个集合都是光滑子流形。正则水平集定理只给出情况$0 < c < 1$；在$c = 1$时，集合的维数是$0$，不是$1$；在$c = 0$时，没有定理能预言这个圆。
:::

::: solution exr:pou-graph-null
设 $\varepsilon > 0$。因为 $f$ 一致连续，所以存在整数 $N \ge 1/\varepsilon$，使得当 $\lvert x - y \rvert \le 1/N$ 时，$\lvert f(x) - f(y) \rvert \le \varepsilon$ 成立。在每个区间 $[j/N, (j + 1)/N]$ 上，图像位于一个宽 $1/N$、高 $2\varepsilon$ 的矩形内。这个矩形被 $2\varepsilon N + 2$ 个边长为 $1/N$ 的闭方形覆盖。因此，图像被总面积为 $N (2\varepsilon N + 2)/N^2 = 2\varepsilon + 2/N \le 4\varepsilon$ 的方形覆盖。对于定义在 $\mathbb{R}$ 上的函数，其图像是区间 $[k, k + 1]$ 上图像的并，其中 $k \in \mathbb{Z}$，而可数个测度为零的集合的并仍有测度为零。
:::

::: solution exr:pou-proper-maps
映射$x \mapsto x^2$是正常的：紧集$K \subseteq [-c, c]$的原像是闭集，并且位于$[-\sqrt{c}, \sqrt{c}]$内。由同样的界可知它是耗尽函数。映射$x \mapsto e^x$不是正常的，因为$[0, 1]$的原像是$(-\infty, 0]$；同样，它也不是耗尽函数。$S^1$的包含映射是正常的，因为$K \cap S^1$是紧集$S^1$的闭子集。投影不是正常的，因为$\{ 0 \}$的原像是$y$轴。

耗尽函数$f \colon M \to \mathbb{R}$总是正常的，因为$f^{-1}([a, b])$是紧集$f^{-1}\big( (-\infty, b] \big)$的闭子集。反过来不成立：$x \mapsto -x^2$是正常的，但不是耗尽函数。
:::

::: solution exr:pou-homotopy-relation
自反性：$H(p, t) = F(p)$。对称性：若$H$把$F$送到$G$，则$(p, t) \mapsto H(p, 1 - t)$把$G$送到$F$。传递性：设$H$把$F$送到$G$，$H'$把$G$送到$K$，并如@sec:pou-transversality那样让两者都驻定，使得$H(p, t) = G(p)$在$t \ge 2/3$时成立，$H'(p, t) = G(p)$在$t \le 1/3$时成立。令
$$ L(p, t) = H(p, 2t) \ \text{ for } t \le 1/2 , \qquad L(p, t) = H'(p, 2t - 1) \ \text{ for } t \ge 1/2 . $$
当$1/3 < t < 2/3$时，两个公式都给出$G(p)$。所以在开集$M \times (1/3, 2/3)$上$L = G \circ \mathrm{pr}_1$成立，且$L$在三个开集$t < 1/2$、$t > 1/2$、$1/3 < t < 2/3$上分别光滑，这三个开集覆盖$M \times \mathbb{R}$。它把$F$送到$K$。
:::

::: solution exr:pou-veronese
1. 若$V(\mathbf{p}) = V(\mathbf{q})$，则平方项给出$q_i = \varepsilon_i p_i$，其中$\varepsilon_i = \pm 1$。乘积项给出$p_i p_j = \varepsilon_i \varepsilon_j p_i p_j$，所以当$p_i p_j \ne 0$时$\varepsilon_i = \varepsilon_j$。因此非零坐标都按同一个符号$\varepsilon$变化，且$\mathbf{q} = \varepsilon \mathbf{p}$。反过来显然成立，因为$V$是二次的。
2. $V(\mathbf{p})$的六个坐标是对称矩阵$\mathbf{p}\mathbf{p}^{\mathsf T}$的元素，所以$dV_{\mathbf{p}}(\mathbf{v})$保存$\mathbf{v}\mathbf{p}^{\mathsf T} + \mathbf{p}\mathbf{v}^{\mathsf T}$的元素。若这个矩阵对某个$\mathbf{v} \perp \mathbf{p}$等于$0$，就把它作用到$\mathbf{p}$上：结果是$\mathbf{v} \lVert \mathbf{p} \rVert^2 + \mathbf{p} \langle \mathbf{v}, \mathbf{p} \rangle = \mathbf{v}$，所以$\mathbf{v} = \mathbf{0}$。
3. 由于 $V(-\mathbf{p}) = V(\mathbf{p})$，$V = W \circ \pi$对映射 $W \colon \mathbb{R}P^2 \to \mathbb{R}^6$成立。如同 @prop:pou-rp2-r4的证明，$\pi$是局部微分同胚，所以由第2部分，$W$是光滑的，且其微分是单射。由第1部分，$W$是单射。从紧致空间 $\mathbb{R}P^2$出发的单射连续映射，是其像上的同胚（@thm:tcpt-homeomorphism）。所以 $W$是光滑嵌入。它的像位于超平面 $u_1 + u_2 + u_3 = 1$中，所以 $\mathbb{R}P^2$也嵌入 $\mathbb{R}^5$中。
:::

::: solution exr:pou-degree-powers
对于$k \ne 0$，每个值有$\lvert k \rvert$个原像，且都是正则的，并且$F_0$是常数。所以$\deg_2 F_k = k \bmod 2$。接着，$\deg_2 F_2 = 0 \ne 1 = \deg_2 \mathrm{id}$、$\deg_2 F_3 = 1 \ne 0$表明常值映射的次数，而@thm:pou-mod2-degree给出这两个结论。映射$F_3$和$\mathrm{id}$都有$\deg_2 = 1$，所以$\deg_2$无法区分它们。它们的带符号计数分别为$3$和$1$，而第10章中的整数次数表明它们不同伦。
:::

::: solution exr:pou-torus-curves
速度为$\gamma_k'(t) = (i e^{it}, \ ik e^{ikt})$，在$Z$上的点$(z, 1)$处，$Z$的切空间是$T_z S^1 \times \{ 0 \}$。和$T Z + \mathbb{R} \gamma_k'$等于整个$T T^2$，当且仅当第二分量$ik e^{ikt}$不为$0$，即$k \ne 0$。当$k = 0$时，曲线位于$Z$中，因此不横截。当$k \ne 0$时，$\gamma_k^{-1}(Z) = \{ t : e^{ikt} = 1 \}$由$\lvert k \rvert$个角$2\pi j/\lvert k \rvert$组成，其中$j = 0, \dots, \lvert k \rvert - 1$。
:::

::: solution exr:pou-compute
1. 对该包的检验给出比例$0.3821$、$0.2050$和$0.1067$。围绕长度为$L$的曲线的两条宽为$2\varepsilon$的带状区域，面积约为$4\varepsilon L$，所以该比例约为$4\varepsilon L/(4\pi) = \varepsilon L/\pi$。这给出$L \approx 12.0$、$12.9$和$13.4$。当$\varepsilon$缩小时，估计会改善，因为宽的带状区域会重叠。单位切向量曲线的长度就是总曲率$\int \kappa \lVert \gamma' \rVert \, dt \approx 13.95$。该比例随$\varepsilon$的增大而趋于$0$，这对测度为零的集合是必然的。
2. 在曲线上的$600$个点和$200$个随机方向进行检验，得到$3$个交叉$65$次，$4$个交叉$58$次，$5$个交叉$39$次，$6$个交叉$34$次，$7$个交叉$4$次。最小的计数是$3$。没有交叉的投影会是平面中的嵌入圆，这时结可以被推到该圆上。纽结理论表明，三叶结是打结的，且它的每个投影至少有$3$个交叉。
3. `Folded`的临界值约为$0.677$、$2.464$、$3.819$和$5.606$。位于$(0.677, 2.464)$和$(3.819, 5.606)$中的值，例如$y = 1.5$，有$3$个原像；其他正则值，例如$y = 3$，有$1$个。两种情况下带符号的计数都是$1$。
:::

::: solution exr:pou-lean
该引理对模型为自身的$\mathbb{R}$成立。

```lean
open Manifold Set ContDiff in
example {s t : Set ℝ} (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ f : C^∞⟮𝓘(ℝ, ℝ), ℝ; 𝓘(ℝ, ℝ), ℝ⟯, EqOn f 0 s ∧ EqOn f 1 t ∧ ∀ x, f x ∈ Icc 0 1 :=
  exists_contMDiffMap_zero_one_of_isClosed 𝓘(ℝ, ℝ) hs ht hd
```

Mathlib 中的证明，犹如在@prop:pou-cutoff的证明中那样，从$\mathbb{R}$的覆盖出发构造该函数；该覆盖由$s$和$t$的补集组成，构造所用的从属于该覆盖的光滑单位分解。
:::

::: solution exr:pou-sard-line
设 $\varepsilon > 0$。导数 $f'$在 $[0, 1]$上一致连续，因此存在整数 $N$，使得当 $\lvert x - y \rvert \le 1/N$时，有 $\lvert f'(x) - f'(y) \rvert < \varepsilon$。将 $[0, 1]$划分为区间 $I_j = [j/N, (j + 1)/N]$。若 $I_j$包含临界点 $c$，则在 $I_j$上有 $\lvert f' \rvert = \lvert f' - f'(c) \rvert < \varepsilon$。由中值定理，$f(I_j)$便是长度至多为 $\varepsilon/N$的区间。这些区间覆盖 $f(C)$，其总长度至多为 $N \cdot \varepsilon/N = \varepsilon$。所以 $f(C)$的测度为零。函数 $f$在 $\mathbb{R}$上的临界值是集合 $f(C \cap [k, k + 1])$（$k \in \mathbb{Z}$）的并，按同样的论证，它们的测度为零。
:::

::: solution exr:pou-algebra
1. 在坐标卡 $z$ 中，$F = p$是全纯的，作为 $\mathbb{R}^2$ 上的映射，其雅可比行列式为 $\lvert p'(z) \rvert^2$。所以 $\mathbb{C}$ 中的临界点是 $p'$ 的根，只有有限个。取 $w = 1/z$，则 $F$ 在 $w = 0$ 附近写作 $w \mapsto 1/p(1/w) = w^d/(a_d + a_{d-1} w + \dots + a_0 w^d)$，至多再多出点 $\infty$。球极投影坐标卡与 $z$、$1/z$至多相差一个复共轭，而复共轭不改变临界点。
2. 临界值构成一个有限集，而$S^2$去掉有限集后是连通的。由@lem:pou-stack，计数$\# F^{-1}(y)$在每个正则值附近是常数。连通集上的局部常值函数是常值函数。
3. 若该常数为$0$，则$F(S^2)$会属于临界值构成的有限集。但$F(S^2)$是连通的，且$p$不是常值函数，所以$F(S^2)$是无限的。因此该常数为正，每个正则值都在像中，每个临界值按定义也在像中。所以$F$是满射。由于$F^{-1}(\infty) = \{ \infty \}$，值$0$对某个$z \in \mathbb{C}$等于$p(z)$。
:::

::: solution exr:pou-perron
1. 将一个内点移到$\mathbf{0}$，使得$B_r \subseteq K \subseteq B_R$。设$\mu(\mathbf{x}) = \inf \{ s > 0 : \mathbf{x} \in sK \}$。由凸性得$\mu(\mathbf{x} + \mathbf{y}) \le \mu(\mathbf{x}) + \mu(\mathbf{y})$，并且$\lVert \mathbf{x} \rVert/R \le \mu(\mathbf{x}) \le \lVert \mathbf{x} \rVert/r$。所以$\lvert \mu(\mathbf{x}) - \mu(\mathbf{y}) \rvert \le \lVert \mathbf{x} - \mathbf{y} \rVert/r$，且$\mu$连续。由于$K$是闭集，故$K = \{ \mu \le 1 \}$。映射$\Phi(\mathbf{x}) = \mu(\mathbf{x}) \mathbf{x}/\lVert \mathbf{x} \rVert$，其中$\Phi(\mathbf{0}) = \mathbf{0}$，依据这些界是连续的，并且它把$K$映满到$\bar{B}^k$，其逆映射为$\mathbf{y} \mapsto \lVert \mathbf{y} \rVert \mathbf{y}/\mu(\mathbf{y})$。若$g \colon K \to K$连续，则由@thm:pou-brouwer$\Phi \circ g \circ \Phi^{-1}$有不动点，而它的$\Phi^{-1}$是$g$的不动点。
2. 单纯形$\Delta$在超平面$\sum_i x_i = 1$中是紧致且凸的；该超平面是$\mathbb{R}^{n-1}$的一个副本，$(1/n, \dots, 1/n)$是其中的内点。对于$\mathbf{x} \in \Delta$，$A\mathbf{x}$的各分量都是正的，因为$\mathbf{x} \ge \mathbf{0}$且$\mathbf{x} \ne \mathbf{0}$。所以$T(\mathbf{x}) = A\mathbf{x}/\sum_i (A\mathbf{x})_i$是连续映射$\Delta \to \Delta$。不动点满足$A\mathbf{x} = \lambda \mathbf{x}$，其中$\lambda = \sum_i (A\mathbf{x})_i > 0$，且$\mathbf{x} = A\mathbf{x}/\lambda$的各分量都是正的。
:::

::: solution exr:pou-intersection-mod-2
1. 由@prop:pou-transversality，$F^{-1}(Z)$是$M$的嵌入子流形，余维数为$\dim N - \dim Z = \dim M$，所以它的点是孤立的。它在紧致空间$M$中是闭的，因为$Z$是闭的，所以它是有限的。
2. 取一个从$F$到$G$的同伦$H$，它在两端附近保持不动。在$M \times (-\infty, 1/3)$上它是$F \circ \mathrm{pr}_1$，与$Z$横截，在$t = 1$附近同样如此。由@prop:pou-approximation第3部分的相对形式（它只在$H$中远离这两端的地方作改动；见@guillemin1974第2章），我们可以假设$H \pitchfork Z$。于是$W = H^{-1}(Z)$是$M \times \mathbb{R}$的$1$维子流形，当$t < 1/3$时等于$F^{-1}(Z) \times \mathbb{R}$；当$t > 2/3$时等于$G^{-1}(Z) \times \mathbb{R}$。所以$W \cap (M \times [0, 1])$是紧致的$1$维流形，其边界为$F^{-1}(Z) \times \{ 0 \} \cup G^{-1}(Z) \times \{ 1 \}$。由@prop:pou-one-manifolds，其边界有偶数个点，所以$I_2(F, Z) = I_2(G, Z)$。
3. 曲线$\gamma_1$与$Z$横截，$\gamma_1^{-1}(Z)$中只有一个点，所以$I_2(\gamma_1, Z) = 1$。值不在$Z$中的常值映射与$Z$横截，完全没有交点，所以其$I_2$为$0$。所有常值映射都同伦，因为$T^2$是连通的，所以$\gamma_1$不与其中任何一个同伦。
:::

::: solution exr:pou-sard-paper
萨德讨论的是从$\mathbb{R}^m$的开集到$\mathbb{R}^n$的$C^q$类映射，以及雅可比矩阵的秩小于$n$的点集。他的定理说，当$q \ge m - n + 1$时该点集的像测度为零，而当$m < n$时$q \ge 1$。若$q$更小，结论就不成立。他提到惠特尼1935年的例子@whitney1935b：平面上一个$C^1$类函数，它在临界点构成的连通弧上不是常数。$n = 1$的情形此前已由 A. P. 莫尔斯证明，萨德将其推广到所有$n$。
:::

::: solution exr:pou-brouwer-paper
布劳威尔研究的是同维数$n$的闭流形之间的连续映射，并把流形剖分成单纯形。他把映射换成单纯逼近，后者把每个小单纯形线性地映到一个单纯形上，并按定向的符号来计算覆盖目标中某个选定单纯形的单纯形数目。他证明这个计数不依赖于所做的选择，并且在映射的连续变形下不变。这个数就是度。其应用之一是，他证明了把$n$维球映到自身的每个连续映射都有不动点。球面$S^n$上没有不动点的映射同伦于对径映射，所以它的度数是$(-1)^{n+1}$。球上若有无不动点的映射，就会得到这种球面映射，但其度数为$0$。@thm:pou-brouwer的证明用多项式逼近连续映射，并使用光滑映射和模$2$的度；布劳威尔用单纯形上为线性的映射来逼近，需要整数度。
:::
