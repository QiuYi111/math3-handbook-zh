---
title: 类型的解释
---

若给每个自由类型变量赋予一个候选者，则带自由类型变量的类型就被解释为一个候选者。箭头变为候选者之间的箭头，而$\forall X$变为所有候选者的交集。

::: definition def:girsn-interpretation (类型的解释)
一个赋值$\rho$把候选者$\rho X$分配给每个类型变量$X$，而$\rho[X \mapsto R]$是在$\rho$中把$X$映到$R$所得的赋值。类型$A$的解释$[\![A]\!]\rho$按$A$递归定义：
$$ [\![X]\!]\rho = \rho X, \qquad [\![A \to B]\!]\rho = [\![A]\!]\rho \to [\![B]\!]\rho, \qquad [\![\forall X.A]\!]\rho = \bigcap_{R \in \mathcal{C}} [\![A]\!]\rho[X \mapsto R]. $$
:::

::: lean def:girsn-interpretation
:::

$\forall X.A$的条款只用$A$在另一种赋值下的解释，因此该定义是对类型的递归。@fig:girsn-interpretation把这些条款应用于类型$\mathrm{Nat}$。类型的解释属于第三条款中的候选者$R$，如@thm:girsn-candidates所示，但定义并不需要这一点。作为第一个例子，$[\![\forall X.X]\!]\rho$是所有候选者的交集，由@prop:girsn-forall得它为$\mathrm{N}_0$。项$\lambda x.x$属于$[\![\forall X.X \to X]\!]\rho$：对每个候选者$R$和每个$N \in R$，项$(\lambda x.x) N$是中性项。它的约简包括$N$以及满足$N \to_\beta N'$的项$(\lambda x.x) N'$，因此由 CR3 和对$\nu(N)$的归纳，它属于$R$。项$\lambda x.\lambda y.y$不属于其中，因为当$R = \mathrm{N}_0$且$N = x$时，项$(\lambda x.\lambda y.y)\,x$归约为抽象$\lambda y.y$。

::: figure fig:girsn-interpretation {fig=f7-girsn-interpretation width=1.0}
类型$\mathrm{Nat} = \forall X.(X \to X) \to X \to X$的树形表示，并给出@def:girsn-interpretation在$\rho[X \mapsto R]$下赋予每个节点的集合。每个叶子$X$给出$R$，每个箭头给出其两个子节点的候选者之间的箭头，根节点取所有候选者$R$的交集。
:::

::: theorem thm:girsn-candidates (类型是候选者)
对于每种类型$A$和每种赋值$\rho$，集合$[\![A]\!]\rho$都是一个候选。
:::

::: proof
对$A$归纳。类型变量时，$\rho X$是候选者。对于$A \to B$，由归纳假设，集合$[\![A]\!]\rho$和$[\![B]\!]\rho$是候选者，它们的箭头由@prop:girsn-arrow也是候选者。对于$\forall X.A$，由关于$A$的归纳假设，在赋值$\rho[X \mapsto R]$下每个$[\![A]\!]\rho[X \mapsto R]$都是候选者。该族至少有一个成员，因为 SN 是候选者（@prop:girsn-sn-candidate），所以它的交集由@prop:girsn-forall是候选者。
:::

::: lean thm:girsn-candidates
:::

归纳假设是对全部赋值同时成立的。对于一个固定的类型$A$，集合$[\![A]\!]\rho$由二阶算术中的一个公式定义：项用数编码，并对$A$的每个$\forall$有一个关于项集的量词。这些量词的个数随$A$增长，所以这些公式不能给出一式适用于所有类型$A$的单一公式，对$A$的归纳不是二阶算术的归纳。@sec:girsn-consistency表明这一点无法避免：由@thm:girsn-unprovable，不存在别的公式能替代这些公式的全部作用。

## 代入

规则${\forall}\mathrm{E}$把$\forall X.A$替换为它的一个实例$A[X := B]$。在下一节的证明中，该规则的情形需要用到这个实例的解释，下一条命题给出了这一点。

::: proposition prop:girsn-substitution (类型中的代入)
1. 若 $\rho X = \sigma X$ 对每个 $X \in \operatorname{FTV}(A)$ 成立，则 $[\![A]\!]\rho = [\![A]\!]\sigma$。
2. 对于所有类型$A$和$B$，$[\![A[X := B]]\!]\rho = [\![A]\!]\rho[X \mapsto [\![B]\!]\rho]$。
:::

::: proof
两部分均对$A$进行归纳，同时考虑所有赋值。

1. 变量的情况由假设成立，而$\to$的情况由归纳假设推出。对于$\forall Y.D$，估值$\rho[Y \mapsto R]$和$\sigma[Y \mapsto R]$在$\operatorname{FTV}(D) \subseteq \operatorname{FTV}(\forall Y.D) \cup \{Y\}$上一致，因此归纳假设对每个$R$给出相同的集合，交集也相等。
2. 设 $\rho' = \rho[X \mapsto [\![B]\!]\rho]$。对于 $A = X$，两边均为 $[\![B]\!]\rho$，而对于变量 $Y \ne X$，两边均为 $\rho Y$。$\to$的情况由归纳假设得出。对于 $A = \forall Y.D$，将 $Y$重命名，使得 $Y \ne X$且 $Y \notin \operatorname{FTV}(B)$。则有 $A[X := B] = \forall Y.D[X := B]$，且对每个候选值 $R$，归纳假设给出
$$ [\![D[X := B]]\!]\rho[Y \mapsto R] = [\![D]\!]\rho[Y \mapsto R][X \mapsto [\![B]\!]\rho[Y \mapsto R]]. $$
由第1部分，$[\![B]\!]\rho[Y \mapsto R] = [\![B]\!]\rho$，因为$Y$在$B$中不是自由变量。位于$X$和$Y$的更新可交换，因为$X \ne Y$，所以右边为$[\![D]\!]\rho'[Y \mapsto R]$。对$R$取交集得到$[\![A[X := B]]\!]\rho = [\![\forall Y.D]\!]\rho'$。
:::

::: lean prop:girsn-substitution
:::

该命题的形式与第五章关系解释中的@lem:sysf-relation第3部分相同。那里类型被解释为关系，这里被解释为项的集合，在两种解释中$\forall$都遍历该解释的全部对象。

::: check chk:girsn-interpretation
1. 设 $\rho X = \mathrm{SN}$。$\lambda x.x\,x$ 在 $[\![X \to X]\!]\rho$中吗？
2. 证明 $[\![\forall X.\forall Y.X]\!]\rho = \mathrm{N}_0$。
3. 为什么当$A$是闭类型时，$[\![A]\!]\rho$不依赖于$\rho$？
:::
