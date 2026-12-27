---
title: 带预言机的类
---

F5 给机器配备一个预言机：一个集合$A$，机器可以向它提问，每个问题一步内得到回答（@def:ahier-oracle，@sec:pnp-relativize）。这里我们确定对时间有影响的细节。

## 拥有预言机的机器

::: definition def:phie-relativized (拥有预言机的类) {lean="none: Mathlib has no classes defined by time"}
一台*预言机*是@def:tihi-machine中的一台机器，多了一条磁带，即*查询磁带*，还多出三个状态$q_?$、$q_{\mathrm{yes}}$和$q_{\mathrm{no}}$。查询磁带的格子编号为$0, 1, 2, \dots$，开始时为空；它的带头像工作磁带的带头一样写入和移动。从格子$0$向左移动没有效果。设预言机为$A \subseteq \{0, 1\}^*$。*问题*是从格子$0$到第一个空格之间的词。从$q_?$出发，一步之内，若问题属于$A$，机器转到$q_{\mathrm{yes}}$；否则转到$q_{\mathrm{no}}$。同一步中，查询磁带变为空白，其带头回到格子$0$。

1. $\mathrm{P}^A$是确定性预言机在预言机为$A$时、在时间$p(n)$内判定的集合构成的类，其中$p$是多项式。$\mathrm{NP}^A$是非确定性预言机（@def:tihi-ntime）的同类，后者所有路径都在时间$p(n)$内停机。
2. 对集合类$\mathcal{C}$，$\mathrm{P}^{\mathcal{C}}$是各类$\mathrm{P}^A$（其中$A \in \mathcal{C}$）的并；类似地，$\mathrm{NP}^{\mathcal{C}}$同理，而$\mathrm{coNP}^{\mathcal{C}}$是$\mathrm{NP}^{\mathcal{C}}$中集合的补集构成的类。
3. 若$B \in \mathrm{P}^A$，则集合$B$在多项式时间内可归约到$A$，记作$B \leq_T^p A$。
:::

这些是带**预言机的类**和**多项式时间图灵归约**，后者是 F5（@def:ahier-turing-reducible）中的$\leq_T$，并有多项式时间界。

时间界为$p(n)$的机器只问长度至多$p(n)$的问题，并且至多问$p(n)$个。

::: proposition prop:phie-oracle-rules (预言机的规则) {lean="none: Mathlib has no classes defined by time"}
设$A$和$B$为集合。

1. $\mathrm{P}^A = \mathrm{P}^{\overline{A}}$，且$\mathrm{P}^A$对补集封闭。
2. 如果$A \leq_p B$，那么$\mathrm{P}^A \subseteq \mathrm{P}^B$和$\mathrm{NP}^A \subseteq \mathrm{NP}^B$。
3. 若$A$在$\leq_p$下对$\mathrm{NP}$完备，则$\mathrm{P}^A = \mathrm{P}^{\mathrm{NP}}$且$\mathrm{NP}^A = \mathrm{NP}^{\mathrm{NP}}$。
:::

::: proof
1. 一台用于$\mathrm{P}^{\overline{A}}$的机器在每道题后交换$q_{\mathrm{yes}}$和$q_{\mathrm{no}}$。一台用于补集的机器交换$q_{\mathrm{acc}}$和$q_{\mathrm{rej}}$。
2. 设$f$是约化，由时间$r(n)$内计算得到。每次提问$u$之前，新机器把$u$复制到工作磁带，在查询磁带上计算$f(u)$并提问。在时间界$p$下，至多$p(n)$次提问中的每次最多多耗$O(r(p(n)) + p(n))$步。
3. 每个$C \in \mathrm{NP}$都有$C \leq_p A$，所以由第2部分得$\mathrm{P}^C \subseteq \mathrm{P}^A$和$\mathrm{NP}^C \subseteq \mathrm{NP}^A$。其余包含关系成立，因为$A \in \mathrm{NP}$。
:::

## 预言机属于 NP 的一个例子

::: example ex:phie-binary-search (对独立数的二分搜索)
使用预言机 INDEPENDENT-SET，机器对$n$个顶点的图提问“$\alpha(G) \geq s$是否成立？”。它把可能取值保存在区间$[\mathit{lo}, \mathit{hi}]$中，初始为$[0, n]$。当$\mathit{lo} < \mathit{hi}$时，它询问$s = \mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor + 1$。回答“是”后令$\mathit{lo} = s$，回答“否”后令$\mathit{hi} = s - 1$。含$v$个值的区间变为至多含$\lceil v/2 \rceil$个值的区间。因此至多问$\lceil \log (n + 1) \rceil$次后只剩一个值，它就是$\alpha(G)$。

对于5阶循环，第一个问题是“$\alpha \geq 3$？”，答案是否；第二个问题是“$\alpha \geq 2$？”，答案是是（@fig:phie-oracle-tree）。现在$\mathit{lo} = \mathit{hi} = 2$。
:::

::: figure fig:phie-oracle-tree {fig=d14-phie-oracle-tree width=0.85}
对$5$个顶点的图的二分搜索。每次提问的右边缘代表回答“是”，叶子是$6$个可能取值。粗线路径对应 5-圈。
:::

因此，满足$\alpha(G) = k$的数对$\langle G, k \rangle$所构成的集合属于$\mathrm{P}^{\mathrm{NP}}$。

## 带预言机的层级

::: theorem thm:phie-oracle (带预言机的层级) {lean="none: Mathlib has no classes defined by time"}
对于每一个 $k \geq 0$，
$$ \Sigma_{k+1}^p = \mathrm{NP}^{\Sigma_k^p} \qquad \text{and} \qquad \Pi_{k+1}^p = \mathrm{coNP}^{\Sigma_k^p} . $$
:::

当$k = 1$时，机器按如下方式判定@sec:phie-opening第4题的补集。它猜一个门更少的电路$D$，向预言机提问“是否存在输入$a$使$D(a) \neq C(a)$？”，若回答为“否”则接受。

::: proof
第二个等式由第一个等式取补集得到。当$k = 0$时，预言机属于$\mathrm{P}$，而每个问题都是多项式的长度，所以机器自己就能在多项式时间内回答每个问题。因此$\mathrm{NP}^{\mathrm{P}} = \mathrm{NP} = \Sigma_1^p$。设$k \geq 1$。

*$\Sigma_{k+1}^p \subseteq \mathrm{NP}^{\Sigma_k^p}$。*设$A \in \Sigma_{k+1}^p$。与@thm:phie-collapse的证明一样，存在多项式$q$和集合$B \in \Pi_k^p$，使得$x \in A$恰好当存在长度为$q(|x|)$的$y$满足$\langle x, y \rangle \in B$时成立。集合$\overline{B}$属于$\Sigma_k^p$。带预言机$\overline{B}$的非确定性机器猜出$y$，把$\langle x, y \rangle$写入查询磁带，提出查询，并恰好当回答为“否”时接受。

*$\mathrm{NP}^{\Sigma_k^p} \subseteq \Sigma_{k+1}^p$.* 设$N$是一台非确定性判定$A$的 oracle 图灵机，使用 oracle$L \in \Sigma_k^p$，运行时间为$p = p(n)$。设$L$对应的非递减多项式为$q$，矩阵为$E$。设$c \in \{0, 1\}^p$是$N$的一个选择词，设$a \in \{0, 1\}^p$是一个声称答案的词。当$c$和$a$固定时，一台确定性机器在$x$上运行$N$，并对问题$j$给出答案$a_j$。它在$p$步后停止；到那时还没有停机的运行不接受。设$u_1, \dots, u_m$是该运行所问的问题序列，其中包含$m \leq p$和$|u_j| \leq p$。如果所有声称的答案都正确，即$a_j = 1$当且仅当$u_j \in L$对$j \leq m$成立，则该运行是$N$在 oracle$L$下的一条路径。因此，$x \in A$当且仅当存在$c$和$a$，使得该运行接受且所有声称的答案都正确。

以下所有量词词的长度均为$r = q(p)$，关于$u_j$的陈述只读取每个词的前$q(|u_j|)$个字母；这不会改变它的真假，如@prop:phie-rules的第 1 部分所述。一个“是”答案$a_j = 1$正确当且仅当
$$ \exists z_1^j \, \forall z_2^j \cdots \mathsf{Q} z_k^j \; \langle u_j, z_1^j \cdots z_k^j \rangle \in E , $$
有$k$个量词，以$\exists$开头。一个“否”答案$a_j = 0$正确当且仅当
$$ \forall w_1^j \, \exists w_2^j \cdots \overline{\mathsf{Q}} w_k^j \; \langle u_j, w_1^j \cdots w_k^j \rangle \notin E , $$
有$k$个量词，以$\forall$开头，其中$\overline{\mathsf{Q}}$是除$\mathsf{Q}$以外的另一个量词。把“是”答案的量词放在位置$1, \dots, k$，把“否”答案的量词放在位置$2, \dots, k + 1$。于是同一位置上的量词都相同：奇数位是$\exists$，偶数位是$\forall$。这些命题的变量互不相同，所以可以把量词一个接一个地移到最前面。这样得到
$$ x \in A \iff \exists (c, a, Z_1) \, \forall Z_2 \, \exists Z_3 \cdots \mathsf{Q}' Z_{k+1} \; \Psi , $$
其中$Z_i$由满足$i \leq k$的词$z_i^j$，以及满足$i \geq 2$的$w_{i-1}^j$组成，对$j = 1, \dots, p$。矩阵$\Psi$表明：使用$c$和$a$运行的$N$被接受，并且对每个$j \leq m$，$E$的条件对“是”答案或“否”答案成立。一台机器能在多项式时间内检查这一点。共有$k + 1$个块，以$\exists$开头，所以由@prop:phie-rules的第 1 部分得$A \in \Sigma_{k+1}^p$。
:::

所以$\Sigma_2^p = \mathrm{NP}^{\mathrm{NP}}$，由@prop:phie-oracle-rules的第 3 部分还得$\Sigma_2^p = \mathrm{NP}^{\mathrm{SAT}}$。

::: definition def:phie-delta (类 Delta) {lean="none: Mathlib has no classes defined by time"}
对于$k \geq 0$，设$\Delta_{k+1}^p = \mathrm{P}^{\Sigma_k^p}$。
:::

所以$\Delta_1^p = \mathrm{P}$和$\Delta_2^p = \mathrm{P}^{\mathrm{NP}}$。机器可以询问自己的输入，而确定性机器也是非确定性机器，所以$\Sigma_k^p \subseteq \Delta_{k+1}^p \subseteq \Sigma_{k+1}^p$。由@prop:phie-oracle-rules的第 1 部分，$\Delta_{k+1}^p$对补运算封闭，因此也成立$\Pi_k^p \subseteq \Delta_{k+1}^p \subseteq \Pi_{k+1}^p$。

对集合$A$，相对层级$\Sigma_k^{p, A}$和$\Pi_k^{p, A}$按@def:phie-hierarchy中的方式定义，只是把$\mathrm{P}$换成$\mathrm{P}^A$中的矩阵。本节以及@sec:phie-levels的证明都可相对化。所以$\Sigma_{k+1}^{p, A} = \mathrm{NP}^{\Sigma_k^{p, A}}$成立，且@thm:phie-collapse相对于$A$也成立。

::: check chk:phie-oracles
1. 这台机器按顺序提出问题$u_1 = 01$和$u_2 = 110$。它至少需要多少步，包括提问的步骤？
2. 在$k = 2$时对@thm:phie-oracle的证明中，哪个块包含“否”答案的词$w_1^j$？它使用哪种量词？
3. 为什么是$\mathrm{P}^{\mathrm{NP}} = \mathrm{P}^{\mathrm{coNP}}$？
:::
