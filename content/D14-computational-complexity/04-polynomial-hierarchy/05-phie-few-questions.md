---
title: 问题很少
---

问题“$\alpha(G) = k$？”属于@sec:phie-opening，它把一个$\mathrm{NP}$中的陈述和一个$\mathrm{coNP}$中的陈述连在一起。

## 类 DP

::: definition def:phie-dp (类 DP) {lean="none: Mathlib has no classes defined by time"}
类$\mathrm{DP}$由满足$L_1 \in \mathrm{NP}$和$L_2 \in \mathrm{coNP}$的集合$L_1 \cap L_2$组成。
:::

这是**类DP**。它包含$\mathrm{NP}$和$\mathrm{coNP}$，因为$L_2$或$L_1$可能是所有词的集合。一台机器为$L_1$提出一个问题，为$L_2$的补集提出一个问题，所以$\mathrm{DP} \subseteq \mathrm{P}^{\mathrm{NP}}$。

::: pitfall pit:phie-dp (DP 不等于 NP 与 coNP 的交集。)
由$\mathrm{NP} \cap \mathrm{coNP}$中的集合组成的集合族属于两个类（的并）。由$\mathrm{DP}$中的集合组成的集合族是两个集合的交集，其中一个来自每个类。由于$\mathrm{DP}$包含$\mathrm{NP}$，这两个类相等当且仅当$\mathrm{NP} = \mathrm{coNP}$。
:::

::: proposition prop:phie-dp (DP 的完备集) {lean="none: Mathlib has no classes defined by time"}
设$C$在$\leq_p$意义下关于$\mathrm{NP}$是完备的。则集合$C_{\mathrm{DP}} = \{ \langle u, v \rangle : u \in C, \ v \notin C \}$在$\leq_p$意义下关于$\mathrm{DP}$是完备的。
:::

::: proof
由满足$u \in C$的配对$\langle u, v \rangle$组成的集合在$\mathrm{NP}$中，由满足$v \notin C$的配对组成的集合在$\mathrm{coNP}$中。二者的交集是$C_{\mathrm{DP}}$，所以$C_{\mathrm{DP}} \in \mathrm{DP}$。

设$A = L_1 \cap L_2$，其中$L_1 \in \mathrm{NP}$且$L_2 \in \mathrm{coNP}$。则$L_1 \leq_p C$，约化函数为$f$；又$\overline{L_2} \leq_p C$，约化函数为$g$。所以$x \in A$当且仅当$\langle f(x), g(x) \rangle \in C_{\mathrm{DP}}$。
:::

以$C = \mathrm{SAT}$而言，集合$C_{\mathrm{DP}}$常被称为 SAT-UNSAT。

::: proposition prop:phie-exact-independence (EXACT-INDEPENDENT-SET 对 DP 是完备的) {lean="none: Mathlib has no classes defined by time"}
集合 EXACT-INDEPENDENT-SET 中的配对 $\langle G, k \rangle$ 与 $\alpha(G) = k$ 在 $\leq_p$ 下对 $\mathrm{DP}$ 是完备的。
:::

思路：用两个图，其中一个被计算两次，所得的和能同时揭示两个答案。

::: proof
*隶属关系。* $\alpha(G) \geq k$属于$\mathrm{NP}$，且$\alpha(G) \leq k$属于$\mathrm{coNP}$（见@sec:phie-opening）。

*一个公式对应的图。* 设$\varphi$是 3-SAT 公式，有$m \geq 1$个子句（见@def:ckl-three-sat），设$G_\varphi$是@prop:ckl-independent-set对应的图，有$3m$个顶点。一个三角形中至多有一个独立集的顶点，所以$\alpha(G_\varphi) \leq m$，当且仅当$\varphi$可满足时取等号。设$G'_\varphi$是把$G_\varphi$加上$m - 1$个新顶点得到的图，新顶点之间没有边，每个新顶点与每个旧顶点之间都有一条边。独立集要么落在旧顶点部分，要么落在新顶点部分，所以$\alpha(G'_\varphi) = \max(\alpha(G_\varphi), m - 1)$。当$\varphi$可满足时，它等于$m$；否则为$m - 1$。

*约化。* 由@thm:ckl-three-sat和@prop:phie-dp可知，集合$C_{\mathrm{DP}}$在 3-SAT 下对$\mathrm{DP}$是完备的，$C$= 3-SAT 时即为此。我们把它约化到 EXACT-INDEPENDENT-SET。如果输入不是一个配对$\langle \varphi, \psi \rangle$，或$\varphi$不是 3-SAT 公式，就输出一个不属于该集合的固定配对。如果$\psi$不是这样的公式，就把它换成由关于$x_1, x_2, x_3$的全部$8$个子句组成的公式，这个公式不可满足。不含子句的公式换成$x_1 \vee x_2 \vee x_3$。现在设$\varphi$和$\psi$分别有$m_1 \geq 1$和$m_2 \geq 1$个子句。令$H$由$G'_\varphi$的两个副本和一个$G'_\psi$的副本组成，副本之间没有边，并令$k = 2 m_1 + m_2 - 1$。

$H$的独立数是它各部分独立数之和。所以$\alpha(H) = 2a + b$，其中$a \in \{m_1, m_1 - 1\}$，$b \in \{m_2, m_2 - 1\}$。四种情况分别给出值$2m_1 + m_2 - d$，其中$d = 0, 1, 2, 3$，每种情况一个，且$d = 1$当且仅当$a = m_1$且$b = m_2 - 1$时成立。所以$\alpha(H) = k$当且仅当$\varphi$可满足且$\psi$不可满足时成立。图$H$可在多项式时间内构造出来。
:::

## 对数级数量的提问

::: definition def:phie-few (少量提问与并行提问) {lean="none: Mathlib has no classes defined by time"}
1. $\mathrm{P}^{\mathrm{NP}[\log]}$是这样一类集合：它们可由一台确定性 oracle 机器在多项式时间内判定，该机器的 oracle 属于$\mathrm{NP}$，且提问次数很少。对常数$c$，机器对每个长度为$n$的输入至多问$c \log (n + 2)$个问题。
2. $\mathrm{P}_{\parallel}^{\mathrm{NP}}$是满足下列条件的集合$A$组成的类：存在集合$B \in \mathrm{NP}$、可在多项式时间内计算的函数$g$和集合$E \in \mathrm{P}$，使得对每个$x$，$g(x)$是词$u_1, \dots, u_m$组成的列表，并且$x \in A$当且仅当$\langle x, a_1 \cdots a_m \rangle \in E$，其中若$u_j \in B$则$a_j = 1$，否则$a_j = 0$。
:::

在第二类中，机器*并行*地问多项式多个问题：它在看到任何答案之前就把所有问题都算出来。

::: proposition prop:phie-parallel (少量提问等于并行提问) {lean="none: Mathlib has no classes defined by time"}
$\mathrm{P}^{\mathrm{NP}[\log]} = \mathrm{P}_{\parallel}^{\mathrm{NP}}$.
:::

::: proof
*$\mathrm{P}^{\mathrm{NP}[\log]} \subseteq \mathrm{P}_{\parallel}^{\mathrm{NP}}$。* 设$M$借助 oracle$B \in \mathrm{NP}$判定$A$，至多问$L = \lfloor c \log (n + 2) \rfloor$个问题，用时$p(n)$。函数$g$对每个词$a \in \{0, 1\}^L$运行一次$M$（输入$x$），用答案$a_j$代替 oracle 来回答问题$j$，并列出这些运行的所有问题。它在每次运行满$p(n)$步后，或在提出第$L + 1$个问题之前停下。词$a$共有$2^L \leq (n + 2)^c$个，所以$g$可在多项式时间内算出。其中某个词$a$保存着正确答案，所以$M$在 oracle$B$下的所有问题都在列表中。给定$x$和列表中各问题的答案，一台机器用同样方式运行$M$，并从列表中取出每个答案。所以“这次运行停机并接受”，即$E$，属于$\mathrm{P}$。

*$\mathrm{P}_{\parallel}^{\mathrm{NP}} \subseteq \mathrm{P}^{\mathrm{NP}[\log]}$。* 设$A$由$B$、$g$和$E$给出，并且有$m \leq p(n)$个问题。设$t$是满足$u_j \in B$的$j$的数目，也就是回答“是”的数目*统计*。设$B_1$是满足如下条件的对$\langle x, s \rangle$的集合：在$u_j$的$g(x)$个词中，至少有$s$个属于$B$。设$B_2$是满足$s$的指标$j$的$\langle x, s \rangle$的集合，具体如下：对每个这样的指标，$u_j \in B$，并且对恰在这些指标处取$a_j = 1$的词$a$，$\langle x, a \rangle \in E$。

两者均在$\mathrm{NP}$：证书列出了$s$个不同的索引$j$，并为每个$u_j \in B$提供一个证书。因此$B' = \{0w : w \in B_1\} \cup \{1w : w \in B_2\}$在$\mathrm{NP}$中。机器计算$g(x)$，并通过@ex:phie-binary-search的二分查找找到$t$，最多需要$\lceil \log (m + 1) \rceil$次问题询问$0 \langle x, s \rangle$至$B'$。然后它询问$1 \langle x, t \rangle$，并给出该答案。

由于恰有$t$个词$u_j$属于$B$，因此在定义$B_2$中，当$s = t$时的词$a$就是由正确答案组成的词。所以，$\langle x, t \rangle \in B_2$当且仅当$x \in A$。机器最多提出$\lceil \log (p(n) + 1) \rceil + 1 \leq c \log (n + 2)$个问题，其中$c$是常数。
:::

所以 $\mathrm{NP} \subseteq \mathrm{DP} \subseteq \mathrm{P}^{\mathrm{NP}[\log]} \subseteq \mathrm{P}^{\mathrm{NP}} = \Delta_2^p$。2026年12月25日，没有人知道这些包含关系中是否有真包含。

::: check chk:phie-few-questions
1. 证明数对$\langle G, k \rangle$与$\alpha(G) \neq k$属于$\mathrm{P}_{\parallel}^{\mathrm{NP}}$。它是否属于$\mathrm{DP}$？
2. 在@prop:phie-exact-independence的证明中，设$m_1 = 3$和$m_2 = 2$。$\alpha(H)$可以取哪些值？其中哪一个为$k$？
3. 在@prop:phie-parallel的证明第二部分中，为何机器必须在最后一个问题之前精确知道$t$？
:::
