---
title: 答案与解法
---

## 自我检测

::: answer chk:plf-formulas
1. $p$, $q$, $(p \vee q)$, $\neg (p \vee q)$, $\neg p$, $\neg q$, $(\neg p \wedge \neg q)$, $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$.
2. $\neg \neg p$和$(p \to (q \to p))$是公式。$(\neg p)$以括号开头，但没有二元联结词。$((p \vee q)$有两个左括号和一个右括号，且每个公式都有相同数量的左括号和右括号（@lem:plf-parenthesis-count）。
3. 这是关于字符串$(p \to q)$的元语言陈述。它是正确的。
:::

::: answer chk:plf-unique-readability
1. 根是$\leftrightarrow$，主联结词。其左子树是$\neg$，在$\vee$之上，覆盖叶子$p$和$q$。其右子树是$\wedge$，在$\neg$之上，覆盖$p$和$\neg$，再在$q$之上。
2. 沿$(\neg (p \to q) \vee p)$依次写下每个符号后的计数，得到$1, 1, 2, 2, 2, 2, 1, 1, 1, 0$。
3. $\to \wedge p q \neg r$。这个公式串$\leftrightarrow \neg p \vee q \neg r$读作$\neg p \leftrightarrow (q \vee \neg r)$。
:::

::: answer chk:plf-induction
1. 子公式为$((p \to q) \to (\neg p \vee r))$、$(p \to q)$、$(\neg p \vee r)$、$\neg p$、$p$、$q$和$r$，共七个。深度为3，长度为14。
2. 有$b = 3$个二元连接词和$m = 3$个否定，因此长度为$4 \cdot 3 + 3 + 1 = 16$，其中有4个变量出现。数一数符号总数，得到的结果相同。
3. 对于原子公式$\alpha$，有$n(\alpha) = 0$；且$n(\neg \psi) = n(\psi) + 1$，以及$n((\psi \circ \chi)) = n(\psi) + n(\chi)$。
:::

::: answer chk:plf-valuations
1. $p \to q$得0，$\neg p$得0，$\neg p \vee r$得0，根节点得$0 \to 0 = 1$。
2. 变量是$p_1$、$p_2$和$p_3$，所以表格有8行。
3. $\varphi = p$有$\overline{v}(\varphi) = 1 \neq 0 = \overline{w}(\varphi)$。公式$p \vee q$包含$p$，并在两种情况下都得到1。
:::

::: answer chk:plf-consequence
1. 两者均不可满足。在第一个情形中，$\neg p$和$\neg q$推出$p = q = 0$，然后$p \vee q$为0。在第二个情形中，$\neg r$推出$r = 0$，接着$p \to r$和$q \to r$推出$p = q = 0$，然后$p \vee q$为0。
2. $p \vee q, \neg p \models q$成立：若$p \vee q$为1且$p$为0，则$q$为1。$p \to q \models q \to p$不成立：当$p = 0$且$q = 1$时，$p \to q$满足，但$q \to p$的值为0。
3. 每个$v$都使$p \vee \neg p$的值为1，因此$\neg (p \vee \neg p)$的值为0。所以$\{\neg (p \vee \neg p)\}$是不可满足的。于是当$\Gamma = \varnothing$时，有@prop:plf-consequence-unsat蕴含$\models p \vee \neg p$。
:::

::: answer chk:plf-substitution
1. $((\neg q \to q) \vee \neg \neg q)$，以及$((q \to p) \vee \neg q)$。
2. $(p \to (r \wedge s)) \vee ((r \wedge s) \to p)$.
3. $\neg (p \to q) \equiv \neg (\neg p \vee q) \equiv \neg \neg p \wedge \neg q \equiv p \wedge \neg q$，依次用到@prop:implication-as-or、德摩根律（@prop:de-morgan-logic）和双重否定律（@prop:stmt-laws），每一步都用@prop:plf-replacement。
:::

::: answer chk:plf-counting
1. $2^{2^3} = 256$。恰好在一行取值为1的函数由这一行唯一确定，所以有8个。
2. $T_4 = T_0 T_3 + T_1 T_2 + T_2 T_1 + T_3 T_0 = 5 + 2 + 2 + 5 = 14$。$T_3$的五个公式是$(((p \wedge p) \wedge p) \wedge p)$、$((p \wedge (p \wedge p)) \wedge p)$、$((p \wedge p) \wedge (p \wedge p))$、$(p \wedge ((p \wedge p) \wedge p))$和$(p \wedge (p \wedge (p \wedge p)))$。
3. $2^{20} = 1\,048\,576$ 每微秒一行：约一秒。
:::

## 练习题

::: solution exr:plf-is-formula
1. 一个公式：$p, q, r, (q \vee r), (p \wedge (q \vee r))$。
2. 不是公式。它以$\neg$开头，因此只能是$\neg \psi$，其中$\psi = (p) \to q$。这个公式串以左括号开头，因此只能是$(\theta \circ \chi)$，并以右括号结尾；但它以$q$结尾。
3. 不是公式。如果它是$(\psi \circ \chi)$，那么$\psi$和$(p \to q)$都是从第二个符号开始的公式，所以由@cor:plf-no-prefix得$\psi = (p \to q)$。这样下一个符号就是右括号，而不是二元连接词。
4. 一个公式：$p, \neg p, q, \neg q, \neg \neg q, (\neg p \leftrightarrow \neg \neg q)$。
5. 不是公式。如果它是$(\psi \circ \chi)$，那么$\psi$以变量$p$开头，所以由@lem:plf-forms得$\psi = p$；于是$\circ = \wedge$，且$\chi = q \wedge r$，而后者以变量开头，并且不止一个符号。
6. 不是公式：它以$\bot$开头，因此就应是原子公式，但它有两个符号。
:::

::: solution exr:plf-trees
1. 主联结词是$\wedge$，它作用于$p \to q$和$q \to p$两棵子树。深度为2。子公式有：这个公式、$(p \to q)$、$(q \to p)$、$p$、$q$；共五个。
2. 主联结词是$\neg$；然后依次是$\neg$和$\vee$，叶子$p$和$\neg$位于$q$之上。深度为4。子公式：$\neg \neg (p \vee \neg q)$、$\neg (p \vee \neg q)$、$(p \vee \neg q)$、$p$、$\neg q$、$q$；共六个。
3. 主联结词是$\vee$。左部$((p \wedge q) \wedge r)$和右部$\neg (p \to \bot)$的深度都是2，所以整个公式的深度为3。子公式：这个公式、$((p \wedge q) \wedge r)$、$(p \wedge q)$、$\neg (p \to \bot)$、$(p \to \bot)$、$p$、$q$、$r$、$\bot$；共九个。
:::

::: solution exr:plf-evaluate
1. $p \to q$是0，$q \to r$是1，所以值为1。
2. $\neg r$是0，$q \vee \neg r$是0，$p \leftrightarrow 0$是0，其值为1。
3. $p \wedge q$等于0，所以$(p \wedge q) \to r$等于1。$q \to r$等于1，所以$p \to (q \to r)$等于1。其值为$1 \leftrightarrow 1 = 1$。事实上，这个公式是一个重言式。
:::

::: solution exr:plf-tautologies
1、2、3、5和6是重言式。对于第2个公式，要使它为0，需要$p = 0$且$(p \to q) \to p$为1；但$p \to q$在$p = 0$时为1，所以$(p \to q) \to p$是$1 \to 0 = 0$。公式4不是重言式：当$p = 1$且$q = 0$时，$1 \to 0 = 0$。
:::

::: solution exr:plf-smallest-set
1. 公式集包含原子公式，并且若$\psi$和$\chi$是公式，则$\neg \psi$和$(\psi \circ \chi)$也是公式：把构造序列接起来，并加上新串。现在设$S$是闭集。对公式进行归纳，每个公式都在$S$中：原子公式在其中，而且规则保持$S$。所以公式集是闭集，并且包含在每一个闭集中，因此它是所有闭集的交集。
2. 设$L(\sigma)$是左括号的个数，$B(\sigma)$是二元连接词的个数。原子公式有$L = B = 0$。字符串$\neg \sigma$和$\sigma$具有相同的$L$和$B$。字符串$(\sigma \circ \tau)$有$L = L(\sigma) + L(\tau) + 1$和$B = B(\sigma) + B(\tau) + 1$。所以满足$L = B$的集合是闭集，由第1部分可知它包含每个公式。字符串$(p)$有$L = 1$和$B = 0$，而$((p \wedge q))$有$L = 2$和$B = 1$。
:::

::: solution exr:plf-recursion-parts
设$Y$是由所有数对$(\varphi, x)$组成的集合，其中$\varphi$是公式且$x \in X$。对@thm:plf-recursion-formulas应用以$Y$中的元素为值的递归定理，给出$a'(\alpha) = (\alpha, a(\alpha))$、$g'_\neg((\psi, x)) = (\neg \psi, h_\neg(\psi, x))$和$g'_\circ((\psi, x), (\chi, y)) = ((\psi \circ \chi), h_\circ(\psi, \chi, x, y))$。设$G$是它给出的函数。对$\varphi$归纳可知，$G(\varphi)$的第一个元素是$\varphi$。所以若$F(\varphi)$是$G(\varphi)$的第二个元素，则$F(\neg \psi) = h_\neg(\psi, F(\psi))$，对$\circ$也一样。唯一性可像定理中那样对公式归纳。对于$\operatorname{Sub}$，取$h_\neg(\psi, A) = \{\neg \psi\} \cup A$和$h_\circ(\psi, \chi, A, B) = \{(\psi \circ \chi)\} \cup A \cup B$。
:::

::: solution exr:plf-consequence-both
1. 若$\Gamma$不可满足，则两个结论成立，因为无需进行任何赋值检验。若$v$满足$\Gamma$，则两个结论得出$\overline{v}(\varphi) = 1$和$\overline{v}(\neg \varphi) = 1$，二者不可能同时成立。
2. 一个满足$\Delta$的赋值也满足$\Gamma$，因此也满足$\varphi$。
3. 设$v$满足$\Gamma$。则$\overline{v}(\varphi) = 1$，所以$v$满足$\Gamma \cup \{\varphi\}$，且$\overline{v}(\psi) = 1$。
4. $\overline{v}(\varphi \wedge \psi) = \min(\overline{v}(\varphi), \overline{v}(\psi))$等于1，当且仅当两个值都为1。举例来说，取$\Gamma = \varnothing$、$\varphi = p$和$\psi = \neg p$：$\models p \vee \neg p$，但$p$和$\neg p$都不是重言式。
:::

::: solution exr:plf-depth
1. 由$\varphi$进行归纳。对于原子$\varphi$，$\ell = 1 = 2^{2} - 3$。对于$\neg \psi$，$d(\psi) = d - 1$，因此$\ell = 1 + \ell(\psi) \leq 1 + 2^{d+1} - 3 \leq 2^{d+2} - 3$。对于$(\psi \circ \chi)$，两部分的深度均不超过$d - 1$，且上界随深度增加而增长，所以$\ell \leq 3 + 2(2^{d+1} - 3) = 2^{d+2} - 3$。
2. 对于原子$\varphi$，$0 \leq 0$。对于$\neg \psi$，$d = d(\psi) + 1 \leq \ell(\psi) = \ell - 1$。对于$(\psi \circ \chi)$，$d = \max(d(\psi), d(\chi)) + 1 \leq \max(\ell(\psi), \ell(\chi)) \leq \ell - 1$，因为$\ell = \ell(\psi) + \ell(\chi) + 3$。
3. 第1部分的等号可以取到：$\varphi_0 = p$和$\varphi_{d+1} = (\varphi_d \wedge \varphi_d)$时，用同样的计算得到长度$2^{d+2} - 3$。第2部分的等号也可以取到：$p$时，长度不变，只需在前面加上$d$个符号$\neg$。
:::

::: solution exr:plf-equivalences
1. 两边都等于1当且仅当$p$和$q$的值相同。
2. 两边都等于1当且仅当$p$和$q$取不同的值。
3. 模2时，$a \leftrightarrow b = 1 + a + b$。所以两边都是$p + q + r \pmod 2$。
4. 当$p = 0$且$r = 0$时，左边为1，右边为$(0 \to q) \to 0 = 1 \to 0 = 0$。
:::

::: solution exr:plf-count-neg-and
没有连接词的公式是$p$或$q$。由@thm:plf-unique-readability可知，有$k \geq 1$个连接词的公式，要么是$\neg \psi$，其中$\psi$有$k - 1$个连接词；要么是$(\psi \wedge \chi)$，其中$i$和$k - 1 - i$各对应一个$i$；这两种情况不重叠。这给出了递推关系，以及$N_1 = 6$、$N_2 = 30$、$N_3 = 186$、$N_4 = 1290$。该软件包的Go测试通过列出所有公式，核对这些数。
:::

::: solution exr:plf-readability-by-count
1. $\circ$前面的部分是$(\psi$，计数为$1 + c(\psi) = 1$。$\psi$中的二元连接词都紧跟在形如$(\tau$的串后面，其中$\tau$是$\psi$的非空真前缀。在公式中，$\neg$后面不会紧跟二元连接词，所以$\tau$不可能只由$\neg$组成。因此由@lem:plf-parenthesis-count得$c(\tau) \geq 1$，计数至少为2。$\chi$中的二元连接词也紧跟在形如$(\psi \circ \tau'$的串后面，计数同样是$1 + c(\tau') \geq 2$。
2. 设$(\psi \circ \chi) = (\psi' \circ' \chi')$。由第一部分关于第一次读法的结论，它的主联结词是唯一计数为 1 的二元联结词。由第一部分关于第二次读法的结论，$\circ'$的计数为 1。所以$\circ'$与$\circ$是同一次出现，于是$\psi = \psi'$且$\chi = \chi'$。
3. 从左到右读这个公式，并记录计数。如果第一个符号是$\neg$，主联结词就是这个$\neg$。否则，主联结词是计数为 1 时遇到的第一个二元联结词。
:::

::: solution exr:plf-replacement-direct
固定$v$，使$\overline{v}(\psi) = \overline{v}(\psi')$，并对$\chi$进行归纳来证明$\overline{v}(\chi[\psi/p]) = \overline{v}(\chi[\psi'/p])$。当$\chi = p$时，这就是假设。对另一个原子公式$\chi$，两边都是$\overline{v}(\chi)$。这些步骤由$\overline{v}$的递归定义推出。如果$\psi \equiv \psi'$，则每个$v$都有$\overline{v}(\psi) = \overline{v}(\psi')$，由此得到@prop:plf-replacement。如果$\Gamma \models \psi \leftrightarrow \psi'$，则每个满足$\Gamma$的$v$都有$\overline{v}(\psi) = \overline{v}(\psi')$，因此满足$\chi[\psi/p] \leftrightarrow \chi[\psi'/p]$。
:::

::: solution exr:plf-polish
1. 对公式作归纳。原子公式的权重为 1，且没有非空真前缀。对于$\neg \psi$，权重为$0 + 1$，其非空真前缀是$\neg$（权重为 0），或者是$\neg \tau$，其中$w(\tau) \leq 0$。对于$\circ \psi \chi$，权重为$-1 + 1 + 1 = 1$，其非空真前缀有：$\circ$（权重为$-1$）、$\circ \tau$（权重至多为$-1$）、$\circ \psi$（权重为 0）和$\circ \psi \tau'$（权重至多为 0）。
2. 波兰式的真正前缀权重至多为 0，所以它不是波兰式，因为波兰式的权重为 1。于是@thm:plf-unique-readability的证明仍然成立：第一个符号决定了形式；而在$\circ \psi \chi = \circ \psi' \chi'$中，$\psi$和$\psi'$中有一个是另一个的前缀，所以有$\psi = \psi'$和$\chi = \chi'$。
3. 对$\sigma$的长度作强归纳。只含一个符号且权重为 1 的字符串是变量或$\bot$。否则，第一个符号$s$的权重至多为 0。若$s = \neg$，则剩余部分的权重为 1，且具有同样的性质，所以由归纳假设，它是波兰式。若$s$是二元联结词，则剩余部分各初始段的权重从 0 开始，每读一个符号至多增加 1，最后达到 2。把剩余部分写成$\tau \rho$，其中$\tau$是权重为 1 的最短初始段。于是$\tau$和$\rho$的权重都是 1，且都具有该性质，所以它们都是波兰式，$s \tau \rho$也是波兰式。
:::

::: solution exr:plf-catalan
1. 由@exr:plf-polish，具有这一性质的字符串就是波兰式；由唯一可读性，每个波兰式恰好对应一个公式。在$p$和$\wedge$中，含$n$个联结词的公式有$n + 1$个$p$出现，依据是@ex:plf-length。
2. 把字符串反转：权重为 1 的字符串是好的，当且仅当它的反转的每个非空初始段权重都为正。所以只需证明：和为 1 的数列$y_1, \dots, y_N$（各项为$\pm 1$）恰好有一个轮换，使所有部分和都为正。设$P_k = y_1 + \dots + y_k$，其中$y_k$以周期$N$重复，使得$P_{k+N} = P_k + 1$。从位置$i$之后开始的轮换（$0 \leq i < N$）的部分和为$P_k - P_i$（$i < k \leq i + N$）。它们全部为正，当且仅当$P_i < P_k$（$i < k < N$）且$P_i \leq P_j$（$0 \leq j \leq i$）。所以$i$必须是$\{0, \dots, N - 1\}$中$P$取最小值的最后一个位置，而这样的位置恰好有一个。
3. 由于$n$和$n + 1$互素，由$n$个$\wedge$和$n + 1$个$p$组成的字符串有$2n + 1$个不同的轮换。所以这$\binom{2n+1}{n}$个字符串分成每组$2n + 1$个，每组恰有一个好字符串，于是$T_n = \frac{1}{2n+1} \binom{2n+1}{n} = \frac{(2n)!}{n! \, (n+1)!} = \frac{1}{n+1} \binom{2n}{n}$。
:::

::: solution exr:plf-iff-parity
1. 模 2 意义下，$1 - a \equiv 1 + a$，且$(a \leftrightarrow b) \equiv 1 + a + b$。对变量，取$c = 0$时公式成立。对$\neg \psi$和$(\psi \leftrightarrow \chi)$，常数增加 1，各计数$n_p$相加，所以公式仍成立。
2. 没有$\bot$时，@ex:plf-length表明$\leftrightarrow$出现$\sum_p n_p - 1$次。如果每个$n_p$都是偶数，那么对每个$v$，其值为$c$，并且$c \equiv 1 + (\text{number of } \neg)$，它等于 1 当且仅当$\neg$出现偶数次。反之，设$\varphi$是重言式。所有值取 0 的赋值给出$c \equiv 1$；改变一个变量$p$的值会使取值改变$n_p$，所以每个$n_p$都是偶数。于是和前面一样，$\neg$出现偶数次。
3. 第一个是重言式：$p$和$q$各出现两次，而$\neg$从未出现。第二个不是，因为$q$仅出现一次。
:::

::: solution exr:plf-post
1. $(p \vee p) \to p$等于$\neg (p \vee p) \vee p$，当$p = 1$或$p = 0$时，它的值为 1。第二、第三和第四条公理成立，因为析取式只要有一部分为 1，它的值就是 1。对于第五条公理，值为 0 需要$q \to r = 1$、$p \vee q = 1$和$p \vee r = 0$。于是$p = r = 0$，所以$q = 1$，而$q \to r = 0$，产生矛盾。
2. 由@prop:plf-substitution，代入保持重言式。如果$\varphi$和$\varphi \to \psi$都是重言式，那么每个$v$都使$\overline{v}(\varphi) = 1$和$\overline{v}(\varphi \to \psi) = 1$成立，所以$\overline{v}(\psi) = 1$。对推导长度作归纳，每个定理都是重言式。
3. 如果$\varphi$和$\neg \varphi$都是定理，那么它们都是重言式，但$\overline{v}(\neg \varphi) = 1 - \overline{v}(\varphi)$。公式$p$不是重言式，所以它不是定理。
:::

::: solution exr:plf-frege
1. 对于$a \to (b \to a)$，值为 0 需要$a = 1$和$b \to a = 0$，所以$a = 0$。对于第二个，若值为 0，则需$c = 1$，且由$c \to a = 0$需$a = 0$；于是$c \to b = 1$给出$b = 1$，所以$c \to (b \to a) = 1 \to 0 = 0$，与第一个前提矛盾。对于第三个，值为 0 需要$b = 1$、$d = 1$和$a = 0$，于是$d \to (b \to a)$为 0。第四个是逆否命题（@prop:contrapositive），最后两个是双重否定。
2. 每个条件式都把其后件与前件放在由一条斜线连接的两行上，所以这个图就是生成树，在页面上的位置代替了括号。
3. $\varphi \wedge \psi \equiv \neg (\varphi \to \neg \psi)$，$\varphi \vee \psi \equiv \neg \varphi \to \psi$，$\varphi \leftrightarrow \psi \equiv \neg ((\varphi \to \psi) \to \neg (\psi \to \varphi))$，以及$\bot \equiv \neg (p \to p)$。对公式作归纳，每一步都用@prop:plf-replacement，每个公式都等价于只用$\neg$和$\to$表示的公式。
:::

::: solution exr:plf-compute-table
1. 表格与@exr:plf-tautologies一致。
2. 对每个$n$，计数为$2^{n-1}$。由@exr:plf-iff-parity，$\overline{v}(\varphi_n) \equiv (n - 1) + v(p_1) + \dots + v(p_n) \pmod 2$，且恰好一半的$2^n$种赋值给出每种奇偶性。
3. 时间增长如$n 2^n$：$n$每增加 2，时间大约乘以 4。从$n = 20$到$n = 40$，倍数约为$2 \cdot 2^{20}$，即两百万。在$n = 20$时需 1 秒的表格，在$n = 40$时约需 24 天。
:::
