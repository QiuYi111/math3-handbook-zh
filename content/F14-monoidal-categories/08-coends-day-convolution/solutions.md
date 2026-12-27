---
title: 答案与解法
---

## 自测

::: answer chk:cody-opening
1. 四．现在 $(x g, y) \sim (x, y)$，因此一个类是 $X$ 中带有 $Y$ 的一个元素的轨道，共有 $2 \cdot 2$ 个这样的类。
2. 我们有$(x, h) \sim (x h, 1)$，因此每个类都包含这样的数对。映射$(x, h) \mapsto x h$在各类上是常值，所以$(x, 1) \sim (x', 1)$给出$x = x'$。
3. 没有。结果是集合$W(c) \times F(c)$的不相交并。
:::

::: answer chk:cody-ends
1. $T(c, c)$的积与余积。无任何条件。
2. 函子$T$是一个集合$S$，它具有$G$的左作用和右作用，且两者可交换。两个映射$S \to \prod_{g \in G} S$分别是$s \mapsto (g s)_g$和$s \mapsto (s g)_g$。端是所有满足$g s = s g$的$s$构成的集合，其中$g$任意。
3. 对于“进入$S(b, b')$的态射由它与$w_a^{b, b'}$的复合决定”这一命题。正是这样，我们看到$u$是一个楔。
:::

::: answer chk:cody-co-yoneda
1. 不存在态射$1 \to 0$，因此这些对是$(1, p)$、$(1, q)$和$(1, r)$，且没有任何东西被等同。余端是$F(0)$。
2. 这一对$(1_a, h s)$。
3. 依规则1，该集合为$\int_x \mathsf{Set}(\mathcal{C}(x, a), S)$。依规则4，对于定义在$\mathcal{C}^{\mathrm{op}}$上、取值为$S$的常值函子，结果为$S$。因此，从余端到$S$的映射等同于从一个点到$S$的映射；依规则6，余端是一个点。
:::

::: answer chk:cody-tensor
1. 对于$w \in W(1)$和$x \in F(0)$，将第一组中的$(w f, x)$与第二组中的$(w, f x)$等同起来。
2. $\operatorname{tr}(g f) = 3 + 8 = 11$。矩阵$f g$的行为$(3, 4)$和$(6, 8)$，其迹为$3 + 8 = 11$。
3. 从矩阵单位到所有$h$，以及在$v_K(\delta_{ij}) = \delta_{ij} z$中。
:::

::: answer chk:cody-profunctors
1. 在 $\mathcal{C}$ 上的一个预层 $P$，以及一个函子 $Q \colon \mathcal{C} \to \mathsf{Set}$。它们的复合是集合 $P \otimes_{\mathcal{C}} Q$，忽略因子的顺序。
2. 一个带有左作用$G$和右作用$H$且两者可交换的集合。
3. 一。设$g \colon u \to v$，$q \in Q(x, u)$ 和$p \in P(v, 1)$。则$g q \otimes p = q \otimes p g$，所以经由$u$的路径与经由$v$的路径是同一个元素。
:::

::: answer chk:cody-karoubi
1. 条件是 $d \circ 1_A \circ d = 1_A$，左边是 $d$。
2. 我们有$r e = r s r = r$和$e s = s$，所以$r \colon (A, e) \to (B, 1)$和$s \colon (B, 1) \to (A, e)$是态射。它们的复合是$s r = e$和$r s = 1$，分别是两个对象的恒等态射。
3. 它同构于$\mathsf{B}G$，因为在群中$e^2 = e$给出$e = 1$。
:::

::: answer chk:cody-day
1. $(0, 3, 1, 6, 2)$.
2. $J$有一个元素，次数为$0$，而$\mathsf{y}(n)$有一个元素，次数为$n$。第4部分说明了$\mathsf{y}(m) * \mathsf{y}(n) \cong \mathsf{y}(m + n)$。对于幂级数来说是$t^m t^n = t^{m + n}$。
3. $2^n$。一个元素是 $U$ 的子集 $S$。
:::

::: answer chk:cody-universal
1. $3^4 = 81$，长度为$4$的词。
2. 对于“映射$j_x \otimes j_y$是余端的结构映射”这一命题。这给出了$\widehat\varphi$以及公理中对生成元的检验。它再次用于$L(V) \otimes L(W)$。
3. 两边$L(V) \otimes L(W)$和$L(V * W)$都在$V$和$W$中保持余极限，且每个预层都是可表预层的余极限。对于可表预层，结构映射由假设知是同构，因此对所有预层都是同构。单位是$\mathsf{y}(I)$。
:::

## 练习题

::: solution exr:cody-constant
对于$f \colon c \to c'$，映射$T(f, c)$是恒等映射，且$T(c', f) = D(f)$。因此余楔条件是$v_c = v_{c'} \circ D(f)$，而余楔是$D$下方的余锥。楔条件是$D(f) \circ w_c = w_{c'}$，而楔是$D$上方的锥。万有的那些分别是余极限和极限。
:::

::: solution exr:cody-end-hom
由@prop:kan-end-nat，终点是自然变换的集合$F \to G$。这些自然变换就是满足$f u(x) = v(f x)$的映射对$u \colon \{p, q, r\} \to \{1, 2, 3\}$和$v \colon \{s, t\} \to \{m, n\}$。先选取$v(s)$。在$v(s) = m$之上，$u(p), u(q)$有$2^2$种选择；在$v(s) = n$之上只有一种。对于$u(r)$，在$v(t) = m$之上有$2$种选择，而在$n$之上只有一种。总共有$(4 + 1)(2 + 1) = 15$个元素。
:::

::: solution exr:cody-cauchy-product
1. $(1, 3, 3, 4, 6, 3)$。验算：总和为$20 = 4 \cdot 5$。
2. $(0, 3)$ 给出 $1 \cdot 3$ 个元素，$(1, 2)$ 给出0个，$(2, 1)$ 给出 $1 \cdot 1$ 个。总共有 $4$ 个。
:::

::: solution exr:cody-idempotents
在四个映射中，交换不是幂等的。恒等映射和两个常值映射$k_1$和$k_2$是幂等的。因此，包络的对象有$(\ast, 1)$、$(\ast, k_1)$和$(\ast, k_2)$。由$k_i k_j = k_i$可知，$k_2 \colon (\ast, k_1) \to (\ast, k_2)$和反方向的$k_1$互为逆映射。包络等价于包含所有映射的集合$\{1, 2\}$和$\{1\}$的范畴，因为$k_1$经过一个点分裂。
:::

::: solution exr:cody-ring-tensor
从$T$到阿贝尔群$Z$的余楔是满足$v(m r \otimes n) = v(m \otimes r n)$的同态$v \colon M \otimes_{\mathbb{Z}} N \to Z$，其中$r$任意。这等价于一个平衡映射$M \times N \to Z$（@def:tnsm-balanced-map）。由@thm:tnsm-universal，它等价于同态$M \otimes_R N \to Z$。因此，$M \otimes_R N$连同商映射具有余端的万有性质。
:::

::: solution exr:cody-loops-group
1. 这里 $T(x', x) = F(x) \times \mathcal{C}(x', x)$。对于 $f \in G$ 和 $(s, l) \in X \times G$，余端将 $T(f, x)(s, l) = (s, l f)$ 与 $T(x', f)(s, l) = (f s, f l)$ 等同。设 $k = l f$。则 $(s, k) \sim (f s, f k f^{-1})$，且这些就是全部的等同。
2. 它是 $G$ 的共轭类的集合。对于 $S_3$，有 $3$。
3. 这个群是可交换的，因此$G$只作用于第一个因子。$X$上有$2$个轨道，因此共有$2 \cdot 2 = 4$个元素。
:::

::: solution exr:cody-matrices
从$A$到$B$的函子是形如$P(b, a)$的一组集合，没有附加条件，是一个有$B$行和$A$列的矩阵。其复合的元素为$\coprod_b Q(c, b) \times P(b, a)$，是集合的合取与析取的矩阵乘积。

设$P$有右伴随。将$P$与元素$a$对应的 profunctor $\mathsf{1} \to A$ 复合，由@prop:cody-representable它也有右伴随。与函子一样，左伴随可以复合，因此列$P(-, a)$是从$\mathsf{1}$到$B$且有右伴随的 profunctor。$B$ 的幂等元只有恒等元，所以由@prop:cody-cauchy，该列等于某个$b$的$B(-, b)$。因此每一列恰有一个只含一个元素的项，其余项都是空集：即$P \cong F_*$，其中$F$是一个映射。反之，每个$F_*$都有右伴随。
:::

::: solution exr:cody-projective
模块$R^n$是$e(R^n)$与$(1 - e)(R^n)$的直和。所以$e(R^n)$是投射且有限生成的。

态射$f \colon (R^m, d) \to (R^n, e)$满足$f = e f$，因此限制为一个映射$d(R^m) \to e(R^n)$。这是一个函子。它是忠实的，因为$f = f d$由它在$d(R^m)$上的值决定。它是满的：对于$h \colon d(R^m) \to e(R^n)$，映射$f(x) = h(d x)$满足$e f d = f$，并限制为$h$。由@thm:proj-equivalent，有限生成投射模是某个$R^n$的直和因子，因此是某个幂等元的像。现在用@thm:eqv-criterion。
:::

::: solution exr:cody-double-dual
由@prop:kan-end-nat及$U = V^*$的双射，自然变换为
$$ \int_V \operatorname{Hom}_K(V, \operatorname{Hom}_K(V^*, K)) \cong \int_V \operatorname{Hom}_K(V^*, V^*) . $$
空间的范畴是庞大的，但@prop:kan-end-nat的证明仍然成立，因为自然变换构成一个集合，我们接下来来说明这一点。右边部分由从函子$\operatorname{Hom}_K(-, K)$到自身的线性分量的自然变换组成。根据杨氏引理，该函子的每一个自然变换都是$g \mapsto t \circ g$，对应于一个线性映射$t \colon K \to K$和一个标量$t$，这些分量都是线性的。因此，这个集合是$K$。对于$t = 1$，我们有$V^*$的恒等变换。它对应于$v \mapsto (g \mapsto g(v))$，即@thm:fnt-double-dual的映射。其余的都是它的倍数。
:::

::: solution exr:cody-unit
$$ \begin{aligned} (J * F)(c) &= \int^{a, b} \mathcal{A}(a \otimes b, c) \times \mathcal{A}(I, a) \times F(b) \cong \int^b \Bigl( \int^a \mathcal{A}(a \otimes b, c) \times \mathcal{A}(I, a) \Bigr) \times F(b) \\ &\cong \int^b \mathcal{A}(I \otimes b, c) \times F(b) \cong \int^b \mathcal{A}(b, c) \times F(b) \cong F(c) . \end{aligned} $$
步骤是规则2结合规则3，规则4以形式@eq:cody-co-yoneda-presheaf表示预层$a \mapsto \mathcal{A}(a \otimes b, c)$，规则5用于同构$\lambda_b$，以及规则4。对于$c = I \otimes b$，元素$1_I * x$是$(1_{I \otimes b}, 1_I, x)$的类。它映射到$(1_{I \otimes b}, x)$，然后到$(\lambda_b^{-1}, x)$，再映射到$\lambda_b^{-1} x$。
:::

::: solution exr:cody-compute
包`species`中的函数`Coend`用一个列表实现这一操作，该列表为每一对元素保存一个父节点。第一个例子有$3$个类，只有一个箭头的例子有$2$个类。该规则变为$(g^{-1} x, y) \sim (x, g y)$，因此$(x, y) \sim (g x, g y)$，这些类是$S_4$在子集对上的轨道。共有$3$个，每个对应交集大小为$2$$1$$0$中的一种。
:::

::: solution exr:cody-lean
```lean
import Mathlib.CategoryTheory.Types.Basic
open CategoryTheory

example {C : Type*} [Category C] (F : C ⥤ Type*) (a : C) {Z : Type*}
    (v : ∀ x, (x ⟶ a) → F.obj x → Z)
    (hv : ∀ x y (g : x ⟶ y) (h : y ⟶ a) (s : F.obj x),
      v x (g ≫ h) s = v y h (F.map g s)) :
    ∃! u : F.obj a → Z, ∀ x (h : x ⟶ a) (s : F.obj x),
      u (F.map h s) = v x h s := by
  refine ⟨v a (𝟙 a), fun x h s => ?_, fun u hu => funext fun s => ?_⟩
  · simpa using (hv x a h (𝟙 a) s).symm
  · simpa using hu a (𝟙 a) s
```

匿名构造函数的第一部分是$u = v_{a, 1}$。第二部分和第三部分是@thm:cody-co-yoneda证明中的存在性与唯一性。
:::

::: solution exr:cody-rooted-trees
1. 设$r$是以$U$为根的有根树的根。移除$r$及其边。剩下的部分分裂为若干连通部分，每个部分中与$r$相连的顶点成为根。这样得到$U \setminus \{r\}$上的一个森林。反之，将一个新点$r$与该森林的所有根相连。这两个步骤互为逆过程，并且保持标签的变化。由@eq:cody-species，一个$\{r\}$和$U \setminus \{r\}$上的一个森林是$(X * E(T))(U)$的一个元素。
2. 第一部分给出$t_n = n f_{n - 1}$。对于$n \ge 1$，观察包含点$n$的森林块。如果它有$k$个点，则有$\binom{n - 1}{k - 1}$种选择。所以
$$ f_n = \sum_{k = 1}^{n} \binom{n - 1}{k - 1} \, t_k \, f_{n - k} , \qquad f_0 = 1 . $$
这得到$t_1 = 1$和$f_1 = 1$。然后得到$t_2 = 2$和$f_2 = 1 + 2 = 3$。接着得到$t_3 = 9$和$f_3 = 3 + 2 \cdot 2 \cdot 1 + 9 = 16$。最后得到$t_4 = 4 \cdot 16 = 64$。
:::

::: solution exr:cody-morita
令$P = \Phi(R)$。对于$r \in R$，左乘$l_r \colon R \to R$是右模映射，而$r p = \Phi(l_r)(p)$使$P$成为双模。对于$m \in M$，令$h_m \colon R \to M$，$r \mapsto m r$。映射
$$ \theta_M \colon M \otimes_R P \to \Phi(M) , \qquad m \otimes p \mapsto \Phi(h_m)(p) , $$
是良定的，因为$h_{m r} = h_m \circ l_r$，且它对$M$是自然的。这是@prop:cody-tensor-hom的推广的加法形式。它对$M = R$是同构。两边都保持直和与余核，$\Phi$因为它是等价。每个$M$都是自由模之间某个映射的余核，因此$\theta_M$对每个$M$都是同构。同理，$\Psi \cong - \otimes_S Q$，其中$Q = \Psi(S)$。

现在$M \cong \Psi(\Phi(M)) \cong M \otimes_R (P \otimes_S Q)$，且对$M$是自然的。对于$M = R$，这是右模的同构$R \cong P \otimes_S Q$。它对映射$l_r$是自然的，因此是双模的同构。另一个同构由$\Phi \circ \Psi$得到。
:::

::: solution exr:cody-graded-hom
1. 一个映射$V * W \to Z$是若干个映射$V_a \otimes W_b \to Z_{a b}$的集合，对所有$a$和$b$而言。所以
$$ \operatorname{Hom}(V * W, Z) = \prod_{a, b} \operatorname{Hom}(V_a \otimes W_b, Z_{a b}) \cong \prod_a \operatorname{Hom} \Bigl( V_a, \prod_b \operatorname{Hom}(W_b, Z_{a b}) \Bigr) . $$
因此$[W, Z]_a = \prod_b \operatorname{Hom}(W_b, Z_{a b})$。对于另一边，固定$V$。$V * -$的右伴随在次数$b$处具有分量$\prod_a \operatorname{Hom}(V_a, Z_{a b})$。
2. 对于有限群，乘积是直和。对于有限维 $\operatorname{Hom}(W_b, Z_{a b}) \cong Z_{a b} \otimes W_b^*$（@thm:hadj-dual-tensor）。设 $c = a b$ 和 $d = b^{-1}$。则 $c d = a$ 和 $W_b^* = (W^{\vee})_d$，所以对 $b$ 的和为 $(Z * W^{\vee})_a$。
:::

::: hint exr:cody-monoidal-adjunction
伴随是@prop:cody-tensor-hom，且$\widehat{F}$是强单子函子。由@thm:mnct-adjoint，强单子函子的右伴随是松单子函子，且单位和余单位都是单子的。为求结构映射，按该处定义依次消化$u * v$、$u \colon F(a) \to Z$和$v \colon F(b) \to Z'$。结果是
$$ N(Z) * N(Z') \to N(Z \otimes Z') , \qquad u * v \mapsto (u \otimes v) \circ \varphi_{a, b}^{-1} , $$
单位$J \to N(I)$将$1_I$映射到$\varphi_0^{-1}$。你也可以像在@thm:cody-day中一样，通过生成元来验证这些公式的公理。
:::
