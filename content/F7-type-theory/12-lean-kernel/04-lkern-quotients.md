---
title: 核中的商
---

F4（@def:sfq-quotient-type）的商类型在 Lean 中不是归纳类型。它们是四个常量，内核通过一个声明`quotDecl`把它们添加进来，内核还按名称知道一条计算规则。公理`Quot.sound`与它们一同出现，伴随它的是 F4 的函数外延性证明（@prop:sfq-funext-from-quot）。

## 四个常数

::: definition def:lkern-quot (Lean中的商常数)
对于一个类型$A : \mathrm{Sort}\,u$和一个关系$r : A \to A \to \mathrm{Prop}$，声明`quotDecl`增加了四个常量：

$$ \begin{aligned} \mathrm{Quot}\,r &: \mathrm{Sort}\,u,\\ \mathrm{Quot.mk}\,r &: A \to \mathrm{Quot}\,r,\\ \mathrm{Quot.lift} &: (f : A \to B) \to (\forall a\,b,\ r\,a\,b \to f\,a = f\,b) \to \mathrm{Quot}\,r \to B,\\ \mathrm{Quot.ind} &: (\forall a,\ P\,(\mathrm{Quot.mk}\,r\,a)) \to \forall q : \mathrm{Quot}\,r,\ P\,q, \end{aligned} $$

以$A$、$r$、$B : \mathrm{Sort}\,v$和$P : \mathrm{Quot}\,r \to \mathrm{Prop}$作为隐含参数。它们的计算规则是ι步。

$$
\mathrm{Quot.lift}\,f\,h\,(\mathrm{Quot.mk}\,r\,a) \to f\,a, \qquad \mathrm{Quot.ind}\,h\,(\mathrm{Quot.mk}\,r\,a) \to h\,a .
$$ {#eq:lkern-quot-iota}

公理`Quot.sound`具有类型$r\,a\,b \to \mathrm{Quot.mk}\,r\,a = \mathrm{Quot.mk}\,r\,b$。
:::

::: lean def:lkern-quot
:::

在添加四个常量之前，内核检查环境中是否有`Eq`及其唯一的构造函数`Eq.refl`，因为`Quot.lift`的类型中提到了`Eq`。规则@eq:lkern-quot-iota在`whnf_core`中（@def:lkern-whnf第3步，以及@fig:lkern-quot）。如果`Quot.lift`的第六个参数或`Quot.ind`的第五个参数处于弱头正规形`Quot.mk r a`，内核就把该函数应用到`a`上。

::: figure fig:lkern-quot {fig=f7-lkern-quot width=1.0}
Lean 中的商的四个常量。`Quot`和`Quot.mk`构造类型及其元素；`Quot.lift`和`Quot.ind`把$A$上的函数或证明变到`Quot r`上。`Quot.lift`的 ι 步是底部的箭头；带阴影的公理`Quot.sound`是图中唯一的公理。
:::

`Quot.ind`的规则构建证明，而证明在@prop:lkern-proof-irrelevance下都相等，所以只有`Quot.lift`的规则会改变内核能证明什么。公理`Quot.sound`没有对应的规则，因此沿它的证明做转换时会卡住。用`Quot.sound trivial`对`Nat`和`e01 : Quot.mk r 0 = Quot.mk r 1`应用$r\,a\,b := \mathrm{True}$。闭合项`Eq.rec 5 e01`的动机是常量`Nat`，它不会约简成字面量，Lean 也因此拒绝`rfl`，因为它和 5 相等。

## 公理为何可靠

下面这个定理（我们只陈述，不证明）说明公理`Quot.sound`是安全的。

::: theorem thm:lkern-quot-sound (Quot.sound 的可靠性) {lean="none: the set model of Lean is not defined in Lean"}
将每种类型解释为一个集合，如同 Carneiro 的学位论文 [@carneiro2019] 中 Lean 3 的模型那样。令 $\mathrm{Quot}\,r$ 为包含 $r$ 的最小等价关系所对应的等价类之集合，令 $\mathrm{Quot.mk}\,r\,a$ 为 $a$ 所在的等价类，并令 $\mathrm{Quot.lift}\,f\,h$ 将 $a$ 所在的等价类映到 $f\,a$。于是 @def:lkern-quot 的四个常量具有其类型，规则 @eq:lkern-quot-iota 作为等式成立，且 `Quot.sound` 为真。因此，若不含它的 Lean 在该模型中一致，则含 `Quot.sound` 的 Lean 也一致。
:::

每一部分都是关于集合的事实。`Quot.lift f h`是良定义的，因为$h$说明$f$在相关元素上取相同的值，所以在包含$r$的最小等价关系的等价类上也取相同的值。`Quot.ind`成立，因为每个等价类都是某个$a$的等价类。`Quot.sound`成立，因为相关元素有相同的等价类。Carneiro 在完整模型中给出了完整的证明[@carneiro2019, 第6章]。

## 追溯函数外延性

在 Lean 中，函数外延性（@def:sfq-funext）就是定理`funext`，它在文件`Init/Prelude.lean`中用下面的项证明：

```lean
theorem funext {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}
    (h : ∀ x, Eq (f x) (g x)) : Eq f g :=
  let eqv (f g : (x : α) → β x) := ∀ x, Eq (f x) (g x)
  let extfunApp (f : Quot eqv) (x : α) : β x :=
    Quot.liftOn f
      (fun (f : ∀ (x : α), β x) => f x)
      (fun _ _ h => h x)
  congrArg extfunApp (Quot.sound h)
```

::: theorem thm:lkern-funext (从商集导出函数等价性)
对于函数$f, g : \Pi x{:}A.\,B\,x$，一个$\forall x,\ f\,x = g\,x$的证明给出一个$f = g$的证明，这个证明只使用公理`Quot.sound`，不使用其他公理。上面的项就是这样的证明，Lean 的内核接受它。
:::

::: proof
设$E\,f\,g := \forall x,\ f\,x = g\,x$，是类型$\Pi x{:}A.\,B\,x$上的一个关系，设$e := \lambda q\,x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\lambda k\,k'\,p.\,p\,x)\,q$，其类型为$\mathrm{Quot}\,E \to \Pi x{:}A.\,B\,x$。`Quot.lift`的第二个参数具有正确的类型：对$p : E\,k\,k'$，项$p\,x$证明了$k\,x = k'\,x$。由于$h : E\,f\,g$，公理给出$\mathrm{Quot.sound}\,h : \mathrm{Quot.mk}\,E\,f = \mathrm{Quot.mk}\,E\,g$，而将`congrArg e`应用于它具有该类型。

$$
e\,(\mathrm{Quot.mk}\,E\,f) = e\,(\mathrm{Quot.mk}\,E\,g).
$$ {#eq:lkern-funext-type}

内核必须证明这个类型在定义上等于$f = g$。内核推导主体（@def:lkern-whnf）的类型时，两个`let`通过 ζ 步消去；而`Quot.liftOn q f h`是一个定义，经 δ 步展开为`Quot.lift f h q`。@eq:lkern-funext-type和$f = g$的两边开头都是`Eq`，所以内核比较它们的参数（@def:lkern-defeq，第7步）。在左边，内核比较$e\,(\mathrm{Quot.mk}\,E\,f)$和自由变量$f$：

1. 一个 β 步得到$\lambda x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\ldots)\,(\mathrm{Quot.mk}\,E\,f)$，它是一个 λ 项；而$f$是一个变量；
2. 函数类型的 η（第8步）比较主体和$f\,x$，其中$x$是一个新变量；
3. `Quot.lift`的 ι 步@eq:lkern-quot-iota得到$(\lambda k.\,k\,x)\,f$；
4. 一个 β 步得到$f\,x$，它就是右边。

同样的四步说明$e\,(\mathrm{Quot.mk}\,E\,g) \equiv g$。这个项的常量有`Quot`、`Quot.mk`、`Quot.lift`、`Quot.liftOn`、`congrArg`、`Eq`和`Quot.sound`，其中只有最后一个是公理，所以`#print axioms funext`给出`[Quot.sound]`。
:::

::: lean thm:lkern-funext
:::

第3步的 ι 步完成了 F4 用@thm:sfq-lift的规则（@exr:lkern-funext-proof）所做的工作。

::: check chk:lkern-quotients
1. 为什么内核判断两个证明是否相等时，不需要`Quot.ind`的规则？
2. 在证明@thm:lkern-funext的过程中，于哪一步使用了公理`Quot.sound`，在哪一步使用了规则`Quot.lift`？
:::
