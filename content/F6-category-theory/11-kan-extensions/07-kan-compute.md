---
title: 用计算机计算Kan扩张
---

在有限范畴上，逐点公式是一个算法。包`kan`把有限范畴存为第1章包`fincat`中的表格，把到有限集合的函子表示为第5章的`finlim.Diagram`。它用包`finlim`的余极限和极限计算Lan和Ran。

## 逗号范畴

设$K \colon \mathcal{C} \to \mathcal{D}$是两个有限范畴之间的函子，设$d$是$\mathcal{D}$中的一个对象。逗号范畴$(K \downarrow d)$的对象是数对$(c, a)$，其中$c$是$\mathcal{C}$中的一个对象，且$a \colon K(c) \to d$。态射$(c_i, a_i) \to (c_j, a_j)$是$\mathcal{C}$中的态射$h \colon c_i \to c_j$，它在$\mathcal{D}$的复合表中通过了检验。

::: algorithm alg:kan-comma (有限函子的逗号范畴)
1. 对于$\mathcal{C}$中的每一个对象$c$和每一个$a \colon K(c) \to d$
2. | 添加对象$(c, a)$
3. 对于每一对对象$(c_i, a_i)$、$(c_j, a_j)$和每一个$h \colon c_i \to c_j$
4. | 如果$a_j \circ K(h) = a_i$，就添加从$(c_i, a_i)$到$(c_j, a_j)$的态射$h$
5. 仿照$\mathcal{C}$的做法复合态射，然后返回该范畴
:::

::: lean alg:kan-comma
:::

对于$(d \downarrow K)$，对象使用$a \colon d \to K(c)$，第4行的检验条件是$K(h) \circ a_i = a_j$。

对象需要 $O(|\mathcal{C}_0| \, |\mathcal{D}_1|)$ 步，对于逗号范畴的 $n$ 个对象，态射数量为 $O(n^2 \, |\mathcal{C}_1|)$。

## 左凯恩扩张与右凯恩扩张

函数`Lan`在每个对象$d$处应用@eq:kan-pointwise。它用作用于@sec:lim-general的函数`Colimit`来计算$F \circ P_d$的余极限；该函数像@alg:lim-coeq那样合并各数对所在的类。态射$g \colon d \to e$按照@thm:kan-pointwise的证明中的方式作用于这些类。

::: algorithm alg:kan-lan (左凯恩扩张的点态公式)
1. 对于$\mathcal{D}$中的每一个对象$d$
2. | 用@alg:kan-comma构造$(K \downarrow d)$
3. | 令$L(d)$为$F \circ P_d$的余极限，其中对象是数对$[(c, a), x]$，满足$x \in F(c)$，并按@prop:lim-set的关系等同
4. 对于$\mathcal{D}$中的每个态射$g \colon d \to e$
5. | 定义$L(g)[(c, a), x] = [(c, g \circ a), x]$
6. 设$\eta_c(x) = [(c, 1_{K(c)}), x]$，并返回$(L, \eta)$
:::

::: lean alg:kan-lan
:::

```go file=examples/F6/kan/kan.go region=lan
for d := 0; d < D.Objects; d++ {
    commas[d] = Over(K, d)
    class[d], offset[d], L.Size[d] = restrict(commas[d], F).Colimit()
}
for g := 0; g < D.Morphisms(); g++ { // g: d → e sends [(c, a), x] to [(c, g ∘ a), x]
    d, e := D.Src[g], D.Tgt[g]
    L.Map[g] = make([]int, L.Size[d])
    for i := range commas[d].C {
        c, a := commas[d].C[i], commas[d].A[i]
        j := commas[e].Index(c, D.Comp[g][a])
        for x := 0; x < F.Size[c]; x++ {
            L.Map[g][class[d][offset[d][i]+x]] = class[e][offset[e][j]+x]
        }
    }
}
```

第5行是良定义的：从$(c, a)$到$(c', a')$的$(K \downarrow d)$中的态射$h$，也是从$(c, g \circ a)$到$(c', g \circ a')$的$(K \downarrow e)$中的态射。函数`Ran`是它的对偶。它按照@alg:lim-finset列出相容族。

::: algorithm alg:kan-ran (用逐点公式给出右凯恩扩张)
1. 对于$\mathcal{D}$中的每一个对象$d$
2. | 构造$(d \downarrow K)$，并令$R(d)$为$F \circ P_d$的极限中的族$(x_{(c, a)})$组成的集合
3. 对于$\mathcal{D}$中的每个态射$g \colon d \to e$和每个族$t \in R(d)$
4. | 令$R(g)(t)$为这样的族：在$(e \downarrow K)$的每个对象$(c, a)$处，它的条目是$t_{(c, a \circ g)}$
5. 令$\varepsilon_c(t) = t_{(c, 1_{K(c)})}$，并返回$(R, \varepsilon)$
:::

::: lean alg:kan-ran
:::

函数`Nats`通过搜索所有映射族，列出两个到有限集的函子之间的自然变换。利用它，`IsLan`针对给定的函子$S$，按@eq:kan-left的做法验证$\beta \mapsto \beta K \circ \eta$是双射。函数`IsRan`检验对偶映射$\beta \mapsto \varepsilon \circ \beta K$。搜索规模按$|S(d)|^{|L(d)|}$增长，因此测试只使用至多含$3$个元素的集合。

## 诱导 G-集

设$H$是置换群$G$的一个子群。函数`Induced`构造@eq:kan-induced的$G \times_H X$。它把数对$(g, x)$编号为$g |X| + x$，并用并查集结构合并各个类，如@alg:lim-coeq所示。

::: algorithm alg:kan-induced (诱导的 G-集) {lean="none: the output is the induced G-set of the theorem on induced G-sets, which has no Lean form yet"}
1. 为$G \times X$中的每个数对$(g, x)$建立一个类
2. 对每一个$g \in G$，$h \in H$和$x \in X$
3. | 合并$(g h, x)$和$(g, h \cdot x)$所在的类
4. 令$g'$把$(g, x)$所在的类映到$(g' g, x)$所在的类，然后返回各个类
:::

函数`Coinduced`从每个右陪集$H g$中选取一个元素$g$，并按映射$\varphi$在这些元素上的值列出映射，因此它找出$|X|^{[G : H]}$个映射。

## 测验

`kan_test.go`中的测试检查了本章内容在小规模情况下的结果。

1. 对于具有$0 < 2$和$1 < 2$的偏序集及其嵌入到链$0 < 1 < 2$中，范畴$(K \downarrow d)$有$1$、$2$和$3$个对象以及$1$、$2$和$5$个态射，如@fig:kan-comma所示。
2. 沿恒等函子，两个扩展都给出$F$，并有$\eta$和$\varepsilon$的双射。
3. 对于$S_3$中的$H = \{e, (1\,2)\}$，诱导的$G$-集在交换作用和平凡作用下的元素个数都是$6$个，余诱导的集合有$2^3 = 8$个元素。沿$\mathsf{B}H \to \mathsf{B}G$做 Lan 和 Ran 得到相同的大小。
4. 沿到$\mathsf{1}$的函子，Lan 和 Ran 分别给出@prop:kan-limits的余极限和极限。
5. 沿离散范畴$\{0, 1\}$到$\mathsf{2}$的包含函子，Lan 和 Ran 都与手算得到的@eq:kan-pointwise一致。
6. 对于小偏序集上的随机函子，`IsLan`和`IsRan`对所有小的$S$都成立。

再有一个测试检验余等化子。设$\mathcal{C}$为带有平行对$u, v \colon 0 \to 1$的范畴，设$\mathcal{D}$添加一个锥点$2$，并添加唯一一个态射$1 \to 2$，使得从$0$出发的两个复合相等。于是$(K \downarrow 2)$等于$\mathcal{C}$，该测试把$2$处的 Lan 与在$50$个随机映射对上计算的@alg:lim-coeq进行比较。

::: check chk:kan-compute
1. 设$K$为链$0 < 1 < 2$的恒等函子。$(K \downarrow 2)$有多少个对象和态射？
2. 设$F(0) = \{0, 1\}$和$F(1) = \{0, 1, 2\}$，其中$F(u) = (0, 1)$和$F(v) = (1, 2)$为值的列表。兰兰在锥点处有多少个元素？
3. 为什么 @alg:kan-ran 的第4行使用了 $a \circ g$ 而不是 $g \circ a$？
:::
