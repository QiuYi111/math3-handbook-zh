---
title: 子群格
---

一个群的子群按照包含关系进行排序，这种图示能立即展现群的许多结构特征。@fig:cos-opening以这种方式画出了$D_4$的子群，且@fig:cos-lattice-z12画出了$\mathbb{Z}/12$的子群。本节命名了这种图示，用程序计算它，并计算两个子群的乘积$HK$中的元素个数。

## 子群的哈斯图

::: definition def:cos-subgroup-lattice (子群的格)
群$G$的**子群格**是$G$的所有子群组成的集合，按包含关系偏序。它的图就是这个序的哈斯图（@def:hasse-diagram）：每个子群一个结点；当$H < K$且二者之间没有其他子群时，从$H$向上画一条线到$K$。
:::

两个子群$H$和$K$在这个序中具有最大的下界，即交集$H \cap K$（@prop:cos-intersection），以及最小的上界，即由两者生成的子群$\langle H \cup K \rangle$。若任意两个元素都有这样的上下界，则称该偏序为格，这解释了名称。我们把相同阶数的子群画在同一个层次上，因此该图也展示了拉格朗日定理：每一层都是$|G|$的约数。

::: example ex:cos-lattices (四种格)
1. 在$\mathbb{Z}/12$中，由@thm:cos-cyclic-subgroups（@fig:cos-lattice-z12）可知，其子群格就是 12 的因数格。$\langle 4 \rangle$与$\langle 6 \rangle$的交是$\langle 0 \rangle$，并是$\langle 2 \rangle$：两个因数的交是它们的最大公约数，并是它们的最小公倍数。
2. $S_3$有六个子群：$\{e\}$；三个 2 阶子群$\langle (1\ 2) \rangle$、$\langle (1\ 3) \rangle$、$\langle (2\ 3) \rangle$；3 阶的旋转子群$\langle (1\ 2\ 3) \rangle$；以及$S_3$。任意两个不同的 2 阶子群都生成$S_3$。
3. $D_4$有十个子群，如@fig:cos-opening所示：五个阶为2的子群，三个阶为4的子群，平凡群和$D_4$。
4. $Q_8$有六个子群（@fig:cos-q8-lattice）。它的唯一阶为2的元素是$-1$，所以$\{1, -1\}$是其唯一的阶为2的子群。每个$\langle i \rangle$、$\langle j \rangle$、$\langle k \rangle$的阶都是4，并包含$-1$。
:::

::: figure fig:cos-q8-lattice {fig=a3-cos-q8-lattice width=0.6}
四元数群$Q_8$的六个子群。除$\{1\}$外，每个子群都包含$-1$。
:::

$D_4$和$Q_8$的子群格不同，尽管两个群的阶都是 8，且都不是阿贝尔群。同构把子群映到子群，并保持包含关系，所以同构的群有形状相同的子群格。按第 1 章的意义，子群格是又一个不变量。

## 计算所有子群

对于小群，程序可以列出所有子群。每个子群$K$都由有限多个元素$g_1, \dots, g_m$生成，并沿着链
$$ \{e\} \le \langle g_1 \rangle \le \langle g_1, g_2 \rangle \le \dots \le \langle g_1, \dots, g_m \rangle = K , $$
（每条链每步增加一个元素。）因此，我们从$\{e\}$出发；对每个已找到的子群$H$，对每个不在$H$中的$g$，用@alg:cos-closure构造$\langle H \cup \{g\} \rangle$。

::: algorithm alg:cos-all-subgroups (有限群的所有子群)
1. 把$\{e\}$放进列表$L$
2. 对列表$L$中的每个子群$H$，依次
3. | 对$G$中每个不属于$H$的元素$g$
4. | | 由@alg:cos-closure计算$K = \langle H \cup \{g\} \rangle$
5. | | 若$K$不在$L$中，就把它加到$L$的末尾
6. 返回 $L$
:::

```go file=examples/A3/subgroups/subgroups.go region=all
seen := map[string]bool{"0": true}
subs := [][]int{{0}}
for next := 0; next < len(subs); next++ {
    h := subs[next]
    for g := 0; g < n; g++ {
        if slices.Contains(h, g) {
            continue
        }
        k := Generated(t, append(slices.Clone(h), g))
        if !seen[Key(k)] {
            seen[Key(k)] = true
            subs = append(subs, k)
        }
    }
}
```

程序包用子群元素的有序列表来命名子群，因此两次闭包若得到同一集合，只计一次。它的测试会核对以下计数：

| 群 | 阶 | 子群的个数 | 各子群的阶 |
| --- | --- | --- | --- |
| $\mathbb{Z}/12$ | 12 | 6 | 1, 2, 3, 4, 6, 12 |
| $S_3$ | 6 | 6 | 1, 2, 2, 2, 3, 6 |
| $D_4$ | 8 | 10 | 1，五个阶为 2 的，三个阶为 4 的，8 |
| $Q_8$ | 8 | 6 | 1, 2, 4, 4, 4, 8 |
| $A_4$ | 12 | 10 | 1，三个阶为 2 的，四个阶为 3 的，4，12 |

对较大的群，这个方法较慢，因为它要对每一对“子群与元素”形成闭包。对阶不超过几百的群，它很快。@exr:cos-subgroups-s4在$S_4$上运行它。

## 两个子群的乘积

对于$G$的子群$H$和$K$，设$HK = \{hk : h \in H, k \in K\}$。

::: proposition prop:cos-product-formula (乘积公式)
设$H$和$K$是群的有限子群。则
$$ |HK| = \frac{|H| \, |K|}{|H \cap K|} . $$ {#eq:cos-product-formula}
:::

::: proof
集合$HK$是左陪集$hK$的并，其中$h$取遍$H$中的元素。每个左陪集有$|K|$个元素，且任意两个要么相等，要么不相交。对$h$和$h'$都在$H$中，由@prop:cos-cosets-partition，$hK = h'K$当且仅当$h^{-1}h' \in K$。因为$h^{-1}h'$总属于$H$，这等价于$h^{-1}h' \in H \cap K$，即$h$和$h'$属于$H \cap K$在$H$中的同一个左陪集。所以不同左陪集$hK$的个数是$[H : H \cap K] = |H|/|H \cap K|$，且$|HK| = |K| \cdot |H|/|H \cap K|$。
:::

集合$HK$未必是子群。在$S_3$中，设$H = \langle (1\ 2) \rangle$和$K = \langle (1\ 3) \rangle$。则$H \cap K = \{e\}$，公式给出$|HK| = 2 \cdot 2/1 = 4$。确实$HK = \{e, (1\ 2), (1\ 3), (1\ 3\ 2)\}$。因为 4 不整除 6，$HK$不是子群。该公式还给出一个快速的界限：阶为 8 的群中，两个 4 阶子群至少有$4 \cdot 4/8 = 2$个公共元素，$D_4$的三个 4 阶子群正是如此。

::: check chk:cos-lattice
1. 画出$\mathbb{Z}/8$和$V_4$的子群格。
2. 在$D_4$中，$\langle s \rangle$和$\langle r^2 s \rangle$的并是什么？$\langle s \rangle$和$\langle rs \rangle$的并呢？
3. 在$\mathbb{Z}/12$中，用乘积公式求$H = \langle 4 \rangle$与$K = \langle 6 \rangle$情形下的$|H + K|$，并列出$H + K$。
:::
