---
title: 练习
---

::: exercise exr:yon-abelian {level=1}
证明遗忘函子$\mathsf{Ab} \to \mathsf{Set}$由$\mathbb{Z}$表示，万有元素为$1 \in \mathbb{Z}$。$(\mathbb{Z}, -1)$也是万有元素吗？
:::

::: exercise exr:yon-products-of-sets {level=1}
证明：集合范畴$\mathsf{Set}$的恒等函子由一个单元素集表示；函子$X \mapsto X \times X$、$f \mapsto f \times f$由一个含两个元素的集合表示。给出每个函子的万有元素。
:::

::: exercise exr:yon-empty-presheaf {level=1}
设预层$E$定义在$\mathsf{Set}$上，对每个集合$X$都有$E(X) = \varnothing$。$E$可表吗？那么定义在$\mathsf{Set}$上、对每个$X$都有$F(X) = \{0\}$的预层呢？
:::

::: exercise exr:yon-down-set-representable {level=1}
设$P$为一个偏序集，设$D$是$P$的一个向下集，作为具有$D(x) = \{\ast\}$当$x \in D$成立，否则为$D(x) = \varnothing$的预层。证明$D$可表示当且仅当$D$有一个最大元，且此时$\mathord{\downarrow} x$为该元素$x$。
:::

::: exercise exr:yon-power-units {level=2}
设$U \colon \mathsf{CRing} \to \mathsf{Set}$把环映到它的单位群。利用@prop:yon-ring-units和Yoneda引理，求出所有自然变换$U \Rightarrow U$。其中哪些在每个环上都是群同态？
:::

::: exercise exr:yon-idempotents {level=2}
环中的元素$e$称为幂等元，当$e^2 = e$时（A4,@def:rng-idempotent）。证明把$R$映到其幂等元集合的函子$\mathsf{CRing} \to \mathsf{Set}$由$\mathbb{Z}[x]/(x^2 - x)$表示。证明该环同构于$\mathbb{Z} \times \mathbb{Z}$。
:::

::: exercise exr:yon-equivalence-relations {level=2}
对集合$X$，令$Q(X)$为$X$上所有等价关系的集合。对映射$f \colon Y \to X$和$X$上的等价关系$\sim$，令$Q(f)(\sim)$为$Y$上的关系：当$f(y) \sim f(y')$时，有$y \approx y'$。

1. 证明 $Q$ 是在 $\mathsf{Set}$ 上的一个预层。
2. 证明$Q$不可表。（把$Q(\{0\})$和$Q(\{0, 1\})$与同态集作比较。）
:::

::: exercise exr:yon-down-set-meets {level=2}
设$P$为一个偏序集，将$x$映射到$\mathord{\downarrow} x$。

1. 若$x$和$y$有一个最大下界$x \wedge y$，则$\mathord{\downarrow} (x \wedge y) = \mathord{\downarrow} x \cap \mathord{\downarrow} y$。
2. 在$12$的因子里，比较$\mathord{\downarrow} 4 \cup \mathord{\downarrow} 6$和$\mathord{\downarrow} 12$。所以这个映射不把最小上界映成并集。
:::

::: exercise exr:yon-closed-sets {level=2}
设$C$是$\mathsf{Top}$上的预层：把空间映到它的闭集集合，把连续映射$f$映成$Z \mapsto f^{-1}(Z)$。证明$C$由Sierpiński空间$S$表示，并给出万有元素。证明$C$与开集预层同构，并找出自然同构。
:::

::: exercise exr:yon-covariant-power-set {level=2}
让$\mathcal{P}_\ast \colon \mathsf{Set} \to \mathsf{Set}$将$X$映射到它的子集族，并将$f$映射到$S \mapsto f(S)$。证明$\mathcal{P}_\ast$是一个函子，并且它不可表示。（先看$\mathcal{P}_\ast(\varnothing)$。）
:::

::: exercise exr:yon-covariant-direct {level=3}
不借助对偶范畴，直接证明Yoneda引理的协变形式（@cor:yon-covariant）。对函子$G \colon \mathcal{C} \to \mathsf{Set}$和对象$X$，证明$\alpha \mapsto \alpha_X(1_X)$是从自然变换$\operatorname{Hom}(X, -) \Rightarrow G$到$G(X)$的双射，并给出逆映射。
:::

::: exercise exr:yon-truth-values {level=3}
设$P$是一个偏序集。

1. 证明：在$P$上，若每个集合$F(x)$至多包含一个元素，则该预层在自然同构意义下是一个向下集。
2. 证明：两个这样的预层之间至多有一个自然变换；当第一个预层的下集包含于第二个预层的下集时，恰好有一个。
3. 由@thm:yon-embedding推导出@prop:yon-down-sets。
:::

::: exercise exr:yon-frac-direct {level=3}
设 $R$ 是一个整环。假设一个域 $K$ 和一个单射同态 $\iota \colon R \to K$ 具有性质 A4，@thm:idom-universal：每个单射 $\varphi \colon R \to L$ 到域中都是 $\Phi \circ \iota$，且恰好对应一个 $\Phi \colon K \to L$。不借助 Yoneda 引理，证明 $K \cong \operatorname{Frac} R$ 由恰好一个同构映射将 $\iota(a)$ 映到 $a/1$。将你的证明与 @thm:yon-unique 的证明进行比较。
:::

::: exercise exr:yon-abelian-elements {level=3}
设$U \colon \mathsf{Ab} \to \mathsf{Set}$为遗忘函子。

1. 描述范畴$\operatorname{el}(U)$：它的对象、它的态射以及它的复合。
2. 找出$\operatorname{el}(U)$的所有初始对象，以及它们之间的所有同构。
3. 求$\operatorname{el}(U)$的所有终端对象。
:::

::: exercise exr:yon-ext {level=4 source=yoneda1954}
设$p$为素数。$\mathbb{Z}/p$由$\mathbb{Z}/p$的扩张是指一个阿贝尔群$E$，包含一个单射同态$i \colon \mathbb{Z}/p \to E$和一个满射同态$q \colon E \to \mathbb{Z}/p$，且满足$\operatorname{im} i = \ker q$。当一个同构$E \to E'$同时保持$i$和$q$时，两个扩张等价。

1. 证明$E$有$p^2$个元素，因此它是$\mathbb{Z}/p^2$或$\mathbb{Z}/p \times \mathbb{Z}/p$。
2. 证明恰有$p$种扩张类：一种满足$E = \mathbb{Z}/p \times \mathbb{Z}/p$，另有$p - 1$种满足$E = \mathbb{Z}/p^2$。

Yoneda 把这些扩张类变成了一个群，其中分裂扩张是零元。这是$\operatorname{Ext}^1(\mathbb{Z}/p, \mathbb{Z}/p) \cong \mathbb{Z}/p$的一种不使用投射模的描述。
:::

::: exercise exr:yon-enriched {level=4 source=kelly1982}
设$A$是域$K$上的代数，设$\mathsf{B}A$是以$\ast$为唯一对象、以$A$的元素为态射的范畴。一个$\mathsf{B}A$上的$K$-线性预层，是指预层$F$满足：$F(\ast)$是向量空间，每个$F(a)$是线性映射，且$a \mapsto F(a)$是线性的。

1. 证明$\mathsf{B}A$上的$K$-线性预层就是一个右$A$-模$M$，并且$\operatorname{Hom}(-, \ast)$就是$A$通过右乘作用在自身上所得的模。
2. 证明模同态$A \to M$构成一个向量空间，并且$\varphi \mapsto \varphi(1)$是到$M$上的线性同构。这就是$K$-线性范畴上的 Yoneda 引理。
3. 推出：右$A$-模的同态$A \to A$构成一个代数，它同构于$A$。
:::

::: exercise exr:yon-graph-compute {level=2 compute=true}
设$F$是顶点为$0$和$1$、边为$0 \to 1$、$1 \to 0$和$1 \to 1$的图，把它看作平行对上的预层。这是测试`TestGraph`的预层。

1. 根据 Yoneda 引理，自然变换$\operatorname{Hom}(-, 0) \Rightarrow F$和$\operatorname{Hom}(-, 1) \Rightarrow F$各有多少个？运行`Nats`并比较结果。
2. 手动找出所有自然变换$F \Rightarrow F$，即图到自身的映射。检查`Nats(F, F)`是否能找出$2$个。
3. 手动数出$\operatorname{el}(F)$的对象和态射的个数，并与`Elements`的结果比较。修改$F$，使`Terminal`能找到一个终对象。
:::

::: exercise exr:yon-lean-iso {level=2 lean=true}
在 Mathlib 中，Yoneda 嵌入是`yoneda : C ⥤ Cᵒᵖ ⥤ Type v`，而`Yoneda.fullyFaithful`说明它是完全忠实的。对`F`是完全忠实的证明`hF : F.FullyFaithful`用到了`hF.preimageIso`，它把同构`F.obj X ≅ F.obj Y`对应到同构`X ≅ Y`。证明@cor:yon-iso：

```lean
import Mathlib.CategoryTheory.Yoneda
open CategoryTheory

example {C : Type*} [Category C] (X Y : C) (e : yoneda.obj X ≅ yoneda.obj Y) : X ≅ Y :=
  sorry
```

@thm:yon-lemma中的双射是`yonedaEquiv`，而预层`F`由`X`表示是指结构`F.RepresentableBy X`。
:::

::: lean exr:yon-lean-iso
:::

## 谈谈它

- 向懂群论的朋友解释：为什么“一个群由它在自身上的作用所确定”和“一个对象由映入它的态射所确定”是同一个命题。
- 前几卷已在各自的方式下证明了：自由群、多项式环和张量积在相差同构的意义下是唯一的。请讨论@thm:yon-unique为这些证明补充了什么，以及它没有证明什么：它并不说明这些对象的存在性。
- Yoneda 引理把对象换成了函子，而函子要大得多。为什么这是得而不是失？以$12$的因数偏序集及其下集为例。
- 讨论“泛性质是一个终端对象”的说法。在@ex:yon-universal中的各个例子中，哪些是终端对象，哪些是初始对象，分别属于哪些范畴？
- 一个小型项目：使用包 `yoneda`，找出在具有最多两个顶点和两条边的平行对上所有满足同构的预层，并列出其中哪些是可表示的。
