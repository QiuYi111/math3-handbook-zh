---
title: 凯利公式
---

顶点集为$\{1, 2, \dots, n\}$的树有多少棵？两棵树的边集不同就视为不同，即使它们同构。当$n = 4$时有 16 棵，如@fig:cayley-counts所示：4 棵星形树和 12 棵路径树。对任意$n$，答案都是$n^{n-2}$，普鲁弗给出了一个简短的证明：用长度为$n - 2$的词为每棵树编码。

::: figure fig:cayley-counts {fig=d1-cayley-counts width=0.95}
顶点集为$\{1, 2, 3, 4\}$的 16 棵树。前四棵是星形树，每棵对应一个中心。另外十二棵是路径树：顶点的排列有$4!$种，而每条路径对应其中两种。
:::

## 编码

::: definition def:pruefer-code (普鲁弗码)
设$T$是一棵树，其顶点集是由$n \ge 2$个数组成的集合。$T$的**普鲁弗码**是按下述方法得到的序列$(c_1, \dots, c_{n-2})$。对$i = 1, \dots, n - 2$：设$\ell$为剩余树中最小的叶，把它的邻居记为$c_i$，并删去$\ell$。
:::

::: lean def:pruefer-code
:::

由@prop:tree-two-leaves和@prop:tree-remove-leaf，每一步都存在一个叶，删去后剩下的仍是一棵树。经过$n - 2$步后，剩下两个顶点和一条边。当$n = 2$时，码为空。@fig:pruefer展示了一棵含 8 个顶点的树的过程，其码为$(6, 4, 6, 8, 4, 8)$。

::: figure fig:pruefer {fig=d1-pruefer width=0.95}
一棵含 8 个顶点的树的普鲁弗码。每幅图中，最小的叶是空心的，它的边被着色。这一步删去这个叶，并写下它的邻居。每幅图下方是到目前为止得到的码。最后剩下的是边$78$。
:::

::: proposition prop:tree-code-degree (代码中的度数) {lean="none: needs an invariant of the Prüfer encoder `treePrueferCode` through each removal of a leaf; the proof is long"}
$T$的每个顶点$v$在$T$的普吕费尔编码中恰好出现$\deg v - 1$次。特别地，$T$的叶恰好是不在编码中出现的顶点。
:::

::: proof
顶点$v$每被写一次，都是在$v$仍保留时删去$v$的一个邻点。最后，$v$要么自己作为只剩一个邻点的叶被删去，要么是最后剩下的两个顶点之一，同样只剩一个邻点。所以$v$失去了它$\deg v - 1$个邻居，而每失去一个都写下了$v$一次。
:::

## 解码

这个命题告诉我们如何反向还原。最先删去的叶是码中未出现的最小顶点，它的邻居是$c_1$。删去之后，剩下的码就是较小那棵树的码，同样的规则再次适用。

::: algorithm alg:pruefer (从代码到树)
1. 设$V$为$n$个数组成的集合，$(c_1, \dots, c_{n-2})$为码
2. 对于$i = 1, \dots, n - 2$：
3. $\quad$设$\ell$为$V$中未出现在$(c_i, \dots, c_{n-2})$中的最小元素。
4. $\quad$ 添加边 $\ell c_i$，并从 $V$ 中移除 $\ell$
5. 在$V$中剩下的两个元素之间添加一条边。
:::

::: lean alg:pruefer
:::

在@fig:pruefer中，未出现在$(6, 4, 6, 8, 4, 8)$中的顶点是1、2、3、5和7，因此第一条边是$16$。然后顶点1被移除，未出现在$(4, 6, 8, 4, 8)$中的最小顶点是2，对应边为$24$。函数`Decode`对`examples/D1/pruefer`中的数字从0开始编号。它使得每个顶点的值等于其在代码其余部分中出现次数加一。值为1的顶点则是剩余树中的叶节点：

```go file=examples/D1/pruefer/pruefer.go region=decode
deg := make([]int, n) // deg[v] = 1 + the number of times v occurs in the rest of the code
for v := range deg {
    deg[v] = 1
}
for _, v := range c {
    deg[v]++
}
var edges [][2]int
for _, v := range c {
    leaf := 0
    for deg[leaf] != 1 { // the smallest vertex that does not occur any more and is not used up
        leaf++
    }
    edges = append(edges, [2]int{leaf, v})
    deg[leaf]-- // the leaf is used up
    deg[v]--
}
u := -1
for w := range deg { // two vertices are left, and they form the last edge
    if deg[w] == 1 {
        if u < 0 {
            u = w
        } else {
            edges = append(edges, [2]int{u, w})
        }
    }
}
```

## 计数

::: theorem thm:cayley-formula (凯莱公式) {lean="none: Mathlib has no Cayley formula; the proof that the Prüfer code is a bijection onto the words of length n - 2 is long"}
对于$n \ge 2$，恰好有$n^{n-2}$棵顶点集为$\{1, 2, \dots, n\}$的树。
:::

::: proof
编码是一个映射：它将顶点集为$n$（共$V$个）上的树，映到$V$上长度为$n - 2$的字。这样的字共有$n^{n-2}$个，所以只需证明这个映射是双射。我们对$n$作归纳，证明每个字恰好是一棵树的编码。当$n = 2$时，树只有一棵，字只有一个，即空字。

设$n \ge 3$，并设$c = (c_1, \dots, c_{n-2})$为一个字。假设$T$是一棵树，其编码为$c$。由@prop:tree-code-degree可知，$T$的叶节点恰是$V$中未在$c$里出现的元素，因此第一步移除其中最小的元素$\ell$，而$\ell c_1$是$T$的一条边。顶点集为$V \setminus \{\ell\}$的树$T - \ell$的编码是$(c_2, \dots, c_{n-2})$。由归纳假设，具有这个编码的树只有一棵，所以$T$就是那棵树再加上边$\ell c_1$。因此，编码为$c$的树至多有一棵。

反过来，设$\ell$是$V$中未在$c$里出现的最小元素；它一定存在，因为$c$有$n - 2$项，而$V$有$n$个元素。由归纳假设，顶点集为$V \setminus \{\ell\}$的树$T'$的编码是$(c_2, \dots, c_{n-2})$。把$\ell$作为叶节点添在$c_1$上。由@prop:tree-remove-leaf可知，所得图$T$是一棵树。除$\ell$外，它的叶节点就是$T'$中不属于$c_1$的叶节点，所以由@prop:tree-code-degree知，这些元素在$c$中都不出现，并且它们都大于$\ell$。因此，$T$的编码第一步移除$\ell$并写入$c_1$，后面的步骤就是$T'$的编码步骤，于是$T$的编码是$c$。
:::

所以$\tau(K_n) = n^{n-2}$：$K_n$的生成树恰好就是它的顶点集上的树。当$n = 2, \dots, 6$时，对应的值为$1, 3, 16, 125, 1296$。6个顶点上的1296棵树分为@fig:trees-six中的6个同构类，各类大小不同：路径型有$6!/2 = 360$种标记方式，星形型只有6种。

::: example ex:tree-code-run (手工求编码)
代码$(3, 3, 1)$包含$n = 5$。不在代码中的数字是2、4、5，因此第一条边是$23$。在$(3, 1)$中，$\{1, 3, 4, 5\}$的最小缺失数字是4，所以下一条边是$43$。在$(1)$中，$\{1, 3, 5\}$的最小缺失数字是3，得到$31$。剩下的元素是1和5，得到$15$。这棵树的边为$23$、$34$、$13$、$15$，3的度数为3，正如@prop:tree-code-degree所述。
:::

::: pitfall pit:tree-code-labels (编码需要顶点标签)
凯莱公式统计的是带标签的树。顶点数为$n$的树若按同构来分，类数要少得多，而且目前没有已知的闭式公式：当$n = 6$时，这样的类只有6个，而带标签的树有$6^4 = 1296$棵。不要把$n^{n-2}$除以$n!$：各个同构类的大小并不相同。
:::

::: check chk:tree-pruefer
1. 求路径$(1, 2, 3, 4, 5)$的普吕弗码，以及顶点集为$\{1, \dots, 5\}$、中心为5的星形树的普吕弗码。
2. $\{1, \dots, 6\}$上哪棵树的编码是$(5, 5, 5, 5)$？哪棵树的编码是$(2, 3, 4, 5)$？
3. $\{1, \dots, n\}$上有多少棵树以顶点1为叶？
:::
