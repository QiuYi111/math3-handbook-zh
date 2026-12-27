---
title: 可满足性问题
---

现在我们从结构转向计算。许多逻辑问题归结为同一个问题：给定的子句集是否可满足？由@prop:plf-consequence-unsat可知，$\Gamma \models \varphi$当且仅当$\Gamma \cup \{\neg \varphi\}$不可满足；而一个公式是重言式当且仅当它的否定不可满足。

::: definition def:bool-sat (可满足性问题)
**可满足性问题**，或称 SAT，问：给定一个有限的子句集合 $S$，是否存在一个真值赋值，能够满足 $S$ 中的每一个子句？
:::

::: lean def:bool-sat
:::

真值表求解它所需的时间量级为$2^n \ell$，其中变量数为$n$，总长度为$\ell$。目前已知的算法，其时间都不是$\ell$的多项式界。本节讨论一类可用快速算法处理的问题，以及把每个公式化为 SAT 而避免@prop:bool-cnf-blowup那种膨胀的方法。

## 霍恩公式

::: definition def:bool-horn (霍恩公式)
**霍恩公式**是每个子句至多含有一个正文字的合取范式。
:::

::: lean def:bool-horn
:::

霍恩子句读起来像一条规则。子句$\neg p_1 \vee \dots \vee \neg p_k \vee q$等价于$p_1 \wedge \dots \wedge p_k \to q$：若$p_1, \dots, p_k$都成立，则$q$成立。当$k = 0$时，它就是事实$q$。不含正文字的子句$\neg p_1 \vee \dots \vee \neg p_k$表示$p_1, \dots, p_k$不能同时成立；称它为一条目标子句。该算法标出每个满足赋值都必须使其为真的变量。

::: algorithm alg:bool-horn (标记算法)
1. 标出每个事实中的变量。
2. 当某条规则$p_1 \wedge \dots \wedge p_k \to q$的$p_1, \dots, p_k$都已标记而$q$未标记时：标记$q$
3. 如果某个目标的所有变量均已标记：返回“不可满足”
4. 否则：返回将 1 分配给标记变量、将 0 分配给其他变量的赋值。
:::

::: theorem thm:bool-horn-sat (霍恩可满足性)
@alg:bool-horn是正确的。若$H$可满足，则它返回的赋值$v_M$满足$H$，且每个满足$H$的赋值都给$v_M$所标为真的变量取值 1。若为每个子句设一个计数器，该算法运行的时间与$H$的长度成线性关系。
:::

::: proof
设$w$满足$H$。我们通过归纳法按标记的顺序证明：$w$使每个被标记的变量取值为1。一个变量$q$由一条规则标记，该规则中的其他变量在之前已被标记；$w$赋予它们值1，且$w$满足该规则，因此$w(q) = 1$。故若一个目标的所有变量均被标记，则$w$不满足它，且$H$无满足的赋值。

假设没有目标的所有变量都被标记。那么某个目标有一个未标记的变量$p$，且$\neg p$在$v_M$下取值为1。如果头为$q$的规则满足条件，那么$q$被标记。如果$q$未被标记，那么某些$p_i$未被标记，否则步骤2会标记$q$；于是$\neg p_i$的值为1。因此$v_M$满足$H$。

暂且对每个子句记录其变量未被标记的负文字的个数，对每个变量记录它在其中以负文字出现的子句列表。标记一个变量会减少这些计数器，当某个计数器减为0时，该规则触发。每个文字只被处理一次。
:::

@fig:bool-horn-marking在五个子句上运行该算法。程序 examples/F2/sat/horn.go 用证明中的计数器实现了它。

::: figure fig:bool-horn-marking {fig=f2-bool-horn-marking width=0.9}
对包含子句$p$、$p \to q$、$p \wedge q \to r$、$r \wedge s \to t$以及目标$\neg t$的霍恩公式运行标记算法。第一步标记$p$，第二步标记$q$，然后标记$r$。关于$t$的规则从不触发，因为$s$未被标记。目标已满足，答案是$p = q = r = 1$、$s = t = 0$。
:::

## Tseitin 变换

要判断一个公式$\varphi$是否可满足，我们可以把它化为合取范式（CNF），但由@prop:bool-cnf-blowup可知，CNF 可能指数级地长。解决办法是不要求等价。对$\varphi$中每一个不是变量的子公式$\psi$，引入一个新变量$x_\psi$；对变量$p$，记$x_p = p$。对每个这样的$\psi$，写出子句，说明$x_\psi \leftrightarrow \psi$如何用它各部分的新变量表示。例如，对$\psi = \alpha \wedge \beta$，公式$x_\psi \leftrightarrow (x_\alpha \wedge x_\beta)$等价于以下三个子句：
$$ \neg x_\psi \vee x_\alpha, \quad \neg x_\psi \vee x_\beta, \quad x_\psi \vee \neg x_\alpha \vee \neg x_\beta. $$
**Tseitin 变换** $T(\varphi)$ 是$\varphi$的上述所有子句的集合，再加上子句$x_\varphi$，它表示$\varphi$为真（@fig:bool-tseitin）。

::: figure fig:bool-tseitin {fig=f2-bool-tseitin width=0.9}
$(p \wedge q) \vee \neg r$ 的 Tseitin 变换。树中的每个内部节点都引入一个新变量：根节点对应 $x_1$，$p \wedge q$ 对应 $x_2$，$\neg r$ 对应 $x_3$。每个节点旁的子句表示该变量的值等于该节点的值。单位子句 $x_1$ 要求根节点为真。总共包含 9 个子句。
:::

::: algorithm alg:bool-tseitin (Tseitin 变换)
1. 从叶节点向上遍历$\varphi$的形成树
2. | 在变量$p$处：其文字是$p$
3. | 在带有文字分别为$a$（和$b$）的各部分的节点$\psi$处：取一个新变量$x$，并加入$x \leftrightarrow \psi$在$a$和$b$中的子句；$\psi$的文字是$x$
4. 添加由根的文字构成的单位子句
:::

这里是 examples/F2/sat 中函数`tseitin`的主体，它返回一个节点的文字。文字是整数，且`-x`表示$\neg x$。

```go file=examples/F2/sat/tseitin.go region=tseitin
if f.Kind == formula.Var {
    return vs.Lit(f.Name, false)
}
x := vs.Fresh()
add := func(cs ...Clause) { *out = append(*out, cs...) }
switch f.Kind {
case formula.Bot: // x ↔ ⊥
    add(Clause{-x})
    return x
case formula.Not: // x ↔ ¬a
    a := tseitin(f.A, vs, out)
    add(Clause{-x, -a}, Clause{x, a})
    return x
}
a, b := tseitin(f.A, vs, out), tseitin(f.B, vs, out)
switch f.Kind {
case formula.And: // x ↔ (a ∧ b)
    add(Clause{-x, a}, Clause{-x, b}, Clause{x, -a, -b})
case formula.Or: // x ↔ (a ∨ b)
    add(Clause{-x, a, b}, Clause{x, -a}, Clause{x, -b})
case formula.Imp: // x ↔ (a → b)
    add(Clause{-x, -a, b}, Clause{x, a}, Clause{x, -b})
case formula.Iff: // x ↔ (a ↔ b)
    add(Clause{-x, -a, b}, Clause{-x, a, -b}, Clause{x, a, b}, Clause{x, -a, -b})
}
return x
```

::: proposition prop:bool-tseitin (Tseitin 变换)
设$\varphi$在形成树中有$m$个节点。则$T(\varphi)$最多有$4m + 1$个至多包含3个文字的子句，并且可满足当且仅当$\varphi$可满足。更精确地说，每一个满足$\varphi$的赋值恰好以一种方式扩展为满足$T(\varphi)$的赋值，而每一个满足$T(\varphi)$的赋值也满足$\varphi$。
:::

证明是@exr:bool-tseitin。$T(\varphi)$与$\varphi$不等价，因为它有更多变量，但它可满足当且仅当$\varphi$可满足，而这正是 SAT 所需要的。因此，CNF 的 SAT 问题与所有公式的可满足性问题一样难，只差一个线性代价。用同样的想法，每个子句可以切分成最多含 3 个文字的子句，所以最多含 3 个文字的子句的 SAT 问题（3-SAT）与 SAT 一样难。对最多含 2 个文字的子句，存在一个线性算法（@exr:bool-2sat）。

## 库克定理

1971年，S. 库克证明了 SAT 与一大类问题中的每个问题一样难 [@cook1971]。如果可以用多项式时间验证一个提出的答案（例如一个满足赋值），那么该问题属于 NP 类。库克证明了 NP 中的每个问题都可以归约到 SAT：一个在多项式时间内运行的程序，把该问题的每个输入转化为一个 CNF，该 CNF 可满足当且仅当答案为“是”。因此，如果有一个求解 SAT 的多项式算法，就能得到 NP 中每个问题的多项式算法。目前没有已知的这种算法；是否存在这样的算法，就是 P 与 NP 问题。F5 定义了机器和时间，并证明了库克定理。

::: check chk:bool-sat
1. 哪些子句是霍恩子句：$\neg p \vee q$、$p \vee q$、$\neg p \vee \neg q$、$r$？
2. 对$p$、$p \to q$、$q \wedge r \to s$、$\neg p \vee \neg q$运行标记算法。
3. 写出$x \leftrightarrow (a \vee b)$的子句。
:::
