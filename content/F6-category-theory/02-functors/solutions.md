---
title: 答案与解法
---

## 自我检测

::: answer chk:fnt-functors
1. 群 $\{\pm 1\}$是阿贝尔群，因此它等于自身的阿贝尔化。群 $S_3$的交换子子群是 $A_3$，所以该函子给出将对换的陪集映射到 $-1$的映射 $S_3/A_3 \to \{\pm 1\}$。这是一个同构。
2. 映射 $n \mapsto 3n$是$(\mathbb{Z}, +)$的同态，因此它将单位元$0$映射到$0$，并将复合$m + n$映射到$3m + 3n$。它是函子。映射 $n \mapsto n + 1$将单位元$0$映射到$1$，这不是单位元，所以它不是函子。
3. 圆和八字形都是路径连通的，因此$\pi_0$将它们都映射到具有$1$个元素的集合。两个不相交的圆有$2$个路径分量。具有$1$和$2$个元素的集合不相互同构，所以由@prop:fnt-preserves-iso可知，这两个空间不互为同胚。
:::

::: answer chk:fnt-contravariant
1. $T$的矩阵是由行向量$(0, -1)$和$(1, 0)$构成的矩阵。$T'$在对偶基中的矩阵是其转置，其行向量为$(0, 1)$和$(-1, 0)$。因此$T'$是另一个方向上的九十度旋转。
2. $f^{-1}(3\mathbb{Z}) = \{n : 2n \in 3\mathbb{Z}\} = 3\mathbb{Z}$，因为$3$整除$2n$当且仅当$3$整除$n$。直接像为$f(3\mathbb{Z}) = 6\mathbb{Z}$。
3. 一个映射$h \colon \{0, 1\} \to Y$是有序对$(h(0), h(1))$，因此$\operatorname{Hom}(\{0, 1\}, Y)$与$Y \times Y$之间是一一对应的关系。映射$h \mapsto g \circ h$变为$(y_0, y_1) \mapsto (g(y_0), g(y_1))$。
:::

::: answer chk:fnt-full-faithful
1. 它是忠实的：两个具有相同加法映射的环同态是相等的。它不是满射的：$n \mapsto 2n$是阿贝尔群的同态$\mathbb{Z} \to \mathbb{Z}$，但它不是环同态，因为它将$1$映射到$2$。
2. 在序关系范畴中，任意两个对象之间至多存在一个态射。从至多包含一个元素的集合出发的映射总是单射的。
3. 不对。$S_3$的阿贝尔化是$S_3/A_3$。$S_3$的恒等映射与由$(1\,2)$进行的共轭是不同的同态$S_3 \to S_3$，且两者都诱导出$S_3/A_3$上的恒等映射，因为$g$的共轭在交换子子群意义下同余于$g$。
:::

::: answer chk:fnt-actions
1. 两个函子都将一个对象映射到集合$G$。对于左乘法，元素$g$映射到映射$x \mapsto gx$。对于共轭，它映射到映射$x \mapsto g x g^{-1}$。
2. 一个集合$X$配备一个映射$s \colon X \to X$，使得$s \circ s = 1_X$成立，即一个带有对合的集合。
3. 包含关系 $\{0, 1, 2\} \to \{0, 1, 2, 3, 4, 5\}$。
:::

::: answer chk:fnt-natural
1. 上路径是 $\mathcal{P}(f)(\eta_{\{1, 2\}}(1)) = f(\{1\}) = \{a\}$。下路径是 $\eta_{\{a\}}(f(1)) = \{a\}$。两条路径一致。
2. 是的，两者都成立。恒等映射给出$f \circ 1_X = 1_Y \circ f$。对于映射$t_X \colon X \to \{\ast\}$，常值函子将$f$映射到$\{\ast\}$的恒等映射，且$t_Y \circ f = t_X$，因为两者都是映射到一个元素集合的映射。
3. 矩阵的行列式是$2 - 1 = 1$，而$f(1) = 1$。先化简元素，得到同一矩阵在$\mathbb{Z}/5$上的表示，其行列式为$2 \cdot 1 - 1 \cdot 1 = 1$。两条路径都得到$1 \in (\mathbb{Z}/5)^{\times}$。
:::

::: answer chk:fnt-functor-categories
1. 对象是一个集合$X$，带有一个对合$s$，如@chk:fnt-actions所示。从$(X, s)$到$(Y, t)$的态射是一个映射$a \colon X \to Y$，满足$a \circ s = t \circ a$。
2. 当且仅当$a_0$和$a_1$都是双射，依据@thm:fnt-componentwise-iso。
3. $(H\alpha)_X = H(\alpha_X) \colon HF(X) \to HG(X)$. 对于 $f \colon X \to Y$，将 $H$ 应用于 $\alpha$ 的平方：$HG(f) \circ H(\alpha_X) = H(G(f) \circ \alpha_X) = H(\alpha_Y \circ F(f)) = H(\alpha_Y) \circ HF(f)$。
:::

::: answer chk:fnt-cat
1. 一个函子$\mathsf{2} \to \mathsf{2}$是$\{0 \le 1\}$的单调映射，依据@exr:fnt-monotone。存在$3$：两个常量映射和恒等映射。交换$0$与$1$的映射不是单调的。只有恒等映射是$\mathsf{Cat}$的同构。
2. $\operatorname{Hom}(f, g)(h) = 1_{\mathbb{N}} \circ h \circ f$，映射$\{0\} \to \mathbb{N}$具有$0 \mapsto h(1) = 6$。
3. 是的，一对映射$f \colon X \to X'$和$g \colon Y \to Y'$映射到$f \times g \colon X \times Y \to X' \times Y'$、$(x, y) \mapsto (f(x), g(y))$。由于该映射作用于每个坐标，因此法则成立。
:::

## 练习题

::: solution exr:fnt-forget-faithful
两个同态若具有相同的底层映射，则它们相等，因此$U$是忠实的。它不是满的：$\mathbb{Z}/2$中交换$0$与$1$的映射不是同态，因为它不保持$0$。两个不同的群可以有相同的底层集合：$\mathbb{Z}/4$和$\mathbb{Z}/2 \times \mathbb{Z}/2$都可以定义在集合$\{0, 1, 2, 3\}$上。所以$U$在对象上不是单射。
:::

::: solution exr:fnt-monotone
一个函子$F \colon P \to Q$是元素上的映射，对于$x \le y$，它给出一个态射$F(x) \to F(y)$，即$F(x) \le F(y)$。因此$F$是单调的。反过来，一个单调映射将每个态射$x \le y$映射到唯一的态射$F(x) \le F(y)$。法则成立，因为$Q$在两个对象之间至多有一个态射。该函子是满的，当且仅当$F(x) \le F(y)$蕴含$x \le y$。
:::

::: solution exr:fnt-mod-two
同态 $f \colon A \to B$将 $2a$映射到 $2f(a)$，因此得到 $f(2A) \subseteq 2B$，且 $f$诱导出 $\bar f \colon A/2A \to B/2B$，$a + 2A \mapsto f(a) + 2B$。单位同态诱导单位，且 $\overline{g \circ f} = \bar g \circ \bar f$，因为两者都将 $a + 2A$映射到 $g(f(a)) + 2C$。函子将 $\mathbb{Z}$映射到 $\mathbb{Z}/2$。在 $\mathbb{Z}/6$中，$2A = \{0, 2, 4\}$，所以商结构是 $\mathbb{Z}/2$。在 $\mathbb{Z}/2 \times \mathbb{Z}/4$中，$2A = \{0\} \times \{0, 2\}$，所以商结构是 $\mathbb{Z}/2 \times \mathbb{Z}/2$。
:::

::: solution exr:fnt-identity-constant
身份函子将 $1_X$ 映到 $1_X$，并将 $g \circ f$ 映到 $g \circ f$。常值函子将每个对象映到 $D$，将每个态射映到 $1_D$。然后 $1_X \mapsto 1_D$，且 $g \circ f \mapsto 1_D = 1_D \circ 1_D$。它忠实当且仅当每个 $\operatorname{Hom}(X, Y)$ 从 $\mathcal{C}$ 出发有至多一个元素，因为所有 $\operatorname{Hom}(X, Y)$ 都映到 $1_D$。所以它忠实当且仅当 $\mathcal{C}$ 是一个偏序集。
:::

::: solution exr:fnt-split-mono
若$r \circ m = 1$，则$F(r) \circ F(m) = F(1) = 1$，所以$F(m)$是分裂单射。现在设$F$是满且忠实的，并设$F(f) \colon F(X) \to F(Y)$有逆$h$。由于$F$是满的，存在$g \colon Y \to X$使得$h = F(g)$。于是$F(g \circ f) = h \circ F(f) = 1 = F(1_X)$，又因为$F$是忠实的，所以$g \circ f = 1_X$。同样地，$f \circ g = 1_Y$。因此$f$是同构。
:::

::: solution exr:fnt-pi0
记$[x]$为$x$所在的路径分量。若$[x] = [x']$，则存在一条从$x$到$x'$的路径$p$，且$f \circ p$是一条从$f(x)$到$f(x')$的路径。因此$\pi_0(f)([x]) = [f(x)]$是良定义的。于是$\pi_0(1_X)[x] = [x]$和$\pi_0(g \circ f)[x] = [g(f(x))] = \pi_0(g)(\pi_0(f)[x])$。

平面是路径连通的，所以$\pi_0(\mathbb{R}^2)$有$1$个元素。设$L = \{\ell = 0\}$是由$\ell(x, y) = ax + by + c$给出的直线，其中$(a, b) \neq (0, 0)$。两个半平面$\{\ell > 0\}$和$\{\ell < 0\}$都是凸的，因此是路径连通的。若有一条从其中一个半平面到另一个半平面的路径，就会得到一个连续函数$\ell \circ p$，它改变符号却没有零点，这与介值定理矛盾。所以$\pi_0(\mathbb{R}^2 \setminus L)$有$2$个元素，由@prop:fnt-preserves-iso可知这两个空间不同胚。
:::

::: solution exr:fnt-discrete
$\mathcal{I}$的唯一态射是恒等态射，且$1_i$的平行四边形是$\alpha_i \circ 1 = 1 \circ \alpha_i$。因此，每一个族都是自然的。在例子中，有$3^2 = 9$个映射$\{0, 1\} \to \{0, 1, 2\}$和$2^1 = 2$个映射$\{0\} \to \{0, 1\}$，所以有$9 \cdot 2 = 18$个自然变换。
:::

::: solution exr:fnt-singleton
对于$f \colon X \to Y$和$x \in X$，有$\mathcal{P}(f)(\eta_X(x)) = f(\{x\}) = \{f(x)\} = \eta_Y(f(x))$。若存在自然变换$\mathcal{P} \Rightarrow 1_{\mathsf{Set}}$，它就会有一个分量$\mathcal{P}(\varnothing) \to \varnothing$。但$\mathcal{P}(\varnothing) = \{\varnothing\}$只有一个元素，而不存在从单元素集合到空集的映射。因此，连一组映射都不存在，更谈不上自然的映射族。
:::

::: solution exr:fnt-ab-full
阿贝尔群之间的同态在$\mathsf{Ab}$中和在$\mathsf{Grp}$中是一样的，因此每个同态集上的包含映射都是双射：它是满且忠实的。同理，$\mathsf{CRing} \to \mathsf{Ring}$也是满且忠实的。由@chk:fnt-full-faithful，遗忘函子$\mathsf{Ring} \to \mathsf{Ab}$是忠实的但不是满的。
:::

::: solution exr:fnt-count-nats
1. 这里$G(u)$是恒等映射，因此条件是$a_0 = a_1 \circ u$。$4$中的$a_1 \colon \{0, 1\} \to \{0, 1\}$每个都恰好对应一个$a_0$。按所列顺序：$a_1 = (0, 1)$对应$a_0 = (0, 0, 1)$；$a_1 = (1, 0)$对应$a_0 = (1, 1, 0)$；$a_1 = (0, 0)$对应$a_0 = (0, 0, 0)$；$a_1 = (1, 1)$对应$a_0 = (1, 1, 1)$。所以共有$4$个。
2. 条件是：对$x = 0, 1, 2$，有$u(a_0(x)) = a_1(u(x))$。所以$a_0(x)$必须属于$u^{-1}(a_1(u(x)))$，并且$u^{-1}(0) = \{0, 1\}$有$2$个元素，$u^{-1}(1) = \{2\}$有$1$个。对于$a_1 = (0, 1)$：$a_0$的选择有$2 \cdot 2 \cdot 1 = 4$种。对于$a_1 = (0, 0)$：$2 \cdot 2 \cdot 2 = 8$。对于$a_1 = (1, 1)$：$1$。对于$a_1 = (1, 0)$：$1 \cdot 1 \cdot 2 = 2$。总数是$4 + 8 + 1 + 2 = 15$。
3. 包的测试`TestSetNats`会将两个函子作为类型`SetFunctor`的值构建，并验证`SetNats(F, F)`是$15$且`SetNats(F, G)`是$4$。
:::

::: solution exr:fnt-lean-iso
把左边改写成某个复合映射的像，消去这个复合映射，再用函子的恒等律：

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map f ≫ F.map (inv f) = 𝟙 (F.obj X) := by
  rw [← F.map_comp, IsIso.hom_inv_id, F.map_id]

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map (inv f) ≫ F.map f = 𝟙 (F.obj Y) := by
  rw [← F.map_comp, IsIso.inv_hom_id, F.map_id]
```

按本书的记号，第一个命题是$F(f^{-1}) \circ F(f) = 1_{F(X)}$。两个命题合起来说明：$F(f^{-1})$是$F(f)$的逆，这正是@prop:fnt-preserves-iso。
:::

::: solution exr:fnt-no-dual-fields
多项式$x^2 - 1$在$K$中至多有$2$个根$1$和$-1$。因此，$K$中至多有$3$个元素是$0$或具有平方$1$，且元素个数超过$3$的域中必存在一个元素$c$，它满足$c \neq 0$和$c^2 \neq 1$。取$V = W = K$和$T(x) = cx$，得到一个同构。则$T'(\psi) = c\psi$，自然性给出$\theta_V(v) = T'(\theta_V(Tv)) = c^2 \theta_V(v)$。所以$(c^2 - 1)\theta_V(v) = 0$，且$\theta_V = 0$，矛盾。通过$K$的大小可得到$c$。在$\mathbb{F}_2$和$\mathbb{F}_3$中，每一个非零元素$c$都有$c^2 = 1$，此论证失效。
:::

::: solution exr:fnt-mono-components
设$\beta, \gamma \colon H \Rightarrow F$，且$\alpha \circ \beta = \alpha \circ \gamma$。垂直复合按分量计算，因此对每个$X$都有$\alpha_X \circ \beta_X = \alpha_X \circ \gamma_X$。由于$\alpha_X$是单态射，故$\beta_X = \gamma_X$，从而$\beta = \gamma$。对偶地，若每个$\alpha_X$都是满态射，则由$\beta \circ \alpha = \gamma \circ \alpha$可得$\beta_X \circ \alpha_X = \gamma_X \circ \alpha_X$，因此$\beta_X = \gamma_X$，并且$\alpha$是$[\mathcal{C}, \mathcal{D}]$中的满态射。
:::

::: solution exr:fnt-whiskering
1. $(K\alpha \circ \beta F)_X = K(\alpha_X) \circ \beta_{F(X)} = (\beta \ast \alpha)_X$。$\beta$的关于$\mathcal{D}$中态射$\alpha_X \colon F(X) \to G(X)$的自然性方块给出$K(\alpha_X) \circ \beta_{F(X)} = \beta_{G(X)} \circ H(\alpha_X)$，它等于$(\beta G \circ H\alpha)_X$。
2. 由@chk:fnt-functor-categories可知，$K\alpha$是自然的。$\beta F$是自然的，因为它在$f$上的方块就是$\beta$在$F(f)$上的方块。自然变换的垂直复合是自然的，所以$\beta \ast \alpha$是自然的。
3. 使用@thm:fnt-interchange的记号。由第1部分，且因为$K(\beta_X \circ \alpha_X) = K(\beta_X) \circ K(\alpha_X)$，左边等于$K\beta \circ K\alpha \circ \delta F \circ \gamma F$。再用一次第1部分，右边等于$(K\beta \circ \delta G) \circ (J\alpha \circ \gamma F)$。对$\delta$和$\alpha$应用第1部分，得到$K\alpha \circ \delta F = \delta G \circ J\alpha$，因为二者都是$\delta \ast \alpha$。因此两边相等。
:::

::: solution exr:fnt-transpose-inverse
1. 对于$A$，其行$(a, b)$和$(c, d)$，有$\det A = ad - bc$。环同态$f$给出$f(ad - bc) = f(a) f(d) - f(b) f(c) = \det f(A)$。
2. 记$\sigma_R(A) = (A^{\mathsf T})^{-1}$。则$\sigma_R(AB) = (B^{\mathsf T} A^{\mathsf T})^{-1} = (A^{\mathsf T})^{-1} (B^{\mathsf T})^{-1} = \sigma_R(A) \sigma_R(B)$，所以$\sigma_R$是同态；又$\sigma_R \circ \sigma_R$是恒等映射，因此它是同构。用环同态$f$作用于各项，它与转置可交换；又由$f(A) f(A^{-1}) = f(A A^{-1}) = 1$，它与求逆可交换。所以$f(\sigma_R(A)) = \sigma_S(f(A))$，这正是自然性。
3. 设$A$的前两行是$(1, 1)$和$(0, 1)$，$B$的前两行是$(1, 0)$和$(1, 1)$，当$n > 2$时用单位矩阵补全。那么$AB$的前两行是$(2, 1)$和$(1, 1)$，$BA$的前两行是$(1, 1)$和$(1, 2)$。由于在$R$中$1 \neq 0$，所以$AB \neq BA$，同时$A^{\mathsf T} B^{\mathsf T} = (BA)^{\mathsf T} \neq (AB)^{\mathsf T}$。因此$A \mapsto A^{\mathsf T}$不保持乘积。
:::

::: solution exr:fnt-identity-nats
1. 每一个$a \mapsto na$都是阿贝尔群的同态，且$f(na) = n f(a)$对每一个同态$f$成立。
2. 设 $n = \alpha_{\mathbb{Z}}(1)$。对于 $a \in A$，令 $h_a \colon \mathbb{Z} \to A$为具有 $h_a(1) = a$的同态。$h_a$的自然性给出 $\alpha_A(a) = \alpha_A(h_a(1)) = h_a(\alpha_{\mathbb{Z}}(1)) = h_a(n) = na$。
3. 用同样的论证，取$h_g \colon \mathbb{Z} \to G$（$1 \mapsto g$），得到$\alpha_G(g) = g^n$。当$n \ge 2$时，$(ab)^n = ab\,ab \cdots ab$和$a^n b^n$是自由群（生成元为$a$和$b$）中不同的约化字。当$n \le -1$时，约化字$(ab)^n = (b^{-1} a^{-1})^{-n}$以$b^{-1}$开头，而$a^n b^n$以$a^{-1}$开头。所以只有$n = 0$和$n = 1$能给出对每个群都成立的同态，并且二者都给出自然变换。在$S_3$中，每个元素的阶是$1$、$2$或$3$，所以$g^n$只依赖于$n$模$6$的余数。这个映射是$S_3$的同态，当且仅当$n \equiv 0$且$n \equiv 1$（模$6$）。例如，当$n = 2$时，对阶为$3$的$st$，取两个对换$s$、$t$，就有$(st)^2 \neq 1 = s^2 t^2$。
:::

::: solution exr:fnt-character-dual
1. 同态$\varphi \colon A \to B$给出$\widehat{\varphi} \colon \widehat{B} \to \widehat{A}$，$\chi \mapsto \chi \circ \varphi$。它对点态加法是同态，$\widehat{1_A}$是恒等映射，并且$\widehat{\psi \circ \varphi} = \widehat{\varphi} \circ \widehat{\psi}$，这与对偶空间的情形相同。群$\widehat{A}$是有限的：一个特征由它在一组有限生成元上的取值决定，而每个取值都落在有限群$\frac{1}{|A|}\mathbb{Z}/\mathbb{Z}$中。
2. $\kappa_A(a)(\chi) = \chi(a)$。每个 $\kappa_A$ 是一个同态。对于 $\varphi \colon A \to B$，双帽将 $\Phi$ 映射到 $\Phi \circ \widehat{\varphi}$，而 $\kappa_A(a) \circ \widehat{\varphi}$ 将 $\chi$ 映射到 $\chi(\varphi(a)) = \kappa_B(\varphi(a))(\chi)$。这是自然性。对于 $A = \mathbb{Z}/n$，一个特征被 $\chi(1)$ 固定，这可以是 $\frac{1}{n}\mathbb{Z}/\mathbb{Z}$ 中的任意元素，因此是 $\widehat{A} \cong \mathbb{Z}/n$。根据 A3 第8章，有限阿贝尔群是循环群的积，而有限积的帽是各帽的积。因此得到 $|\widehat{A}| = |A|$ 和 $|\widehat{\widehat{A}}| = |A|$。若 $a \neq 0$，一个循环因子中 $a$ 有非零坐标，则给出 $\chi$ 与 $\chi(a) \neq 0$。因此 $\kappa_A$ 是单射，也是双射。
3. 假设$\theta_A \colon A \to \widehat{A}$是同构，并且对每个同构$\varphi$都有$\widehat{\varphi} \circ \theta_B \circ \varphi = \theta_A$。取$A = B = \mathbb{Z}/5$和$\varphi(x) = 2x$。则$\widehat{\varphi}(\chi) = 2\chi$，且$\theta_A(x) = 2\,\theta_A(2x) = 4\,\theta_A(x)$。所以$3\,\theta_A(x) = 0$。$\widehat{\mathbb{Z}/5}$中的每个元素的阶为$1$或$5$，因此$\theta_A(x) = 0$，矛盾。
:::

::: solution exr:fnt-center-category
1. 恒等变换在中心里，两个中心元素的垂直复合仍在中心，因此中心构成一个幺半群。设$\alpha$和$\beta$在中心里，记$1$为$1_{\mathcal{C}}$的恒等变换。由@def:fnt-horizontal的分量可得$\alpha \ast 1 = \alpha = 1 \ast \alpha$。现在令@thm:fnt-interchange中的所有函子都等于$1_{\mathcal{C}}$。则$\alpha \circ \beta = (\alpha \circ 1) \ast (1 \circ \beta) = (\alpha \ast 1) \circ (1 \ast \beta) = \alpha \ast \beta$，同理可得$\beta \circ \alpha = (1 \circ \alpha) \ast (\beta \circ 1) = (1 \ast \beta) \circ (\alpha \ast 1) = \alpha \ast \beta$。因此$\alpha \circ \beta = \beta \circ \alpha$。
2. 从$\mathsf{B}G$的恒等函子到自身的自然变换，是某个元素$c$，对所有$g \in G$满足$g c = c g$，由@ex:fnt-horizontal得出。这些元素是$G$的中心元素，其复合即为乘积。
3. 对于$r \in R$，乘以$r$在每个模上是$R$-线性的，因为$R$是可交换的，并且它与每一个$R$-线性映射相容。因此，它位于中心。反之，设$\alpha$在中心且$r = \alpha_R(1)$。对于$m \in M$，映射$h_m \colon R \to M$$s \mapsto sm$是$R$-线性的，自然性给出$\alpha_M(m) = h_m(\alpha_R(1)) = rm$。不同的$r$对应于$R$上的不同映射。因此，中心与$R$之间存在双射。
:::
