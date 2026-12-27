---
title: 答案与解法
---

## 自我检测

::: answer chk:indt-recursor
1. 三个次要前提，每个构造子一个。`succ`的分支有一个假设`motive o`，`lim`的分支有一个假设`(a : Nat) → motive (f a)`，即每个分支都有一个动机的值。
2. `Nat.rec z s (Nat.succ n) ⟶ s n (Nat.rec z s n)`.
:::

::: answer chk:indt-w
1. 标签`Option α`，在`none`处无分支，在`some a`处有一个分支：$B\,\mathrm{none} = \mathrm{Empty}$和$B\,(\mathrm{some}\,a) = \mathrm{Unit}$。
2. 树$\mathrm{sup}\,\mathrm{zero}\,e$，只有一片叶子，标号为`zero`。
:::

## 解答

::: solution exr:indt-bool-rec
`Bool`有构造函数`false`和`true`，二者都无参数，因此每个小前提都是动机在相应构造函数处的取值：
```text
Bool.rec : {motive : Bool → Sort u} → motive Bool.false → motive Bool.true → (t : Bool) → motive t
  Bool.rec x y Bool.false ⟶ x
  Bool.rec x y Bool.true ⟶ y
```
取动机`fun _ => A`，其类型为`A → A → Bool → A`，ι规则就是条件语句的规则：`Bool.rec x y b`是`if b then y else x`。注意顺序：在Lean的声明中，`false`排在最前面。
:::

::: solution exr:indt-iota-tree
`node`的ι规则给出
$$ \mathrm{Tree.rec}\,z\,s\,t \to_\iota s\,\mathrm{leaf}\,7\,\mathrm{leaf}\,(\mathrm{Tree.rec}\,z\,s\,\mathrm{leaf})\,(\mathrm{Tree.rec}\,z\,s\,\mathrm{leaf}), $$
再按`leaf`的规则走两步，得到$s\,\mathrm{leaf}\,7\,\mathrm{leaf}\,z\,z$。一共三步。而$t$有三个`Tree`的构造子：一个`node`，两个`leaf`，正如@prop:indt-iota所说。数字7不是`Tree`的构造子。
:::

::: solution exr:indt-which-positive
1. 严格为正：`T`是参数类型的结果，绑定类型`Nat`中不含`T`。
2. 不严格为正：`T`位于`T → Nat`中箭头的左侧。
3. 不严格为正：`T`出现在绑定类型`Nat → T`中。就位置而言它是正的，位于两个箭头的左侧；但@def:indt-positive要求任何绑定中都不出现`T`。
4. 严格为正：`Nat`和`Fin n`中都不含`T`，第三个参数是`T`。
5. 按@def:indt-positive，这不算严格为正：`T`出现在`Prod`的参数中。Lean接受该声明，把它当作嵌套类型，因为`Prod`以严格正的方式使用其参数（第9章）。

该程序给出相同的判定：对 2 和 3，它输出`T occurs to the left of an arrow`；对 5，它输出`T occurs inside an argument of Prod, in Prod T T`。
:::

::: solution exr:indt-cases-on
去掉假设：`casesOn n z s = Nat.rec (motive := motive) z (fun k _ => s k) n`。于是`casesOn 0 z s`经一个ι步变为`z`；`casesOn (k + 1) z s`经一个ι步变为`(fun k _ => s k) k (Nat.rec z (fun k _ => s k) k)`，再经两个β步变为`s k`。前驱是`casesOn (motive := fun _ => Nat) n 0 (fun k => k)`。对`k`的递归调用仍由ι步触发，但从未被用到，因此惰性求值策略永远不会计算它。
:::

::: solution exr:indt-add-mul
拿
$$ \begin{gathered} \mathit{add} = \lambda m{:}\mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,m\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.S\,r)\,n, \\ \mathit{mul} = \lambda m{:}\mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,0\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.\mathit{add}\,r\,m)\,n. \end{gathered} $$
对于$\mathit{add}\,\underline{m}\,\underline{n}$，求值器走两个β步得到$R\,\underline{m}\,g\,\underline{n}$。每一次对$\underline{n}$的$S$都产生一个ι步，并为$g\,k\,r$产生两个β步；最后一次$0$产生一个ι步。合计$2n + 2$个β步和$n + 1$个ι步。

对于$\mathit{mul}\,\underline{m}\,\underline{n}$，在前两个β步之后，每一次对$\underline{n}$的$S$都产生一个ι步，为该情形产生两个β步，然后在$r$为递归项时进行$\mathit{add}\,r\,\underline{m}$。该加法需要两个β步，$m$个ι步（每个各需两个β步），以及在$0$处返回$r$的一个ι步。最后一次对$\underline{n}$的$0$产生一个ι步。所以共有$2 + n(2m + 4)$个β步和$n(m + 2) + 1$个ι步。`ExampleNormalize_counts`打印

```text
add 2 3  : N = 5     8 β   4 ι
add 3 2  : N = 5     6 β   3 ι
mul 2 3  : N = 6    26 β  13 ι
mul 3 2  : N = 6    22 β  11 ι
```

正如公式所示。$\mathit{mul}$的步数随$m n$增长，因为外层递归的每一步都要在$\underline{m}$上运行$\mathit{add}$。
:::

::: solution exr:indt-tree-rec
`size`和`mirror`的动机不依赖于树。证明采用的动机是`fun t => size (mirror t) = size t`，其中`node`的情形得到两个归纳假设：

```lean
noncomputable def Tree.size {α : Type} (t : Tree α) : Nat :=
  Tree.rec (motive := fun _ => Nat) 0 (fun _ _ _ sl sr => sl + sr + 1) t
noncomputable def Tree.mirror {α : Type} (t : Tree α) : Tree α :=
  Tree.rec (motive := fun _ => Tree α) Tree.leaf (fun _ a _ ml mr => Tree.node mr a ml) t
theorem size_mirror {α : Type} (t : Tree α) : Tree.size (Tree.mirror t) = Tree.size t :=
  Tree.rec (motive := fun t => Tree.size (Tree.mirror t) = Tree.size t) rfl
    (fun l _ r hl hr => by
      show Tree.size (Tree.mirror r) + Tree.size (Tree.mirror l) + 1 = Tree.size l + Tree.size r + 1
      rw [hl, hr]; omega) t
```

在`leaf`处，两边经ι步都化为`0`，因此`rfl`证明了该情形。在`node l a r`处，ι步把目标化为`show`之后的形式，再加上假设`hl`和`hr`以及加法的交换律，证明就完成了。
:::

::: solution exr:indt-nat-w-bool
1. 设$e : \mathrm{Empty} \to N$是空类型上的函数，并设$\mathrm{zero} = \mathrm{sup}\,\mathrm{false}\,e$和$\mathrm{succ}\,w = \mathrm{sup}\,\mathrm{true}\,(\lambda \_.\,w)$。$\mathit{dbl} = \mathrm{W.rec}\,s$中$s : (a : \mathrm{Bool}) \to (B\,a \to N) \to (B\,a \to N) \to N$的情形是对标签作分情况讨论，即$s\,\mathrm{false}\,f\,h = \mathrm{zero}$和$s\,\mathrm{true}\,f\,h = \mathrm{succ}\,(\mathrm{succ}\,(h\,()))$，用`Bool.rec`、取动机$\lambda a.\,(B\,a \to N) \to (B\,a \to N) \to N$。然后$\mathit{dbl}\,(\mathrm{succ}\,w) \to_\iota s\,\mathrm{true}\,(\lambda \_.\,w)\,(\lambda b.\,\mathit{dbl}\,w)$化为$\mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,w))$，$\mathit{dbl}\,\mathrm{zero}$化为$\mathrm{zero}$。
2. $\mathit{dbl}\,(\mathrm{succ}\,\mathrm{zero})$经$\mathrm{W}$的一个ι步、`Bool`的一个ι步以及一些β步化为$\mathrm{succ}\,(\mathrm{succ}\,(\mathit{dbl}\,\mathrm{zero}))$，再经各一个ι步和β步化为$\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})$。
3. 对每个$f$都有$\mathit{dbl}\,(\mathrm{sup}\,\mathrm{false}\,f) \to_\iota s\,\mathrm{false}\,f\,(\dots) \to \mathrm{zero}$，因为`false`的情形不看$f$。但$\mathrm{sup}\,\mathrm{false}\,f = \mathrm{sup}\,\mathrm{false}\,e$要求$f = e$，而`Empty`上的两个函数只有靠函数外延性才相等，正如@prop:indt-nat-w的证明中那样。对于变量$f$，项$\mathrm{sup}\,\mathrm{false}\,f$和$\mathrm{sup}\,\mathrm{false}\,e$是不同的正规形式，因此它们不按定义相等。所以$\mathit{dbl}$无法区分这些树，但它们的等式需要证明，而函数外延性给出了证明。
:::

::: solution exr:indt-ev
1. 动机要接受索引：
```text
Ev.rec : {motive : (a : Nat) → Ev a → Prop} → motive 0 Ev.zero → ((n : Nat) → (h : Ev n) → motive n h → motive (n + 2) (Ev.add_two n h)) → {a : Nat} → (t : Ev a) → motive a t
```
2 和 3。第一种情况：`add_two`的情形把$n = k + k$变成$n + 2 = (k + 1) + (k + 1)$。第二种情况：动机`fun n _ => n ≠ 1 ∧ n ≠ 3`在 0 处成立，由$n \ne 1$可推出$n + 2 \ne 3$：

```lean
theorem Ev.half {n : Nat} (h : Ev n) : ∃ k, n = k + k :=
  Ev.rec (motive := fun n _ => ∃ k, n = k + k) ⟨0, rfl⟩
    (fun n _ ⟨k, hk⟩ => ⟨k + 1, by omega⟩) h
theorem not_ev_three : ¬ Ev 3 := fun h =>
  (Ev.rec (motive := fun n _ => n ≠ 1 ∧ n ≠ 3) ⟨by decide, by decide⟩
    (fun n _ ⟨h1, _⟩ => ⟨by omega, by omega⟩) h).2 rfl
```

单靠动机`fun n _ => n ≠ 3`不够：`add_two 1 h`的情形需要$1 \ne 3 \to 3 \ne 3$。
:::

::: solution exr:indt-sigma
取动机$\lambda \_.\,\alpha$，设$\mathrm{fst} = \lambda s.\,\mathrm{Sigma.rec}\,(\lambda a\,b.\,a)\,s$。取动机$\lambda s.\,\beta\,(\mathrm{fst}\,s)$，设$\mathrm{snd} = \lambda s.\,\mathrm{Sigma.rec}\,(\lambda a\,b.\,b)\,s$。递归子要求一个类型为$(a : \alpha) \to (b : \beta\,a) \to \beta\,(\mathrm{fst}\,(\mathrm{mk}\,a\,b))$的情形。情形$\lambda a\,b.\,b$的类型是$(a : \alpha) \to \beta\,a \to \beta\,a$，二者一致只是因为$\mathrm{fst}\,(\mathrm{mk}\,a\,b) \to_\iota a$，正如@prop:indt-projection的证明中在$m = 2$时那样。在Lean中：

```lean
noncomputable def fst' {α : Type} {β : α → Type} (s : Sigma β) : α :=
  Sigma.rec (motive := fun _ => α) (fun a _ => a) s
noncomputable def snd' {α : Type} {β : α → Type} (s : Sigma β) : β (fst' s) :=
  Sigma.rec (motive := fun s => β (fst' s)) (fun _ b => b) s
```
:::

::: solution exr:indt-acc-nat
在 0 处没有$m < 0$。在$n + 1$处，设$m < n + 1$。要证明`Acc (· < ·) m`，先应用`Acc.intro`并取$k < m$；于是得到$k < n$，而$n$处的假设给出`Acc (· < ·) k`。$n + 1$处的动机给出$n$处的结论：

```lean
theorem acc_lt (n : Nat) : Acc (· < ·) n :=
  Nat.rec (motive := fun n => ∀ m, m < n → Acc (· < ·) m)
    (fun m h => absurd h (Nat.not_lt_zero m))
    (fun n ih m h => Acc.intro m fun k hk => ih k (by omega)) (n + 1) n (Nat.lt_succ_self n)
```

单靠动机`fun n => Acc (· < ·) n`行不通：$n + 1$处的情形需要对每个$k < n + 1$都有`Acc`，而假设只对$n$给出了它。
:::

::: solution exr:indt-compute
`indt -all`接受十二个声明，拒绝`D`、`Bad`、`P`和`Rose`，并给出@sec:indt-positivity中的消息。请在一个单独的命名空间中声明`Tree`、`Ord`、`Vec`、`Fin`和`Point`，因为Lean和Mathlib已把名称`Tree`、`Ord`和`Fin`用于别的东西。然后对于这些以及`Nat`、`Bool`和`List`，在设定`set_option pp.fieldNotation false`的情况下，Lean打印出的类型在各处都相同：

1. 打开 Mathlib 后，Lean 用 `ℕ` 表示 `Nat`。它将宇宙层级命名为 `u_1` 和 `u_2`。其 `List` 接受 `α : Type u_2`，因为核心 `List` 在每个宇宙中均有定义。
2. Lean用自身的符号表示构造函数：`false`、`true`、`[]`、`head :: tail`和`{ x := x, y := y }`表示`Point.mk x y`。它把同类型的绑定变量归为一组，如`(x y : ℕ)`。
3. `Empty.rec`的动机需要显式给出，因为没有任何情形能把它确定下来。
4. 对于`Ev`和`Acc`，其类型落在`Prop`中，Lean用`∀`书写Π类型，并把证明隐藏为结果中的`⋯`。
5. Lean的`Acc.rec`的动机落在`Sort u_1`，而不是`Prop`：`Acc`可以消去到任何类型层，这条规则第10章会解释。Lean的`Acc`也取`α : Sort u_2`，并写作`Acc r y`，而程序写作`Acc α r y`。
6. Lean的`WType.rec`形状与`W.rec`相同，只是用`WType.mk`代替了`W.mk`。

这些差别没有一处是规则上的差别。
:::

::: solution exr:indt-lean-wtype
`WType.elim`的情形收到一个标签和各个分支的值，二者构成一个依赖对：

```lean
def TreeB (α : Type) : Option α → Type
  | none => Empty
  | some _ => Bool
abbrev WTree (α : Type) := WType (TreeB α)
def WTree.leaf {α : Type} : WTree α := ⟨none, Empty.elim⟩
def WTree.node {α : Type} (l : WTree α) (a : α) (r : WTree α) : WTree α :=
  ⟨some a, fun b : Bool => cond b r l⟩

def WTree.size {α : Type} : WTree α → Nat :=
  WType.elim Nat fun
    | ⟨none, _⟩ => 0
    | ⟨some _, f⟩ => f false + f true + 1
theorem WTree.size_node {α : Type} (l : WTree α) (a : α) (r : WTree α) :
    WTree.size (WTree.node l a r) = WTree.size l + WTree.size r + 1 := rfl
example : WTree.size (WTree.node WTree.leaf 5 (WTree.node WTree.leaf 6 WTree.leaf)) = 2 := rfl

#check @WType.equivSigma  -- {α : Type u_1} → (β : α → Type u_2) → WType β ≃ (a : α) × (β a → WType β)
example {α : Type} {β : α → Type} (a : α) (f : β a → WType β) :
    (WType.equivSigma β).symm ⟨a, f⟩ = WType.mk a f := rfl
```

`node`的等式由`rfl`成立，因为`WType.elim`按结构递归定义，且ι步把两边都化简。这个等价关系从一棵树到它的标签和各分支，再由`WType.mk`返回；两个方向都是一个ι步，所以逆由`rfl`得`WType.mk`。
:::

::: solution exr:indt-family-rec-type
对于一族类型，构造子的类型是$c : (\vec{a} : \vec{A}) \to T\,\vec{p}\,\vec{e}$，递归参数的类型是$A_l = (\vec{y} : \vec{B}) \to T\,\vec{p}\,\vec{\imath}_l$。它的小前提是
$$ M_c = (\vec{a} : \vec{A}) \to H_{l_1} \to \cdots \to H_{l_q} \to \mathrm{motive}\,\vec{e}\,(c\,\vec{a}), \qquad H_l = (\vec{y} : \vec{B}) \to \mathrm{motive}\,\vec{\imath}_l\,(a_l\,\vec{y}), $$
而递归子的类型以$\{\vec{\imath}\} \to (t : T\,\vec{p}\,\vec{\imath}) \to \mathrm{motive}\,\vec{\imath}\,t$结尾。ι规则是$T.\mathrm{rec}\,\vec{f}\,\{\vec{e}\}\,(c_j\,\vec{a}) \to f_j\,\vec{a}\,\vec{h}$，其中$h_l = \lambda \vec{y}.\,T.\mathrm{rec}\,\vec{f}\,\{\vec{\imath}_l\}\,(a_l\,\vec{y})$。

如果左边有类型，那么$c_j\,\vec{a} : T\,\vec{p}\,\vec{e}$，因此隐式索引是$\vec{e}$，而左边的类型是$\mathrm{motive}\,\vec{e}\,(c_j\,\vec{a})$。在右边，$f_j\,\vec{a}$的类型是$H_{l_1} \to \cdots \to \mathrm{motive}\,\vec{e}\,(c_j\,\vec{a})$。在$\vec{y} : \vec{B}$之下，项$a_l\,\vec{y}$的类型是$T\,\vec{p}\,\vec{\imath}_l$，因此在索引$\vec{\imath}_l$处递归子可以应用，从而$h_l : H_l$。其证明就是@thm:indt-recursor-type的证明，只是把索引一路带着。

对于`Vec`，步骤是`Vec.rec nil cons {n + 1} (Vec.cons a v) ⟶ cons a v (Vec.rec nil cons {n} v)`，且`v : Vec α n`成立。左边具有类型`motive (n + 1) (Vec.cons a v)`。在右边，`cons : (a : α) → {n : Nat} → (v : Vec α n) → motive n v → motive (n + 1) (Vec.cons a v)`得到`a`，`v`以及假设`Vec.rec nil cons v : motive n v`，因此右边具有相同的类型。
:::

::: solution exr:indt-negative-bool
设 $d = \lambda e.\,\mathrm{not}\,(\mathrm{unmk}\,e\,e) : E \to \mathrm{Bool}$ 和 $b = d\,(\mathrm{mk}\,d)$。则
$$ b \to_\beta \mathrm{not}\,(\mathrm{unmk}\,(\mathrm{mk}\,d)\,(\mathrm{mk}\,d)) \to \mathrm{not}\,(d\,(\mathrm{mk}\,d)) = \mathrm{not}\,b, $$
所以由自反性可知$b = \mathrm{not}\,b$成立。对布尔值$x$作情况分析，可得$x \ne \mathrm{not}\,x$：两种情况分别是$\mathrm{true} \ne \mathrm{false}$和$\mathrm{false} \ne \mathrm{true}$，由于构造子不同，两种情况下都成立。由$x = b$可得`False`。这是康托尔式的论证：$\mathrm{mk}$会是从$E \to \mathrm{Bool}$到$E$的、有左逆的映射。它只需要一个含两个不同值的类型，而不需要不可谓词类型，而且项$b$没有正规形，正如@thm:indt-negative第1部分所述。程序以`E occurs to the left of an arrow, in E`拒绝这个声明。
:::

::: solution exr:indt-w-initial-list
$X \mapsto 1 + \alpha \times X$在$C$上的代数由一个值$c_0 : C$和一个函数$c_1 : \alpha \to C \to C$组成。设$h = \mathrm{List.rec}\,c_0\,(\lambda x\,t\,r.\,c_1\,x\,r)$，即右折叠。根据定义，ι-规则给出$h\,[\,] \equiv c_0$和$h\,(x :: t) \equiv c_1\,x\,(h\,t)$。设$k$满足同样的两个方程，通过向`Prop`的`List.rec`证明$k\,l = h\,l$。在$[\,]$处，两边都等于$c_0$。在$x :: t$处，假设是$k\,t = h\,t$，并且
$$ k\,(x :: t) = c_1\,x\,(k\,t) = c_1\,x\,(h\,t) = h\,(x :: t). $$
中间的步骤重写的是一个值，而不是函数。在列表的W型中，`some x`处的分支构成函数$\mathrm{Unit} \to \mathrm{W}$，那里的步骤是$k \circ f = h \circ f$，这需要函数外延性。`List`把尾部作为类型`List α`本身的参数，且$r = 0$。
:::

::: solution exr:indt-compile-alt
取动机`fun _ => Int`，使得在`List.below`中$b_{x :: t} = \langle g\,t, b_t \rangle$。设$F$为情况分析
$$ F\,[\,]\,b = 0, \qquad F\,[a]\,b = a, \qquad F\,(a :: c :: l)\,b = a - c + b.2.1. $$
$b$的类型依赖于列表。在最后一种情况下，由ι-步骤，$b : \mathrm{List.below}\,(a :: c :: l)$展开为对$\langle v, \langle w, b' \rangle \rangle$的类型，其中$v$是$c :: l$处的值，$w$是$l$处的值。由@prop:indt-compile，$g\,l \equiv F\,l\,b_l$，所以$g\,[\,] \equiv 0$、$g\,[a] \equiv a$和$g\,(a :: c :: l) \equiv a - c + (b_{a :: c :: l}).2.1 = a - c + g\,l$，即`alt`的方程。对于$l = [5, 3, 2]$，$b_l = \langle g\,[3, 2], \langle g\,[2], \langle g\,[\,], () \rangle \rangle \rangle$，以及$g\,[5, 3, 2] \equiv 5 - 3 + g\,[2] \equiv 2 + 2 = 4$。
:::

::: solution exr:indt-dybjer1994
形成规则是 $T : I \to \mathrm{Type}$。构造器的类型为
$$ c : (\vec{a} : \vec{A}) \to \big((\vec{y} : \vec{B}_1) \to T\,(e_1(\vec{a}, \vec{y}))\big) \to \cdots \to \big((\vec{y} : \vec{B}_q) \to T\,(e_q(\vec{a}, \vec{y}))\big) \to T\,(e_0(\vec{a})), $$
其中$T$不出现在任何$\vec{A}$、$\vec{B}_l$或$e_l$中。用$u_1, \dots, u_q$表示递归参数。消去规则取一个动机$C : (i : I) \to T\,i \to \mathrm{Type}$，并对每个构造子给出一个分支
$$ (\vec{a} : \vec{A}) \to (\vec{u}) \to \big((\vec{y} : \vec{B}_1) \to C\,(e_1(\vec{a}, \vec{y}))\,(u_1\,\vec{y})\big) \to \cdots \to C\,(e_0(\vec{a}))\,(c\,\vec{a}\,\vec{u}), $$
并给出 $\mathrm{rec} : (i : I) \to (t : T\,i) \to C\,i\,t$。等式规则是 $\mathrm{rec}\,(e_0(\vec{a}))\,(c\,\vec{a}\,\vec{u}) = f_c\,\vec{a}\,\vec{u}\,(\lambda \vec{y}.\,\mathrm{rec}\,(e_l(\vec{a}, \vec{y}))\,(u_l\,\vec{y}))_l$，并由 @exr:indt-family-rec-type的参数保持类型。此处非递归参数在前，如同Dybjer的方案。

对于`Vec α`，$I = \mathbb{N}$：`nil`没有参数，且$e_0 = 0$，而`cons`有$\vec{a} = (a, n)$，一个$u : T\,n$和$e_0 = n + 1$。对于`Fin`，`zero`有$\vec{a} = (n)$和$e_0 = n + 1$，而`succ`有$\vec{a} = (n)$、$u : T\,n$和$e_0 = n + 1$。对于`Ev`，`zero`有$e_0 = 0$，而`add_two`有$\vec{a} = (n)$、$u : T\,n$和$e_0 = n + 2$。

索引$e_l$只能使用$\vec{a}$和$\vec{y}$。像$c : (u : T\,0) \to T\,(\mathit{size}\,u) \to T\,1$这样的构造子，其第二个索引使用了递归参数$u$，需要$T$上的函数$\mathit{size}$，它和$T$一起定义，并且不在该方案之内。
:::

::: solution exr:indt-paulinmohring1993
设$a : A$。定义$f = \mathrm{Or.rec}\,(\lambda \_.\,\mathrm{true})\,(\lambda \_.\,\mathrm{false}) : A \vee A \to \mathrm{Bool}$，其动机$\lambda \_.\,\mathrm{Bool}$位于`Type`中。ι-规则给出$f\,(\mathrm{Or.inl}\,a) \equiv \mathrm{true}$和$f\,(\mathrm{Or.inr}\,a) \equiv \mathrm{false}$。项$\mathrm{Or.inl}\,a$和$\mathrm{Or.inr}\,a$是同一命题$A \vee A$的证明，所以由证明无关性二者相等，再由同余得到$\mathrm{true} = f\,(\mathrm{Or.inl}\,a) = f\,(\mathrm{Or.inr}\,a) = \mathrm{false}$，这就证明了`False`。Lean把证明无关性作为定义相等性的规则，Coq则可以把它作为公理加入；两者都拒绝`Or.rec`带`Type`中的动机。

错误在于，$f$的值区分了两种证明。归纳命题在没有任何函数能做到这一点时，可以消去到`Type`：当它没有构造子，或只有一个构造子，且其参数全是证明，或出现在其结果类型的索引中时。`False`、`True`、`And`、`Eq`和`Acc`属于此类。第10章陈述了这条规则。
:::
