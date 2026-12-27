---
title: 答案与解法
---

## 自我检测

::: answer chk:lkern-role
1. 内核。推导器把项交给`addDecl`，内核推断它的类型并与声明的类型比较，比较失败，这个声明就不会进入环境。
2. 每个声明都要通过内核，所以内核中的一个错误可能让假命题通过。推导器中的错误只会让证明失败。内核越小，读者需要检查和信任的代码就越少。
:::

::: answer chk:lkern-expressions
1. `lam a (sort zero) (lam b (sort zero) (bvar 1))`。`Prop`是`Sort 0`，而`a`是`bvar 1`，因为在它和它自己的绑定子之间隔着一个绑定子，即`b`的绑定子。
2. 内核拒绝它。检查之前，内核先验证类型和值中不含`mvar`，该声明不会进入环境。
:::

::: answer chk:lkern-checking
1. 第3步：`whnf_core`在左边做β步，快速测试随即发现两边都有相同的项`OfNat.ofNat Nat 3 (instOfNatNat 3)`。第二个例子是第9步，即结构的η规则：左边是构造子`Prod.mk`应用于两个投影，右边是变量`p`。
2. 第4步的结果只取决于类型：如果$h_1$和$h_2$的类型相同，且这个类型是命题，那么不管证明是什么，它们都相等。比较它们只会浪费时间，因为证明可能是一个很大的项。
:::

::: answer chk:lkern-quotients
1. `Quot.ind`构建命题$P\,q$的一个证明。同一命题的任意两个证明按@def:lkern-defeq的第4步已经是定义相等的，所以这条规则从不改变检查的结果。
2. `Quot.sound`只用一次，用来构建$\mathrm{Quot.sound}\,h$，即`congrArg e`所作用的那个证明；它不参与类型的比较。`Quot.lift`的规则就是该证明中列表的第3步。
:::

::: answer chk:lkern-axioms
1. 对$U\,x = V\,x$用`propext`，对$U = V$通过函数外延性用`Quot.sound`。这一步没有用到`Classical.choice`。
2. 把$U$改写为$V$之后，项$\mathrm{choose}\,h_U$变成$\mathrm{choose}\,h'$，其中$h'$是$h_U$沿等式传递得到的，是与$h_V$不同的项。证明要求这个元素是$v = \mathrm{choose}\,h_V$。$h'$和$h_V$都证明了$\exists x,\ V\,x$，所以证明无关性（@def:lkern-defeq的第4步）使它们定义相等，`rfl`关闭了目标。
:::

::: answer chk:lkern-print-axioms
1. 它的类型`(N → N) → N → N`提到了`N`，而声明的类型是它的使用之一。`N`是一条公理，而公理通过一条长度为0的使用链到达自身。
2. $D(d)$为空，因此不含公理的声明构成一个内核接受的环境，其中包含$d$：该定理在没有任何公理的Lean类型论中成立。
:::

::: answer chk:lkern-trust
1. `native_decide`将一个新公理代入证明的项中，`#print axioms`找出该项所到达的所有公理。`debug.skipKernelTC`不改变该中的任何内容：声明未经检查便带着其值进入环境，`#print axioms`读取的是项本身，而非检查的历史记录。
2. 第4部分：该检查判定一种非传递的关系，因此一个类型需要一连串转换的良类型项可能被拒绝。第3部分说明，任何可判定的检查都无法避免这种情况。
:::

## 解法

::: solution exr:lkern-expr-succ
设置`set_option pp.all true`后，Lean 4.36.0 将该中打印为

```text
fun (x : Nat) =>
  @HAdd.hAdd.{0, 0, 0} Nat Nat Nat (@instHAdd.{0} Nat instAddNat) x
    (@OfNat.ofNat.{0} Nat (nat_lit 1) (instOfNatNat (nat_lit 1)))
```

因此这棵树是`lam x (const Nat [])`，它的主干是六个应用，最外层的函数头是`const HAdd.hAdd [0, 0, 0]`。它的参数依次是：出现三次的`const Nat []`、实例`app (app (const instHAdd [0]) (const Nat [])) (const instAddNat [])`、变量`bvar 0`和数字`app (app (app (const OfNat.ofNat [0]) (const Nat [])) (lit (natVal 1))) (app (const instOfNatNat []) (lit (natVal 1)))`。节点`Nat`、`HAdd.hAdd`、`instHAdd`、`instAddNat`、`OfNat.ofNat`和`instOfNatNat`都是`const`，其中那个`bvar`是`x`，两个`lit`节点是字面量 1 本身，打印为`nat_lit 1`。
:::

::: solution exr:lkern-beta-rfl
第一个是 β 步，即@def:lkern-whnf的第 1 步，第二个是 ζ 步，即第 2 步。两者都是`whnf_core`的规则，所以@def:lkern-defeq的检查在第 3 步使用它们。在那里左边化简为`OfNat.ofNat Nat 3 (instOfNatNat 3)`，与右边是同一个项，快速检验随即接受了它。
:::

::: solution exr:lkern-print-small
`t1`是`Or.inl hp`。它的常量是`Or`和`Or.inl`，即一个归纳类型及其构造函数，它们的类型中没有提到任何公理，因此`'t1' does not depend on any axioms`。`t2`使用了`Classical.em`，因此继承了它的三个公理；其余常量`Or.elim`、`id`和`absurd`不增加新的公理：`'t2' depends on axioms: [propext, Classical.choice, Quot.sound]`。Lean 4.36.0 打印以下两行。
:::

::: solution exr:lkern-heights
在 Lean 4.36.0 中，`a`的高度为 2：其值`OfNat.ofNat Nat 1 (instOfNatNat 1)`引用了`instOfNatNat`，高度为 1，以及`OfNat.ofNat`，一个`abbrev`，后者不计入。`b`的高度为 3，来自`a`和`instAddNat`，两者高度均为 2，而`c`的高度为 4。因此，`c`具有最大的高度。

检查`c ≡ b`时，第 1 到第 4 步都没有给出结论：常数不同，而且`Nat`不是命题。到第 5 步，两边的最外层都是普通定义，而`c`的高度更大，于是内核把`c`展开为`b`。快速检验发现`b`与`b`相等。内核从不展开`b`，因而也从不展开`a`。Lean 接受`example : c = b := rfl`。
:::

::: solution exr:lkern-eta-pair
源项`p.1`是`Prod.fst p`，即一个值等于投影`proj Prod 0 p`的定义。对于`p ≡ (p.1, p.2)`，第 1 到第 8 步都没有给出结论：`p`是变量，右边以构造函数`Prod.mk`开头，两边的头部都不适用 δ 步。第 9 步是结构的 η 规则，它比较`Prod.fst p`与`proj Prod 0 p`、比较`Prod.snd p`与`proj Prod 1 p`，每次比较各经过一个 δ 步后成功。

对于这两个函数，第 1 步的快速检验会逐个部分地比较两个 λ 项。两边的定义域都是`Nat × Nat`，函数体分别是`q`和`(q.1, q.2)`，其中的新变量是`q`，这又是第一次出现的那种检查。所以这两次检查都用结构的 η 规则，都没有用函数的 η 规则，因为第二次比较的两边也都是 λ 项。只有当一边不是 λ 项时，才需要函数的 η 规则，比如`f ≡ fun x => f x`中的变量`f`。
:::

::: solution exr:lkern-axioms-std
`Nat.add_comm`是对第二个参数递归来证明的，用到引理`Nat.zero_add`和`Nat.succ_add`，这两个引理也是对第二个参数递归证明的。递归会编译成`Nat`的递归子，改写则变成`Eq.mpr`和`congrArg`。这些常量都不依赖公理，因此这个列表是空的。

在`Classical.em`中，`Classical.choice`通过`choose`和`choose_spec`进入，这些定义了$u$、$v$及其性质。`propext`在`hpred`中出现，其中它由两个蕴含关系构成$U\,x = V\,x$。`Quot.sound`通过`funext`进入，将这些方程转化为$U = V$（@thm:lkern-funext）。
:::

::: solution exr:lkern-funext-steps
它们并非定义上相等。检查会在变量`n`处比较函数体`0 + n`和`n`，而`Nat.add 0 n`停滞不动，因为`Nat.add`是对第二个参数递归的。Lean 因此拒绝`rfl`关于`f = g`的证明。

该证明是@thm:lkern-funext的项，代入$E\,k\,k' := \forall x,\ k\,x = k'\,x$、$e := \lambda q\,x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\lambda k\,k'\,p.\,p\,x)\,q$和$h := \mathrm{Nat.zero\_add}$，其类型为$\forall n,\ 0 + n = n$，经过 β 步即为$E\,f\,g$。项$\mathrm{congrArg}\,e\,(\mathrm{Quot.sound}\,h)$的类型是$e\,(\mathrm{Quot.mk}\,E\,f) = e\,(\mathrm{Quot.mk}\,E\,g)$，内核把它与$f = g$比较。两者都以`Eq`为头部，所以第 7 步比较参数。左边经过一个 β 步，将$e\,(\mathrm{Quot.mk}\,E\,f)$变成 λ 项$\lambda x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\ldots)\,(\mathrm{Quot.mk}\,E\,f)$。这里$f$也是 λ 项，因此快速检验会比较函数体，不需要函数的 η。`Quot.lift`的 ι 步给出$(\lambda k.\,k\,x)\,f$，再经过两个 β 步得到$0 + x$，即$f$的函数体。右边同样如此，代以$g$和$x$。在 Lean 中，把库里的`let`展开写出后：

```lean
theorem funext' {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}
    (h : ∀ x, f x = g x) : f = g :=
  let eqv (f g : (x : α) → β x) : Prop := ∀ x, f x = g x
  let extfunApp (q : Quot eqv) (x : α) : β x :=
    Quot.lift (fun (f : (x : α) → β x) => f x) (fun _ _ h => h x) q
  congrArg extfunApp (Quot.sound h)

theorem zfun : (fun n : Nat => 0 + n) = (fun n => n) := funext Nat.zero_add
```

`#print axioms`对两者都给出`[Quot.sound]`。
:::

::: solution exr:lkern-quot-iota
$F\,(\mathrm{Quot.mk}\,r\,7)$是$\mathrm{Quot.lift}\,(\lambda n.\,n \% 2)\,h\,(\mathrm{Quot.mk}\,r\,7)$。@eq:lkern-quot-iota的 ι 步得到$(\lambda n.\,n \% 2)\,7$，一个 β 步得到$7 \% 2$。这就是`HMod.hMod 7 2`，再经 δ 步展开为`Nat.mod 7 2`，@prop:lkern-nat-literals的算术运算给出字面量 1。右边`1`也展开为同一个字面量，因此`rfl`成功。

对变量`q`，项$\mathrm{Quot.lift}\,(\lambda n.\,n \% 2)\,h\,q$已处于弱头正规形：ι 步需要最后一个参数是`Quot.mk`，而`q`是变量。@def:lkern-defeq的任何一步都不能把它与字面量 1 联系起来，因此 Lean 拒绝`rfl`。而且对每个`q`都证明`F q = 1`也行不通，无论用`Quot.ind`还是别的办法，因为$F\,(\mathrm{Quot.mk}\,r\,8) = 0$。
:::

::: solution exr:lkern-read-export
表达式 19 到 21 分别是`s z`、`s (s z)`和`P (s (s z))`，第 23 行是`P two`。第 24 行是 Π 型，绑定器是`h`，名称 16，类型 21，体 23。由于体中不使用`bvar 0`，它其实是箭头`P (s (s z)) → P two`。第 25 行是`fun h : P (s (s z)) => h`，其体为`bvar 0`。最后一行是名称为 15 的定理，类型 24，值为 25：它就是`two_eq`。名称表与表达式表彼此独立，所以名称 16 和表达式 16 是不同的对象。检验时，内核推导出该值的类型`P (s (s z)) → P (s (s z))`，并与第 24 行比较，这需要`P (s (s z)) ≡ P two`：两个 δ 步`two`和`twice`，两个 β 步，以及@sec:lkern-print-axioms的轨迹。
:::

::: solution exr:lkern-native-decide
对`theorem nd : (12345 : Nat) * 6789 = 83810205 := by native_decide`，Lean 4.36.0 打印`'nd' depends on axioms: [nd._native.native_decide.ax_1_1]`。该公理的类型是`decide (12345 * 6789 = 83810205) = true`，`nd`的值是`of_decide_eq_true`作用于实例`instDecidableEqNat`和该公理所得。`checkaxioms`拒绝`nd`，因为该公理不属于那三者（@prop:m3l-axioms-check）。这个命题为真，但它的证明依赖编译器的一次运行，而内核并没有检查这次运行。再看一个假命题：设置`def liar (n : Nat) : Bool := true`和`@[implemented_by liar] def g (n : Nat) : Bool := false`后，`native_decide`证明`g 0 = true`，而`rfl`证明`g 0 = false`，由这两者得到`False`。属性`implemented_by`使这一切成为可能。
:::

::: solution exr:lkern-compute-axioms
取文件

```lean
theorem c1 : 2 + 2 = 4 := rfl
theorem c2 (f : Nat → Nat) : (fun x => f x + 0) = f := funext fun _ => rfl
theorem c3 (p : Prop) : p ∨ ¬p := Classical.em p
```

用`lean Cmp.lean -o Cmp.olean`编译它，再用`LEAN_PATH=. leanexport Cmp -- c1 c2 c3 > cmp.ndjson`导出，会写出 3,672 行、160 个声明。然后`lkern -axioms -only c1,c2,c3 cmp.ndjson`打印

```text
read 3672 lines, 160 declarations
'c1' does not depend on any axioms
'c2' depends on axioms: [Quot.sound]
'c3' depends on axioms: [propext, Classical.choice, Quot.sound]
```

而在 Lean 4.36.0 中，`#print axioms`也打印同样的三行。`c1`靠字面量上的算术即可检验，`c2`使用了`funext`，因此`Quot.sound`成立，而`c3`使用了`Classical.em`。`lkern -check cmp.ndjson`立即停止并报告`stopped: Eq has universe parameters`。导出时先列出依赖项，而`Eq`是@alg:lkern-check片段之外的第一个声明；该片段没有宇宙参数，也没有归纳类型。
:::

::: solution exr:lkern-diaconescu-lean
这个证明用`Classical.choose`和`Classical.choose_spec`代替了`Classical.em`：

```lean
theorem diaconescu (p : Prop) : p ∨ ¬p := by
  let U : Prop → Prop := fun x => x = True ∨ p
  let V : Prop → Prop := fun x => x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  have hu : U (Classical.choose exU) := Classical.choose_spec exU
  have hv : V (Classical.choose exV) := Classical.choose_spec exV
  -- if p holds, U = V, so the two choices are equal
  have same : p → Classical.choose exU = Classical.choose exV := by
    intro hp
    have hUV : U = V := funext fun x =>
      propext ⟨fun _ => Or.inr hp, fun _ => Or.inr hp⟩
    have hch : ∀ (eU : ∃ x, U x) (eV : ∃ x, V x),
        Classical.choose eU = Classical.choose eV := by
      rw [hUV]; intro _ _; rfl
    exact hch exU exV
  rcases hu with hu | hp
  · rcases hv with hv | hp
    · right
      intro hp
      have e := same hp
      rw [hu, hv] at e
      exact e ▸ trivial
    · exact Or.inl hp
  · exact Or.inl hp
```

Lean 4.36.0 接受它，`#print axioms diaconescu`打印`[propext, Classical.choice, Quot.sound]`。`rw [hUV]`之后的`rfl`是证明无关性：两边都是$\exists x,\ V\,x$的证明上的`choose`。最后一行把$\mathrm{True} = \mathrm{False}$变成`False`的证明。
:::

::: solution exr:lkern-diaconescu-bool
设$U\,b := (b = \mathrm{true}) \vee p$和$V\,b := (b = \mathrm{false}) \vee p$。由它们的左端，`true`和`false`都成立；选择公理给出$u$和$v$，它们满足$U\,u$和$V\,v$。若$p$成立，则对每个$b$都有$U\,b \leftrightarrow V\,b$，`propext`给出$U\,b = V\,b$，函数外延性给出$U = V$，再像@thm:lkern-diaconescu的证明那样，由证明无关性得到$u = v$。若$U\,u$或$V\,v$的右端成立，则$p$。否则$u = \mathrm{true}$和$v = \mathrm{false}$，并且$u \neq v$，所以$\neg p$。

只有步骤 $u \neq v$ 变了：`true` 和`false` 是`Bool` 的不同构造子，`Bool.noConfusion` 反驳了`true = false`，不需要绕道`False` 的证明。这个证明仍然用到`propext`：$U\,b$ 和$V\,b$ 是不同的命题，并不定义相等，而$U = V$ 需要它们相等；我们并不证明每个证明都需要这一步。在 Lean 4.36.0 中，此版本依赖`[propext, Classical.choice, Quot.sound]`。
:::

::: solution exr:lkern-funext-proof
在@thm:lkern-funext 的证明中，内核通过 β-、ι- 和 β-步，把$e\,(\mathrm{Quot.mk}\,E\,f)$ 变成$\lambda x.\,f\,x$，同样的步骤把$e\,(\mathrm{Quot.mk}\,E\,g)$ 变成$\lambda x.\,g\,x$。两个 λ-项按它们的体来比较，所以函数没有 η 规则时，该项的类型与$(\lambda x.\,f\,x) = (\lambda x.\,g\,x)$ 定义相等，该项也就证明了这一等式。

假设对每个$f$，$f = \lambda x.\,f\,x$ 都是可证的。那么由上面的项，加上对称性和传递性，可得$f = \lambda x.\,f\,x = \lambda x.\,g\,x = g$，所以`funext` 成立。反过来，假设`funext`。由于$(\lambda y.\,f\,y)\,x$ 经一个 β-步归约为$f\,x$，$\lambda x.\,\mathrm{rfl}$ 证明了$\forall x,\ f\,x = (\lambda y.\,f\,y)\,x$，再由`funext` 得到$f = \lambda x.\,f\,x$。
:::

::: solution exr:lkern-axiom-closure-go
设$G$ 为图，其边是@def:lkern-axiom-dependency 的使用，`Deps` 列出了这些使用。那么$D(d)$ 是从$d$ 出发、在$G$ 中可达的公理集合。Tarjan 方法输出强连通分量，使得每个分量排在它所指向的每个分量之后。对分量$C$，程序把$S(C)$ 设为$C$ 中的公理，再加上对$C$ 有边的每个分量$C'$ 的$S(C')$。

我们对输出的顺序做归纳，证明对$C$中每个$d$都有$S(C) = D(d)$。每个有来自$C$的边的$C'$都在$C$之前，所以对其成员$d'$有$S(C') = D(d')$。从$d$出发的路径或者留在$C$中，或者通过一条边离开它到达某个$C'$。所以从$d$可达的公理在$C$中或在某个$D(d')$中，并且在$S(C)$中。反过来，$C$的成员彼此可达，并通过那条边到达每个$C'$，所以$S(C)$的每个元素都从$d$可达。一条公理在它自己的分量中，并且到达它自己。程序用`Cmp`（即`Name.lt`（@prop:lkern-print-axioms））对每个集合排序，并以同样的形式打印它。
:::

::: solution exr:lkern-eta-structure-proof
设 $s = S.\mathrm{mk}\,\vec{p}\,(\mathrm{proj}\,S\,0\,t) \dots (\mathrm{proj}\,S\,(n-1)\,t)$。首先让 $t$ 的头为一个定义。在第5步时，$s$ 的头是一个构造函数，$t$ 的头是一个定义，因此内核展开 $t$。设 $t_0 = t$，且设 $t_{j+1}$ 是 $t_j$ 经过一次 δ 步之后，以及 `whnf_core`，直到 $t_k$，其头不是定义。我们通过关于 $k - j$ 的归纳法证明检查能推出 $t_j \equiv s$。对于 $j = k$，检查在第9步达到状态 $t_k$，并比较 $\mathrm{proj}\,S\,i\,t$ 与 $\mathrm{proj}\,S\,i\,t_k$。这两个是同一字段的投影，第6步比较 $t$ 与 $t_k$，而这两个由相同的 $k$ δ 步连接。对于 $j < k$，$t_j \equiv s$ 的检查经过一次 δ 步变为 $t_{j+1} \equiv s$ 的检查，该检查通过归纳法成功。

现在设$t$ 的弱头范式为$S.\mathrm{mk}\,\vec{p}\,\vec{a}$。经 δ-步后，两边的头都是$S.\mathrm{mk}$，第 7 7 步比较参数。参数相等。$s$ 的字段$i$ 是$\mathrm{proj}\,S\,i\,t$，同样的 δ-步加上@def:lkern-whnf 的投影步把它化为$a_i$。所以参数相等，检查成功。
:::

::: solution exr:lkern-diaconescu1975
两个集合都是$\{0, 1\}$ 的子集，由公式$p$ 经分离得到。$0 \in A$ 且$1 \in B$，所以两者都非空，选择公理给出在$\{A, B\}$ 上的$f$，满足$f(A) \in A$ 和$f(B) \in B$。若$f(A) = 1$，则$1 = 0 \vee p$，所以$p$。若$f(B) = 0$，同样可得$p$。否则$f(A) = 0$ 且$f(B) = 1$。若$p$ 成立，由外延性得$A = \{0, 1\} = B$，于是$f(A) = f(B)$，矛盾；所以$\neg p$。每种情形下都有$p \vee \neg p$；该论证不用排中律：每次分支都依据$\{0, 1\}$ 中两个元素是否相等，而这是可判定的。

集合的外延性公理同时取代了`propext` 和`funext`：当$A$ 和$B$ 有相同的元素时，它使二者相等，正如`propext` 和`funext` 使$U$ 和$V$ 相等。由于$f$ 是集合上的函数，$f(A)$ 只依赖$A$；在 Lean 中，这一步需要证明无关性。Goodman 和 Myhill 为构造性集合论给出了这一证明 [@goodman1978]。
:::

::: solution exr:lkern-carneiro2019
取项$\mathrm{id}_\alpha\,(\mathrm{id}_\beta\,e)$，其中$\mathrm{id}_\tau : \tau \to \tau$。检查在类型$\beta$ 处接受$\mathrm{id}_\beta\,e$，因为$e : \gamma$ 且$\gamma \Leftrightarrow \beta$。接着在类型$\alpha$ 处接受$\mathrm{id}_\alpha\,(\mathrm{id}_\beta\,e)$，因为$\beta \Leftrightarrow \alpha$。该项经一个 δ-步和一个 β-步归约为$\mathrm{id}_\alpha\,e$。对这个项，检查需要$\gamma \Leftrightarrow \alpha$，但该条件不成立，所以它在类型$\alpha$ 处拒绝该项，并且在所有类型处都拒绝。因此，归约不保持内核所判定的关系下的类型，虽然它保持有传递性的定义相等。这是 Carneiro 第 3.1.2 节的例子 [@carneiro2019]，而@sec:cic-limits 给出了这种类型的$\alpha$、$\beta$ 和$\gamma$。
:::
