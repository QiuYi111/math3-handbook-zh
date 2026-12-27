---
title: 练习
---

::: exercise exr:cup-torus-table {level=1}
取torus的@prop:cup-torus的德尔塔复形。

1. 计算九个上链 $x^* \smile y^*$ 对于 $x, y \in \{ a, b, c \}$。
2. 由双线性性质，从这些项中恢复@eq:cup-torus的乘积。
3. 证明 $c^* \smile c^*$ 等于 $0$，尽管 $c^*$ 不是上循环。
:::

::: exercise exr:cup-s2xs2 {level=1}
让$u$生成$H^2(S^2)$，并让$x = u \times 1$和$y = 1 \times u$出现在$H^*(S^2 \times S^2)$中。

1. 使用@thm:cup-kunneth求出每个群的一个基，並證明$x^2 = y^2 = 0$和$x y = y x = u \times u$。
2. 证明 $(x + y)^2 = 2 \, u \times u$。
3. 证明$S^2 \times S^2$与$S^2 \vee S^2 \vee S^4$具有相同的同伦群，但不互为同伦等价。
:::

::: exercise exr:cup-odd-square {level=1}
设$p$和$q$为奇数，设$a \in H^p(X)$和$b \in H^q(X)$。

1. 证明 $(a + b)^2 = a^2 + b^2$ 和 $(a b)^2 = - a^2 b^2$。
2. 利用第 10.2 节的$2 a^2 = 0$，证明对每个$k \ge 2$都有$2 a^k = 0$。
3. 证明对每个$\alpha \in H^1(T^n)$都有$\alpha \smile \alpha = 0$。可用$H^2(T^n)$是自由的这一点，或用@prop:cup-tn。
:::

::: exercise exr:cup-h0 {level=1}
设$X$是路径连通的。

1. 证明 $H^0(X; R) \cong R$由常数上链类 $1$张成。
2. 证明 $r \smile a = r a$ 对于 $r \in R = H^0(X; R)$ 和每一类 $a$ 成立。
3. 设$X$有两个道路分支$X_1$和$X_2$，并设$e_i \in H^0(X)$在$X_i$上为$1$，在另一个分支上为$0$。证明$e_1 + e_2 = 1$、$e_i^2 = e_i$和$e_1 e_2 = 0$。
:::

::: exercise exr:cup-klein {level=2}
使用 @ex:cup-klein。

1. 求所有满足$x \in H^1(K; \mathbb{Z}/2)$的$x \smile x \ne 0$。
2. 证明$H^*(K; \mathbb{Z}/2)$和$H^*(T^2; \mathbb{Z}/2)$作为环不相等，尽管它们有相同的群结构。
3. 证明 $x \mapsto x \smile x$ 是一个同态 $H^1(K; \mathbb{Z}/2) \to H^2(K; \mathbb{Z}/2)$，并求其核。
:::

::: exercise exr:cup-genus {level=2}
使用 @prop:cup-surfaces。

1. 对$H^1(M_g)$中的每一个$x \ne 0$，存在$y \in H^1(M_g)$使得$x \smile y \ne 0$成立。
2. 设 $g \ge 1$。证明 $M_g$ 不同伦等价于两个胞复流形的楔积 $X \vee Y$，其中包含 $\tilde{H}^*(X) \ne 0$ 和 $\tilde{H}^*(Y) \ne 0$。
3. 从$H^1(M_g)$到$\operatorname{Hom}(H^1(M_g), H^2(M_g))$求$x \mapsto (y \mapsto x \smile y)$的秩。
:::

::: exercise exr:cup-cpn-maps {level=2}
1. 证明$\mathbb{C}P^3$和$S^2 \times S^4$具有相同的群结构但不同的环结构。
2. 每个映射$S^4 \to \mathbb{C}P^2$在$H^4$上诱导出$0$。
3. 设$q \colon \mathbb{C}P^2 \to \mathbb{C}P^2 / \mathbb{C}P^1 \cong S^4$为商映射。证明不存在映射$s \colon S^4 \to \mathbb{C}P^2$满足$q s \simeq 1$。
:::

::: exercise exr:cup-s1xs2 {level=2}
1. 使用@thm:cup-kunneth求出环$H^*(S^1 \times S^2)$。
2. 证明$S^1 \times S^2$与$S^1 \vee S^2 \vee S^3$具有相同的群结构。
3. 它们的环不同，而它们的基本群无法区分它们。
:::

::: exercise exr:cup-torus-degree {level=2}
设$f \colon T^2 \to T^2$为一个映射，设$f^* \alpha = k \alpha + l \beta$和$f^* \beta = m \alpha + n \beta$在@prop:cup-torus的基底下成立。

1. 证明 $f^* \gamma = (k n - l m) \gamma$。
2. 推导出：在$H^1$上为恒等映射的torus上的映射，在$H^2$上也是恒等映射。
3. 找出一个具有$f^* \gamma = 5 \gamma$的映射。
:::

::: exercise exr:cup-compute {level=2 compute=true}
使用函数`FromFacets`、`Cup`、`Coboundary`和`Table`的`examples/G5/cup/cup.go`。

1. 检查在具有$7$个顶点的torus上的随机余链关于@eq:cup-leibniz和结合律的性质。
2. 计算torus的矩阵@alg:cup-table，以及$M_2$模$2$和$3$的情形，还有$\mathbb{R}P^2$具有$6$个顶点且模$2$的克莱因瓶情形。与第10.3节比较，并解释为何`Table`在后两种模$3$的情形下失效。
3. 使用`Polygon`计算曲面$N_3$上单词$a a b b c c$的矩阵对模$2$的运算。借助商映射$N_3 \to \mathbb{R}P^2 \vee \mathbb{R}P^2 \vee \mathbb{R}P^2$解释结果，如同证明@prop:cup-surfaces中所示。
:::

::: exercise exr:cup-lean-square {level=2 lean=true}
在$\mathbb{Z}$上的外代数中，次数为$1$的类的平方是$0$。用`ExteriorAlgebra.ι_sq_zero`证明这一点，然后证明两个次数为$1$的类互反，如@prop:cup-tn所示。

```lean
import Mathlib.LinearAlgebra.ExteriorAlgebra.Basic

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ x = 0 := by
  sorry

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x y : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ y =
      -(ExteriorAlgebra.ι ℤ y * ExteriorAlgebra.ι ℤ x) := by
  sorry
```
:::

::: exercise exr:cup-commutative-proof {level=3}
本题完成@thm:cup-commutative。

1. 验证 $\varepsilon_n = (-1)^n \varepsilon_{n-1}$，并完成证明的第1步。
2. 检查$(p+q)(p+q+1)/2 = p(p+1)/2 + q(q+1)/2 + p q$，以及步骤3中使用的反向单纯形的各个面。
3. 证明步骤2中的映射$D$将$C_\bullet(A)$映射到$C_\bullet(A)$，并由此推导出关于$H^*(X, A; R)$的定理。
:::

::: exercise exr:cup-rpn-proof {level=3}
本题通过证明第一部分来完成@thm:cup-projective。

1. 证明限制 $H^k(\mathbb{R}P^n; \mathbb{Z}/2) \to H^k(\mathbb{R}P^{n-1}; \mathbb{Z}/2)$ 在 $k \le n - 1$ 上是同构。
2. 对于$1 \le i \le n - 1$，定义$P \cong \mathbb{R}P^i$、$Q \cong \mathbb{R}P^{n-i}$、$A$、$B$和$U \cong \mathbb{R}^n$如第10.5节所述，并绘制图@eq:cup-projective-diagram。
3. 利用@lem:cup-local与$\mathbb{Z}/2$系数，证明竖直映射是同构，并完成证明。
:::

::: exercise exr:cup-borsuk-ulam-proof {level=3}
本题完成@thm:cup-borsuk-ulam的其他形式。

1. 证明第2部分蕴含第1部分，因此两部分等价。
2. 若$S^n$是闭集$F_1, \ldots, F_{n+1}$的并集，则某个$F_i$包含一对$x$、$-x$。使用$f(x) = (d(x, F_1), \ldots, d(x, F_n))$。
3. 每个奇函数$g \colon S^n \to \mathbb{R}^n$都有一个零点。
:::

::: exercise exr:cup-ham-sandwich {level=3}
本题完成@cor:cup-ham-sandwich。

1. 证明 $|f_i(u) - f_i(v)| \le \operatorname{vol}(A_i \cap (S_u \triangle S_v))$，其中 $\triangle$ 是对称差。
2. 设$A_i$位于半径为$r$的球内。证明$\operatorname{vol}(A_i \cap (S_u \triangle S_v)) \to 0$在$v \to u$下对$u' \ne 0$和$u = (\pm 1, 0)$均成立，并推得$f$连续。
3. 两个平面上的有限点集已知。证明存在一条直线，能将每个点集分成两部分，其中位于直线上的点可计入任一侧。
:::

::: exercise exr:cup-tn-cover {level=3}
一个开集$U \subseteq X$在$X$中是可缩的，当且仅当包含映射$U \to X$同伦于一个常值映射。

1. 证明$\alpha_1 \alpha_2 \cdots \alpha_n \ne 0$在$H^n(T^n)$中，且$H^*(T^n)$中每个度为正的$n + 1$类乘积是$0$。
2. 设$U \subseteq X$在$X$中是开且可缩的，且设$a \in H^k(X; R)$满足$k \ge 1$。证明$a$是$H^k(X, U; R)$类的像。
3. 设 $X = U_1 \cup \cdots \cup U_m$，其中每个 $U_i$在 $X$中是开且收缩的。证明每个正度的 $m$类的乘积是 $0$。推得 $T^n$不是若干个 $n$类的并集。
:::

::: exercise exr:cup-whitney1938b {level=4 source=whitney1938b}
兰兰定义了在顶点有序的simplicial复流形上，由前脸和后脸构成的余链的乘积。

1. 给出四面体边界顶点的两个排列顺序，以及两个$1$-余链，它们在两个顺序下乘积不同。
2. 用@thm:cup-properties的第3部分证明两个乘积在上同调中一致。
3. 兰兰也定义了余链与链的乘积。定义$\varphi \frown \sigma = \varphi(\sigma | [v_0, \ldots, v_p]) \, \sigma | [v_p, \ldots, v_n]$，并证明$\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$。
:::

::: exercise exr:cup-hopf1931 {level=4 source=hopf1931}
兰兰用两个点的原像的链接数定义了他的不变量。

1. 证明$h^{-1}([1 : 0])$和$h^{-1}([0 : 1])$分别是$C_1 = \{ (\lambda, 0) \}$和$C_2 = \{ (0, \lambda) \}$在$S^3$中的圆。
2. 从$(0, -1) \in \mathbb{C}^2$出发的立体投影将$C_2$去掉该点的部分映射到一条直线，将$C_1$映射到一个圆。证明这条直线与该圆所围成的圆盘在一点相交。
3. 证明$S^3 \setminus C_1$同伦收缩为$C_2$，并推得$C_2$无法在$C_1$的补集中被收缩为一点。
:::
