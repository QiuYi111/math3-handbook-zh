---
title: 可靠性
---

自然演绎的每条规则都是按照真值表选定的。本节把这个说法变成一个定理，并用它证明某些公式不可推出。

## 可靠性定理

与第3章一样，推导把$\neg \varphi$读作$\varphi \to \bot$，把$\varphi \leftrightarrow \psi$读作$(\varphi \to \psi) \wedge (\psi \to \varphi)$。由于$\max(1 - a, 0) = 1 - a$，这两种形式在每个赋值下的值相同。所以这种读法不改变值，我们可以只处理连接词$\wedge$、$\vee$、$\to$和常元$\bot$。

::: theorem thm:psc-soundness (可靠性)
对每个公式集$\Gamma$和每个公式$\varphi$：若$\Gamma \vdash \varphi$，则$\Gamma \models \varphi$。
:::

**可靠性定理**是说：从真假设出发的推导永远不会得出假结论。它的证明需要一个更强的断言，针对每个推导及其所有开放假设。一个推导的开放假设可能从前提到结论发生变化，归纳时必须顺着这些假设走。

::: proof
设一个推导$D$的结论为$\varphi$，开放假设集为$A$，用$P(D)$表示：每个使$A$中所有对里的公式为真的真赋值$v$，都使$\varphi$为真。我们对每个$D$按推导的结构归纳证明$P(D)$（@lem:pnd-induction-derivations）。由此得到该定理：若$D$从$\Gamma$推出$\varphi$，则$A$中的公式都在$\Gamma$中，所以每个使$\Gamma$为真的$v$都使这些公式为真，从而$\overline{v}(\varphi) = 1$。

只有一个节点的推导$\varphi$满足$A = \{(\varphi, n)\}$，且$P$成立。现在设$D$以一条规则结束，设$D_1, \dots, D_k$是它的前提在开放假设$A_1, \dots, A_k$下的推导，并假设对每个$D_i$都有$P$成立。固定一个使$A$中公式为真的赋值$v$。对每条不消去任何假设的规则使用，$A_i \subseteq A$，因此$v$使$A_i$中的公式为真，该前提在$v$下为真。下面逐一检查各条规则。

1. ${\wedge}\mathrm{I}$、${\wedge}\mathrm{E}$、${\vee}\mathrm{I}$和${\to}\mathrm{E}$都不消去假设。它们的前提在$v$下为真，由真值表可得结论：当$a = b = 1$时$\min(a, b) = 1$；当$\min(a, b) = 1$时$a = 1$；当$a = 1$时$\max(a, b) = 1$；当$a = 1$且$\max(1 - a, b) = 1$时$b = 1$。
2. ${\bot}\mathrm{E}$。它的前提$\bot$会在$v$下为真，这是不可能的。所以没有$v$能使$A$中的公式为真，因此$P(D)$成立。
3. ${\to}\mathrm{I}^n$，结论为$\varphi \to \psi$。若$\overline{v}(\varphi) = 0$，则$\overline{v}(\varphi \to \psi) = 1$。若$\overline{v}(\varphi) = 1$，则$v$使$A_1$中的公式为真，因为$A_1 \subseteq A \cup \{(\varphi, n)\}$。由$P(D_1)$，有$\overline{v}(\psi) = 1$，所以$\overline{v}(\varphi \to \psi) = 1$。
4. ${\vee}\mathrm{E}^{m, n}$，前提为$\varphi \vee \psi$、$\chi$和$\chi$。第一个前提不消去假设，所以$\overline{v}(\varphi \vee \psi) = 1$。设$\overline{v}(\varphi) = 1$。那么$v$使$A_2 \subseteq A \cup \{(\varphi, m)\}$中的公式为真，且$P(D_2)$给出$\overline{v}(\chi) = 1$。情形$\overline{v}(\psi) = 1$以同样的方式使用$D_3$。
5. $\mathrm{RAA}^n$，结论为$\varphi$。若$\overline{v}(\varphi) = 0$，则$\overline{v}(\neg \varphi) = 1$，且$v$使$A_1 \subseteq A \cup \{(\neg \varphi, n)\}$中的公式为真。由$P(D_1)$，有$\overline{v}(\bot) = 1$，这是不可能的。所以$\overline{v}(\varphi) = 1$。

所以每种情形下都有$P(D)$成立。
:::

::: lean thm:psc-soundness
:::

${\to}\mathrm{I}$的情形说明了为什么断言必须提到开放假设，而不能只提$\Gamma$。在推导内部，前提$\psi$依赖于额外假设$\varphi$，并且在$v$下未必为真。归纳从叶节点出发，沿着假设一直跟到消去它的那条规则。

## 证明一个公式不可导出

可靠性把“关于所有推导”的问题转化为“关于一个赋值”的问题。要证明$\Gamma \nvdash \varphi$，我们不能列出所有推导，因为这样的推导有无穷多个。但如果找到一个赋值$v$，它满足$\Gamma$且使$\varphi$取值为$0$，那么有$\Gamma \not\models \varphi$，由可靠性可得$\Gamma \nvdash \varphi$。这样的$v$称为*反模型*。

::: example ex:psc-converse (逆命题无法推导出。)
$p$ 是否能由 $p \to q$ 和 $q$ 推导得出？用英文来说，这一步是“如果下雨，街道会湿；街道是湿的；所以下雨了”，这是不成立的。赋值 $v(p) = 0$、$v(q) = 1$ 使 $p \to q$ 和 $q$ 取值为 $1$，使 $p$ 取值为 $0$。因此得到 $p \to q, q \not\models p$，由一致性可得 $p \to q, q \nvdash p$。@fig:psc-countermodel 展示了表格，第三行是反例模型。
:::

::: figure fig:psc-countermodel {fig=f2-psc-countermodel width=0.7}
表列出两个前提$p \to q$和$q$及结论$p$。在前提都取值为$1$的行中，要使结论成立，结论必须取值为$1$。标记的行$p = 0$、$q = 1$打破了这一点。它是一个反模型，由可靠性可知，不存在从$p \to q$和$q$到$p$的推导。
:::

同样的方法证明，第3章的规则在无假设的情况下不能推出$\bot$：每个赋值都使$\bot$取值为$0$。反模型是“不可推导”的一个简短证明，正如推导是“可推导”的证明。程序通过搜索来寻找反模型。它使用第2章的工具来询问$\Gamma \cup \{\neg \varphi\}$是否可满足（@prop:plf-consequence-unsat）。

::: algorithm alg:psc-countermodel (寻找一个反例模型)
输入：一个有限的公式集合$\Gamma$和一个公式$\varphi$。输出：一个满足$\Gamma$且使$\overline{v}(\varphi) = 0$成立的赋值$v$，或回答$\Gamma \models \varphi$。

1. $C \gets$每个$\Gamma$和$\neg \varphi$公式的塔西廷变换子句，所用新变量在各个公式间互不相同
2. 对$C$运行 DPLL；如果它报告$C$不可满足，则返回“$\Gamma \models \varphi$”
3. 否则，返回满足赋值在$\Gamma$和$\varphi$的变量上的取值
:::

塔西廷变换保持可满足性（@prop:bool-tseitin），并且不同公式的子句只共享这些公式本身的变量。因此，$C$可满足当且仅当$\Gamma \cup \{\neg \varphi\}$可满足。程序包 examples/F2/sat 用第2章的函数`Tseitin`和`DPLL`实现该算法：

```go file=examples/F2/sat/countermodel.go region=countermodel
var vs Vars
var c CNF
for _, g := range gamma {
    c = append(c, Tseitin(g, &vs)...)
}
c = append(c, Tseitin(formula.Neg(phi), &vs)...)
v, ok := DPLL(c, len(vs.Names), &Stats{})
if !ok {
    return nil, false // Γ ∪ {¬φ} is unsatisfiable, so Γ ⊨ φ
}
a := formula.Assignment{}
for k, name := range vs.Names {
    if name[0] != '_' { // skip the new variables of the Tseitin transformation
        a[name] = v[k+1]
    }
}
return a, true
```

包的测试在《第1章》中F1的重言式上运行`Countermodel`，发现无反例；在随机配对$\Gamma$、$\varphi$上，其结果与真值表一致。当它返回“$\Gamma \models \varphi$”时，@sec:psc-completeness表明存在一个推导过程。该程序不构建该推导过程。

## 一个包含三个值的表格

第三章曾称：皮尔士定律的每个推导都用到 RAA（@prop:pnd-peirce），且$p \vee \neg p$没有直觉主义推导。仅用取值$0$和$1$的可靠性无法说明这一点，因为这些公式是重言式。我们改变取值。取三个值$0 < \tfrac{1}{2} < 1$，并在其上定义函数：
$$ a \wedge b = \min(a, b), \qquad a \vee b = \max(a, b), \qquad a \to b = \begin{cases} 1 & \text{if } a \leq b, \\ b & \text{if } a > b, \end{cases} \qquad \bot = 0. $$
在$0$和$1$上，这些就是第1章的真值表。用$\neg a = a \to 0$可得$\neg 0 = 1$和$\neg \tfrac{1}{2} = \neg 1 = 0$。三值赋值$w$给每个变量赋予三个值之一，并按@thm:plf-valuation-extension中的方式通过上述函数扩充到所有公式。我们用$\overline{w}(\varphi)$表示$\varphi$的值。

::: proposition prop:psc-peirce-not-intuitionistic (三个值与直觉主义逻辑)
设$D$是一个以$\varphi$为结论、$A$为开放假设的直觉主义推导。对每个三值赋值$w$，有$\overline{w}(\varphi) \geq \min \{\overline{w}(\chi) : (\chi, n) \in A\}$，其中空集的最小值取为$1$。特别地，若$\vdash_{\mathrm{i}} \varphi$，则对每个$w$都有$\overline{w}(\varphi) = 1$。所以没有
$$ p \vee \neg p, \qquad \neg \neg p \to p, \qquad ((p \to q) \to p) \to p $$
无需使用反证法即可导出。
:::

::: proof
三个值有两个事实支撑这个证明。第一，对所有$a$、$b$、$c$：$\min(c, a) \leq b$当且仅当$c \leq (a \to b)$。若$a \leq b$，则两边都成立。若$a > b$，右边即为$c \leq b$，而$\min(c, a) \leq b$成立当且仅当$c \leq b$，因为$a > b$。第二，$\min(c, \max(a, b)) = \max(\min(c, a), \min(c, b))$，这与普通数的情形一样。

记$m(A)$为$A$中各公式取值的最小值。我们像证明@thm:psc-soundness那样，对$D$进行归纳来证明$\overline{w}(\varphi) \geq m(A)$。只有一个节点的推导是显然的。对于${\wedge}\mathrm{I}$、${\wedge}\mathrm{E}$和${\vee}\mathrm{I}$，结论由$\min$和$\max$的性质得出。对于${\to}\mathrm{E}$，第一个事实取$c = (a \to b)$给出$\min(a \to b, a) \leq b$。对于${\bot}\mathrm{E}$，有$m(A) \leq \overline{w}(\bot) = 0$，所以$m(A) = 0$。对于${\to}\mathrm{I}^n$，结论为$\varphi \to \psi$：$A_1 \subseteq A \cup \{(\varphi, n)\}$，所以$\min(m(A), \overline{w}(\varphi)) \leq m(A_1) \leq \overline{w}(\psi)$，第一个事实给出$m(A) \leq \overline{w}(\varphi \to \psi)$。对于${\vee}\mathrm{E}$，令$m = m(A)$。则$m \leq \max(\overline{w}(\varphi), \overline{w}(\psi))$，且由另两个前提有$\min(m, \overline{w}(\varphi)) \leq \overline{w}(\chi)$和$\min(m, \overline{w}(\psi)) \leq \overline{w}(\chi)$。第二个事实给出$m = \min(m, \max(\overline{w}(\varphi), \overline{w}(\psi))) \leq \overline{w}(\chi)$。

现在令$w(p) = \tfrac{1}{2}$和$w(q) = 0$。则$\overline{w}(p \vee \neg p) = \max(\tfrac{1}{2}, 0) = \tfrac{1}{2}$和$\overline{w}(\neg \neg p \to p) = (1 \to \tfrac{1}{2}) = \tfrac{1}{2}$。对于皮尔士定律，$p \to q = 0$，所以$(p \to q) \to p = 1$，整个公式取值为$1 \to \tfrac{1}{2} = \tfrac{1}{2}$。三个公式的取值都不是$1$。
:::

::: lean prop:psc-peirce-not-intuitionistic
:::

证明恰在规则 RAA 处失效，而且必须失效，因为 RAA 能推出这三个公式。在$\neg \neg p \to p$的推导中，RAA 从由$\neg \neg p$和$\neg p$得到$\bot$的推导推出$p$。在$w(p) = \tfrac{1}{2}$下，假设$\neg p$取值为$0$，所以前提的断言只给出$0 \geq 0$。但结论$p$有一个开放假设$\neg \neg p$，其值为$1$，而$p$的值为$\tfrac{1}{2}$。@fig:psc-three-valued给出了这些计算。三个值构成一个小型 Heyting 代数，该证明对任一 Heyting 代数都成立。对于直觉主义逻辑不能导出的所有公式，Kripke 模型起同样的作用[@vandalen2013]。

::: figure fig:psc-three-valued {fig=f2-psc-three-valued width=0.95}
左：$a \to b$在值$0$、$\tfrac{1}{2}$和$1$上的真值表。四个角上的项是经典真值表。右：@prop:psc-peirce-not-intuitionistic中三个公式在$w(p) = \tfrac{1}{2}$、$w(q) = 0$下的值，从内向外计算。每个公式最终取值为$\tfrac{1}{2}$，而不是$1$。
:::

::: check chk:psc-soundness
1. 找出一个反模型来说明$p \vee q \nvdash p \wedge q$。
2. 在@thm:psc-soundness的证明中，哪个情形用到了“在每个赋值下$\bot$都为假”？
3. 在$w(p) = \tfrac{1}{2}$下计算$\neg \neg (p \vee \neg p)$的值。结果是否与第3章的$\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$一致？
:::
