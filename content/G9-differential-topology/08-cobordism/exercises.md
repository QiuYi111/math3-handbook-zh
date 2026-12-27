---
title: 练习
---

::: exercise exr:cobd-three-two {level=1}
画一个连通紧定向曲面，使其成为从三个圆到两个圆的定向配边。它的欧拉示性数是多少？从一个到两个圆的连通定向配边，欧拉示性数可以取哪些值？
:::

::: exercise exr:cobd-zero {level=1}
设$M$为四个带符号$+, +, +, -$的点，设$M'$为两个带符号$+, +$的点。

（a）求$[M]$和$[M']$在$\Omega_0 = \mathbb{Z}$中的值。

（b）从$M$到$M'$且没有闭分支的定向配边$W$是若干区间的并。其中有多少个区间两端都在$M$？有多少个从$M$到$M'$？有多少个两端都在$M'$？

（c）对$M' = M$做同样的处理。现在有两个答案。
:::

::: exercise exr:cobd-sphere-two {level=1}
设$n \geq 1$。找出两个紧致连通定向流形，它们不微分同胚，且边界都是$S^n$。这样的流形有无穷多个吗？
:::

::: exercise exr:cobd-sphere-signature {level=1}
用两种方法证明$\sigma(S^{4k}) = 0$对于$k \geq 1$：从定义出发，以及从@thm:cobd-signature出发。对$S^{2k} \times S^{2k}$也做同样的事。
:::

::: exercise exr:cobd-one {level=2}
（a）由紧致一维流形的分类推出$\mathfrak{N}_1 = 0$和$\Omega_1 = 0$。

（b）在微分同胚意义下求出所有从$S^1$到$S^1$的连通配边。利用闭曲面的分类。其中哪些是可定向的？哪一个的欧拉示性数最大？
:::

::: exercise exr:cobd-handlebody {level=2}
设$V_g$是球$D^3$加上$g$个指数为$1$的可定向柄得到的流形。证明$\partial V_g$连通且可定向，并满足$\chi = 2 - 2g$。由此推出每个连通闭定向曲面都是这样一个流形的边界。
:::

::: exercise exr:cobd-rp-odd {level=2}
（a）设$M$是闭流形，$\tau$是没有不动点的微分同胚，且$\tau \circ \tau = \mathrm{id}$。证明$M$是一个边界。

（b）在$\mathbb{R}P^{2k-1}$上找出这样的$\tau$。*提示：* 空间$\mathbb{R}^{2k}$是$\mathbb{C}^k$。
:::

::: exercise exr:cobd-double {level=2}
不用@eq:hndl-euler-boundary证明@prop:cobd-euler的第一个论断。设$M = \partial W$，设$\dim M$为偶数，并使用$W$的加倍（@def:tubn-double）。
:::

::: exercise exr:cobd-sum-signature {level=2}
（a）证明对$4k$维连通闭定向流形，当$k \geq 1$时有$\sigma(M \mathbin{\#} N) = \sigma(M) + \sigma(N)$。

（b）设$b \geq 0$和$s$是整数。证明：存在一个连通闭定向4维流形，使$\dim H^2(M; \mathbb{R}) = b$且$\sigma(M) = s$，当且仅当$|s| \leq b$且$s \equiv b$模$2$。
:::

::: exercise exr:cobd-cp-signature {level=2}
写出$\mathbb{C}P^2 \times \mathbb{C}P^2$和$\mathbb{C}P^4$在$H^4$上的形式的矩阵，并由这两个矩阵求出它们的符号差。再与@thm:cobd-signature的第3部分比较。符号差允许关于$\mathbb{C}P^2 \times \mathbb{C}P^2 \sqcup (-\mathbb{C}P^4)$作出什么结论，又不允许作出什么结论？
:::

::: exercise exr:cobd-cube {level=2}
设$f \colon S^2 \to S^2$是映射$z \mapsto z^3$，其中$f(\infty) = \infty$。

（a）对$\mathbb{C} = T_1S^2$的基$b = (1, i)$求出带框架集$f^{-1}(1)$。把它画出来。

（b）现在让值$w = e^{is}$沿圆周绕一圈，$0 \leq s \leq 2\pi$，在每个$w$处取基$(1, i)$。这给出一个从$f^{-1}(1)$到$f^{-1}(1)$的带框架配边。描述它的各分支。框架沿各分支如何移动？
:::

::: exercise exr:cobd-sphere-bundle {level=3}
设$E \to B$是闭流形上的秩为$r \geq 1$的光滑向量丛，纤维上有光滑的长度。设$S(E)$是长度为$1$的向量构成的流形。

（a）证明$S(E)$是一个边界。

（b）推出每个闭流形的单位切丛都是一个边界。对$S^2$，你得到的是哪个3维流形？

（c）设$M \to B$是闭流形的二重覆盖。找一个线丛$E$，使$M \cong S(E)$。把（a）中的流形与@exr:cobd-rp-odd中的流形作比较。
:::

::: exercise exr:cobd-points {level=3 source=milnor1965}
设$M$是$n \geq 2$维连通闭流形。考虑余维为$n$的带框架子流形，也就是有限点集，每一点处带有切空间的一组基。

（a）设$x$和$y$是点，$c$是从$x$到$y$的路径。说明$x$处的基如何沿$c$移动到$y$处的基，并说明这在两个带框架点之间给出一个带框架配边。在带框架配边意义下，结果只取决于基的定向。

（b）证明：在某个坐标卡中，如果两个点的基在该卡中有相反的定向，那么这两个点是配边的。

（c）设$M$有定向。推出带框架配边类由符号之和给出，是$\mathbb{Z}$。所以$\pi_n(S^n) = \mathbb{Z}$，可由度数得到。

（d）设$M$不可定向。证明恰有两个类。
:::

::: exercise exr:cobd-mapping-torus {level=3}
（a）设$M$为一个闭的定向流形。证明$M \times S^1$是某个紧致流形的定向边界。

（b）设$F$是$4k - 1$维闭定向流形，$\varphi \colon F \to F$是保持定向的微分同胚。*映射环面*$T_\varphi$是$[0, 1] \times F$，其中$(1, x)$与$(0, \varphi(x))$粘合。证明$\sigma(T_\varphi) = 0$。*提示：* 设$L$为边界映射$\Delta \colon H^{2k-1}(F; \mathbb{R}) \to H^{2k}(T_\varphi; \mathbb{R})$的像，并使用@lem:cobd-half。
:::

::: exercise exr:cobd-rp4 {level=3}
对$n$维闭流形$M$，设$w_1(M) \in H^1(M; \mathbb{Z}/2)$是这样一个类：当且仅当环路翻转定向时，该类在环路上的取值为$1$。

（a）证明：如果$M$是一个边界，则数$\langle w_1(M)^n, [M] \rangle \in \mathbb{Z}/2$为$0$。所以它是配边不变量。

（b）你可以使用$w_1(M \times N) = w_1(M) \times 1 + 1 \times w_1(N)$。计算$\mathbb{R}P^4$和$\mathbb{R}P^2 \times \mathbb{R}P^2$的值。由此推出$\mathfrak{N}_4$至少含有四个元素。
:::

::: exercise exr:cobd-arf {level=4 source=pontryagin1959}
本题说明$\pi_{n+2}(S^n) \cong \mathbb{Z}/2$在$n \geq 4$时成立。设$(S, v)$是$S^{n+2}$中的带标架闭曲面。设$C$是$S$中有限个互不相交的嵌入圆的并。设$\nu_C$是$C$在$S$中的法向量场。则$(v, \nu_C)$是$C$在$S^{n+2}$中的一个标架。设$q(C) \in \mathbb{Z}/2$是它在$\delta$中的数为@eq:cobd-delta的值。

（a）证明：若$C$是$S$的紧区域$F$的边界，则$q(C) = 0$。

（b）设$C$和$C'$在$S$中横截相交。对每个交叉点做光滑化，使圆的走向配合一致。证明所得$C''$满足$q(C'') = q(C) + q(C') + \#(C \cap C')$。由此推出$q$是$H_1(S; \mathbb{Z}/2)$上的函数，且满足$q(x + y) = q(x) + q(y) + x \cdot y$。

（c）设$S$连通，设$C \subset S$是一条不割开$S$的圆，且$q(C) = 0$。证明$S$与沿$C$做手术所得的曲面标架协边。所得曲面的亏格减小$1$。

（d）证明每个带标架的曲面都标架协边于$\emptyset$，或协边于一个对三个非零类都满足$q = 1$的环面。因此至多有两个元素。

（e）设$e_1, f_1, \dots, e_g, f_g$是$H_1(S; \mathbb{Z}/2)$的一组基，满足$e_i \cdot f_i = 1$，其余乘积均为$0$。*Arf 不变量* 是$\sum_i q(e_i) q(f_i)$[@arf1941]。你可以使用它与基的选取无关这一性质。证明它在标架协边下不变。*提示*：把协边切成若干层。

（f）取两条圆，其标架比圆盘的标架$u_0$多转一圈。证明它们的乘积是一个标架环面，其 Arf 不变量为$1$。
:::

::: exercise exr:cobd-even {level=2 compute=true}
从若干个$E_8$、$-E_8$和$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$的正交直和出发，其中至少有一个最后那种形式。经过 100 次随机的基变换（即基滑动：把基向量$i$换成它与基向量$j$的和或差）来改变基。所得形式具有整数元素、偶对角元素，行列式为$\pm 1$。

（a）用具有@alg:cobd-signature的矩阵，计算 1000 个这样的形式的符号差。会出现哪些模$8$的余数？

（b）对$(1)$和$(-1)$的和也做同样的处理。有什么不同？
:::

::: exercise exr:cobd-lean {level=2 lean=true}
这是 Lean 中的@lem:cobd-half。该形式在$P$上为正，在$N$上为负，且$V$是它们的直和。子空间$L$是迷向的，维数是它的一半。证明$P$和$N$维数相同。形式的对称性用在了哪里？

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.BilinearForm.Basic
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

theorem half_isotropic {V : Type*} [AddCommGroup V] [Module ℝ V]
    [FiniteDimensional ℝ V] (B : LinearMap.BilinForm ℝ V)
    (L P N : Submodule ℝ V) (hL : ∀ x ∈ L, ∀ y ∈ L, B x y = 0)
    (hdim : 2 * finrank ℝ L = finrank ℝ V)
    (hP : ∀ x ∈ P, x ≠ 0 → 0 < B x x) (hN : ∀ x ∈ N, x ≠ 0 → B x x < 0)
    (h : IsCompl P N) : finrank ℝ P = finrank ℝ N := by
  sorry
```
:::

## 讨论

- 两个人对闭曲面进行分类，一个用微分同胚，另一个用协边。各自能得到什么？哪一份列表更便于使用？
- 这里把空集视为每个维度的流形。本章中哪些陈述若没有空集会更难表述？
- 签名对一个流形定义，无需任何$W$。为何它能知晓所有带边界紧致流形$W$的边界$M$的信息？

*项目*。取一条可以扭成平凡圆圈的长纸条或腰带，把一条边标记为推离的曲线$U^+$。在闭合之前，分别把纸条扭$0$、$1$、$2$和$4$个半转。对于哪几个半转数，这条边能确定一个标架？从图中计算两条边的环绕数，并与@thm:cobd-hopf-classes的第 1 部分比较。然后测试腰带：固定一端，扭两个整圈，再移动另一端使其绕行但不转动，来解开这两个圈。扭一个整圈时也能解开吗？这说明了本章的哪个结论？
