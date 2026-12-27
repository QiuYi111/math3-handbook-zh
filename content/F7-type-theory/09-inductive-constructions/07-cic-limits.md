---
title: 规则未决定的事
---

@thm:cic-decidable需要规范化和合流性。本节展示三个地方：转换测试的时间、Lean 中定义相等性的传递性，以及 Lean 中的规范化，在这些地方代价过高或会失败。

首先是时间。转换测试要计算，所以可能和计算本身一样耗时。系统 T 定义了皮亚诺算术能证明为全的函数（@thm:indt-system-t-pa），其中包括阿克曼函数。对这样的函数$f$，用`rfl`证明$f\,k = m$，该证明必须计算$f\,k$。Lean 的内核以二进制计算数字上的`Nat.add`、`Nat.mul`和少数其他函数。这消除了数字上的开销，但一般情况下并非如此。

其次，传递性。Lean 通过定义使同一命题的两个证明相等，并允许命题`Acc r x`中的@prop:indt-acc消去到所有类型。这两点加在一起，使 Lean 的定义相等性不传递；而$\equiv$中的@def:cic-judgement是同余，因此传递。取$F : (x : \alpha) \to ((y : \alpha) \to r\,y\,x \to \mathrm{Acc}\,r\,y) \to ((y : \alpha) \to r\,y\,x \to \mathrm{Nat}) \to \mathrm{Nat}$、一点$x$和变量$h : \mathrm{Acc}\,r\,x$，令$f\,F\,x\,p$为带有动机$\lambda \_\,\_.\,\mathrm{Nat}$的$\mathrm{Acc.rec}\,F\,p$。令
$$ a = f\,F\,x\,h, \qquad b = f\,F\,x\,(\mathrm{Acc.intro}\,x\,h'), \qquad c = F\,x\,h'\,(\lambda y\,q.\,f\,F\,y\,(h'\,y\,q)), $$
其中$h' = \lambda y\,q.\,\mathrm{Acc.inv}\,h\,q$给出了$x$之下各点的可达性证明。

::: proposition prop:cic-transitivity (Lean 中的定义相等性不传递（据 Carneiro）) {lean="none: the statement is about the checks that Lean accepts, which a statement in Lean cannot express"}
在 Lean 的理论中，由证明无关性有$a \equiv b$，由一个 δ 步和一个 ι 步有$b \equiv c$，但 Lean 不接受$a \equiv c$。带有证明无关性（一种@def:cic-judgement之外的规则）的定义相等性，按 Lean 的定义是不可判定的 [@carneiro2019]。
:::

Lean 4.36.0 展示第一部分。如上取`f`，`rfl`接受`f F x h = f F x (Acc.intro x fun _ hy => Acc.inv h hy)`，也接受`b`与`c`的等式。对`f F x h = c`，回复是

```text
error: Not a definitional equality: the left-hand side
  f F x h
is not definitionally equal to the right-hand side
  F x ⋯ fun y hy => f F y ⋯
```

两个证明的`Eq.trans`以定理而非定义的方式证明了该等式。检查按参数比较$a$和$b$，二者都是`f`的应用；而$h$和$\mathrm{Acc.intro}\,x\,h'$是同一命题的证明。要比较$a$和$c$，必须归约$a$，但其中的递归子卡在变量$h$上。若内核把$h$变成$\mathrm{Acc.intro}\,x\,h'$来完成这一步，它也会对$h'\,y\,q$以及其中的证明做同样的事，永无止境。@fig:cic-transitivity画出了这三个项。Carneiro 证明了 Lean 3 的不可判定性 [@carneiro2019]，Lean 4 保留了这个例子中的两条规则。

::: figure fig:cic-transitivity {fig=f7-cic-transitivity width=1.0}
三个项，Lean 的定义相等性在其中不传递。项$a$和项$b$因证明无关性相等，因为$h$和$\mathrm{Acc.intro}\,x\,h'$证明同一命题。项$b$和项$c$通过一个 δ 步和一个 ι 步相等。Lean 拒绝$a \equiv c$，因为$a$中的递归子卡在变量$h$上。
:::

第三，规范化。在@thm:cic-sn中，类型$*$按定义没有证明无关性。Lean 有证明无关性，并且在`Prop`中有一个相等，其递归子一旦$a \equiv b$，就能对任意证明$h : a = b$计算。

::: proposition prop:cic-abel-coquand (规范化失败（据 Abel 和 Coquand）) {lean="none: the term with no normal form needs a calculus with an impredicative Prop and a proof-irrelevant equality, which is not defined in Lean"}
在一种类型论中，若命题类型`Prop`是非直谓的，且相等性是证明无关的，如 Lean，则存在一个没有范式的类型项 [@abel2020]。
:::

这个项改编自 Girard 的项。该 Girard 项没有范式，用于带类型相等判定器的系统 F。因此，Lean 的内核不完备：存在成立的判断，其转换测试不会结束。这些项不影响一致性：Carneiro 通过一个模型证明了 Lean 3 相对于带不可达基数的集合论是一致的 [@carneiro2019]。但没有定理说 Lean 的转换测试总会停下。
