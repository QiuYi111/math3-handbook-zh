---
title: 类型推断
---

本节研究Curry风格的纯λ-项具有哪些类型。它把问题转化为一组类型之间的方程，用Robinson合一法求解，并证明每个可赋类型的项都有一个主类型，它的所有类型都是该主类型的实例。该算法打印每个方程和求解的每一步。

## 代换与实例

类型代换是一个从有限多个类型变量到类型的映射 $s$。它作用于一个类型 $A$ 的方式是，将 $A$ 中每个在定义域内的变量 $\alpha$ 替换为 $s(\alpha)$，而保持基本类型和其他变量不变；$s(A)$ 是得到的结果。如果存在某个代换 $s$，使得 $A = s(B)$ 成立，则称类型 $A$ 是类型 $B$ 的一个实例。因此，$o \to (o \to o) \to o$ 是 $\alpha \to \beta \to \alpha$ 的实例，其中使用了 $s(\alpha) = o$ 和 $s(\beta) = o \to o$，而 $\alpha \to \alpha$ 是 $\alpha \to \beta$ 的实例，但反过来则不是。如果两个类型互为实例，则它们仅在变量名称上有所不同。

代换保持推导：若$\Gamma \vdash M : A$，则$s(\Gamma) \vdash M : s(A)$，其中$s(\Gamma)$把$s$作用于$\Gamma$中的每个类型。把$s$作用于推导中的每个类型就得到新推导，因为每条规则仍是规则。所以闭项的类型在取实例下封闭；对于“$M$有哪些类型？”这个问题，最好的回答就是一个类型，其他类型都是它的实例。

::: definition def:stlc-unifier (统一与主类型)
1. 类型方程是一对类型，记作$A = B$。有限类型方程组$E$的一个**合一**是代换$s$，使得$E$中的每个方程$A = B$都满足$s(A) = s(B)$。
2. $\sigma$是$E$的最一般合一子，如果$E$的每个合一子$s$都通过它分解：对每个类型$A$，$s(A) = s(\sigma(A))$。
3. 一个闭合纯项 $M$ 的**主类型**是满足 $\vdash M : A$ 的类型 $A$，使得每一个满足 $\vdash M : B$ 的类型 $B$ 都是 $A$ 的一个实例。
:::

::: lean def:stlc-unifier
:::

恒等式$\lambda x.x$具有主类型$\alpha \to \alpha$：其每一个类型都是$B \to B$对某个$B$的实例，即该实例$\alpha := B$。一个项的两个主类型互为实例，因此它们仅在变量名称上不同，我们称之为主类型。

在第二部分中，条件说明了$s = s \circ \sigma$，因此$s$首先执行$\sigma$的操作，然后进行更多操作。所以$s(A)$是$\sigma(A)$在每一个$A$上的一个实例：最一般的合一使选择最少。

## 类型方程

要给闭项$M$定类型，给$M$的每个绑定变量一个类型变量，每个$\lambda$各一个，并给$M$中的每个应用一个表示其值的新类型变量。然后@def:stlc-typing的规则说明每个子项的类型应是什么。若$P$是变量$x$，则子项$P$的类型$\tau(P)$是$x$的变量。若$P = \lambda x.Q$且$t_x$是$x$的变量，则它是$t_x \to \tau(Q)$；若$P$是应用$Q R$，则它是新变量$t_P$。每个应用$Q R$给出方程
$$ \tau(Q) = \tau(R) \to t_{Q R}, $$
这表示$Q$是一个将$R$的类型映射到$Q R$类型的函数。集合$E(M)$包含$M$中每个应用对应的一个方程。

该包的函数`Equations`在遍历表达式时同时计算$\tau(M)$和$E(M)$。

对于$S = \lambda x.\lambda y.\lambda z.x z(y z)$，$x$、$y$和$z$的变量是$t_1$、$t_2$和$t_3$，应用$x z$、$y z$和$x z(y z)$得到$t_4$、$t_5$和$t_6$。三个方程是
$$ t_1 = t_3 \to t_4, \qquad t_2 = t_3 \to t_5, \qquad t_4 = t_5 \to t_6, $$
以及$\tau(S) = t_1 \to t_2 \to t_3 \to t_6$。

::: proposition prop:stlc-equations (类型是方程的解) {lean="none: the type equations are defined on named terms with distinct bound variables, and the proof of both parts is long"}
设$M$是闭纯项，其绑定变量两两不同，$\tau(M)$和$E(M)$如上。

1. 如果$s$是$E(M)$的一个合一式，则$\vdash M : s(\tau(M))$。
2. 若$\vdash M : B$，则$E(M)$有合一$s$使$s(\tau(M)) = B$。
:::

::: proof
对于$M$的子项$P$，设$\Gamma_P$是这样的上下文：对$P$上方的每个由$\lambda$绑定的变量，它给出该变量的类型变量。第1部分由对每个子项$P$的命题$s(\Gamma_P) \vdash P : s(\tau(P))$推出，该命题对$P$作归纳证明。对变量，这就是规则var。对$P = \lambda x.Q$，由$Q$的命题，其上下文为$\Gamma_P, x : t_x$，再利用${\to}\mathrm{I}$得到。对$P = Q R$，$Q$和$R$的命题分别给出类型$s(\tau(Q))$和$s(\tau(R))$，由于$s$是合一，所以$s(\tau(Q)) = s(\tau(R)) \to s(t_P)$；于是${\to}\mathrm{E}$适用。对$P = M$，上下文为空。

对第2部分，取$\vdash M : B$的一个推导。因为规则沿着项的树结构，$M$的每个子项$P$都恰好是该推导中一个判断的项。$M$的每个$\lambda x$被一条规则${\to}\mathrm{I}$拆开，该规则给$x$一个类型。设$s(t_x)$是$x$的这个类型，$s(t_P)$是应用$P$的判断的类型。对$P$作归纳，判断$P$的类型为$s(\tau(P))$；在根处得到$s(\tau(M)) = B$。对应用$Q R$，规则${\to}\mathrm{E}$给$Q$类型$s(\tau(R)) \to s(t_{Q R})$，它也是$s(\tau(Q))$，所以$s$满足$Q R$的方程。
:::

所以$M$的类型就是$E(M)$的各合一的取值$s(\tau(M))$，求这些类型就是求解树之间的方程。

## 合一

::: algorithm alg:stlc-infer (用合一做类型推断)
一个闭合的纯项 $M$。输出：$M$的主类型，或说明$M$无类型。

1. 将$M$中的绑定变量重命名，使得它们互不相同。计算$\tau(M)$和列表$E = E(M)$，并令$\sigma$为空替换。
2. 若$E$为空，停止：输出为$\sigma(\tau(M))$，其变量按首次出现顺序重命名为$\alpha, \beta, \gamma, \dots$。
3. 把第一个方程$A = B$从第二个方程$E$中减去。
4. 如果$A$和$B$类型相同，则去掉该方程。
5. 否则，如果一边是变量$\alpha$，另一边是类型$C$：如果$\alpha$出现在$C$中，则失败。如果不存在，则在$E$中的每一个方程以及每一个类型$\sigma(\beta)$中将$C$代入$\alpha$，并在$\sigma$中添加$\alpha \mapsto C$。
6. 否则，如果$A = A_1 \to A_2$和$B = B_1 \to B_2$，将两个方程$A_1 = B_1$和$A_2 = B_2$置于$E$之前。
7. 否则失败：该方程把一个基本类型等同于另一个基本类型，或等同于一个箭头类型。
8. 去步骤 2。
:::

::: lean alg:stlc-infer
:::

步骤5是求解变量的步骤，其中的检验叫“出现检查”。项$\lambda x.x x$的方程$t_1 = t_1 \to t_2$在此处失败：没有任何树等于一个以它为真子部分的树。步骤4至7是函数`Unify`，该函数每走一步都写一行日志：步骤4写“drop”，步骤5写“put”，步骤6写“split”，失败时写“fail”。

```go file=examples/F7/stlc/infer.go region=stlc-unify
// Unify solves the equations by Robinson's method and logs each step. It
// takes the first equation: if both sides are equal it drops it; if one side
// is a variable that does not occur in the other side, it puts the other
// side for the variable everywhere; if both sides are arrows it replaces the
// equation by the equations of the two halves; otherwise there is no
// solution.
func Unify(eqs []Equation, log *[]string) (Subst, error) {
    s := Subst{}
    todo := append([]Equation(nil), eqs...)
    for len(todo) > 0 {
        e := todo[0]
        todo = todo[1:]
        l, r := e.L, e.R
        switch {
        case TEqual(l, r):
            *log = append(*log, "drop "+e.String())
        case l.Kind == TVar || r.Kind == TVar:
            if l.Kind != TVar {
                l, r = r, l
            }
            if occurs(l.Name, r) {
                *log = append(*log, fmt.Sprintf("fail %s: %s occurs in %s", e, l, r))
                return nil, fmt.Errorf("no solution: %s occurs in %s", l, r)
            }
            *log = append(*log, fmt.Sprintf("put %s for %s", r, l))
            one := Subst{l.Name: r}
            for x, b := range s {
                s[x] = one.Apply(b)
            }
            s[l.Name] = r
            for k := range todo {
                todo[k] = Equation{one.Apply(todo[k].L), one.Apply(todo[k].R)}
            }
        case l.Kind == r.Kind && l.Kind != Base:
            *log = append(*log, "split "+e.String())
            todo = append([]Equation{{l.L, r.L}, {l.R, r.R}}, todo...)
        default:
            *log = append(*log, "fail "+e.String())
            return nil, fmt.Errorf("no solution: %s", e)
        }
    }
    return s, nil
}

```

::: proposition prop:stlc-unification (兰兰的统一) {lean="none: the proof of termination and of the most general unifier needs a long measure argument on the equations"}
@alg:stlc-infer的步骤3至8在每一个有限的类型方程列表$E$上都会停止。如果它们失败，$E$没有合一子。如果它们停止时$E$为空，则代换$\sigma$是它们开始时那个列表的最一般合一子。
:::

::: proof
为了证明终止性，设$v$为某一轮开始时$E$中不同变量的个数（也包括所选的那个方程）。设$n$为此时$E$中符号的个数，每个原子和每个箭头各算一个符号。步骤4不增加$v$，但会降低$n$。步骤5会降低$v$。步骤5之后，$\alpha$不再出现在$E$中：因为它的每一处出现都已被$C$取代，且$C$不含$\alpha$，而$C$的变量原本就在$E$中。步骤6不改变$v$，但把$n$降低$2$，即$A$和$B$中两个箭头所占的位置。因此，每执行一个不停止的步骤，数对$(v, n)$都会按字典序下降；而按这种字典序严格下降的自然数对序列是有限的。

其余部分：设$E_0$为起始列表，并把满足$\alpha$属于$\sigma$的定义域的方程$\alpha = \sigma(\alpha)$所组成的集合记作$\bar{\sigma}$。不变量是：代换$s$是$E_0$的合一子，当且仅当它是$E \cup \bar{\sigma}$的合一子；并且$\sigma$的定义域中没有变量出现在$E$或任何类型$\sigma(\beta)$中。开始时它成立，此时$E = E_0$，且$\sigma$为空。步骤4删去的方程是所有代换都满足的。步骤6把$A_1 \to A_2 = B_1 \to B_2$换成$A_1 = B_1$和$A_2 = B_2$，而两个箭头类型相等，当且仅当它们的两个部分分别相等。在步骤5中，满足$s(\alpha) = s(C)$的代换$s$给出：每个类型$D$对应$s(D) = s(D')$，类型$D'$则由$D$把其中的$\alpha$换成$C$得到。所以$s$满足旧方程，当且仅当它满足$\alpha = C$以及新加入的方程。步骤5之后，$\alpha$不出现在$E$中，也不出现在$\sigma$各类型的类型中，并且$C$不含旧$\sigma$定义域中的任何变量，因为$C$原本就在$E$中。因此不变量的后半部分再次成立。

如果步骤5失败，那么$\alpha$出现在$C$和$C \ne \alpha$中，于是对每个$s$，树$s(C)$都以$s(\alpha)$为真子部分，并且$s(\alpha) \ne s(C)$。如果步骤7失败，那么方程形如$o = o'$（两个不同的基本类型）、$o = B_1 \to B_2$或$B_1 \to B_2 = o$，而代换不会改变基本类型。在两种情况下，$E$中都有某个方程没有合一子，由不变量可知$E_0$也没有合一子。

如果步骤结束时$E$为空，则不变量说明$E_0$的合一式就是$\bar{\sigma}$的合一式。代换$\sigma$是一个：$\sigma(\sigma(\alpha)) = \sigma(\alpha)$，因为$\sigma(\alpha)$中不包含$\sigma$域中的任何变量。每一个合一式$s$都满足$s(\alpha) = s(\sigma(\alpha))$对$\alpha$在$\sigma$域中的任意变量，以及对其他任意变量$\sigma(\alpha) = \alpha$。因此对每种类型$A$都有$s(\sigma(A)) = s(A)$，且$\sigma$是最一般的。
:::

::: theorem thm:stlc-principal (主类型) {lean="none: the proof needs the correctness of unification and of the type equations, which are not yet in Lean"}
一个闭合的纯项$M$可类型化，当且仅当@alg:stlc-infer在其上成功，此时输出是$M$的一个主类型。
:::

::: proof
如果算法失败，则由@prop:stlc-unification，$E(M)$没有合一子；由@prop:stlc-equations的第2部分，$M$没有类型。如果算法成功，它结束时得到$E(M)$的一个最一般合一子$\sigma$。由@prop:stlc-equations的第1部分，有$\vdash M : \sigma(\tau(M))$；步骤2中变量的重命名保持这一性质，因为重命名本身是一种代换。如果$\vdash M : B$，则由第2部分可得到一个合一子$s$，满足$s(\tau(M)) = B$。由于$\sigma$是最一般的，所以有$B = s(\tau(M)) = s(\sigma(\tau(M)))$，它是$\sigma(\tau(M))$的一个实例。
:::

## 运行记录

程序包的报告会打印出方程、合一的日志和类型。@fig:stlc-unification给出了在$S$上的运行记录。

::: figure fig:stlc-unification {fig=f7-stlc-unification width=1.0}
$S = \lambda x.\lambda y.\lambda z.x z(y z)$的类型推断。左图：$S$对应的树，以及每个绑定变量和每个应用的类型变量。中图：三个方程，每个应用对应一个。右图：合一的三个步骤，每一步为一个变量给出一个类型，最后是变量重命名后得到的主类型。
:::

`ExampleReport`对七个项运行推断；它的输出以如下内容开头

```text
λx.x
  type α → α
λx.λy.x
  type α → β → α
λx.λy.λz.xz(yz)
  equation t1 = t3 → t4
  equation t2 = t3 → t5
  equation t4 = t5 → t6
  put t3 → t4 for t1
  put t3 → t5 for t2
  put t5 → t6 for t4
  type (α → β → γ) → (α → β) → α → γ
```

$I$和$K$没有应用，所以没有方程，它们的类型就是$\tau$本身。对$S$而言，三个步骤依次解出$t_1$、$t_2$和$t_4$，而$\sigma(\tau(S))$为$(t_3 \to t_5 \to t_6) \to (t_3 \to t_5) \to t_3 \to t_6$，重命名后得到$\alpha$、$\beta$、$\gamma$的写法。它的形状正是F2的希尔伯特系统中的公理H2，即$(\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi))$；而$K$的类型$\alpha \to \beta \to \alpha$则具有其公理H1的形状，即$\varphi \to (\psi \to \varphi)$，正如柯里在1934年所见到的[@curry1934]。对$\lambda f.\lambda x.f(f x)$，两个方程是$t_1 = t_2 \to t_3$和$t_1 = t_3 \to t_4$。解出$t_1$后，第二个方程变成$t_2 \to t_3 = t_3 \to t_4$，拆分会迫使$t_2 = t_3 = t_4$：一个被应用到自身结果的函数，其参数和结果必须具有相同的类型。对$\lambda x.x x$，单独的方程$t_1 = t_1 \to t_2$在出现检查处失败。在$S K K$上的运行得到$5$个方程、共$15$步，最后以$\alpha \to \alpha$结束，这是恒等函数的类型，即由$S K K$所计算的函数（@exr:stlc-skk）。

丘奇风格项的删减（抹去类型）所得的主类型，说明了哪些丘奇风格的类型是可能的：如果$\vdash M : A$是丘奇风格的，那么$A$是$|M|$的主类型的一个实例。测试`TestChurchCurry`在四个项上检验这一点，其中用函数`Instance`把一个类型与另一个匹配。

## Let 与 Lean

项$(\lambda i.i\,i)(\lambda x.x)$没有类型，因为$i\,i$没有，尽管它的归约结果$\lambda x.x$有类型。程序常常想给一个函数起名，并在两种类型上使用它，正如这里对$i$的用法。米尔纳的 ML 语言增加了一种形式$\operatorname{let} x = N \operatorname{in} M$，它的类型化方式是把$M$中的每个$x$都看成$N$的一个副本。先算出$N$的主类型，再将其类型变量一般化，然后$M$中每处出现的$x$各自得到一个实例[@milner1978]。于是$\operatorname{let} i = \lambda x.x \operatorname{in} i\,i$具有类型$\alpha \to \alpha$。米尔纳证明了类型化后的 ML 程序在运行时不会出错，并给出了算法 W，它把@alg:stlc-infer扩展到$\operatorname{let}$。达马斯和米尔纳在1982年证明，W 仍然能找出主类型[@damasmilner1982]。这就是 ML、OCaml 和 Haskell 的类型推断。@exr:stlc-milner完整演示了这一过程。

Lean 不推断主类型。它采用丘奇风格。当绑定器没有类型时，精细器会像步骤5那样，用合一从项的其余部分求出缺失的类型。精细器是 Lean 中 F4 在“精细”一节所描述的部分。它不会把剩余的变量变成一般化的。因此`#check fun f x => f (f x)`会报错，错误信息说明在`f`处需要一个函数：没有任何东西能确定`f`的类型，而 Lean 不会把它当成类型变量。多态函数必须把它的类型作为参数，正如第5章所解释的。

```lean
example : (Nat → Nat) → Nat → Nat := fun f x => f (f x)
def twice {α : Type} (f : α → α) (x : α) : α := f (f x)
#check @twice
```

第一行检查：`f`和`x`的类型由期望类型给出。第二行把类型变量作为隐式参数给出，`#check @twice`打印出`@twice : {α : Type} → (α → α) → α → α`，即$\lambda f.\lambda x.f(f x)$的主类型，其中把$\alpha$作为参数。

::: check chk:stlc-inference
1. 写出$\lambda x.\lambda y.y x$的方程并求解，再给出它的主类型。
2. $o \to o \to o$是$\alpha \to \beta \to \alpha$的实例吗？$(o \to o) \to o \to o$呢？$\alpha \to \alpha$是$\alpha \to \beta \to \alpha$的实例吗？
3. @alg:stlc-infer中的哪一步在$\lambda x.\lambda y.x y(y x)$上失败？
:::
