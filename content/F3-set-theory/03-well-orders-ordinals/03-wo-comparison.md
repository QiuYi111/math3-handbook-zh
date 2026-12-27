---
title: 比较良序
---

两个有限集合可以通过大小进行比较：将元素一一对应，看哪个集合先用完。对于两个良序集，同样的想法适用，无需计数。将一个集合的最小元素与另一个集合的最小元素配对，然后将下一个元素与下一个元素配对，依此类推。在没有直接前驱的点上，例如$\infty$在$\mathbb{N} \cup \{\infty\}$中，将其与另一个序中尚未使用的最小元素配对。本节的定理说明，这一过程是良定义的，并且以三种方式之一结束。

## 比较定理

::: theorem thm:wo-comparison (良序的比较)
设$A$和$B$为良序集。则以下情形恰好成立之一：

1. $A \cong B$;
2. 对某个$b \in B$，有$A \cong B_b$；
3. 对某个$a \in A$，有$A_a \cong B$。

在每种情形中，同构都唯一；在情形2和3中，点$b$或$a$也唯一。
:::

证明并不逐步构造匹配。它一次把整个匹配写成一组点对。若$A$中位于$a$下方的部分与$B$中位于$b$下方的部分形状相同，就把点$a$配给点$b$。然后验证这组点对是初始段之间的同构，并且其中一个初始段就是整个序。

::: proof
设
$$ f = \{(a, b) \in A \times B : A_a \cong B_b\} . $$ {#eq:wo-matching}
*第一步：$f$是单射函数。* 若$(a, b)$和$(a, b')$在$f$中，则$B_b \cong A_a \cong B_{b'}$，因此由@prop:wo-segments-distinct得$b = b'$。同样，若$(a, b)$和$(a', b)$在$f$中，则得$a = a'$。设$D \subseteq A$是$f$的定义域，$R \subseteq B$是它的值域。

*第二步：$f$是递增的。* 设$(a, b) \in f$和$a' < a$。设$g : A_a \to B_b$是同构。它把$A_a$的段$A_{a'}$映到$B_b$中位于$g(a')$下方的段，所以$A_{a'} \cong B_{g(a')}$；因此$a' \in D$和$f(a') = g(a') < b = f(a)$。这证明了两件事：$D$是$A$的初始段，且$f$是递增的。交换$A$和$B$的角色，同样可得$R$是$B$的初始段。所以$f$是$D$到$R$的同构。

*第三步：$D = A$或$R = B$。* 假设不然。那么由@prop:wo-segments-are-wa，对某些$a$和$b$有$D = A_a$和$R = B_b$。现在$f$是$A_a$到$B_b$的同构，所以$(a, b) \in f$，而$a \in D = A_a$。矛盾。

*第四步：三种情形。* 若$D = A$和$R = B$，则$A \cong B$。若$D = A$和$R \ne B$，则对某个$b$有$R = B_b$，且$A \cong B_b$。若$D \ne A$，则$R = B$，且$A_a \cong B$。

*第五步：只有一种情形成立。* 若$A \cong B$和$A \cong B_b$，则$B \cong B_b$，与@prop:wo-no-segment-iso矛盾。若$A_a \cong B$和$A \cong B_b$，设$g : A \to B_b$是同构。它把$A_a$映到$B_{g(a)}$，这是$B_b$的段，所以$B \cong A_a \cong B_{g(a)}$，又与@prop:wo-no-segment-iso矛盾。情形$A \cong B$和$A_a \cong B$就是第一种情形交换角色后的结果。同构的唯一性是@prop:wo-iso-unique，$a$或$b$的唯一性是@prop:wo-segments-distinct。
:::

::: lean thm:wo-comparison
:::

集合$f$是通过分离公理（@def:zfc-separation）从$A \times B$中构造出的@eq:wo-matching的子集。该证明不作任何选择：每一对要么属于$f$，要么不属于，这一性质不依赖于任何选择。第四章将通过超限递归构建此类映射，而上述证明是该方法的一个早期例子。

@fig:wo-comparison展示了情况2。匹配将每个自然数映射到自身，将$\mathbb{N}$在$A$中的第一个点映射到$B$中该点之后的第一个点，第二个点映射到第二个点。随后$A$耗尽，$B$开始运行。

::: figure fig:wo-comparison {fig=f3-wo-comparison width=0.85}
两个从下方匹配的良好序。序$A$是序$\mathbb{N}$加上两个点，序$B$是序$\mathbb{N}$加上五个点。匹配将$A$中的每个点连接到其下方的$B$中的点。$B$中在最后连接点之后的点以颜色标出：$A$与$B$中位于$B$第三个额外点之下的段同构。
:::

## 一个在良序上的偏序关系

当$A$与$B$同构，或与初始段$B_b$同构时，写出$A \preceq B$。比较定理说明，对于任意两个良序，有$A \preceq B$或$B \preceq A$。它还说明，$A \preceq B$和$B \preceq A$共同蕴含$A \cong B$：否则三个情形中会有两个同时成立。因此，良序在同构意义下构成一个线性序。接下来各节将这个序的类化为集合，即序数。

::: pitfall
序$\preceq$要求同构到初始段上，而不是同构到任意子集上。序$\mathbb{N}$同构于$\{0, 1\} \times \mathbb{N}$的子集$\{0\} \times \mathbb{N}$，它是初始段。它也同构于子集$\{1\} \times \mathbb{N}$，但后者不是初始段。对良序而言，两种概念最终一致：若$A$同构于$B$的某个子集，则$A \preceq B$（@exr:wo-order-preserving-type）。
:::

## 比较有限良序

对于有限良序，@eq:wo-matching的匹配是@alg:wo-check的列表，按并行方式读取。$A$的$k$项下方有$k$个元素，因此它的段与$B$的$k$项的段同构。

::: algorithm alg:wo-compare (比较两个有限良序。)
1. 按@alg:wo-check将$A$和$B$排序，结果为$a_0 < a_1 < \dots < a_{m-1}$和$b_0 < b_1 < \dots < b_{n-1}$。
2. 对于$i = 0, 1, \dots, \min(m, n) - 1$
3. | 集合 $f(a_i) = b_i$
4. 如果 $m = n$: 返回 $f$ 和 "$A \cong B$"
5. 如果 $m < n$: 返回 $f$ 和 "$A \cong B_{b_m}$"
6. 返回 $f$ 和 "$A_{a_n} \cong B$"，其中 $f$ 是 $A_{a_n}$ 到 $B$ 的同构。
:::

包 `examples/F3/wellorder` 中的函数 `Compare` 也是一样的。它返回匹配结果作为映射，并返回匹配类型为 $0$、$-1$ 或 $+1$：

```go file=examples/F3/wellorder/wellorder.go region=compare
f := map[int]int{}
i := 0
for i < len(la) && i < len(lb) {
    f[la[i]] = lb[i] // the least element not yet matched goes to the least element not yet used
    i++
}
switch {
case i == len(la) && i == len(lb):
    return f, 0, true
case i == len(la):
    return f, -1, true // a runs out first: f maps a onto the segment of b below lb[i]
default:
    return f, +1, true // b runs out first
}
```

该测试对有限良序的随机配对进行检验，并检查结果与大小一致：当$0$时为$m = n$，当$-1$时为$m < n$，当$+1$时为$m > n$。对于有限序，比较定理仅说明这一点。其内容在于无限情形，因为在该情形下大小无法决定问题，正如@ex:wo-isomorphisms所示。

::: check chk:wo-comparison
1. 哪一个@thm:wo-comparison的情况适用于$A = \mathbb{N} \cup \{\infty\}$和$B = \{0, 1\} \times \mathbb{N}$？给出点$b$或$a$。
2. 在证明中，为何$f$的定义域$D$是$A$的一个初始段？
3. 运行 @alg:wo-compare于 $A$：$2 < 0 < 1$ 和 $B$：$1 < 3 < 0 < 2$。
:::
