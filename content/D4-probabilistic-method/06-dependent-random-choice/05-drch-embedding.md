---
title: 嵌入二部图
---

本节借助@thm:drch-lemma的集合$U$寻找稀疏二部图的一个副本。映射是贪心的：$H$的一部分任意映射到$U$，另一部分逐个顶点映射到公共邻域。

::: lemma lem:drch-embedding (嵌入到一个丰富的集合中) {lean="none: a greedy embedding of a bipartite graph; the proof is long"}
设$H$是二部图，两部分为$A$和$B$，其中$\lvert A \rvert = a$且$\lvert B \rvert = b$，并设$r \ge 1$。假设$B$的每个顶点至多有$r$个邻点。设$G$是图，有一个顶点集$U$，使得$\lvert U \rvert \ge \max(a, r)$，且$U$中任意$r$个顶点至少有$a + b$个公共邻点。那么$G$包含$H$。
:::

::: proof
我们构造从$V(H)$到$V(G)$的单射映射$f$，把$H$的每条边映为$G$的一条边。由于$\lvert U \rvert \ge a$，我们可以用任意单射将$A$映到$U$中。把$B$记为$b_1, \dots, b_b$，按这个顺序映射这些顶点。

在步骤$j$中，设$S = f(N(b_j))$，即$b_j$的邻居的像的集合。则有$S \subseteq U$和$\lvert S \rvert \le r$。由于$\lvert U \rvert \ge r$，集合$S$位于一个由$r$个顶点构成的集合$R$中，属于$U$。每个$R$的公共邻居也是$S$的公共邻居，因此$\lvert N(S) \rvert \ge \lvert N(R) \rvert \ge a + b$。到目前为止，已使用了$a + j - 1 < a + b$个顶点。因此，$N(S)$有一个未使用的顶点$w$，我们将其设为$f(b_j) = w$。

映射$f$是单射的，因为每一步都选取一个未使用的顶点。每条边$H$连接某个$b_j$到一个顶点$x \in A$。然后$f(x) \in S$和$f(b_j) \in N(S)$，所以$f(x) f(b_j)$是$G$的一条边。
:::

如果$b_j$没有邻点，则$S = \emptyset$且$N(S) = V(G)$。证明依然成立：某些$r$个$U$的顶点有$a + b$个公共邻点，因此$G$至少有$a + b$个顶点。条件$\lvert U \rvert \ge r$是必要的：由@pit:drch-small-u可知，少于$r$个顶点的集合无理由具有该性质，于是$S$未必有公共邻点。

@fig:drch-embedding展示了6环的引理。这里$a = b = 3$和$r = 2$，因此每一对$U$需要$6$个公共邻居。

::: figure fig:drch-embedding {fig=d4-drch-embedding width=1}
(a) 6-环$H$作为二部图，其中$A = \{a_1, a_2, a_3\}$，$B = \{b_1, b_2, b_3\}$。(b) 一个包含顶点集$U = \{u_1, u_2, u_3\}$的图，底行从左到右另有 8 个顶点$w_1, \dots, w_8$，其中$U$中每一对顶点恰有 6 个公共邻居。该映射将$a_i$映到$u_i$，将$b_1, b_2, b_3$映到$w_1, w_2, w_3$，即其邻居的像的第一批未使用公共邻居。
:::

## 作为算法的嵌入

这个证明是一个算法。它不需要搜索，因为每选择一个未使用的公共邻居都可行。

::: algorithm alg:drch-embed (贪心嵌入)
1. 将$A$的第$i$个顶点映到$U$的第$i$个顶点，并将这些顶点标记为已使用
2. 依次对$B$中的每个顶点$b_j$：令$S$为$b_j$的邻居的像组成的集合
3. 将$b_j$映到$N(S)$中第一个未使用的顶点，并把它标记为已使用；若不存在，则报告失败
4. 返回该映射
:::

函数`Embed`位于`examples/D4/dependent`中，按上述步骤执行。图$H$由$a$和列表`hb`给出，其中`hb[j]`包含$B$的第$j$个顶点在$A$中的邻居。

```go file=examples/D4/dependent/dependent.go region=embed
used := make([]bool, g.N)
f = make([]int, a+len(hb))
for i := 0; i < a; i++ {
    f[i] = u[i]
    used[u[i]] = true
}
s := []int{}
for j, nb := range hb {
    s = s[:0]
    for _, i := range nb {
        s = append(s, f[i])
    }
    found := false
    for _, w := range g.CommonNeighbors(s) {
        if !used[w] {
            f[a+j], used[w], found = w, true, true
            break
        }
    }
    if !found {
        return nil, false
    }
}
```

测试在`Choose`上运行，然后在`Embed`上运行，针对$G(60, 0.7)$（种子为3）进行$K_{3,3}$、$Q_3$以及$K_5$的1-细分，验证每个映射是单射，并将边映射到边。最后一项测试检查`Embed`对$K_{2,2}$以及一对具有共同邻居的$U$报告失败。

这一证明所需公共邻居数略少于$a + b$。第$j$步只用到$a + j - 1$个顶点，其中$S$中的顶点不是$S$的公共邻居。@exr:drch-embedding-tight表明$a + b - 1$个公共邻居就足够。

::: check chk:drch-embedding
1. @lem:drch-embedding的证明在哪里用到了$\lvert U \rvert \ge r$？
2. $G$的哪些顶点可以是$b_j$的像？为何$f$在$A$上的选择是自由的？
3. 在@fig:drch-embedding中，为什么把$b_3$映到$w_3$，而不是$w_2$？
:::
