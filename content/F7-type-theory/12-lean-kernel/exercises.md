---
title: 练习
---

::: exercise exr:lkern-expr-succ {level=1}
把`fun x : Nat => x + 1`的内核表达式写成@def:lkern-expression中构造子的树，其中参数采用展开器显式写出的形式（@sec:lkern-expressions）。哪些节点是`const`，哪个是`bvar`，哪些是`lit`？用`set_option pp.all true`和`#check`检查你的树。
:::

::: exercise exr:lkern-beta-rfl {level=1}
@def:lkern-whnf的哪一步得到`(fun x => x) 3 ≡ 3`，哪一步得到`(let y := 3; y) ≡ 3`？内核在@def:lkern-defeq的哪一步用到它？
:::

::: exercise exr:lkern-print-small {level=1}
不用 Lean，预测`#print axioms`对`theorem t1 (p q : Prop) (hp : p) : p ∨ q := Or.inl hp`和对`theorem t2 (p : Prop) (h : ¬¬p) : p := (Classical.em p).elim id (fun hn => absurd hn h)`会打印什么。然后在 Lean 中检查。
:::

::: exercise exr:lkern-heights {level=1}
取`def a : Nat := 1`、`def b : Nat := a + a`和`def c : Nat := b`。三者中哪个高度最大？检查`c ≡ b`时，内核首先展开哪个定义，它是否会展开`a`？
:::

::: exercise exr:lkern-eta-pair {level=2}
对于`p : Nat × Nat`，列出@def:lkern-defeq中证明`p ≡ (p.1, p.2)`的步骤，以及证明`(fun q : Nat × Nat => q) ≡ (fun q => (q.1, q.2))`的步骤。哪一步需要函数的 η，哪一步需要结构的 η？
:::

::: exercise exr:lkern-axioms-std {level=2}
`#print axioms Nat.add_comm`打印出它不依赖任何公理，`#print axioms Classical.em`打印出三个公理。根据证明解释这两个结果：`Nat.add_comm`是如何证明的，每个公理又在哪里进入`Classical.em`？
:::

::: exercise exr:lkern-funext-steps {level=2}
设`f := fun n : Nat => 0 + n`和`g := fun n : Nat => n`，且`h : ∀ n, f n = g n`是`Nat.zero_add`的证明。`f`和`g`在定义上相等吗？按@thm:lkern-funext的形式写出项`funext h`，并列出内核检查其类型为`f = g`的步骤。
:::

::: exercise exr:lkern-quot-iota {level=2}
设`r x y := x % 2 = y % 2`在`Nat`上，且`F := Quot.lift (fun n => n % 2) (fun x y h => h)`，用`F (Quot.mk r 7)`逐步化简。为什么Lean接受`F (Quot.mk r 7) = 1`用`rfl`证明，却拒绝`F q = 1`用`rfl`证明，其中`q : Quot r`是变量？
:::

::: exercise exr:lkern-read-export {level=2}
下面几行是`Tiny.lean`（@sec:lkern-print-axioms）导出内容的一部分，其中表达式 4、5、10、16 和 22 分别是`P`、`z`、`bvar 0`、`s`和`two`。用树结构重建这个定理的类型和值，并为它命名。

```text
{"app":{"arg":5,"fn":16},"ie":19}
{"app":{"arg":19,"fn":16},"ie":20}
{"app":{"arg":20,"fn":4},"ie":21}
{"app":{"arg":22,"fn":4},"ie":23}
{"forallE":{"binderInfo":"default","body":23,"name":16,"type":21},"ie":24}
{"ie":25,"lam":{"binderInfo":"default","body":10,"name":16,"type":21}}
{"thm":{"all":[15],"levelParams":[],"name":15,"type":24,"value":25}}
```
:::

::: exercise exr:lkern-native-decide {level=2}
定理`nd`用`native_decide`证明。在Lean 4.36.0中，`#print axioms nd`会打印出什么？这个公理的类型是什么？为什么math3-lean的`checkaxioms`会拒绝`nd`（@prop:m3l-axioms-check），尽管这个命题是真的？给出一个`native_decide`能证明的假命题，并说明是哪个属性让它成为可能。
:::

::: exercise exr:lkern-compute-axioms {level=2 compute=true}
写一个含三个定理的Lean文件：一个用`rfl`证明，一个用`funext`证明，一个用`Classical.em`证明。用`leanexport`和这三个定理的名字导出该文件，对导出内容运行`lkern -axioms`，把每一行与Lean中的`#print axioms`作比较。然后运行`lkern -check`，说出它在哪儿停下来，以及为什么。
:::

::: exercise exr:lkern-diaconescu-lean {level=2 lean=true}
用`Classical.choose`和`Classical.choose_spec`，而非`Classical.em`，在Lean中写出@thm:lkern-diaconescu的证明，并用`#print axioms`检验它依赖于`propext`、`Classical.choice`和`Quot.sound`。
:::

::: lean exr:lkern-diaconescu-lean
:::

::: exercise exr:lkern-diaconescu-bool {level=3}
用谓词$U\,b := (b = \mathrm{true}) \vee p$和$V\,b := (b = \mathrm{false}) \vee p$替代`Prop`，在`Bool`上证明@thm:lkern-diaconescu。哪些步骤发生了变化？是否仍需要`propext`？
:::

::: exercise exr:lkern-funext-proof {level=3}
在没有函数的η规则的内核中（没有@def:lkern-defeq的第8步）证明@thm:lkern-funext：说明同一个项在此时证明了$(\lambda x.\,f\,x) = (\lambda x.\,g\,x)$。证明：在这样的内核中，对任意$f$和$g$都有`funext`，当且仅当对任意$f$都能证明$f = \lambda x.\,f\,x$。
:::

::: exercise exr:lkern-axiom-closure-go {level=3}
证明@alg:lkern-axioms为导出中的每个声明$d$给出由@def:lkern-axiom-dependency组成的集合$D(d)$。利用这一点：Tarjan算法在处理完一个有边指向的强连通分量之后，才完成这个分量。
:::

::: exercise exr:lkern-eta-structure-proof {level=3}
@prop:lkern-eta-structure的证明假设检查到达第9步时，$t$保持不变。通过关于检查在$t$上所执行的δ步数的归纳法，证明对于一个以定义为头的项$t$的命题成立。也证明对于一个弱头归约形式为构造器应用$S.\mathrm{mk}\,\vec{p}\,\vec{a}$的$t$的命题成立。
:::

::: exercise exr:lkern-diaconescu1975 {level=4 source=diaconescu1975}
Diaconescu证明了：满足选择公理的拓扑斯是布尔代数。用集合论写出他的论证：给定命题$p$，令$A = \{x \in \{0, 1\} \mid x = 0 \vee p\}$和$B = \{x \in \{0, 1\} \mid x = 1 \vee p\}$，并在$\{A, B\}$上取一个选择函数。证明$p \vee \neg p$，并说明集合论中的哪条公理替代了`propext`和`funext`。
:::

::: exercise exr:lkern-carneiro2019 {level=4 source=carneiro2019}
Carneiro表明：在转换规则中用内核的检查代替定义相等性，会使主体归约性失效。设$\alpha$、$\beta$和$\gamma$是类型，在@sec:cic-limits中，该检查接受$\alpha \Leftrightarrow \beta$和$\beta \Leftrightarrow \gamma$，但不接受$\alpha \Leftrightarrow \gamma$，并设$e : \gamma$。利用$\mathrm{id}_\alpha$和$\mathrm{id}_\beta$，构造一个类型为$\alpha$的项，它被该检查接受，归约后却成为该检查在类型$\alpha$上拒绝的项。
:::
