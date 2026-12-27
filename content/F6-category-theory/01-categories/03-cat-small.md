---
title: 你可以写出的小小范畴
---

@sec:cat-definition的范畴对每一种映射都有相应的态射，所以它们的对象是带有结构的集合。本节把视角反过来。一个群、一个偏序集或一个域本身就构成一个范畴；在这些范畴中，对象不一定有元素，态射也不一定是映射。它们小到可以完整写出，是全书用来检验的例子。

## 幺半群和群

幺半群就是没有逆元的群。我们在这里确定它的定义。

::: definition def:cat-monoid (幺半群)
**幺半群**是一个集合$M$，带有一个结合乘法$M \times M \to M$和一个元素$1 \in M$，满足对一切$m \in M$都有$1 m = m = m 1$。幺半群同态$\varphi \colon M \to N$满足$\varphi(mn) = \varphi(m) \varphi(n)$和$\varphi(1) = 1$。
:::

::: lean def:cat-monoid
:::

幺半群的例子有$(\mathbb{N}, +, 0)$和$(\mathbb{Z}, \cdot, 1)$。其他例子有：字母表上的词，按拼接运算，以$1$为空词；一个集合的映射$X \to X$，按复合运算；以及域上的$n \times n$矩阵，按乘法运算。每个群都是幺半群。

一个单对象范畴就是一个幺半群。比较这两个定义。一个单对象范畴$*$只有一个同态集合$\mathcal{C}(*, *)$，其中任意两个态射都可以复合，复合运算满足结合律，且$1_*$是单位元。这就是一个幺半群。反过来，任何一个幺半群都可以这样构造出一个范畴。

::: example ex:cat-monoid-category (幺半群的范畴)
设$M$为一个幺半群。范畴$\mathsf{B}M$有一个对象$*$，同态集合为$\mathsf{B}M(*, *) = M$，复合运算为$g \circ f = gf$，恒等元素为$1_* = 1$。范畴的公理就是幺半群的公理。例如：

1. $\mathsf{B}(\mathbb{N}, +)$对每个$n \in \mathbb{N}$有一个态射$n$，并且$m \circ n = m + n$。
2. $\mathsf{B}(\mathbb{Z}/3)$有三个态射，它在@fig:cat-monoid中画出。
3. 对于一个集合$X$，映射$X \to X$构成幺半群$\mathsf{Set}(X, X)$。它的范畴$\mathsf{B}\,\mathsf{Set}(X, X)$保留了$\mathsf{Set}$的对象$X$以及从它到自身的态射，其余的都丢掉了。
:::

::: figure fig:cat-monoid {fig=f6-cat-monoid width=0.8}
群 $\mathbb{Z}/3$作为只有一个对象的范畴。左图：对象 $*$以及每个元素对应的一个循环；循环 $0$是单位元。右图：乘法表，其中第 $g$行第 $f$列的项是 $g \circ f = g + f$。该程序在表上验证结合律和单位元法则，并验证每个循环都有逆元。
:::

在$\mathsf{B}M$中，对象不携带信息，箭头就是元素。幺半群同态$M \to N$是它们范畴之间的映射，保持复合和恒等。第二章把这样的映射称为函子。

包`fincat`从元素为$0, \dots, n - 1$的幺半群乘法表构建$\mathsf{B}M$。工作都在@alg:cat-check中进行：这张表是范畴，当且仅当它是幺半群。

::: algorithm alg:cat-monoid (有限幺半群的范畴)
1. 构造一个对象，并对$M$中的每个元素$a$构造一个从该对象到自身的态射$a$
2. 设单位元为$e$的$M$
3. 设$g \circ f$为$g f$的积，由表可得。
4. 用@alg:cat-check检验公理，它会检查这张表是不是幺半群
:::

::: lean alg:cat-monoid
:::

```go file=examples/F6/fincat/fincat.go region=monoid
n := len(table)
c := &Cat{Objects: 1, Id: []int{e}, Src: make([]int, n), Tgt: make([]int, n), Comp: make([][]int, n)}
for g := 0; g < n; g++ {
    c.Comp[g] = append([]int{}, table[g]...)
}
```

借此检验，该包也统计了幺半群。函数`Monoids`依次尝试以$0$为单位元的$\{0, \dots, n - 1\}$上的所有表，保留满足结合律的表，并对其他元素重新命名得到的每一类只保留一张表。它找到了阶数为$1$、$2$、$3$的$1$、$2$、$7$个幺半群。阶数为$2$的两个幺半群是群$\mathbb{Z}/2$和乘法下的幺半群$\{1, 0\}$。

## 前序

第二种小范畴在任意两个对象之间至多有一个箭头。

::: definition def:cat-preorder (前序关系)
集合$P$上的**前序**是自反且传递的关系$\le$。偏序是还满足反对称性的前序（F1）。
:::

::: lean def:cat-preorder
:::

在 $\mathbb{Z}$ 上的“整除”关系是一个前序关系而非偏序关系，因为 $2$ 整除 $-2$ 且 $-2$ 整除 $2$。在 $\mathbb{C}$ 上的 $|x| \le |y|$ 关系是另一个例子。

::: example ex:cat-preorder-category (前序的范畴)
设$(P, \le)$是一个前序。它的范畴以$P$的元素为对象，当且仅当$x \le y$时有一个态射$x \to y$。$x \le y$与$y \le z$的复合是$x \le z$，由传递性知它存在。$x$的恒等态射是$x \le x$，由自反性知它存在。公理成立，因为任意两个对象之间至多有一个态射，所以两端相同的两个态射相等。
:::

例子中的最后一句话值得起个名字。一个范畴，如果任意两个对象之间至多有一个态射，就称为*薄*范畴。

::: proposition prop:cat-thin (薄范畴就是前序)
设$\mathcal{C}$是一个薄范畴，其对象构成集合$P$。当$\mathcal{C}(X, Y)$非空时，记作$X \le Y$。那么$\le$是$P$上的前序，而$\mathcal{C}$正是这个前序的范畴。
:::

::: proof
恒等态射$1_X$给出$X \le X$。若$X \le Y$且$Y \le Z$，则态射$X \to Y$与态射$Y \to Z$的复合是态射$X \to Z$，所以$X \le Z$。由于$\mathcal{C}$是薄的，对每个满足$X \le Y$的二元组它恰有一个态射$X \to Y$，其他二元组没有。这正是该前序的范畴。
:::

::: lean prop:cat-thin
:::

在薄范畴中，每个图都交换，因为两端相同的两条路径，其复合的两端也相同。所以偏序集中的图只说明哪些箭头存在。这就是为什么在@fig:cat-opening的图（d）中只关心箭头是否存在。

::: example ex:cat-divisors (12的因数)
$12$的因数$1, 2, 3, 4, 6, 12$，按整除关系排序，构成一个有$6$个对象的范畴。对每个满足$d$整除$e$的二元组，有一个态射$d \to e$。按目标计数：$e$的入态射个数等于它的因数个数，合计为$1 + 2 + 2 + 3 + 4 + 6 = 18$个态射。其中$6$个是恒等态射，$7$个是哈斯图的边，$5$个是两条或更多条边的复合（@fig:cat-divisors）。
:::

::: figure fig:cat-divisors {fig=f6-cat-divisors width=0.5}
$12$的因数按整除关系构成的范畴。实线箭头是哈斯图的$7$条边，淡虚线箭头是跳过一层的$5$个复合。图中没有画$6$个恒等态射。程序根据整除关系找出箭头，并检验计数$6$、$18$、$7$和$5$。
:::

前几册里另外两个前序，也用同样的方式成为范畴。

1. 拓扑空间$X$的开集按包含关系构成范畴$\mathcal{O}(X)$。当且仅当$U \subseteq V$时有一个态射$U \to V$。
2. $S_3$的子群按包含关系排列，构成一个范畴，其中有$6$个对象：平凡群、三个阶为$2$的子群、群$A_3$和$S_3$。它共有$6 + 6 + 2 + 1 = 15$个态射，按源对象计数。

该包根据关系构建有限前序的范畴，并报告自反性或传递性不成立。

::: algorithm alg:cat-poset (有限前序关系的范畴)
1. 对每一对满足$x \le y$的$(x, y)$，从$x$到$y$构造一个态射
2. 对每个$x$，令其恒等态射为$x \le x$对应的态射；若$\le$不是自反的，则报告
3. 对每一对态射 $x \le y$ 和 $y \le z$
4. | 令复合为$x \le z$对应的态射；若$\le$不是传递的，则报告
:::

::: lean alg:cat-poset
:::

```go file=examples/F6/fincat/fincat.go region=poset
c := &Cat{Objects: n, Id: make([]int, n)}
index := map[[2]int]int{}
for x := 0; x < n; x++ {
    for y := 0; y < n; y++ {
        if leq(x, y) {
            index[[2]int{x, y}] = len(c.Src)
            c.Src = append(c.Src, x)
            c.Tgt = append(c.Tgt, y)
            c.Names = append(c.Names, fmt.Sprintf("%d≤%d", x, y))
        }
    }
}
for x := 0; x < n; x++ {
    i, ok := index[[2]int{x, x}]
    if !ok {
        return nil, fmt.Errorf("fincat: the relation is not reflexive at %d", x)
    }
    c.Id[x] = i
}
m := len(c.Src)
c.Comp = make([][]int, m)
for g := 0; g < m; g++ {
    c.Comp[g] = make([]int, m)
    for f := 0; f < m; f++ {
        c.Comp[g][f] = None
        if c.Tgt[f] == c.Src[g] {
            h, ok := index[[2]int{c.Src[f], c.Tgt[g]}]
            if !ok {
                return nil, fmt.Errorf("fincat: the relation is not transitive at %d, %d, %d", c.Src[f], c.Tgt[f], c.Tgt[g])
            }
            c.Comp[g][f] = h
        }
    }
}
```

该测试`TestDivisorsOf12`在$12$的因数上运行，发现$6$个对象和$18$个态射。

## 矩阵

第三个例子是去掉向量空间的线性代数。

::: definition def:cat-matrices (矩阵的范畴)
设$K$为一个域。**矩阵范畴**$\mathrm{Mat}_K$以自然数$0, 1, 2, \dots$为对象。态射$A \colon m \to n$是$K$上的一个$n \times m$矩阵。$A \colon m \to n$与$B \colon n \to p$的复合是乘积$BA$，$n$的恒等态射是单位矩阵$I_n$。
:::

::: lean def:cat-matrices
:::

这些公理是矩阵乘法的结合律和$I_n A = A = A I_m$（A1）。尺寸的顺序是这样选的：矩阵$A \colon m \to n$作用在列$K^m \to K^n$上，复合$B \circ A$就是按这个顺序得到的乘积$BA$。对每个尺寸，恰有一个矩阵，它有$0$行或$0$列，这就是空矩阵。因此，对象$0$恰好向每个对象有一个态射，也恰好从每个对象得到一个态射。在$\mathrm{Mat}_K$中，对象是数字而非空间，态射是数字表格而非映射。第3章表明，$\mathrm{Mat}_K$与$K$上的有限维空间范畴在所有范畴能看到的性质上都相同。

## 离散与有限范畴

与幺半群相反的另一端，是态射尽可能少的范畴。

::: definition def:cat-discrete (离散范畴)
**离散范畴**是唯一态射都是恒等态射的范畴。每个集合$S$给出一个离散范畴：对象是$S$，从$x$到$x$的同态集是$\{1_x\}$，从$x$到$y \neq x$的同态集是$\varnothing$。
:::

::: lean def:cat-discrete
:::

离散范畴是相等关系所成预序的范畴。最小的几个例子都有名称，@fig:cat-finite画出了它们。

::: example ex:cat-finite (四个有限范畴)
1. $\mathsf{1}$：一个对象及其恒等态射。它是只有一个对象的离散范畴，也是单元素幺半群的$\mathsf{B}$。
2. $\mathsf{2}$：对象为$0$和$1$，除恒等态射外还有一个态射$0 \to 1$。它是序$0 < 1$的范畴，共有$3$个态射。
3. $\mathsf{3}$：序$0 < 1 < 2$的范畴。它有$3$个恒等态射，态射$a \colon 0 \to 1$和$b \colon 1 \to 2$，以及它们的复合$b \circ a \colon 0 \to 2$，因此共有$6$个态射。
4. 平行对：对象$0$和$1$，两个恒等态射，以及两个态射$u, v \colon 0 \to 1$。它有$4$个态射，且不是薄范畴。
:::

::: figure fig:cat-finite {fig=f6-cat-finite width=0.95}
范畴$\mathsf{1}$、$\mathsf{2}$、$\mathsf{3}$以及平行对。恒等态射未画出。在$\mathsf{3}$中，弯曲箭头表示复合$b \circ a$。程序会补全复合箭头，添加恒等态射，并数出$1$、$3$、$6$和$4$个态射。
:::

这些范畴看起来太小，似乎无关紧要，但它们会变成形状。范畴$\mathcal{C}$中的一个态射，等同于$\mathsf{2}$在$\mathcal{C}$中的一幅图；而具有相同端点的一对态射，就是平行对的一幅图。第5章把极限定义为这类形状上的极限。

::: pitfall pit:cat-draw-the-composites (图不是整个范畴)
范畴的图示只画出部分箭头，其余箭头由复合得到。$\mathsf{3}$的图示只画了$a$和$b$，这表明$b \circ a$存在，且它是$\mathsf{3}$的一个态射。数态射时，要加上恒等态射和所有复合。在幺半群中，画在一个对象上的环生成它的所有幂。在$\mathsf{B}(\mathbb{N}, +)$中，这个环$1$给出所有态射$n$。
:::

::: check chk:cat-small
1. $8$的因数范畴有多少个态射？
2. 在$\mathrm{Mat}_{\mathbb{R}}$中，从$2$到$0$有多少个态射？一个$3 \times 2$矩阵的源和目标是什么？
3. 具有两个元素且满足$x \le y$和$y \le x$的预序范畴，与$\mathsf{2}$相同吗？
4. 写出$\mathsf{B}(\{1, 0\}, \cdot)$的复合表。
:::
