---
title: 构造树与唯一可读性
---

写出不带括号的$p \wedge q \vee r$。它可以表示$((p \wedge q) \vee r)$或$(p \wedge (q \vee r))$，而这两个公式在$p$为0、 $r$为1时取值不同：前者为1，后者为0。一种字符串有两种含义的语言，对逻辑毫无用处。@def:plf-formula中的括号正是为了避免这种情况。本节证明括号确实有效：每个公式都只有一种读法。

## 构造树

一个公式的一种读法是一棵树。根节点存放最后使用的联结词，下面的子树是各部分的读法。

::: definition def:plf-formation-tree (构造树)
**构造树**是一个有限的有根树，每个节点有一个标签，子节点按从左到右排列，规则如下。叶节点用变量或$\bot$作标签。标签为$\neg$的节点有一个子节点。标签为二元联结词的节点有两个子节点，一个在左，一个在右。树的*字符串*是自底向上定义的。叶节点给出其标签。标签为$\neg$且子节点的字符串为$\psi$的节点，给出$\neg \psi$；标签为$\circ$且两个子节点的字符串分别为$\psi$和$\chi$的节点，给出$(\psi \circ \chi)$。
:::

::: lean def:plf-formation-tree
:::

构造树的字符串是一个公式。每个公式都是某棵构造树的字符串：按构造序列逐个走，对每个字符串，用前面各字符串的树为其搭一棵树。@fig:plf-opening展示了$((p \wedge q) \to \neg r)$的树。问题是一个公式是否可能同时是两棵不同树的字符串。没有括号时，$p \wedge q \vee r$的两种读法就对应两棵这样的树。有括号时，这不会发生。

## 数括号

对字符串$\sigma$，令$c(\sigma)$为$\sigma$中左括号的个数减去右括号的个数。从左到右读一个公式，并一直记录这个数。@fig:plf-parenthesis-count展示了一个公式中这个数的变化。

::: figure fig:plf-parenthesis-count {fig=f2-plf-parenthesis-count width=0.95}
沿$((p \wedge q) \to \neg (r \vee p))$的左括号减右括号计数$c$。每个符号上方的竖线高度，是截至该符号的初始段的计数值。这个计数直到最后一个符号都保持在1或以上，到最后一个符号时变为0。
:::

::: lemma lem:plf-parenthesis-count (计数括号)
设$\varphi$为一个公式。则：

1. $c(\varphi) = 0$;
2. $\varphi$的每个非空真初始段$\tau$，要么有$c(\tau) > 0$，要么只由符号$\neg$组成。
:::

::: proof
我们对所有公式做关于$\varphi$（@thm:strong-induction）长度的强归纳，同时证明这两条结论。设$\varphi$是任一公式，并假设两条结论对更短的公式都成立。注意，在结论2的任一情形中，都有$c(\tau) \geq 0$。根据@lem:plf-forms，有三种情况。

若$\varphi$是变量或$\bot$，则$c(\varphi) = 0$，且$\varphi$的长度为1，所以它没有非空真初始段。

若$\varphi = \neg \psi$，则$c(\varphi) = c(\psi) = 0$。$\varphi$的非空真初始段，要么是$\neg$，要么是$\neg \tau$，其中$\tau$是$\psi$的非空真初始段。在第二种情形中，根据对$\psi$的假设，$\tau$要么有$c(\tau) > 0$，要么只由$\neg$组成；所以$\neg \tau$也有同样的性质。

若$\varphi = (\psi \circ \chi)$，则$c(\varphi) = 1 + c(\psi) + c(\chi) - 1 = 0$。$\varphi$的非空真初始段是以下之一：
$$ (, \quad (\tau, \quad (\psi, \quad (\psi \circ, \quad (\psi \circ \tau', \quad (\psi \circ \chi , $$
其中$\tau$和$\tau'$分别是$\psi$和$\chi$的非空真初始段。它们的计数分别是$1$、$1 + c(\tau)$、$1$、$1$、$1 + c(\tau')$和$1$，而且每个都至少为1，因为$c(\tau) \geq 0$和$c(\tau') \geq 0$。
:::

::: corollary cor:plf-no-prefix (没有公式是另一个公式的开头)
一个公式的任何真初始段都不是公式。
:::

::: proof
空字符串不是公式，因为构造序列中没有空字符串。仅由$\neg$组成的字符串也不是公式。根据@lem:plf-forms，它会是$\neg \psi$，并以$\psi$为前缀，构成一个同类型但更短的公式，通过长度的归纳法，最终归结为空字符串。现在设$\tau$是某个公式的非空真前缀。根据@lem:plf-parenthesis-count，$c(\tau) > 0$或$\tau$仅由$\neg$组成。在第一种情况下，$\tau$不是公式，因为每个公式计数为0。在第二种情况下，它也不是公式。
:::

::: lean cor:plf-no-prefix
:::

## 唯一可读性

::: theorem thm:plf-unique-readability (唯一可读性)
每个公式$\varphi$都恰好是@lem:plf-forms中四种形式之一。此外：

1. 若$\varphi = \neg \psi$，则公式$\psi$是唯一的；
2. 若$\varphi = (\psi \circ \chi)$，则公式$\psi$和$\chi$以及二元联结词$\circ$都是唯一的。
:::

::: proof
$\varphi$的第一个符号决定它的形式。形如$\neg \psi$的公式以$\neg$开头；形如$(\psi \circ \chi)$的公式以左括号开头；原子公式是变量或$\bot$。所以没有公式同时具有两种形式。

若$\varphi = \neg \psi$，则$\psi$是$\varphi$去掉第一个符号后得到的，所以是唯一的。

设$\varphi = (\psi \circ \chi) = (\psi' \circ' \chi')$，其中$\psi, \chi, \psi', \chi'$是公式，$\circ, \circ'$是二元联结词。去掉第一个符号。于是公式$\psi$和$\psi'$都从$\varphi$的第二个符号开始，所以其中一个是另一个的初始段。由@cor:plf-no-prefix，两者都不是对方的真初始段，因此$\psi = \psi'$。下一个符号给出$\circ = \circ'$。剩下的部分分别是$\chi)$和$\chi')$，所以$\chi = \chi'$。
:::

::: lean thm:plf-unique-readability
:::

非原子公式的形式决定了它的*主联结词*：$\neg \psi$的主联结词是$\neg$，$(\psi \circ \chi)$的主联结词是$\circ$。该定理说明，主联结词和各部分都是良定义的。

::: corollary cor:plf-unique-tree (每个公式对应一棵树)
每个公式都恰好是一棵构造树的字符串。
:::

::: proof
对$\varphi$的长度做强归纳。若$\varphi$是原子公式，则树是一个标签为$\varphi$的叶节点。若$\varphi = \neg \psi$，则$\varphi$的任何树的根节点标签都是$\neg$，其子树是$\psi$的树；由@thm:plf-unique-readability，$\psi$是唯一的，再由归纳假设，它只有一棵树。$(\psi \circ \chi)$的情形相同，只是有两个子树。
:::

::: lean cor:plf-unique-tree
:::

因此我们可以说一个公式的*那棵*构造树。从现在起，公式与其树之间的转换不再说明。这就是公式的**唯一可读性**的含义：每个公式只有一棵树。

## 用程序读取公式

@thm:plf-unique-readability的证明也是一个算法。它从左到右读取公式，下一个符号总是决定下一步做什么。

::: algorithm alg:plf-parse (读取公式)
1. 从下一个符号开始读取一个公式，规则如下：
2. | 若符号是变量或$\bot$：返回以该符号为标签的叶节点
3. | 若符号为$\neg$：读取公式$\psi$，并返回以$\psi$为根的树$\neg$
4. | 若符号是$($：读取公式$\psi$、二元联结词$\circ$、公式$\chi$和符号$)$；返回以$\psi$和$\chi$为子树的树$\circ$
5. |否则：停止，并报告该字符串不是公式
6. 外层读取之后，检查是否没有符号残留
:::

当字符串是公式时，该算法返回它的语法树。每次递归读取都返回从指定位置开始的公式，而@cor:plf-no-prefix说明，没有更短或更长的公式从该位置开始，因此任何选择都不会错。每个符号只读取一次，所以运行时间与字符串长度成正比。一种根据下一个符号决定该怎么做、并对文法的每个部分各做一次递归调用的方法，称为递归下降。

程序 examples/F2/formula 遵循@alg:plf-parse。下面是它的方法`formula`的方法体，该方法读取一个公式；`p.next()`给出下一个符号。

```go file=examples/F2/formula/formula.go region=parse
t, ok := p.next()
if !ok {
    return nil, fmt.Errorf("formula: the string ends inside a formula")
}
switch {
case isVar(t):
    return V(t), nil
case t == "⊥":
    return Falsum(), nil
case t == "¬":
    a, err := p.formula()
    if err != nil {
        return nil, err
    }
    return Neg(a), nil
case t == "(":
    a, err := p.formula()
    if err != nil {
        return nil, err
    }
    c, _ := p.next()
    k, ok := binary[c]
    if !ok {
        return nil, fmt.Errorf("formula: a binary connective is missing at symbol %d", p.pos)
    }
    b, err := p.formula()
    if err != nil {
        return nil, err
    }
    if r, _ := p.next(); r != ")" {
        return nil, fmt.Errorf("formula: ) is missing at symbol %d", p.pos)
    }
    return Binary(k, a, b), nil
}
return nil, fmt.Errorf("formula: no formula starts with %q", t)
```

该程序包还能把树打印回字符串，其测试对大量测试集中的每个公式都检查了读取再打印能恢复输入。

## 波兰记法

括号是实现唯一可读性的一种方法。扬·卢卡西维茨发现了另一种：把连接词写在其各部分之前，并省略括号。公式的*波兰式*是根据它的树定义的。原子公式的波兰式就是它本身。$\neg \psi$的波兰式是$\neg$后接$\psi$的波兰式；$(\psi \circ \chi)$的波兰式是$\circ$后接$\psi$和$\chi$的波兰式。它按先序列出树的标签：每个节点排在它的子节点之前，左子树排在右子树之前。

::: example ex:plf-polish (波兰式)
$((p \to q) \to (\neg p \vee r))$的波兰式是$\to \to p q \vee \neg p r$。@fig:plf-polish显示了以先序方式对每个节点编号的树；波兰式按此顺序列出标签。$p \wedge q \vee r$的两种读法对应的波兰式分别是$\vee \wedge p q r$和$\wedge p \vee q r$，是两个不同的字符串。
:::

::: figure fig:plf-polish {fig=f2-plf-polish width=0.95}
$((p \to q) \to (\neg p \vee r))$的树，其节点按先序编号。波兰表示法$\to \to p q \vee \neg p r$按此顺序列出标签，无需括号。
:::

波兰记法也是唯一可读的（@exr:plf-polish）。读取波兰字符串时，给每个变量和$\bot$赋予权重$1$，给$\neg$赋予权重$0$，给每个二元连接词赋予权重$-1$。一个字符串是某个公式的波兰式，当且仅当它的总权重为1，且每个非空的真前缀的权重都不超过0。Go程序包用同样的递归下降法读取波兰字符串，第4步无需检查括号。

::: check chk:plf-unique-readability
1. 画出$(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$的构成树，并给出其主要联结词。
2. 对$(\neg (p \to q) \vee p)$的每个初始段$\tau$计算$c(\tau)$。
3. 将$((p \wedge q) \to \neg r)$用波兰记法写出，并将$\leftrightarrow \neg p \vee q \neg r$还原为普通形式。
:::
