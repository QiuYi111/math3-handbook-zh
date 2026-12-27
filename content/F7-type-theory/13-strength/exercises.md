---
title: 练习
---

::: exercise exr:tstr-two-sets {level=1}
设 $X = \{0, 1\}$。列出 $[\![o \to o]\!]$ 和 $[\![o \times o]\!]$ 的成员，并统计 $[\![(o \to o) \times o]\!]$ 和 $[\![o \to o + o]\!]$（@sec:tstr-set-model）的成员数量。
:::

::: exercise exr:tstr-stuck-double {level=1}
手算@alg:tstr-canonical在`double (choice Nat (Nonempty.intro Nat 1))`上运行。哪一轮停止？它计数了多少个`Nat.succ`？它阻挡了哪个常量块？
:::

::: exercise exr:tstr-stronger {level=1}
每一对中，指出哪一个理论更强，或它们是否等一致。写出你所依据的结论。这些对为：皮亚诺算术与$\mathsf{PA}_2$；ZFC 与$\mathsf{ZFC}_1$；ZFC 与 Lean；$\mathsf{ZFC}_1$与$\mathrm{CIC}_3$。
:::

::: exercise exr:tstr-count-functionals {level=2}
在$X = \{0, 1\}$上，统计$[\![(o \to o) \to o]\!]$和$[\![(o \to o) \to o \to o]\!]$中的成员数量。在第二组的256个成员中，有多少个是第2章类型$N$的闭合项的取值？用`tstr -card`验证这些计数。
:::

::: exercise exr:tstr-canonicity-bool {level=2}
在@thm:cic-sn的演算中、不假设任何公理，证明`Bool`的规范性：每个闭合项$t : \mathrm{Bool}$在定义上只等于$\mathrm{Bool.true}$与$\mathrm{Bool.false}$中的一个。
:::

::: exercise exr:tstr-propext-model {level=2}
证明`propext`的类型`∀ a b : Prop, (a ↔ b) → a = b`在集合模型中取值为$\{\emptyset\}$。然后证明`∀ a : Prop, a = True ∨ a = False`在模型中也有成员。
:::

::: exercise exr:tstr-uip-model {level=2}
在`Type`中采用带相等类型的 Martin-Löf 类型论，不假设证明无关性，如第 11 章所述。在其集合模型中，若$a = b$则把$\mathrm{Id}_A(a, b)$读作$\{\emptyset\}$，否则读作$\emptyset$。证明 UIP 在此模型中有一个成员，由此得出 UIP 的否定没有证明。结合@thm:idty-hofmann-streicher，这说明 UIP 如何？
:::

::: exercise exr:tstr-separate-k3 {level=2}
由@prop:tstr-finite-model可知，在$X = \{0, 1, 2\}$中，哪些数对$\overline{m}, \overline{n}$与$m < n \le 10$具有相同数值？对于$\overline{2}$和$\overline{8}$，检查长度为3的循环规则以及函数$x \mapsto \min(x + 1, 2)$。
:::

::: exercise exr:tstr-existence {level=2}
在带有`Exists`和`Eq`的@thm:cic-sn演算中，设$p$是$\exists n : \mathrm{Nat},\ \mathrm{Nat.add}\,n\,n = \underline{6}$的闭合证明。说明程序如何找出见证，这个见证是什么。如果证明用到`Classical.choice`，为什么这种方法会失效？
:::

::: exercise exr:tstr-sound-compute {level=2 compute=true}
在`tstr.Terms`中对第 2 章的每个有类型项运行有限集合模型，取$k = 1, 2, 3$，并检查每一项及其范式取值相同。然后找出两个范式不同、但在$k = 2$时取值相同的项，并验证@prop:tstr-finite-model能预测这一点。
:::

::: exercise exr:tstr-lean-zfset {level=2 lean=true}
在安装 Mathlib 的 Lean 中运行`#check ZFSet`和`#check @Cardinal.IsInaccessible.univ`。读输出中的宇宙层级：`ZFSet.{u}`位于哪个宇宙？该定理说哪个基数是不可达的？用 Mathlib 证明`Cardinal.univ.{0, 1}`不可达，且是`Cardinal.{0}`的基数，并把它与@fig:tstr-universes中的$\kappa_0$联系起来。
:::

::: lean exr:tstr-lean-zfset
:::

::: exercise exr:tstr-system-t {level=3}
在@exr:stlc-tait1967的 Gödel 系统 T 中，证明每个类型为$\mathbb{N}$的闭范式都是数词$S(\cdots(S\,0))$。结合系统 T 的规范化，推出系统 T 的规范性。然后说明为什么皮亚诺算术对每个类型为$\mathbb{N}$的闭项都能证明它归约为数词，却不能一次证明所有闭项都如此（@thm:indt-system-t-pa）。
:::

::: exercise exr:tstr-set-model-sums {level=3}
将@thm:tstr-set-model推广至乘积与和。定义$\langle M, N \rangle$、$\mathrm{fst}\,M$、$\mathrm{snd}\,M$、$\mathrm{inl}\,M$、$\mathrm{inr}\,M$和$\mathrm{case}$的值，并证明每个β规则保持该值。
:::

::: exercise exr:tstr-em-model {level=3}
直接证明`∀ p : Prop, p ∨ ¬p`在集合模型中有一个成员，而不使用@prop:tstr-axioms-sound。说明这与 Diaconescu 定理（@thm:lkern-diaconescu）以及该模型的公理如何一致。
:::

::: exercise exr:tstr-quot-stuck {level=3}
设`r : Bool → Bool → Prop`是对所有对都成立的关系，且`h := Quot.sound (r := r) trivial : Quot.mk r true = Quot.mk r false`。证明`@Eq.rec _ (Quot.mk r true) (fun _ _ => Nat) 5 _ h`是类型为`Nat`的闭合项，且在定义上不等于任何数词，如@prop:tstr-choice-breaks-canonicity所示。
:::

::: exercise exr:tstr-infinite-faithful {level=3}
证明：在以无限集$X$为基础的模型中，不同的数词$\overline{m} \ne \overline{n}$取值不同。然后用@prop:tstr-finite-model证明：类型为$N$的两个闭项在每个有限$X$上都取值相同，当且仅当它们 βη-相等。
:::

::: exercise exr:tstr-werner1997 {level=4 source=werner1997}
Werner 把集合编码为归纳类型`Set`的一项，它只有一个构造子`sup : Π(A : Type). (A → Set) → Set`。在`Set`上按@sec:tstr-weak定义相等和属于，证明相等是等价关系，并证明这个编码满足外延、空集和配对公理。
:::

::: exercise exr:tstr-aczel1978 {level=4 source=aczel1978}
在 Aczel 的解释中，设$\mathrm{en}\,0 = \emptyset$，$\mathrm{en}\,(n + 1) = \mathrm{en}\,n \cup \{\mathrm{en}\,n\}$，并设$\omega = \mathrm{sup}\,\mathrm{Nat}\,\mathrm{en}$。证明$\omega$满足无穷公理：$\emptyset \in \omega$，且对每个$x \in \omega$都有$x \cup \{x\} \in \omega$。证明中哪里用到了`Nat`在宇宙$U$中？
:::
