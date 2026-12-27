---
title: 答案与解法
---

## 自我检测

::: answer chk:tstr-ways
1. 条件1说的是所有闭项都规范化，结合条件2和条件3，就能得到$\mathrm{Con}_T$，且这个证明是皮亚诺算术可以检验的。若$T$证明了条件1，它就会证明$\mathrm{Con}_T$，这与@prop:tstr-second-incompleteness矛盾。所以$S$必须证明$T$证明不了的东西。
2. 是的，只要$S$能解释皮亚诺算术。句子$\neg\mathrm{Con}_T$说的是存在一个推导。皮亚诺算术证明：如果这个句子为真，那么$S$就能证明它；它还证明$S$能证明$\mathrm{Con}_T$。因此它证明$\neg\mathrm{Con}_T$使$S$不一致，而这正是$\mathrm{Con}_S \to \mathrm{Con}_T$。
:::

::: answer chk:tstr-canonicity
1. 在头是$h$的情形中：它不是公理，因为这里根本没有公理。如果头是公理，$h$可以是不带规则的一个常量，那么该项就是正规的。
2. 是的。经过一步 β 规约，得到数字符号$\underline{3}$，而`tstr -canon`打印出`numeral 3`。只有当某条规则需要用到公理的值时，公理才会终止计算，比如它作为递归子的主前提时。
:::

::: answer chk:tstr-set-model
1. 每个命题的值为$\emptyset$或$\{\emptyset\}$，即一个至多含一个元素的集合。它的两个证明都是这个集合的元素，所以它们是同一个元素$\emptyset$。
2. $n = 1$. 当$k = 1$时，条件是$0 \ge 0$，且$1$整除$n$，所以每个$n$都成立。在一个元素的集合上只有一个函数，即恒等函数，且$f^0 = f^1$。
:::

::: answer chk:tstr-strength
1. 构造函数`PSet.mk`接受一个类型`α : Type 0`作为参数。类型`α : Type 0`是`Type 1`的一个项，而归纳类型必须位于一个能容纳其参数类型的宇宙中。所以`PSet.{0}`及其商类型`ZFSet.{0}`都位于`Type 1`中。
2. 第一部分取$n = 3$时，构建了$\mathrm{CIC}_3$在$\mathsf{ZFC}_2$中的模型，所以用了两个不可达基数$\kappa_0 < \kappa_1$。
:::

::: answer chk:tstr-weak
1. $\mathrm{sup}$的索引必须遍历一个类型。所有类型构成的类不是一个类型，因为$\mathrm{Type} : \mathrm{Type}$是不一致的，所以$A$遍历$U$中的小类型。这样$V$是一个类型，但不在$U$中。
2. 等号成立的条件有两个部分：每一个$f\,a$等于某个$g\,b$，每一个$g\,b$等于某个$f\,a$。不存在$a : \bot$，也不存在$b : \bot$，因此两个部分均成立，无需单独检验。
:::

::: answer chk:tstr-link-f3
1. 在 F3 中，$\alpha < \beta$时$V_\alpha \subseteq V_\beta$成立，所以低阶段的集合是每个更高阶段的元素。在 Lean 中，每个项只有一个类型，所以类型`A : Type 0`不是`Type 1`的项。映射`ULift`把它复制到`Type 1`中。
2. 是的。@prop:tstr-lean-zfc已经陈述了这一点：带三个宇宙的 Lean 通过$\mathsf{ZFC}_1$的编码证明了$\mathrm{Con}_{\mathsf{ZFC}_1}$，而这种编码只需要 Lean 的三个宇宙公理。Lean 的宇宙取代了不可达基数。
:::

## 解答

::: solution exr:tstr-two-sets
把$X$上的函数$f$写成列表$f(0)\,f(1)$。于是$[\![o \to o]\!]$有四个元素$00$、$10$、$01$和$11$：常函数$0$、交换、恒等函数和常函数$1$。集合$[\![o \times o]\!]$有四个有序对$(0, 0)$、$(0, 1)$、$(1, 0)$和$(1, 1)$。于是$|[\![(o \to o) \times o]\!]| = 4 \cdot 2 = 8$。集合$[\![o + o]\!]$有四个元素$\mathrm{inl}\,0$、$\mathrm{inl}\,1$、$\mathrm{inr}\,0$和$\mathrm{inr}\,1$，所以$|[\![o \to o + o]\!]| = 4^2 = 16$。
:::

::: solution exr:tstr-stuck-double
命令`tstr -canon 'double (choice Nat (Nonempty.intro Nat 1))'`输出

```text
1  δ double, β, δ Nat.add, β, β  ⇒  Nat.rec.{1} (λ(_ : Nat). Nat) (choice Nat (Nonempty.intro Nat 1)) (λ(k : Nat). λ(ih : Nat). Nat.succ ih) (choice Nat (Nonempty.intro Nat 1))
stuck after 0 succ: choice blocks the reduction
```

第一轮就停止了，因此没有计入任何`Nat.succ`。项`double n`展开为`Nat.add n n`，而`Nat.add`在它的第二个参数上递归。这里的第二个参数是`choice Nat (Nonempty.intro Nat 1)`，它是`Nat.rec`的主前提，其头是公理`choice`。在@sec:tstr-canonicity的`Nat.add (choice Nat p) 1`中，主前提是数字$1$，它在停止前给出了一步`Nat.succ`。
:::

::: solution exr:tstr-stronger
$\mathsf{PA}_2$比皮亚诺算术更强。如第6章的@fig:girsn-strength所示，皮亚诺算术证明了：系统 T 中所有项都规范化蕴含$\mathrm{Con}_{\mathsf{PA}}$。泰特对这一规范化的证明（@exr:stlc-tait1967）同时使用了所有类型$A$对应的集合$\mathrm{Red}_A$，而$\mathsf{PA}_2$中的概括公理能把它们作为一个有序对集合整体给出。所以$\mathsf{PA}_2$证明了$\mathrm{Con}_{\mathsf{PA}}$。

$\mathsf{ZFC}_1$比 ZFC 更强。由@thm:cum-inaccessible-model，对于不可达基数$\kappa$，$V_\kappa$是 ZFC 的模型，所以$\mathsf{ZFC}_1$证明了$\mathrm{Con}_{\mathsf{ZFC}}$。

由已陈述的@prop:tstr-lean-zfc，Lean 比 ZFC 更强。

$\mathrm{CIC}_3$加上排中律和 TTDA，通过韦纳的定理20取$n = 1$来编码$\mathsf{ZFC}_1$，韦纳已预见到这一点，所以它至少和$\mathsf{ZFC}_1$一样强。卡内罗把这一编码看作$\mathrm{CIC}_3$中$\mathrm{Con}_{\mathsf{ZFC}_1}$的证明，这一主张使$\mathrm{CIC}_3$更强[@carneiro2019]。第一部分取$n = 3$给出了上界：只要$\mathsf{ZFC}_2$一致，它就是一致的。
:::

::: solution exr:tstr-count-functionals
$|[\![(o \to o) \to o]\!]| = 2^4 = 16$和$|[\![(o \to o) \to o \to o]\!]| = 4^4 = 256$，由`tstr -card '(o->o)->o'`和`tstr -card '(o->o)->o->o'`打印出。由@thm:tstr-set-model，类型为$N$的闭项的值等于其正规形式的值。由@lem:stlc-closed-normal，它的正规形式是数$\overline{n}$或$\lambda f{:}o \to o.f$，而后者$\overline{1}$的值是$f \mapsto f$。项$\overline{n}$的值是$f \mapsto f^n$，即@sec:tstr-set-model中表格的第$n$行。该表有三行不同：项$0$所在的行、奇数的行，以及从$2$开始的偶数的行。所以，256个元素中有三个是闭项的值。
:::

::: solution exr:tstr-canonicity-bool
设$t : \mathrm{Bool}$是闭项。由@thm:cic-sn和@thm:cic-subject-reduction，$t$规约到一个闭的正规项$t' : \mathrm{Bool}$。根据@thm:tstr-canonicity证明中的形状引理，$t'$是构造函数`Bool`作用于一组参数的形式。构造函数$\mathrm{Bool.true}$和$\mathrm{Bool.false}$不带参数，所以$t'$是其中之一，且$t \equiv t'$。这两个构造函数是不同的正规形式，所以由@thm:cic-confluence它们不定义相等，于是$t$恰好等于其中之一。
:::

::: solution exr:tstr-propext-model
该类型是通向命题的 Π 型，所以按@sec:tstr-set-model的读法，它的值是$\{\emptyset\}$当且仅当对所有的$a, b \in \{\emptyset, \{\emptyset\}\}$，$[\![(a \leftrightarrow b) \to a = b]\!]$都非空。这个内层类型又是一个通向命题的 Π 型，当$[\![a \leftrightarrow b]\!]$为空或$[\![a = b]\!]$非空时，它的值是$\{\emptyset\}$。若$[\![a \leftrightarrow b]\!]$非空，则$a$和$b$要么都空，要么都非空，于是$a = b$和$[\![a = b]\!] = \{\emptyset\}$。所以每个内层类型的值都是$\{\emptyset\}$，`propext`的类型也是如此。

对于第二种类型，取$a \in \{\emptyset, \{\emptyset\}\}$。这时$[\![\mathrm{True}]\!] = \{\emptyset\}$且$[\![\mathrm{False}]\!] = \emptyset$。若$a = \{\emptyset\}$，则$[\![a = \mathrm{True}]\!] = \{\emptyset\}$，析取的左边有元素。若$a = \emptyset$，右边有元素。所以对每个$a$，析取都非空，该 Π 型的值是$\{\emptyset\}$。模型中的证明分两种情况，这是 ZFC 的经典逻辑所允许的。
:::

::: solution exr:tstr-uip-model
UIP 说的是：对所有的$A$、所有的$a, b : A$和所有的$p, q : \mathrm{Id}_A(a, b)$，类型$\mathrm{Id}(p, q)$都有元素。在模型中，$p$和$q$是$[\![\mathrm{Id}_A(a, b)]\!] \subseteq \{\emptyset\}$的元素，所以$p = q = \emptyset$，且$[\![\mathrm{Id}(p, q)]\!] = \{\emptyset\}$。乘积的每个因子都有元素，所以乘积也有元素。恒等类型的规则成立：$\mathrm{refl}_a$的值是$\emptyset$，而 J 只需要在$\mathrm{Id}_A(a, b)$的一个元素处取值，这时$a = b$，该证明是$\emptyset$，也就是$\mathrm{refl}_a$的值。所以 J 在$\mathrm{refl}$处取其参数的值。

UIP 的否定是从 UIP 到$\bot$的 Π 型。UIP 的值非空，且$[\![\bot]\!] = \emptyset$，所以它的否定的值是$\emptyset$，没有闭项具有这个类型。由@thm:idty-hofmann-streicher，UIP 也没有证明。所以 UIP 与规则无关：UIP 和它的否定都不能被证明。理论可以加入 UIP，比如 Lean 就加入了；也可以加入与它矛盾的原则，比如第11章中的单价性。
:::

::: solution exr:tstr-separate-k3
取$k = 3$时，条件是$m \ge 2$，并且$1$，$2$和$3$都整除$n - m$，也就是$6$整除$n - m$。取$m < n \le 10$时，配对的数是$(2, 8)$、$(3, 9)$和$(4, 10)$。对于循环$f : 0 \mapsto 1 \mapsto 2 \mapsto 0$，$f^3$是恒等映射，所以$f^8 = f^2$。对于$g(x) = \min(x + 1, 2)$，$g^2$把每个点映到$2$，$g^8$也是如此。两种情形下都有$f^2 = f^8$，正如命题所说。
:::

::: solution exr:tstr-existence
由@thm:cic-sn可知，$p$约化为同一类型的闭合正规项。根据@thm:tstr-canonicity证明中的形状引理，它为$\mathrm{Exists.intro}\,m\,q$，且具有$m : \mathrm{Nat}$和$q : \mathrm{Nat.add}\,m\,m = \underline{6}$。项$m$是闭合且正规的，因此是一个数$\underline{j}$。证明$q$是类型为`Eq`的闭合正规项，故为$\mathrm{Eq.refl}$，其类型迫使$\mathrm{Nat.add}\,\underline{j}\,\underline{j} \equiv \underline{6}$成立。由规范性可知，这仅在$j = 3$时成立。因此该程序对$p$进行归约，并读取`Exists.intro`的第一个参数，即$\underline{3}$。

程序在演算之外运行：`Exists`的递归子仅能消去为`Prop`，所以演算中的任何项都无法提取$m$。加入`Classical.choice`后，$p$的正规形可能卡在一条公理上，如@prop:tstr-choice-breaks-canonicity所示：某个递归子的主前提以该公理为头。此时它就不是$\mathrm{Exists.intro}\,m\,q$，程序也就没有可读取的见证项。
:::

::: solution exr:tstr-sound-compute
测试`TestSound`对`tstr.Terms`中的每个项在$k = 1, 2, 3$处运行`Sound`，并检查每个项与其正规形在每个环境中取值相等。命令`tstr -k 2 -sound`打印@sec:tstr-set-model的表格，`go test ./F7/tstr/`通过。

在$k = 2$处，项`2`和`mult 2 2`的正规形分别是$\overline{2}$和$\overline{4}$，二者不同，但取值相同。命题预测了这一点：$m = 2 \ge k - 1 = 1$，并且$1$和$2$整除$n - m = 2$。函数`Predicted(2, 2, 4)`返回真，`tstr -k 2 -table 5`的表格中$2$和$4$的行相等。来自项`2 2 2`的数对$(2, 16)$和$(4, 16)$也取值相同，与规则预测一致。测试`TestPredicted`把该规则与$k \le 3$、$m \le 14$和$n \le 16$的计算值作比较。
:::

::: solution exr:tstr-lean-zfset
两个命令打印

```text
ZFSet.{u} : Type (u + 1)
Cardinal.IsInaccessible.univ : Cardinal.univ.{u_1, u_2}.IsInaccessible
```

所以`ZFSet.{u}`位于`Type (u + 1)`中，比`PSet.mk`作为分支所取的`α : Type u`高一个宇宙。该定理说`Cardinal.univ.{u_1, u_2}`不可达。这个基数是`Cardinal.{u_1}`的基数提升到更高宇宙得到的结果。证明在层级 0 和 1 上使用该定理，并使用`Cardinal.mk_cardinal`：

```lean
import Mathlib

example : Type 1 := ZFSet.{0}

example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} :=
  Cardinal.IsInaccessible.univ

example : Cardinal.mk Cardinal.{0} = Cardinal.univ.{0, 1} :=
  Cardinal.mk_cardinal
```

Lean 4.36.0 配合 Mathlib 能接受这三个例子。在集合模型中，`Type 0`是$V_{\kappa_0}$，`Type 0`的基数是$\kappa_0$以下的那些基数。所以`Cardinal.univ.{0, 1}`读作@fig:tstr-universes的$\kappa_0$，是`Type 1`的成员，Lean 证明它不可达。
:::

::: solution exr:tstr-system-t
设$u$为类型$\mathbb{N}$的闭合正规项，且写出$u = h\,a_1 \cdots a_k$，其中$h$不是应用。头$h$不是变量，因为$u$是闭合的。若$h$是λ，则$k = 0$会给出箭头类型，而$k > 0$会形成β-还原式。若$h = R_A$，则其所有参数均已存在，最后一个参数$a_3$是类型$\mathbb{N}$的闭合正规项，且比$u$更小。由归纳法可知，它为$0$或$S\,n$，因此$R_A$的一步适用于$u$，与正规性矛盾。所以$h$是$0$，带有$k = 0$，或为$S$，带有$k = 1$，且$a_1$是类型$\mathbb{N}$的闭合正规项。由归纳法可知，$u$是一个数。

系统 T 中的每个类型项都强规范（strongly normalizing），这由@exr:stlc-tait1967保证；归约保持类型和闭合性。所以，每个类型为$\mathbb{N}$的闭合项都归约到一个数。系统 T 的合流性使这个数唯一。

对于一个闭合项 $t$，皮亚诺算术可以证明 $t$ 的每个子项的可约性，因为 $t$ 仅有有限多种类型，且这些类型的集合 $\mathrm{Red}_A$ 由固定的公式给出。因此，皮亚诺算术可以证明 $t$ 可约到一个数。假如它能一次对所有闭合项证明这一点，那么函数 $d$，它将 $i$ 映射到 $t_i\,\underline{i}$ 的数加一，其中 $t_i$ 是类型为 $\mathbb{N} \to \mathbb{N}$ 的闭合项，其编码为 $i$，将是可证明的全函数。根据 @thm:indt-system-t-pa，某个 $t_j$ 定义了 $d$，于是 $d(j)$ 既是 $t_j\,\underline{j}$ 的数，又是该数加一。
:::

::: solution exr:tstr-set-model-sums
阅读$[\![A \times B]\!] = [\![A]\!] \times [\![B]\!]$和$[\![A + B]\!] = (\{0\} \times [\![A]\!]) \cup (\{1\} \times [\![B]\!])$。数值为$[\![\langle M, N \rangle]\!]\rho = ([\![M]\!]\rho, [\![N]\!]\rho)$，其中$[\![\mathrm{fst}\,M]\!]\rho$和$[\![\mathrm{snd}\,M]\!]\rho$是$[\![M]\!]\rho$的首个与第二个分量，分别为$[\![\mathrm{inl}\,M]\!]\rho = (0, [\![M]\!]\rho)$和$[\![\mathrm{inr}\,M]\!]\rho = (1, [\![M]\!]\rho)$。对于$\mathrm{case}\,M\,\mathrm{of}\,\mathrm{inl}\,x \Rightarrow N_1 \mid \mathrm{inr}\,y \Rightarrow N_2$，当$[\![M]\!]\rho = (0, a)$成立时，其值为$[\![N_1]\!]\rho[x \mapsto a]$；当$[\![M]\!]\rho = (1, b)$成立时，其值为$[\![N_2]\!]\rho[y \mapsto b]$。

第 1 部分用同样的归纳法扩展：每个新项的值都在其类型的集合中。替换引理也用归纳法证明。对于新形式，等式两边对各部分的值施加同样的运算；在 case 情形中，约束变量$x$和$y$的处理与 λ 相同。于是 β 规则成立：$[\![\mathrm{fst}\,\langle M, N \rangle]\!]\rho$是$([\![M]\!]\rho, [\![N]\!]\rho)$的第一个分量，也就是$[\![M]\!]\rho$，对$\mathrm{snd}$也同理。对$\mathrm{inl}\,M$作 case 时，值是$[\![N_1]\!]\rho[x \mapsto [\![M]\!]\rho]$，由替换引理它等于$[\![N_1[x := M]]\!]\rho$。对$\mathrm{inr}\,M$作 case 也一样。项内部的一步保持值不变，正如定理证明中那样。
:::

::: solution exr:tstr-em-model
取$p \in \{\emptyset, \{\emptyset\}\}$。若$p = \{\emptyset\}$，则$p \vee \neg p$的左边含有元素$\emptyset$。若$p = \emptyset$，则$\neg p$是以$[\![p]\!]$为定义域的 Π 型$p \to \bot$，且取值为命题，所以其值为$\{\emptyset\}$，右边也含有元素。因此，对每个$p$，$p \vee \neg p$都不为空，且该 Π 型的值为$\{\emptyset\}$。

这与 Diaconescu 定理一致。由@thm:lkern-diaconescu，`propext`、`Classical.choice`和函数外延性可推出排中律。前两条在这个模型中由@prop:tstr-axioms-sound成立，函数外延性也成立，因为函数被解释为集合间的函数。因此，公理的可靠模型也必须满足排中律。直接证明用的是对$p$作分类讨论，这是 ZFC 中的经典逻辑。
:::

::: solution exr:tstr-quot-stuck
该项的类型是`Nat`，因为动机`fun _ _ => Nat`是常函数，且该项是闭合的。在`Eq.rec`上做 ι 步需要主前提`h`归约到`Eq.refl`。`h`的头是`Quot.sound`，这是一条没有归约规则的公理，所以`h`不会归约到`Eq.refl`。当两个索引定义相等时，也就是当`Quot.mk r true ≡ Quot.mk r false`时，Lean 也接受 ι 步。`Quot.mk`没有归约规则，所以这两个项仅在`true ≡ false`时相等。它们是`Bool`的不同构造子，所以由@thm:cic-confluence的第 1 部分，它们不相等。因此该项以`Eq.rec`为头而卡住；如同@prop:tstr-choice-breaks-canonicity的证明中那样，它与任何数都没有共同的归约结果。

在 Lean 4.36.0 中，把该项命名为`q`后，`#reduce q`打印`h ▸ 5`，`#print axioms q`列出`[Quot.sound]`。`q = 5`的证明`rfl`因类型不匹配而失败，`decide`卡在`q.beq 5`处。如同@sec:tstr-canonicity中那样，该命题仍然为真：

```lean
def r : Bool → Bool → Prop := fun _ _ => True

theorem h : Quot.mk r true = Quot.mk r false := Quot.sound trivial

def q : Nat := @Eq.rec (Quot r) (Quot.mk r true) (fun _ _ => Nat) 5 (Quot.mk r false) h

example : q = 5 := by simp [q]
```
:::

::: solution exr:tstr-infinite-faithful
设$x_0, x_1, x_2, \ldots$为$X$中的不同元素，由于$X$是无限的，这样的元素存在。对每个$i$，令$f(x_i) = x_{i+1}$；对其他元素，令$f(x) = x$。则有$f^m(x_0) = x_m$和$f^n(x_0) = x_n$，且$x_m \ne x_n$成立于$m \ne n$。因此，值$f \mapsto f^m$和$f \mapsto f^n$在$f$处不同。

若两个类型为$N$的闭项在βη意义下相等，则它们在每个$X$上具有相同的值，依据@thm:tstr-set-model。反之，由@lem:stlc-closed-normal可知，每个类型为$N$的闭项在β意义下等价于一个数$\overline{n}$或等价于$\lambda f{:}o \to o.f$，而后者是$\overline{1}$的η归约。因此，每个项在βη意义下等价于一个数。设两个项分别在βη意义下等价于$\overline{m}$和$\overline{n}$，且满足$m < n$。在包含$k = m + 2$个成员的集合$m < k - 1$上，其值不同，故由@prop:tstr-finite-model知，这两个值不同。因此，若两个项在每个有限$X$上具有相同的值，则它们在βη意义下相等。
:::

::: solution exr:tstr-werner1997
对$x$递归定义$x \approx y$，并在其内部对$y$递归：对于$x = \mathrm{sup}\,A\,f$和$y = \mathrm{sup}\,B\,g$，
$$ x \approx y \;:=\; (\forall a{:}A.\ \exists b{:}B.\ f\,a \approx g\,b) \wedge (\forall b{:}B.\ \exists a{:}A.\ f\,a \approx g\,b) , \qquad z \in \mathrm{sup}\,B\,g \;:=\; \exists b{:}B.\ z \approx g\,b . $$
自反性：对$x$归纳。对每个$a$，取$b = a$，由归纳假设$f\,a \approx f\,a$。对称性：对$x$归纳，对所有$y$。交换$x$和$y$的定义把它的两部分互换，归纳假设把$f\,a \approx g\,b$变成$g\,b \approx f\,a$。传递性：对$x$归纳，对所有$y$和$z$。设$x \approx y$，$y \approx z$，$z = \mathrm{sup}\,C\,h$。对$a : A$，存在$b$，满足$f\,a \approx g\,b$，进而存在$c$，满足$g\,b \approx h\,c$，所以由对$f\,a$的归纳假设得$f\,a \approx h\,c$。另一部分相同。由传递性和对称性，$z \approx z'$和$z \in y$给出$z' \in y$。

外延性：设对所有$z$有$z \in x \leftrightarrow z \in y$，且$x = \mathrm{sup}\,A\,f$和$y = \mathrm{sup}\,B\,g$。对$a : A$，由自反性有$f\,a \in x$，故$f\,a \in y$，从而存在$f\,a \approx g\,b$使$b$。另一部分相同，所以$x \approx y$。空集是$\mathrm{sup}\,\bot\,e$，其中$e$是从空类型出发的函数；$z \in \mathrm{sup}\,\bot\,e$要求$\bot$中有元素，所以永不成立。对无序对：给定$x$和$y$，令$p = \mathrm{sup}\,\mathrm{Bool}\,g$，其中$g\,\mathrm{true} = x$和$g\,\mathrm{false} = y$。则$z \in p$成立当且仅当$z \approx x$或$z \approx y$。
:::

::: solution exr:tstr-aczel1978
定义$s(x)$为$x = \mathrm{sup}\,A\,f$的后继，即$\mathrm{sup}\,(A + 1)\,f'$，满足$f'\,(\mathrm{inl}\,a) = f\,a$和$f'\,(\mathrm{inr}\,\ast) = x$。其元素是$x$的元素以及$x$本身，因此$s(x) = x \cup \{x\}$。相等集合有相等的后继：若$x \approx y$与$y = \mathrm{sup}\,B\,g$相等，则$s(x)$的每一支$\mathrm{inl}\,a$对应于$s(y)$的某一支$\mathrm{inl}\,b$，且由$x \approx y$得出；支$\mathrm{inr}\,\ast$与$\mathrm{inr}\,\ast$相等，因为$x \approx y$。反方向也相同。于是由`Nat`到$V$的递归函数可得$\mathrm{en}\,0 = \mathrm{sup}\,\bot\,e$和$\mathrm{en}\,(n + 1) = s(\mathrm{en}\,n)$。

对于$\emptyset \in \omega$，取分支$0$：由自反性得$\emptyset \approx \mathrm{en}\,0$。令$x \in \omega$，则对某个$n$有$x \approx \mathrm{en}\,n$。于是$s(x) \approx s(\mathrm{en}\,n) = \mathrm{en}\,(n + 1)$，因此由分支$n + 1$得$s(x) \in \omega$。

证明使用了$\mathrm{Nat} : U$在$\omega$的定义中，因为$\mathrm{sup}$的分支类型是$U$。它还使用了$\bot : U$来处理空集，并且利用了$U$在$A + 1$下封闭的性质来处理后继情况。
:::
