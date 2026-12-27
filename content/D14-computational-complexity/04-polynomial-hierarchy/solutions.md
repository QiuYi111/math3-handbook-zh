---
title: 答案与解法
---

## 自我检测

::: answer chk:phie-opening
1. 第1题属于$\mathrm{NP}$，其中包含“存在一个含$k$个顶点的集合”。第2题属于$\mathrm{coNP}$，其中包含“对所有含$k + 1$个顶点的集合”。第3题同时使用了这两个量词。只有当$\mathrm{NP} = \mathrm{coNP}$时，它才属于$\mathrm{NP}$或$\mathrm{coNP}$，因为它是$\mathrm{DP}$的完全问题（@prop:phie-exact-independence，@pit:phie-dp）。
2. 证明不存在由$4$个顶点组成的独立集：在全部$\binom{6}{4} = 15$个由$4$个顶点组成的集合中，每个集合都含有边。
3. 它说：存在一个输入$a$，使得对每个门数更少的电路$D$，都有$D(a) \neq C(a)$。如果$C$的门数至少为$3$，那么$x_1 \wedge \neg x_1$和$x_1 \vee \neg x_1$的门数更少，其中一个是$C$在$a$处一致的。因此，该命题对这些$C$是错误的。
:::

::: answer chk:phie-levels
1. 设$n$为顶点数，并设$y_1$和$y_2$为顶点集合，它们分别写成由$n$个字母组成的串。则$\alpha(G) = k$当且仅当$\exists y_1 \, \forall y_2$成立：$y_1$是含$k$个顶点的独立集，而$y_2$不是含$k + 1$个顶点的独立集。由@prop:phie-rules的第1部分，取$\ell_i(x) = n$，可知该集合属于$\Sigma_2^p$。
2. 矩阵必须找到$\ell_i(x)$来切分这些串。若$|x| \geq 1$成立且编码为$\operatorname{bin}(|x|)$的机器在空串上停机，则令$\ell(x) = 1$；否则令$\ell(x) = 0$。令$D$为所有形如$\langle x, 1 \rangle$的对组成的集合。则$\exists y \in \{0, 1\}^{\ell(x)} \, \langle x, y \rangle \in D$成立当且仅当$\ell(x) = 1$成立。这个集合不可判定，因此不属于$\Sigma_1^p$。
3. 由@thm:phie-collapse，$\Sigma_j^p = \Pi_j^p = \Sigma_3^p = \mathrm{PH}$对所有$j \geq 3$成立，因此$\Delta_j^p = \mathrm{PH}$对$j \geq 4$成立。
:::

::: answer chk:phie-complete
1. 是的。最后一个量词是$\exists$，所以公式必须处于合取范式；它确实是合取范式，共有两个子句。对每个$x$，取$y = \neg x$时两个子句都为真，所以公式为真。
2. 最后一个量词块是$Y_3$，因为$k = 3$是奇数且最后一个量词是$\exists$。
3. $\mathrm{PH}$中的每个集合都属于某个$\Sigma_k^p$，而证明需要对$C$使用这一$k$：于是@prop:phie-rules的第4部分把整个$\mathrm{PH}$放进$\Sigma_k^p$。如果某个集合只对$\mathrm{PH}$是困难的，例如$\mathrm{TQBF}$，它可能不在$\mathrm{PH}$中，因此不能由此得到结论。
:::

::: answer chk:phie-oracles
1. $7$步：$2$用于书写$01$，$1$用于提问，$3$用于书写$110$，$1$用于提问。
2. 当$k = 2$时，回答“否”所需的量词位于$2$和$3$处。因此$w_1^j$属于$Z_2$，其中量词是$\forall$。
3. 由@prop:phie-oracle-rules的第1部分，$\mathrm{P}^A = \mathrm{P}^{\overline{A}}$成立，且$A \in \mathrm{NP}$成立当且仅当$\overline{A} \in \mathrm{coNP}$成立。因此，两个并集都是在同样的类$\mathrm{P}^A$上取的。
:::

::: answer chk:phie-few-questions
1. 并行询问“$\alpha(G) \geq k$？”和“$\alpha(G) \geq k + 1$？”，除非答案分别是“是”和“否”，否则接受。该集合是某个对$\mathrm{DP}$完备的集合的补集。因此，它属于$\mathrm{DP}$当且仅当$\mathrm{DP}$对补集封闭。截至2026年12月25日，还没有人知道它是否如此。
2. 将$a \in \{3, 2\}$和$b \in \{2, 1\}$代入$\alpha(H) = 2a + b$，得到$8$、$7$、$6$和$5$。这里$k = 7$，对应“$\varphi$可满足而$\psi$不可满足”的情形。
3. 当$s < t$时，关于$B_2$的证书可以只选取部分“是”的答案，于是字$a$的$0$是错的。当$s > t$时，这样的指标不存在。
:::

::: answer chk:phie-alternation
1. 用$h = 3$检验$(1, 3, 2)$和$(3, 5, 1)$。两者都正确，因为$11$有两个1，$01$有一个1。所以接受主张$(1, 5, 0)$：$1101$有三个1。
2. 一个通用选择把每条路径送入两个半部分之一，而路径不会返回。萨维奇的程序在一台机器上依次执行两次调用。它必须保留每一层的$C$、$D$、$E$和$i$，以便在第一次调用结束后继续。
3. 第二部分取$T(n) = n^k + 1$，它是时间可构造的：$\mathrm{SPACE}(n^k + 1) \subseteq \mathrm{ATIME}((n^k + 1)^2) \subseteq \mathrm{AP}$。
:::

::: answer chk:phie-fortnow
1. $\mathrm{Sol}$的输入头每次移动一格。先写出关于$x$的子句，子句$j < n$需要字母$x_{j+1}$，而$D$把自己的输入头停在该格上。
2. 于是 $ks \approx n^{0.9}$，但每一部分需要 $t/k \approx n^{1.9}$ 步。条件 $t \leq k^2 s$ 对 @lem:phie-cut 不成立。$Q$ 在长度为 $m \approx 2n$ 的输入上需要约 $n^{1.9}$ 的时间，而 @lem:phie-solver 给出的时间约为 $n^{2.28}$，这比 $n^2$ 大：并不矛盾。
3. 最后一台机器的时间是$n^{1.68}$乘以$\log n$的幂，它不是$O(n^{1.68})$。函数$f$也必须是时间可构造的，取整数值，并满足$f(n + 1) = o(g(n))$。任何严格介于$1.68$与$2$之间的指数都可行。
:::

::: answer chk:phie-two-oracles
1. $n_2 > 6$且$4n^2 < 2^n$。当$n = 7$时，$196 > 128$；当$n = 8$时，$256 = 256$。所以$n_2 = 9$，此时$324 < 512$。
2. $P_j$的处理过程需要问长度不超过$p_j(n_j)$的字。在长度$n_i$处、在条件$n_i \leq p_j(n_j)$下加入一个字，可能改变它的某个答案。对于次数较高的多项式所对应的较小的$j$，$p_j(n_j)$可能大于$p_{i-1}(n_{i-1})$。
3. 长度$3$的未被询问的最小的字，即$010$。
:::

## 练习题

::: solution exr:phie-three-problems
(a) $\exists y$：$y$是一个顶点表，其中相邻的顶点以及最后一个和第一个顶点之间有边相连。层级$1$，$\Sigma_1^p$。(b) $\forall y$：赋值$y$使某个项为真。层级$1$，$\Pi_1^p$。(c) $\forall \psi \, \exists a$：若$\psi$是比$\varphi$符号更少的公式，则$\psi(a) \neq \varphi(a)$。这里把$\psi$填充到$\varphi$的编码长度，$a$是对$\varphi$和$\psi$的变量的赋值。层级$2$，$\Pi_2^p$。每种情况下，长度的处理由@prop:phie-rules的第1部分完成。
:::

::: solution exr:phie-sigma-one
设$A \in \Sigma_1^p$，其中$q$且$D$。验证器$V(x, y)$检查$|y| = q(|x|)$和$\langle x, y \rangle \in D$。它的时间是$|\langle x, y \rangle| = 2|x| + 2 + q(|x|)$的多项式，因此属于$|x|$。反之，设$V$和$p$是$A$的验证器。把满足$|y| \leq p(|x|)$的字$y$编码为$y 1 0^{p(|x|) - |y|}$，其长度为$q(|x|) = p(|x|) + 1$。设$D$是满足如下条件的对$\langle x, z \rangle$的集合：$z$含有一个$1$，且$V(x, y) = 1$对$z$去掉最后的$1$后的字$y$成立。则$D \in \mathrm{P}$，且$x \in A$当且仅当$\exists z \in \{0, 1\}^{q(|x|)} \, \langle x, z \rangle \in D$。
:::

::: solution exr:phie-ph-pspace
设 $A \in \Sigma_k^p$ 与 $q$ 和 $D$。一台机器在带子上保持 $y_1, \dots, y_k$，并递归地求值量词。对于 $\exists y_i$，它按计数器的顺序遍历所有 $y_i$ 的取值，并在第一个使结果为“是”的取值处停止并回答“是”。对于 $\forall y_i$，它在第一个回答“否”的取值处停止并回答“否”。对于所有取值，它在时间上和空间上均能在 $r(2n + 2 + k \, q(n))$ 内决定 $\langle x, y_1 \cdots y_k \rangle \in D$。带子上存储 $k$ 字词以及每一层的一个比特。空间为 $O(k \, q(n) + n) + r(2n + 2 + k \, q(n))$，是一个多项式。因此，$\Sigma_k^p \subseteq \mathrm{PSPACE}$ 且 $\mathrm{PH} \subseteq \mathrm{PSPACE}$。时间约为 $2^{k q(n)}$ 次 $D$ 的运行。
:::

::: solution exr:phie-p-p
设$M$使用 oracle$A \in \mathrm{P}$在时间$p(n)$内决定$L$，并设机器$M_A$在时间$r(n)$内决定$A$，其中$r$非递减。一台没有 oracle 的机器来运行$M$。遇到询问$u$时，它把$u$复制到工作带，以该带为输入在$u$上运行$M_A$，然后用答案继续。由于$|u| \leq p(n)$且最多有$p(n)$次询问，时间是$O(p(n) (p(n) + r(p(n))))$。这说明$\mathrm{P}^{\mathrm{P}} \subseteq \mathrm{P}$；对非确定性机器$M$作同样的证明，可得$\mathrm{NP}^{\mathrm{P}} \subseteq \mathrm{NP}$。另一方向的包含关系成立，因为机器不必提问。
:::

::: solution exr:phie-p-np
我们用归纳法证明$\Sigma_k^p = \mathrm{P}$。当$k = 0$时，这就是定义。若$\Sigma_k^p = \mathrm{P}$，则由@thm:phie-oracle和@exr:phie-p-p得到$\Sigma_{k+1}^p = \mathrm{NP}^{\Sigma_k^p} = \mathrm{NP}^{\mathrm{P}} = \mathrm{NP} = \mathrm{P}$。没有 oracle 的情形：一个$\Sigma_{k+1}^p$集合形如$\exists y \, \langle x, y \rangle \in B$，其中$B \in \Pi_k^p$，且$\Pi_k^p = \mathrm{P}$，因为$\mathrm{P}$对取补封闭。所以它属于$\mathrm{NP} = \mathrm{P}$。
:::

::: solution exr:phie-ph-pspace-collapse
$\mathrm{TQBF} \in \mathrm{PSPACE} = \mathrm{PH}$，所以对某个$k$有$\mathrm{TQBF} \in \Sigma_k^p$。属于$\mathrm{PSPACE}$的每个集合都归约到$\mathrm{TQBF}$（@thm:spcx-tqbf），因此根据@prop:phie-rules的第4部分，它属于$\Sigma_k^p$。于是$\mathrm{PH} \subseteq \mathrm{PSPACE} \subseteq \Sigma_k^p \subseteq \mathrm{PH}$。由@cor:phie-complete-collapse、取$C = \mathrm{TQBF}$即得此结果。
:::

::: solution exr:phie-critical
设$\varphi$的子句为$C_1, \dots, C_m$，并设$\varphi_i$是把$C_i$从$\varphi$中去掉所得。设$L_1$是满足下述条件的码$\varphi$的集合：每个$\varphi_i$都可满足；证书是一列$m$个赋值，每个$\varphi_i$对应一个，所以$L_1 \in \mathrm{NP}$。设$L_2$是那些不是可满足公式的码的字，它属于$\mathrm{coNP}$。极小不可满足公式构成$L_1 \cap L_2$。
:::

::: solution exr:phie-last-assignment
(a) 依次求出$a_1, a_2, \dots$。固定$a_1, \dots, a_{i-1}$后，询问$\mathrm{SAT}$：在$x_1 = a_1, \dots, x_{i-1} = a_{i-1}, x_i = 1$下$\varphi$是否可满足；回答“是”就记$a_i = 1$，回答“否”就记$a_i = 0$。第一个询问检查$\varphi$是否可满足。共有$n + 1$次询问。所以$\mathrm{LASTBIT} \in \mathrm{P}^{\mathrm{NP}}$。

(b) 设$A \in \mathrm{P}^{\mathrm{NP}}$。根据@prop:phie-oracle-rules的第3部分，机器$M$使用 oracle$\mathrm{SAT}$在时间$p(n)$内决定$A$，最多有$p(n)$次询问。设$V$是确定性机器，它接收$x$、一个由$p(n)$个声称的答案组成的字$a$、一个比特$r$和字$w_1, \dots, w_{p(n)}$。它用答案$a_j$在$x$上运行$M$，运行$p(n)$步后停止，然后取该运行的答案$0$。若$r$是该运行的答案，且对每个被询问的问题$u_j$，当$a_j = 1$时$w_j$满足$u_j$，它就接受。如同@thm:phie-sigma-sat的证明，@thm:npcr-short-cook-levin给出一个合取范式公式$\psi_x$，其变量依次为$a$的变量、$r$，然后是其余变量。给定$a$、$r$和$w_j$的值时，公式$\psi_x$可满足当且仅当$V$接受。该公式可在多项式时间内算出。

最大的可满足赋值在$a$中给出正确的答案。假设$a_1, \dots, a_{j-1}$是正确的，那么$u_j$已固定。若$u_j \in \mathrm{SAT}$，则可以取一个可满足的$w_j$使$a_j = 1$成立，所以最大的赋值含有$a_j = 1$。若$u_j \notin \mathrm{SAT}$，则$a_j = 1$不可能。所以$a$是对的，于是$r$就是$M$在$x$上的答案。该公式可满足，取$a = 0 \cdots 0$和相应的$r$即可。所以$x \mapsto \langle \psi_x, p(n) + 1 \rangle$把$A$归约到$\mathrm{LASTBIT}$。
:::

::: solution exr:phie-np-cap-conp
设$N$使用 oracle$A \in \mathrm{NP} \cap \mathrm{coNP}$在时间$p(n)$内决定$L$。设$V_1$和$V_0$分别是$A$和$\overline{A}$的验证器。一台没有 oracle 的非确定性机器来运行$N$。遇到每个询问$u$时，它猜测一个答案和一个长度不超过$|u| \leq p(n)$中多项式的证书；答案为“是”时用$V_1$检查，答案为“否”时用$V_0$检查，检查失败就拒绝。每条存活的路径都有正确的答案。因此，该机器在多项式时间内接受$x$，当且仅当$N$使用 oracle$A$时接受。
:::

::: solution exr:phie-oracle-in-p
由@exr:phie-p-p得$\mathrm{P}^A = \mathrm{P}$，所以$\Sigma_k^{p, A}$的矩阵就是$\mathrm{P}$的集合，且$\Sigma_k^{p, A} = \Sigma_k^p$。同样地，$\mathrm{NP}^A = \mathrm{NP}$，所以由@thm:phie-oracle得$\mathrm{NP}^{\mathrm{NP}^A} = \mathrm{NP}^{\mathrm{NP}} = \Sigma_2^p$。
:::

::: solution exr:phie-alternating-path
设$R_0 = \{t\}$，并设$R_{i+1}$是$R_i$加上规则从$R_i$中引入的顶点。这些集合不断增长，所以对有$n$个顶点有$R_n = R_{n+1}$，且$R_n$满足规则，并包含在所有满足规则的集合中。所以$R = R_n$。

交替机保存一个顶点$v$和一个计数器$c$，两者各占$O(\log n)$格，初始为$v = s$，$c = n$。若$v = t$，它接受。若$c = 0$，或$v$是全称状态且没有后继，它拒绝。在存在状态$v$处，它在存在状态中逐位猜测一个数$w$；若$(v, w)$不是边，则拒绝。在全称状态$v$处，它在全称状态中选择$w$；若$(v, w)$不是边，则接受。然后以$w$和$c - 1$继续。对$c$作归纳可知：它接受$(v, c)$当且仅当$v \in R_c$。因此它在空间$O(\log n)$内决定该集合。

直接地：标记$t$，然后重复$n$次：对每个存在量顶点，若它有被标记的后继，就标记该顶点；对每个全称量顶点，若它的所有后继都被标记，就标记该顶点。这需要时间$O(n^3)$。这也可由$\mathrm{AL} = \mathrm{P}$（@cor:phie-ap）得出。
:::

::: solution exr:phie-turing-complete
$A \in \mathrm{NP}$，所以$\mathrm{NP}^A \subseteq \mathrm{NP}^{\mathrm{NP}} = \Sigma_2^p$。反之，$\Sigma_2^p = \mathrm{NP}^{\mathrm{SAT}}$。设$N$以时间$p(n)$用预言机$\mathrm{SAT}$判定$L$，且设$M$以时间$r(n)$用预言机$A$判定$\mathrm{SAT}$。运行$N$，并对每次提问$u$，把$M$运行在$u$上，同时在同一查询带上用预言机$A$。每次这样的运行耗时为$r(p(n))$加上复制$u$的时间，因此$L \in \mathrm{NP}^A$。
:::

::: solution exr:phie-all-words
设$w$是一个长度为$n$的字，$M$在输入$1^n$上使用预言机$\emptyset$时没有问及它。使用预言机$\{w\}$时，运行得到相同的回答，因此还是同一次运行，结果也相同。但正确答案不同：对$\emptyset$为否，对$\{w\}$为是。所以所有长度为$n$的字都会被问到，该运行至少提出$2^n$个问题。非确定性机器在每条路径上只需一个问题：它猜测$w$并提问。这就是证明@thm:phie-baker-gill-solovay中第$i$阶段需要$p_i(n_i) < 2^{n_i}$的原因。
:::

::: solution exr:phie-simulation
(a) 每一组$\mathrm{PSPACE} = \mathrm{P}^{\mathrm{TQBF}}$都在$\Sigma_k^{p, \mathrm{TQBF}}$中，对应一个忽略量词的矩阵。反之，设$A \in \Sigma_k^{p, \mathrm{TQBF}}$，其矩阵属于$\mathrm{P}^{\mathrm{TQBF}} = \mathrm{PSPACE}$（@thm:phie-baker-gill-solovay）。@exr:phie-ph-pspace的机器遍历量词变量的所有取值，并在多项式空间内判定该矩阵。因此$A \in \mathrm{PSPACE}$。

(b) 一个能相对化的证明表明，对每个预言机$X$都有$\Sigma_2^{p, X} \neq \Sigma_1^{p, X}$。对于$X = \mathrm{TQBF}$，（a）表明两个类都是$\mathrm{PSPACE}$。因此不存在这样的证明。模拟器逐步运行一台机器，并把每个问题算作一步，所以它对任何预言机都有效。同样的结论也适用于对机器列表进行对角线化。
:::

::: solution exr:phie-root-two
按照@thm:phie-fortnow的证明，用$g(n) = n^2 + 2$和$f(n) = \lfloor n^e \rfloor + 2$对满足$c (c + \varepsilon) < e < 2$的有理数$e$来做。设$L \in \mathrm{NTIME}(g) \setminus \mathrm{NTIME}(f)$。@lem:phie-solver把指数$c$和$\varepsilon$换成$1.2$和$0.2$，给出判定$L$的机器，其时间为$t \approx n^{2c}$，空间为$s \approx n^{2\varepsilon}$，均到$\log n$的幂为止。取$k \approx n^{c - \varepsilon}$，使得$k^2 s \approx t$。由于$c \geq 1$和$c (c + \varepsilon) < 2$，有$\varepsilon < 1 \leq c$，所以$k$增长。@lem:phie-cut给出$Q \in \mathrm{NTIME}(m + 1)$，其中$m \approx ks \approx n^{c + \varepsilon} \geq n$。以$Q$使用@lem:phie-solver时，时间约为$m^c \approx n^{c (c + \varepsilon)}$，而猜测$C$得到$L \in \mathrm{NTIME}(f)$，矛盾。对$\varepsilon \to 0$，条件变为$c^2 < 2$，所以只要$\varepsilon$足够小，每个$c < \sqrt{2}$都可以。
:::

::: solution exr:phie-sparse
设 $|S \cap \{0, 1\}^{\leq r}| \leq d(r)$为一个多项式 $d$，并设 $c(r)$为此数值，称为“人口普查”。满足 $c(r) \geq s$的对 $\langle 1^r, s \rangle$的集合位于 $\mathrm{NP}$中：一个证书列出 $s$个不同的长度不超过 $r$的 $S$的词，每个词附带其自身的证书。因此，一台拥有 $\mathrm{NP}$预言机的机器可通过约 $\log d(r)$次二分搜索找到 $c(r)$。

设$A \in \Sigma_2^p$，其中$x \in A$当且仅当$\exists y \, \langle x, y \rangle \in B$，这里$|y| = q(|x|)$且$B \in \mathrm{coNP}$。$B$的补集可归约到$\mathrm{SAT}$，所以$B \leq_T^p \mathrm{SAT} \leq_T^p S$。机器$M$在长度为$m$的输入上以时间$r(m)$使用预言机$S$判定$B$。判定$A$的确定性机器计算$m = 2|x| + 2 + q(|x|)$和计数$c(r(m))$。然后它向$\mathrm{NP}$提出一个问题，问的是一个字$y$和一个列表：列表含$c(r(m))$个不同的$S$中的字，长度都不超过$r(m)$，每个字附带一个证书。是否存在这样的$y$和这样的列表，使得当$M$恰好对列表中的字得到“是”的回答时，它能在$r(m)$步内接受$\langle x, y \rangle$？该列表就是$S$中长度不超过$r(m)$的全部字，所以这些回答是正确的。因此$A \in \mathrm{P}^{\mathrm{NP}} = \Delta_2^p$。所以$\Sigma_2^p \subseteq \Delta_2^p \subseteq \Pi_2^p$，由@thm:phie-collapse得$\mathrm{PH} = \Sigma_2^p = \Delta_2^p$。
:::

::: solution exr:phie-compute
这套包使用 Go 语言的 PCG 随机数生成器绘制图形，种子为$(n, 7)$。在超过$100$个图中，题量如下：对于$n = 16$，$\alpha$给出$495$，`Search`$400$和`Doubling`$600$题；对于$n = 32$，$639$、$500$和$602$；对于$n = 64$，$816$、$600$和$798$。`Search`问$\lceil \log (n + 1) \rceil$题或少一题。`Doubling`问关于$2 \log \alpha + 1$题。由于$\alpha(G)$在大多数此类图形中涉及$2 \log n$，因此`Doubling`问关于$2 \log \log n$题，并在大$n$时获胜，但尚未在$n = 64$时获胜。
:::

::: solution exr:phie-lean
对$j$作归纳，从$k$开始。设$\sigma_j \subseteq \sigma_k$。若$A \in \pi_j$，则$A^c \in \sigma_j \subseteq \sigma_k \subseteq \pi_k$，所以$(A^c)^c = A \in \sigma_k$。因此$\pi_j \subseteq \sigma_k$，且$\sigma_{j+1} = E(\pi_j) \subseteq E(\sigma_k) \subseteq \sigma_k$。

```lean
import Mathlib.Order.Monotone.Basic
import Mathlib.Order.BooleanAlgebra.Set

theorem collapse {β : Type*} (E : Set (Set β) → Set (Set β)) (hE : Monotone E)
    (σ π : ℕ → Set (Set β)) (hπ : ∀ k, π k = {A | Aᶜ ∈ σ k})
    (hσ : ∀ k, σ (k + 1) = E (π k)) (hmerge : ∀ k, E (σ k) ⊆ σ k)
    (k : ℕ) (h : σ k ⊆ π k) : ∀ j, k ≤ j → σ j ⊆ σ k := by
  intro j hj
  induction j, hj using Nat.le_induction with
  | base => exact fun _ hA => hA
  | succ j _ ih =>
    rw [hσ j]
    have hj : π j ⊆ σ k := by
      intro A hA
      rw [hπ] at hA
      have hc : Aᶜ ∈ π k := h (ih hA)
      rw [hπ] at hc
      simpa using hc
    exact (hE hj).trans (hmerge k)
```

在层级中，$\sigma_k$代表$\Sigma_{k+1}^p$，因为$E(\mathrm{P}) = \mathrm{NP}$。那里$E$是关于多项式长度单词的存在量词，而$E(\sigma_k) \subseteq \sigma_k$是@prop:phie-rules的第三部分。
:::
