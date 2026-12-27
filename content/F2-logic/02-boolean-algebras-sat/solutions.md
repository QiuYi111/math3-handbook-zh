---
title: 答案与解法
---

## 自我检查

::: answer chk:bool-normal-forms
1. $p \wedge \neg q$同时属于两种形式（每个文字一个子句，或一个合取）。$(p \vee q) \wedge \neg r$是合取范式（CNF）。$\neg (p \vee q)$两种形式都不是，因为$\neg$位于一个析取之前。$(p \wedge q) \vee r$是析取范式（DNF）。
2. 值为1的行给出DNF $(p \wedge q) \vee (\neg p \wedge \neg q)$。值为0的行是 $p = 1, q = 0$ 和 $p = 0, q = 1$，它们给出CNF $(\neg p \vee q) \wedge (p \vee \neg q)$。
3. $3 \cdot 4 = 12$个子句。
:::

::: answer chk:bool-complete-sets
1. $p \to q \equiv \neg p \vee q \equiv \neg (p \wedge \neg q) = p \uparrow (q \uparrow q)$.
2. 不对。由归纳法，当每个变量的值均为0时，$\vee$和$\bot$中的每个公式的值均为0，因此$\neg p$中没有这样的公式。
3. 不对：$0 \to 0 = 1$，但$1 \to 0 = 0$，尽管$(0, 0) \leq (1, 0)$。
:::

::: answer chk:bool-algebras
1. $\{1, 2\} \cap \{1\} = \{1\}$，且$\{1\} \oplus \{1, 2\} = \{2\}$。
2. $a \wedge (a' \vee b) = (a \wedge a') \vee (a \wedge b) = 0 \vee (a \wedge b) = a \wedge b$.
3. 是，因为$p \wedge q \models p \vee q$。不是，因为赋值$p = 1$，$q = 0$满足$p$而不满足$q$。
:::

::: answer chk:bool-atoms
1. 只有8和16，由@thm:bool-finite-representation可知：这个数是2的幂。
2. $\{a, c\} = \{a\} \vee \{c\}$.
3. 是的。它保持$\cap$，因为$a \in A \cap C$当且仅当$a \in A$且$a \in C$；它也保持补集，因为$a \in A'$当且仅当$a \notin A$。
:::

::: answer chk:bool-ultrafilters
1. 三个：包含$a$的集合，包含$b$的集合，以及包含$c$的集合。
2. 它是$\{a, b\}$的主滤子，因此是一个滤子。它不是超滤子：它既不包含$\{a\}$，也不包含$\{b, c\}$。
3. 该赋值所满足的公式的类。它包含原子$[p \wedge \neg q]$。
:::

::: answer chk:bool-sat
1. $\neg p \vee q$、$\neg p \vee \neg q$和$r$是霍尔子句。$p \vee q$有两个正文字。
2. 标记$p$，然后标记$q$。用$s$的规则需要$r$，而它从未被标记。目标$\neg p \vee \neg q$的两个变量都已标记，所以答案是“不可满足”。
3. $\neg x \vee a \vee b$，$x \vee \neg a$和$x \vee \neg b$。
:::

::: answer chk:bool-dpll
1. $\{r, \ \neg q \vee \neg r\}$.
2. 只有$p$：它只以正形式出现，而$q$和$r$则以两种符号都出现。
3. 第一类子句有3个，每只鸽子一个；2个洞的每一个都有3对鸽子，因此共有$3 + 6 = 9$个子句。
:::

## 习题

::: solution exr:bool-normal-forms
1. 当$p = 1$且$q \wedge r = 0$时，该表的值恰好为0。DNF：$\neg p \vee (q \wedge r)$。通过改写得到的CNF：$\neg p \vee (q \wedge r)$分配到$(\neg p \vee q) \wedge (\neg p \vee r)$。
2. $\neg (p \to q)$改写为$p \wedge \neg q$，因此一个析取范式是$(p \wedge \neg q) \vee r$，一个合取范式是$(p \vee r) \wedge (\neg q \vee r)$。
3. 一个合取范式是$(\neg p \vee q) \wedge (p \vee \neg q) \wedge \neg r$，一个析取范式是$(p \wedge q \wedge \neg r) \vee (\neg p \wedge \neg q \wedge \neg r)$。真值表法给出相同的析取范式；它给出的合取范式有6个子句，每个值为0的行对应一个，逻辑定律将这些子句化简为这3个。
:::

::: solution exr:bool-complete-sets
1. $\{\neg, \to\}$是完备的，因为$\psi \vee \chi \equiv \neg \psi \to \chi$且$\{\neg, \vee\}$是完备的。$\{\vee, \to\}$不完备，由@prop:bool-monotone-incomplete可知。$\{\wedge, \bot, \neg\}$是完备的，因为它包含$\{\neg, \wedge\}$。$\{\leftrightarrow, \bot\}$不完备：由@exr:bool-iff-incomplete可知，它的公式都是仿射函数。
2. 由于$f$不是常值1且是单调的，故$f(0, \dots, 0) = 0$。对每个满足$f(a) = 1$的$a$，令$\nu_a$为满足$a_i = 1$的$p_i$的合取；它非空，因为$a \neq (0, \dots, 0)$。令$\delta$为所有这些$\nu_a$的析取。若$f(b) = 1$，则$b$满足$\nu_b$。若$b$满足$\nu_a$，则$b \geq a$，所以$f(b) \geq f(a) = 1$。因此$\delta$具有函数$f$。
:::

::: solution exr:bool-small-atoms
1. 原子是 $\{1\}$、$\{2\}$、$\{3\}$、$\{4\}$ 和 $\{1, 3, 4\} = \{1\} \vee \{3\} \vee \{4\}$。
2. 序是整除关系，所以原子是除了1和自身外没有其他因数的因数：2、3和5。同构将因数$d$映到$\{2, 3, 5\}$中整除$d$的素数所组成的集合。
3. 元素2没有补元：$\gcd(2, b) = 1$和$\operatorname{lcm}(2, b) = 12$需要$4 \mid b$和$b$都是奇数。另外，12有6个因数，而6不是2的幂。
:::

::: solution exr:bool-cnf-blowup
1. 对$n$归纳。对于$n = 1$，不使用`product`，而$p_1 \wedge q_1$给出2个子句。$\varphi_n$的CNF是$\varphi_{n-1}$的CNF（含$2^{n-1}$个子句）与2个子句$p_n$和$q_n$的乘积，所以它含$2^n$个子句。
2. $\neg \psi_n$等价于$(\neg p_1 \wedge \neg q_1) \vee \dots \vee (\neg p_n \wedge \neg q_n)$，即把$\varphi_n$中的每个变量替换为其否定所得的公式。若$\delta$是$\psi_n$的一个含$k$个合取项的 DNF，则德摩根律把$\neg \delta$变成$\neg \psi_n$的一个含$k$个子句的 CNF。把$\neg p_i$代入$p_i$、$\neg q_i$代入$q_i$并删去双重否定，便得到$\varphi_n$的一个含$k$个子句的 CNF（@prop:plf-substitution）。因此$k \geq 2^n$。
:::

::: solution exr:bool-iff-incomplete
1. $\neg a = 1 + a$、$(a \leftrightarrow b) = 1 + a + b$和$\bot = 0$，模2。
2. 变量是仿射的。如果$\psi$和$\chi$具有仿射函数$g$和$h$，那么$\neg \psi$具有$1 + g$，而$\psi \leftrightarrow \chi$具有$1 + g + h$，两者都是仿射的。
3. 若$ab = c_0 + c_1 a + c_2 b$对所有$a, b$取模2，则$a = b = 0$得$c_0 = 0$，则$a = 1, b = 0$得$c_1 = 0$，且$a = 0, b = 1$得$c_2 = 0$；但$a = b = 1$得$1 = 0$。
:::

::: solution exr:bool-finite-cofinite
1. 若$A$和$C$均为有限集，则$A \cup C$为有限集。若$A$为余有限集，则$A \cup C \supseteq A$为余有限集。补集会交换有限与余有限的关系。交集由德摩根定律得出。
2. 一个集合$\{n\}$仅包含$\varnothing$及其自身。一个非零$A$包含某些$n$，然后是$\{n\} \leq A$；因此每个非零元素都位于某个原子之上，且两个元素的集合不是原子。
3. $\mathbb{N}$的有限子集构成一个可数集合（F1，第10章），它们的补集也都是可数的。$B$是无限集。如果$X$是有限的，则$\mathcal{P}(X)$是有限的。如果$X$是无限的，则它包含一个可数无限子集$N$，且$\mathcal{P}(X) \supseteq \mathcal{P}(N)$是不可数的，由@thm:cantor-power-set可知。
:::

::: solution exr:bool-ring
$a \oplus 0 = (a \wedge 1) \vee (a' \wedge 0) = a$和$a \oplus a = (a \wedge a') \vee (a' \wedge a) = 0$。此外，把$a \wedge a'$和$b \wedge b'$展开并删除后，得到$(a \vee b) \wedge (a \wedge b)' = (a \vee b) \wedge (a' \vee b') = (a \wedge b') \vee (b \wedge a')$。由形式可知，和是可交换的；$\cdot$可交换且可结合；$1 \cdot a = a$；$aa = a$是@prop:bool-laws。要验证$\oplus$的结合律和分配律$a(b \oplus c) = ab \oplus ac$，可在幂集中计算。一个元素属于$A \oplus (C \oplus D)$，当且仅当它属于这三个集合中的奇数个；$(A \oplus C) \oplus D$也是如此。另外，$A \cap (C \oplus D)$和$(A \cap C) \oplus (A \cap D)$都含有这样的元素：该元素属于$A$，并且恰好属于$C$和$D$中的一个。$a$的负元就是$a$本身。

反之，在满足$aa = a$的环中，$1 + 1 = (1 + 1)^2 = 1 + 1 + 1 + 1$推出$1 + 1 = 0$，且$(a + b)^2 = a + b$推出$ab + ba = 0$，因此得$ab = ba$。每条公理都是一次计算；例如$a \vee a' = a + (1 + a) + a(1 + a) = 1 + a + a = 1$，以及$a \wedge a' = a(1 + a) = a + a = 0$。
:::

::: solution exr:bool-dpll-hand
没有子句是单位，也没有文字是纯文字。在$p$处拆分。当$p$为真时：子句变为$q$、$\neg q \vee r$和$\neg q \vee \neg r$；单位传播设定$q$，然后$r$和$\neg r$成为单位，分支关闭。当$p$为假时：子句变为$q \vee r$、$\neg q \vee r$和$\neg r$；单位传播设定$r$为假，然后$q$和$\neg q$成为单位，分支关闭。该树有一个根节点和两个叶子节点，均关闭，因此子句不可满足。原因：规则$p \to q \to r \to p$使三个值相等，第一个子句排除所有0，最后一个子句排除所有1。
:::

::: solution exr:bool-ultrafilter-char
1. 假设2，并设$a \vee b \in U$与$a \notin U$。则$a' \in U$，所以$a' \wedge (a \vee b) = a' \wedge b \in U$，且$b \geq a' \wedge b$在$U$中。假设3。由于$a \vee a' = 1 \in U$，故$a \in U$或$a' \in U$。
2. 设$U$是有限$B$上的超滤子，$u$是$U$中所有元素的交。则$u \in U$，所以$u \neq 0$，且$U$是$u$的主滤子。若$0 \neq b < u$，则$b \notin U$，所以$b' \in U$和$u \leq b'$，所以$b \leq u \wedge b' = 0$。因此$u$是原子。
3. 每个包含$F$的超滤子也包含$F$，因此$F$在交集中。若$b \notin F$，则由$F$和$b'$生成的滤子是真滤子：否则存在$u \in F$使得$u \wedge b' = 0$，从而有$u \leq b$和$b \in F$。它包含在某个超滤子$U$中，且由$b' \in U$得$b \notin U$。
:::

::: solution exr:bool-tseitin
每个节点至多给出4个至多含3个文字的子句，根节点再加一个，因此至多有$4m + 1$个子句。设$v$是$\operatorname{var}(\varphi)$上的赋值。节点$\psi$的子句表示$x_\psi \leftrightarrow \psi$，其中每个部分都换成相应的变量。因此，一个扩展$v$的$w$满足这些子句，当且仅当$w(x_\psi)$是连接词作用于各部分取值所得的真值函数。对子公式从叶节点向上归纳可知，$w$满足所有节点的子句，当且仅当对每个$\psi$都有$w(x_\psi) = \overline{v}(\psi)$。所以这样的$w$恰好有一个，且它满足单位子句$x_\varphi$，当且仅当$\overline{v}(\varphi) = 1$。因此，满足$\varphi$的$v$可以唯一地扩展为满足$T(\varphi)$的赋值；而这样的赋值限制后，得到一个满足$\overline{v}(\varphi) = w(x_\varphi) = 1$的$v$。
:::

::: solution exr:bool-atomless
设$[\varphi] \neq 0$，于是某个$v$满足$\varphi$；设$p$是不在$\varphi$中的变量。把$v$在$p$处的值改一下，得到$v_1$，其中$v_1(p) = 1$，以及$v_0$，其中$v_0(p) = 0$；由@prop:plf-coincidence，两者都满足$\varphi$。于是$[\varphi \wedge p] \leq [\varphi]$；它不是 0，因为$v_1$满足$\varphi \wedge p$；它也不是$[\varphi]$，因为$v_0$满足$\varphi$而不满足$\varphi \wedge p$。所以$[\varphi]$不是原子。
:::

::: solution exr:bool-2sat
1. 一条边$\overline{\ell_1} \to \ell_2$来自子句$\ell_1 \vee \ell_2$：一个满足该子句且使$\overline{\ell_1}$为真的赋值，会使$\ell_2$为真。沿边逐一追踪路径。
2. 一个满足赋值使$p$或$\neg p$成立，而由第1部分可知也使另一个成立，这是不可能的。
3. 图具有对称性：边 $\ell \to m$ 伴随着边 $\overline{m} \to \overline{\ell}$，因此从 $\ell$ 到 $m$ 的路径对应于从 $\overline{m}$ 到 $\overline{\ell}$ 的路径。如果对于每个 $p$，至少有一个 $p \leadsto \neg p$ 或 $\neg p \leadsto p$ 失败，则选择一个没有路径通向 $\overline{\ell}$ 的文字 $\ell$。集合 $R$ 中由 $\ell$ 可达的文字不包含一对 $m, \overline{m}$：路径 $\ell \leadsto m$ 和 $\ell \leadsto \overline{m}$ 由对称性得到 $m \leadsto \overline{\ell}$，因此得到 $\ell \leadsto \overline{\ell}$。将 $R$ 中的文字设为真。包含 $m_1$ 且使其为假的子句 $m_1 \vee m_2$ 具有 $\overline{m_1} \in R$ 和边 $\overline{m_1} \to m_2$，因此 $m_2 \in R$ 为真。删除已满足的子句和变量集合；剩余的图是具有相同性质的子图，我们重复此过程。
4. 边包括 $\neg p \to q$，$q \to p$（来自 $p \vee \neg q$），$p \to \neg q$（来自 $\neg p \vee \neg q$）和 $\neg q \to \neg p$（来自 $\neg p \vee q$）。因此 $p \to \neg q \to \neg p$和 $\neg p \to q \to p$：不可满足。
:::

::: solution exr:bool-huntington
1. $x = x \wedge (a \vee a') = (x \wedge a) \vee (x \wedge a') = (y \wedge a) \vee (y \wedge a') = y$.
2. $a \wedge x = a \wedge (a \vee (b \vee c)) = a$由@prop:bool-laws的吸收律3得出。且$a \wedge y = (a \wedge (a \vee b)) \vee (a \wedge c) = a \vee (a \wedge c) = a$。
3. $a' \wedge x = (a' \wedge a) \vee (a' \wedge (b \vee c)) = a' \wedge (b \vee c)$且$a' \wedge (a \vee b) = (a' \wedge a) \vee (a' \wedge b) = a' \wedge b$，所以$a' \wedge y = (a' \wedge b) \vee (a' \wedge c) = a' \wedge (b \vee c)$。由第一部分可知$x = y$。对偶证明得到$a \wedge (b \wedge c) = (a \wedge b) \wedge c$。
:::

::: solution exr:bool-stone-ideals
1. 在满足$aa = a$和$a \vee b = a \oplus b \oplus ab$的环中，$b \leq a$意味着$b = ab$。因此，若$a, b \in I$，则理想包含$a \vee b$；若$b \leq a \in I$，则包含$b = ba$。反之，具有上述三个性质的集合包含$ab \leq a$、$a \oplus b \leq a \vee b$和$-a = a$。
2. 取补集会反转$\leq$，并交换$\vee$和$\wedge$（@prop:bool-laws），因此$I$的三个性质变成$\{a' : a \in I\}$这个滤子的三个性质，且$I \neq B$当且仅当该滤子是真滤子。该映射保持$\subseteq$，所以极大真理想与极大真滤子相对应。
3. 把不包含$a$的极大理想都映到$a \mapsto$所得集合的映射，是一个从这些极大理想到极大理想集合的幂集的单射同态。
:::

::: solution exr:bool-shannon
1. 两个开关都闭合时，串联电路导通：$1$当且仅当两者都为1，即$\wedge$的真值表。只要有一个开关闭合，并联电路就导通，即$\vee$的真值表。
2. 对于$x = 1$右边是$f(1, y) \vee 0 = f(1, y)$，对于$x = 0$它是$0 \vee f(0, y)$。
3. $(x \wedge y) \vee (x \wedge y') = x \wedge (y \vee y') = x$，以及 $x \vee (x' \wedge y) = (x \vee x') \wedge (x \vee y) = x \vee y$：两个开关并联。
:::

::: solution exr:bool-quine
1. 若最简析取范式中的一个合取项$\mu$不是素项，则将其替换为一个由其中部分文字构成的更短蕴含项$\nu$。新的析取式仍蕴含$f$，且由于$\mu \models \nu$，它也被原析取式所蕴含，因此是$f$的一个含更少文字的析取范式，矛盾。
2. 素蕴含项是$p \wedge q$、$p \wedge r$和$q \wedge r$：每个都迫使两个变量为1，而任何单个文字都不能蕴含多数函数。最短的析取范式是$(p \wedge q) \vee (p \wedge r) \vee (q \wedge r)$，且这三项一个也不能省。
3. 素项为 $p \wedge q$、$\neg p \wedge r$ 和 $q \wedge r$。最后一个素项蕴含该函数，因为 $q = r = 1$ 在 $p = 1$ 时给出 $q$，在 $r$ 时给出 $p = 0$，而单独的 $q$ 或 $r$ 都不能做到这一点。它并不必要：$(p \wedge q) \vee (\neg p \wedge r)$ 已经是该函数的析取范式。
:::

::: solution exr:bool-davis-putnam
1. 如果$w$满足$S$，它就满足$R$；并且对于$C$和$D$的消解式，要么$w(p) = 1$和$w$满足$D \setminus \{\neg p\}$，要么$w(p) = 0$和$w$满足$C \setminus \{p\}$。反之，设$w$满足$R$及所有这些消解式。若$w$对每个$C \in S_p$满足$C \setminus \{p\}$，就把$p$设为假；那么每个$D \in S_{\neg p}$都得到满足。否则，有某个$C \setminus \{p\}$为假，而任何含有它的消解式都迫使$D \setminus \{\neg p\}$对每个$D \in S_{\neg p}$为真；于是把$p$设为真。
2. $S_p = \{p \vee q\}$和$S_{\neg p} = \{\neg p \vee r, \ \neg p \vee \neg r\}$。消解式是$q \vee r$和$q \vee \neg r$；再加上$R$，就在$q, r, s$中得到了五个子句。继续使用$q$，依此类推；这个集合始终可满足。
3. 当$S_p$中有$k$个子句、$S_{\neg p}$中有$k$个子句时，这条规则从$2k$个子句生成$k^2$个消解式。分裂只保留当前分支：每个$S|_\ell$都不大于$S$，递归深度至多为变量个数。
:::

::: solution exr:bool-compute-dpll
1. 测试`TestDPLLAgreesWithTable`（examples/F2/sat）就是这样做的；它通过了。
2. 数值为 1, 3, 11, 47, 239, 1439, 10079 和 80639，如@fig:bool-pigeonhole所示。
3. 根据@sec:bool-dpll中引用的Haken的结果，在$P_n$上，无论采用哪种分裂顺序，都需要指数时间。在50个变量、213个子句的随机CNF上，选择不同的文字会改变调用次数。一种常用规则是选在最短子句中出现次数最多的文字。这些数依赖于随机输入。
:::
