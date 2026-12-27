---
title: 答案与解法
---

## 自我检测

::: answer chk:yon-cayley
1. $\lambda_1$将$h$送至$1 + h$，因此它是一个循环$(0\,1\,2\,3)$。
2. 右乘$\rho_s \colon h \mapsto h s$。它与每一个$\lambda_g$可交换，因为$g (h s) = (g h) s$。若$\rho_s = \lambda_g$，则$g = \lambda_g(1) = \rho_s(1) = s$，但$\rho_s(t) = t s$和$\lambda_s(t) = s t$不同，因为$s$和$t$不可交换。
3. $\mathord{\downarrow} 6 = \{1, 2, 3, 6\}$. 下集 $\{1, 2, 3\}$ 没有最大元，因此它不是任何 $x$ 的 $\mathord{\downarrow} x$。
:::

::: answer chk:yon-representable
1. 设 $A = \{0, 1\} \times \{0, 1\}$。把 $\chi \colon X \to A$ 送到有序对 $(\chi^{-1}(\{1\} \times \{0, 1\}), \chi^{-1}(\{0, 1\} \times \{1\}))$。这是一个双射，因为到 $A$ 的映射等同于一对到 $\{0, 1\}$ 的映射，而其中每一个由 @prop:yon-power-set 给出一个子集。其自然性的理由与那个证明相同：$(\chi \circ f)^{-1}(B) = f^{-1}(\chi^{-1}(B))$。
2. $\operatorname{Hom}(-, 0)$有一个顶点$1_0$且没有边，因为$\operatorname{Hom}(1, 0)$为空。$\operatorname{Hom}(-, 1)$有两个顶点$u$和$v$以及一条边$1_1$，从$1_1 \circ u = u$到$1_1 \circ v = v$。
3. 子集$1_{\{0, 1\}}^{-1}(1) = \{1\}$为$\{0, 1\}$，开集$\{1\}$为$S$。
:::

::: answer chk:yon-lemma
1. $\alpha^S_{\{a, b\}}(f) = \mathcal{P}(f)(S) = f^{-1}(\{1, 2\}) = \{a\}$.
2. 二，每条边一个，共$F$。$|F(1)| = 2$的边连接到一个环，$\operatorname{Hom}(-, 1)$的两个顶点都连接到一个顶点。
3. 遗忘函子 $U$ 由 $\mathbb{Z}[x]$ 表示，依据 A4 和 @prop:pring-universal。因此变换 $U \Rightarrow U$ 与 $U(\mathbb{Z}[x]) = \mathbb{Z}[x]$ 的元素对应。多项式 $p$ 在每个环上给出变换 $r \mapsto p(r)$。这样的变换有可数多个。
:::

::: answer chk:yon-embedding
1. $\mathsf{y}(1)(0) = \{0 \to 1\}$、$\mathsf{y}(1)(1) = \{1_1\}$和$\mathsf{y}(1)(2) = \varnothing$。$0 \le 1$的映射将$1_1$映射到$0 \to 1$，$1 \le 2$和$0 \le 2$的映射是空映射。
2. $\mathsf{y}(1) = \lambda_1$将$h$映射到$1 + h$，因此$0 \mapsto 1 \mapsto 2 \mapsto 0$。它与每一次右乘交换，因为$1 + (h + g) = (1 + h) + g$。
3. 映射$m \mapsto \lambda_m$，带$\lambda_m(h) = m h$，是单体的同态，且由于$\lambda_m(1) = m$它是单射。它的像是一个由映射$M \to M$构成的单体。这些映射不必是双射：在单体$(\mathbb{Z}, \cdot)$中，映射$\lambda_0$将每个元素映射到$0$。
:::

::: answer chk:yon-universal
1. 每个等价都是某个伴随等价的一部分（$S \mapsto \operatorname{Hom}(R, S) \times S \times S$），每个伴随在使单位和余单位成为同构的对象上限制为等价（$(R[x, y], (\iota, x, y))$）。标量扩张是标量限制的左伴随。
2. 是的：每个子集$T \subseteq Y$都是$f^{-1}(\{0\})$对应的恰好一个映射$f \colon Y \to \{0, 1\}$，即具有$f = 0$在$T$上、$f = 1$在$T$上的映射。同构$h$具有$h^{-1}(\{1\}) = \{0\}$，因此$h$是交换$0$与$1$的映射。
3. 预层 $Z \mapsto \operatorname{Hom}(Z, X) \times \operatorname{Hom}(Z, Y)$ 在 $\mathsf{Set}$ 上的万有元素 $(X \times Y, (p_1, p_2))$。映射 $Z \to X \times Y$ 由它的两个坐标确定。
:::

::: answer chk:yon-elements
1. 边 $(1, 1_1)$。从顶点 $(0, u)$ 到它的映射恰好有一个，即 $u$，从 $(0, v)$ 到它的映射也恰好有一个，即 $v$。从自身到自身的映射只有单位映射。
2. 对于每个对象$(G, g)$，恰好存在一个同态$f \colon \mathbb{Z} \to G$满足$f(1) = g$，即为$f(n) = g^n$。
3. 对于 $\mathbb{Z}/4$ 作用于自身，四个对象都是终对象。对于在 $\{0, 1\}$ 上的作用，没有终对象：每个点的稳定子都是 $\{0, 2\}$，因此每个 $y$ 对两个元素 $g$ 来说都是 $x \cdot g$。
:::

::: answer chk:yon-compute
1. 五：三个恒等式$(0, u)$、$(0, v)$和$(1, 1_1)$，以及从$u$和$v$到$(1, 1_1)$的态射。
2. 它尝试每一张映射$F(0) \to F(0)$和每一张映射$F(1) \to F(1)$，因此共有$m^m \cdot n^n$个族。
:::

## 练习题

::: solution exr:yon-abelian
同态$f \colon \mathbb{Z} \to A$由$f(1)$决定，因为$f(n) = n f(1)$，每个$a \in A$都给出同态$n \mapsto n a$。所以$f \mapsto f(1)$是双射$\operatorname{Hom}(\mathbb{Z}, A) \to A$。这很自然：在$\varphi \colon A \to B$下，映射$\varphi \circ f$变为$\varphi(f(1))$。所以$(\mathbb{Z}, 1)$是泛元素。$(\mathbb{Z}, -1)$也是：每个$a$都是唯一一个$f$的$f(-1)$，即$f(n) = -n a$。
:::

::: solution exr:yon-products-of-sets
设 $1 = \{\ast\}$。映射 $f \colon 1 \to X$由 $f(\ast)$确定，且 $g \circ f$映射到 $g(f(\ast))$，因此 $(1, \ast)$是恒等函子的万有元素。设 $2 = \{0, 1\}$。映射 $f \colon 2 \to X$由有序对 $(f(0), f(1))$确定，且 $g \circ f$映射到 $(g(f(0)), g(f(1))) = (g \times g)(f(0), f(1))$。所以 $(2, (0, 1))$是 $X \mapsto X \times X$的万有元素。
:::

::: solution exr:yon-empty-presheaf
$E$ 不可表示。对于每个集合 $A$，同态集 $\operatorname{Hom}(\varnothing, A)$ 只有一个元素，即空映射，但 $E(\varnothing)$ 是空集。预层 $F$ 由一个只有一个元素的集合 $1$ 表示：对每个 $X$，$\operatorname{Hom}(X, 1)$ 恰好有一个元素，且每个映射 $\{0\} \to \{0\}$ 都是恒等映射，所以这些双射是自然的。万有元素是 $(1, 0)$。
:::

::: solution exr:yon-down-set-representable
由 @def:yon-universal-element，当对每个满足 $D(y) \ne \varnothing$ 的 $y$ 恰好存在一个态射 $y \to x$，且当 $D(y) = \varnothing$ 时不存在这样的态射，$(x, \ast)$ 是 $D$ 的万有元素。在偏序集中，至多有一个态射 $y \to x$，因此该条件是说：$y \in D$ 当且仅当 $y \le x$。也就是说，$x \in D$，$D = \mathord{\downarrow} x$，而 $x$ 是 $D$ 的最大元。反之，若 $x$ 是下集 $D$ 的最大元，则 $D = \mathord{\downarrow} x$，且 $(x, \ast)$ 是万有元素。由 @prop:yon-universal，$D$ 恰好在这种情形下可表示。
:::

::: solution exr:yon-power-units
由 @prop:yon-ring-units 可知，$U$ 由 $A = \mathbb{Z}[x, x^{-1}]$ 表示，其万有元素是 $x$。由 @cor:yon-covariant 可知，变换 $U \Rightarrow U$ 与 $A$ 的单位对应，且单位 $w$ 给出把 $u$ 送到 $\varphi_u(w)$ 的变换，其中 $\varphi_u \colon A \to R$ 是满足 $\varphi_u(x) = u$ 的同态。

$A$ 的单位是 $\pm x^n$，其中 $n \in \mathbb{Z}$。把一个单位写成 $f = x^a g$，其中 $g \in \mathbb{Z}[x]$ 且 $g(0) \ne 0$，并把它的逆同样地写成 $x^b k$。那么 $g k = x^{-a-b}$ 在 $\mathbb{Z}[x]$ 中，且 $g(0) k(0) \ne 0$，所以 $a + b = 0$ 和 $g k = 1$。$\mathbb{Z}[x]$ 的单位是 $\pm 1$，所以 $f = \pm x^a$。

所以变换是$u \mapsto u^n$和$u \mapsto -u^n$，适用于$n \in \mathbb{Z}$。前一类是每个环的群同态，因为这些环是可交换的。后一类不是：在$\mathbb{Q}$处，它们将$1$映射为$-1$。
:::

::: solution exr:yon-idempotents
设 $A = \mathbb{Z}[x]/(x^2 - x)$。由 A4，@prop:pring-universal，同态 $\mathbb{Z}[x] \to R$由 $x$的像 $e$决定，且每一个 $e$都出现。由 A4，@prop:rquo-universal，它通过 $A$当且仅当它将 $x^2 - x$映射到 $0$，即当且仅当 $e^2 = e$。因此，$\varphi \mapsto \varphi(x)$是从 $\operatorname{Hom}(A, R)$到 $R$的幂等元的双射。它是自然的，因为 $\psi \circ \varphi$映射到 $\psi(\varphi(x))$，如同在 @prop:yon-ring-units的证明中所示。

同态 $\mathbb{Z}[x] \to \mathbb{Z} \times \mathbb{Z}$，即 $p \mapsto (p(0), p(1))$，是满射，因为 $a + (b - a) x$ 映到 $(a, b)$。它的核是理想 $(x^2 - x)$：把 $p$ 除以首一多项式 $x^2 - x$ 得到 $p = (x^2 - x) q + c + d x$。那么 $p(0) = c$ 和 $p(1) = c + d$，所以它们恰好在 $c = d = 0$ 时为零。由第一同构定理得 $A \cong \mathbb{Z} \times \mathbb{Z}$。
:::

::: solution exr:yon-equivalence-relations
1. 若$\sim$是$X$上的等价关系，则$f(y) \sim f(y')$在$y$和$y'$中具有自反性、对称性和传递性，因此$Q(f)(\sim)$是$Y$上的一个等价关系。对于恒等映射，$Q(1_X)(\sim) = {\sim}$。对于$g \colon Z \to Y$，$Q(f \circ g)(\sim)$和$Q(g)(Q(f)(\sim))$同时将$z$与$z'$关联当且仅当$f(g(z)) \sim f(g(z'))$。
2. 假设$Q \cong \operatorname{Hom}(-, A)$。只有一个元素的集合只有一个等价关系，而$\operatorname{Hom}(\{0\}, A)$有$|A|$个元素，因此$|A| = 1$。那么$\operatorname{Hom}(\{0, 1\}, A)$只有一个元素，但$\{0, 1\}$有两个等价关系。这是矛盾。
:::

::: solution exr:yon-down-set-meets
1. 对于每一个$z$，陈述$z \le x \wedge y$等价于$z \le x$和$z \le y$，根据上确界的定义。因此，$z \in \mathord{\downarrow} (x \wedge y)$当且仅当$z \in \mathord{\downarrow} x \cap \mathord{\downarrow} y$。
2. $\mathord{\downarrow} 4 \cup \mathord{\downarrow} 6 = \{1, 2, 4\} \cup \{1, 2, 3, 6\} = \{1, 2, 3, 4, 6\}$，以及$\mathord{\downarrow} 12$包含所有六个因数。$4$与$6$的上确界是$12$，而并集遗漏了$12$。
:::

::: solution exr:yon-closed-sets
将连续映射$\chi \colon X \to S$送到$\chi^{-1}(0)$。这是$\chi^{-1}(1)$的补集，由于它是开的，所以它是闭的。闭集$Z$恰好是一个连续$\chi$的$\chi^{-1}(0)$，即@prop:yon-sierpinski的映射$\chi_U$，其中$U = X \setminus Z$。这些双射是自然的，因为$(\chi \circ f)^{-1}(0) = f^{-1}(\chi^{-1}(0))$。泛元素是$(S, \{0\})$，即闭点。

映射 $U \mapsto X \setminus U$ 是从开集到闭集的双射，且它们构成一个自然同构，因为 $f^{-1}(X \setminus U) = Y \setminus f^{-1}(U)$ 对于 $f \colon Y \to X$。
:::

::: solution exr:yon-covariant-power-set
像的像是在复合映射$g(f(S)) = (g \circ f)(S)$和$1_X(S) = S$下的像，因此$\mathcal{P}_\ast$是一个函子。假设$\mathcal{P}_\ast \cong \operatorname{Hom}(A, -)$。集合$\mathcal{P}_\ast(\varnothing) = \{\varnothing\}$只有一个元素，所以$\operatorname{Hom}(A, \varnothing)$只有一个元素，于是$A = \varnothing$。但$\operatorname{Hom}(\varnothing, \{0\})$只有一个元素，而$\mathcal{P}_\ast(\{0\})$有两个元素。这是一矛盾。
:::

::: solution exr:yon-covariant-direct
设$\theta(\alpha) = \alpha_X(1_X)$。对$x \in G(X)$，令$\alpha^x_Y(f) = G(f)(x)$，其中$f \colon X \to Y$。这是自然的：对$g \colon Y \to Z$，$\alpha^x_Z(g \circ f) = G(g \circ f)(x) = G(g)(G(f)(x)) = G(g)(\alpha^x_Y(f))$。于是$\theta(\alpha^x) = G(1_X)(x) = x$。反之，设$\alpha$是自然的，且$f \colon X \to Y$。把$f$的自然性方块用于$1_X$，得到$\alpha_Y(f \circ 1_X) = G(f)(\alpha_X(1_X))$，所以$\alpha = \alpha^{\theta(\alpha)}$。因此$\theta$和$x \mapsto \alpha^x$是互逆双射。
:::

::: solution exr:yon-truth-values
1. 设$D$是满足$F(x) \ne \varnothing$的$x$组成的集合。若$y \le x$且$F(x) \ne \varnothing$，则$F$给出映射$F(x) \to F(y)$，因此$F(y) \ne \varnothing$。所以$D$是下集。由$D$组成的预层，在$D$上的值为$\{\ast\}$，它同构于$F$，因为单元素集合之间的映射都是双射，而且它们的每个方块都交换。
2. 一个变换需要在每个$x$处有一个映射$F(x) \to G(x)$。这样的映射存在当且仅当$F(x) = \varnothing$或$G(x) \ne \varnothing$，并且它是唯一的，因为$G(x)$至多只有一个元素。同样原因，每一个方块都互相交换。因此，当$D_F \subseteq D_G$时存在一个变换，否则不存在。
3. $\mathsf{y}(x)$的完备子代数是在$\mathord{\downarrow} x$中关于补运算以及所有最小上界和最大下界封闭的子集。完备子代数的交仍是完备子代数，因此$\operatorname{Hom}(x, x')$的每个子集@thm:yon-embedding都包含在至少一个这样的子代数中，即由$\mathsf{y}(x) \Rightarrow \mathsf{y}(x')$生成的完备子代数。以下定理由 Gaifman 和 Hales 于 1964 年证明[$x \le x'$; $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$]。证明很长，这里不给出。
:::

::: solution exr:yon-frac-direct
设$j \colon R \to \operatorname{Frac} R$为$a \mapsto a/1$。把性质$K$用于$j$，得到$\Phi \colon K \to \operatorname{Frac} R$，满足$\Phi \circ \iota = j$。把 A4（@thm:idom-universal）用于$\iota$，得到$\Psi \colon \operatorname{Frac} R \to K$，满足$\Psi \circ j = \iota$。于是$\Phi \circ \Psi \circ j = j$。恒等映射$\operatorname{Frac} R$也满足它，所以由 A4（@thm:idom-universal）的唯一性，得$\Phi \circ \Psi = 1$。同理可得$\Psi \circ \Phi \circ \iota = \iota$，再由性质$K$的唯一性得到$\Psi \circ \Phi = 1$。所以$\Phi$是把$\iota(a)$映到$a/1$的同构。任何这样的同构都满足$\Phi \circ \iota = j$，因此它是唯一的。

在@thm:yon-unique的证明中，复合函数$\Phi \circ \Psi$和$\Psi \circ \Phi$隐藏在$\gamma = (\alpha^b)^{-1} \circ \alpha^a$及其逆函数中，唯一性步骤是$\alpha^b_A$和@cor:yon-iso的单射性。
:::

::: solution exr:yon-abelian-elements
1. 对象是阿贝尔群与一个元素组成的对$(A, a)$。态射$(A, a) \to (B, b)$是满足$f(a) = b$的同态$f$，复合就是同态的复合。
2. 由@thm:yon-elements可知，初始对象就是万有元素。$(A, a)$是初始对象，当且仅当每个$(B, b)$都恰好有一个$f$满足$f(a) = b$。把它用于$(\mathbb{Z}, 1)$，由@thm:yon-unique和@exr:yon-abelian得到同构$A \to \mathbb{Z}$，把$a$映到$1$。所以初始对象是无限循环群与生成元组成的对，其中包括$(\mathbb{Z}, 1)$和$(\mathbb{Z}, -1)$。任意两个这样的对之间恰好有一个同构，就是把一个生成元映到另一个生成元的同态。
3. 设$(T, t)$是终对象。从$(0, 0)$出发恰好有一个态射，所以$t = 0$。态射$(\mathbb{Z}, 0) \to (T, 0)$都是同态$\mathbb{Z} \to T$，共有$|T|$个，因此$|T| = 1$。反之，只含一个元素的群$t$从每个对象出发都恰好有一个态射。所以终对象是平凡群及其唯一元素。
:::

::: solution exr:yon-ext
1. 映射$q$是满射，其核是$i(\mathbb{Z}/p)$，有$p$个元素，因此$|E| = p \cdot p$。由 A3 和@thm:fab-structure，$E$是$\mathbb{Z}/p^2$或$\mathbb{Z}/p \times \mathbb{Z}/p$。
2. 设$E = \mathbb{Z}/p \times \mathbb{Z}/p$。令$e_1 = i(1)$，并选取$e_2$，满足$q(e_2) = 1$。则$e_1$和$e_2$是$E$在$\mathbb{F}_p$上的一组基，把它们分别映到$(1, 0)$和$(0, 1)$的线性映射是与满足$i(x) = (x, 0)$和$q(x, y) = y$的扩张之间的等价。因此这些扩张属于同一类。

设$E = \mathbb{Z}/p^2$。阶为$p$的元素是$c p$，其中$c \not\equiv 0$，所以$i(1) = a p$，其中$a \in (\mathbb{Z}/p)^{\times}$。映射$q$满足$q(1) = b$，且$b \ne 0$在$\mathbb{Z}/p$中，其核是$p \mathbb{Z}/p^2$，符合要求。同构$E \to E$形如$x \mapsto u x$，其中$u$是$\mathbb{Z}/p^2$的单位。它把$(a, b)$等价到$(a', b')$，当且仅当$a' = u a$且$b = u b'$（模$p$）。所以$(\mathbb{Z}/p)^{\times}$中的乘积$a b$不变，而乘积相同的两对等价，取$u \equiv a'/a$即可。这给出$p - 1$类。具有不同群$E$的扩张不等价。所以共有$1 + (p - 1) = p$类。
:::

::: solution exr:yon-enriched
1. 设$M = F(\ast)$，并令$m \cdot a = F(a)(m)$。预层会把复合的顺序反过来，所以$(m \cdot a) \cdot b = F(b)(F(a)(m)) = F(a b)(m) = m \cdot (a b)$，且$m \cdot 1 = m$。每个$F(a)$都是线性的，且$F$关于$a$线性，所以这个作用是双线性的。这使其成为右$A$-模。在$\operatorname{Hom}(-, \ast)$中，映射$a$把$h$映到$h \circ a = h a$，即右乘。
2. 模同态的和与标量倍仍是模同态，因此它们构成向量空间，且$\varphi \mapsto \varphi(1)$是线性的。模同态满足$\varphi(a) = \varphi(1 \cdot a) = \varphi(1) \cdot a$，所以它由$\varphi(1)$决定。每个$m$给出同态$a \mapsto m \cdot a$，它保持作用，因为$m \cdot (a b) = (m \cdot a) \cdot b$。所以这个映射是线性双射。
3. 对$M = A$，$a$对应的同态是$\lambda_a \colon h \mapsto a h$。于是$\lambda_a \circ \lambda_b = \lambda_{a b}$且$\lambda_1 = 1$，所以$a \mapsto \lambda_a$是代数到右$A$-模$A \to A$的自同态代数上的同构。
:::

::: solution exr:yon-graph-compute
1. 由@thm:yon-lemma可知，有$|F(0)| = 2$和$|F(1)| = 3$，而`Nats`可求出$2$和$3$。
2. 把这些边记作$e_0 \colon 0 \to 1$、$e_1 \colon 1 \to 0$和$e_2 \colon 1 \to 1$。图的映射把每条边映到其两端点像之间的一条边。若它固定两个顶点，则每条边都映到端点相同的唯一边，所以它是恒等映射。若它把两个顶点都映到$1$，则每条边都映到自环$e_2$，这是允许的映射。若它把两个顶点都映到$0$，则自环$e_2$没有像，因为$0$处没有自环。若它交换两个顶点，则$e_2$同样没有像。所以共有$2$个映射。
3. 对象是$2$个顶点和$3$条边。态射是$5$个恒等态射，以及每条边对应的、从源点出发的态射$u$和从目标点出发的态射$v$，所以共有$5 + 6 = 11$个态射。没有对象是终对象，理由同@ex:yon-elements。去掉边$e_1$和$e_2$：图变成$\operatorname{Hom}(-, 1)$，边$e_0$是终对象。
:::

::: solution exr:yon-lean-iso
Yoneda 嵌入是全忠实函子，所以由`Yoneda.fullyFaithful`中`preimageIso`得到同构：

```lean
import Mathlib.CategoryTheory.Yoneda
open CategoryTheory

example {C : Type*} [Category C] (X Y : C) (e : yoneda.obj X ≅ yoneda.obj Y) : X ≅ Y :=
  Yoneda.fullyFaithful.preimageIso e
```

它对应的态射$X \to Y$是`e.hom.app (op X) (𝟙 X)`。这就是@cor:yon-iso的证明中的态射$h$，即变换`e.hom`在$1_X$处的值，依据@cor:yon-hom。
:::
