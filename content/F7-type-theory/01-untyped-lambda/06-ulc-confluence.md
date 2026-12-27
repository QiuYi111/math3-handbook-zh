---
title: 合流性
---

一个项可以有很多可约式，因此可以有很多归约。本节证明：选择不会改变最终结果：一个项的两种归约总能延续到某个公共项。这就是丘奇–罗瑟定理[@churchrosser1936]。我们给出泰特与马丁-洛夫的证明，采用高桥的版本[@takahashi1995]，它使用并行归约和项的完全展开。

## 菱形性质

设$\to$是集合上的一个二元关系，设$\twoheadrightarrow$是$\to$的零步或多步，如@def:ulc-beta-eta中所定义。

::: definition def:ulc-confluent (菱形性质与合流性)
1. 如果对所有的$M$、$N_1$和$N_2$，由$M \to N_1$和$M \to N_2$可得到某个$P$使$N_1 \to P$和$N_2 \to P$，则关系$\to$具有**菱形性质**。
2. 如果$\twoheadrightarrow$具有菱形性质，则关系$\to$是**合流的**：若$M \twoheadrightarrow N_1$和$M \twoheadrightarrow N_2$，则存在$P$使$N_1 \twoheadrightarrow P$和$N_2 \twoheadrightarrow P$。
:::

::: lean def:ulc-confluent
:::

最简单的计划是证明$\to_\beta$具有菱形性质。但这因一个小原因而失败：$(\lambda x.x)y \to_\beta y$，而$y$没有一步可走，所以从$(\lambda x.x)y$出发的两个相同步骤无法合拢。下一个计划是允许零步，并证明“$M \to_\beta N$或$M = N$”这个关系具有菱形性质。这个计划也失败，但原因更深刻。

::: proposition prop:ulc-diamond-fails (至多一个β步不具有菱形性质)
项$M = (\lambda x.x x)((\lambda y.y)z)$有步骤$M \to_\beta (\lambda y.y)z((\lambda y.y)z)$和$M \to_\beta (\lambda x.x x)z$，并且不存在一个项能在至多一步内从这两个项都到达。
:::

::: proof
根部的步骤得到$(x x)[x := (\lambda y.y)z]$，参数内部的步骤得到$(\lambda x.x x)z$。项$(\lambda x.x x)z$有一个可约式，它唯一的一步归约结果是$z z$。项$(\lambda y.y)z((\lambda y.y)z)$有两个可约式，它的一步归约结果是$z((\lambda y.y)z)$和$(\lambda y.y)z z$。所以第一个项在至多一步内到达自身、$z((\lambda y.y)z)$和$(\lambda y.y)z z$，第二个项到达自身和$z z$。这两个集合没有公共的项。
:::

::: lean prop:ulc-diamond-fails
:::

@fig:ulc-diamond显示了问题所在。根部的步骤复制出了两个可约式$(\lambda y.y)z$，所以左边需要两步才能追上右边的一步。一步还可以删掉一个可约式，如$(\lambda x.y)\,\Omega \to_\beta y$中那样，此时另一边只需零步。

::: figure fig:ulc-diamond {fig=f7-ulc-diamond width=1.0}
左：菱形性质。从$M$出发的两个已知步骤是实线，汇合于$P$的两个步骤是虚线。右：$(\lambda x.x x)((\lambda y.y)z)$的项@fig:ulc-opening。它的两个一步归约结果汇合于$z z$，但左边的那个需要两步，因为根部的步骤复制了可约式$(\lambda y.y)z$。
:::

一个关系的菱形性质可以通过铺砌菱形传递给它的多步序列。

::: lemma lem:ulc-tiling (铺砌)
如果$\to$具有菱形性质，那么$\twoheadrightarrow$具有菱形性质，所以$\to$是合流的。
:::

::: proof
记$M \to^n N$表示$N$由$M$恰好经$n$步到达。先对$n$归纳证明：若$M \to N_1$且$M \to^n N_2$，则存在$P$使$N_1 \to^n P$且$N_2 \to P$。对$n = 0$，取$P = N_1$。对$n + 1$，令$M \to^n N' \to N_2$。由归纳假设得$P'$，使$N_1 \to^n P'$且$N' \to P'$。把菱形性质用于$N' \to P'$和$N' \to N_2$，得$P$，使$P' \to P$且$N_2 \to P$。所以$N_1 \to^{n+1} P$且$N_2 \to P$。

现在设$M \to^m N_1$和$M \twoheadrightarrow N_2$，对$m$归纳。对$m = 0$，取$P = N_2$。对$m + 1$，令$M \to^m N' \to N_1$。由归纳假设得$P'$，使$N' \twoheadrightarrow P'$且$N_2 \twoheadrightarrow P'$。将第一部分用于$N' \to N_1$和$N' \twoheadrightarrow P'$，得$P$，使$P' \to P$且$N_1 \twoheadrightarrow P$。所以$N_2 \twoheadrightarrow P' \to P$。
:::

::: lean lem:ulc-tiling
:::

铺砌引理也适用于用第二个关系代替$\to$的情形。如果对某个关系$\Rightarrow$有$\to \subseteq \Rightarrow \subseteq \twoheadrightarrow$，那么$\Rightarrow$的零步或多步与$\to$的零步或多步相同。所以如果$\Rightarrow$具有菱形性质，$\to$就是合流的。计划是为β找到这样一个关系$\Rightarrow$。

## 并行归约

并行步骤同时收缩一个项的任意一组可约式（包括空集）。

::: definition def:ulc-parallel (并行归约)
项上的关系$M \Rightarrow N$是满足这四条规则的最小关系。

1. 对每个变量$x$，有$x \Rightarrow x$。
2. 若$M \Rightarrow M'$，则$\lambda x.M \Rightarrow \lambda x.M'$。
3. 若$M \Rightarrow M'$且$N \Rightarrow N'$，则$M N \Rightarrow M' N'$。
4. 若$M \Rightarrow M'$且$N \Rightarrow N'$，则$(\lambda x.M) N \Rightarrow M'[x := N']$。
:::

::: lean def:ulc-parallel
:::

规则3对$(\lambda x.M) N$保留可约式，规则4则收缩它。满足$M \Rightarrow N$的项$N$是$M$的并行归约结果。所以项$(\lambda x.x x)((\lambda y.y)z)$有四个并行归约结果：自身、$(\lambda y.y)z((\lambda y.y)z)$、$(\lambda x.x x)z$和$z z$。最后一个在一个并行步骤中收缩了两个可约式，从而补上了@prop:ulc-diamond-fails的缺口。

::: lemma lem:ulc-parallel (并行归约)
1. 对每个项$M$，有$M \Rightarrow M$。
2. 若$M \to_\beta N$，则$M \Rightarrow N$。若$M \Rightarrow N$，则$M \twoheadrightarrow_\beta N$。
3. 若$M \Rightarrow M'$且$N \Rightarrow N'$，则$M[x := N] \Rightarrow M'[x := N']$。
:::

::: proof
1. 对$M$的大小归纳，用规则1、2和3。
2. 第一个结论：对步骤$M \to_\beta N$归纳。根部的步骤是规则4，其中$M \Rightarrow M$和$N \Rightarrow N$来自第一部分。项内部的步骤是规则2或3，不改变的部分用第一部分。第二个结论：对$\Rightarrow$的规则归纳。在规则4中，归纳假设给出$M \twoheadrightarrow_\beta M'$和$N \twoheadrightarrow_\beta N'$，所以$(\lambda x.M) N \twoheadrightarrow_\beta (\lambda x.M') N' \to_\beta M'[x := N']$。其余规则类似。
3. 对$M \Rightarrow M'$的规则归纳，规则4的情形用代入引理（@thm:ulc-substitution-lemma）。细节见@exr:ulc-triangle-proof。
:::

::: lean lem:ulc-parallel
:::

所以$\to_\beta \subseteq \Rightarrow \subseteq \twoheadrightarrow_\beta$，正如计划所需。

## 完全展开

一个项的某个并行归约结果很特殊：它收缩了该项的所有可约式。

::: definition def:ulc-development (完全展开)
项$M$的**完全展开**$M^*$按$M$递归定义如下：
$$ \begin{gathered} x^* = x, \qquad (\lambda x.M)^* = \lambda x.M^*, \\ ((\lambda x.M) N)^* = M^*[x := N^*], \\ (M N)^* = M^* N^* \text{ if } M \text{ is not a } \lambda\text{-abstraction}. \end{gathered} $$
:::

::: lean def:ulc-development
:::

由规则4和对$M$的归纳得$M \Rightarrow M^*$。程序包中的函数`Develop`按带索引的项的四条子句进行，第三条子句用@alg:ulc-subst的函数`Beta`。

```go file=examples/F7/ulc/develop.go region=develop
// Develop gives the complete development M* of m: it contracts every redex
// of m at once, from the inside out. x* = x, (λx.M)* = λx.M*,
// ((λx.M)N)* = M*[x := N*], and (MN)* = M* N* when M is not a λ.
func Develop(m *Term) *Term {
    switch m.Kind {
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Develop(m.Body)}
    case App:
        if m.Fun.Kind == Lam {
            return Beta(Develop(m.Fun.Body), Develop(m.Arg))
        }
        return A(Develop(m.Fun), Develop(m.Arg))
    }
    return m
}

```

@fig:ulc-development显示了@sec:ulc-beta-eta中项$(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$的完全展开，从内到外分三步。`ExampleDevelop`打印$M^*$和$M$的并行归约结果，每个都标明它能否一步并行归约到$M^*$：

```text
(λx.x((λy.y)x))((λz.z)w) * = ww redexes 3
  => (λx.x((λy.y)x))((λz.z)w) true
  => (λx.x((λy.y)x))w true
  => (λx.xx)((λz.z)w) true
  => (λx.xx)w true
  => (λz.z)w((λy.y)((λz.z)w)) true
  => w((λy.y)w) true
  => (λz.z)w((λz.z)w) true
  => ww true
```

这个项有三个可约式，所以至多有$2^3 = 8$组可约式可供收缩；这里八组给出八个不同的项。

::: figure fig:ulc-development {fig=f7-ulc-development width=1.0}
$M = (\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$的完全展开：从内到外，每次收缩一个可约式。每个箭头上方的标签是该步收缩的可约式：先是函数内部的$(\lambda y.y)x$，然后是参数$(\lambda z.z)w$，最后是根部的可约式。结果是$M^* = w w$。
:::

::: theorem thm:ulc-triangle (三角形性质)
若$M \Rightarrow N$，则$N \Rightarrow M^*$。
:::

::: proof
对$M$的大小归纳。

1. 若$M$是变量，则$N = M = M^*$。
2. 若$M = \lambda x.P$，则$N = \lambda x.P'$满足$P \Rightarrow P'$，因为规则2是λ-抽象的唯一规则。归纳假设给出$P' \Rightarrow P^*$，规则2给出$N \Rightarrow \lambda x.P^* = M^*$。
3. 若$M = P Q$且$P$不是λ-抽象，则由规则3得$N = P' Q'$满足$P \Rightarrow P'$和$Q \Rightarrow Q'$。归纳假设与规则3给出$N \Rightarrow P^* Q^* = M^*$。
4. 若$M = (\lambda x.P) Q$，则$M^* = P^*[x := Q^*]$，分两种情况。若最后一步用规则3，则由规则3得$N = (\lambda x.P') Q'$满足$P \Rightarrow P'$和$Q \Rightarrow Q'$，再由规则4和归纳假设$P' \Rightarrow P^*$、$Q' \Rightarrow Q^*$得$N \Rightarrow P^*[x := Q^*]$。若最后一步用规则4，则$N = P'[x := Q']$满足$P \Rightarrow P'$和$Q \Rightarrow Q'$，再由@lem:ulc-parallel的第3部分和相同的归纳假设得$N \Rightarrow P^*[x := Q^*]$。
:::

::: lean thm:ulc-triangle
:::

@fig:ulc-triangle画出三角形，并针对一个项展示四个并行约简项。

::: figure fig:ulc-triangle {fig=f7-ulc-triangle width=1.0}
左：三角形性质。由$M \Rightarrow N$可得$N \Rightarrow M^*$，所以$M$的每个并行约简项再经过一步并行约简就能到达$M^*$。右：$(\lambda x.x x)((\lambda y.y)z)$的四个并行约简项，都能经过一步并行约简到达$M^* = z z$。
:::

包中的函数`TriangleCounterexample`检查所有大小不超过$8$、自由变量属于$\{ z \}$的项（含闭项）是否满足三角形性质。函数`ExampleTriangleCounterexample`对每个大小$n$，打印以下三项：大小为$n$的这类项的个数、目前已检查的$M \Rightarrow N$的对数，以及是否没有配对失败：

```text
1 1 1 true
2 2 3 true
3 4 7 true
4 12 21 true
5 38 72 true
6 127 254 true
7 464 973 true
8 1763 3949 true
```

## 丘奇-罗瑟定理

::: theorem thm:ulc-church-rosser (Church 与 Rosser)
关系$\to_\beta$是合流的：若$M \twoheadrightarrow_\beta N_1$且$M \twoheadrightarrow_\beta N_2$，则存在项$P$，使得$N_1 \twoheadrightarrow_\beta P$且$N_2 \twoheadrightarrow_\beta P$。
:::

::: proof
若$M \Rightarrow N_1$且$M \Rightarrow N_2$，由@thm:ulc-triangle得$N_1 \Rightarrow M^*$和$N_2 \Rightarrow M^*$，所以$\Rightarrow$具有菱形性质。由@lem:ulc-parallel，$\to_\beta \subseteq \Rightarrow \subseteq \twoheadrightarrow_\beta$，因此零步或多步$\Rightarrow$与零步或多步$\to_\beta$相同。由@lem:ulc-tiling知，$\twoheadrightarrow_\beta$具有菱形性质。
:::

::: lean thm:ulc-church-rosser
:::

该定理有若干推论，全书其余部分都频繁使用。

::: proposition prop:ulc-unique-normal-form (合流的推论)
1. $M =_\beta N$当且仅当$M$和$N$有公共约简：对某个$P$，$M \twoheadrightarrow_\beta P$且$N \twoheadrightarrow_\beta P$。
2. 一个项至多有一个范式。
3. 两个不同的范式不β相等。特别地，$\lambda x.\lambda y.x \neq_\beta \lambda x.\lambda y.y$，所以并非所有项都β相等。
:::

::: proof
1. 公共约简给出$M =_\beta P =_\beta N$。反之，@exr:ulc-church-rosser-proof表明"有公共约简"是等价关系，传递性由@thm:ulc-church-rosser给出。它包含$\to_\beta$，所以也包含$=_\beta$。
2. 若$N_1$和$N_2$是$M$的范式，则由@thm:ulc-church-rosser它们有公共约简$P$。范式没有可归约步，所以$N_1 = P = N_2$。
3. 若$N_1 =_\beta N_2$，由第1部分可得公共约简；与第2部分同理，$N_1 = N_2$。项$\lambda x.\lambda y.x$和$\lambda x.\lambda y.y$都是范式，且它们不α等价。
:::

::: lean prop:ulc-unique-normal-form
:::

第3部分是演算的一致性：方程组$M =_\beta N$不能证明所有方程都成立。丘奇和罗瑟正是为了这个原因才证明了他们的定理[@churchrosser1936]。

## η 的合流性

对 η 和 βη 也有同样的问题。对 η，证明很短，因为 η 步从不复制或删除可归约项。

::: proposition prop:ulc-eta-confluent (η 是合流的)
若$M \to_\eta N_1$且$M \to_\eta N_2$，则$N_1 = N_2$，或存在$P$使得$N_1 \to_\eta P$且$N_2 \to_\eta P$。因此$\to_\eta$是合流的。
:::

::: proof
第一个命题是@exr:ulc-eta。它说明关系"$M \to_\eta N$或$M = N$"具有菱形性质。该关系的零步或多步与$\to_\eta$的零步或多步相同，所以由@lem:ulc-tiling得第二个命题。
:::

::: lean prop:ulc-eta-confluent
:::

关系$\to_{\beta\eta}$也是合流的。证明表明$\twoheadrightarrow_\beta$和$\twoheadrightarrow_\eta$可交换，再把这两个合流关系合并起来；参见 Barendregt [@barendregt1984，第3章]。因此一个项至多有一个βη范式，并且$M =_{\beta\eta} N$当且仅当对某个$P$，$M \twoheadrightarrow_{\beta\eta} P$且$N \twoheadrightarrow_{\beta\eta} P$。

::: check chk:ulc-confluence
1. 列出$(\lambda x.y)((\lambda z.z)w)$的并行约简项，并求它的完全展开。
2. $\to_\eta$本身具有钻石性质吗？看$\lambda x.f x$。
3. 为什么@prop:ulc-unique-normal-form的第2部分没有说一个项恰好有一个范式？
:::
