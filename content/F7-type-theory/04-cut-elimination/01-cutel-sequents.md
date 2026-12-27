---
title: 序贯
---

在自然演绎中，消去规则把公式从上方拆开：规则${\wedge}\mathrm{E}$从一个可能很大的$A \wedge B$的推导得出$A$。根岑希望有一种演算，其中每条规则都构造一个公式。他保留了引入规则，并把消去规则变成在假设中引入连接词的规则。因此，推导的一行必须列出它的假设，这样的一行就是序贯。

## 序贯与LJ的规则

公式来自第三章：原子$p$、$q$、$r$、……，公式$\bot$，以及$A \wedge B$、$A \vee B$和$A \to B$，其中$\neg A$代表$A \to \bot$。

::: definition def:cutel-sequent (序贯)
一个**序贯**是一对$\Gamma \Rightarrow C$：公式的有限多重集$\Gamma$，称为它的*左侧*，以及一个公式$C$，称为它的*右侧*。我们把它读作"$\Gamma$中的公式给出$C$"。我们记$\Gamma, A$为多一个$A$的副本的$\Gamma$，记$\Gamma, \Delta$为两个多重集的并（副本相加），记$\Rightarrow C$为左侧为空的一个序贯。
:::

::: lean def:cutel-sequent
:::

多重集是元素可以出现多次的集合：$p, q, p$的顺序无关紧要，但$p$的两个副本算数。因此$p, q, p \Rightarrow r$和$q, p, p \Rightarrow r$是同一个序贯，而$p, q \Rightarrow r$是另一个序贯。

::: definition def:cutel-lj (演算LJ)
**序贯演算**LJ的规则如下，其中$p$是原子，$\Gamma$是任意多重集，$A$、$B$、$C$是任意公式：
$$ \dfrac{}{\Gamma, p \Rightarrow p}\ \mathrm{Ax} \qquad \dfrac{}{\Gamma, \bot \Rightarrow C}\ \mathrm{L}{\bot} $$
$$ \dfrac{\Gamma \Rightarrow A \quad \Gamma \Rightarrow B}{\Gamma \Rightarrow A \wedge B}\ \mathrm{R}{\wedge} \qquad \dfrac{\Gamma, A, B \Rightarrow C}{\Gamma, A \wedge B \Rightarrow C}\ \mathrm{L}{\wedge} $$
$$ \dfrac{\Gamma \Rightarrow A}{\Gamma \Rightarrow A \vee B}\ \mathrm{R}{\vee}_1 \qquad \dfrac{\Gamma \Rightarrow B}{\Gamma \Rightarrow A \vee B}\ \mathrm{R}{\vee}_2 \qquad \dfrac{\Gamma, A \Rightarrow C \quad \Gamma, B \Rightarrow C}{\Gamma, A \vee B \Rightarrow C}\ \mathrm{L}{\vee} $$
$$ \dfrac{\Gamma, A \Rightarrow B}{\Gamma \Rightarrow A \to B}\ \mathrm{R}{\to} \qquad \dfrac{\Gamma, A \to B \Rightarrow A \quad \Gamma, B \Rightarrow C}{\Gamma, A \to B \Rightarrow C}\ \mathrm{L}{\to} $$
线上的语句是*前提*，线下的语句是*结论*。在左规则中，结论中的公式$A \wedge B$、$A \vee B$或$A \to B$是*主公式*，该规则作用于它；在右规则中，结论的右边是主公式。多重集$\Gamma$是*上下文*。*推导*是一棵有限的语句树，其中每个语句及其直接上方的语句都是某个规则的实例。它是以根节点语句为结论的推导，该语句称为*终语句*。如果一个语句有推导，就称它在LJ中是*可推导的*。
:::

::: lean def:cutel-lj
:::

右规则就是自然演绎中的引入规则，假设写在左边。左规则承担消去规则的作用。规则$\mathrm{L}{\wedge}$表示：凡是从$A$和$B$能推出的，从$A \wedge B$也能推出；规则$\mathrm{L}{\to}$表示：如果$\Gamma$能推出$A$，那么$A \to B$可以替换为$B$。规则$\mathrm{L}{\to}$的左前提保留$A \to B$，其他前提都不保留其主公式；@sec:cutel-g4ip说明了这对搜索为什么重要。

根岑自己的LJ系统也有规则，用来把公式加到左侧、去掉它的第二个副本，或改变公式的顺序@gentzen1935。这里没有顺序，因为$\Gamma$是多重集；@sec:cutel-structural表明另外两种操作无需规则即可完成。这种形式的演算可追溯到克莱尼的演算G3@kleene1952，在@troelstra2000中称它为G3ip。我们仍称它为LJ。

下面是对$p \wedge q \Rightarrow q \wedge p$的推导：
$$ \dfrac{\dfrac{\dfrac{}{p, q \Rightarrow q}\ \mathrm{Ax} \qquad \dfrac{}{p, q \Rightarrow p}\ \mathrm{Ax}}{p, q \Rightarrow q \wedge p}\ \mathrm{R}{\wedge}}{p \wedge q \Rightarrow q \wedge p}\ \mathrm{L}{\wedge} $$
从下往上读，这是一个搜索过程。语句$p \wedge q \Rightarrow q \wedge p$只能用$\mathrm{L}{\wedge}$作用于$p \wedge q$，或用$\mathrm{R}{\wedge}$来结束，每条规则都指明了要寻找哪些前提。LJ中任意规则前提里的公式都是其结论中某个公式的子公式，因此搜索不必猜公式。@sec:cutel-consequences给出了这一点的推论。

::: definition def:cutel-height (高度与规模)
一个推导的*高度*是其最长分支上的规则数，其*规模*是其中规则的总数。单独一个公理$\mathrm{Ax}$或$\mathrm{L}{\bot}$的高度为$1$，规模为$1$。
:::

::: lean def:cutel-height
:::

上面的推导高度为$3$，规模为$4$。本章的证明都按高度进行归纳。由于规则前提的推导高度小于结论，这实际上是F2（@lem:pnd-induction-derivations）中对推导的归纳的另一种形式。

公理需要一个原子，但$\Gamma, A \Rightarrow A$在$A$为复合公式时仍可推导：该推导在两边把$A$分解开。

::: lemma lem:cutel-identity (恒等式)
对每一个多重集$\Gamma$和公式$A$，语句$\Gamma, A \Rightarrow A$在LJ中可推导。
:::

::: proof
对 $A$ 进行归纳。如果 $A$ 是原子，使用 $\mathrm{Ax}$；如果 $A = \bot$，使用 $\mathrm{L}{\bot}$。如果 $A = B \wedge C$，则由归纳假设得到 $\Gamma, C, B \Rightarrow B$ 和 $\Gamma, B, C \Rightarrow C$；$\mathrm{R}{\wedge}$ 得到 $\Gamma, B, C \Rightarrow B \wedge C$，$\mathrm{L}{\wedge}$ 得到 $\Gamma, B \wedge C \Rightarrow B \wedge C$。如果 $A = B \vee C$，则由归纳假设得到 $\Gamma, B \Rightarrow B$ 和 $\Gamma, C \Rightarrow C$，再由 $\mathrm{R}{\vee}_1$、$\mathrm{R}{\vee}_2$ 以及随后的 $\mathrm{L}{\vee}$ 得到 $\Gamma, B \vee C \Rightarrow B \vee C$。如果 $A = B \to C$，则由归纳假设得到 $\Gamma, B \to C, B \Rightarrow B$ 和 $\Gamma, B, C \Rightarrow C$，它们是 $\mathrm{L}{\to}$ 的前提，其结论为 $\Gamma, B \to C, B \Rightarrow C$，且 $\mathrm{R}{\to}$ 得到 $\Gamma, B \to C \Rightarrow B \to C$。
:::

::: lean lem:cutel-identity
:::

该包的函数`Id`构建了这一推导。

## 一个用于推导的检查器

包`examples/F7/seq`使用`examples/F7/cuho`中的公式。一个`Sequent`有一个切片`Gamma`和一个公式`C`，其中切片按多重集处理。一个`Deriv`包含它的终语句、最后一条规则的名称、主公式（对@sec:cutel-structural的割来说就是割公式），以及其前提的推导。

::: algorithm alg:cutel-lj (检查LJ中的一个推导) {lean="none: Lean checks derivations by their types, so a checker for raw derivation trees is not written"}
输入：一个推导$d$。输出：若$d$的每一步都是LJ某条规则的实例，则无输出；否则输出第一个不符合的步骤及其原因。规则的前提先于规则本身被检查，因此报告的步骤之上都是正确的步骤。

1. 检查$d$的前提推导；若其中一项失败，返回其失败原因。
2. 验证$d$中的最后一条规则具有正确数量的前提。
3. 对于$\mathrm{Ax}$，检查右边是否是左边的一个原子；对于$\mathrm{L}{\bot}$，检查$\bot$是否在左边。对于右规则，检查右边是否包含其联结词，并且每个前提都是该规则所要求的蕴涵式，且左边部分作为多重集进行比较。对于左规则，检查主公式是否在左边且带有该规则的联结词，移除一个副本后，再以相同方式比较前提。
:::

函数`Check`将`checkStep`应用于其前提之后的每一步。以下是左规则和切规则的情况。其中，`left`检查主公式并将其从左侧移除，`prem`将一个前提与一个蕴涵式进行比较，`bad`给出错误信息：

```go file=examples/F7/seq/seq.go region=cutel-check
case LAnd:
    rest, ok := left(cuho.And)
    if !ok || !prem(0, with(rest, d.Main.A, d.Main.B), c) {
        return bad("the premise is not Γ, A, B ⇒ C")
    }
case LOr:
    rest, ok := left(cuho.Or)
    if !ok || !prem(0, with(rest, d.Main.A), c) || !prem(1, with(rest, d.Main.B), c) {
        return bad("the premises are not Γ, A ⇒ C and Γ, B ⇒ C")
    }
case LImp:
    rest, ok := left(cuho.Imp)
    if !ok || !prem(0, g, d.Main.A) || !prem(1, with(rest, d.Main.B), c) {
        return bad("the premises are not Γ, A → B ⇒ A and Γ, B ⇒ C")
    }
case Cut:
    if d.Main == nil || !prem(0, g, d.Main) || !prem(1, with(g, d.Main), c) {
        return bad("the premises are not Γ ⇒ D and Γ, D ⇒ C")
    }
```

函数`Show`从终语句向上打印推导，每条规则一行，规则的前提缩进排列在它下方。包中的示例`ExampleCheck`构建上面的推导，检查它，然后把右边的公理替换为一个声称$q \Rightarrow p$的步骤：

```text
L∧   p ∧ q ⇒ q ∧ p
  R∧   p, q ⇒ q ∧ p
    Ax   p, q ⇒ q
    Ax   p, q ⇒ p
<nil>
Ax at q ⇒ p: the right side is not an atom of the left side
```

第一次检查没有返回错误，Go 输出为 `<nil>`。第二次检查在顶部失败，因为检查器首先测试前提条件。

::: check chk:cutel-sequents
1. 在LJ中给出$\Rightarrow p \to (q \to p)$的推导。
2. LJ的哪些规则可以作为$p \vee q \Rightarrow q \vee p$的推导的最后一步？其中哪些能导出推导？
3. $p, p \Rightarrow q \wedge p$与$p \Rightarrow q \wedge p$是同一个语句吗？两者中是否有可推导的？
:::
