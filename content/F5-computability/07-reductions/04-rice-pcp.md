---
title: 波斯特对应问题
---

到目前为止的问题都与程序有关。1946 年，波斯特提出了一个不可判定问题，它不涉及任何机器，是一个多米诺骨牌谜题。它后来成为证明字符词和文法问题的不可判定性的常用起点。

::: definition def:rice-pcp (波斯特对应问题)
设$\Sigma$为一个有限字母表。

1. 一个实例是有限的多米诺骨牌列表$\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$，每块骨牌是一对$\Sigma$上的词：上词$t_i$和下词$b_i$。
2. 一个匹配是$\{ 1, \dots, k \}$中非空的数字序列$i_1, \dots, i_n$（允许重复），满足$t_{i_1} t_{i_2} \cdots t_{i_n} = b_{i_1} b_{i_2} \cdots b_{i_n}$。
3. **波斯特对应问题**问：给定一个实例，它有没有匹配？*修正后的问题*问：它有没有满足$i_1 = 1$的匹配？
:::

::: lean def:rice-pcp
:::

@fig:rice-pcp给出一个含四块多米诺骨牌的实例和它的匹配$1, 2, 3, 1, 4$。去掉第四块骨牌就没有匹配。设一个匹配使用骨牌$i$$n_i$次。数上下两边的字母$b$，得到$n_2 = n_1$；数$c$得$n_3 = n_2$；数$a$得$n_1 + n_3 = n_1 + n_2 + n_3$。于是$n_2 = 0$，接着$n_1 = n_3 = 0$，匹配为空；但匹配不能为空。

::: figure fig:rice-pcp {fig=f5-rice-pcp width=1.0}
上图：一个含四块多米诺骨牌的实例。下图：它的匹配$1, 2, 3, 1, 4$，上下两行的词都拼成$abcaaabc$。虚线连接上下两个词中同一位置的字母。
:::

搜索匹配时只需记住一个状态：较长的词中，较短的词尚未到达的那部分。当一块多米诺骨牌的词与这部分对上时，就可以把它加上。

::: algorithm alg:rice-pcp-search (搜索匹配)
1. 输入：多米诺骨牌$\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$，骨牌数的界限$N$，以及状态长度的界限$L$
2. 一个状态由一个词$r$和领先的一侧（上或下）组成，领先长度为$r$；从空状态开始
3. 对$n = 1, \dots, N$：对上一轮的每个状态和每块骨牌$i$，添加$t_i$和$b_i$，比较这两个词；在两者都有字母的位置上若不同，就舍弃结果
4. 若结果为空状态，返回得到它的匹配；否则，若结果长度不超过$L$且是新状态，就保留它
5. 返回“在界限内未找到匹配”
:::

Go 函数`Search`实现@alg:rice-pcp-search。不加界限时，它在有匹配时恰好返回一个匹配，否则可能永远运行下去。因此，有匹配的实例集合在第八章的意义下是可枚举的；下面的定理表明，从实例算出的任何界限都不能代替搜索。有一种特殊情况，问题很容易解决。

::: proposition prop:rice-pcp-unary (一个字母的情形)
设每块骨牌上的词都只含$\{ a \}$中的字母，形式为$\frac{a^{p_i}}{a^{q_i}}$。该实例有匹配，当且仅当对某个$i$有$p_i = q_i$，或对某个$i$和$j$有$p_i > q_i$和$p_j < q_j$。所以单字母情形下的问题是可判定的。
:::

::: proof
若一块骨牌满足$p_i = q_i$，它自己就是一个匹配。若$p_i > q_i$且$p_j < q_j$，取骨牌$i$$q_j - p_j$次、骨牌$j$$p_i - q_i$次，任意顺序排列。这样上词比下词长$(q_j - p_j)(p_i - q_i) + (p_i - q_i)(p_j - q_j) = 0$个字母，而单字母字母表上长度相同的两个词相等。若这两种情形都不成立，则对所有$i$都有$p_i > q_i$，或对所有$i$都有$p_i < q_i$；于是任何序列的上词都比下词长，或都比下词短。
:::

::: lean prop:rice-pcp-unary
:::

## 由机器构造的实例

设$M$为一台图灵机，它有一个没有任何规则行的状态$h$，设$w$为输入。$M$的状态、它的纸带符号以及字母$\#$必须是互不相同的字母。一个格局$u\,q\,v$是一个词，$M$在$w$上的运行就是它的格局构成的词$\# C_0 \# C_1 \# C_2 \# \cdots$。实例$D_{M, w}$的骨牌使匹配的上下两个词都拼出这个运行，且上词比下词落后一个格局。它的骨牌如下：

1. 第一个多米诺骨牌 $\frac{\#}{\# q_0 w \#}$，如果 $w$ 为空则使用 $w = \sqcup$；
2. $\frac{a}{a}$ 对每个带符号执行 $a$，以及 $\frac{\#}{\#}$ 和 $\frac{\#}{\sqcup \#}$，它们复制一个配置，可能在其右端添加一个空白符号；
3. 对每条规则$q, a \mapsto b, \mathrm{R}, p$，骨牌$\frac{q a}{b p}$；
4. 对每条规则 $q, a \mapsto b, \mathrm{L}, p$，以及每个纸带符号 $c$，对应骨牌$\frac{c q a}{p c b}$；再加骨牌$\frac{\# q a}{\# p \sqcup b}$；
5. 对每个纸带符号$a$有$\frac{a h}{h}$和$\frac{h a}{h}$，最后一块骨牌是$\frac{h \# \#}{\#}$。

第 3、4 行的骨牌在读写头处执行一步，第 2 行的骨牌复制其余部分。当底部到达$h$时，第 5 行的骨牌让顶部赶上：它们一次吃掉一个字母，最后一块骨牌把匹配收尾。Go 函数`FromTM`构造这个实例；下面给出它对第 3 至第 5 行的处理。

```go file=examples/F5/reduce/pcp.go region=fromtm
for _, k := range keys {
    q, a, act := letter(k.State), k.Sym, m.Delta[k]
    p, b := letter(act.Next), act.Write
    if act.Move == tm.R {
        inst = append(inst, Domino{s(q, a), s(b, p)})
        continue
    }
    for _, c := range g {
        inst = append(inst, Domino{s(c, q, a), s(p, c, b)})
    }
    inst = append(inst, Domino{s('#', q, a), s('#', p, tm.Blank, b)})
}
for _, a := range g {
    inst = append(inst, Domino{s(a, h), s(h)}, Domino{s(h, a), s(h)})
}
inst = append(inst, Domino{s(h, '#', '#'), "#"})
```

::: lemma lem:rice-pcp-run (匹配拼出运行) {lean="none: the proof needs the coding of machine runs by dominoes, and it is long"}
$D_{M, w}$有以第一块骨牌开头的匹配，当且仅当$M$在$w$上的运行进入$h$。
:::

::: proof
设运行在$t$步后进入$h$，经过的格局为$C_0, \dots, C_t$。从第一块骨牌开始。对每个$k < t$，添加顶部复制$C_k$及其后$\#$的骨牌。这些是抬头以外每个字母对应的骨牌$\frac{a}{a}$，加上读写头处所用规则行的骨牌。最后是$\frac{\#}{\#}$，或当读写头越过词尾时用$\frac{\#}{\sqcup \#}$。当前一轮复制$\frac{\#}{\#}$的地方改用骨牌$\frac{\# q a}{\# p \sqcup b}$时，它同时也取走$C_k$之前的$\#$。这样下词拼出$C_{k + 1} \#$。此时下词比上词领先$C_t \#$。再用第 5 行的骨牌代替一次复制，来复制一次$C_t \#$。这取走$h$旁边的一个字母，下词领先的长度变成缩短后的$C_t \#$。重复直到下词领先$h \#$，再加骨牌$\frac{h \# \#}{\#}$。

反过来，取一个从第一块多米诺骨牌开始的匹配，设$x$是第一块骨牌上下两面共同拼出的词。第1到第4行的每一块骨牌，底面都不短于顶面，而第一块骨牌的底面更长。因此，这个匹配用到了第5行的一块骨牌，它的顶面是$h$，且$x$包含$h$。在$x$处按字母$\#$切分成若干块；顶面比底面落后一块。设有一块不含$h$、且有一个状态$q$。没有骨牌会复制$q$。所以，顶面拼出这一块的骨牌都是副本，其中一块是第3行或第4行的骨牌，在$q$处固定，由$q$旁的字母决定；另一块在最后，是$\frac{\#}{\#}$，即$\frac{\#}{\sqcup \#}$或第一块骨牌。它们的底面拼出这一块之后的配置，可能要在右端补一个空格；然后，如果用了第一块骨牌，这一块就是$q_0 w$。由归纳法，在$x$中，直到第一个含$h$的块为止，每一块都是$M$在$w$上的一个配置。所以，这段运行进入$h$。
:::

@fig:rice-pcp-from-tm画出了忙碌海狸$\mathrm{BB}_2$的实例，包括行$A, \sqcup \mapsto 1, \mathrm{R}, B$、$A, 1 \mapsto 1, \mathrm{L}, B$、$B, \sqcup \mapsto 1, \mathrm{L}, A$和$B, 1 \mapsto 1, \mathrm{R}, H$。它共有$18$块多米诺骨牌。`Search`找到了它最短的匹配，由$35$块多米诺骨牌和一个$50$个字母的词组成。

::: figure fig:rice-pcp-from-tm {fig=f5-rice-pcp-from-tm width=1.0}
两状态忙碌海狸的实例$D_{M, w}$，状态为$A$和$B$，停机状态为$H$，在空白带上运行。上方是它的$18$块多米诺骨牌。下方是它的匹配词，按字母$\#$分块：依次是这段运行的配置$A \sqcup$、$1 B \sqcup$、$A 1 1$等，然后是纸带$11H11$一个字母一个字母地被擦去。
:::

## 不可判定性

为了从修改后的问题回到原问题，在字母之间加一个字母$\star$。对于词$x = x_1 \cdots x_n$，记${\star}x = \star x_1 \star x_2 \cdots \star x_n$和$x{\star} = x_1 \star x_2 \star \cdots x_n \star$。

::: algorithm alg:rice-tm-to-pcp (从修改后的问题到原问题)
1. 输入：修改后问题的一个实例$\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$，其词都非空，字母表中不含$\star$和$\$$
2. 输出多米诺骨牌$\frac{{\star}t_1}{\star b_1{\star}}$，再输出$\frac{{\star}t_i}{b_i{\star}}$（对$i = 1, \dots, k$），最后输出$\frac{\star \$}{\$}$
:::

由于没有空词，第一个新多米诺是唯一一个两个词以相同字母开头的多米诺，因此每个匹配都从它开始。最后一个是唯一一个两个词以相同字母结尾的多米诺。旧实例中从多米诺$1$开始的匹配会给出新实例的一个匹配，后者以第一个新多米诺开始、以最后一个结束。反之，将新实例的一个匹配在其前$\$$之后切开，并删去字母$\star$和$\$$。剩下的就是从多米诺$1$开始的旧实例的一个匹配。Go 函数`ToPCP`构造该新实例。$D_{M, w}$的各词均为非空。对于$\mathrm{BB}_2$，新实例有$20$个多米诺，而`Search`在$14\,133$个状态后找到由$36$个多米诺和$102$个字母组成的匹配。

::: theorem thm:rice-pcp (波斯) {lean="none: the proof needs the coding of machine runs by dominoes, which this library has not stated yet"}
$K \le_m \mathrm{PCP}$，其中$\mathrm{PCP}$是由有匹配的实例的编码组成的集合。因此，波斯对应问题不可判定，修改后的问题也不可判定。
:::

::: proof
函数$\psi(e) \simeq \Phi(e, e)$是部分可计算的，定义域为$K$。由@thm:turm-simulates-regm，某台图灵机$M_K$计算它；因此$M_K$在输入$1^e$上停机，当且仅当$e \in K$。把$M_K$改成只在没有规则的状态$h$停机；这比证明@thm:halt-busy-beaver中的改动更简单：每条缺失的规则$q, a$都变为$q, a \mapsto a, \mathrm{R}, h$。映射$e \mapsto D_{M_K, 1^e}$是可计算的，因为它写下一张固定的骨牌表和词$1^e$。由@lem:rice-pcp-run，它把$K$归约到修改后的问题。再与@alg:rice-tm-to-pcp复合，就把$K$归约到$\mathrm{PCP}$。
:::

::: check chk:rice-pcp
1. 找出$\frac{ab}{a}, \frac{b}{bb}$的一个匹配，或者证明它没有匹配。对$\frac{a}{ab}, \frac{bb}{b}$也同样做。
2. 忙碌海狸的实例中，匹配在步骤$A 1 1 \to B \sqcup 1 1$用了哪些骨牌？
3. 为什么骨牌$\frac{\#}{\sqcup \#}$不改变匹配拼出的这段运行？
:::
