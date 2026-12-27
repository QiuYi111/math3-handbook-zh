---
title: 图灵机与多项式时间
---

## 单带图灵机

第1章的字RAM模型能较好地统计实际程序的步数。对于下界和本章的问题类，更简单的模型更容易推理。A. M. 图灵在1936年提出了这一模型[@turing1937]。

::: definition def:npc-turing-machine (图灵机)
**图灵机**$M$有一个有限的状态集合$Q$和一个有限的带字母表$\Gamma$，其中包含$0$、$1$和空白符$\sqcup$。集合$Q$包含起始状态$q_0$、接受状态$q_{\mathrm{acc}}$和拒绝状态$q_{\mathrm{rej}}$。机器有一个转移函数
$$
\delta: (Q \setminus \{q_{\mathrm{acc}}, q_{\mathrm{rej}}\}) \times \Gamma \to Q \times \Gamma \times \{\mathrm{L}, \mathrm{R}\} .
$$
磁带是一排格子$0, 1, 2, \dots$。开始时，输入$x$放在格子$0, \dots, |x| - 1$中，其他格子都是$\sqcup$；读写头在0号格，处于状态$q_0$。若$\delta(q, a) = (q', b, D)$，其中$a$是读写头下的符号，则机器写入$b$，把读写头向左或向右移动一格，并进入状态$q'$。在0号格向左移动时，读写头停在0号格。机器进入$q_{\mathrm{acc}}$或$q_{\mathrm{rej}}$时停机，在第一种情况下接受$x$。
:::

::: lean def:npc-turing-machine
:::

配置包括状态、磁带内容和读写头的位置。每一步在一个位置改变配置，在输入$x$上的运行是从初始配置开始的一串配置。机器是确定性的：每个配置至多有一个后继。如果机器对每个输入都停机，并且恰好接受$L$中的字符串，那么它判定$L$。它在$x$上的时间是运行的步数，运行时间为
$$
t_M(n) = \max \{ \text{time of } M \text{ on } x : |x| = n \} .
$$
`Run`函数`Run`执行这些步骤。它把$\delta$存为映射；若数对$(q, a)$没有对应条目，则机器转入$q_{\mathrm{rej}}$。

::: algorithm alg:npc-turing-run (运行图灵机)
输入：机器$M$，字符串$x$，步数上限$T$。

1. 把$x$写到磁带上，令$q = q_0$、读写头位置$h = 0$和$s = 0$
2. 当$s < T$时：
3. $\quad$若$q = q_{\mathrm{acc}}$或$q = q_{\mathrm{rej}}$：返回答案并$s$
4. $\quad$令$\delta(q, \text{tape}[h]) = (q', b, D)$；在$h$处写$b$，把$h$按方向$D$移动，令$q = q'$和$s = s + 1$
5. 返回“未停机”
:::

```go file=examples/D12/np/turing.go region=turing-run
tape := []byte(input)
if len(tape) == 0 {
    tape = []byte{'_'}
}
state, head := m.Start, 0
for steps < limit {
    if state == m.Accept || state == m.Reject {
        return state == m.Accept, true, steps
    }
    a, ok := m.Delta[Key{state, tape[head]}]
    if !ok {
        return false, true, steps
    }
    tape[head] = a.Write
    head += a.Move
    if head < 0 {
        head = 0 // the head stays at the left end
    }
    if head == len(tape) {
        tape = append(tape, '_') // the tape grows to the right with blanks
    }
    state = a.State
    steps++
}
```

::: example ex:npc-palindromes (判定回文的机器)
回文正着读和反着读都一样，例如1001。@fig:npc-turing中的机器判定$\{0, 1\}$上的回文。在状态$s$中，它读第一个符号$c$，把它改为$\sqcup$，并进入$r_c$，这个状态记住了$c$。在$r_c$中，它向右走到第一个空白格，然后向后退一格，进入状态$c_c$。如果最后一个符号不是$c$，就没有可用转移，机器拒绝。否则，它擦去最后一个符号，在状态$b$中向左走到第一个空白格，再从右边一格重新开始。长度为$n$的输入，每轮至多花$n + 2$步，去掉两个符号。最坏情况是回文，恰好需要$(n + 1)(n + 2)/2$步。`Palindromes`测试对所有长度不超过$n \le 12$的字符串检查了这一点。
:::

::: figure fig:npc-turing {fig=d12-npc-turing width=1.0}
左：在1001上运行3步后回文机的磁带。第一个1已擦去，读写头在第四格，处于状态$r_1$。右：它的转移表。每项给出新状态、写入的符号和移动方向；“$-$”表示拒绝。强调色标出的项是下一步的转移。
:::

多带机器在多项式时间内判定不了更多问题。J. Hartmanis 和 R. E. Stearns 证明，具有$k$条磁带、运行时间为$t(n) \ge n$的机器，可以由单带机器在时间$O(t(n)^2)$内模拟[@hartmanis1965]，而@exr:npc-one-tape要求给出证明。回文说明模拟必须付出代价。两带机器复制输入，再从后往前比较，需$O(n)$步。F. C. Hennie 证明，任何判定回文的单带机器都需要$\Omega(n^2)$步[@hennie1965]。

字RAM也能被模拟，代价是多项式的。思路如下：一台有几条磁带的机器把RAM的内存存成数对（地址，内容）的列表，放在一条磁带上。RAM每一步在列表中查找操作数，对$O(\log n)$位的数进行计算，并写入结果。经过$T$步后，列表至多有$T$个数对，所以RAM每步至多花$q(T + n)$步机器时间，其中$q$是某个多项式，整个运行至多花$T q(T + n)$步。图灵机也是一个程序，所以两种模型在多项式时间内判定相同的问题。

## P类

::: definition def:npc-class-p (多项式时间与类 P)
若一台机器满足：对某个常数$k$，有$t_M(n) = O(n^k)$，则称它在**多项式时间**内运行。**P类**是某个图灵机能在多项式时间内判定的所有决策问题组成的集合。
:::

::: lean def:npc-class-p
:::

由上述模拟可知，对于具有多个磁带的机器以及字长为$O(\log n)$位的字RAM，P保持不变。由@prop:npc-encodings可知，它与多项式相关的编码之间的选择无关。A. Cobham于1965年提出，将可在多项式时间内计算的函数视为可行函数，并论证这一类函数不依赖于计算模型[@cobham1965]。同年，J. Edmonds将算法称为“好的”，若其运行时间有输入规模的多项式上界，并给出了求解一般图匹配问题的此类算法[@edmonds1965]。Cobham与Edmonds的论题将可在实践中解决的问题归结为P类问题。

这一论题是一种经验法则，而非定理。一个需要$n^{100}$步的算法属于P类，却毫无实用价值。一个需要$1.0001^n$步的算法是指数级的，但当$2 \le n \le 10^5$时，它比需要$n^5$步的算法更快。这条规则划出的界线在模型和编码发生变化时依然不动。

本卷中的许多问题以决策形式属于P类。由@alg:gra-bellman-ford可知，存在权值不超过$w$的最短路径，需$O(nm)$步。由@thm:flw-edmonds-karp可知，存在流值至少为$v$的流，需$O(nm^2)$步。由@alg:dyp-lcs可知，存在长度至少为$\ell$的公共子序列，需$O(|x| |y|)$步。输入中的数字以二进制表示，且每一步操作就是字RAM的一步，因此这些界限是输入规模的多项式。而@thm:dyp-knapsack中的背包表则不然，正如@sec:npc-problems所解释的那样。

::: check chk:npc-turing
1. 在 010 和 0110 上运行回文机，并数一数步数。
2. 修改机器，使其接受形如$0^k 1^k$且$k \ge 0$的字符串。需要多少步？
3. 问题“$G$中是否存在从$s$到$t$的路径？”属于P类吗？请举出一个算法。
:::
