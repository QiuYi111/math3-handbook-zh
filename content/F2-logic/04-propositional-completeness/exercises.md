---
title: 练习
---

::: exercise exr:psc-not-derivable {level=1}
用可靠性证明每个断言。给出反模型。

1. $p \to q \nvdash \neg p \to \neg q$
2. $\nvdash (p \to q) \to (q \to p)$
3. $\neg (p \wedge q) \nvdash \neg p$
4. $p \vee q, \ p \to r \nvdash r$
:::

::: exercise exr:psc-consistent-sets {level=1}
这些集合中哪些是一致的？对一致的集合，给出一个满足赋值；对不一致的集合，给出$\bot$的推导。

1. $\{p \vee q, \ \neg p, \ \neg q\}$
2. $\{p \to q, \ \neg q, \ p \vee q\}$
3. $\{p_n \vee p_{n + 1} : n \in \mathbb{N}\} \cup \{\neg p_n \vee \neg p_{n + 1} : n \in \mathbb{N}\}$
4. $\{p_0\} \cup \{p_n \to \neg p_{n + 1} : n \in \mathbb{N}\} \cup \{p_2 \to p_3\}$
:::

::: exercise exr:psc-maximal-basic {level=1}
设$\Gamma$是一个极大一致集。证明：

1. $\Gamma$包含每一个重言式；
2. 如果$\varphi \vee \psi \in \Gamma$和$\neg \varphi \in \Gamma$，那么$\psi \in \Gamma$；
3. $\neg (\varphi \wedge \psi) \in \Gamma$当且仅当 $\neg \varphi \in \Gamma$或 $\neg \psi \in \Gamma$；
4. 对每个$\varphi \in \Gamma$，集合$\Gamma \setminus \{\varphi\}$都不是极大一致的。
:::

::: exercise exr:psc-completeness-converse {level=2}
1. 证明@prop:psc-completeness-form的逆命题：若对所有$\Gamma$和$\varphi$，$\Gamma \models \varphi$蕴含$\Gamma \vdash \varphi$，则每个一致集都是可满足的。
2. 证明$\Gamma$不一致当且仅当$\Gamma \vdash \varphi$和$\Gamma \vdash \neg \varphi$对某个公式$\varphi$成立。
3. 证明$\Gamma$一致，当且仅当对每个$\varphi$，$\Gamma \nvdash \varphi \wedge \neg \varphi$。
:::

::: exercise exr:psc-iff-case {level=2}
第 3 章把$\varphi \leftrightarrow \psi$读作$(\varphi \to \psi) \wedge (\psi \to \varphi)$。设$\Gamma$是极大一致的。

1. 证明：$\varphi \leftrightarrow \psi \in \Gamma$当且仅当$\varphi$和$\psi$中恰有零个或两个在$\Gamma$中。
2. 利用$\wedge$的情形，推出真值引理（@lem:psc-truth-lemma）中$\leftrightarrow$的情形。
:::

::: exercise exr:psc-maximal-is-assignment {level=2}
对一个赋值$v$，令$\Gamma_v$是由满足$\overline{v}(\varphi) = 1$的公式$\varphi$组成的集合。

1. 设$\Gamma$是极大一致的，$v$是@sec:psc-completeness中的赋值。证明$\Gamma = \Gamma_v$。
2. 证明$v \neq u$蕴含$\Gamma_v \neq \Gamma_u$。
3. 由此得出，$v \mapsto \Gamma_v$是从赋值到极大一致集合的双射。
:::

::: exercise exr:psc-infinite-path {level=2}
对于每一个集合，判断它是否是二元字符串的树。对于每一个无限树，找出它的所有无限路径。

1. 包含下述字符串的集合：其中每个符号$1$后面要么紧跟一个$0$，要么它是最后一个符号。
2. 形如$0^n 1^m$的字符串，其中$m \leq n$，且$0^n$是由$n$个符号$0$组成的字符串。
3. 包含符号$0$的个数不少于符号$1$的个数的字符串。
4. 字符串$\sigma$，使得$\sigma$的每个前缀中，符号$1$的个数至多比符号$0$的个数多一个。
:::

::: exercise exr:psc-three-valued {level=2}
使用命题@prop:psc-peirce-not-intuitionistic的三种真值。

1. 证明$\nvdash_{\mathrm{i}} (\neg p \to \neg q) \to (q \to p)$。
2. 证明在每一种三值赋值下，$(p \to q) \vee (q \to p)$的值为$1$。是否可由此推出$\vdash_{\mathrm{i}} (p \to q) \vee (q \to p)$？
3. 证明在每一种三值赋值下，$\neg p \vee \neg \neg p$的值都为$1$。第2和第3部分对这种方法有何说明？
:::

::: exercise exr:psc-finite-cover {level=2}
设$\Gamma$是一组公式，使得每个赋值都至少满足$\Gamma$中的一个公式。证明存在有限个公式$\varphi_1, \dots, \varphi_k \in \Gamma$，使得$\varphi_1 \vee \dots \vee \varphi_k$为永真式。用@thm:psc-compactness处理集合$\{\neg \varphi : \varphi \in \Gamma\}$。
:::

::: exercise exr:psc-konig-from-compactness {level=3}
从紧致性定理证明柯尼希引理（@thm:psc-konig）。设$T$为一个无限二进制字符串树，对每个二进制字符串$\sigma$引入一个变量$p_\sigma$，读作“$\sigma$是路径的初始段”。写出一组公式$\Gamma$，表达以下三点：对每个$n$，路径上恰有一个长度为$n$的、属于$T$的字符串；路径上没有$T$之外的字符串；某个字符串在路径上，则它的各初始段也都在路径上。证明$\Gamma$是有限可满足的。
:::

::: exercise exr:psc-order-extension {level=3}
完成习题@ex:psc-order。

1. 证明：满足$\Gamma$的赋值在$X$上定义了一个全序$\preceq$，其中当$p_{x, y}$为真时$x \preceq y$成立，并且$x \leq y$蕴含$x \preceq y$。
2. 证明：有限集$Y$上的偏序关系包含在$Y$上的一个全序关系中。对$Y$的大小进行归纳，并利用最小元。
3. 证明$\Gamma$是有限满足的，并得出结论。
:::

::: exercise exr:psc-three-colors {level=3}
这里的图由顶点的可数集合$V$和边的集合$E$组成，每条边是由两个顶点组成的集合。用$k$种颜色着色，就是给每个顶点赋予$k$种颜色中的一种，且每条边两端的颜色不同。设$G$是一个图，使得$V$的每个有限子集$W$，连同$E$中两端都在$W$中的边，都能用$3$种颜色着色。证明$G$能用$3$种颜色着色。写出这组公式，并验证它的每个有限子集都是可满足的。
:::

::: exercise exr:psc-interpolation {level=3}
设$\models \varphi \to \psi$，并设$q_1, \dots, q_m$为同时出现在$\varphi$和$\psi$中的变量。插值式是一个公式$\chi$，其变量都在$q_1, \dots, q_m$中，且满足$\models \varphi \to \chi$和$\models \chi \to \psi$。用$\top$表示$\neg \bot$。

1. 假设变量$p$出现在$\varphi$中，但不出现在$\psi$中。设$\varphi' = \varphi[\top/p] \vee \varphi[\bot/p]$，其中代入了@sec:plf-substitution。证明$\models \varphi \to \varphi'$和$\models \varphi' \to \psi$。
2. 对$\varphi$中不出现在$\psi$中的每个变量，重复第1部分中的步骤，并由此得出插值式存在。
3. 当$\varphi$和$\psi$没有公共变量时，插值式是什么？
:::

::: exercise exr:psc-rows {level=3}
本题推导每个永真式，从而给出弱完备性的第二个证明。对于一个赋值$v$和一个变量$p$，若$v(p) = 1$，令$p^v = p$；若$v(p) = 0$，令$p^v = \neg p$。对于一个公式$\varphi$，若$\overline{v}(\varphi) = 1$，令$\varphi^v = \varphi$，否则令$\varphi^v = \neg \varphi$。

1. 设$\varphi$的变量为$p_1, \dots, p_n$。对每个$v$，通过对$\varphi$进行归纳，证明$p_1^v, \dots, p_n^v \vdash \varphi^v$。
2. 设$\varphi$为永真式。对每个$v$，证明$p_1^v, \dots, p_{n - 1}^v \vdash \varphi$，其中在$p_n \vee \neg p_n$上使用${\vee}\mathrm{E}$（@prop:pnd-excluded-middle）。重复这一过程，得出$\vdash \varphi$。
3. 对$n$个变量，第2部分使用了第1部分中的多少个推导？
:::

::: exercise exr:psc-craig {level=4 source=craig1957}
W. Craig 证明了谓词逻辑的一条插值定理，并利用它给出了 E. W. Beth 关于定义定理的一个新证明。本题证明这一应用在命题逻辑中的形式。设$\Gamma(p, q_1, \dots, q_m)$是含有所示变量的一组有限公式。设$\Gamma(p', q_1, \dots, q_m)$是把$p$替换为新变量$p'$后得到的同一组公式。假设
$$ \Gamma(p, q_1, \dots, q_m) \cup \Gamma(p', q_1, \dots, q_m) \models p \leftrightarrow p'. $$
这表示$\Gamma$由$q_1, \dots, q_m$的值决定了$p$的值。

1. 设$\gamma$和$\gamma'$分别为这两个集合中所有公式的合取。证明$\models (\gamma \wedge p) \to (\gamma' \to p')$。
2. 利用@exr:psc-interpolation求出公式$\chi$，使其变量都在$q_1, \dots, q_m$中，且满足$\Gamma(p, q_1, \dots, q_m) \models p \leftrightarrow \chi$。
3. 对$\Gamma = \{p \to (q_1 \wedge q_2), \ (q_1 \wedge q_2) \to p\}$和$\Gamma = \{p \vee q_1, \ \neg p \vee \neg q_1\}$分别求出$\chi$。
:::

::: exercise exr:psc-de-bruijn-erdos {level=4 source=debruijn1951}
兰兰和本证明了，当每个有限子图都有一个着色时，无限图可以用$k$种颜色着色。使用@exr:psc-three-colors的定义，但让$V$为任意大小的集合。

1. 用@thm:psc-lindenbaum-zorn以及关于@sec:psc-zorn中任意变量集的完备性定理证明该定理。
2. 证明：有限子图的条件不能减弱为——对每个有限子图，存在某个依赖于该子图的$k$，使它能用$k$种颜色着色。
3. 当平面中两点的距离是$1$时，用一条边连接这两点。证明：如果这个图没有用$k$种颜色的着色，那么平面中的某个有限点集，连同它们之间的边，也没有这样的着色。对$k = 2$给出这样的一个集合。
:::

::: exercise exr:psc-post {level=4 source=post1921}
E. Post 指出了命题逻辑完备性的另一种含义@post1921：不能把任何公式作为新的定律加入而不导致系统崩溃。设$\varphi$是一个不是永真式的公式。在自然演绎的规则中加入一条公理模式，允许每个实例$\varphi[\psi_1/p_1, \dots, \psi_n/p_n]$作为无假设的叶子出现。证明新系统能推出$\bot$。

1. 选择一个赋值$v$，使$\overline{v}(\varphi) = 0$成立。若$v(p_i) = 1$，把每个变量$p_i$替换为$\top = \neg \bot$；若$v(p_i) = 0$，则替换为$\bot$。证明实例$\varphi^\circ$在每种赋值下的值都是$0$。
2. 在旧系统中证明$\vdash \neg \varphi^\circ$成立，并得出结论。
:::

::: exercise exr:psc-compute-branch {level=2 compute=true}
使用 examples/F2/sat 中的函数`Branch`，或自己编写一个在部分赋值树中搜索的程序。

1. 在$\Gamma = \{p \vee q, \neg p, q \to r\}$中按顺序$r$、$q$、$p$运行。报告分支情况及节点数量。与@fig:psc-partial-assignments比较。
2. 设$\Gamma_n = \{p_n\} \cup \{p_n \to p_i : 1 \leq i < n\}$。分别按顺序$p_1, \dots, p_n$和$p_n, \dots, p_1$进行搜索，其中$n = 4, 8, 12, 16$。报告节点数，并解释这些数字。
:::
