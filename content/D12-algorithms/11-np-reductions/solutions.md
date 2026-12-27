---
title: 答案与解法
---

## 自我检测

::: answer chk:npc-problems
1. 各行是 010、101 和 010，所以这个编码是 010101010。
2. 列表需要约$2m \lceil \log_2 (n + 1) \rceil$位，矩阵需要$n^2$位。当$m$小于约$n^2 / (2 \log_2 n)$时，列表更短，即对于稀疏图而言。
3. 是的。表格需要$O(nt) = O(n^3)$步，而输入至少有$n$位。
:::

::: answer chk:npc-turing
1. 两者都是回文，所以机器接受。对 010 它需要$(3 + 1)(3 + 2)/2 = 10$步，对 0110 它需要 15 步。
2. 在状态$s$中，机器读到$\sqcup$时接受，读到 1 时拒绝，并擦除一个 0。它向右走到末尾，检查最后一个符号是否为 1，若是则擦除它，再走回去。1 后面的 0 永远不会被擦除，所以机器也会拒绝像 0101 这样的字符串。它总共需要$O(n^2)$步，与识别回文时相同。
3. 是的。从$s$出发的深度优先搜索（@alg:gra-dfs-times）在$O(n + m)$步内判定。
:::

::: answer chk:npc-np
1. 顺序 0、1、2、3、4、5：边 01、12、23、34、45 和 50 都在图中。
2. 一个包含$k$个顶点的列表，其中任意两个顶点都不相邻。列表有$O(k \log n)$位。验证算法是@alg:npc-verify-clique，只是把相邻性测试反过来。
3. 取$a_1, \dots, a_6 = 3, 34, 4, 12, 5, 2$，则集合为$\{3, 5\}$（因为$4 + 5 = 9$）和$\{1, 3, 6\}$（因为$3 + 4 + 2 = 9$）。
:::

::: answer chk:npc-reductions
1. $K_4$的补图没有边，所以归约得到（四个孤立顶点，2）。它没有大小为 2 的团，所以答案是“否”。这是正确的，因为$K_4$中任意两个顶点都相邻。
2. $10 - 4 = 6$，由@prop:npc-cover-independent。
3. 对于一个顶点，$G$存在哈密顿路径，但$G^+$有两个顶点且根本没有环。该映射会将一个“是”实例映射到一个“否”实例。
:::

::: answer chk:npc-complete
1. $C \in \mathrm{NP}$，由@prop:npc-p-closed得出。它并未说明$C$有多难。要证明$C$是难解的，必须将一个已知的难解问题归约到$C$。
2. 对顶点 3、4、5 的调用都回答“否”。对于$k = 2$，对顶点 0、1、2、3 的调用都回答“是”，对 4、5 的调用都回答“否”，算法返回边 45。
3. 用二分查找找出满足$D(G, k)$的最大$k$，需要$O(\log n)$次调用。然后对这个$k$运行@alg:npc-search-clique。它的第一次调用可以省略，所以只需再调用$n$次。
:::

::: answer chk:npc-conp
1. 所有数都是偶数，而 5 是奇数，所以没有子集的和等于 5。这只能证明这个实例的“否”答案。如果每个“否”实例都有一个由同一个验证器检验的证书，问题就属于 coNP，而奇偶性给不出这样的证书。
2. 若$L \in \mathrm{coNP}$，则$\overline L \in \mathrm{NP}$，因此$\overline L \le_p \text{CLIQUE}$，因为CLIQUE是NP完全问题。若$\overline L \le_p \text{CLIQUE}$，则$\overline L \in \mathrm{NP}$由@prop:npc-p-closed得证，所以$L \in \mathrm{coNP}$。
3. 它属于 coNP，因为它是 CLIQUE 的补集。在已知 CLIQUE 是 NP 完全问题之后，它属于 NP 当且仅当$\mathrm{NP} = \mathrm{coNP}$，属于 P 当且仅当$\mathrm{P} = \mathrm{NP}$。两者目前都不知道是否成立。
:::

## 练习题

::: solution exr:npc-encode-graph
矩阵的各行是 0101、1010、0101 和 1010，所以编码是 0101101001011010，共 16 位。对于列表，把$n = 4$写成 100，每个顶点用 2 位表示：00 01、01 10、10 11、11 00。若各位的宽度有固定规则，则共$3 + 16 = 19$位。长度为 3 的字符串不是任何图的矩阵编码，因为 3 不是平方数；0100 也不是，因为矩阵不对称。在列表中，顶点编号大于等于$n$的编码不代表任何东西。
:::

::: solution exr:npc-certificates-hand
对于 CLIQUE，取$k = 2$，任意一条边都是证书，例如$\{0, 1\}$。验证器检验两个顶点不同且相邻。补图$\overline G$包含边 02、03、04、13、15、24、25 和 35，而 0、3、1、5、2、4 是一条哈密顿回路。验证器检验每个顶点恰好出现一次，并且 03、31、15、52、24 和 40 都是边。对于 SUBSET-SUM，证书是$7 + 11 + 13 + 19 = 50$：验证器把四个数相加。对于 COMPOSITE，证书是除数 13，因为$221 = 13 \cdot 17$：验证器做除法。
:::

::: solution exr:npc-reduce-hand
补图的边为 13、14、15、24、25 和 35。顶点 1、3、5 构成一个大小为 $\overline G$的团，而在路径中它们两两不相邻，因此构成一个包含 3 个顶点的独立集。
:::

::: solution exr:npc-unary-subset-sum
设$N$为输入长度，则$n \le N$且$t \le N$。第8章的表格需要$O(nt) = O(N^2)$步，因此 UNARY-SUBSET-SUM 属于 P。这无助于处理二进制输入。把$t$从二进制转换为一进制会使输入长度呈指数增长，所以两种编码不是多项式相关的，@prop:npc-encodings不适用。
:::

::: solution exr:npc-divisor-search
证书是除数$d$，验证器检查$2 \le d \le y$，再用$d$除$x$，耗时关于比特数呈多项式。对于分解因式，在$[2, x]$上用二分查找找出满足$(x, y) \in \text{DIVISOR}$的最小$y$，需要$O(\log x)$次调用。这个$y$是$x$的大于 1 的最小因数，所以它是素数$p$。记下$p$，把$x$换成$x / p$，重复直到$x = 1$。素因数至多有$\log_2 x$个，所以调用总数为$O((\log x)^2)$。
:::

::: solution exr:npc-preorder
这个恒等式可在多项式时间内计算，且$x \in A \iff x \in A$。对于第二部分，固定$y_1 \in B$和$y_0 \notin B$。令$f(x) = y_1$如果$x \in A$，否则令$f(x) = y_0$。机器在多项式时间内判定$x \in A$，然后写一个固定字符串，所以$f$是一个归约。如果$B = \emptyset$，则$f(x) \in B$永远不成立，所以只有$A = \emptyset$归约到$B$。同样，只有$\{0, 1\}^*$归约到$\{0, 1\}^*$。
:::

::: solution exr:npc-union-intersection
设$(V_A, p_A)$和$(V_B, p_B)$是验证器。对于$A \cup B$，证书是一个比特$b$和一个字符串$y$。若$b = 0$，验证器运行$V_A(x, y)$；若$b = 1$，运行$V_B(x, y)$；时间界为$1 + p_A + p_B$。对于$A \cap B$，证书是一对$(y_1, y_2)$，其中先写$y_1$的长度。若$V_A(x, y_1) = 1$且$V_B(x, y_2) = 1$，验证器接受。两者都在多项式时间内运行，并且根据定义都是正确的。对于 P，依次运行两台机器，用“或”或“与”合并答案。
:::

::: solution exr:npc-search-ham
如果$D(G)$不成立，就停止。否则设$H = G$，并对每条边$e$依次处理：若$D(H - e)$为真，则设$H = H - e$。这样共调用$m + 1$次。不变量是：$H$有一个哈密顿回路。结束时，令$C$为其中一个哈密顿回路。令$e$为最终的$H$的一条边。轮到它时，$D(H_e - e)$为假，所以$H_e$的每个哈密顿回路都包含$e$。最终的$H$是$H_e$的子图，所以$C$是$H_e$的一个哈密顿回路，并且$e \in C$成立。因此，$H$的每条边都在$C$中，并且$H = C$成立。
:::

::: solution exr:npc-one-tape
单带机使用字母表$(\Gamma \times \{0, 1\})^k$：一个单元格里同时存放$k$条磁带各自的$k$个符号，每个符号带一个比特，用来标记该条磁带的读写头。首先，它用$O(n^2)$步按这种形式重写输入，即$O(t(n)^2)$步。为模拟一步，它从已用部分的左端扫到右端，把各标记下的$k$个符号记在状态里。于是它知道$k$带机的移动。然后它再扫回去，写入新符号，并把每个标记移动一格。$k$带机在每条带上最多访问$t(n)$个单元格，所以已用部分有$O(t(n))$个单元格，每次模拟要花$O(t(n))$步。总共是$O(t(n)^2)$。
:::

::: solution exr:npc-space
搜索一次只保存一个证书$y$，它最多占$p(n)$个单元格。还有一个计数器，按顺序依次遍历所有字符串$y$。运行一次$V(x, y)$需要$q(n)$步，最多访问$q(n)$个单元格。运行结束后，它的单元格会被清空并再次使用。所以空间是$O(p(n) + q(n))$。时间不能复用：这$2^{p(n)}$次运行各自都需要自己的步骤。
:::

::: solution exr:npc-p-np-conp
设 $\mathrm{P} = \mathrm{NP}$。若 $L \in \mathrm{NP}$，则 $L \in \mathrm{P}$，因此 $\overline L \in \mathrm{P} \subseteq \mathrm{NP}$ 和 $L \in \mathrm{coNP}$。若 $L \in \mathrm{coNP}$，则 $\overline L \in \mathrm{NP} = \mathrm{P}$，因此 $L \in \mathrm{P} \subseteq \mathrm{NP}$。对于第二部分，设 $B$ 为 NP-完全且属于 coNP。对于 $A \in \mathrm{NP}$，从 $A$ 到 $B$ 的归约也是从 $\overline A$ 到 $\overline B$ 的归约，且 $\overline B \in \mathrm{NP}$。由 @prop:npc-p-closed $\overline A \in \mathrm{NP}$，故 $A \in \mathrm{coNP}$。因此 $\mathrm{NP} \subseteq \mathrm{coNP}$。然后 $L \in \mathrm{coNP}$ 得到 $\overline L \in \mathrm{NP} \subseteq \mathrm{coNP}$，所以 $L \in \mathrm{NP}$。
:::

::: solution exr:npc-halting
设$A \in \mathrm{NP}$，验证器为$V$，界限为$p$。对$x$，令$M_x$是这台机器：它依次写出长度不超过$p(|x|)$的每个字符串$y$，运行$V(x, y)$，若结果为1就停止。若没有任何$y$有效，它就进入一个一直向右移动的状态。设$f(x) = (M_x, \varepsilon)$。$M_x$的表格是一张固定的表格，其中内置了字符串$x$，所以$f$可在关于$|x|$的多项式时间内算出。现在，$x \in A$当且仅当存在某个$y$有效，当且仅当$M_x$停止。HALT 不属于 NP，因为它根本不可判定[@turing1937]。
:::

::: solution exr:npc-edmonds-paper
Edmonds 把一个算法称为“好算法”，如果它的难度只随图的规模按代数方式增长；作为对比，显然的有限搜索的难度按指数增长。他随后给出了求最大匹配的一个好算法。“按代数方式增长”是指增长由多项式控制，所以好算法就是把问题放进 P 的算法。Tutte-Berge 公式指出，最大匹配有$\min_U \frac12 (n + |U| - o(G - U))$条边，其中$o(G - U)$是$G - U$中顶点数为奇数的连通分量个数。$k$的“是”证书是一个有$k$条边的匹配。“否”证书是一个集合$U$，满足$\frac12 (n + |U| - o(G - U)) < k$，搜索各连通分量就能在多项式时间内检验它。所以这个问题属于$\mathrm{NP} \cap \mathrm{coNP}$。
:::

::: solution exr:npc-hartmanis-paper
Hartmanis 和 Stearns 统计一台打印无限比特序列的多带机的步数。一个序列属于类$S_T$，如果第$n$个比特在$T(n)$步内被打印出来。他们的层次定理大意是：如果$U$能在它自己的界限内计算，且$T(n)^2 / U(n)$的下极限为0，那么$S_U$包含一个不在$S_T$中的序列。证明对所有在$T$范围内运行的机器作对角化构造。同样的论证也适用于决策问题。取$T(n) = 2^n$和$U(n) = 2^{3n}$。P 中的每个问题在$n$足够大时都能在$2^n$步内判定，而有些能在$2^{3n}$步内判定的问题不能在$2^n$步内判定。这个问题属于 EXP，不属于 P。
:::

::: solution exr:npc-ladner-paper
设$B$是 NP-完全问题，且$\mathrm{P} \ne \mathrm{NP}$。Ladner 集是$A = \{x \in B : f(|x|) \text{ is even}\}$，其中$f$是一个增长缓慢的函数，机器可在关于$n$的多项式时间内算出它。当$f(n) = 2i$时，$A$与$B$在长度为$n$的输入上一致。一旦某次搜索找到了一个输入，使第$i$个多项式时间机器和$A$对它的答案不一致，这一阶段就结束。这样的输入存在，否则$A$与$B$只在有限个输入上不同，从而$B$属于 P。当$f(n) = 2i + 1$时，$A$在这些长度上是空的。一旦发现第$i$个归约在某个输入上失败，这一阶段就结束。这样的输入存在。否则这一阶段永不结束，$A$在所有更大的长度上都是空的，因而属于 P，而这个归约就把$B$放进了 P。每台机器、每个归约都失败，所以$A \notin \mathrm{P}$且$A$不是 NP-完全的。要证明属于$A$，需要$B$的一个证书，以及$f(|x|)$的值；后者可在多项式时间内算出，所以$A \in \mathrm{NP}$。
:::

::: solution exr:npc-fortnow-paper
Fortnow 描述了一个$\mathrm{P} = \mathrm{NP}$且算法很快的世界：最优的调度和设计将很容易找到，从数据中学习也会容易得多。公钥密码学将不可能存在。他讨论了攻克$\mathrm{P} \ne \mathrm{NP}$的四种方法。对角化遇到了 Baker、Gill 和 Solovay 的障碍，因为这种证明对任何 oracle 都成立。布尔电路的下界在受限电路上得到了很好的结果，随后遇到了 Razborov 和 Rudich 的自然证明障碍。证明复杂性目前只能给出受限系统中证明长度的下界。Mulmuley 和 Sohoni 的几何方法使用代数几何和表示论，但离目标还很远。
:::

::: solution exr:npc-adder-compute
机器把进位保存在状态里。在状态$c_0$或$c_1$时，它读取这一列，写下和的比特，再向右移动。遇到第一个空白时，如果有进位，就写下最后的1，然后停止。Go 函数`Adder`会构建它。

```go file=examples/D12/np/turing.go region=turing-adder
d := map[Key]Action{}
sum := map[byte]int{'a': 0, 'b': 1, 'c': 1, 'd': 2}
carry := []string{"c0", "c1"} // the state holds the carry
for c := 0; c <= 1; c++ {
    for sym, s := range sum {
        t := s + c
        d[Key{carry[c], sym}] = Action{carry[t/2], byte('0' + t%2), 1}
    }
}
d[Key{"c0", '_'}] = Action{"done", '_', 1}
d[Key{"c1", '_'}] = Action{"done", '1', 1}
return TM{Start: "c0", Accept: "done", Reject: "no", Delta: d}
```

测试对$n$位的所有数对运行它，其中$n \le 7$，每一对都只需$n + 1$步。按通常形式输入$x + y$的单带机，两个数相隔很远。一个直接的机器取来$y$的一位，把它带到$x$的对应位置，相加，再回来，所以每一位要花$O(n)$步，整个加法要花$O(n^2)$步。按列的编码在输入到达机器之前就做好了这件事。
:::
