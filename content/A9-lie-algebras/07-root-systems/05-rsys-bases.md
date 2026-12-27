---
title: 基
---

一个秩为$\ell$的根系具有比$\ell$更多的根。我们寻找$\ell$个这样的根，它们能通过整数系数生成其余的根。

## 定义

::: definition def:rsys-base (基与简单根)
设$\Phi$是$E$中的根系。子集$\Delta \subseteq \Phi$是根系$\Phi$的一个**基**，当且仅当它具有以下两个性质。

- (B1) $\Delta$是向量空间$E$的一组基。
- （B2）每一个根都是一个组合 $\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$，其中整数 $k_\alpha$全都 $\geq 0$或全都 $\leq 0$。

$\Delta$的元素称为该基的**简单根**。
:::

::: lean def:rsys-base
:::

由（B1），系数$k_\alpha$是唯一的，且$\Delta$有$\ell$个元素，其中$\ell$是秩。基与基底不同：（B2）要求更多。在$A_2$中，@fig:rsys-a2的根$\alpha$和$\alpha + \beta$是平面的一组基。但$\beta = (\alpha + \beta) - \alpha$的系数有正有负。

::: definition def:rsys-positive (正根与负根)
设$\Delta$是$\Phi$的一个基。若根关于$\Delta$的系数$k_\alpha$全为$\geq 0$，则称它是**正根**；若全为$\leq 0$，则称它为负根。我们把这正、负两组根分别记为$\Phi^+$和$\Phi^-$。
:::

::: lean def:rsys-positive
:::

由于$0 \notin \Phi$，没有根同时属于两个集合。因此$\Phi$是$\Phi^+$与$\Phi^- = -\Phi^+$的不相交并集，且两者各自包含一半的根。

## 镜面之外的向量

怎样找到一个基？思路是选一个方向。如果对每个$\alpha \in \Phi$都有$(\gamma, \alpha) \neq 0$，就称$\gamma \in E$是正则的。对一个正则的$\gamma$，记
$$ \Phi^+(\gamma) = \{\beta \in \Phi : (\beta, \gamma) > 0\} . $$ {#eq:rsys-half}
这样，$\Phi$是$\Phi^+(\gamma)$与$-\Phi^+(\gamma)$（@fig:rsys-regular-vector）的不相交并集。正则向量是存在的。取$E$的一组标准正交基$u_1, \dots, u_\ell$，并对$t \in \mathbb{R}$记$\gamma(t) = u_1 + tu_2 + \dots + t^{\ell - 1}u_\ell$。对每个根$\alpha$，$(\gamma(t), \alpha)$是关于$t$的多项式，而且不为$0$，因为$\alpha$有一个非零坐标。所以它只有有限个零点。在有限个值之外，所有的$t$都给出正则向量。

::: figure fig:rsys-regular-vector {fig=a9-rsys-regular-vector width=0.55}
图$A_2$中的一个正则向量$\gamma$。虚线是镜面，$\gamma$不在任何一条上。阴影半平面包含满足$(v, \gamma) > 0$的向量$v$，其中的三个根是$\Phi^+(\gamma)$。
:::

$\Phi^+(\gamma)$ 的某些元素是其他元素的和。我们称 $\beta \in \Phi^+(\gamma)$ 可分解，如果它能表示为 $\beta = \beta_1 + \beta_2$ 与 $\beta_1, \beta_2 \in \Phi^+(\gamma)$ 的和，否则称为不可分解。设 $\Delta(\gamma)$ 为所有不可分解元素的集合。在 @fig:rsys-regular-vector 中，这些就是半平面的两个外根。

## 钝角

::: lemma lem:rsys-obtuse (简单根之间的夹角是钝角或直角)
设$\alpha \neq \beta$是$\Phi$的基中的两个元素，或是正则向量$\gamma$对应的$\Delta(\gamma)$中的两个元素。则$(\alpha, \beta) \leq 0$。
:::

::: proof
在两种情况下都成立 $\alpha \neq -\beta$。假设 $(\alpha, \beta) > 0$。由 @cor:rsys-difference可知，$\alpha - \beta$是根。在该进制下，这与（B2）矛盾，因为系数 $1$ 和 $-1$ 符号不同。现在设 $\alpha, \beta \in \Delta(\gamma)$。根 $\alpha - \beta$ 和 $\beta - \alpha$ 中有一个位于 $\Phi^+(\gamma)$。若为 $\alpha - \beta$，则 $\alpha = (\alpha - \beta) + \beta$可分解。若为 $\beta - \alpha$，则 $\beta = (\beta - \alpha) + \alpha$可分解。两者均矛盾。
:::

::: lean lem:rsys-obtuse
:::

位于同一个开半空间内的向量若不形成锐角，则它们是线性无关的。这是欧几里得几何的一个事实，无需根系的公理支持。

::: lemma lem:rsys-independent (半空间内的钝向量) {lean="none: a lemma on obtuse vectors in a Euclidean space; Mathlib does not state it"}
设$\gamma \in E$，并设$S \subseteq E$是有限集，对所有$\alpha \in S$有$(\alpha, \gamma) > 0$，对所有不同的$\alpha \neq \beta$属于$S$有$(\alpha, \beta) \leq 0$。则$S$线性无关。
:::

::: proof
设$\sum_{\alpha \in S} c_\alpha\alpha = 0$，其中$c_\alpha$为实数。设$P$是满足$c_\alpha > 0$的$\alpha$的集合，$M$是满足$c_\alpha < 0$的$\alpha$的集合。记
$$ v = \sum_{\alpha \in P} c_\alpha\alpha = \sum_{\beta \in M} (-c_\beta)\beta . $$
然后 $(v, v) = \sum_{\alpha \in P}\sum_{\beta \in M} c_\alpha(-c_\beta)(\alpha, \beta) \leq 0$，因为 $P$ 和 $M$ 没有公共元素。所以 $v = 0$。然后 $0 = (v, \gamma) = \sum_{\alpha \in P} c_\alpha(\alpha, \gamma)$，且这个和中的每一项都是正数。所以 $P$ 是空集。同样地，$M$ 也是空集，且所有 $c_\alpha$ 都是 $0$。
:::

## 基存在

::: theorem thm:rsys-base-exists (由正则向量得到的基) of the regular vectors γ"}
设$\Phi$是$E$中的根系。

1. 若$\gamma \in E$是正则的，则$\Delta(\gamma)$是$\Phi$的一个基，其正根集合为$\Phi^+(\gamma)$。
2. $\Phi$的每一个基都是某个正则$\gamma$的$\Delta(\gamma)$。

特别地，$\Phi$有一个基。
:::

::: proof
1. *$\beta \in \Phi^+(\gamma)$都是$\Delta(\gamma)$中元素的和，允许重复。* 假设这不成立。在所有不具有这一性质的$\Phi^+(\gamma)$的元素中，选取一个$\beta$，使其$(\beta, \gamma)$最小。那么$\beta \notin \Delta(\gamma)$，所以$\beta = \beta_1 + \beta_2$，其中$\beta_1, \beta_2 \in \Phi^+(\gamma)$。$(\beta_1, \gamma)$和$(\beta_2, \gamma)$都是正数，且它们的和为$(\beta, \gamma)$，所以它们都小于$(\beta, \gamma)$。由$\beta$的选取可知，$\beta_1$和$\beta_2$都是$\Delta(\gamma)$中元素的和，$\beta$也是如此。这就导致矛盾。

*$\Delta(\gamma)$是一个基。* 由@lem:rsys-obtuse和@lem:rsys-independent可知，$\Delta(\gamma)$线性无关。每个根要么在$\Phi^+(\gamma)$中，要么在$-\Phi^+(\gamma)$中。所以根据第一步，它是$\Delta(\gamma)$中元素以整数为系数的线性组合，这些系数全为$\geq 0$或全为$\leq 0$。这就是（B2）。由（R1）知，根张成$E$，所以$\Delta(\gamma)$张成$E$，从而（B1）成立。$\Phi^+(\gamma)$中的元素对$\Delta(\gamma)$为正，$-\Phi^+(\gamma)$中的元素为负。所以$\Phi^+(\gamma)$是正根的集合。

2. 设$\Delta$是一个基，其正根为$\Phi^+$。因为$\Delta$是$E$的一组基，所以线性映射$E \to \mathbb{R}^\ell$，$v \mapsto ((v, \alpha))_{\alpha \in \Delta}$，是单射：与一组基正交的向量是$0$。两边维数相等，所以它是双射。因此存在$\gamma \in E$，使得对所有$\alpha \in \Delta$都有$(\gamma, \alpha) = 1$。对根$\beta = \sum k_\alpha\alpha$，我们得到$(\beta, \gamma) = \sum k_\alpha$。当$\beta \in \Phi^+$时，它是正整数；当$\beta \in \Phi^-$时，它是负整数。所以$\gamma$是正则的，并且$\Phi^+(\gamma) = \Phi^+$。

设$\alpha \in \Delta$。若$\alpha = \beta_1 + \beta_2$，其中$\beta_1, \beta_2 \in \Phi^+(\gamma)$，则$1 = (\alpha, \gamma) = (\beta_1, \gamma) + (\beta_2, \gamma) \geq 2$，矛盾。所以$\alpha \in \Delta(\gamma)$，并且$\Delta \subseteq \Delta(\gamma)$。由第1部分可知，这两个集合都是$\Phi$的基，所以它们都有$\ell$个元素。因此$\Delta = \Delta(\gamma)$。
:::

证明在@lem:rsys-obtuse中用到了（R4）：在那里，两根之差必须是根。（R2）也在同一处用到，通过@prop:rsys-pairs起作用。（R3）用到了两次：它给出$-\alpha \in \Phi$，并且在@cor:rsys-difference的证明中用到。（R1）的张成条件给出（B1）。

第二部分有一个有用的推论。一个基$\Delta$由那些不是两个正根之和的正根组成。所以$\Phi^+$决定$\Delta$，而按定义，$\Delta$决定$\Phi^+$。

## 求一个基

::: algorithm alg:rsys-positive (正则向量的正根)
输入：根，以及一个向量$\gamma$。输出：$\Phi^+(\gamma)$，或提示“$\gamma$不是正则的”。

1. 对每个根$\beta$，计算$(\beta, \gamma)$。如果这个数是$0$，就停止并给出提示。
2. 返回满足$(\beta, \gamma) > 0$的根。
:::

::: algorithm alg:rsys-simple (单根)
输入：集合$\Phi^+(\gamma)$。输出：基$\Delta(\gamma)$。

1. 列出$\Phi^+(\gamma)$中两个元素的所有和$\beta_1 + \beta_2$。
2. 返回$\Phi^+(\gamma)$中不是这些和的元素。
:::

第二个算法就是$\Delta(\gamma)$的定义，而@thm:rsys-base-exists说明结果是基。在程序清单中，`pos`保存正根。

```go file=examples/A9/rootsys/rootsys.go region=simple
sum := map[string]bool{}
for _, a := range pos {
    for _, b := range pos {
        sum[a.plus(b, one).key()] = true
    }
}
for _, b := range pos {
    if !sum[b.key()] {
        simple = append(simple, b)
    }
}
```

::: example ex:rsys-b2-base ($B_2$的一个基)
取$\gamma = (2, 1)$以及根$\pm\varepsilon_1$、$\pm\varepsilon_2$、$\pm\varepsilon_1 \pm \varepsilon_2$。正根为$\varepsilon_1$、$\varepsilon_2$、$\varepsilon_1 + \varepsilon_2$和$\varepsilon_1 - \varepsilon_2$，值依次为$2, 1, 3, 1$。这里$\varepsilon_1 = (\varepsilon_1 - \varepsilon_2) + \varepsilon_2$和$\varepsilon_1 + \varepsilon_2$是和。所以基为$\alpha_1 = \varepsilon_1 - \varepsilon_2$、$\alpha_2 = \varepsilon_2$，夹角为$135^\circ$。正根为$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$和$\alpha_1 + 2\alpha_2$。
:::

::: example ex:rsys-g2-base ($G_2$的一个基)
取@ex:rsys-g2-coordinates的十二个根以及$\gamma = (4, -1, -3)$。没有根与$\gamma$正交，所以$\gamma$是正则的。下表按值列出正根。

| $(\beta, \gamma)$ | $\beta$ | 两个正根之和 |
| --- | --- | --- |
| $2$ | $a = \varepsilon_2 - \varepsilon_3$ | 否 |
| $3$ | $b = \varepsilon_1 - 2\varepsilon_2 + \varepsilon_3$ | 否 |
| $5$ | $\varepsilon_1 - \varepsilon_2$ | $a + b$ |
| $7$ | $\varepsilon_1 - \varepsilon_3$ | $(a + b) + a$ |
| $9$ | $\varepsilon_1 + \varepsilon_2 - 2\varepsilon_3$ | $(2a + b) + a$ |
| $12$ | $2\varepsilon_1 - \varepsilon_2 - \varepsilon_3$ | $(3a + b) + b$ |

最小值是$2$，所以一个和的值至少是$4$，因此$a$和$b$不是和。其余四个是和，所以基为$\{a, b\}$，其中$a$短，$b$长。
:::

::: check chk:rsys-bases
1. 在$A_2$中，以@fig:rsys-a2的根，列出所有包含$\alpha$的基。
2. $\gamma = (1, 1)$对$B_2$是正则的吗？对$A_1 \times A_1$（根为$\pm\varepsilon_1$、$\pm\varepsilon_2$）是正则的吗？
3. 设$\Delta$是$\Phi$的一个基。证明$-\Delta$也是基，并求它的正根。
:::
