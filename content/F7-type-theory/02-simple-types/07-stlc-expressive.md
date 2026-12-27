---
title: 什么类型的项可以计算
---

未经类型的λ演算可以计算所有可计算函数。本节探讨有类型的λ演算能计算哪些函数，其中数字以一种类型的丘奇数表示。结果是一个较小的函数类：加法、乘法以及零测试，但没有前驱函数。本节最后给出这一差距的原因——一个对角论证，说明没有任何总函数演算能够逃脱该限制，并引出哥德尔系统T，它通过引入递归运算符扩展了功能。

## 字体中的数字

$n$在类型$A$中的教会数是教会风格项
$$ \overline{n}_A = \lambda f{:}A \to A.\lambda x{:}A.f^n x, $$
属于类型 $N_A = (A \to A) \to A \to A$，其中 $f^n x$是 $f$对 $x$应用 $n$次，如同第一章末尾链接部分所述。其擦除形式是未类型的数字 $\overline{n}$。如同 @sec:stlc-weak，$N$是 $N_o$，该部分的项 $2_A$是 $\overline{2}_A$。当类型明确时，我们写作 $\overline{n}$表示 $\overline{n}_o$。

一个函数$f : \mathbb{N}^k \to \mathbb{N}$在$N$处可定义，如果存在一个闭合项$F$，该闭合项以$\vdash F : N \to \cdots \to N \to N$为参数，具有$k$个类型为$N$的参数，满足
$$ F\,\overline{n_1} \cdots \overline{n_k} =_\beta \overline{f(n_1, \dots, n_k)} $$
对所有 $n_1, \dots, n_k \in \mathbb{N}$成立。由 @thm:stlc-strong-normalization及Church-Rosser定理，左边有一个归约正常形式，且它是类型为 $N$的闭合正常项。下一个引理列出这些项。

::: lemma lem:stlc-closed-normal (类型为 N 的闭合正常项)
类型$N = (o \to o) \to o \to o$的闭合正常Church风格项是$n \ge 0$的$\overline{n}$以及项$\lambda f{:}o \to o.f$。
:::

::: proof
不是抽象的正规项是把变量$y$放在首位的应用$y\,M_1 \cdots M_m$，因为若首位是$\lambda$，就会成为可归约项。闭项没有自由变量，所以闭的正规项是抽象；由@prop:stlc-generation，它是$\lambda f{:}o \to o.P$，且$f : o \to o \vdash P : o \to o$和$P$都是正规的。若$P$不是抽象，则$P = y\,P_1 \cdots P_m$，而$y = f$是语境中唯一的变量；由于$f$具有类型$o \to o$，且$P$具有相同的类型，故$m = 0$且$P = f$。若$P = \lambda x{:}o.Q$，则$Q$是语境$f : o \to o, x : o$中类型为$o$的正规项，且$Q$不是抽象，因为$o$不是箭头类型。所以$Q = y\,Q_1 \cdots Q_m$。若$y = x$，则$m = 0$，因为$x$具有类型$o$。若$y = f$，则$m = 1$且$Q = f\,Q_1$，其中$Q_1$与$Q$同类。对$Q$的大小归纳，得到某个$n$使$Q = f^n x$，且$\lambda f{:}o \to o.\lambda x{:}o.f^n x = \overline{n}$。
:::

::: lean lem:stlc-closed-normal
:::

项$\lambda f{:}o \to o.f$是$\overline{1}$的η-短形式，它不是数词。它在下文有用。

## 三个可定义函数

加法、乘法和零测试在$N$上是可定义的：
$$ \begin{aligned} \mathit{add} &= \lambda m{:}N.\lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.m\,f\,(n\,f\,x), \\ \mathit{mul} &= \lambda m{:}N.\lambda n{:}N.\lambda f{:}o \to o.m\,(n\,f), \\ \mathit{zero} &= \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.x)\,(f\,x). \end{aligned} $$
和将$f$应用$n$次，再应用$m$次；积将$n\,f$应用$m$次。测试将常函数$\lambda y.x$应用于$f x$，共$n$次：若$n = 0$，结果是$f x$，即数词$1$；否则是$x$，即数词$0$。`ExampleValue`检查类型并在$0, \dots, 3$上计算值，每个第一参数对应一行。`Value`将擦除后的项应用于无类型数词，按正规序归一化，并把结果读作数词。

```go file=examples/F7/stlc/expressive.go region=stlc-value
// Value applies the closed term m to the numerals of args, normalizes the
// result in normal order, and reads the normal form as a numeral. It gives
// false if there is no normal form within limit steps or the normal form is
// not a numeral.
func Value(m *ulc.Term, limit int, args ...int) (int, bool) {
    for _, a := range args {
        m = ulc.A(m, Church(a))
    }
    ts, ok := ulc.Reduce(ulc.NormalOrder, m, limit)
    if !ok {
        return 0, false
    }
    return ReadNumeral(ts[len(ts)-1])
}

```

```text
λm:N.λn:N.λf:o→o.λx:o.m f (n f x) true <nil>
0 1 2 3
1 2 3 4
2 3 4 5
3 4 5 6
λm:N.λn:N.λf:o→o.m (n f) true <nil>
0 0 0 0
0 1 2 3
0 2 4 6
0 3 6 9
λn:N.λf:o→o.λx:o.n (λy:o.x) (f x) true <nil>
1 0 0 0
```

记号`true`表示`Check`给项赋予类型$N \to N \to N$或$N \to N$。@fig:stlc-numerals显示了三个表。

::: figure fig:stlc-numerals {fig=f7-stlc-numerals width=1.0}
程序包计算出的项$\mathit{add}$、$\mathit{mul}$、$\mathit{zero}$在类型$N = (o \to o) \to o \to o$下对数字$0$至$3$的值。左：$m + n$；中：$m \cdot n$；右：测试，它在$0$处为$1$，其余处为$0$。每张表下方是计算它的项，省略了其约束变量的类型。
:::

指数运算缺失。在第一章中，$\overline{n}\,\overline{m}$归约到$\overline{m^n}$，而在@sec:stlc-weak中，项$2_{o \to o}\,2_o$具有类型$N$。但那里两个数词的类型不同，分别为$N_{o \to o}$和$N_o$，且没有类型为$N \to N \to N$的项能计算$m^n$。施温岑贝格定理恰好说明了哪些函数是可定义的。

## 扩展多项式

扩展多项式是满足这些规则的函数$\mathbb{N}^k \to \mathbb{N}$，对所有$k$而言。

1. 常数函数$0$和$1$，以及投影$(n_1, \dots, n_k) \mapsto n_i$，都是扩展的多项式。
2. 如果$f$和$g$是$k$元扩张多项式，那么$f + g$和$f \cdot g$也是。
3. 如果$f$、$g$和$h$是$k$元扩张多项式，那么函数$\operatorname{ifzero}(f, g, h)$也是，它在$\vec{n}$处的值：若$f(\vec{n}) = 0$，则为$g(\vec{n})$，否则为$h(\vec{n})$。

没有规则3时，这些是自然数系数的多项式。有了它，函数可以在由零测试划分的有限多个区域上取不同的多项式，如$\operatorname{ifzero}(n_1, n_2, n_1 \cdot n_2)$：当$n_1 = 0$时取$n_2$，否则取$n_1 n_2$。

::: theorem thm:stlc-schwichtenberg (施温岑贝格) {lean="none: the proof needs the normal forms of all closed terms from numerals to numerals and the extended polynomials, which is long"}
在简单类型λ演算中，函数 $\mathbb{N}^k \to \mathbb{N}$ 在 $N$ 处可定义当且仅当它是扩展多项式。
:::

我们不证明而陈述该定理@schwichtenberg1975。一个方向是@exr:stlc-extended：上述三个项连同常量与投影，给出所有扩展多项式。另一个方向取类型为$N \to \cdots \to N \to N$的闭正规项，通过分析@lem:stlc-closed-normal中的正规项，从其形式读出函数。有一个推论只需该定理的陈述。

::: proposition prop:stlc-no-predecessor (无前驱) {lean="none: the proof needs the theorem of Schwichtenberg, which is not yet in Lean"}
前驱函数（满足$\operatorname{pred}(0) = 0$和$\operatorname{pred}(n + 1) = n$）在$N$上是不可定义的。$n \mapsto 2^n$也是。
:::

::: proof
首先，每个一元扩展多项式$f$对所有$n \ge 1$都与一个具有自然数系数的多项式$p$一致。证明按规则归纳。常函数和恒等函数是多项式；多项式的和与积仍是多项式。对于$\operatorname{ifzero}(f, g, h)$，设$f$、$g$和$h$在$n \ge 1$处分别与多项式$p$、$q$和$r$一致。若$p$是零多项式，则$f(n) = 0$对所有$n \ge 1$成立，且$\operatorname{ifzero}(f, g, h)$在该处与$q$一致。否则，$p$在某个幂$n^i$处有系数$c \ge 1$，且其所有系数均为自然数，所以$p(n) \ge c\,n^i \ge 1$对所有$n \ge 1$成立；于是$\operatorname{ifzero}(f, g, h)$在该处与$r$一致。

若前驱函数可定义，则由@thm:stlc-schwichtenberg，存在具有自然数系数的多项式$p$，满足对所有$n \ge 1$都有$p(n) = n - 1$。多项式$p(n) - n + 1$将有无穷多个根，因此它恒为零，于是$p(n) = n - 1$的常数系数为$-1$，这不是自然数。至于$2^n$，次数为$e$的多项式$p$不可能对所有$n \ge 1$满足$p(n) = 2^n$，因为$2^n / n^e$无界。
:::

克里尼是丘奇的学生。他在20世纪30年代初的无类型演算中，利用数词对实现了前驱函数。类型化演算只能通过改变数词的类型来做同样的技巧，使输入的类型比输出的大；在同一个类型上，它是失败的。

## 没有解释器

一个总演算无法包含自身的解释器。证明是将康托尔的对角线论证应用于类型$N \to N$的闭合项。

::: proposition prop:stlc-no-interpreter (没有解释器)
设$M \mapsto \ulcorner M \urcorner$是从闭合的Church风格项（类型为$N \to N$）到$\mathbb{N}$的任意一一映射。不存在类型为$N \to N \to N$的闭合项$E$，使得
$$ E\,\overline{\ulcorner M \urcorner}\,\overline{n} =_\beta M\,\overline{n} $$
对每一个类型为$N \to N$的闭合项$M$以及每一个$n \in \mathbb{N}$。
:::

::: proof
设$E$为这样的项。设$\mathit{succ} = \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.f(n\,f\,x)$，其后继，以及$D = \lambda n{:}N.\mathit{succ}\,(E\,n\,n)$。则$D$是闭合的且$\vdash D : N \to N$成立。设$d = \ulcorner D \urcorner$。假设给出
$$ E\,\overline{d}\,\overline{d} =_\beta D\,\overline{d} =_\beta \mathit{succ}\,(E\,\overline{d}\,\overline{d}). $$
$E\,\overline{d}\,\overline{d}$这个项的类型是$N$，因此由@thm:stlc-strong-normalization和@thm:stlc-subject-reduction可知，它有一个正常形式$P$，且是闭合的、类型为$N$的。由@lem:stlc-closed-normal可知，$P$对某个$k$或$\lambda f{:}o \to o.f$是$\overline{k}$。在第一种情况下，$\mathit{succ}\,\overline{k}$约化为$\overline{k + 1}$；在第二种情况下，$\mathit{succ}\,(\lambda f{:}o \to o.f)$约化为$\lambda f{:}o \to o.\lambda x{:}o.f(f x) = \overline{2}$。无论如何，$P$在β转换下等价于另一个不同的正常项$\overline{k + 1}$或$\overline{2}$。这与正常形式的唯一性相矛盾，而该唯一性由Church-Rosser定理（@prop:ulc-unique-normal-form）所保证。
:::

::: lean prop:stlc-no-interpreter
:::

在无类型演算中，对于可计算的编码，这样的项$E$存在，因为该演算能计算每个可计算函数。在那里，论证失效。项$E\,\overline{d}\,\overline{d}$不必有正规形式，而方程$X =_\beta \mathit{succ}\,X$有解$X = Y\,\mathit{succ}$，该解没有正规形式。所以，每个项都归一化的演算不能解释自身；而能解释自身的演算有不能归一化的项。Lean 在这个意义上是全的：它检查过的定义，除`partial`和`unsafe`的以外，都必须终止；且它的内核是在 Lean 之外写的。

## 迈向系统 T

扩展多项式与可计算函数之间的差距，部分靠把自然数作为基本类型并加一个递归子来填补，如 F4（递归子）中那样。哥德尔的系统 T 有基本类型$\mathbb{N}$，带常量$0 : \mathbb{N}$和$S : \mathbb{N} \to \mathbb{N}$，且对每个类型$A$有常量$R_A : A \to (\mathbb{N} \to A \to A) \to \mathbb{N} \to A$，并有两条规则
$$ R_A\,a\,g\,0 \to a, \qquad R_A\,a\,g\,(S\,n) \to g\,n\,(R_A\,a\,g\,n). $$
前驱是$R_{\mathbb{N}}\,0\,(\lambda n.\lambda r.n)$。每个原始递归函数都是可定义的；借助$R_{\mathbb{N} \to \mathbb{N}}$，阿克兰函数也可定义，它比任何原始递归函数都增长得快。Tait 方法仍证明强归一化（@exr:stlc-tait1967），而由上面的对角论证，系统 T 仍不定义每个可计算函数。Lean 的`Nat.rec`是带依赖类型的递归子$R_A$，第八章从归纳类型的声明推导出它。

::: check chk:stlc-expressive
1. 把$\mathit{zero}\,\overline{0}$和$\mathit{zero}\,\overline{2}$归约到正规形式。
2. 哪个函数由$\lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.f x)\,x$定义？它是一个扩展多项式吗？
3. 项$\lambda f{:}o \to o.f$为什么不是数词？它η-相等于是哪个数词？
:::
