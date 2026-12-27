---
title: 真值赋值
---

到目前为止，公式只是一个没有意义的字符串。当我们为每个变量赋予真值时，公式才获得意义。此时，每个公式也会得到一个真值，其计算方式与F1中的真值表一致。在本书中，真值用数字表示：1代表真，0代表假，取代了F1中的T和F；使用数字使规则更简洁。

## 赋值及其扩展

::: definition def:plf-truth-assignment (真值赋值)
一个**真值赋值**是将一个命题变量集合映射到 $\{0, 1\}$ 的函数 $v$。当 $v$ 的定义域包含 $\operatorname{var}(\varphi)$ 时，我们说 $v$ 是 $\varphi$ 的一个赋值。
:::

::: lean def:plf-truth-assignment
:::

连词的规则是第一章F1的真值表，写成作用于$\{0, 1\}$的函数：
$$ \neg a = 1 - a, \quad a \wedge b = \min(a, b), \quad a \vee b = \max(a, b), \quad (a \to b) = \max(1 - a, b), \quad (a \leftrightarrow b) = \begin{cases} 1 & a = b \\ 0 & a \neq b. \end{cases} $$ {#eq:plf-truth-functions}
例如，$a \to b$仅当$a = 1$和$b = 0$时为0，如图F1所示。

::: theorem thm:plf-valuation-extension (赋值的扩展)
设 $v$ 是所有变量上的一个真值赋值。存在唯一一个从公式到 $\{0, 1\}$ 的函数 $\overline{v}$，使得对每个变量 $p$、$\overline{v}(\bot) = 0$、$\overline{v}(\neg \psi) = 1 - \overline{v}(\psi)$ 和 $\overline{v}((\psi \circ \chi)) = \overline{v}(\psi) \circ \overline{v}(\chi)$，其函数为 @eq:plf-truth-functions，满足 $\overline{v}(p) = v(p)$。
:::

::: proof
这是@thm:plf-recursion-formulas与$X = \{0, 1\}$、$a(p) = v(p)$、$a(\bot) = 0$、$g_\neg(x) = 1 - x$和$g_\circ$，是$\circ$在@eq:plf-truth-functions中的函数。
:::

::: lean thm:plf-valuation-extension
:::

$\overline{v}(\varphi)$是$\varphi$在$v$下的*值*。当$\overline{v}(\varphi) = 1$时，我们说$v$满足$\varphi$。值从叶节点向上流动，如@fig:plf-valuation-flow所示。

::: figure fig:plf-valuation-flow {fig=f2-plf-valuation-flow width=0.5}
$((p \wedge q) \to \neg r)$的树的各节点在$p = q = r = 1$下的取值。各值从叶节点向上传递。根节点得到$1 \to 0 = 0$。
:::

## 值取决于公式的变量。

真值赋值给每个变量一个值，但$\varphi$的值只用到出现在$\varphi$中的那些变量。这就是真值表只列出这些变量的原因。

::: proposition prop:plf-coincidence (一致性)
设$v$和$w$是在$\operatorname{var}(\varphi)$上取值相同的真值赋值，则$\overline{v}(\varphi) = \overline{w}(\varphi)$。
:::

::: proof
由$\varphi$进行归纳，我们同时证明对所有$v$和$w$成立。若$\varphi$是变量$p$，则$p \in \operatorname{var}(\varphi)$，因此$\overline{v}(p) = v(p) = w(p) = \overline{w}(p)$。若$\varphi = \bot$，则两个值均为0。若$\varphi = \neg \psi$，则$\operatorname{var}(\psi) = \operatorname{var}(\varphi)$，因此$v$和$w$在$\operatorname{var}(\psi)$上一致，且由假设得$\overline{v}(\psi) = \overline{w}(\psi)$；所以$\overline{v}(\varphi) = 1 - \overline{v}(\psi) = \overline{w}(\varphi)$。若$\varphi = (\psi \circ \chi)$，则$v$和$w$在$\operatorname{var}(\psi)$和$\operatorname{var}(\chi)$上一致，因为二者都是$\operatorname{var}(\varphi)$的子集。由假设可知$\psi$与$\chi$的值相等，因而$\varphi$也相等。
:::

::: lean prop:plf-coincidence
:::

因此，我们可以说在定义域包含$\operatorname{var}(\varphi)$的赋值下，$\varphi$的值是确定的。将其任意扩展到所有变量；由@prop:plf-coincidence可知，该值不依赖于扩展方式的选择。

## 计算数值与表格

$\overline{v}$的定义是一个递归，它的计算也是一个递归。

::: algorithm alg:plf-eval (一个公式的值)
1. 设$\varphi$为一个公式，由其树表示，$v$为$\varphi$的一个赋值。
2. 如果$\varphi$是变量$p$：返回$v(p)$
3. 如果 $\varphi$ 是 $\bot$：返回 0
4. 如果$\varphi$是$\neg \psi$：计算$a$，求$\psi$的值，并返回$1 - a$
5. 如果$\varphi$是$(\psi \circ \chi)$：计算$a$的值和$\psi$的值，以及$b$的值和$\chi$的值，返回$a \circ b$由@eq:plf-truth-functions得出。
:::

树的每个节点仅访问一次，因此时间与$\varphi$的长度成线性关系。这里给出了包 examples/F2/formula 中的方法`Eval`。类型`Assignment`将变量名称映射为 0 或 1。

```go file=examples/F2/formula/eval.go region=eval
switch f.Kind {
case Var:
    return v[f.Name]
case Bot:
    return 0
case Not:
    return 1 - f.A.Eval(v)
}
a, b := f.A.Eval(v), f.B.Eval(v)
switch f.Kind {
case And:
    return min(a, b)
case Or:
    return max(a, b)
case Imp:
    return max(1-a, b)
}
if a == b { // Iff
    return 1
}
return 0
```

F1（@alg:truth-table）的真值表现在是 $\operatorname{var}(\varphi)$ 的所有赋值对应的 $\overline{v}(\varphi)$ 值的列表。

::: algorithm alg:plf-truth-table (一个公式的真值表)
1. 设$p_1, \dots, p_n$为$\varphi$中变量的出现顺序。
2. 对于$r = 0, 1, \dots, 2^n - 1$
3. | $i = 1, \dots, n$：若 $r$ 的第 $i$ 位（从左数起的 $n$ 位中）为 1，则取 $v(p_i) = 0$；若为 0，则取 $v(p_i) = 1$
4. |通过@alg:plf-eval计算$\overline{v}(\varphi)$，并打印行$v(p_1), \dots, v(p_n), \overline{v}(\varphi)$
:::

第一行给每个变量赋值为1，如同F1表所示。在Go包中，循环为：

```go file=examples/F2/formula/eval.go region=table
for r := 0; r < 1<<n; r++ {
    v := Assignment{}
    row := make([]int, 0, n+1)
    for i, x := range vars {
        v[x] = 1 - (r>>(n-1-i))&1
        row = append(row, v[x])
    }
    t.Rows = append(t.Rows, append(row, f.Eval(v)))
}
```

表中有$2^n$行，每行用时与$\varphi$的长度$\ell$成线性关系，所以整张表用时为$2^n \ell$阶。@sec:plf-counting还会回到这一花费。

::: example ex:plf-table (从树上读出的一张表)
对于$\varphi = ((p \wedge q) \to \neg r)$，变量是$p$、$q$和$r$，表格如@fig:plf-opening所示。当$p \wedge q$为1且$\neg r$为0时，值恰好为0，即当$p = q = r = 1$时。因此，表格的第一行是0，其余七行都是1。
:::

::: check chk:plf-valuations
1. 设 $v(p) = 1$、$v(q) = 0$ 和 $v(r) = 0$。对 $\varphi = ((p \to q) \to (\neg p \vee r))$，逐节点计算 $\overline{v}(\varphi)$。
2. $(p_1 \wedge p_2) \vee (p_3 \to p_1)$的真值表有多少行？
3. 设$v(p) = 1$和$w(p) = 0$，且两者均使$q$的值为1。求一个包含$\overline{v}(\varphi) \neq \overline{w}(\varphi)$的公式$\varphi$，以及一个包含$\overline{v}(\varphi) = \overline{w}(\varphi)$的公式$p$。
:::
