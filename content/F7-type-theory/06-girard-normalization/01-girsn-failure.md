---
title: 为何泰特方法失效
---

泰特方法通过递归于$A$，为每种类型$A$定义一个集合$\mathrm{Red}_A$，而$A \to B$的集合则使用较小类型$A$和$B$的集合。本节试图将这一定义扩展至$\forall X.A$，发现了一个循环，并描述了吉拉德绕过该循环的方法。

## 证明中所用的项

如同@sec:stlc-tait，证明使用纯λ项，以及以Curry风格呈现的系统F（@sec:sysf-rules）。类型判断中的项是纯项，而$\forall$的两条规则不会改变它。SN是强归约的纯项集合。对$M \in \mathrm{SN}$的$\nu(M)$，是$M$的最长归约步数。Curry风格的结果，可通过消去$|M|$，由下面的引理得到Church风格的结果。

::: lemma lem:girsn-erasure (擦除与强归约性)
设$M$是系统F中以丘奇风格表示的项。若$|M|$强归约终结，则$M$也强归约终结。
:::

::: proof
设$\Lambda(M)$是$M$中符号$\Lambda$的个数。一个$\beta\forall$步的$(\Lambda X.P)\,[B] \to_\beta P[X := B]$移走一个$\Lambda$，不增加任何符号，因为用类型替换$X$不会在任何地方放入项。所以它使$\Lambda(M)$减少$1$，并且不改变擦除。一个$\beta$步的$M$给出一个$\beta$步的$|M|$（@sec:sysf-rules）。假设$M$有无穷归约。在两个$\beta$步之间至多只有有限多个$\beta\forall$步，因为每步都使$\Lambda$减少，所以该归约有无穷多个$\beta$步。它们的擦除构成$|M|$的一个无穷归约，这是不可能的。
:::

::: lean lem:girsn-erasure
:::

因此，只需证明在Curry风格下可赋予类型的每个项都属于SN。在本章的其余部分，“项”指纯λ项。

## 这个圆圈

尝试第一个$\forall$的子句是将一个多态项视为在每一个实例中均可归约的项：
$$ M \in \mathrm{Red}_{\forall X.A} \quad\text{if}\quad M \in \mathrm{Red}_{A[X := B]} \text{ for every type } B. $$ {#eq:girsn-tait-forall}
在柯里风格的写法中，规则 ${\forall}\mathrm{E}$ 不改变项，因此这一条要求 $M$ 在所有形如 $A[X := B]$ 的类型上都可归约。这样就无法按类型的结构递归定义，因为实例 $A[X := B]$ 可能比 $\forall X.A$ 还大。取 $B = \forall X.A$ 时，这个实例甚至包含 $\forall X.A$ 本身。例如，当 $A = X \to X$ 时，要定义集合 $\mathrm{Red}_{\forall X.X \to X}$，就得对 $\mathrm{Red}_{(\forall X.X \to X) \to (\forall X.X \to X)}$ 施加条件，可后者的定义又用到了 $\mathrm{Red}_{\forall X.X \to X}$（@fig:girsn-circle）。这种循环来自 @sec:sysf-impredicative 中的非直谓性：量词的取值范围包含了正在定义的类型。

::: figure fig:girsn-circle {fig=f7-girsn-circle width=1.0}
塔特条款中的循环$\forall$。左图，$\mathrm{Red}_{A \to B}$的定义使用两个较小类型的集合，箭头向下。右图，$\forall X.X \to X$的集合将使用每个实例$B \to B$的集合，而$B = \forall X.X \to X$处的实例又使用正在定义的集合，因此箭头绕了回来。
:::

## 吉拉德的出路

@thm:stlc-tait的证明只使用了集合$\mathrm{Red}_A$的三个性质：@prop:stlc-reducible-sn中的CR1、CR2和CR3。吉拉德把具有这些性质的项集称为可约性候选集，并让$\forall X$遍历候选集，而不遍历类型（@girard1971）。于是，$\forall X.A$的集合是所有候选集$R$所对应的集合$A$的交集，其中$X$读作$R$。这个定义是对$A$的递归：右边使用$A$，而不使用$A[X := B]$。候选集是集合，而不是类型，所以该定义不依赖于正在定义的集合本身。循环移到了候选集之中：$\forall X.A$的集合本身就是一个候选集，因此它也是取交集时所遍历的集合之一。这对定义没有影响，因为定义量化的对象是具有某种性质的所有项集，这在集合论中是允许的。但它会影响证明的强度，@sec:girsn-consistency还会回到这一点。

于是，证明沿用@fig:girsn-opening的思路。候选集对箭头和交集封闭（@sec:girsn-candidates）。给每个自由类型变量指定一个候选集后，一个类型就被读作一个候选集，且类型中的替换与这种读法相容（@sec:girsn-interpretation）。每个带类型的项都属于其类型的读法，因此属于SN（@sec:girsn-girard）。
