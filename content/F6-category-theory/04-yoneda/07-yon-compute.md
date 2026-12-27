---
title: 用程序计算预层
---

在有限范畴上，本章的结果都是有限命题，程序可以检验。包`yoneda`把有限范畴$\mathcal{C}$上的预层$F$存成表格。集合$F(x)$取为$\{0, \dots, n_x - 1\}$。对每个态射$f \colon x \to y$，$F(f)$的表格列出$F(y)$的每个元素在$F(x)$中的像。这些范畴来自第一章的包`fincat`。

## 预层与自然变换

函数`Check`在表格上检验@def:yon-presheaf的法则。反向的复合：$F(g \circ f)$必须等于$F(f) \circ F(g)$。

::: algorithm alg:yon-presheaves (检验预层)
1. 对每个态射 $f \colon x \to y$
2. | 检查$F(f)$对$F(y)$的每个元素都有一个值，且值属于$F(x)$
3. 对每个对象$x$，检查$F(1_x)$是否为恒等映射
4. 对每对可复合的$f$、$g$，对每个$i$检查$F(g \circ f)(i) = F(f)(F(g)(i))$
:::

::: lean alg:yon-presheaves
:::

```go file=examples/F6/yoneda/yoneda.go region=presheaf
for f := range C.Src { // F(f) goes from F(y) to F(x) for f: x → y
    x, y := C.Src[f], C.Tgt[f]
    if len(F.Map[f]) != F.Size[y] {
        return fmt.Errorf("yoneda: F(%s) does not start at F(%d)", C.Name(f), y)
    }
    for _, v := range F.Map[f] {
        if v < 0 || v >= F.Size[x] {
            return fmt.Errorf("yoneda: F(%s) does not land in F(%d)", C.Name(f), x)
        }
    }
}
for x := 0; x < C.Objects; x++ { // F(1_x) is the identity of F(x)
    for i, v := range F.Map[C.Id[x]] {
        if v != i {
            return fmt.Errorf("yoneda: F sends the identity of %d to a map that is not the identity", x)
        }
    }
}
for g := range C.Src { // F(g ∘ f) = F(f) ∘ F(g), in the reversed order
    for f := range C.Src {
        gf := C.Comp[g][f]
        if gf == fincat.None {
            continue
        }
        for i := range F.Map[g] {
            if F.Map[gf][i] != F.Map[f][F.Map[g][i]] {
                return fmt.Errorf("yoneda: F(%s ∘ %s) is not F(%s) ∘ F(%s)", C.Name(g), C.Name(f), C.Name(f), C.Name(g))
            }
        }
    }
}
```

函数`Representable`构造$\operatorname{Hom}(-, x)$。它在$y$处的元素是态射$y \to x$，$\operatorname{Hom}(f, x)$把$h$映到$h \circ f$。函数`Nats`通过搜索列出从$F$到$G$的自然变换：它尝试每一族映射$F(x) \to G(x)$，保留交换方块成立的族。搜索较慢，但没有用到Yoneda引理，因此可以检验该引理。

## 耶纳引理

函数`Yoneda`由元素$e \in F(x)$构造@thm:yon-lemma的变换$\alpha^e$，函数`Evaluate`则把$\alpha_x(1_x)$读回来。

::: algorithm alg:yon-nat (一个元素的变换)
1. 对每个对象$y$
2. | 每个态射 $h \colon y \to x$
3. | | 把$h$映到$F(h)(e)$
:::

::: lean alg:yon-nat
:::

```go file=examples/F6/yoneda/yoneda.go region=yoneda
for y := 0; y < C.Objects; y++ {
    alpha[y] = []int{}
    for _, h := range C.Hom(y, x) {
        alpha[y] = append(alpha[y], F.Map[h][e]) // h ↦ F(h)(e)
    }
}
```

测试`TestYonedaRandom`取$200$个随机图，把它们看作平行对上的预层。对$x = 0$和$x = 1$，它列出所有满足`Nats`的变换$\operatorname{Hom}(-, x) \Rightarrow F$，并检查两件事：这样的变换有$|F(x)|$个，且每个变换都由自身的值$e = \alpha_x(1_x)$得到$\alpha^e$。这就是引理中的双射，由不知道它的搜索找到。测试`TestCountsOnTwo`检验$\mathsf{2}$上预层的计数，测试`TestGraph`检验有两个顶点和边$0 \to 1$、$1 \to 0$、$1 \to 1$的图。

## 元素范畴

函数`Elements`构建@def:yon-elements的范畴。$\mathcal{C}$中的每一个态射$f \colon y \to x$和每一个元素$i \in F(x)$对应一个态射$(y, F(f)(i)) \to (x, i)$。两个这样的态射按照$\mathcal{C}$中态射的合成方式相合。

::: algorithm alg:yon-elements (元素范畴)
1. 把每对$(x, i)$编号，其中$i \in F(x)$；这些是对象
2. 对每个对象$(x, i)$和$\mathcal{C}$的每个态射$f \colon y \to x$
3. | 添加一个在$f$上的态射$(y, F(f)(i)) \to (x, i)$
4. 在$g$上和$f$上的两个态射的复合，是在$g \circ f$上的态射，其目标是$g$
:::

::: lean alg:yon-elements
:::

```go file=examples/F6/yoneda/yoneda.go region=elements
var objs [][2]int
at := map[[2]int]int{} // the object (x, i) of the category of elements
for x := 0; x < C.Objects; x++ {
    for i := 0; i < F.Size[x]; i++ {
        at[[2]int{x, i}] = len(objs)
        objs = append(objs, [2]int{x, i})
    }
}
E := &fincat.Cat{Objects: len(objs), Id: make([]int, len(objs))}
mor := map[[2]int]int{} // the morphism over f with the target t
var over []int          // the morphism of C under each morphism of E
for t, o := range objs {
    for f := range C.Src {
        if C.Tgt[f] == o[0] { // f: y → x gives (y, F(f)(i)) → (x, i)
            mor[[2]int{f, t}] = len(E.Src)
            E.Src = append(E.Src, at[[2]int{C.Src[f], F.Map[f][o[1]]}])
            E.Tgt = append(E.Tgt, t)
            E.Names = append(E.Names, C.Name(f))
            over = append(over, f)
        }
    }
    E.Id[t] = mor[[2]int{C.Id[o[0]], t}]
}
m := len(E.Src)
E.Comp = make([][]int, m)
for g := 0; g < m; g++ {
    E.Comp[g] = make([]int, m)
    for f := 0; f < m; f++ {
        E.Comp[g][f] = fincat.None
        if E.Tgt[f] == E.Src[g] {
            E.Comp[g][f] = mor[[2]int{C.Comp[over[g]][over[f]], E.Tgt[g]}]
        }
    }
}
```

结果是一个`fincat.Cat`，所以它的法则由第一章的`Check`检查。函数`Terminal`列出终对象；函数`Universal`列出$F$的万有元素，即这样的$e$：$\alpha^e$在每个对象处都是双射。测试`TestElements`在$200$个随机图和两个可表图上检验@thm:yon-elements，每个图的两个列表都相同。测试`TestActionGroupoid`构造@fig:yon-elements。对$S_3$作用于三个点的情形，它得到$18$个态射，每个都有逆，且没有终对象；对$S_3$作用于自身的情形，它得到$36$个态射和六个终对象。

::: check chk:yon-compute
1. `Elements`为平行对上的$\operatorname{Hom}(-, 1)$构造了多少个态射？
2. 设平行对上的预层$F$满足$|F(0)| = m$和$|F(1)| = n$。函数`Nats(F, F)`会尝试多少组映射？
:::
