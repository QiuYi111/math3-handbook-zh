---
title: 答案与解法
---

## 自我检测

::: answer chk:cup-examples
1. 对于$T^2$和$W$，这个链复形是$\mathbb{Z} \xleftarrow{0} \mathbb{Z}^2 \xleftarrow{0} \mathbb{Z}$。
2. 由@prop:cell-surfaces知，$M_2$具有$H_0 \cong \mathbb{Z}$、$H_1 \cong \mathbb{Z}^4$和$H_2 \cong \mathbb{Z}$。由@eq:exc-wedge，四个圆与一个球的楔和具有相同的群。
3. $0$-单纯形是一个点$x$，它的前、后$0$-面都是$x$。所以乘积是$\varphi(x) \psi(x)$。
:::

::: answer chk:cup-product
1. $(\varphi \smile \psi)(\sigma) = \varphi(\sigma | [v_0, v_1]) \, \psi(\sigma | [v_1, v_2])$与$(\psi \smile \varphi)(\sigma) = \psi(\sigma | [v_0, v_1]) \, \varphi(\sigma | [v_1, v_2])$。设$\sigma$为$\mathbb{R}^2$中的仿射单纯形$[0, e_1, e_1 + e_2]$。设$\varphi$在边$\sigma | [v_0, v_1]$上取$1$，在其他所有$1$-单纯形上取$0$；$\psi$只在$\sigma | [v_1, v_2]$上取$1$。于是两个值分别为$1$和$0$。
2. 设$\sigma$从$x_0$到$x_1$。则$\delta(\varphi \psi)(\sigma) = \varphi(x_1) \psi(x_1) - \varphi(x_0) \psi(x_0)$。而@eq:cup-leibniz的右边是$(\varphi(x_1) - \varphi(x_0)) \psi(x_1) + \varphi(x_0) (\psi(x_1) - \psi(x_0))$，两者相同。
3. $\varepsilon_0, \ldots, \varepsilon_4 = 1, -1, -1, 1, 1$. 对于 $p = q = 1$：$\varepsilon_2 = -1 = (-1)^1 \varepsilon_1 \varepsilon_1$。
:::

::: answer chk:cup-computations
1. $(\alpha + \beta)(\alpha - \beta) = \alpha^2 - \alpha \beta + \beta \alpha - \beta^2 = - 2 \gamma$，且$(\alpha + \beta)^2 = \alpha \beta + \beta \alpha = 0$。
2. 在$\sigma$上，两个因子的取值是$c$和$b$；在$\tau$上，它们取$b$和$a$。由于$\varphi(b) = 0$，两个值都是$0$。
3. $H^*(S^1 \vee S^2)$以$1$、$x$、$y$为基，次数分别为$0$、$1$、$2$。由@prop:cup-wedge、$x y = 0$和$x^2 = r^*(u^2) = 0$，因$H^2(S^1) = 0$。所以$x$与$y$的所有乘积均为$0$。
:::

::: answer chk:cup-kunneth
1. 以$1$、$x = u \times 1$、$y = 1 \times v$、$x y = u \times v$为基，次数分别为$0$、$2$、$4$、$6$，其中$x^2 = 0$，$y^2 = 0$。球面$S^6$在$2$次和$4$次没有类。
2. 前两个因式得到 $\alpha_1 \alpha_2 + \alpha_1 \alpha_3 + \alpha_2 \alpha_3$。乘以 $\alpha_1 + \alpha_3$ 得到 $\alpha_1 \alpha_2 \alpha_3 + \alpha_2 \alpha_3 \alpha_1 = 2 \alpha_1 \alpha_2 \alpha_3$。
3. 定理在域$\mathbb{Z}/2$上适用。上同调环是$\mathbb{Z}/2[a, b] / (a^3, b^3)$，在$0$次到$4$次各次上的维数依次为$1, 2, 3, 2, 1$。
:::

::: answer chk:cup-projective
1. 对$0 \le k \le 5$，$\alpha^k \ne 0$。对$k = 0, 2, 4, 6$，$H^k(\mathbb{C}P^3) \ne 0$。
2. $P = \{ z_2 = 0 \}$，$Q = \{ z_0 = 0 \}$，$\Pi = \{ z_1 = 0 \}$和$x = [0 : 1 : 0]$。
3. 由$H^2(\mathbb{C}P^2) = \mathbb{Z} \alpha$，$f^* \alpha = d \alpha$，所以$f^*(\alpha^2) = (f^* \alpha)^2 = d^2 \alpha^2$。
:::

::: answer chk:cup-borsuk-ulam
1. $x^2 + y = x^2 - y$给出$y = 0$，所以这些点是$(\pm 1, 0)$。
2. 把$S^{n-1}$作为$S^n$的赤道包含进去。定理只排除到低维球面的奇映射。
3. 是，取包含映射。取三个测量值（如温度、压力和湿度）时，定理不能保证有某一对测量值相同的点。
:::

::: answer chk:cup-hopf
1. 对于$n = 1$，维度$n$和$2 n$的单元是邻接的。则$C_f = S^1 \cup_d e^2$在$H^2 \cong \mathbb{Z}/|d|$处有$d \ne 0$，无生成元$b$，在$d = 2$处为$\mathbb{R}P^2$。
2. $h(\lambda, 0) = [\lambda : 0] = [1 : 0]$，且$h(z_1, z_2) = [1 : 0]$迫使$z_2 = 0$和$|z_1| = 1$。经过$(0, 1)$的纤维是$\{ (0, \lambda) : |\lambda| = 1 \}$。
3. 这里$n = 3$是奇数，因此适用第一部分。
:::

## 练习题

::: solution exr:cup-torus-table
1. $(x^* \smile y^*)(\sigma) = x^*(a) y^*(b)$和$(x^* \smile y^*)(\tau) = x^*(b) y^*(a)$。所以$a^* \smile b^* = \sigma^*$，$b^* \smile a^* = \tau^*$，其余七个乘积都是$0$。
2. $(a^* + c^*) \smile (b^* + c^*) = a^* \smile b^* = \sigma^*$，同样地，$(b^* + c^*) \smile (a^* + c^*) = \tau^*$，而两个平方都是$0$。
3. 三角形的任一边都不等于$c$，所以既不是前面也不是后面。因此与$c^*$的乘积都是$0$，尽管$\delta c^* = - \sigma^* - \tau^*$。
:::

::: solution exr:cup-s2xs2
1. 以$1$、$x$、$y$、$u \times u$为基，次数分别为$0$、$2$、$2$、$4$。由@prop:cup-cross-ring，$x^2 = u^2 \times 1 = 0$，$y^2 = 0$，$x y = u \times u$；又因次数为偶数，$y x = x y$。
2. $(x + y)^2 = x^2 + x y + y x + y^2 = 2 \, u \times u$.
3. 两者的$\mathbb{Z}$、$\mathbb{Z}^2$、$\mathbb{Z}$分别在$0$、$2$、$4$次。在楔和中，任意两个$2$次类的乘积为$0$，由@prop:cup-wedge及$H^4(S^2) = 0$可得。在$S^2 \times S^2$中，$x y \ne 0$。
:::

::: solution exr:cup-odd-square
1. 由@thm:cup-commutative得$b a = (-1)^{p q} a b = - a b$。所以$(a + b)^2 = a^2 + a b + b a + b^2 = a^2 + b^2$，且$(a b)^2 = a (b a) b = - a^2 b^2$。
2. $2 a^k = (2 a^2) a^{k-2} = 0$.
3. $2 \alpha^2 = 0$，而$H^2(T^n) \cong \mathbb{Z}^{\binom{n}{2}}$是自由的，所以$\alpha^2 = 0$。直接计算得$(\sum c_i \alpha_i)^2 = \sum_{i < j} c_i c_j (\alpha_i \alpha_j + \alpha_j \alpha_i) = 0$。
:::

::: solution exr:cup-h0
1. 一个$0$-上循环$\varphi$在每条从$x_0$到$x_1$的路径上满足$\varphi(x_1) = \varphi(x_0)$，因此它是常数。在度数$0$处没有上边界。
2. 类$r$就是常值上链$r$，且$(r \smile \varphi)(\sigma) = r \varphi(\sigma)$。
3. 上循环就是每个连通分支上取常值的函数。这些恒等式逐点成立。
:::

::: solution exr:cup-klein
1. 对于$x = s \alpha + t \beta$、$x^2 = s t (\alpha \beta + \beta \alpha) + t^2 \beta^2 = t [\sigma^*]$，由于$[\sigma^*] = [\tau^*]$和$2 = 0$。所以$x^2 \ne 0$恰好当$x = \beta$和$x = \alpha + \beta$时成立。
2. 在环面$x^2 = 0$上，对每个$x \in H^1(T^2; \mathbb{Z}/2)$都成立（@ex:cup-klein）。环同构会保持平方。
3. $(x + y)^2 = x^2 + y^2 + x y + y x$，以及$x y + y x = 0$由@thm:cup-commutative。核是$\{ 0, \alpha \}$。
:::

::: solution exr:cup-genus
1. 记$x = \sum (s_i \alpha_i + t_i \beta_i)$。若$s_i \ne 0$，取$y = \beta_i$，此时$x y = s_i \gamma$。若$t_i \ne 0$，取$y = \alpha_i$，此时$x y = - t_i \gamma$。
2. 假设$M_g \simeq X \vee Y$。由@prop:cup-wedge可知，$H^*(M_g)$在正度数上就是$H^*(X) \oplus H^*(Y)$，且交叉乘积都为零。由于$H^2 \cong \mathbb{Z}$，$H^2(X)$和$H^2(Y)$中必有一个是$0$，不妨设$H^2(Y) = 0$。于是$\tilde{H}^*(Y) = H^1(Y)$，其中的类$x \ne 0$满足：$x \smile y \in H^2(Y) = 0$对来自$Y$的$y$成立，$x \smile y = 0$对来自$X$的$y$成立。这与第1部分矛盾。
3. 该映射的矩阵是@prop:cup-surfaces的矩阵，其行列式为$1$。因此秩为$2 g$。
:::

::: solution exr:cup-cpn-maps
1. 两者的$\mathbb{Z}$都在度数$0, 2, 4, 6$上。在$S^2 \times S^4$中，度数为$2$的类$x = u \times 1$满足$x^2 = 0$；但在$\mathbb{C}P^3$中，$\alpha^2 \ne 0$。
2. $f^* \alpha \in H^2(S^4) = 0$，所以$f^*(\alpha^2) = (f^* \alpha)^2 = 0$，因此$\alpha^2$生成$H^4$。
3. 对$(\mathbb{C}P^2, \mathbb{C}P^1)$是良对的，且$H^3(\mathbb{C}P^1) = H^4(\mathbb{C}P^1) = 0$，所以$q^*$在$H^4$上是同构，如第10.5节所述。若$q s \simeq 1$，则$s^* q^* = 1$在$H^4(S^4) \cong \mathbb{Z}$上成立。但由第2部分，$s^* = 0$在$H^4$上成立。
:::

::: solution exr:cup-s1xs2
1. 基是$1$、$x = u \times 1$、$y = 1 \times v$和$x y = u \times v$，次数依次为$0, 1, 2, 3$，且$x^2 = y^2 = 0$。
2. 由@thm:cup-kunneth和@eq:exc-wedge，两者从$0$到$3$的每个次数上都有$\mathbb{Z}$。
3. 在楔和中，次数为$1$和$2$的类的乘积是$0$，依据是@prop:cup-wedge。由@prop:fgrp-product、@prop:svk-wedge和@prop:fgrp-sphere，两个基本群都是$\mathbb{Z}$。
:::

::: solution exr:cup-torus-degree
1. $f^* \gamma = f^* \alpha \smile f^* \beta = k n \, \alpha \beta + l m \, \beta \alpha = (k n - l m) \gamma$，用到了$\alpha^2 = \beta^2 = 0$。
2. 于是$k = n = 1$，$l = m = 0$。
3. 映射$(z, w) \mapsto (z^5, w)$满足$f^* \alpha = 5 \alpha$和$f^* \beta = \beta$。
:::

::: solution exr:cup-compute
1. `TestLeibniz`和`TestAssociativeUnit`在`cup_test.go`中，对所用各复形的随机余链检验了这两条恒等式，取$m = 0$、$2$和$5$。
2. 对环面，测试得到秩为$2$的反对称矩阵；对$M_2$，得到块矩阵@prop:cup-surfaces，模$2$和$3$。模$2$时，得到$\mathbb{R}P^2$的矩阵$(1)$，以及克莱因瓶的一个秩为$2$、对角元非零的矩阵。基与第10.3节不同，所以这些矩阵与正文中的合同。模$3$时，由@thm:coh-uct，两个空间的$H^2 = 0$；因为$H_2 = 0$和$\operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}/3) = 0$，所以`Table`找不到$H^2$的生成元并返回错误。
3. 该矩阵的秩为$3$。把六边形的两条对角线压成一点的商映射，把$N_3$映成三个$\mathbb{R}P^2$的楔和。至于$M_g$，对偶基$x_1, x_2, x_3$满足$x_i^2$等于生成元，且当$i \ne j$时$x_i x_j = 0$，所以矩阵是单位矩阵。
:::

::: solution exr:cup-lean-square
第一个命题是`ExteriorAlgebra.ι_sq_zero`。对第二个命题，展开$(x + y)^2 = 0$并去掉平方项，剩下$x y + y x = 0$。

```lean
import Mathlib.LinearAlgebra.ExteriorAlgebra.Basic

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ x = 0 := by
  exact ExteriorAlgebra.ι_sq_zero x

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x y : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ y =
      -(ExteriorAlgebra.ι ℤ y * ExteriorAlgebra.ι ℤ x) := by
  have h := ExteriorAlgebra.ι_sq_zero (R := ℤ) (x + y)
  simp only [map_add, add_mul, mul_add, ExteriorAlgebra.ι_sq_zero, zero_add, add_zero] at h
  exact eq_neg_of_add_eq_zero_right h
```
:::

::: solution exr:cup-commutative-proof
1. $n(n+1)/2 - (n-1)n/2 = n$。取$j = n - i$，则$\partial \kappa \sigma$的$i$项带符号$\varepsilon_n (-1)^i$，$\kappa \partial \sigma$的$j$项带符号$\varepsilon_{n-1} (-1)^{n-i}$。两者相等，因为$(-1)^i = (-1)^{n} (-1)^{n-i}$且$\varepsilon_n = (-1)^n \varepsilon_{n-1}$。
2. 展开得$(p+q)(p+q+1) = p(p+1) + q(q+1) + 2 p q$。反向单形的顶点是$v_{p+q}, \ldots, v_0$。它的前$q + 1$个顶点是$v_{p+q}, \ldots, v_p$，后$p + 1$个顶点是$v_p, \ldots, v_0$。
3. $D \sigma = \sigma_\sharp b$是$\sigma$像上的一个链，因此当$\sigma$成立时，它位于$A$中。然后$\kappa$、$D$以及恒等映射作用于$C_\bullet(X) / C_\bullet(A)$，相对余链就是这个商的对偶。步骤3和4完全相同。
:::

::: solution exr:cup-rpn-proof
1. 由@prop:cw-projective得$\mathbb{R}P^n / \mathbb{R}P^{n-1} \cong S^n$，所以当$k < n$时$H^k(\mathbb{R}P^n, \mathbb{R}P^{n-1}; \mathbb{Z}/2) = 0$。对$k < n - 1$，这对空间的序列给出结论。对$k = n - 1$，它给出群$\mathbb{Z}/2$之间的单射（由@prop:coh-rpn），因而也是双射。至于$\mathbb{C}P^n$，只需证明次数为$i$和$n - i$的生成元的乘积是次数$n$的生成元。
2. 用实坐标时，$P = \{ x_{i+1} = \cdots = x_n = 0 \}$和$Q = \{ x_0 = \cdots = x_{i-1} = 0 \}$交于$x = [e_i]$。令$A = X \setminus Q$，$B = X \setminus P$，$U = \{ x_i \ne 0 \} \cong \mathbb{R}^i \times \mathbb{R}^{n-i}$。图是@eq:cup-projective-diagram，次数为$i$、$n - i$、$n$，系数为$\mathbb{Z}/2$。
3. 缩放诱导的退化关系保持不变，具有$A \simeq \mathbb{R}P^{i-1}$、$B \simeq \mathbb{R}P^{n-i-1}$和$X \setminus x \simeq \mathbb{R}P^{n-1}$，其$\mathbb{Z}/2$上同调在高于其维数时消失。因此，通过相同的论证，竖直映射是同构。@lem:cup-local的证明在$\mathbb{Z}/2$系数下成立，因为@thm:cup-kunneth在域$\mathbb{Z}/2$上成立。所以$\alpha^i \alpha^{n-i}$生成$H^n$。
:::

::: solution exr:cup-borsuk-ulam-proof
1. 奇映射$g \colon S^n \to S^{n-1} \subseteq \mathbb{R}^n$会有满足$g(x) = g(-x) = -g(x)$的点，于是$g(x) = 0$，该点不在球面上。
2. 第2部分给出满足$f(x) = f(-x)$的$x$。若对某个$i \le n$有$d(x, F_i) = 0$，则$x$和$-x$都属于闭集$F_i$。否则两者都不在$F_1, \ldots, F_n$中，于是都属于$F_{n+1}$。
3. 第2部分给出$g(x) = g(-x) = -g(x)$，所以$g(x) = 0$。
:::

::: solution exr:cup-ham-sandwich
1. 集合$A_i \cap S_u$和$A_i \cap S_v$只差$A_i \cap (S_u \triangle S_v)$的一个子集。
2. 令$u' \ne 0$。对$|x| \le r$，$v' \cdot x - v_0$一致趋于$u' \cdot x - u_0$，所以对称差落在带状区域$|u' \cdot x - u_0| \le \eta$中；当$v$接近$u$时，有$\eta \to 0$。该带状区域与球的交集体积趋于$0$。对$u = (1, 0)$，当$|v'| r < v_0$时球包含于$S_v$中，而这在$u$附近成立，所以$f(v) = f(u)$。$(-1, 0)$的情形同样，只是集合为空集。
3. 在每个点周围放半径为$\varepsilon$的圆盘，并应用$n = 2$的定理。当$\varepsilon \to 0$时，由于直线都与一个固定圆盘相交，直线列有收敛子列。离极限直线有正距离的点，在$\varepsilon$很小时会位于同一侧。所以极限直线的每个开侧至多含有每个集合一半的点，而直线上的点可以分配，使两边各占一半。
:::

::: solution exr:cup-tn-cover
1. 由@prop:cup-tn，$\alpha_1 \cdots \alpha_n$是$H^n(T^n) \cong \mathbb{Z}$的基元$\alpha_S$，其中$S = \{ 1, \ldots, n \}$，所以它不是$0$。次数为正的$n + 1$个类的乘积次数至少为$n + 1$，而当$k > n$时$H^k(T^n) = 0$。
2. 设$i \colon U \to X$为包含映射，$c$是与它同伦的常值映射。由@thm:cup-properties第2部分，$i^* = c^*$，它经一点的上同调分解，所以当$k \ge 1$时$0$。因而$i^* a = 0$，再由@thm:coh-cohomology-axioms的正合序列$H^k(X, U) \to H^k(X) \to H^k(U)$得到所求的类。
3. 设$a_1, \ldots, a_m$的次数为正，由第2部分把每个$a_i$提升为$b_i \in H^*(X, U_i; R)$。把@eq:cup-relative用$m - 1$次，得$b_1 \cdots b_m$属于$H^*(X, U_1 \cup \cdots \cup U_m; R) = H^*(X, X; R) = 0$。经映射$j^*$后，相对乘积与绝对乘积一致，所以$a_1 \cdots a_m = 0$。对$T^n$，由第1部分，$n$个类的乘积$\alpha_1 \cdots \alpha_n$不是$0$。
:::

::: solution exr:cup-whitney1938b
1. 取次序$0 < 1 < 2 < 3$和$3 < 2 < 1 < 0$，并令$\varphi = \{ 0, 1 \}^*$，$\psi = \{ 1, 2 \}^*$。对第一个次序，$(\varphi \smile \psi)(\{ 0, 1, 2 \}) = 1$。对第二个次序，三角形是$[2, 1, 0]$，前边是$\{ 1, 2 \}$，后边是$\{ 0, 1 \}$，其值为$0$。
2. 这两种次序给出具有相同单形的三角复形$X_1$和$X_2$。单形$s$在$X_1$中是$[w_0, \ldots, w_n]$，在$X_2$中是$[w_{\pi(0)}, \ldots, w_{\pi(n)}]$，对应置换$\pi = \pi_s$。映射$c(s) = \operatorname{sgn}(\pi_s) \, s$是链同构$C_\bullet(X_2) \to C_\bullet(X_1)$，因为两个复形都是同一单复形的定向链。所以$c^\sharp$把余链群等同起来，带符号$\operatorname{sgn}(\pi_s)$。链映射$\theta_2$和$\theta_1 c$在次数$0$上与奇异链一致，并把$s$映到$s$上的链。如@thm:cup-commutative的步骤2所述，它们链同伦，所以$\theta_2^* = c^* \theta_1^*$。由@thm:cup-properties的第3部分，每个$\theta_i^*$把奇异乘积映到相应次序的乘积，所以$c^*$在上同调中把第一个乘积映到第二个乘积。
3. $\psi(\varphi \frown \sigma) = \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_n])$，即@eq:cup-cup。
:::

::: solution exr:cup-hopf1931
1. $h(z_1, z_2) = [1 : 0]$意味着$z_2 = 0$，所以$|z_1| = 1$。对$[0 : 1]$同理。
2. 利用$z_1 = x_1 + i x_2$和$z_2 = x_3 + i x_4$，从$(0, 0, -1, 0)$的投影是$(x_1, x_2, x_4) / (1 + x_3)$。它将$C_1$映到前两个坐标平面内的单位圆上，将$C_2$映到第三个坐标轴上。该轴只在单位圆盘的中心处与单位圆盘相交。
3. 在$S^3 \setminus C_1$上，$z_2 \ne 0$成立。映射$(z_1, z_2) \mapsto ((1 - t) z_1, z_2) / | \cdot |$将它变形收缩到$C_2$上。因此$\pi_1(S^3 \setminus C_1) \cong \mathbb{Z}$由$C_2$生成，且$C_2$在那里不是零伦的。$h$的霍普夫不变量是两个圆的链环数$1$，它与@thm:cup-hopf-map的$H(h) = \pm 1$一致。
:::
