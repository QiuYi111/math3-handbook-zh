---
title: 练习
---

::: exercise exr:abc-module-zero {level=1}
设$R$为一个环。证明零模是$\mathsf{Mod}_R$的零对象，且@def:abc-zero的零态射$M \to N$就是映射$m \mapsto 0$，即群$\operatorname{Hom}(M, N)$的零元。然后证明，带单位元的交换环构成的范畴没有零对象。
:::

::: exercise exr:abc-kernel-equalizer {level=1}
设$\mathcal{C}$为一个有零对象的范畴。证明：$k \colon K \to X$是$f \colon X \to Y$的核，当且仅当它是$f$与$0$的等化子。在$\mathsf{Ab}$中，设$f, g \colon \mathbb{Z}^2 \to \mathbb{Z}$，其中$f(x, y) = x + y$、$g(x, y) = 3x - y$。把$f$与$g$的等化子表示为$f - g$的核。
:::

::: exercise exr:abc-biproduct-z2 {level=1}
在$\mathsf{Ab}$中，设$B = \mathbb{Z}/2 \oplus \mathbb{Z}/2$。证明在双积中，注入决定投影。再设$i_1(x) = (x, 0)$和$i_2(x) = (x, x)$，求投影$p_1, p_2 \colon B \to \mathbb{Z}/2$，使$(B, i_1, i_2, p_1, p_2)$成为$\mathbb{Z}/2$与$\mathbb{Z}/2$的双积。
:::

::: exercise exr:abc-three-groups {level=1}
判断每个序列在哪些位置正合。箭头上方的数字$k$表示映射$x \mapsto k x$，“mod $3$”表示取模约化。

1. $0 \to \mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/6 \xrightarrow{\text{mod } 3} \mathbb{Z}/3 \to 0$.
2. $0 \to \mathbb{Z}/2 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to 0$.
3. $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$.
:::

::: exercise exr:abc-epi-cancel {level=2}
设$\mathcal{C}$为一个有零对象的预加法范畴，设$f \colon X \to Y$。证明：$f$是满态射，当且仅当对每个满足$h f = 0$的$h$都有$0$，也当且仅当$Y \to 0$是$f$的余核。然后证明：在$\mathsf{Grp}$中，$\{e, (1\,2)\}$含于$S_3$的包含映射的余核是$S_3 \to 0$，但它不是满态射（@thm:cat-epi-grp）。
:::

::: exercise exr:abc-finite-abelian {level=2}
证明有限阿贝尔群构成阿贝尔范畴，且其到 $\mathsf{Ab}$ 的包含函子是正合的。阶为固定素数 $p$ 的幂的有限阿贝尔群是否构成阿贝尔范畴？有限循环群呢？
:::

::: exercise exr:abc-grp-not-additive {level=2}
证明无法把$\mathsf{Grp}$做成预加法范畴。利用@thm:abc-biproduct：在预加法范畴中，两个对象的积也是它们的余积。比较$\mathbb{Z}/2 \times \mathbb{Z}/2$与自由积$\mathbb{Z}/2 \ast \mathbb{Z}/2$。然后直接证明，两个同态 $S_3 \to S_3$ 的逐点积未必是同态。
:::

::: exercise exr:abc-hom-not-right-exact {level=2}
将$\operatorname{Hom}(\mathbb{Z}/2, -)$作用于短正合序列$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$，证明所得序列除右端外均正合，如@fig:abc-left-exact所示。再将$\operatorname{Hom}(-, \mathbb{Z})$作用于同一序列，证明$\operatorname{Hom}(-, \mathbb{Z})$也不是右正合的。
:::

::: exercise exr:abc-split-additive {level=2}
设$F \colon \mathcal{A} \to \mathcal{B}$是阿贝尔范畴之间的加法函子。证明$F$把分裂正合序列$0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$映成分裂正合序列。由此推出$F$把每个分裂正合序列映成分裂正合序列。给出一个阿贝尔群的短正合序列，使得$- \otimes \mathbb{Z}/2$不把它映成短正合序列。
:::

::: exercise exr:abc-prove-biproduct {level=3}
不用对偶原理完成@thm:abc-biproduct的证明。直接证明双积$(A \oplus B, i_1, i_2, p_1, p_2)$是以$i_1$和$i_2$为注入的余积。然后证明，@sec:abc-additive意义下的$n$个对象的双积是这$n$个对象的积，也是它们的余积。
:::

::: exercise exr:abc-prove-five {level=3}
证明@thm:abc-five的第 2 部分：若$a_2$和$a_4$是满态射，且$a_5$是单态射，则$a_3$是满态射。从$u \in B_3$出发，追踪到$B_4$、$A_4$、$A_5$，再返回。
:::

::: exercise exr:abc-prove-snake {level=3}
完成@thm:abc-snake的证明。证明在$\ker b$和$\operatorname{coker} b$处正合。然后证明：当$i$是单态射时，$\ker a \to \ker b$是单态射；当$p'$是满态射时，$\operatorname{coker} b \to \operatorname{coker} c$是满态射。
:::

::: exercise exr:abc-prove-adjoint {level=3}
完成@prop:abc-adjoint-exact的证明：证明左伴随$F$是右正合的。利用左伴随保持余极限，以及$A \to B \to C \to 0$正合当且仅当$B \to C$是$A \to B$的余核。
:::

::: exercise exr:abc-prove-coimage {level=3}
设$f \colon M \to N$是$R$-模的同态。证明在@sec:abc-abelian的意义下，$f$的余像是商映射$M \to M / \ker f$，其像是子模$f(M)$（即$N \to N / f(M)$的核）的包含映射。证明$\bar f$就是第一同构定理中的同构（@thm:modh-isomorphism-theorems）。由@thm:abc-coimage-image推出$\mathsf{Mod}_R$是阿贝尔范畴。
:::

::: exercise exr:abc-grothendieck {level=4 source=grothendieck1957}
格罗滕迪德按关于无限和的公理对阿贝尔范畴进行分类。若每个对象族都有余积，则阿贝尔范畴满足 AB3。若此外单态射的余积仍是单态射，则满足 AB4。若满足 AB3，且在有向集上取短正合序列的余极限仍正合，则满足 AB5。公理 AB3*、AB4* 和 AB5* 是它们的对偶。

1. 证明$\mathsf{Ab}$满足 AB5，因而也满足 AB4 和 AB3。
2. 证明$\mathsf{Ab}$满足 AB4* 但不满足 AB5*。对最后一部分，将取$n$上短正合序列$0 \to p^n \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/p^n \to 0$的极限。
3. 证明有限阿贝尔群的范畴不满足 AB3。
:::

::: exercise exr:abc-mitchell {level=4 source=mitchell1964}
设$\mathcal{A}$为阿贝尔范畴，$S$为一组对象。构造一个小满子范畴$\mathcal{A}_0$，它包含$S$，是阿贝尔的，并有零对象以及$\mathcal{A}$的双积、核和余核。对每个态射和每对对象，各选一个核、余核和双积，分可数多轮逐步加入，然后取并集。再用@thm:abc-freyd-mitchell证明$\mathcal{A}$中的@thm:abc-five。
:::

::: exercise exr:abc-compute {level=2 compute=true}
用`abelian`包中的类型`Snake`，其两行均为$0 \to \mathbb{Z}/3 \xrightarrow{3} \mathbb{Z}/9 \xrightarrow{\text{mod } 3} \mathbb{Z}/3 \to 0$。对$k = 1, \dots, 8$，令每个竖直映射为乘以$k$。对每个$k$，调用`Sequence`求@thm:abc-snake中六个群的阶，并对$\ker c$中的元素调用`Delta`。手动解释这张表，并求$k = 3$对应的$\delta$。
:::

::: exercise exr:abc-lean {level=2 lean=true}
在 Mathlib 中，预加法范畴是类 `Preadditive`，而`Preadditive.sub_comp`说明`(g - h) ≫ f = g ≫ f - h ≫ f`。Mathlib 把$f \circ g$写作`g ≫ f`。证明@prop:abc-mono-kernel第 2 部分的一个方向：若`g ≫ f = 0`蕴含`g = 0`，则$f$是单态射。

```lean
import Mathlib.CategoryTheory.Preadditive.Basic
open CategoryTheory

example {C : Type*} [Category C] [Preadditive C] {X Y : C} (f : X ⟶ Y)
    (h : ∀ {Z : C} (g : Z ⟶ X), g ≫ f = 0 → g = 0) : Mono f := by
  sorry
```
:::

::: lean exr:abc-lean
:::

## 谈谈它

- 在$\mathsf{Ab}$中，两个群的积与余积一致；在$\mathsf{Grp}$中它们不同。向朋友解释$\mathsf{Ab}$的结构中哪一部分使它们一致。
- 阿贝尔范畴没有元素，但@sec:abc-chase中的追图却用到了元素。讨论嵌入定理如何解决这一点，以及用元素证明是否不如用箭头证明严谨。
- 有限秩自由阿贝尔群构成有核与余核的加法范畴，但它不是阿贝尔范畴。问题出在哪里？这对挠（torsion）说明了什么？
- 函子$\operatorname{Hom}(\mathbb{Z}/2, -)$在右端失去正合性。用文字描述它丢失了什么信息，以及导函子如何追踪这一信息。
- 小项目：用`abelian`包列出所有形如$\mathbb{Z}/n_1 \oplus \mathbb{Z}/n_2$的短正合序列$0 \to \mathbb{Z}/2 \to B \to \mathbb{Z}/4 \to 0$，其中$B$是阶为$8$的群，并判断其中哪些分裂。
