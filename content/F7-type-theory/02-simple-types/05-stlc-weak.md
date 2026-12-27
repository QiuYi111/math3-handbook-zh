---
title: 弱正规化
---

本节证明每一个带类型的项都有归约正常形式。证明为每个红还原分配一个度数，即函数类型的大小，并对度数最大的红还原进行归约。一步操作可以复制红还原并产生新的红还原，但证明表明它所生成的新红还原的度数更小。本节最后指出归约的代价：所需的步数可能是一个指数塔。

本节和下一节的项，是Church风格的项，箭头是唯一的类型构造。这些项都在上下文$\Gamma$中具有类型。由@thm:stlc-subject-reduction可知，一个有类型的项的每次归约都有类型，且类型相同，因此它的每个归约结果的子项也都有类型。

## 度

::: definition def:stlc-degree (度)
类型$A$的度$\delta(A)$，就是它作为树的高度：原子为$\delta(A) = 1$，$\delta(A \to B) = 1 + \max(\delta(A), \delta(B))$。可约式$(\lambda x{:}A.P) Q$的度，是其函数$\lambda x{:}A.P$的类型$A \to B$的度$\delta(A \to B)$。一项的度是它所有可约式的度中最大的；若没有可约式，则为$0$。
:::

::: lean def:stlc-degree
:::

所以$\delta(o \to o) = 2$，$\delta((o \to o) \to o \to o) = 3$，且每个可约式的度至少为$2$。用$N_A$表示类型$(A \to A) \to A \to A$，用$N$表示$N_o$，用$2_A = \lambda f{:}A \to A.\lambda x{:}A.f(f x)$表示类型$A$上的Church数$2$，它有类型$N_A$。项$2_{o \to o}\,2_o$把类型$N_{o \to o}$上的"应用两次"函数作用在$N$上的同一函数上。其函数的类型为$N_{o \to o} = ((o \to o) \to o \to o) \to (o \to o) \to o \to o$，度为$4$，所以它的唯一可约式的度为$4$。

证明需要知道一项在某一步之后的可约式从哪里来。设$M \to_\beta M'$收缩可约式$R = (\lambda x{:}A.P) Q$，其中$P$具有类型$B$。$M'$的一个可约式是$M$中可约式$R'$的剩余，如果它是$R'$收缩后得到的结果。这有五种情况。可约式$R$本身没有剩余。若$R'$在$R$之外，它有一个剩余，位置不变。若$R'$包含$R$，它有一个剩余，位置不变，只是$R$的收缩结果取代了$R$。若$R'$在$P$之内，它在$P[x := Q]$中有一个剩余，其中$Q$替换了$x$。若$R'$在$Q$之内，它在每个$Q$的副本中都有一个剩余，每个剩余对应$x$在$P$中的一次自由出现，因此可能没有剩余，也可能有很多。剩余与被它来自的可约式度相同。原因是用类型为$A$的项替换类型为$A$的变量，不改变子项的类型（@prop:stlc-substitution）。

::: lemma lem:stlc-created (新生成的可约式) {lean="none: the proof needs the residuals of redexes, which are not yet defined in Lean"}
设$M \to_\beta M'$收缩可约式$R = (\lambda x{:}A.P) Q$，其度为$\delta(A \to B)$。$M'$中不是$M$的可约式剩余的每个可约式，度为$\delta(A)$或$\delta(B)$，因此其度小于$R$的度。
:::

::: proof
$M'$中的可约式，是函数为$\lambda$的应用。这一步只在$R$处改变$M$。所以$M'$中不是剩余的可约式，是原来在$M$中不是可约式、后来变成可约式的应用。它的函数或这个应用本身，正是$P[x := Q]$被放入的地方，或是$Q$的一份副本被放入的地方。有三种情形。

1. $R$是$M$中应用$R\,Q'$的函数，而$P$是抽象$\lambda y{:}B_1.P'$。于是$R\,Q'$成为可约式$(\lambda y{:}B_1.P'[x := Q])\,Q'$，其函数的类型是$P$的类型$B$。
2. $R$是$M$中应用$R\,Q'$的函数，$P = x$，且$Q$是抽象。于是$R\,Q'$成为$Q\,Q'$，其函数$Q$的类型是$A$。
3. $P$有子项$x\,P'$，且$Q$是抽象。于是，针对这个$x$的$Q$的副本，就是可约式$Q\,P'[x := Q]$的函数，而$Q$的类型是$A$。

在第一种情形，新可约式的度为$\delta(B)$，在另外两种情形为$\delta(A)$。两者都小于$\delta(A \to B) = 1 + \max(\delta(A), \delta(B))$。
:::

## 证明

图灵把这一证明写在一篇未发表的札记中，甘迪于1980年将其发表[@gandy1980turing]。它精心选择每一步。

::: theorem thm:stlc-weak-normalization (弱正规化)
简单类型λ演算的每个项都有正规形。先取度最大的可约式，再在其中取最靠右的一个进行收缩，这样的策略能达到正规形。
:::

::: proof
设$M$是一个有类型的项。给每个项指定数对$(d, n)$，其中$d$是它的度，$n$是它度为$d$的可约式的个数；正规项的数为$(0, 0)$。设$M$的数为$(d, n)$，其中$d > 0$，并设$R = (\lambda x{:}A.P) Q$是度为$d$的可约式中最靠右的一个。$R$内部的每个可约式，无论是在$P$中还是在$Q$中，都起始于$R$的起始位置右侧，因此度小于$d$。收缩$R$，再看新项$M'$中度$d$的可约式。由@lem:stlc-created，它们是$M$中度$d$的可约式（除$R$之外，它已消失）的剩余。这些可约式都不在$Q$内，所以每个恰有一个剩余。因此$M'$有$n - 1$个度为$d$的可约式，且没有度更大的可约式。若$n > 1$，它的数为$(d, n - 1)$；若$n = 1$，它的数为$(d', n')$，其中$d' < d$。

所以数对在每一步都按字典序减小。在这种顺序下，不存在自然数对的无限严格递减序列。第一个数只能减小有限次，而在第一个数两次减小之间，第二个数每一步都减小。因此该策略经有限步后停止，停在一个数为$(0, 0)$的项，它是$M$的正规形。
:::

::: lean thm:stlc-weak-normalization
:::

选哪个可约式收缩很重要。若$Q$内有一个度为$d$的可约式，这一步会把它复制，复制次数等于$x$在$P$中出现的次数，计数$n$可能会增加。选择度最大的可约式中最靠右的一个，就能避免这种情况。证明表明，这一策略的每一步消除一个度最大的可约式，且不生成同样度的可约式。这一证明给出一个算法。

::: algorithm alg:stlc-normalize (按度正规化) {lean="none: the algorithm needs the degree of each redex and the trace of the pairs, which are not yet defined in Lean"}
输入：以箭头为唯一类型构造的项$M$，在上下文$\Gamma$中类型化。输出：$M$的正规形，以及数对$(d, n)$的轨迹。

1. 按第一个符号的位置，从左到右列出$M$中的可约式，每个都附上由其函数的类型算出的度。
2. 若一个也没有，就停止：$M$是正规的。
3. 设$d$是最大的度，$n$是度为$d$的可约式的个数。输出$(d, n)$。
4. 收缩列表中度为$d$的最后一个可约式，然后用新项回到第1步。
:::

`Redexes`列出各个可约式及其路径和度。路径沿用第一章的记法：`b`表示$\lambda$的主体，`f`表示应用的函数，`a`表示应用的参数。`Pick`选取度最大的可约式中最后一个，`WeakNormalize`重复这一过程。

```go file=examples/F7/stlc/normalize.go region=stlc-weak
// Pick chooses the redex that the proof of weak normalization contracts: of
// the redexes of the largest degree, the one that starts furthest to the
// right. No redex of that degree lies inside it.
func Pick(rs []Redex) (Redex, bool) {
    d, _ := Measure(rs)
    for k := len(rs) - 1; k >= 0; k-- {
        if rs[k].Degree == d {
            return rs[k], true
        }
    }
    return Redex{}, false
}

// Step is one line of a trace of WeakNormalize.
type Step struct {
    Term     *Tm
    D, N     int   // the measure of Term
    Contract Redex // the redex contracted next, if Term is not normal
}

// WeakNormalize contracts the redex that Pick chooses until the term is
// normal or limit steps are done.
func WeakNormalize(g Context, m *Tm, limit int) ([]Step, bool) {
    var steps []Step
    for k := 0; ; k++ {
        rs := Redexes(g, m)
        d, n := Measure(rs)
        r, ok := Pick(rs)
        steps = append(steps, Step{Term: m, D: d, N: n, Contract: r})
        if !ok {
            return steps, true
        }
        if k == limit {
            return steps, false
        }
        m = Contract(m, r.Path)
    }
}

```

## 轨迹

取本节开头那个只有度为$4$的一个可约式的项$2_{o \to o}\,2_o$。`ExampleWeakNormalize`打印轨迹，包括步骤、数对$(d, n)$、下一步收缩的可约式，以及擦去类型后的项。然后它打印一行`true`，表示已达到正规形。其余输出见下个标题：

```text
0   (4,1)  contract degree 4 at ""  (λf.λx.f(fx))(λf.λx.f(fx))
1   (3,2)  contract degree 3 at "ba"  λx.(λf.λx.f(fx))((λf.λx.f(fx))x)
2   (3,1)  contract degree 3 at "b"  λx.(λf.λx.f(fx))(λx'.x(xx'))
3   (2,2)  contract degree 2 at "bba"  λx.λx'.(λx'.x(xx'))((λx'.x(xx'))x')
4   (2,1)  contract degree 2 at "bb"  λx.λx'.(λx'.x(xx'))(x(xx'))
5   (0,0)  normal  λx.λx'.x(x(x(xx')))
```

第一步收缩度为$4$的可约式，按@lem:stlc-created的情形3生成两个度为$3$的可约式。体是$f(f x)$，它在函数位置有两处$f$，而参数是抽象。在第1步的项中，这两个可约式的函数都是$2_o$，其类型是度为$3$的$N$。位于`ba`的可约式起始于`b`的可约式右侧，并位于后者的参数内部，策略先收缩它。若先收缩`b`的可约式，就会把`ba`的可约式复制两次。@fig:stlc-degrees把第1步的项画成树。数对依次为$(4,1)$、$(3,2)$、$(3,1)$、$(2,2)$、$(2,1)$、$(0,0)$，每步都下降，正规形是$\lambda x.\lambda x'.x(x(x(x x')))$，即数$4$，其第一个约束变量是$x$。

::: figure fig:stlc-degrees {fig=f7-stlc-degrees width=1.0}
$\lambda x.2_o\,(2_o\,x)$作为树，是轨迹第1步中的项。两个可约式标出各自的度$3$，分别在路径`b`和`ba`上。策略收缩`ba`处的可约式，即度最大、最靠右的一个，它位于另一个可约式的参数内部。
:::

命令`go run ./F7/stlc/cmd/stlc -weak '(λf:N.λx:o->o.f(fx))(λf:o->o.λx:o.f(fx))'`打印这一轨迹。解析器把`N`读作$N_o = (o\to o)\to o\to o$，在$A = o\to o$时它也是$A\to A$，所以第一个抽象是$2_{o\to o}$。

## 正规化的长度

这个证明给出了步数的上界，而这个上界很大。一步把$(\lambda x.P) Q$换成$P[x := Q]$，即在$x$的至多$|P|$处出现的位置各放入一份$Q$，因此大小为$s \ge 2$的项变成大小至多为$s^2$的项。在策略的一轮中，即度保持为$d$的那些步骤中，计数$n$每步减少1。因此，从大小$s$开始的一轮至多有$s$步，结束时大小至多为$s^{2^s} \le 2^{2^{2s}}$。度为$d$的项至多需要$d - 1$轮，因为每个可约式的度至少为$2$。所以步数至多是$d - 1$个大小之和，其中每个都是前一个的双指数：这是一个指数塔，其高度随$d$增长。

没有策略在某些方面表现得更好。写出$2 \uparrow\uparrow k$，表示$k$个2组成的塔，带有$2 \uparrow\uparrow 0 = 1$和$2 \uparrow\uparrow (k + 1) = 2^{2 \uparrow\uparrow k}$。项$T_k$是$2\,2 \cdots 2$，由$k$个数码构成，应用与左边关联，每个数码的类型使得下一个数码匹配。最后一个数码是$2_o$，其余每个数码是$2_A$，其中$A \to A$是其后一个数码的类型。然后$T_k$具有类型$N$和大小$8k - 1$，根据第一章的计算，其中$\overline{m}\,\overline{n}$化为$\overline{n^m}$，其正规形式是$2 \uparrow\uparrow k$的数码，包含$2 \cdot (2 \uparrow\uparrow k) + 3$个节点。由于每一步至多将大小平方，因此$t$步后大小最多达到$(8k)^{2^t}$，所以每种策略都需要
$$ t \ge 2 \uparrow\uparrow (k - 2) - \log_2 \log_2 (8k) $$ {#eq:stlc-tower-lower}
达到标准形式的步骤。该包的函数`Twos`构建$T_k$。

`ExampleWeakNormalize` 运行 @alg:stlc-normalize 的策略，并在 $T_1$、$T_2$ 和 $T_3$ 上执行正常顺序。它打印每项的类型、大小、次数、步骤、正规形的大小以及其作为数的序号：

```text
1 (o → o) → o → o 7 0 0 true 0 true 7 2
2 (o → o) → o → o 15 4 5 true 6 true 11 4
3 (o → o) → o → o 23 5 24 true 42 true 35 16
```

$T_k$的度数为$k + 2$，适用于$k \ge 2$。证明策略在$T_2$和$T_3$上分$5$步与$24$步，而正常顺序则需要$6$步和$42$步。项$T_4$的正常形式是$\overline{65536}$，包含$131075$个节点，该程序因内存不足未能到达。$T_5$的正常形式是$2^{65536}$这个数，它有$19729$个十进制数字。@fig:stlc-tower描绘了其增长情况。

::: figure fig:stlc-tower {fig=f7-stlc-tower width=0.9}
设项$T_k = 2\,2 \cdots 2$含有$k$个数码，其中$k = 1, \dots, 5$。图中以对数刻度显示$2 \uparrow\uparrow k$（即$T_k$归约得到的数码）的十进制位数：$1, 1, 2, 5, 19729$。从第$8$个项到下一个，项的大小增加$k$个节点。标签给出证明所用策略和正常顺序的步数（仅限程序已计算出的部分）。
:::

所以归约成立，但它并不能反映计算的成本。项$T_6$有$47$个节点，其归约形式，即$2 \uparrow\uparrow 6 = 2^{2^{65536}}$的数，所含节点数量远超可观测宇宙中的原子总数，约为$10^{80}$。界限@eq:stlc-tower-lower仅依赖归约形式的大小，因此对所有策略都成立，也适用于@sec:stlc-tait的强归约性。

::: check chk:stlc-weak
1. 计算类型 $o \to o \to o$、$(o \to o) \to o$ 和 $N_{o \to o}$ 的次数。
2. 在项$(\lambda x{:}o \to o.x\,y)(\lambda z{:}o.z)$中，当$y : o$处于上下文中时，该步会产生哪一个红化？依据@lem:stlc-created的哪一种情况？它的度数是多少？
3. 为何@thm:stlc-weak-normalization的证明不选取度数最大的最左红项？
:::
