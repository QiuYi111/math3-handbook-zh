---
title: 答案与解法
---

## 自我检测

::: answer chk:idty-why
1. 方程 $n + 0 = n$。加法递归于其第二个参数，因此 $n + 0$经一个 ι 步骤化为 $n$，两边可转换。当 $n$是变量时，项 $0 + n$处于停滞状态。
2. 动机`fun x _ => P x`忽略证明，给出在`x`处纤维的类型。
:::

::: answer chk:idty-rules
1. $C\,x\,y\,p = \mathrm{Id}_A(y, x)$，基础情形为$\lambda x.\,\mathrm{refl}_x$，如@prop:idty-symm所示。
2. 在`Prop`中，方程的两个证明在Lean中因证明无关性而相等，且消去至`Type`需要第10章的规则。在`Type`中，`Id α x y`的两个项可能不同，因为本章的路径需要如此，而`Id.rec.{1}`消去至`Type`无需特殊规则。
:::

::: answer chk:idty-groupoid
1. $\mathrm{trans}(p, \mathrm{refl})$依计算规则化为$p$。项$\mathrm{trans}(\mathrm{refl}, p)$处于停滞状态，因为消去器在等待$p$。
2. 它是$u$。对$p$归纳，得$\mathrm{transport}^{\lambda x.\,B}(p, u) = u$，因为在$\mathrm{refl}$处两边都是$u$。
:::

::: answer chk:idty-uip
1. $\lambda w\,q.\,\Pi p{:}\mathrm{Id}_A(x, w).\,\mathrm{Id}(p, q)$，以基点$x$为基准。
2. 六，每个三元素集合的双射对应一个。
:::

::: answer chk:idty-homotopy
1. 中心是$\star$，即$\mathrm{Unit}$的唯一的构造子。对每个$x : \mathrm{Unit}$，对$x$归纳把路径化为$\mathrm{Id}(\star, \star)$，它等于$\mathrm{refl}_\star$。
2. 得到`true`。它的第一个分量是$\mathrm{transport}^{\lambda X.\,X}(\mathrm{refl}_{\mathrm{Bool}}, \cdot)$，依计算规则它等于恒等映射。
:::

::: answer chk:idty-lean
1. `Equiv.refl Bool`的假设读作`Equiv.cast rfl = Equiv.refl Bool`，这由`rfl`可知成立。由于两边一致，故无矛盾。
2. 是的。单值性也给出$\mathrm{Bool} \simeq \mathrm{Bool}$的两个元素，并使$\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$也有两个元素。与Lean的冲突来自`Prop`中的`Bool = Bool`，而不是来自计数。
:::

## 解答

::: solution exr:idty-j-type
类型是
$$ \Pi C{:}(\Pi x\,y{:}\mathbb{N}.\,\mathrm{Id}_{\mathbb{N}}(x, y) \to \mathrm{Type}).\,(\Pi x{:}\mathbb{N}.\,C\,x\,x\,\mathrm{refl}_x) \to \Pi x\,y{:}\mathbb{N}.\,\Pi p{:}\mathrm{Id}_{\mathbb{N}}(x, y).\,C\,x\,y\,p, $$
其中将$A$取为$\mathbb{N}$。对于给定的动机，$c$必须是$\Pi x{:}\mathbb{N}.\,\mathrm{Id}_{\mathbb{N}}(x, x)$的项，而$\lambda x.\,\mathrm{refl}_x$正是这样一个项。结果的类型是$\Pi x\,y\,p.\,\mathrm{Id}_{\mathbb{N}}(y, x)$，即在$\mathbb{N}$上的对称性。
:::

::: solution exr:idty-sym
固定$x$。基于给定点形式需要动机$C\,w\,q$，用于$w : A$和$q : \mathrm{Id}_A(x, w)$。取$C\,w\,q = \mathrm{Id}_A(w, x)$。在基点情形$C\,x\,\mathrm{refl}_x = \mathrm{Id}_A(x, x)$中，项为$\mathrm{refl}_x$。于是$\mathrm{sym}(q)$是消去器作用于$\mathrm{refl}_x$和$q$的结果，基于给定点形式的计算规则给出$\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$。这是`examples/F7/idty`的项`sym`，其主体是`Id.rec.{1}`的一个实例。
:::

::: solution exr:idty-transport-refl
由@def:idty-transport，$\mathrm{transport}^P(p, u)$是对$p$的基于路径归纳，动机为$\lambda y\,p.\,P\,y$，基本情形为$u$。在$p = \mathrm{refl}_a$处，基于给定点形式的计算规则（第11.2节）直接给出$u$。在内核中，这就是第11.2节的迹`δ transport, β, β, β, β, β, β, ι Id.rec`：δ步和六个β步展开定义，ι步则是计算规则。
:::

::: solution exr:idty-ap-refl
使用路径归纳，取动机$C\,x\,y\,p = \mathrm{Id}(\mathrm{ap}_{\mathrm{id}}(p), p)$。在$\mathrm{refl}_x$处，计算规则给出$\mathrm{ap}_{\mathrm{id}}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$，因此基本情形是$\mathrm{refl}_{\mathrm{refl}_x}$。当$p$为变量时，项$\mathrm{ap}_{\mathrm{id}}(p)$卡住，因为J在等待其主前提，所以该方程不依$\equiv$成立。这需要路径。
:::

::: solution exr:idty-assoc
对$p$归纳，动机为$C\,x\,y\,p = \Pi z{:}A.\,\mathrm{Id}_A(y, z) \to \mathrm{Id}_A(x, z)$，基本情形为$\lambda z\,q.\,q$。因此$\mathrm{trans}'(\mathrm{refl}_y, q) \equiv q$。对于结合律，再次对$p$归纳，把$q : \mathrm{Id}_A(y, w)$和$r : \mathrm{Id}_A(w, z)$作为约束变量放入动机，该动机陈述：对所有$w$、$z$、$q$和$r$，有$\mathrm{trans}'(\mathrm{trans}'(p, q), r) = \mathrm{trans}'(p, \mathrm{trans}'(q, r))$。在$p = \mathrm{refl}_y$处，两边都化为$\mathrm{trans}'(q, r)$，所以$\lambda w\,z\,q\,r.\,\mathrm{refl}_{\mathrm{trans}'(q, r)}$给出证明。这个证明与@thm:idty-groupoid中的第4条法则互为镜像。
:::

::: solution exr:idty-ap-trans
在基本情形$p = \mathrm{refl}_x$中，目标是$\mathrm{ap}_f(\mathrm{trans}(\mathrm{refl}_x, q)) = \mathrm{trans}(\mathrm{refl}_{f\,x}, \mathrm{ap}_f(q))$。两边都不化简，因为$\mathrm{trans}$只在第二个路径参数上计算，所以$\mathrm{refl}$不是证明。为修补这一点，令$\lambda_q : \mathrm{trans}(\mathrm{refl}, q) = q$为@thm:idty-groupoid中的左单位律。那么函数$\mathrm{ap}_f$作用在$\lambda_q$上的$\mathrm{ap}$给出从左边到$\mathrm{ap}_f(q)$的路径，而$\mathrm{sym}(\lambda_{\mathrm{ap}_f(q)})$再接到右边。它们的复合证明了基本情形。如@prop:idty-ap那样对$q$归纳，可以省去这些工作。
:::

::: solution exr:idty-k-uip
取$x$处环路上的族$C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$。它的情形$C\,\mathrm{refl}_x$举出$\mathrm{refl}_{\mathrm{refl}_x}$，所以K给出$\Pi p.\,\mathrm{Id}(p, \mathrm{refl}_x)$。对于UIP，令$p, q : \mathrm{Id}_A(x, y)$。对$q$作以$x$为基点、动机为$\lambda w\,q.\,\Pi p{:}\mathrm{Id}_A(x, w).\,\mathrm{Id}(p, q)$的基于归纳，只需证明$\Pi p{:}\mathrm{Id}_A(x, x).\,\mathrm{Id}(p, \mathrm{refl}_x)$，这正是先证明的事实。K只用于该事实。
:::

::: solution exr:idty-contr-prop
设$(c, h)$是$\mathrm{isContr}(A)$的项，因此对每个$x$有$h\,x : \mathrm{Id}(c, x)$。对$x, y : A$，路径$\mathrm{trans}(\mathrm{sym}(h\,x), h\,y)$从$x$走到$c$，再走到$y$。所以$\lambda x\,y.\,\mathrm{trans}(\mathrm{sym}(h\,x), h\,y)$是$\mathrm{isProp}(A)$的项。
:::

::: solution exr:idty-groupoid-left
由$\mathrm{trans}'(\mathrm{refl}, q) \equiv q$，左单位律成立由$\equiv$，而$\mathrm{refl}_q$证明了它。右单位律$\mathrm{trans}'(p, \mathrm{refl}) = p$需对$p$进行归纳：在$\mathrm{refl}$处，两边均为$\mathrm{refl}$。逆律和$\mathrm{sym}(\mathrm{sym}(p)) = p$通过对$p$进行归纳，如同@thm:idty-groupoid所示，因为$\mathrm{sym}$和$\mathrm{trans}'$在$\mathrm{refl}$处均计算为相同结果。结合律是@exr:idty-assoc。对于$\mathrm{trans}(p, q) = \mathrm{trans}'(p, q)$，先对$q$进行归纳，再对$p$进行归纳：左边变为$p$，右边变为$\mathrm{trans}'(p, \mathrm{refl})$，在$p$被$\mathrm{refl}$后，变为$\mathrm{refl}$。因此，在最后的基例中，两边均为$\mathrm{refl}$。
:::

::: solution exr:idty-loops
设 K 在所有族中于 $x$ 处成立。对于族 $C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$，它给出从每个环到 $\mathrm{refl}_x$ 的路径，如 @exr:idty-k-uip 所示。反之，设每个环 $p$ 满足 $u_p : \mathrm{Id}(\mathrm{refl}_x, p)$，这是假设的对称形式。对于 $C$ 和 $c : C\,\mathrm{refl}_x$，项 $\mathrm{transport}^C(u_p, c)$ 具有类型 $C\,p$，因此 K 在 $x$ 处成立。若假设在每一点都成立，则 @exr:idty-k-uip 的后半部分给出 $A$ 的 UIP，因为其基点 $x$ 是任意的。
:::

::: solution exr:idty-bool-equivs-tt
一个等价是一对$(f, b)$，满足$b : \mathrm{biinv}(f)$。首先，$f\,\mathrm{true}$和$f\,\mathrm{false}$是不同的。一条路径$\mathrm{Id}(f\,\mathrm{true}, f\,\mathrm{false})$通过$\mathrm{ap}_g$对左逆$g$以及$b$的路径，得到一条路径$\mathrm{Id}(\mathrm{true}, \mathrm{false})$。将该路径在把`true`送到$\mathrm{Unit}$、把`false`送到$\mathrm{Empty}$的族中运输，就得到$\mathrm{Empty}$中的一个项。接着，对$f\,\mathrm{true}$和$f\,\mathrm{false}$分情况讨论，剩下两种情形，在每种情形下，$f$在两个点上都与$\mathrm{id}$或$\mathrm{not}$一致。对$\mathrm{Bool}$归纳，可知它在所有点上都一致，函数外延性给出一条路径$\mathrm{Id}(f, \mathrm{id})$或$\mathrm{Id}(f, \mathrm{not})$。为得到这对对象之间的路径，将$b$沿此路径运输，并与恒等等价或否定的第二个分量进行比较。这里，$\mathrm{biinv}(\mathrm{id})$和$\mathrm{biinv}(\mathrm{not})$是命题这一事实给出这条路径。最后，这两个等价不同，因为它们之间的一条路径通过$\mathrm{ap}$会得到一条路径$\mathrm{Id}(\mathrm{true}, \mathrm{false})$，而这条路径如上所述被驳倒。
:::

::: solution exr:idty-not-lean-general
由证明无关性，`ua e`与`rfl`是`α = α`的同一证明，因此`e`中的假设说明了`Equiv.cast rfl = e`，即`Equiv.refl α = e`，与`e ≠ Equiv.refl α`矛盾。Lean 4.36.0 with Mathlib 检查：

```lean
theorem not_univalence {α : Type} (e : α ≃ α) (he : e ≠ Equiv.refl α)
    (ua : (α ≃ α) → α = α) (h : ∀ e, Equiv.cast (ua e) = e) : False :=
  he (proof_irrel (ua e) rfl ▸ h e : Equiv.cast rfl = e).symm
```

@thm:idty-not-lean是`α = Bool`和`e = notEquiv`的情况，具有`refl_ne_not`适用于`he`。
:::

::: solution exr:idty-groupoid-interpretation
一个闭类型是一个群胚$G$，一个闭项是一个对象，而$\mathrm{Id}_G(a, b)$是从$a$到$b$的箭头的离散群胚，其中$\mathrm{refl}_a = 1_a$。关于$x, y : G$和$p : \mathrm{Id}(x, y)$的动机$C$是三元组$(x, y, p)$所成群胚上的函子，而$c$对每个$x$给出$C(x, x, 1_x)$的一个对象$c\,x$。对箭头$p : a \to b$，二元组$(1_a, p)$是从$(a, a, 1_a)$到$(a, b, p)$的箭头，而$\mathrm{J}_C(c, a, b, p)$是$c\,a$在$C(1_a, p)$下的像。在$p = 1_a$处，这个箭头是恒等箭头，函子把它送到恒等箭头，所以$\mathrm{J}_C(c, a, a, 1_a) = c\,a$：计算规则成立。对于集与双射的全域，一个二元集合的两个双射是从$\mathrm{Bool}$到它自身的两个箭头。它们是$\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$的两个元素，而离散群胚在它们之间没有箭头，所以 UIP 不成立。
:::

::: solution exr:idty-hott-paths
每条路径都通过对$p$归纳来证明，而在$p = \mathrm{refl}_a$处，左边由@prop:idty-transport化为$q$。对于第一条，右边$\mathrm{trans}(q, \mathrm{refl}_a)$化为$q$，$\mathrm{refl}_q$证明了它。对于第二条，右边$\mathrm{trans}(\mathrm{sym}(\mathrm{refl}_a), q)$化为$\mathrm{trans}(\mathrm{refl}_a, q)$，因为$\mathrm{sym}(\mathrm{refl}_a) \equiv \mathrm{refl}_a$，而这个项无法继续归约，@thm:idty-groupoid的左单位律给出这条路径。对于第三条，右边化为$\mathrm{trans}(\mathrm{refl}_a, q)$，再次用左单位律结束证明。《HoTT 书》在引理 2.11.2 中证明了同样的三条路径，其中的复合按图示顺序书写。
:::

::: solution exr:idty-compute-laws
`trans_refl`的证明是路径的`Id.refl`，而非归纳，因此其验证直接将$\mathrm{trans}(p, \mathrm{refl})$与$p$进行比较，且第一步展开为`trans`。其他证明则以动机`Id.rec.{1}`为基础，基础情形必须匹配将动机应用于基础点以及`Id.refl α x`的结果，这需要两个β步。`sym`的计算规则的验证会打印

```text
Π(α : Type). Π(x : α). Id (Id α x x) (Id.refl α x) (Id.refl α x) ≡ Π(α : Type). Π(x : α). Id (Id α x x) (sym α x x (Id.refl α x)) (Id.refl α x) by δ sym, β, β, β, β, ι Id.rec
```

接着是`⊢`这一行，显示该项及其类型。内核展开`sym`，给它四个参数，对`Id.rec`走一步 ι 归约，就把它化为`Id.refl α x`。
:::

::: solution exr:idty-compute-whnf
三个命令是 print

```text
Id.refl Nat 2
δ transport, β, β, β, β, β, β, ι Id.rec
Id.refl Nat 1
δ trans, β, β, β, β, β, β, ι Id.rec
Id.refl Bool ((λ(n : Nat). Bool.true) 3)
δ ap, β, β, β, β, β, β, ι Id.rec
```

每一步走一步 δ 归约、为六个参数走六步 β 归约，再走一步 ι 归约，共八步。最终结果处于弱头范式，因为它的头是构造器`Id.refl`。归约在头部停止，不再归约参数`(λ(n : Nat). Bool.true) 3`，该参数再走一步 β 归约就变为$\mathrm{Bool.true}$。
:::

::: solution exr:idty-lean-transport
Lean 4.36.0 版本搭配 Mathlib 检查：

```lean
universe u v

def transport {α : Sort u} (P : α → Sort v) {a b : α} (h : a = b) (u : P a) : P b :=
  Eq.rec (motive := fun x _ => P x) u h

example {α : Sort u} (P : α → Sort v) (a : α) (u : P a) : transport P rfl u = u := rfl

theorem transport_trans {α : Sort u} (P : α → Sort v) {a b c : α} (h : a = b) (k : b = c)
    (u : P a) : transport P (h.trans k) u = transport P k (transport P h u) := by
  cases h; cases k; rfl

example {α : Sort u} (P : α → Sort v) {a b : α} (h : a = b) (u : P a) :
    transport P h u = h ▸ u := rfl
```

第一个`rfl`是`Eq.rec`的ι规则。对于第二个定律，`cases`对`h`进行路径归纳，然后对`k`进行路径归纳，经过这两步后，两边都是`u`。
:::

::: solution exr:idty-lean-bool
Lean 4.36.0 配合 Mathlib 检查，其中 `notEquiv` 和 `bool_equivs` 如第 11.7 节所述：

```lean
theorem trans_self (e : Bool ≃ Bool) : e.trans e = Equiv.refl Bool := by
  rcases bool_equivs e with rfl | rfl <;> exact Equiv.ext fun b => by cases b <;> rfl
```

因此这两个等价各自都是自己的逆，`Bool`的等价构成的群是一个有两个元素的群。在同伦类型理论中，由单值性可知，环路也是如此：$\mathrm{trans}(\mathrm{ua}(\mathrm{not}), \mathrm{ua}(\mathrm{not})) = \mathrm{refl}$，所以@fig:idty-bool的环路$\mathrm{ua}(\mathrm{not})$绕两圈后成为平凡环路。
:::
