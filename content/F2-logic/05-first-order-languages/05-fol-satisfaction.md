---
title: 满足
---

结构赋予语言中的符号以意义，但不赋予变量以意义。公式$x < y$在$(\mathbb{N}, <)$中对$x$和$y$的某些取值是真的，对其他取值是假的。所以我们先给变量指定取值。然后，每个项的值和每个公式的真假都可以按递归确定，就像命题公式的值$\overline{v}(\varphi)$由真值指派$v$确定一样。

## 变量赋值与项的值

::: definition def:fol-assignment (变量赋值)
设$\mathfrak{A}$是一个论域为$A$的结构。$\mathfrak{A}$的一个**变量赋值**是从变量集合到$A$的函数$s$。给定变量$x$和元素$a \in A$，赋值$s(x \mid a)$是指在$x$以外的每个变量上都与$s$相同、而在$x$处取值$a$的赋值。
:::

::: lean def:fol-assignment
:::

所以$s(x \mid a)(x) = a$，而$y \neq x$时$s(x \mid a)(y) = s(y)$。赋值$s(x \mid a)(y \mid b)$先改动$x$，再改动$y$。当$x \neq y$时，两次改动的先后没有影响，且$s(x \mid a)(y \mid b) = s(y \mid b)(x \mid a)$。当$x = y$时，后一次改动生效：$s(x \mid a)(x \mid b) = s(x \mid b)$。

::: proposition prop:fol-term-value (一个项的值)
设$\mathfrak{A}$是一个结构，$s$是$\mathfrak{A}$的一个赋值。恰有一个从项到$A$的函数$t \mapsto t^{\mathfrak{A}}[s]$，满足：

1. $x^{\mathfrak{A}}[s] = s(x)$ 对每个变量 $x$；
2. $c^{\mathfrak{A}}[s] = c^{\mathfrak{A}}$ 对每个常量符号 $c$；
3. 对每个$n$元函数符号$f$和项$t_1, \dots, t_n$，$(f t_1 \cdots t_n)^{\mathfrak{A}}[s] = f^{\mathfrak{A}}(t_1^{\mathfrak{A}}[s], \dots, t_n^{\mathfrak{A}}[s])$。
:::

::: proof
这三个子句按项的递归来定义项的值。由@thm:fol-unique-readability，每个项恰属于三种形式之一，并且它的各部分都已确定，所以递归恰好给出一个函数，正如@thm:plf-recursion-formulas的证明一样。
:::

::: lean prop:fol-term-value
:::

元素$t^{\mathfrak{A}}[s]$是项$t$在结构$\mathfrak{A}$中关于赋值$s$的*值*。对于$\mathfrak{N}$中@ex:fol-term的项$(x + S(0)) \cdot y$，取$s(x) = 2$和$s(y) = 3$，各子句依次给出$0^{\mathfrak{N}}[s] = 0$，再给出$S(0)^{\mathfrak{N}}[s] = 1$，再给出$(x + S(0))^{\mathfrak{N}}[s] = 3$，于是值为$3 \cdot 3 = 9$。计算沿@fig:fol-term-tree的形成树从叶子到根进行。在@fig:fol-structure-tables的结构$\mathfrak{A}$中，闭项$f(f(c))$在任意赋值下都有值$f^{\mathfrak{A}}(f^{\mathfrak{A}}(0)) = f^{\mathfrak{A}}(1) = 2$。

## 塔斯基的定义

::: definition def:fol-satisfaction (满足)
设$\mathfrak{A}$为一个$\mathcal{L}$-结构。**满足关系**$\mathfrak{A} \models \varphi[s]$，读作“$\mathfrak{A}$在$s$下满足$\varphi$”，将$\varphi$式（属于$\mathcal{L}$）与$s$对$\mathfrak{A}$的赋值联系起来，通过$\varphi$的递归定义：

1. $\mathfrak{A} \models \bot[s]$对任意$s$都不成立；
2. $\mathfrak{A} \models (t_1 = t_2)[s]$当 $t_1^{\mathfrak{A}}[s] = t_2^{\mathfrak{A}}[s]$；
3. $\mathfrak{A} \models R(t_1, \dots, t_n)[s]$当 $(t_1^{\mathfrak{A}}[s], \dots, t_n^{\mathfrak{A}}[s]) \in R^{\mathfrak{A}}$；
4. $\mathfrak{A} \models \neg \psi[s]$ 当不为 $\mathfrak{A} \models \psi[s]$ 时；
5. 当$\mathfrak{A} \models \psi[s]$和$\mathfrak{A} \models \chi[s]$同时成立时$\mathfrak{A} \models (\psi \wedge \chi)[s]$；对于$\vee$、$\to$和$\leftrightarrow$，同样按相应的真值表定义；
6. 当对每个$a \in A$都有$\mathfrak{A} \models \psi[s(x \mid a)]$时，$\mathfrak{A} \models \forall x \, \psi[s]$；
7. 当对某个$a \in A$有$\mathfrak{A} \models \psi[s(x \mid a)]$时，$\mathfrak{A} \models \exists x \, \psi[s]$。
:::

::: lean def:fol-satisfaction
:::

第1至5条是@thm:plf-valuation-extension的命题规则，其中用原子公式代替变量。第6条和第7条是新的。它们改变了赋值：要判定$s$下的$\forall x \, \psi$，我们要在许多别的赋值下判定$\psi$，$A$的每个元素对应一个赋值。于是，递归为每个公式$\psi$定义了满足$\psi$的所有赋值的集合，并且一次性对所有赋值定义了它。这个定义是在@thm:plf-recursion-formulas的意义下对公式的递归，取值于赋值集合，而@prop:fol-formula-readability保证了它是良定义的。

这个定义用元语言中的“对每个”和“对某些”来说明量词，F1也用了这种说法。它并没有把量词归约为更简单的东西。它的目的不同：它一次性为所有公式确定了结构中的真，这样我们就能用归纳法证明关于所有公式的定理。

::: example ex:fol-satisfaction (两个有限结构中的句子)
在@fig:fol-structure-tables的结构$\mathfrak{A}$中：

1. $\mathfrak{A} \models \forall x \, R(x, f(x))$，因为数对$(a, f^{\mathfrak{A}}(a))$是$(0, 1)$、$(1, 2)$、$(2, 3)$和$(3, 1)$，且每一对都属于$R^{\mathfrak{A}}$。
2. $\mathfrak{A} \models \exists x \, \forall y \, \neg R(y, x)$，见证$x = 0$：$R^{\mathfrak{A}}$的表中第$0$列没有$1$。
3. $\mathfrak{A} \models \forall x \, \neg (f(x) = c)$，因为$f^{\mathfrak{A}}$的取值是$1$、$2$、$3$和$1$，从不取$0$。所以$\mathfrak{A} \models \forall x \, \exists y \, (f(y) = x)$在$x = 0$处不成立：函数$f^{\mathfrak{A}}$不是满射。
4. $\mathfrak{A} \models \forall x \, \forall y \, (R(x, y) \to R(y, x))$在$x = 0$和$y = 1$处失效。

在@fig:fol-digraph-structure的图$\mathfrak{G}$中，每个顶点都有一条出边，因此$\mathfrak{G} \models \forall x \, \exists y \, E(x, y)$。顶点$d$没有入边，所以$\forall y \, \exists x \, E(x, y)$在$\mathfrak{G}$中不成立。量词的顺序很重要。
:::

@fig:fol-satisfaction-recursion展示了在四个元素上按顺序对$\forall x \, \exists y \, (x < y)$执行递归的过程。每个$\forall$和每个$\exists$都在论域上分支，叶节点是完全赋值下的原子公式。

::: figure fig:fol-satisfaction-recursion {fig=f2-fol-satisfaction-recursion width=0.95}
$\forall x \, \exists y \, (x < y)$在$(\{0, 1, 2, 3\}, <)$中的满足关系。根节点对$x$的值$a$分支，每个节点$\exists y$对$y$的值$b$分支。叶节点是$s(x \mid a)(y \mid b)$下的原子公式$x < y$，为真或为假。节点$\exists y$只要有一个叶节点为真就为真。对于$a = 3$，没有叶节点为真，所以根节点为假。
:::

## 只有自由变量才重要

$\exists y \, (x < y)$在$s$下的真值只取决于$s(x)$，不取决于其他任何东西：第7条只替换$s(y)$的值，其他变量不出现。这一点一般成立。

::: theorem thm:fol-coincidence (重合引理)
设$\mathfrak{A}$为一个结构，$\varphi$为一个公式，$s_1$和$s_2$为赋值，且在$\operatorname{FV}(\varphi)$上一致。则$\mathfrak{A} \models \varphi[s_1]$当且仅当$\mathfrak{A} \models \varphi[s_2]$。
:::

::: proof
我们首先需要关于项的同样事实：如果$s_1$和$s_2$在$\operatorname{var}(t)$上一致，则$t^{\mathfrak{A}}[s_1] = t^{\mathfrak{A}}[s_2]$。这由对项的归纳得到（@exr:fol-coincidence-terms）。现在我们对$\varphi$进行归纳，同时对所有数对$s_1$、$s_2$证明这一断言。

对于原子公式$R(t_1, \dots, t_n)$，由@lem:fol-free-variables，集合$\operatorname{FV}(\varphi)$对每个$i$都包含$\operatorname{var}(t_i)$。因此对每个$i$都有$t_i^{\mathfrak{A}}[s_1] = t_i^{\mathfrak{A}}[s_2]$，第3条的两边相同。公式$t_1 = t_2$和$\bot$类似。联结词的情形由归纳假设得到，因为$\operatorname{FV}(\psi)$和$\operatorname{FV}(\chi)$都是$\operatorname{FV}((\psi \circ \chi))$的子集。

设$\varphi = \forall x \, \psi$，于是$\operatorname{FV}(\varphi) = \operatorname{FV}(\psi) \setminus \{x\}$。对每个$a \in A$，赋值$s_1(x \mid a)$和$s_2(x \mid a)$在$\operatorname{FV}(\psi)$上一致：在$x$处两者都取值$a$，而在$\operatorname{FV}(\psi)$的其他变量上，它们分别与$s_1$和$s_2$一致，而这两个赋值在那里一致。由归纳假设，对每个$a$，$\mathfrak{A} \models \psi[s_1(x \mid a)]$当且仅当$\mathfrak{A} \models \psi[s_2(x \mid a)]$。所以第6条的两个条件相同。$\exists x \, \psi$的情形同理，用第7条。
:::

::: lean thm:fol-coincidence
:::

对于句子$\sigma$，集合$\operatorname{FV}(\sigma)$是空集，所以所有赋值都在它上面一致。于是要么每个赋值都满足$\sigma$，要么没有赋值满足它。当每个赋值都满足$\sigma$时，我们写作$\mathfrak{A} \models \sigma$，并说$\sigma$在$\mathfrak{A}$中为*真*；否则说$\sigma$在$\mathfrak{A}$中为假。因此，句子在结构中为真或为假，就像F1中的陈述为真或为假一样。

对于公式$\varphi(x_1, \dots, x_n)$和元素$a_1, \dots, a_n \in A$，如果存在赋值$s$，使得对每个$i$都有$s(x_i) = a_i$，且$\mathfrak{A} \models \varphi[s]$，我们就写作$\mathfrak{A} \models \varphi[a_1, \dots, a_n]$。由@thm:fol-coincidence，$s$在其他变量上的选取无关紧要。例如，$\mathfrak{N} \models \exists z \, (x + S(z) = y)[2, 5]$，见证是$z = 2$；一般地，$\mathfrak{N} \models \exists z \, (x + S(z) = y)[a, b]$恰好当$a < b$。这个公式仅用$+$和$S$定义序。第9章研究公式以这种方式定义的集合。

## 用程序计算满足性

对于有限结构，定义是一个算法。每个子句都对更小的公式提出有限多个问题，第6和第7个子句会逐一尝试每个元素。

::: algorithm alg:fol-eval (有限结构中的满足性)
输入：有限结构$\mathfrak{A}$，论域为$\{0, 1, \dots, n - 1\}$，公式$\varphi$，以及公式$\varphi$的变量上的赋值$s$。输出：$\mathfrak{A} \models \varphi[s]$是否成立。

1. 如果$\varphi$是原子公式，用@prop:fol-term-value计算其各项的值，并检验第2条或第3条；若$\bot$，返回假
2. 如果$\varphi$是$\neg \psi$或$(\psi \circ \chi)$，则在$s$下求出$\psi$和$\chi$，并应用联结词的真值表。
3. 如果$\varphi$是$\exists x \, \psi$：对$a = 0, 1, \dots, n - 1$，在$s(x \mid a)$下求$\psi$的值，并在第一个使结果为真的$a$处返回真；若没有，则返回假
4. 如果$\varphi$是$\forall x \, \psi$：对$a = 0, 1, \dots, n - 1$，在$s(x \mid a)$下求$\psi$的值，并在第一个使结果为假的$a$处返回假；若没有，则返回真
:::

$\varphi$的一个子公式若位于$k$个量词之下，至多被求值$n^k$次，$k$个量词的变量每取一组值求值一次。因此该算法至多求值$|\varphi| \cdot n^{\operatorname{qd}(\varphi)}$个子公式，其中$|\varphi|$是$\varphi$的长度。计算代价随量词深度迅速增长：一个有四个嵌套量词的句子，在含$100$个元素的结构上最多需要$10^8$步。examples/F2/fol中的函数`Sat`实现了该算法。它处理量词的部分就地修改映射`s`，并在最后恢复原来的值：

```go file=examples/F2/fol/eval.go region=eval
want := f.Kind == Ex // ∃ looks for an element that satisfies the body, ∀ for one that does not
old, had := s[f.Var]
found := false
for a := 0; a < m.N && !found; a++ {
    s[f.Var] = a // the assignment s(x | a)
    found = m.Sat(f.A, s) == want
}
if had {
    s[f.Var] = old
} else {
    delete(s, f.Var)
}
return found == want
```

这些测试检验了句子@ex:fol-satisfaction。在$\mathbb{Z}_5$中，它们证实了$\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$和$\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))$为真，而$\forall x \, \exists y \, (y \cdot y = x)$为假，因为$2$不是模$5$的平方数。

对于无限结构，第6条和第7条要遍历无穷多个元素，定义不给出算法。这不是定义的缺陷。第11章表明，在$\mathfrak{N}$中为真的句子集合甚至不能由算术公式定义。

::: check chk:fol-satisfaction
1. 在$\mathfrak{A}$中决定$\exists x \, R(x, x)$和$\forall x \, (\neg (x = c) \to \exists y \, R(y, x))$。
2. 在$\mathfrak{G}$中决定$\forall x \, \forall y \, (E(x, y) \to \neg E(y, x))$和$\exists x \, \forall y \, \neg E(y, x)$。
3. 设$s(x) = 1$和$s(y) = 0$在$(\{0, 1, 2, 3\}, <)$中成立。判定$\exists y \, (x < y)[s]$和$(x < y)[s]$，并说明两个答案在使用$s(y)$上为何不同。
:::
