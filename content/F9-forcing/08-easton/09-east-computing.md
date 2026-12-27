---
title: 计算
---

给程序一个计划 $E$ 和两个索引 $\alpha$ 与 $\beta$。它会返回模型 $M[G]$ 中 @thm:east-easton 的索引 $\aleph_\alpha^{\aleph_\beta}$。如果计划违反了规则，程序将拒绝该计划并指出错误。为此我们需要所有幂的规则 $\kappa^\lambda$，而不仅限于 $2^\lambda$。SCH 提供了这样的规则，且只需要 $2^\lambda$ 的值。

::: proposition prop:east-powers (所有在SCH之下的幂)
设SCH成立，且$\kappa$和$\lambda$为无穷基数。

1. 如果 $\kappa \le 2^\lambda$，那么 $\kappa^\lambda = 2^\lambda$。
2. 如果$2^\lambda < \kappa$和$\lambda < \operatorname{cf}(\kappa)$，那么$\kappa^\lambda = \kappa$。
3. 如果$2^\lambda < \kappa$和$\operatorname{cf}(\kappa) \le \lambda$，那么$\kappa^\lambda = \kappa^+$。
4. 设$\kappa$是奇异的且$\rho = 2^{<\kappa}$。若$2^\mu = \rho$对某个$\mu < \kappa$成立，则$2^\kappa = \rho$。否则，则$2^\kappa = \rho^+$。
:::

::: proof
*第一部分.* $2^\lambda \le \kappa^\lambda \le (2^\lambda)^\lambda = 2^\lambda$.

*第二、三部分。* 我们固定 $\lambda$，并对 $\kappa > 2^\lambda$进行归纳。首先设 $\kappa = \nu^+$。则有 $\nu \ge 2^\lambda$，且由第一部分或由归纳法得 $\nu^\lambda \le \nu^+ = \kappa$。Hausdorff 公式（@thm:cof-hausdorff）给出 $\kappa^\lambda = \kappa \cdot \nu^\lambda = \kappa$。这就是第二部分，因为 $\kappa$是正则的且 $\lambda < \kappa$。

现在设$\kappa$为极限基数。对每个基数$\nu < \kappa$，我们有$\nu^\lambda < \kappa$，由第1部分或归纳法可得。若$\lambda < \operatorname{cf}(\kappa)$，则从$\lambda$到$\kappa$的每个函数都是有界的。因此$\kappa^\lambda$至多是所有$\alpha < \kappa$对应的$|\alpha|^\lambda$之和，而这个和至多为$\kappa \cdot \kappa = \kappa$。

设$\theta = \operatorname{cf}(\kappa) \le \lambda$。则$\kappa$是奇异的。设$\kappa$为对$i < \theta$的无穷基数$\kappa_i < \kappa$的上确界。由柯尼希定理（@thm:cof-konig）可得$\kappa = \sum_{i < \theta} \kappa_i < \prod_{i < \theta} \kappa_i^+$。基数$\nu_i = \kappa_i^+$小于$\kappa$，幂$\nu_i^\lambda$亦如此。因此
$$ \kappa^\lambda \le \Bigl( \prod_{i < \theta} \nu_i \Bigr)^\lambda = \prod_{i < \theta} \nu_i^\lambda \le \kappa^\theta \le \kappa^\lambda . $$
因此 $\kappa^\lambda = \kappa^\theta$。我们有 $2^\theta \le 2^\lambda < \kappa$，且 SCH 给出 $\kappa^\theta = \kappa^+$。

*第四部分.* 设 $\theta = \operatorname{cf}(\kappa)$。由 @eq:east-singular-power可知 $2^\kappa = \rho^\theta$。在第一种情形下，取 $\mu < \kappa$，其中 $\mu \ge \theta$且 $2^\mu = \rho$。则 $\rho^\theta = 2^{\mu \cdot \theta} = \rho$。在第二种情形下，有 $\operatorname{cf}(\rho) = \theta$且 $2^\theta < \rho$。第3部分对 $\rho$给出 $\rho^\theta = \rho^+$。
:::

在SCH（选择公理的某种形式）下，函数$\kappa \mapsto 2^\kappa$在正则基数上决定了所有幂。第四部分与@prop:east-singular一致，并表明该规则仅需SCH即可成立。

## 计算器

该程序处理的是序数，而非基数。它处理的序数形式为$\alpha < \omega_\omega$
$$ \alpha = \omega_k \cdot c_{k + 1} + \dots + \omega_1 \cdot c_2 + \omega \cdot c_1 + c_0 $$ {#eq:east-index}
用自然数$c_i$。它保持列表$(c_0, c_1, \dots, c_{k + 1})$。两个这样的序数在最后不同的位置进行比较。如果$c_0 > 0$，则$\aleph_\alpha$是一个后继基数且正则。如果$c_0 = 0$且$\alpha > 0$，则末项决定紧致性：$\operatorname{cf}(\alpha) = \omega_j$为最小的$j$，满足$c_{j + 1} > 0$。例如，$\operatorname{cf}(\aleph_{\omega_2 + \omega_1}) = \aleph_1$。

$E$的表格是一组起始值递增的规则列表。规则分为两种类型。

- $2^{\aleph_\alpha} = \aleph_\gamma$给出一个值。
- $2^{\aleph_\alpha} = \aleph_{\alpha + k}$从$\aleph_\delta$开始，以$k \ge 1$为基准，给出所有小于下一个规则起点的正则基数的值。

::: algorithm alg:east-calculator (一个计算阿列夫幂的计算器)
一个表格用于$E$，以及形式为@eq:east-index的索引$\alpha$和$\beta$。输出：索引$\gamma$中包含$\aleph_\alpha^{\aleph_\beta} = \aleph_\gamma$在$M[G]$中的情况，或表格中违反规律的规则。

1. 检验每条规则的第一个值。若该值小于先前的值，或其紧致点不大于它所处的基数，则拒绝该表，并指出该规则。
2. 求 $\pi$ 与 $2^{\aleph_\beta} = \aleph_\pi$。
   1. 若$\aleph_\beta$是正则的，则$\aleph_\pi$为表中的值，或第3部分@thm:east-easton所允许的最小基数。
   2. 若$\aleph_\beta$是奇异的，求$\sigma$使得$\aleph_\sigma$为$2^{\aleph_\delta}$在$\delta < \beta$下的上确界。若$\operatorname{cf}(\aleph_\sigma) > \aleph_\beta$，则$\pi = \sigma$。否则，$\pi = \sigma + 1$。
3. 若$\alpha \le \pi$，则答案为$\pi$。
4. 若$\aleph_\beta < \operatorname{cf}(\aleph_\alpha)$，则回答$\alpha$。否则，回答$\alpha + 1$。
:::

第 1 步已足以处理定义域中的所有基数。在第二类规则中，第一个值是后继基数，后面的值也都是后继基数，所以共尾性定律对它们也成立。第 2 步对正则$\aleph_\beta$给出@thm:east-easton，对奇异基数给出@prop:east-singular。第 3、4 步是@prop:east-powers的前三部分。我们可以使用它们，因为由@prop:east-sch-models，SCH 在$M[G]$中成立。@fig:east-calculator展示了所有决定。

::: figure fig:east-calculator {fig=f9-east-calculator width=0.95}
计算器对$\aleph_\alpha^{\aleph_\beta}$的判断。上题用$2^{\aleph_\beta} = \aleph_\pi$求得$\pi$。下题将其与$\aleph_\alpha$比较。标记路径是模型中用$2^{\aleph_0} = \aleph_3$和$2^{\aleph_1} = \aleph_5$计算$\aleph_\omega^{\aleph_1}$的过程。
:::

对于计划 $E(\aleph_0) = \aleph_\omega$，程序回答“规则 0：cf(aleph_w) 不大于 aleph_0”。以下是第 2 步，其中 $a$代替了 $\beta$。函数 `below`求上确界。

```go file=examples/F9/easton/calculator.go region=two
if a.Regular() {
    return t.regular(a)
}
s := t.below(a) // aleph_s is the supremum of 2^aleph_b for b < a
if a.Less(s.Cof()) {
    return s
}
return s.Plus(1)
```

第3步和第4步是同一个`switch`。

```go file=examples/F9/easton/calculator.go region=power
p := t.Two(b)
switch {
case a.Cmp(p) <= 0: // aleph_a <= 2^aleph_b
    return p
case b.Less(a.Cof()): // aleph_b < cf(aleph_a)
    return a
default:
    return a.Plus(1)
}
```

::: example ex:east-table (五种模型中的幂)
行是某个满足GCH模型中的Easton函数，列是基数$\kappa$。该程序找出$2^\kappa$。

| 东顿函数 | $\aleph_0$ | $\aleph_1$ | $\aleph_3$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ |
|---|---|---|---|---|---|
| 无（GCH） | $\aleph_1$ | $\aleph_2$ | $\aleph_4$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\aleph_0 \mapsto \aleph_3$, $\aleph_1 \mapsto \aleph_5$ | $\aleph_3$ | $\aleph_5$ | $\aleph_5$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\aleph_\alpha \mapsto \aleph_{\alpha + 2}$ | $\aleph_2$ | $\aleph_3$ | $\aleph_5$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 3}$ |
| $\aleph_n \mapsto \aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\aleph_0 \mapsto \aleph_{\omega_1}$ | $\aleph_{\omega_1}$ | $\aleph_{\omega_1 + 1}$ | $\aleph_{\omega_1 + 1}$ | $\aleph_{\omega_1 + 1}$ | $\aleph_{\omega_1 + 1}$ |

第四行中，只需使用$\aleph_0$中的一个规则，因为@thm:east-easton的第三部分在另一个$\aleph_n$处给出相同的值。

在第二行模型中，该程序也使用其他底数找出这些幂：
$$ \aleph_2^{\aleph_0} = \aleph_3, \quad \aleph_4^{\aleph_0} = \aleph_4, \quad \aleph_4^{\aleph_1} = \aleph_5, \quad \aleph_\omega^{\aleph_0} = \aleph_\omega^{\aleph_1} = \aleph_{\omega + 1}, \quad \aleph_{\omega_1}^{\aleph_0} = \aleph_{\omega_1}, \quad \aleph_{\omega_1}^{\aleph_1} = \aleph_{\omega_1 + 1} . $$
前三个值与@ex:east-powers一致。
:::

程序的测试不仅检验这些数值。对于十一张表格和许多索引对，它检验两条法则：$\kappa^{\operatorname{cf}(\kappa)} > \kappa$和豪斯多夫公式。

该程序无法回答东斯顿模型的问题。如果某些大基数是一致的，那么存在ZFC模型，在这些模型中SCH不成立，而该程序对此类模型无能为力。在这样的模型中，正则基数上的值并不能决定$\aleph_\omega$的幂，且此类表格不足以提供相关信息。

::: check chk:east-computing
1. 依照模型中$\aleph_3^{\aleph_\omega}$的步骤，进行$\aleph_n \mapsto \aleph_{\omega + 1}$。
2. 求$\aleph_{\omega_1 \cdot 2 + \omega}$和$\aleph_{\omega_3}$的紧致性。
3. 表格列出了从$\aleph_0$到$2^{\aleph_4} = \aleph_5$的规则$2^{\aleph_\alpha} = \aleph_{\alpha + 3}$，它违反了哪一条法则？
4. 在GCH下，对于$\alpha \le \omega$，$\aleph_\alpha^{\aleph_0} \ne \aleph_\alpha$是什么？
:::
