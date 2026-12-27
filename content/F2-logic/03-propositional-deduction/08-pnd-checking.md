---
title: 证明检查
---

性质@sec:pnd-why的第2条要求算法能够验证一个证明。本节给出了自然演绎的算法，并证明该算法运行时间为线性时间。此外，还提供了同一推导的另一种布局形式，即带编号行的形式，这种形式被许多教科书及部分证明助手所采用。

## 作为数据的推导

一个程序将推导表示为节点构成的树。每个节点包含其规则名称、标签、结论以及前提推导的列表。一个假设是规则为`hyp`、带有自身标签且没有前提的节点。包 examples/F2/nd 以文本格式读取推导，每层节点用一对括号表示：

```text
(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))
```

这是@ex:pnd-h1关于$p$和$q$的推导过程。规则名称为`andI`、`andE1`、`andE2`、`impI`、`impE`、`orI1`、`orI2`、`orE`、`botE`和`raa`。规则`orE`需要两个标签；其余的释放规则需要一个标签；其他规则不需要标签。

## 检查器

一个想法是从叶子节点向上计算开放假设，就像@def:pnd-derivation中的步骤2那样。该包的检查器则相反，从根节点向下进行。它维护一个作用域，即从标签到公式的映射。当它进入一个前提，而某条规则在该前提中用标签$n$释放$\psi$时，它把$n$设为$\psi$；当它离开该前提时，它恢复原来的值。作用域中有某标签的假设，必须带有该标签对应的公式，并且该假设被释放。标签不在作用域中的假设是开放的。

::: algorithm alg:pnd-check (检查一个推导)
输入：一棵节点树$D$。输出：它的开放假设列表，或一个错误。

1. 用空作用域$s$调用遍历$(D, s)$；返回遍历过程中收集到的开放假设列表
2. 遍历$(D, s)$：如果$D$是带有标签$n$的假设$\varphi$：
3. 如果$n \in s$且$s(n) \neq \varphi$：报错；如果$n \notin s$：把$(\varphi, n)$加入列表
4. 否则：如果$D$的结论和它的各个前提的结论不能构成它所用规则的一个实例：报错
5. 对每个前提$D_i$：如果该规则在$\psi$中用标签$n \geq 1$释放假设，就遍历$(D_i, s[n \mapsto \psi])$，否则遍历$(D_i, s)$
:::

该程序遵循这个算法。其中，`Norm`把$\neg \varphi$替换为$\varphi \to \bot$，把$\varphi \leftrightarrow \psi$替换为两个蕴含式的合取，因此规则只看到$\wedge$、$\vee$、$\to$和$\bot$这几种联结词。函数`under`遍历一个前提，作用域中多一个标签。

```go file=examples/F2/nd/check.go region=check
var open []*formula.Formula
scope := map[int]*formula.Formula{}
var walk func(d *Derivation) error
// under walks d with the label l in scope for the formula f, and then restores the scope
under := func(d *Derivation, l int, f *formula.Formula) error {
    if l == 0 {
        return fmt.Errorf("nd: label 0 cannot be discharged")
    }
    old, had := scope[l]
    scope[l] = f
    err := walk(d)
    if had {
        scope[l] = old
    } else {
        delete(scope, l)
    }
    return err
}
walk = func(d *Derivation) error {
    c := Norm(d.Concl)
    s := make([]*formula.Formula, len(d.Sub))
    for i, p := range d.Sub {
        s[i] = Norm(p.Concl)
    }
    bad := func() error { return fmt.Errorf("nd: the rule %s does not give %s", d.Rule, d.Concl) }
    switch d.Rule {
    case "hyp":
        if f, ok := scope[d.Labels[0]]; ok {
            if !formula.Equal(f, c) {
                return fmt.Errorf("nd: the assumption %s has label %d, which discharges %s", d.Concl,
                    d.Labels[0], f)
            }
            return nil
        }
        open = append(open, d.Concl)
        return nil
    case "andI":
        if !formula.Equal(c, formula.Conj(s[0], s[1])) {
            return bad()
        }
    case "andE1", "andE2":
        if s[0].Kind != formula.And || !formula.Equal(c, part(s[0], d.Rule == "andE1")) {
            return bad()
        }
    case "impI":
        if c.Kind != formula.Imp || !formula.Equal(c.B, s[0]) {
            return bad()
        }
        return under(d.Sub[0], d.Labels[0], c.A)
    case "impE":
        if !formula.Equal(s[0], formula.Impl(s[1], c)) {
            return bad()
        }
    case "orI1", "orI2":
        if c.Kind != formula.Or || !formula.Equal(s[0], part(c, d.Rule == "orI1")) {
            return bad()
        }
    case "orE":
        if s[0].Kind != formula.Or || !formula.Equal(s[1], c) || !formula.Equal(s[2], c) {
            return bad()
        }
        if err := walk(d.Sub[0]); err != nil {
            return err
        }
        if err := under(d.Sub[1], d.Labels[0], s[0].A); err != nil {
            return err
        }
        return under(d.Sub[2], d.Labels[1], s[0].B)
    case "botE":
        if !formula.Equal(s[0], bot) {
            return bad()
        }
    case "raa":
        if !formula.Equal(s[0], bot) {
            return bad()
        }
        return under(d.Sub[0], d.Labels[0], formula.Impl(c, bot))
    }
    for _, p := range d.Sub {
        if err := walk(p); err != nil {
            return err
        }
    }
    return nil
}
err := walk(d)
```

::: proposition prop:pnd-check (检查器是正确的，且是线性的。)
@alg:pnd-check恰好当$D$不是推导时报告错误。如果$D$是推导，它返回@def:pnd-open-assumption的开放假设。它访问每个节点一次，所用时间与$D$中所有公式的总长度成线性关系。
:::

::: proof
由$D$归纳可知，路径$(D, s)$在无故障下结束当且仅当$D$是导出，并且每个开对$(\chi, n)$在$D$中与$n \in s$满足$\chi = s(n)$。此时它收集了标签不在$s$中的$D$的开对。对于叶子节点，这是步骤3。对于具有规则的节点，步骤4检查实例。设该规则在前提$D_i$中释放$\psi$，其标签为$n$。根据假设，路径在$D_i$上的运行成功当且仅当$D_i$是导出，其带有标签$n$的开对具有公式$\psi$，其余开对与$s$一致。中间部分是@def:pnd-derivation步骤2的条件。它收集了标签不在$n$、也不在$s$中的$D_i$的开对，这些开对在$D$中保持开放。在根节点处空作用域的情况下，这就是结论。每个节点仅被访问一次，节点上的工作是公式之间的比较，耗时与其长度成线性关系；映射可使每个步骤的作用域在平均情况下以常数时间获取。
:::

@fig:pnd-checker展示了H2的推导中每一行的作用域。检查推导的程序不需要搜索，也不需要真值表。推导本身包含全部信息，检查器只需确认每一步。这正是证明助手可信的原因：检查证明的程序很小，而所有寻找证明的搜索都在它之外进行。

::: figure fig:pnd-checker {fig=f2-pnd-checker width=0.95}
@alg:pnd-check作用于H2的推导。从结论向上，每个${\to}\mathrm{I}$都把自己的标签加入作用域，右侧逐行显示。每个叶子节点（用颜色标出）都在所在行找到自己的标签和相同的公式，因此四个叶子都被释放，该推导没有开放假设。
:::

## 带方框的行

推导也可以写成带编号的行。每行有一个公式和一个理由。假设打开一个方框，用竖线表示；释放该假设的规则关闭方框：它把整个方框作为一个行范围来引用。方框内的行可以使用同一方框或外层方框中位于它上方的行，但不能使用已关闭方框内的行。这是F. B. Fitch的版式，@fig:pnd-fitch用两种方式展示了同一个推导。

::: figure fig:pnd-fitch {fig=f2-pnd-fitch width=0.95}
$(p \vee q) \to (q \vee p)$的推导：左边是树，右边是带方框的七行。第1行的方框延伸到第6行，第7行的${\to}\mathrm{I}$把它关闭。第2行到第3行、第4行到第5行的两个方框，是第6行${\vee}\mathrm{E}$的两种情形。
:::

两种写法包含同样的信息。要把行改成树，从最后一行开始，在每一行上方画出它所引用的那些行的树；被方框释放的假设作为被释放的叶子。被引用两次的行得到两个副本，所以树可能比行表更大。要把树改成行，按每个前提都在其结论之前的方式排列节点，并为每个被释放的假设画一个方框，框住依赖它的那些行。行式写法更便于手写，因为它自上而下写。树式写法一眼就能看出每个公式依赖哪些假设。

::: check chk:pnd-checking
1. 用文本格式写出@fig:pnd-discharge的右树。
2. @alg:pnd-check对`(impI 1 {p → q} (hyp 1 {q}))`报告什么？
3. 在@fig:pnd-fitch中，第5行可以引用第3行吗？为什么不可以？
:::
