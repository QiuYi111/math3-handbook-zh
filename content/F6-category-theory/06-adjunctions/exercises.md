---
title: 练习
---

::: exercise exr:adj-free-abelian-counit {level=1}
让$F \colon \mathsf{Set} \to \mathsf{Ab}$将$S$映射到$\mathbb{Z}^{(S)}$，它是遗忘函子$U$的左伴随。在$S = \{a, b\}$处描述单位。对于$A = \mathbb{Z}/3$，描述余单位$\varepsilon_A \colon \mathbb{Z}^{(U(A))} \to A$，计算它在$2 e_1 + e_2$上的作用，并证明它是满射但不是单射。
:::

::: exercise exr:adj-coproduct-count {level=1}
设$X$、$Y$、$Z$是集合，分别有$2$、$1$、$3$个元素。数出映射$X \sqcup Y \to Z$的个数，以及映射对$X \to Z$和$Y \to Z$的个数。数出映射$Z \to X \times Y$的个数，以及映射对$Z \to X$和$Z \to Y$的个数。是@sec:adj-gallery中的哪些伴随关系解释了这两个等式？
:::

::: exercise exr:adj-floor {level=1}
利用$i \dashv \lfloor - \rfloor$中$\mathbb{Z}$与$\mathbb{R}$之间的伽罗瓦连接，证明对$n \in \mathbb{Z}$有$\lfloor r + n \rfloor = \lfloor r \rfloor + n$，且对每个整数$m \ge 1$有$\lfloor \lfloor r \rfloor / m \rfloor = \lfloor r/m \rfloor$。提示：证明整数$k$不超过左边当且仅当它不超过右边。
:::

::: exercise exr:adj-dihedral {level=1}
设$D_4$为阶为$8$的二面体群，包含旋转$r$（阶为$4$）和一个反射$s$。计算$D_4^{\mathrm{ab}}$，并利用@prop:adj-abelianization计算从$D_4$到乘法群$\mathbb{C}^{\times}$的同态个数。
:::

::: exercise exr:adj-group-ring {level=2}
设$G$是一个群，$R$是一个环。证明环同态$h \colon \mathbb{Z}[G] \to R$限制为从$G$到$R^{\times}$的群同态$g \mapsto h(e_g)$，且每一个群同态$G \to R^{\times}$都恰好对应一个$h$。证明这种对应是自然的，因此有$\mathbb{Z}[-] \dashv (-)^{\times}$。描述单位元和余单位元。
:::

::: exercise exr:adj-pi0 {level=2}
设$X$是一个局部路径连通空间，设$\pi_0(X)$是其路径连通分支的集合。

1. 证明$X$的每个路径连通分支都是开的，并且从$X$到离散空间的映射连续当且仅当它在每个路径连通分支上是常数。
2. 推出$\mathsf{Top}(X, D(S)) \cong \mathsf{Set}(\pi_0(X), S)$，它关于$X$和$S$自然，因此$\pi_0$是$D$在局部路径连通空间上的左伴随。
3. 证明这对$X = \mathbb{Q}$不成立：它的路径连通分支都是单点，但并非每个映射$\mathbb{Q} \to \{0, 1\}$都连续。
:::

::: exercise exr:adj-fractions {level=2}
设$\mathsf{Dom}_1$是整环的范畴，其中的环同态都是单射；设$\mathsf{Field}$是域的范畴，它是$\mathsf{Dom}_1$的全子范畴。利用A4中的@thm:idom-universal，证明分式域是包含函子的左伴随，其单位是$a \mapsto a/1$。$\mathsf{Field}$在$\mathsf{Dom}_1$中是反射的吗？描述$\operatorname{Frac}$在态射$\mathbb{Z} \to \mathbb{Z}[i]$上的作用。
:::

::: exercise exr:adj-ring-forgetful {level=2}
证明遗忘函子$\mathsf{Ring} \to \mathsf{Set}$没有右伴随，遗忘函子$\mathsf{Ab} \to \mathsf{Set}$也没有右伴随。用两种方法证明包含函子$\mathsf{Ab} \to \mathsf{Grp}$保持积与等化子：依据@thm:adj-preserves-limits以及通过直接计算。
:::

::: exercise exr:adj-mono {level=2}
设$F \dashv G$，其中$G \colon \mathcal{D} \to \mathcal{C}$。由@eq:adj-natural直接证明$G$把单态射送到单态射。推出$\mathsf{Grp}$中的每个单态射都是单射。给出一个不保持单射的左伴随的例子。
:::

::: exercise exr:adj-two-origins {level=2}
计算G1中双原点直线的Hausdorff反射（@prop:adj-hausdorff，@prop:spq-two-origins）。计算赋予余有限拓扑的$\mathbb{R}$的Hausdorff反射。
:::

::: exercise exr:adj-representable {level=3}
设$G \colon \mathcal{D} \to \mathcal{C}$是两个局部小范畴之间的函子。证明$G$有左伴随，当且仅当对$\mathcal{C}$的每个对象$X$，函子$\mathcal{C}(X, G(-)) \colon \mathcal{D} \to \mathsf{Set}$是可表示的。证明这个函子（@def:yon-universal-element）的一个泛元素是从$X$到$G$的泛箭头。
:::

::: exercise exr:adj-polarity {level=3}
设$R \subseteq X \times Y$为一个关系。对$A \subseteq X$和$B \subseteq Y$定义
$$ A' = \{ y : (a, y) \in R \text{ for all } a \in A \} , \qquad B' = \{ x : (x, b) \in R \text{ for all } b \in B \} . $$

1. 证明$A \subseteq B'$当且仅当$B \subseteq A'$，因此这两个映射在$\mathcal{P}(X)$和$\mathcal{P}(Y)^{\mathrm{op}}$之间构成一个伽罗瓦连接。
2. 证明闭集$A = A''$构成一个完备格，并且它与闭集$B = B''$所构成的格反同构。
3. 当$x$整除$y$时，取$X = Y = \{1, 2, 3, 4, 6, 12\}$和$(x, y) \in R$。对$A = \{2, 3\}$和$A = \{4\}$分别计算$A'$和$A''$，并描述所有闭集。
:::

::: exercise exr:adj-faithful {level=3}
设$F \dashv G$，余单位为$\varepsilon$。证明$G$是忠实的当且仅当每个$\varepsilon_Y$是满态射。写出$F$及其单位的对偶命题。在集合与空间之间的伴随$D \dashv U$上检验这个命题。
:::

::: exercise exr:adj-reflective-limits {level=3}
设$\mathcal{A}$是$\mathcal{C}$的反射子范畴，反射为$R$，包含为$I$。

1. 设$D$是$\mathcal{A}$中的图，使得$I \circ D$在$\mathcal{C}$中有极限$(L, p)$。证明$\eta_L$是同构，因此$L$同构于$\mathcal{A}$中的对象，并且$\mathcal{A}$有极限$D$。
2. 证明：如果$I \circ D$在$\mathcal{C}$中有余极限$S$，那么$R(S)$是$D$在$\mathcal{A}$中的余极限。
3. 推出$\mathsf{CHaus}$是完备且余完备的。描述两个紧致豪斯多夫空间的余积，以及可数多个单点空间的余积。
:::

::: exercise exr:adj-kan {level=4 source=kan1958}
Kan的文章以阿贝尔群的张量积与Hom作为主要例子。对于阿贝尔群$A$、$B$和$C$，令$\operatorname{Hom}(B, C)$是由同态$B \to C$构成的群。

1. 证明$\operatorname{Hom}(A \otimes B, C) \cong \operatorname{Hom}(A, \operatorname{Hom}(B, C))$，在$A$和$C$中自然成立，因此$- \otimes B \dashv \operatorname{Hom}(B, -)$在$\mathsf{Ab}$上成立。
2. 推导出$- \otimes B$保持直和与余核，且$\operatorname{Hom}(B, -)$保持积与核。
3. 使用第2部分以及$\mathbb{Z}$上乘以$m$的余核来计算$\mathbb{Z}/m \otimes \mathbb{Z}/n$。
:::

::: exercise exr:adj-lawvere {level=4 source=lawvere1969}
Lawvere 把逻辑中的量词看作伴随。设$p \colon X \times Y \to Y$为投影，设$p^\ast \colon \mathcal{P}(Y) \to \mathcal{P}(X \times Y)$为逆像。

1. 证明$\exists_p \dashv p^\ast \dashv \forall_p$，其中$\exists_p(A) = \{ y : (x, y) \in A \text{ for some } x \}$，$\forall_p(A) = \{ y : (x, y) \in A \text{ for all } x \}$。
2. 推导出$\exists_p$保持并集，且$\forall_p$保持交集。给出一个例子，其中$X = Y = \{0, 1\}$，且$\forall_p$不保持并集。
3. 设$g \colon Y' \to Y$为一个映射，设$p' \colon X \times Y' \to Y'$为投影。证明$g^\ast \circ \exists_p = \exists_{p'} \circ (1_X \times g)^\ast$。在逻辑中，这表示代入与量词可交换。
:::

::: exercise exr:adj-galois-compute {level=2 compute=true}
设$f \colon \{0, 1, 2, 3\} \to \{0, 1, 2\}$为映射，其取值表为$(0, 0, 1, 2)$。

1. 像测试`TestImages`那样，构建`subsets(4)`和`subsets(3)`的子集偏序集，并制作位掩码上逆像$f^\ast$的表。手算求出$f_\ast(\{0, 3\})$和$\forall_f(\{0, 1, 2\})$，并与`LeftAdjoint`和`RightAdjoint`比较。
2. 使用`Closure`列出$\{0, 1, 2, 3\}$的闭集，再使用`Closure`并交换两个映射，如同测试`TestFixedPoints`中所示，列出$\{0, 1, 2\}$的闭集。验证两个列表长度相同。
3. 设$G$是从$\{0, 1, 2\}$的子集到全集$\{0, 1, 2, 3\}$的常值映射。预测`LeftAdjoint`是否找到下伴随；若找到，它是什么。用程序验证。
:::

::: exercise exr:adj-lean-triangle {level=2 lean=true}
在 Mathlib 中，伴随`adj : F ⊣ G`是一个结构，字段有`unit`和`counit`，字段`right_triangle_components`陈述每个对象上的第二个三角恒等式。同态集之间的双射是`adj.homEquiv X Y`，而`Adjunction.homEquiv_unit`陈述@eq:adj-transpose。证明第二个三角恒等式，然后证明余单位$\varepsilon_Y$的转置是$G(Y)$的恒等态射：

```lean
import Mathlib.CategoryTheory.Adjunction.Basic
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  sorry

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.homEquiv (G.obj Y) Y (adj.counit.app Y) = 𝟙 (G.obj Y) := by
  sorry
```

请注意，Mathlib 以箭头的顺序书写复合：`f ≫ g`是$g \circ f$。
:::

::: lean exr:adj-lean-triangle
:::

## 谈谈它

- 自由群、自由阿贝尔群、自由模和多项式环是前几卷中介绍的四种构造。向朋友解释 @def:adj-adjunction 如何同时说明这四种构造，并说明自然性为何是其定义的一部分。
- 伴随可以用同态集、单位与余单位、或万有箭头来定义。在@sec:adj-gallery的例子中，哪种定义最容易检验？在证明中，哪种定义最便于使用？
- 一个右伴随函子保持极限。讨论为什么代数的遗忘函子具有左伴随函子，而从域到集合的遗忘函子没有。
- 伽罗瓦连接出现在拓扑学、代数、序理论和逻辑中。在你熟悉的另一个学科中再找一个，并描述它的闭元素。
- 小项目：用包`galois`找出链$0 < 1 < 2$与$\{0, 1\}$的子集偏序集之间所有构成伽罗瓦连接的单调映射对，并数一数。
