---
title: 策略
---

策略决定下一步归约哪个可归约项。由@thm:ulc-church-rosser，两种策略若都能到达范式，则到达同一个范式；但一种策略能到达范式，另一种可能永远运行下去。本节比较两种主要策略。

## 正规序与应用序

项的可归约项按其第一个符号的位置从左到右排序，如`Redexes`所示。若一个可归约项不被其他可归约项包含，它就是最外层的；若它不包含其他可归约项，它就是最内层的。

::: algorithm alg:ulc-reduce (正规序与应用序)
输入：项$M$、一种策略和步数上限$n$。输出：归约过程中的各个项，以及最后一个是否为范式。

1. 若$M$没有可归约项，就停止：$M$是范式。
2. 正规序选择最左边的可归约项。它是最外层的，因为包含另一个可归约项的可归约项必定从它的左边开始。应用序选择最左边的、最内层的可归约项。
3. 约简所选的可归约项；若还未完成$n$步，则以新项回到第1步。
:::

::: lean alg:ulc-reduce
:::

```go file=examples/F7/ulc/reduce.go region=reduce
// Reduce runs the strategy on m for at most limit steps. It gives the terms
// of the reduction, m first, and says whether the last one is in normal form.
func Reduce(s Strategy, m *Term, limit int) ([]*Term, bool) {
    trace := []*Term{m}
    for len(trace) <= limit {
        p, ok := Choose(s, m)
        if !ok {
            return trace, true
        }
        m = Contract(m, p)
        trace = append(trace, m)
    }
    return trace, Normal(m)
}

```

`ExampleReduce`在@fig:ulc-opening的项上运行这两种策略。正规序先约简根处的可归约项并复制参数，因此需要三步。应用序先约简参数，因此需要两步：

```text
0  (λx.xx)((λy.y)z)
1  (λy.y)z((λy.y)z)
2  z((λy.y)z)
3  zz
normal: true
0  (λx.xx)((λy.y)z)
1  (λx.xx)z
2  zz
normal: true
```

但应用序也可能在正规序停止的地方永远运行下去。在$(\lambda x.y)\,\Omega$中，最左边的可归约项就是整个项，最左边的最内层可归约项是$\Omega$。所以`ExampleReduce_strategies`至多三步后给出

```text
0  (λx.y)((λx.xx)(λx.xx))
1  y
normal: true
0  (λx.y)((λx.xx)(λx.xx))
1  (λx.y)((λx.xx)(λx.xx))
2  (λx.y)((λx.xx)(λx.xx))
3  (λx.y)((λx.xx)(λx.xx))
normal: false
```

@fig:ulc-strategies把两个例子都画在各自的约简图中。

::: figure fig:ulc-strategies {fig=f7-ulc-strategies width=1.0}
两种策略在两个约简图中的对比。左：$(\lambda x.x x)((\lambda y.y)z)$的图。正规序经过三步到达$z z$（实线），应用序经过两步（虚线）。右：$(\lambda x.y)\,\Omega$。正规序一步到达$y$，而应用序永远在$(\lambda x.y)\,\Omega$的循环里。
:::

应用序在$(\lambda x.y)\,\Omega$上失败，因为它先约简一个函数随后又删除的参数。正规序从不这样做：只有当左侧没有可归约项能删除或复制它时，它才约简一个可归约项。这就是下一个定理的思想。

::: theorem thm:ulc-normalization (规范化) {lean="none: the proof needs the standardization theorem, which is long and not yet in Lean"}
若$M$有范式$N$，那么$M$按正规序归约是有限的，并且终止于$N$。
:::

这里不证明这个定理。通常的证明借助 Curry 的标准化定理 [@curry1958]。该定理说：若$M \twoheadrightarrow_\beta N$，则存在从$M$到$N$的归约，且从左到右进行。也就是说，每一步之后，后面的步骤都不会约简该步可归约项左侧某个可归约项的副本。Takahashi 用并行归约给出了这两个定理的简短证明 [@takahashi1995]，Barendregt 给出了经典证明 [@barendregt1984，第11章和第13章]。

## 二十个项

`ExampleReduce_twenty`让两种策略分别运行二十个项，每步最多进行$50$步。表中给出正规序（NO）和应用序（AO）的步数，在$50$步内没有范式时用破折号表示，并给出范式。这里$B = \lambda x.\lambda y.\lambda z.x(y z)$和$Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$，其中$I$、$K$和$S$与@sec:ulc-beta-eta相同。

| | 项 | NO | AO | 范式 |
|---|-----------|---|---|-----------|
| 1 | $(\lambda x.x x)((\lambda y.y)z)$ | 3 | 2 | $z z$ |
| 2 | $(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ | 4 | 3 | $w w$ |
| 3 | $(\lambda x.y)\,\Omega$ | 1 | - | $y$ |
| 4 | $\Omega$ | - | - | - |
| 5 | $S K K$ | 4 | 4 | $\lambda z.z$ |
| 6 | $K I \Omega$ | 2 | - | $\lambda x.x$ |
| 7 | $(\lambda x.\lambda y.x)a b$ | 2 | 2 | $a$ |
| 8 | $\lambda x.(\lambda y.y)x$ | 1 | 1 | $\lambda x.x$ |
| 9 | $(\lambda f.\lambda x.f(f x))(\lambda f.\lambda x.f(f x))$ | 6 | 5 | $\lambda x.\lambda x'.x(x(x(x x')))$ |
| 10 | $(\lambda x.x x x)(\lambda x.x x x)$ | - | - | - |
| 11 | $\lambda z.(\lambda x.\lambda y.x)z$ | 1 | 1 | $\lambda z.\lambda y.z$ |
| 12 | $(\lambda x.\lambda y.x y)y$ | 1 | 1 | $\lambda y'.y y'$ |
| 13 | $(\lambda x.x x)(\lambda y.(\lambda z.z)y)$ | 4 | 3 | $\lambda y.y$ |
| 14 | $S I I a$ | 5 | 5 | $a a$ |
| 15 | $B f g x$ | 3 | 3 | $f(g x)$ |
| 16 | $Y f$ | - | - | - |
| 17 | $(\lambda x.\lambda y.y x)a(\lambda z.z)$ | 3 | 3 | $a$ |
| 18 | $(\lambda x.\lambda y.y)\,\Omega$ | 1 | - | $\lambda y.y$ |
| 19 | $(\lambda n.\lambda f.\lambda x.f(n f x))(\lambda f.\lambda x.f x)$ | 3 | 3 | $\lambda f.\lambda x.f(f x)$ |
| 20 | $(\lambda x.x x)(\lambda x.\lambda y.y)$ | 2 | 2 | $\lambda y.y$ |

表中有三种模式。两种策略都停止时，得到相同的范式，正如@prop:ulc-unique-normal-form所述。应用序停止时，正规序也停止，正如@thm:ulc-normalization所述；正规序可能步数更多（第1、2、9、13行），因为它会复制未约简的参数。在第3、6、18行中，应用序在函数会删除的参数上永远运行。第12行说明了重命名：参数中的自由$y$落在$\lambda y$之下，所以代入把约束变量改名为$y'$。@exr:ulc-twenty要求手算出其中一些步数。

## 编程语言中的策略

编程语言固定一种策略，并且不在$\lambda$之下进行归约：函数是一个值，函数体只在被调用时执行。传值调用在调用前先把参数归约为一个值，类似应用序；大多数语言都这样做，Lean 编译出的代码也是如此。传名调用则原样传递未归约的参数，类似正规序。

Lean 的内核和策略也会归约项。一个项是弱头范式，如果它是λ-抽象，或形如$x M_1 \dots M_n$，其中$x$是变量，$n \ge 0$。Lean 的函数`whnf`在此类项处停止，不约简λ内部或参数内部。命令`#reduce`约简到完全范式。

```lean
import Lean
#reduce fun (f : Nat → Nat) (x : Nat) => (fun (g : Nat → Nat) => g (g x)) f

open Lean Elab Term Meta in
#eval show TermElabM Unit from do
  let e ← elabTerm (← `(fun (f : Nat → Nat) => (fun (g : Nat → Nat) (x : Nat) => g (g x)) f)) none
  let e ← instantiateMVars e
  logInfo m!"whnf: {← whnf e}"
  logInfo m!"reduce: {← reduce e}"
  let a ← elabTerm (← `((fun (g : Nat → Nat) (x : Nat) => g (g x)) (fun n => n + 1))) none
  let a ← instantiateMVars a
  logInfo m!"whnf: {← whnf a}"
```

```text
fun f x => f (f x)
whnf: fun f => (fun g x => g (g x)) f
reduce: fun f x => f (f x)
whnf: fun x => (fun n => n + 1) ((fun n => n + 1) x)
```

第一个`whnf`没有变化，因为该项已经是λ-抽象。第二个约简头部的可归约项，得到一个λ-抽象后停止，内部还剩两个可归约项。

::: check chk:ulc-strategies
1. 按正常顺序约简$K I \Omega$，并说明应用顺序如何归约。
2. 写出在$(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$上进行正常顺序归约的四个步骤。
3. $\lambda x.(\lambda y.y)x$是否处于弱头规范形？$(\lambda y.y)(\lambda x.x)$呢？
:::
