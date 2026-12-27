---
title: 答案与解法
---

## 自我检测

::: answer chk:psc-soundness
1. $v(p) = 1$，$v(q) = 0$。则$p \vee q$的值为$1$，且$p \wedge q$的值为$0$。
2. 情形${\bot}\mathrm{E}$和RAA。在两种情形中，结论都可以由一个在$v$下为真的前提$\bot$推出，而证明用$\overline{v}(\bot) = 0$排除了这一推法。
3. $\overline{w}(p \vee \neg p) = \max(\tfrac{1}{2}, 0) = \tfrac{1}{2}$，所以$\neg (p \vee \neg p)$的值是$0$，而$\neg \neg (p \vee \neg p)$的值是$1$。这相符：该公式可以直觉地推导出来，且@prop:psc-peirce-not-intuitionistic指出这样的公式具有值$1$。
:::

::: answer chk:psc-consistent
1. 不。由$p$和$p \to q$，${\to}\mathrm{E}$得出$q$；结合$q \to r$，得到$r$；结合$\neg r$，得到$\bot$。
2. 如果两者都不一致，那么由第3部分得$\Gamma \vdash \neg \varphi$，由@prop:psc-consistent-iff的第2部分得$\Gamma \vdash \varphi$。于是${\to}\mathrm{E}$得出$\Gamma \vdash \bot$，与$\Gamma$的一致性矛盾。
3. $\{p_0, \ p_0 \to p_1, \ p_1 \to p_2, \ p_2 \to p_3\}$，分三步进行${\to}\mathrm{E}$。
:::

::: answer chk:psc-maximal
1. $p \to q \notin \Gamma$由第6部分可知，因为$p \in \Gamma$和$q \notin \Gamma$。$q \to p \in \Gamma$因为$q \notin \Gamma$。$\neg q \in \Gamma$由第3部分可知，且$p \wedge \neg q \in \Gamma$由第4部分可知。
2. 不对。它对每一个$i$都包含$p_i$或$\neg p_i$，因此有无穷多个成员。
3. 第6步之后的集合是$\{p \vee q, \neg p, q, r\}$，结合$q \wedge r$，它被$p = 0$、$q = r = 1$满足。因此加入$q \wedge r$。
:::

::: answer chk:psc-completeness
1. 是的。根据真值引理$\overline{v}(r) = 1$，所以$\overline{v}((p \to q) \vee r) = 1$，再由真值引理可将公式置于$\Gamma^*$。
2. 第6部分。它的证明用了${\to}\mathrm{I}$、${\to}\mathrm{E}$和${\bot}\mathrm{E}$，还用了第3部分，而第3部分用了@prop:pnd-move-assumption。
3. $p \to (q \to p)$是一个重言式，因此是可推出的。$(p \to q) \to p$在$p = 0$处的值为$0$，因此不是。
:::

::: answer chk:psc-compactness
1. 两个答案都是肯定的。取$p_0 = 0$、$p_1 = 1$和$p_n = 0$作为$n \geq 2$。于是$p_1 \to \neg p_2$成立；由于$p_n = 0$，每个满足$n \geq 2$的$p_n \to \neg p_{n + 1}$也成立。
2. 不对。$\{p, \neg p\}$不可满足，而其中每个公式都是可满足的。紧致性给出一个有限的不可满足子集，但这样的子集可能不止一个公式。
3. 在第一部分中通过@prop:psc-consistent-iff的第4部分，在第二部分中直接得到。两者都依赖@prop:pnd-finite-assumptions。
:::

::: answer chk:psc-konig
1. 是的：一个字符串的初始段所含的$1$符号至多和原字符串一样多。每个至多含两个符号$1$的序列都是一条无限路径，例如$0, 0, 0, \dots$。
2. 搜索返回到节点 $0$并访问 $01$。
3. 变量$p_{i, c}$必须改名为$p_0, p_1, \dots$，而第1章有可数多个变量。@sec:psc-zorn去掉了这个条件。
:::

## 练习题

::: solution exr:psc-not-derivable
在每种情况下，反模型都满足假设，并使结论取值为$0$，所以可靠性排除了推导。

1. $p = 0$, $q = 1$: $p \to q = 1$, $\neg p = 1$, $\neg q = 0$.
2. $p = 0$，$q = 1$：$p \to q = 1$和$q \to p = 0$。
3. $p = 1$，$q = 0$：$\neg (p \wedge q) = 1$和$\neg p = 0$。
4. $p = 0$, $q = 1$, $r = 0$: $p \vee q = 1$, $p \to r = 1$, $r = 0$.
:::

::: solution exr:psc-consistent-sets
1. 矛盾。对$p \vee q$用${\vee}\mathrm{E}$：情形$[p]^1$中，${\to}\mathrm{E}$与$\neg p$得$\bot$；情形$[q]^2$中，${\to}\mathrm{E}$与$\neg q$得$\bot$。
2. 矛盾。对$p \vee q$用${\vee}\mathrm{E}$：由$[p]^1$，${\to}\mathrm{E}$与$p \to q$得$q$，与$\neg q$得$\bot$；由$[q]^2$，${\to}\mathrm{E}$与$\neg q$得$\bot$。
3. 一致：$p_n = 1$对偶数$n$成立，$p_n = 0$对奇数$n$成立。
4. 一致：$p_0 = 1$成立，且$p_n = 0$对$n \geq 1$成立。于是$p_0 \to \neg p_1$成立，其他蕴含的前提为假。
:::

::: solution exr:psc-maximal-basic
1. 一个永真式$\tau$由$\vdash \tau$满足@cor:psc-strong-completeness，因此由@prop:psc-maximal-properties的第一部分得$\Gamma \vdash \tau$和$\tau \in \Gamma$。
2. $\varphi \notin \Gamma$由第3部分可知，$\psi \in \Gamma$由第5部分得来。
3. $\neg (\varphi \wedge \psi) \in \Gamma$ 当且仅当 $\varphi \wedge \psi \notin \Gamma$（第3部分），当且仅当 $\varphi \notin \Gamma$ 或 $\psi \notin \Gamma$（第4部分），当且仅当 $\neg \varphi \in \Gamma$ 或 $\neg \psi \in \Gamma$（第3部分）。
4. $\Gamma \setminus \{\varphi\}$是$\Gamma$的子集，所以一致。它不含$\varphi$，而加入$\varphi$得到$\Gamma$，仍一致。所以它不是极大的。
:::

::: solution exr:psc-completeness-converse
1. 设$\Gamma$一致，并假设没有赋值满足它。那么$\Gamma \models \bot$，因为“满足$\Gamma$的赋值”这一条件对任何赋值都不成立。由假设得$\Gamma \vdash \bot$，但这是假的。
2. 若$\Gamma \vdash \bot$，任取$\varphi$：${\bot}\mathrm{E}$得$\varphi$和$\neg \varphi$。反之，${\to}\mathrm{E}$在$\neg \varphi = \varphi \to \bot$与$\varphi$上得$\bot$。
3. 如果$\Gamma$不一致，那么${\bot}\mathrm{E}$得出$\varphi \wedge \neg \varphi$。如果$\Gamma \vdash \varphi \wedge \neg \varphi$，则${\wedge}\mathrm{E}$和第2部分得到$\Gamma \vdash \bot$。
:::

::: solution exr:psc-iff-case
1. 由@prop:psc-maximal-properties的第4部分，$\varphi \leftrightarrow \psi \in \Gamma$当且仅当$\varphi \to \psi \in \Gamma$和$\psi \to \varphi \in \Gamma$。由第6部分，这当且仅当（$\varphi \notin \Gamma$或$\psi \in \Gamma$）且（$\psi \notin \Gamma$或$\varphi \in \Gamma$），即两者都在$\Gamma$中或都不在。
2. $\overline{v}(\varphi \leftrightarrow \psi) = 1$当且仅当$\overline{v}(\varphi) = \overline{v}(\psi)$。由归纳假设，这当且仅当$\varphi$、$\psi$都在$\Gamma$中或都不在；由第1部分，这当且仅当$\varphi \leftrightarrow \psi \in \Gamma$。
:::

::: solution exr:psc-maximal-is-assignment
1. 由@lem:psc-truth-lemma可知，$\varphi \in \Gamma$当且仅当$\overline{v}(\varphi) = 1$，当且仅当$\varphi \in \Gamma_v$。
2. 设$v(p) \neq u(p)$，比如$v(p) = 1$且$u(p) = 0$。那么$p \in \Gamma_v$且$p \notin \Gamma_u$。
3. 每一个$\Gamma_v$都是最大一致的，如@def:psc-maximal-consistent所示。该映射由第2部分可知是单射，由第1部分可知是满射。
:::

::: solution exr:psc-infinite-path
1. 这些是不含$11$的字符串，即@fig:psc-binary-tree的树。它的无限路径是没有两个相邻符号$1$的序列。这样的序列有不可数多个。
2. 一棵树：一个初始段是 $0^n 1^m$ 包含 $0^k$ 与 $k \leq n$，或 $0^n 1^j$ 包含 $j \leq m \leq n$。它是无限的，其唯一的无限路径是 $0, 0, 0, \dots$：一条在第 $n$ 处有 $1$ 的路径，仅接着 $1$，且在 $n$ 之后的更多位置离开该树。
3. 不是一棵树：$10$在集合中，而其初始段$1$不在。
4. 一棵树，由于条件适用于所有初始段。其无穷路径是那些序列，其中每个初始段中$1$的数量最多比$0$多一个，例如$1, 0, 1, 0, \dots$和$0, 0, 0, \dots$。
:::

::: solution exr:psc-three-valued
1. 取 $w(p) = \tfrac{1}{2}$，$w(q) = 1$。那么$\neg p = 0$，$\neg q = 0$，所以有$\neg p \to \neg q = 1$。又有$q \to p = (1 \to \tfrac{1}{2}) = \tfrac{1}{2}$。该公式的值为 $1 \to \tfrac{1}{2} = \tfrac{1}{2}$。
2. 在两个值$a$和$b$中，一个不超过另一个，所以有$a \to b = 1$或$b \to a = 1$，最大值是$1$。反过来不成立：@prop:psc-peirce-not-intuitionistic只给出一个方向。事实上，$(p \to q) \vee (q \to p)$在直觉主义逻辑中不可导出，克里普克模型可以说明这一点[@vandalen2013]。
3. 在$p = 0$处，$\neg p = 1$。在$p = \tfrac{1}{2}$处和在$p = 1$处，$\neg p = 0$，$\neg \neg p = 1$。所以值总是$1$。这个公式在直觉主义逻辑中也不可导出[@vandalen2013]。三值能说明一些不可导出的情况，但不能说明全部。
:::

::: solution exr:psc-finite-cover
没有赋值能满足$\Delta = \{\neg \varphi : \varphi \in \Gamma\}$，因为每个赋值都会使某个$\varphi \in \Gamma$为真。根据@thm:psc-compactness的第 1 部分，$\Delta$有一个有限子集$\{\neg \varphi_1, \dots, \neg \varphi_k\}$不可满足。所以每个赋值都会使某个$\varphi_i$为真，$\varphi_1 \vee \dots \vee \varphi_k$是永真式。
:::

::: solution exr:psc-konig-from-compactness
树 $T$ 在每个长度 $n$ 上都有节点：如果所有节点的长度都小于 $n$，那么 $T$ 至多有 $2^n - 1$ 个成员。令 $\Gamma$ 包含每个 $n$ 对应的公式：把长度为 $n$ 的字符串 $\sigma \in T$ 上的 $p_\sigma$ 作析取，这是一个有限非空析取。对不同字符串 $\sigma$、$\tau$，若它们长度相同，就加入 $\neg (p_\sigma \wedge p_\tau)$；对 $\sigma \notin T$ 加入 $\neg p_\sigma$；对每个 $\sigma$ 和 $i \in \{0, 1\}$ 加入 $p_{\sigma i} \to p_\sigma$。$\Gamma$ 的有限子集只提到长度至多为 $N$ 的字符串。取长度为 $N$ 的 $\tau \in T$，并令 $p_\sigma$ 恰在 $\sigma$ 是 $\tau$ 的前段时为真。这样就满足该子集。由紧致性，存在某个 $v$ 满足 $\Gamma$。对每个 $n$，恰好有一个长度为 $n$ 的字符串 $\sigma^{(n)}$ 使 $p_{\sigma^{(n)}}$ 为真，且它在 $T$ 中。最后的公式使 $\sigma^{(n)}$ 成为 $\sigma^{(n + 1)}$ 的前段，所以这些字符串是一条无穷路径的各前段。
:::

::: solution exr:psc-order-extension
1. 公式$p_{x, x}$给出自反性。公式$p_{x, y} \wedge p_{y, x} \to \bot$给出反对称性，第三类给出传递性，公式$p_{x, y} \vee p_{y, x}$给出全序性。对 $x \leq y$ 而言，公式$p_{x, y}$给出 $x \preceq y$。
2. 对 $Y$ 的大小作归纳。空集情形显然。非空有限集 $Y$ 有极小元 $m$：$Y$ 中不存在 $y \neq m$ 使 $y \leq m$ 成立，因为 $Y$ 中严格递减的链只能是有限的。按归纳假设给 $Y \setminus \{m\}$ 排序，并把 $m$ 放在最前面。如果 $x \leq y$ 且 $x \neq y$，那么 $y \neq m$，所以要么 $x = m$ 成立（它在前面），要么两者都在 $Y \setminus \{m\}$ 中，而那里的顺序包含 $\leq$。
3. 设有限子集 $\Delta$ 属于 $\Gamma$，它只提到有限多个元素；令 $Y$ 为这些元素组成的集合。按第 2 部分给 $Y$ 排成全序，并令 $p_{x, y}$ 在 $x$、$y \in Y$ 且 $x$ 不晚于 $y$ 时为真。$\Delta$ 中的每个公式只提到 $Y$ 中的元素，所以它成立。由紧致性，$\Gamma$ 可满足，第 1 部分给出全序。
:::

::: solution exr:psc-three-colors
取变量 $p_{u, c}$，对应 $u \in V$ 和 $c \in \{1, 2, 3\}$。令 $\Gamma$ 包含：对每个顶点 $u$ 的 $p_{u, 1} \vee p_{u, 2} \vee p_{u, 3}$ 和 $\neg (p_{u, c} \wedge p_{u, d})$（对应 $c \neq d$）；对每条边 $\{u, w\}$ 和每个 $c$ 的 $\neg (p_{u, c} \wedge p_{w, c})$。满足 $\Gamma$ 的赋值给每个顶点恰好一种颜色，并且每条边两端的颜色不同。有限子集 $\Gamma$ 只提到有限顶点集 $W$。按假设，$W$ 连同其顶点之间的边是可以着色的；令 $p_{u, c}$ 在 $u \in W$ 的颜色是 $c$ 时为真。这样就满足该子集。由紧致性，$\Gamma$ 可满足。
:::

::: solution exr:psc-interpolation
1. 设 $v$ 满足 $\varphi$。如果 $v(p) = 1$，则 $\varphi[\top/p]$ 在 $v$ 下的值是 $\varphi$ 的值，即 $1$，因为 $\top$ 的值为 $1$。如果 $v(p) = 0$，对 $\varphi[\bot/p]$ 同理成立。所以 $\models \varphi \to \varphi'$。现在设 $v$ 满足 $\varphi[\top/p]$，并令 $v'$ 与 $v$ 相同，只是 $v'(p) = 1$。那么 $v'$ 满足 $\varphi$，因为 $p$ 不出现在 $\varphi[\top/p]$ 中。所以 $v'$ 满足 $\psi$，$v$ 也满足，因为 $p$ 不出现在 $\psi$ 中。$\varphi[\bot/p]$ 的情形与 $v'(p) = 0$ 相同。
2. 每一步去掉一个不在 $\psi$ 中的变量，且不增加任何变量。它保持 $\models \varphi \to \varphi'$ 和 $\models \varphi' \to \psi$。最后一步之后，我们得到 $\chi$，其变量都在 $q_1, \dots, q_m$ 中，并且由 $\models$ 的传递性得到 $\models \varphi \to \chi$ 和 $\models \chi \to \psi$。
3. 然后$\chi$中没有变量，因此在每种赋值下其值都相同。如果该值为$0$，则$\varphi$不可满足，且$\chi$等价于$\bot$。如果该值为$1$，则$\psi$是永真式，且$\chi$等价于$\top$。
:::

::: solution exr:psc-rows
1. 记 $\Delta_v = \{p_1^v, \dots, p_n^v\}$。第 3 章把 $\neg \psi$ 读作 $\psi \to \bot$，把 $\leftrightarrow$ 读作 $\to$ 和 $\wedge$，因此下面的情形涵盖所有公式。对变量，有 $p_i^v \in \Delta_v$。对 $\bot$，有 $\bot^v = \neg \bot$，它由 ${\to}\mathrm{I}$ 从 $[\bot]^1$ 推出。对 $\psi \wedge \chi$：如果两者都为真，用 ${\wedge}\mathrm{I}$；如果 $\psi$ 为假，就假设 $[\psi \wedge \chi]^1$，对 $\neg \psi$ 应用 ${\wedge}\mathrm{E}$ 和 ${\to}\mathrm{E}$，得到 ${\to}\mathrm{I}^1$。对 $\psi \vee \chi$：如果其中一个为真，用 ${\vee}\mathrm{I}$；如果两者都为假，对 $[\psi \vee \chi]^1$ 用 ${\vee}\mathrm{E}$，两种情况都得到 $\bot$，再用 ${\to}\mathrm{I}^1$。对 $\psi \to \chi$：如果 $\chi$ 为真，用 ${\to}\mathrm{I}$，没有要解除的假设叶。如果 $\psi$ 为假，由 $[\psi]^1$ 和 $\neg \psi$ 用 ${\bot}\mathrm{E}$ 推出 $\bot$ 和 $\chi$，再用 ${\to}\mathrm{I}^1$。如果 $\psi$ 为真而 $\chi$ 为假，就假设 $[\psi \to \chi]^1$，推出 $\chi$，再推出 $\bot$，然后应用 ${\to}\mathrm{I}^1$。
2. 对永真式，对每个 $v$ 有 $\varphi^v = \varphi$。设 $v$ 和 $v'$ 只在 $p_n$ 处不同。第 1 部分给出 $\Delta \cup \{p_n\} \vdash \varphi$ 和 $\Delta \cup \{\neg p_n\} \vdash \varphi$，其中 $\Delta = \{p_1^v, \dots, p_{n - 1}^v\}$。对 $p_n \vee \neg p_n$ 用 ${\vee}\mathrm{E}$ 并作切割，得到 $\Delta \vdash \varphi$。对 $p_{n - 1}, \dots, p_1$ 重复，得到 $\vdash \varphi$。
3. 对 $p_1, \dots, p_n$ 的每种赋值各写一份，共 $2^n$ 份。
:::

::: solution exr:psc-craig
1. 一个满足 $\gamma$、$p$ 和 $\gamma'$ 的 $v$ 同时满足两组条件，所以它满足 $p \leftrightarrow p'$，进而满足 $p'$。
2. 公式 $\gamma \wedge p$ 的变量是 $p, q_1, \dots, q_m$，$\gamma' \to p'$ 的变量是 $p', q_1, \dots, q_m$。由 @exr:psc-interpolation，在 $q_1, \dots, q_m$ 中有 $\chi$，其中用到 $\models (\gamma \wedge p) \to \chi$ 和 $\models \chi \to (\gamma' \to p')$。在第二个（@prop:plf-substitution）中把 $p$ 代入 $p'$；$\chi$ 不变，所以有 $\models \chi \to (\gamma \to p)$。两者分别给出 $\gamma \models p \to \chi$ 和 $\gamma \models \chi \to p$，所以有 $\Gamma \models p \leftrightarrow \chi$。
3. 第一组说 $\chi = q_1 \wedge q_2$。第二组说 $p$ 和 $q_1$ 中恰好一个为真，所以有 $\chi = \neg q_1$。
:::

::: solution exr:psc-de-bruijn-erdos
1. 取变量 $p_{u, c}$，对应 $u \in V$ 和 $c \leq k$，并取 @exr:psc-three-colors 中带 $k$ 种颜色的公式。按假设，每个有限子集都可满足。用 @thm:psc-lindenbaum-zorn 代替伦德鲍姆引理，完备性证明对这组变量仍然成立（@sec:psc-zorn）。@thm:psc-compactness 的证明只用到完备性、可靠性和 @prop:pnd-finite-assumptions，所以也成立。因此该集合可满足，一个满足赋值就是一种着色。
2. 设$G$的顶点为$\mathbb{N}$，且任意两个顶点之间有一条边。一个包含$n$个顶点的有限子图可以用$n$种颜色进行着色。若对$G$用$k$种颜色进行着色，则会有两个顶点$0, \dots, k$同色，且它们之间有一条边。
3. 这是对这张图应用第 1 部分的逆否命题。对 $k = 2$，取边长为 $1$ 的三角形的三个顶点。任意两个都相连，所以需要三种颜色。
:::

::: solution exr:psc-post
1. $\varphi^\circ$ 不含变量，所以在每个赋值下值都相同。这个值是 $\overline{v}(\varphi)$，因为 $\top$ 和 $\bot$ 的值分别是 $1$ 和 $0$，正是 $v$ 赋给它们所替换的变量的值。所以值是 $0$。
2. $\neg \varphi^\circ$ 是永真式，所以由 @cor:psc-strong-completeness 得 $\vdash \neg \varphi^\circ$。在新系统中，$\varphi^\circ$ 是一个没有假设的叶子，由 ${\to}\mathrm{E}$ 得到 $\bot$。然后用 ${\bot}\mathrm{E}$ 推出每个公式。
:::

::: solution exr:psc-compute-branch
1. 按顺序$r$、$q$、$p$搜索，找到相同的赋值$p = 0$、$q = 1$、$r = 1$，经过$12$个节点。按顺序$p$、$q$、$r$搜索，需要$6$个节点。公式$p \vee q$和$\neg p$包含$p$，即最后一个变量，因此在深度$3$之前不剪枝节点。
2. 按顺序$p_1, \dots, p_n$搜索时，依次访问$31$、$511$、$8191$和$131071$个节点，即$2^{n + 1} - 1$。每个公式都包含$p_n$，因此深度$n$以上的节点都不会被剪枝。搜索先尝试$0$，再尝试$1$，唯一满足的赋值中所有值都是$1$，它是最后一个叶节点。按顺序$p_n, \dots, p_1$搜索时，依次访问$9$、$17$、$25$和$33$个节点，即$2n + 1$。节点$p_n = 0$被公式$p_n$立即剪枝。此后，在每个深度，取值$0$都会被公式$p_n \to p_i$剪枝，而取值$1$则继续向下。
:::
