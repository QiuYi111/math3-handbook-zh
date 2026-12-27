---
title: 卡鲁比包络
---

一个平面到一条直线的投影 $e$ 满足 $e^2 = e$，且该直线是其像。在某些范畴中，具有 $e^2 = e$ 的态射没有像。我们可以添加缺失的对象吗？

## 幂等元与分裂

一个对象 $A$ 上的幂等态射是满足 $e \colon A \to A$ 的态射 $e \circ e = e$。一个 $e$ 的分裂由一个对象 $B$ 和态射 $r \colon A \to B$ 与 $s \colon B \to A$ 构成，满足 $s \circ r = e$ 和 $r \circ s = 1_B$。如果存在这样的分裂，则称 $e$ 分裂。对于集合和向量空间，我们可以取 $B$ 为 $e$ 的像。每个函子保持分裂。一个分裂在同构意义下是唯一的：对于另一个分裂 $(B', r', s')$，有 $(r s')(r' s) = r e s = (r s)(r s) = 1_B$，同样地也有 $(r' s)(r s') = 1_{B'}$。

::: definition def:cody-karoubi (卡鲁比包络)
**Karoubi包** $\operatorname{Kar}(\mathcal{C})$ 为一个范畴 $\mathcal{C}$ 的对象是对象对 $(A, d)$，包含一个对象 $A$ 和一个在 $A$ 上的幂等态射 $d$。一个态射 $(A, d) \to (B, e)$ 是一个态射 $f \colon A \to B$ 与
$$ e \circ f \circ d = f . $$ {#eq:cody-karoubi}
合成是$\mathcal{C}$，$(A, d)$的单位是$d$。函子$J \colon \mathcal{C} \to \operatorname{Kar}(\mathcal{C})$将$A$映射到$(A, 1_A)$，并将$f$映射到$f$。
:::

由@eq:cody-karoubi，$e \circ f = f = f \circ d$。因此$d$是恒等态射，复合也仍是态射。把$(A, d)$看作$d$的像。

::: example ex:cody-walking (具有一个额外幂等元的幺半群)
设$\mathcal{C}$有一个对象$\ast$，以及满足$e^2 = e$的态射$1$和$e$。这里$e$不分裂：$r s = 1$给出$r = s = 1$，进而得到$s r = 1 \ne e$。

包络有两个对象$(\ast, 1)$和$(\ast, e)$。$(\ast, 1)$的自同态是$1$和$e$。在按顺序出现的任意其他两个对象之间，唯一的态射是$e$（@fig:cody-karoubi）。将$r \colon (\ast, 1) \to (\ast, e)$和$s \colon (\ast, e) \to (\ast, 1)$记为$e$给出的两个态射。现在$e = s \circ r$，而$r \circ s$是$(\ast, e)$的恒等态射。
:::

::: figure fig:cody-karoubi {fig=f14-cody-karoubi width=0.85}
左：只有一个对象和一个幂等元$e$的范畴。右：它的 Karoubi 包络。现在$e$通过新对象$(\ast, e)$分解。
:::

## 泛性质

::: theorem thm:cody-karoubi (Karoubi 包络的泛性质)
设$\mathcal{C}$是一个范畴。

1. 函子$J \colon \mathcal{C} \to \operatorname{Kar}(\mathcal{C})$是全忠实函子，且$\operatorname{Kar}(\mathcal{C})$中的每个幂等元都分裂。
2. 设$\mathcal{D}$是一个每个幂等元都分裂的范畴。沿$J$的限制是范畴等价$[\operatorname{Kar}(\mathcal{C}), \mathcal{D}] \to [\mathcal{C}, \mathcal{D}]$。
:::

::: proof
*第一部分。* 从$(A, 1)$到$(B, 1)$的态射就是$\mathcal{C}$中所有的态射$A \to B$。设$g$是$(A, d)$上的幂等元。则$g$是$\mathcal{C}$的幂等元，且$d g = g = g d$，因此$(A, g)$是一个对象。$\mathcal{C}$的态射$g$给出$r \colon (A, d) \to (A, g)$和$s \colon (A, g) \to (A, d)$。我们有$s r = g$，而$r s = g$是$(A, g)$的恒等态射。

*两种特殊的态射。* 对于一个对象 $(A, d)$，态射 $d$ 给出 $r_d \colon J(A) \to (A, d)$ 和 $s_d \colon (A, d) \to J(A)$，满足 $r_d s_d = 1$ 和 $s_d r_d = J(d)$。对于态射 $f \colon (A, d) \to (B, e)$，我们有
$$ f = r_e \circ J(f) \circ s_d . $$ {#eq:cody-karoubi-factor}

*第二部分，忠实且满射。* 设$F, G \colon \operatorname{Kar}(\mathcal{C}) \to \mathcal{D}$为函子，$\tau \colon F J \to G J$为自然变换。若$\bar\tau \colon F \to G$限制为$\tau$，则$r_d$的自然性给出$\bar\tau_{(A, d)} = \bar\tau_{(A, d)} F(r_d) F(s_d) = G(r_d) \, \tau_A \, F(s_d)$，因此$\bar\tau$是唯一的。将此作为定义。当$d = 1$时，它给出$\tau_A$。它是自然的：对$f \colon (A, d) \to (B, e)$，由@eq:cody-karoubi-factor和$\tau$的自然性，
$$ \begin{aligned} \bar\tau_{(B, e)} F(f) &= G(r_e) \, \tau_B \, F(s_e r_e) \, F J(f) \, F(s_d) = G(r_e) \, \tau_B \, F J(e f) \, F(s_d) = G(r_e) \, G J(f) \, \tau_A \, F(s_d) , \\ G(f) \bar\tau_{(A, d)} &= G(r_e) \, G J(f) \, G(s_d r_d) \, \tau_A \, F(s_d) = G(r_e) \, G J(f d) \, \tau_A \, F(s_d) = G(r_e) \, G J(f) \, \tau_A \, F(s_d) . \end{aligned} $$

*第二部分，本质满射。* 设$F \colon \mathcal{C} \to \mathcal{D}$为函子。对每个对象$(A, d)$，为幂等态射$F(d)$选取一个分裂$\rho_d \colon F(A) \to \bar F(A, d)$，$\sigma_d \colon \bar F(A, d) \to F(A)$。对$d = 1_A$选取$\bar F(A, 1) = F(A)$，使恒等态射满足条件。对$f \colon (A, d) \to (B, e)$定义$\bar F(f) = \rho_e \circ F(f) \circ \sigma_d$。这是一个函子。恒等态射$d$映为$\rho_d \sigma_d \rho_d \sigma_d = 1$。对$g \colon (B, e) \to (C, c)$，我们得到$\bar F(g) \bar F(f) = \rho_c F(g) \sigma_e \rho_e F(f) \sigma_d = \rho_c F(g e f) \sigma_d = \bar F(g f)$。由对恒等态射的选择可知，$\bar F \circ J = F$。因此限制是等价（@thm:eqv-criterion）。
:::

在$\mathsf{Set}$中，每个幂等元都能分裂，且$\operatorname{Kar}(\mathcal{C}^{\mathrm{op}}) = \operatorname{Kar}(\mathcal{C})^{\mathrm{op}}$。因此，一个范畴与其包络具有相同的预层：$[\operatorname{Kar}(\mathcal{C})^{\mathrm{op}}, \mathsf{Set}] \simeq [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$。对于环，可比较@thm:mrt-morita。

## 线性版本

对于模，我们也希望有直和。设$\mathcal{C}$为一个$K$-线性范畴：其同态集是向量空间，且复合运算是双线性的。设$\mathcal{C}^{\oplus}$的对象为有限序列$(A_1, \ldots, A_n)$，其中$n \ge 0$，其态射为态射矩阵，且以矩阵乘法定义。在$\mathcal{C}^{\oplus}$中，一个序列是其各项的直和。

::: proposition prop:cody-linear (线性包络)
设$\mathcal{C}$为一个$K$-线性范畴，设$\mathcal{D}$为一个$K$-线性范畴，其中具有有限直和且每个幂等元都可分解。沿$\mathcal{C} \to \operatorname{Kar}(\mathcal{C}^{\oplus})$的限制是将到$\mathcal{D}$的$K$-线性函子范畴之间的等价。
:::

::: proof
一个线性函子保持有限直和，这些直和由方程$\pi_i \iota_j = \delta_{ij}$和$\sum_i \iota_i \pi_i = 1$给出。因此，一个作用在$\mathcal{C}$上的线性函子$F$可以通过$\bigoplus_i F(A_i)$扩展到序列，并通过$(F(f_{ij}))$扩展到矩阵，且这是唯一的方式（至同构）。一个变换可以通过对角矩阵来扩展。因此，沿$\mathcal{C} \to \mathcal{C}^{\oplus}$的限制是等价的。第二步使用@thm:cody-karoubi：若$F$是线性的，则函子$\bar F(f) = \rho_e F(f) \sigma_d$也是线性的。
:::

对于$K$-代数$R$，把它看作只有一个对象的范畴，$\mathcal{C}^{\oplus}$是自由右模$R^n$的范畴。其包络是有限生成投射模的范畴（@exr:cody-projective）。对于$R = K \times K$和$R$中的幂等元$(1, 0)$，新对象是$K \times 0$。它不是自由的，因为$R^n$在$K$上的维数是$2n$。

## 具有右伴随的预函子

$\mathcal{C}$上的预层是从只有一个态射的范畴$\mathsf{1}$到$\mathcal{C}$的预函子。由@prop:cody-representable，$\mathcal{C}(-, a)$有右伴随。还有其他这样的预函子吗？

::: proposition prop:cody-cauchy (分裂幂等元与伴随)
设$\mathcal{C}$为小范畴。$\mathcal{C}$中每个幂等元都能分裂，当且仅当从$\mathsf{1}$到$\mathcal{C}$的每个具有右伴随的预函子都同构于某个对象$a$的$\mathcal{C}(-, a)$。
:::

::: proof
设$P \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$有右伴随$Q \colon \mathcal{C} \to \mathsf{Set}$。单位$\eta$选取$\int^c Q(c) \times P(c)$中的一个元素。它是一个相应对的类$q_0 \otimes p_0$，其中$q_0 \in Q(b)$、$p_0 \in P(b)$，且对应唯一对象$b$。余单位是自然族$\varepsilon \colon P(c) \times Q(c') \to \mathcal{C}(c, c')$。@eq:cody-profunctor-triangles中的两个复合给出
$$ p_0 \, \varepsilon(p, q_0) = p , \qquad \varepsilon(p_0, q) \, q_0 = q \qquad \text{for all } p \in P(c), \; q \in Q(c') . $$ {#eq:cody-cauchy}
令$e = \varepsilon(p_0, q_0) \colon b \to b$。由$\varepsilon$和@eq:cody-cauchy的自然性，$e \circ \varepsilon(p, q_0) = \varepsilon(p_0 \, \varepsilon(p, q_0), q_0) = \varepsilon(p, q_0)$。当$p = p_0$时，这表示$e^2 = e$。因此$p \mapsto \varepsilon(p, q_0)$是从$P(c)$到集合$P_e(c)$的映射，该集合由所有满足$e h = h$的$h \colon c \to b$组成。其逆映射是$h \mapsto p_0 h$，因为$\varepsilon(p_0 h, q_0) = e h = h$。因此$P \cong P_e$。

分裂幂等元可推出可表性。设$e = s r$满足$r s = 1_a$。则$h \mapsto r h$是映射$P_e(c) \to \mathcal{C}(c, a)$到$k \mapsto s k$的双射。因此$P \cong \mathcal{C}(-, a)$。

*可表性给出分裂。* 设$e$是$b$上的幂等元。预层$P_e$有右伴随$Q_e(c) = \{ k \colon b \to c \mid k e = k \}$，其单位是$e \otimes e$，余单位是$\varepsilon(h, k) = k h$。方程@eq:cody-cauchy分别是$e \circ e h = h$和$k e \circ e = k$。由假设，存在同构$\mathcal{C}(-, a) \cong P_e$。设$s \in P_e(a)$是$1_a$的像。那么对每个$h \in P_e(c)$，存在唯一的$k \colon c \to a$，使得该元素为$s k$。当$h = e$时，这给出$r \colon b \to a$，且$s r = e$。现在$s (r s) = e s = s = s \, 1_a$，所以$r s = 1_a$。
:::

::: check chk:cody-karoubi
1. 在$\operatorname{Kar}(\mathcal{C})$中，为什么$1_A$一般不是从$(A, d)$到$(A, d)$的态射？
2. 设$e$通过$B$分裂。证明$(A, e) \cong (B, 1_B)$在$\operatorname{Kar}(\mathcal{C})$中成立。
3. 设$G$是一个群。$\operatorname{Kar}(\mathsf{B}G)$是什么？
:::
