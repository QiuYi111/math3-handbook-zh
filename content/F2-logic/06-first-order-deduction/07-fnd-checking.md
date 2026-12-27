---
title: 检查一阶推导
---

@sec:pnd-checking中的检查器可以推广到一阶推导。联结词的规则不需要改动。新规则需要对公式做两项检验：一项检验实例$\varphi[t/x]$，一项检验用等式进行的重写；而特征变量条件需要对每个前提的开放假设进行检验。

## 文本格式

包 examples/F2/nd 按第3章的格式读取一阶推导，所用公式来自第5章的包 examples/F2/fol。新规则名称是`allI`、`allE`、`exI`、`exE`、`eqI`和`eqE`。规则`exE`接受一个标签，用于其第二个前提中的假设$\varphi$，其他新规则不接受标签。@fig:fnd-opening的推导是

```text
(impI 1 {∀x (P(x) ∧ Q(x)) → ∀x P(x)} (allI {∀x P(x)} (andE1 {P(x)}
    (allE {P(x) ∧ Q(x)} (hyp 1 {∀x (P(x) ∧ Q(x))})))))
```

一步${\forall}\mathrm{E}$不会指出它的项$t$：检查器会检查这一点。给定$\varphi$、$x$和$\psi$，函数`Instance`同时遍历$\varphi$和$\psi$。在$\varphi$中$x$自由出现的位置，$\psi$在同一位置的部分必须是$t$，并且所有这些部分必须相等。在其他位置，两个公式必须一致。最后，`Instance`检验$t$是否可以代入$x$到$\varphi$中（@def:fol-substitutable）。如果$x$在$\varphi$中不自由出现，那么$\psi$必须是$\varphi$，任何项都可以。一步${=}\mathrm{E}$也不会指出它的公式$\varphi$。函数`Rewrites`检验：当某些$t$的出现被替换为$u$时，结论是否由第二个前提得到。它还检验：被替换的出现不在任何关于$t$或$u$中变量的量词的作用域内。这样的一组出现给出$\varphi$：在被替换的位置放一个新变量。

## 特征变量检验

步骤${\forall}\mathrm{I}$或${\exists}\mathrm{E}$的条件涉及前提中的开放假设。对于步骤$S$的一个前提，一个假设叶在该前提中是开放的，当且仅当$S$位于从该叶到根的路径上，且在该叶下方。如果该步骤消去这个叶，那么$S$也必须在该步骤上方。检查器从根开始走查，如同@alg:pnd-check，并维护一个当前生效条件的栈。作用域中的每个标签记录消去它的步骤处栈的高度。在叶处，高于该高度的条件，恰好是位于该叶与消去它的步骤之间的那些步骤的条件。

::: algorithm alg:fnd-eigenvariable (检查一个一阶推导)
输入：一棵节点构成的树$D$。输出：它的开放假设列表，或一个错误。

1. 用空作用域和空栈$C$执行 walk$(D)$；返回遍历中收集到的开放假设列表
2. 在带标签$n$的假设$\gamma$处：如果$n$在作用域中，对应的公式为$\gamma$，高度为$h$，则令$k = h$，否则令$k = 0$。对$C$中高度$k$之上的每个$(R, x)$：如果$x$在$\gamma$中自由出现，则报错。
3. 在关于$x$的${\forall}\mathrm{I}$步骤处：压入$(\forall\mathrm{I}, x)$，走查前提，弹出
4. 在关于$x$的${\exists}\mathrm{E}$步骤处，结论为$\psi$，标签为$n$：如果$x$在$\psi$中自由出现，则报错。走查第一个前提。压入$(\exists\mathrm{E}, x)$，将$n$以高度$|C|$的$\varphi$放入作用域，走查第二个前提，弹出
5. 在另一步骤处：按@alg:pnd-check所述检验规则，用`Instance`代替${\forall}\mathrm{E}$和${\exists}\mathrm{I}$，用`Rewrites`代替${=}\mathrm{E}$；走查各前提，并在高度$|C|$处将消去规则的标签放入作用域
:::

在第4步中，${\exists}\mathrm{E}$的标签在其自身条件之后进入作用域，所以检验会跳过被消去的假设$\varphi$，在该假设中$x$可以自由出现。在程序中，`test`是第2步，而`with`压入一个条件，走查一个前提，然后弹出：

```go file=examples/F2/nd/focheck.go region=fcheck
var conds []condition
// test checks the open assumption f against the conditions that came into force after the first k
test := func(f *fol.Formula, k int) error {
    for _, c := range conds[k:] {
        if f.IsFree(c.x) {
            return fmt.Errorf("nd: %s on %s breaks the eigenvariable condition: %s is free in the open "+
                "assumption %s", c.rule, c.x, c.x, f)
        }
    }
    return nil
}
```

新规则的情况如下。每条注释说明规则，而${\forall}\mathrm{E}$、${\exists}\mathrm{I}$和${=}\mathrm{E}$的条件在`Instance`和`Rewrites`中：

```go file=examples/F2/nd/focheck.go region=quantifiers
case "allI": // ∀x φ from φ; x is not free in an open assumption of the premise
    if c.Kind != fol.All || !fol.Equal(c.A, s[0]) {
        return bad()
    }
    return with(d.Sub[0], "allI", c.Var, 0, nil)
case "allE": // φ[t/x] from ∀x φ, for a term t substitutable for x in φ
    if s[0].Kind != fol.All {
        return bad()
    }
    if _, ok := Instance(s[0].A, s[0].Var, c); !ok {
        return bad()
    }
case "exI": // ∃x φ from φ[t/x], for a term t substitutable for x in φ
    if c.Kind != fol.Ex {
        return bad()
    }
    if _, ok := Instance(c.A, c.Var, s[0]); !ok {
        return bad()
    }
case "exE": // ψ from ∃x φ and a derivation of ψ from [φ]; x is not free in ψ nor in another open assumption
    if s[0].Kind != fol.Ex || !fol.Equal(s[1], c) {
        return bad()
    }
    x := s[0].Var
    if c.IsFree(x) {
        return fmt.Errorf("nd: exE on %s breaks the eigenvariable condition: %s is free in the "+
            "conclusion %s", x, x, d.Concl)
    }
    if err := walk(d.Sub[0]); err != nil {
        return err
    }
    return with(d.Sub[1], "exE", x, d.Labels[0], s[0].A)
case "eqI": // t = t
    if c.Kind != fol.Eq || !fol.EqualTerms(c.Args[0], c.Args[1]) {
        return bad()
    }
case "eqE": // φ[u/x] from t = u and φ[t/x]
    if s[0].Kind != fol.Eq || !Rewrites(s[1], c, s[0].Args[0], s[0].Args[1]) {
        return bad()
    }
```

在@fig:fnd-faulty-forall的错误推导上，检查器停在叶$P(x)$。它的标签 1 在高度 1 处进入作用域，位于内层${\forall}\mathrm{I}$的下方，消息为

```text
nd: allI on x breaks the eigenvariable condition: x is free in the open assumption P(x)
```

::: proposition prop:fnd-check (检查器的正确性)
@alg:fnd-eigenvariable接受树$D$当且仅当$D$是一阶推导，然后返回$D$的开放假设。设$n$为$D$中公式的总长度，$q$为从叶到根的路径上${\forall}\mathrm{I}$和${\exists}\mathrm{E}$步骤数的最大值。如果$D$没有${=}\mathrm{E}$步骤，则算法至多需要$c \cdot n (1 + q)$步，其中$c$为常数。${=}\mathrm{E}$的每一步至多增加$c$乘以它各公式长度之积。
:::

::: proof
各规则的检验与@def:fnd-forall-rules、@def:fnd-exists-rules和@def:fnd-equality-rules中的相同，作用域按@prop:pnd-check工作。对于条件，对遍历作归纳可知，栈按顺序保存从根到当前节点的路径上各步骤的条件。作用域中的标签记录取得该标签的步骤下方有多少个这样的步骤。因此，在叶处，高于记录高度的条件，或对在$D$中开放的叶而言的全部条件，正是那些在其前提中该叶开放的步骤的条件。第2步检验其中每个条件，第4步检验${\exists}\mathrm{E}$的结论。

关于开销，每个节点访问一次。规则的检验比较该步骤处的公式。`Instance`中的比较和其他规则检验中的比较，对公式长度是线性的，因为每个公式部分只比较一次。在`Rewrites`中，公式的每个位置都可能与$t$比较，因此得到乘积。在叶$\gamma$处，第2步至多检验$q$个条件，每个条件的检验时间与$\gamma$的长度成线性关系。
:::

本章的推导中，$q$至多为 2，所以检验开销很小。若推导的$q$很大，它就有很长的量词步骤链，此时检验会为每个步骤读取每个叶一次。

::: check chk:fnd-checking
1. 用文本格式写出@prop:fnd-exchange的推导。
2. 检查器在哪个节点、以哪条消息拒绝@ex:fnd-exists-faulty中的树？
3. 对于$\varphi = P(x)$、$\psi = P(y)$，以及对于$\varphi = R(x, x)$、$\psi = R(c, y)$，`Instance`分别返回什么？
:::
