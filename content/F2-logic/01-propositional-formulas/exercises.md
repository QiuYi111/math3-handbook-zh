---
title: 练习
---

::: exercise exr:plf-is-formula {level=1}
下列哪些字符串是公式？对每个公式，给出一个构造序列。对每个不是公式的字符串，用@lem:plf-forms或@lem:plf-parenthesis-count说明理由。

1. $(p \wedge (q \vee r))$
2. $\neg (p) \to q$
3. $((p \to q))$
4. $(\neg p \leftrightarrow \neg \neg q)$
5. $(p \wedge q \wedge r)$
6. $\bot \bot$
:::

::: exercise exr:plf-trees {level=1}
画出每个公式的形成树，并给出它的主联结词、深度和子公式个数。

1. $((p \to q) \wedge (q \to p))$
2. $\neg \neg (p \vee \neg q)$
3. $(((p \wedge q) \wedge r) \vee \neg (p \to \bot))$
:::

::: exercise exr:plf-evaluate {level=1}
设 $v(p) = 1$、$v(q) = 0$ 和 $v(r) = 1$。对每个公式，逐节点计算 $\overline{v}(\varphi)$。

1. $((p \to q) \vee (q \to r))$
2. $\neg (p \leftrightarrow (q \vee \neg r))$
3. $(((p \wedge q) \to r) \leftrightarrow (p \to (q \to r)))$
:::

::: exercise exr:plf-tautologies {level=1}
用真值表判断哪些公式是永真式。对于每一个不是永真式的公式，给出一个取值为 0 的赋值。

1. $p \to (q \to p)$
2. $((p \to q) \to p) \to p$
3. $(p \to q) \vee (q \to p)$
4. $(p \vee q) \to (p \wedge q)$
5. $\bot \to p$
6. $((p \to q) \wedge (q \to r)) \to (p \to r)$
:::

::: exercise exr:plf-smallest-set {level=2}
称字符串集合$S$是闭的，如果它包含每个变量和$\bot$，并且对一切$\sigma, \tau \in S$及每个二元联结词$\circ$，都包含$\neg \sigma \in S$和$(\sigma \circ \tau) \in S$。

1. 证明公式集合是封闭的，并且它是每个封闭集合的子集。因此，它等于所有封闭集合的交集。
2. 证明：所有满足“左括号个数等于二元联结词出现次数”的字符串构成的集合是闭的。由此推出$(p)$和$((p \wedge q))$不是公式。
:::

::: exercise exr:plf-recursion-parts {level=2}
证明@thm:plf-recursion-formulas的这种形式，其中规则可以利用已构造出的部分本身。设$a$同那里一样，设$h_\neg$和$h_\circ$是函数，使得对一切公式$\psi$、$\chi$及一切$x, y \in X$，都有$h_\neg(\psi, x) \in X$和$h_\circ(\psi, \chi, x, y) \in X$。那么恰好存在一个$F$，满足$F(\alpha) = a(\alpha)$、$F(\neg \psi) = h_\neg(\psi, F(\psi))$和$F((\psi \circ \chi)) = h_\circ(\psi, \chi, F(\psi), F(\chi))$。（把该定理用于取值在有序对集合$(\varphi, x)$中的情形。）验证$\operatorname{Sub}$是这样递归定义的。
:::

::: exercise exr:plf-consequence-both {level=2}
设$\Gamma$和$\Delta$为公式集合。

1. 证明$\Gamma \models \varphi$与$\Gamma \models \neg \varphi$同时成立，当且仅当$\Gamma$不可满足。
2. 证明若$\Gamma \subseteq \Delta$和$\Gamma \models \varphi$，则$\Delta \models \varphi$。
3. 证明若$\Gamma \models \varphi$和$\Gamma \cup \{\varphi\} \models \psi$，则$\Gamma \models \psi$。
4. 证明：$\Gamma \models \varphi \wedge \psi$成立当且仅当$\Gamma \models \varphi$和$\Gamma \models \psi$都成立。举例说明：$\Gamma \models \varphi \vee \psi$不能推出$\Gamma \models \varphi$或$\Gamma \models \psi$。
:::

::: exercise exr:plf-depth {level=2}
设 $\varphi$ 的长度为 $\ell$，深度为 $d$。

1. 证明 $\ell \leq 2^{d+2} - 3$。
2. 证明$d \leq \ell - 1$。
3. 对每个$d$，找出第一部分中取等号的公式，以及第二部分中取等号的公式。
:::

::: exercise exr:plf-equivalences {level=2}
证明等价关系1到3，可以用真值表，或用像@sec:plf-substitution中那样的替换链；并说明4不成立。

1. $p \leftrightarrow q \equiv (p \to q) \wedge (q \to p)$
2. $\neg (p \leftrightarrow q) \equiv p \leftrightarrow \neg q$
3. $(p \leftrightarrow q) \leftrightarrow r \equiv p \leftrightarrow (q \leftrightarrow r)$
4. $p \to (q \to r) \equiv (p \to q) \to r$
:::

::: exercise exr:plf-count-neg-and {level=2}
设$N_k$为用变量$p$和$q$、联结词$\neg$和$\wedge$构造、且联结词出现总次数恰为$k$的公式个数。证明当$k \geq 1$时$N_0 = 2$和$N_k = N_{k-1} + \sum_{i=0}^{k-1} N_i N_{k-1-i}$成立，并计算$N_1, \dots, N_4$。
:::

::: exercise exr:plf-readability-by-count {level=3}
设$\varphi = (\psi \circ \chi)$是一个公式。对$\varphi$中二元联结词的一次出现，定义它的计数为$c(\tau)$，其中$\tau$是$\varphi$中位于该次出现之前的部分。

1. 证明主联结词$\circ$的计数为1，且$\varphi$中每个其他二元联结词的计数至少为2。
2. 不用@cor:plf-no-prefix，再次推出@thm:plf-unique-readability。
3. 描述一个算法，从左到右扫描一遍，就能找出公式的主联结词。
:::

::: exercise exr:plf-replacement-direct {level=3}
直接对$\chi$进行归纳，不借助@lem:plf-substitution-values，证明@prop:plf-replacement。然后证明一个更强的结论：若$\Gamma \models \psi \leftrightarrow \psi'$，则$\Gamma \models \chi[\psi/p] \leftrightarrow \chi[\psi'/p]$。
:::

::: exercise exr:plf-polish {level=3}
给每个变量和$\bot$赋权值1，给$\neg$赋权值0，给每个二元连接词赋权值$-1$。字符串的权值是其所有符号权值的和。

1. 证明每个公式的波兰式具有权重 1，且其每一个非空真前缀的权重至多为 0。
2. 证明：任何波兰形式的真初始段都不是波兰形式，并由此推导出波兰形式的唯一可读性。
3. 证明第1部分的逆命题：任何一个由这些符号构成的非空字符串，如果其权重为1，且每个非空真前缀的权重都不超过0，那么它就是某个公式的波兰形式。
:::

::: exercise exr:plf-catalan {level=3}
设$T_n$如@prop:plf-catalan所述。被$T_n$计数的公式具有波兰形式，包含$n$个符号$\wedge$和$n + 1$个符号$p$，顺序不定。

1. 用@exr:plf-polish证明：$T_n$是由$n$个符号$\wedge$和$n + 1$个符号$p$组成的字符串的个数，其中每个非空真前缀的权重都不超过0。
2. 取任意一个由$n$个符号$\wedge$和$n + 1$个符号$p$组成的字符串。证明其恰好有一个$2n + 1$次旋转（将末尾部分移到前面）具有性质1。
3. 推导出 $T_n = \frac{1}{2n+1} \binom{2n+1}{n} = \frac{1}{n+1} \binom{2n}{n}$。
:::

::: exercise exr:plf-iff-parity {level=3}
设$\varphi$是一个仅包含变量、$\neg$和$\leftrightarrow$的公式。

1. 对$\varphi$进行归纳，证明对每个赋值$v$，都有$\overline{v}(\varphi) \equiv c + \sum_p n_p v(p) \pmod 2$，其中$n_p$是变量$p$在$\varphi$中出现的次数，$c$是$\neg$和$\leftrightarrow$出现的次数。
2. 推导出$\varphi$是永真式，当且仅当每个变量在$\varphi$中出现偶数次，且$\neg$中出现偶数次。
3. $((p \leftrightarrow q) \leftrightarrow (q \leftrightarrow p))$是否是永真式？$(p \leftrightarrow (\neg p \leftrightarrow q))$是否是永真式？
:::

::: exercise exr:plf-post {level=4 source=post1921}
埃米尔·波斯特研究了《数学原理》中的命题部分。其公式使用$\neg$和$\vee$，其中$\varphi \to \psi$是$\neg \varphi \vee \psi$的缩写。定理是从五个公理出发、经两条规则推出的公式。这些公理是
$$ \begin{gathered} (p \vee p) \to p, \quad q \to (p \vee q), \quad (p \vee q) \to (q \vee p), \\ (p \vee (q \vee r)) \to (q \vee (p \vee r)), \quad (q \to r) \to ((p \vee q) \to (p \vee r)) . \end{gathered} $$
规则是代入（由$\varphi$推导出$\varphi[\psi/p]$）和假言推理（由$\varphi$和$\varphi \to \psi$推导出$\psi$）。

1. 证明每个公理都是永真式。
2. 对推导的长度进行归纳，证明每个定理都是永真式。
3. 推导出该系统是一致的：没有任何公式$\varphi$使$\varphi$和$\neg \varphi$同时为定理。另外证明$p$不是定理。
:::

::: exercise exr:plf-frege {level=4 source=frege1879}
戈特洛布·弗雷格的《概念文字》以二维形式书写公式。"如果$B$，那么$A$"的画法是：$A$画在一条水平线上，$B$画在下面一条水平线上，中间用一条竖线把两行连起来。一条线下面加一小段竖线，就表示否定该线之后的内容。本书中的命题公理用我们的记号写出来是：$a \to (b \to a)$；$(c \to (b \to a)) \to ((c \to b) \to (c \to a))$；$(d \to (b \to a)) \to (b \to (d \to a))$；$(b \to a) \to (\neg a \to \neg b)$；$\neg \neg a \to a$；和$a \to \neg \neg a$。

1. 证明这六个公理都是永真式。
2. 弗雷格画的公式是一棵横放的树。他的记法不需要括号，因为树的结构本身就确定了各部分如何组合。
3. 证明$\neg$、$\wedge$、$\vee$、$\to$和$\leftrightarrow$中的每个公式都等价于$\neg$和$\to$中的某个公式，因此弗雷格用这两个连接词并没有损失表达能力。
:::

::: exercise exr:plf-compute-table {level=2 compute=true}
用包 examples/F2/formula，或自己写一个读取器，把给定的字符串当作公式，打印它的真值表。

1. 打印公式@exr:plf-tautologies的表格，并核对你的答案。
2. 设 $\varphi_n = ((\dots((p_1 \leftrightarrow p_2) \leftrightarrow p_3) \dots) \leftrightarrow p_n)$。统计 $n = 1, \dots, 12$ 中值为 1 的行数，并用 @exr:plf-iff-parity 解释这些计数结果。
3. 测量为$n = 16, 18, 20, 22$打印$\varphi_n$的真值表所需的时间，并估计$n = 40$所需的时间。
:::
