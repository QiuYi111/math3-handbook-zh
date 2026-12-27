---
title: 练习
---

::: exercise exr:girsn-sets {level=1}
哪些集合是候选集？对于每一个不是候选集的集合，请指出哪个条件不满足以及在哪个项上不满足。

1. SN 中正常形的项的集合。
2. SN 的中性项集合。
3. SN 中正常形不是$\lambda x.\lambda y.y$的项的集合。
4. 满足$\nu(M) \le 3$的项$M \in \mathrm{SN}$的集合。
:::

::: exercise exr:girsn-universe {level=1}
在$(\lambda x.x\,x)\,(\lambda y.y)$、$(\lambda x.\lambda y.y)\,((\lambda z.z)\,w)$和$x\,((\lambda y.y)\,z)$上运行`girsn -least`。对每个宇宙中的每个项，说明它为什么在或不在$\mathrm{N}_0$中。
:::

::: exercise exr:girsn-arrow-example {level=1}
证明$\lambda x.x\,x$在$\mathrm{N}_0 \to \mathrm{N}_0$中，且不在$\mathrm{SN} \to \mathrm{SN}$中。
:::

::: exercise exr:girsn-church-steps {level=1}
给出一个丘奇风格的系统 F 项$M$，它经过三步归约，而它的消去项只需一步归约。$\Lambda(M)$中@lem:girsn-erasure的计数在哪几步归约中减少了？
:::

::: exercise exr:girsn-k {level=1}
不用@thm:girsn-adequacy，证明$\lambda x.\lambda y.x$在$[\![\forall X.\forall Y.X \to Y \to X]\!]\rho$中，而$\lambda x.\lambda y.y$不在。
:::

::: exercise exr:girsn-neutral {level=1}
$x$、$\lambda x.x$、$x\,(\lambda y.y)$、$(\lambda x.\lambda y.y)\,z$、$(\lambda x.x\,x)\,y$ 和 $\lambda x.(\lambda y.y)\,x$ 中哪些是中性项？哪些属于 $\mathrm{N}_0$？
:::

::: exercise exr:girsn-cr-graph {level=1}
画出$M = (\lambda x.x\,y)\,((\lambda z.z)\,((\lambda u.u)\,w))$的约简图，并给出它每个项的$\nu$。然后只用 CR3 证明$M$在每个候选中，如@fig:girsn-conditions所示。CR3 按什么顺序把这些项放进去？
:::

::: exercise exr:girsn-tait-agree {level=2}
将简单类型λ演算中的原子读作类型变量。对每一个$X$，令$\rho X = \mathrm{SN}$成立。证明对每个简单类型$A$，$[\![A]\!]\rho = \mathrm{Red}_A$成立于@def:stlc-reducible。那么，@thm:girsn-girard证明中的哪些步骤变成了@thm:stlc-tait的证明？
:::

::: exercise exr:girsn-reach {level=2}
设$E$为一个抽象集，$R_E$为满足：对$M$没有归约终止于$E$中的项的项$M \in \mathrm{SN}$的集合。

1. 证明$R_E$是一个候选。
2. 证明当$E$为所有抽象构成的集合时，$R_E = \mathrm{N}_0$成立；当$E$为空集时，$R_E = \mathrm{SN}$成立。
3. 求两个抽象集$E$和$E'$，使得$R_E$和$R_{E'}$互不包含。
:::

::: exercise exr:girsn-nu {level=2}
手算$\nu((\lambda x.x\,x)\,((\lambda y.y)\,z))$，并给出长度为该值的一条归约路径。然后写出被擦除的$\overline{2}\,\overline{0}$的最长归约路径，并说明为何正常序求值更短。用`girsn -nu`检查这两个值。
:::

::: exercise exr:girsn-ack-steps {level=2}
`ExampleAckF`给出了$\mathrm{ack}\,\overline{3}\,\overline{n}$在$n \le 3$范围内的归约步数。求$\mathrm{ack}\,\overline{3}\,\overline{4}$和$\mathrm{ack}\,\overline{4}\,\overline{0}$在`girsn -ack`下的归约步数。比较第$m = 3$行中步数与值的比值，并解释为何$\mathrm{ack}\,\overline{4}\,\overline{1}$的计算无法完成。
:::

::: exercise exr:girsn-ack-stlc {level=2}
尝试在简单类型 λ 演算中为@prop:girsn-ackermann的项$G$写出类型，用$f : N_A \to N_A$表示第2章中的数$N_A = (A \to A) \to A \to A$。证明$G$不能具有类型$B \to B$，其中$B = N_A \to N_A$；因此迭代$m\,G\,\mathrm{succ}$没有这种形式的简单类型。在$\mathrm{ack}$中，哪个实例使用了非直谓性？
:::

::: exercise exr:girsn-lean-cr2 {level=2}
向@sec:girsn-lean的 Lean 代码中加入函数`App : T → T → T`以及假设：当`Step m m'`成立时，可推出`Step (App m n) (App m' n)`。定义@sec:girsn-candidates的箭头`Arrow R S`，并证明：当`S`是候选时，它满足 CR2。用`lake env lean`在你的机器上编译。
:::

::: exercise exr:girsn-closed {level=2}
本题说明为何候选必须包含变量。

1. 设$S_c$为 SN 中的闭项集合。证明$S_c$满足 CR1 和 CR2，但不满足 CR3。
2. 证明空集满足 CR1 和 CR2，而集合$\emptyset \to \mathrm{SN}$不满足 CR1。
3. 举出本章证明中用到“候选包含变量”的两个步骤。
:::

::: exercise exr:girsn-adequacy-trace {level=2}
给出$\vdash \lambda f.\lambda x.f\,(f\,x) : \mathrm{Nat}$的 Curry 式推导。然后按照@fig:girsn-adequacy对$\lambda x.x$的做法，对这条推导逐步应用@thm:girsn-adequacy的证明：对每个判断，说明证明中适用的是哪种情形，以及它给出了什么事实。
:::

::: exercise exr:girsn-predicative {level=3}
设系统 F$_0$为系统 F 中把规则${\forall}\mathrm{E}$限制到不含$\forall$的类型$C$后得到的系统。先关于$A$中$\forall$的符号个数递归，再关于$A$递归，定义纯项集合$\mathrm{Red}_A$。令$\mathrm{Red}_X = \mathrm{SN}$、$\mathrm{Red}_{A \to B} = \mathrm{Red}_A \to \mathrm{Red}_B$，并设$\mathrm{Red}_{\forall X.A}$为对每个不含$\forall$的类型$C$都属于$\mathrm{Red}_{A[X := C]}$的项的集合。用这些集合证明：系统 F$_0$中每个可类型的项都是强规范化的。说明为何此定义无需对所有候选量化。
:::

::: exercise exr:girsn-monotone {level=3}
类型中$X$的自由出现带正负号。类型$X$中$X$的出现是正的。在$A \to B$中，正出现是$A$的负出现和$B$的正出现，负出现是$A$的正出现和$B$的负出现。在$\forall Y.A$中，当$Y \ne X$时，它们是$A$中的出现。设$\rho$和$\rho'$为除在$X$处外处处一致的赋值，且$\rho X \subseteq \rho' X$。

1. 证明：若$X$在$A$中没有负自由出现，则$[\![A]\!]\rho \subseteq [\![A]\!]\rho'$；若$X$在$A$中没有正自由出现，则$[\![A]\!]\rho' \subseteq [\![A]\!]\rho$。
2. 由此推出：$[\![\forall Y.(X \to Y) \to Y]\!]\rho$随$\rho X$增大而增大。
3. 证明：当$\rho X = \mathrm{N}_0$且$\rho' X = \mathrm{SN}$时，$[\![X \to X]\!]\rho$和$[\![X \to X]\!]\rho'$互不包含。
:::

::: exercise exr:girsn-gallier1990 {level=4 source=gallier1990}
项集$S$称为饱和的，如果$S \subseteq \mathrm{SN}$；对每个变量$x$和所有$N_1, \dots, N_k \in \mathrm{SN}$，都有$x\,N_1 \cdots N_k \in S$；并且当$P[x := N]\,N_1 \cdots N_k \in S$且$N \in \mathrm{SN}$时，有$(\lambda x.P)\,N\,N_1 \cdots N_k \in S$。证明 SN 是饱和的，饱和集对@sec:girsn-candidates的箭头封闭，并对非空交集封闭，而且@lem:girsn-abstraction对饱和集成立。由此推出：@thm:girsn-girard的证明可以用饱和集代替候选。是否每个候选都是饱和的？
:::
