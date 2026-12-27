---
title: 骨架
---

上一节的例子将一个范畴替换为一个更小的范畴，其中每类同构对象仅含一个对象。这种方法适用于每一个范畴。

## 骨架范畴与骨架

::: definition def:eqv-skeleton (骨架范畴，骨架)
若一个范畴中任意两个同构的对象都相等，就称它是**骨架范畴**。范畴$\mathcal{C}$的一个**骨架**是$\mathcal{C}$的一个满子范畴$\mathcal{S}$，它本身是骨架范畴，并且$\mathcal{C}$中每个对象都同构于它的某个对象。
:::

::: lean def:eqv-skeleton
:::

所以，一个骨架在$\mathcal{C}$的每个同构类中恰好有一个对象，并包含这两个对象之间$\mathcal{C}$的所有态射。

::: example ex:eqv-skeletons (骨架)
1. *集合。* $\mathsf{FinSet}$中由集合$\{0, 1, \dots, n - 1\}$（$n \ge 0$）构成的满子范畴是一个骨架。两个有限集合同构，当且仅当它们元素个数相同。
2. *空间。* $\mathsf{FinVect}_K$中由空间$K^n$构成的满子范畴是一个骨架，按维数区分。来自@thm:eqv-mat-vect的函子$M$将$\mathrm{Mat}_K$的对象一一对应到该骨架上，并且是满忠实的。所以由@prop:eqv-iso-bijective，这个骨架同构于$\mathrm{Mat}_K$。
3. *序。* 偏序由@prop:cat-poset-iso可知是骨架范畴。对预序$P$，从每个等价类中取一个代表元，按$P$的序构成的集合是一个骨架，它同构于@ex:eqv-preorder的偏序集$P/{\sim}$。
4. *广群。* $\mathcal{B}_n$中只有单个集合$[n]$的满子范畴是$\mathcal{B}_n$的一个骨架。它就是范畴$\mathsf{B}S_n$。
:::

## 每一个范畴都等价于一个骨架。

::: theorem thm:eqv-skeleton (骨架定理)
每个范畴$\mathcal{C}$都有一个骨架，且骨架$\mathcal{S}$到$\mathcal{C}$的包含函子是一个范畴等价。范畴$\mathcal{C}$的任意两个骨架都同构。
:::

::: proof
由@prop:cat-iso-compose，对象的同构是一个等价关系。从每个等价类中选取一个对象，这需要对类$\mathcal{C}$做一次选择（@sec:eqv-equivalence），并令$\mathcal{S}$为这些所选对象构成的满子范畴。两个不同的所选对象属于不同的类，所以$\mathcal{S}$是骨架范畴，且$\mathcal{C}$中每个对象都同构于它所在类的所选对象。所以$\mathcal{S}$是一个骨架。

设$\mathcal{S}$为任意骨架。由于$\mathcal{S}$是满子范畴，它的包含函子$I$是满忠实的，且$\mathcal{C}$中每个对象都同构于$\mathcal{S}$中的某个对象。由@thm:eqv-criterion知，$I$是等价。

设$\mathcal{S}'$是另一个骨架，包含函子为$I'$。由@prop:eqv-inverse和@prop:eqv-compose，存在一个等价$F \colon \mathcal{S} \to \mathcal{S}'$，它是$I$与$I'$的一个逆等价的复合。由@thm:eqv-criterion，$F$是满忠实的，且$\mathcal{S}'$中每个对象都同构于某个$F(X)$，因此等于它，因为$\mathcal{S}'$是骨架范畴。所以$F$在对象上是满射。若$F(X) = F(X')$，则由@lem:eqv-reflect得$X \cong X'$，所以$X = X'$，因为$\mathcal{S}$是骨架范畴。所以$F$在对象上是双射，由@prop:eqv-iso-bijective知它是同构。
:::

::: lean thm:eqv-skeleton
:::

同样的论证证明了一个一般事实：两个骨架范畴之间的等价是同构。于是@exr:eqv-skeletons-iso表明，两个范畴等价当且仅当它们的骨架同构。所以，在同构意义下，一个范畴由其骨架确定，而骨架在同构意义下确定。@fig:eqv-skeleton展示了有限集合的一个骨架。

::: figure fig:eqv-skeleton {fig=f6-eqv-skeleton width=0.85}
有限集合的骨架，针对最多含三个元素的集合绘制。左侧：一些有限集合，按元素个数分组。右侧：骨架，每个$n$对应一个集合$\{0, \dots, n - 1\}$，并标出从$m$到$n$的映射个数，即$n^m$。该程序构造$\{0, \dots, n - 1\}$（$n \le 4$）之间的所有映射，检验从$m$到$n$的映射有$n^m$个、总共有$499$个映射，并检验这些集合中任意两个都不同构。
:::

骨架比原范畴小，而且常常小得多。$\mathsf{FinSet}$有真类多个对象，而它的骨架对每个自然数恰好有一个对象。骨架还让计数成为可能。在$\mathsf{FinSet}$的骨架中，从$m$到$n$有$n^m$个态射，其中$0^0 = 1$是空映射。

骨架也有代价：需要在每个等价类中做一次选择，而这种选择并不自然。对小范畴来说，这就是选择公理。在 Mathlib 中，`Skeleton`的对象是同构类的代表，而`Quotient.out`为态射选出每个类的代表。对预序来说，`ThinSkeleton`是由这些等价类构成的偏序集，不需要选择。

## 计算骨架

对于有限范畴，@thm:eqv-skeleton是一个算法。函数`Classes`通过寻找具有逆的态射，将对象分组为同构类。然后`Skeleton`保留每类中的第一个对象，并保存所有这些保留对象之间的态射，再对它们重新编号。

::: algorithm alg:eqv-skeleton (有限范畴的骨架)
1. 将对象分为同构类，并保留每类中的第一个对象
2. 对于$\mathcal{C}$中的每个态射$f$
3. | 若它的源和靶都被保留，就保留$f$并赋予新编号
4. 被保留对象的恒等态射就是被保留的态射
5. 两个被保留态射的复合，是它们$\mathcal{C}$中复合的新编号
:::

::: lean alg:eqv-skeleton
:::

```go file=examples/F6/equiv/equiv.go region=skeleton
var reps []int // the chosen object of each class
for _, cl := range Classes(c) {
    reps = append(reps, cl[0])
}
where := map[int]int{} // object of c -> object of the skeleton
for i, x := range reps {
    where[x] = i
}
s := &fincat.Cat{Objects: len(reps), Id: make([]int, len(reps))}
var keep []int         // morphism of the skeleton -> morphism of c
index := map[int]int{} // morphism of c -> morphism of the skeleton
for f := 0; f < c.Morphisms(); f++ {
    x, okx := where[c.Src[f]]
    y, oky := where[c.Tgt[f]]
    if okx && oky { // full: every morphism between chosen objects
        index[f] = len(keep)
        keep = append(keep, f)
        s.Src = append(s.Src, x)
        s.Tgt = append(s.Tgt, y)
        s.Names = append(s.Names, c.Name(f))
    }
}
for i, x := range reps {
    s.Id[i] = index[c.Id[x]]
}
s.Comp = make([][]int, len(keep))
for g := range keep {
    s.Comp[g] = make([]int, len(keep))
    for f := range keep {
        s.Comp[g][f] = fincat.None
        if s.Tgt[f] == s.Src[g] {
            s.Comp[g][f] = index[c.Comp[keep[g]][keep[f]]]
        }
    }
}
```

两个被保留态射的复合，其源和靶也都被保留，所以它也被保留，因此这个子范畴对复合封闭。测试`TestGroupoidWithTwoClasses`考察六个对象上的预序，其中$x \le y$成立当且仅当$x$和$y$都低于$3$，或都不低于$3$。它有两个等价类。骨架有两个对象和两个态射（即两个恒等态射），`IsEquivalence`证实包含函子是一个等价。测试`TestDivisorsOfTwelveAreSkeletal`检验$12$的因数的偏序集是它自己的骨架。

::: check chk:eqv-skeleton
1. 描述由阶数至多为$4$的有限群及它们之间的所有同态构成的范畴的一个骨架。它有多少个对象？
2. 幺半群$M$的范畴$\mathsf{B}M$是骨架范畴吗？
3. 设$\mathcal{C}$是一个范畴，它有两个对象$a$和$b$，任意两个对象之间恰有一个态射。$\mathcal{C}$的一个骨架是什么？
:::
