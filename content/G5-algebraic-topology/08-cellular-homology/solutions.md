---
title: 答案与解法
---

## 自我检测

::: answer chk:cell-examples
1. 立方体有 $8$ 个顶点、$12$ 条棱和 $6$ 个面，并且 $8 - 12 + 6 = 2$。
2. 每个字母$a_i$出现两次，指数为$+1$，所以$d_2 = 2 a_1 + 2 a_2 + 2 a_3$。只有一个顶点，所以$d_1 = 0$。因此$H_1(N_3) = \mathbb{Z}^3 / \langle 2 (a_1 + a_2 + a_3) \rangle$。在基$a_1 + a_2 + a_3$、$a_2$、$a_3$下，这可以写成$\mathbb{Z}/2 \oplus \mathbb{Z}^2$。
3. 对于楔，$d_1 = 0$，因为两个$1$维胞腔都是回路；并且$d_2 = 0$，因为$2$维胞腔是用常值映射贴上的。对于环面，$d_1 = 0$和$d_2 = a + b - a - b = 0$。这两个复形都是$\mathbb{Z} \xleftarrow{0} \mathbb{Z}^2 \xleftarrow{0} \mathbb{Z}$。这两个空间不同伦等价：楔的基本群是自由群$F_2$，它不是阿贝尔群；而环面的基本群是$\mathbb{Z}^2$。
:::

::: answer chk:cell-degree
1. 由@prop:cell-antipodal，三个度数分别为$(-1)^2 = 1$、$(-1)^3 = -1$和$(-1)^4 = 1$。$S^1$与$S^3$的对径映射都同伦于恒等映射，对应旋转$x \mapsto e^{i \pi t} x$。而$S^2$的对径映射不同伦于恒等映射，因为它的度数是$-1$。
2. 这两个原像是$(0, 0, 1)$和$(0, 0, -1)$。在第一个原像附近，$f$是恒等映射，局部度为$1$。在第二个原像附近，$f$是反射$x_2 \mapsto -x_2$，局部度为$-1$。两者的和为$0$，也就是$\deg f$，因为$f$不包含开的下半球（见@thm:cell-degree-properties第 3 部分）。
3. 若$f$没有不动点，则由@prop:cell-antipodal可得$\deg f = (-1)^3 = -1$。若对所有$x$都有$f(x) \neq -x$，则$\deg f = 1$。这两种情况都不是$0$。
:::

::: answer chk:cell-cellular
1. 群$C^{\mathrm{CW}}_k$当$k$为偶数且$k \ge 2$时，以及当$k = 1$时，都是$0$。每个$d_k$$k$为奇数的映射都终止于这样的群，或仅在$k = 1$时终止于$C_0$，那里$C_1 = 0$。每个$d_k$$k$为偶数的映射都始于零群。所以所有$d_k$都是$0$。
2. 从$v$到$w$的一个$1$维胞腔，由@thm:cell-boundary-formula第 2 部分可知其$d_1 = w - v$。单纯边界是$\partial [v, w] = w - v$。所以这两个复形一致。
3. 这里$d_1 = 0$，所以$H_1 = \mathbb{Z}^3 / \operatorname{im} d_2$和$H_2 = \ker d_2$。两者的秩都不超过$3$，并且当$d_2 = 0$时都等于$3$，例如三个圆周之楔与三个球面之楔的情形。
:::

::: answer chk:cell-computations
1. 这个复形是$\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z}$，从$C_0$到$C_6$。所以$H_*(\mathbb{R}P^6) = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0$。
2. 对于$a a b b$，$d_2 = 2 a + 2 b$，且$H_1 = \mathbb{Z}^2 / \langle 2 (a + b) \rangle \cong \mathbb{Z} \oplus \mathbb{Z}/2$，基为$a + b$、$b$。对于$a b a b^{-1}$，$d_2 = 2 a$，且$H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$。因为这是同一个曲面，所以这些群应当一致。
3. 该乘积在维度$0$、$1$、$2$、$3$、$4$、$5$上分别有 1、2、1、1、2、1 个胞腔。相邻维数之间的边界各消去一个因子$e^1$，而该坐标上的反射会把两个局部度数抵消。其他边界都来自常值映射。因此$H_* = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}, \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$。
:::

::: answer chk:cell-euler
1. 三个结构$e^0 \cup e^1$、$e^0 \cup e^1$和$e^0 \cup e^2$的乘积在维度$0$到$4$上的胞腔数为$1, 2, 2, 2, 1$，所以$\chi = 1 - 2 + 2 - 2 + 1 = 0$。所有边界映射都是$0$，因此贝蒂数就等于这些胞腔数，总和也相同。
2. 设$P$和$H$分别表示五边形的个数和六边形的个数。那么$F = P + H$、$2 E = 5 P + 6 H$和$3 V = 5 P + 6 H$。因此$V - E + F = (5 P + 6 H) (\frac{1}{3} - \frac{1}{2}) + P + H = \frac{P}{6}$。欧拉公式给出$P = 12$。
3. 两种都不行。若有$k$层的覆叠，则第一种情形会得到$\chi(N_2) = 0 = k \cdot 1$，第二种情形会得到$\chi(N_3) = -1 = k \cdot 0$。
:::

::: answer chk:cell-approximation
1. 旋转$\theta$是胞腔映射，当且仅当它固定顶点$1$，即$\theta$是$2 \pi$的整数倍。每个映射$z \mapsto z^k$都固定$1$，而$1$维骨架就是整个$S^1$，所以它们都是胞腔映射。
2. 在$C^{\mathrm{CW}}_1 = \mathbb{Z}$上，链映射$f_1$是乘以整数$m$。由于$H_1 = \mathbb{Z} / 2 \mathbb{Z}$是$C_1$的商群，$f_*$在$H_1$上是模$2$乘以$m$。
3. 给出$S^1$和$S^2$的单顶点结构。一个胞腔映射$S^1 \to S^2$把$S^1$映入$S^2$的$1$-骨架，也就是该顶点。由@thm:cell-approximation，每个映射都同伦于这样的常值映射。
:::

## 练习题

::: solution exr:cell-power-map
1. 点$1$有$k$个原像$e^{2 \pi i j / k}$。在每个原像附近，$f_k$是同胚，映到$1$周围的一段弧上，且保持方向，所以每个局部度都是$1$，因此$\deg f_k = k$。
2. 在圆$z^{-1} = \bar{z}$上，所以$z^k = \bar{z}^{-k} = f_{-k}(r(z))$。因此$\deg f_k = \deg f_{-k} \cdot \deg r = (-k)(-1) = k$，由@thm:cell-degree-properties的第一部分和第六部分得出。
3. 映射$f_0$是常值映射，因此不是满射，度为$0$。由@thm:cell-degree-properties的第5部分，对每个$k$都有$\deg S f_k = k$。
:::

::: solution exr:cell-platonic
1. 每条边位于两个面上，并连接两个顶点。每个面有$p$条边，每个顶点连接$q$条边。数（边，面）对和（边，顶点）对，得到$2 E = p F$和$2 E = q V$。
2. 将$V = 2 E / q$和$F = 2 E / p$代入$V - E + F = 2$，并除以$2 E$。
3. 因为$\frac{1}{E} > 0$，我们需要$\frac{1}{p} + \frac{1}{q} > \frac{1}{2}$，即$(p - 2)(q - 2) < 4$。在$p, q \ge 3$下，解为$(3, 3)$、$(3, 4)$、$(4, 3)$、$(3, 5)$和$(5, 3)$。它们给出$E = 6, 12, 12, 30, 30$，进而得到$(V, F) = (4, 4)$、$(6, 8)$、$(8, 6)$、$(12, 20)$和$(20, 12)$。这些就是@fig:cell-polyhedra中的四面体、八面体、立方体、二十面体和十二面体。
:::

::: solution exr:cell-s2-s1
1. $1$-胞腔$e^0 \times e^1$是唯一点处的一个环，所以$d_1 = 0$。$2$-胞腔$e^2 \times e^0$通过常值映射附着，所以$d_2 = 0$。
2. $3$-胞腔$e^2 \times e^1$只能与$e^2 \times e^0$相交。这个开胞腔中的一点有两个原像$(x, \pm 1)$，位于$\partial (D^2 \times D^1)$中。反射$t \mapsto -t$交换这两个原像，度为$-1$，且不改变附着映射。由@eq:cell-symmetric，局部度相互抵消，所以$d_3 = 0$。
3. 所有边界都是$0$，所以对$k = 0, 1, 2, 3$有$H_k(S^2 \times S^1) \cong \mathbb{Z}$，并且$\chi = 1 - 1 + 1 - 1 = 0$。
:::

::: solution exr:cell-moore
1. 该复形是$\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{k} \mathbb{Z}$，因为附着映射在圆上的度为$k$。所以$H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}/k$和$H_2 = 0$。
2. 当$k = 1$时，附着映射是同胚，且$X_1 \cong D^2$是可缩的。当$k = 2$时，它是@prop:cw-projective中的映射$z \mapsto z^2$，且$X_2 \cong \mathbb{R}P^2$。当$k \ge 2$时，$H_1 \ne 0$，所以$X_k$不是可缩的。当$k \ne 2$时，$H_1 \not\cong \mathbb{Z}/2$，所以$X_k \not\cong \mathbb{R}P^2$。
3. 对每个$k$都有$\chi(X_k) = 1 - 1 + 1 = 1$。群$H_1 = \mathbb{Z}/k$有$k$个元素，因此它决定了$k$。
:::

::: solution exr:cell-rp3
1. 由@prop:cell-rpn，该复形是$\mathbb{Z} \xleftarrow{0} \mathbb{Z} \xleftarrow{2} \mathbb{Z} \xleftarrow{0} \mathbb{Z}$，且$H_* = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}$。参数为$m = 2$和$n = 2$的透镜空间是$\mathbb{R}P^3$，而@sec:cell-computations给出相同的列表。
2. 设 $q \colon \mathbb{R}P^3 \to \mathbb{R}P^3 / \mathbb{R}P^2$。由于 $d_3 = 0$ 和 $H_3(\mathbb{R}P^2) = 0$，映射 $j_3$ 是同构，且 $q_*$ 将 $H_3(\mathbb{R}P^3)$ 同构地映到商球面的 $H_3$ 上。所以 $\deg p = \pm \deg (q \circ p)$。映射 $q \circ p$ 满足 $q \circ p \circ a = q \circ p$。开$3$-胞腔中的一点有两个原像 $\pm x$，在 $x$ 处的局部度为某个 $\varepsilon = \pm 1$。在 $S^3$ 上，对径映射的度为 $1$，所以由 @eq:cell-symmetric，两个局部度都是 $\varepsilon$，因此 $\deg (q \circ p) = 2 \varepsilon$。
3. 在$S^2$上，对径映射的度为$-1$，所以两个局部度分别为$\varepsilon$和$-\varepsilon$，和为$0$。这就是@fig:cell-rpn-boundary的边界$d_3 = 0$。
:::

::: solution exr:cell-cpn-euler
1. 每个维度$0, 2, \ldots, 2 n$各有一个胞腔，所以$\chi = n + 1$。由@prop:cell-cpn，这些维度的贝蒂数为$1$，其余维度为$0$，总和相同。
2. $H_k$是$\ker d_k$的商，而$\mathbb{Z}^{c_k}$是它的子群。因此$b_k \le \operatorname{rank} \ker d_k \le c_k$。对于$\mathbb{C}P^n$，胞腔的总数至少为$\sum_k b_k = n + 1$.
3. 对于$n \ge 1$，$H_0 \ne 0$且$H_1 \ne 0$，所以$c_0 \ge 1$且$c_1 \ge 1$。对于$\mathbb{R}P^2$，$H_1 = \mathbb{Z}/2$是$\mathbb{Z}^{c_1}$的某个子群被$d_2$的非零像所取商的商群，所以也有$c_2 \ge 1$。$\mathbb{R}P^2$上的结构至少需要三个胞腔，而标准结构恰好有三个。
:::

::: solution exr:cell-even-sphere-fields
1. 如果$f$没有不动点，那么由@prop:cell-antipodal的第2部分，$\deg f = (-1)^{n+1} = -1$。如果对所有$x$都有$f(x) \ne -x$，那么由第3部分，$\deg f = 1$。两者不能同时成立，所以$f$有一点满足$f(x) = x$或$f(x) = -x$。
2. 如果$v$是无零点的切向量场，那么$f(x) = v(x) / |v(x)|$与$x$正交，所以对所有$x$都有$f(x) \ne \pm x$。这与第1部分矛盾。
3. 对径映射没有不动点，恒等映射没有满足$f(x) = -x$的点。
:::

::: solution exr:cell-covering-euler
1. $\chi(\mathbb{R}P^{2n}) = 1$，因为从$0$到$2 n$的每个维度各有一个胞腔，并且$\chi(S^{2n}) = 2 = 2 \cdot 1$，正如@prop:cell-covering-euler对二重覆盖所预言的那样。如果$\mathbb{R}P^{2n}$以$k$层覆盖有限复形$Y$，那么$1 = k \chi(Y)$，所以$k = 1$。
2. @prop:cell-covering-euler给出$\chi(M_g) = k \chi(N_h)$，即$2 - 2 g = k (2 - h)$。当$k = 2$时，这成为$2 - 2 g = 4 - 2 h$，所以$g = h - 1$。当$h = 2$时，它写成$2 - 2 g = 0$，所以$g = 1$，并且对$k$没有条件限制。
3. 由@prop:pres-schreier-index，秩为$3 (2 - 1) + 1 = 4$。一个施赖埃尔图有顶点$0, 1, 2$，有从$i$到$i + 1$的边$a$（模$3$），以及每个顶点处的环$b$。它有$3$个顶点和$6$条边，并且$1 - \chi = 1 - (3 - 6) = 4$。
:::

::: solution exr:cell-surface-degree
1. 顶点$(1, 1)$不动，$1$-骨架$S^1 \times \{ 1 \} \cup \{ 1 \} \times S^1$映入自身。
2. 设$\Phi(s, t) = (e^{2 \pi i s}, e^{2 \pi i t})$在正方形$[0, 1]^2$上，令$q$把$1$-骨架坍缩为一点。取$k, l \ne 0$。开胞腔中的点$\Phi(s_0, t_0)$有$|k l|$个原像$(s, t)$，都在开正方形中，满足$k s \equiv s_0$和$l t \equiv t_0$模$1$。在每个原像附近，$q \circ f$是这些坐标下的线性映射$(s, t) \mapsto (k s, l t)$。它的局部度是$k l$的符号，因为正缩放同伦于恒等映射，而反射的度为$-1$。所以$f_2(e) = |k l| \operatorname{sign}(k l) \, e = k l \, e$。如果$k$或$l$为$0$，那么$f$把$T^2$映入$1$-骨架，且$f_2 = 0$。由于两边都满足$j_2 [T^2] = e$，且$j_2$与$f$可交换，所以$f_* [T^2] = k l [T^2]$。
3. 映射$(z, w) \mapsto (z^d, w)$的度为$d$。映射$S^2 \to T^2$的度为$0$，这是由@sec:cell-degree中的$\mathbb{R}^2$上的提升得到的。
:::

::: solution exr:cell-lean-rank-nullity
第一个命题是 Mathlib 中的`LinearMap.finrank_range_add_finrank_ker`。对于第二个命题，`Submodule.finrank_quotient_add_finrank`给出$\dim (W / \operatorname{im} f) + \dim \operatorname{im} f = \dim W$。关于自然数的两个等式变成为一个关于整数的等式，由`omega`求解。

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] (f : V →ₗ[ℚ] W) :
    finrank ℚ (LinearMap.range f) + finrank ℚ (LinearMap.ker f) = finrank ℚ V := by
  exact LinearMap.finrank_range_add_finrank_ker f

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] [FiniteDimensional ℚ W] (f : V →ₗ[ℚ] W) :
    (finrank ℚ W : ℤ) - finrank ℚ V =
      (finrank ℚ (W ⧸ LinearMap.range f) : ℤ) - finrank ℚ (LinearMap.ker f) := by
  have h1 := LinearMap.finrank_range_add_finrank_ker f
  have h2 := Submodule.finrank_quotient_add_finrank (LinearMap.range f)
  omega
```

第二种形式是余核减去核。按度数交替求和，它就是从胞腔到贝蒂数的过渡。Mathlib 定义了`HomologicalComplex.eulerChar`，即链的维数的交错和，以及`HomologicalComplex.homologyEulerChar`，即同调维数的交错和。它们相等就是新的一步。
:::

::: solution exr:cell-compute-projective
1. 测试`Example`在`cellular_test.go`中将$\mathbb{R}P^1$的同调打印到$\mathbb{R}P^{10}$，并将$\mathbb{C}P^1$的同调打印到$\mathbb{C}P^3$。例如，$\mathbb{R}P^{10}$给出$\mathbb{Z}$，奇数维为五个$\mathbb{Z}/2$，偶数维从$2$到$10$为$0$。对于$\mathbb{R}P^n$，边界矩阵依次为$(0)$和$(2)$；对于$\mathbb{C}P^n$，则为空。
2. 胞腔给出$\sum_{k=0}^{n} (-1)^k$，当$n$为偶数时它等于$1$，当$n$为奇数时它等于$0$。贝蒂数为$b_0 = 1$，当$n$为奇数时为$b_n = 1$，总和相同。
3. 程序给出$\mathbb{Z}$、$\mathbb{Z}/2 \oplus \mathbb{Z}/2$、$\mathbb{Z}/2$、$\mathbb{Z}/2$、$0$。所有高于$0$维的群都是有限群，所以$b_0 = 1$，其他贝蒂数都是$0$，和一个点一样。乘积的胞腔相乘，所以$\chi(X \times Y) = \chi(X) \chi(Y)$，这里等于$1 \cdot 1$。
:::

::: solution exr:cell-compute-polytopes
1. 一个面数的简短循环给出柏拉图立体的$2$，并给出$d$-单纯形、$d$-超立方体和交叉多胞体的$1 + (-1)^{d-1}$，其中交叉多胞体的值为$f_k = 2^{k+1} \binom{d}{k+1}$。测试`TestPolyhedra`检验这些立体和$4$-超立方体。
2. $24 - 96 + 96 - 24 = 0$、$120 - 720 + 1200 - 600 = 0$和$600 - 1200 + 720 - 120 = 0$，如$\chi(S^3) = 0$。
3. 对于立方体，$\sum_{k=0}^{d} (-1)^k 2^{d-k} \binom{d}{k} = (2 - 1)^d = 1$，项$k = d$是$(-1)^d$。所以到$d - 1$为止的和为$1 - (-1)^d = 1 + (-1)^{d-1}$。对于单纯形，令$j = k + 1$。则$\sum_{j=1}^{d} (-1)^{j-1} \binom{d+1}{j} = 1 + (-1)^{d+1}$，因为对$0 \le j \le d + 1$的完整交错和是$(1 - 1)^{d+1} = 0$。
:::

::: solution exr:cell-cellular-proof
1. 证明使用了$H_n(X^{n-1}) = 0$、$H_{n-1}(X^{n-2}) = 0$和$H_n(X^{n+1}) \cong H_n(X)$。前两个是@lem:cell-skeleta的第2部分，该部分仅涉及有限骨架。第三个是第3部分，其证明通过紧性处理无穷情况：每一条链都包含在某个有限骨架中。细胞映射$f$将每一对$(X^k, X^{k-1})$映射到$(Y^k, Y^{k-1})$，并将每个$X^k$映射到$Y^k$。映射$j_n$和$\partial_{n+1}$以及包含映射$X^{n+1} \to X$对于此类映射而言是自然的，依据@thm:exc-long-exact。因此，$f_*$与证明中的四个同构都可交换，复合同构$H^{\mathrm{CW}}_n(X) \cong H_n(X)$也与$f$可交换。
2. 设$e_\alpha$为$n$-单纯形$\sigma \colon \Delta^n \to X$的胞，并取$\iota_n$为$\Delta^n$在$H_n(\Delta^n, \partial \Delta^n)$中的恒等单纯形所在的类。则$\partial \iota_n = \sum_i (-1)^i \delta_i$；并且由@thm:cell-boundary-formula的证明，$d_n(e_\alpha)$对应于$\sum_i (-1)^i \sigma \circ \delta_i$所在的类。每个$\sigma \circ \delta_i$都是一个面的特征映射。所以$d_n(e_\alpha) = \sum_i (-1)^i e_{\sigma \delta_i}$，即单纯形边界。
:::

::: solution exr:cell-antipodal-proof
1. $\Phi_\pm$限制在$S^{k-1} = \partial D^k$上是$y \mapsto (y, 0)$，即$S^{k-1}$的恒等映射。所以$d(e^k_+) = d(e^k_-)$，于是$z_k$是一个循环。当$k \ge 2$时，循环$z_{k-1} = d(e^k_+)$不是$0$。当$k = 1$时，$d(e^1_\pm) = (1, 0) - (-1, 0) \ne 0$。所以$\ker d_k = \mathbb{Z} z_k$。
2. 对每个$k$，$a$都把$S^k$映到自身，所以它是细胞映射。并且$a(\Phi_+(y)) = (-y, -\sqrt{1 - |y|^2}) = \Phi_-(-y)$。
3. $(D^k, S^{k-1})$中的映射$-\mathrm{id}$在$H_k(D^k, S^{k-1}) \cong \tilde{H}_{k-1}(S^{k-1})$上的作用与$S^{k-1}$的对跖映射相同。由归纳假设，它等于乘以$(-1)^k$。当$k = 1$时，它交换$S^0$中的两个点，并在$\tilde{H}_0(S^0)$上乘以$-1$。所以$a_k(e^k_+) = (-1)^k e^k_-$，同理$a_k(e^k_-) = (-1)^k e^k_+$。
4. $a_n(z_n) = (-1)^n (e^n_- - e^n_+) = (-1)^{n+1} z_n$。因为$H_n(S^n) \cong \ker d_n = \mathbb{Z} z_n$，且这个同构与细胞映射$a$可交换，所以$\deg a = (-1)^{n+1}$。
:::

::: solution exr:cell-lens
1. 设$f$为$(2k - 1)$-胞的附着映射，再复合到$(2k - 2)$-胞上的收缩映射。由@prop:cw-lens的第3部分，当$u \le 0$时$f(x, u) = q \Phi_k(x)$，而$f(x, u) = q \Phi_k(\rho(x))$对$u \ge 0$成立。设$g(x, u) = (\rho(x), -u)$。则在上半球面每一点附近，$f = f \circ g$。开胞中的一个点在$p$处有一个前像，满足$u < 0$；在$g^{-1}(p)$处还有一个前像，满足$u > 0$。@eq:cell-symmetric的论证只用到该点附近$f = f \circ g$的性质，所以两个局部度数相差因子$\deg g$。这里$\rho$是复线性的，因而同伦于恒等映射，而$u \mapsto -u$是反射。所以$\deg g = -1$，于是$d_{2k-1} = 0$。
2. $H_*(L(m, r)) = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$。当维度为$5$和$m = 3$时，$H_* = \mathbb{Z}, \mathbb{Z}/3, 0, \mathbb{Z}/3, 0, \mathbb{Z}$。
3. $H_1(L(m, r)) = \mathbb{Z}/m$而$H_1(\mathbb{R}P^3) = \mathbb{Z}/2$，所以它们只在$m = 2$时一致。因为$m \ge 2$，所以$H_1 \neq 0 = H_1(S^3)$。
:::

::: solution exr:cell-free-action
1. 每个$g$都是同胚，所以$\deg g = \pm 1$，并且由@thm:cell-degree-properties的第1部分，$\deg (g h) = \deg g \deg h$。
2. 当$g \ne 1$时，映射$g$没有不动点，所以$\deg g = (-1)^{2n+1} = -1$。因此核是平凡的，而$G$嵌入到$\{ \pm 1 \}$中。
3. 轨道映射是一个覆盖映射，共有$|G|$层。所以$2 = \chi(S^{2n}) = |G| \, \chi(S^{2n}/G)$，且$|G|$整除$2$。
4. $\mathbb{Z}/m$通过$z \mapsto e^{2 \pi i j / m} z$作用于$S^{2n-1} \subseteq \mathbb{C}^n$。当$j \not\equiv 0$时，它没有不动点，因为$e^{2 \pi i j / m} z = z$推出$z = 0$。
:::

::: solution exr:cell-hopf1927
1. 逆投影$\sigma^{-1}$是共形的，共形因子为$2 / (1 + |x|^2)$。所以$|v| = 2 / (1 + |x|^2)$，并且当点趋于$N$时它趋于$0$，也就是当$|x| \to \infty$时。在远离$N$处，$d \sigma^{-1}$是单射，所以$v \ne 0$。
2. 该坐标卡$w = x / |x|^2$是从南极点出发的球极投影，它把$N$送到$w = 0$。它在$x$处的导数把$e$送到$(|x|^2 e - 2 (x \cdot e) x) / |x|^4 = |x|^{-2} (e - 2 (u \cdot e) u)$，其中$u = x / |x| = w / |w|$。
3. $g(-u) = g(u)$是显然的。如果$g(u) = -e$，则$(u \cdot e) u = e$，所以$u = \pm e$，且$g(\pm e) = -e$。在$e$附近，写$u = e + h$，其中$h \perp e$。于是$g(u) = -e - 2 h + O(|h|^2)$，所以$g$在那里是局部同胚，局部度数为$\varepsilon = \pm 1$。$S^{n-1}$的对跖映射的度数为$(-1)^n$，所以由@eq:cell-symmetric得到$\deg g = \varepsilon (1 + (-1)^n)$。
4. 指数是向量场$v$在零点周围一个小球面上所指向方向的度数，即$\pm \deg g = \pm (1 + (-1)^n) = \pm \chi(S^n)$。当$n = 2$时，用复数记法，$e - 2 (u \cdot e) u = 1 - (u + \bar{u}) u = -u^2$，其向量场为$-w^2$，见图@fig:cell-hairy-ball，指数为$2$。
:::

::: solution exr:cell-whitehead1949
1. 一个胞的闭包是紧集$\Phi_\alpha(D^n)$，由@thm:cw-compact-finite它与有限多个胞相交。如果$F$与每个闭胞的交都是闭集，那么每个$\Phi_\alpha^{-1}(F)$都是闭集，所以由@lem:cw-topology的第3部分，$F$是闭集。
2. 每条闭线段与三个胞相交：它本身、它的端点以及$0$。集合$B$与每条闭线段交于一点，与每个顶点至多交于一点，所以这些交都是闭集。但$B$中的点趋于$0 \notin B$，所以$B$在$Y$中不是闭集。
3. 闭胞是点$S^1$和整个圆盘$D^2$。一个集合若与$D^2$的交是闭集，它本身就是闭集，所以弱拓扑成立。开圆盘的闭包与不可数多个$0$-胞相交，所以闭包有限性不成立。所有$0$-胞的并是圆周，而圆周是道路连通的，所以它的$H_0$是$\mathbb{Z}$，并非在$0$-胞上自由生成。@lem:cell-skeleta的第1部分对$k = 0$不成立。
:::
