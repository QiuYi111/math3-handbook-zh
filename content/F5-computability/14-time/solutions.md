---
title: 答案与解法
---

## 自我检测

::: answer chk:pnp-time
1. $5 \cdot 6 / 2 + 1 = 16$在$0000$、$0110$、$1001$和$1111$上。
2. $x = 2^n - 1$的长度是$n$，共需$2^n$步，因此时间为$2^n$。
3. $R_1$被提及三次，而$\ell(12) = 4$，所以$1 + 3 \cdot 4 = 13$。
:::

::: answer chk:pnp-invariance
1. $O(t^2) = O(n^4)$，指数为$4$。
2. 若$i = j$或$i = k$，写出$R_i$将会破坏正在被读取的操作数。
3. $256$，单位成本为$13$。
:::

::: answer chk:pnp-feasible
1. 二进制计数器数的是$1$的个数。反过来，一个$k$位的数要用$t \ge 2^{k - 1}$个符号表示。
2. 找一个$N$的编码$u$，使得$p(|u|) < 2^{|u|}$。
3. 并非如原文所写，因为它使用了 $D$ 中的时间界限。没有时钟时，它就变成了 @thm:halt-halting 的证明。
:::

::: answer chk:pnp-cook-levin
1. 由不变量，每一行恰好有一个带头，所以这种窗口不会出现，$f$也不必在它们上面定义。
2. $(2 + 1)^2 \cdot 12 = 108$.
3. 需要$T \ge n + p(n)$才能容纳$x \# y$，而这时在$T$步内停机就必须意味着在$p(n)$步内停机。
:::

::: answer chk:pnp-relativize
1. 有了预言机，一次一步的查询就能判定成员关系。没有它，@prop:pnp-bounded-halting-decidable适用。
2. 这样，在第$i$阶段加入的词就不会改变更早的机器所看到的答案。
:::

## 练习题

::: solution exr:pnp-successor
依@prop:turm-binary-successor，平均值为$2n + 2 + 2^{-n}$，相较$t_{\mathrm{Succ}}(n) = 2n + 3$。
:::

::: solution exr:pnp-polynomial
第一个断言是$O$的传递性。对于补集，在末尾添加交换$0$与$1$的行，多两步。对于并集和交集，一台有两个磁带的机器分别在输入的每个副本上运行一台机器，再合并答案；@thm:pnp-multitape可改为单磁带。
:::

::: solution exr:pnp-bh
兰兰在回文$0110$上走$16$步，所以第一个词不在$\mathrm{BH}$中，第二个词在。
:::

::: solution exr:pnp-pal-two-tapes
一行$p, (a, b) \mapsto (a', b'), D_1 D_2, p'$同时作用于两条带子。$\mathit{copy}$有$(x, \sqcup) \mapsto (x, x)$、RR和$(\sqcup, \sqcup)$、LL，用来$\mathit{rewind}$：$n + 1$步。$\mathit{rewind}$先用LS移过输入，再用RS移到$\mathit{cmp}$：$n + 1$步。在$\mathit{cmp}$中，$(x, x) \mapsto (\sqcup, x)$、RL和$(x, y) \mapsto (\sqcup, y)$、RS在$\mathit{rej}$为$x \ne y$时适用；$\mathit{rej}$用RS擦掉其余部分。这共需$n$步。在$(\sqcup, y)$上，$\mathit{cmp}$写入$1$，$\mathit{rej}$写入$0$，移动L到$\mathit{fin}$，$\mathit{fin}$移动R并停止：$2$步。总步数为每个词$3n + 4$步。
:::

::: solution exr:pnp-simulation
$197 \cdot (128 + 392 + 4 + 5) + 131 = 104\,344$，约为$26\,467$的四倍。这个上界允许标记每轮都向外移动，但它们并没有这样做。
:::

::: solution exr:pnp-np-sigma
对$A \cup B$，一个证书是一位指明验证者的比特，后接该验证者的证书；对$A \cap B$，证书是一对证书。若$f$在时间$r(n)$内把$A$归约到$B$，则$V_B(f(x), y)$是$A$的验证者，证书长度为$p(r(|x|))$。
:::

::: solution exr:pnp-two-step
$9 \cdot 67 + 3 + 2(126 + 270) + 1 = 1399$。奇偶性机器在第$1$步后停机，用了$2$步，所以该公式可满足。
:::

::: solution exr:pnp-unit-add
$\mathrm{inc}$和$\mathrm{add}$使最长的寄存器最多增加一位，其余操作不会让任何寄存器长于最长的那个。所以每个寄存器最多有$n + U$位数字，每条指令的代价最多为$1 + 3(n + U)$。
:::

::: solution exr:pnp-bh-exp
用二进制计数器时，这$t < 2^m$个模拟步骤每步花费$O(m)$，$O(m 2^m)$是在三条带子上的花费，在一条带子上则要花费它的平方。
:::

::: solution exr:pnp-multitape-general
由$n \le t$和$t + 1 \le 2t$，得$(t + 1)(4t + 2k + 5) \le 8t^2 + (4k + 10)t \le (4k + 18) t^2$和$2t + 3 \le 5t^2$。若$t < n$，则上界至多为$(t + 1)(4n + 2k + 5) + 2n + 3 = O(n (t + 1))$，所以所有情况下时间都是$O((n + t)^2)$。
:::

::: solution exr:pnp-register-div
竖式除法对$R_j$的$b$位数字中的每一位，都对齐$R_k$比较并相减一次，每次用$O(\lambda)$步。因此它的代价为$O(\lambda^2)$，与$\mathrm{mul}$相同，界限$c(n + C)^2$仍然成立。
:::

::: solution exr:pnp-two-way-tableau
使用单元格$-T, \dots, T$，并采用在单元格$0$处不加特殊情形的局部规则。在@eq:pnp-tableau-count中，把(a)里的$(T + 1)^2$个单元格换成$(T + 1)(2T + 1)$，把(b)里的$T + 1$个子句换成$2T + 1$，把(c)里的$T - 1$个内部单元格换成$2T - 1$。计数仍为$O(T^2)$。
:::

::: solution exr:pnp-conp
设$A$是NP完全的，且$A \in \mathrm{coNP}$。对$B \in \mathrm{NP}$，$B \le_p A$推出$\overline{B} \le_p \overline{A} \in \mathrm{NP}$，所以由@exr:pnp-np-sigma和$B \in \mathrm{coNP}$得$\overline{B} \in \mathrm{NP}$。因此$\mathrm{NP} \subseteq \mathrm{coNP}$。若$B \in \mathrm{coNP}$，则$\overline{B} \in \mathrm{NP} \subseteq \mathrm{coNP}$，所以$B \in \mathrm{NP}$。
:::

::: solution exr:pnp-bh-np-complete
证书是$y$，带有$|y| = t$，查验方式如@prop:pnp-bounded-halting-decidable。对于$A \in \mathrm{NP}$，具有$M$和$p$的@prop:pnp-np-sigma-one，$x \mapsto \langle M \rangle \# x \# 1^{p(|x|)}$将$A$化为$\mathrm{BH}_N$。
:::

::: solution exr:pnp-cook1971
一个使公式为假的赋值，就是证明它不是永真式的证书。对$A \in \mathrm{coNP}$，设$f$把$\overline{A}$归约到CNF-SAT。那么$x \in A$当且仅当$\neg f(x)$是永真式，而由德摩根定律可在$\neg f(x)$的线性时间内把它变成DNF。
:::

::: solution exr:pnp-baker1975
列出预言机机器$M_1, M_2, \dots$，其时钟分别为$n^i$，每台机器出现无穷多次。设$n_0 = 0$，$B_0 = \emptyset$。在第$i$阶段，选择$n_i > n_{i - 1}^{i - 1}$，满足$n_i^i < 2^{n_i}$。$M_i$最多查询$n_i^i$个长度为$1^{n_i}$的词，所有词的长度都不超过$n_i^i < n_{i + 1}$。若它回答$1$，就设$B_i = B_{i - 1}$；否则就加入一个长度为$n_i$、它没有查询过的词。$B = \bigcup B_i$在$M_i$查询的词上与$B_{i - 1}$一致，所以$M_i^B$的回答与第$i$阶段相同，且在$1^{n_i}$上出错。每台多项式时间的机器都是某个$M_i$，因此$L_B \notin \mathrm{P}^B$。
:::

::: solution exr:pnp-compute
1. $8$个，即$1$的个数为奇数的那些词。
2. 依次为$8449$、$12\,147$、$16\,519$、$21\,565$、$27\,285$和$33\,679$，如@eq:pnp-tableau-count所示。由于$337 (T + 1)^2 - N = 683 T + 268$，比值趋于$337 = 67 + 270$，这正是单元格(a)和内部单元格(c)的比值。
:::

::: solution exr:pnp-lean
```lean
import Mathlib.Computability.TuringMachine.Computable

open Turing Computability

example : Nonempty (TM2ComputableInPolyTime encodeBool encodeBool (id : Bool → Bool)) :=
  ⟨idComputableInPolyTime encodeBool⟩

example : (idComputableInPolyTime encodeBool).time = 1 := rfl
```
:::
