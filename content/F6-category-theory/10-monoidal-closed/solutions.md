---
title: 答案与解法
---

## 自我检测

::: answer chk:mcc-opening
1. 设$f \colon V \to W$为线性映射。则$f(\lambda(c \otimes v)) = f(c v) = c f(v) = \lambda((1_K \otimes f)(c \otimes v))$。纯张量张成$K \otimes V$，所以$f \circ \lambda_V = \lambda_W \circ (1_K \otimes f)$。
2. 交换映射固定$e_1 \otimes e_1$和$e_2 \otimes e_2$，并交换$e_1 \otimes e_2$和$e_2 \otimes e_1$。其矩阵的各行是$(1, 0, 0, 0)$、$(0, 0, 1, 0)$、$(0, 1, 0, 0)$和$(0, 0, 0, 1)$。
3. 取$F(X) = X + 1$和$G(X) = X \times \{0, 1\}$。当$|X| = n$有限时，$|G(F(X))| = 2 n + 2$而$|F(G(X))| = 2 n + 1$，所以这两个函子在任意有限集上都不相同构。
:::

::: answer chk:mcc-monoidal
1. $\alpha((a, b), c) = (a, (b, c))$，$\lambda(\ast, a) = a$和$\rho(a, \ast) = a$。在$((a, \ast), b)$上，@eq:mcc-triangle的左边得到$(a, (\ast, b))$，然后得到$(a, b)$；右边得到$(a, b)$。
2. $A \otimes B = \begin{pmatrix} 1 B & 2 B \end{pmatrix}$，这是行向量为$(0, 1, 0, 2)$和$(1, 0, 2, 0)$的 $2 \times 4$ 矩阵。所以它是从$4 = 2 \cdot 2$到$2 = 1 \cdot 2$的态射。
3. 三者都是恒等态射：$1_{a b c}$，$1_a$和$1_a$，因为离散范畴中没有其他态射。
:::

::: answer chk:mcc-coherence
1. 五个物体有$\frac{1}{5} \binom{8}{4} = 14$种括号化方式。长路径经过$((W X) Y) Z$、$(W (X Y)) Z$、$W ((X Y) Z)$和$W (X (Y Z))$。
2. 左边先把$(a \otimes c) \otimes b$送到$a \otimes (c \otimes b)$，再送到$a \otimes c b$。右边把它送到$c a \otimes b$。两边都等于$c (a \otimes b)$。
3. 设$(F, \varphi, \varphi_0)$和$(G, \psi, \psi_0)$为松弛幺半函子，令$\chi_{A, B} = G(\varphi_{A, B}) \circ \psi_{F(A), F(B)}$和$\chi_0 = G(\varphi_0) \circ \psi_0$。则$\chi$是自然的。在$\chi$的结合律中，利用$\psi$的自然性把$G(\varphi_{A, B}) \otimes 1$移过$\psi$，对$F$的结合律应用$G$，再用$G$的结合律，然后把$\psi$移回。单位律的证明相同。
:::

::: answer chk:mcc-braided
1. 左边把$((a, b), c)$依次送到$(a, (b, c))$、$((b, c), a)$和$(b, (c, a))$。右边把它依次送到$((b, a), c)$、$(b, (a, c))$和$(b, (c, a))$。
2. $\sigma(u \otimes v) = v \otimes u$，$\sigma(v \otimes w) = - w \otimes v$，并且由于$u \otimes w$是奇次，$\sigma(v \otimes (u \otimes w)) = - (u \otimes w) \otimes v$。
3. $\sigma_{1, A}(\ast, a) = (a, \ast)$，以及$\rho_A^{-1}(\lambda_A(\ast, a)) = \rho_A^{-1}(a) = (a, \ast)$。
:::

::: answer chk:mcc-monoid-objects
1. 由@thm:mcc-monoid-objects，这些幺半群是$\{e, x\}$。要么$x^2 = e$，这给出$\mathbb{Z}/2$；要么$x^2 = x$，在乘法下给出$\{1, 0\}$。所以同构意义下有两个。
2. $K^{(M)}$以$e_1, e_x$为基，包含$e_1 e_1 = e_1$、$e_1 e_x = e_x e_1 = e_x$和$e_x e_x = e_1$。它是$\mathbb{Z}/2$的群代数，同构于$K[t]/(t^2 - 1)$。
3. $T(\mu_X)$给出$(2, \mu_X(2, (1, b))) = (2, (0, b))$，然后$\mu_X$给出$(2, b)$。
:::

::: answer chk:mcc-closed
1. $\varphi(h)(u)$是线性形式$v \mapsto u_1 v_1 + u_2 v_2$，在对偶基下为$u_1 e_1^\ast + u_2 e_2^\ast$。因此，$\varphi(h)$的矩阵是单位矩阵。
2. $\hat{f}(0) = (0, 1)$，$\hat{f}(1) = (1, 2)$和$\hat{f}(2) = (2, 0)$。
3. $U \Rightarrow \varnothing$是$(-\infty, 0]$的内部，即集合$(-\infty, 0)$。与$U$的并集为$\mathbb{R} \setminus \{0\}$，因此法则$a \vee \neg a = 1$不成立。
:::

::: answer chk:mcc-lambda
1. 在情境$y : B, x : A$中，术语$\langle x, y \rangle$是$\langle \pi_2, \pi_1 \rangle \colon [B] \times [A] \to [A] \times [B]$，其答案是它的转置。在$\mathsf{Set}$中，它将$y$映射到映射$x \mapsto (x, y)$。
2. $[\operatorname{fst} \langle x, y \rangle] = \pi_1 \circ \langle \pi_1, \pi_2 \rangle = \pi_1 = [x]$.
3. 该类型对四个选项都给出$a \Rightarrow (b \Rightarrow a) = 1$，因为$b \wedge a \le a$。该项是唯一的态射$1 \to 1$。
:::

## 练习题

::: solution exr:mcc-set-sum
$(A + B) + C$的元素是$(0, (0, a))$、$(0, (1, b))$和$(1, c)$，$\alpha$将它们分别映射到$(0, a)$、$(1, (0, b))$和$(1, (1, c))$。单位同构是$\lambda(1, a) = a$和$\rho(0, a) = a$。它们是@sec:mcc-monoidal中第二个实例的余积映射，因此五边形关系成立。$(A + \varnothing) + B$的元素是$(0, (0, a))$和$(1, b)$。@eq:mcc-triangle的两边都将它们分别映射到$(0, a)$和$(1, b)$。
:::

::: solution exr:mcc-set-monoid
最大值运算是结合的，且$\max(0, a) = \max(a, 0) = a$，因此三个方程成立。对于最小值，$\min(0, 1) = 0 \ne 1$，所以第一条单位律不成立。最小值的单位是$2$。
:::

::: solution exr:mcc-set-hom
映射$g \mapsto g(\ast)$是一个双射$B^1 \to B$。恰有一个映射$A \to 1$，也恰有一个映射$\varnothing \to B$。$B^A$有$3^2 = 9$个元素，且$\operatorname{ev}(g, 1) = g(1) = 0$。
:::

::: solution exr:mcc-discrete
在态射上，$1_m \otimes 1_n = 1_{m n}$，所以$\otimes$是一个函子。由于$(m n) p = m (n p)$和$e m = m = m e$，结合子与单位同构可以取为恒等映射，此时五边形关系和三角形关系成立。辫子结构需要一个态射$m n \to n m$，它仅在$m n = n m$时存在，且此时为恒等映射。因此，辫子结构存在当且仅当$M$可交换。它的所有分量都是恒等映射，因此它是唯一的，且六边形关系成立。
:::

::: solution exr:mcc-set-pentagon
对于映射$f$、$g$和$h$，$(f \times (g \times h)) \circ \alpha$和$\alpha \circ ((f \times g) \times h)$都将$((a, b), c)$映射到$(f(a), (g(b), h(c)))$。设$\beta$是自然的。在三个单元素集合之间只有一个映射，因此$\beta_{1, 1, 1} = \alpha_{1, 1, 1}$。对于$a \in A$、$b \in B$和$c \in C$，也令$a, b, c$表示从$1$出发的映射。自然性给出
$$ \beta_{A, B, C}((a, b), c) = (a \times (b \times c))(\beta_{1, 1, 1}((\ast, \ast), \ast)) = (a, (b, c)) . $$
@eq:mcc-pentagon两边都是从$((- \times -) \times -) \times -$到$- \times (- \times (- \times -))$的自然变换，且同样的论证表明这样的变换只有一个。
:::

::: solution exr:mcc-matrix-algebra
矩阵乘法是双线性的，因此它给出一个线性映射 $\mu$，由 @thm:tp-universal定义，当 $j = k$时为 $\mu(E_{ij} \otimes E_{kl}) = E_{il}$，否则为 $0$。单位元是 $\eta(c) = c (E_{11} + E_{22})$。然后 $\mu(\eta(1) \otimes E_{kl}) = E_{kk} E_{kl} = E_{kl} = \lambda(1 \otimes E_{kl})$，右单位律相同。
:::

::: solution exr:mcc-cat-ccc
将$\operatorname{ev}(F, a) = F(a)$和$\operatorname{ev}(\theta, u) = \theta_{a'} \circ F(u) = F'(u) \circ \theta_a$分别代入$\theta \colon F \Rightarrow F'$和$u \colon a \to a'$。这是$\theta$与$u$的水平复合，其中$u$被看作从单点范畴出发的函子之间的自然变换。因此，$\operatorname{ev}$通过@thm:fnt-interchange保持复合不变。对于$F \colon \mathcal{X} \times \mathcal{A} \to \mathcal{B}$，令$\hat{F}(x) = F(x, -)$；对于$v \colon x \to x'$，令$\hat{F}(v)$的分量为$F(v, 1_a)$。于是$\operatorname{ev} \circ (\hat{F} \times 1) = F$成立，且这个等式确定了$\hat{F}$在对象和态射上的取值。
:::

::: solution exr:mcc-sign-unique
在$V_i \otimes W_j$上，映射$\sigma$是$c^{i j}$倍的交换，且$c \ne 0$，因此它是同构。它具有自然性，因为态射保持次数。在$(a \otimes b) \otimes c$上的第一个六边形中，左侧给出因子$c^{|a| \, |b \otimes c|}$，右侧给出$c^{|a| |b|} c^{|a| |c|}$。对于三个奇向量，$|b \otimes c| = 0$，所以因子为$1$和$c^2$。反之，若$c^2 = 1$，则$c^k$仅依赖于$k$模$2$，因此两个六边形均成立。所以$c = 1$给出交换，$c = -1$给出符号规则。
:::

::: solution exr:mcc-zero-initial
由@eq:mcc-closed，$\mathcal{C}(0 \times X, Y) \cong \mathcal{C}(0, Y^X)$，它只有一个元素，所以$0 \times X$是初始对象。设$f \colon X \to 0$。则$\pi_1 \circ \langle 1_X, f \rangle = 1_X$。对象$X \times 0 \cong 0 \times X$是初始对象，所以$\langle 1_X, f \rangle \circ \pi_1 = 1_{X \times 0}$。因此$X$是初始对象，而$f$是两个初始对象之间的态射，是同构。
:::

::: solution exr:mcc-prove-vect-closed
取基$e_i$、$f_k$和$g_l$。矩阵$H$是$h$的矩阵，它在$e_i \otimes f_k$处的列给出$h(e_i \otimes f_k)$的坐标，因此$H$是$p \times m n$。空间$\operatorname{Hom}(V, W)$以矩阵单位$E_{lk}$为基，所以它的维数是$p n$。$\varphi(h)(e_i)$在$E_{lk}$处的坐标是$h(e_i \otimes f_k)$在$g_l$处的坐标。因此，$\varphi(h)$的矩阵是$p n \times m$，而$\varphi$把$H$的每个$p m n$元素移动一个位置。它是双射。自然性就是@thm:mcc-vect-closed证明中的计算。
:::

::: solution exr:mcc-prove-set-ccc
$\operatorname{ev}(\hat{f}(x), a) = \hat{f}(x)(a) = f(x, a)$，所以 @eq:mcc-transpose成立。如果 $g \colon X \to B^A$满足 $\operatorname{ev} \circ (g \times 1_A) = f$，则 $g(x)(a) = f(x, a)$对所有 $a$成立，因此 $g(x) = \hat{f}(x)$对每个 $x$成立。
:::

::: solution exr:mcc-prove-presheaf
函子$y$以及复合运算使$G^F$成为一个预层。对于$u \colon c' \to c$，$\theta$的自然性将$(1_c, s)$映射到$(u, F(u) s)$，因此得到$G(u)(\theta_c(1_c, s)) = \theta_{c'}(u, F(u) s) = \operatorname{ev}_{c'}(G^F(u)(\theta), F(u) s)$，且$\operatorname{ev}$是自然的。由Yoneda引理$\widetilde{X(u) x} = \tilde{x} \circ y(u)$，这使得$\hat{h}$成为自然的，而$\check{g}$作为复合也是自然的。于是得到$\check{\hat{h}}_c(x, s) = h_c(\tilde{x}_c(1_c), s) = h_c(x, s)$。在另一种顺序中，在$v \colon d \to c$处，
$$ \hat{\check{g}}_c(x)_d(v, s) = g_d(X(v) x)_d(1_d, s) = g_c(x)_d(v, s) , $$
由$g$的自然性可知。对于范畴$0 \to 1$，预层$y(1)$是终对象且$y(0)(1) = \varnothing$。因此$G^F(1)$是自然变换的集合$F \Rightarrow G$，$G^F(0)$是映射的集合$F(0) \to G(0)$，限制将$\theta$映射到$\theta_0$。
:::

::: solution exr:mcc-prove-monads
$\theta$与自身的张量积是水平复合，即$(\theta \ast \theta)_X = T'(\theta_X) \circ \theta_{T(X)}$（@def:fnt-horizontal）。因此条件$\theta \circ \mu = \mu' \circ (\theta \otimes \theta)$和$\theta \circ \eta = \eta'$在每个$X$处表述如上所述。对于同态$k \colon M \to N$，令$\theta_X(m, x) = (k(m), x)$。第一个条件的两边都将$(m, (n, x))$映射到$(k(m) k(n), x) = (k(m n), x)$，且为$\theta_X(e, x) = (k(e), x) = (e', x)$。
:::

::: solution exr:mcc-prove-distributive
使用伴随、利用$A + B$的泛性质，再用一次伴随：
$$ \mathcal{C}((A + B) \times C, X) \cong \mathcal{C}(A + B, X^C) \cong \mathcal{C}(A, X^C) \times \mathcal{C}(B, X^C) \cong \mathcal{C}(A \times C, X) \times \mathcal{C}(B \times C, X) . $$
最后一个集合是$\mathcal{C}((A \times C) + (B \times C), X)$。由@eq:adj-natural，$\hat{h} \circ i_1$的转置是$h \circ (i_1 \times 1_C)$。因此该复合将$h$映射到$h \circ d$，其中$d$是该命题中的态射。由与$d$复合给出的自然双射使$d$成为同构，这依据的是@cor:yon-iso的对偶。对于$0$，$\mathcal{C}(0 \times C, X) \cong \mathcal{C}(0, X^C)$只有一个元素。
:::

::: solution exr:mcc-coherence
对于含$n$个变量的词$W$，令$N(W)$为$P$的变量个数对$W$的所有因子$P \otimes Q$求和。一步$(A \otimes B) \otimes C \to A \otimes (B \otimes C)$使$N$减少$A$的变量个数。右括号词$R$取最小值$n - 1$，且它是唯一取该值的词。因此每条路径至多经过$N(W) - n + 1$步就到达$R$。

对$N(W)$归纳。设两条路径的第一步分别是$s_1 \colon W \to W_1$和$s_2 \colon W \to W_2$。若$s_1$和$s_2$作用于不相交的因子，则依次施加它们；这两个方块可交换，因为$\otimes$是函子。若一步作用于另一歩整体移动的因子内部，则由$\alpha$的自然性得到该方块。否则，两步在因子$((A \otimes B) \otimes C) \otimes D$上重叠，五边形使两条路径闭合。在所有情形中，都存在一个词$V$，从$W_1$和$W_2$到$V$的路径构成交换图。由归纳法，从$W_1$到$R$的所有路径相同，从$W_2$出发的和从$V$出发的所有路径也相同。因此，给定的两条路径相同。

设$c_W \colon W \to R$为公共态射。对每一步$s \colon W \to W'$，$c_{W'} \circ s = c_W$。因此，形式态射$W \to W'$，即各步及其逆的复合，等于$c_{W'}^{-1} \circ c_W$。
:::

::: solution exr:mcc-lambek-scott
将$x : A \vdash t : B$和$y : B \vdash s : C$通过代入组合成$s[t / y]$，变量作为恒等元素。代入是可结合的，因此$\mathcal{T}$构成一个范畴。类型$1$由规则“每个类型$1$的项都是$\langle\rangle$”而成为终类型。积$A \times B$具有投影$\operatorname{fst} x$和$\operatorname{snd} x$，配对由$\operatorname{fst}$和$\operatorname{snd}$的规则存在，并由$\langle \operatorname{fst} p, \operatorname{snd} p \rangle = p$唯一确定。求值为$z : (A \to B) \times A \vdash (\operatorname{fst} z) (\operatorname{snd} z) : B$。$z : X \times A \vdash t : B$的转置是$\lambda a. t[\langle x, a \rangle / z]$。$\beta$规则给出@eq:mcc-transpose，$\eta$规则给出唯一性。

解释是一个由@sec:mcc-lambda的代入规则定义的函子，并且通过@prop:mcc-beta-eta尊重等式。让$\Phi \colon \mathcal{T} \to \mathcal{C}$保持结构，并在基本类型上与$[-]$一致。它在所有类型上都一致。每个项都是由变量通过对偶、投影、应用和抽象构建而成的，而@eq:mcc-interpretation用$\pi_i$、$\langle -, - \rangle$、$\operatorname{ev}$和转置来表示这些操作。$\Phi$保持了所有这些操作，因此$\Phi(t) = [t]$可通过$t$的归纳法得到。
:::

::: solution exr:mcc-compute
有理数运算精确，因此检验过程没有舍入误差。`Assoc` 在所有分级空间上给出单位矩阵，如 @fig:mcc-pentagon 所示。克罗内克积是结合的，因此自然性两边均等于 $a \otimes b \otimes c$。`Natural` 对所有随机选择返回 true，如 @sec:mcc-opening 预测的那样。`Pentagon` 由 @sec:mcc-monoidal 得出 true，`Hexagons` 由 @prop:mcc-graded-symmetric 得出。对于至多包含 $3$ 个元素的集合，`AllMaps` 列出 $|Z|^{|X| |Y|}$ 个映射，`Curry` 将它们一一对应地映射到 $(|Z|^{|Y|})^{|X|}$ 个映射 $X \to Z^Y$ 上。对于 $|X| = |Y| = |Z| = 3$，两个数值均为 $3^9 = 19683$。
:::

::: solution exr:mcc-lean
伴随的双射为 `homEquiv`:

```lean
import Mathlib.CategoryTheory.Monoidal.Closed.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [MonoidalClosed C] (A X Y : C) :
    (A ⊗ X ⟶ Y) ≃ (X ⟶ (ihom A).obj Y) :=
  (ihom.adjunction A).homEquiv X Y
```

`ihom.adjunction A`的余元是`ihom.ev A`，从$A \otimes [A, Y]$到$Y$。
:::
