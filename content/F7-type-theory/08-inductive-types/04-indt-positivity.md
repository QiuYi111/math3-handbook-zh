---
title: 严格正性
---

@def:indt-recursor的配方为任何声明都给出了递归器，但对某些声明，递归器会破坏标准化，而且在`Prop`中能证明`False`。问题出在某个构造函数接收一个来自正在声明的类型的函数。

::: definition def:indt-positive (严格正性)
设$T$为正在声明的类型。类型$A$在$T$中是**严格正的**，当且仅当$T$不出现在$A$中，或者当$A = (y_1 : B_1) \to \cdots \to (y_k : B_k) \to T\,\vec{p}\,\vec{\imath}$带有$k \ge 0$以及参数$\vec{p}$，其中$T$在任何$B_j$中都不出现，且在任何索引$\vec{\imath}$中也不出现。若每个构造函数的所有参数类型在$T$中都是严格正的，且每个构造函数返回的类型是$T\,\vec{p}$应用于索引，而这些索引中不包含$T$，则该声明是严格正的。
:::

::: lean def:indt-positive
:::

把箭头看作符号的变化：箭头左边的位置为负，右边的位置为正，所以$T$在$(T \to \mathrm{Bool}) \to \mathrm{Bool}$中又变为正。严格正性要求更多：$T$只能作为某个参数的最终结果出现，绝不能出现在箭头左侧，也不能出现在另一个类型的参数内部，例如`List T`。Lean 通过第 9 章所述的翻译接受这种嵌套类型。

## 具有负构造函数的类型

取`inductive D | lam : (f : D → D) → D`，其中`D`在`D → D`中箭头左侧有负号。这个配方仍给出分支`(f : D → D) → ((a : D) → motive (f a)) → motive (D.lam f)`和 ι 规则$D.\mathrm{rec}\,F\,(\mathrm{lam}\,f) \to F\,f\,(\lambda a.\,D.\mathrm{rec}\,F\,(f\,a))$。一个函数`D → D`给出`D`中的一个元素，而递归器又把它还原为函数，因此`D`可以容纳第 1 章的未类型化 λ 演算，项 Ω 也就重现了。

::: theorem thm:indt-negative (负构造函数)
1. 在简单类型论中添加类型 $D$、构造子 $\mathrm{lam} : (D \to D) \to D$ 以及 @def:indt-recursor 的归纳子 $D.\mathrm{rec}$，其动机为 $\lambda \_.\,D \to D$。然后存在一个类型为 $D$ 的闭合项，且该项没有归约正常形式。
2. 在Lean的逻辑中添加一个命题`Bad`，其构造子为`mk : (Bad → False) → Bad`，并对每个命题`C`提供情形分析`Bad.rec' : ((Bad → False) → C) → Bad → C`。于是`False`有证明。
:::

::: proof
1. 设$F = \lambda f.\,\lambda h.\,f$的类型为$(D \to D) \to (D \to D \to D) \to D \to D$，它是$\mathrm{lam}$在动机$\lambda \_.\,D \to D$下的情形。设
$$ \omega = \lambda x.\,D.\mathrm{rec}\,F\,x\,x : D \to D, \qquad \delta = \mathrm{lam}\,\omega : D, \qquad \Omega = \omega\,\delta : D. $$
利用$H = \lambda y.\,D.\mathrm{rec}\,F\,(\omega\,y)$，该项化为
$$ \omega\,\delta \to_\beta D.\mathrm{rec}\,F\,\delta\,\delta \to_\iota F\,\omega\,H\,\delta \to_\beta (\lambda h.\,\omega)\,H\,\delta \to_\beta \omega\,\delta. $$
$H$内的可归约式是$\omega\,y$，它给出$H' = \lambda y.\,D.\mathrm{rec}\,F\,(D.\mathrm{rec}\,F\,y\,y)$；而$H'$没有可归约式，因为$y$是变量。项$\omega$、$F$和$\delta$都没有可归约式。因此，由$H$位置的$H$或$H'$组成的四个项的环集合，对任意位置的一步归约都是封闭的。集合中每个项的头部都有可归约式，所以都不是正规形式。$\Omega$的所有归约项都在该集合中，因此$\Omega$没有正规形式。
2. 设`notBad : Bad → False`为`fun b => Bad.rec' (fun f => f b) b`，其中包含`C := False`：该情形获得`f : Bad → False`并将其应用于`b`。则`notBad (Bad.mk notBad) : False`。
:::

::: lean thm:indt-negative
:::

两部分都只用到情形分析，因为$F$丢掉了归纳假设，所以问题出在构造子，而不在递归子的强度。@fig:indt-negative画出这个环：$\delta$存着函数$\omega$，而$\omega$作用到$\delta$上会再次展开$\delta$。

::: figure fig:indt-negative {fig=f7-indt-negative width=1.0}
由负构造子$\mathrm{lam} : (D \to D) \to D$构成的项。一次 ι 步和三次 β 步使$D.\mathrm{rec}\,F\,\delta\,\delta$回到自身，所以该项永远达不到正规形式。
:::

Lean 拒绝这两个声明，`(kernel) arg #1 of 'D.lam' has a non positive occurrence of the datatypes being declared`报错，对`Bad.mk`也报同样的错。第二部分只有在用公理代替声明时才能通过：

```lean
axiom Bad : Prop
axiom Bad.mk : (Bad → False) → Bad
axiom Bad.rec' {C : Prop} : ((Bad → False) → C) → Bad → C
theorem notBad : Bad → False := fun b => Bad.rec' (fun f => f b) b
theorem oops : False := notBad (Bad.mk notBad)
#print axioms oops
```

最后一行列出了`[Bad, Bad.mk, Bad.rec']`，即声明本应默默添加的三个公理。

## 正但不严格正

类型`P`带有`mk : ((P → Bool) → Bool) → P`，其中`P`出现在正的位置，Lean 以同样的信息拒绝它。在系统 F 中，正但不严格正的归纳类型仍保持项强正规化[@mendler1991]。在有非直谓的`Prop`时，这样的类型会破坏一致性：Coquand 和 Paulin 证明，在构造演算中，类型$((A \to \mathrm{Prop}) \to \mathrm{Prop}) \to A$的构造子可给出`False`的证明[@coquand1990]。原因在于$X \mapsto \mathrm{mk}\,(\lambda p.\,p = X)$是从$A \to \mathrm{Prop}$到$A$的一一映射，康托尔的论证适用。Lean、Coq 和 Agda 都要求严格正性。

## 查验

该检查依据@def:indt-positive。它把每个参数类型拆成绑定部分和结果部分，若绑定部分出现$T$就拒绝，并要求结果是对参数应用$T$；辅助函数`self`检查最后这一部分：

```go file=examples/F7/indt/positive.go region=indt-positivity
// Positive checks that d is strictly positive. The error names the first
// bad occurrence.
func Positive(d *Decl) error {
    for _, c := range d.Ctors {
        args, res := d.Args(c)
        if err := d.self(res); err != nil {
            return fmt.Errorf("%s.%s returns %s: %v", d.Name, c.Name, res, err)
        }
        for i, a := range args {
            if err := d.strict(a.Ty); err != nil {
                return fmt.Errorf("%s.%s, argument %d of type %s: %v", d.Name, c.Name, i+1, a.Ty, err)
            }
        }
    }
    return nil
}

// strict accepts a type in which T does not occur, and a type
// (y1 : B1) → ... → (yk : Bk) → T ... in which T occurs in no Bj.
func (d *Decl) strict(a *Ty) error {
    if !Occurs(d.Name, a) {
        return nil
    }
    bs, res := Spine(a)
    for _, b := range bs {
        if Occurs(d.Name, b.Ty) {
            return fmt.Errorf("%s occurs to the left of an arrow, in %s", d.Name, b.Ty)
        }
    }
    return d.self(res)
}
```

对它所拒绝的四个声明，检查会输出：

```text
D.lam, argument 1 of type D → D: D occurs to the left of an arrow, in D
Bad.mk, argument 1 of type Bad → False: Bad occurs to the left of an arrow, in Bad
P.mk, argument 1 of type (P → Bool) → Bool: P occurs to the left of an arrow, in P → Bool
Rose.node, argument 1 of type List Rose: Rose occurs inside an argument of List, in List Rose
```

并且它接受程序中的其他十二个声明。Lean 接受 `Rose`，因为其内核会检查 `List`，而拒绝其余三个。
