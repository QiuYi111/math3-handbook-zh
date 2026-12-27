---
title: 模型内部的关系
---

取偏序集$\{\mathbb{1}, a, b\}$和名字$\tau = \{(\emptyset, a), (\emptyset, b)\}$。条件$\mathbb{1}$力迫$\emptyset \in \tau$，因为每个通用滤子都包含$a$或$b$。但$\tau$中没有条目$(\emptyset, \mathbb{1})$。一个人在$M$中不使用“滤子”这个词，怎么能看出$\mathbb{1}$力迫这个陈述？

这个人考察更强的条件。在$\mathbb{1}$之下，总有一个更强的条件，其某个条目起作用。条件$a$和$b$构成稠密集。所以我们把“对每个通用滤子”换成“对稠密集中的条件”。

## 定义

::: definition def:fnam-star (关系 ⊩*)
设$\mathbb{P}$是力迫偏序集。对$p \in \mathbb{P}$、对$\mathbb{P}$-名字 $\sigma, \tau, \pi, \bar{\tau}$、以及用$=$、$\in$、$\neg$、$\wedge$和$\forall$构成的公式，关系$p \Vdash^* \varphi(\bar{\tau})$由以下条款定义。

1. $p \Vdash^* \sigma = \tau$ 当且仅当对所有 $\pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ 和所有 $q \le p$ 都有：$q \Vdash^* \pi \in \sigma$ 当且仅当 $q \Vdash^* \pi \in \tau$。
2. $p \Vdash^* \pi \in \tau$当且仅当具有以下性质的$q \le p$的集合在$p$之下稠密：存在条目$(\sigma, r) \in \tau$，使得$q \le r$且$q \Vdash^* \pi = \sigma$。
3. $p \Vdash^* \neg \varphi(\bar{\tau})$ 当且仅当不存在 $q \le p$ 满足 $q \Vdash^* \varphi(\bar{\tau})$。
4. $p \Vdash^* \varphi(\bar{\tau}) \wedge \psi(\bar{\tau})$当且仅当$p \Vdash^* \varphi(\bar{\tau})$且$p \Vdash^* \psi(\bar{\tau})$。
5. $p \Vdash^* \forall x\, \varphi(x, \bar{\tau})$当且仅当对每个$\mathbb{P}$-名字 $\tau$，都有$p \Vdash^* \varphi(\tau, \bar{\tau})$。

对$\mathbb{P} \in M$，我们在$M$中读这个定义。那么名字就是$M^{\mathbb{P}}$中的那些。
:::

我们读$\varphi \vee \psi$为$\neg(\neg \varphi \wedge \neg \psi)$，读$\varphi \to \psi$为$\neg(\varphi \wedge \neg \psi)$，读$\exists x\, \varphi$为$\neg \forall x\, \neg \varphi$。该定义不使用模型也不使用滤子。它对$\mathbf{V}$中的每一个偏序集都成立。

*这是否是定义？* 前两个条款相互引用，因此我们必须验证这个过程会终止。将第二条条款代入第一条条款。为了确定$\sigma = \tau$，我们以$\pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$为依据，对$\pi \in \sigma$和$\pi \in \tau$提出问题。每一个问题都涉及$\pi = \rho$，其中$\rho$在$\operatorname{dom}(\sigma)$或$\operatorname{dom}(\tau)$中。因此，关于$(\sigma, \tau)$的问题仅涉及来自$\operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$的名称对$(\pi, \rho)$。较高级别的层级会变得较低：
$$ \max(\operatorname{level}(\pi), \operatorname{level}(\rho)) < \max(\operatorname{level}(\sigma), \operatorname{level}(\tau)) . $$ {#eq:fnam-levels}
因此，名字之间的“被称作”关系是良基础的，且一个名字所称呼的名称对构成一个集合。根据@thm:absm-recursion的第一部分，存在唯一一个类函数，将$(\sigma, \tau)$映射到集合$\{p : p \Vdash^* \sigma = \tau\}$。第二条规定了$\Vdash^*$对于$\in$的定义，而第3至第5条则遵循公式的构造过程。@fig:fnam-star展示了递归关系。

::: figure fig:fnam-star {fig=f9-fnam-star width=0.85}
等式的递归关系。关于配对$(\sigma, \tau)$的问题，询问了两个域中的名称$\pi$的归属情况，而每一个此类问题都涉及两个域中名称的相等性。层级逐层下降，因此递归最终终止于空名称。
:::

$=$与$\in$的递归关系是一种定义。第3至第5条是关于理论外公式的递归：对每个公式$\varphi$，我们得到另一个公式“$p \Vdash^* \varphi(\bar{\tau})$”，其自由变量为$p$、$\bar{\tau}$和偏序集。第5条中的量词遍历所有名称。第5.5节说明了为何不存在一个公式涵盖所有$\varphi$。

::: example ex:fnam-star-computation (三个条件的计算)
设 $\mathbb{P} = \{\mathbb{1}, a, b\}$、$\tau = \{(\emptyset, a)\}$ 和 $\check{1} = \{(\emptyset, \mathbb{1})\}$。哪些条件满足 $p \Vdash^* \tau = \check{1}$？

*水平 0.* $\sigma = \tau = \emptyset$ 第 1 条不提出任何要求。因此每个条件都满足 $p \Vdash^* \emptyset = \emptyset$。

*成员关系。* 条件 $q$ 满足 $q \Vdash^* \emptyset \in \tau$，当且仅当 $\{q' \le q : q' \le a\}$ 在 $q$ 以下稠密。条件取 $q = a$ 时成立，取 $q = b$ 和 $q = \mathbb{1}$ 时不成立，因为 $b$ 在 $a$ 以下没有扩张。所有条件都满足 $q \Vdash^* \emptyset \in \check{1}$。

*相等*。唯一的$\pi$是$\emptyset$。对于$p = a$，两个成员陈述对所有$q \le a$都一致。对于$p = b$和$p = \mathbb{1}$，它们在$q = b$处不一致。因此只有$a$满足$p \Vdash^* \tau = \check{1}$，正如第5.1节表格所述。
:::

## 规则

::: lemma lem:fnam-star-rules (⊩* 的规则)
设$\varphi$为一个公式，设$\bar{\tau}$为$\mathbb{P}$-名。我们用$\varphi$表示$\varphi(\bar{\tau})$。

1. 如果$p \Vdash^* \varphi$和$q \le p$，那么$q \Vdash^* \varphi$。
2. 如果集合$\{q \le p : q \Vdash^* \varphi\}$在$p$之下是稠密的，则$p \Vdash^* \varphi$。
3. 要么$p \Vdash^* \varphi$，要么某个$q \le p$满足$q \Vdash^* \neg \varphi$。
4. 没有$p$同时满足$p \Vdash^* \varphi$和$p \Vdash^* \neg \varphi$。
:::

因此，条件满足 $p \Vdash^* \varphi$，除非有更强的条件说其不成立。

::: proof
我们对公式进行归纳证明第1和第2部分，先从$\in$开始。

*成员关系。* 对 $q \le p$，设 $E_q$ 为条件 $q$ 下第2条中的集合。于是 $E_q = \{s \in E_p : s \le q\}$。若 $E_p$ 在 $p$ 以下稠密，则 $E_q$ 在 $q$ 以下稠密。这是第1部分。对第2部分，设 $s \le p$。存在 $q \le s$ 使 $q \Vdash^* \pi \in \tau$ 成立，于是存在 $t \le q$ 属于 $E_q \subseteq E_p$。因此 $E_p$ 在 $p$ 以下稠密。

*相等性。* 第一部分是明确的，因为第1条涉及所有$q \le p$。对于第二部分，设$D = \{s \le p : s \Vdash^* \sigma = \tau\}$在$p$之下是稠密的。设$\pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$和$q \le p$满足$q \Vdash^* \pi \in \sigma$。我们必须证明$q \Vdash^* \pi \in \tau$。对每一个$s \le q$，存在一个$t \le s$使得$t \in D$成立。由第一部分关于$\in$可知，有$t \Vdash^* \pi \in \sigma$，而$t \in D$给出$t \Vdash^* \pi \in \tau$。因此，这些$t$的集合在$q$之下是稠密的，而关于$\in$的第二部分给出$q \Vdash^* \pi \in \tau$。另一个方向也是相同的。

*否定。* 第1部分由第3条显然成立。对第2部分，设 $D = \{q \le p : q \Vdash^* \neg \varphi\}$ 在 $p$ 以下稠密。假设某个 $q \le p$ 满足 $q \Vdash^* \varphi$。取 $r \le q$ 属于 $D$。则由关于 $\varphi$ 的第1部分得 $r \Vdash^* \varphi$，与 $r \Vdash^* \neg \varphi$ 矛盾。

*合取与 $\forall$。* 两部分都从公式各部分的结论推到整个公式的结论。若 $\{q \le p : q \Vdash^* \forall x\, \varphi(x)\}$ 在 $p$ 以下稠密，则对每个名称 $\tau$，较大的集合 $\{q \le p : q \Vdash^* \varphi(\tau)\}$ 在 $p$ 以下稠密。因此对每个 $\tau$，有 $p \Vdash^* \varphi(\tau)$。

*第3和第4部分。* 假设 $p \Vdash^* \varphi$ 不成立。由第2部分，存在 $q \le p$，使没有任何 $r \le q$ 满足 $r \Vdash^* \varphi$。这就是说 $q \Vdash^* \neg \varphi$。第4部分是把 $q = p$ 代入第3条。
:::

::: lemma lem:fnam-star-derived (其他的逻辑符号)
用相同的字母我们有：

1. $p \Vdash^* \varphi \vee \psi$ 当且仅当 $\{q \le p : q \Vdash^* \varphi \text{ or } q \Vdash^* \psi\}$ 在 $p$ 之下是稠密的；
2. $p \Vdash^* \varphi \to \psi$ 当且仅当每个满足 $q \Vdash^* \varphi$ 的 $q \le p$ 都满足 $q \Vdash^* \psi$；
3. $p \Vdash^* \exists x\, \varphi(x)$ 当且仅当 $\{q \le p : q \Vdash^* \varphi(\tau) \text{ for some name } \tau\}$ 在 $p$ 之下是稠密的。
:::

::: proof
*第1部分。* 左边说没有任何 $q \le p$ 同时满足 $q \Vdash^* \neg \varphi$ 和 $q \Vdash^* \neg \psi$。假设如此，并设 $q \le p$。这两个命题有一个在 $q$ 处失效，比如第一个。于是存在 $r \le q$ 满足 $r \Vdash^* \varphi$。因此该集合在 $p$ 以下稠密。反之，设该集合在 $p$ 以下稠密，且 $q \le p$ 同时满足两者。某个 $r \le q$ 属于该集合，这与 @lem:fnam-star-rules 的第4部分矛盾。

*第2部分。* 左边说没有任何 $q \le p$ 同时满足 $q \Vdash^* \varphi$ 和 $q \Vdash^* \neg \psi$。假设如此，并设 $q \le p$ 满足 $q \Vdash^* \varphi$。没有 $r \le q$ 满足 $r \Vdash^* \neg \psi$，所以由 @lem:fnam-star-rules 的第3部分得 $q \Vdash^* \psi$。反方向由第4部分推出。

*第3部分。* 证明与第1部分相同，只是用每个名称 $\tau$ 的陈述 $\varphi(\tau)$ 代替那两个陈述。
:::

::: remark rem:fnam-kripke (直觉逻辑中的同一词)
直觉逻辑的克里普克模型@kripke1965也使用“强迫”一词。在那里，$p$是知识的一个阶段，$q \le p$是更晚的阶段。否定的语句相同：$p$强迫 $\neg \varphi$，当且仅当没有更晚的阶段强迫 $\varphi$。但在那里，一个阶段强迫 $\varphi \vee \psi$，当且仅当它强迫两者之一；它强迫 $\exists x\, \varphi$，当且仅当它有见证。因此 $\varphi \vee \neg \varphi$ 可能不成立。这里“在 $p$ 以下稠密”就够了，而这使该逻辑成为经典逻辑：由 @lem:fnam-star-rules 的第3部分，每个条件都满足 $p \Vdash^* \varphi \vee \neg \varphi$。
:::

::: check chk:fnam-star
1. 设 $\mathbb{P} = \{\mathbb{1}, a, b\}$。利用这些条件找出所有满足 $p \Vdash^* \{(\emptyset, a)\} = \{(\emptyset, b)\}$ 的 $p$，以及所有满足 $p \Vdash^* \neg\, (\{(\emptyset, a)\} = \{(\emptyset, b)\})$ 的 $p$。
2. 证明对每个名称都有 $p \Vdash^* \sigma = \sigma$。结论：若 $(\sigma, r) \in \tau$ 且 $p \le r$，则 $p \Vdash^* \sigma \in \tau$。
3. 证明 $p \Vdash^* \neg \neg \varphi$ 当且仅当 $p \Vdash^* \varphi$。
:::
