---
title: 练习
---

::: exercise exr:oint-sine {level=1}
设$X$是平面中$y = \sin x$的图像，方向向右；设$Z$是$x$轴，方向向右。

1. 用@eq:oint-sign求出$X$与$Z$每个交叉的符号。
2. 取$X$在$[-10, 10]$上的部分。各交叉的符号之和是多少？为什么它不必是$0$？为什么这样的部分之和只能是$-1$、$0$或$1$？
:::

::: exercise exr:oint-double {level=1}
设 $V(x, y) = (x^2 - y^2, 2xy)$。

1. 利用$V$在单位圆上的角度，求零点$\mathbf{0}$的指数。
2. 对$\varepsilon > 0$和$\varepsilon < 0$分别求$(x^2 - y^2 - \varepsilon, 2xy)$的零点，并用行列式求其指数。与第1小题比较。
:::

::: exercise exr:oint-gradients {level=1}
1. 求$xy$和$x^3 - 3xy^2$的梯度在$\mathbf{0}$处的指数。
2. 设$f$是$z^n$在$n \geq 2$时的实部。证明它的梯度是$n \bar{z}^{n-1}$，并求指数。
3. 在$f$的图像上，从点$\mathbf{0}$出发向下走能进几个谷？用这个数表示指数。
:::

::: exercise exr:oint-square-plus-one {level=1}
设$f(z) = z^2 + 1$和$f(\infty) = \infty$，是球面$\mathbb{C} \cup \{\infty\}$到自身的映射。

1. 证明$f$在$\infty$附近光滑，并用$0$的原像求其次数。
2. $z \mapsto \bar{z}^2 + 1$的次数是多少？
3. 求$f$的不动点，并验证@eq:oint-lefschetz。
:::

::: exercise exr:oint-lean-index {level=1 lean=true}
向量场$z^k$在点$0$处绕$0$的指数是$\frac{1}{2\pi i} \oint \frac{(z^k)'}{z^k} \, dz$。在 Lean 中证明：对每个整数$k$，这个数等于$k$。当$k < 0$时，向量场$z^k$等于一个正函数乘以$\bar{z}^{|k|}$。

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral
import Mathlib.Analysis.Calculus.Deriv.ZPow

open Complex Real

example (k : ℤ) (R : ℝ) (hR : 0 < R) :
    (2 * π * I)⁻¹ * ∮ z in C(0, R), deriv (fun w : ℂ => w ^ k) z / z ^ k = k := by
  sorry
```
:::

::: exercise exr:oint-circle-self {level=2}
设$N$是不带边界的连通有向曲面，$C \subset N$是带一个定向的圆（子流形）。

1. 不用@prop:oint-symmetry证明$C \cdot C = 0$：找一条同伦于$C$且不与$C$相交的曲线。
2. 证明$N \setminus C$连通与如下条件等价：在$N$中存在环$f$，满足$I(f, C) = 1$。
:::

::: exercise exr:oint-symmetry-linear {level=2}
设$V$是有向向量空间，$A, B \subseteq V$是有向子空间，满足$A + B = V$，余维数分别为$\alpha$和$\beta$。将$A \cap B$定向为在包含映射$A \to V$下$B$的原像。

1. 证明作为有向空间，$A \cap B = (-1)^{\alpha\beta} \, B \cap A$。
2. @prop:oint-symmetry中哪一部分对应情况$\alpha + \beta = \dim V$？
3. 设$A$是平面$z = 0$，基为$(\mathbf{e}_1, \mathbf{e}_2)$；$B$是平面$x = 0$，基为$(\mathbf{e}_2, \mathbf{e}_3)$，位于$\mathbb{R}^3$中。求$A \cap B$的方向和$B \cap A$的方向。
:::

::: exercise exr:oint-outward-ball {level=2}
设$D \subset \mathbb{R}^m$为闭单位球，$m \geq 1$，且$V \colon D \to \mathbb{R}^m$连续。

1. 设$V(\mathbf{x}) \cdot \mathbf{x} > 0$在$\partial D$上。用$V/|V|$在$\partial D$上的次数证明$V$有零点。
2. 证明只要$V(\mathbf{x})$不是形如$-c\mathbf{x}$且$c \geq 0$在$\partial D$上的形式即可。
3. 推导布劳威尔定理：每一个连续$f \colon D \to D$都有一个不动点。
4. 在第一部分中，设$V$只有有限多个零点。这些零点的指数之和是多少？
:::

::: exercise exr:oint-hairy-sphere {level=2}
1. 用@thm:oint-poincare-hopf证明：对于$n \geq 1$，$S^{2n}$上的每个连续向量场都有零点。
2. 在$S^2$上找一个恰好有一个零点的场，并求这个零点的指数。
3. $S^2$上是否存在一个场，其所有零点都具有索引$-1$？是否存在一个场，其所有零点都具有索引$1$，并且这样的零点有三个？
:::

::: exercise exr:oint-product-field {level=2}
1. 写出$S^1 \times S^2$上的一个无零点场。
2. 设$M$和$N$为闭流形。使用$(V(x), W(y))$在$M \times N$上的场，从@thm:oint-poincare-hopf推出$\chi(M \times N) = \chi(M)\chi(N)$。
3. 设$M$和$N$连通，且$M \times N$上有一个无零点场。$M$或$N$上是否也有一个？
:::

::: exercise exr:oint-link-direction {level=2}
设$K$和$L$是$\mathbb{R}^3$中的不相交的闭合有向曲线。

1. 如果一条曲线改变方向，$\operatorname{lk}(K, L)$会发生什么变化？如果两条曲线都改变方向呢？
2. 设$\rho$是$\mathbb{R}^3$的反射。证明$\operatorname{lk}(\rho(K), \rho(L)) = - \operatorname{lk}(K, L)$。
3. $\mathbb{R}^3$的一个连续运动是一族从恒等映射开始的同胚。假设这样的运动把$K$变成它的镜像$\rho(K)$，并把$L$变成$\rho(L)$，且保持方向。那么$\operatorname{lk}(K, L)$是多少？
:::

::: exercise exr:oint-surface-sphere {level=2}
设$\Sigma$为一个闭合的连通定向曲面。

1. 证明：映射$f \colon \Sigma \to S^2$同伦于常值映射，当且仅当对于$S^2$的面积形式$\sigma$有$\int_\Sigma f^* \sigma = 0$。
2. 设$\Sigma \subset \mathbb{R}^3$，设$n \colon \Sigma \to S^2$为满足$\mathbb{R}n(x) \oplus T_x\Sigma = \mathbb{R}^3$的单位法向量。设$\pm \mathbf{v}$是$n$的正则值。证明$V(x) = \mathbf{v} - (\mathbf{v} \cdot n(x)) \, n(x)$是$\Sigma$上具有非退化零点的场，且$\deg n = \chi(\Sigma)/2$。
3. 对于哪些 $\Sigma \subset \mathbb{R}^3$，$n$同伦于常值映射？
:::

::: exercise exr:oint-gauss-random {level=2 compute=true}
取在$\mathbb{R}^3$中系数服从正态分布、标准差为$1/f$的随机闭合曲线$x(t) = \sum_{f=1}^3 (\mathbf{a}_f \cos ft + \mathbf{b}_f \sin ft)$。

1. 对于$50$对至少相距$0.15$的曲线，用梯形法则比较高斯积分与曲线上多边形的@alg:oint-linking数目。哪些链接数会出现？每条曲线取$400$个点时，积分的误差有多大？
2. 两条曲线彼此靠近时会出现什么问题？多边形需要满足什么条件，其链接数才等于曲线的链接数？
:::

::: exercise exr:oint-torus-fixed {level=3}
设$A$为一个整数$n \times n$矩阵，满足$\det(1 - A) \neq 0$，且$f_A$是该矩阵作用在$T^n = \mathbb{R}^n/\mathbb{Z}^n$上的映射。由@thm:lef-torus可知，它有$|\det(1 - A)|$个不动点。设$f \colon T^n \to T^n$是连续的，并且同伦于$f_A$。

1. 证明$f$可由$\mathbb{R}^n$上的映射$F(x) = Ax + g(x)$给出，其中$g$连续且具有周期$\mathbb{Z}^n$。
2. 证明对每个$c \in \mathbb{Z}^n$，$F(x) = x + c$都有解。
3. 推出$f$至少有$|\det(1 - A)|$个不动点。
4. 设$f$光滑，且不动点非退化。这些不动点的符号之和是多少？
:::

::: exercise exr:oint-odd-euler {level=3}
设$M$是$m$维闭流形。

1. 比较$V$与$-V$的指数，并在不使用模$2$系数同调的情况下，对奇数$m$证明$\chi(M) = 0$。需要定向吗？
2. 设$M$连通且有向。证明在$M \times M$中$\Delta \cdot \Delta = \chi(M)$，并对奇数$m$给出第二种证明。
3. 设$\phi_t$是闭流形$M$上的连续流，且满足$\chi(M) \neq 0$。证明所有$\phi_t$共有同一个不动点。
:::

::: exercise exr:oint-hopf-map {level=3}
设$S^3 = \{(z, w) \in \mathbb{C}^2 : |z|^2 + |w|^2 = 1\}$，设$p \colon S^3 \to S^2 = \mathbb{C} \cup \{\infty\}$、$p(z, w) = z/w$为霍普夫映射。对于$S^3$中两条不相交的有向曲线，取两条曲线外的一点，把它们在该点的球极投影下的像的链接数作为这两条曲线的链接数；该投影保持定向。可直接使用“点的选取不影响结果”，无需证明。

1. 证明$p^{-1}(0)$与$p^{-1}(\infty)$的链接数为$\pm 1$。证明$p$的任意两个不同纤维在取原像定向后具有相同的链接数$h = \pm 1$。
2. 设$q \colon S^2 \to S^2$为次数为$d$的光滑映射，设$a \neq b$为$q$的正则值。证明$(q \circ p)^{-1}(a)$与$(q \circ p)^{-1}(b)$的链接数为$d^2 h$。
:::

::: exercise exr:oint-cp2-maps {level=3}
1. 设$d \geq 2$和$f([x, y, z]) = [x^d, y^d, z^d]$在$\mathbb{C}P^2$上。求所有不动点，证明它们是非退化的，符号为$+1$，并统计其个数。
2. 设$f \colon \mathbb{C}P^2 \to \mathbb{C}P^2$连续。由 G5，$f$在$H^2$上的作用为整数$d$，在$H^4$上的作用为$d^2$。证明$f$有不动点（参见@prop:lef-even-projective），并且满足$d \neq 0, -1$的光滑$f$若能有不退化不动点，则至少有三个。
3. 证明$\mathbb{C}P^2$不存在到自身的度为$-1$的映射。
:::

::: exercise exr:oint-calugareanu {level=4 source=fuller1971}
一条丝带是$\mathbb{R}^3$中的光滑闭曲线$x(s)$，无自交点，弧长为$s \in \mathbb{R}/\ell\mathbb{Z}$，并带有一个光滑单位向量场$u(s)$，满足$u \perp T = x'$。当$\varepsilon > 0$很小时，曲线$K$和它的第二条边$K_\varepsilon$，即$x + \varepsilon u$，互不相交。设$\operatorname{Lk} = \operatorname{lk}(K, K_\varepsilon)$，且
$$ \operatorname{Tw} = \frac{1}{2\pi} \oint \det(T, u, u') \, ds , \qquad \operatorname{Wr} = \frac{1}{4\pi} \oint \oint \frac{\det \bigl( x(s) - x(t), \, x'(s), \, x'(t) \bigr)}{|x(s) - x(t)|^3} \, ds \, dt . $$
它们是链接数、*扭转数*和*绞拧数*。证明 Călugăreanu 公式
$$ \operatorname{Lk} = \operatorname{Wr} + \operatorname{Tw} . $$ {#eq:oint-calugareanu}

1. 设$A$是满足$s \leq t \leq s + \ell$的数对$(s, t)$的集合，其中$(s, t)$与$(s + \ell, t + \ell)$视为等同。证明$e(s, t) = (x(t) - x(s))/|x(t) - x(s)|$可延拓为光滑映射$A \to S^2$，且$e(s, s) = T(s)$、$e(s, s + \ell) = -T(s)$。推出$4\pi \operatorname{Wr} = \int_A e^*\sigma$是有限的。
2. 对于$c(s, \varphi) = \cos\varphi \, u(s) + \sin\varphi \, T(s)$、$|\varphi| \leq \pi/2$，证明$\int c^* \sigma = 4\pi \operatorname{Tw}$。
3. 设$\lambda_\varepsilon$是@eq:oint-linking在$K$和$K_\varepsilon$上的映射，且$h > 0$很小。研究$\int \lambda_\varepsilon^*\sigma$在区域$|t - s| \geq h$上和带状区域$|t - s| \leq h$上的性质；先令$\varepsilon \to 0$，再令$h \to 0$，并证明@eq:oint-calugareanu。
4. 计算平面曲线的$\operatorname{Wr}$。三个数中，哪些只依赖于曲线$x$？哪些是整数？
:::

## 讨论一下

- 拿一条腰带，把它拧一整圈，然后扣好扣子。现在把扣好的腰带放在桌上，让它平铺成一个环。扭转去哪儿了？用@exr:oint-calugareanu中的术语说明。
- 一张地球上的风向图显示有些地方没有风。一位朋友数出三个无风点，说每个都是一个风暴的中心，周围有一圈圈的风。这可能吗？还必须存在哪种其他类型的无风点？
- 两个人数同一幅图中两条闭曲线的穿过，却对每个穿过的符号得到了不同结果。他们的约定可能有哪些不同？本章哪些结论对两种约定都成立？

*项目。* 写一个程序，读入平面场的图形，即箭头组成的网格。根据小方格边界上箭头的转向，找出指数不为$0$的方格。在@ex:oint-powers上测试它，并给每个箭头加上一个小误差。什么时候粗网格会给出错误的指数，尽管所有方格的总和仍然正确？
