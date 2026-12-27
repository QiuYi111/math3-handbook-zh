---
title: 《系统 F 中的数据》
---

系统F没有基本类型，却能定义布尔值、数字、对偶类型、和类型以及列表。其思想是通过数据能执行的操作来定义数据。布尔值用于在任意类型的两个值之间进行选择，因此布尔值的类型是选择者的类型。一个数字$n$可用于在任意类型上迭代一个函数$n$次，因此数字就是其自身的迭代器。

## 编码

::: definition def:sysf-encoding (数据的编码)
布尔类型、自然数类型、积类型、和类型、列表类型以及空类型是
$$ \mathrm{Bool} = \forall X.X \to X \to X, \qquad \mathrm{Nat} = \forall X.(X \to X) \to X \to X, \qquad \bot = \forall X.X, $$
$$ \begin{gathered} A \times B = \forall X.(A \to B \to X) \to X, \qquad A + B = \forall X.(A \to X) \to (B \to X) \to X, \\ \mathrm{List}\,A = \forall X.(A \to X \to X) \to X \to X, \end{gathered} $$
其中$X$在$A$和$B$中不是自由变量。构造子是下面库中的项$\mathrm{true}$、$\mathrm{false}$和数字$\overline{n} = \Lambda X.\lambda f{:}X \to X.\lambda x{:}X.f^n x$，后者形如$\mathrm{succ}$，其中$\mathrm{pair}$、$\mathrm{inl}$、$\mathrm{inr}$、$\mathrm{nil}$和$\mathrm{cons}$。这些是数据类型的**非直谓编码**。
:::

::: lean def:sysf-encoding
:::

检验器会检查库中的每一项，而`sysf -defs`会打印各项的类型，例如$\mathrm{pair} : \forall A.\forall B.A \to B \to A \times B$和$\mathrm{map} : \forall A.\forall B.(A \to B) \to \mathrm{List}\,A \to \mathrm{List}\,B$：

```go file=examples/F7/sysf/encode.go region=sysf-encode
// Defs is the library of encodings. An entry may use the names before it.
var Defs = [][2]string{
    {"id", "ΛX.λx:X.x"},
    {"true", "ΛX.λx:X.λy:X.x"},
    {"false", "ΛX.λx:X.λy:X.y"},
    {"not", "λb:Bool.b [Bool] false true"},
    {"succ", "λn:Nat.ΛX.λf:X → X.λx:X.f (n [X] f x)"},
    {"add", "λm:Nat.λn:Nat.m [Nat] succ n"},
    {"mul", "λm:Nat.λn:Nat.m [Nat] (add n) 0"},
    {"iszero", "λn:Nat.n [Bool] (λb:Bool.false) true"},
    {"pair", "ΛA.ΛB.λa:A.λb:B.ΛX.λk:A → B → X.k a b"},
    {"fst", "ΛA.ΛB.λp:A × B.p [A] (λa:A.λb:B.a)"},
    {"snd", "ΛA.ΛB.λp:A × B.p [B] (λa:A.λb:B.b)"},
    {"inl", "ΛA.ΛB.λa:A.ΛX.λf:A → X.λg:B → X.f a"},
    {"inr", "ΛA.ΛB.λb:B.ΛX.λf:A → X.λg:B → X.g b"},
    {"case", "ΛA.ΛB.ΛC.λs:A + B.λf:A → C.λg:B → C.s [C] f g"},
    {"step", "λp:Nat × Nat.pair [Nat] [Nat] (snd [Nat] [Nat] p) (succ (snd [Nat] [Nat] p))"},
    {"pred", "λn:Nat.fst [Nat] [Nat] (n [Nat × Nat] step (pair [Nat] [Nat] 0 0))"},
    {"nil", "ΛA.ΛX.λc:A → X → X.λn:X.n"},
    {"cons", "ΛA.λh:A.λt:List A.ΛX.λc:A → X → X.λn:X.c h (t [X] c n)"},
    {"map", "ΛA.ΛB.λf:A → B.λl:List A.l [List B] (λa:A.λr:List B.cons [B] (f a) r) (nil [B])"},
    {"append", "ΛA.λk:List A.λl:List A.k [List A] (cons [A]) l"},
    {"rev", "ΛA.λl:List A.l [List A → List A] (λa:A.λk:List A → List A.λr:List A.k (cons [A] a r)) (λr:List A.r) (nil [A])"},
    {"twice", "ΛA.λl:List A.append [A] l l"},
    {"exfalso", "ΛA.λe:∀X.X.e [A]"},
}
```

每种类型都说明其数据如何使用。$A \times B$的元素$p$接收一个函数$k : A \to B \to X$，并把两个分量交给它，因此$\mathrm{fst}$传递的是$\lambda a.\lambda b.a$。$A + B$的元素接收两个函数，并调用其中一个，因此情况分析$\mathrm{case}$只是把它们传下去。由$\mathrm{cons}$和$\mathrm{nil}$构造的列表$[a_1, a_2, a_3]$，其范式是$\Lambda X.\lambda c.\lambda n.c\,a_1\,(c\,a_2\,(c\,a_3\,n))$，其中省略了类型：这是以$c$处理$\mathrm{cons}$、以$n$处理$\mathrm{nil}$的列表折叠。这些步骤
$$ \mathrm{fst}\,[A]\,[B]\,(\mathrm{pair}\,[A]\,[B]\,a\,b) \twoheadrightarrow_\beta a, \qquad \mathrm{case}\,[A]\,[B]\,[C]\,(\mathrm{inl}\,[A]\,[B]\,a)\,f\,g \twoheadrightarrow_\beta f\,a $$
就是第 3 章的绕路约简，由$\beta$和$\beta\forall$完成。空类型$\bot$有消去子$\mathrm{exfalso} : \forall A.\bot \to A$，它把参数应用于$A$。

## 布尔值与数字

当系统 F 的项不含可归约式时，它处于范式。如同@lem:cuho-normal-shape所示，范式是$\lambda x{:}A.N$、$\Lambda X.N$，或$x\,P_1 \cdots P_k$，其中每个$P_i$是范式或类型$[B]$。如果应用的头不是变量，那么它就是$\lambda$或$\Lambda$应用于某个东西。在带类型的项中，$\lambda$只应用于项，$\Lambda$只应用于类型，所以这是一个可归约式。

::: proposition prop:sysf-booleans (闭合的正常布尔值与数值)
1. 类型为$\mathrm{Bool}$的闭合正常项是$\mathrm{true}$和$\mathrm{false}$。
2. 类型为$\mathrm{Nat}$的闭合范式是$\overline{n}$其中$n \ge 0$，以及$\Lambda X.\lambda f{:}X \to X.f$。
:::

::: proof
闭合范式不可能是变量应用于参数，因为那样它的头就是自由的。因此，由类型的唯一性，类型为$\forall X.A$的闭合范式是$\Lambda X.N$，其中$\vdash N : A$；类型为$A \to B$的闭合范式是$\lambda x{:}A.N$。

1. $\mathrm{Bool}$的闭合范式是$\Lambda X.\lambda x{:}X.N$，其中$x : X \vdash N : X \to X$和$N$都是范式。如果$N$是$x\,P_1 \cdots P_k$，那么$k = 0$和$N$就具有类型$X$，而它不是$X \to X$。所以$N = \lambda y{:}X.N'$，其中$x : X, y : X \vdash N' : X$；而$N'$是$x$或$y$，因为$\lambda$或$\Lambda$没有类型$X$，并且这两个变量都不带参数。
2. $\mathrm{Nat}$的闭合范式是$\Lambda X.\lambda f{:}X \to X.N$，其中$f : X \to X \vdash N : X \to X$。要么$N = f$，要么$N = \lambda x{:}X.N'$，其中$f : X \to X, x : X \vdash N' : X$。在后一种情形下，$N'$是变量应用于参数；对$N'$作归纳，可知它对这样的$N''$是$x$或$f\,N''$，所以对某个$n$有$N' = f^n x$。
:::

::: lean prop:sysf-booleans
:::

由第 6 章吉拉德的定理，每个闭合项都有范式；再由@thm:sysf-church-rosser，这个范式是唯一的。因此，$\mathrm{Bool}$的每个闭合项都约简为$\mathrm{true}$和$\mathrm{false}$中唯一的一个。

::: proposition prop:sysf-numerals (数字上的运算)
对所有类型$A$、闭合项$f : A \to A$和$a : A$，以及所有$m, n \ge 0$：
1. $\overline{n}\,[A]\,f\,a \twoheadrightarrow_\beta f^n a$;
2. $\mathrm{succ}\,\overline{n} \twoheadrightarrow_\beta \overline{n + 1}$，$\mathrm{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m + n}$和$\mathrm{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \overline{m n}$；
3. $\mathrm{iszero}\,\overline{0} \twoheadrightarrow_\beta \mathrm{true}$ 和 $\mathrm{iszero}\,\overline{n + 1} \twoheadrightarrow_\beta \mathrm{false}$。
:::

::: proof
1. 一个$\beta\forall$步和两个$\beta$步。
2. $\mathrm{succ}\,\overline{n}$约简为$\Lambda X.\lambda f.\lambda x.f\,(\overline{n}\,[X]\,f\,x)$；对绑定变量使用第一部分，得到$\overline{n + 1}$。由第一部分，$\mathrm{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \mathrm{succ}^m\,\overline{n}$，按第一条结论它约简为$\overline{m + n}$，共用了$m$次。同样，$\mathrm{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta (\mathrm{add}\,\overline{n})^m\,\overline{0}$约简为$\overline{m n}$，可对$m$作归纳。
3. 由第一部分，$\mathrm{iszero}\,\overline{n} \twoheadrightarrow_\beta (\lambda b{:}\mathrm{Bool}.\mathrm{false})^n\,\mathrm{true}$；当$n = 0$时它是$\mathrm{true}$，否则约简为$\mathrm{false}$。
:::

::: lean prop:sysf-numerals
:::

第 2 章的数字对某个固定的$A$具有类型$N_A = (A \to A) \to A \to A$，而@prop:stlc-no-predecessor表明：在这些数字上，前驱无法定义。在系统 F 中，同一个数字可用于每个类型；而且，对$\mathrm{Nat}$的函数可以在由$\mathrm{Nat}$本身构造出的类型上迭代。前驱在有序对上迭代：从$(0, 0)$出发，把$(a, b) \mapsto (b, b + 1)$应用$n$次，当$n \ge 1$时得到$(n - 1, n)$，它的第一个分量就是答案。

::: proposition prop:sysf-predecessor (前驱)
$\mathrm{pred}\,\overline{0} \twoheadrightarrow_\beta \overline{0}$，以及 $\mathrm{pred}\,\overline{n + 1} \twoheadrightarrow_\beta \overline{n}$ 对所有 $n \ge 0$ 成立。
:::

::: proof
记$\langle a, b \rangle$为$\mathrm{pair}\,[\mathrm{Nat}]\,[\mathrm{Nat}]\,a\,b$，并记$\mathrm{snd}$和$\mathrm{fst}$为它们在$\mathrm{Nat}$、$\mathrm{Nat}$处的实例。若$p \twoheadrightarrow_\beta \langle \overline{a}, \overline{b} \rangle$，则由@prop:sysf-numerals$\mathrm{step}\,p \twoheadrightarrow_\beta \langle \mathrm{snd}\,p, \mathrm{succ}\,(\mathrm{snd}\,p) \rangle \twoheadrightarrow_\beta \langle \overline{b}, \overline{b + 1} \rangle$。对$k$作归纳：$\mathrm{step}^k \langle \overline{0}, \overline{0} \rangle$在$k = 0$时约简为$\langle \overline{0}, \overline{0} \rangle$，在$k \ge 1$时约简为$\langle \overline{k - 1}, \overline{k} \rangle$。现在由@prop:sysf-numerals的第 1 部分得$\mathrm{pred}\,\overline{n} \twoheadrightarrow_\beta \mathrm{fst}\,(\overline{n}\,[\mathrm{Nat} \times \mathrm{Nat}]\,\mathrm{step}\,\langle \overline{0}, \overline{0} \rangle) \twoheadrightarrow_\beta \mathrm{fst}\,(\mathrm{step}^n \langle \overline{0}, \overline{0} \rangle)$，而$\mathrm{fst}$取第一个分量。
:::

::: lean prop:sysf-predecessor
:::

命令`sysf -norm "pred 3"`按正常序约简项，并打印：

```text
type      Nat
typed     59 steps: 36 β, 23 β∀; normal true
typed nf  ΛX.λf:X → X.λx:X.f (f x)
erased    36 steps in normal order; normal true
value     2
```

我们根据范式所属的类型读出它的值。@fig:sysf-pred给出了$n = 0, \dots, 10$时的计数：$n$每增加一个单位，就要$10$个$\beta$步和$6$个$\beta\forall$步。因此，这种编码的前驱所需时间与$n$成线性关系；而在 F4 的归纳数类型上，它只需递归器的一步。

::: figure fig:sysf-pred {fig=f7-sysf-pred width=1.0}
$\mathrm{pred}\,\overline{n}$在$n = 0, \dots, 10$下按正规序的归约步骤，来自`sysf -norm`：带类型项的全部步骤，以及它的$\beta$步骤；这些步骤与擦除类型后项的步骤相同。从$n = 1$起，带类型的计数为$16 n + 11$，擦除类型后的计数为$10 n + 6$。
:::

系统F在$\mathrm{Nat}$上定义的函数远超@thm:stlc-schwichtenberg中的扩展多项式：阿克曼函数可以通过在类型$\mathrm{Nat} \to \mathrm{Nat}$上迭代来定义。第6章说明了哪些函数是可定义的。

::: check chk:sysf-encodings
1. 写出$\mathrm{and} : \mathrm{Bool} \to \mathrm{Bool} \to \mathrm{Bool}$，其中第一个参数只出现一次。
2. 为什么$\Lambda X.\lambda f{:}X \to X.f$不是数词？它的行为像哪个数词？
3. 在列表的编码中，库里的哪个项是$[a, b]$？$\mathrm{append}\,[A]\,[a]\,[b]$的正规形式是什么？
:::
