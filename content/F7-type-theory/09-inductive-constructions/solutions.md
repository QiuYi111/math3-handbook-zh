---
title: 答案与解法
---

## 自查

::: answer chk:cic-rules
1. $\mathrm{Prop}$的类型是$\mathrm{Sort}\,1$，$A : \mathrm{Prop}$的排序是$\mathrm{Sort}\,0$，所以$\Pi A{:}\mathrm{Prop}.\,A$的排序是$\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$。$\mathrm{Type}$的类型是$\mathrm{Sort}\,2$，$A : \mathrm{Type}$的排序是$\mathrm{Sort}\,1$，所以$\Pi A{:}\mathrm{Type}.\,A$的排序是$\mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Type}\,1$。
2. 一步 δ 展开$\mathrm{add}$，两步 β 得到$\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,2\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,0$，一步 ι 得到$2$。
:::

::: answer chk:cic-inductives
1. 是。$W\,\alpha : \mathrm{Type}\,1 = \mathrm{Sort}\,2$，所以$\ell = 2$。参数类型$\alpha \to \mathrm{Type}$的排序是$\mathrm{Sort}\,(\mathrm{imax}(1, 2)) = \mathrm{Sort}\,2$，且$2 \le 2$，因此条件 5 成立。其他条件成立，因为$W$不出现在参数类型中。
2. 即`RoseList.nil : RoseList`和`RoseList.cons : Rose → RoseList → RoseList`，它们是`List`的构造子，参数设为`Rose`，且把`List Rose`替换为`RoseList`。
:::

::: answer chk:cic-kernel
1. `δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec, β, β, ι Nat.rec`。一步 δ 和一步 β 得到`Nat.add 2 2`。因为`4`是构造子，内核会展开`Nat.add`，然后三轮 β、β、ι 让递归子依次经过$2 = \mathrm{Nat.succ}\,(\mathrm{Nat.succ}\,0)$，最后一步 ι 出现在参数的内层比较处。
2. 参数可转换时，两边无需展开即可相互转换；这项检验通常比计算快得多。即使检验失败，内核仍会继续展开，因此不会漏掉任何答案。
:::

## 解答

::: solution exr:cic-which-rule
1. 规则 const 给出$\mathrm{Nat.succ} : \mathrm{Nat} \to \mathrm{Nat}$和$\mathrm{Nat.zero} : \mathrm{Nat}$，根节点处的规则 app 给出$\mathrm{Nat.succ}\,\mathrm{Nat.zero} : \mathrm{Nat}$。
2. 规则 var 在上下文$x : \mathrm{Nat}$中给出$x : \mathrm{Nat}$。对 λ 的第二个前提，规则 Π 以层级$\mathrm{imax}(1, 1) = 1$两次应用于`Nat`的 const 规则，得到$\mathrm{Nat} \to \mathrm{Nat} : \mathrm{Type}$。根节点处的规则 λ 给出$\lambda x{:}\mathrm{Nat}.\,x : \mathrm{Nat} \to \mathrm{Nat}$。
3. 规则 sort 给出$\mathrm{Prop} : \mathrm{Sort}\,1$，规则 var 在上下文$A : \mathrm{Prop}$中给出$A : \mathrm{Prop}$。根节点处的规则 Π 给出层级$\mathrm{imax}(1, 0) = 0$，因此类型是$\mathrm{Prop}$。
:::

::: solution exr:cic-delta-step
δ步是$\mathrm{double} \to_\delta \lambda (n : \mathrm{Nat}).\,\mathrm{Nat.add}\,n\,n$。$\mathrm{double}\,1$经δ和β变为$\mathrm{Nat.add}\,1\,1$，再经δ和两次β步变为$\mathrm{Nat.rec}\,M\,1\,S\,1$，其中$M = \lambda \_.\,\mathrm{Nat}$和$S = \lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih}$，再经一次ι步变为$S\,0\,(\mathrm{Nat.rec}\,M\,1\,S\,0)$，再经两次β步变为
$$ \mathrm{Nat.succ}\,(\mathrm{Nat.rec}\,M\,1\,S\,0), $$
一个弱头正规形式，因为它的头是构造子。再在里面做一次ι步可得$\mathrm{Nat.succ}\,1 = 2$。`cic -conv 'double 1' -with 2`打印出`true`和步骤`δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec`：测试按参数比较$\mathrm{Nat.succ}\,(\ldots)$与$\mathrm{Nat.succ}\,1$，最后一步把参数归约。
:::

::: solution exr:cic-is-nested
1. 是嵌套的，因为`List Tm`把`Tm`作为`List`的参数。它是可接受的：翻译把`List Tm`替换为带有构造子`nil`和`cons : Tm → L → L`的类型，且这两个类型都是严格正的。
2. 不嵌套。这是一个普通的声明，且`T`在`Nat → T`中是严格正的。
3. 不嵌套，因为`List Nat`不包含`T`。这是一个普通的声明。
4. 是嵌套的，带有`Option T`。它是可接受的，因为`Option`只把它的参数用在`some`的参数里。
5. 被@def:cic-nested嵌套，因为参数类型包含`List T`。它是不可接受的：翻译后，`mk`的参数为`L → Nat`，其中`L`出现在箭头的左边，所以互相声明不满足条件4。
:::

::: solution exr:cic-universe-check
1. 是的。$\mathrm{Box} : \mathrm{Type}\,1 = \mathrm{Sort}\,2$，且参数类型`Type`的排序为$\mathrm{Sort}\,2$。
2. 是的。$P$在`Prop`中，那里条件5不适用。那么`P.rec`的动机只能落入`Prop`。
3. 不。$S : \mathrm{Type} = \mathrm{Sort}\,1$，且$\alpha$的参数类型`Type`的排序为$\mathrm{Sort}\,2$。第二个参数的类型为$\alpha$，其排序为$\mathrm{Sort}\,1$，这不是问题所在。
4. 是的。参数不检查，且参数类型$\alpha$的排序为$\mathrm{Type}\,1 = \mathrm{Sort}\,2 \le 2$。
:::

::: solution exr:cic-even-odd
在 Lean 4.36.0 中：

```lean
inductive EO : Bool → Nat → Prop
  | zero : EO true 0
  | esucc : (n : Nat) → EO false n → EO true (n + 1)
  | osucc : (n : Nat) → EO true n → EO false (n + 1)

def Ev (n : Nat) : Prop := EO true n
def Od (n : Nat) : Prop := EO false n
example : Ev 2 := EO.esucc 1 (EO.osucc 0 EO.zero)
```

`#check @EO.rec`打印出

```text
@EO.rec : ∀ {motive : (a : Bool) → (a_1 : Nat) → EO a a_1 → Prop},
  motive true 0 EO.zero →
    (∀ (n : Nat) (a : EO false n), motive false n a → motive true (n + 1) ⋯) →
      (∀ (n : Nat) (a : EO true n), motive true n a → motive false (n + 1) ⋯) →
        ∀ {a : Bool} {a_1 : Nat} (t : EO a a_1), motive a a_1 t
```

动机先取布尔索引。它在`true`处的值是`Even.rec`的`motive_1`，在`false`处的值是`motive_2`。正如在@prop:cic-mutual的证明中，族`EO`的递归器的动机由这两个值用`Bool.rec`在第一个索引上定义。
:::

::: solution exr:cic-rose-rec
次要前提按 Lean 打印它们的顺序排列：

```lean
noncomputable def Rose.size : Rose → Nat :=
  @Rose.rec (fun _ => Nat) (fun _ => Nat) (fun _ s => s + 1) 0 (fun _ _ a b => a + b)

example : Rose.size (Rose.node [Rose.node [], Rose.node []]) = 3 := rfl
```

记`Rose`处的递归器为$R_1$，记它在`List Rose`处的伴随递归器为$R_2$。那么$R_1\,(\mathrm{node}\,l) \to_\iota R_2\,l + 1$、$R_2\,[\,] \to_\iota 0$和$R_2\,(h :: t) \to_\iota R_1\,h + R_2\,t$。所以$R_1\,(\mathrm{node}\,[\,]) \to 0 + 1 = 1$，且
$$ R_1\,(\mathrm{node}\,[a, b]) \to R_2\,[a, b] + 1 \to R_1\,a + R_2\,[b] + 1 \to 1 + (1 + 0) + 1 = 3. $$
Lean 4.36.0 接受用`rfl`给出的证明。该定义是`noncomputable`，因为 Lean 的编译器不编译递归器。
:::

::: solution exr:cic-four-reductions
const 规则和 app 规则给出$\mathrm{Eq.refl}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ} : \mathrm{Eq}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ}\,\mathrm{Nat.succ}$。转换规则改变最后一个参数。按@exr:cic-delta-step的写法记$M$和$S$。那么：

1. η：$\mathrm{Nat.succ} \equiv \lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.succ}\,x$，所以只需对变量$x$证明$\mathrm{Nat.succ}\,x \equiv \mathrm{Nat.add}\,x\,1$；
2. δ: $\mathrm{Nat.add}\,x\,1 \to_\delta (\lambda (n\,m : \mathrm{Nat}).\,\ldots)\,x\,1$;
3. β, β：结果是 $\mathrm{Nat.rec}\,M\,x\,S\,1$；
4. ι: $\mathrm{Nat.rec}\,M\,x\,S\,(\mathrm{Nat.succ}\,0) \to_\iota S\,0\,(\mathrm{Nat.rec}\,M\,x\,S\,0)$;
5. β, β：结果是 $\mathrm{Nat.succ}\,(\mathrm{Nat.rec}\,M\,x\,S\,0)$；
6. ι，作用于参数：$\mathrm{Nat.rec}\,M\,x\,S\,0 \to_\iota x$。

四种都会出现。@alg:cic-defeq先用 η：当它遇到一个 λ 项与`Nat.succ`相对时，然后展开`Nat.add`并计算。内核打印出`η, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec`。
:::

::: solution exr:cic-guard-fail
1. 成立。模式`S (S k)`先是在`n`上做一次`match`，然后在其一部分上做一次`match`，而`k`绑定到第二次的递归参数，所以它在结构上比`n`小。
2. 失败：调用的参数`pred (S k)`是`pred`的应用，而不是分支中绑定的变量。然而$\mathrm{pred}\,(S\,k) \twoheadrightarrow k$，且对每个输入，`f n`在调用$n$次后结束，值为 0。@def:cic-guard的守卫检查语法，所以它拒绝这个不动点，但接受用`f k`写出的同一个函数。
3. 成立。由`{struct n}`，递归参数是第一个，调用`g k (S m)`用到`k`，它绑定在`n`上的`match`的分支`S k`中。第二个参数可以增长。
4. 失败：调用的参数就是`n`本身，而不是它的一部分。这个不动点不会结束。
:::

::: solution exr:cic-imax
1. $\mathrm{Type} : \mathrm{Sort}\,2$，且$A \to A : \mathrm{Sort}\,(\mathrm{imax}(1, 1)) = \mathrm{Sort}\,1$，所以排序是$\mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Type}\,1$。
2. $\mathrm{Prop} : \mathrm{Sort}\,1$，且$P \to P : \mathrm{Sort}\,(\mathrm{imax}(0, 0)) = \mathrm{Prop}$，所以排序是$\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$。
3. $\mathrm{Nat} : \mathrm{Sort}\,1$，且主体是一个命题，所以排序是$\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$。
4. $\mathrm{Nat} : \mathrm{Sort}\,1$和$\mathrm{Prop} : \mathrm{Sort}\,1$，所以排序是$\mathrm{Sort}\,1 = \mathrm{Type}$。
5. $\mathrm{Type}\,1 : \mathrm{Sort}\,3$，且$\alpha \to \mathrm{Prop} : \mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Sort}\,2$，所以排序是$\mathrm{Sort}\,3 = \mathrm{Type}\,2$。

用$\max$后，第2项和第3项改变：它们得到排序$\mathrm{Sort}\,1 = \mathrm{Type}$，且`Prop`不再是不可直谓的。第1、4、5项的主体层级高于 0，那里$\mathrm{imax}$和$\max$一致。
:::

::: solution exr:cic-lazy-delta
`Nat.add`的高度是 1，`double`的高度是 2，因为它的值用到`Nat.add`，`quad`的高度是 3。在$\mathrm{quad}\,1 \equiv \mathrm{double}\,(\mathrm{double}\,1)$上，两边的头是不同的定义，且`quad`更高。内核展开它，做一步 β，两边就相等了。步骤是`δ quad, β`。在$\mathrm{double}\,(\mathrm{double}\,1) \equiv \mathrm{Nat.add}\,(\mathrm{double}\,1)\,(\mathrm{double}\,1)$上，内核展开左边的头`double`，它的高度为 2，再做一步 β，得到右边：`δ double, β`。本章的内核加上`quad`后打印这些步骤。

在$\mathrm{quad}\,1 \equiv 4$中，右边是构造子，所以内核必须计算左边，不存在把同一定义的两个应用相比的情况。
:::

::: solution exr:cic-compute
在 Lean 中用本章的构造子声明`Vec`和`TF`。Lean 4.36.0 一直打印到这些点的`cic -env`的递归器：

1. Lean 有一个宇宙变量，`Nat.rec.{u}`的动机落入`Sort u`，而本章的内核只打印一个层级，即`Nat.rec.{1}`的动机落入`Type`。在 Lean 中，`List`取`α : Type u`。
2. Lean 把参数、动机和索引设为隐式，并把每个次要前提按其构造子命名，如`(zero : motive Nat.zero)`。
3. Lean 打印`Nat.zero`和`n.succ`，而内核打印`0`和`Nat.succ n`；对`List.nil α`，Lean 打印`[]`。
4. Lean 的`Eq.rec.{u, u_1}`取`α : Sort u_1`，其动机落入`Sort u`：`Eq`可以消去到任何排序，而`#print`表明它支持类 K 的归约。本章的内核只给`Eq.rec`一个落入`Prop`的动机。

在被拒绝的声明中，Lean 拒绝`D`，消息说`D.lam`有非正的出现；拒绝`Big`，消息为@sec:cic-inductives的宇宙消息；拒绝`V`，因为参数`α`没有固定。它接受`Rose`，依据@thm:cic-nested-reduction的翻译。
:::

::: solution exr:cic-lean
`#print Nat.rec`给出`recursor Nat.rec.{u} {motive : Nat → Sort u} (zero : motive Nat.zero) (succ : (n : Nat) → motive n → motive n.succ) (t : Nat) : motive t`，规则为`Nat.rec zero succ Nat.zero ==> zero`和`Nat.rec zero succ n.succ ==> succ n (Nat.rec zero succ n)`。`#check @Nat.add`给出`Nat.add : Nat → Nat → Nat`。

```lean
example (n : Nat) : Nat.add n 0 = n := rfl

theorem zero_add2 (n : Nat) : Nat.add 0 n = n :=
  Nat.rec (motive := fun m => Nat.add 0 m = m) rfl (fun _ ih => congrArg Nat.succ ih) n
```

`Nat.add`对第二个参数递归。那里是`0`时，递归器遇到构造子并计算，所以两边都归约为`n`。那里是变量`n`时，递归器卡住，如@prop:cic-nat-add所示，两边是不同的正规形式。`Nat.succ k`的情形成立，因为`Nat.add 0 (Nat.succ k)`归约为`Nat.succ (Nat.add 0 k)`。
:::

::: solution exr:cic-vec-iota
记动机为$M$，其类型为$\Pi (a : \mathrm{Nat}).\,\mathrm{Vec}\,\alpha\,a \to \mathrm{Type}$，记$z : M\,0\,(\mathrm{Vec.nil}\,\alpha)$，以及
$$ s : \Pi (a : \alpha).\,\Pi (n : \mathrm{Nat}).\,\Pi (v : \mathrm{Vec}\,\alpha\,n).\,M\,n\,v \to M\,(\mathrm{Nat.succ}\,n)\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v). $$
设$i : \mathrm{Nat}$为索引参数，并设$\mathrm{Vec.cons}\,\alpha\,a\,n\,v : \mathrm{Vec}\,\alpha\,i$。生成给出$\mathrm{Vec}\,\alpha\,(\mathrm{Nat.succ}\,n) \equiv \mathrm{Vec}\,\alpha\,i$，所以由@thm:cic-confluence的第 1 部分得$i \equiv \mathrm{Nat.succ}\,n$。左边$\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,i\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$的类型是$M\,i\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$。ι步给出
$$ s\,a\,n\,v\,(\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,n\,v). $$
这里$\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,n\,v : M\,n\,v$，它是$s$的第四个参数的类型，所以右边的类型是$M\,(\mathrm{Nat.succ}\,n)\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$。由于$i \equiv \mathrm{Nat.succ}\,n$，同余使它可与左边的类型转换。
:::

::: solution exr:cic-defeq-ends
设$\succ^+$为$\succ$的传递闭包。当下式成立时，记$(a, b) > (a', b')$：$a \succ^+ a'$或$a = a'$，且$b \succ^+ b'$或$b = b'$，且两个数对不同。由于$a$和$b$是强规范化的，它们的约简及部分也是，从$(a, b)$出发的下降链给出从$a$或$b$出发的下降链，所以是有限的。我们证明每次在$(a, b)$上调用@alg:cic-defeq都只做有限次调用和循环，每次都在更小的数对上，按这个序归纳，就证明调用会结束。

步骤2终止，因为它从强归约项出发，每一步为$\to$。步骤3的每一轮展开都会把$a$或$b$或两者替换为一个通过$\to$的一步或多步到达的项，该项更小。当头符号对应同一定义时，对参数的检验会递归调用算法，作用于$a$和$b$的成对真子部分；这些部分更小，且只有有限多个。步骤4比较弱头正规形$a^*$和$b^*$的部分，并比较$a \twoheadrightarrow a^*$和$b \twoheadrightarrow b^*$。$a^*$的一个部分小于$a$，因为先有$a \twoheadrightarrow a^*$，再取一个真子部分。λ项和Π型的体在重命名绑定变量后比较，这保持了强归约性和序。没有η，就不会产生其他调用。
:::

::: solution exr:cic-nested-twice
这个互声明是
```text
T'  | node' : L2 → T'
L1  | nil1 : L1 | cons1 : T' → L1 → L1
L2  | nil2 : L2 | cons2 : L1 → L2 → L2
```
这三种类型相互包含，因此构成一个互块。用互递归子定义$\varphi_1$和$\varphi_2$，并用`List.rec`定义其逆：
$$ \varphi_1\,\mathrm{nil1} = [\,], \quad \varphi_1\,(\mathrm{cons1}\,t\,l) = t :: \varphi_1\,l, \qquad \varphi_2\,\mathrm{nil2} = [\,], \quad \varphi_2\,(\mathrm{cons2}\,l\,r) = \varphi_1\,l :: \varphi_2\,r, $$
$$ \psi_1\,[\,] = \mathrm{nil1}, \quad \psi_1\,(t :: l) = \mathrm{cons1}\,t\,(\psi_1\,l), \qquad \psi_2\,[\,] = \mathrm{nil2}, \quad \psi_2\,(l :: r) = \mathrm{cons2}\,(\psi_1\,l)\,(\psi_2\,r). $$
对于$\psi_2\,(\varphi_2\,x) = x$，使用到`Prop`的互递归子，动机为$\lambda l.\,\psi_1\,(\varphi_1\,l) = l$在`L1`处、$\lambda r.\,\psi_2\,(\varphi_2\,r) = r$在`L2`处，以及`T'`处的真命题。情形`nil1`和`nil2`由转换成立。在情形`cons1 t l`中，ι步给出$\psi_1\,(\varphi_1\,(\mathrm{cons1}\,t\,l)) \equiv \mathrm{cons1}\,t\,(\psi_1\,(\varphi_1\,l))$，而$l$处的假设给出$\mathrm{cons1}\,t\,l$。在情形`cons2 l r`中，由$\psi_2\,(\varphi_2\,(\mathrm{cons2}\,l\,r)) \equiv \mathrm{cons2}\,(\psi_1\,(\varphi_1\,l))\,(\psi_2\,(\varphi_2\,r))$，以及$l$和$r$处的假设，得到$\mathrm{cons2}\,l\,r$。`L2`处的等式需要`L1`处的等式，这就是为什么两层嵌套一起证明。然后`node : List (List T') → T'`在$\psi_2$之后是`node'`。
:::

::: solution exr:cic-kernel-complete
由`Nat`和$\to$构成的类型称为简单类型。简单类型没有可归约项，且除`Nat`外不含其他常量。因此，由@thm:cic-confluence的第1部分，两个简单类型可转换当且仅当它们相等，而@alg:cic-defeq的第1步对它们回答“是”。设$\Gamma$为其变量赋予简单类型。

我们对$t$归纳，证明：若$t$在$\Gamma$中有类型，则内核返回一个满足$\mathcal{E}; \Gamma \vdash t : A'$的简单类型$A'$。变量从$\Gamma$中得到其类型，`Nat.zero`得到`Nat`，`Nat.succ`得到$\mathrm{Nat} \to \mathrm{Nat}$。对于$\lambda x{:}A_0.b$，内核通过const和Π找到$A_0$的类，并由归纳假设找到$b$的简单类型$B$，返回$\Pi x{:}A_0.B$，它等于$A_0 \to B$，因为$B$中没有变量。对于$f\,a$，归纳假设给出$f$的简单类型$T_f$和$a$的简单类型$A_2$。生成过程给出$f$的一个Π型$\Pi x{:}A_1.B_1$，满足$a : A_1$。由@prop:cic-unique-type，$T_f \equiv \Pi x{:}A_1.B_1$，因此$T_f$是箭头类型$A_3 \to B_3$，其中$A_3 \equiv A_1$由Π的单射性得出。于是$A_2 \equiv A_1 \equiv A_3$，所以$A_2 = A_3$，并且步骤5的检验在@alg:cic-defeq的第1步回答“是”。内核返回$B_3$。每次调用都在真子部分上进行，所以内核终止。最后，若$\mathcal{E}; \Gamma \vdash t : A$且$A$为简单类型，则由@prop:cic-unique-type有$A \equiv A'$，所以$A = A'$，且最后的检验在第1步回答“是”。

用$\mathrm{Nat.rec}.\{1\}$时，产生的类型包含应用于项的动机，例如$(\lambda \_.\,\mathrm{Nat})\,n$，因此它们不再是正规的，转换检验必须进行计算。于是证明需要@alg:cic-whnf和@alg:cic-defeq在这些类型上终止；当动机为常量时，这由系统T的强归约性（@thm:indt-system-t-sn）推出。
:::

::: solution exr:cic-coquand1990
(1) 设$0 = \lambda X\,z\,s.\,z$和$S = \lambda n\,X\,z\,s.\,s\,(n\,X\,z\,s)$。把配对$A \times A$编码在$*$中，从$\langle 0, 0 \rangle$开始迭代$\lambda \langle x, y \rangle.\,\langle y, S\,y \rangle$，并取第一部分：$\mathrm{pred}\,n = \pi_1\,(n\,(N \times N)\,\langle 0, 0 \rangle\,(\lambda p.\,\langle \pi_2\,p, S\,(\pi_2\,p) \rangle))$。在数词$n$上，步函数被应用$n$次，最左归约收缩这$n$个可归约项中的每一个，因此至少需要$n$个β步。取`Nat.rec`，$\mathrm{pred} = \mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,0\,(\lambda k\,\_.\,k)$，则无论$k$是什么，$\mathrm{pred}\,(\mathrm{Nat.succ}\,k)$都经过一个ι步和两个β步。

(2) 设$P = \mathrm{Nat.rec}.\{1\}\,(\lambda \_.\,\mathrm{Prop})\,\mathrm{True}\,(\lambda \_\,\_.\,\mathrm{False})$，于是由ι步得$P\,0 \equiv \mathrm{True}$和$P\,1 \equiv \mathrm{False}$。由$h : \mathrm{Eq}\,\mathrm{Nat}\,0\,1$，带动机$\lambda m\,\_.\,P\,m$的`Eq.rec`把`True`的证明变为$P\,1 \equiv \mathrm{False}$的证明。在 Lean 4.36.0 中：

```lean
theorem zero_ne_one2 : (0 : Nat) = 1 → False := fun h =>
  @Eq.rec Nat 0 (fun m _ => Nat.rec (motive := fun _ => Prop) True (fun _ _ => False) m) True.intro 1 h
```

$P$的动机$\lambda \_.\,\mathrm{Prop}$落在`Type`中。这就是大消去。

(3) 把$*$解释为集合$\{\emptyset, \{\emptyset\}\}$，并把类型$A : *$解释为这两个集合之一。把每个类型为$A$且属于$*$的项解释为$\emptyset$，即$\{\emptyset\}$的唯一元素，并按通常方式把$\square$和$\square$的类型解释为集合的集合。于是当对每个$x$都有$B$为$\{\emptyset\}$时，带$B : *$的$\Pi x{:}A.B$就是$\{\emptyset\}$，否则为$\emptyset$。这些规则对该模型可靠，而这种证明不携带信息的模型证明了构造演算的一致性。这里$N : *$非空，因此$0$和$1$都是$\emptyset$，且$\mathrm{Eq}\,N\,0\,1 = \Pi P{:}N \to *.\,P\,0 \to P\,1$是$\{\emptyset\}$。所以$\neg(\mathrm{Eq}\,N\,0\,1)$是空集，没有闭项具有这个类型。归纳的`Nat`位于`Type`中，在$*$之外，其大消去破坏了该模型。
:::

::: solution exr:cic-werner1994
(1) 设 $\mathrm{El} = \mathrm{U.rec}\,(\lambda \_.\,\mathrm{Prop})\,(\lambda A.\,A)$。动机 $\lambda \_.\,\mathrm{Prop}$具有类型 $U \to \mathrm{Type}$，ι规则给出 $\mathrm{El}\,(\mathrm{mk}\,A) \to_\iota (\lambda A.\,A)\,A \to_\beta A$。

(2) $\mathrm{mk}\,\mathrm{True}$和$\mathrm{mk}\,\mathrm{False}$是命题`U`的证明，所以由定义它们相等，再由同余得
$$ \mathrm{True} \equiv \mathrm{El}\,(\mathrm{mk}\,\mathrm{True}) \equiv \mathrm{El}\,(\mathrm{mk}\,\mathrm{False}) \equiv \mathrm{False}. $$
转换规则于是给出$\mathrm{True.intro} : \mathrm{False}$。

(3) 构造函数`mk`接受一个类型`Prop`作为参数，该类型是构造演算的类型$*$，而该类型本身是$\square$中的一个类型。因此`U`不是小类型，且@thm:cic-sn并未为其提供进入$\square$的归纳子结构。Lean 4.36.0 为`U.rec`赋予了动机`U → Prop`。一个命题仅当其至多有一个构造函数时，才能消去到每一个类型中，且该构造函数的每个参数要么是一个证明，要么出现在结果的索引中。参数`A : Prop`并非如此。
:::
