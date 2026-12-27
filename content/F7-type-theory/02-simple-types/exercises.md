---
title: 练习
---

::: exercise exr:stlc-first-types {level=1}
用@def:stlc-typing中的规则推导每一个判断，或找出失效的规则。

1. $\vdash \lambda x{:}o \to o.\lambda y{:}o.x y : (o \to o) \to o \to o$
2. $\vdash \lambda x{:}o.\lambda f{:}o \to o \to o.f x x : o \to (o \to o \to o) \to o$
3. $\vdash \lambda g{:}(o \to o) \to o.g(\lambda z{:}o.z) : ((o \to o) \to o) \to o$
4. $\vdash \lambda x{:}o \to o.x x : (o \to o) \to o$
:::

::: exercise exr:stlc-typable {level=1}
判断下列纯项中哪些在 Curry 风格下有类型。对有类型的项，用@alg:stlc-infer给出其主类型，并说明其他项为什么没有类型。

1. $\lambda x.\lambda y.y x$
2. $\lambda x.x(\lambda y.y)$
3. $\lambda x.\lambda y.x y y$
4. $(\lambda x.\lambda y.y)(\lambda z.z z)$
5. $\lambda f.\lambda x.x$
:::

::: exercise exr:stlc-twice {level=1}
设$\mathit{twice} = \lambda f.\lambda x.f(f x)$，它表示无类型数词$\overline{2}$。

1. 找出$\overline{0} = \lambda f.\lambda x.x$、$\overline{1} = \lambda f.\lambda x.f x$、$\overline{2}$和$\overline{3}$的主要类型。为何$\overline{1}$的主要类型比$\overline{2}$的主要类型更一般？
2. 证明$\mathit{twice}\,\mathit{twice}$在 Curry 风格下有类型，并给出其主类型的一个推导中对$\mathit{twice}$的两个副本所赋的类型。
:::

::: exercise exr:stlc-church-s {level=2}
给出$S_{A,B,C}$的丘奇风格版本，其中分别对应$S = \lambda x.\lambda y.\lambda z.x z(y z)$、$K_{A,B}$和$K = \lambda x.\lambda y.x$，并给绑定变量指定类型$A$、$B$和$C$，再写出它们的类型。然后为$S K K$的三个部分选择类型，使该丘奇风格项的类型为$A \to A$。用该程序包的命令`stlc`检查$A = o$的答案。
:::

::: exercise exr:stlc-expansion {level=2}
1. 证明$(\lambda x.\lambda y.y)(\lambda z.z z) \to_\beta \lambda y.y$，其中约简具有类型而项没有类型。
2. 对$(\lambda i.i\,i)(\lambda x.x) \to_\beta (\lambda x.x)(\lambda x.x)$做同样的探究，其中红消式的变量出现在其体中。
3. 依照丘奇的风格，设$\Gamma \vdash Q : A$，且$x \notin \operatorname{dom}(\Gamma)$，并且$P$中的绑定变量在$Q$中没有自由出现。证明：若$\Gamma \vdash P[x := Q] : B$，则$\Gamma, x : A \vdash P : B$，因而$\Gamma \vdash (\lambda x{:}A.P) Q : B$。情形$P = x$用到了@sec:stlc-properties中的哪一个命题？
:::

::: exercise exr:stlc-skk {level=2}
设 $M = S K K$，其中 $S$ 和 $K$ 如 @exr:stlc-church-s 所示，写成一个纯项。写出类型 $\tau(M)$ 和 $E(M)$ 中的五个方程，类型变量的编号参照 @sec:stlc-inference 中的示例 $S$，并用 @alg:stlc-infer 解之。用 `go run ./F7/stlc/cmd/stlc -infer` 检查步骤，它会打印出这些步骤。
:::

::: exercise exr:stlc-weak-trace {level=2}
手动对下面的项运行@alg:stlc-normalize。
$$ (\lambda x{:}o \to o.\lambda y{:}o.x(x y))((\lambda z{:}o \to o.z)(\lambda w{:}o.w)). $$
给出每个红活式的度数，每一步中$(d, n)$这一对的值以及归约形式。如果先收缩根节点处的红活式，这对会发生什么变化？
:::

::: exercise exr:stlc-closed-normal {level=2}
仿照@lem:stlc-closed-normal的证明方法，列出每种类型的闭丘奇风格正规项。

1. $o \to o \to o$
2. $(o \to o) \to o$
3. $o \to (o \to o) \to o$
:::

::: exercise exr:stlc-infer-combinators {level=2 compute=true}
求出$S K$、$K I$、$C = \lambda x.\lambda y.\lambda z.x z y$、$B = \lambda x.\lambda y.\lambda z.x(y z)$和$\lambda x.\lambda y.x(\lambda z.y)$的主类型：其中$I = \lambda x.x$表示纯项，请手动计算$C$和$B$的主类型，并用`go run ./F7/stlc/cmd/stlc -infer`计算全部五个的主类型。这五种类型中，哪些是彼此的实例？
:::

::: exercise exr:stlc-tower-count {level=2 compute=true}
用命令`stlc -weak`在项$2_{o \to o}\,3_o$、$3_{o \to o}\,2_o$和$3_{o \to o}\,3_o$上运行策略@alg:stlc-normalize，其中$3_A = \lambda f{:}A \to A.\lambda x{:}A.f(f(f x))$。对每个项给出步数、前四步的二元组，以及正规形所对应的数值。再按规则“$\overline{m}\,\overline{n}$归约为$\overline{n^m}$”核对这些数值。
:::

::: exercise exr:stlc-lean-numerals {level=2 lean=true}
在 Lean 中定义`Num (α : Type) := (α → α) → α → α`，定义带隐式类型的数值`two`和`four`，再定义函数`num : Nat → Num α`，它对每个自然数给出对应的数值。用`rfl`证明`two (α := Nat → Nat) two = (four : Num Nat)`。定义`pow (m : Num (α → α)) (n : Num α) : Num α := m n`，并用`rfl`检查它的两个取值。然后尝试`two (α := Nat) two`，并结合@sec:stlc-weak解释其中的错误。
:::

::: lean exr:stlc-lean-numerals
:::

::: exercise exr:stlc-strengthening {level=3}
证明@prop:stlc-weakening的第 3 部分：若$\Gamma \vdash M : A$，且$\Gamma'$是$\Gamma$中只含$\operatorname{FV}(M)$中变量的那部分，则$\Gamma' \vdash M : A$。
:::

::: exercise exr:stlc-unify-size {level=3}
设$D = \lambda y.\lambda f.f y y$，并设$M_k = \lambda x.D(D(\cdots(D x)\cdots))$，其中有$k$个$D$的副本。

1. 证明$D$的主类型是$\alpha \to (\alpha \to \alpha \to \beta) \to \beta$，且$M_k$的大小为$8k + 2$。
2. 证明$M_k$的主类型中含有$3 \cdot 2^k - 1$个类型变量的出现。因此，把主类型写成树的形式时，其规模可能比项本身大得多，甚至达到指数级。
3. 用`stlc -infer`检查$M_1$、$M_2$和$M_3$的类型。
:::

::: exercise exr:stlc-creation {level=3}
设 $M = \lambda x{:}o \to o.3_o(2_o\,x)$，其中 $3_o$如 @exr:stlc-tower-count所示。

1. 找出$M$的 redex 及其度，并求出二元组$(d, n)$。
2. 收缩最左边度为$d$的 redex，并证明新项的二元组为$(d, n + 1)$。
3. 证明@thm:stlc-weak-normalization的证明对任何满足以下条件的策略都成立：该策略收缩一个度最大的 redex，且该 redex 内部没有度数相同的 redex。然后证明起点最靠右的度最大的 redex 就是这样的 redex。
:::

::: exercise exr:stlc-products {level=3}
在只含箭头的演算中加入积类型$A \times B$、配对与投影@sec:stlc-rules，并在 β 规则旁加上规则$\operatorname{fst} \langle M, N \rangle \to M$和$\operatorname{snd} \langle M, N \rangle \to N$。

1. 把@prop:stlc-generation和@thm:stlc-subject-reduction推广到新引入的项。
2. 若一个项既不是抽象，也不是配对，就称它为中性项。设$\mathrm{Red}_{A \times B}$为满足$\operatorname{fst} M \in \mathrm{Red}_A$和$\operatorname{snd} M \in \mathrm{Red}_B$的项$M$的集合。对$A \times B$证明 CR1 至 CR3。
3. 证明：当$M \in \mathrm{Red}_A$且$N \in \mathrm{Red}_B$时，$\langle M, N \rangle \in \mathrm{Red}_{A \times B}$成立；并推广@thm:stlc-tait和@thm:stlc-strong-normalization。
:::

::: exercise exr:stlc-extended {level=3}
证明@thm:stlc-schwichtenberg的一个方向：每个扩展多项式在$N$处都是可定义的。使用@sec:stlc-expressive中的项$\mathit{add}$、$\mathit{mul}$和$\mathit{zero}$，以及@chk:stlc-expressive中的项$\mathit{nz} = \lambda n{:}N.\lambda f{:}o \to o.\lambda x{:}o.n\,(\lambda y{:}o.f x)\,x$，并用和与积写出$\operatorname{ifzero}(f, g, h)$。
:::

::: exercise exr:stlc-tait1967 {level=4 source=tait1967}
哥德尔系统 T 是在@sec:stlc-expressive的基础上加基类型$\mathbb{N}$、常量$0$、$S$和$R_A$以及除 β 之外的两条规则$R_A$而成的演算。证明系统 T 的每个有类型项都是强规范化的。把$S$和$R_A$始终写成带全部参数的形式，即$S\,n$和$R_A\,a\,g\,n$。取$\mathrm{Red}_{\mathbb{N}} = \mathrm{SN}$；若一个项不是抽象、不是$0$，且不是形如$S\,n$的项，就称它为中性项。证明对所有$a \in \mathrm{Red}_A$、$g \in \mathrm{Red}_{\mathbb{N} \to A \to A}$和$n \in \mathrm{SN}$，有$R_A\,a\,g\,n \in \mathrm{Red}_A$。在关于$\nu(a) + \nu(g) + \nu(n)$的归纳之内，再对$n$的正规形中的符号数$S$作归纳，并指出第二次归纳用在哪里。
:::

::: exercise exr:stlc-milner {level=4 source=milner1978}
用$\operatorname{let} x = N \operatorname{in} M$扩展纯项，其归约结果为$M[x := N]$。类型模式为$\forall \alpha_1 \dots \alpha_n.A$，上下文为每个变量指定一个类型模式，规则有：var 规则，它给$x$赋以其类型模式的任一实例；类型规则${\to}\mathrm{I}$和${\to}\mathrm{E}$；以及
$$ \dfrac{\Gamma \vdash N : A \quad \Gamma, x : \forall \vec{\alpha}.A \vdash M : B}{\Gamma \vdash \operatorname{let} x = N \operatorname{in} M : B}\ \mathrm{let}, $$
其中$\vec{\alpha}$是$A$中在$\Gamma$里不是自由的类型变量。

1. 推导$\vdash \operatorname{let} i = \lambda x.x \operatorname{in} i\,i : \alpha \to \alpha$。
2. 对闭项$N$，证明$\vdash \operatorname{let} x = N \operatorname{in} M : B$成立当且仅当$N$有类型且$\vdash M[x := N] : B$成立，这里$M$不含$\operatorname{let}$。
3. 把@alg:stlc-infer推广到$\operatorname{let}$：先推断$N$的主类型，把它的自由变量泛化，再给$M$中每次出现的$x$一个新的实例。这就是米尔纳的算法 W。
:::
