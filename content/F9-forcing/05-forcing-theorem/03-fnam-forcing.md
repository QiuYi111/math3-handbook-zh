---
title: 强迫关系
---

设$\dot{c}$为第5.2节中偏序集$\operatorname{Fn}(\omega, 2)$的新数集的名称。已知条件$p = \{(0, 1), (3, 0)\}$在滤子$G$中，别的就不知道了。关于$c = \dot{c}_G$，你知道什么？

你知道$0 \in c$和$3 \notin c$，因为函数$g = \bigcup G$延拓了$p$。你不知道是否有$5 \in c$。有的通用滤子满足$p$和$\{(5, 1)\}$，有的满足$p$和$\{(5, 0)\}$。但你知道$c$是无限的。对每个$m$，集合
$$ D_m = \{q \in \mathbb{P} : q(n) = 1 \text{ for some } n \ge m \text{ in the domain of } q\} $$
在$M$中且稠密，因此每个通用滤子都与它相交。

## 定义

::: definition def:fnam-forces (强迫关系)
设$M$是ZFC的一个可数传递模型，设$\mathbb{P} \in M$是一个forcing偏序集。设$\varphi(x_1, \dots, x_n)$是集合论的一个公式，设$\tau_1, \dots, \tau_n \in M^{\mathbb{P}}$，且设$p \in \mathbb{P}$。我们说$p$*蕴含*$\varphi(\tau_1, \dots, \tau_n)$，并记作
$$ p \Vdash \varphi(\tau_1, \dots, \tau_n) , $$
如果对$\mathbb{P}$上$M$上的每个泛型滤子$G$，只要$p \in G$，就有$M[G]$中的$\varphi((\tau_1)_G, \dots, (\tau_n)_G)$成立。条件与命题之间的这种关系就是**力迫关系**。若$p$力迫某命题或力迫其否定，则称$p$*决定*该命题。
:::

我们用$\bar{\tau}$表示一个名字列表，用$\bar{\tau}_G$表示它们的取值列表。把变量换成名字得到的公式$\varphi(\bar{\tau})$是*力迫语言*中的一个陈述。如果模型或偏序集不明确，就写作$\Vdash_{M, \mathbb{P}}$。

定义说的是所有包含$p$的通用滤子。由于$M$是可数的，至少存在一个这样的滤子（@cor:fpos-generic-exists）。所以，一个条件绝不会因为不存在这样的滤子而力迫某个陈述。

::: example ex:fnam-cohen-forces (Fn(ω, 2) 的一个条件力迫什么)
设$p = \{(0, 1), (3, 0)\}$如上。那么$p$力迫$\check{0} \in \dot{c}$和$\check{3} \notin \dot{c}$，但不决定$\check{5} \in \dot{c}$。它力迫“$\dot{c}$是无限的”。后一个陈述不需要$p$，所以$\mathbb{1}$也力迫它。

*一个$\mathbb{1}$不能决定的陈述。* 在$M[G]$中，若$\{(0, 1)\} \in G$，陈述$\check{0} \in \dot{c}$为真；若$\{(0, 0)\} \in G$，它为假。所以$\mathbb{1}$不能决定它。但每个通用滤子都包含两个条件之一，因为定义域含$0$的条件集合是稠密的。所以每个通用滤子都决定该陈述。

*关于旧集合的一个陈述。* 对每个$x \in M$，最大条件力迫$\dot{c} \ne \check{x}$，因为$c \notin M$。
:::

## 基本规则

有些规则直接从定义得出，无需定理。

::: lemma lem:fnam-forces-rules (基本规则)
设$p, q \in \mathbb{P}$，设$\varphi, \psi$是公式，并设字母$\tau$、$\bar{\tau}$代表$M^{\mathbb{P}}$中的名字。

1. 如果$q \le p$和$p \Vdash \varphi(\bar{\tau})$，那么$q \Vdash \varphi(\bar{\tau})$。
2. 没有条件同时迫使$\varphi(\bar{\tau})$和$\neg \varphi(\bar{\tau})$成立。
3. $p \Vdash \varphi(\bar{\tau}) \wedge \psi(\bar{\tau})$当且仅当$p \Vdash \varphi(\bar{\tau})$且$p \Vdash \psi(\bar{\tau})$。
4. $p \Vdash \forall x\, \varphi(x, \bar{\tau})$当且仅当对每个$\tau \in M^{\mathbb{P}}$，都有$p \Vdash \varphi(\tau, \bar{\tau})$。
5. 如果$p$力迫某些陈述，而$\psi(\bar{\tau})$由这些陈述经逻辑推出，那么$p \Vdash \psi(\bar{\tau})$。
6. 设$\varphi(\bar{x})$是$\Delta_0$公式，设$\bar{x}$是$M$中的集合。若$\varphi(\bar{x})$为真，则$\mathbb{1} \Vdash \varphi(\check{\bar{x}})$；若为假，则$\mathbb{1} \Vdash \neg \varphi(\check{\bar{x}})$。
:::

::: proof
*第1部分。* 包含$q$的滤子也包含$p$。*第2部分。* 存在通用滤子$G$包含$p \in G$，并且在$M[G]$中，两个陈述恰有一个为真。*第3和第5部分。* 在$M[G]$中，合取式为真当且仅当两部分都为真，且真陈述的逻辑推论也为真。*第4部分。* $M[G]$的元素是满足$\tau \in M^{\mathbb{P}}$的取值$\tau_G$。所以，$\forall x\, \varphi(x, \bar{\tau}_G)$在$M[G]$中为真当且仅当所有$\varphi(\tau_G, \bar{\tau}_G)$在其中都为真。*第6部分。* $M$和$M[G]$是传递的，且$\Delta_0$公式对二者都是绝对的（@thm:absm-delta-zero）。名字$\check{x}$的取值为$x$。
:::

在第6部分中，$\check{\bar{x}}$是标准名字的列表。例如，若$x \in y$在$M$中为真，则$\mathbb{1} \Vdash \check{x} \in \check{y}$。

$\wedge$和$\forall$的规则正是人们所期望的。$\vee$的规则却不是。

::: pitfall
如果$p$力迫$\varphi \vee \psi$，那么$p$不必力迫$\varphi$或$\psi$。条件$\mathbb{1}$（在$\operatorname{Fn}(\omega, 2)$中）力迫“$\check{0} \in \dot{c}$或$\check{0} \notin \dot{c}$”，但它两个部分都不力迫。同样，“$p$不力迫$\varphi$”弱于“$p$力迫$\neg \varphi$”。
:::

## 该方法所需的两个事实

假设我们想在$M[G]$中证明分离公理。设$A = \{n \in \omega : \varphi(n) \text{ is true in } M[G]\}$。我们需要一个$A$在$M$中的名字。一个不错的尝试是
$$ \dot{A} = \{(\check{n}, p) : n \in \omega,\ p \in \mathbb{P},\ p \Vdash \varphi(\check{n})\} . $$
必须满足两件事。

*真理性。* 如果$n \in A$，那么必须有某个以$\check{n}$为项的条目起作用。所以必须存在条件$p \in G$力迫$\varphi(\check{n})$。换句话说：$M[G]$中为真的内容，由$G$的某个条件力迫。

*可定义性。* 集合 $\dot{A}$ 必须是 $M$ 的元素。因此，$M$ 中的人必须能够定义关系 $p \Vdash \varphi(\check{n})$。

@fig:fnam-truth说明了第一个事实。这两个事实都不能直接从定义看出。$M[G]$中的真依赖整个$G$，那是无穷的信息，而$p$只是一个条件。$\Vdash$的定义谈的是$M$上的所有通用滤子，而这些滤子不在$M$中。

::: figure fig:fnam-truth {fig=f9-fnam-truth width=0.72}
第一个事实。滤子$G$是0和1的有限序列偏序集中的彩色路径。陈述$\varphi$由阴影部分的条件力迫。它在$M[G]$中为真，原因是$G$中的某个条件$p$。在$p$以下，该陈述对每个其他通用滤子也都为真。
:::

下一节定义第二个关系$p \Vdash^* \varphi$。它只谈条件和名字，因此可以在$M$中读到。第5.5节证明这两个关系相同。

::: check chk:fnam-forcing
1. $\{(0, 1), (1, 1)\}$决定以下哪些陈述：$\check{1} \in \dot{c}$；“$\dot{c}$至少有两个元素”；$\check{2} \in \dot{c}$；$\dot{c} = \check{\omega}$？
2. 设 $\mathbb{P} = \{\mathbb{1}, a, b\}$ 和 $\tau = \{(\emptyset, a)\}$。哪些条件迫使 $\tau = \check{0}$，哪些条件迫使 $\tau = \check{1}$？
3. 用定义证明：如果$p \Vdash \varphi$且$q \Vdash \neg \varphi$，那么$p \perp q$。
:::
