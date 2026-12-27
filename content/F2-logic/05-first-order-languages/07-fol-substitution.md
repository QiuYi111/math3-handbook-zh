---
title: 代入法
---

从“每个$x$具有性质$\varphi$”可以推出，项$t$所指称的对象也具有这一性质。要表述这条规则，必须把$t$代入$\varphi$中$x$出现的位置。第一章用公式替换了命题变项，没有出问题（@def:plf-substitution）。这里却可能出问题：$t$中的变量可能落入量词的辖域，从而改变含义。本节定义代入，找出保持意义的条件，并证明第6章规则所依赖的代入引理。

## 代入一个项

::: definition def:fol-term-substitution (项的代入)
设$t$是项，$x$是变量。对项$u$，项$u[t/x]$是把$u$中每一处$x$都换成$t$得到的。对公式$\varphi$，公式$\varphi[t/x]$通过对$\varphi$的递归来定义：

1. 对于原子公式，把它的每个项中的$x$换成$t$，所以$R(u_1, \dots, u_n)[t/x] = R(u_1[t/x], \dots, u_n[t/x])$和$(u_1 = u_2)[t/x] = (u_1[t/x] = u_2[t/x])$，且$\bot[t/x] = \bot$；
2. $(\neg \psi)[t/x] = \neg \psi[t/x]$ 和 $(\psi \circ \chi)[t/x] = (\psi[t/x] \circ \chi[t/x])$；
3. 当$y = x$时，$(\forall y \, \psi)[t/x] = \forall y \, \psi$；当$y \neq x$时，$(\forall y \, \psi)[t/x] = \forall y \, \psi[t/x]$；对$\exists$也一样。

这个运算叫作把$t$替换$x$的**代入**。
:::

所以$\varphi[t/x]$完全替代了$x$的所有自由出现：第3条规则在$x$上的量词处停止。若$x \notin \operatorname{FV}(\varphi)$，则$\varphi[t/x] = \varphi$，通过$\varphi$的归纳法。当我们为一个公式写$\varphi(x)$时，就写作$\varphi(t)$表示$\varphi[t/x]$，例如F1中，谓词$P(x)$给出了陈述$P(a)$。

例如，设$\varphi$为$\exists y \, (x < y)$，这说明了$x$不是最大元。则$\varphi[S(z)/x]$为$\exists y \, (S(z) < y)$，它说明$S(z)$也不是最大元，正如我们所期望的。但$\varphi[y/x]$为$\exists y \, (y < y)$，这说明了某个元素在自身之下。新的$y$被量词$\exists y$所“捕获”。@fig:fol-capture展示了这两种情况。

::: figure fig:fol-capture {fig=f2-fol-capture width=0.95}
捕捉。左图：在$\exists y \, (x < y)$中，自由$x$被项$y$所替代，新的$y$落入量化符$\exists y$之下，被其绑定；结果$\exists y \, (y < y)$在每个严格序中均为假。右图：首先将绑定的$y$重命名为一个新的变量$z$，然后进行替换；结果$\exists z \, (y < z)$说明$y$不是最大元，符合意图。
:::

## 可替换的项

::: definition def:fol-substitutable (可替换项)
当下面关于$\varphi$的递归条件成立时，称项$t$在$\varphi$中对$x$是**可代入的**：

1. $\varphi$是原子的；或
2. $\varphi$是$\neg \psi$或$(\psi \circ \chi)$，且$t$可代入$x$在$\psi$和$\chi$中；或
3. $\varphi$是$\forall y \, \psi$或$\exists y \, \psi$，且$x \notin \operatorname{FV}(\varphi)$，或者$y \notin \operatorname{var}(t)$和$t$可以替代$x$在$\psi$中。
:::

用语言来说，当 $t$ 在 $\varphi$ 中可代入 $x$，前提是 $x$ 在 $\varphi$ 中的任何自由出现都不在量词 $\forall y$ 或 $\exists y$ 的作用域内，且 $y$ 是 $t$ 的变量。有两个情况始终是安全的：闭合项可以代入每个公式的每个变量，且不出现于 $\varphi$ 的变量也可以代入。根据第3条，$y$ 不能代入 $x$ 在 $\exists y \, (x < y)$ 中。

我们先需要一个关于项的引理。$u[t/x]$的值是$u$的值，其中$x$在$t$具有值的情况下给出。

::: lemma lem:fol-term-substitution (按项代入)
对每种结构$\mathfrak{A}$、赋值$s$、以及术语$u$和$t$：
$$
(u[t/x])^{\mathfrak{A}}[s] = u^{\mathfrak{A}}[s(x \mid t^{\mathfrak{A}}[s])] .
$$
:::

::: proof
设 $b = t^{\mathfrak{A}}[s]$，并对 $u$进行归纳。若 $u = x$，则两边均为 $b$。若 $u$是另一个变量 $y$，则两边均为 $s(y)$。若 $u$是常量符号 $c$，则两边均为 $c^{\mathfrak{A}}$。若 $u = f(u_1, \dots, u_n)$，则 $u[t/x] = f(u_1[t/x], \dots, u_n[t/x])$，由对每个 $u_i$及 @prop:fol-term-value的第3条归纳假设可得结论。
:::

::: lean lem:fol-term-substitution
:::

::: theorem thm:fol-substitution (替换引理)
设$t$可代入$x$于$\varphi$中。对每个结构$\mathfrak{A}$及每个赋值$s$，
$$
\mathfrak{A} \models \varphi[t/x][s] \quad \text{if and only if} \quad \mathfrak{A} \models \varphi[s(x \mid t^{\mathfrak{A}}[s])] .
$$
:::

::: proof
对$\varphi$进行归纳，对所有赋值$s$同时成立。写出$b_s = t^{\mathfrak{A}}[s]$。

若$\varphi$为原子式，记为$R(u_1, \dots, u_n)$，则$\varphi[t/x] = R(u_1[t/x], \dots, u_n[t/x])$。由@lem:fol-term-substitution可知，在$s$下，$u_i[t/x]$的值等于在$s(x \mid b_s)$下$u_i$的值，对每个$i$均成立。因此，两边都说明同一个元组属于$R^{\mathfrak{A}}$。公式$u_1 = u_2$与$\bot$类似。对于$\neg \psi$和$(\psi \circ \chi)$，项$t$可在$\psi$和$\chi$中代入$x$，且由归纳假设可得结论。

设 $\varphi = \forall y \, \psi$。有两种情况。

情况一：$x \notin \operatorname{FV}(\varphi)$。则$\varphi[t/x] = \varphi$。赋值$s$和$s(x \mid b_s)$在$\operatorname{FV}(\varphi)$上一致，因此两边同时成立或同时不成立，由@thm:fol-coincidence可知。

情况2：$x \in \operatorname{FV}(\varphi)$。那么$y \neq x$，且由于$t$是可代入的，$y \notin \operatorname{var}(t)$和$t$可代入$x$在$\psi$中。现在$\varphi[t/x] = \forall y \, \psi[t/x]$，且对每个$a \in A$：

- 由于$y \notin \operatorname{var}(t)$，赋值$s(y \mid a)$和$s$在$\operatorname{var}(t)$上一致，因此由项的巧合引理得$b_{s(y \mid a)} = b_s$。
- 因为$x \neq y$，$s(y \mid a)(x \mid b_s) = s(x \mid b_s)(y \mid a)$。

所以当对每个$a$，都有$\mathfrak{A} \models \psi[t/x][s(y \mid a)]$时，$\mathfrak{A} \models \varphi[t/x][s]$成立。由归纳假设可知，这意味着$\mathfrak{A} \models \psi[s(y \mid a)(x \mid b_{s(y \mid a)})]$，再结合上述两个事实，则意味着对每个$a$，都有$\mathfrak{A} \models \psi[s(x \mid b_s)(y \mid a)]$。即$\mathfrak{A} \models \forall y \, \psi[s(x \mid b_s)]$。情形$\exists y \, \psi$的情况则是“对某个$a$”。
:::

::: lean thm:fol-substitution
:::

证明在一处使用了假设：$b_{s(y \mid a)} = b_s$需要$y \notin \operatorname{var}(t)$。在捕获的例子中，$t = y$，而$t$的值随$a$变化，这正是失败的原因。

::: corollary cor:fol-instance (实例)
如果$t$可代入$x$于$\varphi$中，则$\forall x \, \varphi \to \varphi[t/x]$和$\varphi[t/x] \to \exists x \, \varphi$成立。
:::

::: proof
设 $\mathfrak{A} \models \forall x \, \varphi[s]$。则对每个 $a$，有 $\mathfrak{A} \models \varphi[s(x \mid a)]$，特别地，对 $a = t^{\mathfrak{A}}[s]$成立。由 @thm:fol-substitution可知，这即是 $\mathfrak{A} \models \varphi[t/x][s]$。对于第二个公式，若 $\mathfrak{A} \models \varphi[t/x][s]$，则 $\mathfrak{A} \models \varphi[s(x \mid t^{\mathfrak{A}}[s])]$，因此 $t^{\mathfrak{A}}[s]$是 $\exists x \, \varphi$的一个证明。
:::

所以$\forall x \, R(x) \to R(c)$成立。没有这个前提假设，推论就不成立：$\forall x \, \exists y \, (x < y) \to \exists y \, (y < y)$，情况$t = y$在$\varphi = \exists y \, (x < y)$中，前提为真，结论为假，见$(\mathbb{N}, <)$。

## 重命名绑定变量

一个公式的含义并不依赖于其绑定变量的名称。当$t$不可代入时，将$t$代入$x$，我们首先进行变量重命名。

::: proposition prop:fol-renaming (重命名绑定变量)
设$y$为一个不在$\varphi$中出现的变量。则$\forall x \, \varphi$与$\forall y \, \varphi[y/x]$逻辑等价，且$\exists x \, \varphi$与$\exists y \, \varphi[y/x]$逻辑等价。
:::

::: proof
变量$y$不出现在$\varphi$中，因此$\varphi$中的量词不束缚$y$，且$y$可代入$x$于$\varphi$中。对每一个$a$，代入引理表明$\mathfrak{A} \models \varphi[y/x][s(y \mid a)]$当且仅当$\mathfrak{A} \models \varphi[s(y \mid a)(x \mid a)]$。赋值$s(y \mid a)(x \mid a)$和$s(x \mid a)$在$\operatorname{FV}(\varphi)$上一致，因为$y \notin \operatorname{FV}(\varphi)$。所以，由@thm:fol-coincidence可知，$\mathfrak{A} \models \varphi[y/x][s(y \mid a)]$成立当且仅当$\mathfrak{A} \models \varphi[s(x \mid a)]$。在两边同时取“对每个$a$”或“存在某个$a$”。
:::

重命名也适用于公式内部，因为当一个公式的部分被其等价部分替代时，逻辑等价性得以保持。

::: lemma lem:fol-replacement (替换)
设$\psi$与$\psi'$逻辑等价，且$\varphi'$是将子公式$\psi$在$\varphi$中的一个出现处替换为$\psi'$所得的结果。则$\varphi$与$\varphi'$逻辑等价。
:::

::: proof
由$\varphi$进行归纳，如同@prop:plf-replacement所示。若该出现是$\varphi$本身，则该命题即为假设。否则，该出现位于$\varphi$的一部分中，归纳假设说明该部分及其替换在相同的结构和赋值下成立。然后，由@def:fol-satisfaction中关于外层联结词或量词的条款可知，$\varphi$和$\varphi'$也成立。对于量词，该假设在每一个赋值$s(x \mid a)$下均被使用，这就是为何逻辑等价性被定义为对所有赋值而非仅对句子成立的原因。
:::

利用@prop:fol-renaming和@lem:fol-replacement，每个公式在逻辑上等价于一个没有变量同时自由且被束缚的公式，且每个量词绑定不同的变量。对于给定的项$t$，我们可以将$\varphi$中出现在$t$内的每个被束缚变量更名成一个新的变量。在结果中，$t$可代入每个变量。

## 程序代入

该程序在一次遍历中完成代入和变量重命名。当遇到量词$\forall y$或$\exists y$，其作用域内存在自由$x$时，它会检查$y$是否是$t$的变量；若是，则在继续之前将$y$重命名为一个新的变量$z$。

::: algorithm alg:fol-substitute (代入与重命名)
一个公式$\varphi$，一个变量$x$，一个项$t$。输出：在将每个会捕获$t$中变量的约束变量重命名后得到的公式$\varphi[t/x]$。

1. 如果$\varphi$是原子的，则将其术语中的$x$替换为$t$。
2. 如果$\varphi$是$\neg \psi$或$(\psi \circ \chi)$，将它代入$\psi$和$\chi$。
3. 如果$\varphi$是$Q y \, \psi$对于量词$Q$，且$y = x$或$x \notin \operatorname{FV}(\psi)$，则返回$\varphi$
4. 若$y \in \operatorname{var}(t)$，选取一个不在$\operatorname{var}(t)$中、不在$\psi$中且不为$x$的变量$z$；设$\psi \gets \psi[z/y]$和$y \gets z$。
5. 返回 $Q y \, \psi'$，其中 $\psi'$是算法在 $\psi$、$x$ 和 $t$ 上的结果。
:::

```go file=examples/F2/fol/subst.go region=subst
switch {
case f.Kind == Atom || f.Kind == Eq || f.Kind == Bot:
    return SubstNaive(f, x, t)
case f.Kind == Not:
    return Neg(Subst(f.A, x, t))
case f.Kind.IsBinary():
    return Binary(f.Kind, Subst(f.A, x, t), Subst(f.B, x, t))
}
y, body := f.Var, f.A // f is ∀y body or ∃y body
if y == x || !body.IsFree(x) {
    return f // no free occurrence of x: nothing to replace
}
if slices.Contains(t.Vars(), y) { // y would capture a variable of t
    z := Fresh(append(append(t.Vars(), body.Vars()...), x))
    body = Subst(body, y, V(z)) // rename the bound variable y to z
    y = z
}
return &Formula{Kind: f.Kind, Var: y, A: Subst(body, x, t)}
```

第4步中，$z$不出现在$\psi$里，因此$\psi[z/y]$如@prop:fol-renaming所示是重命名。且$z$不是$t$的变量，所以新的量词无法捕获$t$。在$\exists y \, (x < y)$与$t = y$上，函数`Subst`返回$\exists z \, (y < z)$，而从未重命名的朴素函数`SubstNaive`返回$\exists y \, (y < y)$。

::: check chk:fol-substitution
1. 依定义计算 $(\forall x \, R(x, y) \wedge \exists y \, R(y, x))[f(x)/y]$。$f(x)$能否代入$y$在此公式中？
2. $f(z)$能否代入$\forall y \, (R(x, y) \to \exists z \, R(z, x))$中的$x$？
3. 找出一个公式$\varphi$和一个项$t$，使得$\exists x \, \varphi \to \varphi[t/x]$不成立，尽管$t$可代入$\varphi$中的$x$。
:::
