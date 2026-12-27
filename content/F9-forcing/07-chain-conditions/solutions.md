---
title: 答案与解法
---

## 自我检测

::: answer chk:pcar-opening
1. 条件$\{(3, 1), (5, 0)\}$迫使$\dot{g}(3) = 1$和$\dot{g}(5) = 0$。
2. 考虑从$\omega$到$2$的所有函数。每个函数都是从$\omega_1$到$2$的可数部分函数，而且两个不同的函数在某个$n$处的取值不同。
3. 如果$\alpha$不是$M$中的基数，则$M$存在从某个$\beta < \alpha$到$\alpha$的函数。该函数也属于$M[G]$。
:::

::: answer chk:pcar-chain-condition
1. 由@prop:pcar-small，这个偏序集具有$\aleph_6$-cc性质。所以$\omega$以及从$\omega_6^M$开始的所有基数都保持不变。至于$\omega_1^M, \dots, \omega_5^M$，单凭大小什么也说明不了。
2. 只有在第3部分，当$\kappa = \theta$时。如果$\theta$是奇异基数，它是更小基数的上确界，而这个证明没有说明那些基数仍保持为基数。那时所有正则基数$\mu \ge \theta$都大于$\theta$，针对它们的证明保持不变。事实上$\theta$也保持不变：由@exr:pcar-least-theta可知，这样的偏序集具有$\theta'$-cc性质，其中$\theta' < \theta$是正则基数。
3. 它们是$\omega$、$\omega_3^M$和$\omega_4^M$。这个偏序集在$M$中大小为$\aleph_2$，因此具有$\omega_3$-cc，且使得$\omega_2^M$可数。
4. 这个偏序集是可数的，因此具有ccc性质，且两个模型中的基数相同。由@prop:pcar-power-bound与$\kappa = \omega_3$可得$2^{\aleph_3} \le \aleph_0^{\aleph_3} = \aleph_4$在$M[G]$中成立。所以$2^{\aleph_3} = \aleph_4$。
:::

::: answer chk:pcar-delta-system
1. 根是空集。如果所有$A_\delta$都是同一个集合$A$，那么$S'$在$A$的所有元素之上有一个稳定部分，而且在那里$A_\delta \cap \delta = A = R$成立。上面的各部分都是空的。
2. 集合$A_\delta \cap \delta$可以有$\mu$个元素。它在$\delta$中必须有界，为此$\delta$的共尾数必须大于$\mu$。一个共尾数为$\omega$的$\delta$的无限子集可以在$\delta$中共尾。
3. 这里$2^{<\omega_3} = 2^{\aleph_2} = \aleph_3$。因此该推论给出$\omega_4$-cc，从而对所有$\theta \ge \omega_4$给出$\theta$-cc。
4. 不对。对于$\alpha < \beta < \gamma$我们有$A_\alpha \cap A_\beta = \alpha$和$A_\beta \cap A_\gamma = \beta$。因此甚至这三个集合都不构成一个Δ系统。对于$\kappa = \omega_1$和$\theta = \omega_1$，该引理是错误的。
:::

::: answer chk:pcar-closed
1. 基数$\aleph_\omega$是奇异基数。取满足$|p_n| = \aleph_n$的条件$p_0 \subseteq p_1 \subseteq \dots$。下界包含$\bigcup_n p_n$。这个集合有$\aleph_\omega$个元素，所以不存在下界。序列的长度$\omega$小于$\aleph_\omega$。
2. 不。如果偏序集在某个条件之下是无原子的，那么该习题会给出那里一个不可数的反链。所以那些其延拓两两相容的条件$q$是稠密的。于是每个泛型滤子都包含于$M$，正如@exr:pcar-finite中那样。
3. 假设是$\lambda^{\aleph_2} = \lambda$。由@prop:cof-gch-powers，它成立当且仅当$\operatorname{cf} \lambda > \omega_2$。所以$\aleph_3$、$\aleph_{\omega + 1}$和$\aleph_{\omega_3}$满足它。而对$\aleph_\omega$和$\aleph_{\omega_1}$，它不成立。
4. 它添加了$\omega_1$的子集。它们的可数初段均在$M$中。
:::

::: answer chk:pcar-product
1. 在$\mathbb{Q}$上唯一的泛型滤子是$H = \{\mathbb{1}\}$，并且$M[H] = M$。该定理没有新内容：$G \times \{\mathbb{1}\}$是泛型的当且仅当$G$是泛型的。
2. 若$d \in M[c_0]$，则$c_1(n) = d(n) - c_0(n)$模$2$，故$c_1 \in M[c_0]$。但$c_1$是$M[c_0]$上的科恩实数，所以它不在$M[c_0]$中。
3. 是的。一对对的递减序列给出两个递减序列。它们各自的下界$p$和$q$给出对的下界$(p, q)$。
4. 交换每个条件中$0$和$1$的值。这是$\operatorname{Fn}(\omega, 2)$在$M$上的一个自同构，因此$c'$是$M$上的科恩实数。它属于$M[c]$，所以它不是$M[c]$上的实数。
:::

::: answer chk:pcar-knaster
1. 可数偏序集没有不可数子集，因此无需证明。
2. 节点$t_1$不位于$u = t_0$的下方或与之相等，所以$i = 1$。节点$u_1$在$t_0$上方，而$t_0$和$t_1$是同一层级的不可比节点。所以$t_1$和$u_1$不可比，并且这对元素在第二个位置上不相容。
3. 是的，偏序集$\operatorname{Fn}(\omega, 2)$是可数的，因此具有Knaster性质，而$\mathbb{P}_T$具有ccc。使用@prop:pcar-knaster的第一部分。
4. 是的，这个偏序集具有ccc性质，因此所有基数保持不变。
:::

::: answer chk:pcar-collapse
1. 这里$\kappa = \omega_2$，且$\operatorname{cf} \omega_{\omega_1} = \omega_1 < \omega_2$。所以$\rho = \omega_{\omega_1 + 1}$。这个偏序集消去了从$\omega_3$到$\omega_{\omega_1 + 1}$的所有基数。
2. 偏序集$\operatorname{Fn}(\omega, \omega_4)^M$的大小为$\aleph_4$，所以从$\omega_5^M$起的所有基数都保持，而$\omega_4^M$变为可数。
3. 在每种条件下，第$0$行都是空的，因为不存在小于$0$的序数。在第$1$行中，唯一可能的项是$0$。
4. $\omega_1^{M[G]} = \theta$，且$\omega_2^{M[G]}$是$\theta$在$M$中的后继基数。
:::

::: answer chk:pcar-proper
1. $X$的可数元素是$X$的子集。所以对每个稠密集$D \in X$都有$D \cap X = D$，并且每个条件都是主条件。
2. 不。由@exr:pcar-closed-antichain，在$p$之下存在不可数的反链。我们可以取$\mathbb{P}$的一个极大反链$A \in X$，它在$p$之下有不可数多个元素。设$D$是在$A$的某个元素之下的条件的集合。它是稠密的，且属于$X$。取$a \in A \setminus X$满足$a \le p$。某个元素$d \in D \cap X$在某个$a' \in A \cap X$之下，并且$a' \perp a$。所以$a$与$D \cap X$中的任何元素都不相容。
3. 在第1部分，要得到一个子模型$X$满足$\delta_X \in S$。$\delta_X$的集合包含一个闭无界集，而无界集可能错过一个闭无界集。
4. 是的。$S$是闭无界集，所以递减的条件序列的并集加上其上确界就得到下界。因此$\mathbb{C}_S$是$\sigma$-闭的，由@thm:pcar-proper它是恰当的。
:::

::: answer chk:pcar-computing
1. 选择$\gamma = 1$。$R = \{0\}$的群有$\{0, 1\}$、$\{0, 2\}$和$\{0, 3\}$，其上面的部分分别是$\{1\}$、$\{2\}$和$\{3\}$。集合$\{1, 2\}$在$R = \emptyset$的群中。
2. 三个集合构成一个以$\{9\}$为根的Δ系统，而查找者错过了它。对于$\gamma = 0$，所有集合都在同一组中，共享点$9$。对于$\gamma \ge 1$，两个集合仅当二者都没有低于$\gamma$的元素时才在同一组，而那时它们又共享$9$。所以查找者给出一个只有一个成员的系统。
3. 这里 $\operatorname{cf} \omega_{\omega + 1} = \omega_{\omega + 1}$，所以 $\rho = \aleph_{\omega + 1}$。$\aleph_0$、$\aleph_1$ 和 $\aleph_2$ 的名称不变。基数 $\aleph_3$、$\aleph_4$、$\aleph_\omega$ 和 $\aleph_{\omega + 1}$ 消失，$\aleph_{\omega + 2}$ 变为 $\aleph_3$。
:::

## 练习题

::: solution exr:pcar-finite
1. 最大的反链大小为$8$。长度为$3$的八个序列两两不相容。在任意反链中，把每个序列换成它的长度为$3$的延拓。不同的成员得到不同的延拓，所以至多有$8$个。偏序集是有限的，所以对所有无限$\theta$它具有$\theta$-cc性质。
2. 假设某个$p$没有这样的扩张。那么$p$有两个不相容的扩张$r_0$和$p_1$。条件$p_1$有两个不相容的扩张$r_1$和$p_2$，依此类推。对于$m < n$我们有$r_n \le p_{m + 1} \perp r_m$。因此$\{r_0, r_1, \dots\}$是一个无限反链，而$\mathbb{Q}$不具有$\omega$-cc。
3. 第2部分的条件集合$q$位于$M$中且是稠密的。设$q \in G$是其中的一个条件。我们断言$G = \{s : s \text{ is compatible with } q\}$，且该集合属于$M$。若$s \in G$，则$s$与$q$有公共扩展。反之，设$r \le s$与$r \le q$。所有满足$t \le r$或$t \perp r$的$t$的集合是稠密的，因此$G$存在这样的$t$。取$t' \in G$位于$t$之下且小于$q$。那么$t'$与$r$都是$q$的扩展，因此它们是相容的。故$t \perp r$不成立，且$t \le r \le s$成立。所以$s \in G$成立。
:::

::: solution exr:pcar-closed-antichain
设$p_\emptyset$为任意条件。若给定$p_s$，则存在$p_{s0}$和$p_{s1}$两个与$p_s$不相容的扩张。它们存在，因为$\mathbb{P}$是原子的。对于$x \in 2^\omega$，序列$(p_{x \restriction n})_{n \in \omega}$是递减的，因此有下界$p_x$。

设 $x \ne y$，设 $n$是第一个具有 $x(n) \ne y(n)$的位置。则 $p_x$与 $p_y$位于 $p_{x \restriction n}$的两个不相容扩张之下。因此 $p_x \perp p_y$。集合 $\{p_x : x \in 2^\omega\}$是一个大小为 $2^{\aleph_0}$的反链。这是不可数的，所以 $\mathbb{P}$不具有ccc。
:::

::: solution exr:pcar-powers
偏序集$\mathbb{P}$在$M$中大小为$\aleph_3$，具有$\omega_2$-cc性质，且所有基数均被保持。在@ex:pcar-aleph-three中我们看到$2^{\aleph_0} = \aleph_1$和$2^{\aleph_1} = \aleph_3$。

- 对于$\kappa = \omega_2$，该偏序集具有$\kappa^+$-cc，且在GCH下满足$|\mathbb{P}|^{\aleph_2} = \aleph_3^{\aleph_2} = \aleph_3$。由@prop:pcar-power-bound得$2^{\aleph_2} \le \aleph_3$。因此$2^{\aleph_2} = \aleph_3$。
- 对于$\kappa = \omega_3$我们得到$\aleph_3^{\aleph_3} = \aleph_4$。所以$2^{\aleph_3} = \aleph_4$。
- 对于$\kappa = \omega_4$我们得到$\aleph_3^{\aleph_4} = \aleph_5$。所以$2^{\aleph_4} = \aleph_5$。

所以$2^\mu = \mu^+$对于$\mu = \aleph_0, \aleph_2, \aleph_3, \aleph_4$，仅在$\mu = \aleph_1$时为假。
:::

::: solution exr:pcar-countable-product
集合$\mathbb{P} \times \mathbb{Q}$在$M$中是可数的，因此其中的所有反链都是可数的。它没有原子：如果$p_0 \perp p_1$是$p$的扩展，则$(p_0, q)$和$(p_1, q)$是$(p, q)$的不可兼容的扩展。

由@thm:fpos-countable-atomless可知，$\omega^{<\omega}$存在到$\mathbb{P} \times \mathbb{Q}$的稠密嵌入。偏序集$\operatorname{Fn}(\omega, 2)$是可数且无原子的，因此$\omega^{<\omega}$也存在到它的稠密嵌入。由@prop:fnam-dense-embedding知，这三个偏序集具有相同的泛延拓。由@thm:pcar-product可知，$M[G][H] = M[G \times H]$。这是在$\operatorname{Fn}(\omega, 2)$上由一个泛滤子产生的延拓，因此是$M[c]$对于一个科恩实数$c$。
:::

::: solution exr:pcar-theta-necessary
设$x, y, z$互不相同，且假设$A_x, A_y, A_z$构成以$R$为根的Δ系统。对于$x \ne y$，令$k$为首次满足$x(k) \ne y(k)$的位置。则$A_x \cap A_y = \{x \restriction n : n \le k\}$成立。因此根决定了$k$，且$k$对三个配对而言均相同。于是$x(k)$、$y(k)$和$z(k)$是$\{0, 1\}$中的三个不同元素，矛盾。

至少有$\aleph_2$个集合$A_x$，每个都是可数的。因此该引理对$\kappa = \omega_1$和$\theta = \omega_2$不成立。不成立的假设是$|\omega_1|^{\aleph_0} < \aleph_2$。
:::

::: solution exr:pcar-suslin-branch
假设$\dot{b}$是一个名称，且$p$迫使$\dot{b}$是$\check{T}$的一个闭包分支。我们在$M$中工作。

*两个不同的节点。* 设 $q \le p$。假设对于每个 $\alpha < \omega_1$，所有延伸 $q$ 在第 $\alpha$ 层决定节点 $\dot{b}$ 的延伸都给出相同的节点 $b_\alpha$。对于 $\alpha < \beta$ 某个延伸 $q$ 同时决定这两个节点，因此 $b_\alpha <_T b_\beta$。那么 $\{b_\alpha : \alpha < \omega_1\}$ 是 $M$ 中的一个闭包分支，矛盾。所以 $q$ 存在两个延伸，它们在同层强制进入 $\dot{b}$ 的不同节点。

*条件树。* 我们为 $p_s \le p$ 构造 $s \in 2^{<\omega}$ 的条件，可数序数 $\alpha_0 < \alpha_1 < \dots$ 和节点 $t_s$。条件 $p_s$ 要求 $t_s$ 是 $\dot{b}$ 在第 $\alpha_n$ 层的节点，其中 $n$ 是 $s$ 的长度。假设这一过程已完成于长度 $n$。每个 $2^n$ 个条件 $p_s$ 都有两个延伸，它们在某一层 $\beta_s$ 上强制不同的节点。设 $\alpha_{n + 1}$ 大于 $\alpha_n$ 且大于所有 $\beta_s$。将这些条件全部延伸，使其决定第 $\alpha_{n + 1}$ 层的节点，称为 $p_{s0}$ 和 $p_{s1}$。则 $t_{s0} \ne t_{s1}$，因为这些节点位于第 $\beta_s$ 层不同节点之上。

*节点过多。* 设$\alpha = \sup_n \alpha_n < \omega_1$。对$x \in 2^\omega$，设$q_x$是$p_{x \restriction n}$的下界，它也决定$\dot{b}$在$\alpha$层上的节点$u_x$。则$u_x$在所有的$t_{x \restriction n}$之上。对$x \ne y$，我们得到$u_x \ne u_y$。所以$\alpha$层至少有$2^{\aleph_0}$个节点。但它是可数的，矛盾。

兰兰树没有不可数链，所以它在$M$中没有闭包分支。具有可数层次的树的不可数分支是闭包的。
:::

::: solution exr:pcar-sigma-stationary
我们在$M$中工作。让$p$使$\dot{C}$成为$\check{\omega}_1$中的一个俱乐部集。设$p_0 = p$和$\gamma_0 = 0$。给定$p_\alpha$和$\gamma_\alpha$，选取$p_{\alpha + 1} \le p_\alpha$和$\gamma_{\alpha + 1} > \gamma_\alpha$满足$p_{\alpha + 1} \Vdash \check{\gamma}_{\alpha + 1} \in \dot{C}$。这是可能的，因为$p_\alpha$迫使$\dot{C}$是无界的。对于极限序数$\alpha < \omega_1$，令$p_\alpha$为$(p_\xi)_{\xi < \alpha}$的下界，并令$\gamma_\alpha = \sup_{\xi < \alpha} \gamma_\xi$。条件$p_\alpha$迫使$\gamma_\alpha$是$\dot{C}$中元素的极限。所以$p_\alpha \Vdash \check{\gamma}_\alpha \in \dot{C}$。

集合$\{\gamma_\alpha : 0 < \alpha < \omega_1 \text{ a limit ordinal}\}$是$M$中的一个俱乐部。因此它有一个元素$\gamma_\alpha \in S$。然后$p_\alpha \le p$迫使$\dot{C} \cap \check{S} \ne \emptyset$。在$p$的每个扩展之下，也存在这样的条件，由相同的构造可知。所以$S$与$M[G]$中的每个俱乐部相交。由@thm:pcar-closed知，$\omega_1$在两个模型中相同。
:::

::: solution exr:pcar-chain-union
假设$M[H]$包含所有$M_n$，其中$H$在$\mathbb{P} \in M$上关于$M$是通用的。设$\mu$是$M$中的一个不可数正则基数，且满足$|\mathbb{P}| < \mu$。那么$\mathbb{P}$在$M$中具有$\mu$-cc。由@thm:pcar-cc可知，序数$\mu$是$M[H]$中的一个基数，且在那里是不可数的。

有一个$n$包含$\delta_n \ge \mu$。$G_n$的并集是一个从$\omega$到$\delta_n$的函数，并且属于$M_{n + 1} \subseteq M[H]$。所以$\mu$在$M[H]$中是可数的，矛盾。

每一个$M_n$都是ZFC的一个可数传递模型，其序数为$M$。因此，这个序列是ZFC的一系列模型，且每一步都不表明极限模型是无法达到的。
:::

::: solution exr:pcar-no-amalgam
设$D_0, D_1, \dots$为$\operatorname{Fn}(\omega, 2)$在$M$中的所有开稠密子集的列表。该列表存在，因为$M$是可数的。我们在越来越大的有限集合上定义$c$和$d$。设$k_0 = 0$。假设$c$和$d$在$k = k_n$之下已定义。

- 将$c \restriction k$扩展为一个定义在序数$l \ge k$上的条件$D_n$。这定义了下面的$c$$l$。令$d(i) = 0$对于$k \le i < l$，令$d(l) = 1$，并令$c(l) = z(n)$，其中$z$读作映射到$2$。
- 将 $d \restriction (l + 1)$ 延伸为一个在序数 $m \ge l + 1$ 为定义域的 $D_n$ 的条件。这定义了位于 $m$ 之下的 $d$。令 $c(i) = 0$ 对应 $l + 1 \le i < m$，令 $c(m) = 1$ 和 $d(m) = 0$。令 $k_{n + 1} = m + 1$。

$c$与$d$的有限部分均包含于每一个$D_n$中。因此，它们都是相对于$M$的科恩实数。

假设一个传递模型$N$包含$c$和$d$。在$N$中我们再次找到$z$。如果$k = k_n$是已知的，那么$l$是$k$之后的第一个具有$d(l) = 1$的地方，并且$z(n) = c(l)$。接下来，$m$是$l$之后第一个具有$c(m) = 1$的地方，并且$k_{n + 1} = m + 1$。因此$z \in N$成立。它编码了一个$\omega$的良序，且由@thm:absm-recursion可知，这个良序的类型属于$N$。这个类型是最小的不在$M$中的序数。所以$N$比$M$有更多的序数。特别地，$N$不是$M$的泛泛扩张。
:::

::: solution exr:pcar-cohen-knaster
1. 设 $\mathbb{P} = \bigcup_{n < \omega} C_n$，其中心集为 $C_n$，且 $X \subseteq \mathbb{P}$是不可数的。某些 $X \cap C_n$是不可数的，且其中任意两个元素都是相容的。
2. 偏序集$\operatorname{Fn}(\omega, 2)$是可数的，且每个集合$\{p\}$是中心化的。
3. 设 $(s_0, e_0), \dots, (s_{k - 1}, e_{k - 1})$ 是一个有限的二元组列表，其中 $s_i \in 2^{<\omega}$，$e_i \in 2$，且邻域 $N_{s_i}$ 两两不相交。设 $C$ 为所有这样的条件 $p$ 的集合：每个 $x \in \operatorname{dom}(p)$ 都落在某个 $N_{s_i}$ 中，且 $p(x) = e_i$。在 $\bigcup_i N_{s_i}$ 上，$C$ 中的所有条件都是同一个函数的组成部分。因此，其中有限多个条件的并集仍是一个条件，且 $C$ 是中心化的。

   设 $p$ 为任意条件。它的定义域是 $2^\omega$ 的有限子集，因此它的各点有互不相交的邻域 $N_s$。结合 $p$ 的取值，我们得到一个列表，其集合 $C$ 包含 $p$。这样的列表只有可数多个。所以 $\operatorname{Fn}(2^\omega, 2)$ 是可数多个中心化集合的并。
:::

::: solution exr:pcar-collapse-cohen
对 $\alpha = \omega \cdot \xi + k$，记 $e(\alpha) \in \{0, 1\}$ 为 $k$ 的奇偶性。对 $\operatorname{Fn}(\omega, \omega_1)$ 中的条件 $p$，令 $\bar{p} = e \circ p$。它是 $\operatorname{Fn}(\omega, 2)$ 的一个条件。

设 $D \in M$ 在 $\operatorname{Fn}(\omega, 2)$ 中稠密，并设 $D'$ 为由满足 $\bar{p} \in D$ 的 $p$ 组成的集合。它属于 $M$，并且是稠密的：任给 $p$，取 $d \in D$ 使 $d \supseteq \bar{p}$。让 $p'$ 延拓 $p$，在 $n \in \operatorname{dom}(d) \setminus \operatorname{dom}(p)$ 上令 $p'(n) = d(n)$。由于 $e(0) = 0$ 且 $e(1) = 1$，我们有 $\bar{p}' = d$。所以 $G$ 中有元素 $p$ 满足 $\bar{p} \in D$，而 $\bar{p}$ 是 $c$ 的有限部分。因此 $c$ 是 $M$ 上的科恩实数。

这些模型不同。由 ccc 可知，$\omega_1^M$ 在 $M[c]$ 中不可数，而在 $M[G]$ 中可数。
:::

::: solution exr:pcar-levy-homogeneous
设 $p$ 和 $q$ 是条件。设 $\pi$ 是 $\kappa$ 的一个置换。定义
$$ i_\pi(p) = \{((\alpha, \pi(\xi)), \eta) : ((\alpha, \xi), \eta) \in p\} . $$
第$\alpha$行的值保留在第$\alpha$行，因此$i_\pi(p)$是一个条件。映射$i_\pi$在两个方向上都保持$\subseteq$，且具有逆映射$i_{\pi^{-1}}$。所以它是一个自同构。

设 $a$ 是 $\operatorname{dom}(p)$ 中所有第二坐标组成的集合，$b$ 则是 $q$ 中所有第二坐标组成的集合。二者的大小都小于 $\kappa$。因此存在 $\kappa$ 的一个置换 $\pi$ 满足 $\pi[a] \cap b = \emptyset$：取一个大小为 $|a|$ 的集合 $b' \subseteq \kappa \setminus (a \cup b)$，交换 $a$ 与 $b'$，并保持其余点不动。那么 $\operatorname{dom}(i_\pi(p))$ 与 $\operatorname{dom}(q)$ 不相交。所以 $i_\pi(p) \cup q$ 是条件，且 $i_\pi(p)$ 与 $q$ 相容。
:::

::: solution exr:pcar-least-theta
记 $s = s(\mathbb{P})$。每条反链的大小都小于 $s$，且对每个基数 $\mu < s$，都存在大小为 $\mu$ 的反链。对 $s(p)$ 以及 $p$ 以下的条件，同样成立。若 $q \le p$，则 $s(q) \le s(p)$。

1. 给定 $p$。在 $q \le p$ 中取一个使 $s(q)$ 最小的。那么 $q$ 的所有扩张都有相同的数，所以 $q$ 是稳定的。于是反链 $W$ 是 $\mathbb{P}$ 的一条极大反链，并且 $|W| < s$。
2. *设 $s = \omega$。* 由稳定性，对一切 $q \le p$ 都有 $s(q) = \omega$，因此每个 $q \le p$ 都有两个不相容的扩张。与 @exr:pcar-finite 中一样，我们得到 $p$ 下方的一条无限反链。这与 $s = \omega$ 矛盾。

   *设 $s$ 是奇异的。* 设 $\lambda = \operatorname{cf} s < s$，并设 $(s_i)_{i < \lambda}$ 是小于 $s$、上确界为 $s$ 的基数序列。由于 $\lambda < s(p)$，存在一条位于 $p$ 下方的反链 $\{q_i : i < \lambda\}$。由稳定性 $s(q_i) = s > s_i$。因此存在一条位于 $q_i$ 下方、大小为 $s_i$ 的反链 $A_i$。当 $i \ne j$ 时，$A_i$ 中每个元素都与 $A_j$ 中每个元素不相容。所以 $\bigcup_i A_i$ 是大小为 $s$ 的反链。这是矛盾。
3. 设 $\nu$ 是满足 $p \in W$ 的 $s(p)$ 的上确界。设 $A$ 为任意一条反链。每个 $a \in A$ 都与某个 $p \in W$ 相容，我们取 $a$ 与这个 $p$ 的一个公共扩张 $a'$。当 $a$ 不同时，相应的 $a'$ 互不相容。所以 $A$ 中属于 $p$ 的元素少于 $s(p)$ 个，并且 $|A| \le |W| \cdot \nu$。

   *设 $s = \omega$。* 那么 $W$ 有限，且所有 $s(p)$ 都有限。因此每条反链的大小至多为 $|W| \cdot \nu < \omega$，这与 $s = \omega$ 矛盾。

   *设 $s$ 是奇异的。* 若 $\nu < s$，则 $|W| \cdot \nu < s$。基数 $s$ 是极限基数，所以有某个 $\mu < s$ 大于这个乘积，也就没有大小为 $\mu$ 的反链。这是矛盾。所以 $\nu = s$。设 $\lambda$ 和 $(s_i)_{i < \lambda}$ 如第 2 部分中那样。用递归选取互不相同的 $p_i \in W$，使 $s(p_i) > s_i$。这是可行的：对 $j < i$，数 $s(p_j)$ 都小于 $s$，它们的个数少于 $\lambda = \operatorname{cf} s$，所以它们有上界 $s$。在每个 $p_i$ 下方取一条大小为 $s_i$ 的反链。这些反链的并是大小为 $s$ 的反链，矛盾。
:::

::: solution exr:pcar-shooting-complement
1. 设 $\delta = \delta_X \notin S$，并设 $q$ 是 $X$ 的主条件。取 $r \le q$ 使 $\max r > \delta$。设 $\beta < \delta$。集合 $E_\beta = \{c : \max c > \beta\}$ 是稠密的，并且属于 $X$。因此有 $d \in E_\beta \cap X$ 与 $r$ 相容。$d$ 与 $r$ 中有一个是另一个的初始段。由于 $d \in X$，我们有 $\max d \in X \cap \omega_1 = \delta$。所以 $d$ 是 $r$ 的初始段，而 $\max d$ 是 $r$ 中的元素，满足 $\beta < \max d < \delta$。对每个 $\beta < \delta$ 都是如此。因此 $\delta$ 是闭集 $r$ 的极限点，且 $\delta \in r \subseteq S$。这是矛盾。
2. 设 $S' \subseteq S$ 在 $M$ 中是平稳的，并设 $p$ 迫使 $\dot{C}'$ 是 club。取 $E$ 如 @thm:pcar-proper 证明第 3 部分中那样，现在针对 $\mathbb{C}_S$ 和 $\dot{C}'$。由于 $S'$ 是平稳的，存在可数的 $X \preccurlyeq H(\theta)$，满足 $S, \mathbb{C}_S, p, E \in X$ 和 $\delta_X \in S'$。设 $D_0, D_1, \dots$ 列出 $X$ 中的稠密集。与 @thm:pcar-club-shooting 的证明中一样，存在 $X$ 中的递减序列 $p = p_0 \ge p_1 \ge \dots$，满足 $p_{n + 1} \in D_n$，且其最大值收敛到 $\delta_X$。它的并连同 $\delta_X \in S$ 是一个条件 $q$。对每个 $n$，它都在 $D_n \cap X$ 中某个元素之下，所以它是主条件。@thm:pcar-proper 证明的结尾表明 $q \Vdash \check{\delta}_X \in \dot{C}'$。所以 $q$ 迫使 $\dot{C}'$ 与 $S'$ 相交。
3. 若 $S' \cap S$ 在 $M$ 中是平稳的，则由第 2 部分，它在 $M[G]$ 中也是平稳的，$S'$ 也一样。否则，有某个 club $E \in M$ 与 $S' \cap S$ 不相交。在 $M[G]$ 中，集合 $E \cap C$ 是一个 club，并且 $C \subseteq S$。所以 $E \cap C$ 与 $S'$ 不相交，$S'$ 不是平稳的。
:::

::: solution exr:pcar-sigma-size
*大反链。* 设 $r \in \mathbb{P}$。位于 $r$ 下方的条件构成一个无原子的 $\sigma$-闭偏序集。由 @exr:pcar-closed-antichain 和 CH，在 $r$ 下方有大小为 $\aleph_1$ 的反链。

*嵌入。* 设 $i(\emptyset) = \mathbb{1}$。设 $\alpha < \omega_1$，设 $s: \alpha \to \omega_1$，并设 $i$ 定义在所有满足 $\beta \le \alpha$ 的 $s \restriction \beta \in \mathbb{T}$ 上，使得更长的函数取到更强的值。设 $L_s$ 为位于所有这些值之下的一切条件组成的集合。它非空，因为 $\mathbb{P}$ 是 $\sigma$-闭的。它是开集。设 $D_s$ 为满足 $q \le p_\alpha$ 或 $q \perp p_\alpha$ 的 $q \in L_s$ 组成的集合。$L_s$ 的每个元素在 $D_s$ 中都有扩张，且 $D_s$ 是开的。所以 $D_s$ 包含一条大小为 $\aleph_1$ 的反链，我们把它扩充为 $L_s$ 的一条极大反链 $A_s \subseteq D_s$。它的大小为 $\aleph_1$，因为 $|\mathbb{P}| = \aleph_1$。设 $\xi \mapsto i(s \cup \{(\alpha, \xi)\})$ 是从 $\omega_1$ 到 $A_s$ 上的一一映射。这就用递归定义了 $\mathbb{T}$ 上的 $i$。

*序与不相容。* 若 $t \supseteq s$，则 $i(t) \le i(s)$。若 $t$ 与 $t'$ 不相容，设 $\alpha$ 是它们首次不同的位置，且 $s = t \restriction \alpha$。那么 $i(t)$ 与 $i(t')$ 位于 $A_s$ 中两个不同元素之下。所以 $i(t) \perp i(t')$。

*稠密性。* 设 $r \in \mathbb{P}$，并设 $\alpha < \omega_1$ 满足 $p_\alpha = r$。我们构造函数 $t: \alpha + 1 \to \omega_1$ 和位于 $r$ 下方的递减序列 $(r_\beta)_{\beta \le \alpha}$，并满足 $r_\beta \le i(t \restriction (\beta + 1))$。假设在 $\beta$ 以下已经完成。设 $r'$ 是 $r$ 以及所有满足 $\eta < \beta$ 的 $r_\eta$ 的下界。那么 $r' \in L_{t \restriction \beta}$。由于 $A_{t \restriction \beta}$ 是极大反链，$r'$ 与它的某个元素相容。这个元素给出 $t(\beta)$，而 $r_\beta$ 是一个公共扩张。最终 $r_\alpha$ 位于 $i(t)$ 之下，也位于 $p_\alpha$ 之下。由 $D_{t \restriction \alpha}$ 的选取，条件 $i(t)$ 要么在 $p_\alpha$ 之下，要么与它不相容。所以 $i(t) \le p_\alpha = r$。

*结尾。* 所以 $i$ 是一个稠密嵌入。偏序集 $\operatorname{Fn}(\omega_1, 2, \omega_1)$ 无原子、是 $\sigma$-闭的，其大小为 $\aleph_1^{\aleph_0} = 2^{\aleph_0} = \aleph_1$。所以 $\mathbb{T}$ 也稠密嵌入到其中。由 @thm:fpos-completion 可知，三个完备化同构。

兰兰指出$\operatorname{Fn}(\omega_1, 2, \omega_1)$的大小为$\aleph_1$，且反链具有正确的大小。事实上，兰兰的结论可以从其他假设中推出：$\mathbb{P}$存在一个大小为$2^{\aleph_0}$的反链，且仅有$\aleph_1$个元素。
:::

::: solution exr:pcar-not-proper
1. 集合$T$在$\omega_2$中是平稳的，因此它是无界的。给定$c$，取一个$s \in T$，满足$s > \beta$和$s > \max c$。那么$c \cup \{s\}$是$c$在集合中的一个扩张。
2. 构造一个连续递增的初等子模型链$(N_\xi)_{\xi < \omega_2}$，它们是$H(\theta)$的子模型，大小为$\aleph_1$，满足$T, \mathbb{P} \in N_0$、$\omega_1 \subseteq N_0$和$\xi \in N_{\xi + 1}$。对于$\alpha \in N_\xi \cap \omega_2$，在$N_\xi$中存在从$\omega_1$到$\alpha + 1$的满射。因此$\alpha \subseteq N_\xi$成立，且$\delta_\xi = N_\xi \cap \omega_2$是小于$\omega_2$的序数。所有$\delta_\xi$构成的集合是$\omega_2$中的一个闭无界集。因此某个$\delta_\xi$属于$T'$，我们取$N = N_\xi$和$\delta = \delta_\xi$。

   我们有$\operatorname{cf} \delta = \omega$。因此存在一个可数集合$a \subseteq \delta$，它在$\delta$中是共尾的。由@thm:lsk-downward可知，存在一个可数的$X \preccurlyeq N$，满足$T, \mathbb{P} \in X$和$a \subseteq X$。于是$\sup(X \cap \omega_2) = \delta$，且$X \preccurlyeq H(\theta)$。

   设$q$是$X$的一个主条件。取$r \le q$，满足$\max r > \delta$。对于$\beta \in X \cap \omega_2$，第1部分中的集合属于$X$。因此它有一个元素$d \in X$与$r$相容，且$\beta < \max d < \delta$。所以$d$是$r$的初始部分，且$\max d \in r$。这对$\delta$的一个共尾子集中的所有$\beta$都成立。由于$r$是闭的，$\delta \in r \subseteq T$。但$\delta \in T'$，且$T \cap T' = \emptyset$。这是矛盾。
3. 设$E = \{(r, \beta, \gamma) : r \le p, \ \beta < \gamma < \omega_1, \ r \Vdash \check{\gamma} \in \dot{C}\}$。如同第2部分，存在一个大小为$\aleph_1$的$N \preccurlyeq H(\theta)$，满足$T, \mathbb{P}, p, E \in N$、$\omega_1 \subseteq N$和$\delta = N \cap \omega_2 \in T$。设$(X_\xi)_{\xi < \omega_1}$为练习中所述的链，其并为$N$，使得$X_0$包含$T, \mathbb{P}, p, E$和$\delta$的一个共尾子集。序数$X_\xi \cap \omega_1$构成一个连续递增序列，其上确界为$\omega_1$。因此对于闭无界集中的所有$\xi$，都有$X_\xi \cap \omega_1 = \xi$，我们可以取$\xi \in S$。设$X = X_\xi$。

   设$D_0, D_1, \dots$为$\mathbb{P}$在$X$中的稠密集的列表。在$X$中选取$p = p_0 \ge p_1 \ge \dots$，满足$p_{n + 1} \in D_n$。第1部分中满足$\beta \in X \cap \omega_2$的集合都在该列表中。因此最大值$\max p_n$收敛到$\sup(X \cap \omega_2) = \delta$。令$q = \bigcup_n p_n \cup \{\delta\}$。由于$\delta \in T$，这是$T$的一个可数闭子集，且最大元素为$\delta$。所以$q$是$p$之下的一个条件，并且是$X$的主条件。如同@thm:pcar-proper证明的第3部分，$q \Vdash \check{\xi} \in \dot{C}$。因此$q$迫使$\dot{C}$与$S$相交。
4. 由第2部分可知，该偏序集不是恰当的。由第3部分可知，它保持$\omega_1$的平稳子集。它也保持$\omega_1$。为此，设$p$强制$\dot{f}$是从$\check{\omega}$到$\check{\omega}_1$的函数。对$E' = \{(r, n, \gamma) : r \le p, \ r \Vdash \dot{f}(\check{n}) = \check{\gamma}\}$做第3部分。条件$q$迫使$\dot{f}$的所有取值都在$X \cap \omega_1$中，所以$\dot{f}$不是满射。论文[@fengjech1998]研究了这类偏序集何时保持平稳集。
:::

::: solution exr:pcar-seven
如果根含有两个元素，则其余元素是剩下五个点中的不同点。因此最多有$5$个成员，例如$\{0, 1, 2\}, \{0, 1, 3\}, \dots, \{0, 1, 6\}$。如果根含有一个元素，则成员从剩余六个点中选取两两不相交的二元组。因此最多有$3$个成员，例如$\{0, 1, 2\}, \{0, 3, 4\}, \{0, 5, 6\}$。如果根为空，则成员是从七个点中选取的两两不相交的三元组，因此最多有$2$个。

`examples/F9/chains`的函数`WithRoot`印证了这三个数，而`Largest`给出$5$。@alg:pcar-delta也找到五个成员：对于$\gamma = 2$，$R = \{0, 1\}$这一组有五个集合，其上部分各不相同。
:::

::: solution exr:pcar-lean
```lean
import Mathlib.SetTheory.Cardinal.Regular

open Ordinal

example (F : ℕ → Set Ordinal) (hF : ∀ n, (F n).Countable)
    (h : ∀ n, ∀ β ∈ F n, β < ω_ 1) :
    ∃ γ < ω_ 1, ∀ β ∈ ⋃ n, F n, β ≤ γ := by
  have hU : Countable (⋃ n, F n) := (Set.countable_iUnion hF).to_subtype
  have hlt : ∀ x : ⋃ n, F n, (x : Ordinal) < ω_ 1 := by
    rintro ⟨β, hβ⟩
    obtain ⟨n, hn⟩ := Set.mem_iUnion.1 hβ
    exact h n β hn
  refine ⟨⨆ x : ⋃ n, F n, (x : Ordinal), Ordinal.iSup_lt_omega_one hlt, ?_⟩
  intro β hβ
  exact Ordinal.le_iSup (fun x : ⋃ n, F n ↦ (x : Ordinal)) ⟨β, hβ⟩
```

集合$F_n$是练习中的可数集，假设`h`说明它们是$\omega_1$的子集。由`Set.countable_iUnion`可知，其并集是可数的。上界$\gamma$是其元素的上确界。引理`Ordinal.iSup_lt_omega_one`指出，可数多个可数序数的上确界仍可数，因此$\gamma < \omega_1$。该引理正是证明用到$\omega_1$的正则性之处。引理`Ordinal.le_iSup`给出最后的结论。
:::
