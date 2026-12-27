---
title: 非直谓性
---

如果一个定义所量化的对象集合包含了它自己定义的对象，这个定义就是非直谓的。罗素和庞加莱认为这类定义是悖论的来源，罗素的类型分层理论也禁止这类定义。类型$\forall X.X \to X$是非直谓的：$X$遍历所有类型，而$\forall X.X \to X$就是其中之一。因此系统F允许实例$\mathrm{id}\,[\forall X.X \to X]$，并且$\mathrm{id}\,[\forall X.X \to X]\,\mathrm{id}$是类型$\mathrm{id}$的项。

@sec:sysf-encodings的编码依赖于此。前一个系统使用了$\overline{n}$，它是$\mathrm{Nat} = \forall X.(X \to X) \to X \to X$中的一个元素，而$\mathrm{Nat} \times \mathrm{Nat}$包含$\mathrm{Nat}$。一个谓词系统，其中$\forall X$仅在比它所定义的类型更小的类型上取值，会禁止这种情形。同样的特征使得归约变得困难。第二章中Tait的方法通过其组成部分的可归约项来定义某一类型的可归约项。但$\forall X.A$的组成部分都是其实例$A[X := B]$，其中一些实例比$\forall X.A$更大。第六章展示了Girard是如何绕过这一问题的。

## 集合论中没有模型

在简单类型λ演算中，类型可以解释为集合：原子类型是任意集合，$A \to B$是从$A$的集合到$B$的集合的所有函数构成的集合。于是项就是函数，β相等的项是同一个函数。对系统F来说，这种解释不成立。

::: theorem thm:sysf-reynolds (雷诺) {lean="none: the statement is about models of System F in classical set theory, which are not defined in Lean"}
设一个在经典集合论中的系统F模型，为每种类型赋予一个集合，并为每个项赋予该集合中的一个元素，前提是将自由变量映射到集合和元素上。假设该模型具有如下性质：
1. 类型变量给出它所对应的集合，$A \to B$给出从$A$的集合到$B$的集合的所有函数构成的集合；
2. $\forall X.A$的集合中的一个元素，对$X$所对应的每个集合，都给出$A$的集合中的一个元素，并且由这些元素唯一确定；
3. $A[X := B]$给出的是$A$的集合，其中$X$被换成了$B$的集合；
4. $M\,N$给出$M$所代表的函数作用在$N$所代表的元素上的结果，$M\,[B]$给出$M$的元素在$B$的集合处的取值，β相等的项给出同一个元素。

然后$\mathrm{true}$和$\mathrm{false}$得到相同的元素。
:::

我们不加证明地陈述这个定理 [@reynolds1984]。证明取类型$T = \forall X.(F(X) \to X) \to X$，其中$F(X) = (X \to \mathrm{Bool}) \to \mathrm{Bool}$。在这样的模型中，$T$的集合将包含它自身所有子集所成集合的一个副本，而康托尔定理禁止这种情况。

## Lean 中的非直谓性

Lean 只有一处是非直谓的：命题的类型`Prop`。命题可以对所有命题量化，而对所有`Type`类型量化的类型则高一个宇宙层级，正如 F4 对宇宙的说明（@def:typ-universe）：

```lean
#check (∀ p : Prop, p)        -- ∀ (p : Prop), p : Prop
#check (∀ α : Type, α → α)    -- (α : Type) → α → α : Type 1

theorem pid : ∀ p : Prop, p → p := fun _ h => h
example : ∀ p : Prop, p → p := pid (∀ p : Prop, p → p) pid

def tid : ∀ α : Type, α → α := fun _ a => a
```

Lean 把对$\forall p.\,p \to p$的证明`pid`应用于它自己的陈述和它自己，就像 System F 对$\mathrm{id}$所做的那样。同样的`tid`应用失败了。对于`tid (∀ α : Type, α → α) tid`，Lean 报告了一个应用类型不匹配的错误：参数`(α : Type) → α → α`的类型是`Type 1`，但`tid`期望的类型是`Type`。非直谓的`Prop`是安全的，因为根据 F4 的证明无关性（@prop:typ-proof-irrelevance），命题的证明不携带任何数据；而且 Lean 没有"所有类型"的类型，否则会导致不一致（@prop:typ-no-type-in-type）。第 10 章会回到这个悖论。
