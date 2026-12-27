---
title: 范式
---

在F1中，你可以从真值表直接写出公式：值为T的每一行对应一项（@exr:stmt-dnf）。本节证明这种方法总是有效，并给出第二种方法，即用逻辑定律改写公式。本节还说明，两种范式中的一种可能比原公式长指数倍。

## 文字与子句

一个长的析取式 $\psi_1 \vee \psi_2 \vee \psi_3$ 等于 $((\psi_1 \vee \psi_2) \vee \psi_3)$，同样的情况也适用于 $\wedge$。根据 @prop:stmt-laws 的结合律和交换律，其值不依赖于部分的分组顺序或排列顺序。没有公式的析取是 $\bot$，没有公式的合取是 $\neg \bot$，因此以下规则也适用于 $k = 0$。

::: definition def:bool-literal (文字与子句)
**文字**是变量$p$或变量的否定$\neg p$。文字$p$和$\neg p$互为补文字，我们用$\overline{\ell}$表示与$\ell$互补的文字。**子句**是若干文字的析取式$\ell_1 \vee \dots \vee \ell_k$。当$k = 0$时，该子句是空子句$\bot$。
:::

::: lean def:bool-literal
:::

::: definition def:bool-cnf (合取范式)
当一个公式是若干子句的合取$C_1 \wedge \dots \wedge C_m$时，称它处于**合取范式**，或称CNF。
:::

::: lean def:bool-cnf
:::

::: definition def:bool-dnf (析取范式)
当一个公式是$D_1 \vee \dots \vee D_m$的析取，且其中每个$D_i$都是文字的合取时，称它处于**析取范式**，或称DNF。
:::

::: lean def:bool-dnf
:::

例如，$(p \vee \neg q) \wedge \neg r$是CNF，含两个子句；$(p \wedge \neg q) \vee (\neg p \wedge q)$是DNF。单个文字既是CNF也是DNF。

如果某个赋值使一个子句中至少一个文字取值为1，就称该赋值满足这个子句。如果赋值满足一个CNF的每个子句，就称它满足这个CNF。因此，子句中文字的顺序和重复都不重要，CNF中子句的顺序和重复也一样。程序把一个子句存为文字集合，把一个CNF存为子句集合。按这种看法，空子句不含任何文字，任何赋值都不满足它；不含任何子句的CNF则被每个赋值满足。

## 每个公式都有两种范式

::: theorem thm:bool-normal-form (范式)
每个公式$\varphi$都逻辑等价于一个DNF和一个CNF，且二者使用的变量都在$\operatorname{var}(\varphi)$中。
:::

::: proof
设$\operatorname{var}(\varphi) = \{p_1, \dots, p_n\}$。对这些变量的一个赋值$v$，令$\mu_v = \ell_1 \wedge \dots \wedge \ell_n$，其中$v(p_i) = 1$时$\ell_i = p_i$，$v(p_i) = 0$时$\ell_i = \neg p_i$。赋值$w$满足$\mu_v$，当且仅当$w$与$v$在$p_1, \dots, p_n$上取值相同。令$\delta$为所有满足$\overline{v}(\varphi) = 1$的赋值$v$对应的$\mu_v$的析取。则$w$满足$\delta$，当且仅当$w$与某个满足$\varphi$的赋值在$\operatorname{var}(\varphi)$上相同，由@prop:plf-coincidence知，这当且仅当$w$满足$\varphi$。所以$\delta$是与$\varphi$等价的DNF。若没有$v$满足$\varphi$，则$\delta = \bot$；为了让$\varphi$中的变量仍出现，可用$p_1 \wedge \neg p_1$代替。

对CNF，把第一部分用到$\neg \varphi$上，就得到一个与$\neg \varphi$等价的DNF$\mu_1 \vee \dots \vee \mu_m$。于是$\varphi$等价于$\neg(\mu_1 \vee \dots \vee \mu_m)$，再由德摩根定律（@prop:de-morgan-logic）和替换（@prop:plf-replacement）可知，它等价于$\neg \mu_1 \wedge \dots \wedge \neg \mu_m$。再次用德摩根定律，$\neg(\ell_1 \wedge \dots \wedge \ell_n)$等价于子句$\overline{\ell_1} \vee \dots \vee \overline{\ell_n}$，因为$\neg \neg p$等价于$p$。
:::

::: lean thm:bool-normal-form
:::

这个证明像F1中那样，直接从真值表读出DNF：值为1的每一行对应一个合取项（@fig:bool-dnf-from-table）。CNF中，值为0的每一行对应一个子句，该子句排除了这一行。

::: figure fig:bool-dnf-from-table {fig=f2-bool-dnf-from-table width=0.8}
三变量多数函数的真值表，当至少有两个变量为1时，函数值为1。每个值为1的行对应一个文字的合取式，四个合取式的析取构成该表的一个析取范式（DNF）。每个值为0的行对应一个合取范式（CNF）的一个子句。
:::

## 用改写求范式

真值表有$2^n$行，所以对变量较多的公式，第一种证明很慢。第二种方法逐步改写公式，每一步都用一个子公式替换为等价的子公式，因此由@prop:plf-replacement可知，结果等价于$\varphi$。

::: algorithm alg:bool-cnf (用改写求合取范式)
1. 把每个$\psi \leftrightarrow \chi$替换为$(\neg \psi \vee \chi) \wedge (\psi \vee \neg \chi)$，每个$\psi \to \chi$替换为$\neg \psi \vee \chi$
2. 用$\neg(\psi \wedge \chi) \equiv \neg \psi \vee \neg \chi$、$\neg(\psi \vee \chi) \equiv \neg \psi \wedge \neg \chi$和$\neg \neg \psi \equiv \psi$把每个$\neg$向内移，直到$\neg$只出现在变量和$\bot$前面
3. 将$\neg \bot$和$\bot$替换为空的CNF和空子句。
4. 分配律：把$\psi \vee (\chi_1 \wedge \chi_2)$替换为$(\psi \vee \chi_1) \wedge (\psi \vee \chi_2)$，反向的情形同样处理，直到$\vee$内不再有$\wedge$
:::

程序示例/F2/sat 通过一次递归完成四个步骤。函数 `cnf(f, pos, vs)` 在 `pos` 为真时返回 $f$ 的 CNF，为假时返回 $\neg f$ 的 CNF，因此步骤 2 在递归下降过程中完成。步骤 4 是函数 `product`。它将两个 CNF 的析取转化为一个 CNF，该 CNF 的子句是第一个 CNF 的子句 $C$ 与第二个 CNF 的子句 $D$ 的并集 $C \cup D$。

```go file=examples/F2/sat/cnf.go region=cnf
switch f.Kind {
case formula.Var:
    return CNF{{vs.Lit(f.Name, !pos)}}
case formula.Bot:
    if pos {
        return CNF{{}} // the empty clause: value 0
    }
    return CNF{} // no clause: value 1
case formula.Not:
    return cnf(f.A, !pos, vs)
}
A := func(p bool) CNF { return cnf(f.A, p, vs) } // A(true) is a CNF of A, A(false) of ¬A
B := func(p bool) CNF { return cnf(f.B, p, vs) }
switch {
case f.Kind == formula.And && pos: // A ∧ B
    return append(A(true), B(true)...)
case f.Kind == formula.And: // ¬A ∨ ¬B
    return product(A(false), B(false))
case f.Kind == formula.Or && pos: // A ∨ B
    return product(A(true), B(true))
case f.Kind == formula.Or: // ¬A ∧ ¬B
    return append(A(false), B(false)...)
case f.Kind == formula.Imp && pos: // ¬A ∨ B
    return product(A(false), B(true))
case f.Kind == formula.Imp: // A ∧ ¬B
    return append(A(true), B(false)...)
case pos: // (¬A ∨ B) ∧ (A ∨ ¬B)
    return append(product(A(false), B(true)), product(A(true), B(false))...)
}
// ¬(A ↔ B) is (A ∨ B) ∧ (¬A ∨ ¬B)
return append(product(A(true), B(true)), product(A(false), B(false))...)
```

## 分配带来的长度增长

第4步可能使规模成倍增长。含$a$个子句的CNF与含$b$个子句的CNF之积，有$ab$个子句。下一条命题表明，对某些公式，任何其他方法都不能做得更好。

::: proposition prop:bool-cnf-blowup (CNF 可能指数级增长)
设$\varphi_n = (p_1 \wedge q_1) \vee \dots \vee (p_n \wedge q_n)$，这是一个有$2n$个文字的子句，且它以DNF形式给出。每个与$\varphi_n$等价的CNF至少有$2^n$个子句。
:::

::: proof
设$\psi$是与$\varphi_n$等价的CNF。对每个满足$x_i \in \{p_i, q_i\}$的选择$x = (x_1, \dots, x_n)$，令$v_x$给$x_1, \dots, x_n$赋0，给其余$n$个变量赋1。则$v_x$使每个$p_i \wedge q_i$为假，故$\overline{v_x}(\psi) = 0$，于是$\psi$中某个子句$C_x$在$v_x$下取值为0。

我们断言，对每个$i$，$C_x$都含文字$x_i$。否则，令$w$为$v_x$，但把$x_i$改为1。则$w$使$p_i \wedge q_i$为真，所以$w$满足$\psi$和$C_x$。但$w$与$v_x$只在$x_i$处不同，而$C_x$不含$x_i$（根据假设），也不含$\neg x_i$（它在$v_x$下取值为1）。所以$C_x$在$w$下仍为0，矛盾。另外，$C_x$不含满足$v_x(y) = 1$的文字$y$，因为$C_x$在$v_x$下为假。所以$C_x$中作为肯定文字出现的变量恰好是$x_1, \dots, x_n$。不同的选择$x$给出不同的子句$C_x$，共有$2^n$种选择。
:::

`product`方法对$\varphi_n$恰好给出$2^n$个子句，所以这个下界是紧的。@fig:bool-cnf-blowup比较了两种大小。CNF是@sec:bool-sat和@sec:bool-dpll中的可满足性算法所需要的范式；而@sec:bool-sat说明，如果我们要求的比等价更弱，就能避免这种爆炸式增长。

::: figure fig:bool-cnf-blowup {fig=f2-bool-cnf-blowup width=0.5}
$\varphi_n = (p_1 \wedge q_1) \vee \dots \vee (p_n \wedge q_n)$的大小与它的最短CNF的子句数之比，n取$n$从1到10，用对数尺度表示。该公式有$2n$个文字，其CNF有$2^n$个子句。
:::

::: check chk:bool-normal-forms
1. 下列哪些是合取范式（CNF），哪些是析取范式（DNF）：$p \wedge \neg q$，$(p \vee q) \wedge \neg r$，$\neg(p \vee q)$，$(p \wedge q) \vee r$？
2. 从$p \leftrightarrow q$的真值表中读出它的一个DNF和一个CNF。
3. 对于一个包含3个子句的CNF和一个包含4个子句的CNF，它们的析取经函数`product`处理后得到多少个子句？
:::
