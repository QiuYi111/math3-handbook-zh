---
title: 练习
---

::: exercise exr:cell-power-map {level=1}
设$f_k(z) = z^k$，其中$S^1 \subseteq \mathbb{C}$上，$k$为整数。

1. 对于$k \ge 1$，像@fig:cell-local-degree那样用@lem:cell-local-sum求$\deg f_k$。
2. 对于$k \le -1$，用反射$r(z) = \bar{z}$写出$f_k = f_{-k} \circ r$，再由@thm:cell-degree-properties求$\deg f_k$。
3. 求$\deg f_0$，以及$S^2$上指标为$S f_k$的悬挂。
:::

::: exercise exr:cell-platonic {level=1}
一个正多面体的面是正$p$边形，每个顶点处有$q$个面相接，其中$p, q \ge 3$成立。

1. 证明 $2 E = p F = q V$。
2. 利用欧拉公式（@cor:cell-euler-polyhedra）证明 $\frac{1}{p} + \frac{1}{q} = \frac{1}{2} + \frac{1}{E}$。
3. 找出所有数对 $(p, q)$，并检验 @fig:cell-polyhedra中的数值。
:::

::: exercise exr:cell-s2-s1 {level=1}
给$S^2 \times S^1$赋予乘积结构，在维数$0$、$1$、$2$和$3$上各有一个胞腔。

1. 说明为何$d_1 = 0$和$d_2 = 0$。
2. 利用@sec:cell-computations的反射论证证明$d_3 = 0$。
3. 写出 $H_k(S^2 \times S^1)$ 和 $\chi(S^2 \times S^1)$。
:::

::: exercise exr:cell-moore {level=1}
设$k \ge 1$，设$X_k$是把一个$2$维胞腔通过映射$z \mapsto z^k$粘上所得到的圆。

1. 求$X_k$的细胞复形及其同调。
2. 对于哪些$k$，$X_k$与$\mathbb{R}P^2$是同胚的？对于哪些$k$，它是可缩的？
3. 求$\chi(X_k)$，并证明：$X_k$与$X_l$同调，仅当$k = l$时。
:::

::: exercise exr:cell-rp3 {level=2}
1. 由@prop:cell-rpn计算$H_*(\mathbb{R}P^3)$，再取$m = 2$的透镜空间重新计算。
2. 证明商映射$p \colon S^3 \to \mathbb{R}P^3$的度为$\pm 2$，其中两个群的生成元按$H_3 \cong \mathbb{Z}$取。对$\mathbb{R}P^3$到$\mathbb{R}P^3 / \mathbb{R}P^2 \cong S^3$的收缩使用@lem:cell-local-sum，再使用@eq:cell-symmetric。
3. 说明同样的论证如何对$S^2 \to \mathbb{R}P^2$接着收缩到$\mathbb{R}P^2 / \mathbb{R}P^1$的映射给出$0$。
:::

::: exercise exr:cell-cpn-euler {level=2}
1. 由胞腔计数和贝蒂数两种方法证明$\chi(\mathbb{C}P^n) = n + 1$。
2. 证明空间上每个 CW 结构都满足$c_k \ge b_k$，并推出$\mathbb{C}P^n$上每个 CW 结构至少有$n + 1$个胞腔。
3. 证明$\mathbb{R}P^n$上每个 CW 结构在$n \ge 1$时都至少有两个胞腔。$\mathbb{R}P^2$上的结构能恰好有两个胞腔吗？
:::

::: exercise exr:cell-even-sphere-fields {level=2}
设$n$为偶数。

1. 证明每一个映射 $f \colon S^n \to S^n$ 都存在一个点 $x$，使得 $f(x) = x$ 或 $f(x) = -x$ 成立。使用 @prop:cell-antipodal。
2. 推导出$S^n$不存在连续切向场且无零点，如同@prop:cell-hairy-ball所示。
3. 求一个没有不动点的映射$S^n \to S^n$，以及一个映射，其中没有点$x$满足$f(x) = -x$。
:::

::: exercise exr:cell-covering-euler {level=2}
1. 验证@prop:cell-covering-euler是否适用于该覆叠$S^{2n} \to \mathbb{R}P^{2n}$。证明：若$\mathbb{R}P^{2n}$以$k$页覆叠一个有限CW复形，则$k = 1$。
2. 设$M_g$以$k$页覆叠$N_h$。证明$2 - 2 g = k (2 - h)$，并推得：当$k = 2$时$g = h - 1$。这个公式对$h = 2$的情况说明了什么？
3. 求自由群$F_2$中指数为$3$的子群的秩，并画出一个实现该子群的施赖尔图。
:::

::: exercise exr:cell-surface-degree {level=2}
设$T^2 = S^1 \times S^1$具有一个顶点、两条边和一个$2$-胞腔的乘积结构，且对整数$k$和$l$，设$f(z, w) = (z^k, w^l)$。

1. 证明$f$是胞腔映射。
2. 证明$f$的度为$k l$，两侧的生成元都是@prop:cell-surfaces的$[T^2]$。使用链映射$f_2$以及开$2$-胞腔上的局部度。
3. 推得：环面有任意给定度的自映射，而每个映射$S^2 \to T^2$的度都是$0$。
:::

::: exercise exr:cell-lean-rank-nullity {level=2 lean=true}
@thm:cell-euler-invariance的证明在每一维都使用了$c_k = z_k + r_k$。在Lean中证明$\mathbb{Q}$上的秩–零度定理，然后证明维度为整数、且以像的商空间形式出现的形式。

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] (f : V →ₗ[ℚ] W) :
    finrank ℚ (LinearMap.range f) + finrank ℚ (LinearMap.ker f) = finrank ℚ V := by
  sorry

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] [FiniteDimensional ℚ W] (f : V →ₗ[ℚ] W) :
    (finrank ℚ W : ℤ) - finrank ℚ V =
      (finrank ℚ (W ⧸ LinearMap.range f) : ℤ) - finrank ℚ (LinearMap.ker f) := by
  sorry
```
:::

::: exercise exr:cell-compute-projective {level=2 compute=true}
使用`examples/G5/cellular/cellular.go`中的函数`RPn`、`CPn`、`Homology`、`EulerCells`和`EulerBetti`。

1. 对$n \le 10$，打印$\mathbb{R}P^n$和$\mathbb{C}P^n$的边界矩阵与同调，并验证@prop:cell-rpn和@prop:cell-cpn。
2. 用这两个函数验证：$\chi(\mathbb{R}P^n)$在$n$为偶数时等于$1$，在$n$为奇数时等于$0$。
3. 用`Product`计算$H_*(\mathbb{R}P^2 \times \mathbb{R}P^2)$。解释为什么它的贝蒂数与一个点的相同，以及为什么$\chi = 1 = \chi(\mathbb{R}P^2)^2$。
:::

::: exercise exr:cell-compute-polytopes {level=2 compute=true}
编写一个函数：输入凸多胞形的面数$f_0, \ldots, f_{d-1}$，返回@eq:cell-euler-poincare的交错和。

1. 在五种正多面体、对$d \le 8$的$d$-单纯形、$d$-立方体和$d$-维正轴体上检验该公式。$d$-立方体有$f_k = 2^{d-k} \binom{d}{k}$，$d$-单纯形有$f_k = \binom{d+1}{k+1}$。
2. 在维度为$4$的正多胞体中，检查其面数分别为$(24, 96, 96, 24)$、$(120, 720, 1200, 600)$和$(600, 1200, 720, 120)$的情况。
3. 用二项式定理证明$d$-立方体和$d$-单纯形的公式。
:::

::: exercise exr:cell-cellular-proof {level=3}
本题完成@thm:cell-cellular-singular的证明。

1. 设$f \colon X \to Y$为胞腔映射。证明同构$H^{\mathrm{CW}}_n \cong H_n$与$f$诱导的映射可交换。对任意维的$X$，结合对$H_n(X^{n+1}) \cong H_n(X)$使用@lem:cell-skeleta的第3部分，逐项验证证明中的四个同构。
2. 证明：一个Δ复形的胞腔复形（以它的单纯形为胞腔）就是第6章中它的单纯链复形，区别仅在于生成元的符号。
:::

::: exercise exr:cell-antipodal-proof {level=3}
本题用胞腔法，对$n$归纳证明@prop:cell-antipodal的第1部分。给$S^n$赋予这样的胞腔结构：在每个维数$k \le n$上有两个胞腔$e^k_+$和$e^k_-$，即$S^k \subseteq S^n$的开上半球和下半球。在$D^k$上定义$\Phi_\pm(y) = (y, \pm \sqrt{1 - |y|^2})$。

1. 证明维数$k$的两个胞腔都通过$S^{k-1}$的恒等映射附着，因此$d(e^k_+) = d(e^k_-)$。证明对$k \ge 1$，$z_k = e^k_+ - e^k_-$生成$k$维的循环群。
2. 证明对径映射$a$是胞腔映射，且$a \circ \Phi_+ = \Phi_- \circ (-\mathrm{id}_{D^k})$。
3. 在$S^{k-1}$上使用归纳假设$\deg a = (-1)^k$，证明$a_k(e^k_+) = (-1)^k e^k_-$和$a_k(e^k_-) = (-1)^k e^k_+$。
4. 推得$a$在$z_n$上的作用为$(-1)^{n+1}$，并得出结论。
:::

::: exercise exr:cell-lens {level=3}
设$L$为@prop:cw-lens的透镜空间，维数为$2 n - 1$。

1. 用@prop:cw-lens的第3部分证明$2 \le k \le n$时$d_{2k-1} = 0$。两个半球$u \le 0$和$u \ge 0$都映到$(2k - 2)$-胞腔上，其中一个可经旋转$\rho$得到，且反射$u \mapsto -u$交换它们。
2. 写出$L(m, r)$的同调，以及以$m = 3$为参数的$5$维透镜空间的同调。
3. 证明$L(m, r)$与$\mathbb{R}P^3$仅在$m = 2$时同调相同，且$L(m, r)$绝不与$S^3$同伦等价。
:::

::: exercise exr:cell-free-action {level=3}
设$G$是一个群，通过同胚自由作用在$S^{2n}$上，即对每个$g \neq 1$和每个$x$，$g(x) \neq x$。

1. 证明 $g \mapsto \deg g$ 是一个同态 $G \to \{ \pm 1 \}$。
2. 用@prop:cell-antipodal的第2部分证明这个同态是单射。推得$G$的阶为$1$或$2$。
3. 若$G$有限，则其作用是覆叠空间作用，轨道空间是有限CW复形。证明再次由@prop:cell-covering-euler和轨道空间$S^{2n}/G$可得$|G| \le 2$。
4. 证明每个有限循环群在$S^{2n-1}$上作用自由。
:::

::: exercise exr:cell-hopf1927 {level=4 source=hopf1927}
霍普夫1927年的论文把指标和推广到各维流形上的向量场。本题检验一个向量场。设$n \ge 2$，并设$\sigma \colon S^n \setminus \{ N \} \to \mathbb{R}^n$为从北极点$N$出发的球极投影。

1. 设$e$是$\mathbb{R}^n$的一个单位向量。证明$S^n \setminus \{ N \}$上的向量场$v = (d \sigma)^{-1} e$可通过$v(N) = 0$连续延拓到$S^n$，且$N$是它唯一的零点。
2. 在$N$附近使用坐标图$w = x / |x|^2$，其中$x = \sigma(p)$。证明当$u \in S^{n-1}$和$t > 0$很小时，该处的向量场在点$w = t u$指向$e - 2 (u \cdot e) u$的方向。
3. 在$S^{n-1}$上设$g(u) = e - 2 (u \cdot e) u$。证明$g(u) = g(-u)$，$-e$恰好有两个原像$\pm e$，且$g$的度为$\pm (1 + (-1)^n)$。使用@eq:cell-symmetric和@prop:cell-antipodal。
4. 得出$v$的零点的指标为$\pm \chi(S^n)$，与霍普夫定理一致，并与$n = 2$时的@fig:cell-hairy-ball比较。
:::

::: exercise exr:cell-whitehead1949 {level=4 source=whitehead1949}
怀特黑德根据把一个空间分成胞腔的两个条件，将这类空间命名为CW复形。每个胞腔的闭包只与有限多个胞腔相交，这叫闭包有限性。一个集合若与每个闭胞腔的交都是闭集，就是闭集，这是弱拓扑。

1. 证明：按照@def:cw-complex中的定义，一个CW复形具有这两个性质。利用@thm:cw-compact-finite以及@lem:cw-topology的第3部分。
2. 设$Y$是$m \ge 1$时从$0$到$\mathbb{R}^2$中点$(1, 1/m)$的线段之并，赋予$\mathbb{R}^2$的子空间拓扑。把它分成顶点$0$、各端点以及开线段。证明它是闭包有限的。设$B$对每个$m$包含第$m$条线段上距$0$为$1/m$的点。证明$B$与每个闭胞腔的交都是闭集，但$B$在$Y$中不是闭集。
3. 把圆盘$D^2$分成开盘和$S^1$上的点，每一部分都是一个$0$-胞腔。证明弱拓扑成立，但闭包有限性不成立。证明$0$-胞腔之并的$H_0$是$\mathbb{Z}$，因此这个划分不满足@lem:cell-skeleta。
:::
