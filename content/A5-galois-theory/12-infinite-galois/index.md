---
title: 无限伽罗瓦理论
---

第五章为每个$n$找到了一个域$\mathbb{F}_{p^n}$，并且 $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$ 当且仅当 $m \mid n$。把它们放在一起，得到一个在$\mathbb{F}_p$上无限次的域$\overline{\mathbb{F}}_p$。它的每个自同构在每个$\mathbb{F}_{p^n}$上限制为Frobenius 的幂$\operatorname{Fr}^{a_n}$。当一个层次包含在另一个层次中时，相应的指数$a_n \in \mathbb{Z}/n$必须一致。

当 $n \mid 24$ 时，这些域构成@fig:igal-opening的格。自同构群不是$\mathbb{Z}$（Frobenius 的幂）。它是更大的群$\widehat{\mathbb{Z}}$，由相容序列组成，且不可数。它的一个元素在每个$\mathbb{F}_{p^{2^j}}$（对每个$j$）上是恒等映射，在每个$\mathbb{F}_{p^m}$（对每个奇数$m$）上是Frobenius。

::: figure fig:igal-opening {fig=a5-igal-opening width=0.95}
$\mathbb{F}_{p^n}$的子域位于$\overline{\mathbb{F}}_p$中，对应 24 的因子$n$；当一个域包含在下一个域之内且次数为素数时，就把这两个域连接起来。每个域的高度随$n$增长。短虚线分别伸向$\mathbb{F}_{p^9}$、$\mathbb{F}_{p^{16}}$、$\mathbb{F}_{p^{18}}$、$\mathbb{F}_{p^{36}}$、$\mathbb{F}_{p^{48}}$、$\mathbb{F}_{p^{72}}$，以及$\overline{\mathbb{F}}_p$的其余部分。边上的次数是 2 和 3。
:::

本章先构造$\overline{\mathbb{F}}_p$，并求出它的自同构。然后定义逆极限和 profinite 群，其中$\widehat{\mathbb{Z}}$和$p$-进整数$\mathbb{Z}_p$是最初的例子。每个伽罗瓦扩张（无论有限与否）都有 profinite 伽罗瓦群。它上面的 Krull 拓扑决定哪些子群对应域。Krull 基本定理将闭子群与中间域对应起来。

$\mathbb{Q}$上的两个例子展示了该定理的应用。阶为$p$的幂的单位根给出群$\mathbb{Z}_p^\times$，所有单位根给出$\widehat{\mathbb{Z}}^\times$。所有素数的平方根给出可数多个$\mathbb{Z}/2$的乘积。它有不可数多个指数为 2 的子群，但只有可数多个二次域。最后一节介绍了绝对伽罗瓦群$G_K$，数论书籍会研究它。

## 目标

学完本章后，你可以：

- 将$\overline{\mathbb{F}}_p$构造为有限域的并，并计算$\mathbb{F}_p$上每个次数的不可约多项式个数；
- 在$\widehat{\mathbb{Z}}$和$\mathbb{Z}_p$中使用相容序列进行计算，并找出$\widehat{\mathbb{Z}}$中一个不是整数的元素。
- 将$\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$等同于$\widehat{\mathbb{Z}}$，以Frobenius 作为拓扑生成元；
- 将无穷Galois群表示为有限群的逆极限，并判断一个子群在Krull拓扑下是否为开集或闭集；
- 陈述无限Galois扩张的基本定理，并求子群的不变域及其闭包；
- 描述$\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q})$为$\mathbb{Z}_p^\times$；描述$\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q})$为$\widehat{\mathbb{Z}}^\times$。
- 解释为什么$\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5, \dots)/\mathbb{Q})$有指数为 2 的子群，它们只固定$\mathbb{Q}$。

## 先决条件

从第5章你需要有限域、它们的子域（@thm:ffld-subfields）和Frobenius 自同构（@thm:ffld-galois-cyclic）。从第6章你需要伽罗瓦群、伽罗瓦扩张（@thm:ftgt-galois-equiv）和基本定理（@thm:ftgt-fundamental）。从第7章你需要分圆域（@thm:cycl-galois-group）和 Kronecker–Weber 定理。从第2章你需要同构到分裂域的延拓（@thm:splf-extension）和分裂域的唯一性（@thm:splf-uniqueness）。从第11章你需要代数闭包（@thm:aclo-existence、@thm:aclo-uniqueness），不过@sec:igal-closure-fp手动作出了$\overline{\mathbb{F}}_p$。从A3你需要$(\mathbb{Z}/p^k)^\times$的结构（@prop:fab-units-structure），从A4你需要中国剩余定理（@cor:rcrt-f1）。从F1你需要可数集与不可数集（@thm:cantor-diagonal）。从A2你需要Zorn 引理和基的存在性（@thm:fld-basis-exists），用于@sec:igal-krull中的一个注记和@sec:igal-square-roots中。
