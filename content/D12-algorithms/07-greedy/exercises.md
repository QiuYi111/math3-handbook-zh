---
title: 练习
---

::: exercise exr:grd-intervals-hand {level=1}
在区间 $[1, 4)$、$[3, 5)$、$[0, 6)$、$[5, 7)$、$[3, 9)$、$[5, 9)$、$[6, 10)$、$[8, 11)$、$[8, 12)$、$[2, 14)$、$[12, 16)$上运行 @alg:grd-interval-scheduling。然后求深度，并运行 @alg:grd-interval-partitioning。
:::

::: exercise exr:grd-huffman-hand {level=1}
为字母 $a, b, c, d, e, f$ 构建霍夫曼码，频率为 $45, 13, 12, 16, 9, 5$。给出该码的代价，并与固定长度的码进行比较。
:::

::: exercise exr:grd-kraft-sum {level=1}
计算码$\{00, 01, 100, 101, 110\}$的 Kraft 和。该码是前缀码吗？添加一个码字使和变为 1，并画出对应的树。
:::

::: exercise exr:grd-earliest-start {level=2}
给出三个区间，使得“先选起始最早的区间，并重复”这一规则接受的区间比@alg:grd-interval-scheduling少。该规则的结果会比最优差 2 倍以上吗？
:::

::: exercise exr:grd-shortest {level=2}
给出一些区间，使得“选最短的区间，并重复”这一规则不是最优的。证明该规则接受的区间数总是至少为最优集合的一半。
:::

::: exercise exr:grd-smith-exchange {level=2}
1. 证明史密斯规则（@prop:grd-smith）在所有作业权重都为 1 时就是先运行最短作业，并且这种顺序也使平均完成时间最小。
2. 给出 EDF 不能使$\sum_j C_j$最小的作业，以及先运行最短作业不能使$L_{\max}$最小的作业。
3. 给出一些作业，使得 EDF 不能使延迟作业的数量最小。
:::

::: exercise exr:grd-coins-us {level=2}
证明贪心规则对硬币面额$1, 5, 10, 25$能用最少的硬币支付任意金额。提示：最优的支付方式至多使用四枚 1 面额的硬币、一枚 5 面额的硬币和两枚 10 面额的硬币。使用两枚 10 面额的硬币时不用 5 面额的硬币。
:::

::: exercise exr:grd-reverse-delete {level=2}
兰兰算法从最重的边开始，逐条删除那些在剩余图中构成环的边。利用@prop:grd-cycle-property可证明，当权重互不相同时，该算法得到最小生成树。
:::

::: exercise exr:grd-ternary-huffman {level=3}
三进制码使用数字$0, 1, 2$。证明：若$n$为偶数，则可以先添加一个频率为 0 的字母，此时最优三进制前缀码的树是满的，每个内部节点都有三个子节点。把@alg:grd-huffman推广为每次合并三棵树，并沿@thm:grd-huffman的思路证明其最优性。当$n = 4$时若没有这个额外字母，会出现什么问题？
:::

::: exercise exr:grd-any-weights {level=3}
设权重$w(e)$是任意实数。证明：在拟阵中，拒绝所有负权元素的贪心算法返回权值最大的独立集。证明：不作这个改动时，贪心算法返回权值最大的基，并用它求出权值最小的基。
:::

::: exercise exr:grd-uniform-transversal {level=3}
1. 证明$U_{k,n}$是拟阵，并给出它的秩函数。
2. 设$A_1, \dots, A_k$是$E$的子集。若集合$I \subseteq E$的元素能与互不相同的集合$A_j$配对，且每个元素都在与它配对的集合中，则称该集合为部分横截集。证明部分横截集构成拟阵。提示：取两个匹配的对称差。
:::

::: exercise exr:grd-unit-jobs {level=3}
每个任务$1, \dots, n$耗时1，任务$j$有截止时间$d_j$和罚金$w_j \ge 0$，在超过$d_j$后完成时支付罚金。若一组任务都能按时完成，则称该组任务是独立的。证明：一组任务$A$是独立的，当且仅当对每个$t$都有$|\{j \in A : d_j \le t\}| \le t$，这些集合构成一个 matroid，且按罚金从大到小的贪心选择能最小化总罚金。
:::

::: exercise exr:grd-boruvka-tight {level=3}
对于$n = 2^k$，给出一个边权互不相同的图，使@alg:grd-boruvka恰好需要$k$个阶段。然后证明：在平面图上一个阶段之后，可以合并平行边，只保留$O(n)$条边，因此整个算法在平面图上只需$O(n)$步。
:::

::: exercise exr:grd-huffman-paper {level=4 source=huffman1952}
霍夫曼 [@huffman1952] 按概率顺序列出消息，并用一系列规则说明最优码的条件。请阅读这些规则，把每条规则与@lem:grd-siblings或@thm:grd-huffman中的一个步骤对应起来。然后学习他关于$D$位编码的处理方法，并用@exr:grd-ternary-huffman的例子加以检验。
:::

::: exercise exr:grd-edmonds-paper {level=4 source=edmonds1971}
埃德蒙兹 [@edmonds1971] 用不等式$x \ge 0$和$\sum_{e \in A} x_e \le r(A)$（对所有$A$成立）描述了拟阵独立集的凸包。阅读他如何用贪心算法证明这一点，并在平面上画出$U_{1,2}$的多边形来验证。
:::

::: exercise exr:grd-rado-paper {level=4 source=rado1957}
拉多 [@rado1957] 证明，对于他的独立性公理成立的任何系统，按权重递减选择都是可行的。阅读他的公理，找出与@thm:grd-rado-edmonds前半部分对应的陈述。然后证明：@def:grd-matroid中的性质 3 可由特例$|J| = |I| + 1$推出。
:::

::: exercise exr:grd-gale-paper {level=4 source=gale1968}
盖尔 [@gale1968] 指出，拟阵的贪心基在强的意义下是最优的：它的第$r$好的元素至少与任何独立集的第$r$好的元素一样好。把这一点与@thm:grd-rado-edmonds证明的前半部分进行比较。再用它证明：对任何保持元素顺序的权重，贪心基都是最优的。
:::

::: exercise exr:grd-mst-history {level=4 source=graham1985}
格拉姆和赫尔 [@graham1985] 把最小生成树追溯到博鲁夫卡 [@boruvka1926] 和亚尔尼克。阅读他们的叙述。用@alg:grd-boruvka的记号写出博鲁夫卡的方法，并列出他们论文中能在$O(m \log \log n)$步内运行的算法。
:::

::: exercise exr:grd-english-compute {level=2 compute=true}
取一篇长英文文本，例如来自公共档案馆的小说。统计26个字母及空格，忽略大小写和其他符号。使用`Huffman`构建霍夫曼码，并将其每字母的平均长度（比特）与固定编码的5比特以及熵$H$进行比较。
:::
